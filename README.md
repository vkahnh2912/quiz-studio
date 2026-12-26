<div align="center">

# HUBT Quiz Studio

**Hệ thống ôn thi trắc nghiệm HUBT — Làm bài theo phần, chấm điểm tự động, bóc tách & xuất đề PDF**

[![PHP](https://img.shields.io/badge/PHP-8.0%2B-777BB4?style=flat-square&logo=php&logoColor=white)](#yêu-cầu-môi-trường)
[![SQLite](https://img.shields.io/badge/SQLite-3-003B57?style=flat-square&logo=sqlite&logoColor=white)](#cấu-trúc-dự-án)
[![Python](https://img.shields.io/badge/Python-PyMuPDF-3776AB?style=flat-square&logo=python&logoColor=white)](#yêu-cầu-môi-trường)
[![Author](https://img.shields.io/badge/Author-Vũ_Trọng_Khánh-0A66C2?style=flat-square)](https://github.com/vkahnh2912)

</div>

---

## 1. Giới thiệu

**HUBT Quiz Studio** là nền tảng web ôn tập và luyện đề trắc nghiệm dành cho sinh viên (hỗ trợ cả backend **PHP + SQLite/MySQL** lẫn chế độ tĩnh **HTML/JS**). Dự án cho phép nhập đề thông minh từ PDF/JSON, chia đề theo từng phần (`section_number`), chấm điểm tự động, xem lại chi tiết đáp án đúng/sai và xuất đề thi định dạng in/PDF.

- **Tác giả:** Vũ Trọng Khánh
- **Repository:** https://github.com/vkahnh2912/hubt-quiz-studio

### Tính năng nổi bật
- **Luyện thi theo từng phần (Section Switcher):** Điều hướng nhanh giữa các phần của đề ngay trong `quiz.php`, ghi nhớ vị trí câu đang làm ở từng phần và hiển thị kết quả/lọc câu theo đúng thứ tự từng phần trong `review.php`.
- **Hỗ trợ câu hỏi đa đáp án & tới 8 lựa chọn (`A–H`):** Quản lý linh hoạt qua `db.php` (`ensureQuestionColumns`) và helper dùng chung trong `script.js`.
- **CSDL SQLite có sẵn (`database.sqlite`):** Tương thích tự động cả SQLite và MySQL; hiện tích hợp sẵn bộ câu hỏi *Công nghệ Java cho di động* (`318` câu) cùng file ngân hàng câu hỏi *Data Mining* (`data-mining-10.json`, `286` câu) và bộ ảnh minh họa trong `uploads/`.
- **Bóc tách đề thi từ PDF (`parse_pdf_*.py`, `smart_parser.js`):** Tự động đọc câu hỏi, nhận diện đáp án tô màu đỏ/in đậm và trích xuất hình ảnh từ đề cương PDF.
- **Xuất đề thi & đáp án ra PDF (`export_exam.php`):** Hỗ trợ gom nhóm theo phần, xử lý đáp án trùng nội dung và định dạng sẵn để in/lưu ngoại tuyến.

---

## 2. Yêu cầu môi trường

| Thành phần | Phiên bản khuyến nghị | Công dụng |
| :--- | :--- | :--- |
| **PHP** | `>= 8.0` (hoặc XAMPP / Laragon) | Chạy Web Server (`index.php`, `quiz.php`, `api.php`) và kết nối CSDL |
| **PHP Extensions** | `pdo_sqlite`, `sqlite3`, `mbstring`, `gd` | Bật trong `php.ini` để đọc/ghi `database.sqlite` và xử lý ảnh |
| **Python** *(tùy chọn)* | `>= 3.9` | Chạy các script bóc tách đề từ PDF (`parse_pdf_tool.py`) |
| **PyMuPDF** *(tùy chọn)* | `pip install pymupdf` | Đọc màu chữ và trích xuất ảnh từ file PDF |
| **Trình duyệt** | Chrome / Edge | Làm bài thi và in/xuất file PDF |

---

## 3. Cài đặt & khởi chạy

### Bước 1: Clone dự án
```bash
git clone https://github.com/vkahnh2912/hubt-quiz-studio.git
cd hubt-quiz-studio
```

### Bước 2: Cài thư viện Python *(nếu dùng tính năng tách đề từ PDF)*
```bash
pip install pymupdf
```

### Bước 3: Khởi động server nội bộ
- **Cách nhanh nhất (Windows):** Nháy đúp file **`start_server.bat`**.
- **Hoặc chạy bằng Terminal / PowerShell:**
  ```bash
  php -S localhost:8000
  ```

### Bước 4: Truy cập trên trình duyệt
- **Bản đầy đủ (PHP + SQLite):** `http://localhost:8000/index.php`
- **Bản tĩnh (HTML/JS):** `http://localhost:8000/index.html`

---

## 4. Hướng dẫn sử dụng nhanh

1. **Chọn môn học / đề thi:** Mở `index.php` (hoặc `select.html`) và chọn bộ đề cần ôn luyện.
2. **Làm bài thi (`quiz.php` / `quiz.html`):** Chọn đáp án, chuyển nhanh giữa các phần bằng **Chuyển phần** ở thanh bên, hoặc nhấn **Làm câu sai** để ôn lại các câu chưa đúng.
3. **Xem điểm & chữa bài (`result.php` / `review.php`):** Thống kê số câu đúng/sai/bỏ qua và lọc xem chi tiết đáp án theo từng phần.
4. **Nhập đề mới & xuất PDF:** Import đề từ `.json`/`.pdf`, sau đó dùng **Xuất PDF (`export_exam.php`)** để xuất đề thi định dạng in.

---

## 5. Cấu trúc dự án

```text
hubt-quiz-studio/
├── index.php / index.html          # Trang chủ danh sách môn học & quản lý ngân hàng đề
├── select.html                     # Giao diện chọn chế độ ôn tập / kiểm tra
├── quiz.php / quiz.html            # Giao diện làm bài trắc nghiệm (hỗ trợ chuyển phần)
├── result.php / result.html        # Trang thống kê kết quả sau khi nộp bài
├── review.php / review.html        # Trang xem lại chi tiết đáp án theo từng phần
├── api.php                         # REST API lưu/tải đề thi, section & lịch sử làm bài
├── db.php                          # Khởi tạo & migration schema SQLite / MySQL
├── database.sqlite                 # CSDL SQLite (sẵn đề Công nghệ Java cho di động - 318 câu)
├── data-mining-10.json             # Ngân hàng câu hỏi Data Mining (286 câu)
├── export_exam.php                 # Xuất đề thi & đáp án ra định dạng in / PDF
├── diagnose_import.php             # Công cụ kiểm tra dữ liệu khi import đề
├── script.js & smart_parser.js     # Helper chấm điểm, nhóm phần & phân tích cú pháp đề
├── parse_pdf_*.py / read_pdf_*.py  # Bộ script Python bóc tách câu hỏi & ảnh từ PDF
├── start_server.bat                # Script khởi chạy nhanh PHP Server trên Windows
├── style.css / exams.css           # Giao diện CSS (hỗ trợ dark mode, công thức & code)
├── assets/                         # Biểu tượng & hình ảnh giao diện SVG
├── output/                         # Mẫu PDF kết xuất thử nghiệm
└── uploads/                        # Hình ảnh minh họa câu hỏi (gồm pdf_images, selena-data-mining, selena-giai-thuat-song-song)
```
