# Slide Deck Outline: UI Fundamentals

> **Source of truth:** `ui-fundamentals-lesson.md`
> All content changes (activities, concepts, examples, timing) must be made there first, then reflected here.
> This file contains only slide-specific concerns: layout types, visual hints, kickers, structure, and speaker notes.

> **How to use this file**
> This outline is ready to hand to your own AI tool or process to generate the slide deck; the build prompt isn't included here.
> Speaker notes are written as short bullets, not prose: they're meant to be glanced at while teaching, not read.

---

## Session metadata

| Field | Value |
|---|---|
| Session title | UI Fundamentals |
| Session subtitle | Judging design decisions you didn't make |
| Instructor | Winnie Nguyen |
| Program | Private training. Follows Information Architecture Basics, precedes UI Foundations: Building in Figma |
| Level | Junior |
| Year | 2026 |
| Previous session | Information Architecture Basics. Output: sitemap and process map |
| Next session | UI Foundations: Building in Figma. Builds the chosen concept |
| Running example | Food delivery, order tracking screen. Same case as the senior track: four stages, actual job at waiting-for-delivery |
| Cover photo | A hand holding a phone showing a delivery tracking screen, seen slightly from behind. The viewer can tell something is being judged, not admired |
| Style reference | `../assets/style-reference-schematic.png` |

---

## Visual language

**This is a lesson about seeing. The deck has to be seen, not read.** A student who can recite "proximity means near equals related" and cannot spot a grouping failure has learned a sentence, not a skill. So almost every principle in this deck is shown as a specimen, and the words on the slide are labels for what the eye is already doing.

### Two registers, and the switch between them means something

**SCHEMATIC.** Abstracted UI: grey bars for text, geometric shapes for controls, no real words, no photography. This is the register for teaching a mechanism. Its whole value is that it removes content as a variable, so nobody can be distracted by whether the copy is good or the photo is nice. Only structure is left, and structure is what the five layers are about. Style reference: `../assets/style-reference-schematic.png`.

**REAL.** Fully rendered screens with real type, real colour, real images. This is the register for the tracking screen and the reveal. It is used wherever *attractiveness itself* is the subject, because a grey-bar wireframe cannot fool anybody and the whole reveal depends on students having been fooled.

**The rule: schematic teaches the mechanism, real shows what fools you.** Each layer runs schematic first, then real. Never mix the two registers inside one slide.

### Schematic drawing kit

| Element | How to draw it |
|---|---|
| Body text | Short horizontal strokes, `--ink-ghost`, 2px, round caps. Never real words. Vary length to imply content |
| Heading text | A thicker stroke (4px), `--ink-muted`, shorter than body runs |
| Primary button | The one filled element in a specimen: `--ink` fill, rounded rect |
| Secondary button | Outlined rounded rect, 2px `--ink-muted` |
| Input field | Outlined rounded rect, taller than a button, empty |
| Radio / checkbox | Circle outline. Selected = a small `--ink` dot inside |
| Image or map | Outlined rect, no fill. No icon inside, no mountain glyph |
| Specimen frame | 2px `--ink` hairline, corners rounded with `--radius-lg` like every Design System card, generous internal padding |
| Annotation | `--sienna` arrows, brackets and measurement rules: the only colour in a specimen |
| Measurement labels | `--font-mono`, at least 18px, `--sienna` |

**Line-art rule (Design System).** Specimens follow the Design System illustration rule: 2px strokes, no fill, no gradient. The only exception is emphasis, which is an `--ink` filled shape, and the only colour is the one `--sienna` accent used for annotation. Colour appears elsewhere only in the REAL register and on the role chips of the "Roles, not palettes" slide, where colour is the subject.

### Rules for every specimen slide

1. **The frame separates specimen from slide.** Anything inside a hairline frame is a UI being examined. Anything outside it is the deck talking. Never let slide chrome bleed into a specimen.
2. **One accent, pointing at one thing.** `--sienna` annotates the element under discussion and nothing else; emphasis inside a specimen is an `--ink` fill. If two things are purple, the slide is making two arguments and should be two slides.
3. **No red X, no green tick, no "bad" and "good" labels.** Mark what is under discussion and let the student judge. The moment the slide grades the screen, it has done the work the student was supposed to do.
4. **COMPARE slides change exactly one variable.** Same content, same layout, one decision different. Two screens that differ in five ways teach taste. Two that differ in one teach a principle.
5. **Label comparisons in `--font-mono`, neutrally.** "24px" and "18px", not "wrong" and "right".
6. **Measurement is drawn, not described.** If the slide claims a gap is 24, the 24 is on the slide with a bracket. This is the habit that converts a junior's "I think" into "it's 3.9 and it needs 4.5".

### Asset production note

Less work than it looks. The schematic kit is one Figma component set reused across every diagram. The REAL register is one tracking screen built once in its broken state, plus five corrected variants and two effect versions (blurred, desaturated).

---

## Slide structure

> **89-minute version, 61 slides.**
> Arc: Open → The Frame → Layers 1 to 4 → The Reveal → Layer 5 → Close → Homework.
> Five teaching layers, each running the same four-beat pattern: the question it answers, the principle (schematic), the worked example (real), the sentence you say to a dev. That repetition is deliberate and should not be varied for interest.
> **The reveal sits at slide 45, not slide 4.** The Aesthetic-Usability Effect only works if students have already been caught by it in the opening. Do not move it earlier.
> **The tracking screen appears in every layer**, each time with all previous layers already corrected. By Layer 5 the students have watched one screen repaired in front of them. That cumulative build is the deck's spine and is also what proves the reading-order claim visually.
> Most slides show something; text-only slides are the exception.
> **Pacing:** 61 slides across 89 minutes of teaching, so roughly 1.5 minutes each. That is faster than a text deck and it should be. A specimen slide is looked at, not read, and several are questions answered in fifteen seconds. The slides that need to breathe are the map problem, the blur test, the Kurosu finding and the closing six-state progression; take time on those and move briskly through the rest.
> Every slide lists on-slide content separately from speaker notes; keep the two from merging back together when building the deck.

---

> **Sync note, 2026-12-13.** Layer 4 rebuilt (colour basics for UI, combinations, palette, proportion, not-only-colour): 13 slides, 20 minutes. Following the deck, the discussions "Đang chờ đồ ăn" and "Chữ xám nhạt" and "Dev sentence 04" are removed. Previous version: `_archive/ui-fundamentals-slide-outline-pre-colour-2026-12-13.md`.

## 1. Open

---

### COVER
- Year: 2026
- Day label: After Information Architecture
- Title: UI\n*Fundamentals*
- Subtitle: Để lần tới có ai hỏi “sao em làm vậy?”, bạn trả lời được.
- Author: Winnie Nguyen
- Right panel photo: A hand holding a phone at a slight angle, delivery tracking screen visible. Judged, not admired.
- Speaker notes:
  - Hôm nay mình không dạy cách làm màn hình đẹp hơn. Mình dạy cách nhìn một màn hình theo một thứ tự cố định, để bạn nói được nó đúng hay sai ở chỗ nào, và vì sao.
  - Vì sao cần điều này? Công cụ AI bây giờ cho ra màn hình trông ổn chỉ trong vài giây. Việc làm ra đã rẻ, còn việc đánh giá thì vẫn tốn công. Người nào đánh giá được bằng lý do cụ thể sẽ có giá trị hơn người chỉ làm ra được.
  - Buổi này có bốn phần chính:
  - Một khung năm layer để nhìn màn hình: nhóm, hierarchy, chữ, màu, component
  - Mỗi layer kết thúc bằng một câu bạn nói được với developer
  - Một phần reveal giải thích vì sao ta hay tin “đẹp là dễ dùng”
  - Practice: chạy năm layer lên chính concept bạn vẽ
  - Phụ đề của bài sẽ được giải thích ở cuối buổi. Màn hình trên ảnh bìa là màn hình theo dõi đơn hàng, và mình sẽ quay lại đúng màn hình này ở mọi layer.
  - Ảnh bìa: ảnh bàn tay cầm điện thoại từ Pexels (Pexels License), ghép màn hình theo dõi đơn hàng của bài vào.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Bài này có dạy cách dùng công cụ AI để thiết kế không?” Không. Bài này dạy tiêu chí đánh giá, và tiêu chí đó dùng được dù màn hình do bạn, đồng nghiệp hay AI làm ra.
- 🎨 Visual hint: REAL. Photograph, warm light, slightly overhead. The screen readable enough to identify as a tracking screen, not readable enough to evaluate.

---

---

---

## 2. The Frame

---

### DIAGRAM · Two gulfs
- Kicker: The frame
- Title: Hai khoảng cách của Norman
- Sub-line: Có ba phương án trước mặt, bạn chọn cái nào?
- On-slide: LEFT **Gulf of Execution** wanting → doing. RIGHT **Gulf of Evaluation** seeing → understanding
- Speaker notes:
  - Mình thường chọn concept theo cảm giác.
  - Chuyện này ngày càng dễ xảy ra, và lý do nằm ở hai khoảng cách mà Don Norman mô tả trong sách The Design of Everyday Things.
  - Ý gốc là về cách người dùng tương tác với hệ thống, mình áp ngược lại cho designer.
  - **Gulf of Execution**
    - Là khoảng cách giữa điều bạn muốn làm và việc làm được nó. Ngày trước, muốn có một màn hình phải biết dùng công cụ vẽ, mất nhiều giờ, và tay nghề quyết định chất lượng. Vì vậy một junior khó làm ra sản phẩm giống senior.
    - Bây giờ khoảng cách này gần như bằng không: một câu lệnh đã đủ ra màn hình có spacing đều và màu hợp lý.
  - **Gulf of Evaluation**
    - Là khoảng cách giữa điều màn hình hiển thị và việc hiểu nó có đúng không. Ví dụ khi nhìn ba phương án và phải quyết định cái nào đúng, vì sao.
    - Khoảng cách này chưa ai thu hẹp giúp mình. Công cụ làm ra nhanh hơn không làm bạn đánh giá giỏi hơn. Ngược lại, khi mọi phương án đều trông ổn, việc phân biệt chúng còn khó hơn trước.
    - Ý cần nhớ: nút thắt của công việc đã chuyển từ làm ra sang đánh giá.
- Ví dụ: bản nháp (designer nhận ba phương án màn hình thanh toán trong năm phút, rồi mất cả buổi chiều vẫn chưa nói được vì sao chọn cái nào. Thời gian làm ra gần bằng không, thời gian đánh giá thì không giảm.)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SCHEMATIC. Two identical gap diagrams side by side: a figure glyph on one bank, a screen glyph on the other, the gap drawn as a measured span. LEFT span almost closed, annotated in `--sienna`. RIGHT span at full original width, same annotation style, unchanged. The two spans must be visibly the same drawing so the difference reads as width alone.

---

### STATEMENT · Where the value went
- Kicker: The consequence
- Title: Ai cũng làm ra được một màn hình. Người ta cần bạn biết nó đã ổn chưa.
- On-slide: nothing
- Speaker notes:
  - Làm ra thì đã dễ, còn đánh giá thì chưa. Từ đó có một hệ quả.
  - Trước đây làm ra màn hình là thứ ít có người làm được, nên người ta trả tiền cho việc đó.
  - Bây giờ nó không còn khan hiếm nữa. Thứ còn khan hiếm là người đánh giá được: nhìn một màn hình và nói đúng chỗ sai, đúng lý do.
  - Nghề designer không biến mất. Phần việc làm ra vẫn còn, có điều nó không còn là chỗ tạo ra khác biệt giữa người này với người khác. Khác biệt nằm ở chất lượng của quyết định.
  - Một cách hình dung: trước đây một người cầm bút vẽ nhanh là người có lợi thế. Bây giờ ai cũng có bút nhanh, lợi thế chuyển sang người biết nên vẽ gì và vẽ như vậy có đúng không.
  - Đánh giá cần những tiêu chí gọi được tên. Phần còn lại của buổi là các tiêu chí đó.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Deliberately blank. The only fully empty slide in the deck, and it should feel like it. No specimen, no diagram, no accent.

---

### STATEMENT · The dev thread
- Kicker: How you'll know it worked
- Title: Every layer today ends\nin a sentence you could\nsay to a *developer.*
- On-slide: Not a rationale. A sentence.
- Speaker notes:
  - Vì sao lại là developer? Vì khi đọc lý do của bạn, họ không bị cảm giác thiết kế chi phối. Họ cần biết nên làm gì và vì sao, và họ sẽ hỏi lại nếu lý do mơ hồ. Lý do đứng vững trước câu hỏi của developer thì thường cũng đứng vững trước stakeholder.
  - Nhiều junior designer thua những cuộc tranh luận mình đúng, vì thứ duy nhất họ có trong tay là “trông đẹp hơn”. Câu nói với developer dùng ràng buộc và chi phí thay cho cảm giác.
  - Ví dụ: developer hỏi “sao spacing này là 24 mà không phải 20?”. Designer trả lời “nhìn thoáng hơn” thì cuộc nói chuyện dừng ở đó, vì developer không có gì để kiểm.
  > khi phải bảo vệ một quyết định, câu trả lời của bạn có bỏ được chữ “trông” không?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Developer của em không hỏi gì cả thì sao?” Vẫn dùng được. Câu này còn dùng để nói với chính mình: nếu không viết được câu đó, bạn chưa hiểu quyết định của mình.
- 🎨 Visual hint: SCHEMATIC. A small empty speech bubble in `--sienna` outline, sized for one short sentence, pointing at a schematic screen fragment. The bubble stays empty here; it gets filled five times later in the deck. Reuse this exact bubble on every dev sentence slide.

---

### DIAGRAM · The Decision Stack
- Kicker: The instrument
- Title: Năm layer
- Sub-line: Nhìn một màn hình theo đúng thứ tự mắt đọc nó.
- On-slide: **01 · Space** what belongs with what · **02 · Hierarchy** what gets read first · **03 · Type** how it stays readable · **04 · Colour** what's the one thing to do · **05 · Component** why does this exist
- Speaker notes:
  - Năm layer, mỗi layer là một câu hỏi:
  - Space: cái nào thuộc cùng nhóm với cái nào?
  - Hierarchy: cái gì được đọc đầu tiên?
  - Type: thứ tự đọc có còn đọc được khi thể hiện bằng chữ không?
  - Colour: việc duy nhất cần làm ở đây là gì?
  - Component: vì sao nó tồn tại, và khi nào không nên dùng?
  - Thứ tự này có lý do. Mắt nhận ra nhóm trước, rồi hierarchy, rồi chữ, rồi màu accent, và component là thứ nhận ra cuối cùng.
  - Thứ tự này cũng đi từ quyết định về cấu trúc đến quyết định cục bộ. Nếu bạn sửa màu trước khi sửa nhóm, bạn đang chữa triệu chứng.
  - Cách dùng: chạy từ layer 1 xuống, dừng ở layer đầu tiên không ổn. Đừng nhảy cóc, vì lỗi ở layer trên thường làm layer dưới trông sai dù nó không sai.
  - Hôm nay mình dùng công cụ này cho ba thứ: một màn hình bạn không làm, concept của chính bạn, và một component trong thư viện.
  > màn hình gần nhất bạn thấy “rối”, lỗi nằm ở layer nào?
