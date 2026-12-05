# Tóm tắt dự án – Thiết kế lại website Vương Gia Phú

*Cập nhật: 05/12/2026*

Đọc kèm: `PRODUCT.md` (khách hàng, mục đích, giọng văn) và `DESIGN.md` (hệ thống thiết kế: màu, chữ, khoảng cách, thành phần, mốc màn hình).

## 1. Mục tiêu

- **Thiết kế lại giao diện** website http://vuonggiaphu.com (Vuong Gia Phu Solutions Company Limited).
  - **Giữ nguyên:** toàn bộ nội dung, đường dẫn (URL) và SEO.
  - **Thay mới:** giao diện, bố cục và màu sắc.
- **Hai việc website phải làm được:**
  1. Khách tin tưởng: thấy một công ty thật, ở địa phương, đã đăng ký, hiểu rõ các hãng thiết bị.
  2. Khách liên hệ: ưu tiên gọi điện hoặc nhắn Zalo 0963.345.099, sau đó là email và fanpage Facebook.
- **Khách chính:** hộ gia đình và chủ công trình ở Đồng Xoài, Đồng Nai.
  - Mảng chính: nội thất và thiết bị.
  - Mảng phụ: công nghệ, phần mềm, AI cho doanh nghiệp.
- **Website không bán hàng online:** không giỏ hàng, không đặt hàng, không công bố giá.

## 2. Cấu trúc thư mục

| Thư mục / file | Vai trò |
|---|---|
| `site-goc/` | Bản gốc của website cũ (nguồn nội dung chuẩn, không sửa) |
| `site-moi/` | Website mới (20 trang + trang 404) – đây là bản sẽ đưa lên |
| `tools/build_pages.py` | Tạo 19 trang con từ nội dung bản gốc + khung trang chủ mới |
| `tools/check_pages.py` | Đối chiếu nội dung trang mới với bản gốc (phải chạy ra "OK") |
| `tools/audit.py` | Kiểm tra SEO, liên kết, dung lượng trang |
| `tools/serve.py` | Chạy web trên máy: `python tools/serve.py 8090` |
| `tools/subset_fonts.py` | Cắt gọn và tạo lại các file phông chữ |
| `PRODUCT.md` | Mô tả sản phẩm, khách hàng, định vị (dùng cho công cụ thiết kế) |
| `DESIGN.md` | Hệ thống thiết kế đang dùng: màu, chữ, khoảng cách, thành phần, mốc màn hình |
| `xem-thu-mau-nen/` | Ảnh so sánh các phương án màu (chỉ để tham khảo, có thể xoá) |

Mỗi lần sửa khung trang chủ (`site-moi/index.html`) hoặc CSS, chạy lại `build_pages.py` rồi `check_pages.py`.

## 3. Quyết định đã chốt

**Nội dung và cấu trúc**
- Nội dung, URL và SEO giữ nguyên như bản gốc. Văn bản chính sách bảo mật đang giữ nguyên văn (xem mục 5: đề xuất cập nhật).
- Bỏ dòng chú thích "Hình ảnh sản phẩm từ website chính thức của các hãng" ở mọi trang.
- Bỏ các nhãn chữ nhỏ đặt trên tiêu đề và các số trang trí; giữ số 01–05 của quy trình.
- Link Facebook https://www.facebook.com/NoiThatVuongGiaPhu có trong khối liên hệ và chân trang.
- Không thêm tính năng đặt hàng, bảng giá hay form thu thập thông tin.

**Thanh menu**
- Không có số điện thoại trên thanh menu.
- Bấm logo để về trang chủ; không có mục "Trang chủ".
- Thứ tự mục: Nội thất · Công nghệ · Thiết bị & Thương hiệu · Chính sách bảo mật · Liên hệ.

**Chữ và màu**
- **Phông chữ** (tự lưu trên site, không dùng Google Fonts):
  - Tiêu đề lớn: Plus Jakarta Sans.
  - Chữ thường: Be Vietnam Pro.
  - Tiêu đề mục: Playfair Display.
