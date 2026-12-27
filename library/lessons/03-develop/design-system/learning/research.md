# Design System — desk research

*Ngày: 2026-12-01. Giai đoạn research: chưa viết lại lesson. Bản lesson và outline tiếng Anh cũ đã lưu ở `materials/_archive/*-pre-vi-rewrite-2026-12-01.md`. Nguồn được gom bởi bốn agent research (đọc trang gốc ở một số chỗ, phần còn lại là đoạn trích từ kết quả tìm kiếm). Chỗ nào chưa mở được trang gốc thì ghi `[to confirm]`. Mục 7 ở cuối file ghi kết quả kiểm chứng ngày 2026-12-01 và thay các `[to confirm]` về gói Figma ở mục 3 và 4.*

## 1. Bối cảnh đã chốt với Winnie

- Buổi 90 phút, có thực hành ngay trong buổi.
- Lesson phải tự đứng được. Một số học viên mạnh UI sẽ bỏ qua buổi UI Foundations, nên không được giả định học viên đã có variables và component.
- Học viên mang file Figma dự án của mình. Ai chưa có file thì dùng file mẫu của lớp.
- Gói Figma lẫn lộn, có người dùng Starter. Phần cần gói trả phí chỉ demo, phần thực hành phải chạy được trên Starter.
- Phần "design system trên Figma khác gì design system của developer" dừng ở mức khái niệm.
- Buổi sau (AI Prototype Development, lesson 1) cần học viên mang tới file Figma có tokens, component inventory và template, rồi export vào thư mục `design-system/` của project. Buổi đó nói rõ là không dạy lại kiến thức nền về design system.

## 2. Atomic Design

**Định nghĩa gốc.** Brad Frost chia giao diện thành năm cấp: atoms, molecules, organisms, templates, pages (bradfrost.com/blog/post/atomic-web-design). Trong sách, chương 2, ông nói rõ đây là một mental model, không phải quy trình tuyến tính. Không nên hiểu năm cấp là "bước 1 làm atoms, bước 2 làm molecules" (atomicdesign.bradfrost.com/chapter-2). Định nghĩa trong sách cũng mềm hơn trên blog: organism có thể chứa molecules, atoms và cả organisms khác.

**Vòng lặp.** Khi đặt mọi thứ vào page thật, mình quay lại sửa molecules, organisms và templates. Page là bài test cho cả hệ thống: page xấu nghĩa là hệ thống có vấn đề (Frost, cùng bài blog; designsystems.com `[to confirm]` câu chữ).

**Design tokens là tầng dưới atoms.** Frost gọi tokens là "subatomic particles". Một token như `color-brand-blue` chỉ có ý nghĩa khi được gắn vào một atom (bradfrost.com/blog/post/design-tokens-atomic-design; bradfrost.com/blog/post/extending-atomic-design). Ông cũng viết atomic design "không phải giáo điều cứng nhắc".

**Nhãn không quan trọng bằng thứ bậc.** Frost từng nói nhóm của ông không thật sự dùng các nhãn atoms, molecules trong công việc, nhưng chúng vẫn có ích như một mental model (trích lại qua qt.io, `[to confirm]` trên trang của Frost). Ở chỗ khác ông bảo vệ thứ bậc: "atoms, molecules, organisms" cho thấy cái nào chứa cái nào, còn "modules" hay "components" thì không (bradfrost.com/links/post/where-atomic-design-fell-short).

**Các hệ thống lớn thật sự đặt tên thế nào.**

| Hệ thống | Cách chia | Nguồn |
|---|---|---|
| Atlassian | Foundations, Components (nhóm theo chức năng: Forms and inputs, Navigation, Messaging…), Primitives | atlassian.design/components (đã mở) |
| GOV.UK | Styles, Components, Patterns. Pattern là luồng tác vụ, không phải phần tử UI | design-system.service.gov.uk (đã mở) |
| IBM Carbon | Elements (tokens màu, chữ, spacing), Components, Patterns | carbondesignsystem.com `[to confirm]` |
| Shopify Polaris | Chia theo bề mặt sản phẩm (App Home, extensions) | shopify.dev/docs/api/polaris |