- Ví dụ: bản nháp (một màn hình danh sách đơn hàng bị chê là “rối” và được sửa bằng cách đổi màu, trong khi lỗi thật nằm ở việc nhóm. Sửa màu không làm nó bớt rối, và người sửa kết luận là “gu của khách khó”.)
- Câu hỏi hay gặp: “Sao không có layer về animation hay nội dung chữ?” Năm layer này là phần nền để đánh giá layout tĩnh. Animation và copywriting cần buổi riêng, và dùng được cùng cách nghĩ.
- 🎨 Visual hint: SCHEMATIC. One schematic screen shown exploded into five stacked transparent planes, each plane isolating what that layer governs: plane 1 only the gaps, plane 2 only the size and weight differences, plane 3 only the type runs, plane 4 only the filled shapes, plane 5 only the component outlines. Numbered down the side in `--font-mono`. This is the deck's key image; it returns as a small locator on every layer divider. Có sẵn bản diagram `assets/diagrams/decision-stack.html` (layer stack: câu hỏi và nguyên tắc đứng sau từng layer, Layer 3 ghi "không có luật, chỉ quy ước") để dùng khi gọi tên năm layer, sau hình năm mặt phẳng.

---

## 3. Layer 1 · Space and Layout

---

### SECTION DIVIDER · Layer 1
- Kicker: Layer 01
- Title: Space
- On-slide: Cái gì thuộc cùng nhóm?
- Speaker notes:
  - Đây là layer đầu tiên trong thứ tự đọc.
  - Layer 1 hỏi: trong các thứ đang có trên màn hình, cái nào thuộc cùng nhóm với cái nào.
  - Phần lớn lỗi trên màn hình của junior nằm ở layer này. Nhưng ít ai chẩn đoán đúng, vì lỗi nhóm thường được cảm nhận chung chung là “màn hình trông rối” hoặc “thiếu cân đối”.
  - Người ta đi sửa màu, sửa font, trong khi thứ cần sửa là spacing.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SCHEMATIC. The five-plane stack from the previous slide, small, upper right, with plane 1 in `--sienna` and the rest ghosted. Same locator treatment on all five dividers.

---

### COMPARE · Proximity
- Kicker: The principle
- Title: Proximity
- Sub-line: Chưa đọc chữ nào, mắt đã chia nhóm xong.
- On-slide: Two specimens. Identical elements. Only the gaps differ. Mono labels: **8 / 8 / 8** and **8 / 24 / 8**
- Speaker notes:
  - Layer 1 hỏi: cái nào thuộc cùng nhóm với cái nào. Spacing tự nó đã chia nhóm.
  - Đây là nguyên lý proximity trong Gestalt: những thứ gần nhau được mắt đọc là liên quan.
  - **Bên trái**
    - Sáu element, mọi spacing đều là 8. Mắt đọc thành một danh sách sáu mục ngang hàng.
  - **Bên phải**
    - Cùng sáu element, chỉ khác một chỗ spacing: giữa mục ba và mục bốn là 24.
    - Mắt lập tức đọc thành hai nhóm ba mục. Không có chữ nào đổi, không có divider nào thêm.
    - Vì sao điều này quan trọng? Mắt nhóm các thứ gần nhau trước khi mình kịp chú ý có ý thức.
    - Dù bạn có chủ ý hay không, spacing vẫn đang báo cho người dùng một điều gì đó. Đặt tuỳ tiện thì thông tin báo đi cũng tuỳ tiện.
    - Về nguồn: Palmer (1992) cho thấy các element trong cùng vùng có biên được nhìn như một nhóm. Bài về proximity của NN/g (2020) là nguyên lý kèm ví dụ, chưa có số đo riêng cho spacing. Vì vậy mình không nêu con số nào ở layer này, như “giảm lỗi 20%”.
  > trên màn hình của bạn, bạn thấy mấy nhóm, và có đúng số nhóm bạn định làm không?
- Ví dụ: bản nháp (màn hình thanh toán có “Tổng tiền” nằm cách đều mọi dòng, nên người dùng không thấy ngay tổng. Chỉ cần tăng spacing phía trên dòng tổng, nó đã tách thành một nhóm riêng.)
- Câu hỏi hay gặp: “Vậy spacing giữa các nhóm phải lớn hơn bao nhiêu?” Quy tắc thực hành: spacing giữa nhóm lớn hơn spacing trong nhóm đủ để mắt thấy rõ. Trong ví dụ này là gấp ba, 24 so với 8. Con số chính xác thì mỗi team tự chọn trên scale của mình.
- 🎨 Visual hint: SCHEMATIC, side by side in matched frames. Six identical grey bars in each. LEFT evenly spaced. RIGHT with one 24px gap in the middle. The gaps themselves annotated with `--sienna` measurement brackets. Nothing else differs, including bar lengths. Sau hai specimen, một ảnh thật: form thẻ thanh toán của GOV.UK (`assets/real-layer-5-components/govuk-enter-card-details.jpg`), hỏi "cái gì báo cho bạn đây là một nhóm?" trước khi gọi tên nguyên lý. Giấy phép đang chờ xác nhận (xem `assets/SOURCES.md`).

---

### COMPARE · Common region
- Kicker: The principle
- Title: Common region
- Sub-line: Chỉ thêm một border là nhóm đã đổi.
- On-slide: Two specimens. LEFT: two bars close together, two far. RIGHT: the far pair enclosed in one card, the close pair split across a card edge
- Speaker notes:
  - Spacing đã chia nhóm. Còn một tín hiệu nữa là border.
  - Trong Gestalt đây là common region: những thứ nằm trong cùng một vùng có biên được đọc là một nhóm.
  - **Không có border**
    - Mục nào đi cùng mục nào? Ở đây mắt nhóm theo spacing.
    - Hai button nằm sát nhau nhất được đọc thành một cặp, dù hai button đó thuộc hai phần khác nhau.
  - **Thêm hai border**
    - Câu trả lời đảo chiều chỉ vì có thêm border.
    - Hai mục cách xa nhau nhưng nằm trong cùng một card được đọc là liên quan hơn hai mục gần nhau nhưng nằm hai bên mép card.
    - Nghĩa là border thắng spacing khi hai tín hiệu mâu thuẫn.
    - Lỗi hay gặp mà luật này giải thích: designer thêm divider hoặc border khi vấn đề thật nằm ở spacing.
    - Border có tác dụng mạnh. Dùng nó để vá spacing thì mình có hai tín hiệu nhóm cùng lúc, và chúng cãi nhau.
    - Cách kiểm: tự hỏi “nếu bỏ divider này đi thì nhóm có còn rõ không?”. Nếu còn rõ, divider thừa. Nếu mất nhóm, vấn đề nằm ở spacing.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SCHEMATIC. Same bars in both frames, same positions. RIGHT adds one hairline card boundary in `--sienna`. The point is that only the boundary was added and the reading changed completely.

---

### COMPARE · Order list lines
- Kicker: Ví dụ
- Title: Divider không tạo nhóm
- Sub-line: Cùng ba đơn hàng, ba cách trình bày.
- On-slide: Ba khung, hiện theo click, mỗi khung ba đơn hàng (mã đơn, món, giá và trạng thái): "Các dòng cách đều", "Thêm divider mọi dòng", "Chỉnh spacing giữa các nhóm"
- Speaker notes:
  - Ví dụ: một designer muốn danh sách đơn hàng “gọn” hơn. Mỗi đơn có ba dòng.
  - **Các dòng cách đều**
    - Chín dòng cách nhau như nhau. Mắt không biết một đơn bắt đầu và kết thúc ở đâu.
  - **Thêm divider mọi dòng**
    - Trông có vẻ ngăn nắp hơn, nhưng danh sách vẫn rối. Divider làm mọi dòng ngang hàng nhau hơn, không nhóm được gì.
  - **Chỉnh spacing giữa các nhóm**
    - Bỏ hết divider, thu spacing trong một đơn và nới spacing giữa các đơn. Ba đơn hiện ra ngay, không đổi chữ nào.
  > ở đây có mấy đơn hàng?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: ba khung bằng nhau, cùng nội dung, không chữ đậm; chỉ khác divider và spacing.

---

### IMAGE · Real card form
- Kicker: A real example
- Title: Nhóm trong form thật
- Sub-line: Chưa đọc chữ, bạn chỉ ra được mấy nhóm?
- On-slide: A real card-details form from a public design system. Caption with source and licence.
- Speaker notes:
  - Hai nguyên tắc vừa rồi, spacing và border, cùng xuất hiện trong một form thật. Đây là form nhập thẻ của GOV.UK Design System. Trước khi đọc chữ, bạn thử chỉ ra từng nhóm.
  - Cách đọc, theo thứ tự:
  - Spacing giữa label và input nhỏ hơn spacing giữa hai trường, nên label thuộc về ô nằm ngay dưới nó
  - Các trường liên quan, như tháng và năm hết hạn, nằm sát nhau và tạo thành một nhóm
  - Các nhóm cách nhau xa hơn, nên mắt thấy được ranh giới giữa “thông tin thẻ” và “ngày hết hạn”
  - Thêm một ý: NN/g (2013) mô tả một form dài được chia thành các nhóm nhỏ, label thẳng hàng, là dễ điền hơn. Đó là so sánh định tính trên form dựng lại, không có tỉ lệ hoàn thành hay thời gian, nên mình không trích số liệu từ đó.
  - Về nguồn ảnh: logo và font của GOV.UK có điều kiện sử dụng riêng, đang chờ xác nhận [to confirm]. Phần layout thì thuộc giấy phép OGL v3.0.
  > nếu bỏ hết chữ, form của bạn còn đọc ra được các nhóm không?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Form này nhìn đơn giản quá, có phải vì nó là app chính phủ không?” Đơn giản là kết quả của các quyết định có chủ ý. Trên form này, Layer 1 được làm rất kỹ.
- 🎨 Visual hint: REAL. The form at about 900px wide, left; a short caption on the right with source (design-system.service.gov.uk), licence OGL v3.0, and the note that the logo and font are awaiting licence confirmation. No annotation on the image.

---

### DIAGRAM · The 8pt scale
- Kicker: The rule
- Title: Spacing scale 8
- Sub-line: 24 hay 25? Có scale thì khỏi phải cãi.
- On-slide: 8 · 16 · 24 · 32 · 40 · 48
- Speaker notes:
  - Layer 1 cần một scale để spacing không còn tuỳ cảm giác. Đây là scale đó: mọi spacing là bội số của 8.
  - Luật này hữu ích vì nó biến một câu hỏi có vô số đáp án thành câu hỏi chỉ có vài đáp án. “24 hay 25?” không còn là chuyện mỗi người một ý.
  - Và vì vậy nó cũng không còn là chuyện để tranh luận với developer.
  - Vì sao lại là 8? Lý do thường được nêu: 8 chia đôi được nhiều lần (4, 2, 1) nên giữ số nguyên khi co giãn trên các mật độ màn hình khác nhau, và các bội 16, 24, 32 đủ để tạo mức chênh nhìn thấy được.
  - Đây là lý do thực hành, không phải định luật.
  - Số 8 là quy ước, không phải luật chung.
  - Cụ thể, mỗi hệ thống dùng một scale:
  - Android dùng grid 8dp cho layout, component và spacing, và grid 4dp cho phần nhỏ như icon và chữ
  - IBM Carbon dùng token scale 2, 4, 8, 12, 16, 24, 32, 40, 48 và các bước lớn hơn
  - GOV.UK không dùng 8: họ dùng bước 5px (0, 5, 10, 15, 20, 25, 30, 40, 50, 60)
  - Trên slide, spacing 25 nằm lệch khỏi các vạch chia, và chính các vạch chia chỉ ra điều đó. Hình vẽ phóng 3 lần.
  > màn hình của bạn có bao nhiêu giá trị gap khác nhau, và giá trị nào không nằm trên scale?
- Ví dụ: bản nháp (một màn hình có các gap 12, 20, 25 và 30. Sau khi đưa về 8, 16, 24 và 32 thì hết chỗ để cãi với developer, code cũng gọn hơn vì chỉ còn bốn giá trị.)
- Câu hỏi hay gặp: “Em dùng 10 và 20 quen rồi, có phải đổi không?” Không bắt buộc. Scale 10 hoặc 5 vẫn là scale. Vấn đề chỉ xuất hiện khi không có scale nào cả.
- 🎨 Visual hint: SCHEMATIC. A schematic screen with a `--sienna` measurement rule running down its left edge, every gap bracketed and labelled in mono. One gap deliberately at 25 and labelled 25, sitting visibly off the rule's tick marks. Do not mark it wrong; the tick marks do that.

---

### IMAGE · 8 point sizes
- Kicker: Ví dụ
- Title: Scale 8 point
- Sub-line: Mỗi bước lớn hơn bước trước một đơn vị đều đặn.
- On-slide: Dãy hình vuông từ 4 pt đến 128 pt (`assets/real-layer-1-space/8pt-grid-sizes.png`)
- Speaker notes:
  - Cùng một scale, nhìn bằng kích thước thật của từng bước: từ 4 pt đến 128 pt.
  - Ở đầu scale, các bước nhỏ khác nhau rất rõ. Càng lên cao, một bước 8 pt càng khó nhìn ra, nên ở spacing lớn thường nhảy cách bước.
  - 4 pt là bước nửa, dành cho chi tiết nhỏ như icon và chữ.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: một ảnh, giữa slide.

---

### IMAGE · Spacing tokens in Figma
- Kicker: Ví dụ
- Title: Spacing token trong Figma
- Sub-line: Scale nằm trong variable, designer chọn tên chứ không gõ số.
- On-slide: Bảng variable spacing trong Figma, từ spacing-0,25 bằng 2 đến spacing-12 bằng 96 (`assets/real-layer-1-space/figma-spacing-tokens.png`)
- Speaker notes:
  - Đây là spacing scale đặt thành variable trong Figma. Con số trong tên là bội của 8: spacing-1 là 8, spacing-2 là 16, spacing-3 là 24.
  - Khi mọi spacing chọn từ danh sách này, designer và developer gọi cùng một tên cho cùng một giá trị.
  > team bạn đã có spacing scale thành variable chưa, hay mỗi người gõ một số?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: một ảnh, giữa slide.

---

