# Nguồn ảnh của lesson UI Fundamentals

Chỉ dùng nguồn mở. Mỗi ảnh ghi nguồn, giấy phép và slide dự kiến dùng. Ảnh CC BY-SA phải ghi nguồn khi hiển thị trên slide.

| File | Nguồn | Giấy phép | Dùng cho |
|---|---|---|---|
| `laws-of-ux/hicks-law-plotted-data.svg` | Wikimedia Commons, "Hick's law plotted data.svg" | CC BY-SA 4.0 | Slide "Two laws you'll hear quoted wrongly" (Hick) |
| `layer-3-type/typography-line-terms.svg` | Wikimedia Commons, "Typography Line Terms.svg" | Public domain | Layer 3, line height và baseline |
| `layer-4-colour/wcag-contrast-ratio-thresholds.svg` | Wikimedia Commons, "WCAG contrast ratio thresholds.svg" | CC BY-SA 4.0 | Layer 4, "One rule and a tool" |
| `layer-4-colour/wcag-contrast-ratio-4.5.svg` | Wikimedia Commons, "WCAG contrast ratio 4.5.svg" | CC BY-SA 4.0 | Layer 4, ví dụ 4.5:1 |
| `layer-4-colour/wcag-web-safe-contrast-ratio.svg` | Wikimedia Commons, "WCAG web safe contrast ratio.svg" | CC BY-SA 4.0 | Layer 4, tham khảo thêm |
| `layer-5-components/govuk-*-focus.png` (4 file) | GOV.UK Design System, `src/get-started/focus-states/` | Chưa kiểm tra. Repo là MIT cho code, nội dung thường là OGL. Cần xác nhận trước khi đưa lên site | Layer 5, trạng thái focus của component |

## Chưa có (không tìm được nguồn mở phù hợp)

- Layer 1 và 2: Commons không có ảnh UX, đã tự dựng (xem bảng bên dưới).
- Poster Miller và poster Laws of UX: chưa xác nhận giấy phép. Jakob và Tesler đã tự dựng.
- Ảnh Kurosu và Kashimura: không có bản mở.
- Stimulus set, màn hình tracking giao đồ ăn, ảnh bìa: cần dựng riêng, không pull được.
- Cheat sheet cho practice: cần tự làm theo style `style-reference-schematic.png`.

## Ảnh tự dựng (schematic)

Đã chuyển sang line-art theo Design System (nét 2px, không tô màu, chỉ nhấn bằng `--ink` và một màu `--sienna`) ngày 2026-11-18. Sinh bằng `_generate-schematics.py` (chạy `python3 _generate-schematics.py .` trong thư mục này). Màu trong script là hex tạm (accent tím thay cho `--sienna`), cần đổi sang token khi dựng deck. Chưa có font Syne/Inter, nhãn dùng monospace.

| File | Dùng cho |
|---|---|
| `layer-1-space/proximity-24-vs-8.svg` | Compare Proximity (đổi đúng một biến: gap) |
| `layer-1-space/common-region-two-boundaries.svg` | Compare Common region |
| `layer-1-space/8pt-grid-overlay.svg` | Diagram The 8pt scale |
| `layer-2-hierarchy/four-levers.svg` | Diagram Four levers |
| `layer-2-hierarchy/two-firsts-vs-one-first.svg` | Compare Two firsts |
| `layer-2-hierarchy/f-pattern-scan-path.svg` | F-pattern (hình minh hoạ, không phải dữ liệu eye tracking) |
| `layer-2-hierarchy/von-restorff-emphasis-budget.svg` | Von Restorff, ngân sách nhấn mạnh |
| `layer-3-type/type-scale-three-sizes.svg` | Compare Three and two |
| `layer-4-colour/colour-roles.svg` | Diagram Roles, not palettes |
| `layer-4-colour/token-audit-template.svg` | Mẫu token audit cho practice |
| `layer-5-components/button-states-checklist.svg` | 8 trạng thái của component |
| `laws-of-ux/tesler-complexity-moves.svg` | Tesler's Law |
| `laws-of-ux/jakob-familiar-vs-moved.svg` | Jakob's Law |
| `cheat-sheets/ui-fundamentals-cheat-sheet.svg` | Cheat sheet cho mentee khi practice: 5 layer, câu hỏi, câu nói với dev, hai output. Tiếng Việt, thuật ngữ giữ tiếng Anh |