Rút ra cho lesson: hiếm hệ thống nào dùng atoms, molecules làm tên thư mục. Phổ biến hơn là foundations (tokens), components, patterns. Vì vậy dạy atomic design như cách nghĩ để tách và lắp màn hình, còn tên page trong Figma có thể dùng Foundations, Components, Templates.

**Phê bình hay gặp.**
- Cả nhóm tranh luận mãi một thứ là molecule hay organism (Trent Walton về FutureLearn, `[to confirm]`).
- Có những phần tử luôn nằm giữa hai cấp, ví dụ icon button (Sparkbox, `[to confirm]`).
- Nhãn cứng dễ gây tranh cãi, nên đặt tên theo chức năng (qt.io).

**Lỗi hay gặp ở designer mới.**
- Dựng taxonomy trước khi có màn hình. Nên tách từ màn hình thật đã có.
- Làm theo năm cấp như một checklist tuần tự.
- Chia theo kích thước thay vì chức năng. Một card nhỏ vẫn có thể là organism nếu nó là một khu vực độc lập.
- Dừng ở atoms, bỏ qua tokens.
- Không đặt hệ thống vào page thật để kiểm tra.

**Ví von để dạy.** Frost dùng hoá học. LEGO dễ hình dung hơn ("mảnh ghép lắp vào nhau"), nhưng cần nói rõ chỗ ví von dừng lại: LEGO không có tokens và không có trạng thái (hover, disabled). MIT Edgerton có tài liệu dùng LEGO dạy nguyên tử và phân tử (edgerton.mit.edu, PDF).

**Đính chính (2026-12-01, đối chiếu trang gốc).** Carbon Core hiện ghi foundations, components, patterns, code (carbondesignsystem.com/getting-started/about-carbon), không phải "Elements". Frost phân molecule và organism theo độ phức tạp và việc tạo thành khu vực riêng (chương 2), không theo "chức năng thay vì kích thước". Câu "nhóm ông không dùng các nhãn này" chỉ là trích gián tiếp, đã bỏ khỏi lesson.

## 3. Setup design system trên Figma (cuối 2026)

**Đã xác nhận từ bảng giá và bảng so sánh gói của Figma** (figma.com/pricing, help.figma.com/hc/en-us/articles/360040328273):

| Tính năng | Starter | Professional | Organization | Enterprise |
|---|---|---|---|---|
| Số mode mỗi collection | không có | 10 | 20 | không giới hạn (extended collections) |
| Dev Mode | không có | có | có | có |
| Team library | không có | "Team-wide design libraries" | thư viện chia sẻ giữa các team | multi-brand |
| Library analytics | không | không | có | có |
| Check designs (tìm giá trị gõ tay, instance bị detach) | không | không | có (cũng có ở Government và Education K-12, theo trang help Check designs) | có |

Hệ quả cho buổi học:
- Không dựa vào publish library khi thực hành. Mọi thứ nằm trong một file.
- Không dùng Check designs. Học viên tự kiểm tra bằng tay hoặc dùng plugin miễn phí FigmaLint (Smashing Magazine, 6/2026 có nhắc).
- Dev Mode và publish library: Winnie demo trên tài khoản Pro.

**Cấu trúc file gợi ý cho học viên** (tổng hợp, phù hợp Starter):
- Một file, các page: Cover, Foundations (variables, text styles), Components, Templates, Pages.
- Variables chia hai collection: primitive (giá trị thô) và semantic (theo vai trò, alias về primitive). Buổi UI Foundations đã dạy đúng cách này.
- Component đặt tên có `/` để nhóm (`Button/Primary`), có variant property và boolean property.
- Mỗi component có một dòng mô tả: dùng khi nào, không dùng khi nào.

**Chưa xác nhận lúc viết mục này (kết quả kiểm chứng ở mục 7):**
- Starter có publish và dùng library được không (trang help liên quan trả về 404).
- Slots: Schema 2025 ghi early access. Một đoạn trích nói GA từ 6/2026, chưa có nguồn gốc.
- Đặt dấu `.` hoặc `_` trước tên component có còn ẩn nó khỏi publish không. Forum nói hai chiều.
- Trường code syntax của variables có ở gói Starter không.
- Extended collections, import và export variables đã ra chính thức chưa (Schema 2025 hẹn tháng 11/2025, chưa có trạng thái).

