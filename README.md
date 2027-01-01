# IE303-Restaurant

Nền tảng đặt món nhà hàng theo kiến trúc microservices, gồm backend Spring Boot đa dịch vụ, frontend Next.js, xác thực Keycloak, message broker RabbitMQ, cache Redis, cùng bộ quan sát Prometheus + Grafana + Zipkin.

## Kiểm tra từng phần

Đây là dự án nhóm. [Danh sách module Gradle](backend/settings.gradle.kts) gồm `Common` và các service Java. [Compose](docker-compose.yml) khai báo thêm frontend, cơ sở dữ liệu và công cụ vận hành. Có thể kiểm tra riêng cấu hình và frontend từ thư mục gốc.

```bash
docker compose -f docker-compose.yml config --services
npm ci --prefix frontend
npm run build --prefix frontend
```

Theo [CI](.github/workflows/ci.yml), backend dùng JDK 21. Trong `backend/`, chạy `./gradlew spotlessCheck` và `./gradlew assemble`. Các bước này không khởi động hệ thống.

[Frontend](frontend/lib/config/publicRuntime.ts) mặc định dùng `http://localhost:8443/api` và `http://localhost:8443/auth`. Khi chạy gateway trực tiếp, cấu hình `NEXT_PUBLIC_API_URL` và `NEXT_PUBLIC_KEYCLOAK_BASE_URL` trong `frontend/.env.local` theo URL thực tế trước khi build. [Cấu hình mock](frontend/lib/config/mockRuntime.ts) đã tắt các cờ dữ liệu giả. Để thử đăng nhập và đặt món cần các dịch vụ tương ứng.

## 1. Tổng quan kiến trúc

- Frontend: Next.js (App Router), React, TypeScript.
- API Gateway: định tuyến request từ frontend đến các service backend.
- Service Discovery: Eureka để các service đăng ký và tìm nhau.
- AuthN/AuthZ: Keycloak (realm, role, OAuth2/OIDC).
- Dữ liệu:
	- PostgreSQL + PostGIS cho phần lớn nghiệp vụ.
	- MongoDB cho order-service.
	- Redis cho cache/session/realtime hỗ trợ.
- Message Broker: RabbitMQ cho giao tiếp bất đồng bộ.
- CQRS: Query Service (read model) tách biệt từ Command services.
- Observability:
	- Zipkin cho tracing.
	- Prometheus cho metrics.
	- Grafana cho dashboard.
- Reverse Proxy/TLS: Caddy.

## 2. Cấu trúc thư mục chính

```text
.
├─ backend/                     # Hệ microservices Java (Gradle multi-module)
│  ├─ api-gateway/
│  ├─ service-discovery/
│  ├─ user-service/
│  ├─ notification-service/
│  ├─ chat-service/
│  ├─ recommendation-service/
│  ├─ restaurant-service/
│  ├─ catalog-service/          # Quản lý danh mục (Categories, Sizes)
│  ├─ review-service/           # Quản lý đánh giá
│  ├─ image-service/            # Quản lý upload hình ảnh
│  ├─ product-service/
│  ├─ query-service/            # CQRS read model
│  ├─ order-service/
│  ├─ blog-service/
│  ├─ payment-service/
│  ├─ dashboard-service/        # Dashboard với Redis cache + Async
│  ├─ Common/
│  └─ seed-db/                  # SQL seed dữ liệu ban đầu
│     ├─ LOCAL-TESTING.md       # Hướng dẫn test local DB
│     ├─ setup-local-db.sh      # Tạo databases
│     ├─ init-local-schemas.sh  # Tạo tables
│     └─ seed-local.sh          # Seed dữ liệu
├─ frontend/                    # Next.js frontend (client/merchant/admin)
├─ keycloak-config/             # Realm, theme, script init/role
├─ caddy/                       # Caddyfile cho local/prod
├─ monitoring/                  # Prometheus + Grafana provisioning
├─ deploy/                      # Script build/push/deploy production
├─ docker-compose.yml           # Stack đầy đủ local bằng Docker
├─ docker.sh                    # Script up/down dev infra
├─ start.sh                     # Chạy nhanh 1 backend module bằng Gradle
└─ spot.sh                      # Format Java code (Spotless)
```

