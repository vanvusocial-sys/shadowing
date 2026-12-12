# Shadowing: hướng dẫn cài đặt

App gồm các file trong thư mục này: `index.html`, `manifest.webmanifest`, `sw.js`, thư mục `icons/` và `vendor/`. Giữ nguyên cấu trúc thư mục khi tải lên.

## 1. Đưa app lên mạng bằng GitHub Pages (miễn phí, khoảng 10 phút, chỉ làm một lần)

Micro và chế độ cài như app trên iPhone chỉ chạy khi mở qua đường link https, nên cần đưa app lên mạng.

1. Vào https://github.com/signup, tạo tài khoản miễn phí (nếu chưa có).
2. Bấm dấu **+** góc trên phải → **New repository**.
   - Repository name: `shadowing`
   - Chọn **Public**
   - Bấm **Create repository**.
3. Ở trang repo vừa tạo, bấm link **uploading an existing file**.
4. Giải nén file zip trên máy tính. Mở thư mục `shadowing-app`, chọn **tất cả bên trong** (index.html, manifest.webmanifest, sw.js, HUONG-DAN.md, thư mục icons, thư mục vendor) rồi kéo thả vào trang GitHub. Đợi tải xong rồi bấm **Commit changes**.
5. Vào **Settings** (trên cùng của repo) → menu trái chọn **Pages**.
   - Mục *Branch*: chọn `main`, thư mục `/ (root)`.
   - Bấm **Save**.
6. Đợi 1–2 phút rồi tải lại trang. Link app hiện ở đầu trang, dạng `https://<tên-bạn>.github.io/shadowing/`.

Link này chỉ dẫn tới phần giao diện. API key của bạn chỉ lưu trên máy bạn, không nằm trên GitHub.

## 2. Mở trên laptop

- Mở link ở bước 1 bằng Chrome, Edge hoặc Safari. Khi trình duyệt hỏi quyền micro, bấm **Cho phép**.
- Bấm biểu tượng bánh răng → dán key Azure (mục 4), và key Gemini nếu muốn (mục 5).
- Chrome/Edge: biểu tượng **Cài đặt app** ở cuối thanh địa chỉ giúp mở app trong cửa sổ riêng.
- Phím tắt:
  - **Space**: ghi / dừng
  - **P**: phát
  - **← →**: tua 5 giây
  - **A, B**: đặt điểm lặp
  - **Ctrl/⌘ + Enter**: chấm điểm

## 3. Cài lên màn hình chính iPhone

1. Mở link ở bước 1 bằng **Safari**. Phải là Safari, Chrome trên iPhone không cài được.
2. Bấm nút **Chia sẻ** (ô vuông có mũi tên lên) → **Thêm vào MH chính** → **Thêm**.
3. Mở app từ icon mới trên màn hình chính. Lần đầu ghi âm, bấm **Cho phép** micro.
4. Vào Cài đặt trong app, dán key lần nữa. App cài trên màn hình chính có bộ nhớ riêng, không dùng chung với tab Safari.

## 4. Lấy key Azure miễn phí (chấm điểm)

1. Vào https://portal.azure.com, đăng nhập hoặc tạo tài khoản Microsoft. Azure có thể hỏi thẻ để xác minh danh tính.
2. Ô tìm kiếm gõ **Speech services** → **+ Create**.
3. Điền thông tin:
   - Resource group: **Create new**, đặt tên bất kỳ.
   - Region: **Southeast Asia**.
   - Name: tên bất kỳ.
   - **Pricing tier: Free F0**. Tuyệt đối không chọn S0.
4. **Review + create** → **Create** → **Go to resource** → **Keys and Endpoint** → copy **KEY 1**.
5. Trong app: Cài đặt → dán key, chọn Region `southeastasia` → **Kiểm tra key**.

Về chi phí: gói F0 không bao giờ tự tính tiền. Hết 5 giờ/tháng thì Azure chỉ ngừng chấm tới tháng sau. App còn tự khoá sớm hơn, ở mốc 4 giờ 30 phút.

## 5. Lấy key Gemini miễn phí (nhận xét sâu, trọng âm)

1. Vào https://aistudio.google.com/apikey, đăng nhập Google → **Create API key**.
2. Trong app: Cài đặt → dán key → **Kiểm tra**. App tự chọn model miễn phí.
3. Không bấm "Set up billing". Không có billing thì không thể bị tính tiền.

## Lưu ý

- Bản ghi chỉ nằm trong bộ nhớ tạm. Ghi bản mới hoặc đóng app là bản cũ mất.
- Kết quả "Bạn phát âm gần như /…/" là ước lượng từ điểm số Azure, không phải bản ghi IPA chính xác.
- Có thể bấm "Xem thử kết quả mẫu" ở màn Kết quả để xem giao diện trước khi có key.
- Cập nhật app: tải các file mới lên repo, ghi đè file cũ. App tự lấy bản mới khi mở lại (có thể cần mở hai lần).
