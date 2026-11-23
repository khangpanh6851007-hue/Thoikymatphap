# Thời Kỳ Mạt Pháp 2026 – Hành Trình Tỉnh Thức

Website tĩnh tiếng Việt về học Phật, chánh niệm và thực hành thiện lành.

## Tính năng

- Giao diện tối, hiệu ứng màu vàng kim và xanh ngọc, tương thích điện thoại.
- Giới thiệu thời kỳ Mạt Pháp theo hướng chiêm nghiệm và giáo dục.
- Nội dung tự quán chiếu về nghiệp qua thân, khẩu, ý (không chấm điểm nghiệp).
- Chế độ thức tỉnh và bài thực tập chánh niệm một phút.
- Gieo thông điệp tỉnh thức ngẫu nhiên.
- Thư viện danh mục kinh Phật và chủ đề pháp thoại tham khảo.
- Lịch tu tập 365 ngày năm 2026, đánh dấu tiến độ.
- Đọc nội dung bằng Speech Synthesis của trình duyệt/thiết bị.
- Nhật ký hồi hướng lưu cục bộ trên trình duyệt.

## Cấu trúc triển khai

```text
.
├── index_nang_cap_2026.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

Workflow GitHub Pages sẽ đóng gói `index_nang_cap_2026.html` thành `index.html` khi triển khai.

## Chạy thử trên máy

Mở `index_nang_cap_2026.html` bằng trình duyệt hiện đại. Một số tính năng như đọc giọng nói phụ thuộc vào hỗ trợ của trình duyệt và giọng tiếng Việt được cài trên thiết bị.

## Đưa lên GitHub Pages

1. Tạo một repository GitHub mới.
2. Tải `index_nang_cap_2026.html`, `README.md` và thư mục `.github/workflows/` lên repository.
3. Mở **Settings → Pages**.
4. Trong **Build and deployment**, chọn **GitHub Actions** làm nguồn triển khai.
5. Vào tab **Actions**, chờ workflow **Deploy static website to GitHub Pages** chạy thành công.
6. Mở địa chỉ Pages được GitHub hiển thị trong **Settings → Pages**.

## Lưu ý kỹ thuật

- Đây là website tĩnh, không cần máy chủ backend hoặc bước build.
- Dữ liệu lịch tu tập và nhật ký được lưu trong `localStorage` của trình duyệt hiện tại; xóa dữ liệu trình duyệt có thể làm mất dữ liệu.
- Tính năng đọc là giọng đọc hệ thống qua Web Speech API, không phải dịch vụ AI cloud và không cần API key.
- Nội dung Phật học trên trang là nội dung giới thiệu/chiêm nghiệm; nên đối chiếu bản dịch và nguồn kinh điển khi dùng cho nghiên cứu hoặc trích dẫn.
