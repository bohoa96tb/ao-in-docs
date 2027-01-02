# DESIGN-LOG — Nhật ký mẫu đã làm (chống trùng lặp)

Nguồn sự thật chống trùng của dự án `ao-in-system`. Agent mới đọc file này trước khi chọn ý tưởng; làm mẫu mới xong cập nhật thêm một dòng vào đúng mục, kèm nhóm, từ triện và format video. Đối chiếu thêm metadata catalog trong kho private, `GET https://aoin.hsk30.xyz/api/catalog` và `used_ideas.md` cạnh skill (nhật ký ý tưởng săn mẫu từ ốp điện thoại Trung Quốc theo chu kỳ 7 chủ đề, mục 2A của SKILL.md — bắt buộc đọc trước khi lên ý tưởng, ghi bổ sung sau mỗi ngày 2 mẫu).

Cập nhật lần cuối: 02/01/2027 (thêm 2 mẫu Chủ Nhật 03/01 `#43 chu-nhat-khong-tinh-calo` & `#44 midnight-touge-90s`; catalog 44 mẫu / 11 nhóm).

## Trạng thái catalog/website (kiểm 02/01/2027)

- Repo `master`: **44 mẫu**, 11 nhóm (mới nhất: `#43 chu-nhat-khong-tinh-calo`, `#44 midnight-touge-90s`).
- Live `https://aoin.hsk30.xyz/api/catalog` kiểm 02/01/2027 sau đợt này: **count 44**, đủ 11 nhóm, cả 44 mẫu `available: true`, giá áo 169.000đ.
- Frontend frontend trang shop lấy chip nhóm động từ mẫu `available` trong `/api/catalog` (không hardcode nhóm), nên sau deploy 4 nhóm mới tự hiện và lọc được; test catalog có assert lọc đúng 1 mẫu cho từng nhóm mới.
- Nhóm chuẩn chưa có mẫu: **Dark Aesthetic / Tối giản Á Đông**. Nhóm vừa dùng Ngày 12–13 (Ẩm thực, Cyber, Giấc Mơ, 3D Pop) tránh lặp ngay đợt kế tiếp nếu còn lựa chọn.
- Format video gallery đã dùng (không dùng lại): outfit-change hard-cut, Underground Garage Hip-Hop Dance (Ngày 12); Christmas Car Toe-Tap Fashion, Cafe Selfie with Iced Latte (Ngày 13). Video người thật ~12 giây 720×1280–1080×1920 là mặc định; bản tạm mockup chỉ là dự phòng.

## Ngày 1–6 (12–17/12/2026) — trước catalog

| Ngày | Mẫu thư pháp | Mẫu minh họa/ẩm thực |
|---|---|---|
| Ngày 1 (12/12) | Tạm ổn (chưa ổn lắm) | — |
| Ngày 2 (13/12) | Bình tĩnh sống (đừng đụng deadline) | Mèo Nón Lá — Cà Phê Sáng |
| Ngày 3 (14/12) | Hướng nội (part-time) | Phở Sáng |
| Ngày 4 (15/12) | Chờ lương (giữa tháng rồi đó) | Bánh Mì |
| Ngày 5 (16/12) | Chữa lành (bằng trà sữa) | Trà Đá vỉa hè |
| Ngày 6 (17/12) | Hết pin (cần sạc bằng tiền) | Bún Đậu |

- Series ẩm thực đã có 5 món trước catalog: Cà Phê — Phở — Bánh Mì — Trà Đá — Bún Đậu; Cơm Tấm đã làm Ngày 12 (24/12). Xôi Xéo chưa làm.
- Câu tránh trùng bổ sung: "Làm vì đam mê (đam mê tiền)".

## Ngày 7–13 (19–25/12/2026) — 2 mẫu/ngày + catalog

