# Cross-Platform Remote System Management & Monitoring Suite

> Đồ án môn **Mạng Máy Tính (Computer Networks)** — Hệ thống quản trị và giám sát máy trạm từ xa qua mạng LAN sử dụng kiến trúc **Agent – Gateway – Web Dashboard** với kết nối **WebSocket Secure (WSS)** và **UDP LAN Discovery**.

---

## Kiến trúc hệ thống

```text
┌──────────────────────┐        HTTPS / WSS        ┌──────────────────────────┐
│    Web Dashboard     │ ◄───────────────────────► │     Gateway Server       │
│  (HTML / CSS / JS)   │                           │  (Node.js + TypeScript)  │
└──────────────────────┘                           │  • WSS + JWT Auth        │
                                                   │  • SQLite Activity Log   │
                                                   │  • UDP Discovery Listener│
                                                   └────────────▲─────────────┘
                                                                │
                                                  WSS + UDP Discovery (LAN)
                                                                │
                                                   ┌────────────▼─────────────┐
                                                   │   Cross-Platform Agent   │
                                                   │ (C++17 / Boost.Beast /   │
                                                   │        OpenSSL)          │
                                                   │ Windows • Linux • macOS  │
                                                   └──────────────────────────┘
```

### Các thành phần chính

1. **Agent (`Agent/`)** — Viết bằng **C++17** (Boost.Asio, Boost.Beast, OpenSSL, `nlohmann/json`), hỗ trợ build đa nền tảng trên **Windows**, **Linux** và **macOS** thông qua CMake. Tự động dò tìm Gateway trong mạng LAN qua UDP Discovery và duy trì kết nối WSS.
2. **Gateway (`Gateway/`)** — Server trung tâm viết bằng **Node.js + TypeScript**, chạy HTTPS/WSS (`ws`), xác thực người dùng bằng **JWT + bcrypt**, lưu lịch sử hoạt động & phân nhóm tag cho các Agent bằng **SQLite** (`better-sqlite3`), đồng thời phục vụ giao diện Web.
3. **Web Dashboard (`Gateway/Website/`)** — Giao diện web trực quan giúp quản lý danh sách Agent đang kết nối và gửi lệnh điều khiển theo thời gian thực.

---

## Tính năng chính

- **Tự động phát hiện trong LAN (UDP Discovery):** Agent tự tìm địa chỉ Gateway trong mạng nội bộ và tự động kết nối lại khi mất mạng.
- **Quản lý ứng dụng & tiến trình:** Liệt kê, khởi chạy và dừng ứng dụng (`LISTAPP`, `STARTAPP`, `STOPAPP`) cũng như tiến trình hệ thống (`LISTPROC`, `STARTPROC`, `STOPPROC`).
- **Giám sát màn hình & Webcam:** Chụp ảnh màn hình (`SCRSHOT`), quay màn hình (`SCR_RECORD`), chụp ảnh và quay video từ webcam (`CAMSHOT`, `CAM_RECORD`).
- **Quản lý & truyền tải tệp tin:** Duyệt danh sách tệp (`file_list`), tải lên/tải xuống theo từng mảnh (`file_upload`, `file_download`, `file_chunk`) có theo dõi tiến độ.
- **Thông tin hệ thống & điều khiển nguồn:** Xem cấu hình/trạng thái máy (`system_info`), tắt máy hoặc khởi động lại từ xa (`shutdown`, `restart`).
- **Quản trị trên Gateway:** Xác thực JWT, gắn tag phân loại Agent, ghi nhận lịch sử thao tác (`ActivityLogger`) và lưu tùy chọn người dùng.

---

## Cấu trúc thư mục

```text
Computer_Project_Network/
├── Agent/                  # Mã nguồn C++17 đa nền tảng (Client Agent)
│   ├── cmake/              # Cấu hình CMake theo từng HĐH (windows/linux/macos)
│   ├── config/             # Đọc cấu hình kết nối & token
│   ├── include/            # Header cho core, network, handlers, modules, utils
│   ├── src/                # Implementation cho Windows, Linux, macOS
│   ├── CMakeLists.txt
│   └── vcpkg.json
├── Gateway/                # Máy chủ trung tâm (TypeScript) & Web UI
│   ├── src/
│   │   ├── core/           # GatewayServer & Connection
│   │   ├── handlers/       # Xử lý Auth và định tuyến lệnh
│   │   ├── managers/       # AgentManager, ClientManager, DatabaseManager, ActivityLogger
│   │   ├── types/          # Định nghĩa Message & CommandType
│   │   └── utils/          # DiscoveryListener, TokenManager, Logger
│   ├── Website/            # Giao diện Web Dashboard (HTML/CSS/JS)
│   ├── .env.example        # Mẫu biến môi trường
│   ├── package.json
│   └── tsconfig.json
└── README.md
```

---

## Hướng dẫn cài đặt & chạy thử

### 1. Tạo chứng chỉ TLS tự ký (Self-signed Certificate)

Gateway sử dụng HTTPS/WSS nên cần cặp file `server.key` và `server.cert` (chạy lệnh sau trong thư mục `Gateway/` và copy `server.cert` sang `Agent/` nếu cần):

```bash
openssl req -x509 -newkey rsa:2048 -keyout server.key -out server.cert -days 365 -nodes -subj "/CN=localhost"
```

### 2. Chạy Gateway Server

```bash
cd Gateway
cp .env.example .env
# Chỉnh sửa AUTH_SECRET và JWT_SECRET trong file .env

npm install
npm run start
# Hoặc chạy chế độ phát triển có auto-reload:
npm run dev
```

Mặc định Gateway lắng nghe tại `https://localhost:8080` (và địa chỉ IP LAN tương ứng).

### 3. Build & chạy Agent (C++17)

#### Linux (Ubuntu/Debian)
```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake libboost-system-dev libboost-thread-dev libssl-dev nlohmann-json3-dev libx11-dev libxtst-dev pkg-config

cd Agent
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
./build/Agent
```

#### macOS (Homebrew)
```bash
brew install cmake boost openssl@3 nlohmann-json

cd Agent
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
./build/Agent
```

#### Windows (MSVC + vcpkg)
```powershell
# Đảm bảo đã cài vcpkg và thiết lập biến môi trường VCPKG_ROOT
cd Agent
cmake -B build -S .
cmake --build build --config Release
.\build\Release\Agent.exe
```

Có thể truyền trực tiếp IP/Port Gateway qua tham số dòng lệnh (`./Agent <GATEWAY_IP> <PORT>`) hoặc để Agent tự động dò tìm trong mạng LAN qua UDP Discovery.

---

## Lưu ý học thuật & bảo mật

Dự án này được xây dựng phục vụ **mục đích học tập và nghiên cứu môn Mạng Máy Tính** trong môi trường mạng cục bộ (LAN) được cấp phép. Không commit file `.env` hoặc khóa riêng tư (`*.key`, `*.cert`) lên kho mã nguồn công khai.
