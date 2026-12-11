# 3D Print Business Kit — Free (Tiếng Việt)

Công cụ tính giá thành và báo giá in 3D FDM, dành cho xưởng nhỏ tại Việt Nam. Chạy offline trong trình duyệt, không cần tài khoản. Tất cả đơn giá dùng VND.

**[Tải bản miễn phí v1.0.0-beta (ZIP)](https://github.com/ilgtimh123/3d-print-business-kit-free/releases/download/v1.0.0-beta/3d-print-business-kit-free-v1.zip)** · [Release notes](https://github.com/ilgtimh123/3d-print-business-kit-free/releases/tag/v1.0.0-beta)

**[Dùng trực tuyến (beta)](https://income.dichvusinhvien.id.vn/print3d.html)** · [Trang chủ Business Kit](https://income.dichvusinhvien.id.vn/). Nếu website gián đoạn, dùng bản ZIP offline bên dưới. Chưa nhận thanh toán.

## Sử dụng

1. Tải và giải nén ZIP.
2. Mở `print3d.html` trong trình duyệt hiện đại hoặc `index.html` để đọc hướng dẫn.
3. Nhập số liệu từ slicer, chi phí vật liệu, điện, hao mòn, tỷ lệ in lỗi, hậu kỳ, đóng gói và biên lãi góp mục tiêu.

## Ví dụ minh họa

| Khoản mục | VND |
|---|---:|
| 100 g nhựa, 250.000 đ/kg | 25.000 |
| 3 giờ in, 150 W, 3.000 đ/kWh | 1.350 |
| Hao mòn 5.000 đ/giờ | 15.000 |
| Dự phòng in lỗi 10% | 4.594 |
| Hậu kỳ và đóng gói | 20.000 |
| Giá thành kỳ vọng | 65.944 |
| Giá bán làm tròn, biên lãi góp mục tiêu 30% | 95.000 |

Các số liệu trên là giả định, chưa gồm thuế, vận chuyển và chi phí cố định khác. Mô hình giả định chi phí mỗi lần in thử giống nhau. Không phải báo giá ràng buộc hay tư vấn kế toán.

## Hướng dẫn định giá và phân tích độ nhạy

[Xem hướng dẫn tính giá in 3D FDM bằng tiếng Việt](https://income.dichvusinhvien.id.vn/print3d-guide.html). Hướng dẫn giải thích chi phí kỳ vọng khi in lại, biên lãi góp, phí trên doanh thu và ví dụ giá bán làm tròn. Với các giả định của ví dụ trên, giá tham khảo khi tỷ lệ lỗi 20% và phí 5% là 111.000 VND mỗi sản phẩm. Đây là số liệu giả định, không phải giá thị trường.

## English summary

Free Vietnamese-language offline FDM quotation calculator. Monetary inputs and results use VND, with prices rounded up to 1,000 VND. It estimates print-attempt costs, retries, labor, packaging, revenue fees and contribution margin. No currency conversion or payment processing. See the [Vietnamese worked guide](https://income.dichvusinhvien.id.vn/print3d-guide.html) and the [English engineering note](docs/quotation-model-validation.md) for the model, assumptions and reproducible checks.

## Quality and feedback

AI-assisted development. The beta release has ten recorded pure JavaScript calculation tests. The separately deployed web calculator has since been checked for browser layout, quote updates, clipboard text (normalizing Windows line endings), and invocation of the print command. These checks do not certify the archived ZIP, actual PDF output or physical print costs. Free beta distribution, not an open-source license declaration. Please use synthetic costs and dimensions for any public feedback; never post customer details, confidential models or payment information. No orders or payments are accepted here.

SHA-256 of ZIP: `7b6b737871ecb19626e6d12f3624dc4cce1b8e1c63e1c8f8358196fa60e7186c`
