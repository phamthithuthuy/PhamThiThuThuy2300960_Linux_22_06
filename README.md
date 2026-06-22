<div align="center">

# Bài tập Linux ngày 22/06

**Lời giải Đề số 4 và Đề số 5**

| Họ và tên | Mã sinh viên |
| --- | --- |
| Phạm Thị Thu Thủy | 2300960 |

</div>

## Cấu trúc thư mục

```text
.
├── De_4/                 # Dữ liệu, kết quả CSV và chương trình Đề 4
├── De_5/                 # Dữ liệu, kết quả CSV và chương trình Đề 5
├── assets/               # Sơ đồ PlantUML và ảnh chụp code Silicon
├── diagrams/             # Mã nguồn PlantUML
├── tests/run_tests.sh    # Kiểm thử tự động
└── README.md
```

## Đề số 4

### Câu 1: Trích xuất điểm và học kỳ

File nguồn: `De_4/marks.csv`. Lấy cột điểm và học kỳ vào `mark_extract.csv`:

```bash
cd De_4
cut -d',' -f4,5 marks.csv > mark_extract.csv
```

### Câu 2: Nối file và lọc điểm cao

Nối dữ liệu của hai file, chỉ giữ một dòng tiêu đề:

```bash
{ head -n 1 marks.csv; tail -n +2 marks.csv; tail -n +2 marks2.csv; } > all_marks.csv
```

Lọc các dòng có điểm từ 8 đến 10 bằng `grep`:

```bash
{ head -n 1 all_marks.csv; tail -n +2 all_marks.csv | grep -E ',(8(\.[0-9]+)?|9(\.[0-9]+)?|10(\.0+)?),'; } > high_scores.csv
```

### Câu 3: Tính giai thừa

```bash
python3 factorial.py
```

![Code factorial.py](assets/code-factorial.png)

![Sơ đồ factorial.py](assets/diagram-factorial.png)

### Câu 4: Thông tin mạng

```bash
chmod +x network_info.sh
./network_info.sh
```

![Code network_info.sh](assets/code-network-info.png)

### Câu 5: Kiểm tra số

```bash
chmod +x number_check.sh
./number_check.sh
```

![Code number_check.sh](assets/code-number-check.png)

![Sơ đồ number_check.sh](assets/diagram-number-check.png)

## Đề số 5

### Câu 1: Trích xuất tên sách và số trang

```bash
cd De_5
cut -d',' -f1,5 books.csv > pages.csv
tail -n 4 books.csv
```

Bốn dòng cuối của `books.csv`:

```text
Lap trinh Python,Tran Thi Binh,2023,Giao duc,450
Mang may tinh,Le Minh Tuan,2021,Thong tin,380
He dieu hanh,Tran Van Minh,2018,Giao duc,500
Co so du lieu,Pham Hoang Long,2024,Thong tin,420
```

### Câu 2: Nối và sắp xếp thư viện

```bash
{ head -n 1 books.csv; tail -n +2 books.csv; tail -n +2 books2.csv; } > library.csv
{ head -n 1 library.csv; tail -n +2 library.csv | sort -t',' -k3,3n; } > library_sorted.csv
```

### Câu 3: Tính tổng chữ số

```bash
python3 sum_digits.py
```

![Code sum_digits.py](assets/code-sum-digits.png)

![Sơ đồ sum_digits.py](assets/diagram-sum-digits.png)

### Câu 4: Kiểm tra user

```bash
chmod +x user_check.sh
./user_check.sh
```

![Code user_check.sh](assets/code-user-check.png)

![Sơ đồ user_check.sh](assets/diagram-user-check.png)

### Câu 5: Bảng lũy thừa

```bash
chmod +x for_loop_example.sh
./for_loop_example.sh
```

![Code for_loop_example.sh](assets/code-for-loop-example.png)

![Sơ đồ for_loop_example.sh](assets/diagram-for-loop-example.png)

## Kiểm thử

Chạy toàn bộ kiểm thử từ thư mục gốc:

```bash
bash tests/run_tests.sh
```

Kiểm thử bao gồm cú pháp Python/Bash, nội dung CSV và các trường hợp đầu vào đại diện cho sáu chương trình.

## Yêu cầu môi trường

- Linux và Bash.
- Python 3.
- Các lệnh `cut`, `cat`, `grep`, `tail`, `sort`, `hostname` và `id`.
- PlantUML CLI để dựng lại sơ đồ và Silicon CLI để tạo lại ảnh code.
