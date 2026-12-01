# LAB 4 – Trao đổi khóa Diffie–Hellman và TCP Socket

| | |
|---|---|
| **Họ và tên** | Hà Chí Hân |
| **MSSV** | 1150080014 |
| **Lớp** | 11_ĐH_CNPM1 |
| **Học phần** | An toàn và bảo mật hệ thống thông tin |
| **Kênh YouTube** | https://www.youtube.com/@chihan0403 |

## Nội dung đã làm

Chương trình Java Swing + CLI (Maven, JDK 17) minh họa trao đổi khóa Diffie–Hellman 2048 bit, dẫn xuất khóa phiên, mã hóa DES-CBC / AES-128-GCM qua TCP Socket và ghi nhật ký thao tác vào Microsoft SQL Server (`dbo.EventHistory`).

| Bài | Form / tệp | Nội dung – điểm chính |
|---|---|---|
| **4.1** | `frm_Alice`, `frm_Bob`, `LocalExchange`, `CryptoUtil` | Alice sinh cặp khóa DH 2048 bit (lưu `data_lab4/A.pub`); Bob nạp `A.pub` để dùng chung `(p, g)`, sinh cặp khóa và lưu `B.pub`; cả hai tính bí mật chung 256 byte, đối chiếu vân tay SHA-256 (16 ký tự HEX) và dẫn xuất khóa DES 8 byte (`A.txt`, `B.txt`). |
| **4.1** | `frm_DESCS`, `FileTextIO` | Nạp khóa DES từ `A.txt` hoặc `B.txt`, mã hóa / giải mã `DES/CBC/PKCS5Padding` (IV 8 byte ngẫu nhiên ghép đầu bản mã Base64), lưu và mở file bản mã `.txt`. |
| **4.2 (CLI)** | `SocketProtocol`, `socket_Server`, `socket_Client` | Kênh TCP cổng `12345`: Server gửi khóa công khai DH, Client sinh khóa cùng `(p, g)` và gửi lại khóa công khai; hai bên tính bí mật chung → khóa `AES-128-GCM` (SHA-256) và trao đổi thông điệp mã hóa. |
| **4.2 (Swing)** | `ServerWorker`, `frm_socket_Server`, `frm_socket_Client` | Server chạy ở luồng nền tránh treo giao diện; mỗi kết nối mới tạo khóa phiên AES mới, hiển thị ciphertext và plaintext đã giải mã. |
| **SQL Server** | `DbConfig`, `HistoryDao`, `frm_KetNoiSQL`, `frm_LichSu`, `frm_Menu` | Menu chính mở các form; kết nối SQL Server (`LAB4_DHSocket`) dùng `PreparedStatement`, mật khẩu chỉ giữ trong bộ nhớ (`char[]`) khi chạy; tra cứu 50 dòng mới nhất từ `dbo.EventHistory`. |

## Cấu trúc thư mục

```
LAB_AT_BMHTTT_LAB4/
├── README.md                                  # Tài liệu hướng dẫn Lab 4 (DH & Socket)
├── .gitignore                                 # Bỏ qua target/, data_lab4/, file tạm
└── LAB4_DHSocket/                             # Project Maven (NetBeans)
    ├── pom.xml                                # JDK 17, mssql-jdbc 12.8.1.jre11
    ├── 03_SQL_SERVER/                         # Script SQL Server
    │   ├── 01_Tao_CSDL.sql                    # Tạo DB LAB4_DHSocket và bảng dbo.EventHistory
    │   ├── 02_Tao_User_SQL.sql                # Tạo login lab4_user và cấp quyền SELECT, INSERT
    │   └── 03_Kiem_Tra.sql                    # Truy vấn kiểm tra 20 dòng mới nhất
    └── src/main/java/week_04/                 # Mã nguồn Java + NetBeans .form
        ├── CryptoUtil.java                    # Diffie-Hellman, SHA-256, DES-CBC, AES-GCM
        ├── LocalExchange.java                 # Đọc/ghi A.pub, B.pub, A.txt, B.txt trong data_lab4
        ├── FileTextIO.java                    # Mở/lưu file .txt qua JFileChooser
        ├── DbConfig.java                      # Quản lý kết nối SQL Server (chỉ giữ trên RAM)
        ├── HistoryDao.java                    # DAO ghi/đọc bảng dbo.EventHistory
        ├── SocketProtocol.java                # Bắt tay DH và kênh AES-GCM qua TCP
        ├── socket_Server.java                 # Server CLI bài 4.2
        ├── socket_Client.java                 # Client CLI bài 4.2
        ├── ServerWorker.java                  # Luồng nền cho frm_socket_Server
        ├── frm_Alice.java + .form             # Form Alice bài 4.1
        ├── frm_Bob.java + .form               # Form Bob bài 4.1
        ├── frm_DESCS.java + .form             # Form DESCS bài 4.1
        ├── frm_socket_Server.java + .form     # Form Socket Server bài 4.2
        ├── frm_socket_Client.java + .form     # Form Socket Client bài 4.2
        ├── frm_KetNoiSQL.java + .form         # Form kết nối SQL Server
        ├── frm_LichSu.java + .form            # Form xem lịch sử
        └── frm_Menu.java + .form              # Cửa sổ Menu chính
```

## Hướng dẫn chạy

**Yêu cầu môi trường:** JDK 17+, Apache NetBeans (hoặc Maven 3.9+), Microsoft SQL Server Express (TCP/IP cổng `14333`, Mixed Mode Authentication).

1. **Chuẩn bị CSDL SQL Server:**
   - Trong SSMS (Windows Authentication), chạy `LAB4_DHSocket/03_SQL_SERVER/01_Tao_CSDL.sql`.
   - Mở `LAB4_DHSocket/03_SQL_SERVER/02_Tao_User_SQL.sql`, thay `<DAT_MAT_KHAU_SQL_CUA_BAN>` bằng mật khẩu bạn chọn rồi chạy để tạo login `lab4_user` và cấp quyền `SELECT, INSERT` trên `dbo.EventHistory`.

2. **Chạy trong NetBeans:**
   - **File** → **Open Project...** → chọn `LAB4_DHSocket`.
   - **Clean and Build** (`Shift+F11`), sau đó **Run Project** (`F6`) để mở `frm_Menu`.
   - Có thể chạy riêng `socket_Server.java` rồi `socket_Client.java` bằng **Run File** (`Shift+F6`).

3. **Chạy bằng dòng lệnh Maven:**
   ```powershell
   cd D:\AnToanVaBaoMatThongTin\LAB_AT_BMHTTT\LAB4\LAB4_DHSocket
   mvn compile exec:java
   ```

## Lưu ý bảo mật

- Khóa riêng Diffie–Hellman chỉ nằm trong bộ nhớ của form khi chạy, không bao giờ ghi ra đĩa.
- Mật khẩu kết nối SQL Server giữ dưới dạng `char[]` trên RAM khi chạy, không lưu vào mã nguồn hay `README.md`.
- Bảng `dbo.EventHistory` chỉ lưu tác nhân, tên thao tác và trạng thái `SUCCESS`/`FAIL`, không lưu bản rõ hay khóa.
