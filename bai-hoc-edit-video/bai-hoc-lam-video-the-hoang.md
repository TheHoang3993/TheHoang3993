# Bài học làm video KOL Thế Hoàng (cập nhật 20/11/2026)

Kênh: Fanpage Thế Hoàng, TikTok The.Hoang, YouTube The Hoang (UC2AsqLzG41Hm5H9HfV5qOZg) (tách riêng KOL Hải Yến). Quy trình: Pip (Muse) viết kịch bản và tạo clip AI, Claude dựng (phụ đề, icon, nhạc, SFX) và đăng.

## Lỗi chất lượng đã gặp ở các video đã làm
1. **Đồ vật biến mất/xuất hiện vô lý** trong clip (vật cầm tay, bối cảnh tự đổi). Ví dụ series 15 clip: Muse từng cho cầm bảng trắng trống, phi logic, phải làm lại.
2. **Hành động chưa đủ logic**, không đúng ngữ cảnh, động tác lạ.
3. **Có chữ Trung Quốc/ký tự lạ** trong khung cảnh (biển hiệu, giấy tờ, màn hình, sách).
4. **Chưa đủ độ nét**: clip Pip xuất 720x1280, dựng lên 1080x1920 nên mềm.
5. **Sai trang phục**: Pip cho mặc vest dù đã dặn không vest (video "Thuê nhà": clip 3, 5, 6), lọt cảnh quán cà phê dù đã dặn không.
6. **Miệng không khớp lời** (audio ghép sau); clip kể voiceover thì miệng khép, chỉ clip nói trực tiếp mới lệch khẩu hình.
7. Pip mỗi tin nhắn tối đa 6 clip, hay lỗi 1–2 clip, phải nhắc làm lại.
8. **Nhân vật bị lệch khỏi người thật**: Pip đôi khi ra avatar hoạt hình/đeo kính râm thay vì người thật.
9. **Kịch bản Muse quá dài so với 10 giây**: phải nói rõ "mỗi video là 1 clip 10 giây", không phải 9 clip.
10. **Sai giọng (17/11)**: brief ghi nhầm "giọng nữ" cho podcast Thế Hoàng. Podcast Thế Hoàng luôn dùng **giọng nam miền Bắc**; kiểm tra brief trước khi gửi.

## Quy tắc áp dụng cho mọi video sau (đã gửi Pip)
- Vật cầm tay giữ nguyên cả clip; bối cảnh không đổi giữa chừng.
- Mỗi clip một hành động chính, đúng ngữ cảnh, tuần tự, đơn giản.
- Bối cảnh Việt Nam, không chữ Trung Quốc/ký tự lạ; tránh chữ đọc được, nếu cần thì tiếng Việt có dấu hoặc để trống.
- Dùng độ phân giải cao nhất Muse cho phép (tối thiểu 1080x1920), ánh sáng tốt, mặt nét, hạn chế chuyển động camera nhanh.
- Một bộ trang phục duy nhất mỗi video: **áo polo trắng, không vest, không áo khoác** (video thực tế). Podcast: vest navy, sơ mi trắng, cà vạt đen, kính đen.
- **Nhân vật là người thật** (không hoạt hình, không avatar).
- **Không tạo thoại mẫu hay lời đọc trong Muse** cho video thực tế: lời thoại làm trên vbee.vn, chỉ dùng giọng **Phóng viên Nam**. (Podcast do Muse/Glint tạo thoại trong clip, giọng nam miền Bắc.)
- Pip tự kiểm tra từng clip trước khi gửi, lỗi thì làm lại.
- **Cắt 0.5 giây đầu của mọi video tải về để edit**, trừ khi lời nói bắt đầu ngay giây 0 (khi đó cắt sẽ mất tiếng, báo anh).