## 3. Chức năng từng backend service

### 3.1. Hạ tầng lõi

- **service-discovery** (port 8761):
	- Chạy Eureka Server để toàn bộ service đăng ký và tìm nhau.
	- Là dependency khởi động sớm cho gateway và hầu hết service nghiệp vụ.

- **api-gateway** (port 8080):
	- Điểm vào thống nhất cho frontend/client.
	- Xử lý bảo mật OAuth2 Resource Server, chuyển role từ JWT (Keycloak), định tuyến về service đích.
	- Public một số route đặc thù như register user, webhook payment, SSE.

- **Common**:
	- Module thư viện dùng chung cho DTO/event/contract liên service.
	- Hiện dùng rõ cho contract sự kiện thông báo đơn hàng qua RabbitMQ.

### 3.2. Nhóm service nghiệp vụ chính

- **user-service**:
	- Quản lý hồ sơ người dùng, địa chỉ, truy vấn user theo vai trò.
	- Hỗ trợ luồng đăng ký và đồng bộ user với Keycloak.
	- Endpoint chính: /api/users/*.

- **restaurant-service**:
	- Quản lý nhà hàng (CRUD), tìm kiếm/lọc và logic vị trí địa lý.
	- Endpoint chính: /api/restaurant/*.

- **catalog-service** (port 8091):
	- Quản lý danh mục sản phẩm: Categories và Sizes.
	- Endpoint chính: /api/catalog/*.
	- Internal API cho dashboard tại /internal/dashboard/*.

- **review-service** (port 8092):
	- Quản lý đánh giá nhà hàng và sản phẩm.
	- Endpoint chính: /api/review/*.
	- Internal API cho dashboard tại /internal/dashboard/*.

- **image-service** (port 8093):
	- Quản lý upload, storage, và serving hình ảnh.
	- Endpoint chính: /api/images/*.

- **product-service**:
	- Quản lý sản phẩm, giá, size mapping.
	- Tích hợp với catalog-service cho categories/sizes.
	- Endpoint chính: /api/products/*.

- **query-service** (port 8094):
	- CQRS read model cho truy vấn phức tạp.
	- Tổng hợp dữ liệu từ restaurant, product, review services.
	- Hỗ trợ tìm kiếm nhà hàng theo vị trí với PostGIS.
	- Internal API cho dashboard tại /internal/dashboard/*.

- **order-service**:
	- Xử lý checkout, tạo đơn, truy vấn đơn theo user/merchant/restaurant.
	- Cập nhật trạng thái đơn và phát sự kiện thông báo.
	- Endpoint chính: /api/order/*.
	- Database: MongoDB.

- **payment-service**:
	- Tạo payment link cho đơn hàng và nhận webhook từ cổng thanh toán (PayOS).
	- Tách riêng domain thanh toán khỏi order-service.
	- Endpoint chính: /api/payments/create, /api/payments/webhook.

- **notification-service**:
	- Nhận event từ RabbitMQ để gửi thông báo theo thời gian thực (SSE) và email.
	- Tập trung cho luồng cập nhật trạng thái đơn hàng.

- **chat-service**:
	- Quản lý hội thoại, room, lịch sử chat giữa user, merchant, admin.
	- Cung cấp API room/tin nhắn, phân trang và thao tác trạng thái.
	- Endpoint chính: /api/chat/*.

- **recommendation-service**:
	- Gợi ý món ăn theo ngữ cảnh và tâm trạng.
	- Sinh mô tả món ăn, tóm tắt review bằng AI.
	- Endpoint chính: /api/recommendations/**.

- **dashboard-service** (port 8089):
	- Cung cấp dữ liệu tổng hợp cho dashboard admin/merchant.
	- Sử dụng CompletableFuture cho parallel async operations.
	- Redis caching với @Cacheable annotations.
	- Bao gồm overview, doanh thu theo kỳ, thống kê đơn và báo cáo.
	- Endpoint chính: /api/dashboard/*.

- **blog-service**:
	- Quản lý bài viết (draft/published/archived), upload ảnh, đọc công khai theo slug.
	- Endpoint chính: /api/blogs/*.

### 3.3. Trạng thái Docker hóa module

Tất cả services đều đã có Dockerfile:
- api-gateway, service-discovery, user-service, notification-service
- chat-service, restaurant-service, catalog-service, review-service, image-service
- product-service, query-service, order-service, blog-service, payment-service
- dashboard-service, recommendation-service

## 4. Một số flow nghiệp vụ (docs/images)

Các flow dưới đây lấy trực tiếp từ thư mục docs/images.

### 4.1. System Architecture

![System Architecture](docs/images/architecture.png)

### 4.2. User flow

![User flow](docs/images/user-flow.png)

### 4.3. Merchant flow

![Merchant flow](docs/images/merchant-flow.png)

### 4.4. Admin flow

![Admin flow](docs/images/admin-flow.png)

### 4.5. Order flow

![Order flow](docs/images/order-flow.jpg)

### 4.6. Chat flow

![Chat flow](docs/images/chat-flow.jpg)

### 4.7. Restaurant flow

![Restaurant flow](docs/images/restaurant.jpg)

### 4.8. OIDC authentication flow

Flow này mô tả luồng đăng nhập OIDC (Authorization Code + PKCE) giữa frontend, Keycloak và backend.

![OIDC flow](docs/images/oidc-flow.png)

## 5. Database Schemas (docs/db-diagrams)

Các sơ đồ database dưới đây mô tả cấu trúc dữ liệu của từng service.

### 5.1. User Service Database

![User DB Schema](docs/db-diagrams/user.png)

### 5.2. Catalog Service Database

![Catalog DB Schema](docs/db-diagrams/catalog.png)

### 5.3. Product Service Database

![Product DB Schema](docs/db-diagrams/product.png)

### 5.4. Restaurant Service Database

![Restaurant DB Schema](docs/db-diagrams/restaurant.png)

### 5.5. Reviews Service Database

![Reviews DB Schema](docs/db-diagrams/reviews.png)

### 5.6. Chat Service Database

![Chat DB Schema](docs/db-diagrams/chat.png)

### 5.7. Payment Service Database

![Payment DB Schema](docs/db-diagrams/payment.png)

### 5.8. Query Service Database

![Query DB Schema](docs/db-diagrams/query.png)

### 5.9. Order Service Database

![Order DB Schema](docs/db-diagrams/order.jpg)

### 5.10. Blog Service Database

![Blog DB Schema](docs/db-diagrams/blog.png)

## 6. Yêu cầu môi trường

- Docker + Docker Compose
- Java 21 (theo toolchain của backend)
- Node.js 20+ và npm (cho frontend local)
- Bash shell (Linux/macOS/WSL)

## 7. Cấu hình biến môi trường

Project dùng file .env ở thư mục gốc.

1. Tạo file cấu hình:

```bash
cp .env.example .env
```

2. Điền các biến bắt buộc trong .env, đặc biệt:

- Hạ tầng: DB_PASSWORD, REDIS_*, RABBITMQ_*, MONGO_*
- Keycloak/OAuth: KEYCLOAK_*, BACKEND_CLIENT_*, JWT_ISSUER_URI
- Service ports: SERVICE_DISCOVERY_PORT, API_GATEWAY_PORT, USER_PORT, CATALOG_PORT, REVIEW_PORT, IMAGE_PORT, QUERY_PORT, DASHBOARD_PORT, ...
- Frontend public vars: NEXT_PUBLIC_API_URL, NEXT_PUBLIC_BACKEND_ORIGIN, NEXT_PUBLIC_KEYCLOAK_*
- Monitoring/security: GF_SECURITY_ADMIN_*, CADDY_HASH_PASSWORD

## 8. Chạy local (khuyến nghị cho dev)

### Cách A: Chạy infra bằng Docker, chạy app bằng local process

Phù hợp khi bạn muốn debug backend/frontend trực tiếp.

1. Khởi động hạ tầng phụ trợ:

```bash
./docker.sh up
```

Script sẽ:

- chạy docker-compose.dev.yml
- đợi Keycloak ready
- chạy role-management cho realm

2. Chạy backend module cần làm việc:

```bash
./start.sh service-discovery
./start.sh api-gateway
./start.sh catalog-service
./start.sh review-service
./start.sh query-service
./start.sh user-service
```

Bạn có thể mở nhiều terminal và chạy mỗi service ở một terminal.

3. Chạy frontend:

```bash
cd frontend
npm ci
npm run dev
```

4. Dừng hạ tầng dev và giữ volume. Lệnh `./docker.sh down` trong script có tùy chọn `-v` sẽ xóa volume của stack.

```bash
docker compose -f docker-compose.dev.yml down
```

### Cách B: Chạy full stack bằng Docker

Phù hợp khi cần dựng nhanh gần production tại local.

```bash
docker compose up -d --build
```

Dừng toàn bộ:

```bash
docker compose down
```

### Cách C: Test với local database (không Docker)

Chỉ chạy trên database thử có thể tạo lại. Kiểm tra đích trước khi chạy vì `seed-local.sh` dùng `TRUNCATE ... RESTART IDENTITY CASCADE` trên `restaurant_read_model` và `product_read_model`.

Xem hướng dẫn chi tiết tại [backend/seed-db/LOCAL-TESTING.md](backend/seed-db/LOCAL-TESTING.md)

Tóm tắt:

```bash
cd backend/seed-db
chmod +x setup-local-db.sh init-local-schemas.sh seed-local.sh

# 1. Tạo databases
./setup-local-db.sh

# 2. Tạo tables từ schema files
./init-local-schemas.sh

# 3. Seed dữ liệu mẫu
./seed-local.sh
```

## 9. Các URL hữu ích khi chạy dev

Theo docker-compose.dev.yml:

- Keycloak: http://localhost:9090/auth
- RabbitMQ UI: http://localhost:15672
- Redis: localhost:6379
- Zipkin: http://localhost:9411
- Prometheus: http://localhost:9000
- Grafana: http://localhost:3030
- Ngrok Inspector: http://localhost:4040

Swagger/OpenAPI:

- Swagger UI: http://localhost:8443/api-docs/swagger-ui/index.html
- Khi chạy bằng Docker/Caddy, host hiện tại là `localhost:8443` là đúng.
- Khi chạy local bằng `./start.sh` hoặc chạy service trực tiếp, cần đổi base host về `localhost:8080`.
- Cách đọc api-docs: mở Swagger UI, chọn endpoint cần xem để đọc request/response schema, rồi bấm `Authorize` nếu endpoint yêu cầu JWT.
- Nếu đang chạy local thì dùng `http://localhost:8080/api-docs/swagger-ui/index.html`, còn chạy Docker thì dùng `http://localhost:8443/api-docs/swagger-ui/index.html`.

Theo docker-compose.yml (full stack):

- Caddy entrypoint: https://localhost:8443
- Các dịch vụ nội bộ expose qua Caddy/API Gateway tùy route cấu hình.

## 10. Build, format, quality

Từ thư mục gốc:

```bash
./spot.sh
```

Từ thư mục backend:

```bash
./gradlew clean build
./gradlew test
```

Từ thư mục frontend:

```bash
# validate sinh kiểu Next.js, kiểm tra TypeScript, chạy ESLint và build
npm run validate
```

## 11. Triển khai production

Thư mục deploy/ chứa luồng build & deploy:

- deploy.sh: build/push image lên GHCR theo version semver, upload cấu hình và cập nhật máy chủ.
- docker-compose.prod.yml: stack production dùng image từ registry.
- update-containers.sh: script update service ở host deploy.

Ví dụ:

```bash
cd deploy
bash deploy.sh 1.0.0
```

Lưu ý:

- Cần chuẩn bị sẵn file bí mật/chứng thực (ví dụ ghcr.pem, key.pem, .env).
- Kiểm tra chính xác host, username, key và đường dẫn remote trước khi deploy thật.

## 12. Gợi ý thứ tự khởi động backend local

Khi chạy từng service bằng ./start.sh, nên theo thứ tự:

1. service-discovery
2. api-gateway
3. catalog-service, review-service, image-service (services phụ trợ)
4. query-service (phụ thuộc vào catalog/review/restaurant)
5. các service lõi (user/restaurant/chat/recommendation/notification/dashboard/order/blog/payment)
6. frontend