## Màn hình theo dõi đơn hàng (REAL, dựng trong Figma)

Nguồn: file Figma "UI Fundamentals - REAL screens" (trang "Tracking screen"), dựng bằng code, nội dung giả định. Mỗi trạng thái áp dụng cộng dồn một layer. Font Inter, màn hình 390 x 844.

| File | Dùng cho |
|---|---|
| `tracking-screen/tracking-0-original.png` | Bản gốc (mỗi layer đều có lỗi) |
| `tracking-screen/tracking-1-space.png` | Sau Layer 1, chỉ sửa khoảng cách |
| `tracking-screen/tracking-2-hierarchy.png` | Sau Layer 2, status lên đầu, bản đồ thu thành dải, một primary |
| `tracking-screen/tracking-3-type.png` | Sau Layer 3, ba cỡ chữ và hai weight |
| `tracking-screen/tracking-4-colour.png` | Sau Layer 4, role màu và contrast |
| `tracking-screen/tracking-5-component.png` | Sau Layer 5, nút cùng một kiểu |
| `tracking-screen/tracking-blur-after-layer-2.png` | Slide The blur test |
| `tracking-screen/tracking-desaturate-collapses.png` | Slide The desaturate test, hierarchy mất (bản Layer 1) |
| `tracking-screen/tracking-desaturate-survives.png` | Slide The desaturate test, hierarchy còn (bản Layer 5) |
| `*@2x.png` | Bản độ phân giải gấp đôi, mới có cho 4 ảnh (gốc, type, blur, desaturate collapses). Xuất nốt 5 ảnh còn lại từ Figma khi cần |

Chưa có: stimulus set, ảnh bìa, hai mẫu chữ cho slide contrast.

## Ảnh bìa

| File | Nguồn | Giấy phép | Ghi chú |
|---|---|---|---|
| `cover/pexels-4792351-original.jpg` | Pexels, ảnh 4792351 ("Faceless person demonstrating empty screen on smartphone") | Pexels License (dùng miễn phí, được chỉnh sửa, không cần ghi nguồn) | Ảnh gốc, chưa chỉnh |
| `cover/cover-phone-in-hand.jpg` | Ghép từ ảnh trên và `tracking-screen/tracking-0-original@2x.png` | Như trên | Màn hình theo dõi đơn hàng được ghép vào màn hình điện thoại, cắt theo khung bìa. Dùng trên slide bìa của deck |

## Ảnh thật, đợt 1 (2026-12-09)

Bậc: `công khai` = giấy phép mở, được commit và lên site. Ảnh chụp từ trang ví dụ của GOV.UK là ảnh render của component thật (HTML của chính design system), chụp bằng Chrome headless ở tỉ lệ 2x.

**Lưu ý GOV.UK:** nội dung site GOV.UK Design System dùng Open Government Licence v3.0 (ghi ở chân trang), nhưng logo vương miện và phông GDS Transport thường nằm ngoài giấy phép. Các ảnh dưới đây chỉ chụp phần component, không có logo. Phông GDS Transport vẫn hiện trong ảnh: **cần xác nhận trước khi đưa lên site công khai**. Hai ảnh pattern thẻ thanh toán lấy từ repo `alphagov/govuk-design-system` (MIT cho code, nội dung chưa kiểm riêng) và có logo các hãng thẻ.