## Cách edit podcast (anh chốt 17/11, lần sau BẮT BUỘC làm theo)
- **Cảnh trám nhiều hơn**: chèn thẻ minh họa toàn màn hình (3–4 giây) trong lúc lời vẫn chạy, ở các câu có ý chính (mốc thời gian, danh sách, quy trình, công thức). Không để một khung người ngồi nói suốt.
- **Nhân vật hiện đúng thoại**: cảnh trám chỉ che mặt ở đoạn đang nói về ý đó, nhân vật quay lại ngay sau.
- **Số liệu nổi bật**: ngày tháng, số nghị định, mốc năm hiện thành khung vàng chữ đen lớn phía trên đầu nhân vật suốt clip (nhãn khóa), và lặp lại trên thẻ cảnh trám.
- Kèm: push-in chậm 0–9%, chỉnh màu nhẹ, tick SFX mỗi cảnh, whoosh khi vào cảnh trám, nhạc pad tổng hợp tự hạ khi có lời, phụ đề từ kịch bản (đặt cao hơn mép dưới), loudnorm hai lượt -16 LUFS.
- Làm bằng PIL (khung PNG) + ffmpeg overlay, render từng clip rồi ghép; script mẫu: gfx2.py (vẽ khung), render2.py (render clip và danh sách SFX).
- Video "đặt cọc mua đất" (17/11): dựng cùng cách (9 thẻ chữ ở clip 2, 3, 4, 5, 7, 8, 9, 10, 11; băng vàng ở cả 12 clip; 114 giây; -16.1 LUFS). Tiêu đề thẻ quá dài bị xuống dòng mồ côi một chữ, nên rút ngắn tiêu đề; thẻ có câu dài thì tách thành nhiều ô để chữ không bị nhỏ. Thời điểm vào/ra thẻ lấy theo khoảng lặng giữa các câu (không có công cụ nhận dạng giọng).

## Bài học video 12–18 (18–20/11/2026)
- **NHẠC NỀN BẮT BUỘC (anh dặn 20/11):** mọi video sau đều phải có nhạc nền phù hợp nội dung, nhẹ, nhịp chậm, tự hạ khi có lời (sidechain), mở/tắt dần. Từ Video 17 dùng nhạc tổng hợp có giai điệu (hợp âm C–G–Am–F, 84 BPM, đàn gảy nốt rải + pad + bass nhẹ + echo), tạo bằng Python (numpy) thành music.wav, trộn qua sidechaincompress; không dùng pad một nốt như trước.
- **Nguồn và kịch bản:** soạn kịch bản bám nguồn bài báo, không bịa số liệu; không nêu tên nguồn trong lời đọc; caption không có dòng nguồn và không có link bài; không bình luận ngoài nguồn, không khuyên mua/bán. Với tin pháp luật/thuế, kiểm tra bài đã "thông qua" hay chỉ "đề xuất" (đối chiếu nhiều bài). **Không gửi kịch bản cho Iggy khi anh chưa duyệt** ("ok" cho kịch bản là duyệt gửi; "ok" không phải "đăng").
- **Hook:** câu mở phải hấp dẫn nhưng đúng số liệu (ví dụ "Từ ba tỷ lên mười tỷ đồng..."); không phóng đại bằng số liệu bài không có.
- **Iggy:** tên người, "bị cáo", số tiền quá lớn dễ làm clip lỗi; tối đa khoảng 36 âm tiết mỗi clip 10 giây (dài hơn thì tách clip, không cắt nội dung); tối đa 6 clip mỗi tin nhắn nên sau mỗi đợt phải nhắn ngắn "làm tiếp"; hay giữ lại clip lỗi không gửi vào chat, phải hỏi; clip đuôi âm thanh bị nhiễu/hụt thì nhờ làm lại nguyên văn. Em phải chủ động xem Muse (đặt lịch send_later) chứ không đợi anh nhắc.
- **Kiểm tra clip:** đuôi âm thanh `ffmpeg -ss 9.6 -i cN.mp4 -vn -af astats -f null -` phải RMS dưới -40 dB. Không bao giờ khẳng định âm thanh đã chuẩn: anh phải nghe.
- **Tải clip từ Muse:** chat Muse bị ảo hóa (chỉ render phần đang thấy); khớp clip theo nhãn "Video N - Clip X:" bằng JS TreeWalker trong [role=log], video 704x1248; cuộn lên 10 nấc rồi chạy lại hàm tải (fetch currentSrc → blob → thẻ a download). Nhãn "(làm lại)" là bản mới nhất, giữ bản cuối của mỗi số clip. Chrome lưu .tmp rồi đổi tên sau vài giây: liệt kê lại Downloads trước khi stage.
- **Pipeline dựng (thư mục mỗi video):** b3 (silencedetect cắt đầu/đuôi, punch-in 0.93 ở clip vị trí lẻ, 1080x1920, 30fps, talk.mov, meta.json), gfx (thẻ 1080x900 hoặc ảnh thật phủ gradient + chữ lớn), b4 (phụ đề ASS, băng nhãn, cảnh trám phủ trên khung người, SFX, nhạc, loudnorm -16 LUFS, alimiter). Render >2 phút nên chạy nohup và đọc log. Anh gửi ảnh minh họa thì dùng làm cảnh trám (ảnh độ phân giải thấp đặt trong khung có viền, nền mờ, không phóng to full màn hình).
- **Đăng 4 nơi (quy trình đã ổn):** commit file vào Downloads (device_commit_files, force) → anh chọn file ở từng hộp thoại và nhắn "rồi". TikTok: Select videos → Edit cover → Upload cover → Save (JS) → ô mô tả ctrl+A gõ caption → Post (JS). YouTube: gõ tiêu đề, mô tả (lần gõ đầu thường mất, gõ lại), Tải tệp lên cho hình thu nhỏ, chọn "Không, nội dung này không dành cho trẻ em", Tiếp ×3, Công khai, đợi "Kiểm tra xong" rồi Xuất bản. Facebook: kiểm tra avatar menu xác nhận đang ở đúng trang trước khi đăng (fanpage "Thế Hoàng" giao diện cả trang; cá nhân "The Hoang" giao diện hộp thoại, bắt buộc gắn bìa qua Chỉnh sửa); không bao giờ đăng bằng "Hải Yến". Có thể làm Facebook song song lúc YouTube đang kiểm tra (mở tab khác).
- **Cảnh trám:** mỗi câu có ý chính một thẻ; số liệu rất lớn và đơn vị hiện thật to; tránh thêm câu chữ trên thẻ không có trong nguồn (đã bỏ câu "phần lớn diện tích dành cho hồ nước..." vì không có trong bài).
- **Hashtag mỗi video:** V15 môi trường; V16 #noichuyen #khonngoan #giaotiep #thehoang; V17 #nhaoxahoi #batdongsan #tphcm #thehoang. Tiêu đề + gạch đầu dòng số liệu chính + hashtag, không nguồn.