### IMAGE · Radius tokens in Figma
- Kicker: Ví dụ
- Title: Radius token trong Figma
- Sub-line: Không chỉ spacing, radius cũng đi theo scale.
- On-slide: Bảng variable radius trong Figma (`assets/real-layer-1-space/figma-radius-tokens.png`)
- Speaker notes:
  - Radius cũng đặt thành variable như spacing, dùng chung number scale: radius-1 là 8, radius-2 là 16, radius-3 là 24.
  - radius-50% mang giá trị 500, đủ lớn để bo tròn hết hai đầu. Dùng cho button dạng pill và avatar.
  - Scale có nhiều giá trị, nhưng không cần dùng hết. Một sản phẩm thường chỉ cần vài mức radius.
  > trên màn hình của bạn đang có bao nhiêu mức radius khác nhau?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: một ảnh, giữa slide.

---

### COMPARE · Worked: the tracking screen
- Kicker: Food delivery
- Title: Sửa bằng spacing
- Sub-line: Không bỏ gì, chỉ nhóm lại là đã dễ đọc hơn.
- On-slide: The tracking screen, before and after, spacing only
- Speaker notes:
  - Đây là lần đầu bạn thấy màn hình thật, và nó sẽ quay lại ở mọi layer sau. Đó là màn hình theo dõi đơn hàng của một app giao đồ ăn, dựng lại để dùng trong bài.
  - **Trước**
    - Trên màn hình gốc, trạng thái đơn hàng và giờ giao dự kiến thuộc cùng một nhóm nhưng không nằm cạnh nhau. Tên shipper lại nằm sát phần nội dung đơn hàng, nên bị đọc như một phần của đơn hàng.
    - Hậu quả cho người dùng: họ phải đọc cả màn hình để biết đơn tới đâu và khi nào tới.
  - **Sau: chỉ sửa spacing**
    - Cùng element, cùng số lượng, cùng chữ. Chỉ spacing khác. Thông tin về đơn đã nằm gần nhau, shipper nằm thành nhóm riêng.
    - Không element, chữ hay ảnh nào được thêm vào hay bỏ đi. Điều đó cho thấy lỗi nằm ở cách nhóm, không ở nội dung.
    - Ý cần nhớ: nếu bạn chỉ đổi spacing mà màn hình tốt hơn rõ rệt, thì “màn hình rối” trước đó là lỗi spacing, không phải lỗi thiếu hay thừa nội dung.
    - Lưu ý: đây là màn hình tự dựng để dạy, không phải app thật, cũng không phải kết quả đo.
  > nhóm nào trên màn hình của bạn đang bị tách khỏi chỗ nó thuộc về?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Sao không bỏ bớt thông tin cho gọn?” Bỏ bớt là quyết định về nội dung, và có thể đúng. Nhưng thường nhóm lại rẻ hơn và ít rủi ro hơn bỏ đi.
- 🎨 Visual hint: REAL, both sides fully rendered. Identical content in both. The changed gaps marked with `--sienna` brackets on the AFTER only. Keep every other property identical between the two, including image crop, so the eye has nowhere else to go.

### IMAGE · Grab: Nhóm bằng border
- Kicker: Ví dụ Grab
- Title: Nhóm bằng border
- Sub-line: Có mấy lựa chọn giao hàng, nhờ đâu bạn biết?
- On-slide: Mỗi lựa chọn một khung. Tên, thời gian và giá nằm chung trong khung đó.
- Speaker notes:
  - Mình vừa nói về spacing và border trên màn hình dựng sẵn. Giờ thử trên app thật.
  > có mấy lựa chọn, và bạn dựa vào đâu để biết?
  - Bốn khung, bốn lựa chọn: Priority, Standard, Saver, Order for later. Đây là common region.
  - Trong khung, spacing và vị trí làm tiếp: tên và thời gian bên trái, giá bên phải.
  - Khung Standard có viền xanh, nên bạn còn biết cái nào đang được chọn.
  - Nhìn lại concept của bạn: có nhóm nào đang cần một border, và nhóm nào chỉ cần thêm spacing?
  - Đây là quan sát trên một phiên đặt hàng ngày 23/11/2026, không phải kết quả nghiên cứu người dùng.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: một ảnh crop bên trái (`assets/real-grab/`: delivery-options), chữ bên phải. Câu hỏi hiện trước, nhận xét hiện khi bấm.

---

### MILESTONE · Discussion: Tìm mãi mới thấy
- Title: Activity
- On-slide:
  - Sub: Màn hình nào bạn dùng mỗi ngày mà vẫn phải tìm một lúc mới thấy thứ mình cần?
- Kiểu thảo luận: So với thực tế
- Speaker notes:
  - Mình vừa thấy chỉ cần đổi spacing là màn hình dễ đọc hơn. Giờ thử nhìn lại những app bạn mở hằng ngày.
  - Màn hình nào bạn dùng mỗi ngày mà vẫn phải tìm một lúc mới thấy thứ mình cần? Bạn gõ tên app và thứ bạn phải tìm vào chat.
  - Câu trả lời hay gặp:
  - App ngân hàng: số dư hoặc button chuyển tiền bị chìm giữa banner
  - App công ty: button chấm công nằm lẫn với tin nội bộ
  - Trang đơn hàng: ngày giao nằm dưới mã đơn
  - Màn hình cài đặt: mọi mục trông giống nhau
  - Hỏi tiếp: lúc tìm, mắt bạn dừng ở đâu trước, và chỗ đó có đáng được đọc trước không?
  - Câu hỏi đó là của Layer 2: cái gì được đọc đầu tiên.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Nền tím; line-art hai người trò chuyện, ký hiệu trong bong bóng theo nội dung.

---

## 4. Layer 2 · Hierarchy

---

### SECTION DIVIDER · Layer 2
- Kicker: Layer 02
- Title: Hierarchy
- On-slide: Cái gì được đọc đầu tiên?
- Speaker notes:
  - Hierarchy không chỉ là làm cho thứ quan trọng to lên. Mình phải chọn người dùng đọc gì đầu tiên, rồi thứ hai, thứ ba. Font size chỉ là một trong nhiều đòn bẩy để làm việc đó.
  - Layer này gồm:
  - Bốn đòn bẩy: size, weight, colour, space
  - Mức emphasis có hạn: một màn hình có hai “primary” là lỗi
  - Hai phép thử ít tốn công: làm mờ và bỏ màu
  - Một ví dụ chọn thông tin đứng đầu: màn hình theo dõi đơn hàng
  - Hai luật hay bị trích sai: Hick và Miller
  - Một câu để nói với developer: trên màn hình này, đâu là primary
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Hierarchy khác gì layout?” Layout là cách bố trí các nhóm. Hierarchy là thứ tự đọc. Hai màn hình cùng layout vẫn có thể khác hierarchy.
- 🎨 Visual hint: Five-plane locator, plane 2 in `--sienna`.

---

### DIAGRAM · Four levers
- Kicker: The principle
- Title: Bốn đòn bẩy hierarchy
- Sub-line: Chữ to hơn chỉ là một trong bốn cách.
- On-slide: **01 · Size** · **02 · Weight** · **03 · Colour** · **04 · Space**
- Speaker notes:
  - Layer 2 hỏi cái gì được đọc đầu tiên. Câu trả lời không chỉ nằm ở size: hierarchy có bốn đòn bẩy là size, weight, colour và space.
  - **Size**
    - Lớn hơn thì được đọc trước. Ai cũng nghĩ tới size đầu tiên, và nó cũng dễ bị lạm dụng nhất.
  - **Weight**
    - Đậm hơn thì nổi hơn, mà không chiếm thêm chỗ. Cùng font size nhưng đổi weight đã đủ tạo hierarchy.
  - **Colour**
    - Màu saturated nổi hơn màu xám. Màu accent rất mạnh nên cũng dễ bị dùng phí nhất; phần Layer 4 sẽ quay lại.
  - **Space**
    - Một element có white space quanh nó nhiều hơn sẽ nổi hơn. Đây là đòn bẩy bị quên nhiều nhất, và nó không tốn gì.
    - Một màn hình dùng chung một font size vẫn có thể có hierarchy rõ nếu dùng tốt ba đòn bẩy còn lại. Ngược lại, một màn hình có năm font size vẫn có thể không có hierarchy nào, nếu mọi thứ đều đậm và đều có màu.
    - Cả bốn cùng lúc: khi dùng cả bốn đòn bẩy cho một element, hiệu ứng mạnh nhưng chỉ nên dành cho đúng một thứ trên màn hình.
    - Theo hiệu ứng Von Restorff (1933), trong một nhóm thứ giống nhau, thứ khác biệt dễ được nhớ nhất. Đây là hiệu ứng trí nhớ từ thí nghiệm học danh sách, không phải nghiên cứu UI. Từ đó người làm nghề rút ra: emphasis là một budget cố định. Câu “ba primary button nghĩa là không có button nào là primary” là kinh nghiệm nghề, chưa có thí nghiệm đo trực tiếp [to confirm].
  > màn hình của bạn đang nhấn mạnh bao nhiêu thứ, và đó là những thứ gì?
- Ví dụ: bản nháp (màn hình đăng ký có ba button nền màu là “Đăng ký”, “Đăng nhập” và “Xem demo”, và người dùng không biết bấm button nào trước.)
- Câu hỏi hay gặp: “Vậy chỉ được nhấn một thứ trên cả màn hình?” Mỗi nhóm hoặc mỗi mục tiêu của màn hình nên có một thứ dẫn đầu. Cả màn hình thì thường chỉ có một primary action.
- 🎨 Visual hint: SCHEMATIC. Four small specimens in a row, identical content in each, each one establishing the same hierarchy using only one lever. Fourth specimen uses space alone and should be the most surprising. Bottom of slide: a fifth specimen using all four at once on three different elements, visibly failing.

---

### COMPARE · Two firsts
- Kicker: The failure mode
- Title: Primary action
- Sub-line: Hai button cùng đòi được bấm thì bạn bấm button nào?
- On-slide: LEFT: one filled button, one outlined. RIGHT: two filled buttons. Ask the question.
- Speaker notes:
  - Emphasis có một budget cố định, và đây là lỗi khi budget đó bị chia đôi.
  - **Bên trái**
    - Button nào là primary? Bên trái trả lời được ngay: filled button. Button còn lại chỉ có viền là secondary action.
  - **Bên phải**
    - Hai button cùng nền đặc, cùng giành được đọc đầu tiên, nên câu hỏi hết đáp án. Không trả lời được chính là dấu hiệu có vấn đề.
    - Một cách kiểm nhanh: bạn mở một màn hình lên và hỏi “nếu người dùng chỉ làm một việc ở đây thì đó là việc gì?”. Nếu câu trả lời là hai việc, màn hình đang có hai primary.
    - Nếu bạn không nói được element nào được đọc đầu tiên trên concept của mình thì concept đó chưa có hierarchy, nó chỉ có sự đa dạng.
    - Cách sửa thường gặp: giữ một filled button, đổi button còn lại thành outline button hoặc dạng link. Không cần bỏ hành động thứ hai, chỉ cần hạ cấp nó.
    - Về nguồn: câu “ba primary button thì không button nào là primary” là kinh nghiệm nghề, không phải kết quả nghiên cứu. Chưa có nghiên cứu nào đo trực tiếp việc nhiều button cùng emphasis làm loãng nhau.
  > element nào được đọc đầu tiên trên màn hình bạn đang làm?
- Ví dụ: bản nháp (màn hình xác nhận đơn có “Đặt hàng” và “Thêm voucher” cùng nền màu. Người dùng dừng lại một giây không chắc nên bấm gì, và đó là giây bị mất ở bước quan trọng nhất.)
- Câu hỏi hay gặp: “Có màn hình cần hai primary thật, như hai lựa chọn ngang nhau?” Có. Khi ấy, đó là một lựa chọn, và bạn nên trình bày nó như một lựa chọn (hai card ngang hàng), không như hai action button cạnh tranh nhau.
- 🎨 Visual hint: SCHEMATIC. Matched specimens. LEFT has exactly one `--ink` filled element. RIGHT has two. No labels, no marks. The slide asks the question and refuses to answer it.

---

### IMAGE · The blur test
- Kicker: A tool you can keep
- Title: Blur test
- Sub-line: Không đọc được chữ nữa, bạn còn thấy gì trước?
- On-slide: The tracking screen, heavily blurred
- Speaker notes:
  - Hierarchy nằm ở cấu trúc, và có một cách kiểm cấu trúc đó rất nhanh.
  - Làm mờ bỏ nội dung nhưng giữ cấu trúc, nên cái còn nhìn thấy là cái người dùng thấy trong nửa giây đầu. Bản mờ được đặt cạnh bản rõ ở cùng kích thước và vị trí để so trực tiếp.
  - Cách làm trong thực tế: trong công cụ thiết kế, thêm một lớp làm mờ mạnh lên cả màn hình, hoặc nheo mắt nhìn màn hình. Bạn tìm xem: có thứ nào còn nhận ra không, mắt rơi vào đâu trước, và các nhóm có còn tách rõ không.
  - Nếu khi bị làm mờ mà không có gì nổi lên, thì màn hình đó không có gì nổi lên thật. Nếu thứ nổi lên không phải thứ quan trọng nhất, hierarchy đang sai.
  - Phép thử này không tốn gì, dùng được cả trên concept của chính bạn.
  - Về nguồn: blur test và squint test được NN/g và nhiều blog mô tả như một cách kiểm hierarchy và grouping. Mình chưa tìm được nghiên cứu kiểm chứng giá trị của phép thử, nên mình dạy nó như một công cụ thực hành.
  - Giới hạn: phép thử chỉ kiểm hierarchy và cách nhóm, không kiểm độ dễ đọc hay contrast. Một màn hình qua được phép thử vẫn có thể có chữ quá nhạt.
  > khi concept của bạn bị làm mờ, cái gì còn lại?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Làm mờ bao nhiêu thì đủ?” Đủ để không đọc được chữ, nhưng vẫn thấy hình khối. Khi chữ còn đọc được thì chưa mờ đủ.
- 🎨 Visual hint: REAL. The tracking screen at a heavy gaussian blur, full bleed or near it. No annotation at all on this slide. The next click reveals the sharp version at the same size and position for direct comparison.

---

