# NDLab03: VLAN Trunking, Inter-VLAN & Static Routing (GreenMart Retail Network)

## Thông tin sinh viên
- **Họ và tên:** Khúc Nguyên Dương
- **MSSV:** 22110045
- **Môn học / Lớp thực hành:** Network Design (NDLab03)
- **Giảng viên hướng dẫn:** ThS. Trần Tuấn
- **Phần mềm mô phỏng:** Cisco Packet Tracer 9.0.1
- **Ngày nộp bài:** 17/12/2026

## Cấu trúc thư mục
```text
.
├── 22110045_KhucNguyenDuong_ND-Lab03.pdf   # Báo cáo thực hành (T01–T16, 15 Problem Solving, 25 Interview, Mini CLI)
├── 22110045_KhucNguyenDuong_ND-Lab03.pkt   # File mô phỏng Cisco Packet Tracer 9.0.1
├── README.md                               # Tổng quan bài thực hành
└── configs/                                # Cấu hình running-config của 5 thiết bị mạng
    ├── MLS1.txt
    ├── R1.txt
    ├── R2.txt
    ├── SW-A.txt
    └── SW-B.txt
```

## Tổng quan thiết kế mạng
Hệ thống gồm **13 thiết bị** (`2` Router Cisco 2911 `R1`, `R2`; `1` Switch Layer 3 Cisco 3560-24PS `MLS1`; `2` Switch Layer 2 Cisco 2960-24TT `SW-A`, `SW-B`; `8` máy trạm `PC-PT`):
- **802.1Q Trunking:** Native VLAN `999` trên mọi đường trunk, giới hạn danh sách `allowed vlan` và tắt DTP (`switchport nonegotiate`).
- **Inter-VLAN Routing tại HQ:** Sử dụng SVI (`Vlan10`, `Vlan20`, `Vlan30`, `Vlan99`) trên `MLS1` (`ip routing`).
- **Inter-VLAN Routing tại Branch:** Sử dụng Router-on-a-Stick trên `R2` (`G0/0.110`, `G0/0.120`, `G0/0.199`, `G0/0.999 native`).
- **Quản trị từ xa Switch:** `SW-A` SVI `Vlan99` (`10.10.99.11/24`, GW `10.10.99.1`) và `SW-B` SVI `Vlan199` (`10.20.199.11/24`, GW `10.20.199.1`).

## Quy hoạch VLAN & Địa chỉ mạng

| Segment | VLAN | Network / Prefix | Gateway | Vị trí |
| :--- | :---: | :--- | :--- | :--- |
| SALES | 10 | `10.10.10.0/24` | `10.10.10.1` | HQ (`MLS1 Vlan10`) |
| WAREHOUSE | 20 | `10.10.20.0/24` | `10.10.20.1` | HQ (`MLS1 Vlan20`) |
| OFFICE | 30 | `10.10.30.0/24` | `10.10.30.1` | HQ (`MLS1 Vlan30`) |
| MANAGEMENT | 99 | `10.10.99.0/24` | `10.10.99.1` | HQ (`MLS1 Vlan99`) |
| BR-SALES | 110 | `10.20.110.0/24` | `10.20.110.1` | Branch (`R2 G0/0.110`) |
| BR-CASHIER | 120 | `10.20.120.0/24` | `10.20.120.1` | Branch (`R2 G0/0.120`) |
| BR-MGMT | 199 | `10.20.199.0/24` | `10.20.199.1` | Branch (`R2 G0/0.199`) |
| NATIVE | 999 | — | — | Native VLAN mọi trunk |
| LINK MLS1–R1 | — | `172.31.0.0/30` | — | `MLS1 G0/1` (`.1`) ↔ `R1 G0/0` (`.2`) |
| WAN chính | — | `172.31.0.4/30` | — | `R1 G0/1` (`.5`) ↔ `R2 G0/1` (`.6`) |
| WAN dự phòng | — | `172.31.0.8/30` | — | `R1 G0/2` (`.9`) ↔ `R2 G0/2` (`.10`) |

## Định tuyến tĩnh & Dự phòng (Failover)
- **MLS1 (Default Route):** `0.0.0.0/0` via `172.31.0.2`.
- **R1 (Summary & Floating Static Route):**
  - `10.10.0.0/16` via `172.31.0.1` (AD = 1)
  - `10.20.0.0/16` via `172.31.0.6` (AD = 1, WAN chính)
  - `10.20.0.0/16` via `172.31.0.10` (AD = 10, WAN dự phòng)
- **R2 (Summary & Floating Static Route):**
  - `10.10.0.0/16` via `172.31.0.5` (AD = 1, WAN chính)
  - `10.10.0.0/16` via `172.31.0.9` (AD = 10, WAN dự phòng)

## Kết quả kiểm thử
- Toàn bộ 16 kịch bản kiểm thử (`T01` – `T16`) đạt trạng thái **PASS**: giao tiếp cùng VLAN (`TTL=128`), khác VLAN nội site (`TTL=127`), liên site HQ ↔ Branch (`TTL=125`), quản trị từ xa hai chiều (`SW-A`, `SW-B`), gắn thẻ 802.1Q (`0x006e` = 110 / `0x0078` = 120) và tự động chuyển mạch Failover / Recovery qua đường WAN dự phòng (`172.31.0.8/30`) khi tắt/bật lại `R1 G0/1`.
- Đã kiểm tra và lưu file `.pkt` ở trạng thái hoạt động bình thường (`R1 G0/1` `up/up`).
