


# 1. DASHBOARD

## 1.1 Tổng quan

Dashboard hiển thị:

- Số lượng thiết bị đang hoạt động
- Biểu đồ sử dụng CPU
- Biểu đồ sử dụng RAM
- Danh sách các sự cố đang xảy ra

---

## 1.2 Bộ lọc thời gian

Bộ lọc thời gian dùng để thay đổi mốc thời gian hiển thị trên các biểu đồ.

Các tham số có thể theo dõi:
- CPU
- RAM
- Các lỗi đang xảy ra

Ví dụ:

`Last 5 minutes` nghĩa là các thông số trên biểu đồ sẽ được cập nhật trong vòng **5 phút gần nhất**.

---

## 1.3 Trạng thái thiết bị

### Cisco IOS: Unavailable by ICMP ping

Có nghĩa là Zabbix không thể ping tới địa chỉ IP của các Router trong GNS3.

### Duration

Cho biết Router đã mất kết nối trong bao lâu.

Ví dụ:
- R1 mất ping khoảng **2 ngày 7 giờ (2d 7h)**
- R5 mất ping khoảng **15 ngày 11 giờ (15d 11h)**

> Trạng thái này xảy ra khi chưa mở GNS3.

---

## 1.4 Tùy chỉnh Dashboard

Có thể tạo thêm nhiều bảng Dashboard để quản trị dễ dàng và nhanh chóng hơn.

Các tùy chọn:

- **Refresh interval**: Tốc độ làm mới biểu đồ
- **Host patterns**: Chọn thiết bị muốn theo dõi
- **Item patterns**: Chọn thông số muốn hiển thị (CPU, ICMP ping, ...)

---

# 2. MONITORING

Monitoring gồm các phần chính sau:

---

## 2.1 Phần Problems

### Chức năng:

- Lọc lỗi chính xác theo thiết bị
- Giúp tập trung xử lý đúng thiết bị cần sửa

Ví dụ:

Nếu công ty có 100 Router đang báo lỗi, không thể tìm từng cái thủ công.  
Khi nhập `R1` vào mục Host, hệ thống sẽ chỉ hiển thị lỗi của Router R1.

---

## 2.2 Đánh dấu đã nhận lỗi (Acknowledged)

- Nhấn nút **Update** trong phần Actions
- Có hai trạng thái:
  - Unacknowledged
  - Acknowledged

### Giải thích:

Khi hệ thống báo lỗi ngoài giờ làm việc, một admin sẽ nhấn **Update** để xác nhận đang xử lý lỗi.  

Lúc này lỗi sẽ chuyển sang trạng thái **Acknowledged**, giúp các admin khác biết đã có người xử lý.

---

## 2.3 Lỗi không ping được

Hiển thị lỗi khi Zabbix không ping được từ Zabbix Server đến các thiết bị trong GNS3.

---

## 2.4 Phần Hosts

- Có thể tạo thêm Host mới
- Hiển thị tất cả các Host trong các Lab đã thêm trước đó

Sau khi điền đầy đủ thông tin cấu hình, nhấn **Add** để hoàn thành.

---

## 2.5 Phần Last Data

Dùng để:

- Kiểm tra
- Xem các chỉ số giám sát gần nhất mà Zabbix thu thập được từ thiết bị và máy chủ

---

## 2.6 Phần Maps

- Hiển thị dữ liệu trực quan
- Giúp đánh giá trạng thái hệ thống nhanh chóng và chính xác

---

# 3. ALERTS

## 3.1 Tổng quan

Alerts là các phương tiện truyền thông mà Zabbix sử dụng để gửi cảnh báo khi thiết bị hoặc hệ thống gặp sự cố.

---

## 3.2 Chức năng

Đây là trung tâm điều khiển cảnh báo, nơi chỉ định cho Zabbix biết:

> "Phải làm gì khi phát hiện một sự cố"

Ví dụ:

- Gửi Email
- Gửi Telegram
- Gửi SMS
- Hoặc thực hiện hành động tự động