### COMPARE · Worked: the map problem
- Kicker: Food delivery
- Title: Màn hình theo dõi đơn
- Sub-line: Bạn đang đói, và chỉ muốn biết bao giờ đồ ăn tới.
- On-slide: The tracking screen. Beside it, the actual job: *"let me stop fearing it's not coming."*
- Speaker notes:
  - Cả buổi học nằm gọn trong màn hình này. Công việc thật của màn hình theo dõi đơn hàng là gì? Câu trả lời của người dùng: “đơn của tôi còn đến không?”
  - **Bản đồ nổi nhất**
    - Bản đồ thường là element to nhất và nhiều màu nhất. Nhưng với công việc “hết lo”, bản đồ ít giúp ích nhất: một chiếc xe máy chạy trên bản đồ chỉ cho người ta thứ để nhìn trong lúc vẫn lo.
  - **Trạng thái nổi nhất**
    - Thứ trả lời được nỗi lo là trạng thái đơn và thời gian dự kiến, cùng lời hứa app sẽ báo khi có thay đổi. Khi hai thứ này dẫn đầu, người dùng đọc xong là yên tâm.
    - Bản của junior hay dẫn bằng bản đồ, vì độ hấp dẫn là tiêu chí duy nhất họ có. Bản đồ trông thú vị và dễ làm hài lòng người xem demo.
    - Đây là lập luận từ công việc của màn hình, không phải kết quả nghiên cứu. Mình chưa tìm được nghiên cứu nào so sánh dẫn bằng trạng thái với dẫn bằng bản đồ, kể cả với app giao đồ ăn ở Việt Nam. Có hai thứ gần với ý này:
    - Nghiên cứu mô phỏng của Chicago Booth (2025, Hu, Dietvorst, Gaertig): khách hài lòng hơn khi nhận một khoảng thời gian dự kiến thay vì một mốc, trừ khi khoảng đó quá rộng. Đây là app mô phỏng với người tham gia online, và không so trạng thái với bản đồ
    - Just Eat Takeaway (2023): thay bản đồ trực tiếp, vốn gần như không dùng được khi người dùng phóng to chữ, bằng một tracker chia khoảng ba phần. Đây là blog của công ty, không có số đo; nhóm cũng ghi nhận có người xem tracker liên tục và có người gần như không xem
    - Vì vậy khi bạn trình bày, hãy nói “lập luận theo công việc của màn hình”, đừng nói “nghiên cứu cho thấy”.
  > trên màn hình của bạn, phần nào đẹp nhất, và nó có trả lời công việc thật của màn hình không?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Vậy bản đồ có nên bỏ không?” Không. Bản đồ có thể là lớp thứ hai cho người muốn xem chi tiết. Câu hỏi là thứ gì dẫn đầu.
- 🎨 Visual hint: REAL, both sides, spacing already corrected from Layer 1 so the cumulative build is visible. BEFORE: map dominant. AFTER: status and the notification promise dominant, map reduced to a supporting band. The actual-job quote sits outside both frames in `--sienna`, with a thin line to the element that answers it in the AFTER. Màn hình tracking của app thật mà người học đang dùng có thể mở trên điện thoại của họ, gắn label "quan sát"; không đưa ảnh chụp app thương mại vào `assets/` hay lên site.

### IMAGE · Grab: Cái gì đọc đầu tiên
- Kicker: Ví dụ Grab
- Title: Cái gì đọc đầu tiên
- Sub-line: Bạn đang đói. Mắt bạn dừng ở đâu trước?
- On-slide: Giờ giao được viết to, còn khối đỏ GrabMore ở đáy là mảng màu mạnh nhất.
- Speaker notes:
  - Hai màn hình cùng một đơn: lúc vừa xác nhận và lúc tài xế gần đến.
  > mắt bạn dừng ở đâu trước, và đó có phải thứ bạn đang cần?
  - Giờ giao to, đậm, nằm trên cùng, đúng với câu “đơn của tôi còn đến không?”.
  - Khối đỏ GrabMore dùng màu và diện tích, hai đòn bẩy mạnh, cho một lời mời mua thêm.
  - Hai thứ đang cạnh tranh. Mình không biết team Grab đo được gì khi đặt như vậy, nên chỉ hỏi chứ không kết luận là sai.
  - Đây là quan sát trên một phiên đặt hàng ngày 23/11/2026, không phải kết quả nghiên cứu người dùng.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: hai ảnh cạnh nhau bên trái (`assets/real-grab/`: order-confirmed, driver-arriving), chữ bên phải. Câu hỏi hiện trước, nhận xét hiện khi bấm.

---

### TWO-COLUMN · Two laws you'll hear quoted wrongly
- Kicker: Scope check
- Title: Hick và Miller
- Sub-line: Luật đúng, nhưng chỉ đúng trong chỗ nó được đo.
- On-slide: LEFT **Hick's Law** "reaction time among simple, unfamiliar, equally likely options" / *Not* a scan of a labelled, grouped menu. RIGHT **Miller's 7±2** "immediate memory span, mostly about chunking" / *Not* a limit on nav items. Recognition, not recall.
- Speaker notes:
  - Bạn sẽ nghe hai luật này được dùng làm lý lẽ trong buổi review, và cần biết lúc nào lý lẽ đó không đứng được.
  - **Hick’s Law**
    - Hick (1952) và Hyman (1953) đo thời gian phản ứng khi chọn giữa các lựa chọn. Thời gian tăng theo số lượng lựa chọn, nhưng chậm dần (theo logarit), không tăng tuyến tính.
    - Điều kiện của kết quả: lựa chọn đơn giản, người chọn chưa quen, và các lựa chọn gần như ngang khả năng. Khi người dùng biết mình tìm gì, hoặc khi danh sách có nhóm và label rõ, hiệu ứng yếu đi nhiều.
    - Cách dùng sai phổ biến nhất: “menu phải dưới năm mục”. Một danh sách 20 mục có nhóm và label rõ thường tốt hơn danh sách 8 mục không nhóm.
  - **Miller’s 7±2**
    - Miller (1956) viết về giới hạn của trí nhớ tức thời, khoảng bảy thứ cộng trừ hai. Một ý lớn của bài là chunking: gom nhiều thứ thành một cụm để nhớ được nhiều hơn.
    - Luật này nói về việc phải nhớ thông tin. Mục trên navigation bar nằm sẵn trên màn hình để đọc, nên không ai phải nhớ chúng. Đây là khác biệt giữa recognition (nhận ra) và recall (nhớ lại).
    - Lưu ý nguồn: mình mô tả hai luật từ kiến thức nền về Hick, Hyman và Miller, và chưa đối chiếu bài gốc trong lượt nghiên cứu vừa rồi [to confirm]. Con số cụ thể nào chưa kiểm thì nên nói là chưa kiểm.
  > gần đây bạn nghe luật nào được dùng làm lý lẽ, và nó có đúng phạm vi không?
- Ví dụ: bản nháp (PM nói “Miller 7±2 nên menu chỉ được 7 mục”. Nếu bạn gật đầu, bạn vừa thua một cuộc tranh luận mà mình đúng. Cách trả lời: “Miller đo trí nhớ tức thời. Menu nằm trên màn hình nên người dùng đọc chứ không nhớ. Mình nhóm các mục để người dùng quét nhanh hơn.”)
- Câu hỏi hay gặp: “Vậy hai luật này vô dụng à?” Không. Chúng đúng trong phạm vi của chúng. Vấn đề chỉ là khi bị kéo ra ngoài phạm vi.
- 🎨 Visual hint: SCHEMATIC, one small specimen per column proving the counter-case. LEFT: an ungrouped list of 8 bars beside a grouped, labelled list of 20, the 20 visibly easier to parse. RIGHT: a nav bar of 9 items that is obviously fine to read. The specimens carry the argument; the text only names it.

---

### STATEMENT · Dev sentence 02
- Kicker: Say this
- Title: *"The status is the primary.\nIf it can't be the biggest element,\nit has to be the highest contrast\none. It can't be neither."*
- On-slide: the corrected specimen, small, beside the quote
- Speaker notes:
  - Layer 2 kết thúc bằng câu này: “Status là primary. Nếu nó không thể là element lớn nhất thì nó phải là element có contrast cao nhất. Nó không thể thiếu cả hai.”
  - Vì sao câu này tốt:
  - Nó gọi tên primary element rõ ràng (status), nên developer biết ưu tiên cái gì
  - Nó nêu một ràng buộc có thể kiểm: lớn nhất hoặc contrast cao nhất
  - Câu “không thể thiếu cả hai” khép lại cuộc tranh luận, vì không còn chỗ cho “nhưng em thấy cái khác đẹp hơn”
  - Câu này nêu một ràng buộc, không nêu sở thích. Developer có thể kiểm nó ngay trên màn hình mà không cần là designer.
  - Nếu developer đáp: “nhưng bản đồ đẹp hơn mà”, bạn trả lời: “đúng, và vì nó đẹp nên nếu nó là thứ lớn nhất thì status cần contrast cao hơn nó. Mình không để status thua cả hai.”
  > primary element trên màn hình của bạn có phải là element lớn nhất, hoặc có contrast cao nhất không?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Nếu có hai thứ cùng cần nổi thì sao?” Quay về slide trước: chọn một thứ làm primary, thứ còn lại hạ cấp.
- 🎨 Visual hint: Series bubble, filled. Small SCHEMATIC fragment showing one dominant element among four.

---

## 5. Layer 3 · Type

---

### SECTION DIVIDER · Layer 3
- Kicker: Layer 03
- Title: Type
- On-slide: Thứ tự đọc còn đọc được không?
- Speaker notes:
  - Layer 3 hỏi: thứ tự đọc đã có từ Layer 2 có còn đọc được khi nó được thể hiện bằng chữ không.
  - Layer này có ít luật hơn các layer khác. Không phải quyết định thiết kế nào cũng có một nghiên cứu tâm lý học bên dưới. Phần lớn nguyên tắc chữ là quy ước nghề đã ổn định qua thời gian.
  - Nói như thể có luật thì bạn sẽ phải tìm một trích dẫn không tồn tại, và dễ bị developer hỏi vặn. Cách an toàn: nói “đây là quy ước của team” và chỉ ra scale bạn dùng.
  - Layer này có hai ý chính: ba font size và hai weight là đủ cho một màn hình, và khi bạn thấy cần size thứ tư thì lỗi thường nằm ở layer trên.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Chọn font nào cho đẹp?” Chọn font không nằm trong năm layer này. Ở đây ta xét hierarchy và độ đọc được, và hầu hết font phổ thông đều đủ dùng.
- 🎨 Visual hint: Five-plane locator, plane 3 in `--sienna`.

---

### COMPARE · Three and two
- Kicker: The rule
- Title: Type scale
- Sub-line: Bảy font size không làm màn hình rõ hơn ba size.
- On-slide: LEFT: seven sizes, several 2px apart, labelled in mono. RIGHT: three sizes and two weights, same content
- Speaker notes:
  - Layer 2 đã quyết định cái gì đứng đầu. Câu hỏi bây giờ là cần bao nhiêu font size để giữ được thứ tự đó.
  - **Bảy font size**
    - Màn hình của junior thường có sáu bảy font size, phần lớn chênh nhau 2px và không truyền đạt gì. Khác biệt mà mắt không phân biệt chắc chắn được thì không phải tín hiệu hierarchy. Nó là nhiễu, lại còn tốn công bảo trì.
    - Mỗi font size thêm vào là một quyết định cần nhớ và cần giải thích.
  - **Ba size, hai weight**
    - Ba điều giữ cho type scale có kỷ luật. Thứ nhất, chọn tỷ lệ giữa các bước rồi mọi chữ lấy giá trị từ scale đó, giống grid 8pt, để quyết định không còn tuỳ ý từng người.
    - Thứ hai, line height thuộc về font size chứ không thuộc về khối chữ, nên nó nằm trong scale.
    - Thứ ba, line length ảnh hưởng đến việc đoạn văn có được đọc hay không nhiều hơn loại font, vậy mà junior lại hay chỉnh font.
    - Về line length, nguồn là: Butterick (Practical Typography) khuyên 45 đến 90 ký tự, Bringhurst khuyên 45 đến 75 cho cột đơn khi in. Đây là quy ước của dân typography, không phải kết quả thí nghiệm. Có nghiên cứu học thuật (Dyson và Haselgrove) nhưng mình chưa đọc bản gốc nên chưa trích số [to confirm].
    - Về line height: WCAG 2.2 yêu cầu nội dung vẫn dùng được khi người dùng đặt line height lên 1,5 lần font size. Đây là bài kiểm tra khi người dùng ghi đè, không phải line height bạn nên chọn.
    - Một type scale có thể có nhiều mốc: GOV.UK có bảy mốc từ 16 đến 80 (mobile và desktop khác nhau), nhưng một màn hình chỉ dùng vài mốc. Material 3 có năm role chữ, mỗi role ba size. Hệ thống có thể nhiều mốc, còn một màn hình thì dùng ít.
  > màn hình của bạn có mấy font size, và bao nhiêu cặp chênh nhau dưới 2px?
- Ví dụ: bản nháp (một màn hình cài đặt có cả 15px, 16px và 17px, và không ai trong team nhớ vì sao. Gộp về một size, màn hình không đổi gì với người dùng nhưng code gọn hơn.)
- Câu hỏi hay gặp: “Tỉ lệ của type scale nên là bao nhiêu, 1.25 hay 1.333?” Không có tỉ lệ đúng. Tim Brown, người phổ biến modular scale, về sau nói ông chỉnh bằng mắt. Chọn một tỉ lệ rồi giữ nhất quán.
- 🎨 Visual hint: This one uses real type rather than bars, since the subject is type. Matched frames, identical copy in both. Every size labelled in mono beside it. LEFT deliberately includes 15/16/17px so the indistinguishable pairs are visible as numbers but not as sizes. RIGHT shows the three-step scale with its line heights bracketed in `--sienna`.

---

### DIAGRAM · The diagnostic
- Kicker: When it goes wrong
- Title: Chẩn đoán lỗi
- Sub-line: Cần thêm font size thứ tư thường là dấu hiệu Layer 2 chưa được giải quyết.
- On-slide: It's Layer 2, unresolved.
- Speaker notes:
  - Mình vừa nói là cần ít font size. Vậy nếu bạn vẫn thấy mình cần thêm một size thì sao?
  - **Thêm size thứ tư**
    - Cần font size thứ tư để làm một thứ nổi lên thường là dấu hiệu lỗi nằm ở Layer 2. Bạn đang chữa một vấn đề hierarchy bằng một giải pháp về chữ. Trên slide, màn hình có thêm size thứ tư vẫn chưa rõ, vì vấn đề không phải thiếu size.
  - **Đổi spacing**
    - Cách xử lý là quay lại layer trên, không đi xuống. Cùng màn hình đó, chỉ đổi spacing thì rõ ngay với ba size. Đây là lý do thứ tự layer quan trọng: sửa ở layer thấp khi lỗi ở layer cao sẽ không giải quyết được gì.
    - Đây là nguyên tắc chẩn đoán chung của cả buổi: khi một layer có vẻ cần thêm thứ gì đó, hãy hỏi layer trên đã giải quyết xong chưa.
  > lần gần nhất bạn thêm một font size để làm một thứ nổi lên, vấn đề thật nằm ở đâu?
