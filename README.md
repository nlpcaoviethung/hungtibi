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
    ├── cach-ban-tiep-nhan-thong-tin-vakad.html
    ├── hoa-giai-mau-thuan-moi-quan-he.html
    ├── cong-thuc-thanh-cong-tuyet-dinh.html
    ├── banh-xe-cuoc-doi.html
    ├── he-thong-gia-tri.html
    ├── xay-dung-mo-hinh-kinh-doanh.html
    ├── xoa-bo-suy-nghi-tieu-cuc.html
    └── xoa-bo-niem-tin-han-che.html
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

## Công cụ mới
`tools/cach-ban-tiep-nhan-thong-tin-vakad.html`: Cách bạn tiếp nhận thông tin (VAKAD), gồm trang giới thiệu, 5 câu xếp hạng 4-3-2-1 (theo tài liệu HD.10) và trang kết quả có radar, điểm 4 hệ, gợi ý và xuất PDF.
`tools/hoa-giai-mau-thuan-moi-quan-he.html`: Hóa giải mâu thuẫn Mối quan hệ, coaching theo kỹ thuật Vị trí nhận thức (HD.02): giới thiệu, hỏi đáp 4 vị trí, tổng hợp kết quả.
`tools/cong-thuc-thanh-cong-tuyet-dinh.html`: Công thức thành công tuyệt đỉnh (HD.08), gồm trang giới thiệu, 8 màn hình hỏi đáp (mục tiêu SMART, lý do, mức tự tin 1-100%, điều kiện để tự tin 100%, việc cần làm, xếp ưu tiên, mổ xẻ 3 việc đầu, cam kết hành động) và trang kết quả có đồng hồ tự tin, kế hoạch 3 ưu tiên, nhận xét, bước 9 đánh giá (thành công hoặc phản hồi, quay lại bước 5) và xuất PDF.
`tools/xoa-bo-niem-tin-han-che.html`: Xóa bỏ niềm tin hạn chế, theo tài liệu HD 02 "10 bước xóa bỏ niềm tin hạn chế" (NLP Master Practitioner): trang giới thiệu, hỏi đáp từng bước (niềm tin, cái giá, nguồn gốc, bằng chứng, thách thức, niềm tin mới, bài tập 5 phút có đồng hồ, bằng chứng mới, hành động, lợi ích 1-2-5 năm, chấm điểm lại) và trang kết quả riêng có điểm trước/sau, tổng hợp 10 bước, xuất PDF/.txt.

## Đồng nhất giao diện công cụ
Các công cụ con không còn khối logo + dòng "HƯNG TIBI · HUMAN INSIGHT OS" ở đầu trang (thanh trên cùng của thư viện đã hiển thị thương hiệu và tên công cụ). Tên công cụ nằm ở tiêu đề trang giới thiệu.

## Phân bổ công cụ theo "Con đường phía trước" (index.html, mục 2)
- Chặng 1 · Hiểu mình: Bánh xe cuộc đời + Hệ thống giá trị (chạy trong hành trình); tùy chọn thêm Thần số học, DISC, MBTI, VAKAD.
- Chặng 2 · Nhẹ lòng: Xóa bỏ suy nghĩ tiêu cực, Hóa giải mâu thuẫn Mối quan hệ.
- Chặng 3 · Tin vào mình: Xóa bỏ niềm tin hạn chế.
- Chặng 4 · Chọn hướng đi: Công thức thành công tuyệt đỉnh.
- Chặng 5 · Bắt tay làm: Xây dựng mô hình kinh doanh.
Bấm vào vòng tròn số trên đường đi sẽ hiện hộp chi tiết kèm link mở thẳng công cụ trong Thư viện (thu-vien.html#tên-công-cụ).

## Mục "Vì sao đáng để đi hết kho báu này?" (index.html, mục 1)
Giải thích giá trị của Human Insight OS so với bài test lẻ: có dẫn đường, nhiều lăng kính ghép lại, đi từ hiểu đến làm, nền kỹ thuật coaching/NLP, riêng tư, lưu kết quả PDF/txt. Có nút bắt đầu riêng (id go3). Thứ tự trang index: 1 Vì sao đáng đi hết kho báu; 2 Con đường phía trước; 3 Hành trình này dành cho ai (chân dung khách hàng); 4 Hành trình dẫn bạn đi như thế nào; 5 Một điều bạn nên nhớ.

## Nút bấm đồng nhất
Hai cấp nút, cùng hình dạng (bo góc 12px, có "gờ" đáy, ấn xuống khi hover/chạm) để nhận ra là bấm được:
- Nút chính (Bắt đầu, Tiếp theo, Xem kết quả, Lưu PDF...): nền vàng đồng #D4B87B, chữ xanh than #13293D.
- Nút phụ (Quay lại, Giới thiệu, Làm lại, Sao chép, Xem lại...): nền xanh lam #2B5673, chữ trắng kem, viền xanh nhạt.
CSS nằm ở khối <style id="hios-btn-unify"> cuối <head> của từng trang. Nút chọn đáp án, tab, bộ lọc, thẻ công cụ và nút đóng (x) giữ kiểu riêng.

## Bản đồ cá nhân của bạn (ban-do.html)
Trang tổng hợp theo hướng "tảng băng": đọc kết quả của 11 công cụ ngay trong trình duyệt (localStorage, không máy chủ), xếp vào 5 tầng, vẽ radar Bánh xe, rồi chạy bộ quy tắc điểm hội tụ / điểm lệch (mỗi điểm có câu hỏi suy ngẫm và việc nhỏ cho 7 ngày) và liệt kê vùng chưa soi. Có nút lưu PDF và gửi Zalo.
- Khóa dữ liệu đọc: hios_start_v1 (Bánh xe, Hệ thống giá trị), hio_reframe3, hio_conflict_v1, hio_belief1, hio_formula_v1, hio_bm.
- Khóa mới hios_res_v1: DISC, MBTI, VAKAD, Thần số học (chỉ lưu số chủ đạo, không lưu họ tên hay ngày sinh).
- Bộ quy tắc nằm ở mảng RULES trong ban-do.html; thêm quy tắc mới bằng cách thêm một phần tử {k,ok,t,x,q,a}.
- Lối vào: thẻ "Bản đồ cá nhân của bạn" trong Thư viện và liên kết trên đầu index.html.