## 4. Design system trên Figma khác gì design system trong code

**Mỗi bên có gì.**
- Figma: components, variants, component properties, variables và modes, styles, auto layout, library.
- Code: thư viện component (React hoặc web components), props, CSS variables, trang tài liệu như Storybook, package có đánh số phiên bản. Ví dụ Carbon có Figma kit v11 và package `@carbon/react` (carbondesignsystem.com/designing/kits/figma, đã mở).

**Cái nào là nguồn chuẩn.** Nguồn không thống nhất. Quan điểm phổ biến là code mới là sản phẩm thật, còn Figma là bản mô hình của nó (`[to confirm]`, chưa có nguồn gốc cụ thể). Nathan Curtis (EightShapes) đề xuất hai bên cùng thống nhất "API" của component: cùng tên, cùng props, cùng giá trị mặc định (medium.com/eightshapes-llc, `[to confirm]`).

**Bảng đối chiếu** (kiến thức chung, dùng để dạy khái niệm):

| Figma | Code |
|---|---|
| Component | Component |
| Variant, component property | Prop |
| Variable | Design token, CSS custom property |
| Mode | Theme |
| Auto layout | Flexbox |
| Text style | Class hoặc token typography |

**Chỗ hai bên không khớp.** Đây là phần đáng dạy nhất vì nó cho designer biết cần vẽ thêm gì.
- Trạng thái: hover, focus, disabled trong Figma thường chỉ là variant để xem, trong code là trạng thái thật.
- Co giãn: frame Figma có kích thước cố định, code co giãn theo màn hình.
- Accessibility: thứ tự focus, vai trò ARIA, phím tắt không thấy được trên frame.
- Logic: submit xong thì sao, validate, loading.
- Nội dung thật: chữ dài, chữ bị cắt, nhiều ngôn ngữ.

**Các cầu nối (giới thiệu một câu, không hướng dẫn cài đặt).**
- Design tokens theo chuẩn DTCG: nhóm cộng đồng W3C ra bản ổn định đầu tiên (Format Module 2025.10) ngày 28/10/2025. Đây là báo cáo của nhóm cộng đồng, chưa phải chuẩn W3C (w3.org/community/design-tokens).
- Code syntax của variable: đặt tên code cho variable để Dev Mode hiện `--color-primary` thay vì tên trong Figma (help.figma.com, đoạn trích).
- Dev Mode: chế độ xem cho developer, có thông số và đoạn code.
- Code Connect: nối component Figma với component code thật (developers.figma.com/docs/code-connect, đã mở). Gói: tài liệu developer ghi Professional, Organization, Enterprise với Dev hoặc Full seat; trang help Code Connect ghi Professional, Education, Organization, Government, Enterprise (xác nhận ở mục 7).
- Tokens Studio và Style Dictionary: plugin và công cụ chuyển tokens thành file cho từng nền tảng.

**Designer làm gì để hai bên ít lệch.**
- Đặt tên variant và property giống tên prop (cùng tên lựa chọn, cùng mặc định).
- Vẽ đủ trạng thái: default, hover, focus, disabled, error, loading.
- Dùng variable, không gõ tay mã màu.
- Ghi chú hành vi (dùng khi nào, phím tắt, trạng thái rỗng và lỗi) ngay cạnh component.

**Ví dụ công khai để học viên xem cả hai bên:** Carbon Button (Figma kit, trang usage, package React), Polaris Button (polaris.shopify.com/components/actions/button), Material 3 Button `[to confirm]` link kit.

## 5. Design system giúp gì cho AI prototype

