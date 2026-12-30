# Phiếu kết quả đo trang cũ

Họ tên: Lê Trọng Quang
Lớp: ...
Trình duyệt và phiên bản: Chromium 157 (theo đề mẫu)

| Việc đo (chế độ thiết bị, 390 px) | Kết quả bạn thấy |
|---|---|
| Trang cũ, chưa có thẻ viewport: thẻ Console gõ `innerWidth` (bề rộng trang dựng) | 980px |
| Sau khi thêm thẻ viewport, trước khi xóa Bố cục cũ: trang rộng bao nhiêu (gõ `document.documentElement.scrollWidth`); khối nào thò ra mép phải | 512px. Khung lọc 240px và thẻ sản phẩm 200px làm tràn mép phải màn hình. |
| Cùng lúc đó: chiều cao một liên kết menu và nút "Thêm vào giỏ" (rê chuột trong thẻ Elements) | Liên kết menu có cỡ chữ 14px, bị xuống hai dòng. Nút Thêm vào giỏ cao 25px. |
| Sau khi làm xong bài: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px | innerWidth = 390px, scrollWidth = 390px. Trang không còn bị tràn ngang. |