| Ngày | Video 1 | Video 2 |
|---|---|---|
| 19/12 (Ngày 7) | Ủ tê rồi (deadline dí quá), triện KPI — format outfit-change hard-cut | Mèo samurai "ĐI LÀM NHƯ ĐI CHIẾN", triện MEO — whip-pan |
| 20/12 (Ngày 8) | Cổ điển, tôn trọng (không chạy theo trend), triện VN — drum-beat dance | Mèo phi công "BAY QUA DEADLINE" qua vịnh Hạ Long — hair-flip outfit change |
| 21/12 (Ngày 9) | Bá khí (đi làm thôi), triện HAI — red-lit transition | Tuần lộc "CHẠY KỊP NOEL", triện NOEL — K-pop dance |
| 22/12 (Ngày 10) | Nhiệm vụ hệ thống (đã nhận nhiệm vụ), triện NV — night sidewalk hand gesture | Mèo đầu bếp "ĐÔNG CHÍ ẤM NO", triện CHÈ — hand dance |
| 23/12 (Ngày 11, làm trước tối 22/12) | Đếm ngược (tới Tết rồi), triện TẾT | Mèo ông già Noel "PHÁT QUÀ ĐÂY", triện QUÀ |
| 24/12 (Ngày 12, làm tối 22/12) | CƠM TẤM (sườn bì chả), triện NGON — Ẩm thực & Văn hóa Việt, video người thật format Pajamas-to-Black-Dress hard-cut outfit-change (museaigen gallery), trắng → đen; bản tạm mockup ga giường kem/gạt chéo | CHỐT ĐƠN (trước khi hết size), triện ĐƠN — Cyber / 3D Chrome, video người thật format Underground Garage Hip-Hop Dance (museaigen gallery); bản tạm mockup sàn bê tông/Color-Pop |
| 25/12 (Ngày 13, làm tối 22/12) | TỰ DO TÀI CHÍNH (đang nạp…), triện MƠ — Giấc Mơ & Tự Do, video người thật format Christmas Car Toe-Tap Fashion (museaigen gallery) | BÉ NGOAN (ngoan xinh yêu), triện NGOAN — 3D Pop / Vinyl Art Toy, video người thật format Cafe Selfie with Iced Latte (museaigen gallery) |

- Câu "Tua về Chủ nhật" đã thử 2 bản đều sai dấu, đã bỏ — không dùng lại trừ khi kiểm dấu đạt.

## Mẫu bổ sung theo prompt của chủ shop (22/12/2026)

- **CẦM TIỀN (nhiệm vụ 1)**, triện NO.1 — nhân vật đeo kính râm ôm cọc tiền; nhóm live: Minh họa Gen Z. Bản cặp NO.2 mới là đề xuất, chưa làm.
- **Mèo thần tài — LÌ XÌ ĐI**, triện TẾT — mèo thần tài khăn đỏ ôm bao lì xì, hoa đào; nhóm live: Tết 2027.
- Áo mèo tàu điện (video nhân vật, in trước + in lưng, giao 19/12) — chủ đề mèo đi tàu đã dùng.

## Catalog (42 mẫu repo/live sau đợt Thứ 7 02/01/2027)

