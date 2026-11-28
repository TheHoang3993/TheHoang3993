# Bài học nhanh Video 76–79 (27–28/11/2026)

Anh dặn: làm xong phải tự CHECK xem video có lỗi không trước khi giao và trước khi đăng; video đã đăng thì không làm lại (anh lười đăng lại), lỗi ghi vào bài học để lần sau không lặp.

## Lỗi thấy ở Video 77 (đã đăng, không làm lại)
- Clip 01 và clip 10 do Muse mới (Ren) làm, KHÁC bối cảnh và ánh sáng so với 10 clip của Ember: clip 01 nền ấm với bàn mixer và đèn vàng, clip 10 nền có màn hình tím; các clip còn lại nền tối với màn hình sóng âm. Khuôn mặt cũng hơi khác. Khi ghép, người xem thấy bối cảnh nhảy giữa chừng.
- Em chỉ kiểm tra giọng (đo phổ), thời lượng, im lặng cuối, mà KHÔNG so sánh hình (nền, ánh sáng, mặt) của clip mới với các clip cũ. Clip 12 giọng cũng ở mức biên (5,9) nhưng vẫn dùng.
- Em chỉ xem một dải 14 khung hình rồi giao, chưa xem khung từng clip.
- Anh còn báo "có đoạn video lỗi thoại" nhưng chưa chỉ rõ đoạn nào. Em không nghe được tiếng (không có công cụ nhận dạng, ElevenLabs hết credit), nên chưa biết đúng chỗ.

## Quy tắc lần sau
1. Sau khi dựng xong, tự check trước khi gửi anh: xem khung hình của TỪNG clip (ít nhất 2 khung mỗi clip) và so nền, ánh sáng, khuôn mặt, trang phục giữa các clip; nghe/đo giọng từng clip; xem lại cả thẻ minh họa (không bị cắt chữ, không mất trục biểu đồ). Có lệch thì báo anh trước khi giao, không để anh phát hiện.
2. Không trộn hai Muse khác nhau trong cùng một video. Nếu Muse hết hạn mức 24 giờ giữa chừng: báo anh, chờ reset hoặc làm lại TOÀN BỘ clip bằng một agent. Nếu buộc dùng agent mới cho vài clip, bắt nó dùng đúng ảnh mẫu bối cảnh của agent cũ (gửi khung hình của clip cũ làm ảnh mẫu) và so khung đầu của clip mới với clip cũ trước khi dựng.
3. Đừng làm lại clip quá nhiều lần với Muse: mỗi lần làm lại tốn hạn mức. Rút gọn lời ngay từ đầu (tối đa 25–28 từ mỗi clip, lời dứt trước 9,3 giây) để khỏi phải làm lại. Ở Video 78, dặn "đọc nhanh hơn" KHÔNG có tác dụng (Ember đo tốc độ vẫn khoảng 3 từ một giây); chỉ rút gọn lời mới giúp clip dứt sớm. Clip 29–34 từ thường dứt 9,6–10 giây.
4. Muse mới cần: ảnh tham chiếu (anh đính kèm), 2 clip mẫu giọng (anh đính kèm bằng dấu +), tin dạy quy tắc, rồi ảnh mẫu khung hình để anh duyệt. Anh muốn ảnh mẫu chuyên nghiệp, ánh sáng rõ nét.
5. Ghép clip tải về với số clip: so thời điểm lời dứt Muse báo với silencedetect; khoảng lặng dài nhất cũng phân biệt được hai clip có giờ dứt gần nhau. Tải clip trong trang Muse bằng JS (fetch blob + a[download]); file về Downloads thường mang tên GUID .tmp, tìm theo kích thước; lần sau đặt tên download có thể giữ nguyên tên.
6. Chữ nhận lệnh: khi anh nói "chép đi" (chép nội dung video gốc) thì chép SÁT lời video gốc, đừng tự viết lại ý hay thêm số liệu từ báo. Em đã viết lại hai lần sai ý nên Muse phải làm clip thừa (tốn hạn mức). Cần lời thật của video TikTok: lấy phụ đề tự động trong dữ liệu trang (subtitleInfos → WebVTT, xem doc kịch bản Video 78), không cần nhận dạng giọng.
7. Gõ tin cho Muse: sau khi bấm Return phải chụp màn hình xem tin đã lên chat chưa (có lần tin không gửi được vì ô chat chưa nhận chữ); chat Muse có thể bị đăng xuất, khi đó phải nhờ anh đăng nhập lại, em không tự đăng nhập.
8. Mất kết nối trình duyệt app (tool Claude_Browser biến mất): em không làm gì được với Muse, báo anh mở lại cuộc trò chuyện trong app trên máy có Muse.
9. **Giọng (anh dặn 28/11 lúc làm Video 79): cao độ giọng (Hz) cứ thế nào cũng được, hợp lý là được. Điều quan trọng là các clip phải đúng giọng MỘT người.** Đừng loại clip chỉ vì lệch cao độ và đừng làm lại clip chỉ vì Hz; chỉ loại khi giọng nghe là người khác (đo phổ bằng vcheck.py) hoặc giọng không đều bất thường. Đã dặn Ember bỏ qua cao độ.
10. Lời đọc có tên người hoặc câu có ngày tháng dài, hay câu "bảy phẩy sáu tỷ" ở Video 79 làm Ember không tạo được clip: bỏ tên người khỏi lời đọc (hiện bằng chữ trên màn hình), rút gọn câu, hoặc diễn đạt khác.

