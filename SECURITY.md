# SECURITY.md — WhatNext demo

Người chịu trách nhiệm: chưa chốt. Cập nhật: 2026-12-25.

Demo tĩnh công khai trên GitHub Pages: không backend, không đăng nhập, không thu dữ liệu. Trạng thái chỉ nằm trong `localStorage` của trình duyệt người xem. Font tải từ Google Fonts.

- Chỉ đưa vào repo dữ liệu hư cấu. Không đưa secret, dữ liệu thật hay địa chỉ hệ thống nội bộ.
- Kiểm trước khi push: `.\security-check.ps1` (Gitleaks, Semgrep).

## Báo lỗ hổng

Kênh nhận riêng: chưa chốt. Không kèm dữ liệu nhạy cảm vào issue công khai.