| File | Nguồn | Giấy phép | Bậc | Slide dự kiến, câu hỏi chẩn đoán |
|---|---|---|---|---|
| `real-layer-1-space/govuk-radios-default.png` | design-system.service.gov.uk/components/radios/default | OGL v3.0 (xem lưu ý) | công khai, chờ xác nhận | Proximity / Common region: nhóm radio dùng khoảng cách và fieldset, không dùng đường kẻ. "Phần nào báo cho bạn đây là một nhóm?" |
| `real-layer-1-space/8pt-grid-sizes.png` | Ảnh Winnie gửi, nguồn gốc [to confirm] | [to confirm] | chờ xác nhận | Thang 8pt. Ảnh có hai ô cùng ghi 128 pt, không có 112 pt |
| `real-layer-1-space/figma-spacing-tokens.png` | Ảnh chụp variable Figma do Winnie gửi | [to confirm] | chờ xác nhận | Spacing token. `spacing-1,75` đang là 12, đúng theo quy tắc là 14 [to confirm] |
| `real-layer-1-space/figma-radius-tokens.png` | Ảnh chụp variable Figma do Winnie gửi | [to confirm] | chờ xác nhận | Radius token |
| `real-layer-4-colour/govuk-error-summary-default.png` | .../components/error-summary/default | OGL v3.0 | công khai, chờ xác nhận | Colour: lỗi có tiêu đề, chữ và viền, không chỉ màu. "Bỏ màu đi thì còn nhận ra lỗi không?" |
| `real-layer-4-colour/govuk-text-input-error.png` | .../components/text-input/error | OGL v3.0 | công khai, chờ xác nhận | Colour (desaturate test): ô lỗi có viền đậm và thông báo chữ |
| `real-layer-5-components/govuk-button-default.png` | .../components/button/default | OGL v3.0 | công khai, chờ xác nhận | Component: một button thật, hỏi "quyết định nào đã nằm sẵn trong nó" |
| `real-layer-5-components/govuk-date-input-default.png` | .../components/date-input/default | OGL v3.0 | công khai, chờ xác nhận | Component và Jakob's Law: ba ô riêng, không có bộ chọn lịch. Đối chiếu bài blog GOV.UK về `type="number"` (research mục 7) |
| `real-layer-5-components/govuk-date-input-error.png` | .../components/date-input/error | OGL v3.0 | công khai, chờ xác nhận | Hierarchy và Colour: thanh đỏ bên trái, nhãn, thông báo lỗi, ô |
| `real-layer-5-components/govuk-character-count-default.png` | .../components/character-count/default | OGL v3.0 | công khai, chờ xác nhận | Component: trạng thái ngoài default |
| `real-layer-5-components/govuk-enter-card-details.jpg` | github.com/alphagov/govuk-design-system, `src/patterns/payment-card-details/enter-card-details.jpg` | Repo MIT, nội dung chưa kiểm | công khai, chờ xác nhận | Layer 1: form thanh toán thật, nhóm theo nhãn và khoảng cách. Có logo các hãng thẻ |
| `real-layer-5-components/govuk-card-security-code.jpg` | cùng repo, `card-security-code.jpg` | như trên | công khai, chờ xác nhận | như trên |
| `real-context/wm-smartphone-use.jpg` | Wikimedia Commons, "Smartphone Use.jpg", tác giả Océanos y dados | CC0 | công khai | Bàn tay thật trên màn hình thật: dùng cho Frame hoặc Layer 5 (vùng chạm) |
| `real-context/wm-cellphone-unsplash.jpg` | Wikimedia Commons, "Cellphone (Unsplash).jpg", Rodion Kutsaev | CC0 | công khai | Ảnh người dùng điện thoại, dùng làm nền hoặc ảnh bìa phụ |
| `real-context/wm-hand-blank-screen.jpg` | Wikimedia Commons, "Hand holding smartphone with blank white screen.jpg", Santeri Viinamäki | CC BY-SA 4.0 (phải ghi nguồn trên slide) | công khai | Khung để ghép màn hình thật vào |

