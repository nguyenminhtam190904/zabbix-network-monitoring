


# Cài đặt và cấu hình Zabbix trên Ubuntu Server

## a. Chuyển sang quyền root

Mở Terminal mới với quyền quản trị (root):

```bash
sudo -s
````

---

## b. Cài đặt kho lưu trữ của Zabbix

Tải và cài đặt gói repository chính thức của Zabbix 8.0 cho Ubuntu 24.04:

```bash
wget https://repo.zabbix.com/zabbix/8.0/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_8.0+ubuntu24.04_all.deb
dpkg -i zabbix-release_latest_8.0+ubuntu24.04_all.deb
apt update
```

---

## c. Cài đặt Zabbix Server, Frontend và Agent

Cài đặt các thành phần cần thiết của Zabbix:

```bash
apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent
```

---


## Chú ý
## Tạo cơ sở dữ liệu (trong trường hợp hệ thống chưa có CSDL)

Trong trường hợp hệ thống **chưa tồn tại cơ sở dữ liệu**, cần tiến hành cài đặt và cấu hình
### Cài đặt MySQL Server

Trên hệ điều hành Ubuntu, thực hiện các lệnh sau để cài đặt MySQL Server:

```bash
sudo apt update
sudo apt install mysql-server -y
````

### Kiểm tra trạng thái MySQL Server

Sau khi cài đặt xong, kiểm tra xem dịch vụ MySQL đã hoạt động hay chưa:

```bash
systemctl status mysql
```

Nếu kết quả hiển thị trạng thái:

```
active (running)
```

thì MySQL Server đã được cài đặt và khởi động thành công, sẵn sàng cho việc tạo cơ sở dữ liệu và nhập dữ liệu cho hệ thống Zabbix.

## d. Tạo cơ sở dữ liệu ban đầu cho Zabbix
### Bước 1: Tạo database và user trong MySQL

Đảm bảo MySQL Server đang chạy, sau đó đăng nhập MySQL:

```bash
mysql -uroot -p
```

Thực hiện các lệnh sau trong MySQL:

```sql
create database zabbix character set utf8mb4 collate utf8mb4_bin;
create user zabbix@localhost identified by 'password';
grant all privileges on zabbix.* to zabbix@localhost;
set global log_bin_trust_function_creators = 1;
quit;
```

---

### Bước 2: Import schema và dữ liệu ban đầu cho Zabbix

Import cấu trúc cơ sở dữ liệu:

```bash
zcat /usr/share/zabbix/sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p zabbix
```

---

### Bước 3: Tắt tùy chọn `log_bin_trust_function_creators`

```bash
mysql -uroot -p
```

```sql
set global log_bin_trust_function_creators = 0;
quit;
```

---

## e. Cấu hình cơ sở dữ liệu cho Zabbix Server

Mở file cấu hình Zabbix Server:

```bash
nano /etc/zabbix/zabbix_server.conf
```

Chỉnh sửa hoặc thêm dòng sau:

```ini
DBPassword=password
```

---

## f. Khởi động và kích hoạt các dịch vụ Zabbix

Khởi động Zabbix Server, Zabbix Agent và Apache:

```bash
systemctl restart zabbix-server zabbix-agent apache2
```

Cấu hình các dịch vụ tự khởi động cùng hệ thống:

```bash
systemctl enable zabbix-server zabbix-agent apache2
```

---

## g. Truy cập giao diện web Zabbix

Mở trình duyệt và truy cập địa chỉ sau để cấu hình Zabbix Web UI:

```
http://<địa_chỉ_IP_máy_chủ>/zabbix
```

Ví dụ:

```
http://192.168.153.10/zabbix
```

