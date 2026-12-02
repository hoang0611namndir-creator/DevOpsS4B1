# StoreX – Local environment with Docker Compose

Backend (Spring Boot) + Database (PostgreSQL 13) chạy bằng Docker Compose.

## 1. Lỗi ban đầu

File `docker-compose.yml` cũ cấu hình:

```yaml
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/storex
```

Khi chạy, container `backend` dừng ngay (`Exited (1)`) với lỗi:

```
Connection to localhost:5432 refused ...
Caused by: java.net.ConnectException: Connection refused
```

![Before](evidence/01-before-connection-refused.png)

## 2. Nguyên nhân (cơ chế mạng của Docker Compose)

- Mỗi container có **network namespace riêng**. Bên trong container `backend`,
  `localhost` (127.0.0.1) là **chính container backend**, không phải máy host
  và cũng không phải container `postgres`. Trong container backend không có gì
  lắng nghe ở cổng 5432, nên kết nối bị từ chối (`Connection refused`).
- Docker Compose tự tạo một **network chung** (`storex_default`) cho tất cả
  service trong file và có **DNS nội bộ**: mỗi service được gọi bằng **tên service**.
  Vì vậy backend phải kết nối tới `postgres:5432`.
- `ports: "5432:5432"` chỉ dùng để **máy host** truy cập database (ví dụ DBeaver,
  pgAdmin). Container với container nói chuyện trực tiếp qua network nội bộ,
  bằng cổng **bên trong** container (5432), không cần `ports`.

## 3. Cách sửa

```diff
-      - SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/storex
+      - SPRING_DATASOURCE_URL=jdbc:postgresql://postgres:5432/storex
```

Bổ sung thêm để chạy ổn định:

| Thay đổi | Lý do |
|---|---|
| `depends_on` + `condition: service_healthy` và `healthcheck` (`pg_isready`) cho `postgres` | Backend chỉ khởi động khi PostgreSQL đã sẵn sàng nhận kết nối, tránh lỗi `Connection refused` lúc DB còn đang khởi động |
| `build: ./backend` | Để build được image `storex-backend:latest` từ mã nguồn trong repo |
| Bỏ dòng `version: '3'` | Docker Compose v2 đã bỏ thuộc tính này (chỉ gây cảnh báo) |

## 4. Chạy và kiểm tra

```bash
docker compose up -d --build
docker compose ps
docker compose logs backend | grep -E "HikariPool|Database JDBC URL|Started"
curl http://localhost:8080/api/products
```

Kết quả: `HikariPool-1 - Start completed`, `Database JDBC URL [jdbc:postgresql://postgres:5432/storex]`,
`Database version: 13.x`, `Started StorexBackendApplication`.

![After](evidence/02-after-connected.png)

Dừng môi trường: `docker compose down` (thêm `-v` nếu muốn xóa cả dữ liệu).

## Cấu trúc

```
.
├── docker-compose.yml        # file đã sửa
├── backend/                  # Spring Boot (Java 21, Gradle) + Dockerfile
│   └── src/main/java/com/storex/backend/  (Product, ProductRepository, ProductController)
└── evidence/                 # ảnh log trước / sau khi sửa
```