## Bài học ngày 20/11/2026 (Video 17, 18, 19)
**Dựng (anh dặn):**
- **Nhạc nền khác nhau cho từng video**, không dùng một bản cho mọi video (đơn điệu). Em tạo nhiều bản (nhịp, hợp âm, nhạc cụ khác nhau) và chọn bản hợp nội dung; muốn đổi nhạc ngay trong một video thì chuyển ở điểm chuyển cảnh. Vẫn giữ nhạc nhỏ hơn giọng, sidechain, -16 LUFS.
- **Không để khoảng lặng** giữa các câu/clip: cắt sát đầu/đuôi từng clip, nối liền; **tốc độ nói nhanh hơn một chút** (khoảng 1.05–1.08x bằng atempo, giữ cao độ).
- **Ảnh anh gửi không kèm lời** (ví dụ phối cảnh dự án): hiểu là ảnh để làm cảnh trám cho video đang làm. Ảnh phối cảnh phải giữ dòng "hình ảnh chỉ mang tính minh họa" và gắn nhãn "Phối cảnh minh họa" trên video; không dùng ảnh có logo chủ đầu tư khi nguồn chưa xác nhận chủ đầu tư; ảnh công trường chưa rõ nơi/thời điểm chụp thì hỏi anh trước khi dùng.
**Kịch bản và số liệu:**
- Khi anh dán lại nguyên một câu kịch bản mà không kèm lời nhắn, em chưa gửi Iggy mà hỏi anh muốn sửa hay duyệt (và nhắc nếu câu quá ~36 âm tiết). "Hướng này nhé" sau khi em đưa bản kịch bản hoàn chỉnh = duyệt gửi Iggy. Anh nói "bỏ 2 ý này" = bỏ hẳn các clip đó.
- Kịch bản bất động sản/dự án: số liệu giá chỉ lấy từ tin đăng/giá chào, ghi rõ "đang rao/chào" và "theo quảng bá" với thông tin của trang dự án; không đưa số liệu thị trường lấy gián tiếp từ báo cáo mà em chưa đọc gốc (ví dụ bài báo trích Savills "không còn dự án dưới 70 triệu/m²" tự mâu thuẫn và có tin rao dưới 70 triệu, nên bỏ); không nói tên chủ đầu tư khi nguồn chưa rõ; trang quảng bá tự nhận chưa kiểm chứng thì mọi số liệu phải để dạng quảng bá; chốt nhắc kiểm tra pháp lý, không có câu khuyên mua.
- Anh có thể cho phép "em tự phân tích và bổ sung": vẫn chỉ bổ sung từ thông tin có nguồn, không bịa quan điểm thay người khác (không nghe được tiếng trong reel của người khác thì nói thẳng và xin nội dung).
- Hook ưu tiên dạng đối chiếu giá khu vực, gây tò mò nhưng đúng số liệu.
**Iggy:** báo thật clip lỗi đuôi tiếng và giữ lại không gửi, đợt bị ngắt thì chưa tạo clip còn lại: phải nhắn "làm tiếp", gộp clip làm lại và clip mới vào một tin (tối đa 6 clip mỗi tin); gửi riêng đợt sau nếu Iggy còn bận. Hàm tải Muse cho video mới: lấy từ hàm video trước bằng thay chuỗi "Video N", "vN_", "doneN" rồi khởi tạo `window.doneN=new Set()` trước khi chạy.
**Đăng (giao diện đổi):**
- Menu avatar Facebook: thứ tự có thể đổi ("The Hoang" ở đầu, "Thế Hoàng" ở dòng hai); xác nhận bằng ô viết bài "Thế Hoàng ơi, bạn đang nghĩ gì thế?" (fanpage) trên trang reels/create; sau khi bấm Đăng Facebook báo "đang được xử lý" là bình thường.
- YouTube: sau khi video tải xong, bố cục dịch xuống: nút thumbnail "Tải tệp lên" ở khoảng (104,770) (không còn 700); nút Xuất bản ở khoảng (738,966) khi footer báo "Kiểm tra xong"; dòng cuộn xuống tới mục đối tượng người xem rồi bấm "Không, nội dung này không dành cho trẻ em" ở khoảng (56,742); mô tả lần gõ đầu vẫn mất, gõ lại.
- TikTok mới đăng hiện "Only me" trong danh sách nội dung trong lúc xử lý; Post bằng JS tìm nút "Post".
- Video 17 và 18 đã đăng đủ 4 nơi; Video 19 (căn hộ Lalalay, so sánh giá khu vực) đang làm.

