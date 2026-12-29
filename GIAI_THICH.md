# Giải thích cấu hình Node Exporter & Prometheus (Bài 2)

## 1. Mục tiêu
Theo dõi sức khỏe tổng thể của **máy chủ Linux (VPS)** — CPU, RAM hệ điều hành, dung lượng ổ cứng, disk I/O, network — thay vì chỉ theo dõi JVM/ứng dụng Java qua Spring Boot Actuator.

---

## 2. Những Volume đặc biệt của Linux cần mount vào container

Mặc định, container chỉ nhìn thấy môi trường bị cô lập của chính nó. Để **Node Exporter** đọc được thông số phần cứng thực tế của máy chủ (Host/VPS), ta cần mount các thư mục ảo/gốc của Linux ở chế độ **chỉ đọc (`:ro`)**:

| Volume trên Host | Đường dẫn trong Container | Cờ command tương ứng | Dữ liệu cung cấp |
|---|---|---|---|
| `/proc` | `/host/proc:ro` | `--path.procfs=/host/proc` | Thông tin nhân Linux (procfs): CPU, RAM, load average, tiến trình, trạng thái mạng... |
| `/sys` | `/host/sys:ro` | `--path.sysfs=/host/sys` | Thông tin phần cứng (sysfs): ổ đĩa, giao diện mạng, nhiệt độ, bus thiết bị... |
| `/` | `/rootfs:ro,rslave` | `--path.rootfs=/rootfs` | Hệ thống tệp gốc để đo chính xác dung lượng ổ cứng (disk usage, inodes) của Host |

> **Lưu ý:**
> - Luôn gắn quyền **`:ro` (read-only)** để đảm bảo Node Exporter chỉ đọc, không thể sửa đổi hệ thống tệp của VPS.
> - Cờ `rslave` giúp propagation của các mount point mới trên Host (ví dụ ổ cứng gắn thêm) được cập nhật đúng bên trong container.
> - Tham số `--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)` loại bỏ các pseudo-filesystem ảo để tránh cảnh báo hoặc số liệu rác (`$$` là cách escape ký tự `$` trong `docker-compose.yml`).
> - Nếu muốn số liệu mạng (network interface) và PID chính xác nhất ở cấp Host, trong môi trường thực tế người ta thường cân nhắc thêm `network_mode: host` và `pid: host` (khi đó Prometheus sẽ scrape `host.docker.internal:9100` hoặc IP Host thay vì `node-exporter:9100`).

---

## 3. Bổ sung job `node` vào `prometheus.yml`

Trong file [prometheus.yml](./prometheus.yml):

```yaml
  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter:9100']
```

- Do Prometheus và Node Exporter cùng nằm trong mạng Docker `monitoring` của [docker-compose.yml](./docker-compose.yml), ta dùng thẳng tên service `node-exporter:9100`.
- Khác với Spring Boot (`/actuator/prometheus`), **Node Exporter dùng đúng endpoint mặc định `/metrics`**, nên **không cần** thêm `metrics_path`.

---

## 4. Bẫy bảo mật: Port mặc định & rủi ro khi Public ra Internet

### Mặc định Node Exporter chạy ở Port nào?
- **Port mặc định:** **`9100`** (endpoint: `http://<host>:9100/metrics`).

### Public Port `9100` ra Internet mà không cài mật khẩu có rủi ro gì?
**CÓ — Rủi ro bảo mật nghiêm trọng (Information Disclosure & DoS):**
1. **Không có xác thực mặc định:** Node Exporter mặc định dùng HTTP thuần, không có username/password hay token. Ai biết IP và port `9100` đều truy cập được toàn bộ metrics.
2. **Lộ thông tin trinh sát hệ thống (Reconnaissance):** Kẻ tấn công đọc được phiên bản kernel Linux, thông số CPU/RAM, cấu trúc phân vùng ổ cứng, các mount point, card mạng, lưu lượng vào/ra, và một số tiến trình/dịch vụ đang chạy — giúp chúng dễ dàng tìm lỗ hổng nhắm đúng vào hệ thống.
3. **Nguy cơ DDoS / quá tải tài nguyên:** Kẻ xấu có thể spam request vào `/metrics` liên tục, buộc Node Exporter phải quét `/proc` và `/sys` liên tục gây tốn CPU/RAM thật trên VPS.
4. **Cạm bẫy Docker + UFW trên Linux:** Nếu khai báo `ports: - "9100:9100"`, Docker mặc định bind ra `0.0.0.0:9100` và tự chèn rule `iptables` **bỏ qua tường lửa UFW**, vô tình mở thẳng port ra Internet.

### Cách bảo vệ đúng chuẩn
- **Tốt nhất (như trong `docker-compose.yml`):** Không publish `ports` ra Host, chỉ dùng `expose: ["9100"]` trong mạng nội bộ Docker (`monitoring`).
- **Nếu cần kiểm tra từ máy Host:** Bind chỉ về loopback: `"127.0.0.1:9100:9100"`.
- **Nếu Prometheus ở VPS khác:** Giới hạn bằng firewall/Security Group (chỉ cho phép IP của Prometheus server), hoặc đi qua VPN/WireGuard, hoặc đặt sau Nginx reverse proxy có **TLS (HTTPS) + Basic Auth**.

---

## 5. Cách chạy và kiểm tra trên Linux/VPS
```bash
docker compose up -d
```
1. Kiểm tra trạng thái container: `docker compose ps`
2. Mở giao diện Prometheus tại `http://localhost:9090/targets` (nếu từ xa có thể dùng SSH tunnel: `ssh -L 9090:127.0.0.1:9090 user@<IP_VPS>`).
3. Kiểm tra cả 2 job **`node`** (`node-exporter:9100`) và **`backend`** đều hiển thị trạng thái **`UP`**.
