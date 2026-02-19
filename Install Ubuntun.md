
## TEMPLATE BÁO CÁO CÀI ĐẶT Ubuntun

## Mục lục
1. Giới thiệu
2. Môi trường triển khai
3. Cài đặt Ubuntu Server trên VMware

---

## 1. Giới thiệu

Ubuntu là một hệ điều hành máy tính mã nguồn mở, miễn phí dựa trên nền tảng Linux
---

## 2. Môi trường triển khai

### 2.1. Phần mềm
- VMware Workstation
- Ubuntu Server 22.04

### 2.2. Cấu hình máy ảo
- **RAM**: 4 GB  
- **CPU**: 4 cores  
- **Disk**: 20 GB  
- **Network**: VMnet8 (NAT)

---

## 3. Cài đặt Ubuntu Server trên VMware Workstation

### Bước 1: Khởi tạo máy ảo
- Chọn hệ điều hành Linux – Ubuntu
- Cấu hình phần cứng như mục 2.2
- Network Adapter: Custom (VMnet8)

### Bước 2: Cập nhật hệ thống
Sau khi cài đặt xong Ubuntu Server, chạy lệnh:

```bash
sudo apt update && sudo apt upgrade -y
````

---

