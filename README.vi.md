<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="Góp ý và báo cáo lạm dụng cho HostBill: Một module HostBill nhận góp ý và báo cáo phishing, malware, spam, lạm dụng mạng"></p>

# Góp ý và báo cáo lạm dụng cho HostBill

[English](README.md) · **Tiếng Việt**

Đơn vị hosting nhận báo cáo lạm dụng qua email, chat và điện thoại. Module này đưa ra một biểu mẫu với bảy loại báo cáo, đặt trong khu vực khách hàng hoặc nhúng vào website khác, và một danh sách trong HostBill để nhân viên xử lý. Mỗi báo cáo có mã công khai để người gửi tự tra tình trạng.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/feedback_abuse_module_hostbill-vi.pptx), [PDF](docs/presentation/feedback_abuse_module_hostbill-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Module làm gì: Bảy loại báo cáo; Tệp đính kèm; Nhúng vào nơi khác; Giới hạn số lượt; Báo cho nhân viên; Hai ngôn ngữ"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Gửi → Kiểm tra → Xử lý → Đóng"></p>

## Các loại báo cáo

| Mã loại | Biểu mẫu |
| --- | --- |
| `feedback` | Gửi góp ý |
| `phishing` | Báo cáo phishing |
| `malware` | Báo cáo malware |
| `botnet` | Báo cáo botnet, máy chủ C2 |
| `spam` | Báo cáo spam |
| `domain_abuse` | Báo cáo lạm dụng tên miền |
| `network_abuse` | Lạm dụng mạng, dùng cho các trường hợp còn lại |

Biểu mẫu nào cũng có bảy ô: họ và tên, số điện thoại (không bắt buộc), email, URL hoặc tên miền, loại báo cáo, nội dung và tệp đính kèm (không bắt buộc, gửi được nhiều tệp).

## Trong gói có gì

| Đường dẫn | Nội dung |
| --- | --- |
| `class.feedback_abuse.php` | Lớp chính của module |
| `install.sql` | 6 bảng dữ liệu |
| `admin/`, `user/` | Trang quản trị và biểu mẫu công khai |
| `widgets/`, `widget_templates/` | Widget khu vực khách hàng và biểu mẫu iframe |
| `orm/` | Báo cáo, tệp, ghi chú, giới hạn lượt, mã nhúng, nhật ký |
| `lib/` | Nhận báo cáo, lưu tệp, mã HMAC, giới hạn lượt |
| `api/`, `cron/`, `event/` | Đường dẫn API, tác vụ hằng ngày, sự kiện |

## Cài đặt

1. Chép thư mục vào `includes/modules/Other/feedback_abuse/`.
2. HostBill Admin → **Settings → Modules → Feedback & Abuse Reports** → **Install**.
3. Đặt các ô:
   - **Notify admin email**: người nhận báo cáo mới, cách nhau bằng dấu phẩy.
   - **Embed HMAC secret**: chuỗi ngẫu nhiên dài, dùng cho biểu mẫu nhúng.
   - **Storage path**: đường dẫn tuyệt đối trên đĩa, chưa có thì module tự tạo.
4. Đặt widget **Widget_feedback_form** vào trang mong muốn (Admin → Settings → Client Portal → Widgets).

`install.sql` dùng `CREATE TABLE IF NOT EXISTS` nên cài lại không làm mất dữ liệu.

## Nhúng vào website khác

1. Trong HostBill: **Extras → Feedback & Abuse → Embed Tokens → Issue**.
2. Nhập tên miền sẽ nhúng (ví dụ `widget.example.com`) và một nhãn.
3. Lưu lại **secret**, vì chỉ hiện một lần.
4. Đặt iframe vào trang:

```html
<iframe src="https://your-hostbill.example.com/?cmd=feedback_abuse_form&embed=1&token=<TOKEN_ID>.<HMAC>&origin=widget.example.com"
        style="width:100%; border:0;" scrolling="no"></iframe>
```

`<HMAC>` được tính như sau, bản PHP mẫu ở `computeHmac()` trong `lib/class.embed_token.php`:

```text
hmac-sha256(METHOD + "\n" + PATH + "\n" + BODY, EMBED_HMAC_SECRET + ":" + TOKEN_SECRET)
```

Biểu mẫu tự chỉnh chiều cao iframe qua `postMessage`.

## API công khai

| Đường dẫn | Phương thức | Việc làm |
| --- | --- | --- |
| `/api/feedback_abuse/submit` | POST | Gửi báo cáo mới (multipart) |
| `/api/feedback_abuse/status/{id}` | GET | Tra tình trạng bằng mã công khai |
| `/api/feedback_abuse/types` | GET | Danh sách loại báo cáo đang bật |
| `/api/feedback_abuse/{any}` | OPTIONS | CORS preflight cho biểu mẫu nhúng |

Gửi thành công trả về:

```json
{ "ok": true, "public_id": "ABCDEFGHJKLMNPQRSTUVW234", "id": 42, "message": "report_submitted" }
```

## Bảo mật

Chi tiết ở [SECURITY.md](SECURITY.md). Tóm tắt:

- Dữ liệu nhập được kiểm tra, truy vấn dùng prepared statement, hiển thị có escape.
- Tệp lưu theo mã SHA-256, chỉ nhận phần mở rộng cho phép, thư mục có `.htaccess` chặn truy cập.
- Giới hạn mặc định 10 lượt mỗi giờ cho một địa chỉ, chỉnh được.
- Có mã CSRF theo phiên. Mã nhúng ký HMAC, thu hồi có hiệu lực ngay.

## Tác vụ hằng ngày

1. Xoá bộ đếm giới hạn lượt cũ hơn 24 giờ.
2. Xoá tệp không còn thuộc báo cáo nào.
3. Tự đóng báo cáo `new` quá `auto_close_after_days` ngày (mặc định 30).
4. Đánh dấu thu hồi các mã nhúng đã hết hạn.

## Ngôn ngữ

Có sẵn tiếng Anh và tiếng Việt. Biểu mẫu nhúng chọn theo `Accept-Language`, hoặc đặt cố định bằng `language_default`.

## Lịch sử thay đổi

Bản hiện tại là 1.0.2. Xem [CHANGELOG.md](CHANGELOG.md).

## Giấy phép

Giấy phép kép, xem [LICENSE](LICENSE): MIT cho đơn vị được cấp phép dùng nội bộ, và thoả thuận thương mại riêng khi phân phối lại, cấp phép lại hoặc đưa vào sản phẩm HostBill bán ra. Liên hệ: sales@photuesoftware.com. Ghi công bên thứ ba ở [NOTICE](NOTICE).

## Tài liệu dự án

[Giấy phép](LICENSE) · [Thông báo pháp lý](NOTICE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md) · [Nhật ký thay đổi](CHANGELOG.md)
