# Bài làm DevOps – ShopLite

Họ tên: Lê Bá Duy
Mã sinh viên: K24DTCN205
Lớp: HN-KS24-CNTT4
Repository: https://github.com/duydep24022006/-HN-KS24-CNTT4_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `Bind for 0.0.0.0:8080 failed: port is already allocated` khi chạy `docker compose up` | Cả hai service `app` (`8080:8080`) và `proxy` (`8080:80`) cùng ánh xạ ra cổng `8080` trên máy host | Bỏ ánh xạ cổng `ports` của `app` (và `db`), chỉ giữ cổng `8080:80` ở `proxy` | `docker compose -f junior/docker-compose.yml ps` |
| 2 | `FATAL: password authentication failed` hoặc Postgres không khởi động do thiếu mật khẩu (`docker compose logs db`) | `junior/docker-compose.yml` tham chiếu `${DB_PASS}` nhưng `junior/.env.example` định nghĩa khóa `DB_PASSWORD` | Đổi `POSTGRES_PASSWORD: ${DB_PASSWORD}` cho khớp với tên biến trong `.env` | `docker compose -f junior/docker-compose.yml logs db` |
| 3 | `Connection to localhost:5432 refused` trong `docker compose logs app` | Biến `DB_HOST` của service `app` đặt là `localhost` (tức chính container `app`) thay vì tên service `db` trong network Compose | Đổi `DB_HOST: db` và khai báo chung network nội bộ `prod-net` | `curl -i http://localhost:8080/actuator/health` |
| 4 | Truy cập `http://localhost:8080` trả về `502 Bad Gateway` (`docker compose logs proxy`) | `junior/nginx/default.conf` cấu hình `proxy_pass http://app:8081;` sai cổng vì ứng dụng Spring Boot chạy ở cổng `8080` | Sửa `proxy_pass http://app:8080;` trong `junior/nginx/default.conf` | `curl -i http://localhost:8080/api/products` |
| 5 | Lần khởi động đầu trên volume trống, `app` crash do kết nối DB trước khi Postgres kịp sẵn sàng | `depends_on: - db` chỉ chờ container `db` start chứ chưa chờ PostgreSQL sẵn sàng nhận kết nối | Thêm `healthcheck` (`pg_isready`) cho `db`, `healthcheck` (`/actuator/health`) cho `app`, dùng `condition: service_healthy` và `restart: unless-stopped` | `docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d` |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Sai phiên bản Java:** Workflow dùng `java-version: '11'`, trong khi `app/build.gradle` yêu cầu Java 17 (`JavaLanguageVersion.of(17)`). Đã sửa thành `java-version: '17'` và bật `cache: gradle`.
2. **Sai thư mục chạy Gradle:** Lệnh `./gradlew test` chạy ở thư mục gốc repository (`.`), gây lỗi `No such file or directory` vì `gradlew` nằm trong `app/`. Đã thêm `working-directory: app` và `chmod +x gradlew`.
3. **Sai `context` build Docker image:** `docker/build-push-action` đặt `context: .` không có `Dockerfile` ở gốc. Đã sửa thành `context: ./app` và truyền `build-args: APP_VERSION=${{ github.ref_name }}` để `/api/version` trả đúng tên tag.
4. **Lỗi xác thực & quyền đẩy lên GHCR:** Workflow dùng `secrets.GHCR_TOKEN` chưa cấu hình và thiếu quyền ghi package. Đã đổi sang `secrets.GITHUB_TOKEN`, thêm `permissions: packages: write`, chuyển `github.repository_owner` sang chữ thường, tách job `test` bắt buộc (`needs: test`) trước khi build/push và gắn thêm tag `latest`.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Nhờ AI phân tích log lỗi khi chạy `junior/docker-compose.yml` (`port is already allocated`, `Connection refused`, `502 Bad Gateway`) | AI chỉ ra xung đột cổng `8080`, sai tên biến `${DB_PASS}`, sai `DB_HOST: localhost`, sai cổng `8081` trong Nginx và gợi ý thêm `healthcheck` với `condition: service_healthy` | **Giữ** toàn bộ phần sửa cổng, biến môi trường, `DB_HOST: db` và `healthcheck`. **Sửa** lệnh healthcheck của `app` dùng `wget -qO-` thay vì `curl` vì base image `eclipse-temurin:17-jre-alpine` có sẵn `wget` mà không có `curl` |
| 2 | Nhờ AI rà soát `.github/workflows/release.yml` để build & push image lên GHCR theo tag `release-*` | AI gợi ý nâng Java lên 17, đổi `context: ./app`, dùng `GITHUB_TOKEN`, tách job `test` trước `image` và truyền `ARG APP_VERSION` vào Dockerfile | **Giữ** cấu trúc 2 job (`test` -> `image`) và `GITHUB_TOKEN`. **Sửa** bổ sung bước chuyển `github.repository_owner` sang chữ thường vì quy chuẩn OCI/GHCR không chấp nhận ký tự viết hoa trong tên image |
