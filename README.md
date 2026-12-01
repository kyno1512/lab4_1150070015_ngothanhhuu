# LAB 4 – TRAO ĐỔI KHÓA DIFFIE–HELLMAN VÀ TCP SOCKET

Học phần **An toàn và Bảo mật Thông tin** – Triển khai bằng **Java (Maven, Swing, JDK 17+, Apache NetBeans 24)** kết hợp **Microsoft SQL Server**.

## Thông tin sinh viên
- **Họ và tên sinh viên:** Ngô Thành Hữu
- **Mã số sinh viên (MSSV):** 1150070015
- **Lớp:** 11-TMĐT
- **Link Video Demo YouTube:** https://youtu.be/6A0LjRbtXfw

## Cấu trúc thư mục
- `LAB4_DHSocket/03_SQL_SERVER/`: Script khởi tạo cơ sở dữ liệu `LAB4_DHSocket` và bảng `dbo.EventHistory` (`01_Tao_CSDL.sql`), tạo tài khoản `lab4_user` (`02_Tao_User_SQL.sql`) và truy vấn kiểm tra lịch sử (`03_Kiem_Tra.sql`).
- `LAB4_DHSocket/`: Project Maven (package `week_04`) gồm:
  - Lớp xử lý lõi: `CryptoUtil` (DH 2048-bit, SHA-256, DES-CBC, AES-GCM), `LocalExchange`, `FileTextIO`, `DbConfig`, `HistoryDao`, `SocketProtocol`, `ServerWorker`
  - Bài 4.1: `frm_Alice`, `frm_Bob` (Trao đổi khóa Diffie–Hellman 2048-bit, so sánh vân tay SHA-256), `frm_DESCS` (Mã hóa/giải mã DES-CBC bằng khóa chung)
  - Bài 4.2: `socket_Server`, `socket_Client` (TCP Socket chế độ dòng lệnh CLI), `frm_socket_Server`, `frm_socket_Client` (TCP Socket Swing kết hợp DH + AES-GCM)
  - Tích hợp hệ thống: `frm_Menu`, `frm_KetNoiSQL`, `frm_LichSu`
- `BaoCao_LAB4_DHSocket.docx`: Báo cáo thực hành kèm minh chứng kiểm thử.

## Hướng dẫn chạy nhanh
1. Trong **SSMS**, chạy `LAB4_DHSocket/03_SQL_SERVER/01_Tao_CSDL.sql` và `LAB4_DHSocket/03_SQL_SERVER/02_Tao_User_SQL.sql` (SQL Server bật TCP/IP cổng `14333` và Mixed Mode).
2. Mở thư mục `LAB4_DHSocket` bằng **Apache NetBeans 24** → **Clean and Build (Shift+F11)**.
3. Chạy Bài 4.2 chế độ dòng lệnh (CLI): nhấp phải `socket_Server.java` → **Run File (Shift+F6)** trước, sau đó chạy `socket_Client.java` (**Shift+F6**).
4. Chạy chương trình chính: bấm **Run Project (F6)** (`week_04.frm_Menu`) → vào **Kết nối SQL Server** (`lab4_user` / `LabUser@2026`) trước khi thực hiện Bài 4.1 và Bài 4.2 để ghi lịch sử sự kiện vào `dbo.EventHistory`.