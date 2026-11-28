# Bài học edit video Thế Hoàng (Video 26–35 – 21/11/2026)
Bổ sung cho bai-hoc-lam-video-the-hoang.md. Đọc cả hai trước khi dựng.

## Thẻ minh họa (cảnh trám) phải có đồ họa (anh duyệt 21/11, áp dụng từ Video 27)
- Anh chê thẻ chỉ có chữ là "khô cứng". Thẻ cảnh trám phải có đồ họa vẽ vector: icon (laptop, điện thoại, camera, chip, RAM, SSD, wafer, card AI, máy chủ), biểu đồ cột, vòng tròn phần trăm (donut), đồng hồ đo, lịch, mốc thời gian, biển cấm.
- Không dùng logo hay ảnh thật của hãng (tránh bản quyền); tên hãng hiện bằng viên thuốc chữ.
- Thư viện gx.py (PIL, vẽ gấp đôi rồi thu nhỏ cho mịn): nền navy lưới chấm và quầng sáng, băng vàng trên/dưới, khung kính. Thẻ 1080x900, tên g_q{N}.png (N là số clip), tạo bằng gfx{NN}.py. Làm bảng phác thảo (sheet.png) cho anh duyệt trước khi dựng.
- Hay lỗi: chữ/bong bóng đè mũi tên hoặc mép khung (">200%", "x2", dấu "?"). Thu nhỏ cột, dời bong bóng, xem lại bảng thẻ trước khi dựng.

## Chữ chèn thêm (anh dặn 21/11)
- Chữ thêm vào thẻ theo **kiểu highlight**: tiêu đề trên nền vàng (chữ navy) và nền đỏ (chữ trắng), không dùng chữ trần viền đen.
- **Không cần thiết thì không có chữ**: bỏ chú thích nhỏ trên hình (nhãn RAM, SSD, wafer, câu giải thích dưới hình). Chỉ giữ chữ bắt buộc: số liệu, mốc ngày, tên riêng, tên các lựa chọn.
- **Không chèn chữ lên ảnh minh họa; không che mặt nhân vật**: thẻ chỉ nằm nửa trên khung; dựng xong phải xem khung thật để chắc mặt không bị che.

## Âm thanh (anh dặn 21/11)
- Thêm nhiều hiệu ứng hơn: whoosh khi thẻ vào và khi thẻ ra, pop + ding khi thẻ hiện, tick giữa thẻ, thud khi thẻ ra, pop ở đầu video (trong b4m: add POP, TICK, WH, THUD theo từng thẻ).
- Mỗi video một bản nhạc khác nhau (nhịp, hợp âm khác).

## Kịch bản podcast từ video TikTok của người khác
- Anh gửi link TikTok và nói "làm podcast đủ nội dung, không cố định số video". Lấy phụ đề ASR bằng trình duyệt: JSON __UNIVERSAL_DATA_FOR_REHYDRATION__ → itemStruct.video.subtitleInfos (track vie-VN). WebFetch bị chặn bởi robots.
- ASR có lỗi: đối chiếu nguồn bằng tìm kiếm web (Video 27: Thông tư 63/2026/TT-BKHCN, hiệu lực 1/1/2027, lệnh cấm 15/12/2015). Không đưa vào lời đọc điều creator không nói trừ khi anh cho phép thêm.
- Tách clip không quá ~36 âm tiết (Video 27 có 19 clip), từ nước ngoài viết theo cách đọc tiếng Việt cho Iggy (lap-tóp, oa-phơ, hát bê em...), hiển thị trên hình bằng tên thật.
- Xin anh duyệt đúng MỘT lần với kịch bản hoàn chỉnh. Anh từng bực vì em hỏi duyệt hai lần (bản đầu còn dòng quá dài): phải đọc kỹ tài liệu dự án và làm kịch bản đạt chuẩn trước khi gửi anh.

