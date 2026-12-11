# PHÂN CÔNG CÔNG VIỆC — ĐỒ ÁN 3: TỰ ĐỘNG HÓA MẠNG TRÊN NỀN CONTAINER (CSC11004)

> 📅 **Thời gian thực hiện:** 11/12/2026 → **Deadline nộp bài: 25/12/2026** (chi tiết mốc ở [mục 5](#5-tiến-độ--deadline-nộp-bài-thứ-sáu-25122026))

## 1. Thông tin nhóm

| STT | MSSV | Họ và tên | Vai trò chính |
|:---:|:---:|---|---|
| 1 | 24120038 | Nguyễn Phú Đạt | **Hạ tầng container** (Phần A) + thử nghiệm D1 + README |
| 2 | 24120070 | Vương Hữu Khang | **Nhóm trưởng** – Cấu hình tự động (Phần B) + `backup.py` + thử nghiệm D2 + tổng hợp báo cáo |
| 3 | 24120147 | Văn Duy Thường | **Kiểm tra & xác minh** (Phần C) + thử nghiệm D3 + so sánh D1/D3 |

### Mã nhóm

```
K = 0038 + 0070 + 0147 = 255  →  K = 0255  →  X = 2, Y = 55
```

| Tham số | Giá trị |
|---|---|
| Tên project Compose | `da3-0255` |
| Hostname router | `R1-0255`, `R2-0255`, `R3-0255` |
| Tên container (Compose tự sinh) | `da3-0255-r1-1`, `da3-0255-r2-1`, `da3-0255-r3-1`, ... |
| Tên mạng (Compose tự sinh) | `da3-0255_mgmt`, `da3-0255_l12`, `da3-0255_l13`, ... |
| Tên file nộp | `DA3-0255-24120038-24120070-24120147.zip` |
| Trang web srv3 | phải có dòng **“Nhóm 0255”** |

> ⚠️ **Quy định chống sao chép:** mọi địa chỉ, tên project, hostname **phải khớp K = 0255**. Sai là 0 điểm phần đó. Ai viết code/compose đều phải đối chiếu bảng dưới đây.

## 2. Bảng địa chỉ của nhóm (đã thay số)

| Mạng Docker | Subnet | Địa chỉ trong mạng |
|---|---|---|
| `mgmt` | `172.20.55.0/24` | netauto `.10`, R1 `.11`, R2 `.12`, R3 `.13`, gateway `.254` |
| `l12` (R1–R2) | `10.2.55.0/29` | R1 `10.2.55.1`, R2 `10.2.55.2`, gateway `10.2.55.6` |
| `l13` (R1–R3) | `10.2.55.8/29` | R1 `10.2.55.9`, R3 `10.2.55.10`, gateway `10.2.55.14` |
| `l23` (R2–R3) | `10.2.55.16/29` | R2 `10.2.55.17`, R3 `10.2.55.18`, gateway `10.2.55.22` |
| `lan1` (R1) | `10.102.155.0/26` | R1 `10.102.155.1`, h1 `10.102.155.10`, gateway `10.102.155.62` |
| `lan2` (R2) | `10.102.155.64/26` | R2 `10.102.155.65`, h2 `10.102.155.74`, gateway `10.102.155.126` |
| `lan3` (R3) | `10.102.155.128/26` | R3 `10.102.155.129`, srv3 `10.102.155.138`, gateway `10.102.155.190` |

| Router | Hostname | Loopback (/32) | Router ID OSPF | IP mgmt |
|---|---|---|---|---|
| R1 | `R1-0255` | `10.102.55.1` | `10.102.55.1` | `172.20.55.11` |
| R2 | `R2-0255` | `10.102.55.2` | `10.102.55.2` | `172.20.55.12` |
| R3 | `R3-0255` | `10.102.55.3` | `10.102.55.3` | `172.20.55.13` |

Lệnh kiểm tra đầu–cuối của nhóm:

```bash
docker compose exec h1 ping -c 3 10.102.155.74
docker compose exec h1 wget -qO- http://10.102.155.138
docker compose exec h1 traceroute -n 10.102.155.138
```

## 3. Cấu trúc thư mục dự án và người phụ trách

```
Network-Automation/
├── compose.yaml              # Đạt
├── router/                   # Đạt (dùng lại từ netauto-lab: Dockerfile, start.sh, frr.conf)
├── netauto/                  # Đạt (dùng lại từ netauto-lab: Dockerfile, requirements.txt)
├── web/
│   └── index.html            # Đạt  (có dòng "Nhóm 0255")
├── scripts/
│   ├── devices.py            # Khang (dùng lại từ lab, sửa để đọc inventory + NET_PASS)
│   ├── inventory.yaml        # Khang
│   ├── templates/
│   │   └── frr.j2            # Khang (Jinja2: loopback + OSPF area 0)
│   ├── deploy.py             # Khang
│   ├── backup.py             # Khang
│   ├── verify.py             # Thường
│   └── backups/              # sinh ra bởi backup.py: <hostname>-<thời gian>.cfg
├── evidence/                 # output bằng chứng (A: Đạt, B: Khang, C: Thường, D: theo thử nghiệm)
├── report/                   # Khang tổng hợp, mỗi người viết phần của mình
├── README.md                 # Đạt (Khang & Thường bổ sung lệnh phần của mình)
├── PHAN_CONG.md              # file này
└── .gitignore                # __pycache__/, .env, *.pyc, *.zip
```

## 4. Phân công chi tiết

### 4.1. Nguyễn Phú Đạt (24120038) — Hạ tầng container (Phần A, 2.5đ) + D1 + README

| # | Công việc | Tiêu chí hoàn thành (Definition of Done) |
|---|---|---|
| A0 | Chép `router/`, `netauto/` từ `netauto-lab.zip` vào repo; kiểm tra `docker version` (Engine ≥ 28, Compose v2) trên máy cả 3 người | Build image router/netauto thành công trên cả 3 máy |
| A1 | Viết `compose.yaml` với `name: da3-0255`, 7 service: `r1`, `r2`, `r3` (image router của lab), `h1`, `h2` (`alpine:3.20`), `srv3` (`nginx:1.27-alpine`), `netauto` | `docker compose up -d` chạy đủ 7 container |
| A2 | Khai báo 7 mạng (`mgmt`, `l12`, `l13`, `l23`, `lan1`, `lan2`, `lan3`) với `subnet` + `gateway` đúng bảng mục 2; mỗi container có `ipv4_address` cố định | `docker network inspect` khớp bảng địa chỉ |
| A3 | Đặt `hostname: R1-0255` / `R2-0255` / `R3-0255` cho router | `vtysh -c "show running-config"` hiện đúng hostname |
| A4 | Thêm `driver_opts: com.docker.network.bridge.gateway_mode_ipv4: nat-unprotected` cho **6 mạng link + LAN** | Gói tin đi được qua router giữa các LAN |
| A5 | Router: `cap_add: NET_ADMIN, NET_RAW, SYS_ADMIN`, `sysctls: net.ipv4.ip_forward=1`, `command: sh -c "ip route del default; exec /start.sh"` | `docker compose exec r1 ip route` **không** có default |
| A6 | h1, h2, srv3: `cap_add: NET_ADMIN`; khi khởi động `ip route replace default via <IP LAN router>` (h1→`10.102.155.1`, h2→`10.102.155.65`, srv3→`10.102.155.129`). Lưu ý srv3 vẫn phải chạy nginx (`... && exec nginx -g 'daemon off;'`) | `docker compose exec h1 ip route` có default qua R1 |
| A7 | Viết `web/index.html` có dòng “Nhóm 0255”, mount vào srv3 bằng volume (`./web:/usr/share/nginx/html:ro`) | `wget` từ h1 trả về trang có “Nhóm 0255” |
| A8 | Mật khẩu router truyền bằng biến môi trường `NET_PASS` (`environment: - NET_PASS` hoặc `${NET_PASS}`), **không ghi trong file nào**; thêm `.gitignore` | `git grep` không tìm thấy mật khẩu |
| A9 | Thu bằng chứng Phần A: `docker compose ps`, `docker network ls`, `docker compose exec h1 ip route`, `docker compose exec r1 ip route` → lưu vào `evidence/A/` | Output đều thấy `da3-0255` / `R*-0255` |
| D1 | **Thử nghiệm D1 – đứt link L13**: ping liên tục h1→srv3, ghi `date +%T`, chạy `docker network disconnect da3-0255_l13 da3-0255-r1-1`; theo dõi `show ip ospf neighbor` trên R1; traceroute h1→srv3 trước/sau; chạy `verify.py` (của Thường) | Đo được: thời gian phát hiện trên R1, số gói ping mất (từ `icmp_seq` thiếu), mục nào FAIL & vì sao dịch vụ vẫn chạy qua R2 |
| R1 | Viết `README.md`: các lệnh dựng mô hình → deploy → verify → kiểm tra đầu–cuối theo đúng thứ tự (Khang, Thường bổ sung phần script) | Người khác clone repo mới, làm theo README chạy được từ đầu |
| R2 | Viết phần báo cáo: Phần A + D1 | Gửi Khang trước **22/12** |

### 4.2. Vương Hữu Khang (24120070) — Nhóm trưởng, Cấu hình tự động (Phần B, 2.5đ) + backup + D2 + báo cáo

| # | Công việc | Tiêu chí hoàn thành |
|---|---|---|
| G0 | Quản lý repo GitHub: tạo cấu trúc thư mục, branch protection cho `main`, review & merge Pull Request, theo dõi tiến độ | Mọi thành viên đều có commit mang tên mình |
| B1 | Viết `scripts/inventory.yaml` chứa **toàn bộ** dữ liệu riêng mỗi router: IP mgmt, hostname, loopback, LAN (interface + prefix), các link (interface, IP, peer). **Chốt schema với Thường trước 13/12** vì `verify.py` đọc chung file này | Script không ghi cứng địa chỉ nào |
| B2 | Sửa `scripts/devices.py` (từ lab) để sinh danh sách thiết bị từ inventory, đọc mật khẩu từ `NET_PASS` | Kết nối Netmiko được cả 3 router từ container netauto |
| B3 | Viết template Jinja2 `scripts/templates/frr.j2`: `interface lo` với IP loopback /32; `router ospf` area 0, `ospf router-id` = loopback; OSPF chạy trên link, LAN, loopback; **không** chạy trên mgmt | `--dry-run` in cấu hình đúng cho 3 router |
| B4 | Viết `scripts/deploy.py`: `--dry-run` chỉ in cấu hình; chạy thật thì đẩy xuống 3 router qua Netmiko **nhưng không lưu** (không `write memory`) | `show running-config` có cấu hình mới; khởi động lại router thì mất |
| B5 | Phát hiện lỗi: nếu router trả về dòng bắt đầu bằng `%` → in `[FAIL] <router>: <dòng lỗi>` và `sys.exit(≠0)` | Thử cố ý một lệnh sai → thấy `[FAIL]` và `echo $?` ≠ 0 |
| B6 | Đảm bảo tính idempotent: chạy `deploy.py` 2 lần liền không lỗi | Lần 2 không phát sinh dòng `%` |
| C2 | Viết `scripts/backup.py`: lưu `show running-config` từng router vào `scripts/backups/<hostname>-<YYYYmmdd-HHMMSS>.cfg` | Có file kiểu `R1-0255-20261215-093000.cfg` |
| B7 | Thu bằng chứng Phần B: output `deploy.py --dry-run`, `deploy.py`, `show running-config` 3 router → `evidence/B/` | Output thấy hostname `R*-0255` |
| D2 | **Thử nghiệm D2 – tái triển khai R1**: `docker compose up -d --force-recreate --no-deps r1` → chụp `show running-config` R1 (không còn `router ospf`) → ghi `date +%T` → `backup.py` → `deploy.py` → `verify.py --save` | Đo được thời gian khôi phục bằng tự động hóa (lệnh đầu → `RESULT: PASS`) |
| R3 | Tổng hợp báo cáo PDF: trang bìa (họ tên, MSSV, K=0255, X=2, Y=55), bảng địa chỉ, Phần A–D, bảng kết quả Phần D, bảng phân công & tỷ lệ đóng góp; viết phần B + D2 | Báo cáo đủ mục theo đề |
| R4 | Đóng gói nộp `DA3-0255-24120038-24120070-24120147.zip` (không `__pycache__`, không file chứa mật khẩu) | Giải nén ra chạy được theo README |

### 4.3. Văn Duy Thường (24120147) — Kiểm tra & xác minh (Phần C, 2.5đ) + D3 + so sánh

| # | Công việc | Tiêu chí hoàn thành |
|---|---|---|
| C1a | Viết `scripts/verify.py` đọc `inventory.yaml`, với mỗi router kiểm tra: **hostname** đúng inventory | 1 dòng `[PASS]`/`[FAIL]` mỗi mục |
| C1b | Kiểm tra **neighbor OSPF ở trạng thái Full** đúng là các router có chung link — **so sánh router ID** (suy ra từ inventory), không chỉ đếm số lượng | Mất 1 neighbor → FAIL đúng neighbor đó |
| C1c | Kiểm tra **route OSPF** (`show ip route ospf` / JSON) tới loopback và LAN của 2 router còn lại | Sai LAN r3 trong inventory → FAIL đúng mục route |
| C1d | Cơ chế **thử lại** (OSPF ~40s mới hội tụ): ví dụ tối đa 10 lần × 6s; cuối cùng in `RESULT: PASS`/`RESULT: FAIL`, mã thoát 0/1 | Chạy ngay sau deploy vẫn ra PASS |
| C1e | Tùy chọn `--save`: chỉ khi PASS mới chạy `write memory` trên cả 3 router | FAIL thì không lưu |
| C3 | Kiểm tra đầu–cuối: 3 lệnh ping / wget / traceroute (mục 2); giải thích đường đi traceroute (h1 → R1 `10.102.155.1` → R3 `10.2.55.10` → srv3) | Trang web có “Nhóm 0255” |
| C4 | **Ca cố ý sai**: sửa sai LAN của r3 trong inventory → chạy `verify.py` → FAIL đúng mục, `echo $?` = 1 → sửa lại inventory | Có output chứng minh |
| C5 | Thu bằng chứng Phần C: `verify.py --save` (RESULT: PASS), ca cố ý sai, `ls scripts/backups/`, output 3 lệnh đầu–cuối → `evidence/C/` | Đủ 4 nhóm bằng chứng |
| D3 | **Thử nghiệm D3 – control plane R2 treo**: ping liên tục h1→h2, ghi `date +%T`, `docker pause da3-0255-r2-1`, theo dõi `show ip ospf neighbor` trên R1 (dead interval 40s), rồi `docker unpause da3-0255-r2-1` | Đo được: thời gian phát hiện trên R1; ping còn thông bao lâu sau pause, mất bao lâu, thông lại bao lâu sau unpause; giải thích vì sao R2 vẫn chuyển tiếp (forwarding nằm ở kernel, chỉ FRR/control plane bị dừng) |
| D4 | **So sánh D1 và D3**: cơ chế phát hiện (D1: interface down → phát hiện gần như tức thì; D3: chờ hết dead interval do mất Hello) và số liệu đo được, giải thích nguyên nhân | Có bảng so sánh trong báo cáo |
| R5 | Viết phần báo cáo: Phần C + D3 + so sánh D1/D3; bổ sung phần verify vào README | Gửi Khang trước **22/12** |

### 4.4. Việc chung của cả nhóm

| Công việc | Thực hiện |
|---|---|
| Họp chốt schema `inventory.yaml` + định dạng output `[PASS]/[FAIL]` | Khang (chủ trì), Thường, Đạt |
| Tích hợp toàn bộ: `compose down` → `up` → `deploy` → `verify` → 3 lệnh đầu–cuối trên **máy từng người** | Cả nhóm |
| Review chéo code: Đạt review `verify.py`, Thường review `deploy.py`/`backup.py`, Khang review `compose.yaml` | Theo cặp |
| Kiểm tra lần cuối: không file nào chứa mật khẩu, mọi output thấy mã 0255, output báo cáo khớp file nộp | Cả nhóm |
| Diễn tập vấn đáp (mục 7) | Cả nhóm |

## 5. Tiến độ — Deadline nộp bài: **Thứ Sáu, 25/12/2026**

> Tổng thời gian 2 tuần (11/12 → 25/12). Mỗi mốc là **hạn chót merge vào `main`**; ai trễ phải báo nhóm ngay để cả nhóm hỗ trợ. Chừa 1 ngày dự phòng (24/12).

| Thời gian | Nội dung | Người chịu trách nhiệm | Phụ thuộc |
|---|---|---|---|
| **11/12 (T6) – 12/12 (T7)** | Cài Docker ≥ 28 trên cả 3 máy, chép `router/`, `netauto/` từ lab, tạo `.gitignore`, tạo issue trên GitHub | Cả nhóm (Khang điều phối) | — |
| **13/12 (CN)** | **Họp chốt schema `inventory.yaml`** + định dạng output `[PASS]/[FAIL]` | Khang (chủ trì), Thường, Đạt | — |
| **11/12 – 14/12 (T2)** | **Phần A hoàn thành**: `compose.yaml` chạy đủ 7 container, đúng địa chỉ, default route đúng, `web/index.html` (A1–A8) | Đạt | — |
| **14/12 – 17/12 (T5)** | **Phần B hoàn thành**: `inventory.yaml`, `devices.py`, template, `deploy.py` (dry-run, phát hiện `%`, chạy lại không lỗi), `backup.py` (B1–B6, C2) | Khang | Phần A chạy được |
| **13/12 – 18/12 (T6)** | **`verify.py` hoàn thành** (C1a–C1e) — viết song song theo schema, test thật khi deploy xong | Thường | Schema inventory, `deploy.py` |
| **14/12 – 18/12** | Đạt thu bằng chứng A, bắt đầu viết README; review `verify.py` | Đạt | Phần A |
| **19/12 (T7)** | **Tích hợp**: `down` → `up` → `backup` → `deploy` → `verify --save` → 3 lệnh đầu–cuối trên **máy cả 3 người**; ca cố ý sai; thu bằng chứng B, C | Cả nhóm | A, B, C xong |
| **20/12 (CN)** | **Phần D**: D1 (Đạt) → D2 (Khang) → D3 (Thường), làm **lần lượt trên cùng một máy** để số liệu nhất quán; lưu toàn bộ output vào `evidence/D/` | Theo thử nghiệm | `verify.py` PASS |
| **21/12 (T2) – 22/12 (T3)** | Mỗi người viết phần báo cáo của mình (Đạt: A + D1; Khang: B + D2; Thường: C + D3 + so sánh D1/D3) và gửi Khang; Đạt hoàn thiện README | Cả nhóm | Đủ bằng chứng |
| **23/12 (T4)** | Khang ghép báo cáo PDF (bìa, bảng địa chỉ, A–D, bảng kết quả D, bảng đóng góp); **diễn tập vấn đáp lần 1** từ trạng thái `docker compose down` | Khang; cả nhóm diễn tập | Các phần báo cáo |
| **24/12 (T5)** | **Ngày dự phòng**: sửa lỗi, kiểm tra cuối (không mật khẩu, output khớp file nộp, mọi output thấy 0255), cả nhóm xác nhận tỷ lệ đóng góp, **diễn tập vấn đáp lần 2**, Khang đóng gói zip | Cả nhóm | Bài hoàn chỉnh |
| **25/12 (T6)** | **NỘP BÀI** `DA3-0255-24120038-24120070-24120147.zip` | Khang | — |

## 6. Quy trình làm việc trên GitHub

- **Branch:** mỗi người làm trên nhánh riêng — `dat/compose`, `khang/deploy`, `thuong/verify`, ... ; merge vào `main` qua **Pull Request**, cần ít nhất 1 người khác review.
- **Commit:** nhỏ, rõ ràng, tiền tố theo phần: `feat(A): add lan networks`, `feat(B): deploy.py dry-run`, `fix(C): retry verify`, `docs: README`.
- **Issue:** mỗi dòng công việc ở mục 4 tạo thành 1 issue, assign đúng người, đóng khi đạt DoD.
- **Bảo mật:** không commit `NET_PASS`, file `.env`, `__pycache__`; đề yêu cầu repo **để private**.
- **Đồng bộ:** trước khi làm `git pull --rebase origin main`; khi đổi schema inventory phải báo cả nhóm.

## 7. Yêu cầu hiểu toàn bộ dự án (chuẩn bị vấn đáp)

Giảng viên hỏi **ngẫu nhiên bất kỳ phần nào**, điểm cá nhân = điểm nhóm × hệ số vấn đáp. Vì vậy mỗi người **bắt buộc**:

1. Tự dựng lại toàn bộ mô hình từ README trên máy mình ít nhất 1 lần.
2. Trình bày được phần của 2 bạn còn lại (luân phiên thuyết trình cho nhau trong buổi diễn tập).
3. Tự xử lý được các sự cố giảng viên hay gây: sửa sai inventory, `docker network disconnect`, `docker pause`, force-recreate router.

Câu hỏi ôn tập gợi ý:

| Chủ đề | Câu hỏi |
|---|---|
| Docker | Vì sao link dùng /29 chứ không /30? Vì sao cần `nat-unprotected`? Vì sao router phải xóa default route? |
| Compose | `hostname:` ảnh hưởng gì tới FRR? Vì sao mật khẩu không được ghi vào file? |
| OSPF | Router ID lấy từ đâu? Vì sao không chạy OSPF trên mgmt? Các trạng thái neighbor, Hello/Dead interval? |
| Script | `--dry-run` hoạt động thế nào? Vì sao deploy không lưu? Làm sao để deploy chạy lại không lỗi? Vì sao so router ID thay vì đếm neighbor? |
| Sự cố | Vì sao D1 phát hiện nhanh còn D3 chậm? Vì sao R2 bị pause vẫn forward gói tin? Vì sao D2 mất cấu hình? |

## 8. Bảng tỷ lệ đóng góp (dự kiến — cập nhật khi hoàn thành)

| MSSV | Họ và tên | Phạm vi chính | Tỷ lệ đóng góp | Xác nhận |
|:---:|---|---|:---:|:---:|
| 24120038 | Nguyễn Phú Đạt | Phần A, D1, README, báo cáo A + D1 | 33.3% | ☐ |
| 24120070 | Vương Hữu Khang | Phần B, `backup.py`, D2, quản lý repo, tổng hợp báo cáo, đóng gói | 33.3% | ☐ |
| 24120147 | Văn Duy Thường | Phần C (`verify.py`, đầu–cuối, ca cố ý sai), D3, so sánh D1/D3 | 33.3% | ☐ |

> Cả nhóm thống nhất xác nhận bảng phân công trên. Tỷ lệ cuối cùng được điều chỉnh theo đóng góp thực tế (dựa trên commit, PR và mức độ hoàn thành) trước khi đưa vào báo cáo.

