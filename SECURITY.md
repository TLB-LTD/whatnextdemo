# SECURITY.md — WhatNext demo

Người chịu trách nhiệm: chủ dự án (chốt 2026-12-25). Cập nhật: 2026-12-25.

Demo tĩnh công khai trên GitHub Pages: không backend, không đăng nhập, không thu dữ liệu. Trạng thái chỉ nằm trong `localStorage` của trình duyệt người xem. Font tải từ Google Fonts.

- Chỉ đưa vào repo dữ liệu hư cấu. Không đưa secret, dữ liệu thật hay địa chỉ hệ thống nội bộ.
- Kiểm trước khi push: `.\security-check.ps1` (Gitleaks, Semgrep).

## Báo lỗ hổng

Người trong nhóm mở issue ở tracker riêng tư của TLB. Không mô tả lỗ hổng hay kèm dữ liệu nhạy cảm trong issue công khai của repo này.
