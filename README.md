<p align="center"><img src="images/made-by-the-community.jpg" alt="Made by the Community" width="160"></p>

# Star Citizen – Bản Việt hoá (đủ dấu)

Vietnamese localization for Star Citizen (`global.ini`, full diacritics).

Bản Việt hoá Star Citizen, đủ dấu, dùng StarStrings của Mr.Kraken. Dịch theo quy ước Lilith, thuật ngữ thống nhất, cập nhật theo từng bản vá.

## Hình ảnh trong game

| | |
|---|---|
| ![Màn hình chính](images/man-hinh-chinh.jpg) | ![Chọn điểm hồi sinh](images/chon-diem-hoi-sinh.jpg) |
| Màn hình chính | Vào Persistent Universe |
| ![Nhật ký mobiGlas](images/nhat-ky-mobiglas.jpg) | ![Ủy thác mobiGlas](images/uy-thac-mobiglas.jpg) |
| Nhật ký trên mobiGlas | Ủy thác trên mobiGlas |

## Phiên bản

| File | Bản game | Số dòng chuỗi |
|---|---|---|
| `global(VN5.0).ini` | Alpha 5.0 | 94.907 |
| `global(VN4.10.3).ini` | Alpha 4.10.3 | 91.358 |

## Quy ước dịch thuật

Toàn bộ quy tắc dịch, thuật ngữ A–Z và cách viết hoa nằm trong file [`Quy ước Lilith.txt`](Quy%20%C6%B0%E1%BB%9Bc%20Lilith.txt). Khi góp ý hoặc sửa bản dịch, vui lòng theo đúng quy ước này để giữ thuật ngữ thống nhất.

## Cài đặt (bản chơi trong game)

1. Vào mục [Releases](../../releases/latest) và tải file zip bản **ít dấu** mới nhất (`SC.VN.<phiên bản>.it.dau.zip`).
2. Giải nén, chép thư mục `Data` và file `USER.cfg` vào thư mục `StarCitizen\LIVE\` (ghi đè nếu được hỏi).
3. Nếu bạn đã có sẵn `USER.cfg`, chỉ cần thêm hai dòng sau vào file cũ thay vì ghi đè:
   ```
   g_language = chinese_(traditional)
   g_languageAudio = english
   ```
4. Mở game, chữ trong game sẽ hiện tiếng Việt (giọng nói vẫn là tiếng Anh).

## Vì sao trong game dùng bản ít dấu?

Do nhà phát triển game là CIG chưa đưa đầy đủ các ký tự tiếng Việt vào font chữ của game, tôi đã kiểm tra toàn bộ các ngôn ngữ mà game đang hỗ trợ để tìm ra phương án thay thế hiệu quả nhất. Cụ thể, bản chơi trong game được xây dựng trên nền tiếng Trung (phồn thể) vì đây là ngôn ngữ chứa nhiều ký tự tiếng Việt nhất. Những dấu mà font không có sẽ được thay bằng ký tự gần giống, nên bản trong game là bản **ít dấu**.

File `global(VN5.0).ini` đủ dấu trong repo là bản gốc dùng để biên tập; bản ít dấu trong Releases được xuất ra từ file này. Releases cũng có bản đủ dấu (`SC.VN.<phiên bản>.du.dau.zip`) để đọc và góp ý, không dùng để chơi vì chữ thiếu trong font sẽ hiện thành ô vuông.

## Góp ý và cộng đồng

- Phát hiện lỗi dịch hoặc thuật ngữ chưa hợp lý? Bấm [báo lỗi dịch](../../issues/new/choose) và điền theo mẫu (key, câu hiện tại, câu đề xuất).
- Tham gia Discord của **Viettel Interstellar Enterprise (VIE)** để trao đổi và nhận thông báo cập nhật: https://discord.gg/FdCfPaXqx

## Ghi công

- Cảm ơn **Mr.Kraken** với công cụ **StarStrings**, được dùng làm nền tảng cho bản Việt hoá này.
- Cảm ơn các thành viên VIE đã chơi thử và góp ý.

## Giấy phép

Phần biên dịch tiếng Việt thuộc **EmiyaNP**, phát hành theo giấy phép [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.vi) (xem file [LICENSE](LICENSE)):

- **Ghi công:** dùng lại hoặc chỉnh sửa phải ghi rõ tác giả EmiyaNP và dẫn link về repo này.
- **Phi thương mại:** không được dùng cho mục đích kiếm tiền.
- **Chia sẻ tương tự:** bản phái sinh phải phát hành theo cùng giấy phép.

Star Citizen, văn bản gốc tiếng Anh và các tên riêng trong game thuộc về Cloud Imperium Games. Đây là dự án cộng đồng phi chính thức (Made by the Community), không liên kết hay được CIG xác nhận.