- **Chữ nhấn trong tiêu đề:** đứng, cùng phông với tiêu đề, không nghiêng, màu chuyển sắc nhẹ.
- **Nền:** "Đá greige", gồm nền trang `#f4f3f0`, dải nền các mục `#eae8e3`, viền `#dcd9d2`.
- **Khối tối:** giữ đen ngả nâu `#1c1814` (quyết định 04/12/2026).
- **Màu nhấn:** **đỏ gạch / đất nung**, chốt ngày 04/12/2026: `#a4432c` → `#7e3121` (chữ nhỏ dùng `#7e3121`, trên nền tối dùng `#eba58f`). Trước đó đã thử đồng, xanh rêu, xanh petrol, navy, đỏ đô, đỏ mận, đồng thau, xanh đá, xanh lục sẫm (ảnh so sánh trong `xem-thu-mau-nen/`).
- **Màu của một số khối (hiện trạng, kiểm tra lại 05/12/2026):**
  - Khối liên hệ cuối trang: nền tối `#1c1814`, ô biểu tượng điện thoại màu trắng.
  - Thẻ dịch vụ khi bấm hoặc rê chuột: ô biểu tượng chuyển đen.
  - Số và chấm của quy trình 5 bước: đen.
  - Bảng danh mục ở đầu trang Nội thất, Công nghệ, Thiết bị: khung tối.
  - Ô biểu tượng từng danh mục trên trang Thiết bị: nền đỏ gạch nhạt, biểu tượng đỏ gạch.
  - Khối kêu gọi cuối trang con (`.cta-band`): nền cát `#eae8e3`, viền mảnh, chữ tối, nút đỏ gạch (đổi từ nền tối ngày 05/12/2026 để không tranh với khối liên hệ tối ngay bên dưới).
- **Logo:** giữ nguyên màu đồng đỏ.

**Bố cục**
- Đầu trang Thiết bị dùng cùng bố cục với Nội thất, Công nghệ: chữ bên trái, khung tối liệt kê 5 danh mục bên phải (04/12/2026, người dùng chọn phương án B; bỏ ảnh ghép 3 sản phẩm và thẻ danh mục có ảnh vì lặp ảnh, lệch bố cục).
- Tiêu đề lớn ở trang con tối đa 50px, nằm gọn 2 dòng trên máy tính. Trang chủ giữ cỡ lớn.
- Mảng Nội thất luôn đứng trước Công nghệ: menu, chân trang và khối "Hai thế mạnh" (thẻ Nội thất nền tối, nổi bật).
- Ảnh đầu trang chủ: phòng ngủ master (ảnh công trình thật), thay cho hình logo.
- Tên hãng và địa danh nhiều chữ trong tiêu đề trang không bị ngắt dòng (build_pages.py tự thêm khoảng trắng không ngắt).
- Trang thương hiệu có ảnh mẫu (12/15 trang): sau 1–2 sản phẩm có thêm ô "Cần xem thêm mẫu?" dẫn sang Zalo (nội dung mới, có bản tiếng Anh `brand.more.*`, do build_pages.py tạo). INAX, Panasonic, Senko không có ảnh mẫu nên không có ô này.
- Ảnh mẫu từng danh mục trên trang Thiết bị (05/12/2026): máy tính và tablet xếp 4 ô mỗi hàng, tự xuống hàng nên thấy đủ mẫu, không còn khoảng trống bên phải. Danh mục có 2 hoặc 6 mẫu (Đèn trang trí, Nhà thông minh) dùng ô "Cần xem thêm mẫu?" lấp nốt hàng cuối. Điện thoại vẫn vuốt ngang. Phần đầu mỗi danh mục trên máy tính (>1024px): tiêu đề bên trái, mô tả bên phải, căn đáy thẳng hàng (người dùng chọn phương án A, 05/12/2026); tablet và điện thoại vẫn xếp chồng. Từ 1360px trở lên, biểu tượng danh mục treo ra lề trái, ngang dòng đầu tiêu đề, để tiêu đề giữ chung mép trái với nhãn và thẻ bên dưới; màn hình hẹp hơn vẫn đặt biểu tượng trên tiêu đề. Tiêu đề dài tự xuống 2 dòng, không tách cụm như "máy nước nóng" (check_pages coi dấu cách không ngắt dòng là dấu cách thường). Ảnh Sơn Hà đã tách nền xám, ảnh Hoa Sen đã cắt viền đen bên trái (bản cũ ở scratchpad/backup-anh/bon-nuoc).
- Tiêu đề lớn (H1) và đoạn mô tả đầu trang Nội thất, Thiết bị, Công nghệ được viết lại cho tự nhiên hơn (người dùng chọn phương án 2, 04/12/2026), nên cố ý khác site-goc: Nội thất "Thiết kế, thi công nội thất trọn gói tại Đồng Xoài"; Thiết bị "Thiết bị vệ sinh, thiết bị điện chính hãng, lắp tận nơi". Công nghệ cũng viết lại cùng giọng: "Phần mềm, chuyển đổi số và AI theo đúng quy trình của doanh nghiệp bạn". Nội dung nằm ở `COPY_OVERRIDES` trong build_pages.py, bản tiếng Anh ở `int.*`, `prod.*`, `tech.*` (title/lead) trong i18n-en.js; check_pages.py bỏ qua 6 phần này khi so sánh. <title>, meta description, JSON-LD giữ nguyên.
- Ảnh sản phẩm đều nền trắng hoặc trong suốt. Ba ảnh bồn cầu Viglacera, chậu lavabo Viglacera, bồn cầu Enic E10 đã được tách nền (04/12/2026); ảnh gốc còn trong `site-goc/`.
- Số điện thoại, email nằm trong câu: in đậm, gạch chân, vùng chạm khoảng 40px.
- Nút nổi góc phải: Zalo (zalo.me/0963345099) và Gọi. Đã bỏ ngày 04/12/2026, khôi phục lại ngày 05/12/2026 theo yêu cầu. Nút "Lên đầu trang" chỉ hiện trên máy tính/tablet khi cuộn xuống, ẩn trên điện thoại. Muốn bấm Zalo ra trang giới thiệu doanh nghiệp (kiểu TOTO) thì cần Zalo Official Account và thay link zalo.me/<mã OA>. Link ở chân trang và đường dẫn "Trang chủ" có vùng chạm khoảng 44px.
- Logo các hãng đứng yên:
  - Máy tính: xếp lưới 8 + 7 hoặc 5 × 3.
  - Điện thoại: một hàng vuốt ngang.

