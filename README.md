# Báo Cáo Thực Hành — Bài 3: Thiết Lập Luồng CI Tuần Tự & Xử Lý Job Isolation

- **Repository**: [harry-leon/Devops-Ss07-Ex03](https://github.com/harry-leon/Devops-Ss07-Ex03)
- **Hệ thống**: QuickBite — `payment-service` (dùng mã nguồn mẫu `user-service` Spring Boot / Gradle)
- **Công nghệ**: GitHub Actions, Java 21 (Temurin), Gradle
- **Chủ đề**: Sequential Workflow (`needs`), Job Isolation, Build Artifacts

## 1. Bối cảnh & Mục tiêu
Trong hệ thống thanh toán của QuickBite, việc đóng gói file JAR khi Unit Test chưa vượt qua là rủi ro lớn đối với môi trường Production. Pipeline CI được thiết kế gồm **2 giai đoạn tuần tự**:
1. **Giai đoạn 1 (`test`)**: Tải mã nguồn, cài đặt Java 21, chạy toàn bộ Unit Test.
2. **Giai đoạn 2 (`build`)**: **Chỉ chạy khi Giai đoạn 1 thành công** (`needs: test`). Cài đặt lại đầy đủ môi trường, build file JAR và lưu thành artifact `payment-service-jar`.

## 2. Phân tích lý thuyết: Job Isolation & `needs`
- **Job Isolation (Tính cô lập giữa các job)**: Mỗi `job` trong GitHub Actions chạy trên một **runner (VM Ubuntu) hoàn toàn mới và độc lập**. Khi job trước kết thúc, toàn bộ filesystem và môi trường của job đó bị hủy. Vì vậy, job `build` **không** tự kế thừa mã nguồn hay JDK 21 từ job `test`, nên bắt buộc phải gọi lại `actions/checkout@v4`, `actions/setup-java@v4` và `chmod +x ./gradlew`.
- **Từ khóa `needs: test`**: Tạo phụ thuộc tuần tự giữa 2 job. Nếu `test` fail, job `build` tự động chuyển sang trạng thái **Skipped** (không thực thi).
- **Artifacts (`actions/upload-artifact@v4`)**: Lưu trữ file JAR (`build/libs/*.jar`) sau khi build thành công dưới tên **`payment-service-jar`** (kèm mã băm SHA-256 Digest để xác minh toàn vẹn, lưu 7 ngày).

## 3. Cấu trúc thư mục
```text
.
├── .github/
│   └── workflows/
│       └── ci.yml                  # Pipeline CI 2 job tuần tự (test -> build)
├── gradle/                         # Gradle wrapper metadata
├── src/                            # Mã nguồn ứng dụng & Unit Test
├── build.gradle                    # Cấu hình build Gradle
├── settings.gradle                 # Cấu hình project
├── gradlew                         # Gradle wrapper script
├── actions_sequential_pass.png     # Ảnh minh chứng CI pass & artifact
└── README.md                       # Báo cáo thực hành
```

## 4. Kết quả kiểm thử
| Kịch bản | Trạng thái Job `test` | Trạng thái Job `build` | Artifact |
|---|---|---|---|
| Unit Test pass toàn bộ | ✅ Success (45s) | ✅ Success (31s) | `payment-service-jar` (21.2 MB) |
| 1 Unit Test bị fail | ❌ Failure | ⚪ Skipped | Không tạo |

### Minh chứng GitHub Actions
![Sequential CI Pass & Artifact](actions_sequential_pass.png)

## 5. Câu hỏi phản biện / phỏng vấn
1. **Tại sao phải `checkout` và `setup-java` lại ở job `build`?**
   Vì GitHub Actions cô lập hoàn toàn từng job trên các runner riêng biệt; workspace và JDK của job `test` không tồn tại trên runner của job `build`.
2. **File artifact `payment-service-jar` là gì?**
   Là gói zip chứa file `.jar` của ứng dụng Spring Boot đã biên dịch (`build/libs/*.jar`), sẵn sàng dùng để triển khai hoặc đóng gói Docker image mà không cần build lại từ mã nguồn.
