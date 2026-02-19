
## Tích hợp Zabbix với Telegram để nhận cảnh báo


Quy trình tích hợp gồm **3 giai đoạn chính**:
- Tạo Telegram Bot  
- Cấu hình trên Zabbix Web  
- Thiết lập Action 
---

## Bước 1: Tạo Telegram Bot và lấy Chat ID.
1. Trên Telegram, tìm kiếm **@BotFather** và nhấn **/start**.
2. Gửi lệnh `/newbot`, đặt tên cho bot.
3. Sau khi tạo thành công, BotFather sẽ cung cấp **API Token** .
4. Tìm bot vừa tạo và nhấn **/start** để kích hoạt bot.
5. Lấy Chat ID:
   - Gửi một tin nhắn bất kỳ cho bot.
   - Truy cập đường dẫn sau trên trình duyệt (thay `TOKEN` bằng API Token của bạn):

     ```
     https://api.telegram.org/botTOKEN/getUpdates
     ```

   - Trong kết quả trả về, tìm dòng:

     ```json
     "id": ......
     ```
---

## Bước 2: Cấu hình Telegram Media Type trên Zabbix


1. Truy cập Zabbix Web:
Administration → Media types

2. Chọn **Telegram**.
3. Trong phần **Parameters**, nhập:
- **Token:** Dán API Token lấy từ BotFather.
4. Nhấn **Update** để lưu cấu hình.
5. **Kiểm tra hoạt động**:
- Nhấn **Test** tại dòng Telegram.
- Điền Chat ID vào trường `{ALERT.SENDTO}`.
- Nếu tin nhắn được gửi thành công thì cấu hình đã chính xác.


## Bước 3: Gán Telegram cho User trong Zabbix


1. Vào:
Administration → Users

2. Chọn User đang sử dụng (thường là **Admin**).
3. Chuyển sang tab **Media**, nhấn **Add**.
4. Cấu hình:
- **Type:** Telegram  
- **Send to:** Chat ID
5. Nhấn **Add**, sau đó **Update** để lưu.


## Bước 4: Thiết lập Action (Hành động gửi cảnh báo)

1. Truy cập:
Configuration → Actions → Trigger actions

2. Nhấn **Create action**.
3. Đặt tên Action.
4. Chuyển sang tab **Operations**, nhấn **Add**.
5. Cấu hình:
- **Send to users:** Chọn User đã cấu hình Telegram
- **Send only to:** Telegram
6. Nhấn **Add** và lưu Action.