## Iggy
- Mỗi tin tối đa 6 clip; Iggy tự báo clip làm lại (đuôi thở, tiếng rõ ở đuôi) và hỏi "làm tiếp": nhắn "làm tiếp" để làm phần còn lại.
- Sau khi tải xong clip thì dựng ngay, không chờ anh; chỉ đăng khi anh ra lệnh.

## Đăng 4 nơi (Video 26 đã đăng xong)
- FB cá nhân: bấm ô viết bài (không bấm biểu tượng video đỏ vì dẫn tới Live Producer) → biểu tượng ảnh/video.
- Fanpage: "Chọn hình thu nhỏ" → Tải lên (nhãn "Chỉnh sửa" mở trình cắt âm thanh, không phải ảnh bìa).
- TikTok mới đăng hiện "Only me" trong lúc kiểm tra; YouTube "Đã đăng video" là xong.

## Việc anh phải nghe (em không nghe được)
- Từ cuối các clip có đuôi giọng muộn; tên nước ngoài đọc theo âm tiếng Việt (Nvidia, Microsoft, Google, OpenAI); số liệu lấy từ phụ đề ASR.

## Vùng an toàn giao diện app (anh dặn 21/11, áp dụng từ Video 35 trở đi; video đã đăng không sửa)
- Lỗi V34 trên FB: thanh "Tìm thước phim liên quan" (FB) / ô tìm kiếm (TikTok) che băng chữ tiêu đề ở đầu thẻ (khoảng y 125–235 trên khung 1080x1920).
- Quy tắc: mọi chữ/đồ họa phải nằm ở **y ≥ 255** (và trên băng vàng ở y=896). Chữ phụ đề, Tag, Card, Band (ASS) đặt MarginV ≥ 265 cho phần trên; phần dưới giữ dưới vùng nút (phụ đề MarginV 330).
- Cách làm trong pipeline: sau khi chạy gfxNN.py, chạy safezone.py: thu nhỏ vùng y 20–780 của mỗi g_q*.png xuống 886x623, dán vào nền navy ở (97,258), giữ vạch vàng mảnh trên cùng; trong b4mNN.py đổi `Style: Tag` và `Style: Band` MarginV thành 265. Chạy safezone.py chỉ MỘT lần mỗi lần gfx (chạy lại gfx rồi mới chạy lại safezone).
- Luôn xem sheet.png: tiêu đề phải bắt đầu dưới ~y 255 (≈28% chiều cao).

## Quy trình Muse (Vesper) → dựng → đăng (tổng kết 21/11, Video 28–35)
- Kịch bản: em tự viết theo chuẩn tài liệu; Vesper tạo clip 10 giây/clip, nhắn từng đợt (≤6 clip) và hỏi "làm tiếp". Số đọc bằng chữ; chuyện thuế/tin tức không thêm câu chốt bất động sản.
- Hook: clip 1 phải giật (con số lớn + câu hỏi "Anh chị có nằm trong số đó không?"); giọng "chia sẻ" gần gũi khi anh dặn.
- Tải clip từ Muse: danh sách chat bị ảo hóa nên blob của clip đã cuộn khỏi màn hình bị thu hồi. Quét nhãn lá /^Video NN - Clip \d+:?$/, tìm video gần nhất bên dưới (khoảng −5..300 px, duration>8, có currentSrc), fetch blob và tải ngay (vNN_cK.mp4) khi cuộn container column-reverse lên; reset window.__done trước mỗi video mới.
- Nếu file .tmp không đổi tên .mp4: đo kích thước blob từng clip bằng JS, ghép với .tmp trong Downloads theo dung lượng, stage file .tmp bằng device_stage_files rồi cp thành cN.mp4. Kiểm tra trùng dung lượng giữa các clip.
- Kiểm tra đuôi: `ffmpeg -ss 9.6 -i cN.mp4 -vn -af astats -f null -` (RMS rất thấp = đuôi im; còn tiếng = có thể bị cắt chữ). Clip Vesper báo "chưa tạo được" phải nhờ làm lại.
- Chuỗi dựng: dataNN.py → gfx_cardsNN/gfxNN.py (xem sheet) → safezone.py → musicNN.py (nhạc mới mỗi video) → coverNN.py (cần khung 0.1 s mắt mở, miệng khép) → b3mNN.py → b4mNN.py (chạy nền ~3–5 phút) → ffprobe, loudnorm ≈ −16 LUFS, xem vài khung.
- Giao file: SendUserFile rồi device_commit_files bằng fileUuid (stagedPath đơn thuần bị HTTP 400). Tạo bản tên riêng "AAA-VIDEO35-….mp4" và "AAA-BIA35-….jpg" để chọn file không nhầm.

