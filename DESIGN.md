# Hệ thống thiết kế – Website Vương Gia Phú (site-moi)

*Cập nhật: 05/12/2026. Mọi giá trị dưới đây lấy từ `site-moi/assets/css/v2.css`. Nếu CSS và file này lệch nhau, CSS là chuẩn.*

Đọc kèm: `PRODUCT.md` (khách hàng, mục đích, giọng văn) và `TOM-TAT-DU-AN.md` (quyết định đã chốt, tiến độ, cách sửa và kiểm tra).

## 1. Tinh thần

- **Mộc, ấm, tin cậy.** Nền "đá greige", khối tối đen ngả nâu (espresso), một màu nhấn đỏ gạch (đất nung). Hợp với nội thất, gạch, thiết bị phòng tắm, không giống web công nghệ.
- **Yên tĩnh.** Ít trang trí: không lưới nền, không đốm sáng, không nhãn chữ nhỏ trên tiêu đề (đợt "quieter" 28/10/2026). Ảnh thật và nội dung làm chủ.
- **Liên hệ là mục tiêu.** Gọi điện và Zalo luôn trong tầm tay: nút trong trang, khối liên hệ cuối trang, nút nổi góc phải.
- **Không bán hàng online:** không giá, không giỏ hàng, không form thu thập thông tin.

## 2. Màu

Biến CSS nằm trong `:root`. Các biến màu nhấn vẫn giữ tên cũ `--copper*` (từ thời màu đồng) để mọi quy tắc tự đổi theo.

| Vai trò | Biến | Giá trị |
|---|---|---|
| Nền trang | `--paper` | `#f4f3f0` |
| Nền thẻ | `--white` | `#ffffff` |
| Dải nền xen kẽ các mục | `--sand` | `#eae8e3` |
| Viền đậm hơn, thanh cuộn | `--sand-2` | `#dad7d0` |
| Đường kẻ, viền thẻ | `--line` | `#dcd9d2` |
| Chữ tiêu đề | `--ink` | `#1c1814` |
| Chữ thân bài | `--ink-2` | `#4a423b` |
| Chữ phụ | `--muted` | `#70665d` |
| Khối tối | `--night` / `--night-2` | `#1c1814` / `#2a241f` |
| Chân trang | (giá trị trực tiếp) | `#14110e` |
| Chữ trên nền tối | `--on-night` / `--on-night-muted` | `#e9e1d7` / `#a89d92` |
| Đường kẻ trên nền tối | `--night-line` | `rgba(255,255,255,.09)` |
| **Màu nhấn** | `--copper` (= `--red`) | `#a4432c` |
| Màu nhấn cho chữ nhỏ, link | `--copper-ink` | `#7e3121` |
| Màu nhấn trên nền tối | `--copper-light` | `#eba58f` |
| Chuyển sắc nút chính | `--grad` | `#a4432c → #7e3121` (135°) |
| Chuyển sắc chữ nhấn | `--grad-text` | `#a4432c → #7e3121` (100°) |
| Nút Zalo | `--zalo` | `#0068ff` (màu thương hiệu Zalo) |

**Độ tương phản đã đo (WCAG):**

| Chữ / nền | Tỉ lệ |
|---|---|
| `--ink` / `--paper` | 15.9 |
| `--ink-2` / `--paper` | 8.87 |
| `--muted` / `--paper` | 5.05 |
| `--muted` / `--sand` | 4.58 |
| `--copper-ink` / `--paper` | 8.06 |
| `--copper` / `--paper` | 5.54 |
| Trắng / `--copper` | 6.14 |
| `--on-night-muted` / `--night` | 6.64 |
| `--copper-light` / `--night` | 8.66 |
| Trắng / `--zalo` | 4.75 |

Tất cả các cặp đều đạt AA cho chữ thường (≥ 4.5).

