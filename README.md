# 🏓 Pickleball Minigame

Ứng dụng web tổ chức giải pickleball minigame. Toàn bộ nằm trong **một file `index.html`**, không cần cài đặt, không cần cơ sở dữ liệu, không cần mạng.

## Cách chạy

- **Trên máy tính / điện thoại:** mở trực tiếp file `index.html` bằng trình duyệt (Chrome, Safari…).
- **Đưa lên mạng:** tải file `index.html` lên bất kỳ dịch vụ web tĩnh nào (GitHub Pages, Netlify, Vercel, hosting thường…).
- Dữ liệu tự lưu trong trình duyệt của máy đang dùng. Tải lại trang không mất dữ liệu.

## Các bước tổ chức giải

1. **Ghép cặp** – nhập danh sách người chơi (mỗi dòng một người), chạm vào tên để đánh dấu người *cố định*. Bấm **Ghép cặp ngẫu nhiên**: mỗi người cố định được ghép với một người ngẫu nhiên trong số còn lại. Ví dụ 16 người, cố định 8 → 8 cặp. Nếu các cặp đã có sẵn, dùng ô **Nhập đội có sẵn**. Có thể sửa tên đội sau khi ghép.
2. **Chia bảng** – chọn số bảng (ví dụ 8 đội, 2 bảng → mỗi bảng 4 đội) rồi bấm **Bốc thăm**. Lịch thi đấu vòng tròn được tạo tự động.
3. **Vòng bảng** – nhập tỉ số từng trận, bảng xếp hạng cập nhật ngay. Thắng được 2 điểm, thua 0 điểm. Thứ tự xếp hạng: điểm → hiệu số → đối đầu → tổng điểm ghi được. Chọn tổng số đội vào vòng loại trực tiếp: app lấy lần lượt các đội nhất, nhì… của các bảng; nếu không chia đều thì lấy thêm các đội xếp hạng kế tiếp có thành tích tốt nhất (điểm → hiệu số → bốc thăm). Ví dụ 7 bảng lấy 16 đội = 7 đội nhất + 7 đội nhì + 2 đội hạng ba tốt nhất; 3 bảng lấy 4 đội = 3 đội nhất + 1 đội nhì tốt nhất.
4. **Loại trực tiếp** – hai cách:
   - *Sinh lịch từ vòng bảng*: tự xếp nhất bảng gặp nhì bảng khác (A1–B2, B1–A2…), hạn chế 2 đội cùng bảng gặp nhau sớm.
   - *Bốc thăm ngẫu nhiên*: chọn số đội, tick các đội tham gia, rồi bốc thăm cặp đấu.
   - Nếu số đội không phải 2, 4, 8, 16… sẽ có đội được miễn đấu vòng đầu. Có thể bật trận tranh hạng 3 và chỉnh tay các cặp vòng đầu.
5. **Quay ưu tiên** – chọn trận (hoặc gõ tên 2 đội), bấm **Quay** để chọn ra đội được ưu tiên chọn sân / bóng.

## Menu ☰

- Đổi tên giải, bật/tắt hiệu ứng bốc thăm.
- **Sao chép kết quả** dạng chữ để dán vào Zalo / Messenger.
- **Lưu / Mở file dữ liệu (.json)** để sao lưu hoặc chuyển sang máy khác (chỉ hoạt động khi mở file `index.html` trực tiếp hoặc từ hosting riêng).
- **Xoá toàn bộ** để tạo giải mới.
