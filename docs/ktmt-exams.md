# Đề Kiến trúc máy tính IT3030

7 PDF nguồn, 468 câu đang giữ; đã bỏ 10 mục không có đủ đề sau khi crop và đối chiếu nguồn. ID câu được giữ nguyên, không đánh lại số.

Đã crop lại 76 câu ở 350–400 dpi, chạy OCR lại và đối chiếu ảnh nhúng gốc. Nhiều ảnh bị cắt ở trang in nhưng ảnh nhúng vẫn đủ; đã chép lại mã, bảng và các phương án. Các câu không có đáp án gốc vẫn được giải. Câu tự luận giữ `answer: null` để người học tự chấm theo lời giải.

Lời giải ban đầu từ NotebookLM; đợt bổ sung dùng Gemini trong notebook **Kiến trúc máy tính**, có 11 nguồn gồm CA.RISCV.2025-CH0…CH8. Lời giải do AI đề xuất, chưa phải đáp án chính thức của giảng viên. Bản 20252 lặp lại P1/P2; các câu trùng dùng chung nội dung/lời giải đã phục hồi.

| Bộ đề | Tổng câu | Tự luận | Có lời giải | MCQ thiếu đáp án | Còn cần duyệt |
| --- | ---: | ---: | ---: | ---: | ---: |
| `ktmt_20241` | 20 | 5 | 20 | 0 | 0 |
| `ktmt_20242` | 34 | 9 | 34 | 0 | 0 |
| `ktmt_20251` | 32 | 13 | 32 | 0 | 0 |
| `ktmt_on_tap_20251` | 74 | 30 | 74 | 0 | 2 |
| `ktmt_on_tap_20252` | 154 | 52 | 154 | 0 | 4 |
| `ktmt_p1` | 78 | 22 | 78 | 0 | 2 |
| `ktmt_p2` | 76 | 30 | 76 | 0 | 2 |

## Các mục đã loại

- `ktmt_20241_08`: Ảnh chụp gốc bị cắt mất đề/mã/yêu cầu; crop 400 dpi không phục hồi được phần ngoài ảnh.
- `ktmt_20241_10`: Ảnh chụp gốc bị cắt mất đề/mã/yêu cầu; crop 400 dpi không phục hồi được phần ngoài ảnh.
- `ktmt_20241_16`: Ảnh chụp gốc bị cắt mất đề/mã/yêu cầu; crop 400 dpi không phục hồi được phần ngoài ảnh.
- `ktmt_20241_20`: Ảnh chụp gốc bị cắt mất đề/mã/yêu cầu; crop 400 dpi không phục hồi được phần ngoài ảnh.
- `ktmt_20242_05`: PDF gốc thiếu giá trị ban đầu, câu lệnh hoặc phần yêu cầu; đã đối chiếu crop 350 dpi.
- `ktmt_20242_10`: PDF gốc thiếu giá trị ban đầu, câu lệnh hoặc phần yêu cầu; đã đối chiếu crop 350 dpi.
- `ktmt_20242_20`: PDF gốc thiếu giá trị ban đầu, câu lệnh hoặc phần yêu cầu; đã đối chiếu crop 350 dpi.
- `ktmt_20242_23`: PDF gốc thiếu giá trị ban đầu, câu lệnh hoặc phần yêu cầu; đã đối chiếu crop 350 dpi.
- `ktmt_on_tap_20251_13`: Bản in gốc không chứa đề hoặc các ảnh phương án; không đủ căn cứ xác nhận bản tương ứng để phục hồi.
- `ktmt_on_tap_20251_24`: Bản in gốc không chứa đề hoặc các ảnh phương án; không đủ căn cứ xác nhận bản tương ứng để phục hồi.

## Các câu còn cần người duyệt

Các cờ còn lại liên quan đến giả thiết của đề: mô hình xử lý nhánh pipeline, quy tắc căn hàng khi `sw`, hoặc lựa chọn cấp phát stack 4/8 byte. Lời giải đã nêu kết quả và điều kiện áp dụng.

- `ktmt_p1_28`
- `ktmt_p1_31`
- `ktmt_on_tap_20252_p1_28`
- `ktmt_on_tap_20252_p1_31`
- `ktmt_on_tap_20252_p2_40`
- `ktmt_on_tap_20252_p2_70`
- `ktmt_on_tap_20251_11`
- `ktmt_on_tap_20251_62`
- `ktmt_p2_40`
- `ktmt_p2_70`

## Điều chỉnh hình thức

`ktmt_20241_02` có đủ mã máy để giải nhưng ảnh gốc cắt mất các lựa chọn, nên chuyển sang tự luận giữ nguyên yêu cầu giải mã lệnh. Không thêm dữ kiện hoặc phương án bị mất. Các câu in kết quả mất hình được phục hồi từ bản P1/P2 có cùng nội dung khi đối chiếu được.