**Quy ước:**
- Màu nhấn chỉ dùng điểm xuyết: chữ nhấn trong tiêu đề (`.text-grad`), nút chính, link, ô biểu tượng danh mục (nền đỏ gạch 10%), viền focus.
- Logo giữ màu đồng đỏ gốc, không đổi theo màu nhấn.
- Cảnh báo "nền kem" và "chữ chuyển sắc" của công cụ dò lỗi thiết kế là lựa chọn cố ý.

## 3. Chữ

Phông tự lưu trên site (`/assets/fonts/`, đã cắt gọn còn bộ ký tự Latin + tiếng Việt bằng `tools/subset_fonts.py`), không dùng Google Fonts.

| Vai trò | Phông | Độ đậm | Biến |
|---|---|---|---|
| Tiêu đề trang (H1) | Plus Jakarta Sans | 700 | `--font-display` |
| Tiêu đề mục (H2), số quy trình | Playfair Display | 500 | `--font-accent` |
| Thân bài, nút, menu, H3 | Be Vietnam Pro | 400 / 500 / 600 / 700 | `--font` |

**Thang cỡ chữ:**

| Phần tử | Cỡ | Dòng | Giãn chữ |
|---|---|---|---|
| H1 trang chủ (`.hero h1`) | `clamp(2.6rem, 6.6vw, 5.9rem)` | 1.02 | -.012em |
| H1 trang con (`.page-hero h1`) | `clamp(2.2rem, 4vw, 3.15rem)`, tối đa ~50px | 1.04 | -.012em |
| H2 | `clamp(2rem, 3.8vw, 3.05rem)`; điện thoại `clamp(1.6rem, 7vw, 2rem)` | 1.12 | -.015em |
| H3 | 1.125rem | 1.15 | -.01em |
| Thân bài | 16px | 1.65 | |
| Đoạn dẫn (`.lead`) | 1.15rem, rộng tối đa 560px | 1.7 | |
| Nhãn chữ hoa (`.label`, `.eyebrow`) | .75rem, đậm 600, chữ hoa | | .14–.16em |

**Quy ước:**
- Chữ tối thiểu 12px (.75rem).
- Tiêu đề dùng `text-wrap: balance`, đoạn văn dùng `text-wrap: pretty` (không để một chữ lẻ ở dòng cuối).
- Chữ nhấn trong tiêu đề: đứng, cùng phông, không nghiêng, màu `--grad-text`. Trên máy tính không ngắt dòng giữa cụm nhấn.
- Tên hãng, địa danh nhiều chữ trong H1 (ví dụ "Tân Á Đại Thành", "Đồng Xoài") và các cụm trong tiêu đề danh mục trang Thiết bị (ví dụ "máy nước nóng") được nối bằng khoảng trắng không ngắt. `build_pages.py` tự thêm qua `KEEP_TOGETHER` và `CAT_KEEP_TOGETHER`.

## 4. Khoảng cách, bo góc, đổ bóng

- **Khung nội dung:** `.container` rộng tối đa 1240px, lề 24px (điện thoại 16px).
- **Khoảng cách dọc giữa các mục:** `.section` `clamp(72px, 9vw, 120px)`; mục danh mục trang Thiết bị `.cat-section` `clamp(48px, 6vw, 80px)`.
- **Bo góc:**
  - `--radius-sm` 12px: thẻ sản phẩm.
  - `--radius` 20px: thẻ thường.
  - `--radius-lg` 28px: khối lớn, bảng danh mục, thẻ "Hai thế mạnh".
  - 32px: khối liên hệ.
  - 999px: nút.
- **Đổ bóng:** màu trung tính nâu, không dùng bóng màu.
  - `--shadow-sm`: thẻ khi rê chuột.
  - `--shadow`: nút khi rê chuột.
  - `--shadow-lg`: khối nổi bật.
