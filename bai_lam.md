# Bài làm DevOps – ShopLite

Họ tên:Mai Duy Anh
Mã sinh viên:B24DTCN071
Lớp: CNTT1
Repository: https://github.com/RGTPES/MaiDuyAnh_CNTT1_DEVOPS_DGNL

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [X] 4.1.1 Git  - [X] 4.1.2 Nginx  - [X] 4.1.3 PostgreSQL
- [X] 4.2.1 Dockerfile  - [X] 4.2.2 docker-compose  - [X] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | Container `db` thoát ngay khi chạy (`Error: Database is uninitialized and superuser password is not specified`, xem qua `docker compose -f junior/docker-compose.yml logs db`) | Trong `junior/docker-compose.yml` ghi `POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}` nhưng tệp `junior/.env` chỉ khai báo biến `DB_PASSWORD` | Đổi sang `POSTGRES_PASSWORD: ${DB_PASSWORD}` | `docker compose -f junior/docker-compose.yml ps` và `logs db` thấy `db` lên bình thường |
| 2 | Container `app` không kết nối được CSDL (`UnknownHostException: postgres`, xem trong `logs app`) | `app` đặt `DB_HOST: postgres` trong khi tên dịch vụ CSDL trong compose là `db` | Sửa `DB_HOST: db` trong `junior/docker-compose.yml` | `curl http://localhost:8080/actuator/health` thấy mục `db` trả `UP` |
| 3 | Khởi động lần đầu trên volume trống, `app` chạy trước khi PostgreSQL kịp khởi tạo nên lỗi kết nối và phải khởi động lại; cả `db` và `app` chưa có trạng thái `healthy` (xem qua `docker compose ps` và `docker inspect`) | `depends_on` chỉ liệt kê `- db` mà không có `healthcheck` và `condition: service_healthy` | Thêm `healthcheck` (`pg_isready`) cho `db`, `healthcheck` (`/actuator/health`) cho `app`, đặt `depends_on` với `condition: service_healthy` cho `app` và `proxy`, thêm `restart: unless-stopped` và `mem_limit: 512m` cho `app` | `docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d --build`, sau đó `docker compose -f junior/docker-compose.yml ps` và `docker inspect shoplite-km-app-1 --format "{{.RestartCount}}"` cho ra `0` và cả `db`, `app` đều `healthy` |
| 4 | Container `proxy` dừng ngay với lỗi `"server" directive is not allowed here in /etc/nginx/nginx.conf:1` (xem qua `logs proxy`) | File `junior/nginx/default.conf` chỉ chứa block `server {}` nhưng lại mount đè lên `/etc/nginx/nginx.conf` thay vì thư mục `conf.d` | Sửa đường dẫn mount thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` | `docker compose -f junior/docker-compose.yml ps` thấy `proxy` chạy ổn định ở cổng `8080` |
| 5 | `proxy` báo lỗi `host not found in upstream "shop-app"` (xem qua `logs proxy`) | Trong `junior/nginx/default.conf` cấu hình `proxy_pass http://shop-app:8080;` nhưng tên service trong compose là `app` | Sửa thành `proxy_pass http://app:8080;` | `curl -i http://localhost:8080/api/products` trả về HTTP `200` và `[]` |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Sai sự kiện kích hoạt (`branches` thay vì `tags`)**: Hiện tượng là đẩy tag `release-1` lên nhưng tab Actions không chạy workflow. Đã sửa `branches: ['release-*']` thành `tags: ['release-*']`.
2. **Thiếu quyền ghi lên GHCR**: Hiện tượng khi push image sẽ bị lỗi `403 / permission_denied: write_package` trong log bước Build and push. Đã thêm `permissions: contents: read` và `packages: write`.
3. **Sai phiên bản Java (`11` thay vì `17`)**: Dự án dùng Spring Boot 3.3.5 và toolchain Java 17 nên bước cài Java 11 gây lỗi build/test. Đã đổi sang `java-version: '17'` kèm `cache: gradle`.
4. **Thiếu `working-directory: app` khi chạy `./gradlew test`**: Log bước Test báo `./gradlew: No such file or directory` vì wrapper nằm trong thư mục `app/`. Đã thêm `working-directory: app` và tách job `test` riêng để job `image` (`needs: test`) chỉ đẩy image khi test xanh.
5. **Sai Docker build context (`context: .` thay vì `./app`)**: `Dockerfile` nằm ở `app/Dockerfile` nên build ở thư mục gốc sẽ không tìm thấy file. Đã sửa thành `context: ./app`.
6. **Tên tài khoản GitHub có chữ hoa (`RGTPES`) khi đặt tên image GHCR**: Docker yêu cầu tên repository/image phải viết thường hoàn toàn, dùng trực tiếp `github.repository_owner` sẽ lỗi `repository name must be lowercase`. Đã thêm bước chuyển `github.repository_owner` sang chữ thường (`tr '[:upper:]' '[:lower:]'`), đẩy cả hai tag `:<tên tag>` và `:latest`, đồng thời truyền `build-args: APP_VERSION=${{ github.ref_name }}` (kết hợp `ARG APP_VERSION=dev` trong `app/Dockerfile`) để `/api/version` trả đúng tên tag phát hành.

*(Kiểm chứng: đẩy tag `release-1` trên nhánh `main`, xem tab Actions chạy xanh cả job `test` và `image`, chuyển package `shoplite-km` sang Public rồi chạy `docker run -e SPRING_PROFILES_ACTIVE=local -p 8080:8080 ghcr.io/rgtpes/shoplite-km:release-1` và kiểm tra `curl http://localhost:8080/api/version` trả về `{"version":"release-1"}`.)*

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Nhờ phân tích các lỗi trong `junior/docker-compose.yml` và `junior/nginx/default.conf` khiến hệ thống không chạy được | Chỉ ra 5 lỗi cấu hình (`POSTGRES_PASSWORD`, `DB_HOST`, mount `nginx.conf`, upstream `shop-app`, thiếu healthcheck) và đề xuất dùng `wget` trong healthcheck của `app` kèm `mem_limit: 512m` | Giữ toàn bộ các sửa lỗi và chạy kiểm chứng lại trên volume trống (`down -v` rồi `up -d --build`) để chắc chắn `RestartCount=0` và `wget` có sẵn trong image Alpine của mình |
| 2 | Nhờ rà soát các lỗi trong `.github/workflows/release.yml` để đẩy được image lên GHCR và đáp ứng thêm phần nâng cao (chỉ đẩy khi test xanh, gắn `latest`, `/api/version` đúng tên tag) | Gợi ý sửa `tags`, thêm `packages: write`, đổi JDK 17, thêm `working-directory: app`, đổi `context: ./app`, chuyển `repository_owner` sang chữ thường và truyền `ARG APP_VERSION` vào `app/Dockerfile` | Giữ giải pháp tách 2 job `test` và `image` (`needs: test`) để luồng rõ ràng hơn, kiểm tra lại `app/Dockerfile` vẫn giữ dung lượng dưới 300 MB và giữ giá trị mặc định `APP_VERSION=dev` khi build bình thường |