- Ví dụ: bản nháp (một màn hình hồ sơ thêm font size thứ tư cho tên người dùng, trong khi vấn đề thật là tên đang cách quá gần phần mô tả. Tăng spacing là đủ.)
- Câu hỏi hay gặp: “Có khi nào thêm size thứ tư là đúng không?” Có, khi bạn có một loại nội dung mới thật sự (ví dụ chữ pháp lý nhỏ). Khi đó nó là size thuộc về scale, không phải size thêm để cứu hierarchy.
- 🎨 Visual hint: SCHEMATIC. The five-plane stack with a `--sienna` arrow travelling from plane 3 back up to plane 2. Beside it, one specimen shown twice: once "fixed" by adding a fourth type size and still unclear, once fixed by changing the spacing and clear at three sizes.

### COMPARE · Profile example
- Kicker: Ví dụ
- Title: Màn hình hồ sơ
- Sub-line: Tên không nổi lên. Bạn thêm font size hay chỉnh chỗ khác?
- On-slide: Ba khung hồ sơ cùng nội dung. Khung đầu là bản gốc (tên sát dòng mô tả, spacing 4). Hai khung sau là hai cách sửa: thêm một size riêng cho tên (vẫn sát), hoặc giữ size cũ và tăng spacing lên 24.
- Speaker notes:
  - Đây là ví dụ cho lỗi chẩn đoán vừa nói: chữa vấn đề hierarchy bằng một giải pháp về chữ.
  - Khung đầu là màn hình gốc: tên 34, dòng mô tả 28, và spacing giữa hai dòng chỉ 4. Tên không nổi lên, và mọi thứ đọc như một khối.
  > tên người dùng đang không nổi. Bạn sửa ở đâu trước?
  - Cách thứ nhất: tên được thêm một size riêng, 48. Tên to hơn, nhưng vẫn đứng sát dòng mô tả nên vẫn đọc như một khối.
  - Cách thứ hai: giữ các size sẵn có (34, 28, 24), chỉ tăng spacing giữa tên và mô tả từ 4 lên 24. Tên tách ra thành một nhóm riêng và được đọc trước.
  - Vấn đề thật là spacing giữa hai nhóm, tức Layer 1. Font size không có lỗi gì.
  - Đây là ví dụ minh hoạ tự dựng, không phải màn hình của một sản phẩm cụ thể.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Ba khung cạnh nhau, chữ thật, cùng avatar và nội dung. Khung gốc hiện sẵn, hai khung sửa hiện theo click, cách thêm font size trước.

### IMAGE · Grab: Đếm font size
- Kicker: Ví dụ Grab
- Title: Đếm font size
- Sub-line: Bạn đếm được mấy font size, mấy weight?
- On-slide: Tên món đậm màu hơn, tuỳ chọn món nhỏ và xám hơn.
- Speaker notes:
  - Bạn vừa nghe ba size và hai weight. Giờ đếm trên một khối thật.
  > bạn đếm được mấy font size, mấy weight? Gõ hai con số vào chat.
  - Mỗi bạn đếm xong rồi so với nhau. Chênh nhau ở đâu thường là hai size quá gần nhau.
  - Tên món và giá được đọc trước, tuỳ chọn món lùi lại nhờ nhỏ hơn và xám hơn.
  - Nhìn lại concept của bạn: có font size nào bỏ được mà hierarchy vẫn giữ?
  - Đây là quan sát trên một phiên đặt hàng ngày 23/11/2026, không phải kết quả nghiên cứu người dùng.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: một ảnh crop bên trái (`assets/real-grab/`: order-summary), chữ bên phải. Câu hỏi hiện trước, nhận xét hiện khi bấm.

---

### STATEMENT · Dev sentence 03
- Kicker: Say this
- Title: *"Three sizes, two weights, all\non the scale. If I need a fourth,\nsomething upstream is wrong\nand I should fix that instead."*
- On-slide: the type scale, small, beside the quote
- Speaker notes:
  - Câu của Layer 3: “Ba size, hai weight, đều nằm trên scale. Nếu mình cần size thứ tư thì có gì đó ở phía trên đang sai và mình sửa chỗ đó.”
  - Vì sao câu này tốt:
  - Nó nêu một quy tắc đếm được: ba size, hai weight
  - Nó tự nêu điều kiện khiến chính mình sai: khi cần size thứ tư thì cần kiểm layer trên. Lập luận nói trước được chỗ yếu của mình thường đáng tin hơn
  - Câu này cũng báo trước cho developer rằng nếu có yêu cầu thêm font size thì nó sẽ được xem xét ở layer trên trước, thay vì thêm vào scale.
  - Nếu developer đáp: “nhưng PM muốn tiêu đề to hơn”, bạn trả lời: “được, mình kiểm xem hierarchy đang thiếu ở đâu. Nếu thật sự cần, mình thêm vào scale cho cả team dùng, không thêm riêng cho một màn hình.”
  > nếu cần font size thứ tư trên màn hình của bạn, bạn sẽ kiểm tra layer nào trước?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Hai weight là hai nào?” Thường là regular và một weight đậm (semibold hoặc bold). Con số hai là quy tắc để dễ nhớ, team có thể chọn khác miễn là có giới hạn.
- 🎨 Visual hint: Series bubble, filled. Small specimen of the three-step scale.

---

## 6. Layer 4 · Colour

---

### SECTION DIVIDER · Layer 4
- Kicker: Layer 04
- Title: Colour
- On-slide: Màu đang làm việc gì?
- Speaker notes:
  - Layer 4 hỏi một câu: ở đây, việc duy nhất người dùng cần làm là gì.
  - Màu được xét theo việc nó chỉ ra cho người dùng, ví dụ primary action, lỗi hay thành công.
  - Phần đầu là kiến thức màu cần cho UI: ba trục của màu, độ sáng, màu tương phản và màu liền kề.
  - Phần giữa là cách dựng bảng màu, gán role và tỉ lệ dùng màu.
  - Phần cuối là ba phép kiểm: contrast, không chỉ dựa vào màu và grayscale.
  - Accessibility cần một buổi riêng, ở đây chỉ lấy phần tối thiểu mà designer nào cũng cần.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Vậy chọn palette thương hiệu lúc nào?” Chọn thương hiệu là một quyết định trước đó. Layer này bàn cách dùng màu đã chọn trên UI.
- 🎨 Visual hint: Five-plane locator, plane 4 in `--sienna`.

---

### DIAGRAM · From graphic to UI
- Kicker: Chuyển nghề
- Title: Từ graphic sang UI
- Sub-line: Màu trong UI có thêm một việc: chỉ cho người dùng bước tiếp theo.
- On-slide: A poster beside an app screen, one caption each
- Speaker notes:
  - Nếu bạn đến từ graphic design thì kiến thức về màu của bạn vẫn dùng được.
  - Trên poster, màu có thể phủ khắp nơi vì người xem chỉ cần nhìn và cảm nhận.
  - Trên app, người dùng phải làm một việc, ví dụ thanh toán đơn hàng.
  - Màu càng xuất hiện nhiều thì nút cần bấm càng khó thấy.
  - Màu trên UI còn phải giữ được ý nghĩa qua nhiều màn hình và nhiều trạng thái.
  > khi làm UI, bạn thấy thói quen dùng màu nào từ graphic design khó áp dụng nhất?
- Ví dụ: bản nháp (poster sale và màn hình giỏ hàng)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SCHEMATIC. Poster (saturated colour everywhere) on the left, checkout screen with one saturated button on the right.

---

### DIAGRAM · Three axes of colour
- Kicker: Kiến thức nền
- Title: Ba trục của màu
- Sub-line: Đổi một trục, giữ hai trục còn lại.
- On-slide: Three swatch bands: hue, saturation, lightness
- Speaker notes:
  - Một màu có ba trục: hue là màu gì, saturation là đậm hay xỉn, lightness là sáng hay tối.
  - Trong công cụ thiết kế, bạn chỉnh được cả ba ở bảng HSL hoặc HSB.
  - Từ một hue của brand, đổi lightness là có nền nhạt, nút chính và chữ đậm cùng một họ màu.
  - Saturation cao kéo mắt rất mạnh, vì vậy chỉ nên dành cho chỗ cần chú ý.
  - HSL không đo đúng độ sáng mà mắt cảm nhận: vàng và xanh dương cùng L 50% nhưng vàng trông sáng hơn hẳn.
  > màu brand của bạn cần thêm những mức sáng nào để dùng được trên UI?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SCHEMATIC. Three rows of six swatches, one variable changing per row.

---

### DIAGRAM · Lightness decides
- Kicker: Nguyên tắc
- Title: Độ sáng quyết định
- Sub-line: Khác hue chưa chắc đọc được. Bỏ màu đi để kiểm tra.
- On-slide: Three colour pairs, then the same three in greyscale with ratios
- Speaker notes:
  - Đỏ và xanh lá là hai hue đối nhau, nhưng contrast chỉ 1,1 : 1 vì độ sáng gần nhau.
  - Vàng trên trắng được 1,5 : 1, gần như không đọc được ngoài nắng.
  - Xanh đậm trên vàng nhạt được 11,9 : 1, đọc rõ cả khi mất màu.
  - Công thức contrast của WCAG tính từ độ sáng của hai màu, không tính hue.
  - Vì vậy khi chọn màu chữ và nền, chênh lệch độ sáng là thứ cần kiểm tra trước.
  > trên concept của bạn, cặp chữ và nền nào sẽ biến mất khi chuyển sang xám?
- Ví dụ: bản nháp (ba cặp màu chữ và nền)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SCHEMATIC. Top row in colour; click reveals the greyscale row and the measured ratios.

---

### DIAGRAM · Complementary colours
- Kicker: Phối màu
- Title: Màu tương phản
- Sub-line: Hai màu đối nhau trên bánh xe: rất nổi, nên dùng ít.
- On-slide: Colour wheel with two opposite hues, a wrong and a right screen
- Speaker notes:
  - Màu tương phản, hay complementary, là hai màu nằm đối nhau trên bánh xe màu.
  - Đặt chúng làm chữ và nền thì mắt thấy rung và mỏi, nhất là khi cả hai đều đậm.
  - Cách dùng an toàn là một màu làm primary, màu đối diện chỉ làm một điểm nhấn nhỏ.
  - Ở màn bên phải, tím là nút chính và vàng là nhãn giảm giá.
  - Màn hình vẫn nổi mà mắt biết phải nhìn đâu trước.
  > điểm nhấn trên concept của bạn là gì, và nó chiếm bao nhiêu diện tích?
- Ví dụ: bản nháp (màn hình ưu đãi)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SCHEMATIC. Wheel with opposite wedges lit; red-on-green screen, then neutral screen with purple button and small yellow badge.

---

### DIAGRAM · Analogous colours
- Kicker: Phối màu
- Title: Màu liền kề
- Sub-line: Hài hoà để làm một họ màu, khó để phân biệt hai trạng thái.
- On-slide: Colour wheel with neighbouring hues, status chips before and after
- Speaker notes:
  - Màu liền kề, hay analogous, là những màu đứng cạnh nhau trên bánh xe màu.
  - Chúng hợp để làm nền, gradient hoặc minh hoạ vì nhìn đồng bộ.
  - Khi dùng cho hai trạng thái như xanh dương và chàm, người dùng phải đọc chữ mới phân biệt được.
  - Cách sửa là cho hai trạng thái khác nhau về độ sáng, một đậm một nhạt.
  - Thêm icon để người dùng vẫn nhận ra khi không thấy màu.
  > trên sản phẩm của bạn có hai trạng thái nào đang dùng màu gần giống nhau?
- Ví dụ: bản nháp (trạng thái đơn hàng)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SCHEMATIC. Wheel with three neighbouring wedges lit; blue vs indigo chips, then chips that differ in lightness and icon.

---

### DIAGRAM · Build a UI palette
- Kicker: Cách làm
- Title: Dựng bảng màu UI
- Sub-line: Bắt đầu từ xám, thêm một brand, rồi đến màu báo trạng thái.
- On-slide: Neutral scale, one brand scale, four semantic pairs
- Speaker notes:
  - Bảng màu UI nên bắt đầu từ neutral, vì phần lớn màn hình là chữ, nền và đường kẻ.
  - Neutral cần đủ mức để tách chữ chính, chữ phụ, viền và nền.
  - Brand thường chỉ cần một hue, chia thành nhiều mức sáng.
  - Màu semantic báo success, warning, error và info, mỗi màu có một cặp nền nhạt và chữ đậm.
  - Số mức trên slide là ví dụ, mỗi design system chia khác nhau.
  - Cách đặt các màu này thành variables sẽ học ở buổi Figma.
  > bảng màu hiện tại của bạn có bao nhiêu mức neutral, và đủ cho chữ phụ chưa?
- Ví dụ: bản nháp (bảng màu mẫu)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SCHEMATIC. Three rows revealed in order.

---

### DIAGRAM · Roles, not palettes
- Kicker: Nguyên tắc
- Title: Màu theo role
- Sub-line: Đỏ đã làm button thì lấy gì báo lỗi?
- On-slide: Five role chips, then the same payment screen with a red button and with a brand button
- Speaker notes:
  - Brand, neutral, success, warning, error: mỗi màu có một việc.
  - Khi đỏ vừa là primary button vừa báo lỗi, người dùng nhìn thông báo lỗi như một nút bấm.
  - Ở màn bên phải, đỏ chỉ xuất hiện khi có lỗi và đi kèm icon.
  - Các hệ thống thật đặt màu theo role: Carbon có text-error và support-error, Material 3 dùng cặp primary và on-primary.
  - Một màu có thể làm hai việc nếu hai việc không bao giờ cùng xuất hiện, nhưng mặc định là một màu một việc.
  - Màn hình thanh toán trên slide là ví dụ dựng để minh hoạ.
  > mỗi màu trên màn hình của bạn đang làm đúng một việc nào?
- Ví dụ: bản nháp (màn hình thanh toán)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SCHEMATIC. Chips, then two payment screens revealed in order.

---

### DIAGRAM · Colour proportion
- Kicker: Kinh nghiệm
- Title: Tỉ lệ dùng màu
- Sub-line: 60-30-10 là điểm bắt đầu, không phải luật.
- On-slide: A 60-30-10 bar, a restrained screen and a loud one
- Speaker notes:
  - 60-30-10 là kinh nghiệm thực hành đến từ thiết kế nội thất và graphic, không phải kết quả nghiên cứu UX.
  - Ý chính là phần lớn màn hình nên trung tính và màu đậm chiếm rất ít.
  - Ở màn bên trái, mắt đi thẳng đến nút Đặt lại.
  - Ở màn bên phải, nút vẫn màu đó nhưng phải tranh chỗ với bốn màu khác.
  - Màn có nhiều nội dung hình ảnh, như trang món ăn, thì ảnh đã mang màu nên giao diện càng cần trung tính.
  > nếu chỉ được giữ màu đậm ở một chỗ trên màn hình, bạn giữ chỗ nào?
- Ví dụ: bản nháp (hai màn hình đơn hàng)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SCHEMATIC. Bar first, then the two screens.

---