**Kỹ thuật**
- Ảnh sản phẩm và ảnh công trình có bản nhỏ cho điện thoại; trình duyệt tự chọn bản phù hợp.
- Ảnh công trình bấm vào để xem lớn và phóng to.
- Các cảnh báo "nền kem" và "chữ chuyển sắc" của công cụ dò lỗi thiết kế được ghi nhận là lựa chọn cố ý.

## 4. Tiến độ (đã xong)

- [x] **Trang:** dựng lại toàn bộ 20 trang theo thiết kế mới (trang chủ, Công nghệ, Nội thất, Thiết bị & Thương hiệu, Chính sách bảo mật, 15 trang thương hiệu) và trang 404.
- [x] **Điện thoại:** chỉnh bố cục riêng cho màn hình điện thoại, và sửa lỗi trang trắng trên iPhone.
- [x] **Song ngữ:** chuyển đổi tiếng Việt / tiếng Anh hoạt động trên mọi trang.
- [x] **Các đợt rà soát thiết kế:**
  - audit, harden (tiếp cận bàn phím, nút VI/EN, độ tương phản), typeset (chữ tối thiểu 12px);
  - quieter (bỏ trang trí thừa), optimize (phông tự lưu, ảnh nhẹ hơn khoảng 40%), polish (chữ không lẻ dòng, độ dài dòng dễ đọc).
- [x] **Khối ảnh "Không gian đã hoàn thiện"** trên trang Nội thất: 9 ảnh (bếp, phòng ngủ, phòng khách, phòng tắm), đã chỉnh màu, làm nét, có trình xem ảnh phóng to.
- [x] **Thanh menu** mới theo yêu cầu.
- [x] **Sửa lỗi layout (04/12/2026):** thứ tự Nội thất trước Công nghệ, ảnh công trình ở đầu trang chủ, nút nổi trên điện thoại, tên hãng ngắt dòng, vùng chạm link nhỏ, khoảng trống trên chân trang, viền lục giác còn sót màu hồng cũ.
- [x] **Màu:** đổi nền sang "Đá greige"; thử nhiều màu nhấn, chốt **đỏ gạch** (04/12/2026).
- [x] **Pháp lý:**
  - Đối chiếu chính sách bảo mật với luật hiện hành.
  - Kiểm tra nghĩa vụ đăng ký website và tên miền.
  - Xác nhận tên miền vuonggiaphu.com **đã được khai báo** với VNNIC (do PA Việt Nam báo cáo).
