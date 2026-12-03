# Hưng tibi · HUMAN INSIGHT OS

Trang tổng quan tập trung cho 5 công cụ HTML độc lập. Giao diện được thiết kế theo phong cách dark knowledge dashboard, sử dụng xanh than `#13293D`, vàng đồng `#B68A43` và trắng kem `#FFF7EA`.

## Cấu trúc

```text
Human-Insight-OS/
├── index.html          (trang dẫn đường, mở đầu hành trình)
├── thu-vien.html       (thư viện công cụ)
└── tools/
    ├── than-so-hoc.html
    ├── disc.html
    ├── mbti.html
    ├── banh-xe-cuoc-doi.html
    └── he-thong-gia-tri.html
```

## Triển khai GitHub Pages

1. Giải nén file ZIP.
2. Tạo repository GitHub (ví dụ `human-insight-os`).
3. Upload **toàn bộ nội dung bên trong thư mục `Human-Insight-OS`** lên thư mục gốc repository. Đảm bảo `index.html` nằm ngay ở thư mục gốc và thư mục `tools` nằm cùng cấp.
4. Mở **Settings → Pages**.
5. Trong **Build and deployment**, chọn **Deploy from a branch**.
6. Chọn branch `main`, folder `/(root)`, rồi nhấn **Save**.
7. Mở URL GitHub Pages được cung cấp, thường có dạng `https://TEN-GITHUB.github.io/human-insight-os/`.

## Tính năng trang tổng quan

- Tìm kiếm công cụ theo tên và chủ đề.
- Lọc theo nhóm khám phá.
- Mở từng công cụ ngay trong trang bằng iframe.
- Quay lại trang tổng quan và hỗ trợ nút Back/Forward của trình duyệt.
- Responsive cho desktop, tablet và điện thoại.
- Không cần đăng nhập, máy chủ, cơ sở dữ liệu hoặc backend.

Các file HTML gốc trong `tools/` được giữ nguyên; dashboard chỉ đóng vai trò điều hướng và hiển thị.


## Đồng bộ giao diện
Toàn bộ 5 công cụ con đã được đồng bộ bảng màu xanh than #13293D, xanh lớp #1C3B52, vàng đồng #B68A43 và trắng kem #FFF7EA. Các chế độ in/PDF được giữ riêng để đảm bảo báo cáo dễ đọc.
