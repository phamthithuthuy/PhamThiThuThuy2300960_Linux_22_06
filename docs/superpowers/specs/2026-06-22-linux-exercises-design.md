# Thiết kế bài tập Linux ngày 22/06

## Mục tiêu

Tạo repository public `PhamThiThuThuy2300960_Linux_22_06` cho sinh viên Phạm Thị Thu Thủy, mã sinh viên 2300960, giải đầy đủ Đề số 4 và Đề số 5. Repository có mã nguồn chạy được, dữ liệu và kết quả CSV, tài liệu hướng dẫn, sơ đồ PlantUML và ảnh chụp mã nguồn.

## Cấu trúc

- `De_4/`: `marks.csv`, `marks2.csv`, các file kết quả CSV, `factorial.py`, `network_info.sh`, `number_check.sh` và file PlantUML của các chương trình có luồng xử lý.
- `De_5/`: `books.csv`, `books2.csv`, các file kết quả CSV, `sum_digits.py`, `user_check.sh`, `for_loop_example.sh` và file PlantUML tương ứng.
- `assets/`: ảnh PNG sơ đồ tạo bằng PlantUML CLI và ảnh PNG mã nguồn tạo bằng Silicon CLI.
- `tests/`: kiểm thử tự động hành vi của chương trình Python, Bash và nội dung CSV đầu ra.
- `README.md`: thông tin sinh viên, cấu trúc, lời giải từng câu, lệnh thực thi và hình minh họa.

## Dữ liệu và xử lý

CSV dùng dấu phẩy, có dòng tiêu đề và dữ liệu tiếng Việt không dấu để tương thích trực tiếp với `cut`, `sort` và `grep` trong môi trường shell. Mỗi file nguồn có ít nhất năm dòng dữ liệu.

- Đề 4 dùng `cut -d',' -f4,5` tạo `mark_extract.csv`, `cat` tạo `all_marks.csv`, và `grep` với biểu thức điểm từ 8 đến 10 tạo `high_scores.csv` mà vẫn giữ tiêu đề.
- Đề 5 dùng `cut -d',' -f1,5` tạo `pages.csv`, `tail -n 4` hiển thị bốn dòng cuối, `cat` tạo `library.csv`, và `sort` số theo cột 3 để tạo kết quả thư viện được sắp xếp có tiêu đề.

Các lệnh tạo kết quả được ghi rõ trong README và chạy thật để các file kết quả trong repository khớp với dữ liệu nguồn.

## Chương trình

- `factorial.py` nhận số nguyên không âm, tính giai thừa bằng vòng lặp; số âm bị từ chối bằng thông báo rõ ràng.
- `network_info.sh` in địa chỉ IP từ `hostname -I` và tên host từ `hostname`.
- `number_check.sh` nhận một số nguyên, xác định chẵn/lẻ và dương/âm; số 0 được mô tả là không âm, không dương và là số chẵn.
- `sum_digits.py` nhận số nguyên dương và tính tổng chữ số; dữ liệu không dương bị từ chối.
- `user_check.sh` kiểm tra user bằng `id`; in đúng `User hợp lệ` hoặc `User không tồn tại`.
- `for_loop_example.sh` in bảng `2^n` với `n` từ 0 đến 10.

## Sơ đồ và ảnh mã nguồn

Các chương trình có nhập liệu hoặc rẽ nhánh/vòng lặp được mô tả bằng activity diagram PlantUML. PNG được tạo bằng lệnh `plantumlcli`; nếu executable không nằm trong `PATH`, dùng đúng package CLI qua trình chạy package nhưng vẫn giữ PlantUML CLI là công cụ render.

Silicon CLI chụp từng file Python và Bash thành PNG với cấu hình hiển thị thống nhất. README liên kết các ảnh theo từng đề và từng câu.

## Kiểm thử và tiêu chí hoàn thành

- Kiểm thử chạy chương trình với đầu vào đại diện và biên: giai thừa 0/5/số âm, tổng chữ số, phân loại số, user tồn tại/không tồn tại và đủ 11 dòng lũy thừa.
- Kiểm tra cú pháp Bash bằng `bash -n` và Python bằng `python3 -m py_compile`.
- Kiểm tra CSV đầu ra bằng so sánh nội dung mong đợi.
- Xác nhận toàn bộ ảnh PNG tồn tại và đọc được.
- Commit toàn bộ nội dung, tạo GitHub repository public với mô tả `Phạm Thị Thu Thủy - 2300960`, push nhánh `main`, rồi xác nhận URL truy cập được.
