<div align="center">

# 🚀 CloudToDrive

<p align="center">
  <b>Trình tải file đa nguồn trên Google Colab tích hợp JDownloader 2 Headless, giao diện JDSH TUI tương tác và tự động đồng bộ sang Google Drive</b>
</p>

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ducduyhsme/CloudToDrive/blob/main/Colab_Downloader.ipynb)
[![English](https://img.shields.io/badge/Language-English-lightgrey?style=for-the-badge)](../README.md)
[![Tiếng Việt](https://img.shields.io/badge/Language-Ti%E1%BA%BFng_Vi%E1%BB%87t-brightgreen?style=for-the-badge)](README_VI.md)

</div>

---

## 📖 Giới thiệu

**CloudToDrive** là tệp Google Colab Notebook độc lập ([`Colab_Downloader.ipynb`](../Colab_Downloader.ipynb), giao diện hoàn toàn bằng tiếng Anh) kết hợp engine chính thức **JDownloader 2 (JD2) Headless**, giao diện dòng lệnh tương tác **[al00x/jdsh](https://github.com/al00x/jdsh)** chạy trong PTY thật qua `colab-xterm`, thanh GUI `ipywidgets` để thêm link / cấu hình thư mục Drive, và bảng theo dõi tiến trình chuyển file sang Google Drive theo thời gian thực.

Thay vì ghi trực tiếp lên hệ thống tệp FUSE của Google Drive (dễ gặp lỗi pre-allocation hoặc chậm khi ghi nhiều luồng), JDownloader 2 tải file tốc độ cao vào thư mục đệm cục bộ của Colab (`/content/downloads`), sau đó tiến trình nền sẽ tự động phát hiện từng file tải xong, sao chép sang thư mục Google Drive bạn đã chọn, đối chiếu khớp dung lượng byte và xóa ngay bản tạm trên Colab để giải phóng ổ đĩa.

---

## ✨ Tính năng nổi bật

- **Gọn nhẹ trong 1 Notebook 2 Cell**: Toàn bộ môi trường, JDownloader 2, GUI thêm link, TUI và dashboard đồng bộ Drive nằm trong [`Colab_Downloader.ipynb`](../Colab_Downloader.ipynb), không cần tệp phụ trợ bên ngoài.
- **Không cần tài khoản MyJDownloader**: Kết nối trực tiếp qua **Local RemoteAPI (`127.0.0.1:3128`)** của JDownloader 2.
- **GUI Thêm nhiều Link nhanh**: Dán một hoặc nhiều URL cùng lúc (mỗi dòng 1 link), tùy chọn tự động chuyển link từ LinkGrabber sang Download Queue để hiện ngay trên TUI, kèm nút xóa nhanh (`Clear`).
- **Cài đặt thư mục lưu Google Drive (`Settings`)**:
  - Tự động quét và liệt kê các thư mục trong Google Drive (`/content/drive/MyDrive`).
  - Chọn nhanh từ danh sách hoặc nhập đường dẫn thư mục tùy ý (tự tạo nếu chưa tồn tại).
  - Tự động lưu cấu hình tại `/content/drive/MyDrive/JDownloader/jdsh_settings.json` (có bản dự phòng cục bộ tại `/content/jdownloader/jdsh_settings.json`).
- **JDSH TUI tương tác trực tiếp ngay trong Cell Colab**: Chạy `jd` trong PTY thật qua `colab-xterm` ngay trên Cell 2, đã tùy chỉnh tắt thanh cuộn nội bộ và tự động khớp kích thước terminal. Khi thoát TUI vẫn giữ shell `bash` để gõ nhanh các lệnh `jd add`, `jd grabber`, `jd confirm`, `jd ls`, `jd`.
- **Tự động chuyển file sang Google Drive an toàn**:
  - Theo dõi liên tục danh sách tải của JDownloader 2 (bỏ qua file `.part` và file đang giải nén).
  - Sao chép từng file hoàn tất sang Google Drive theo từng khối 4 MB, kiểm tra khớp kích thước byte, tự thêm hậu tố thời gian nếu trùng tên để tránh ghi đè, và xóa file tạm trong `/content/downloads` ngay sau khi chuyển thành công.
  - Bảo toàn trạng thái và khóa đồng bộ khi chạy lại Cell 2 để không làm gián đoạn hay nhân bản tiến trình đang chuyển dở.
- **Bảng tiến trình chuyển Drive có thanh tổng (`0–100%`) và chế độ Thu nhỏ / Mở rộng**:
  - **Thanh tiến trình chung (`0–100%`)**: Hiển thị ngay bên dưới dòng `Destination:`, cập nhật tổng phần trăm, số file đã chuyển/tổng số file, dung lượng đã chép/tổng dung lượng, tốc độ và ETA chung cho toàn bộ danh sách tải trong JDownloader 2.
  - **Chế độ Thu nhỏ (mặc định)**: Chỉ hiển thị đúng 1 thẻ của file đang chuyển sang Google Drive mới nhất (hoặc file mới nhất đã chuyển nếu đã hoàn tất toàn bộ danh sách).
  - **Chế độ Mở rộng (`Expand`)**: Hiển thị đầy đủ tất cả file trong danh sách tải với trạng thái riêng từng file (`Downloading in JD2`, `Queued`, `Transferring` kèm %, tốc độ, ETA, `Done 100%`, hoặc `Error`), kèm nút `Clear Completed`.
- **Hiển thị full chiều cao không thanh cuộn**: Tự động co giãn chiều cao cả khung dashboard lẫn output cell của Colab (`ResizeObserver` + `setIframeHeight`) mỗi khi danh sách cập nhật hoặc khi chuyển giữa Thu nhỏ / Mở rộng.

---

## ⚡ Hướng dẫn sử dụng nhanh

1. Bấm nút **Open In Colab** ở trên (hoặc mở [Google Colab](https://colab.research.google.com/) và tải lên [`Colab_Downloader.ipynb`](../Colab_Downloader.ipynb)).
2. Chạy **Cell 1** (`[1] Mount Google Drive, Install JDSH + TUI Environment & Start JDownloader 2 Local API`) và cấp quyền kết nối Google Drive khi trình duyệt hỏi.
   - Lần chạy đầu JDownloader 2 cần ~30–70 giây để tự cập nhật lõi cho đến khi hiện `✅ Connected to jdsh successfully`.
3. Chạy **Cell 2** (`[2] Link Adder GUI, Google Drive Folder Settings, JDSH Interactive TUI & Drive Sync Dashboard`).
4. Bấm **Settings** để chọn hoặc nhập thư mục đích trên Google Drive rồi bấm **Save Settings**.
5. Dán 1 hoặc nhiều link tải (mỗi dòng 1 link) rồi bấm **Add Links**.
6. Theo dõi và điều khiển tải trực tiếp trong khung **JDSH TUI** (`jd`), còn các file tải xong sẽ tự động được chuyển sang Google Drive và hiển thị tiến trình ngay bên dưới.

---

## ⚙️ Cơ chế hoạt động

1. **Cell 1 — Cài đặt môi trường & khởi chạy JDownloader 2**:
   - Mount Google Drive tại `/content/drive`.
   - Cài đặt/cập nhật `git+https://github.com/al00x/jdsh`, `colab-xterm`, `requests==2.32.4` và đảm bảo có Java JRE (`default-jre`).
   - Tải `JDownloader.jar` chính thức vào `/content/jdownloader/`, bật Local RemoteAPI cổng `3128` trên `127.0.0.1`, đặt thư mục tải tạm `/content/downloads` (`autoextractenabled: false`) và khởi chạy JDownloader 2 Headless an toàn (chạy lại nhiều lần không tạo tiến trình trùng).
2. **Cell 2 — GUI, TUI nhúng & Engine đồng bộ Google Drive**:
   - Mở `jd` trong server Tornado của `colab-xterm` đã vá CSS/JS (`NoScrollMainHandler`) để tắt scrollback và đồng bộ kích thước PTY.
   - Chạy server HTTP dashboard cục bộ (`ThreadingHTTPServer`) đọc trạng thái từ `TransferStateStore` (an toàn đa luồng, đồng bộ đầy đủ danh sách tải từ JDownloader 2).
   - Luồng nền tự động phát hiện file tải xong trong `/content/downloads`, sao chép theo khối 4 MB vào thư mục Google Drive đã chọn, cập nhật tiến trình từng file + tiến trình tổng theo thời gian thực, kiểm tra khớp dung lượng và dọn file tạm ngay lập tức.

---

## 📁 Cấu trúc thư mục

- [`Colab_Downloader.ipynb`](../Colab_Downloader.ipynb): Tệp Google Colab Notebook hoàn chỉnh gồm 2 cell bằng tiếng Anh (Cell 1: Cài môi trường & JD2 Local API; Cell 2: GUI, Settings, JDSH TUI & Dashboard chuyển Google Drive).
- [`README.md`](../README.md): Tài liệu hướng dẫn Tiếng Anh.
- [`docs/README_VI.md`](README_VI.md): Tài liệu hướng dẫn Tiếng Việt.
- [`test_downloader.py`](../test_downloader.py): Tệp kiểm thử cũ của phiên bản notebook 1-cell trước đây (không áp dụng cho kiến trúc JDSH TUI mới).
- [`LICENSE`](../LICENSE): Giấy phép MIT.

---

## 📝 Nguồn mở & Giấy phép

- Sử dụng [JDownloader 2](https://jdownloader.org/), [al00x/jdsh](https://github.com/al00x/jdsh) và [colab-xterm](https://github.com/InfuseAI/colab-xterm).
- Dự án được phân phối theo [Giấy phép MIT](../LICENSE).
