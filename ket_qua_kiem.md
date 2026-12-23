# Phiếu kết quả kiểm

Họ tên: Chưa cung cấp
Lớp: Chưa cung cấp
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Electron 43.8.13 / Chromium 150.0.7871.250

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py` (số mục đạt) | 95/95 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | Chưa kiểm được: dịch vụ W3C HTML Validator đang ngoại tuyến do sự cố hệ thống |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | Chưa kiểm được: dịch vụ W3C CSS Validator đang ngoại tuyến do sự cố hệ thống |
| Hình hộp trong ngăn Computed của thẻ đèn K1 ở 390 px (bề rộng, đệm, viền) | Bề rộng 336 px; đệm 20 px mỗi bên; viền 1 px; chiều cao 387,8 px |
| Bề rộng thẻ khi tạm tắt dòng `box-sizing: border-box` của quy tắc `*` ở 390 px; trang có cuộn ngang không | Thẻ rộng 377,6 px; trang có cuộn ngang, `scrollWidth` 396 px lớn hơn `clientWidth` 390 px |
| Nhãn "SALE 30%" của đèn K1: cách mép trên và mép phải thẻ bao nhiêu px | Cách mép trên khoảng 12 px; cách mép phải khoảng 12 px |
| Nhãn khi tạm tắt `position: relative` của `.product-card`: nhãn chạy tới đâu | Nhãn chạy khỏi thẻ tới gần mép trên-mép phải khung nhìn; vị trí đo được x = 282,5 px, y = 12 px |
| Cuộn xuống đèn S3 ở 390 px: phần đầu trang ở đâu, có thẻ nào đè lên không | Khi cuộn đèn S3, phần đầu trang dính mép trên với `top: 0`, chiều cao 87,2 px; có bật `z-index: 10` thì không thẻ nào đè lên phần đầu trang |
| Tương phản chữ nhãn "SALE 30%" và chữ giá bán (tỷ lệ DevTools ghi) | Nhãn trắng trên đỏ son: 6,57 : 1; giá đỏ son trên nền trắng: 6,57 : 1 |
| Rendered Fonts của tên đèn K1 và của câu mô tả (tên phông) | Tên đèn: Quicksand; câu mô tả: Noto Sans |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | Không cuộn ngang ở 390 px (`scrollWidth` bằng phần nội dung 375 px) và không cuộn ngang ở 1280 px (`scrollWidth` 1265 px) |
