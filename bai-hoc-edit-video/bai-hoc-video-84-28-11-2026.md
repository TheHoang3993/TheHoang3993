# Bài học Video 84 (28/11/2026) — anh dặn khi dựng cấp sổ đỏ

## Quy tắc dựng MỚI NHẤT (đè bản cũ khi mâu thuẫn)
1. Bố cục chia 2 phần: phần minh họa (thẻ 1080x640 vẽ vector, tiêu đề vàng/đỏ, icon) nằm cố định NỬA TRÊN (y 256–896, vạch vàng ở y 896, vùng y<256 để trống cho giao diện app); nhân vật nằm NỬA DƯỚI (cắt từ khung gốc y 380–1404, mặt rõ). Thẻ đổi theo từng clip. Thẻ KHÔNG ĐƯỢC chèn lên đầu/mặt nhân vật.
2. Không phụ đề (anh dặn 28/11).
3. Tốc độ: 1,4 lần (atempo 1.4; bản 1,12 và 1,25 anh đều chê chậm). Cắt đuôi im lặng sát lời (lời dứt + 0,3 s).
4. Nhạc nền tổng hợp (pad + đàn gảy nốt rải) nhỏ hơn giọng, SFX whoosh + pop + ding khi đổi thẻ, loudnorm -16 LUFS, đỉnh dưới -1,4 dBFS.
5. Phải đọc ĐỦ và mới nhất tất cả bài học trước khi dựng (anh từng chê em dùng bản skill edit cũ).

## Quy trình tải clip từ Muse
- Trình duyệt trong app không lưu được file xuống máy anh. Nhờ Ember đưa clip lên Google Drive, em tải bằng connector Drive (download_file_content; file nhỏ hơn 3 MB).
- Mỗi video một thư mục riêng trong KOLS THẾ HOÀNG: VIDEO85-tên-ngắn, bên trong clip01.mp4... đủ số clip. Đã dặn Ember.
- Video thành phẩm trên 3 MB: connector Drive không nhận, anh tự kéo vào thư mục; ảnh bìa nhỏ thì em tải lên được (file reference sha256:<hash>:<đường dẫn> chỉ chạy cho file nhỏ).
- Trước khi gõ vào Muse phải chụp màn hình kiểm tra tab (anh có thể đã điều hướng sang trang khác).

## Đăng
- Metricool: kiểm tra tiktokData = thehoang.dautu, chia sẻ file Drive "bất kỳ ai có liên kết", hẹn đăng từng mạng (facebook REEL, tiktok, youtube short), nhắc anh đổi file về Riêng tư. Facebook cá nhân anh đăng tay.