- [x] **Xem thử từ xa:** chạy web tạm qua ngrok.
- [x] **Tiêu đề và mô tả đầu trang** Nội thất, Thiết bị, Công nghệ viết lại; đầu trang Thiết bị đổi sang khung tối (04/12/2026).
- [x] **Đẩy lên GitHub** nhánh `thiet-ke-do-gach` (04/12/2026).
- [x] **05/12/2026:** khôi phục nút Zalo/Gọi; lưới ảnh mẫu trang Thiết bị 4 ô mỗi hàng; sửa ảnh Sơn Hà, Hoa Sen; viết `DESIGN.md`.
- [x] **05/12/2026, sửa theo audit giao diện:**
  - Thẻ dịch vụ: đoạn mô tả các thẻ thẳng hàng dù tiêu đề 1 hay 2 dòng.
  - Chân trang: đường kẻ trên dòng bản quyền chỉ dài bằng nội dung, không tràn ra lề.
  - Quy trình 5 bước: đường nối bước cuối dừng đúng mép phải nội dung.
  - Bớt khoảng trống: khối liên hệ → chân trang (184px còn khoảng 136px), đầu trang con → mục đầu tiên.
  - Khối kêu gọi cuối trang con đổi sang nền cát sáng.
  - Logo hãng: Tân Á Đại Thành, Hoa Sen to hơn, Enic nhỏ lại cho đều mắt.
  - Ảnh ghép trang chủ: hộp Aqara thu nhỏ trong ô cho cân với 3 ô kia.
  - Ảnh 2 đèn Rạng Đông (ốp trần LN12, đèn bàn RL38): nền xám đổi thành trắng (bản cũ ở `scratchpad/backup-anh/den`).
  - Điện thoại: thẻ danh mục trang chủ chừa lề 16px khi vuốt; nút ở khối kêu gọi không còn bị nút nổi che; nút VI/EN rộng 40px trên màn ≤380px.
  - Thêm đoạn mô tả ngắn bên phải 6 tiêu đề mục trước đây chỉ có tiêu đề (bạn duyệt chữ 05/12/2026; bản nháp kèm nguồn trong `NHAP-MO-TA-DAU-MUC.md`). Trang chủ sửa trong `site-moi/index.html`; trang con thêm qua `SECTION_LEADS` trong `tools/build_pages.py`; tiếng Anh trong `i18n-en.js`.

**Kết luận pháp lý:**
- Với tính năng hiện tại (không đặt hàng, không bảng giá), website **không cần giấy phép** và **không cần thông báo với Bộ Công Thương**.
- Tên miền .com đã khai báo xong.

## 5. Việc còn dở

**Cần làm trước khi đưa web mới lên chính thức**
1. **Bật HTTPS** cho vuonggiaphu.com (GitHub Pages → "Enforce HTTPS"). Hiện web chỉ chạy HTTP, trong khi chính sách bảo mật đang ghi có HTTPS.
2. **Cập nhật chính sách bảo mật** (cần bạn duyệt bản đối chiếu cũ / mới):
   - Thay Nghị định 13/2023 bằng **Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15** và **Nghị định 356/2025/NĐ-CP**.
   - Sửa Mục 6: bỏ "Google Fonts" và "Firebase Hosting" (không còn dùng).
   - Sửa Mục 4: câu "chủ động liên hệ được hiểu là đồng ý" (luật mới không chấp nhận đồng ý ngầm).
   - Ghi rõ thời hạn: phản hồi yêu cầu (2 ngày xác nhận; 10 / 15 / 20 ngày xử lý tuỳ loại) và báo cơ quan khi có sự cố trong 72 giờ.
3. **Đưa `site-moi/` lên hosting thật**, thay cho bản đang chạy (web thật vẫn là bản cũ).
   - Kho mã GitHub: `MasonTahieu/VuongGiaPhuSolutions`. Bản mới nằm ở nhánh `thiet-ke-do-gach`. Commit 04/12/2026 (4bc73e4) đã được gộp vào `main` qua PR #1.
   - Các sửa ngày 05/12/2026 (nút Zalo/Gọi, lưới ảnh trang Thiết bị, sửa theo audit, mô tả đầu mục, `DESIGN.md`) đã đẩy lên nhánh `thiet-ke-do-gach` (commit 284431f), **chưa gộp vào `main`**: cần mở PR mới từ nhánh này vào `main`.
   - Thư mục này trên máy không phải kho git: muốn đẩy lên thì chép sang một bản clone của kho rồi commit ở đó.