## Đồ họa
- Biểu đồ làm thẻ minh họa: chỉ cắt phần đường biểu đồ (không hình người, không nút chọn, không thanh số liệu), đệm nền trắng cho vừa tỉ lệ khung 860x330 thay vì cắt, để thấy đủ đường và trục.
- Ảnh chung cư anh gửi thay thẻ icon; ảnh có watermark (HouseNow, PropertyPlus) và ảnh phối cảnh không dùng.
- Chủ đề không có ảnh thật (Video 78): thẻ dùng icon (nhà, người, đồng xu, biển cấm, dấu tích, đồng hồ đo, hai mũi tên, lịch) và bìa bên phải là khung icon nhà.
- Bìa: vẫn giữ nhân vật Thế Hoàng bên trái; ảnh thật chung cư (nếu có) thay bảng số liệu bên phải (nhãn đỏ ngắn). Anh dặn "thay vào bên cạnh", không bỏ nhân vật.
- Nhãn trong khung nhỏ: cỡ chữ phải đo vừa khung (nhãn "-22,3% SO VỚI ĐỈNH" cỡ 32 mới vừa). Biểu tượng chữ đơn như dấu hỏi nhỏ xíu trong khung, nên dùng cụm chữ (ví dụ "AN NINH?").

## Đăng
- Sau khi anh nói "đăng", chỉ khi anh nhắn "ok rồi" thì hỏi lại một câu để chắc.
- Menu avatar Facebook: dòng đang dùng nằm đầu; chọn "The Hoang" = cá nhân, "Thế Hoàng" = fanpage; xác nhận bằng ô "Thế Hoàng ơi, bạn đang nghĩ gì thế?".
- YouTube: tiêu đề tối đa 100 ký tự; lần này mô tả gõ lần đầu vẫn nhận (kiểm bằng độ dài #textbox).
- Fanpage: caption dài làm ô Thêm video dịch xuống (khoảng y=358, không phải 385); chụp màn hình trước khi bấm.
- Video 78 (28/11): TikTok có bản nháp cũ chưa lưu hiện "Discard" khi mở trang tải lên, bấm Discard. YouTube: gõ tiêu đề/mô tả, danh sách hashtag gợi ý che khung thì bấm vùng trống (không bấm Escape); nếu hiện "vẫn đang kiểm tra nội dung" thì "Vẫn xuất bản". Facebook: trang cá nhân vào /reels/create hiện hộp thoại; đổi tài khoản qua avatar, dòng "Thế Hoàng" trên cùng = fanpage.