## Đăng 4 nơi: lỗi hay gặp và cách tránh
- Hộp chọn file của YouTube từng tải nhầm V32 bốn lần: sau khi chọn LUÔN kiểm tra "Tên tệp" đúng video, rồi kiểm tra thumbnail đúng; dùng tên AAA để dễ chọn (gõ số video vào ô tìm của hộp chọn).
- YouTube: tải thumbnail riêng; "Không, nội dung này không dành cho trẻ em"; Tiếp ×3; Công khai; Xuất bản; chờ "Đã đăng video".
- TikTok Studio: ô chú thích (contenteditable) → "Edit cover" → "Upload cover" → Save → Post. Đăng xong hiện trạng thái kiểm tra trong content.
- FB cá nhân "The Hoang": facebook.com/me → Ảnh/video → chú thích → Tiếp → "Chỉnh sửa thước phim" → Tiếp → Cài đặt thước phim → bấm hình thu nhỏ → Chỉnh sửa → Tải lên (ảnh bìa) → Lưu → Đăng. KHÔNG dùng "Thay đổi hình thu nhỏ" trong trình chỉnh sửa.
- Fanpage "Thế Hoàng": đổi tài khoản bằng avatar (hàng 2 là tài khoản kia; hàng 3 là Hải Yến: không bao giờ chọn) → facebook.com/post/create → thêm video → "Chọn hình thu nhỏ" → Đăng.
- Sau khi đăng phải kiểm tra lại ảnh bìa trên cả 4 nơi (YouTube: phóng ảnh từ ytcp-video-row; TikTok: phóng CSS zoom; fanpage: tab reels), và kiểm tra bài FB cá nhân sau khi xử lý xong. Chỉ đăng khi anh nói "đăng".
- Bản nháp riêng tư V32 (4 cái) trên YouTube chưa xóa; chỉ xóa khi anh nói "xóa".

## Việc em không làm được
- Không nghe được âm thanh: chuyển nguyên văn ghi chú chất lượng của Vesper (cao độ giọng, từ nghe sai) cho anh; những chỗ rút gọn hoặc không chắc phải báo rõ.

## Ảnh bìa chia đôi: MC một bên, ảnh nội dung/nhân vật một bên (anh dặn 23/11, từ Video 48 trở đi; V47 làm mẫu)
- Mỗi bìa dùng ảnh anh (MC) một bên và ảnh nội dung hoặc nhân vật trong câu chuyện bên kia. Mẫu và code đầy đủ: mau-bia-chia-doi-mc-nhan-vat-video47.md (cover47h.py).
- Chữ giữ vị trí cũ: dòng vàng y=300, dòng trắng y=405, băng đỏ y 1290–1450 hai dòng (vùng an toàn).
- Bố cục anh duyệt: nền navy đậm có quầng sáng xanh; MC trái, nhân vật/ảnh phải; hai ảnh hòa vào nền bằng mặt nạ mờ dần ở mép (không khung, không viền); mặt hai bên cùng cỡ và mắt ngang nhau (khoảng y 860–900); vạch vàng chéo mảnh ở giữa (x ≈ 515–566, y 520–1290); phần dưới y > 1180 mờ dần vào nền navy.
- Các kiểu anh đã chê ("không hợp lý"): hai khung bo góc viền vàng bằng nhau (V4); MC to giữa với nhân vật là hình tròn nhỏ chồng lên vai (V2, V5); MC thu nhỏ giữa nền sọc (V3).
- Lỗi cần tránh: kéo giãn viền ảnh bằng pad cạnh gây sọc/cắt tóc; phóng ảnh nhân vật quá lớn làm mờ vỡ và cắt cằm; để mặt nhân vật lớn hơn mặt MC. Ảnh nhân vật nên là chân dung ngang (lấy từ ảnh anh gửi), thu 0.6–0.65 để mặt cỡ mặt MC.
- Luôn xem bìa thật trước khi gửi; anh duyệt bằng "ok", sau đó mới giao file và chờ lệnh "đăng".
- Thẻ minh họa trong video cũng dùng ảnh anh gửi (hàm pc() trong head.txt: ảnh bo góc 860x330, viền vàng, nhãn đôi bên dưới); không dùng ảnh Seedance 2.5 khi nội dung nói 2.0.