Đã tải rồi bỏ: hai ảnh chụp cả trang type scale và spacing của GOV.UK (dính banner cookie và logo vương miện). Thang chữ và spacing sẽ dựng lại thành diagram riêng từ số liệu trong `research/ui-fundamentals-research.md` mục 2 và 4. Ảnh "người ngồi ngoài nắng" của Commons là app camera, màn hình tối, không minh hoạ được độ chói.

### Còn thiếu sau đợt 1
- Layer 2 (Hierarchy) và Layer 3 (Type): chưa có ảnh thật. Cần màn hình tracking của app thật (bậc dạy trực tiếp, bạn tự chụp) và thang chữ của GOV.UK hoặc Carbon dựng thành diagram.
- Carbon, USWDS, Pexels: chưa lấy (cần tìm URL và kiểm giấy phép từng ảnh).
- Ảnh người dùng ngoài nắng thật sự (độ chói làm mất contrast): chưa có ảnh phù hợp.

## Diagram và system map (2026-12-09)

Dựng bằng skill `diagram-design`, skin mặc định (giống các diagram của bài UI Foundations: Figma). Nhãn tiếng Việt, thuật ngữ giữ tiếng Anh. Mỗi file qua `self_check.py` và `verify_geometry.py` (0 lỗi) và được xem lại bằng ảnh render. Số liệu lấy từ `research/ui-fundamentals-research.md`.

| File | Loại | Dùng cho | Nguồn số liệu |
|---|---|---|---|
| `diagrams/decision-stack.html` | Layer stack | Slide The Decision Stack: 5 layer, câu hỏi, nguyên tắc đứng sau (Layer 3 ghi rõ "không có luật, chỉ quy ước") | Lesson, research mục 4 |
| `diagrams/contrast-flowchart.html` | Flowchart | Layer 4, slide One rule and a tool: cây quyết định 3:1 hay 4,5:1, kèm số WebAIM 83,9% | WCAG 2.2 SC 1.4.3 và 1.4.11, WebAIM Million 2026 (research mục 5) |
| `diagrams/series-map.html` | Process | Slide Frame hoặc The one thing: vị trí bài trong chuỗi, hai output và đầu vào của task Figma đầu tiên | Lesson (Overview, Where it sits in the series) |

Chưa dựng: Tesler (ví dụ GOV.UK date input), anatomy và 8 trạng thái của một component thật, swimlane practice. Chưa đưa vào outline hay deck.

## Screenshot Grab (2026-12-11)

| File | Nguồn | Giấy phép | Dùng cho |
|---|---|---|---|
| `real-grab/delivery-options.png` | Screenshot app Grab do Winnie chụp, 23 Nov 2026, đã cắt | Giao diện của Grab, dùng minh hoạ khi dạy [to confirm] | Slide grab-space, grab-colour |
| `real-grab/order-confirmed.png` | Screenshot app Grab do Winnie chụp, 23 Nov 2026, đã cắt | Giao diện của Grab, dùng minh hoạ khi dạy [to confirm] | Slide grab-hierarchy |
| `real-grab/driver-arriving.png` | Screenshot app Grab do Winnie chụp, 23 Nov 2026, đã cắt | Giao diện của Grab, dùng minh hoạ khi dạy [to confirm] | Slide grab-hierarchy |
| `real-grab/order-summary.png` | Screenshot app Grab do Winnie chụp, 23 Nov 2026, đã cắt | Giao diện của Grab, dùng minh hoạ khi dạy [to confirm] | Slide grab-type |
| `real-grab/offers.png` | Screenshot app Grab do Winnie chụp, 23 Nov 2026, đã cắt | Giao diện của Grab, dùng minh hoạ khi dạy [to confirm] | Slide grab-colour |
| `real-grab/item-options.png` | Screenshot app Grab do Winnie chụp, 23 Nov 2026, đã cắt | Giao diện của Grab, dùng minh hoạ khi dạy [to confirm] | Slide grab-component |
