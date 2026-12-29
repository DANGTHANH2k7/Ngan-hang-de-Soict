# Sửa lỗi câu hỏi AI theo PDF nguồn

Đối chiếu 9 PDF người dùng cung cấp với dữ liệu AI đang có trên `main`. PR này chỉ sửa 4 file có lỗi xác nhận: 20211, 20221, 20232_2 và 20241_2. Giữ nguyên ID và số lượng câu. Các ảnh nhúng/crop được đọc trực tiếp; không dùng dấu chọn có sẵn trong ảnh làm đáp án.

## Các sửa đổi nội dung, đáp án và hình

| ID | Lỗi và cách sửa | Nguồn đối chiếu |
| --- | --- | --- |
| `ai_20211_10` | Có ba phương án đúng nhưng lời giải cũ ép chọn A. Bản luyện cho chọn A,B,C và nêu rõ đề gốc để chọn một. | 20211, Question 10, trang 6 |
| `ai_20211_20` | Lời giải cũ bỏ qua chữ “hoặc bằng” ở phương án B. Giải thích chính xác việc dừng ở cao nguyên; giữ cờ vì đề diễn đạt không chuẩn. | 20211, Question 20, trang 9 |
| `ai_20211_29` | C và D đều là hệ quả logic đúng; sửa bản luyện để nhận C,D thay vì ép chọn D. | 20211, Question 29, trang 13 |
| `ai_20221_39` | Đề có checkbox và ghi chọn nhiều, nhưng dữ liệu để chọn một. Khôi phục A,D. | 20221, Question 39 |
| `ai_ai_20232_2_03` | Có cây và yêu cầu đầy đủ, nhưng camera chỉ chụp một lựa chọn, JSON trắc nghiệm lại không có phương án. Gắn hình crop, chuyển sang tự luận tự chấm; lời giải có thứ tự duyệt và đường đi. | 20232, trang 2 |
| `ai_ai_20232_2_10` | BFS: đáp án chỉ lưu A dù A,B đúng. Khôi phục chọn nhiều A,B. | 20232, trang 7 |
| `ai_ai_20232_2_13` | Hai biểu thức hằng đúng A,B nhưng chỉ lưu A. Khôi phục chọn nhiều. | 20232, trang 9 |
| `ai_ai_20232_2_14` | OCR mất ∀, ∧ và →. Khôi phục bốn công thức. A,D cùng diễn đạt đúng với nghĩa các vị từ trong đề; bản luyện nhận cả hai và giải thích khác biệt với nút chọn một ở nguồn. | 20232, trang 9 |
| `ai_ai_20232_2_17` | Nguồn chỉ có 3 lựa chọn, JSON chèn thêm một lựa chọn “không đọc rõ”. Bỏ lựa chọn giả, đánh lại chữ cái đúng; đáp án B. | 20232, trang 12 |
| `ai_ai_20232_2_19` | Cờ có hình nhưng thiếu imageKey và nội dung báo mất đồ thị. Đã crop đúng đồ thị sáu bang, gắn ảnh và kiểm tra các cạnh. | 20232, trang 13 |
| `ai_ai_20232_2_24` | Mất ∃x và mất các đáp án C,E. Khôi phục công thức cùng chọn nhiều B,C,E. | 20232, trang 16 |
| `ai_ai_20232_2_25` | Ảnh cắt mất phần phương án dưới; giữ yêu cầu định nghĩa hàm A* dưới dạng tự luận có lời giải để tự chấm. | 20232, trang 16 |
| `ai_ai_20232_2_26` | Năm lựa chọn có checkbox nhưng chỉ lưu B. Bổ sung D (học sâu), chọn B,D. | 20232, trang 17 |
| `ai_ai_20232_2_30` | Khôi phục ¬C và phương án D=¬B∨D. Cả B,C không thuộc bao đóng hợp giải trực tiếp; còn xét hệ quả ngữ nghĩa thì cả bốn đều suy ra được. Giữ cờ vì câu chọn một không có đáp án duy nhất theo nguyên văn. | 20232, trang 19 |
| `ai_ai_20241_2_10` | Nội dung và phương án D trộn giữa hai bản khác nhau. Đồng bộ riêng câu 10 theo PDF 20241, giữ đáp án B và bỏ cảnh báo dựa trên bản khác. | 20241, trang 7 |

## Trường chế độ chọn bị thiếu

66 câu trong hai bộ `ai_20232_2` và `ai_20241_2` chưa có `selection_mode`. Đã thêm trường này theo loại câu; các câu có checkbox được đặt `multiple`, các câu còn lại là `single` hoặc tự luận như bảng trên. 55 câu trong số này chỉ thay đổi trường chế độ chọn, không sửa văn bản hay lời giải.

## Phân biệt các bản nguồn

PDF 20231 chứa ảnh đề trùng nhiều câu đang nằm trong bộ 20241_2, nhưng PDF 20241 có một số dữ kiện và lựa chọn khác. Không tự thay dữ kiện của câu đang đúng bằng một phiên bản khác. Ví dụ bài k-NN trong ảnh 20231 có điểm (6,5), còn bản chữ 20241 không có; hai bài vì thế có kết quả đếm láng giềng khác nhau. Với câu 10 được sửa trong PR này, cả đề và phương án đều lấy từ cùng bản chữ 20241.

Các bộ 20171, 20181, 20191 và 20201 đã được đối chiếu phần dữ liệu/cây/đồ thị tương ứng; không có sửa đổi được xác nhận trong đợt này. Không thêm một bộ 20231 mới.

## Kiểm tra

- Kiểm tra định dạng câu, chế độ chọn, chữ cái đáp án và mọi đường dẫn ảnh.
- Bảng chân lý kiểm tra các lựa chọn của câu 20211_10 và 20211_29.
- Bao đóng hợp giải độc lập kiểm tra câu 20232_30; không dùng phép làm yếu mệnh đề ngầm.
- Hai ảnh mới được mở kiểm tra để bảo đảm chỉ chứa hình, không dính câu hỏi hoặc phương án.

Đã đối chiếu thêm các câu dễ nhầm với Gemini trong notebook **Intro to AI**. Câu 20211_23 chưa có lỗi được xác nhận nên giữ nguyên đáp án cũ.