4. **Thử trên iPhone thật** các thay đổi gần đây (màu, khối ảnh, trình xem ảnh, thanh menu).

**Nên làm (không bắt buộc)**
- **Ảnh công trình** nên chụp lại hoặc chỉnh bằng Photoshop:
  - bếp chữ L còn dây đèn LED trên mặt bàn,
  - phòng tắm còn nhãn ATTAX,
  - dưới lavabo còn bao bì nilon.
- **Kiểm tra ngành nghề đăng ký kinh doanh** (mã số 3801317389) đã đủ các mảng trên web chưa: phần mềm, thiết kế thi công nội thất, điện mặt trời, bán thiết bị.
- **Chuẩn bị chứng từ** chứng minh "thiết bị chính hãng" (hợp đồng, hoá đơn với hãng hoặc nhà phân phối). Xin phép dùng ảnh, logo của các hãng nếu chưa là đại lý chính thức.
- **Tên miền:**
  - Cân nhắc chuyển chủ thể tên miền từ cá nhân (Tạ Văn Vương) sang công ty, qua PA Việt Nam.
  - Bật tự gia hạn; tên miền hết hạn **15/04/2027**.
- **SEO:** rút gọn 7 tiêu đề / mô tả hơi dài (trang chủ, Nội thất, Thiết bị, Aqara, Sơn Hà, Tân Á Đại Thành, Viglacera). Đây là nội dung gốc nên cần bạn đồng ý trước khi sửa.
- **SEO (rà soát 04/12/2026):**
  - `sitemap.xml` vẫn ghi ngày sửa 22/10/2026, và file này không do công cụ tự tạo.
  - Dữ liệu doanh nghiệp (JSON-LD LocalBusiness) chưa có toạ độ và giờ mở cửa; cần bạn cung cấp.
  - Các trang thương hiệu giống nhau khoảng 77% về nội dung.
  - Bản tiếng Anh chỉ hiện qua JavaScript nên công cụ tìm kiếm khó đọc.
- **Zalo Official Account:** nếu Vương Gia Phú đăng ký tài khoản doanh nghiệp Zalo, thay link `zalo.me/0963345099` bằng link tài khoản đó để bấm Zalo ra trang giới thiệu doanh nghiệp (bạn để sau, 05/12/2026).
- **Dọn thư mục `xem-thu-mau-nen/`** khi không cần ảnh so sánh nữa.

## 6. Cách xem web

- **Trên máy:** chạy `python3 tools/serve.py 8090` (Mac) hoặc `python tools/serve.py 8090` (Windows), mở http://localhost:8090.
- **Nếu trình duyệt còn hiện bản cũ:** nhấn Ctrl+F5 (Mac: Cmd+Shift+R).

## 7. Ghi chú cho người hoặc công cụ tiếp tục (review, sửa giao diện)

- **Sửa ở đâu:** khung trang chủ `site-moi/index.html`, CSS `site-moi/assets/css/v2.css`, JS `site-moi/assets/js/main.js`, bản tiếng Anh `site-moi/assets/js/i18n-en.js`. 19 trang con **được tạo tự động** bởi `tools/build_pages.py`: sửa thẳng file HTML trang con sẽ bị ghi đè ở lần tạo sau.
- **Không sửa `site-goc/`** (bản gốc, nguồn nội dung chuẩn).
- **Sau mỗi lần sửa:**
  1. `python3 tools/build_pages.py`
  2. `python3 tools/check_pages.py`: phải ra 19 dòng OK.
  3. `python3 tools/audit.py`: phải ra 0 lỗi.
- **Giữ nguyên:** nội dung chữ, URL, `<title>`, meta description, JSON-LD. Không bịa thông tin (giá, số năm kinh nghiệm, đánh giá khách hàng, chứng nhận...).
- **Chữ mới** phải có bản tiếng Anh (`data-i18n` + khoá trong `i18n-en.js`, hoặc `data-en`).
- **Thử trên iPhone / Safari:** tránh xếp chồng nhiều lớp `backdrop-filter`, `filter`, `mask` trên điện thoại (từng gây trang trắng khi cuộn).
- **Mốc màn hình cần xem:** 1440 (máy tính), 1024 và 820 (tablet), 375 (điện thoại), cả tiếng Việt và tiếng Anh.
