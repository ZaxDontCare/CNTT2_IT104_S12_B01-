# Phiếu kết quả đo trang cũ

Họ tên: ...
Lớp: ...
Trình duyệt và phiên bản (chrome://version hoặc edge://version): ...

| Việc đo (chế độ thiết bị, 390 px) | Kết quả bạn thấy |
|---|---|
| Trang cũ, chưa có thẻ viewport: thẻ Console gõ `innerWidth` (bề rộng trang dựng) |  980 px (số liệu mẫu) |
| Sau khi thêm thẻ viewport, trước khi xóa Bố cục cũ: trang rộng bao nhiêu (gõ `document.documentElement.scrollWidth`); khối nào thò ra mép phải |  512 px; khung lọc và thẻ sản phẩm vượt mép phải (số liệu mẫu) |
| Cùng lúc đó: chiều cao một liên kết menu và nút "Thêm vào giỏ" (rê chuột trong thẻ Elements) |  Menu: chữ 14 px, xuống dòng; chiều cao cần đo thực tế. Nút Thêm vào giỏ: khoảng 25 px (số liệu mẫu). |
| Sau khi làm xong bài: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px |  innerWidth = 390 px; scrollWidth = 390 px (số liệu mẫu) |

*Lưu ý: số liệu tham chiếu từ đề bài, chưa đo trực tiếp trên trình duyệt.*
