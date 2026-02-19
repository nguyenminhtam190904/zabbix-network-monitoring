
## 1. Chuẩn bị (Prerequisites)
* **Phần mềm:** VMware Workstation Pro hoặc Player.
* **File ISO:** Ubuntu Server 22.04 LTS (Hoặc bản 24.04).
* **Tài nguyên đề xuất:**
    * **CPU:** 2 Cores.
    * **RAM:** 2GB - 4GB (Để tránh lỗi Database).
    * **Disk:** 20GB.

## 2. Các bước thiết lập máy ảo (Virtual Machine Setup)

### Bước 1: Tạo máy ảo mới
1. Mở VMware -> **Create a New Virtual Machine**.
2. Chọn **Typical (recommended)** -> **Next**.
3. Chọn **Installer disc image file (iso)** và trỏ đến file Ubuntu đã tải.

### Bước 2: Cấu hình Network (Quan trọng)
Để Ubuntu có thể thông mạng với GNS3 và ra được Internet, bạn cần cấu hình:
- Chọn **Network Adapter**.
- Chọn **Custom: VMnet8 (NAT)**.
> **Lưu ý:** VMnet8 sẽ cấp dải IP `192.168.153.x` trùng với cấu hình Cloud1 của bạn.



## 3. Quá trình cài đặt hệ điều hành

1. **Language:** Chọn `English`.
2. **Network Connections:** Đảm bảo nhận được IP từ dải `192.168.153.x`.
3. **Storage Configuration:** Chọn `Use an entire disk`.
4. **Profile Setup:** * Name: `Minh Tam`
    * Server's name: `zabbix-server`
    * Username/Password: (Đặt theo ý bạn).
5. **SSH Setup:** Tích chọn **Install OpenSSH server** để điều khiển từ xa.

## 4. Cấu hình sau khi cài đặt
Sau khi cài đặt xong, đăng nhập vào Ubuntu và chạy các lệnh sau để cập nhật hệ thống:

```bash
sudo apt update && sudo apt upgrade -y

```

Kiểm tra địa chỉ IP để chuẩn bị cài Zabbix:

```bash
ip a

```

```

---
