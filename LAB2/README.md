# BÁO CÁO THỰC HÀNH LAB 2 - MÃ HÓA ĐỐI XỨNG HIỆN ĐẠI

## Thông tin sinh viên
- **Họ và tên:** Bùi Đức Anh
- **Mã số sinh viên (MSSV):** 1150080126
- **Lớp:** 11_THMT

---

## 1. Giới thiệu tổng quan
Dự án LAB 2 cài đặt và ứng dụng các thuật toán mã hóa đối xứng hiện đại (khối và dòng), kết hợp cơ sở dữ liệu Microsoft SQL Server để lưu trữ thông tin xác thực tài khoản và lịch sử thao tác mã hóa/giải mã.

### Các thành phần chính trong dự án:
1. **Dự án Java Swing (`LAB2_MaHoaHienDai` - Maven Project):**
   - **2.1 DES (Data Encryption Standard):** Mã hóa khối 64-bit, khóa 56-bit hiệu dụng, hỗ trợ đọc/ghi file text.
   - **2.2 TripleDES (3DES):** Mã hóa khối 3 lượt DES nhằm tăng độ an toàn.
   - **2.3 AES kết hợp Login:** Mã hóa AES (128/192/256-bit), lưu tài khoản người dùng (`salt` + băm mật khẩu `SHA-256`) và lưu vết lịch sử vào SQL Server.
   - **2.4 RC4 (Rivest Cipher 4):** Mã hóa dòng đối xứng với độ dài khóa linh hoạt.
   - **2.5 Twofish:** Thuật toán mã hóa khối tiên tiến sử dụng thư viện Bouncy Castle.
   - **2.6 Nâng cao - AES-CTR:** Mã hóa khối AES ở chế độ Counter (CTR), biến đổi thành mã hóa dòng, hỗ trợ Nonce/IV ngẫu nhiên.
   - **Quản lý kết nối SQL Server & Lịch sử:** Cấu hình kết nối an toàn qua `frm_KetNoiSQL` và tra cứu nhật ký thao tác qua `frm_LichSu`.
2. **Dự án Python Tkinter (`LAB2_Python`):**
   - **Bài nâng cao 02 - AES-256-CBC:** Ứng dụng giao diện Tkinter thực hiện mã hóa và giải mã AES-256 ở chế độ CBC (Cipher Block Chaining) với đệm PKCS#7 và chuỗi Base64; hỗ trợ chế độ tự kiểm thử (`--self-test`).
3. **Các tệp kịch bản SQL:** Khởi tạo CSDL, phân quyền người dùng và kiểm tra dữ liệu.

---

## 2. Yêu cầu môi trường
- **Hệ điều hành:** Windows 10/11.
- **Java Development Kit (JDK):** JDK 17 trở lên.
- **NetBeans IDE:** Phiên bản 15 trở lên (khuyến nghị Apache NetBeans để mở và chạy trực tiếp giao diện GUI Swing/Maven).
- **Hệ quản trị CSDL:** Microsoft SQL Server (bản 2019/2022 hoặc SQL Server Express) cùng SQL Server Management Studio (SSMS).
- **Python:** Python 3.10 trở lên và thư viện `cryptography`.

---

## 3. Hướng dẫn thiết lập Cơ sở dữ liệu (SQL Server)

Trước khi chạy tính năng đăng nhập và lưu lịch sử trên ứng dụng Java, hãy khởi tạo CSDL:

1. Mở **SQL Server Management Studio (SSMS)** và đăng nhập vào SQL Server của bạn (bằng quyền Windows Authentication hoặc tài khoản `sa`).
2. Mở file kịch bản **`01_Tao_CSDL.sql`**:
   - Nhấn **Execute** (hoặc phím **F5**) để tạo CSDL `LAB2_MaHoaHienDai` và 2 bảng:
     - `dbo.app_users`: Lưu thông tin tài khoản đăng ký, salt và password hash.
     - `dbo.crypto_history`: Lưu nhật ký mã hóa/giải mã (thuật toán, thao tác, độ dài dữ liệu, thời điểm).
3. Mở file kịch bản **`02_Tao_Tai_Khoan_SQL.sql`** (Tùy chọn tạo người dùng riêng):
   - Nhấn **Execute (F5)** để tạo login/user `lab2_user` với mật khẩu mặc định `LabUser@2026` và cấp quyền đọc/ghi dữ liệu.
