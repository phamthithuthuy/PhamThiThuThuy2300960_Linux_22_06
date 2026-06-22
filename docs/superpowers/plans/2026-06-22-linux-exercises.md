# Linux Exercises Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Hoàn thiện và xuất bản bài giải Đề 4, Đề 5 cho Phạm Thị Thu Thủy (2300960), kèm sơ đồ PlantUML và ảnh mã nguồn Silicon.

**Architecture:** Mỗi đề nằm trong một thư mục độc lập chứa dữ liệu, kết quả và chương trình. Một bộ kiểm thử shell ở `tests/run_tests.sh` chạy chương trình như người dùng thật và xác minh nội dung đầu ra; README tổng hợp lệnh Linux cùng hình ảnh trong `assets/`.

**Tech Stack:** Bash, Python 3, GNU coreutils, PlantUML CLI, Silicon CLI, Git, GitHub CLI.

---

### Task 1: Bộ kiểm thử hành vi

**Files:**
- Create: `tests/run_tests.sh`

- [ ] **Step 1: Viết kiểm thử thất bại**

Tạo script kiểm tra file bắt buộc, cú pháp Bash/Python, đầu ra `factorial.py`, `sum_digits.py`, `number_check.sh`, `user_check.sh`, `for_loop_example.sh`, cấu trúc CSV và kết quả sắp xếp/lọc.

- [ ] **Step 2: Chạy để xác nhận RED**

Run: `bash tests/run_tests.sh`
Expected: FAIL do các file bài làm chưa tồn tại.

### Task 2: Dữ liệu CSV và kết quả lệnh Linux

**Files:**
- Create: `De_4/marks.csv`
- Create: `De_4/marks2.csv`
- Create: `De_4/mark_extract.csv`
- Create: `De_4/all_marks.csv`
- Create: `De_4/high_scores.csv`
- Create: `De_5/books.csv`
- Create: `De_5/books2.csv`
- Create: `De_5/pages.csv`
- Create: `De_5/library.csv`
- Create: `De_5/library_sorted.csv`

- [ ] **Step 1: Tạo dữ liệu nguồn tối thiểu**

Dùng CSV có tiêu đề, tối thiểu năm dòng mỗi file chính và các giá trị đủ để kiểm tra điểm dưới/trên 8 cùng năm xuất bản không theo thứ tự.

- [ ] **Step 2: Sinh kết quả bằng `cut`, `cat`, `grep`, `tail`, `sort`**

Run các lệnh được yêu cầu từ từng thư mục đề, tránh sao chép tiêu đề giữa hai file khi nối.

- [ ] **Step 3: Chạy kiểm thử CSV**

Run: `bash tests/run_tests.sh`
Expected: phần CSV PASS; phần chương trình vẫn FAIL.

### Task 3: Chương trình Python và Bash

**Files:**
- Create: `De_4/factorial.py`
- Create: `De_4/network_info.sh`
- Create: `De_4/number_check.sh`
- Create: `De_5/sum_digits.py`
- Create: `De_5/user_check.sh`
- Create: `De_5/for_loop_example.sh`

- [ ] **Step 1: Viết triển khai tối thiểu**

Mỗi file chỉ thực hiện đúng yêu cầu và xử lý các biên đã khóa trong đặc tả. Dùng vòng lặp rõ ràng cho giai thừa, tổng chữ số và bảng lũy thừa.

- [ ] **Step 2: Cấp quyền và chạy GREEN**

Run: `chmod +x De_4/*.py De_4/*.sh De_5/*.py De_5/*.sh && bash tests/run_tests.sh`
Expected: tất cả kiểm thử hành vi PASS.

### Task 4: PlantUML và Silicon

**Files:**
- Create: `diagrams/*.puml`
- Create: `assets/diagram-*.png`
- Create: `assets/code-*.png`

- [ ] **Step 1: Tạo activity diagram**

Tạo một sơ đồ cho mỗi chương trình có logic xử lý; nội dung bám sát mã nguồn.

- [ ] **Step 2: Render bằng PlantUML CLI**

Run: `plantumlcli ...` với toàn bộ `.puml`.
Expected: ảnh PNG hợp lệ trong `assets/`.

- [ ] **Step 3: Chụp code bằng Silicon CLI**

Run: `silicon --output assets/code-<name>.png <source>` cho sáu file chương trình.
Expected: sáu ảnh PNG hợp lệ.

### Task 5: README và xuất bản

**Files:**
- Create: `README.md`

- [ ] **Step 1: Viết README**

Ghi thông tin sinh viên, cây thư mục, lệnh cho từng câu, cách chạy, kết quả mẫu và nhúng ảnh tương ứng.

- [ ] **Step 2: Xác minh toàn bộ**

Run: `bash tests/run_tests.sh`, `file assets/*.png`, `git diff --check`.
Expected: test PASS, toàn bộ ảnh là PNG, không có lỗi whitespace.

- [ ] **Step 3: Commit và tạo repo public**

Run: `git add . && git commit`, sau đó `gh repo create PhamThiThuThuy2300960_Linux_22_06 --public --description 'Phạm Thị Thu Thủy - 2300960' --source . --remote origin --push`.
Expected: nhánh `main` được push thành công và URL repo truy cập được.
