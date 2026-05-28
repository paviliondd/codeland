# 🎯 CodeLand.io - Hệ Thống Luyện Tập Lập Trình Trực Tuyến (Online Coding Platform)

<p align="center">
  <img src="https://img.shields.io/badge/React-19.1.0-blue?style=for-the-badge&logo=react" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-5.8.3-blue?style=for-the-badge&logo=typescript" alt="TypeScript 5" />
  <img src="https://img.shields.io/badge/Flask-3.1.1-green?style=for-the-badge&logo=flask" alt="Flask 3" />
  <img src="https://img.shields.io/badge/PostgreSQL-15-blue?style=for-the-badge&logo=postgresql" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Docker-Compose-blue?style=for-the-badge&logo=docker" alt="Docker Compose" />
  <img src="https://img.shields.io/badge/AWS-CloudFormation-orange?style=for-the-badge&logo=amazon-aws" alt="AWS CloudFormation" />
</p>

---

## 📖 Giới Thiệu Chung

**CodeLand.io** là một nền tảng học tập và luyện tập lập trình trực tuyến tương tác cao (Interactive Online Coding Platform), được lấy cảm hứng từ các nền tảng giải quyết thuật toán hàng đầu thế giới như LeetCode và Codeforces. 

Dự án được thiết kế và phát triển theo chuẩn kiến trúc hướng dịch vụ hiện đại (**Service-Oriented Architecture - SOA**), phân tách rõ ràng giữa giao diện người dùng tối ưu trải nghiệm (Frontend SPA), hệ thống nghiệp vụ bền bỉ (Backend API) và giải pháp quản lý tài nguyên tự động hóa hoàn toàn trên đám mây (Infrastructure as Code - IaC).

---

