# Nháp đoạn mô tả cho các đầu mục chỉ có tiêu đề

*Nháp ngày 05/12/2026. Đã duyệt và đưa vào web cùng ngày.*

Mỗi đoạn chỉ dùng thông tin đã có trên site gốc (`site-goc/`), không thêm con số hay cam kết mới. Đoạn mô tả sẽ nằm bên phải tiêu đề, giống "Không gian đã hoàn thiện" ở trang Nội thất.

## 1. Trang chủ: "Hai thế mạnh, một cam kết chất lượng"

- **VI:** Hai mảng giải pháp trọn gói cho gia đình và doanh nghiệp: thiết kế, thi công, thiết bị nội thất và công nghệ, phần mềm, AI.
- **EN:** Two complete service lines for homes and businesses: interior design, fit-out and equipment, plus technology, software and AI.
- **Nguồn:** câu giới thiệu đầu trang chủ của site gốc ("hai mảng giải pháp trọn gói"). Nội thất đặt trước Công nghệ theo quy định đã chốt.

## 2. Nội thất: "Trọn gói cho ngôi nhà và công trình của bạn"

- **VI:** Thiết kế, thi công, thiết bị phòng tắm, bếp, chiếu sáng, điện mặt trời và nhà thông minh – một đội ngũ lo trọn từ bản vẽ đến lắp đặt.
- **EN:** Design, fit-out, bathroom and kitchen equipment, lighting, solar power and smart-home systems – one team from drawings to installation.
- **Nguồn:** 8 thẻ dịch vụ bên dưới, câu "bạn chỉ cần làm việc với một đội ngũ" ở trang chủ.

## 3. Nội thất: "Rõ ràng từ khảo sát đến bàn giao"

- **VI:** Mỗi bước đều có kết quả cụ thể: bản vẽ để bạn duyệt, dự toán chi tiết, giám sát khi thi công và bảo hành sau bàn giao.
- **EN:** Every step has something concrete to show: drawings for you to approve, a detailed estimate, on-site supervision and a warranty after handover.
- **Nguồn:** 5 bước bên dưới (2D/3D, dự toán chi tiết, có giám sát, bảo hành dài hạn).

## 4. Công nghệ: "Chúng tôi có thể giúp gì cho bạn?"

- **VI:** Từ một website đến cả hệ thống quản trị, chúng tôi làm theo đúng quy trình của doanh nghiệp bạn và hỗ trợ vận hành lâu dài.
- **EN:** From a single website to a full management system, built around the way your business works and supported long after launch.
- **Nguồn:** thẻ "Phát triển phần mềm" ("theo đúng quy trình của bạn") và thẻ bảo trì, nâng cấp định kỳ.

## 5. Công nghệ: "5 bước rõ ràng từ ý tưởng đến vận hành"

- **VI:** Bạn nắm rõ phạm vi, tiến độ và chi phí trước khi bắt đầu, xem demo định kỳ trong lúc làm và được hỗ trợ sau khi đưa vào sử dụng.
- **EN:** You see the scope, timeline and cost before work begins, regular demos while it is built, and ongoing support once it is live.
- **Nguồn:** 5 bước bên dưới (báo giá chi tiết, demo định kỳ, bảo hành, bảo trì).

## 6. Thiết bị: "Từ tư vấn đến lắp đặt, một đầu mối"

- **VI:** Bạn chỉ cần liên hệ một nơi: chọn mẫu, lắp đặt, hỗ trợ bảo hành theo chính sách hãng và xử lý sự cố về sau.
- **EN:** One contact for everything: choosing the model, installation, warranty support under the manufacturer's policy and help with any issue later.
- **Nguồn:** 4 thẻ dịch vụ đi kèm bên dưới. Ở trang chủ, tiêu đề này đã có mô tả riêng nên không đổi.

## Khi được duyệt

- Thêm `<p data-i18n="...lead">` vào 6 đầu mục trong `site-moi/index.html` và `tools/build_pages.py`, thêm 6 khoá tiếng Anh vào `assets/js/i18n-en.js`.
- `<title>`, mô tả meta và JSON-LD giữ nguyên.
- Chạy lại build, `check_pages`, `audit`, xem trên máy tính và điện thoại.
