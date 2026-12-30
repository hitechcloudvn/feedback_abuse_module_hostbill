<p align="center"><img src="images/banner-vi.png" alt="Góp ý và báo cáo lạm dụng cho HostBill"></p>

# Showcase: Góp ý và báo cáo lạm dụng cho HostBill

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Một module HostBill nhận góp ý và báo cáo phishing, malware, spam, lạm dụng mạng.

Tải về: [PowerPoint](feedback_abuse_module_hostbill-vi.pptx) · [PDF](feedback_abuse_module_hostbill-vi.pdf)

## Báo cáo lạm dụng không có hàng đợi

| Trước đây | Với dự án này |
| --- | --- |
| Báo cáo gửi đến thiếu URL, thiếu liên hệ | Biểu mẫu hỏi đúng những gì nhân viên cần |
| Không rõ ai đang xử lý báo cáo nào | Báo cáo, ghi chú, thay đổi đều nằm trong HostBill |
| Người gửi không biết kết quả ra sao | Mã công khai cho xem tình trạng hiện tại |

## Module làm gì

<img src="images/features-vi.png" alt="Bảy loại báo cáo; Tệp đính kèm; Nhúng vào nơi khác; Giới hạn số lượt; Báo cho nhân viên; Hai ngôn ngữ">

## Đường đi của một báo cáo

<img src="images/flow-vi.png" alt="Gửi → Kiểm tra → Xử lý → Đóng">

## Các thư mục chính

| Thành phần | Nhiệm vụ |
| --- | --- |
| admin/, user/ | Màn hình cho nhân viên và biểu mẫu công khai |
| widgets/ | Widget khu vực khách hàng và mẫu iframe |
| api/ | Gửi báo cáo, tra tình trạng, danh sách loại |
| lib/ | Nhận báo cáo, lưu tệp, mã nhúng, giới hạn lượt |
| cron/ | Dọn dẹp hằng ngày và tự đóng |
| install.sql | Sáu bảng, chạy lại không hỏng dữ liệu |

## Thiết lập

1. Chép module vào includes/modules/Other/
2. Cài trong Settings, Modules
3. Đặt email nhận tin, khoá HMAC và thư mục lưu tệp
4. Đặt widget biểu mẫu vào cổng khách hàng

```bash
cp -r feedback_abuse_module_hostbill \
  <hostbill>/includes/modules/Other/feedback_abuse

# install it: HostBill Admin, Settings, Modules

curl https://<hostbill>/api/feedback_abuse/types

curl -X POST https://<hostbill>/api/feedback_abuse/submit \
  -H "X-Embed-Token: <token_id>.<hmac>" \
  -H "X-Embed-Origin: widget.example.com" \
  -F type=phishing -F full_name="..." -F email="..."
```

## Trước khi mở biểu mẫu

- **Để tệp ngoài web root.** Tệp .htaccess không có tác dụng trên nginx
- **Không quét mã độc.** Tệp chỉ bị giới hạn theo loại, chưa được quét virus
- **Phân phối lại cần hợp đồng.** Dùng nội bộ theo MIT, bán lại cần thoả thuận riêng

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](feedback_abuse_module_hostbill-vi.pdf)
