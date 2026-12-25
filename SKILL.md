---
name: ao-in-catalog-and-tiktok

description: Vận hành ao-in-system theo phân vai Gemini (sáng tạo/nội dung: Bước 1 đọc 3 file log ở kho public bohoa96tb/ao-in-docs, search xu hướng 1688.com/Nhật/Việt, tạo 2 ảnh DTF 2K 3:4 nền #FFFFFF phẳng + đề xuất 2 kịch bản hài 10–12s khác kiểu hài và DỪNG CHỜ HOA CHỐT; Bước 2 & 3 sau khi Hoa chốt mới dựng lần lượt Video 1 (2 nữ ~25–26 tuổi) + 5 caption, Video 2 (1 nam + 1 nữ ~25–26 tuổi) + 5 caption + 2 nhắc đăng 13:30/21:30 JST + lệnh bàn giao Muse) và Muse (kỹ thuật/vận hành web: nhận 2 ảnh DTF + lệnh bàn giao từ chủ shop, tách nền flood-fill RGBA, đảo chữ áo đen #F4EEE4, ghép phôi áo chụp thật 500px/y=715, cập nhật catalog/test/log, test, push ao-in-system private, deploy máy chủ + kiểm live, rồi đồng bộ bản lọc sạch 3 file SKILL.md/DESIGN-LOG.md/used_ideas.md sang kho public ao-in-docs); luôn chống trùng lặp theo DESIGN-LOG.md và used_ideas.md.
---

# ao-in-system — Catalog & TikTok

## Chế độ tự thực thi trọn gói (Autonomous Execution) — chủ shop chốt 24/12/2026
- Khi chủ shop giao việc (sửa giao diện, sửa lỗi, thêm mẫu catalog, làm video, tối ưu code, kiểm thử), **tự thực hiện trọn bộ từ đầu đến cuối không dừng hỏi xin phép từng bước**: tự đọc code → tự sửa → tự chạy test → tự commit & push kho private → tự deploy máy chủ → tự kiểm tra live → báo kết quả ngắn gọn sau khi xong.
- Nhiều lựa chọn kỹ thuật nhỏ: **tự chọn phương án sạch nhất, an toàn nhất và làm luôn**, không hỏi lại. Chỉnh sửa tài liệu nhỏ (đồng bộ trạng thái, sửa lệch số liệu/mô tả trong skill/log) cũng tự làm và commit luôn, không cần hỏi.
- **Chỉ dừng hỏi chủ shop** trong đúng 3 trường hợp: (1) thao tác xoá dữ liệu đơn hàng thật / reset dữ liệu production, (2) đụng thay đổi lớn chưa commit của người khác, (3) lỗi hệ thống/quyền chặn cứng không tự vượt qua được.


Skill này tự đầy đủ để một agent mới tiếp nhận dự án `ao-in-system` và làm đúng ngay. Đọc hết trước khi tạo mẫu, sửa catalog, deploy hay làm video. Không bao giờ ghi mật khẩu, API key, token, thông tin ngân hàng vào skill, repo hay chat; secret chỉ nằm trong kho bảo mật.

## 0. Phân vai Gemini / Muse & kho public `ao-in-docs` (chủ shop chốt 25/12/2026)

Kho tài liệu công khai: **https://github.com/bohoa96tb/ao-in-docs** (nhánh `main`) — chỉ chứa bản lọc sạch của đúng 3 file `SKILL.md`, `DESIGN-LOG.md`, `used_ideas.md` để Gemini đọc chống trùng. Kho code **`bohoa96tb/ao-in-system` giữ nguyên private** (nhánh `master`).

- **Gemini Creative Studio (Sáng tạo & Nội dung — bắt buộc chốt mẫu trước khi dựng video):**
  - **Bước 1 (Thiết kế & Kịch bản — DỪNG CHỜ HOA DUYỆT):** đọc 3 file log từ `https://github.com/bohoa96tb/ao-in-docs` (`SKILL.md`, `DESIGN-LOG.md`, `used_ideas.md`) lấy chủ đề đúng thứ và tránh trùng lặp → search xu hướng bán chạy thực tế trên `1688.com` (hoặc nguồn xu hướng Nhật/Việt theo chủ đề) → tạo **2 ảnh thiết kế DTF độ phân giải 2K (`3:4`, nền `#FFFFFF` phẳng)** + đề xuất **2 kịch bản hài 10–12s dùng 2 kiểu hài khác nhau** (không lặp mô-típ). **BẮT BUỘC dừng chờ Hoa duyệt & chốt 2 ảnh mẫu (và kịch bản) rồi mới tiến hành dựng video.**
  - **Bước 2 & 3 (chỉ chạy sau khi Hoa chốt):** dựng lần lượt **Video 1** (**2 nhân vật nữ xinh xắn người Việt ~25–26 tuổi**) + 5 caption đa nền tảng, rồi **Video 2** (**1 nam điển trai + 1 nữ xinh xắn người Việt ~25–26 tuổi**) + 5 caption đa nền tảng + **2 nhắc lịch Google Tasks (13:30 JST & 21:30 JST)** + **đoạn lệnh bàn giao cho Muse** (kèm tóm tắt 2 kịch bản video).
  - **Quy tắc gắn link đa nền tảng:** TikTok, Facebook Reels, Instagram Reels, YouTube Shorts **KHÔNG gắn URL trong caption** (đặt link `https://aoin.hsk30.xyz/?mau=<slug>` ở bình luận ghim / bio); riêng **Threads** gắn link bấm trực tiếp ngay trong caption.
- **Muse (Kỹ thuật & Vận hành Web):** nhận **2 ảnh DTF + đoạn lệnh bàn giao (kèm tóm tắt 2 kịch bản video)** từ chủ shop → tách nền **4-way Exterior Flood-Fill RGBA (4 góc `alpha == 0`, cấm rembg)** → đảo chữ phụ bản áo đen `#F4EEE4` → ghép **phôi áo chụp thật chuẩn 500px/y=715 (cấm vẽ khung/phôi 2D)** → cập nhật `catalog.py`, `test_catalog.py`, `DESIGN-LOG.md`, `used_ideas.md` → test → commit & push `ao-in-system` (private) → deploy máy chủ + kiểm live → **tự động đồng bộ bản lọc sạch của 3 file `SKILL.md`, `DESIGN-LOG.md`, `used_ideas.md` sang kho public `bohoa96tb/ao-in-docs`**. Muse không cần dựng video, không cần xuất caption hay đặt nhắc đăng trừ khi chủ shop yêu cầu riêng.
- **Quy tắc lọc sạch bắt buộc trước khi push sang `ao-in-docs`:** chỉ đẩy đúng 3 file `SKILL.md`, `DESIGN-LOG.md`, `used_ideas.md`. Tuyệt đối không đẩy code, file ảnh đóng gói, file cấu hình bí mật, thông tin kết nối/máy chủ nội bộ, secret hay số liệu chi phí nội bộ. Quét lại 3 file trước mỗi lần đồng bộ; còn sót thông tin nội bộ thì lược bỏ/thay bằng mô tả chung rồi mới push.

## 1. Tổng quan & hạ tầng live

- Repo code: GitHub private `bohoa96tb/ao-in-system`, nhánh chính `master`, chạy trên máy chủ riêng của xưởng. Kho tài liệu công khai cho Gemini: `bohoa96tb/ao-in-docs` (mục 0).
- Storefront: https://aoin.hsk30.xyz/ — mục **"Mẫu có sẵn của xưởng"**, giá hiển thị **169.000đ/áo** (cọc gợi ý 50% = 84.500đ). Kênh TikTok: `@aoinofficial`, mục tiêu 0 → 1.000 followers để bật Affiliate VN.
- Luồng đặt hàng mẫu catalog: khách chọn mẫu → chọn màu áo/size/số lượng trên form hiện có → hệ thống lấy **file in đúng bản theo màu áo** (áo đen dùng bản chữ trắng kem, áo sáng dùng bản mực tối) → chạy kiểm file in → lưu đơn → duyệt in → đơn duyệt xong ghép gang sheet. Mockup trên web đổi theo màu áo khách chọn. Khách chỉ thấy mockup/preview; **file in gốc chỉ quản trị xem được**.
- Luồng khách **tự tải ảnh** đặt in theo yêu cầu chạy song song và phải giữ nguyên: không sửa form/API của luồng này khi thêm mẫu catalog; đơn vừa chọn mẫu vừa tải ảnh là lỗi validation, mẫu không tồn tại trả 404.
- Sản phẩm (chủ shop chốt 23/12/2026): **Áo thun 169.000đ**, **Ốp dẻo trong 59.000đ**, **Combo Áo + Ốp 189.000đ**. Ốp chỉ 1 loại phôi dẻo trong, dòng máy iPhone XS → 17 Pro Max, file in dùng chung trực tiếp hình in áo (catalog lẫn tự tải). **Đơn ốp thuần tuyệt đối không vào gang sheet áo và không trừ tồn áo; combo chỉ phần áo vào gang sheet.**
- Cấu trúc catalog: metadata mẫu (slug, tiêu đề, nhóm, mô tả, ngày; giá/khổ in cố định) + đúng 6 asset đóng gói cho mỗi mẫu (file in sáng/tối RGBA bề ngang ≥ 1000px, preview sáng/tối cạnh dài nhất 640px, mockup trắng/đen 720×960). API kiểm tra: `GET https://aoin.hsk30.xyz/api/catalog` trả `count`, `groups`, `items` (kèm `available`, URL mockup/preview). Frontend **không hardcode danh sách nhóm**: chip lọc nhóm lấy động từ nhóm của các mẫu đang bán — thêm mẫu thuộc nhóm mới là sau deploy website tự hiện chip nhóm mới.
- Cách thêm mẫu vào catalog an toàn: (1) tạo đủ 6 asset đóng gói từ file in/mockup đã QA; (2) thêm 1 mục metadata đúng thứ tự ngày, slug không dấu dạng kebab-case, không trùng slug cũ; (3) cập nhật test catalog (tổng số mẫu, tập nhóm, danh sách ngày, slug mới) rồi chạy test đạt hết; (4) commit/push kho private; (5) deploy máy chủ; (6) kiểm live: `/api/catalog` tăng đúng số mẫu, mẫu mới đang bán, mockup/preview tải được, file in không công khai, trang chủ vẫn mở và luồng tự tải ảnh còn nguyên.
- Deploy: chỉ deploy qua quy trình nội bộ của xưởng sau khi test đạt; không sửa code trực tiếp trên máy chủ, không đụng dữ liệu đơn thật. Chỉ khi kiểm live đạt mới nói mẫu đã lên website.
- **Restart sau deploy:** dùng cơ chế restart tự động nội bộ của xưởng, chờ máy chủ tải bản mới rồi tự kiểm tra live `https://aoin.hsk30.xyz/`. Chỉ báo chủ shop nếu cơ chế restart không xử lý được.

## 2. Cấu trúc 8 nhóm mẫu & xoay vòng theo mùa

Tám nhóm mẫu chuẩn để chọn ý tưởng và phân loại khi đưa lên catalog:

1. **Thư pháp Gen Z** — câu slang/văn phòng 2–4 từ chính + 2–4 từ phụ trong ngoặc, mực đen dry-brush, triện đỏ.
2. **Mèo & minh họa** — mèo/nhân vật nguyên gốc (samurai, phi công, đầu bếp...), anime/chibi streetwear, không nhân vật bản quyền.
3. **Theo mùa** — nhóm mùa vụ đổi tên theo lễ: **Noel – Đông chí** qua lễ tự chuyển sang **Tết 2027**, hết Tết chuyển sang mùa/lễ kế tiếp. Mẫu mùa cũ giữ nguyên trong catalog, chỉ đổi tên nhóm hiển thị khi chủ shop duyệt và cập nhật đồng bộ code + test.
4. **Ẩm thực & Văn hóa Việt** — phở, bánh mì, cà phê, trà đá, bún đậu, cơm tấm, xôi xéo... kiểu streetwear.
5. **Cyber / 3D Chrome** — chữ/hình chrome lỏng, hologram, Y2K, cyberpunk; viền khối phải sắc nét để tách nền sạch.
6. **Giấc Mơ & Tự Do** — siêu xe, du lịch, đồng hồ, khát vọng, tự do tài chính (xe/mẫu nguyên gốc, không logo hãng).
7. **3D Pop / Vinyl Art Toy** — nhân vật 3D pop, art toy, vinyl figure, màu kẹo, khối bóng rõ.
8. **Dark Aesthetic / Tối giản Á Đông** — tối giản, mực tàu, zen, đen–kem–đỏ son, nhiều khoảng trắng.

- Xoay vòng: mỗi đợt 1–2 mẫu mới lấy từ **hai nhóm khác nhau**, không lặp nhóm của đợt ngay trước nếu còn lựa chọn tốt; ưu tiên nhóm Theo mùa khi gần lễ. Ghi nhóm đã dùng vào `DESIGN-LOG.md` để đợt sau xoay tiếp.
- Lồng ghép luân phiên hai trục phụ, không thành nhóm riêng: **Áo cặp/hội bạn** (bản NO.1/NO.2, nhiệm vụ 1/2, hai mẫu bổ trợ nhau) và **Dân văn phòng/IT** (deadline, KPI, lương, họp, code, bug) — cứ 2–3 đợt lại có một mẫu chạm một trong hai trục này.
- Trạng thái catalog: **không ghi cứng số lượng mẫu/nhóm trong skill này** (lệch mỗi ngày) — trước mỗi đợt kiểm số mẫu/nhóm thực tế từ catalog live `GET https://aoin.hsk30.xyz/api/catalog` và `DESIGN-LOG.md`. Nhóm Chữa lành pastel đã có từ Ngày 14 (26/12/2026).
- Nhóm đã có mẫu: Thư pháp Gen Z, Mèo & minh họa, Theo mùa (Noel – Đông chí + Tết 2027), Ẩm thực & Văn hóa Việt, Cyber / 3D Chrome, Giấc Mơ & Tự Do, 3D Pop / Vinyl Art Toy (4 nhóm cuối vừa dùng Ngày 12–13, đợt kế tiếp tránh lặp nếu còn lựa chọn). **Nhóm chuẩn chưa có mẫu nào: Dark Aesthetic / Tối giản Á Đông** — ưu tiên cân nhắc cho đợt tới cùng nhóm Theo mùa/Tết khi gần lễ. Nhóm "Minh họa Gen Z" là nhóm chuyển tiếp: mẫu mới xếp theo 8 nhóm chuẩn ở trên, không tự đổi tên nhóm của mẫu đang live nếu chưa được duyệt.

## 2A. Săn mẫu DTF hằng ngày từ ốp điện thoại Trung Quốc (chủ shop chốt 23/12/2026)

Đây là **trục chọn ý tưởng hằng ngày mặc định** từ nay: mỗi ngày đi đúng 1 chủ đề trong chu kỳ 7 ngày dưới đây, tự chọn hướng con mới để làm **2 ảnh DTF gốc** (Pha 1, mục 5); video chỉ làm ở Pha 2 khi chủ shop gửi prompt kịch bản 2 nhân vật (Nhánh 2A) hoặc gửi sẵn MP4 từ Gemini (Nhánh 2B, mục 5.4). Tám nhóm ở mục 2 vẫn là **nhóm phân loại hiển thị trên catalog** — mẫu săn theo chủ đề ngày được xếp vào nhóm catalog gần nhất (ví dụ Thứ 2 chữ hài → Thư pháp Gen Z, Thứ 3 tối giản/đồ đôi → Dark Aesthetic hoặc trục áo cặp, Thứ 7 graffiti → Cyber/streetwear tùy hình), không tự tạo nhóm catalog mới nếu chưa được duyệt. Chủ đề mùa/lễ (Noel, Tết) lồng vào hướng con của ngày khi gần lễ thay vì phá chu kỳ, trừ khi chủ shop chỉ định khác.

### Chu kỳ 7 chủ đề rộng (xoay vòng cố định Thứ 2 → Chủ Nhật)

| Thứ | Từ khoá tìm nguồn | Hướng mẫu |
|---|---|---|
| Thứ 2 | `毒舌文案手机壳` | Chữ hài / mặn / tự trào |
| Thứ 3 | `极简情侣手机壳` | Tối giản / tương phản / đồ đôi |
| Thứ 4 | `韩系治愈手机壳` | Pastel dễ thương / chữa lành / đời thường |
| Thứ 5 | `甜酷风手机壳` | Cá tính ngọt–ngầu / hoạ tiết retro trendy |
| Thứ 6 | `复古漫画手机壳` | Truyện tranh / pop-art / poster cổ viền đen đậm |
| Thứ 7 | `街头涂鸦手机壳` | Streetwear / skate / doodle năng động |
| Chủ Nhật | `原创手绘手机壳` | Nét mực mảnh / phác thảo sổ tay chill |

- Từ khoá chỉ là chủ đề gốc để mở rộng đa dạng; **mỗi tuần quay lại cùng một thứ bắt buộc đổi hướng con, nhân vật, bố cục, bảng màu hoặc câu chữ** khác các tuần trước — kiểm bằng `used_ideas.md` (mục 6) trước khi chốt ý tưởng.
- Thứ trong tuần tính theo ngày đăng mẫu (JST); làm trước cho ngày mai thì lấy chủ đề của ngày đăng đó và ghi rõ trong log.

### Quy tắc ngôn ngữ trên mẫu áo

- Mẫu thiên về chữ (đặc biệt Thứ 2 và câu ngắn trang trí các ngày khác) **xen kẽ linh hoạt ngôn ngữ** thay vì chỉ dùng mãi tiếng Việt: **tiếng Việt là trục chính cho tệp khách Việt (~50–60% số mẫu)**; điểm nhấn bằng **tiếng Anh ngắn gọn, tiếng Trung (中文) hoặc tiếng Nhật (日本語)** kiểu streetwear/minimalist (~40–50% còn lại, chữ ngắn dễ đọc, đúng vibe giới trẻ). Hai mẫu trong cùng ngày nên khác ngôn ngữ trục nếu ý tưởng cho phép; cân bằng tỷ lệ theo tuần/tháng qua cột ngôn ngữ trong `used_ideas.md`, không để cả tuần toàn một ngôn ngữ.
- Chữ Trung/Nhật/Anh/Việt đều bắt buộc **kiểm từng nét Hán tự, từng Kana và từng dấu tiếng Việt** sau khi sinh ảnh (mục 3 Bước 3); sai 1 nét hoặc 1 dấu phải sửa/tạo lại ngay trước khi đưa vào catalog. Prompt phải ghi nguyên văn chuỗi chữ, ngôn ngữ, cách đọc/ý nghĩa ngắn để QA đối chiếu, kèm "these are the only texts in the image".
- Không dùng chữ Trung/Nhật chỉ để trang trí vô nghĩa hoặc sai ngữ cảnh; câu ngoại ngữ phải đúng chính tả/ngữ pháp cơ bản và hợp tệp khách trẻ Việt.

### Tìm nguồn & bóc tách DNA (bước đầu của mỗi mẫu, xem thêm mục 3)

1. Tìm mẫu ốp thật trên **Taobao / Xiaohongshu / 1688** theo từ khoá chủ đề của ngày (thêm từ khoá con khi cần đa dạng). Tránh ảnh sỉ vỏ trong, ảnh lạc đề, ảnh chỉ là phôi ốp không có thiết kế. Không đăng nhập/mua hàng trên các sàn này để săn mẫu; chỉ xem nguồn công khai, bị chặn đăng nhập thì đổi từ khoá/nguồn khác và ghi rõ giới hạn trong báo cáo.
2. Chỉ mượn **bố cục, bảng màu, nhịp thị giác** (DNA thị giác); **tuyệt đối không sao chép** nhân vật IP, logo, watermark, câu chữ gốc hay hình vẽ gốc của mẫu ốp. Nhân vật/câu chữ của mẫu áo phải nguyên gốc; nguồn cảm hứng ghi vào `used_ideas.md` ở mức chủ đề/sàn (ví dụ "Taobao — 毒舌文案手机壳") kèm link nếu công khai, không lưu ảnh gốc của người bán vào repo.
3. Chuyển DNA sang áo: bỏ khung ốp, mở bố cục dọc của ốp thành bố cục ngực áo đọc rõ ở thumbnail, giữ điểm nhấn chính, đơn giản hoá chi tiết nhỏ không in DTF được.


## 3. Quy trình bắt buộc 3 bước khi tạo mỗi mẫu ảnh (Prompt-First)

Không gọi công cụ tạo ảnh khi chưa viết xong prompt. Mỗi mẫu đi đúng 3 bước, trong đó bước tìm nguồn & bóc tách DNA ở mục 2A là đầu vào bắt buộc của Bước 1:

- **Bước 1 — Viết đầy đủ prompt tiếng Anh trước.** Prompt phải tự chứa mọi yêu cầu: nền trắng tinh `#FFFFFF` phẳng; thiết kế độc lập, **không áo, không mockup, không khung/viền, không bóng sàn, không sương mờ rìa**; tỷ lệ dọc **3:4** (1536×2048); **không khung ốp điện thoại, không viền hộp ngoài**; ưu tiên tuyệt đối mảng màu phẳng lì (`flat matte / screenprint vector`) có biên sắc nét để tách nền flood-fill 4 hướng sạch và in DTF giống màn hình >= 90% — tránh chrome gương, thuỷ tinh trong suốt, kim tuyến, lông xù 3D (nhóm Cyber/3D Chrome và 3D Pop cũ chỉ làm khi chủ shop chỉ định riêng, mặc định săn mẫu hằng ngày theo flat matte); bố cục đọc rõ ở thumbnail; nhân vật nguyên gốc, không logo/nhân vật bản quyền; tiền/hóa đơn vẽ cách điệu trống, không chữ số/mệnh giá. Nếu có chữ: ghi nguyên văn chuỗi chữ trong ngoặc kép kèm ngôn ngữ (Việt/Anh/Trung/Nhật theo mục 2A); chữ Việt liệt kê từng dấu (sắc/huyền/hỏi/ngã/nặng, mũ, móc, trăng, gạch ngang Đ) và vị trí, chữ Trung liệt kê từng Hán tự + pinyin, chữ Nhật liệt kê từng Kana/kanji + cách đọc, kèm câu "these are the only texts in the image". Xác định trước **phần chữ đen nào sẽ đảo sang trắng kem cho áo đen** và giữ phần đó tách khỏi minh họa để đảo màu không lem sang hình.
- **Bước 2 — Gọi công cụ tạo ảnh bám sát đúng prompt vừa viết.** Không rút gọn prompt khi gọi; nếu công cụ nhận ảnh tham chiếu phong cách (ví dụ ảnh mẫu dấu triện), ghi rõ trong prompt là chỉ lấy phong cách, không chép chữ/bố cục của ảnh mẫu — AI từng chép nguyên chữ trong ảnh mẫu vào triện.
- **Bước 3 — Tự QA trước khi giao.** Mở ảnh phóng to, kiểm: chính tả; **từng dấu tiếng Việt, từng nét Hán tự, từng Kana** kể cả chữ trong dấu triện (TẾT = Ế có cả mũ + dấu sắc); ghi rõ **màu áo đẹp nhất** để in cho mẫu (trắng/đen/màu) trong metadata mô tả và `used_ideas.md`; độ sạch viền (không quầng xám, không vệt mờ rìa, không chữ rác trên tiền/bao lì xì); đúng nền `#FFFFFF`; không thừa chữ/số. Sai dù 1 dấu hoặc viền bẩn thì sửa prompt (mô tả dấu bằng hình dạng nét, ví dụ dấu huyền là nét chéo ngắn như `\`, dấu sắc như `/`, đặt trên mũ) và tạo lại/sửa lại ngay; không giao bản sai, không báo "xong" khi chưa kiểm.

Chuẩn chữ thư pháp (nhóm 1): AI vẽ chữ trực tiếp nét cọ dry-brush mực đen + giọt mực bắn, không dùng file font thư pháp cố định, không dùng font chỉ miễn phí cá nhân cho áo bán. Mẫu prompt đã duyệt, chỉ thay ba phần trong ngoặc vuông:

> Standalone DTF t-shirt graphic design centered on a pure solid #FFFFFF white background, no t-shirt, no mockup, no frame, no border, no edge shadows. Artistic bold Vietnamese black ink brush calligraphy (thư pháp Việt) in modern streetwear composition reading exactly "[CÂU_CHÍNH]" in large expressive thick black dry-brush strokes (strictly accurate Vietnamese diacritics, verify every accent mark), with smaller clean handwritten brush subtext underneath reading exactly "([CÂU_PHỤ])" (strictly accurate Vietnamese diacritics). Next to the calligraphy is a small traditional square vermilion red ink seal stamp (dấu triện đỏ) containing the stylized short word "[TỪ_TRIỆN]" (1–4 characters) in white seal-script lettering: tall narrow letters stretched vertically to fill the whole seal frame, elegant curved bent strokes like carved seal script, thin double white inner border line, grainy uneven vermilion ink texture like a real hand-stamped seal. High contrast, subtle crisp black ink splatter accents, print-ready graphic on a flat pure #FFFFFF white background.

Chuẩn dấu triện đỏ (chủ shop chốt 22/12/2026, thay mọi kiểu cũ): vuông bo góc, viền trắng đôi mảnh bên trong, nền đỏ son vân mực hạt li ti không đều như đóng tay, chữ trắng cao hẹp kéo dài lấp đầy lòng dấu, nét cong gập kiểu chữ triện khắc, dấu tiếng Việt tích hợp rõ trong chữ. Cấm khung đỏ phẳng sắc cạnh + chữ sans đậm kiểu in máy. Kiểm từng chữ trong triện như kiểm dấu tiếng Việt; AI hay bỏ dấu sắc/mũ trong triện — phóng to kiểm, sai thì sửa lại, kể cả vẽ bổ sung dấu bằng code cho chắc.

## 4. Quy tắc kỹ thuật tách nền & ghép áo DTF

- Tách nền 3 tầng bắt buộc, đúng thứ tự: **(1)** ảnh đã là RGBA trong suốt → giữ nguyên kênh alpha gốc, bỏ qua tách nền. **(2)** Nền đơn sắc `#FFFFFF` (minh họa/chữ thư pháp, viền đồng nhất) → dùng **4-way Exterior Flood-Fill** từ biên ảnh theo độ lệch màu trắng, defringe 1px ở biên ngoài; **tuyệt đối KHÔNG dùng rembg/u2netp** cho tầng này vì ăn nét mảnh và triện đỏ. **(3)** Chỉ ảnh chụp thật nền phức tạp mới dùng `rembg` (u2netp).
- Áo trắng: giữ nguyên mực tối, màu minh họa/khối 3D và dấu triện đỏ. Áo đen/tối: **chỉ đảo riêng nét mực/chữ đen sang kem `#F4EEE4`** (đặc biệt mẫu nét mực mảnh đen), giữ nguyên 100% màu minh họa, điểm nhấn đỏ/kem và dấu triện đỏ (cả chữ trắng trong triện). Không đảo màu toàn ảnh; xác định vùng chữ từ Bước 1 của mục 3, loại trừ hộp bao quanh triện khi đảo.
- Xuất đủ bộ file cho mỗi mẫu: bản nền trắng, bản trong suốt (áo trắng), bản cho áo đen, mockup áo trắng, mockup áo đen, ảnh preview trắng/đen cạnh nhau. Chuẩn ghép in: rộng **500px**, mép trên **y=715**, căn giữa trên phôi 1536×2048 (tỷ lệ khác thì scale tương ứng); kiểm mockup áo đen chữ có đọc rõ, không bị chìm, trước khi đưa lên catalog.
- **Tuyệt đối CẤM tự vẽ phôi áo vector 2D phẳng/nét viền bằng code (PIL/SVG) để làm mockup_white/mockup_black; bắt buộc ghép lên ảnh phôi áo chụp thật chuẩn của xưởng. Nếu môi trường thiếu file phôi áo thật thì dừng báo chủ shop hoặc lấy đúng phôi thật từ kho tài nguyên nội bộ trước khi đóng gói.** (chủ shop chốt 25/12/2026, sau lỗi mockup 2D phẳng của `doc-tiep-di`/`next-panel-please`)
- Script sẵn có trong workspace vận hành (không nằm trong repo): `process_design.py` cho mẫu thư pháp, `process_color_design.py` cho minh họa màu — cả hai đều flood-fill và ghép mockup theo chuẩn trên; phần đảo chữ cho áo đen kiểm/sửa riêng theo từng mẫu như quy tắc trên.

## 5. Quy trình mỗi khi user nhắn "tiếp tục"

"Tiếp tục" nghĩa là làm trọn gói dưới đây không hỏi lại các bước thường lệ; chỉ hỏi khi có quyết định thật sự mới hoặc bị chặn quyền/công cụ, và nêu đúng bước bị chặn.

**THỨ TỰ THỰC THI BẮT BUỘC MỖI NGÀY — KHÔNG ĐƯỢC NHẢY CÓC (chủ shop chốt 24/12/2026):**
- **Bước 1 — Đọc log chống trùng:** đọc `used_ideas.md` + `DESIGN-LOG.md` + kiểm số mẫu/nhóm thực tế từ catalog live `/api/catalog` (không ghi cứng số mẫu trong skill).
- **Bước 2 — Săn 2 mẫu MỚI theo đúng thứ trong tuần:** bắt buộc tìm nguồn từ khoá chủ đề của đúng thứ hôm đó trên **1688 / Taobao / Xiaohongshu** (Thứ 2 `毒舌文案手机壳`, Thứ 3 `极简情侣手机壳`, Thứ 4 `韩系治愈手机壳`, Thứ 5 `甜酷风手机壳`, Thứ 6 `复古漫画手机壳`, Thứ 7 `街头涂鸦手机壳`, Chủ Nhật `原创手绘手机壳`). **Không tự ý bỏ qua bước săn từ khoá** để lấy lại mẫu cũ trong backlog trừ khi chủ shop chỉ định rõ. Bóc DNA (bỏ IP/watermark) → viết prompt tiếng Anh trước → tạo 2 ảnh flat matte `#FFFFFF` → tách nền flood-fill, QA bắt buộc RGBA 4 góc `alpha == 0` cho cả `print_*` và `preview_*` → đưa lên catalog + deploy + ghi bổ sung `used_ideas.md`.
- **PHA 1 — Thiết kế & Catalog (chạy tự động):** Bước 1–2 ở trên → QA nền trong suốt RGBA → đẩy catalog web + deploy/kiểm live → **gửi 2 ảnh in (PNG/preview) cho chủ shop và DỪNG LẠI**. Tuyệt đối **không tự viết kịch bản, không tự render video** ở Pha 1. Cột `Kịch bản & Cú chốt video` trong `used_ideas.md` để trống/ghi “chờ prompt kịch bản chủ shop” ở pha này.
- **PHA 2 — Video (2 nhánh song song, mục 5.4):** **Nhánh 2A** — chủ shop/Gemini gửi prompt kịch bản 2 nhân vật → dựng video bám sát **100% kịch bản đó**, không tự sáng tác/thay đổi cốt truyện, không ép cứng khuôn cũ 1 nhân vật che áo ở Cảnh 1 + voice-over độc thoại + bass-drop 7.5s. **Nhánh 2B** — chủ shop gửi sẵn file MP4 đã tạo từ Gemini → **không tạo lại video**, chỉ giữ nguyên file, kiểm/thêm phụ đề nếu chưa có, đề xuất giây ảnh bìa. Cả hai nhánh đều xuất MP4 + giây ảnh bìa + caption 5 nền tảng (mục 5.5) + comment ghim giá + nhắc đăng 13:30/21:30 JST (mục 5.6) → cập nhật cột `Kịch bản & Cú chốt video` trong `used_ideas.md`.
- Lệnh ngắn kiểu "làm video hôm nay" khi chưa có prompt kịch bản 2 nhân vật (2A) hay file MP4 sẵn (2B) của chủ shop thì chỉ chạy Pha 1 (nếu chưa có mẫu mới) rồi dừng chờ đầu vào Pha 2; không lấy mẫu cũ tự viết kịch bản làm video thay, trừ khi chủ shop chỉ định rõ mẫu + kịch bản.

1. **Chống trùng + chọn chủ đề ngày trước khi sáng tạo:** đọc `used_ideas.md` + `DESIGN-LOG.md` (mục 6) + catalog live `/api/catalog`; xác định thứ của ngày đăng và chủ đề săn mẫu theo chu kỳ 7 ngày (mục 2A), liệt kê ý tưởng con/câu chữ/nhân vật/bảng màu/ngôn ngữ/format đã dùng, chọn 2 hướng con mới không trùng tuần/tháng trước, cân bằng tỷ lệ ngôn ngữ Việt ~50–60% / Anh-Trung-Nhật ~40–50%.
2. **Thêm 2 mẫu mới vào catalog trong repo** (1–2 mẫu nếu chủ shop chỉ định ít hơn): mỗi mẫu tìm nguồn ốp theo chủ đề ngày + bóc tách DNA (mục 2A), viết prompt đầy đủ trước (mục 3) và lưu file prompt, tạo ảnh, QA dấu/triện phóng to, tách nền flood-fill + mockup trắng/đen (mục 4), đóng đủ 6 asset/mẫu, thêm metadata mẫu (slug/tiêu đề/nhóm/ngày/mô tả ghi triện + bản áo đen), cập nhật test catalog (tổng số, tập nhóm, ngày, slug mới), chạy test, commit/push kho private, đọc lại xác nhận slug mới. Gửi prompt đã viết kèm báo cáo để chủ shop kiểm tra.
3. **Deploy + kiểm live (tách rõ khỏi push):** deploy theo mục 1 rồi kiểm live đủ: `/api/catalog` count tăng đúng, `groups` có nhóm mới, mẫu mới `available: true` + giá 169.000đ, mockup/preview 200, file in không công khai, trang chủ mở, luồng tự tải ảnh còn nguyên, chip lọc nhóm mới trên web hiện và lọc không mất mẫu. Chưa deploy/kiểm live đạt thì **không nói đã lên website**: báo kho private đã sẵn sàng + live hiện tại bao nhiêu mẫu/nhóm.
4. **(Mục 5.4) Quy trình dựng video Pha 2 — 2 nhánh song song 2A/2B (chủ shop chốt 25/12/2026, không ép cứng khuôn cũ):**

   **4.1 Chọn nhánh theo đầu vào, bám sát chủ shop:** **Nhánh 2A** khi chủ shop/Gemini gửi prompt kịch bản 2 nhân vật để agent dựng video; **Nhánh 2B** khi chủ shop gửi sẵn file MP4 đã tạo từ Gemini. Khuôn cũ **1 nhân vật che áo ở Cảnh 1 + voice-over độc thoại + bass-drop 7.5s** (mục 4.4) chỉ còn là một lựa chọn khi kịch bản chủ shop yêu cầu đúng khuôn đó — **không phải mặc định, không tự áp cho Nhánh 2A/2B**. Mọi nhánh đều bám sát kịch bản/file chủ shop đã gửi, không tự đổi cốt truyện/nhân vật/cú chốt; trước khi làm đọc `used_ideas.md` chống trùng, làm xong ghi tóm tắt kịch bản vào cột `Kịch bản & Cú chốt video`.

   **4.2 Nhánh 2A — Quy trình chốt mẫu & dựng 2 video/ngày (Gemini Creative Studio / kịch bản 2 nhân vật):**
   - **Bước 1 — Chốt mẫu trước khi dựng video (BẮT BUỘC):** đọc `SKILL.md`, `DESIGN-LOG.md`, `used_ideas.md` từ `bohoa96tb/ao-in-docs` lấy chủ đề đúng thứ và chống trùng → search xu hướng bán chạy thực tế trên `1688.com` (hoặc nguồn xu hướng Nhật/Việt theo chủ đề) → tạo **2 ảnh thiết kế DTF độ phân giải 2K (`3:4`, nền `#FFFFFF` phẳng)** + đề xuất **2 kịch bản hài 10–12s dùng 2 kiểu hài khác nhau** (không lặp mô-típ) → **DỪNG CHỜ HOA DUYỆT & CHỐT 2 ảnh mẫu (và kịch bản)** rồi mới dựng video.
   - **Bước 2 & 3 (chỉ chạy sau khi Hoa chốt):** dựng lần lượt **Video 1 + 5 caption**, rồi **Video 2 + 5 caption + 2 nhắc lịch Google Tasks (13:30 JST & 21:30 JST) + lệnh bàn giao Muse**.
   - **Phân bổ diễn viên cố định cho 2 video/ngày:**
     - **Video 1:** **2 nhân vật nữ xinh xắn người Việt (~25–26 tuổi)**.
     - **Video 2:** **1 nam điển trai + 1 nữ xinh xắn người Việt (~25–26 tuổi)**.
     - **Khóa ngoại hình (khuôn mặt, tóc, dáng) và giọng đọc nhất quán xuyên suốt mọi cảnh**, không đổi người/đổi giọng giữa các cảnh (kịch bản chủ shop chỉ định khác thì theo kịch bản).
   - Phong cách **tiểu phẩm hài đời thường có cú bẻ lái 180 độ**, nhịp nhanh kiểu Oppa Huy IDol; thời lượng **10–12 giây** (hai video trong ngày dùng **2 kiểu hài khác nhau**, không lặp mô-típ), hoặc **16–20 giây nếu chủ shop yêu cầu 2 cú bẻ lái**.
   - Tích hợp sản phẩm tự nhiên xuyên suốt: **1 người mặc áo thun in hình thiết kế ở ngực, người còn lại mặc áo trơn cầm iPhone lắp ốp dẻo trong in cùng hình thiết kế** — người cầm ốp cầm ở viền máy, ngón tay không che hình in (linh hoạt đảo vai mặc áo in / cầm ốp giữa các video). **Không bắt buộc che hình in ở Cảnh 1 hay cởi áo khoác**; hình in trên áo và ốp phải rõ, đúng dấu/chữ trong các frame kiểm tra, mờ/méo thì làm lại cảnh/keyframe.
   - Dùng **lời thoại tiếng Việt tự nhiên + SFX đời thực** đúng nhịp kịch bản, **không nhạc thương mại**; phụ đề **chữ trắng viền đen đặt gọn phía dưới**, không che hình in/mặt nhân vật, không hộp nền đen mờ dày, không chèn giá bán to trên màn hình.
   - Chuẩn kỹ thuật: dọc 9:16, 1080×1920; kiểm thời lượng thật + frame đầu/giữa/cuối trước khi giao. Không đạt/hết hạn mức tạo video thì mới dùng bản tạm dựng từ mockup và ghi rõ là bản tạm, không trình bày như video người thật.

   **4.3 Nhánh 2B — Chủ shop gửi sẵn file MP4 đã tạo từ Gemini:**
   - **KHÔNG tạo lại video**, không render bản thay thế; giữ nguyên file MP4 chủ shop gửi lên làm bản chính (nếu phải thêm phụ đề thì xuất thêm bản có phụ đề, vẫn giữ bản gốc).
   - Kiểm file: thời lượng, khung hình dọc, âm thanh, hình in trên áo/ốp có bị che/mờ không, phụ đề đã có chưa. **Kiểm/thêm phụ đề chữ trắng viền đen sạch ở phía dưới nếu chưa có** (không che hình in); phụ đề đã sạch thì giữ nguyên, không chồng phụ đề thứ hai.
   - Đề xuất **giây ảnh bìa đẹp nhất** (thấy rõ mặt nhân vật + hình in áo/ốp).
   - Xuất đủ **bộ 5 caption đa nền tảng (mục 5.5) + comment ghim giá (Áo 169k / Ốp dẻo trong 59k / Combo Áo + Ốp 189k)**, tạo **2 nhắc đăng 13:30 & 21:30 JST (mục 5.6)** và ghi tóm tắt kịch bản vào cột `Kịch bản & Cú chốt video` trong `used_ideas.md`. Không tự đăng; chủ shop tự đăng.

   **4.4 Khuôn cũ 1 nhân vật (tùy chọn, chỉ khi kịch bản chỉ định):** chuẩn 3 cảnh 12 giây 9:16 1080×1920 — Cảnh 1 (0.0–3.5s) hook chưa lộ hình in, Cảnh 2 (3.5–7.5s) cao trào/chuyển thái độ nhất quán khuôn mặt và tóc, Cảnh 3 (7.5–12.0s) lộ trọn hình in trên áo thun + ốp dẻo trong cùng mẫu bằng keyframe ghép từ file `preview` RGBA chuẩn, QA từng dấu/chữ trước khi xuất. Âm thanh khuôn này: voice-over nội tâm tiếng Việt tự nhiên (TTS `vi-VN-HoaiMyNeural` hoặc tương đương không ngọng, phải báo rõ nếu không có chính giọng đó), không ép AI nhép miệng tiếng Việt, SFX `whoosh`/`bass-drop` đúng giây lộ áo + ốp (thường 7.5s), không nhạc thương mại. Phụ đề chữ trắng viền đen mảnh phía dưới như Nhánh 2A.

   **4.5 Đầu ra mỗi video (mọi nhánh):** file MP4 thành phẩm (Nhánh 2B là file gốc chủ shop gửi, kèm bản phụ đề nếu đã thêm) + gợi ý giây **ảnh bìa đẹp nhất** + đủ bộ caption 5 nền tảng ở mục 5.5 + comment ghim giá + nhắc đăng mục 5.6; ghi tóm tắt bối cảnh + cú bẻ lái/cú chốt vào cột `Kịch bản & Cú chốt video` trong `used_ideas.md` để chống trùng cốt truyện.

5. **(Mục 5.5, Pha 2) Xuất bộ 5 caption đa nền tảng cho MỌI video Pha 2 — cả Nhánh 2A lẫn Nhánh 2B — mỗi nền tảng 1 khung copy riêng** (gửi kèm copy-dán cùng video; giá chuẩn: Áo 169k · Ốp dẻo trong 59k · Combo Áo + Ốp cùng mẫu 189k). **Quy tắc gắn link bắt buộc:** **TikTok, Facebook Reels, Instagram Reels, YouTube Shorts KHÔNG gắn URL trong caption** (đặt link `https://aoin.hsk30.xyz/?mau=<slug>` ở bình luận ghim / bio); riêng **Threads gắn link bấm trực tiếp ngay trong caption**:
- **TikTok:** hook ngắn + câu hỏi kéo comment + 4–5 hashtag Việt Nam + 1 dòng đủ 3 lựa chọn Áo 169k · Ốp dẻo trong 59k · Combo Áo + Ốp 189k (**KHÔNG gắn URL trong caption**). Bình luận ghim / bio: `Áo 169k · Ốp dẻo trong 59k · Combo Áo + Ốp cùng mẫu chỉ 189k (đủ đời iPhone XS→17 Pro Max) — đặt mẫu này tại https://aoin.hsk30.xyz/?mau=<slug>`.
- **Facebook Reels / Fanpage:** nêu đủ 3 lựa chọn rõ ràng **Áo 169.000đ | Ốp dẻo trong 59.000đ | Combo Áo + Ốp 189.000đ** (**KHÔNG gắn URL trong caption**); đặt link `https://aoin.hsk30.xyz/?mau=<slug>` ở bình luận ghim.
- **Instagram Reels:** caption tối giản aesthetic, nhấn vibe *matching tee & phone case*, 5–6 hashtag, kèm 1 dòng đủ 3 lựa chọn Áo 169k · Ốp dẻo trong 59k · Combo Áo + Ốp 189k (**KHÔNG gắn URL trong caption**); đặt link `https://aoin.hsk30.xyz/?mau=<slug>` ở bio / bình luận ghim.
- **Threads:** bài chính đời thường gọn gàng, gắn link bấm trực tiếp `https://aoin.hsk30.xyz/?mau=<slug>` ngay trong caption (kèm 1 dòng đủ 3 lựa chọn Áo 169k · Ốp dẻo trong 59k · Combo Áo + Ốp 189k).
- **YouTube Shorts:** tiêu đề ngắn kèm `#shorts` + mô tả 1 dòng đủ 3 lựa chọn Áo 169k · Ốp dẻo trong 59k · Combo Áo + Ốp 189k (**KHÔNG gắn URL trong caption/mô tả**); đặt link `https://aoin.hsk30.xyz/?mau=<slug>` ở bình luận ghim / bio kênh.
Không tự đăng TikTok/Facebook/Instagram/Threads/YouTube; chủ shop tự đăng.
6. **(Mục 5.6, Pha 2) Tạo 2 nhắc đăng theo giờ Nhật sau khi video xong (cả Nhánh 2A và 2B):** **13:30 JST** (11:30 giờ VN) cho Video 1 và **21:30 JST** (19:30 giờ VN) cho Video 2, bằng Google Tasks (ghi rõ giờ JST trong tiêu đề task vì Tasks chỉ lưu ngày) và/hoặc nhắc đúng giờ qua trợ lý; mỗi nhắc gửi lại video + ảnh bìa + caption 5 nền tảng + **checklist đăng 30 giây**: giữ nguyên âm thanh gốc của clip theo đúng nhánh (Nhánh 2A: lời thoại đối đáp + SFX đời thực; Nhánh 2B: âm thanh gốc file MP4 chủ shop gửi; khuôn cũ nếu dùng: voice-over + SFX/bass-drop 7.5s — không kéo về 0%, không lồng nhạc thương mại), vị trí Việt Nam hoặc để trống, ngôn ngữ Tiếng Việt, bật nhãn nội dung do AI tạo (AIGC).
7. **Ghi nhật ký + báo cáo ngắn:** ghi bổ sung 2 dòng vào cuối `used_ideas.md` đúng bảng mục 6, cập nhật `DESIGN-LOG.md` (mẫu, nhóm, triện, format video, trạng thái catalog repo/live, nhắc đăng) và memory vận hành, rồi báo cáo tách rõ: đã làm gì, commit hash, live hiện tại bao nhiêu mẫu/nhóm, đã kiểm gì, còn thiếu gì (đặc biệt deploy máy chủ), bước tiếp theo. Chưa deploy/kiểm live thì không nói mẫu đã lên website/"xong"; im lặng sau khi giao không phải xác nhận đã đăng hay đã duyệt chất lượng.

## 6. Chống trùng lặp (Source of Truth)

- Nguồn sự thật chính: **`DESIGN-LOG.md`** (bản công khai ở kho `ao-in-docs`) — liệt kê toàn bộ mẫu đã làm từ Ngày 1 (12/12/2026) đến hiện tại, số mẫu/nhóm thực tế kiểm từ catalog live, không ghi cứng trong skill. Agent mới **bắt buộc đọc file này trước khi chọn ý tưởng** và cập nhật nó trong cùng đợt làm mẫu mới.
- Đối chiếu thêm hai nguồn live: metadata catalog trong kho private và `GET https://aoin.hsk30.xyz/api/catalog` cho danh sách mẫu đang bán. Các nguồn lệch nhau thì dừng, nêu rõ lệch ở đâu trước khi thêm mẫu.
- Không tạo trùng: câu thư pháp, món ẩm thực, nhân vật/chủ đề minh họa, từ trong triện và format video đã có trong log đều coi như đã dùng; biến thể chỉ được làm khi chủ shop yêu cầu rõ (ví dụ bản cặp NO.2 đi kèm NO.1).
- **Nhật ký ý tưởng săn mẫu: `used_ideas.md`** đặt cạnh file này trong kho `ao-in-docs` là nguồn chống trùng dài hạn cho quy trình săn mẫu từ ốp điện thoại (mục 2A). Quy tắc tự chạy không cần hỏi lại: **trước khi lên ý tưởng mỗi ngày bắt buộc đọc `used_ideas.md`** (cùng `DESIGN-LOG.md` + catalog live) để không lặp ý tưởng con, câu chữ, nhân vật, phối màu hoặc kịch bản/cú chốt video đã dùng trong tuần/tháng trước; **sau khi hoàn thành 2 mẫu mỗi ngày, tự ghi bổ sung vào cuối `used_ideas.md`** mỗi mẫu một dòng theo đúng bảng: `| Ngày | Thứ & Chủ đề | Ý tưởng con / Nhân vật | Chữ chính & Ngôn ngữ | Bảng màu & Màu áo gợi ý | Nguồn cảm hứng | Kịch bản & Cú chốt video |` (cột cuối: Pha 1 ghi “chờ prompt kịch bản chủ shop”; Pha 2 cập nhật 1 dòng tóm tắt bối cảnh + cú bẻ lái/cú chốt của kịch bản đã dựng (2A) hoặc của MP4 chủ shop gửi sẵn (2B), để chống trùng cốt truyện). Không ghi đè/xoá dòng cũ; ý tưởng đã thử nhưng bỏ vì QA dấu/IP cũng ghi một dòng trạng thái "bỏ" để không thử lại.

## 7. Quy tắc bàn giao & commit

- Mọi thay đổi catalog/skill/log đều commit và push lên GitHub repo private `bohoa96tb/ao-in-system` (nhánh `master` cho catalog/skill; thay đổi lớn dùng nhánh riêng + PR), rồi deploy máy chủ và kiểm live như mục 1 nếu thay đổi chạm website. Sau mỗi đợt, tự động đồng bộ bản lọc sạch của đúng 3 file `SKILL.md`, `DESIGN-LOG.md`, `used_ideas.md` sang kho public `bohoa96tb/ao-in-docs` (nhánh `main`) theo quy tắc lọc sạch ở mục 0, rồi đọc lại 3 file công khai xác nhận.
- Sau khi push, đọc lại file trên remote để chắc nội dung đã lên, rồi báo lại **đường dẫn file trong repo + commit** để chủ shop kiểm tra. Không báo đã push/deploy khi chưa có kết quả thật.
- Không commit secret, file in gốc dạng binary không cần thiết, dữ liệu đơn hàng hay thông tin cá nhân khách hàng vào repo. Asset catalog đóng gói theo đúng cấu trúc mục 1.
- Báo cáo bàn giao ngắn, tách giai đoạn: đã tạo mẫu (prompt + QA dấu) / đã lên catalog (link + số mẫu live) / đã xuất video (bản thật hay bản tạm) / nhắc đăng đã đặt / còn thiếu hoặc đang chờ chủ shop quyết.
- **Kiểm alpha bắt buộc (chủ shop chốt 24/12/2026):** trước khi lưu mọi file `print_light`/`print_dark` mới vào catalog phải kiểm `mode == 'RGBA'` và 4 góc ảnh `alpha == 0`; chưa đạt thì chạy lại 4-way Exterior Flood-Fill (không rembg) tới khi nền trong suốt 100%. `preview_light`/`preview_dark` cũng xuất RGBA trong suốt từ file in (không ghép nền trắng/đen) để khung xem trước ốp không dính mảng nền vuông.
