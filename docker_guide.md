# Hướng Dẫn Sử Dụng & Kiến Trúc Docker Dự Án Laravel

---

## 1. Tổng Quan Kiến Trúc Docker

Dự án sử dụng cơ chế **Multi-stage Build** kết hợp với **Docker Compose Overrides** để phân tách rõ ràng giữa môi trường `Production` và `Development`.

### Các file Compose:
| File | Mục đích |
|---|---|
| `docker-composer.yml` | **Base / Production** – Định nghĩa toàn bộ services: App, Nginx, MySQL, Redis, Queue, Scheduler |
| `docker-composer.dev.yml` | **Development** – Override: mount source, bật Xdebug, thêm phpMyAdmin, Mailpit, Redis Commander |
| `docker-composer.prod.yml` | **Production** – Override: log rotation, pull image từ registry, rolling update config |

---

## 2. Chi Tiết Thư Mục `docker/`

### 2.1. `docker/php/`

| File | Mô tả |
|---|---|
| `Dockerfile` | Multi-stage build (6 stage) |
| `php.ini` | Cấu hình PHP runtime |
| `opcache.ini` | ✅ Cấu hình OPcache (đã bổ sung) |
| `supervisord.conf` | ✅ Giải thích lý do không dùng (đã ghi chú rõ) |

**Các stage trong `Dockerfile`:**
1. **`vendor`** — Tải PHP packages qua Composer.
2. **`frontend`** — Cài Node.js và build assets (Vite).
3. **`production`** — Image cuối, chỉ copy những gì cần thiết. Cài PHP Extensions.
4. **`development`** — Kế thừa `production`, thêm Xdebug, Git, Node.js.
5. **`queue`** — Chạy `php artisan queue:work`.
6. **`scheduler`** — Chạy Cron job `php artisan schedule:run`.

**Tại sao KHÔNG dùng Supervisord?**  
Kiến trúc hiện tại đúng chuẩn **12-factor app**: mỗi process chạy trong 1 container riêng. Supervisord chỉ cần khi muốn gộp tất cả vào 1 container duy nhất.

### 2.2. `docker/nginx/`
- **`nginx.conf`** — Cấu hình Nginx global (workers, timeout, client max body size 100MB, ẩn version server).
- **`default.conf`** — Virtual Host cho Laravel. Đã có Security Headers, Gzip, Static file cache 1 năm, health endpoint `/health`, chặn truy cập file ẩn.

### 2.3. `docker/mysql/`
- **`my.cnf`** — Tùy chỉnh MySQL: Bộ nhớ InnoDB 256MB, log query chậm (>2s), Binary Log cho replication.

---

## 3. OPcache (Đã Cải Thiện)

`docker/php/opcache.ini` đã được bổ sung đầy đủ cấu hình tối ưu cho Production:
- **`validate_timestamps = 0`**: Tắt kiểm tra file thay đổi → tăng tốc tối đa.
- **`memory_consumption = 256`**: 256MB cho cache bytecode.
- **`max_accelerated_files = 20000`**: Đủ lớn cho dự án Laravel đầy đủ.

> [!WARNING]
> Vì `validate_timestamps = 0`, sau mỗi lần **deploy code mới**, bạn phải chạy lệnh clear cache:
> ```bash
> docker compose exec app php artisan opcache:clear
> # Hoặc restart container app:
> docker compose restart app
> ```
> Workflow CI/CD bên dưới đã xử lý điều này tự động.

---

## 4. Hướng Dẫn Chạy Môi Trường

### 4.1. Development / Local

```bash
# Lần đầu hoặc khi thay đổi Dockerfile: Thêm --build
docker compose -f docker-composer.yml -f docker-composer.dev.yml up -d --build

# Các lần tiếp theo
docker compose -f docker-composer.yml -f docker-composer.dev.yml up -d

# Xem logs real-time
docker compose logs -f app

# Dừng
docker compose -f docker-composer.yml -f docker-composer.dev.yml down
```

> [!TIP]
> Thêm vào file `.env` để không cần gõ lại `-f` mỗi lần:
> ```env
> COMPOSE_FILE=docker-composer.yml:docker-composer.dev.yml
> ```
> Sau đó chỉ cần gõ `docker compose up -d`.