| Slug | Tiêu đề | Nhóm | Ngày |
|---|---|---|---|
| u-te-roi | Ủ tê rồi (deadline dí quá) | Thư pháp Gen Z | 2026-12-19 |
| meo-samurai-di-lam-nhu-di-chien | Mèo samurai — ĐI LÀM NHƯ ĐI CHIẾN | Mèo & minh họa | 2026-12-19 |
| co-dien-ton-trong | Cổ điển, tôn trọng (không chạy theo trend) | Thư pháp Gen Z | 2026-12-20 |
| meo-phi-cong-bay-qua-deadline | Mèo phi công — BAY QUA DEADLINE | Mèo & minh họa | 2026-12-20 |
| ba-khi | Bá khí (đi làm thôi) | Thư pháp Gen Z | 2026-12-21 |
| tuan-loc-chay-kip-noel | Tuần lộc — CHẠY KỊP NOEL | Noel – Đông chí | 2026-12-21 |
| nhiem-vu-he-thong | Nhiệm vụ hệ thống (đã nhận nhiệm vụ) | Thư pháp Gen Z | 2026-12-22 |
| meo-dau-bep-dong-chi-am-no | Mèo đầu bếp — ĐÔNG CHÍ ẤM NO | Noel – Đông chí | 2026-12-22 |
| cam-tien-nhiem-vu-1 | CẦM TIỀN (nhiệm vụ 1) | Minh họa Gen Z | 2026-12-22 |
| meo-than-tai-li-xi-di | Mèo thần tài — LÌ XÌ ĐI | Tết 2027 | 2026-12-22 |
| dem-nguoc-toi-tet-roi | Đếm ngược (tới Tết rồi) | Thư pháp Gen Z | 2026-12-23 |
| meo-ong-gia-noel-phat-qua-day | Mèo ông già Noel — PHÁT QUÀ ĐÂY | Noel – Đông chí | 2026-12-23 |
| com-tam-suon-bi-cha | CƠM TẤM (sườn bì chả) | Ẩm thực & Văn hóa Việt | 2026-12-24 |
| chot-don-chrome | CHỐT ĐƠN (trước khi hết size) | Cyber / 3D Chrome | 2026-12-24 |
| tu-do-tai-chinh | TỰ DO TÀI CHÍNH (đang nạp…) | Giấc Mơ & Tự Do | 2026-12-25 |
| be-ngoan-vinyl | BÉ NGOAN (ngoan xinh yêu) | 3D Pop / Vinyl Art Toy | 2026-12-25 |
| hom-nay-cham-mot-chut | HÔM NAY CHẬM MỘT CHÚT (cũng không sao) | Chữa lành pastel | 2026-12-26 |
| hotto-hitoiki | ほっと一息 — Cừu ngủ trên trăng | Chữa lành pastel | 2026-12-26 |
| ngot-ma-ngau | NGỌT MÀ NGẦU (đừng chọc) | Mèo & minh họa | 2026-12-24 |
| sweet-but-savage | SWEET BUT SAVAGE (handle with care) | Mèo & minh họa | 2026-12-24 |
| doc-tiep-di | ĐỌC TIẾP ĐI (chương sau hay hơn) | Minh họa Gen Z | 2026-12-25 |
| next-panel-please | NEXT PANEL, PLEASE / つづく | Minh họa Gen Z | 2026-12-25 |
| tu-tu-thoi | TỪ TỪ THÔI (GẤP LÀM GÌ) | Minh họa Gen Z | 2026-12-25 |
| press-start-no-work | PRESS START (NO WORK TODAY) | Minh họa Gen Z | 2026-12-25 |
| bushido-crimson-blade | BUSHIDO SPIRIT (サムライ · TOKYO) | Minh họa Gen Z | 2026-12-26 |
| samurai-soul-sumie | SAMURAI SOUL (侍の魂) | Minh họa Gen Z | 2026-12-26 |
| chill-di-so-gi | CHILL ĐI SỢ GÌ (HẾT TIỀN TÍNH SAU) | Minh họa Gen Z | 2026-12-27 |
| byakko-fearless | FEARLESS (白虎 · TOKYO) | Minh họa Gen Z | 2026-12-27 |
| cu-xinh-dep-thoi | CỨ XINH ĐẸP THÔI (CHUYỆN KHÁC KỆ ĐI) | Minh họa Gen Z | 2026-12-28 |
| no-mercy-lucky-08 | NO MERCY (東京 // LUCKY 08) | Minh họa Gen Z | 2026-12-28 |
| khai-xuan-2027 | KHAI XUÂN 2027 (nhận tiền, không nhận việc) | Tết 2027 | 2027-02-06 |
| first-dawn-2027 | FIRST DAWN 2027 · NEW CHAPTER | Dark Aesthetic / Tối giản Á Đông | 2027-01-01 |
| khong-ban-lam | KHÔNG BẬN LẮM (chỉ là lười rep) | Cyber / 3D Chrome | 2027-01-02 |
| thunder-god-raijin | THUNDER GOD · RAIJIN 雷神 | Dark Aesthetic / Tối giản Á Đông | 2027-01-02 |

## Cách cập nhật log

Mỗi đợt mẫu mới thêm: ngày, tiêu đề nguyên văn kèm dấu, nhóm (theo 8 nhóm chuẩn trong SKILL.md), từ triện, format video gallery (hoặc bối cảnh + hiệu ứng nếu bản tạm mockup), slug catalog, trạng thái repo/live (push commit nào, đã deploy máy chủ/kiểm live chưa). Không xóa dòng cũ; mẫu bị loại ghi rõ "đã bỏ" kèm lý do.

## Ngày 14 — 26/12/2026 (làm 23/12, quy trình săn ốp Thứ 4 韩系治愈手机壳)
- HÔM NAY CHẬM MỘT CHÚT (cũng không sao) — thỏ tai cụp ôm trà sữa trên mây hồng, nhóm Chữa lành pastel, slug `hom-nay-cham-mot-chut`, áo trắng/kem đẹp nhất. Video format: Window Phone Selfie One-Take (museaigen gallery, thích ứng sáng cửa sổ + nhấp trà sữa).
- ほっと一息 — cừu kem ngủ trên trăng khuyết, nhóm Chữa lành pastel, slug `hotto-hitoiki`, áo trắng/kem đẹp nhất. Video format: Seoul First Snow Night Selfie Vlog (museaigen gallery, thích ứng phố đêm tuyết nhẹ, áo đen).
- Nguồn DNA: Xiaohongshu 韩系治愈手机壳 + ZCOOL Daily Life 奶油黄; chi tiết chống trùng ở `used_ideas.md`.

## Thứ 5 — 24/12/2026 (quy trình săn ốp 甜酷风手机壳)
- NGỌT MÀ NGẦU (đừng chọc) — mèo đen kính hồng ôm dâu tây, vệt ngựa vằn hồng-đen, nhóm Mèo & minh họa, triện NGẦU, slug `ngot-ma-ngau`, áo trắng đẹp nhất / áo đen chữ kem. Video format gallery: Luxury Dressing Room Mirror Selfie (museaigen, tạo lại 24/12 khoe combo áo + ốp dẻo trong cùng mẫu, cận cảnh cuối tay cầm ốp; bản Neon Street trước đó đã thay).
- SWEET BUT SAVAGE (handle with care) — thỏ trắng nơ đen ôm cherry, tim hồng sao đen, nhóm Mèo & minh họa, triện NGỌT, slug `sweet-but-savage`, áo trắng đẹp nhất / áo đen chữ kem. Video format gallery: Seoul Restaurant Candlelight Selfie Vlog (museaigen, tạo lại 24/12 cafe ánh nến, iPhone úp mặt lưng ốp dẻo trong trên bàn + cận cảnh cuối combo; bản Convenience Store trước đó đã thay).
- Nguồn DNA: 1688/Taobao + Xiaohongshu 甜酷风手机壳; chi tiết chống trùng ở `used_ideas.md`. Catalog live sau đợt: 20 mẫu / 10 nhóm.

## Thứ 6 — 25/12/2026 (quy trình săn ốp 复古漫画手机壳, làm trước 24/12)
- ĐỌC TIẾP ĐI (chương sau hay hơn) — nhân vật kính tròn đọc truyện 3 ô giấy kem/đỏ gạch/xanh mực, nhóm Minh họa Gen Z, slug `doc-tiep-di`, áo trắng đẹp nhất / áo đen đọc rõ. Video Phim ngắn AI 3 cảnh Script-First: văn phòng chiều Thứ 6 gập laptop deadline → cafe lộ áo + ốp truyện tranh.
- NEXT PANEL, PLEASE / つづく — robot thiếc retro cầm máy ảnh phim bấm nút chuyển cảnh, vàng mù tạt/xanh rêu, nhóm Minh họa Gen Z, slug `next-panel-please`, áo trắng đẹp nhất / áo đen đọc rõ. Video Phim ngắn AI 3 cảnh Script-First: hết pin xã hội bật chế độ máy bay → phố chiều lộ áo + ốp robot.
- Catalog sau đợt: 22 mẫu / 10 nhóm; đã deploy máy chủ + kiểm live 25/12/2026, cả 2 mẫu `available: true`, mockup phôi áo chụp thật 500px/y=715.

## Thứ 6 — 25/12/2026 đợt 2 (Gemini sáng tạo, Muse kỹ thuật — quy trình Mục 0)
- TỪ TỪ THÔI (GẤP LÀM GÌ) — vịt cổ điển đeo kính râm hút nước giữa tia sét, retro comic pop-art viền đen đậm, chữ vàng mù tạt, nhóm Minh họa Gen Z, slug `tu-tu-thoi`, áo trắng/kem đẹp nhất, áo đen đảo chữ phụ sang trắng kem.
- PRESS START (NO WORK TODAY) — chó Shiba áo khoác varsity đeo tai nghe chơi máy game cầm tay, retro arcade comic thập niên 80, nhóm Minh họa Gen Z, slug `press-start-no-work`, đẹp đều áo trắng/đen, áo đen đảo chữ phụ sang trắng kem.
- Catalog sau đợt: 24 mẫu / 10 nhóm.

## Thứ 7 — 26/12/2026 (Dark Samurai — Gemini sáng tạo, Muse kỹ thuật — quy trình Mục 0)
- BUSHIDO SPIRIT (サムライ · TOKYO) — chiến binh Samurai giáp đen ánh đỏ cầm kiếm đỏ rực, chữ dọc サムライ cùng TOKYO & BUSHIDO SPIRIT, nhóm Minh họa Gen Z, slug `bushido-crimson-blade`, đẹp đều áo đen & áo trắng (áo đen đảo chữ TOKYO, gạch chéo & BUSHIDO SPIRIT sang `#F4EEE4`), print 1765×2880px RGBA.
- SAMURAI SOUL (侍の魂) — tranh mực tàu Sumi-e Nhật Bản chiến binh Samurai giáp đen giữa rừng kiếm trước mặt trời đỏ và đại tự 魂, chữ dọc SAMURAI SOUL & 侍の魂, nhóm Minh họa Gen Z, slug `samurai-soul-sumie`, áo trắng/kem đẹp nhất (áo đen đảo chữ phụ sang `#F4EEE4`), print 2127×2880px RGBA.
- Catalog sau đợt: 26 mẫu / 10 nhóm; mockup phôi áo chụp thật 500px/y=715.

## Chủ Nhật — 27/12/2026 (Công thức 2 tệp khách đối lập — Gemini sáng tạo, Muse kỹ thuật — quy trình Mục 0)
- CHILL ĐI SỢ GÌ (HẾT TIỀN TÍNH SAU) — Gu Nữ / Sticker Capybara đeo tai nghe hồng và kính tròn ngâm ly trà sữa trân châu, nhóm Minh họa Gen Z, slug `chill-di-so-gi`, áo trắng/kem & ốp dẻo trong đẹp nhất (áo đen đảo chữ phụ `(HẾT TIỀN TÍNH SAU)` sang `#F4EEE4`), print 2371×2880px RGBA.
- FEARLESS (白虎 · TOKYO) — Gu Nam / tranh mực tàu Sumi-e Bạch Hổ gầm mắt đỏ lao ra từ mặt trời đỏ son kèm thư pháp 白虎 và chữ khối FEARLESS · TOKYO // NO LIMITS, nhóm Minh họa Gen Z, slug `byakko-fearless`, đẹp đều áo trắng/đen & in lưng A3 (áo đen đảo chữ phụ sang `#F4EEE4`), print 2003×2880px RGBA.
- Catalog sau đợt: 28 mẫu / 10 nhóm; mockup phôi áo chụp thật 500px/y=715.

## Thứ 2 — 28/12/2026 (sản xuất 27/12 — Công thức 2 tệp khách đối lập — Gemini sáng tạo, Muse kỹ thuật — quy trình Mục 0)
- CỨ XINH ĐẸP THÔI (CHUYỆN KHÁC KỆ ĐI) — Gu Nữ / Boutique Hàn-1688 nơ ruy-băng hồng phấn vẽ tay đính hoa cúc nhỏ nằm giữa vòng chữ Serif cao cấp, nhóm Minh họa Gen Z, slug `cu-xinh-dep-thoi`, cực sang trên áo trắng/kem & ốp dẻo trong (áo đen đảo vòng chữ sang `#F4EEE4`), print 2858×2880px RGBA.
- NO MERCY (東京 // LUCKY 08) — Gu Nam / In lưng streetwear ZOZOTOWN bi số 8 mực manga halftone bốc lửa đỏ cùng hai viên xúc xắc, chữ cọ đường phố NO MERCY, chữ dọc 東京 và dòng TOKYO // LUCKY 08, nhóm Minh họa Gen Z, slug `no-mercy-lucky-08`, cực cháy trên áo trắng/đen & in lưng A3 (áo đen đảo chữ NO MERCY, 東京 & TOKYO // LUCKY 08 sang `#F4EEE4`), print 2505×2880px RGBA.
- Catalog sau đợt: 30 mẫu / 10 nhóm; mockup phôi áo chụp thật 500px/y=715.


## Thứ 2 — 28/12/2026 đợt 2 (Công thức 2 tệp khách đối lập — quy trình Mục 0)
- ĐANG LẮNG NGHE (nhưng không tiếp thu) — Gu Nữ / Warm Flat-Color Cute Illustration: bé Hamster trùm chăn sọc cầm cốc trà nóng và điện thoại, chữ vòm nhiều màu ĐANG LẮNG NGHE + dòng viết tay nghiêng `(nhưng không tiếp thu)`, nhóm Mèo & minh họa, slug `dang-lang-nghe`, cực xinh trên áo trắng/kem & ốp dẻo trong (áo đen đảo riêng dòng chữ phụ sang `#F4EEE4`), print 2681×2952px RGBA (DPI A4 ~253, A3 ~178).
- BUILT DIFFERENT (ALPHA // 09) — Gu Nam / Bold Linocut / Woodcut Centerpiece Streetwear Graphic: đầu Sói mắt đỏ tả thực giữa khung kim cương tia sáng vàng cổ điển, chữ vòm Varsity `BUILT DIFFERENT` + dòng `ALPHA // 09`, nhóm Dark Aesthetic / Tối giản Á Đông, slug `built-different-alpha-09`, đẹp đều áo trắng & áo đen / in lưng A3 cực nét (áo đen đảo chữ `BUILT DIFFERENT` & `ALPHA // 09` sang `#F4EEE4`), print 2367×2952px RGBA (DPI A4 ~253, A3 ~178).
- Catalog sau đợt: 32 mẫu / 11 nhóm; mockup phôi áo chụp thật 500px/y=715.


## Thứ 3 — 29/12/2026 (Couple Day · Editorial B&W + ZOZOTOWN Framed Box — quy trình Mục 0)
- KHÔNG SAO ĐÂU (Vế Nữ · Couple Day) — Vế Nữ đối xứng Vế Nam: chân dung nữ tỉ lệ thực khoanh tay quay nghiêng phải trong khung viền đen mảnh, chữ Serif `KHÔNG SAO ĐÂU`, chữ viết tay đỏ son `(để em ghi sổ)` và dấu triện đỏ `GHIM`, nhóm Dark Aesthetic / Tối giản Á Đông, slug `khong-sao-dau-ghi-so`, tối ưu áo trắng/kem & ốp dẻo trong (áo đen đảo riêng nét khung/minh họa/chữ đen sang `#F4EEE4`, giữ nguyên chữ phụ đỏ son & triện đỏ), print 1765×2952px RGBA (DPI A4 ~253, A3 ~178).
- ANH SAI RỒI (Vế Nam · Couple Day) — Vế Nam đối xứng Vế Nữ: chân dung nam tỉ lệ thực gãi gáy quay nghiêng trái trong khung viền đen mảnh, chữ Serif `ANH SAI RỒI`, chữ viết tay đỏ son `(chưa biết sai ở đâu)` và dấu triện đỏ `NGOAN`, nhóm Dark Aesthetic / Tối giản Á Đông, slug `anh-sai-roi-ngoan`, đẹp đều áo trắng & áo đen / in ngực-lưng A3 (áo đen đảo riêng nét khung/minh họa/chữ đen sang `#F4EEE4`, giữ nguyên chữ phụ đỏ son & triện đỏ), print 1901×2952px RGBA (DPI A4 ~253, A3 ~178).
- Catalog sau đợt: 34 mẫu / 11 nhóm; mockup phôi áo chụp thật 500px/y=715.


## Thứ 4 — 30/12/2026 (Công thức 2 tệp khách đối lập — quy trình Mục 0)
- TÂM TỊNH NHƯ NƯỚC (trừ lúc đói bụng) — Gu Nữ / Chữa lành Pastel 1688 hoa cúc giả thêu (Soft Stitch), đẹp nhất trên áo trắng/kem & ốp dẻo trong (áo đen chỉ đảo riêng dòng chữ phụ viết tay `(trừ lúc đói bụng)` sang `#F4EEE4`, giữ nguyên phần hoa cúc và chữ chính pastel), nhóm Chữa lành pastel, slug `tam-tinh-nhu-nuoc`, print 2209×2952px RGBA (DPI A4 ~253, A3 ~178).
- AGAINST THE CURRENT (逆流 · KOI) — Gu Nam / Local Brand: tranh mực tàu Sumi-e Nhật Cá chép Koi tả thực vượt sóng trước mặt trời đỏ son, thư pháp dọc `逆流` + chữ khối `AGAINST THE CURRENT / KOI // TOKYO`, đẹp đều áo đen & áo trắng (in lưng A3 cực nét) & ốp dẻo trong (áo đen đảo chữ & nét mực đen sang `#F4EEE4`, giữ nguyên mặt trời đỏ và mảng đỏ trên cá), nhóm Dark Aesthetic / Tối giản Á Đông, slug `against-the-current-koi`, print 2199×2952px RGBA (DPI A4 ~253, A3 ~178).
- Catalog sau đợt: 36 mẫu / 11 nhóm; mockup phôi áo chụp thật 500px/y=715.


## Thứ 5 — 31/12/2026 (Công thức 2 tệp khách đối lập — Sweet-Cool Y2K & Cyberpunk Techwear — quy trình Mục 0)
- TIÊU TIỀN CÓ LÝ DO (lý do là thích) — Gu Nữ / Sweet-Cool Y2K `甜酷风`: tai nghe chrome bạc, trái tim đa giác hồng neon–đen có cánh bạc, kính sao hồng và chữ bong bóng chrome Y2K `TIÊU TIỀN CÓ LÝ DO (lý do là thích)`, nhóm Cyber / 3D Chrome, slug `tieu-tien-co-ly-do`, đẹp nhất trên áo trắng/kem & ốp dẻo trong (áo đen đảo riêng chữ phụ `(lý do là thích)` sang `#F4EEE4`, giữ nguyên chữ chính chrome & sao hồng), print 2952×2880px RGBA (DPI A4 ~253, A3 ~178).
- OVERDRIVE · NEO-TOKYO // 27 — Gu Nam / Cyberpunk Techwear `赛博机能`: mũ bảo hiểm moto chiến thuật đen nhám phản chiếu kính HUD đỏ–xanh điện kèm nét kỹ thuật & halftone sắc nét, chữ kỹ thuật `OVERDRIVE / NEO-TOKYO // 27 · NO BRAKES`, nhóm Cyber / 3D Chrome, slug `overdrive-neo-tokyo`, đẹp đều áo đen (in lưng A3 cực nét, đảo chữ & nét kỹ thuật đen sang `#F4EEE4`, giữ nguyên mũ đen nhám & HUD đỏ–xanh), áo trắng & ốp dẻo trong, print 2377×2952px RGBA (DPI A4 ~253, A3 ~178).
- Catalog sau đợt: 38 mẫu / 11 nhóm; mockup phôi áo chụp thật 500px/y=715.

## Tết Dương lịch — 01/01/2027 (thêm #39 khai-xuan-2027 & #40 first-dawn-2027 — quy trình Mục 0)
- KHAI XUÂN 2027 (nhận tiền, không nhận việc) — Gu Nữ / Retro Comic Pop-Art 1688 (để dành đăng đúng Mùng 1 Tết Âm 06/02/2027): gấu trúc đỏ mặc áo varsity đỏ-vàng có số 27, đeo kính sao vàng bắn pháo giấy tung bao lì xì đỏ, chữ vòm comic `KHAI XUÂN 2027` và dải ruy-băng `(nhận tiền, không nhận việc)`, nhóm `Tết 2027`, slug `khai-xuan-2027`, đẹp nhất trên áo trắng/kem & ốp dẻo trong (bản áo đen giữ nguyên dải ribbon kem nổi rõ), print 2354×2880px RGBA.
- FIRST DAWN 2027 · NEW CHAPTER — Gu Nam / Vintage 80s–90s Japanese Magazine Poster (Thứ 6 Tết Dương lịch 01/01/2027): xe thể thao cổ JDM đỗ trên đèo ven biển ngắm Mặt Trời Đỏ Bình Minh đầu năm 2027 sau Núi Phú Sĩ, Kanji dọc `初日の出` và chữ khối Retro 90s `FIRST DAWN 2027 / TOKYO // 01.01.2027 · NEW CHAPTER`, nhóm `Dark Aesthetic / Tối giản Á Đông`, slug `first-dawn-2027`, đẹp đều trên áo đen (in lưng A3 cực sang, đảo chữ & nét tối sang `#F4EEE4`, giữ nguyên mặt trời đỏ), áo trắng & ốp dẻo trong, print 2449×2880px RGBA.
- Catalog sau đợt: 40 mẫu / 11 nhóm; mockup phôi áo chụp thật 500px/y=715.

## Thứ 7 — 02/01/2027 (sản xuất 01/01 — Công thức 2 tệp khách đối lập — quy trình Mục 0)
- KHÔNG BẬN LẮM (chỉ là lười rep) — Gu Nữ / Street Doodle Posca sáng màu 1688: cụm doodle rải thoáng gồm máy cassette boombox, tia sét cười, bàn tay peace, ván trượt, hoa cúc và chữ Graffiti nét bút dạ sạch `KHÔNG BẬN LẮM (chỉ là lười rep)`, nhóm `Cyber / 3D Chrome`, slug `khong-ban-lam`, đẹp nhất trên áo trắng/kem & ốp dẻo trong (bản áo đen đảo riêng chữ phụ `(chỉ là lười rep)` sang `#F4EEE4`), print 2880×2730px RGBA.
- THUNDER GOD · RAIJIN 雷神 — Gu Nam / Tranh khắc gỗ Ukiyo-e Nhật Bản: Thần Sấm Raijin giữa vòng trống taiko, mây bão chàm, sóng lớn và tia sét đỏ-vàng kèm thẻ chữ dọc `雷神`, chữ khối Gothic `THUNDER GOD / RAIJIN · 雷神 // STORMBORN`, nhóm `Dark Aesthetic / Tối giản Á Đông`, slug `thunder-god-raijin`, đẹp đều trên áo đen (in lưng A3 cực nét, đảo chữ & nét tối sang `#F4EEE4`), áo trắng & ốp dẻo trong, print 2059×2880px RGBA.
- Catalog sau đợt: 42 mẫu / 11 nhóm; mockup phôi áo chụp thật 500px/y=715.

## Chủ Nhật — 03/01/2027 (sản xuất 02/01 — Công thức 2 tệp khách đối lập — quy trình Mục 0)
- CHỦ NHẬT KHÔNG TÍNH CALO — Gu Nữ / Retro Diner Cute Graphic: mèo béo má hồng cầm ly trà sữa full topping và bánh sừng bò, nét viền vector dày sắc nét, chữ cong vintage `SUNDAY · CALORIE FREE` kèm dòng phụ `CHỦ NHẬT KHÔNG TÍNH CALO`, nhóm `Mèo & minh họa`, slug `chu-nhat-khong-tinh-calo`, đẹp nhất trên áo trắng/kem & ốp dẻo trong (bản áo đen đảo chữ phụ & nét viền tối sang `#F4EEE4`, giữ nguyên đỏ dâu, xanh matcha và vàng bơ), print 2676×2912px RGBA (DPI A4 ~256, A3 ~180).
- MIDNIGHT TOUGE · 深夜走行 — Gu Nam / JDM Vintage Racing Streetwear: poster xe thể thao đèn gập phóng qua đèo đêm, cờ caro racing, vòng tốc độ và chữ khối `MIDNIGHT TOUGE // 90s NIGHT RUNNER` kèm Kanji dọc `深夜走行`, nhóm `Dark Aesthetic / Tối giản Á Đông`, slug `midnight-touge-90s`, đẹp đều trên áo đen (in lưng A3 cực nổi, đảo chữ & nét tối sang `#F4EEE4`), áo trắng & ốp dẻo trong, print 2510×2912px RGBA (DPI A4 ~256, A3 ~180).
- Catalog sau đợt: 44 mẫu / 11 nhóm; mockup phôi áo chụp thật 500px/y=715.