- **Chuyển động:**
  - Đường cong chung `--ease: cubic-bezier(.2,.7,.2,1)`, thời gian .2–.5s.
  - Thẻ nhích lên 3–4px khi rê chuột. Thiết bị cảm ứng (`hover: none`) không có hiệu ứng này.
  - Tôn trọng `prefers-reduced-motion`.

## 5. Thành phần chính

| Thành phần | Class | Ghi chú |
|---|---|---|
| Thanh menu | `.site-header` | Dính trên cùng, cao 72px (điện thoại 64px), nền mờ trên máy tính. Không có số điện thoại; bấm logo về trang chủ. |
| Nút | `.btn` + `-primary` / `-ghost` / `-outline` / `-dark` / `-light` / `-sm` | Hình viên thuốc; nút chính dùng `--grad`. |
| Đầu trang chủ | `.hero` | H1 lớn, đoạn dẫn và nút bên dưới đường kẻ, ảnh công trình thật (phòng ngủ master). |
| Đầu trang con | `.page-hero` | Chữ trái, bảng danh mục khung tối bên phải (`.page-index`), dùng chung cho Nội thất, Công nghệ, Thiết bị. |
| Hai thế mạnh | `.pillars`, `.pillar`, `.pillar-feature` | Nội thất đứng trước, thẻ nền tối. |
| Danh mục trang chủ | `.cats`, `.cat` | 5 cột, ≤1120px còn 3 cột. |
| Logo các hãng | `.marquee-track` | Máy tính: lưới đứng yên. Điện thoại: một hàng vuốt ngang. Cao 28px; riêng Tân Á Đại Thành, Hoa Sen 36px, Enic 22px để đều mắt. |
| Thẻ dịch vụ | `.svc` | Rê chuột: ô biểu tượng chuyển đen. Từ 761px: hàng tiêu đề cao tối thiểu 3.6rem để mô tả các thẻ thẳng hàng. |
| Quy trình 5 bước | `.step-num` | Số Playfair, chấm đen. |
| Danh mục trang Thiết bị | `.category`, `.category-head`, `.category-icon` | Ô biểu tượng nền đỏ gạch nhạt. Máy tính (>1024px): tiêu đề trái (7 phần), mô tả phải (5 phần), căn đáy, cỡ tiêu đề `clamp(2rem, 3.2vw, 2.65rem)`. Từ 1360px: biểu tượng 48px treo ra lề trái, ngang dòng đầu tiêu đề (cách chữ 20px), tiêu đề giữ chung mép trái với nội dung bên dưới. Tablet, điện thoại: xếp chồng, tiêu đề rộng tối đa 44rem. |
| Ảnh sản phẩm mẫu | `.gallery-grid`, `.product` | Ảnh nền trắng, khung vuông, ảnh chiếm 80%. Trang Thiết bị (`.cat-gallery`): từ 761px trở lên 4 ô mỗi hàng, tự xuống hàng. Điện thoại: vuốt ngang, mỗi thẻ rộng 42%. |
| Ô "Cần xem thêm mẫu?" | `.product-more` | Viền nét đứt, dẫn sang Zalo; lấp chỗ trống cuối hàng (trang thương hiệu, trang Thiết bị). |
| Câu hỏi thường gặp | `.faq-layout`, `.faq` | Tiêu đề dính bên trái, danh sách mở rộng bên phải. |
| Đầu mục | `.section-head-split` | Tiêu đề trái, đoạn mô tả phải (tối đa 430px, chữ `--muted`; trên khối tối dùng `--on-night-muted`), căn đáy. Mọi đầu mục đều có mô tả. Điện thoại: xếp chồng. |
| Khối kêu gọi | `.cta-band` | Cuối trang con. Nền cát `--sand`, viền `--line`, chữ tối, nút `--grad`; không dùng nền tối vì ngay dưới là khối liên hệ tối. Điện thoại: nút rộng theo chữ, chừa chỗ cho nút nổi. |
| Khối liên hệ | `.contact-card` | Nền tối `#1c1814`, ô điện thoại trắng nổi bật, bản đồ bên phải. |
| Chân trang | `.site-footer` | Nền `#14110e`. Đường kẻ trên dòng bản quyền nằm trên `.footer-bottom p`, dài đúng bằng nội dung. |
| Nút nổi | `.floating`, `.fab-zalo`, `.fab-phone`, `.fab-top` | Zalo xanh, Gọi đỏ gạch, Lên đầu trang trắng. Nút "Lên đầu trang" ẩn trên điện thoại. |
| Ảnh công trình | khối `<!-- gallery -->` trang Nội thất | Bấm để xem lớn, phóng to. |