**Các công cụ có ở Development:**
| Service | URL | Mục đích |
|---|---|---|
| App | http://localhost:8000 | Laravel App |
| phpMyAdmin | http://localhost:8080 | Quản lý MySQL GUI |
| Mailpit | http://localhost:8025 | Bắt email test |
| Redis Commander | http://localhost:8081 | Quản lý Redis GUI |
| MySQL | localhost:3307 | Kết nối DB tool ngoài (TablePlus, DBeaver) |

### 4.2. Chạy Lệnh Artisan / Composer

```bash
# Vào shell container
docker compose exec app bash

# Artisan
docker compose exec app php artisan migrate
docker compose exec app php artisan make:model Post --all

# Composer
docker compose exec app composer install

# Pest (chạy test)
docker compose exec app php artisan test --compact
```

---

## 5. Tự Động Deploy Sau Khi Push Docker Image (CI/CD)

### Tổng quan quy trình

**Câu trả lời ngắn gọn: CÓ, có thể hoàn toàn tự động.**

Luồng hoạt động sau khi bạn merge code vào nhánh `main`:

```
Push to GitHub (main)
      │
      ▼
GitHub Actions CI/CD bắt đầu chạy
      │
      ├─── [Job 1] Run Tests (Pest)
      │         Nếu fail → dừng, không deploy
      │
      ├─── [Job 2] Build Docker Image (Multi-stage)
      │            Push lên Docker Hub với tag :latest và :sha-abc1234
      │
      └─── [Job 3] Deploy Production (chỉ nhánh main)
                   SSH vào server
                   → docker pull (lấy image mới)
                   → php artisan migrate --force
                   → docker compose up -d (rolling restart)
                   → docker image prune (dọn image cũ)
```

### Cấu hình Secrets trên GitHub

Vào **GitHub Repo → Settings → Secrets and variables → Actions**, thêm các secret:

| Secret | Giá trị |
|---|---|
| `DOCKER_USERNAME` | Username Docker Hub của bạn |
| `DOCKER_TOKEN` | Access Token Docker Hub (tạo tại hub.docker.com/settings/security) |
| `SERVER_HOST` | IP hoặc domain server production |
| `SERVER_USER` | User SSH (vd: `ubuntu`, `deploy`) |
| `SERVER_SSH_KEY` | Nội dung private key SSH (`~/.ssh/id_rsa`) |
| `SERVER_PORT` | Port SSH (mặc định 22) |

### File Workflow đã tạo

[`.github/workflows/deploy.yml`](file:///d:/laragon/www/laravel/.github/workflows/deploy.yml) — Bao gồm 3 jobs:
1. **Test**: Chạy toàn bộ Pest test trước khi build.
2. **Build & Push**: Build image production và push lên Docker Hub.
3. **Deploy**: SSH vào server, pull image mới, migrate, rolling restart.

> [!IMPORTANT]
> **Cần làm 1 lần trên server production:**
> ```bash
> # Clone project lên server (chỉ cần lần đầu)
> git clone https://github.com/your-org/laravel-app /var/www/laravel
>
> # Tạo .env trên server (copy từ .env.example, điền đủ thông tin)
> cp .env.example .env
> nano .env
>
> # Lần deploy đầu tiên: build image và khởi động
> docker compose -f docker-composer.yml -f docker-composer.prod.yml up -d --build
> ```
> Từ lần 2 trở đi, CI/CD sẽ làm tất cả tự động.

### Tại Sao Không Dùng Docker Hub Webhook?

Docker Hub có tính năng **Webhooks** nhưng hạn chế:
- Chỉ gửi HTTP POST đến URL bạn cung cấp, không tự SSH vào server.
- Bạn phải tự viết một webhook server trên production để nhận và xử lý.

→ **GitHub Actions** là lựa chọn tốt hơn vì tích hợp trực tiếp, có log rõ ràng, dễ quản lý, và hỗ trợ điều kiện (chỉ deploy nhánh `main`, cần test pass trước...).

---

## 6. Tóm Tắt Các File Đã Thay Đổi / Tạo Mới

| File | Trạng thái | Nội dung |
|---|---|---|
| `docker/php/opcache.ini` | ✅ Bổ sung | Cấu hình OPcache tối ưu Production |
| `docker/php/supervisord.conf` | ✅ Bổ sung | Giải thích + config tham khảo (commented out) |
| `docker-composer.prod.yml` | ✅ Bổ sung | Log rotation, pull từ registry, rolling update |
| `.github/workflows/deploy.yml` | 🆕 Tạo mới | CI/CD: Test → Build → Push → Deploy Production |