## 🗺️ Mục Lục
- [🏗️ Kiến Trúc Hệ Thống Tổng Thể](#️-kiến-trúc-hệ-thống-tổng-thể)
  - [1. Kiến Trúc Môi Trường Production (AWS Cloud)](#1-kiến-trúc-môi-trường-production-aws-cloud)
  - [2. Môi Trường Phát Triển Cục Bộ (Local Development)](#2-môi-trường-phát-triển-cục-bộ-local-development)
- [📁 Cấu Trúc Thư Mục Dự Án (Monorepo Workspace)](#-cấu-trúc-thư-mục-dự-án-monorepo-workspace)
- [⚙️ Phân Tích Kỹ Thuật Chi Tiết Các Phân Hệ](#️-phân-tích-kỹ-thuật-chi-tiết-các-phân-hệ)
  - [1. Phân Hệ Frontend (`soa-project-frontend`)](#1-phân-hệ-frontend-soa-project-frontend)
  - [2. Phân Hệ Backend (`soa-project-backend`)](#2-phân-hệ-backend-soa-project-backend)
  - [3. Phân Hệ Hạ Tầng (`soa-project-infra`)](#3-phân-hệ-hạ-tầng-soa-project-infra)
- [🚀 Hướng Dẫn Cài Đặt & Khởi Chạy Nhanh (Local Quickstart)](#-hướng-dẫn-cài-đặt--khởi-chạy-nhanh-local-quickstart)
  - [Bước 1: Khởi chạy Backend và Database (Docker)](#bước-1-khởi-chạy-backend-và-database-docker)
  - [Bước 2: Khởi chạy React Frontend](#bước-2-khởi-chạy-react-frontend)
- [🧪 Hướng Dẫn Chạy Kiểm Thử (Testing Guide)](#-hướng-dẫn-chạy-kiểm-thử-testing-guide)
- [🔒 Hướng Dẫn Vận Hành & Bảo Trì](#-hướng-dẫn-vận-hành--bảo-trì)
  - [1. Database Migrations (Thay đổi Schema)](#1-database-migrations-thay-đổi-schema)
  - [2. Dọn dẹp tài nguyên Docker](#2-dọn-dẹp-tài-nguyên-docker)
- [🔧 Xử Lý Sự Cố Thường Gặp (Troubleshooting)](#-xử-lý-sự-cố-thường-gặp-troubleshooting)

---

## 🏗️ Kiến Trúc Hệ Thống Tổng Thể

### 1. Kiến Trúc Môi Trường Production (AWS Cloud)

Được thiết kế theo tiêu chuẩn bảo mật đa lớp doanh nghiệp (**Enterprise Three-Tier Architecture**), cô lập hoàn toàn tài nguyên dữ liệu và ứng dụng trong các phân vùng mạng an toàn:

```mermaid
graph TD
    User([Người dùng / Học viên]) -->|HTTPS| Frontend[React Frontend <br/> AWS Amplify]
    User -->|SSM Session Manager| Bastion[Bastion Host <br/> Public Subnet]
    Bastion -->|Port 5432| DB[(PostgreSQL Database <br/> RDS Private DB Subnet)]
    Frontend -->|API Requests| ALB[Application Load Balancer]
    ALB -->|Forward Port 5001| ECS[ECS Fargate Tasks <br/> Flask API - Private App Subnet]
    ECS -->|Đọc/Ghi dữ liệu| DB
    ECS -->|Đọc tham số cấu hình| SSM[SSM Parameter Store]
    ECS -->|Tải ảnh & URL tạm thời| S3[(Amazon S3 Bucket)]
```

*   **Tầng Mạng Công Cộng (Public Subnet):** Chứa Application Load Balancer (ALB) để tiếp nhận và phân phối lưu lượng truy cập, cùng Bastion Host đóng vai trò là cổng trung chuyển hành chính bảo mật.
*   **Tầng Ứng Dụng Riêng Tư (Private App Subnet):** Chứa các tác vụ xử lý mã nguồn Python chạy trên dịch vụ serverless **AWS ECS Fargate**, hoàn toàn cô lập với Internet công cộng.
*   **Tầng Cơ Sở Dữ Liệu Riêng Tư (Private DB Subnet):** Chứa cơ sở dữ liệu quan hệ **Amazon RDS PostgreSQL**, chỉ chấp nhận các kết nối nội bộ từ tầng ứng dụng và Bastion Host.

### 2. Môi Trường Phát Triển Cục Bộ (Local Development)

Để tối ưu hóa hiệu năng phát triển và đảm bảo tính nhất quán của môi trường trên máy tính của lập trình viên, dự án được đóng gói bằng **Docker Compose**:

```mermaid
graph TD
    Dev([Nhà phát triển]) -->|Cổng 5173| Vite[Vite Dev Server <br/> React Frontend]
    Dev -->|Cổng 5001| DockerCompose[Docker Compose]
    Vite -->|Local API Requests| DockerCompose
    subgraph Docker Containers
        DockerCompose -->|Cổng 5001| Flask[Flask Backend Container]
        DockerCompose -->|Cổng 5435| Postgres[PostgreSQL DB Container]
        Flask -->|SQLAlchemy| Postgres
    end
```

---

## 📁 Cấu Trúc Thư Mục Dự Án (Monorepo Workspace)

Thư mục workspace được phân bổ mạch lạc thành 3 phân hệ độc lập:

```
project1/
├── soa-project-frontend/     # 💻 Ứng dụng Frontend (React, TypeScript, Chakra UI v3)
│   ├── src/                  # Mã nguồn ứng dụng (components, pages, services, types)
│   ├── public/               # Tài nguyên tĩnh
│   ├── package.json          # Quản lý thư viện phụ thuộc Frontend
│   └── vite.config.ts        # Cấu hình Vite dev server
├── soa-project-backend/      # ⚙️ Ứng dụng Backend API & Engine chạy code (Flask, PostgreSQL, Docker)
│   ├── backend/              # Thư mục chính chứa mã nguồn Python
│   │   ├── project/          # Modules ứng dụng (api, database, models, logger, tests)
│   │   ├── manage.py         # Điểm khởi chạy CLI (db upgrade, seed_db, recreate_db)
│   │   └── requirements.txt  # Quản lý thư viện phụ thuộc Python
│   └── docker-compose-dev.yml# Cấu hình container local dev (Flask + Postgres)
└── soa-project-infra/        # ☁️ Kịch bản CloudFormation IaC và kịch bản deploy hệ thống
    ├── final/
    │   ├── cfn-template/     # Các template CloudFormation (VPC, Security Groups, Fargate, Bastion)
    │   └── sql-hepper.sql    # Tập lệnh hỗ trợ truy vấn cơ sở dữ liệu
    └── project1/             # Sao lưu các phiên bản hạ tầng bổ trợ
```

---

## ⚙️ Phân Tích Kỹ Thuật Chi Tiết Các Phân Hệ

### 1. Phân Hệ Frontend (`soa-project-frontend`)

Được xây dựng như một Ứng dụng Trang Đơn (**Single Page Application - SPA**) cực kỳ hiện đại với trải nghiệm mượt mà, thời gian phản hồi nhanh và kiểu dữ liệu kiểm soát chặt chẽ.

*   **Thông số kỹ thuật:**
    *   **React 19.1.0+** & **TypeScript 5.8.3+** sử dụng **Vite 7** làm công cụ đóng gói siêu tốc.
    *   **Chakra UI v3:** Thư viện giao diện dựa trên hệ thống Design Tokens nhất quán, hỗ trợ tự động Dark/Light mode và tương thích hoàn hảo trên các thiết bị di động (Responsive).
    *   **TanStack Query (React Query) v5:** Cơ chế quản lý trạng thái máy chủ tiên tiến nhất, đảm bảo tối ưu hóa băng thông bằng cách tự động lưu bộ nhớ đệm (Caching) và đồng bộ ngầm dữ liệu.
    *   **TanStack Router:** Giải pháp điều hướng kiểu dữ liệu an toàn (Type-safe), đảm bảo không bao giờ xảy ra lỗi truy cập sai URL trong lúc phát triển.
    *   **Monaco Editor (React Monaco):** Trình soạn thảo mã nguồn tích hợp có đầy đủ tính năng tô sáng cú pháp (Syntax highlighting), tự động lùi dòng và gợi ý thông minh, mang lại trải nghiệm lập trình Python giống hệt trên VS Code.

*   **Các trang và chức năng chính:**
    *   `Dashboard`: Biểu đồ trực quan hóa số lượng bài tập lập trình đã hoàn thành phân loại theo độ khó (Dễ, Trung bình, Khó).
    *   `Exercise Detail`: Giao diện làm bài tập chia đôi màn hình: bên trái hiển thị đề bài, yêu cầu đầu vào/đầu ra và các testcase ví dụ; bên phải là Monaco Editor và bảng điều khiển chạy thử mã nguồn trực tiếp.
    *   `Exercise & User Management (Admin Only)`: Các công cụ CRUD toàn diện dành riêng cho quản trị viên nhằm tạo mới/chỉnh sửa bài tập, cấu hình bộ kiểm thử động, xem chi tiết và phân quyền/khóa tài khoản người dùng.

### 2. Phân Hệ Backend (`soa-project-backend`)

Đảm nhận xử lý logic cốt lõi của hệ thống, điều phối quyền truy cập an toàn và sở hữu **Phân hệ biên dịch mã nguồn độc lập**.

*   **Thông số kỹ thuật:**
    *   **Flask 3.1.1** gọn nhẹ, tối ưu tài nguyên phần cứng.
    *   **SQLAlchemy 2.0 & Flask-SQLAlchemy 3.1:** Bộ công cụ ORM tiên tiến giúp tương tác với PostgreSQL thông qua các đối tượng Python, ngăn ngừa lỗi SQL Injection.
    *   **PyJWT & Flask-Bcrypt:** Cơ chế băm mật khẩu bảo mật tuyệt đối kết hợp xác thực qua JWT không trạng thái (Stateless token authentication).
    *   **Boto3 (AWS SDK):** Tương tác với kho lưu trữ Amazon S3 để quản lý tải lên hình ảnh đại diện cá nhân và sinh URL tải ảnh tạm thời (Presigned URL) có thời gian hết hạn bảo mật.

*   **Cơ chế đánh giá mã nguồn (Python Code Evaluation Engine):**
    Phân hệ này nằm tại API Endpoint `/exercises/validate_code`. Khi học viên ấn nút "Nộp bài" (Submit), luồng xử lý diễn ra như sau:
    1.  **Nhận mã nguồn:** API nhận về chuỗi chứa mã Python (`answer`) cùng mã nhận diện bài tập (`exercise_id`).
    2.  **Khởi tạo Namespace Cô Lập:** Tạo một dictionary trống đóng vai trò là không gian tên (`namespace = {}`).
    3.  **Tải Hàm Trực Tiếp (Compilation):**
        ```python
        exec(answer, namespace)
        ```
        Lệnh này thực thi chuỗi code của người dùng trong môi trường cục bộ riêng biệt, nạp định nghĩa hàm của họ vào trong `namespace`. Nếu có lỗi cú pháp, hệ thống sẽ bắt ngoại lệ và phản hồi lỗi biên dịch ngay lập tức.
    4.  **Đánh giá Test Cases (Evaluation):**
        Với mỗi bộ kiểm thử được lấy ra từ Database (ví dụ: `test = "sum(2, 3)"` và `solution = "5"`):
        ```python
        res = eval(test, namespace)
        ```
        Hệ thống gọi hàm của học viên bằng tham số của testcase trong không gian tên đã thiết lập, thu về giá trị thực tế trả ra và so sánh `str(res) == solution`.
    5.  **Phản hồi báo cáo:** Trả về một mảng boolean trạng thái đạt/không đạt của từng testcase, đầu ra thực tế (`user_results`) và kết luận chung `all_correct`.

### 3. Phân Hệ Hạ Tầng (`soa-project-infra`)

Kiến trúc hạ tầng dưới dạng mã nguồn (**Infrastructure as Code - IaC**) được module hóa chặt chẽ giúp triển khai tự động chỉ với một vài câu lệnh trên AWS CloudFormation:

*   **Hệ thống các kịch bản mẫu triển khai (`cfn-template`):**
    *   `1. d-soa-network.yaml`: Khởi tạo VPC xương sống, phân chia 6 Subnet thuộc 2 Availability Zone khác nhau, liên kết Internet Gateway cho vùng công cộng, NAT Gateways cho các vùng riêng tư và thiết lập Gateway Endpoint để kết nối trực tiếp S3 với tốc độ tối đa không qua internet.
    *   `2. d-soa-security-groups.yaml`: Định nghĩa các nhóm bảo mật (Security Groups) như những tường lửa thông minh bảo vệ tài nguyên ứng dụng, chặn đứng mọi kết nối bất hợp pháp từ ngoài vào Database hay ECS Tasks.
    *   `3. d-soa-parameter.yaml`: Lưu trữ cấu hình nhạy cảm (Chuỗi kết nối DB, JWT Secret Key) vào AWS Systems Manager Parameter Store.
    *   `4. d-soa-compute.yaml`: Khởi tạo dịch vụ điều phối container ECS Fargate Cluster, tự động mở rộng theo nhu cầu, kết hợp Application Load Balancer để tiếp nhận truy cập HTTPS.
    *   `5. d-soa-bastion.yaml`: Thiết lập máy chủ trung chuyển (Bastion Host) nằm ở vùng Public Subnet, cấu hình để quản trị viên truy cập an toàn bằng **AWS Systems Manager Session Manager** mà không cần mở cổng 22 (SSH).

---

## 🚀 Hướng Dẫn Cài Đặt & Khởi Chạy Nhanh (Local Quickstart)

> [!IMPORTANT]
> Trước khi bắt đầu, hãy đảm bảo máy tính của bạn đã được cài đặt sẵn:
> - **Docker** và **Docker Compose**
> - **Node.js (LTS version 20 hoặc mới hơn)** & **npm**

### Bước 1: Khởi chạy Backend và Database (Docker)

1.  Mở terminal và di chuyển vào thư mục dự án Backend:
    ```bash
    cd soa-project-backend
    ```
2.  Tiến hành build Docker Image và khởi chạy các dịch vụ chạy ngầm:
    ```bash
    docker-compose -f docker-compose-dev.yml up -d --build
    ```
3.  Áp dụng cấu trúc bảng cơ sở dữ liệu (Database Migrations):
    ```bash
    docker-compose -f docker-compose-dev.yml exec backend python manage.py db upgrade
    ```
4.  Nạp dữ liệu mẫu (Seed 45+ bài tập thuật toán phong phú cùng các tài khoản thử nghiệm):
    ```bash
    docker-compose -f docker-compose-dev.yml exec backend python manage.py seed_db
    ```

> [!TIP]
> **Thông tin các tài khoản đăng nhập mẫu sau khi Seed dữ liệu thành công:**
> *   **Tài khoản Thành viên thường (User):**
>     *   *Email/Username:* `longmentor@cloudmentorpro.com` hoặc `longns`
>     *   *Mật khẩu:* `verysecure`
> *   **Tài khoản Quản trị viên (Admin):**
>     *   *Email/Username:* `admin1@a.c` hoặc `admnin1`
>     *   *Mật khẩu:* `123456`

### Bước 2: Khởi chạy React Frontend

1.  Mở một cửa sổ terminal mới và di chuyển vào thư mục Frontend:
    ```bash
    cd soa-project-frontend
    ```
2.  Cài đặt các gói thư viện phụ thuộc:
    ```bash
    npm install
    ```
3.  Khởi tạo tệp cấu hình môi trường phát triển:
    ```bash
    cp .env.example .env
    ```
    *Mặc định, tệp `.env` sẽ trỏ URL API đến máy local:*
    `VITE_API_URL=http://localhost:5001`
4.  Khởi chạy máy chủ phát triển cục bộ (Vite Dev Server):
    ```bash
    npm run dev
    ```
5.  Mở trình duyệt và truy cập: **`http://localhost:5173`**

---

## 🧪 Hướng Dẫn Chạy Kiểm Thử (Testing Guide)

Hệ thống được trang bị sẵn các bộ kiểm thử tự động (Unit / Integration Tests) ở cả hai đầu Frontend và Backend để đảm bảo tính ổn định của mã nguồn.

### Kiểm thử Backend (PyTest)
Mã kiểm thử backend được đóng gói sẵn trong môi trường container. Để khởi chạy kiểm thử:
```bash
# Di chuyển đến thư mục backend
cd soa-project-backend

# Thực thi pytest bên trong container backend đang chạy
docker-compose -f docker-compose-dev.yml exec backend pytest project/tests
```

### Kiểm thử Frontend (Vitest)
Thực thi kiểm thử các component và hook của React ngay trên môi trường local:
```bash
# Di chuyển đến thư mục frontend
cd soa-project-frontend

# Chạy toàn bộ test suite
npm run test

# Chạy test trong chế độ theo dõi thay đổi (Watch mode)
npm run test:watch
```

---

## 🔒 Hướng Dẫn Vận Hành & Bảo Trì

### 1. Database Migrations (Thay đổi Schema)

Khi bạn tiến hành chỉnh sửa hoặc bổ sung bất kỳ trường dữ liệu nào trong tệp định nghĩa mô hình cơ sở dữ liệu `soa-project-backend/backend/project/api/models.py`:

1.  Tạo tự động tập lệnh mô tả sự thay đổi cấu trúc DB:
    ```bash
    docker-compose -f docker-compose-dev.yml exec backend python manage.py db migrate -m "Mo ta ngan gon ve thay doi"
    ```
2.  Kiểm tra tệp tin script vừa được sinh ra trong thư mục `backend/migrations/versions/`.
3.  Áp dụng trực tiếp sự thay đổi cấu trúc này vào PostgreSQL database:
    ```bash
    docker-compose -f docker-compose-dev.yml exec backend python manage.py db upgrade
    ```

### 2. Dọn dẹp tài nguyên Docker

Khi muốn tạm dừng hoặc dọn sạch môi trường Docker chạy local:
```bash
# Tạm dừng và xóa bỏ toàn bộ container và mạng (network) nội bộ
docker-compose -f docker-compose-dev.yml down

# Dọn dẹp sạch sẽ container cùng toàn bộ dữ liệu database lưu ở Docker Volume
docker-compose -f docker-compose-dev.yml down -v

# Xóa bỏ triệt để container, volumes, networks và các docker images đã build
docker-compose -f docker-compose-dev.yml down -v --rmi all
```

---

## 🔧 Xử Lý Sự Cố Thường Gặp (Troubleshooting)

### 1. Lỗi không kết nối được Database Postgres ở môi trường Local
*   **Triệu chứng:** Container backend báo lỗi `psycopg2.OperationalError: connection to server at "db" failed`.
*   **Giải pháp:** Đảm bảo rằng cổng `5435` trên máy host của bạn không bị chiếm dụng bởi một phiên bản PostgreSQL cài đặt trực tiếp khác. Bạn cũng có thể kiểm tra trạng thái hoạt động của container DB qua lệnh `docker-compose -f docker-compose-dev.yml ps`.

### 2. Lỗi CORS (Cross-Origin Resource Sharing) trên Frontend
*   **Triệu chứng:** Bảng điều khiển trình duyệt (Console DevTools) báo lỗi chặn CORS khi gọi API.
*   **Giải pháp:** Kiểm tra cấu hình `flask_cors` trong tệp Backend `project/__init__.py` và đảm bảo biến môi trường `VITE_API_URL` trong tệp `.env` của Frontend khớp chính xác với cổng và địa chỉ chạy của API Backend (`http://localhost:5001`).

### 3. Lỗi không thể đồng bộ hóa Schema khi chạy `db upgrade`
*   **Triệu chứng:** Flask-Migrate báo lỗi xung đột phiên bản (revision conflict) hoặc bảng đã tồn tại.
*   **Giải pháp:** Chạy lệnh reset cơ sở dữ liệu mẫu về trạng thái ban đầu:
    ```bash
    docker-compose -f docker-compose-dev.yml exec backend python manage.py recreate_db
    docker-compose -f docker-compose-dev.yml exec backend python manage.py db upgrade
    docker-compose -f docker-compose-dev.yml exec backend python manage.py seed_db
    ```

---

<p align="center">
  <b>🌟 Chúc bạn có những trải nghiệm lập trình và vận hành tuyệt vời cùng CodeLand.io! 🌟</b>
</p>