### COMPARE · One rule and a tool
- Kicker: Quy tắc
- Title: Contrast chữ
- Sub-line: WCAG 2.2 AA: 4.5:1 cho chữ thường, 3:1 cho chữ lớn và các phần mang nghĩa. Đo, đừng ước chừng.
- On-slide: WCAG 2.2 AA: **4.5:1** for body text, **3:1** for large text and anything that carries meaning. Two text samples with their measured ratios printed large. Check it, don't estimate it.
- Speaker notes:
  - Ở Layer 4 mình chỉ dạy một quy tắc và một thói quen chạy công cụ. Accessibility cần một buổi riêng, không vừa trong mười phút.
  - Quy tắc: WCAG 2.2 mức AA yêu cầu contrast tối thiểu 4,5:1 cho chữ thường và 3:1 cho chữ lớn. Chữ lớn là từ 24px, hoặc từ khoảng 18,5px nếu đậm. Thêm một quy tắc nữa (1.4.11): UI component cần để nhận ra control hoặc state, như viền của input, cần 3:1 so với nền liền kề.
  - Tỉ lệ không được làm tròn: 4,499:1 là trượt.
  - Mức này là bắt buộc phải đạt, và đây là quyết định hiếm hoi trên màn hình có đáp án đúng. Junior tranh luận bằng con số đã đo thì cuộc trò chuyện khác hẳn so với khi nói bằng sở thích.
  - Công cụ: bất kỳ công cụ đo contrast nào cũng cho bạn tỉ lệ khi bạn chọn màu chữ và màu nền. Tỉ lệ tính từ độ chói của hai màu. Bạn không cần nhớ công thức, chỉ cần có thói quen đo.
  - Hai mẫu chữ trên slide gần giống nhau. Mẫu đầu là xám #767676 trên nền trắng, đạt 4,54:1. Mẫu sau xám nhạt hơn một chút, #8A8A8A, chỉ đạt 3,45:1 và trượt cho chữ thường. Mắt thường khó thấy khác biệt, nhưng con số thì rõ.
  - Chữ trạng thái trên màn hình theo dõi đơn thường là xám trung bình trên nền trắng, trượt ngưỡng một chút mà không ai để ý, vì màn hình nhìn rất “êm”. Êm và đọc được dễ bị nhầm với nhau.
  - Về mức độ phổ biến: khảo sát WebAIM Million tháng 2/2026 thấy chữ contrast thấp trên 83,9% trang chủ của một triệu site hàng đầu (kiểm tra tự động, chỉ trang chủ, năm 2025 là 79,1%). Đó là lỗi phổ biến nhất trong số các lỗi họ đo.
  - Về tranh luận công thức: có ý kiến cho rằng tỉ số WCAG 2 không khớp cảm nhận và có đề xuất thay thế (APCA). Vị thế của nó trong WCAG 3 chưa chốt, và tỉ số WCAG 2 vẫn là phép thử chuẩn hiện nay.
  > con số contrast của chữ phụ trên màn hình của bạn là bao nhiêu?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Chữ trang trí có phải đạt không?” Chữ ngẫu nhiên, logo và chữ trong component bị vô hiệu được loại khỏi yêu cầu. Chữ mang thông tin thì phải đạt.
- 🎨 Visual hint: Two real text samples side by side, deliberately similar. Make the failing one look pleasant. Ratios printed beneath each in large mono, `--sienna` on the failing number only. No X, no tick. The number is the verdict. Có sẵn `assets/diagrams/contrast-flowchart.html` (cây quyết định 3:1 hay 4,5:1) để đi qua ngưỡng cần đạt.

---

### DIAGRAM · Not only colour
- Kicker: Trợ năng
- Title: Đừng chỉ dựa vào màu
- Sub-line: Đơn nào giao thất bại?
- On-slide: Status dots: normal, simulated deuteranopia, fixed with icon and label
- Speaker notes:
  - Ba đơn hàng chỉ khác nhau ở màu của chấm tròn.
  - Với người mù màu đỏ-lục, chấm xanh và chấm đỏ trông gần như cùng một màu.
  - Tỉ lệ rối loạn nhìn màu đỏ-lục khoảng 8% nam gốc châu Âu và 0,4% nữ (Birch 2012), thay đổi theo quần thể.
  - WCAG 1.4.1 yêu cầu màu không phải dấu hiệu duy nhất.
  - Màn thứ ba vẫn đọc được vì có icon và chữ trạng thái.
  - Ảnh giữa là mô phỏng theo mô hình Machado 2009, không thay được việc kiểm với người dùng thật.
  > trên concept của bạn, có thông tin nào chỉ được báo bằng màu?
- Ví dụ: bản nháp (danh sách đơn hàng)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SCHEMATIC. Three screens revealed in order; the middle one is a computed red-green simulation (Machado 2009).

---

### IMAGE · The desaturate test
- Kicker: A second tool you can keep
- Title: Grayscale test
- Sub-line: Bỏ hết màu, bạn còn biết bấm vào đâu không?
- On-slide: The tracking screen in greyscale
- Speaker notes:
  - Sau blur test là phép bỏ hẳn màu. Làm mờ hỏi cấu trúc còn không khi bỏ nội dung, grayscale hỏi hierarchy còn không khi bỏ màu.
  - Hai màn hình A và B có cùng nội dung, và chỉ một trong hai còn primary action nổi lên khi mất màu. Bạn nhìn hai màn hình xám và hỏi: button nào là primary? Ở màn hình đạt, câu trả lời vẫn rõ. Ở màn hình không đạt, mọi thứ chìm vào nhau.
  - Nếu primary action biến mất trong grayscale thì chỉ có màu đang giữ hierarchy, và màn hình không dùng được với bất kỳ ai không dựa được vào màu: người mù màu, người dùng ngoài nắng gắt, người dùng màn hình cũ.
  - Cách làm: trong công cụ thiết kế hoặc trình duyệt, bật chế độ grayscale, hoặc áp một lớp desaturate lên màn hình. Mất khoảng mười giây.
  - Giới hạn: phép thử chỉ kiểm hierarchy khi bỏ màu. Nó không thay được việc đo contrast hay kiểm với người dùng mù màu. NN/g và nhiều blog nêu phép thử này như một cách kiểm hierarchy, nhưng mình chưa tìm được nghiên cứu kiểm chứng riêng cho nó [to confirm].
  > khi bạn bỏ màu khỏi concept của mình, primary action còn nổi lên không?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Grayscale có thay được kiểm tra accessibility không?” Không. Nó chỉ cho bạn biết hierarchy có đang phụ thuộc vào màu không. Contrast và dấu hiệu không dựa vào màu vẫn cần kiểm riêng.
- 🎨 Visual hint: REAL. Tracking screen fully desaturated, full bleed or near it, no annotation. Next click restores colour at identical size and position. Two versions worth preparing: one where hierarchy survives, one where it collapses.

---

### IMAGE · Grab: Một màu mấy việc
- Kicker: Ví dụ Grab
- Title: Một màu mấy việc
- Sub-line: Màu xanh lá đang làm những việc gì?
- On-slide: Xanh đánh dấu mục đang chọn. Ưu đãi chưa dùng được chuyển sang xám nhạt.
- Speaker notes:
  - Mình nói mỗi màu một role. Trên app thật thì sao?
  > màu xanh lá đang làm những việc gì?
  - Trong các màn hình của phiên này, xanh lá xuất hiện ở primary button, mục đang chọn và trạng thái đúng giờ.
  - Cả ba đều theo hướng “đi tiếp, ổn”, nên có thể coi là một role rộng. Lớp có đồng ý không?
  - Ưu đãi chưa dùng được chuyển xám, kèm dòng chữ nói còn thiếu bao nhiêu, nên màu không phải dấu hiệu duy nhất.
  - Chữ xám nhạt đó có đọc được không là chuyện contrast. Mình chưa đo trên ảnh này [to confirm].
  - Đây là quan sát trên một phiên đặt hàng ngày 23/11/2026, không phải kết quả nghiên cứu người dùng.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: hai ảnh cạnh nhau bên trái (`assets/real-grab/`: delivery-options, offers), chữ bên phải. Câu hỏi hiện trước, nhận xét hiện khi bấm.

---

## 7. The Reveal

---

