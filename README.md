# Giám sát tài nguyên VPS với Node Exporter & Prometheus

## 1. Cấu trúc thư mục
- `docker-compose.yml`: Khởi chạy `node-exporter` và `prometheus` trong cùng mạng nội bộ `monitoring`.
- `prometheus.yml`: Cấu hình Prometheus scrape metrics từ `node-exporter`.
- `.gitignore`: Loại trừ file tạm, dữ liệu volume, IDE, `.env` và build artifacts.

## 2. Trả lời các câu hỏi bài tập

### Các Volume đặc biệt của Linux cần mount vào Node Exporter
Để Node Exporter đọc được thông số phần cứng/hệ điều hành thực tế của máy chủ (host) thay vì thông số ảo bên trong container, cần mount các đường dẫn sau ở chế độ chỉ đọc (`ro`):
- `/proc:/host/proc:ro` (kết hợp `--path.procfs=/host/proc`): Cung cấp thông tin CPU, RAM, tiến trình, mạng và kernel của máy chủ.
- `/sys:/host/sys:ro` (kết hợp `--path.sysfs=/host/sys`): Cung cấp thông tin thiết bị phần cứng, block device, nhiệt độ, card mạng.
- `/:/rootfs:ro` (kết hợp `--path.rootfs=/rootfs`): Cho phép đọc dung lượng ổ đĩa và các điểm mount thực tế của hệ thống file trên host (nên thêm `--collector.filesystem.mount-points-exclude` để bỏ qua các filesystem ảo như `/sys`, `/proc`, `/dev`).

### Cổng mặc định & Rủi ro bảo mật (Câu hỏi bẫy)
- **Port mặc định:** Node Exporter chạy ở port **`9100`** (endpoint `/metrics`).
- **Rủi ro khi Public Port 9100 ra Internet mà không có mật khẩu / bảo vệ:** **Có rủi ro rất lớn.**
  - Mặc định Node Exporter **không có cơ chế xác thực (authentication)** hay mã hóa TLS.
  - Bất kỳ ai trên Internet đều có thể truy cập `http://<IP_VPS>:9100/metrics` để thu thập thông tin nhạy cảm phục vụ tấn công trinh sát (reconnaissance): phiên bản kernel, kiến trúc CPU, dung lượng RAM/ổ cứng, tên các interface mạng, trạng thái dịch vụ systemd (nếu bật collector), mount points...
  - Dễ bị lạm dụng để quét lỗ hổng hoặc tấn công làm cạn kiệt tài nguyên (scrape liên tục gây tăng tải).
- **Cách phòng tránh:**
  - Không mở port `9100` ra `0.0.0.0` (Internet).
  - Trong `docker-compose.yml`, cho Prometheus và Node Exporter dùng chung Docker network nội bộ (`monitoring`), hoặc chỉ bind `127.0.0.1:9100:9100` (hoặc chặn port `9100` ở firewall/UFW và chỉ whitelist IP của máy chủ Prometheus).
  - Nếu bắt buộc phải expose qua mạng công cộng, cần đặt sau Reverse Proxy (Nginx/Caddy) có HTTPS và Basic Auth / mTLS.

## 3. Chạy kiểm thử
```bash
docker compose up -d
```
- Kiểm tra metrics Node Exporter (trên máy local): `http://localhost:9100/metrics`
- Kiểm tra Prometheus Targets: `http://localhost:9090/targets`