4. Mở file kịch bản **`03_Kiem_Tra_Du_Lieu.sql`**:
   - Dùng để truy vấn kiểm tra dữ liệu các bảng người dùng và lịch sử sau khi thực hiện thao tác trên phần mềm.

---

## 4. Hướng dẫn chạy chương trình Java (`LAB2_MaHoaHienDai`)

### Cách 1: Chạy bằng Apache NetBeans IDE (Khuyến nghị)
1. Mở **Apache NetBeans**.
2. Chọn menu **File** -> **Open Project...** (hoặc tổ hợp phím `Ctrl + Shift + O`).
3. Duyệt đến thư mục `D:\MaHoa\LAB2\LAB2_MaHoaHienDai` và bấm **Open Project**.
4. Chờ NetBeans nạp xong các phụ thuộc Maven (`mssql-jdbc`, `bcprov-jdk18on`).
5. **Khởi chạy ứng dụng:**
   - Cách A: Nhấn nút **Run Project** (hoặc phím **F6**) trên thanh công cụ (lớp chính được cấu hình mặc định là `week_02.frm_Menu`).
   - Cách B: Mở rộng nhánh `Projects` -> `LAB2_MaHoaHienDai` -> `Source Packages` -> `week_02` -> Nhấp chuột phải vào file **`frm_Menu.java`** -> Chọn **Run File** (hoặc phím **Shift + F6**).
6. **Thao tác trên giao diện Menu chính:**
   - **Bước 1:** Nhấn vào nút **"Kết nối SQL Server"** để thiết lập kết nối CSDL (Server, Port `1433`, Database `LAB2_MaHoaHienDai`, User `lab2_user`, Password `LabUser@2026`) rồi bấm **"Test Connection"**.
   - **Bước 2:** Chọn bài tương ứng muốn kiểm tra:
     - **2.1 DES**: Tạo khóa, nhập bản rõ, mã hóa/giải mã hoặc lưu/đọc file.
     - **2.2 TripleDES**: Thử nghiệm mã hóa khối 3DES.
     - **2.3 AES + Login**: Đăng ký/đăng nhập tài khoản trước khi thực hiện mã hóa AES; dữ liệu sẽ được ghi nhận vào bảng lịch sử.
     - **2.4 RC4**: Thử nghiệm mã hóa dòng.
     - **2.5 Twofish**: Thử nghiệm mã hóa khối Twofish bằng thư viện Bouncy Castle.
     - **2.6 Nâng cao - AES-CTR**: Thử nghiệm chế độ Counter với Nonce/IV.
   - **Bước 3:** Nhấn vào nút **"Xem lịch sử"** để xem danh sách thao tác đã lưu trong CSDL SQL Server.

### Cách 2: Chạy thông qua dòng lệnh (Maven)
Mở cửa sổ dòng lệnh (PowerShell hoặc Terminal) tại thư mục dự án Java:
```powershell
cd D:\MaHoa\LAB2\LAB2_MaHoaHienDai
mvn compile exec:java
```

---

## 5. Hướng dẫn chạy chương trình Python (`LAB2_Python`)

### Bước 1: Cài đặt thư viện bổ trợ
Mở terminal (PowerShell hoặc Command Prompt) và cài đặt thư viện `cryptography`:
```powershell
py -m pip install cryptography
# Hoặc:
pip install cryptography
```

### Bước 2: Di chuyển vào thư mục chứa mã nguồn Python
```powershell
cd D:\MaHoa\LAB2\LAB2_Python
```

### Bước 3: Chạy chương trình giao diện đồ họa (Tkinter)
Chạy lệnh sau:
```powershell
py aes_cbc_gui.py
# Hoặc:
python aes_cbc_gui.py
```
- Bấm **"Generate Key"** để sinh khóa AES-256 ngẫu nhiên (chuỗi Base64).
- Bấm **"Generate IV"** để sinh Vector khởi tạo (16 byte Base64).
- Nhập văn bản bản rõ tại ô **Plaintext**, sau đó nhấn **"Mã hóa (Encrypt)"** để xem kết quả Base64 trong ô **Ciphertext**.
- Nhấn **"Giải mã (Decrypt)"** để phục hồi văn bản gốc.
- Hỗ trợ mở và lưu file thông qua các nút tiện ích.

### Bước 4: Chạy kiểm thử tự động (Self-test)
Để kiểm tra thuật toán tự động qua dòng lệnh mà không cần mở GUI:
```powershell
py aes_cbc_gui.py --self-test
# Hoặc:
python aes_cbc_gui.py --self-test
```