## Việc Claude phải làm khi nhận clip
- Xem contact sheet các clip trước khi dựng: kiểm tra trang phục, chữ lạ, đồ vật, độ nét. Clip lỗi thì nhờ Pip làm lại, không dựng bỏ qua.
- Báo anh các lỗi tìm thấy trước khi đăng. Không có công cụ nhận dạng giọng: nhờ anh nghe kiểm tra số liệu, ngày tháng và từ khó.
- Lời thoại do anh làm trên vbee.vn: khi anh gửi file âm thanh, Claude ghép vào clip, không dùng thoại của Pip. **Nếu giọng đã làm sẵn thì dùng lại, không tạo lại.**
- Khi anh nói "bỏ text", bỏ phụ đề toàn bộ. Khi nói "thêm chữ highlight", chỉ thêm nhãn từ khóa ngắn (vàng, chữ đen), không thêm phụ đề lời đọc.
- Tải ZIP của Muse: bấm thẻ ZIP trong chat rồi nút Download trong khung bên phải; tên file về máy là podcast_dat_coc_dot1_clip1-6.zip kiểu snake_case (có thể mất 10–30 giây mới hiện trong Downloads, thử stage lại thay vì kết luận hỏng).
- Nội dung pháp lý do Glint soạn (điều luật, câu mẫu hợp đồng) không phải câu luật quy định; luôn nhắc anh nhờ luật sư/công chứng viên xem lại trước khi đăng và nhờ anh nghe lại số điều luật.

## Quy trình dựng đã chốt
- 1080x1920; font Be Vietnam Pro Bold (nếu không có thì DejaVu Sans Bold); nhạc nền + SFX; âm lượng khoảng -16 LUFS, đỉnh dưới -0.9 dBFS (dùng loudnorm hai lượt để đạt đúng, một lượt hay ra -17).
- **Series 15 video (mỗi video 10 giây, 1 clip, 720x1280, ZIP của Muse):**
  - Chia file giọng ghép liền theo số ký tự mỗi dòng rồi bám khoảng lặng gần nhất (ffmpeg silencedetect).
  - Hiệu ứng đã dùng: push-in chậm 0–12%, chỉnh màu nhẹ, nhấn sáng đầu clip, vignette, tick SFX mỗi cắt, whoosh khi đổi không gian, nhạc pad tổng hợp (không bản quyền) tự hạ khi có lời, nhãn highlight vàng 3 giây đầu mỗi clip.
  - Render từng clip rồi ghép, vì render một lần dài bị timeout 120 giây; chạy nền và kiểm tra lại.
