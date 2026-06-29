# Database Docker Compose

Môi trường database local với **PostgreSQL 16** và **MongoDB 4.4** sử dụng Docker Compose.

## Yêu cầu

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) >= 24.x
- Docker Compose >= 2.x (đã tích hợp sẵn trong Docker Desktop)

## Cấu trúc

```
.
├── docker-compose.yml   # Cấu hình services
├── .env                 # Biến môi trường thực (KHÔNG commit)
├── .env.template        # Template cho team
└── .gitignore
```

## Bắt đầu nhanh

```bash
# 1. Sao chép template và điền giá trị thực
cp .env.template .env

# 2. Khởi động các container
docker compose up -d

# 3. Kiểm tra trạng thái
docker compose ps
```

## Cấu hình (.env)

Sao chép `.env.template` thành `.env` rồi chỉnh giá trị phù hợp. File `.env` không được commit lên git.

### PostgreSQL 16

| Biến | Mặc định | Mô tả |
|---|---|---|
| `POSTGRES_USER` | `admin` | Superuser được tạo khi khởi động lần đầu |
| `POSTGRES_PASSWORD` | `secret123` | Mật khẩu cho superuser |
| `POSTGRES_DB` | `appdb` | Database mặc định được tạo tự động |
| `POSTGRES_PORT` | `5432` | Port trên máy host (đổi nếu đang chạy PostgreSQL cục bộ) |

### MongoDB 4.4

| Biến | Mặc định | Mô tả |
|---|---|---|
| `MONGO_INITDB_ROOT_USERNAME` | `admin` | Tài khoản root có toàn quyền trên instance |
| `MONGO_INITDB_ROOT_PASSWORD` | `secret123` | Mật khẩu tài khoản root |
| `MONGO_INITDB_DATABASE` | `appdb` | Database được khởi tạo lần đầu |
| `MONGO_PORT` | `27017` | Port trên máy host (đổi nếu đang chạy MongoDB cục bộ) |

### Docker Compose

| Biến | Mặc định | Mô tả |
|---|---|---|
| `COMPOSE_PROJECT_NAME` | `myapp` | Prefix cho tên container, volume, network |

## Kết nối

### PostgreSQL

```bash
# Qua Docker Compose
docker compose exec postgres psql -U admin -d appdb

# Qua psql cục bộ (cần cài psql)
psql -h localhost -p 5432 -U admin -d appdb

# Connection string
postgresql://admin:secret123@localhost:5432/appdb
```

### MongoDB

```bash
# Qua Docker Compose
docker compose exec mongodb mongo -u admin -p secret123 --authenticationDatabase admin

# Connection string
mongodb://admin:secret123@localhost:27017/appdb?authSource=admin
```

## Quản lý

```bash
# Khởi động
docker compose up -d

# Dừng (giữ nguyên data)
docker compose down

# Xem log
docker compose logs -f
docker compose logs -f postgres
docker compose logs -f mongodb

# Xem trạng thái và healthcheck
docker compose ps

# Khởi động lại một service
docker compose restart postgres
docker compose restart mongodb

# Dừng và XÓA toàn bộ data (không thể khôi phục)
docker compose down -v
```

## Giải thích kỹ thuật

### `restart: unless-stopped`
Container tự khởi động lại khi crash hoặc khi Docker daemon restart (ví dụ: sau khi reboot máy). Chỉ không restart khi bạn tự dừng bằng `docker compose stop`.

### `healthcheck`
Định kỳ kiểm tra service còn hoạt động không trước khi nhận kết nối:

| Tham số | Giá trị | Ý nghĩa |
|---|---|---|
| `interval` | `10s` | Kiểm tra mỗi 10 giây |
| `timeout` | `5s` | Chờ tối đa 5 giây mỗi lần |
| `retries` | `5` | Thất bại 5 lần liên tiếp → `unhealthy` |
| `start_period` | `10–15s` | Thời gian grace sau khi start, lỗi trong giai đoạn này không tính |

### Named Volumes
Data được lưu trong Docker-managed volumes, tồn tại độc lập với vòng đời container:

| Volume | Dữ liệu |
|---|---|
| `postgres_data` | Dữ liệu PostgreSQL (`/var/lib/postgresql/data`) |
| `mongo_data` | Dữ liệu MongoDB (`/data/db`) |
| `mongo_config` | Cấu hình MongoDB (`/data/configdb`) |

### Network
Hai service nằm trong network `db_network` riêng biệt, cô lập với các container khác. Các service trong cùng network gọi nhau qua tên service (`postgres`, `mongodb`) thay vì `localhost`.

## Lưu ý bảo mật

- Đổi `POSTGRES_PASSWORD` và `MONGO_INITDB_ROOT_PASSWORD` thành chuỗi mạnh hơn trước khi deploy lên bất kỳ môi trường nào ngoài local.
- File `.env` đã được thêm vào `.gitignore` — **không xóa dòng này**.
- Không expose port ra ngoài internet (không bind `0.0.0.0` trên production).
