# Ngân hàng đề SOICT

Kho dữ liệu đề thi, đáp án, lời giải và ghi chú chung (tách riêng với dữ liệu làm bài cá nhân lưu trên IndexedDB của từng người dùng).

## Cấu trúc thư mục
```text
data/
  manifest.json                       # Mục lục hiển thị trên tab Đóng góp
  subjects/<subject_id>.json          # Thông tin môn học
  exams/<subject_id>/<exam_id>.json   # Đề thi + danh sách câu hỏi/lời giải
  notes/<subject_id>/<note_id>.json   # Ghi chú chung
images/
  <image_key>.webp                    # Ảnh nén gọn (≤ 350 KB/file)
```

## Cách đóng góp (Pull Request)
1. Fork repo này.
2. Từ web luyện thi, vào tab **Đóng góp** → **Xuất gói PR (.zip)** (ảnh tự động nén WebP).
3. Giải nén vào repo fork, cập nhật `data/manifest.json` (ghi rõ `contributor` là username GitHub của bạn).
4. Mở Pull Request kèm **link/file PDF hoặc ảnh đề gốc** để mọi người đối chiếu trước khi duyệt merge.

GitHub Actions (`.github/workflows/validate-pr.yml`) tự kiểm tra cú pháp JSON, trùng ID, metadata bắt buộc và dung lượng ảnh ≤ 350 KB. Các cảnh báo thiếu đáp án/nguồn sẽ hiện màu vàng để người duyệt soi kỹ.
