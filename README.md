# Ngân hàng đề SOICT

Kho dữ liệu đề thi, đáp án, lời giải và ghi chú chung (tách riêng với dữ liệu làm bài cá nhân lưu trên IndexedDB của từng người dùng).

## Cấu trúc thư mục
```text
data/
  manifest.json                       # Mục lục tự động (không cần sửa tay)
  subjects/<subject_id>.json          # Thông tin môn học
  exams/<subject_id>/<exam_id>.json   # Đề thi + danh sách câu hỏi/lời giải
  notes/<subject_id>/<note_id>.json   # Ghi chú chung
images/
  <image_key>.webp                    # Ảnh nén gọn (≤ 350 KB/file)
```

## Cách đóng góp (không cần cài Git)
1. Từ web luyện thi, vào tab **Đóng góp** → chọn môn/đề/ghi chú → bấm **Xuất gói PR (.zip)** (ảnh tự động nén WebP).
2. Giải nén file `.zip`, sẽ được sẵn các file đúng cấu trúc `data/...` và `images/...`.
3. Vào repo này trên GitHub → bấm **Add file → Upload files** → kéo thả file vào đúng thư mục (GitHub sẽ **tự fork** và hiện nút tạo **Pull Request**).
4. Trong mô tả PR, dán **link/file PDF hoặc ảnh đề gốc** để mọi người đối chiếu.
5. GitHub Actions tự kiểm tra kỹ thuật (`validate-pr.yml`). Khi maintainer bấm **Merge**, `data/manifest.json` tự động cập nhật (`update-manifest.yml`).

> Người chỉ vào luyện đề **không cần tài khoản GitHub** — mở web là bấm **Kéo về** dùng ngay.