## Làm video thật hấp dẫn, không nhàm chán (anh dặn 23/11; mẫu anh gửi: TikTok @tinhbao.thitruong "Vì sao các nước đồng loạt khuyên dân chuẩn bị túi khẩn cấp", link vt.tiktok.com/ZSsLu4H8T, dài 3:50)
Anh hỏi "làm được edit như này không" và dặn ghi vào bài học. Cách clip mẫu giữ người xem (em xem được hình, chưa nghe được âm thanh):
- **Bìa/hook đối lập**: bìa chia đôi MC + tiêu đề hai vế đối nhau, mỗi vế một màu highlight (vàng chanh vs đỏ): "HOẢNG SỢ vs HÓNG CHUYỆN", kèm câu hỏi kéo người xem vào ("Bạn sẽ làm gì?").
- **MC không đứng yên lâu**: MC nói trực diện nhưng liên tục xen cảnh trám toàn màn hình; mỗi ý một hình khác.
- **Cảnh trám là đồ họa động, kể chuyện bằng hình**: bản đồ nền tối, viền quốc gia phát sáng, icon (ba lô) bay/nối từ nước này sang nước khác; mỗi nước một màu viền (cam, xanh...). Hình thể hiện đúng điều đang nói, không chỉ trang trí.
- **Số liệu to, đặt ngay cạnh đối tượng**: "72 GIỜ" cạnh Thái Lan, "3 NGÀY" cạnh Anh; chữ highlight, rất ít chữ khác.
- **Nền tối, màu sáng nổi** (vàng chanh, xanh điện, cam) để mắt luôn có điểm nhìn.

Quy tắc dựng áp dụng từ Video 49 (kết hợp các bài học cũ, không thay thế):
1. Clip 1 phải giật: con số lớn + câu hỏi (như mục Hook), bìa đối lập hai vế.
2. Đổi hình thường xuyên: mỗi clip 10 giây có ít nhất 2–3 lần đổi cảnh (MC ↔ thẻ, hoặc thẻ động chuyển đối tượng); không để một khung tĩnh quá ~3–4 giây (em đề xuất, anh chỉnh nếu thấy nhanh/chậm).
3. Ưu tiên thẻ **động** (viền sáng vẽ dần, icon bay, số đếm nhảy, mốc thời gian chạy) hơn thẻ tĩnh; vẫn là vector tự vẽ, không logo/ảnh thật của hãng.
4. Mỗi ý quan trọng có một con số hoặc một mốc ngày hiện to, đúng chỗ và đúng lúc người đọc nhắc.
5. Giữ nguyên các luật đã chốt: chữ highlight, ít chữ, không che mặt MC, vùng an toàn y ≥ 255, nhiều hiệu ứng âm thanh, mỗi video một nhạc nền, không khoảng lặng, nói nhanh hơn một chút.
6. Với bài địa lý/quốc tế (nhiều nước, nhiều mốc): dùng thẻ bản đồ nền tối, viền quốc gia phát sáng + icon + số liệu cạnh từng nước.
7. Duyệt sheet.png (có cả thẻ động ở dạng khung tĩnh) với anh trước khi dựng, như cũ.