### IMAGE · Back to the start
- Kicker: The return
- Title: Concept lúc đầu
- Sub-line: Giờ bạn vẫn chọn nó chứ, và vì sao?
- On-slide: Three drawn example tracking screens (the mentee's own concepts may replace them), two picks ringed: the mentee's with "Lý do của bạn", the instructor's with "Lý do của mình"
- Speaker notes:
  - Bây giờ bạn vẫn chọn concept đó chứ, và vì sao? Mình đã đi qua bốn layer, nên bạn có từ vựng mà lúc đầu chưa có.
  - Ba màn hình trên slide là ví dụ vẽ sẵn cho cùng một việc: theo dõi đơn đang giao. Nếu bạn có concept của mình thì so trên concept đó.
  - Concept 1: bản đồ lớn, trạng thái chữ xám, bốn button cùng màu
  - Concept 2: giờ giao to nhất, một button primary
  - Concept 3: timeline đầy đủ, dòng nào cũng nặng như nhau
  - Giờ đọc lại lý do viết ở đầu buổi. Những thay đổi thường gặp:
  - Có người đổi concept, vì chạy các layer cho thấy concept ban đầu có lỗi nhóm hoặc primary
  - Có người giữ concept nhưng lý do đã khác: từ “trông gọn hơn” sang “nhóm rõ hơn”, hoặc “có một primary rõ”
  - Có người vẫn chọn theo cảm giác, và đó cũng là dữ liệu: layer nào bạn còn chưa dùng
  - Câu trả lời lần này thường tốt hơn, và khác biệt đó đáng được nói ra trước khi sang phần reveal. Ở đây không chấm đúng sai, chỉ xem lý do nào đã đổi từ cảm giác sang tiêu chí.
  - Không còn lý do viết lúc đầu thì phần này khó so sánh.
  > lý do của bạn bây giờ khác lý do lúc đầu ở chỗ nào?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Nếu em đổi ý hoàn toàn thì có sao không?” Không sao. Đổi ý vì có lý do mới là kết quả tốt nhất của bốn layer vừa rồi.
- 🎨 Visual hint: SCHEMATIC. Three phone mockups side by side, one per click: (1) map first, grey status, four equal buttons; (2) large arrival time, one primary button; (3) full timeline, every row equal. Same thin neutral frame on all three; concept 1 and 3 marked by caption colour.

---

### DIAGRAM · Kurosu and Kashimura, 1995
- Kicker: The finding
- Title: Hiệu ứng thẩm mỹ
- Sub-line: Đẹp thì dễ được tin là dễ dùng. Kurosu và Kashimura, 1995: 26 biến thể giao diện ATM. Độ hấp dẫn tương quan với độ dễ dùng cảm nhận, không đáng kể với các yếu tố dùng thật.
- On-slide: 26 ATM interface variations · appeal correlated with **perceived** ease of use, and not with **actual** usability factors
- Speaker notes:
  - Mình đã hỏi bạn vì sao chọn concept đó. Đây là điều đã xảy ra với bạn ở đầu buổi: một thiết kế trông đẹp được cảm nhận là dễ dùng hơn.
  - **Độ hấp dẫn và độ dễ dùng cảm nhận**
    - Kurosu và Kashimura (Hitachi, 1995): người tham gia chấm 26 biến thể giao diện ATM về độ hấp dẫn và độ dễ dùng, trước khi dùng thử. Độ hấp dẫn tương quan mạnh với độ dễ dùng cảm nhận (báo cáo r khoảng 0,59 [to confirm]).
  - **Độ hấp dẫn và độ dễ dùng thực tế**
    - Với các yếu tố dùng thật thì tương quan không đáng kể. Nghĩa là cái đẹp làm người ta nghĩ nó dễ dùng, nhưng không có nghĩa nó dễ dùng hơn thật.
    - Hai biểu đồ trên slide chỉ minh hoạ chiều của kết quả, không phải dữ liệu gốc, nên đừng trích hình như số liệu.
    - Về độ vững của kết quả: Tractinsky lặp lại ở Israel (1997) và thấy cùng mối quan hệ; Tractinsky, Katz và Ikar (2000) cho thấy nó còn sau khi người ta dùng thật. Tuy vậy tất cả đều là điểm tự chấm, không phải kết quả làm task, nên chưa chứng minh được cái đẹp gây ra điểm số.
    - Lưu ý cỡ mẫu: các nguồn ghi khác nhau (252 người theo NN/g, 156 sinh viên theo một bản tóm tắt khác). Chỉ con số 26 layout là khớp ở mọi nguồn.
    - Designer cũng tin như vậy, và bạn cũng đã tin như vậy ở đầu buổi.
    - Với người dùng, đây là điều có thật và hữu ích: thiết kế đẹp làm họ khoan dung hơn, nhưng sự khoan dung có giới hạn và vấn đề nghiêm trọng vẫn lộ ra. Với designer thì đây là cái bẫy, vì vẻ đẹp che vấn đề khỏi chính người đánh giá. NN/g cho rằng trong usability test, hiệu ứng này có thể che lỗi. Đó là quan sát của người làm nghề, chưa có nghiên cứu đối chứng, nên hãy coi đó là giả thuyết để kiểm trên concept của bạn.
  > lần gần nhất bạn khen một thiết kế đẹp, bạn đã thử dùng nó chưa?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Vậy làm đẹp là vô ích?” Không. Đẹp có giá trị thật với người dùng. Vấn đề là đừng dùng cảm giác đẹp để thay cho việc kiểm.
- 🎨 Visual hint: Two scatter plots on shared axes, drawn plainly. "Appeal vs perceived usability" steep and tight, `--sienna`. "Appeal vs actual usability" shallow and scattered, `--ink-muted`. Both are illustrative of the direction of the finding, not the study's data: label each "illustrative" in `--font-mono`. No chart junk, no gridlines beyond the axes.

---

### DIAGRAM · The floor rose
- Kicker: Why this matters now
- Title: Mặt bằng thẩm mỹ
- Sub-line: Màn hình nào cũng trông ổn thì bạn chọn bằng gì?
- On-slide: A signal only works while it separates the options. Looking fine no longer does.
- Speaker notes:
  - Cái đẹp được tin là dễ dùng, và bây giờ điều đó nguy hiểm hơn trước.
  - Hình dung hai đường phân bố chất lượng thị giác. Đường xám là trước đây: chất lượng trải rộng, có cái rất đẹp và có cái rất xấu, nên “trông đẹp” là một tín hiệu phân biệt được. Đường tím là bây giờ: các công cụ tạo sinh nâng mặt bằng thẩm mỹ lên cho mọi người, nên gần như thứ gì làm ra cũng “trông ổn”, và các điểm dồn sát phía cao.
  - Hệ quả: một tín hiệu chỉ hữu ích khi nó phân biệt được các lựa chọn. Khi mọi thứ đều trông ổn, “trông ổn” không còn phân biệt được gì. Đây là lý do cảm giác không còn đủ để đánh giá.
  - Designer chỉ dựa vào gu để đánh giá thì đã mất công cụ đánh giá duy nhất mà không hay.
  - Lưu ý: hình này là minh hoạ ý, không phải dữ liệu đo.
  - Concept bạn chọn lúc đầu cũng nằm trong vùng “trông ổn”, nên cảm giác không giúp bạn phân biệt nó với hai concept còn lại. Concept do AI vẽ hay do bạn vẽ thì tiêu chí vẫn như nhau.
  > nếu concept bạn chọn lúc đầu do AI vẽ, bạn sẽ đánh giá nó khác đi ở chỗ nào?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Vậy gu của designer không còn giá trị?” Gu vẫn là điểm xuất phát tốt để đưa ra phương án. Nhưng nó không đủ để phân xử giữa các phương án.
- 🎨 Visual hint: A distribution curve of "visual quality" shown twice: a wide, low old curve in `--ink-muted`, and a compressed curve piled against the ceiling in `--sienna`. Nothing beneath the curves.

---

## 8. Layer 5 · Components

---

### SECTION DIVIDER · Layer 5
- Kicker: Layer 05
- Title: Components
- On-slide: Vì sao nó tồn tại?
- Speaker notes:
  - Layer 5 nặng nhất, gần nhất với những chuyện làm bạn bực hằng ngày, và đáng dành thêm thời gian.
  - Layer 5 hỏi: component này vì sao tồn tại, và khi nào không nên dùng nó. Component là các khối dựng sẵn như button, input, navigation bar, card.
  - Layer này có bốn ý:
  - Luật về sự quen thuộc (Jakob): người dùng muốn sản phẩm của bạn hoạt động giống những thứ họ đã biết
  - Component có lý lẽ được thừa hưởng, kể cả tám state
  - Luật Tesler: độ phức tạp chỉ chuyển chỗ
  - Cách xử lý khi component thật sự tệ
  - Layer này đụng đến quan hệ trong team, vì bạn đang học cách đánh giá công việc của người quản lý mình, hoặc của team design system. Vì vậy phần cuối của layer có một slide về cách nói: hỏi, đừng kết tội.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Em chưa dùng design system bao giờ thì layer này có áp dụng không?” Có. Bất kỳ button, input, hay card nào bạn dùng lại ở nhiều chỗ đều là component, dù team có gọi nó là gì.
- 🎨 Visual hint: Five-plane locator, plane 5 in `--sienna`.

---

### COMPARE · Jakob's Law
- Kicker: Familiarity
- Title: Jakob’s Law
- Sub-line: Người dùng mang thói quen từ app khác sang app của bạn.
- On-slide: LEFT a conventional control. RIGHT a novel one doing the same job
- Speaker notes:
  - Layer 5 bắt đầu bằng một luật về sự quen thuộc. Người dùng dành phần lớn thời gian ở các sản phẩm khác, nên họ muốn sản phẩm của bạn hoạt động giống những thứ họ đã biết. Đây là Jakob’s Law của Jakob Nielsen.
  - **Bên trái**
    - Một toggle quen thuộc: tròn trượt trái phải, người dùng không cần học.
  - **Bên phải**
    - Một component lạ bắt người dùng tốn thời gian học, và muốn đáng thì bạn phải chỉ ra được lợi ích. Bên phải mua được gì? Thường là không có gì mà designer nói ra được ngoài “nhìn khác biệt”.
    - Luật này không cấm sáng tạo. Nó chỉ yêu cầu bạn biện minh được cho lựa chọn của mình: khác biệt này mang lại lợi ích gì cho người dùng, và lợi ích đó có lớn hơn chi phí học không?
    - Về nguồn: Nielsen nói ông phát biểu luật này năm 2000 và nêu lại năm 2023 với ví dụ ô tìm kiếm: nhìn thấy rõ, nằm ở trên, tốt nhất ở bên phải. Luật nói về việc nhất quán với quy ước, không nói quy ước nào cũng đúng, và không đi kèm con số nào.
  > component nào trong concept của bạn khác thói quen người dùng, và bạn gọi tên được lợi ích của nó chưa?
- Ví dụ: bản nháp (một designer tự vẽ date picker dạng vòng tròn cho form đặt lịch, trong khi cả team lẫn người dùng đã quen lịch dạng grid. Người dùng mất thời gian hiểu cách chọn, và không có lợi ích nào bù lại.)
- Câu hỏi hay gặp: “Vậy không bao giờ được làm khác?” Được, khi lợi ích rõ và đo được. Quy ước cũng từng là thứ mới ở một thời điểm nào đó.
- 🎨 Visual hint: SCHEMATIC, matched frames, same task in each. LEFT a standard control drawn from the kit. RIGHT the same function as an invented control. Neither marked. Let the mentee work out which one they'd rather hand to a user.

### IMAGE · Grab: Checkbox chọn một
- Kicker: Ví dụ Grab
- Title: Checkbox chọn một
- Sub-line: Ô vuông này cho bạn chọn mấy cái?
- On-slide: “Optional, max 1” đi cùng ô vuông. Thói quen chung: ô vuông chọn nhiều, ô tròn chọn một.
- Speaker notes:
  - Jakob’s Law nói người dùng mang thói quen từ app khác sang. Đây là một chỗ để kiểm.
  > nhìn hình dạng thôi, bạn nghĩ chọn được mấy cái?
  - Loại Kem ghi “max 1”, Trà đá ghi “max 2”, nhưng cả hai đều dùng ô vuông. Giới hạn chỉ nằm ở label nhỏ bên phải.
  - Một lý do có thể: một component dùng chung cho mọi nhóm tuỳ chọn. Đây là Tesler: team đỡ một component, người dùng gánh việc đọc label. Mình đoán, chưa có nguồn.
  - Cách hỏi như đã nói: “nhóm chọn một có nên dùng ô tròn không, hay có ràng buộc nào em chưa biết?”
  - Đây là quan sát trên một phiên đặt hàng ngày 23/11/2026, không phải kết quả nghiên cứu người dùng.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: một ảnh crop bên trái (`assets/real-grab/`: item-options), chữ bên phải. Câu hỏi hiện trước, nhận xét hiện khi bấm.

---

### DIAGRAM · A component is inherited reasoning
- Kicker: What's baked in
- Title: Component có sẵn
- Sub-line: Đã có người nghĩ giúp bạn rồi.
- On-slide: Default · hover · focus · active · disabled · loading · error · empty
- Speaker notes:
  - Quen thuộc có giá trị, và đó cũng là lý do một component có sẵn đáng giá. Dùng hệ thống có sẵn là tái sử dụng suy nghĩ của người khác, không phải bị bó buộc sáng tạo. Hiểu vậy thì design system hết là một cái lồng.
  - **Tám state**
    - Một component thật cần được định nghĩa ở nhiều state: default, hover, focus, active, disabled, loading, error, empty. State là thứ junior hay bỏ qua.
    - State bị thiếu thì developer phải tự ứng biến, nghĩa là designer đã ngừng quyết định giữa chừng. Một button từ thư viện công khai thường có khoảng ba trong tám state ở bản thiết kế đầu [to confirm].
    - Component chỉ được định nghĩa ở state default là một bức tranh, chưa phải một component. Lưu ý: mức độ cần đủ tám state phụ thuộc loại component; một label tĩnh không cần loading.
    - Trên slide, các state phải khác nhau nhìn thấy được: viền nhạt cho disabled, nét đứt cho loading và empty.
  - **Một component thật**
    - Đằng sau những chỗ trông lạ của component thường có lý do. Ví dụ date input của GOV.UK: ba ô riêng cho ngày, tháng, năm, và date picker không phải cách nhập duy nhất.
    - Một trường hợp đã công bố: năm 2020, đội GOV.UK đổi input số từ type="number" sang type="text" inputmode="numeric", vì trình đọc màn hình báo ô không có label, phần mềm đọc chính tả không điền được, và Chrome nuốt chữ cái mà không báo. Bằng chứng ở đây là lỗi trình duyệt và trợ năng chứ không phải dữ liệu người tham gia (blog GDS, 24/2/2020).
    - Vậy một component trông “thừa” hay “lạ” có thể đang giữ một lý do mà bạn chưa biết.
  > component của bạn có bao nhiêu trong tám state?
- Ví dụ: bản nháp (một file Figma chỉ có button ở state default và hover, và developer tự quyết định disabled và loading.)
- Câu hỏi hay gặp: “Em có phải thiết kế đủ tám state cho mọi component không?” Không cần vẽ hết, nhưng cần quyết định hết. Bạn có thể ghi “disabled: dùng token chung” thay vì vẽ.
- 🎨 Visual hint: SCHEMATIC. One button exploded into its eight states in a grid, each labelled in mono. Default drawn solid. The other seven drawn in `--sienna` hairline outline only, so what's usually missing is literally an outline waiting to be filled. Có thể thêm ảnh component thật của GOV.UK từ `assets/real-layer-5-components/` (button, date input, character count) bên cạnh grid tám state, để thấy một component thật nằm ở đâu trong grid đó.

---

### DIAGRAM · Tesler's Law
- Kicker: The best law for this conversation
- Title: Tesler’s Law
- Sub-line: Độ phức tạp không biến mất, chỉ là ai đó phải gánh.
- On-slide: Either the user absorbs it, or the system does.
- Speaker notes:
  - Trong các cuộc trao đổi với developer và BA, đây là luật hữu ích nhất của buổi. Tesler biến một cuộc tranh luận về gu thành một câu hỏi về việc ai gánh.
  - **Độ phức tạp nằm ở người dùng**
    - Câu “mình nghĩ cái này nên đơn giản hơn” dễ bị phản đối: đơn giản với ai, theo tiêu chí nào? Vì độ phức tạp không tự biến mất, nếu bạn bỏ nó khỏi màn hình thì nó đã chuyển đi chỗ khác.
  - **Độ phức tạp nằm ở hệ thống**
    - Cách đặt khác: “Độ phức tạp này phải nằm ở đâu đó, và hiện giờ nó nằm ở người dùng. Mình để nó nằm ở phía mình được không?” Kỹ sư dễ đồng ý với cách đặt này, vì họ vốn đã nghĩ theo cách đó: mỗi tính năng là một chi phí, và câu hỏi là ai trả.
    - Hai khối vuông trên slide có cùng kích thước: độ phức tạp không nhỏ đi, nó chỉ đổi chỗ.
    - Về nguồn: Larry Tesler nêu ý này ở Xerox PARC vào giữa thập niên 1980, và lời giải thích của chính ông có trong phỏng vấn của Dan Saffer (Designing for Interaction, 2010). Lập luận “một kỹ sư tốn thêm một tuần để hàng triệu người đỡ mất mỗi người một phút” là lập luận của ông, không phải số liệu. Bruce Tognazzini phản biện một phần: khi công cụ đơn giản hơn, người ta nhận những việc phức tạp hơn. Đây là nguyên tắc thiết kế, không phải luật đo được.
  > độ phức tạp trên màn hình của bạn đang nằm ở ai?
- Ví dụ: bản nháp (form đăng ký bắt người dùng tự nhập mã vùng, trong khi hệ thống có thể suy ra từ số điện thoại. Người dùng gánh việc mà hệ thống làm được, với chi phí là vài dòng code.)
- Câu hỏi hay gặp: “Lúc nào nên để người dùng gánh?” Khi việc đó cho họ quyền kiểm soát họ thật sự muốn, hoặc khi chi phí để hệ thống gánh quá cao so với lợi ích. Quan trọng là bạn quyết định có chủ ý.
- 🎨 Visual hint: SCHEMATIC. A single mass on a beam between two labelled ends, "user" and "system". Shown twice: mass at the user end, mass at the system end. Identical mass in both, `--ink` fill. The beam tilts; the mass never shrinks.

---

### DIAGRAM · The hard case
- Kicker: What if it's actually bad?
- Title: Khi component khó hiểu
- Sub-line: Đừng vội nghĩ là tại mình.
- On-slide: TWO POSSIBILITIES: **The component is well-reasoned** and you haven't learned to read it · **The component is sloppy** and your confusion is accurate. ONE TEST: run the five layers on the component itself.
- Speaker notes:
  - Component là lý lẽ được thừa hưởng. Vậy nếu lý lẽ đó tệ thì sao? Component đôi khi tệ thật, hệ thống không phải lúc nào cũng đúng.
  - **Hai khả năng**
    - Khi một component làm bạn bối rối, có hai khả năng. Một là component có lý lẽ tốt và bạn chưa học cách đọc nó. Hai là component cẩu thả và sự bối rối của bạn là chính xác.
    - Đây lại là Gulf of Evaluation, ở một bậc cao hơn: bạn không đánh giá được màn hình và cũng không đánh giá được hệ thống tạo ra nó. Cách hợp lý là chưa vội tin, cũng chưa vội chê. Sự bối rối là dữ liệu, không phải kết luận.
  - **Chạy năm layer lên chính component**
    - Spacing bên trong có nằm trên scale không, và có một primary rõ không? Chữ có lấy từ cùng scale không? Color role và contrast có giữ ở mọi state không, và mọi state có được định nghĩa không?
    - Nếu các quyết định hợp lý thì chỗ hổng nằm ở bạn. Đó là chuyện học thêm, tức là tin tốt.
    - Nếu có hai quyết định không hợp lý thì chỗ hổng nằm ở component, và bạn có ngôn ngữ cụ thể thay cho một cảm giác mơ hồ.
    - Trên slide: layer 2 và 5 “không resolve”, nghĩa là component chưa trả lời được câu hỏi của layer đó.
    - Ví dụ thật: date input của GOV.UK, vì lịch sử thiết kế của nó đã được công bố. Ví dụ [to confirm]: một designer thấy dropdown của thư viện công khai khó hiểu, chạy năm layer và thấy disabled state không đạt contrast.
    - Lưu ý: mình chưa tìm được trường hợp nào đã công bố về việc giữ nguyên hay ghi đè component chuẩn và kết quả, nên tình huống dropdown là minh hoạ tự soạn.
    - Hôm nay mình soi ba thứ, và đây là cái thứ ba: màn hình bạn không làm ra, concept bạn vẽ, và thư viện component nằm bên dưới cả hai. Vẫn dùng một công cụ đó.
  > component nào bạn thấy khó hiểu, và hai layer nào không resolve?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Nếu component tệ thật thì em sửa luôn được không?” Trước hết hỏi team design system. Slide tiếp theo nói cách hỏi.
- 🎨 Visual hint: SCHEMATIC. The five-plane stack rotated ninety degrees and aimed at a single component instead of a screen, so the instrument is visibly being reused. Two of the five planes flagged in `--sienna` with mono labels reading "doesn't resolve". The other three plain.

---

### MILESTONE · Discussion: Mai phải giao rồi
- Title: Activity
- On-slide:
  - Sub: Component của team khó hiểu mà mai phải giao. Bạn dùng nó hay làm cái mới?
- Kiểu thảo luận: Tình huống khó
- Speaker notes:
  - Component khó hiểu thì chưa chắc tại bạn. Nhưng deadline thì không chờ mình tìm hiểu xong.
  - Component của team khó hiểu mà mai phải giao. Bạn dùng nó hay làm cái mới? Chọn một phe rồi nói lý do trong một câu.
  - Câu trả lời hay gặp:
  - Dùng cái có sẵn cho kịp, ghi lại chỗ khó hiểu để hỏi sau
  - Làm cái mới cho đúng ý, nhưng developer phải bảo trì thêm một component
  - Hỏi người làm design system ngay trong hôm nay
  - Sửa nhẹ cái có sẵn, rủi ro là lệch với chỗ khác
  - Hỏi tiếp: nếu chọn dùng tạm, bạn ghi lại ở đâu để tuần sau không quên?
  - Dù chọn phe nào, bạn cũng sẽ cần hỏi lại team. Slide sau là cách hỏi.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Nền tím; line-art hai người trò chuyện, ký hiệu trong bong bóng theo nội dung.

---

### STATEMENT · The guardrail
- Kicker: Say this out loud
- Title: Ask.\n*Don't indict.*
- On-slide: > *"I ran our button against these five checks and the internal spacing and the disabled state don't resolve for me. Can you walk me through the reasoning?"*
- Speaker notes:
  - Vừa rồi bạn đã chạy năm layer lên một component. Nói kết quả ra thì cần cẩn thận, vì chuyện này đụng đến quan hệ trong team.
  - **Câu hỏi**
    - “Mình chạy button của team qua năm check này, spacing bên trong và disabled state chưa hợp lý với mình. Anh chị giải thích giúp mình lý do được không?” Câu này làm một junior trông cẩn thận. Nó nêu quan sát cụ thể (spacing, disabled state) và mời giải thích.
  - **Câu kết tội**
    - Cùng một quan sát, nếu nói thành “design system của mình hỏng” thì họ sẽ bị xem là người gây rắc rối, và điều đó được nhớ lâu hơn chuyện họ đúng hay sai.
    - Junior nói đúng mà không ai muốn làm việc cùng thì cũng chẳng được gì.
    - Cấu trúc câu hỏi tốt: nói bạn đã làm gì, nêu quan sát cụ thể, mời người kia giải thích. Cách này có hai kết quả tốt: hoặc bạn học được lý do bạn chưa biết, hoặc team nhận ra một lỗi, và cả hai đều không làm ai mất mặt.
    - Đây là lý do câu hỏi này đặt ngay sau slide “bối rối là dữ liệu”: bối rối là lý do để hỏi, chưa phải lý do để kết luận.
  > bạn sẽ nói điều mình thấy ở component khó hiểu của bạn thành câu hỏi như thế nào?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Nếu em hỏi mà họ không trả lời thì sao?” Đó cũng là một dữ liệu: có thể lý do chưa được ghi lại. Lúc này bạn có thể đề xuất ghi lý do vào tài liệu của component.
- 🎨 Visual hint: Two speech bubbles using the deck's series bubble shape. The question in `--sienna`, open and generously sized. The accusation in `--ink-ghost`, smaller and tighter. Same words are not used in both; the contrast is in the framing, not the volume.

---

### STATEMENT · Dev sentence 05
- Kicker: Say this
- Title: *"Our button already handles\ndisabled and loading. If I make\na new one, we maintain two\nof them forever."*
- On-slide: all five sentences, stacked small beneath
- Speaker notes:
  - Đây là câu thứ năm, và là câu cuối của chuỗi câu nói với developer: “Button hiện có đã xử lý disabled và loading. Nếu mình làm cái mới, team phải bảo trì hai cái mãi mãi.”
  - Vì sao câu này tốt:
  - Nó nêu một chi phí cụ thể (bảo trì hai cái), điều developer vốn quen cân nhắc
  - Nó nói điều component hiện có đã làm (disabled, loading), nên không phải phê bình
  - Nó cho thấy bạn đã kiểm tra component trước khi đề xuất làm mới
  - Sau khi bấm, năm câu nằm cạnh nhau thành một bộ: nhóm theo scale, primary theo contrast, ba size hai weight, đỏ là error, và component có sẵn. Bạn thử tìm xem có câu nào chứa chữ “trông” không. Không có câu nào cả.
  - Cách dùng bộ năm câu: mỗi layer là một câu hỏi, và mỗi câu là một câu trả lời ngắn. Khi cần bảo vệ một quyết định, bạn không cần cả bài lập luận, bạn chỉ cần câu ứng với layer đó.
  > câu nào trong năm câu này bạn thấy khó nói nhất với developer của mình?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Em nhớ năm câu này thế nào?” Không cần nhớ nguyên văn. Cần nhớ cấu trúc: nêu quy tắc hoặc role, nêu hậu quả hoặc chi phí, không dùng chữ “trông”.
- 🎨 Visual hint: The fifth series bubble, filled. Beneath it the four earlier bubbles shown small and complete, so the set reads as a finished collection. This is the payoff for repeating the same bubble all session.

---

## 9. Close

---

### DIAGRAM · The screen, all five layers
- Kicker: What we did to it
- Title: Trước và sau
- Sub-line: Vẫn từng đó thứ trên màn hình, chỉ khác năm quyết định.
- On-slide: The tracking screen in six states, left to right: original, then after each layer
- Speaker notes:
  - Cả buổi mình chỉ làm việc trên một màn hình, và đây là kết quả. Sáu màn hình: gốc, rồi sau từng layer.
  - **Gốc và Space**
    - Gốc là bản chưa sửa. Sau layer 1, các nhóm đã rõ, chỉ nhờ spacing.
  - **Hierarchy và Type**
    - Sau layer 2, status đã dẫn đầu. Sau layer 3, chữ đã gọn về ba size, hai weight.
  - **Colour và Component**
    - Sau layer 4, màu đã có role. Sau layer 5, component đã dùng lại phần có sẵn.
    - Không có element, chữ hay ảnh nào được thêm vào. Mọi khác biệt đều đến từ năm quyết định theo thứ tự. Không cần thêm gì, chỉ cần quyết định đúng thứ tự.
    - Sửa spacing trước làm lộ ra vấn đề hierarchy. Các layer chạy theo thứ tự đọc, và bạn vừa thấy điều đó xảy ra thay vì chỉ nghe kể.
    - Lưu ý: đây là màn hình dựng lại để dạy, các bước sửa là minh hoạ chứ không phải kết quả đo người dùng.
  > bước nào làm màn hình thay đổi nhiều nhất trong mắt bạn?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Bước nào quan trọng nhất?” Không có bước nào quan trọng nhất. Bước trước mở đường cho bước sau, nên cái quan trọng là thứ tự.
- 🎨 Visual hint: REAL. Six thumbnails of the same screen in a row, each labelled in mono with the layer just applied. The progression must be legible at a glance from across a table. This is the deck's closing image and worth building carefully.

---

### TWO-COLUMN · Two outputs
- Kicker: What you take away
- Title: Hai output của buổi
- Sub-line: Bạn làm gì, và vì sao làm vậy.
- On-slide: LEFT **Decision sheet** what changed · which layer · which rule · the sentence you'd say to a dev. RIGHT **Token set** spacing scale · type scale · colour roles · what's still undefined
- Speaker notes:
  - Phần thực hành sắp tới cho ra hai thứ, và cả hai đều đi tiếp sang buổi khác. Slide này cho thấy vị trí của buổi trong chuỗi: Information, Concept, UI Fundamentals, rồi UI Foundations trên Figma.
  - Concept đã chọn chưa phải phần quan trọng nhất, vì ai cũng cho xem được một concept. Có lý do thì mới tranh luận được cho ra việc.
  - **Token set**
    - Là hệ thống ngầm của một màn hình thật, được đo ra và viết xuống: các giá trị spacing, font size, role màu, và những thứ còn thiếu. Ở bài tập về nhà, bạn đo một màn hình tham chiếu rồi vẽ lại với theme của product để có bảng token này. Nó là đầu vào cho nhiệm vụ 1 của buổi Figma, nơi chúng trở thành variables, và giúp công cụ tạo sinh không tự bịa ra một hệ thống riêng ở mỗi màn hình.
  - **Decision sheet**
    - Mỗi layer một dòng: quyết định, layer, luật, và câu nói với developer. Là đầu vào cho critique, nơi câu hỏi chuyển từ “bạn có thích không” sang “lý do được nêu có đứng vững không”.
    - Giá trị dài hạn: viết được hệ thống ngầm ra thành văn bản thì bạn có ích cho cả team, không chỉ cho bài tập này.
  > dòng nào trong decision sheet của bạn sẽ khó viết nhất?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Token set có phải là design system không?” Chưa. Nó là phần nhỏ nhất của một design system: các giá trị nền. Buổi Figma sẽ đưa chúng vào công cụ.
- 🎨 Visual hint: The deck uses `assets/diagrams/series-map.html` (vị trí bài trong chuỗi, hai output, và token set là input của task đầu tiên bên Figma) in place of the two hand-drawn document specimens. The specimens remain in the slide file, hidden.

---

### STATEMENT · The one thing
- Kicker: Tổng kết
- Title: Bạn sẽ dành phần lớn sự nghiệp để đánh giá công việc bạn không làm ra.
- Sub-line: Lần tới ngồi trong buổi review, bạn có điều để nói ngoài “em thấy chưa ổn lắm”.
- On-slide: The five layers are not a checklist for making screens. They're how you form an opinion you can defend.
- Speaker notes:
  - Đây là câu trả lời cho phụ đề ở trang bìa: bạn sẽ dành phần lớn sự nghiệp để đánh giá công việc mình không làm ra.
  - Mọi thứ hôm nay đều bắt đầu từ cái có sẵn: màn hình bạn không làm, concept bạn vẽ từ process map, component của người khác. Không thứ nào bắt đầu từ trang trắng, và công việc thật cũng vậy. Ngay cả khi bạn làm một màn hình mới, nó sẽ nằm trong một sản phẩm có sẵn.
  - Năm layer không phải checklist để làm màn hình. Nó giúp bạn có một ý kiến bảo vệ được bằng lý do cụ thể, điều mà không nhiều người làm được.
  - Nhắc lại bốn thứ lớp mang đi:
  - Một thứ tự nhìn: nhóm, hierarchy, chữ, màu, component
  - Chẩn đoán đi lên: lỗi ở layer thấp thường bắt nguồn từ layer cao
  - Phạm vi của luật: kiểm luật đo cái gì trước khi viện dẫn
  - Câu nói với developer: lý do bằng ràng buộc và chi phí, không bằng “trông”
  - Lưu ý nhỏ: đừng dùng năm layer như một bài kiểm tra pass hay fail. Dùng nó để hỏi.
  > ý kiến nào về công việc của người khác mà sau buổi này bạn bảo vệ được tốt hơn?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Sau buổi này em nên làm gì đầu tiên?” Lấy một màn hình đang làm hoặc đang review, chạy năm layer, và viết một câu cho layer đầu tiên không ổn.
- 🎨 Visual hint: SCHEMATIC. The three surfaces from the session as three small specimens (a grid of screens, one screen, one component), all three feeding into the five-plane instrument in `--sienna`. The instrument is the constant; the surfaces change.

---

## 10. Homework

---

### DIAGRAM · Homework
- Kicker: After the session
- Title: Bài tập về nhà
- Sub-line: Vẽ lại một màn hình thật bằng theme của bạn.
- On-slide: **01 · Reference screen** · **02 · Five-layer audit** · **03 · Redraw with your theme** · **04 · Three forced changes**
- Speaker notes:
  - Bài tập về nhà là vẽ lại một màn hình thật với theme của product bạn, để học cách người ta sắp xếp layout và áp dụng UI. Thời gian khoảng 2 đến 3 giờ.
  - **Màn hình tham chiếu**
    - Chọn một màn hình thật cùng loại tác vụ với product, không nhất thiết cùng ngành. Chụp ảnh, ghi nguồn, và viết một câu về công việc của màn hình trước khi vẽ. Câu này giúp bạn học lập luận của bản gốc, không chỉ chép hình.
  - **Đo bằng năm layer**
    - Chỉ đo, chưa vẽ. Mỗi layer một dòng, có số thật: gap đo được và có nằm trên scale không, primary element, số font size và weight, role từng màu và contrast chữ phụ, component có sẵn.
  - **Vẽ lại với theme của bạn**
    - Giữ cách nhóm và hierarchy của bản gốc, thay token bằng token của product: màu theo role, font, spacing scale. Spacing nằm trên scale 8, tối đa ba font size và hai weight, mỗi màu một role.
    - Viết token ra thành một bảng và ghi ít nhất một thứ chưa được định nghĩa. Bảng này là đầu vào cho buổi Figma.
  - **Ba chỗ phải đổi**
    - Tìm ba chỗ mà theme của bạn buộc bạn làm khác bản gốc. Ví dụ màu brand không đạt contrast ở chỗ bản gốc dùng xám, hoặc font rộng hơn làm dòng ngắt khác đi. Mỗi chỗ ghi bản gốc làm gì, bạn đổi gì, thuộc layer nào và vì sao.
    - Cuối cùng, viết hai câu nói với developer cho hai layer bản gốc làm tốt nhất.
    - Bản vẽ lại chỉ để học. Không dùng nguyên cho product thật và không đăng công khai, trừ khi nguồn là design system mở có giấy phép và đã ghi nguồn.
  > màn hình bạn định chọn làm công việc gì cho người dùng, và theme của bạn có thể buộc bạn đổi quyết định nào?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Em chép nguyên layout có được không?” Được khi để học. Nhưng viết một câu về công việc của màn hình trước, để bạn chép cả lập luận chứ không chỉ chép hình.
- 🎨 Visual hint: Four numbered cards in a row (Design System Card Row), the redraw card emphasised in `--ink` fill with the number in `--yellow`. No specimen.


---

## 11. End

---

### END
- Title: UI Fundamentals
- Subtitle: Judging design decisions you didn't make.
- On-slide: Winnie Nguyen · 2026
- Speaker notes:
  - Cảm ơn bạn. Bài tập về nhà nằm ở slide trước, và cả hai output (decision sheet và token set) đều là đầu vào cho buổi Figma.
  - Ý chính: bạn sẽ dành phần lớn sự nghiệp để đánh giá công việc bạn không làm ra, và năm layer là cách để ý kiến của bạn bảo vệ được.
  - Nếu bạn gặp một câu hỏi lớp chưa trả lời được, ghi lại và gửi trước buổi tiếp theo.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Same visual language as the cover, quieter. The tracking screen now shown in its corrected state, small.