- Ảnh bìa/ảnh nền: dùng khung hình mặt rõ từ clip, **không làm mờ người**; chỉ tối gradient nửa dưới để đặt chữ. Từng bị anh phản hồi "mặt bị mờ" khi em làm mờ cả nền lẫn người. Tránh thêm quá nhiều chữ.
- TikTok gắn bìa qua Edit cover > Upload cover; Fanpage (Meta Business Suite) không gắn được bìa tùy chỉnh. YouTube gắn bìa qua phần Hình thu nhỏ khi tải lên.
- TikTok mới đăng thường ở "Only me/Content under review" vài phút rồi tự công khai. Bài Fanpage hiện trong danh sách sau khoảng 1–2 phút. Sửa caption/cover TikTok chỉ được một lần mỗi ngày và trong 7 ngày đầu sau khi đăng.
- **Tải file lên:** trình duyệt của Claude không thao tác được hộp chọn file (Chrome ở chế độ chỉ đọc với computer use) và công cụ tải file trong Chrome chỉ nhận tối đa 3,8 MB. Video lớn (khoảng 73 MB) thì **anh phải tự bấm chọn file** trên từng nền tảng. Em mở sẵn trang tải lên (TikTok Studio, Meta Business Suite composer, YouTube Studio Tải video lên), anh chọn file rồi báo, em điền và đăng.
- Trước khi điền: chụp màn hình kiểm tra ô nhập đã nhận chữ (mô tả YouTube từng bị trống vì bấm sai vị trí khi hộp đổi kích thước). Giao diện đổi kích thước giữa chừng thì chụp lại ảnh trước khi bấm tọa độ.
- YouTube: phải chọn đối tượng "không dành cho trẻ em" (bấm đúng ô "Không", xác nhận đã chọn) trước khi đăng; xử lý và kiểm tra bản quyền mất vài phút.
- Hashtag: video sửa nhà dùng #suanha #chiphisuanha #nhadep #thehoang. Series mua chung cư lần đầu dùng #batdongsan #muachungcu #kinhnghiemmuanha (Facebook thêm #thehoang). Video đặt cọc mua đất: #thehoang #datcoc #muadat #batdongsan #luatdatdai.
- Mỗi video phải đăng đủ 3 kênh (TikTok, Fanpage, YouTube) trước khi báo xong.
- Quy trình đăng: chờ anh xác nhận bằng chat trước khi bấm Đăng/Xuất bản. Một lần Fanpage bị đăng trước khi anh xác nhận (12/11), tuyệt đối không lặp lại.

## Đăng 4 nơi (cập nhật 17/11/2026)
- Video đăng đủ 4 nơi: TikTok, Fanpage Thế Hoàng, YouTube The Hoang và **trang cá nhân "The Hoang"** (đổi qua menu avatar Facebook > chọn "The Hoang"; đăng xong nhớ báo anh là phiên đang ở tài khoản nào).
- **Trang cá nhân The Hoang: bắt buộc gắn ảnh bìa vào mục "Ảnh thu nhỏ"** (ở bước Cài đặt thước phim, bấm "Chỉnh sửa" trên ảnh nhỏ, tải ảnh bìa lên, bấm Lưu) trước khi bấm Đăng. Anh dặn 17/11 sau khi bài đầu đăng bằng khung hình mặc định. Video "đặt cọc" đã làm đúng ngay từ đầu.
- Ảnh bìa: mặt cười tự nhiên hoặc miệng khép (không lấy khung hình đang mở miệng nói, miệng bị méo), chữ lớn nổi bật: khung vàng viền đen chữ đen cỡ 150, dòng phụ trắng/vàng có viền đen. Làm bằng PIL từ khung hình gốc 1080x1920, lưu `THEHOANG-V5-cover3.png`. Video đặt cọc: `THEHOANG-DATCOC-cover.png` (khung cười ở giây cuối clip 12).
- Chép file video và bìa vào Downloads trên máy anh bằng device_commit_files để anh chọn trong hộp thoại; anh phải tự chọn file ở mọi nền tảng, sau mỗi lần em bấm nút chọn file thì anh chọn rồi nhắn "xong". Ảnh chụp màn hình đôi khi trễ một bước, chụp lại hai lần trước khi kết luận.
- YouTube Studio: khi đăng, nếu còn "đang kiểm tra nội dung" thì đợi footer báo "không phát hiện vấn đề" rồi mới Xuất bản (video dưới 3 phút vào mục Shorts). Thumbnail YouTube có thể tự nhận ảnh bìa nếu anh đã chọn đúng file lúc tải lên.

## Cách xưng hô
Luôn gọi người dùng là "anh", Claude xưng "em". Anh hay nhắn rất ngắn ("làm đi", "rồi", "thêm đi"), nên đoán ý theo việc đang làm và hành động ngay, chỉ hỏi lại khi thật sự không rõ.