## 6. Mốc màn hình

| Mốc | Thay đổi chính |
|---|---|
| > 1024px | Máy tính: menu ngang, bố cục nhiều cột. |
| ≤ 1279px | Logo hãng còn 5 cột. |
| ≤ 1120px | Danh mục trang chủ còn 3 cột. |
| ≤ 1024px | Tablet: menu thu vào nút ☰; đầu trang con, thân danh mục, FAQ xếp 1 cột. Tắt các lớp mờ/lọc nặng (để tránh lỗi trang trắng trên iOS). |
| ≤ 760px | Điện thoại: lề 16px, H2 nhỏ lại, ảnh mẫu vuốt ngang, ẩn nút "Lên đầu trang", vùng chạm link khoảng 44px. |
| ≤ 380px / ≤ 359px | Điện thoại nhỏ: thu gọn thanh menu cho vừa một dòng; cho phép ngắt dòng chữ nhấn. |

Kiểm tra mỗi thay đổi ở **1440, 1024, 820, 375px**, cả tiếng Việt và tiếng Anh (bản tiếng Anh thường dài hơn).

## 7. Tiếp cận và kỹ thuật

- **Focus bàn phím:** viền 2.5px màu nhấn, cách 3px. Có link "bỏ qua tới nội dung".
- **Vùng chạm:** khoảng 44px cho link chân trang, breadcrumb, nút. Số điện thoại và email trong câu được in đậm, gạch chân.
- **Song ngữ:**
  - Chữ tiếng Việt nằm trong HTML. Bản tiếng Anh lấy từ `data-i18n` + `assets/js/i18n-en.js`, hoặc từ `data-en` / `data-en-alt`.
  - Ngôn ngữ đã chọn được lưu trong localStorage.
  - Chữ mới nào cũng phải có bản tiếng Anh.
- **An toàn cho iOS WebKit (Safari, trình duyệt trong Zalo/Messenger):** trên màn hình ≤1024px và màn hình cảm ứng, không xếp chồng `backdrop-filter`, `filter`, `mask` hay nhiều lớp động.
- **Ảnh:** WebP, có bản 500px cho điện thoại (`srcset`). Ảnh sản phẩm nền trắng; ảnh nền xám hoặc có viền được tách nền bằng công cụ tách nền của macOS (Vision).

## 8. Điều không được làm khi sửa giao diện

- Không sửa `site-goc/`. Không sửa thẳng HTML 19 trang con (chúng được tạo bởi `tools/build_pages.py`).
- Không đổi nội dung chữ, URL, `<title>`, meta description, JSON-LD (trừ phần đã được duyệt trong `COPY_OVERRIDES`).
- Không thêm thông tin chưa có thật: giá, số năm kinh nghiệm, số công trình, đánh giá khách hàng, chứng nhận.
- Không thêm màu nhấn thứ hai, không dùng lại các màu đã thử và bỏ (đồng, xanh rêu, xanh petrol, navy, đỏ đô, đỏ mận, đồng thau, xanh đá, xanh lục sẫm).
- Sau khi sửa, chạy `build_pages.py`, rồi `check_pages.py` (phải ra 19 OK), rồi `audit.py` (phải ra 0 lỗi).
