<div align="center">

# FileHostersToDrive

<p align="center">
  <b>Tải và chuyển file từ các trang chia sẻ dữ liệu sang Google Drive, dùng Google Colab làm cầu nối trung gian để tối đa hóa tốc độ tải.</b>
</p>

[English](README.md) - [Tiếng Việt](docs/README_VI.md)

</div>

---

Nhiều trang chia sẻ file thường giới hạn băng thông hoặc dễ rớt mạng khi tải trực tiếp về máy. FileHostersToDrive chạy [JDownloader 2](https://jdownloader.org/) trên máy chủ tốc độ cao của Google Colab để tải link trước, sau đó tự động chuyển từng file đã tải xong thẳng vào thư mục Google Drive của bạn.

## Cách sử dụng

1. Bấm nút [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ducduyhsme/FileHostersToDrive/blob/main/Colab_Downloader.ipynb) (hoặc tải file [`Colab_Downloader.ipynb`](../Colab_Downloader.ipynb) lên [Google Colab](https://colab.research.google.com/)).
2. Chạy **Cell 1** và cấp quyền truy cập Google Drive. Lần chạy đầu chờ khoảng 1 phút để JDownloader 2 và Zero-Disk FUSE Bridge cài đặt xong.
3. Chạy **Cell 2**, bấm **Settings**, chọn thư mục lưu trên Google Drive (**Folder Path**, cây thư mục **Browse**, hoặc **New Folder**), chọn **Transfer Mode** phù hợp rồi bấm **Save Settings**.
4. Dán các link cần tải (mỗi dòng 1 link) rồi bấm **Add Links**.

## Các chế độ truyền tải (Transfer Modes) & Tùy chỉnh tốc độ

Trong **Settings → Transfer Mode**, công cụ hỗ trợ 3 chế độ truyền file từ JDownloader 2 sang Google Drive:

| Chế độ | Cơ chế hoạt động | Khi nào nên dùng |
| :--- | :--- | :--- |
| **Automatic** *(mặc định)* | Tự đo dung lượng ổ đĩa trống còn lại trên Colab (giữ lại mức an toàn 2 GiB cộng thêm các file đang chờ ở chế độ Disk). Nếu file/lô file vừa với ổ Colab thì chạy ngầm theo **Standard**; nếu vượt dung lượng ổ Colab thì tự chuyển ngầm sang **Direct RAM Stream**. | Khuyên dùng cho nhu cầu hằng ngày (tự tối ưu cho cả file nhỏ lẫn file cực lớn). |
| **Standard (`Colab Disk -> Google Drive`)** | JDownloader 2 tải file về ổ tạm trên Colab (`/content/downloads`) với tối đa 8 luồng kết nối/file, sau đó chép từng khúc sang Google Drive, kiểm tra khớp dung lượng rồi xóa ngay bản tạm trên Colab. | Tốc độ cao nhất cho mọi file có kích thước nhỏ hơn dung lượng ổ trống của máy Colab (~30–100+ GiB tùy runtime). |
| **Direct RAM Stream (`Zero-Disk -> Google Drive`)** | Đẩy thẳng dữ liệu từ RAM qua cầu nối FUSE (`/mnt/gdrive_stream`) lên Google Drive API v3 (Resumable Upload) mà **không ghi ra ổ đĩa Colab**, kết hợp bộ tải trước đa luồng HTTP Range (`Stream Conns`) cho các link hỗ trợ Range. | Bắt buộc khi tải file đơn lẻ lớn hơn dung lượng trống của Colab (ví dụ 80–200+ GiB). Nên dùng kèm **Custom Google Drive API** bên dưới để đạt tốc độ tối đa. |

### Tùy chỉnh tốc độ (Speed Tuning trong Settings)

- **Chunk Size** (`32` / `64` / `128` / `256 MiB`, mặc định `256 MiB`): Kích thước mỗi mảnh upload ở chế độ Direct RAM Stream. Chunk lớn giúp giảm số lần gọi HTTP PUT lên Drive API để tăng tốc (tốn thêm chút RAM cho mỗi luồng đang chạy).
- **Transfers** (`1`–`8`, mặc định `4`): Số file tải và đẩy lên Drive song song cùng lúc.
- **Checkers** (`4`–`32`, mặc định `16`): Số luồng kiểm tra metadata/thư mục song song trên Drive API.
- **Stream Conns** (`1x` / `4x` / `8x` / `12x` / `16x`, mặc định `8x`): Số kết nối HTTP Range tải trước cho mỗi file trong chế độ Direct RAM Stream khi host nguồn hỗ trợ `Accept-Ranges`.

## Hướng dẫn tự lấy Google Drive API riêng trên Google Cloud (cho người mới)

Mặc định Google Colab dùng OAuth client dùng chung nên khi stream dung lượng lớn ở chế độ **Direct RAM Stream**, Google Drive API có thể bóp băng thông (~33–35 MB/s). Tự tạo **OAuth Desktop app** miễn phí trên Google Cloud giúp phiên Colab của bạn dùng hạn mức API riêng, upload ổn định và nhanh hơn rõ rệt.

### Bước 1 — Tạo Project trên Google Cloud
1. Mở [Google Cloud Console](https://console.cloud.google.com/) và đăng nhập bằng tài khoản Google của bạn.
2. Bấm vào ô chọn project ở thanh trên cùng → chọn **New Project**, đặt tên bất kỳ (ví dụ `FileHostersToDrive`) → bấm **Create**, sau đó chọn chuyển sang project vừa tạo.

### Bước 2 — Bật (Enable) Google Drive API
1. Truy cập trang [Google Drive API Library](https://console.cloud.google.com/apis/library/drive.googleapis.com) (kiểm tra đúng project vừa tạo đang được chọn ở thanh trên cùng).
2. Bấm **Enable** và đợi vài giây tới khi thấy trạng thái **API Enabled**. *(Nếu quên bước này sẽ bị lỗi `HTTP 403 accessNotConfigured` khi kích hoạt hoặc lưu Settings.)*

### Bước 3 — Cấu hình OAuth Consent Screen & Thêm Test User
1. Ở menu bên trái, vào **APIs & Services → OAuth consent screen** (hoặc giao diện mới **Google Auth Platform → Overview / Get Started**).
2. Nhập **App name** tùy ý (ví dụ `Colab Downloader`) và chọn Gmail của bạn ở mục **User support email**.
3. Ở mục **Audience / User type**, chọn **External** (bắt buộc với tài khoản `@gmail.com` cá nhân).
4. Nhập email của bạn vào **Developer contact information** rồi lưu/tạo xong bước này.
5. Vào mục **Audience** (hoặc **Test users**) → bấm **+ Add users** → nhập **chính xác địa chỉ Gmail** chứa Google Drive bạn muốn lưu file → bấm **Save**.
   - *Giữ nguyên trạng thái app là **Testing** — không cần gửi duyệt (Publish).*

### Bước 4 — Tạo OAuth Client ID & Client Secret (Desktop App)
1. Vào **APIs & Services → Credentials** (hoặc **Google Auth Platform → Clients**).
2. Bấm **+ Create Credentials → OAuth client ID** (hoặc **+ Create Client**).
3. Chọn **Application type** là **Desktop app**, đặt tên bất kỳ (ví dụ `Colab Desktop Client`) rồi bấm **Create**.
4. Cửa sổ kết quả sẽ hiện **Client ID** (đuôi `.apps.googleusercontent.com`) và **Client Secret** — hãy sao chép cả hai.

### Bước 5 — Kích hoạt trong FileHostersToDrive
1. Tại **Cell 2** trên Colab, mở **Settings → 🔑 Custom Google Drive API**.
2. Dán **Client ID** và **Client Secret** vào hai ô nhập, sau đó bấm **1. Generate Auth Link**.
3. Bấm vào link **Open Google OAuth Consent Page** vừa tạo:
   - Đăng nhập đúng tài khoản Gmail đã thêm ở Bước 3 (**Test users**).
   - Nếu Google hiện cảnh báo *"Google hasn't verified this app"* (*Google chưa xác minh ứng dụng này*), bấm **Continue** (hoặc **Advanced / Nâng cao → Go to [tên app] (unsafe)**) — đây là hiện tượng bình thường với app Testing cá nhân.
   - Tích vào ô cấp quyền truy cập Google Drive rồi bấm **Continue**.
4. Trình duyệt sẽ chuyển hướng sang `http://localhost/?code=...` và báo *"This site can't be reached"* (*Không thể truy cập trang web này* vì máy cá nhân không chạy server tại cổng đó). **Đây là điều bình thường!** Hãy copy **toàn bộ đường dẫn URL** trên thanh địa chỉ trình duyệt.
5. Quay lại Colab, dán toàn bộ URL `http://localhost/?code=...` vào ô **Auth Code / URL** rồi bấm **2. Activate Custom API**.
6. Khi xác thực thành công, nhãn sẽ chuyển xanh: `🟢 Active: Personal API (...)`. Bạn có thể bấm **Re-verify Saved API** bất cứ lúc nào để kiểm tra lại kết nối Drive API, hoặc **Reset to Colab Default** để quay về mặc định.

### Cơ chế lưu trữ bảo mật (Drive `.env` & Colab Secrets)
- Sau khi kích hoạt, thông tin xác thực (`GDRIVE_CLIENT_ID`, `GDRIVE_CLIENT_SECRET`, `GDRIVE_REFRESH_TOKEN`, tùy chọn `GDRIVE_OAUTH_EMAIL`) được lưu với quyền `chmod 600` tại `/content/drive/MyDrive/JDownloader/.env`, và các ô nhập trên widget tự động được xóa trắng để khi dùng **Save a copy in GitHub** không bao giờ bị dính Secret Scanning hay lộ khóa.
- Bạn cũng có thể lưu trực tiếp các biến đó (`GDRIVE_CLIENT_ID`, `GDRIVE_CLIENT_SECRET`, `GDRIVE_REFRESH_TOKEN`, tùy chọn `GDRIVE_OAUTH_EMAIL`) vào **Colab Secrets (biểu tượng chìa khóa 🔑 ở thanh bên trái Colab)** — **Colab Secrets được ưu tiên đọc trước file `.env`**.

## Lưu ý

- Không cần tài khoản JDownloader.
- Ở chế độ **Standard**, sau khi mỗi file được chép xong và khớp dung lượng trên Google Drive, bản tạm trên Colab sẽ tự động xóa; thư mục `/content/downloads` cũng tự dọn sạch khi toàn bộ file Disk-mode đạt 100%.
- Các file bị lỗi hoặc yêu cầu Captcha (không tải được) sẽ nằm ở **Pending Queue** trong JDSH TUI và không bị tính vào tiến trình **Per-File Google Drive Transfer Progress**. Dùng **Clear History** để dọn lịch sử/Pending Queue hoặc **Remove Active Queue** để hủy các file đang tải.
- Nếu thư mục Google Drive đã có file trùng tên (chế độ Standard), công cụ sẽ tự thêm dấu thời gian vào tên file mới thay vì ghi đè.

## Nguồn mở & Giấy phép

Sử dụng [JDownloader 2](https://jdownloader.org/), [al00x/jdsh](https://github.com/al00x/jdsh) và [colab-xterm](https://github.com/InfuseAI/colab-xterm). Phát hành theo [Giấy phép MIT](../LICENSE).