**Vì sao AI ra kết quả lệch.** Mỗi prompt bắt đầu lại từ đầu, nên AI tự chọn màu và khoảng cách. Khi có một bộ variables đã đặt tên, AI chỉ chọn trong danh sách đó (Smashing Magazine, 6/2026, "How to make your design system AI-ready"). Một case study ghi lại chuyện màu link lệch giữa hai component (#2563EB và #1D4ED8) cho tới khi AI được yêu cầu dùng `var(--color-link)` ở mọi nơi (clearly.design, `[to confirm]`). Giới hạn của bằng chứng: chỉ là chia sẻ của người làm nghề, chưa có nghiên cứu đo lường.

**AI đọc gì từ Figma qua MCP** (figma.com/blog/design-systems-ai-mcp):
- Variables và styles đang dùng, kể cả code syntax của variable.
- Components, styles, variables của frame đang chọn.
- Annotation về accessibility, tương tác, nội dung.
- Nếu có Code Connect: code thật của component. Không có thì AI chỉ có thông tin về style và tự viết code.
- Figma không nói rõ AI có đọc auto layout và mô tả component hay không. Đây là lời khuyên phổ biến nhưng `[to confirm]`.

**AI design tool trong Figma** (bài của uichemy, cập nhật 10/2026, `[to confirm]` với tài liệu của Figma):
- Muốn AI dùng đủ components và quy tắc thì cần đóng gói thành "kit". Kit cần Full seat trên gói trả phí.
- Không có kit thì chỉ lấy được màu và kiểu chữ từ library.
- Guidelines chỉ là gợi ý, AI không bắt buộc làm theo. Nhiều file guideline có thể mâu thuẫn nhau.

**Xuất design system ra dạng chữ cho AI coding tool.** Smashing khuyên viết spec bằng Markdown (spacing, màu, cách dùng component, những điều nên và không nên làm). Bản tối thiểu, tổng hợp từ các nguồn:
1. Danh sách token: tên, giá trị, vai trò.
2. Component inventory: mỗi component một dòng gồm variants, dùng khi nào, không dùng khi nào.
3. 10 đến 20 quy tắc dùng.
4. Quy tắc accessibility: cặp màu đạt tương phản, focus state, kích thước vùng chạm tối thiểu.
5. Một file mục lục ngắn để AI đọc trước.

Bản này khớp với thư mục `design-system/` và file `component-inventory.md` mà buổi AI Prototype dùng.

**Rủi ro.**
- File lộn xộn thì AI chép lại lỗi: instance bị detach, giá trị gõ tay, layer không tên.
- Tin kết quả quá sớm. Vẫn phải đối chiếu với quy tắc.
- Accessibility: chưa nguồn nào cho thấy output của AI tự đạt chuẩn. Cần kiểm tra.

## 6. Đề xuất cấu trúc buổi 90 phút (chờ Winnie duyệt)

Nguyên tắc: lý thuyết trước, thực hành ở cuối (slide activity đặt cuối deck). Checklist thực hành chính là checklist "file AI đọc được", nên phần AI đứng ngay trước thực hành.

| Thời gian | Phần | Nội dung |
|---|---|---|
| 0:00 đến 0:08 | Mở đầu | Cùng một nút xuất hiện ba kiểu trên ba màn hình. Học viên mở file của mình và tự đánh dấu: file đã có variables và component chưa |
| 0:08 đến 0:25 | Atomic Design | Năm cấp, tokens là tầng dưới atoms, không phải quy trình tuyến tính, các hệ thống lớn đặt tên thế nào. Bài tập nhanh 4 phút: tách một màn hình của mình thành các cấp |
| 0:25 đến 0:37 | Figma và code | Bảng đối chiếu, năm chỗ không khớp, các cầu nối (một câu mỗi cái), việc designer làm để hai bên ít lệch. Demo Dev Mode trên tài khoản Pro |
| 0:37 đến 0:47 | Design system cho AI | AI đọc được gì, file thế nào thì AI đọc tốt, bản chữ tối thiểu mang sang buổi sau |
| 0:47 đến 0:85 | Thực hành | Hai nhánh trên cùng một checklist. Nhánh A (file chưa có variables và component): tạo hai collection, dựng ba component từ màn hình của mình. Nhánh B (file đã có): sắp lại page, đặt tên khớp code, thêm đủ trạng thái và mô tả, tìm giá trị gõ tay bằng tay hoặc FigmaLint. Cả hai nhánh kết thúc bằng một template |
| 0:85 đến 0:90 | Kết | Homework: viết component inventory và danh sách token dạng chữ cho buổi AI Prototype |

**Câu hỏi còn mở cho Winnie:**
1. Có muốn giữ năm case study cũ (Airbnb, Polaris, Carbon, Atlassian, Spotify) không, hay rút còn một ví dụ xem cả hai bên (Carbon Button)?
2. File mẫu cho học viên chưa có file: dùng lại file mẫu của buổi UI Foundations, hay làm file mới?
3. Homework viết bản chữ (component inventory, token list) ở buổi này, hay để buổi AI Prototype làm như hiện tại?

## 7. Kiểm chứng ba phần Setup, Figma và code, AI (2026-12-01)

Mở trang gốc trong trình duyệt. Sáu chỗ cần sửa dưới đây đã được sửa trên deck, outline và lesson trong cùng ngày.

### Cần sửa

| # | Slide | Đang ghi | Nguồn gốc cho thấy |
|---|---|---|---|
| 1 | Bốn loại property | variant, boolean, text, instance swap | Có loại thứ năm là slot property, mọi gói (help.figma.com/hc/en-us/articles/5579474826519) |
| 2 | AI tự chọn giá trị (notes) | Case study trên clearly.design; lỗi chỉ hết khi AI được yêu cầu dùng `var(--color-link)` | Không có trong bài clearly.design. Nguồn thật: Hardik Pandya, "Expose Your Design System to LLMs", 3/3/2026 (hardik.substack.com/p/expose-your-design-system-to-llms). Cách xử lý: spec file, token, script quét giá trị gõ tay |
| 3 | AI đọc gì (notes) | Figma chưa nói rõ AI có đọc auto layout | Tài liệu developer khuyên: components, Code Connect, variables, tên layer rõ, auto layout, annotations, dev resources (developers.figma.com/docs/figma-mcp-server/structure-figma-file). Mô tả component không được nhắc |
| 4 | AI đọc gì (notes) | Kit cần library đóng gói mới dùng đủ components | Make kit gồm npm package (code), variables và styles từ library đã publish, guidelines. Tạo kit: Professional, Education (không K-12), Organization, Government, Enterprise (articles/39241689698839). Một trang khác (35946832653975) liệt kê cả Starter cho việc dùng package, hai trang chưa khớp |
| 5 | Checklist file AI đọc được | Bảy mục, không có auto layout | Figma khuyên dùng auto layout (cùng trang mục 3) |
| 6 | Tên và mô tả component (notes) | Dấu chấm đầu tên để ẩn, chưa chắc ổn định | Trang publish library hướng dẫn "Hide when publishing" (articles/360025508373) |

### Đã xác nhận, bỏ được `[to confirm]`

- Starter không publish được library, không có variable modes, Dev Mode hay Code Connect (bảng gói, articles/360040328273; articles/360025508373).
- Code Connect: Professional, Education, Organization, Government, Enterprise, cần Full hoặc Dev seat; Professional một library và một framework đang hoạt động (articles/23920389749655).
- Figma MCP trên Starter: View hoặc Collab seat tối đa 20 lượt đọc mỗi tháng (developers.figma.com/docs/figma-mcp-server/rate-limits-access).
- Check designs: Organization, Enterprise, Government, Education K-12 (articles/39592284074263).
- Variables có alias; code syntax đặt được cho Web, Android, iOS và hiện trong Dev Mode (articles/15145852043927).
- DTCG Format Module 2025.10: Final Community Group Report 28/10/2025, không phải chuẩn W3C (designtokens.org/tr/2025.10/format).
- Figma blog về MCP (6/8/2025): components, styles, variables, code syntax, Code Connect, annotations.
- Smashing Magazine (3/6/2026): spec file, bộ variables đóng, FigmaLint miễn phí.

### Chưa kiểm

Bảng đối chiếu Figma và code (kiến thức chung), nhận định "nhiều team xem code là sản phẩm thật", thao tác thật trong Figma, plugin FigmaLint.
