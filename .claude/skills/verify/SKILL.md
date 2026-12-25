---
name: verify
description: Chạy demo tĩnh WhatNext trong trình duyệt để kiểm một thay đổi trước khi merge. Dùng khi sắp báo xong, mở PR hoặc merge vào main (merge là lên GitHub Pages ngay).
---

# Verify — wn-demo

1. `node scripts/check.mjs` phải qua; `.\security-check.ps1` để quét secret.
2. `python -m http.server 8080`, mở `http://localhost:8080/` (không mở bằng `file://`). Không cần tài khoản.
3. Đi luồng đã đụng; đụng phần chung thì đi cả ba vai: soạn truyện → duyệt → đọc ở thư viện, rồi bấm Đặt lại demo.
4. Mở `#/tu-kiem-tra`: 0 lỗi. Đụng token: trang Hệ thiết kế đạt 20/20 cặp tương phản.
5. Console không có lỗi; xem light, dark và bề ngang điện thoại.
6. Site công khai: chỉ dữ liệu hư cấu, không secret. Tắt server mình đã bật.

Báo cáo đã đi gì, thấy gì. Không chạy được thì nói thẳng kèm lỗi.

Chưa chạy thử: máy bận, chưa tới lượt chạy
