<div align="center">

# FileHostersToDrive

<p align="center">
  <b>Tải và chuyển file từ các trang chia sẻ dữ liệu sang Google Drive, dùng Google Colab làm cầu nối trung gian để tối đa hóa tốc độ tải.</b>
</p>

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ducduyhsme/FileHostersToDrive/blob/main/Colab_Downloader.ipynb)
[![English](https://img.shields.io/badge/Language-English-lightgrey?style=for-the-badge)](../README.md)
[![Tiếng Việt](https://img.shields.io/badge/Language-Ti%E1%BA%BFng_Vi%E1%BB%87t-brightgreen?style=for-the-badge)](README_VI.md)

</div>

---

Nhiều trang chia sẻ file thường giới hạn băng thông hoặc dễ rớt mạng khi tải trực tiếp về máy. FileHostersToDrive chạy [JDownloader 2](https://jdownloader.org/) trên máy chủ tốc độ cao của Google Colab để tải link trước, sau đó tự động chuyển từng file đã tải xong thẳng vào thư mục Google Drive của bạn.

## Cách sử dụng

1. Bấm nút **Open In Colab** ở trên (hoặc tải file [`Colab_Downloader.ipynb`](../Colab_Downloader.ipynb) lên [Google Colab](https://colab.research.google.com/)).
2. Chạy **Cell 1** và cấp quyền truy cập Google Drive. Lần chạy đầu chờ khoảng 1 phút để JDownloader 2 cài đặt xong.
3. Chạy **Cell 2**, bấm **Settings** để chọn thư mục lưu trên Google Drive.
4. Dán các link cần tải (mỗi dòng 1 link) rồi bấm **Add Links**.

## Giao diện trong Cell 2

| Khu vực | Công dụng |
| --- | --- |
| **Add Links & Settings** | Dán nhiều link cùng lúc và chọn hoặc tạo thư mục lưu trên Google Drive. |
| **JDownloader Panel (TUI)** | Bảng điều khiển trực tiếp ngay trong cell để bắt đầu, tạm dừng và theo dõi tiến độ tải. |
| **Thanh tiến trình chung** | Hiển thị tiến trình tổng (0-100%) khi chuyển toàn bộ danh sách file sang Google Drive. |
| **Tiến trình từng file** | Mặc định thu gọn (chỉ hiện file mới nhất). Bấm **Expand** để xem toàn bộ danh sách. |

## Lưu ý

- Không cần tài khoản JDownloader.
- Sau khi mỗi file được chép xong và khớp dung lượng trên Google Drive, bản tạm trên Colab sẽ tự động xóa để trống bộ nhớ cho các file tiếp theo.
- Nếu thư mục Google Drive đã có file trùng tên, công cụ sẽ tự thêm dấu thời gian vào tên file mới thay vì ghi đè.

## Nguồn mở & Giấy phép

Sử dụng [JDownloader 2](https://jdownloader.org/), [al00x/jdsh](https://github.com/al00x/jdsh) và [colab-xterm](https://github.com/InfuseAI/colab-xterm). Phát hành theo [Giấy phép MIT](../LICENSE).
