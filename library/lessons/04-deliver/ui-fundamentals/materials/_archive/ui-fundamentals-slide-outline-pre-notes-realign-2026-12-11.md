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

> **90-minute version, 44 slides.**
> Arc: Open → The Frame → Layers 1 to 4 → The Reveal → Layer 5 → Close → Practice → Homework.
> Five teaching layers, each running the same four-beat pattern: the question it answers, the principle (schematic), the worked example (real), the sentence you say to a dev. That repetition is deliberate and should not be varied for interest.
> **The reveal sits at slide 30, not slide 4.** The Aesthetic-Usability Effect only works if students have already been caught by it in the opening. Do not move it earlier.
> **The tracking screen appears in every layer**, each time with all previous layers already corrected. By Layer 5 the students have watched one screen repaired in front of them. That cumulative build is the deck's spine and is also what proves the reading-order claim visually.
> Ten text-only slides out of 44, and half of those carry a small specimen. Every remaining slide shows something.
> **Pacing:** 44 slides across 70 minutes of teaching, so roughly 1.6 minutes each. That is faster than a text deck and it should be. A specimen slide is looked at, not read, and several are questions answered in fifteen seconds. The slides that need to breathe are the map problem, the blur test, the Kurosu finding and the closing six-state progression; take time on those and move briskly through the rest.
> Every slide lists on-slide content separately from speaker notes; keep the two from merging back together when building the deck.

---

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
  - Một khung năm layer để nhìn màn hình: nhóm, thứ bậc, chữ, màu, component
  - Mỗi layer kết thúc bằng một câu bạn nói được với developer
  - Một phần reveal giải thích vì sao ta hay tin “đẹp là dễ dùng”
  - Practice: chạy năm layer lên chính concept bạn vẽ
  - Phụ đề của bài sẽ được giải thích ở cuối buổi. Màn hình trên ảnh bìa là màn hình theo dõi đơn hàng, và mình sẽ quay lại đúng màn hình này ở mọi layer.
  - Ảnh bìa: ảnh bàn tay cầm điện thoại từ Pexels (Pexels License), ghép màn hình theo dõi đơn hàng của bài vào.
- Ví dụ: Không cần. Slide mở đầu, chưa có khái niệm.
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
  > Trước khi vào phần này, mỗi bạn chọn một concept theo cảm giác và viết lý do một câu vào chat.
  - Lý do viết ra bây giờ sẽ được đọc lại ở slide “Back to the start”. Nếu không có lý do ban đầu, phần reveal mất sức nặng, vì lớp không thấy lý do của mình đã đổi từ cảm giác sang tiêu chí.
  - Lúc đầu buổi, bạn và mình đều chọn concept theo cảm giác. Chuyện này ngày càng dễ xảy ra, và lý do nằm ở hai khoảng cách mà Don Norman mô tả trong sách The Design of Everyday Things. Ý gốc là về cách người dùng tương tác với hệ thống, mình áp ngược lại cho designer.
  - **Gulf of Execution**
    - Là khoảng cách giữa điều bạn muốn làm và việc làm được nó. Ngày trước, muốn có một màn hình phải biết dùng công cụ vẽ, mất nhiều giờ, và tay nghề quyết định chất lượng. Vì vậy một junior khó làm ra sản phẩm giống senior.
    - Bây giờ khoảng cách này gần như bằng không: một câu lệnh đã đủ ra màn hình có spacing đều và màu hợp lý.
  - **Gulf of Evaluation**
    - Là khoảng cách giữa điều màn hình hiện ra và việc hiểu nó có đúng không. Bạn nhìn ba phương án và phải quyết định cái nào đúng, vì sao.
    - Khoảng cách này chưa ai thu hẹp giúp mình. Công cụ làm ra nhanh hơn không làm bạn đánh giá giỏi hơn. Ngược lại, khi mọi phương án đều trông ổn, việc phân biệt chúng còn khó hơn trước.
    - Điều cần mang về: nút thắt của công việc đã chuyển từ làm ra sang đánh giá.
  > lần gần nhất bạn chọn giữa hai phương án, bạn dựa vào điều gì?
- Ví dụ: bản nháp (designer nhận ba phương án màn hình thanh toán trong năm phút, rồi mất cả buổi chiều vẫn chưa nói được vì sao chọn cái nào. Thời gian làm ra…)
- Câu hỏi hay gặp: “Vậy AI không giúp đánh giá được sao?” AI nêu nhận xét được, nhưng nhận xét đó cần bạn kiểm lại. Để kiểm lại, bạn vẫn phải có tiêu chí, và đó là điều buổi này cho bạn.
- 🎨 Visual hint: SCHEMATIC. Two identical gap diagrams side by side: a figure glyph on one bank, a screen glyph on the other, the gap drawn as a measured span. LEFT span almost closed, annotated in `--sienna`. RIGHT span at full original width, same annotation style, unchanged. The two spans must be visibly the same drawing so the difference reads as width alone.

---

### STATEMENT · Where the value went
- Kicker: The consequence
- Title: Ai cũng làm ra được một màn hình. Người ta cần bạn biết nó đã ổn chưa.
- On-slide: nothing
- Speaker notes:
  - Làm ra thì đã dễ, còn đánh giá thì chưa. Từ đó có một hệ quả mình muốn nói thẳng.
  - Trước đây làm ra màn hình là thứ khan hiếm, nên người ta trả tiền cho việc đó. Bây giờ nó không còn khan hiếm nữa. Thứ còn khan hiếm là người đánh giá được: nhìn một màn hình và nói đúng chỗ sai, đúng lý do.
  - Câu này khó nghe với người có chức danh designer và dành cả ngày để làm ra sản phẩm. Vì vậy mình để slide trống để bạn tự đọc, không giải thích thêm.
  - Cách nói để không gây hoang mang: đây không phải chuyện nghề designer biến mất. Phần việc làm ra vẫn còn, nhưng nó không còn là chỗ tạo ra khác biệt giữa người này với người khác. Khác biệt nằm ở chất lượng của quyết định.
  - Một cách hình dung: trước đây một người cầm bút vẽ nhanh là người có lợi thế. Bây giờ ai cũng có bút nhanh, lợi thế chuyển sang người biết nên vẽ gì và vẽ như vậy có đúng không.
  - Đánh giá cần những tiêu chí gọi được tên. Phần còn lại của buổi là các tiêu chí đó.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Vậy em có nên bỏ việc luyện làm ra không?” Không. Làm ra vẫn là cách học nhanh nhất để thấy các quyết định. Chỉ là đừng dừng ở đó.
- Speaker notes:
  - Có một cách đo bài học có tác dụng hay không: ở mỗi layer, bạn có nói được lý do bằng một câu với developer không.
  - Vì sao lại là developer? Vì họ là người đọc lý do của bạn không bị ảnh hưởng bởi cảm giác thiết kế. Họ cần biết nên làm gì và vì sao, và họ sẽ hỏi lại nếu lý do mơ hồ. Một lý do chịu được câu hỏi của developer thì thường chịu được cả stakeholder.
  - Chỉ một câu thôi, chưa cần cả lập luận thiết kế. Một câu tốt có hai đặc điểm: nêu một ràng buộc hoặc một chi phí, và không chứa chữ “trông”.
  - Nhiều junior designer thua những cuộc tranh luận mình đúng, vì thứ duy nhất họ có trong tay là “trông đẹp hơn”. Câu nói với developer dùng ràng buộc và chi phí thay cho cảm giác.
  - Mình sẽ đưa năm câu, mỗi câu ứng với một layer. Cuối buổi, các bạn tự viết câu cho concept của mình.
  > khi phải bảo vệ một quyết định, câu trả lời của bạn có bỏ được chữ “trông” không?
- Ví dụ: bản nháp (developer hỏi “sao khoảng cách này là 24 mà không phải 20?”. Designer trả lời “nhìn thoáng hơn” thì cuộc nói chuyện dừng ở đó, vì developer…)
- Câu hỏi hay gặp: “Developer của em không hỏi gì cả thì sao?” Vẫn dùng được. Câu này còn dùng để nói với chính mình: nếu không viết được câu đó, bạn chưa hiểu quyết định của mình.
- 🎨 Visual hint: Deliberately blank. The only fully empty slide in the deck, and it should feel like it. No specimen, no diagram, no accent.

---

### STATEMENT · The dev thread
- Kicker: How you'll know it worked
- Title: Every layer today ends\nin a sentence you could\nsay to a *developer.*
- On-slide: Not a rationale. A sentence.
- Speaker notes:
  - Lúc nãy mình nói đánh giá cần tiêu chí gọi được tên. Đây là bộ tiêu chí đó, xếp theo thứ tự mắt đọc chứ không theo thứ tự quan trọng.
  - Năm layer, mỗi layer là một câu hỏi:
  - Space: cái nào thuộc cùng nhóm với cái nào?
  - Hierarchy: cái gì được đọc đầu tiên?
  - Type: thứ tự đọc có còn đọc được khi thể hiện bằng chữ không?
  - Colour: việc duy nhất cần làm ở đây là gì?
  - Component: vì sao nó tồn tại, và khi nào không nên dùng?
  - Thứ tự này có lý do. Mắt nhận ra nhóm trước, rồi thứ bậc, rồi chữ, rồi màu nhấn mạnh, và component là thứ nhận ra cuối cùng. Thứ tự này cũng đi từ quyết định mang tính cấu trúc nhất đến cục bộ nhất. Nếu bạn sửa màu trước khi sửa nhóm, bạn đang chữa triệu chứng.
  - Cách dùng: chạy từ layer 1 xuống, dừng ở layer đầu tiên không ổn. Đừng nhảy cóc, vì lỗi ở layer trên thường làm layer dưới trông sai dù nó không sai.
  - Hôm nay mình dùng cùng một công cụ này cho ba bề mặt: một màn hình bạn không làm, concept của chính bạn, và một component trong thư viện.
  > màn hình gần nhất bạn thấy “rối”, lỗi nằm ở layer nào?
- Ví dụ: bản nháp (một màn hình danh sách đơn hàng bị chê là “rối” và được sửa bằng cách đổi màu, trong khi lỗi thật nằm ở việc nhóm. Sửa màu không làm nó bớt…)
- Câu hỏi hay gặp: “Sao không có layer về animation hay nội dung chữ?” Năm layer này là phần nền để đánh giá bố cục tĩnh. Animation và copywriting cần buổi riêng, và dùng được cùng cách nghĩ.
- 🎨 Visual hint: SCHEMATIC. A small empty speech bubble in `--sienna` outline, sized for one short sentence, pointing at a schematic screen fragment. The bubble stays empty here; it gets filled five times later in the deck. Reuse this exact bubble on every dev sentence slide.

---

### DIAGRAM · The Decision Stack
- Kicker: The instrument
- Title: Năm layer
- Sub-line: Nhìn một màn hình theo đúng thứ tự mắt đọc nó.
- On-slide: **01 · Space** what belongs with what · **02 · Hierarchy** what gets read first · **03 · Type** how it stays readable · **04 · Colour** what's the one thing to do · **05 · Component** why does this exist
- Speaker notes:
  - Phần này mở đầu bằng layer đầu tiên trong thứ tự đọc.
  - Layer 1 hỏi: trong các thứ đang có trên màn hình, cái nào thuộc cùng nhóm với cái nào.
  - Phần lớn lỗi trên màn hình của junior nằm ở layer này. Nhưng ít ai chẩn đoán đúng, vì lỗi nhóm thường được cảm nhận chung chung là “màn hình trông rối” hoặc “thiếu cân đối”. Người ta đi sửa màu, sửa font, trong khi thứ cần sửa là khoảng cách.
  - Layer này có bốn slide: khoảng cách chia nhóm, đường biên chia nhóm, một form thật, và thang 8 để khoảng cách không còn tuỳ cảm giác. Cuối cùng là màn hình theo dõi đơn hàng được sửa chỉ bằng spacing.
  - Câu nói với developer của layer này sẽ là về thang chia. Giữ câu hỏi đó trong đầu khi đi qua các slide.
- Ví dụ: bản nháp (một màn hình danh sách đơn hàng bị mô tả là "rối" và được sửa bằng cách đổi màu, trong khi lỗi nằm ở việc nhóm)
- Câu hỏi hay gặp: “Space nghĩa là nhiều khoảng trắng hơn phải không?” Không. Nhiều hơn chưa chắc đúng. Điều quan trọng là khoảng cách có nhất quán và có chia nhóm đúng không.
- 🎨 Visual hint: SCHEMATIC. One schematic screen shown exploded into five stacked transparent planes, each plane isolating what that layer governs: plane 1 only the gaps, plane 2 only the size and weight differences, plane 3 only the type runs, plane 4 only the filled shapes, plane 5 only the component outlines. Numbered down the side in `--font-mono`. This is the deck's key image; it returns as a small locator on every layer divider. Có sẵn bản diagram `assets/diagrams/decision-stack.html` (layer stack: câu hỏi và nguyên tắc đứng sau từng layer, Layer 3 ghi "không có luật, chỉ quy ước") để dùng khi gọi tên năm layer, sau hình năm mặt phẳng.

---

## 3. Layer 1 · Space and Layout

---

### SECTION DIVIDER · Layer 1
- Kicker: Layer 01
- Title: Space
- On-slide: Cái gì thuộc cùng nhóm?
- Speaker notes:
  - Layer 1 hỏi: cái nào thuộc cùng nhóm với cái nào. Khoảng cách tự nó đã chia nhóm. Đây là nguyên lý proximity trong Gestalt: những thứ gần nhau được mắt đọc là liên quan.
  - **Bên trái**
    - Sáu phần tử, mọi khoảng cách đều là 8. Mắt đọc thành một danh sách sáu mục ngang hàng.
  - **Bên phải**
    - Cùng sáu phần tử, chỉ khác một khoảng cách: giữa mục ba và mục bốn là 24. Mắt lập tức đọc thành hai nhóm ba mục. Không có chữ nào đổi, không có đường kẻ nào thêm.
    - Vì sao điều này quan trọng? Mắt nhóm các thứ gần nhau trước khi mình kịp chú ý có ý thức. Nghĩa là khoảng cách đang nói điều gì đó cho người dùng dù bạn có chủ ý hay không. Nếu bạn đặt khoảng cách tuỳ tiện, bạn đang nói những điều tuỳ tiện.
    - Về nguồn: Palmer (1992) cho thấy các phần tử trong cùng vùng có biên được nhìn như một nhóm. Bài về proximity của NN/g (2020) là nguyên lý kèm ví dụ, chưa có số đo riêng cho spacing. Vì vậy mình không nêu con số nào ở layer này, như “giảm lỗi 20%”.
  > trên màn hình của bạn, bạn thấy mấy nhóm, và có đúng số nhóm bạn định làm không?
- Ví dụ: bản nháp (màn hình thanh toán có “Tổng tiền” nằm cách đều mọi dòng, nên người dùng không thấy ngay tổng. Chỉ cần tăng khoảng cách phía trên dòng tổng…)
- Câu hỏi hay gặp: “Vậy khoảng cách giữa các nhóm phải lớn hơn bao nhiêu?” Quy tắc thực hành: khoảng cách giữa nhóm lớn hơn khoảng cách trong nhóm đủ để mắt thấy rõ. Trong ví dụ này là gấp ba, 24 so với 8. Con số chính xác thì mỗi team tự chọn trên thang của mình.
- Speaker notes:
  - Khoảng cách đã chia nhóm. Còn một tín hiệu nữa là đường biên. Trong Gestalt đây là common region: những thứ nằm trong cùng một vùng có biên được đọc là một nhóm.
  - **Không có đường biên**
    - Mục nào đi cùng mục nào? Ở đây mắt nhóm theo khoảng cách. Hai nút nằm sát nhau nhất được đọc thành một cặp, dù hai nút đó thuộc hai phần khác nhau.
  - **Thêm hai đường biên**
    - Câu trả lời đảo chiều chỉ vì có thêm đường biên. Hai mục cách xa nhau nhưng nằm trong cùng một card được đọc là liên quan hơn hai mục gần nhau nhưng nằm hai bên mép card. Nghĩa là đường biên thắng khoảng cách khi hai tín hiệu mâu thuẫn.
    - Lỗi hay gặp mà luật này giải thích: designer thêm đường kẻ hoặc border khi vấn đề thật nằm ở spacing. Border là công cụ mạnh. Dùng nó để vá spacing thì ta có hai tín hiệu nhóm cùng lúc, và chúng cãi nhau.
    - Cách kiểm: tự hỏi “nếu bỏ đường kẻ này đi thì nhóm có còn rõ không?”. Nếu còn rõ, đường kẻ thừa. Nếu mất nhóm, vấn đề nằm ở khoảng cách.
    - Về nguồn: Palmer (1992) mô tả common region là một nguyên lý nhóm riêng, không quy về proximity. Đây là nghiên cứu về cách thị giác nhóm, không đo tốc độ hay lỗi khi làm tác vụ UI.
  > đường kẻ nào trên màn hình của bạn đang sửa một lỗi spacing?
- Ví dụ: bản nháp (một designer kẻ đường giữa mọi dòng của danh sách đơn hàng cho “gọn”, nhưng danh sách vẫn rối vì khoảng cách giữa các nhóm chưa đúng. Đường…)
- Câu hỏi hay gặp: “Vậy có nên bỏ hết đường kẻ không?” Không. Đường kẻ và card rất hữu ích khi bạn thật sự muốn tách vùng. Chỉ đừng dùng chúng để chữa spacing.
- 🎨 Visual hint: SCHEMATIC. The five-plane stack from the previous slide, small, upper right, with plane 1 in `--sienna` and the rest ghosted. Same locator treatment on all five dividers.

---

### COMPARE · Proximity
- Kicker: The principle
- Title: Proximity
- Sub-line: Chưa đọc chữ nào, mắt đã chia nhóm xong.
- On-slide: Two specimens. Identical elements. Only the gaps differ. Mono labels: **8 / 8 / 8** and **8 / 24 / 8**
- Speaker notes:
  - Hai nguyên tắc vừa rồi, khoảng cách và đường biên, cùng có mặt trong một form thật. Đây là form nhập thẻ của GOV.UK Design System. Trước khi đọc chữ, bạn thử chỉ ra từng nhóm.
  - Cách đọc, theo thứ tự:
  - Khoảng cách giữa nhãn và ô nhập nhỏ hơn khoảng cách giữa hai trường, nên nhãn thuộc về ô nằm ngay dưới nó
  - Các trường liên quan, như tháng và năm hết hạn, nằm sát nhau và tạo thành một nhóm
  - Các nhóm cách nhau xa hơn, nên mắt thấy được ranh giới giữa “thông tin thẻ” và “ngày hết hạn”
  - Đây là form của một hệ thống thiết kế công khai, nên lý do đằng sau bố cục có thể tra lại. Chọn ví dụ công khai có chủ ý: bạn có thể tự mở trang đó và đọc phần giải thích.
  - Một ý bổ sung cho lớp: NN/g (2013) mô tả một form dài được chia thành các nhóm nhỏ, nhãn thẳng hàng, là dễ điền hơn. Đó là so sánh định tính trên form dựng lại, không có tỉ lệ hoàn thành hay thời gian, nên mình không trích số liệu từ đó.
  - Về nguồn ảnh: logo và font của GOV.UK có điều kiện sử dụng riêng, đang chờ xác nhận [to confirm]. Phần bố cục thì thuộc giấy phép OGL v3.0.
  > nếu bỏ hết chữ, form của bạn còn đọc ra được các nhóm không?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Form này nhìn đơn giản quá, có phải vì nó là app chính phủ không?” Đơn giản là kết quả của các quyết định có chủ ý. Layer 1 chính là phần đã được làm kỹ trên form này.
- Speaker notes:
  - Layer 1 cần một cái thang để khoảng cách không còn tuỳ cảm giác. Đây là thang đó: mọi khoảng cách là bội số của 8.
  - Luật này hữu ích vì nó biến một câu hỏi có vô số đáp án thành câu hỏi chỉ có vài đáp án. “24 hay 25?” không còn là chuyện mỗi người một ý. Và vì vậy nó cũng không còn là chuyện để tranh luận với developer.
  - Vì sao lại là 8? Lý do thường được nêu: 8 chia đôi được nhiều lần (4, 2, 1) nên giữ số nguyên khi co giãn trên các mật độ màn hình khác nhau, và các bội 16, 24, 32 đủ để tạo mức chênh nhìn thấy được. Đây là lý do thực hành, không phải định luật.
  - Số 8 là quy ước, không phải luật chung. Cần nói chính xác khi có người hỏi:
  - Android dùng lưới 8dp cho layout, component và spacing, và lưới 4dp cho phần nhỏ như icon và chữ
  - IBM Carbon dùng thang token 2, 4, 8, 12, 16, 24, 32, 40, 48 và các bước lớn hơn
  - GOV.UK không dùng 8: họ dùng bước 5px (0, 5, 10, 15, 20, 25, 30, 40, 50, 60)
  - Apple: mình chưa thấy quy tắc 8pt trong văn bản chính thức, chỉ thấy con số 44pt cho vùng chạm tối thiểu. 8pt trên nền tảng Apple là quy ước cộng đồng [to confirm]
  - Vì vậy điều cần mang đi là: chọn một thang, ghi ra, rồi chỉ dùng giá trị nằm trên thang. Thang nào cũng được, miễn là cả team dùng chung.
  - Trên slide, khoảng cách 25 nằm lệch khỏi các vạch chia, và chính các vạch chia chỉ ra điều đó. Hình vẽ phóng 3 lần.
  > màn hình của bạn có bao nhiêu giá trị gap khác nhau, và giá trị nào không nằm trên thang?
- Ví dụ: bản nháp (một màn hình có các gap 12, 20, 25 và 30. Sau khi đưa về 8, 16, 24 và 32 thì không còn gì để cãi với developer, và code cũng gọn hơn vì chỉ…)
- Câu hỏi hay gặp: “Em dùng 10 và 20 quen rồi, có phải đổi không?” Không bắt buộc. Thang 10 hoặc 5 vẫn là thang. Vấn đề chỉ xuất hiện khi không có thang nào cả.
- 🎨 Visual hint: SCHEMATIC, side by side in matched frames. Six identical grey bars in each. LEFT evenly spaced. RIGHT with one 24px gap in the middle. The gaps themselves annotated with `--sienna` measurement brackets. Nothing else differs, including bar lengths. Sau hai specimen, một ảnh thật: form thẻ thanh toán của GOV.UK (`assets/real-layer-5-components/govuk-enter-card-details.jpg`), hỏi "cái gì báo cho bạn đây là một nhóm?" trước khi gọi tên nguyên lý. Giấy phép đang chờ xác nhận (xem `assets/SOURCES.md`).

---

### COMPARE · Common region
- Kicker: The principle
- Title: Common region
- Sub-line: Chỉ thêm một đường biên là nhóm đã đổi.
- On-slide: Two specimens. LEFT: two bars close together, two far. RIGHT: the far pair enclosed in one card, the close pair split across a card edge
- Speaker notes:
  - Đây là lần đầu bạn thấy màn hình thật, và nó sẽ quay lại ở mọi layer tiếp theo. Đây là màn hình theo dõi đơn hàng của một app giao đồ ăn, dựng lại để dùng trong bài.
  - **Trước**
    - Quan sát màn hình gốc. Trạng thái đơn hàng và giờ giao dự kiến thuộc cùng một nhóm nhưng không nằm cạnh nhau. Tên shipper lại nằm sát phần nội dung đơn hàng, nên bị đọc như một phần của đơn hàng.
    - Hậu quả cho người dùng: họ phải đọc cả màn hình để biết đơn tới đâu và khi nào tới.
  - **Sau: chỉ sửa khoảng cách**
    - Cùng phần tử, cùng số lượng, cùng chữ. Chỉ khoảng cách khác. Thông tin về đơn đã nằm gần nhau, shipper nằm thành nhóm riêng.
    - Không phần tử, chữ hay ảnh nào được thêm vào hay bỏ đi. Đây là cách chứng minh rằng lỗi nằm ở nhóm, không ở nội dung.
    - Điều mình muốn bạn mang về: nếu bạn chỉ đổi khoảng cách mà màn hình tốt hơn rõ rệt, thì “màn hình rối” trước đó là lỗi spacing, không phải lỗi thiếu hay thừa nội dung.
    - Lưu ý: đây là màn hình tự dựng để dạy, không phải app thật. Mình nói rõ để lớp không hiểu nhầm là kết quả đo.
  > nhóm nào trên màn hình của bạn đang bị tách khỏi chỗ nó thuộc về?
- Ví dụ: bản nháp (một designer thêm đường kẻ giữa mọi dòng của danh sách đơn hàng cho "gọn", và danh sách vẫn rối vì khoảng cách giữa các nhóm chưa đúng)
- Câu hỏi hay gặp: “Sao không bỏ bớt thông tin cho gọn?” Bỏ bớt là quyết định về nội dung, và có thể đúng. Nhưng thường nhóm lại rẻ hơn và ít rủi ro hơn bỏ đi.
- 🎨 Visual hint: SCHEMATIC. Same bars in both frames, same positions. RIGHT adds one hairline card boundary in `--sienna`. The point is that only the boundary was added and the reading changed completely.

---

### IMAGE · Real card form
- Kicker: A real example
- Title: Nhóm trong form thật
- Sub-line: Chưa đọc chữ, bạn chỉ ra được mấy nhóm?
- On-slide: A real card-details form from a public design system. Caption with source and licence.
- Speaker notes:
  - Mỗi layer kết thúc bằng một câu bạn nói được với developer. Đây là câu của Layer 1: “Hai phần này cùng nhóm nên gap là 8. Nhóm tiếp theo bắt đầu ở 24. Đó là thang chia, không phải sở thích của mình.”
  - Vì sao câu này tốt:
  - Nó nêu một quy tắc developer kiểm được: 8 và 24 nằm trên thang
  - Nó nói lý do bằng cấu trúc (cùng nhóm hay khác nhóm), không bằng cảm giác
  - Nó loại gu cá nhân ra khỏi lập luận bằng vế cuối
  - Đọc to lần đầu sẽ thấy lạ, vì ta quen nói “cho thoáng hơn”. Cảm giác lạ đó là một phần của việc tập.
  - Nếu developer đáp “sao không 20?”, bạn trả lời được: “20 không nằm trên thang của team, và nếu mình dùng 20 ở đây thì mọi chỗ khác cũng phải có lý do để dùng 20”.
  > quyết định spacing nào của bạn có thể nói theo cách này?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Em nói kiểu này có khô khan quá không?” Câu này dành cho lúc cần bảo vệ quyết định. Lúc làm việc bình thường bạn vẫn nói tự nhiên.
- Speaker notes:
  - Layer 1 đã nhóm xong nội dung. Layer 2 hỏi tiếp: trong các nhóm đó, mắt người dùng rơi vào đâu trước.
  - Hierarchy không đơn giản là làm thứ quan trọng to lên. Nó là chuyện chọn ra thứ được đọc đầu tiên, rồi thứ hai, rồi thứ ba, bằng nhiều đòn bẩy chứ không chỉ cỡ chữ.
  - Layer này có các ý chính:
  - Bốn đòn bẩy: size, weight, colour, space
  - Sự nhấn mạnh có ngân sách cố định, nên hai “primary” là lỗi
  - Hai phép thử rẻ: làm mờ và bỏ màu
  - Một ví dụ về chọn thứ dẫn đầu: màn hình theo dõi đơn hàng
  - Hai luật hay bị trích sai: Hick và Miller
  - Câu nói với developer của layer này nói về việc ai là primary trên màn hình.
- Ví dụ: có (form nhập thẻ của GOV.UK Design System, `assets/real-layer-5-components/govuk-enter-card-details.jpg`)
- Câu hỏi hay gặp: “Hierarchy khác gì layout?” Layout là bố cục các nhóm. Hierarchy là thứ tự đọc, và hai màn hình cùng layout vẫn có thể có hierarchy khác nhau.
- 🎨 Visual hint: REAL. The form at about 900px wide, left; a short caption on the right with source (design-system.service.gov.uk), licence OGL v3.0, and the note that the logo and font are awaiting licence confirmation. No annotation on the image.

---

### DIAGRAM · The 8pt scale
- Kicker: The rule
- Title: Thang spacing 8
- Sub-line: 24 hay 25? Có thang thì khỏi phải cãi.
- On-slide: 8 · 16 · 24 · 32 · 40 · 48
- Speaker notes:
  - Layer 2 hỏi cái gì được đọc đầu tiên. Câu trả lời không chỉ nằm ở size: hierarchy có bốn đòn bẩy là size, weight, colour và space.
  - **Size**
    - Lớn hơn thì được đọc trước. Đây là đòn bẩy ai cũng nghĩ tới, và cũng là đòn bẩy dễ bị lạm dụng nhất.
  - **Weight**
    - Đậm hơn thì nổi hơn, mà không chiếm thêm chỗ. Cùng cỡ chữ nhưng đổi weight đã đủ tạo thứ bậc.
  - **Colour**
    - Màu bão hoà nổi hơn màu xám. Màu là đòn bẩy nhấn mạnh rất mạnh nên cũng dễ phung phí nhất; phần Layer 4 sẽ quay lại.
  - **Space**
    - Một phần tử có khoảng trống quanh nó nhiều hơn sẽ nổi hơn. Đây là đòn bẩy bị quên nhiều nhất, và nó không tốn gì.
    - Một màn hình dùng chung một cỡ chữ vẫn có thể có hierarchy rõ nếu ba đòn bẩy còn lại làm việc. Ngược lại, một màn hình có năm cỡ chữ vẫn có thể không có hierarchy nào, nếu mọi thứ đều đậm và đều có màu.
    - Cả bốn cùng lúc: khi dùng cả bốn đòn bẩy cho một phần tử, hiệu ứng mạnh nhưng chỉ nên dành cho đúng một thứ trên màn hình.
    - Theo hiệu ứng Von Restorff (1933), trong một nhóm thứ giống nhau, thứ khác biệt dễ được nhớ nhất. Đây là hiệu ứng trí nhớ từ thí nghiệm học danh sách, không phải nghiên cứu UI. Từ đó người làm nghề rút ra: mức nhấn mạnh là một ngân sách cố định. Câu “ba nút primary nghĩa là không có nút nào là primary” là kinh nghiệm nghề, chưa có thí nghiệm đo trực tiếp [to confirm].
  > màn hình của bạn đang tiêu bao nhiêu ngân sách nhấn mạnh, và dành cho thứ gì?
- Ví dụ: bản nháp (màn hình đăng ký có ba nút nền màu là “Đăng ký”, “Đăng nhập” và “Xem demo”, và người dùng không biết bấm nút nào trước…)
- Câu hỏi hay gặp: “Vậy chỉ được nhấn một thứ trên cả màn hình?” Mỗi nhóm hoặc mỗi mục tiêu của màn hình nên có một thứ dẫn đầu. Cả màn hình thì thường chỉ có một hành động chính.
- Speaker notes:
  - Sự nhấn mạnh có một ngân sách cố định, và đây là lỗi khi ngân sách đó bị chia đôi.
  - **Bên trái**
    - Nút nào là primary? Bên trái trả lời được ngay: nút nền đặc. Nút còn lại chỉ có viền là hành động phụ.
  - **Bên phải**
    - Hai nút cùng nền đặc, cùng cố được đọc đầu tiên, và câu hỏi không còn đáp án. Chính việc không trả lời được là bằng chứng của vấn đề.
    - Một cách kiểm nhanh: bạn mở một màn hình lên và hỏi “nếu người dùng chỉ làm một việc ở đây thì đó là việc gì?”. Nếu câu trả lời là hai việc, màn hình đang có hai primary.
    - Nếu bạn không nói được phần tử nào được đọc đầu tiên trên concept của mình thì concept đó chưa có hierarchy, nó chỉ có sự đa dạng.
    - Cách sửa thường gặp: giữ một nút đặc, đổi nút còn lại thành nút viền hoặc dạng link. Không cần bỏ hành động thứ hai, chỉ cần hạ cấp nó.
    - Về nguồn: câu “ba nút primary thì không nút nào là primary” là kinh nghiệm nghề, chưa có nghiên cứu nào đo trực tiếp việc nhiều nút nhấn mạnh làm loãng nhau. Mình nói rõ để lớp không trích nó như một kết quả.
  > phần tử nào được đọc đầu tiên trên màn hình bạn đang làm?
- Ví dụ: bản nháp (màn hình xác nhận đơn có “Đặt hàng” và “Thêm voucher” cùng nền màu. Người dùng dừng lại một giây không chắc nên bấm gì, và đó là giây bị mất…)
- Câu hỏi hay gặp: “Có màn hình cần hai primary thật, như hai lựa chọn ngang nhau?” Có. Khi ấy, đó là một lựa chọn, và bạn nên trình bày nó như một lựa chọn (hai thẻ ngang hàng), không như hai nút hành động cạnh tranh nhau.
- 🎨 Visual hint: SCHEMATIC. A schematic screen with a `--sienna` measurement rule running down its left edge, every gap bracketed and labelled in mono. One gap deliberately at 25 and labelled 25, sitting visibly off the rule's tick marks. Do not mark it wrong; the tick marks do that.

---

### COMPARE · Worked: the tracking screen
- Kicker: Food delivery
- Title: Sửa bằng khoảng cách
- Sub-line: Không bỏ gì, chỉ nhóm lại là đã dễ đọc hơn.
- On-slide: The tracking screen, before and after, spacing only
- Speaker notes:
  - Hierarchy nằm ở cấu trúc, và có một cách kiểm tra cấu trúc đó trong nửa giây.
  - Làm mờ bỏ nội dung nhưng giữ cấu trúc, nên cái còn nhìn thấy là cái người dùng thấy trong nửa giây đầu. Bản mờ được đặt cạnh bản rõ ở cùng kích thước và vị trí để so trực tiếp.
  - Cách làm trong thực tế: trong công cụ thiết kế, thêm một lớp làm mờ mạnh lên cả màn hình, hoặc nheo mắt nhìn màn hình. Bạn tìm xem: có thứ nào còn nhận ra không, mắt rơi vào đâu trước, và các nhóm có còn tách rõ không.
  - Nếu khi bị làm mờ mà không có gì nổi lên, thì màn hình đó không có gì nổi lên thật. Nếu thứ nổi lên không phải thứ quan trọng nhất, hierarchy đang sai.
  - Phép thử này không tốn gì và dùng được mãi, kể cả trên concept của chính bạn.
  - Về nguồn: phép thử làm mờ và squint test được NN/g và nhiều blog mô tả như một cách kiểm hierarchy và grouping. Mình chưa tìm được nghiên cứu kiểm chứng giá trị của phép thử, nên mình dạy nó như một công cụ thực hành.
  - Giới hạn: phép thử chỉ kiểm hierarchy và cách nhóm, không kiểm độ dễ đọc hay contrast. Một màn hình qua được phép thử vẫn có thể có chữ quá nhạt.
  > khi concept của bạn bị làm mờ, cái gì còn lại?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Làm mờ bao nhiêu thì đủ?” Đủ để không đọc được chữ, nhưng vẫn thấy hình khối. Khi chữ còn đọc được thì chưa mờ đủ.
- Speaker notes:
  - Cả buổi học gói gọn trong màn hình này. Mình hỏi: công việc thật của màn hình theo dõi đơn hàng là gì? Câu trả lời của người dùng: “đơn của tôi còn đến không?”
  - **Bản đồ nổi nhất**
    - Bản đồ thường là phần tử to nhất và nhiều màu nhất. Nhưng với công việc “hết lo”, bản đồ ít giúp ích nhất: một chiếc xe máy chạy trên bản đồ chủ yếu cho người ta cái để nhìn trong lúc vẫn còn lo.
  - **Trạng thái nổi nhất**
    - Thứ trả lời được nỗi lo là trạng thái đơn và thời gian dự kiến, cùng lời hứa app sẽ báo khi có thay đổi. Khi hai thứ này dẫn đầu, người dùng đọc xong là yên tâm.
    - Bản của junior hay dẫn bằng bản đồ, vì độ hấp dẫn là tiêu chí duy nhất họ có. Bản đồ trông thú vị và dễ làm hài lòng người xem demo.
    - Cần nói rõ đây là lập luận từ công việc của màn hình, không phải kết quả nghiên cứu. Mình chưa tìm được nghiên cứu nào so sánh dẫn bằng trạng thái với dẫn bằng bản đồ, kể cả với app giao đồ ăn ở Việt Nam. Có hai thứ gần với ý này:
    - Nghiên cứu mô phỏng của Chicago Booth (2025, Hu, Dietvorst, Gaertig): khách hài lòng hơn khi nhận một khoảng thời gian dự kiến thay vì một mốc, trừ khi khoảng đó quá rộng. Đây là app mô phỏng với người tham gia online, và không so trạng thái với bản đồ
    - Just Eat Takeaway (2023): thay bản đồ trực tiếp, vốn gần như không dùng được khi người dùng phóng to chữ, bằng một tracker chia khoảng ba phần. Đây là blog của công ty, không có số đo; nhóm cũng ghi nhận có người xem tracker liên tục và có người gần như không xem
    - Vì vậy khi bạn trình bày, hãy nói “lập luận theo công việc của màn hình”, đừng nói “nghiên cứu cho thấy”.
  > trên màn hình của bạn, phần nào đẹp nhất, và nó có trả lời công việc thật của màn hình không?
- Ví dụ: có (màn hình theo dõi đơn hàng giao đồ ăn, trong lesson)
- Câu hỏi hay gặp: “Vậy bản đồ có nên bỏ không?” Không. Bản đồ có thể là lớp thứ hai cho người muốn xem chi tiết. Câu hỏi là thứ gì dẫn đầu.
- 🎨 Visual hint: REAL, both sides fully rendered. Identical content in both. The changed gaps marked with `--sienna` brackets on the AFTER only. Keep every other property identical between the two, including image crop, so the eye has nowhere else to go.

---

### STATEMENT · Dev sentence 01
- Kicker: Say this
- Title: *"Those two are in the same\ngroup, so the gap is 8. The next\ngroup starts at 24. It's the scale,\nnot my preference."*
- On-slide: the corrected specimen, small, beside the quote
- Speaker notes:
  - Phần này không phải kiến thức vặt. Bạn sẽ nghe hai luật này được dùng làm lý lẽ trong buổi review, và cần biết lúc nào lý lẽ đó không đứng được.
  - **Hick’s Law**
    - Hick (1952) và Hyman (1953) đo thời gian phản ứng khi chọn giữa các lựa chọn. Thời gian tăng theo số lượng lựa chọn, nhưng chậm dần (theo logarit), không tăng tuyến tính.
    - Điều kiện của kết quả: lựa chọn đơn giản, người chọn chưa quen, và các lựa chọn gần như ngang khả năng. Khi người dùng biết mình tìm gì, hoặc khi danh sách có nhóm và nhãn rõ, hiệu ứng yếu đi nhiều.
    - Cách dùng sai phổ biến nhất: “menu phải dưới năm mục”. Một danh sách 20 mục có nhóm và nhãn rõ thường tốt hơn danh sách 8 mục không nhóm.
  - **Miller’s 7±2**
    - Miller (1956) viết về giới hạn của trí nhớ tức thời, khoảng bảy thứ cộng trừ hai. Một ý lớn của bài là chunking: gom nhiều thứ thành một cụm để nhớ được nhiều hơn.
    - Luật này nói về việc phải nhớ thông tin. Mục trên thanh điều hướng nằm sẵn trên màn hình để đọc, nên không ai phải nhớ chúng. Đây là khác biệt giữa recognition (nhận ra) và recall (nhớ lại).
    - Lưu ý nguồn: mình mô tả hai luật từ kiến thức nền về Hick, Hyman và Miller, và chưa đối chiếu bài gốc trong lượt nghiên cứu vừa rồi [to confirm]. Vì vậy nếu có người hỏi con số cụ thể, hãy nói là bạn chưa kiểm và hẹn trả lời sau.
  > gần đây bạn nghe luật nào được dùng làm lý lẽ, và nó có đúng phạm vi không?
- Ví dụ: bản nháp (PM nói “Miller 7±2 nên menu chỉ được 7 mục”. Nếu bạn gật đầu, bạn vừa thua một cuộc tranh luận mà mình đúng. Cách trả lời: “Miller đo trí nh…)
- Câu hỏi hay gặp: “Vậy hai luật này vô dụng à?” Không. Chúng đúng trong phạm vi của chúng. Vấn đề chỉ là khi bị kéo ra ngoài phạm vi.
- Speaker notes:
  - Layer 2 kết thúc bằng câu này: “Status là primary. Nếu nó không thể là phần tử lớn nhất thì nó phải là phần tử có contrast cao nhất. Nó không thể thiếu cả hai.”
  - Vì sao câu này tốt:
  - Nó gọi tên phần tử primary rõ ràng (status), nên developer biết ưu tiên cái gì
  - Nó nêu một ràng buộc có thể kiểm: lớn nhất hoặc contrast cao nhất
  - Vế “không thể thiếu cả hai” là vế khép lại cuộc tranh luận, vì không còn chỗ cho “nhưng em thấy cái khác đẹp hơn”
  - Câu này nêu một ràng buộc, không nêu sở thích. Developer có thể kiểm nó ngay trên màn hình mà không cần là designer.
  - Nếu developer đáp: “nhưng bản đồ đẹp hơn mà”, bạn trả lời: “đúng, và vì nó đẹp nên nếu nó là thứ lớn nhất thì status cần contrast cao hơn nó. Mình không để status thua cả hai.”
  > phần tử primary trên màn hình của bạn có phải là phần tử lớn nhất, hoặc có contrast cao nhất không?
- Ví dụ: có (câu nói với developer của Layer 1, trong lesson)
- Câu hỏi hay gặp: “Nếu có hai thứ cùng cần nổi thì sao?” Quay về slide trước: chọn một thứ làm primary, thứ còn lại hạ cấp.
- 🎨 Visual hint: The empty speech bubble from the frame section, now filled with this sentence, pointing at a small SCHEMATIC fragment showing the two gaps. Same bubble, same position, on all five dev sentence slides so they read as a series.

---

## 4. Layer 2 · Hierarchy

---

### SECTION DIVIDER · Layer 2
- Kicker: Layer 02
- Title: Hierarchy
- On-slide: Cái gì được đọc đầu tiên?
- Speaker notes:
  - Layer 3 hỏi: thứ tự đọc đã có từ Layer 2 có còn đọc được khi nó được thể hiện bằng chữ không.
  - Layer này có ít luật hơn các layer khác, và mình nói thẳng điều đó. Không phải quyết định thiết kế nào cũng có một nghiên cứu tâm lý học bên dưới. Phần lớn nguyên tắc chữ là quy ước nghề đã ổn định qua thời gian.
  - Nếu giả vờ là có luật, bạn sẽ đi tìm một trích dẫn không tồn tại, và rất dễ bị developer hỏi vặn. Cách an toàn: nói “đây là quy ước của team” và chỉ ra thang bạn dùng.
  - Layer này có hai ý chính: ba cỡ chữ và hai weight là đủ cho một màn hình, và khi bạn thấy cần cỡ thứ tư thì lỗi thường nằm ở layer trên.
- Ví dụ: Không cần. Slide chia phần.
- Câu hỏi hay gặp: “Chọn font nào cho đẹp?” Chọn font không nằm trong năm layer này. Ở đây ta xét thứ bậc và độ đọc được, và hầu hết font phổ thông đều đủ dùng.
- 🎨 Visual hint: Five-plane locator, plane 2 in `--sienna`.

---

### DIAGRAM · Four levers
- Kicker: The principle
- Title: Bốn đòn bẩy hierarchy
- Sub-line: Chữ to hơn chỉ là một trong bốn cách.
- On-slide: **01 · Size** · **02 · Weight** · **03 · Colour** · **04 · Space**
- Speaker notes:
  - Layer 2 đã quyết định cái gì đứng đầu. Câu hỏi bây giờ là cần bao nhiêu cỡ chữ để giữ được thứ tự đó.
  - **Bảy cỡ chữ**
    - Màn hình của junior thường có sáu bảy cỡ chữ, phần lớn chênh nhau 2px và không truyền đạt gì. Khác biệt mà mắt không phân biệt chắc chắn được thì không phải tín hiệu hierarchy. Nó là nhiễu, lại còn tốn công bảo trì.
    - Mỗi cỡ chữ thêm vào là một quyết định cần nhớ và cần giải thích.
  - **Ba cỡ, hai weight**
    - Ba điều làm thang chữ có kỷ luật. Thứ nhất, chọn tỷ lệ giữa các bước rồi mọi chữ lấy giá trị từ thang đó, giống lưới 8pt: đưa ý kiến cá nhân ra khỏi quyết định.
    - Thứ hai, line height thuộc về cỡ chữ chứ không thuộc về khối chữ, nên nó nằm trong thang.
    - Thứ ba, độ dài dòng quyết định đoạn văn có được đọc hay không nhiều hơn loại font, vậy mà junior lại hay chỉnh font.
    - Về độ dài dòng, mình nêu nguồn đúng mức: Butterick (Practical Typography) khuyên 45 đến 90 ký tự, Bringhurst khuyên 45 đến 75 cho cột đơn khi in. Đây là quy ước của dân typography, không phải kết quả thí nghiệm. Có nghiên cứu học thuật (Dyson và Haselgrove) nhưng mình chưa đọc bản gốc nên chưa trích số [to confirm].
    - Về line height: WCAG 2.2 yêu cầu nội dung vẫn dùng được khi người dùng đặt line height lên 1,5 lần cỡ chữ. Đây là bài kiểm tra khi người dùng ghi đè, không phải line height bạn nên chọn.
    - Một thang chữ có thể có nhiều mốc: GOV.UK có bảy mốc từ 16 đến 80 (mobile và desktop khác nhau), nhưng một màn hình chỉ dùng vài mốc. Material 3 có năm role chữ, mỗi role ba cỡ. Điều cần giữ là: số mốc của hệ thống nhiều, số mốc trên một màn hình ít.
  > màn hình của bạn có mấy cỡ chữ, và bao nhiêu cặp chênh nhau dưới 2px?
- Ví dụ: bản nháp (một màn hình cài đặt có cả 15px, 16px và 17px, và không ai trong team nhớ vì sao. Gộp về một cỡ, màn hình không đổi gì với người dùng nhưng…)
- Câu hỏi hay gặp: “Tỉ lệ thang chữ nên là bao nhiêu, 1.25 hay 1.333?” Không có tỉ lệ đúng. Tim Brown, người phổ biến thang modular, về sau nói ông chỉnh bằng mắt. Chọn một tỉ lệ rồi giữ nhất quán.
- Speaker notes:
  - Hai slide trước nói là cần ít cỡ chữ. Vậy nếu bạn vẫn thấy mình cần thêm một cỡ thì sao?
  - **Thêm cỡ thứ tư**
    - Cần cỡ chữ thứ tư để làm một thứ nổi lên thường là dấu hiệu lỗi nằm ở Layer 2. Bạn đang chữa một vấn đề hierarchy bằng một giải pháp về chữ. Trên slide, màn hình có thêm cỡ thứ tư vẫn chưa rõ, vì vấn đề không phải thiếu cỡ.
  - **Đổi spacing**
    - Hướng xử lý là quay lên trên ngăn xếp chứ không đi xuống. Cùng màn hình đó, chỉ đổi spacing thì rõ ngay với ba cỡ. Đây là lý do thứ tự layer quan trọng: sửa ở layer thấp khi lỗi ở layer cao sẽ không giải quyết được gì.
    - Đây là nguyên tắc chẩn đoán chung của cả buổi: khi một layer có vẻ “cần thêm công cụ”, hãy hỏi layer trên đã giải quyết xong chưa.
  > lần gần nhất bạn thêm một cỡ chữ để làm một thứ nổi lên, vấn đề thật nằm ở đâu?
- Ví dụ: bản nháp (một màn hình hồ sơ thêm cỡ chữ thứ tư cho tên người dùng, trong khi vấn đề thật là tên đang cách quá gần phần mô tả. Tăng khoảng cách là đủ…)
- Câu hỏi hay gặp: “Có khi nào thêm cỡ thứ tư là đúng không?” Có, khi bạn có một loại nội dung mới thật sự (ví dụ chữ pháp lý nhỏ). Khi đó nó là cỡ thuộc về thang, không phải cỡ thêm để cứu hierarchy.
- 🎨 Visual hint: SCHEMATIC. Four small specimens in a row, identical content in each, each one establishing the same hierarchy using only one lever. Fourth specimen uses space alone and should be the most surprising. Bottom of slide: a fifth specimen using all four at once on three different elements, visibly failing.

---

### COMPARE · Two firsts
- Kicker: The failure mode
- Title: Hành động chính
- Sub-line: Hai nút cùng đòi được bấm thì bạn bấm nút nào?
- On-slide: LEFT: one filled button, one outlined. RIGHT: two filled buttons. Ask the question.
- Speaker notes:
  - Câu của Layer 3: “Ba cỡ, hai weight, đều nằm trên thang. Nếu mình cần cỡ thứ tư thì có gì đó ở phía trên đang sai và mình sửa chỗ đó.”
  - Vì sao câu này tốt:
  - Nó nêu một quy tắc đếm được: ba cỡ, hai weight
  - Nó tự nêu điều kiện khiến chính mình sai: khi cần cỡ thứ tư thì cần kiểm layer trên. Một lập luận chịu nói trước chỗ yếu của mình thường đáng tin hơn
  - Câu này cũng báo trước cho developer rằng nếu có yêu cầu thêm cỡ chữ thì nó sẽ được xem xét ở layer trên trước, thay vì thêm vào thang.
  - Nếu developer đáp: “nhưng PM muốn tiêu đề to hơn”, bạn trả lời: “được, mình kiểm xem hierarchy đang thiếu ở đâu. Nếu thật sự cần, mình thêm vào thang cho cả team dùng, không thêm riêng cho một màn hình.”
  > nếu cần cỡ chữ thứ tư trên màn hình của bạn, bạn sẽ kiểm tra layer nào trước?
- Ví dụ: bản nháp (màn hình xác nhận đơn có "Đặt hàng" và "Thêm voucher" cùng nền màu)
- Câu hỏi hay gặp: “Hai weight là hai nào?” Thường là regular và một weight đậm (semibold hoặc bold). Con số hai là quy tắc để dễ nhớ, team có thể chọn khác miễn là có giới hạn.
- 🎨 Visual hint: SCHEMATIC. Matched specimens. LEFT has exactly one `--ink` filled element. RIGHT has two. No labels, no marks. The slide asks the question and refuses to answer it.

---

### IMAGE · The blur test
- Kicker: A tool you can keep
- Title: Phép thử làm mờ
- Sub-line: Không đọc được chữ nữa, bạn còn thấy gì trước?
- On-slide: The tracking screen, heavily blurred
- Speaker notes:
  - Layer 4 chỉ hỏi một câu: ở đây, việc duy nhất người dùng cần làm là gì.
  - Câu hỏi này bỏ qua chuyện chọn bảng màu đẹp hay màu gợi cảm xúc gì. Màu ở đây được xét theo việc nó chỉ ra cho người dùng: đây là hành động chính, đây là lỗi, đây là thành công.
  - Layer này có ba ý chính:
  - Màu là một vai trò, mỗi màu một việc
  - Contrast có một quy tắc có đáp án đúng, và một công cụ để đo
  - Hai phép thử: làm mờ và bỏ màu, để kiểm hierarchy không phụ thuộc vào màu
  - Lưu ý về phạm vi: accessibility cần một buổi riêng. Ở đây mình chỉ lấy phần nhỏ nhất mà mọi designer cần giữ.
- Ví dụ: có (màn hình theo dõi đơn hàng ở bản làm mờ, trong lesson)
- Câu hỏi hay gặp: “Vậy chọn bảng màu thương hiệu lúc nào?” Chọn thương hiệu là một quyết định trước đó. Layer này hỏi từng màu trong bảng được dùng để làm việc gì.
- 🎨 Visual hint: REAL. The tracking screen at a heavy gaussian blur, full bleed or near it. No annotation at all on this slide. The next click reveals the sharp version at the same size and position for direct comparison.

---

### COMPARE · Worked: the map problem
- Kicker: Food delivery
- Title: Màn hình theo dõi đơn
- Sub-line: Bạn đang đói, và chỉ muốn biết bao giờ đồ ăn tới.
- On-slide: The tracking screen. Beside it, the actual job: *"let me stop fearing it's not coming."*
- Speaker notes:
  - Layer 4 bắt đầu bằng việc đổi câu hỏi về màu: từ “bảng nào đẹp” sang “mỗi màu làm việc gì”.
  - **Năm vai trò**
    - Brand, neutral, success, warning, error. Mỗi màu có một việc, và chip trên slide ghi tỉ lệ contrast của màu đó trên nền trắng.
    - Junior thường chọn một bảng màu đẹp. Cách làm đúng là gán ý nghĩa cho từng màu, rồi không dùng màu mang nghĩa đó cho việc khác.
    - Các hệ thống thật làm đúng như vậy: Carbon đặt token theo vai trò (text-error, support-error, border-subtle), và Material 3 dùng các cặp role (primary với on-primary) để cùng role chạy được cho theme sáng và tối. Mã màu cụ thể có thể thay đổi giữa các trang tài liệu, nên mình không trích hex [to confirm].
  - **Khi một màu làm hai việc**
    - Khi màu đỏ vừa báo lỗi vừa là màu nút chính, màn hình mất khả năng nói “lỗi”. Người dùng nhìn thông báo lỗi như một nút, hoặc nhìn nút như một cảnh báo.
    - Von Restorff lại xuất hiện ở đây, nên layer này ngắn: màu là đòn bẩy nhấn mạnh rất mạnh, nên cũng dễ bị dùng phung phí nhất. Nếu hành động chính không phải phần tử bão hoà duy nhất thì nó chưa phải hành động chính.
    - Lưu ý quan trọng về trợ năng: WCAG 1.4.1 yêu cầu màu không phải dấu hiệu duy nhất. Lỗi nên đi kèm icon hoặc chữ, không chỉ là màu đỏ. Tỉ lệ rối loạn nhìn màu đỏ-lục khoảng 8% nam gốc châu Âu và 0,4% nữ (Birch 2012), thay đổi theo quần thể.
  > mỗi màu trên màn hình của bạn đang làm đúng một việc nào?
- Ví dụ: bản nháp (màn hình thanh toán dùng đỏ cho nút “Thanh toán” và cũng dùng đỏ cho thông báo thẻ bị từ chối, nên người dùng nhìn thông báo lỗi như một nút…)
- Câu hỏi hay gặp: “Một màu có được làm hai việc không?” Có thể, nếu hai việc không bao giờ xuất hiện cùng nhau trên một màn hình. Nhưng đây là rủi ro, nên mặc định là một màu một việc.
- Speaker notes:
  - Sau làm mờ là một phép thử nữa: bỏ hẳn màu. Làm mờ hỏi cấu trúc còn không khi bỏ nội dung, thang xám hỏi hierarchy còn không khi bỏ màu.
  - Hai màn hình A và B có cùng nội dung, và chỉ một trong hai còn hành động chính nổi lên khi mất màu. Bạn nhìn hai màn hình xám và hỏi: nút nào là primary? Ở màn hình đạt, câu trả lời vẫn rõ. Ở màn hình không đạt, mọi thứ chìm vào nhau.
  - Nếu hành động chính biến mất trong thang xám thì màu đang gánh toàn bộ công việc, và màn hình hỏng với bất kỳ ai không dựa được vào màu: người mù màu, người dùng ngoài nắng gắt, người dùng màn hình cũ.
  - Cách làm: trong công cụ thiết kế hoặc trình duyệt, bật chế độ thang xám, hoặc áp một lớp desaturate lên màn hình. Mất khoảng mười giây.
  - Giới hạn: phép thử chỉ kiểm hierarchy khi bỏ màu. Nó không thay được việc đo contrast hay kiểm với người dùng mù màu. NN/g và nhiều blog nêu phép thử này như một cách kiểm hierarchy, nhưng mình chưa tìm được nghiên cứu kiểm chứng riêng cho nó [to confirm].
  > khi bạn bỏ màu khỏi concept của mình, hành động chính còn nổi lên không?
- Ví dụ: có (màn hình theo dõi đơn hàng, với job "let me stop fearing it's not coming", trong lesson)
- Câu hỏi hay gặp: “Thang xám có thay được kiểm tra accessibility không?” Không. Nó chỉ cho bạn biết màu có đang gánh hierarchy không. Contrast và dấu hiệu không dựa vào màu vẫn cần kiểm riêng.
- 🎨 Visual hint: REAL, both sides, spacing already corrected from Layer 1 so the cumulative build is visible. BEFORE: map dominant. AFTER: status and the notification promise dominant, map reduced to a supporting band. The actual-job quote sits outside both frames in `--sienna`, with a thin line to the element that answers it in the AFTER. Màn hình tracking của app thật mà người học đang dùng có thể mở trên điện thoại của họ, gắn nhãn "quan sát"; không đưa ảnh chụp app thương mại vào `assets/` hay lên site.

---

### TWO-COLUMN · Two laws you'll hear quoted wrongly
- Kicker: Scope check
- Title: Hick và Miller
- Sub-line: Luật đúng, nhưng chỉ đúng trong chỗ nó được đo.
- On-slide: LEFT **Hick's Law** "reaction time among simple, unfamiliar, equally likely options" / *Not* a scan of a labelled, grouped menu. RIGHT **Miller's 7±2** "immediate memory span, mostly about chunking" / *Not* a limit on nav items. Recognition, not recall.
- Speaker notes:
  - Ở Layer 4 mình chỉ dạy một quy tắc và một thói quen chạy công cụ. Accessibility cần một buổi riêng, không vừa trong mười phút.
  - Quy tắc: WCAG 2.2 mức AA yêu cầu contrast tối thiểu 4,5:1 cho chữ thường và 3:1 cho chữ lớn. Chữ lớn là từ 24px, hoặc từ khoảng 18,5px nếu đậm. Thêm một quy tắc nữa (1.4.11): thành phần giao diện cần để nhận ra điều khiển hoặc trạng thái, như viền của ô nhập, cần 3:1 so với nền liền kề.
  - Tỉ lệ không được làm tròn: 4,499:1 là trượt.
  - Đây là điểm bắt buộc phải đạt, không chỉ là hướng dẫn, vì nó là quyết định duy nhất trên màn hình có đáp án đúng. Một junior tranh luận bằng con số đã đo, thay vì bằng sở thích, đang ở trong một cuộc trò chuyện hoàn toàn khác.
  - Công cụ: bất kỳ công cụ đo contrast nào cũng cho bạn tỉ lệ khi bạn chọn màu chữ và màu nền. Tỉ lệ tính từ độ chói của hai màu. Bạn không cần nhớ công thức, chỉ cần có thói quen đo.
  - Hai mẫu chữ trên slide gần giống nhau. Mẫu đầu là xám #767676 trên nền trắng, đạt 4,54:1. Mẫu sau xám nhạt hơn một chút, #8A8A8A, chỉ đạt 3,45:1 và trượt cho chữ thường. Mắt thường khó thấy khác biệt, nhưng con số thì rõ.
  - Chữ trạng thái trên màn hình theo dõi đơn thường là xám trung bình trên nền trắng, trượt ngưỡng một chút mà không ai để ý, vì màn hình nhìn rất “êm”. Êm và đọc được dễ bị nhầm với nhau.
  - Về mức độ phổ biến: khảo sát WebAIM Million tháng 2/2026 thấy chữ contrast thấp trên 83,9% trang chủ của một triệu site hàng đầu (kiểm tra tự động, chỉ trang chủ, năm 2025 là 79,1%). Đó là lỗi phổ biến nhất trong số các lỗi họ đo.
  - Về tranh luận công thức: có ý kiến cho rằng tỉ số WCAG 2 không khớp cảm nhận và có đề xuất thay thế (APCA). Vị thế của nó trong WCAG 3 chưa chốt, và tỉ số WCAG 2 vẫn là phép thử chuẩn hiện nay.
  > con số contrast của chữ phụ trên màn hình của bạn là bao nhiêu?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Chữ trang trí có phải đạt không?” Chữ ngẫu nhiên, logo và chữ trong thành phần bị vô hiệu được loại khỏi yêu cầu. Chữ mang thông tin thì phải đạt.
- Speaker notes:
  - Câu của Layer 4: “Đỏ là role error của mình. Nếu dùng nó cho nút chính, màn hình này không còn cách nào để hiện lỗi.”
  - Vì sao câu này tốt:
  - Nó nêu một vai trò (error), không nêu một màu đẹp hay xấu
  - Nó nói về thứ sẽ mất đi (khả năng hiện lỗi), không nói về quy tắc bị phá
  - Câu này khó phản bác hơn câu kiểu “đừng dùng đỏ cho nút vì nó không hợp”, vì developer thấy ngay hậu quả. Một lập luận nêu hậu quả cụ thể thường dễ được chấp nhận hơn một lập luận nêu quy tắc.
  - Nếu developer đáp: “đỏ là màu thương hiệu mà”, bạn trả lời: “vậy mình cần một màu khác cho lỗi, và cả team phải thống nhất không dùng màu thương hiệu cho lỗi. Nếu không, người dùng sẽ nhầm hai thứ.”
  > màu nào trên màn hình của bạn đang làm hai việc cùng lúc?
- Ví dụ: bản nháp (trong buổi review, một PM nói "Miller 7±2 nên menu chỉ được 7 mục")
- Câu hỏi hay gặp: “Thương hiệu của em đã là màu đỏ thì sao?” Chọn một sắc đỏ khác cho error và cho brand, hoặc dùng icon và chữ để tách nghĩa. Nguyên tắc là hai việc không dùng chung dấu hiệu.
- 🎨 Visual hint: SCHEMATIC, one small specimen per column proving the counter-case. LEFT: an ungrouped list of 8 bars beside a grouped, labelled list of 20, the 20 visibly easier to parse. RIGHT: a nav bar of 9 items that is obviously fine to read. The specimens carry the argument; the text only names it.

---

### STATEMENT · Dev sentence 02
- Kicker: Say this
- Title: *"The status is the primary.\nIf it can't be the biggest element,\nit has to be the highest contrast\none. It can't be neither."*
- On-slide: the corrected specimen, small, beside the quote
- Speaker notes:
  - Bây giờ bạn vẫn chọn concept đó chứ, và vì sao? Mình đã đi qua bốn layer, nên bạn có từ vựng mà lúc đầu chưa có.
  - Đây là chỗ mình đọc lại lý do viết ở đầu buổi. Những thay đổi thường gặp:
  - Có người đổi concept, vì chạy các layer cho thấy concept ban đầu có lỗi nhóm hoặc primary
  - Có người giữ concept nhưng lý do đã khác: từ “trông gọn hơn” sang “nhóm rõ hơn”, hoặc “có một primary rõ”
  - Có người vẫn chọn theo cảm giác, và đó cũng là dữ liệu: layer nào bạn còn chưa dùng
  - Câu trả lời lần này thường tốt hơn, và sự khác biệt đó đáng được gọi tên trước khi sang phần reveal. Mình không chấm đúng sai, mình chỉ nêu lý do nào đã đổi từ cảm giác sang tiêu chí.
  - Lưu ý: nếu lớp không còn lý do ban đầu viết ra, phần này mất sức nặng. Vì vậy mình đã nhắc giữ lý do lúc đầu.
  > lý do của bạn bây giờ khác lý do lúc đầu ở chỗ nào?
- Ví dụ: có (câu nói với developer của Layer 2, trong lesson)
- Câu hỏi hay gặp: “Nếu em đổi ý hoàn toàn thì có sao không?” Không sao. Đổi ý vì có lý do mới là kết quả tốt nhất của bốn layer vừa rồi.
- 🎨 Visual hint: Series bubble, filled. Small SCHEMATIC fragment showing one dominant element among four.

---

## 5. Layer 3 · Type

---

### SECTION DIVIDER · Layer 3
- Kicker: Layer 03
- Title: Type
- On-slide: Thứ tự đọc còn đọc được không?
- Speaker notes:
  - Mình đã hỏi bạn vì sao chọn concept đó. Đây là điều đã xảy ra với bạn ở đầu buổi: một thiết kế trông đẹp được cảm nhận là dễ dùng hơn.
  - **Độ hấp dẫn và độ dễ dùng cảm nhận**
    - Kurosu và Kashimura (Hitachi, 1995): người tham gia chấm 26 biến thể giao diện ATM về độ hấp dẫn và độ dễ dùng, trước khi dùng thử. Độ hấp dẫn tương quan mạnh với độ dễ dùng cảm nhận (báo cáo r khoảng 0,59 [to confirm]).
  - **Độ hấp dẫn và độ dễ dùng thực tế**
    - Với các yếu tố dùng thật thì tương quan không đáng kể. Nghĩa là cái đẹp làm người ta nghĩ nó dễ dùng, nhưng không có nghĩa nó dễ dùng hơn thật.
    - Hai biểu đồ trên slide chỉ minh hoạ chiều của kết quả, không phải dữ liệu gốc. Mình nói rõ để không ai trích hình như số liệu.
    - Về độ vững của kết quả: Tractinsky lặp lại ở Israel (1997) và thấy cùng mối quan hệ; Tractinsky, Katz và Ikar (2000) cho thấy nó còn sau khi người ta dùng thật. Tuy vậy tất cả đều là điểm tự chấm, không phải kết quả làm task, nên chưa chứng minh được cái đẹp gây ra điểm số.
    - Lưu ý cỡ mẫu: các nguồn ghi khác nhau (252 người theo NN/g, 156 sinh viên theo một bản tóm tắt khác). Mình chỉ nêu con số 26 layout, vì con số này khớp ở mọi nguồn.
    - Designer cũng tin như vậy, và bạn cũng đã tin như vậy ở đầu buổi.
    - Với người dùng, đây là điều có thật và hữu ích: thiết kế đẹp làm họ khoan dung hơn, nhưng sự khoan dung có giới hạn và vấn đề nghiêm trọng vẫn lộ ra. Với designer thì đây là cái bẫy, vì vẻ đẹp che vấn đề khỏi chính người đánh giá. NN/g cho rằng trong usability test, hiệu ứng này có thể che lỗi. Đó là quan sát của người làm nghề, chưa có nghiên cứu đối chứng, nên hãy coi đó là giả thuyết để kiểm trên concept của bạn.
  > lần gần nhất bạn khen một thiết kế đẹp, bạn đã thử dùng nó chưa?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Vậy làm đẹp là vô ích?” Không. Đẹp có giá trị thật với người dùng. Vấn đề là đừng dùng cảm giác đẹp để thay cho việc kiểm.
- Speaker notes:
  - Cái đẹp được tin là dễ dùng, và bây giờ điều đó nguy hiểm hơn trước.
  - Hình dung hai đường phân bố chất lượng thị giác. Đường xám là trước đây: chất lượng trải rộng, có cái rất đẹp và có cái rất xấu, nên “trông đẹp” là một tín hiệu phân biệt được. Đường tím là bây giờ: các công cụ tạo sinh nâng mặt bằng thẩm mỹ lên cho mọi người, nên gần như thứ gì làm ra cũng “trông ổn”, và các điểm dồn sát phía cao.
  - Hệ quả: một tín hiệu chỉ hữu ích khi nó phân biệt được các lựa chọn. Khi mọi thứ đều trông ổn, “trông ổn” không còn phân biệt được gì. Đây là lý do cảm giác không còn đủ để đánh giá.
  - Một designer chỉ có gu làm công cụ đánh giá thì đã lặng lẽ mất công cụ đánh giá duy nhất của mình.
  - Lưu ý: hình này là minh hoạ ý, không phải dữ liệu đo.
  - Concept bạn chọn lúc đầu cũng nằm trong vùng “trông ổn”, nên cảm giác không giúp bạn phân biệt nó với hai concept còn lại. Concept do AI vẽ hay do bạn vẽ thì tiêu chí vẫn như nhau.
  > nếu concept bạn chọn lúc đầu do AI vẽ, bạn sẽ đánh giá nó khác đi ở chỗ nào?
- Ví dụ: Không cần. Slide chia phần.
- Câu hỏi hay gặp: “Vậy gu của designer không còn giá trị?” Gu vẫn là điểm xuất phát tốt để đưa ra phương án. Nhưng nó không đủ để phân xử giữa các phương án.
- 🎨 Visual hint: Five-plane locator, plane 3 in `--sienna`.

---

### COMPARE · Three and two
- Kicker: The rule
- Title: Thang chữ
- Sub-line: Bảy cỡ chữ không làm màn hình rõ hơn ba cỡ.
- On-slide: LEFT: seven sizes, several 2px apart, labelled in mono. RIGHT: three sizes and two weights, same content
- Speaker notes:
  - Layer 5 nặng nhất, và cũng gần nhất với những điều làm bạn bực hằng ngày. Layer này dễ chạy quá giờ nhất, và đáng để chạy quá.
  - Layer 5 hỏi: component này vì sao tồn tại, và khi nào không nên dùng nó. Component là các khối dựng sẵn như nút, ô nhập, thanh điều hướng, card.
  - Layer này có bốn ý:
  - Luật về sự quen thuộc (Jakob): người dùng muốn sản phẩm của bạn chạy giống những cái họ đã biết
  - Component có lý lẽ được thừa hưởng, kể cả tám state
  - Luật Tesler: độ phức tạp chỉ dịch chuyển
  - Cách xử lý khi component thật sự tệ
  - Đây là layer duy nhất có yếu tố chính trị, vì bạn đang học cách đánh giá công việc của người quản lý mình, hoặc của team design system. Vì vậy phần cuối của layer có một slide về cách nói: hỏi, đừng kết tội.
- Ví dụ: có (thang chữ của GOV.UK: bảy mốc, một màn hình chỉ dùng vài mốc) và bản nháp (một màn hình cài đặt có cả 15px, 16px và 17px, và không ai trong team nhớ vì sao)
- Câu hỏi hay gặp: “Em chưa dùng design system bao giờ thì layer này có áp dụng không?” Có. Bất kỳ nút, ô nhập, hay card nào bạn dùng lại ở nhiều chỗ đều là component, dù team có gọi nó là gì.
- 🎨 Visual hint: This one uses real type rather than bars, since the subject is type. Matched frames, identical copy in both. Every size labelled in mono beside it. LEFT deliberately includes 15/16/17px so the indistinguishable pairs are visible as numbers but not as sizes. RIGHT shows the three-step scale with its line heights bracketed in `--sienna`.

---

### DIAGRAM · The diagnostic
- Kicker: When it goes wrong
- Title: Chẩn đoán lỗi
- Sub-line: Cần thêm cỡ chữ thứ tư thường là dấu hiệu Layer 2 chưa được giải quyết.
- On-slide: It's Layer 2, unresolved.
- Speaker notes:
  - Layer 5 bắt đầu bằng một luật về sự quen thuộc. Người dùng dành phần lớn thời gian ở các sản phẩm khác, nên họ muốn sản phẩm của bạn chạy giống những cái họ đã biết. Đây là Jakob’s Law của Jakob Nielsen.
  - **Bên trái**
    - Một công tắc quen thuộc: tròn trượt trái phải, người dùng không cần học.
  - **Bên phải**
    - Một component lạ bắt người dùng tốn thời gian học, và chi phí đó cần một lợi ích bạn gọi tên được. Bên phải mua được gì? Thường là không có gì mà designer nói ra được ngoài “nhìn khác biệt”.
    - Luật này không cấm sáng tạo. Nó chỉ yêu cầu bạn biện minh được cho lựa chọn của mình: khác biệt này đem lại lợi ích gì cho người dùng, và lợi ích đó có lớn hơn chi phí học không?
    - Về nguồn: Nielsen nói ông phát biểu luật này năm 2000 và nêu lại năm 2023 với ví dụ ô tìm kiếm: nhìn thấy rõ, nằm ở trên, tốt nhất ở bên phải. Luật nói về việc nhất quán với quy ước, không nói quy ước nào cũng đúng, và không đi kèm con số nào.
  > component nào trong concept của bạn khác thói quen người dùng, và bạn gọi tên được lợi ích của nó chưa?
- Ví dụ: bản nháp (một designer tự vẽ bộ chọn ngày dạng vòng tròn cho form đặt lịch, trong khi cả team lẫn người dùng đã quen lịch dạng lưới. Người dùng mất th…)
- Câu hỏi hay gặp: “Vậy không bao giờ được làm khác?” Được, khi lợi ích rõ và đo được. Quy ước cũng từng là thứ mới ở một thời điểm nào đó.
- Speaker notes:
  - Quen thuộc có giá trị, và đó cũng là lý do một component có sẵn đáng giá. Dùng hệ thống có sẵn là tái sử dụng suy nghĩ của người khác, không phải bị bó sáng tạo. Hiểu được điều này thì bạn không còn coi design system là một cái lồng nữa.
  - **Tám state**
    - Một component thật cần được định nghĩa ở nhiều trạng thái: default, hover, focus, active, disabled, loading, error, empty. State là thứ junior hay bỏ qua.
    - State bị thiếu thì developer phải tự ứng biến, nghĩa là designer đã ngừng quyết định giữa chừng. Một nút từ thư viện công khai thường có khoảng ba trong tám state ở bản thiết kế đầu [to confirm].
    - Component chỉ được định nghĩa ở trạng thái default là một bức tranh, chưa phải một component. Lưu ý: mức độ cần đủ tám state phụ thuộc loại component; một nhãn tĩnh không cần loading.
    - Trên slide, các state phải khác nhau nhìn thấy được: viền nhạt cho disabled, nét đứt cho loading và empty.
  - **Một component thật**
    - Đằng sau những chỗ trông lạ của component thường có lý do. Ví dụ date input của GOV.UK: ba ô riêng cho ngày, tháng, năm, và bộ chọn lịch không phải cách nhập duy nhất.
    - Một case có công bố: năm 2020, đội GOV.UK đổi ô nhập số từ type="number" sang type="text" inputmode="numeric", vì trình đọc màn hình báo ô không có nhãn, phần mềm đọc chính tả không điền được, và Chrome nuốt chữ cái mà không báo. Bằng chứng ở đây là lỗi trình duyệt và trợ năng chứ không phải dữ liệu người tham gia (blog GDS, 24/2/2020).
    - Bài học: một component trông “thừa” hay “lạ” có thể đang giữ một lý do mà bạn chưa biết.
  > component của bạn có bao nhiêu trong tám state?
- Ví dụ: bản nháp (một file Figma chỉ có nút ở state default và hover, và developer tự quyết định disabled và loading…)
- Câu hỏi hay gặp: “Em có phải thiết kế đủ tám state cho mọi component không?” Không cần vẽ hết, nhưng cần quyết định hết. Bạn có thể ghi “disabled: dùng token chung” thay vì vẽ.
- 🎨 Visual hint: SCHEMATIC. The five-plane stack with a `--sienna` arrow travelling from plane 3 back up to plane 2. Beside it, one specimen shown twice: once "fixed" by adding a fourth type size and still unclear, once fixed by changing the spacing and clear at three sizes.

---

### STATEMENT · Dev sentence 03
- Kicker: Say this
- Title: *"Three sizes, two weights, all\non the scale. If I need a fourth,\nsomething upstream is wrong\nand I should fix that instead."*
- On-slide: the type scale, small, beside the quote
- Speaker notes:
  - Trong các cuộc trao đổi với developer và BA, đây là luật hữu ích nhất của buổi. Tesler biến một cuộc tranh luận về gu thành một câu hỏi về việc ai gánh.
  - **Độ phức tạp nằm ở người dùng**
    - Câu “mình nghĩ cái này nên đơn giản hơn” mời người nghe phản đối: đơn giản với ai, theo tiêu chí nào? Vì độ phức tạp không tự biến mất, nếu bạn bỏ nó khỏi màn hình thì nó đã chuyển đi chỗ khác.
  - **Độ phức tạp nằm ở hệ thống**
    - Cách đặt khác: “Độ phức tạp này phải nằm ở đâu đó, và hiện giờ nó nằm ở người dùng. Mình để nó nằm ở phía mình được không?” Kỹ sư dễ đồng ý với cách đặt này, vì họ vốn đã nghĩ theo cách đó: mỗi tính năng là một chi phí, và câu hỏi là ai trả.
    - Hai khối vuông trên slide có cùng kích thước: độ phức tạp không nhỏ đi, nó chỉ đổi chỗ.
    - Về nguồn: Larry Tesler nêu ý này ở Xerox PARC vào giữa thập niên 1980, và lời giải thích của chính ông có trong phỏng vấn của Dan Saffer (Designing for Interaction, 2010). Lập luận “một kỹ sư tốn thêm một tuần để hàng triệu người đỡ mất mỗi người một phút” là lập luận của ông, không phải số liệu. Bruce Tognazzini phản biện một phần: khi công cụ đơn giản hơn, người ta nhận những việc phức tạp hơn. Đây là nguyên tắc thiết kế, không phải luật đo được.
  > độ phức tạp trên màn hình của bạn đang nằm ở ai?
- Ví dụ: bản nháp (form đăng ký bắt người dùng tự nhập mã vùng, trong khi hệ thống có thể suy ra từ số điện thoại. Người dùng gánh việc mà hệ thống làm được, v…)
- Câu hỏi hay gặp: “Lúc nào nên để người dùng gánh?” Khi việc đó cho họ quyền kiểm soát họ thật sự muốn, hoặc khi chi phí để hệ thống gánh quá cao so với lợi ích. Quan trọng là quyết định có chủ ý.
- 🎨 Visual hint: Series bubble, filled. Small specimen of the three-step scale.

---

## 6. Layer 4 · Colour

---

### SECTION DIVIDER · Layer 4
- Kicker: Layer 04
- Title: Colour
- On-slide: Việc duy nhất cần làm là gì?
- Speaker notes:
  - Component là lý lẽ được thừa hưởng. Vậy nếu lý lẽ đó tệ thì sao? Component thường tệ thật, và nên nói thẳng điều này thay vì giả vờ hệ thống luôn đúng.
  - **Hai khả năng**
    - Khi một component làm bạn bối rối, có hai khả năng. Một là component có lý lẽ tốt và bạn chưa học cách đọc nó. Hai là component cẩu thả và sự bối rối của bạn là chính xác.
    - Đây lại là Gulf of Evaluation, ở một bậc cao hơn: bạn không đánh giá được màn hình và cũng không đánh giá được hệ thống tạo ra nó. Cách hợp lý là chưa vội tin, cũng chưa vội chê. Sự bối rối là dữ liệu, không phải kết luận.
  - **Chạy năm layer lên chính component**
    - Spacing bên trong có nằm trên thang không, và có một primary rõ không? Chữ có lấy từ cùng thang không? Vai trò màu và contrast có giữ ở mọi state không, và mọi state có được định nghĩa không?
    - Nếu các quyết định hợp lý thì khoảng cách nằm ở bạn, và đó là vấn đề học, một tin tốt.
    - Nếu có hai quyết định không hợp lý thì khoảng cách nằm ở component, và bạn có ngôn ngữ cụ thể thay cho một cảm giác mơ hồ.
    - Trên slide: layer 2 và 5 “không resolve”, nghĩa là component chưa trả lời được câu hỏi của layer đó.
    - Lưu ý: mình chưa tìm được case có công bố về việc giữ nguyên hay ghi đè component chuẩn và kết quả, nên tình huống dropdown là minh hoạ tự soạn.
    - Đây là bề mặt thứ ba của hôm nay: màn hình bạn không làm ra, concept bạn vẽ, và thư viện component nằm bên dưới cả hai. Vẫn là một công cụ đó.
  > component nào bạn thấy khó hiểu, và hai layer nào không resolve?
- Ví dụ: bản nháp (date input của GOV.UK, vì lịch sử thiết kế của nó đã được công bố. Ví dụ [to confirm]: một designer thấy dropdown của thư viện công khai khó…)
- Câu hỏi hay gặp: “Nếu component tệ thật thì em sửa luôn được không?” Trước hết hỏi team design system. Slide tiếp theo nói cách hỏi.
- 🎨 Visual hint: Five-plane locator, plane 4 in `--sienna`.

---

### DIAGRAM · Roles, not palettes
- Kicker: The principle
- Title: Màu theo vai trò
- Sub-line: Đỏ đã làm nút bấm thì lấy gì báo lỗi?
- On-slide: Brand · Neutral · Success · Warning · Error, each with its surface and text values
- Speaker notes:
  - Vừa rồi bạn đã chạy năm layer lên một component. Còn nói kết quả ra thế nào thì cần cẩn thận, vì layer này có yếu tố chính trị.
  - **Câu hỏi**
    - “Mình chạy button của team qua năm check này, spacing bên trong và disabled state chưa hợp lý với mình. Anh chị giải thích giúp mình lý do được không?” Câu này làm một junior trông cẩn thận. Nó nêu quan sát cụ thể (spacing, disabled state) và mời giải thích.
  - **Câu kết tội**
    - Cùng một quan sát, nếu nói thành “design system của mình hỏng” thì họ sẽ bị xem là người gây rắc rối, và điều đó được nhớ lâu hơn chuyện họ đúng hay sai.
    - Một junior đúng nhưng không còn ai muốn làm việc cùng thì chưa thắng được gì.
    - Cấu trúc câu hỏi tốt: nói bạn đã làm gì, nêu quan sát cụ thể, mời người kia giải thích. Cách này có hai kết quả tốt: hoặc bạn học được lý do bạn chưa biết, hoặc team nhận ra một lỗi, và cả hai đều không làm ai mất mặt.
    - Đây là lý do câu hỏi này đặt ngay sau slide “bối rối là dữ liệu”: bối rối là lý do để hỏi, chưa phải lý do để kết luận.
  > bạn sẽ nói điều mình thấy ở component khó hiểu của bạn thành câu hỏi như thế nào?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Nếu em hỏi mà họ không trả lời thì sao?” Đó cũng là một dữ liệu: có thể lý do chưa được ghi lại. Lúc này bạn có thể đề xuất ghi lý do vào tài liệu của component.
- Speaker notes:
  - Đây là câu thứ năm, và là câu cuối của chuỗi câu nói với developer: “Button hiện có đã xử lý disabled và loading. Nếu mình làm cái mới, team phải bảo trì hai cái mãi mãi.”
  - Vì sao câu này tốt:
  - Nó nêu một chi phí cụ thể (bảo trì hai cái), thứ ngôn ngữ developer vốn quen nghĩ tới
  - Nó nói điều component hiện có đã làm (disabled, loading), nên không phải phê bình
  - Nó cho thấy bạn đã kiểm tra component trước khi đề xuất làm mới
  - Sau khi bấm, năm câu nằm cạnh nhau thành một bộ: nhóm theo thang, primary theo contrast, ba cỡ hai weight, đỏ là error, và component có sẵn. Bạn thử tìm xem có câu nào chứa chữ “trông” không. Không có câu nào cả.
  - Cách dùng bộ năm câu: mỗi layer là một câu hỏi, và mỗi câu là một câu trả lời ngắn. Khi cần bảo vệ một quyết định, bạn không cần cả bài lập luận, bạn chỉ cần câu ứng với layer đó.
  > câu nào trong năm câu này bạn thấy khó nói nhất với developer của mình?
- Ví dụ: bản nháp (màn hình thanh toán dùng đỏ cho nút "Thanh toán" và cũng dùng đỏ cho thông báo thẻ bị từ chối, nên người dùng nhìn thông báo lỗi như một nút)
- Câu hỏi hay gặp: “Em nhớ năm câu này thế nào?” Không cần nhớ nguyên văn. Cần nhớ cấu trúc: nêu quy tắc hoặc vai trò, nêu hậu quả hoặc chi phí, không dùng chữ “trông”.
- 🎨 Visual hint: Five role chips in a row, each drawn as an outlined rect with a 3px coloured stroke (the one slide where colour is the subject), showing its surface and text pairing with the ratio printed on it. Beneath: one schematic screen where the error colour is also the primary button, and an error message on the same screen that has visibly nowhere to go. Do not label it as an error; let the collision be seen.

---

### IMAGE · The desaturate test
- Kicker: A second tool you can keep
- Title: Phép thử thang xám
- Sub-line: Bỏ hết màu, bạn còn biết bấm vào đâu không?
- On-slide: The tracking screen in greyscale
- Speaker notes:
  - Cả buổi mình chỉ làm việc trên một màn hình, và đây là kết quả. Sáu màn hình: gốc, rồi sau từng layer.
  - **Gốc và Space**
    - Gốc là bản chưa sửa. Sau layer 1, các nhóm đã rõ, chỉ nhờ khoảng cách.
  - **Hierarchy và Type**
    - Sau layer 2, status đã dẫn đầu. Sau layer 3, chữ đã gọn về ba cỡ, hai weight.
  - **Colour và Component**
    - Sau layer 4, màu đã có vai trò. Sau layer 5, component đã dùng lại phần có sẵn.
    - Không có phần tử, chữ hay ảnh nào được thêm vào. Mọi khác biệt đều đến từ năm quyết định theo thứ tự. Đây cũng là cách để lớp thấy sức mạnh của quy trình: không cần thêm gì, chỉ cần quyết định đúng thứ tự.
    - Sửa spacing trước làm lộ ra vấn đề hierarchy. Các layer chạy theo thứ tự đọc, và bạn vừa thấy điều đó xảy ra thay vì chỉ nghe kể.
    - Lưu ý: đây là màn hình dựng lại để dạy, các bước sửa là minh hoạ chứ không phải kết quả đo người dùng.
  > bước nào làm màn hình thay đổi nhiều nhất trong mắt bạn?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Bước nào quan trọng nhất?” Không có bước nào quan trọng nhất. Mỗi bước mở khoá bước sau, nên thứ tự mới là điều quan trọng.
- Speaker notes:
  - Phần thực hành sắp tới cho ra hai thứ, và cả hai đều đi tiếp sang buổi khác. Slide này cho thấy vị trí của buổi trong chuỗi: Information, Concept, UI Fundamentals, rồi UI Foundations trên Figma.
  - Concept đã chọn chưa phải phần quan trọng nhất, vì ai cũng cho xem được một concept. Chỉ có lý do mới tranh luận được hiệu quả.
  - **Token set**
    - Là hệ thống ngầm mà concept đã chọn đang dùng, được viết xuống: các giá trị spacing, cỡ chữ, role màu, và những thứ còn thiếu. Nó là đầu vào cho nhiệm vụ 1 của buổi Figma, nơi chúng trở thành variables, và giúp công cụ tạo sinh không tự bịa ra một hệ thống riêng ở mỗi màn hình.
  - **Decision sheet**
    - Mỗi layer một dòng: quyết định, layer, luật, và câu nói với developer. Là đầu vào cho critique, nơi câu hỏi chuyển từ “bạn có thích không” sang “lý do được nêu có đứng vững không”.
    - Giá trị dài hạn: người viết hệ thống ngầm ra thành văn bản trở nên hữu ích cho cả team, không chỉ cho bài tập này.
  > dòng nào trong decision sheet của bạn sẽ khó viết nhất?
- Ví dụ: có (màn hình theo dõi đơn hàng ở thang xám, hai phiên bản: hierarchy còn và hierarchy mất)
- Câu hỏi hay gặp: “Token set có phải là design system không?” Chưa. Nó là phần nhỏ nhất của một design system: các giá trị nền. Buổi Figma sẽ đưa chúng vào công cụ.
- 🎨 Visual hint: REAL. Tracking screen fully desaturated, full bleed or near it, no annotation. Next click restores colour at identical size and position. Two versions worth preparing: one where hierarchy survives, one where it collapses.

---

### COMPARE · One rule and a tool
- Kicker: Quy tắc
- Title: Contrast chữ
- Sub-line: WCAG 2.2 AA: 4.5:1 cho chữ thường, 3:1 cho chữ lớn và các phần mang nghĩa. Đo, đừng ước chừng.
- On-slide: WCAG 2.2 AA: **4.5:1** for body text, **3:1** for large text and anything that carries meaning. Two text samples with their measured ratios printed large. Check it, don't estimate it.
- Speaker notes:
  - Đây là câu trả lời cho phụ đề ở trang bìa: bạn sẽ dành phần lớn sự nghiệp để đánh giá công việc mình không làm ra.
  - Nhìn lại hôm nay thì thấy mọi thứ đều có nguồn từ trước: màn hình bạn không làm, concept bạn vẽ từ process map, component của người khác. Không thứ nào bắt đầu từ trang trắng, và đó mới là điều kiện thật của công việc. Ngay cả khi bạn làm một màn hình mới, nó sẽ nằm trong một sản phẩm có sẵn.
  - Năm layer không phải checklist để làm màn hình. Nó giúp bạn có một ý kiến bảo vệ được bằng lý do cụ thể, điều mà không nhiều người làm được.
  - Nhắc lại bốn thứ lớp mang đi:
  - Một thứ tự nhìn: nhóm, thứ bậc, chữ, màu, component
  - Chẩn đoán đi lên: lỗi ở layer thấp thường bắt nguồn từ layer cao
  - Phạm vi của luật: kiểm luật đo cái gì trước khi viện dẫn
  - Câu nói với developer: lý do bằng ràng buộc và chi phí, không bằng “trông”
  - Lưu ý nhỏ: đừng dùng năm layer như một bài kiểm tra pass hay fail. Dùng nó để hỏi.
  > ý kiến nào về công việc của người khác mà sau buổi này bạn bảo vệ được tốt hơn?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: “Sau buổi này em nên làm gì đầu tiên?” Lấy một màn hình đang làm hoặc đang review, chạy năm layer, và viết một câu cho layer đầu tiên không ổn.
- Speaker notes:
  - Đến đây bạn đã có đủ năm layer. Giờ mình dùng chúng để chọn giữa các concept bạn tự vẽ ở đầu buổi, không dùng màn hình giao đồ ăn. Thời gian khoảng 16 phút.
  - Các bước:
  - Lấy lại concept bạn đã chọn theo cảm giác, kèm lý do một câu
  - Chạy năm layer theo thứ tự cho từng concept, gặp layer nào không ổn thì dừng ở đó, và điền decision sheet mỗi layer một dòng
  - Layer 1 và 2 đối chiếu với process map: gì thuộc cùng nhóm ở bước này, và hành động chính duy nhất là gì
  - Chọn một concept, rồi viết một dòng cho mỗi concept thua, theo layer chứ không theo gu
  - Gợi ý cho từng layer khi bạn bị kẹt:
  - Layer 1: đếm số nhóm bạn thấy, rồi đếm số nhóm bạn định làm
  - Layer 2: làm mờ concept và xem cái gì còn lại
  - Layer 3: đếm số cỡ chữ và số weight
  - Layer 4: bỏ màu, rồi đo contrast của chữ phụ
  - Layer 5: liệt kê component bạn tự vẽ và hỏi có component sẵn thay được không
  - Lúc chia sẻ, mình đóng vai developer và hỏi “ai nói vậy?” cho từng dòng, cho đến khi lý do đứng được mà không cần chữ “trông”.
  - Token set làm ở bài tập về nhà. Làm mờ và bỏ màu có thể áp lên concept của bạn trong vài giây.
  - Lỗi hay gặp trong practice: viết lý do bằng chữ “gọn”, “sạch”, “hiện đại”. Khi thấy những chữ này, hỏi tiếp “gọn theo layer nào?”.
  > concept nào của bạn sẽ thua ở layer đầu tiên?
- Ví dụ: có (chữ trạng thái xám trên nền trắng của màn hình theo dõi đơn hàng, trong lesson)
- Câu hỏi hay gặp: “Em chỉ có một concept thì sao?” Chạy năm layer lên concept đó, rồi viết một dòng về layer nào sẽ khiến bạn đổi concept.
- 🎨 Visual hint: Two real text samples side by side, deliberately similar. Make the failing one look pleasant. Ratios printed beneath each in large mono, `--sienna` on the failing number only. No X, no tick. The number is the verdict. Có sẵn `assets/diagrams/contrast-flowchart.html` (cây quyết định 3:1 hay 4,5:1) để đi qua ngưỡng cần đạt.

---

### STATEMENT · Dev sentence 04
- Kicker: Say this
- Title: *"Red is our error role. If we use\nit for the primary button we lose\nthe ability to show an error\non this screen."*
- On-slide: the role chips, small, beside the quote
- Speaker notes:
  - Phần việc sau buổi học gồm bốn thứ, và các output này đều là đầu vào cho buổi Figma.
  - **Decision sheet**
    - Hoàn thiện mỗi layer một dòng, và lý do phải chịu được câu hỏi “ai nói vậy?”. Tiêu chí tự kiểm: không dòng nào chứa chữ “trông”.
  - **Concept sạch**
    - Tinh chỉnh concept đã chọn thành một màn hình sạch ở trạng thái default, chỉ sửa layer đầu tiên không ổn. Không thêm tính năng, không đổi nội dung.
  - **Token set**
    - Viết từ concept đó: spacing trên thang 8, tối đa ba cỡ chữ và hai weight, mỗi màu một role, và ít nhất một thứ chưa được định nghĩa. Mục “chưa được định nghĩa” quan trọng: nó cho thấy bạn nhìn ra chỗ hệ thống còn thiếu.
  - **Câu hỏi về component**
    - Chạy năm layer lên một component của thư viện công khai, rồi viết một câu hỏi cho team theo kiểu hỏi, không kết tội. Dùng cấu trúc: tôi đã làm gì, tôi thấy gì, anh chị giải thích giúp lý do.
    - Bước nhờ AI đánh giá concept là tuỳ chọn. Nếu làm, nhận định của AI về contrast cần được kiểm lại bằng công cụ đo, vì nhận định về tỉ lệ contrast từ ngôn ngữ có thể sai.
  > câu nào trong decision sheet của bạn còn dùng chữ “trông”?
- Ví dụ: có (câu nói với developer của Layer 4, trong lesson)
- Câu hỏi hay gặp: “Em nên nộp theo định dạng nào?” Một trang cho decision sheet và token set, và một ảnh cho concept. Định dạng cụ thể theo file practice.
- 🎨 Visual hint: Series bubble, filled. Small specimen of the five role chips.

---

## 7. The Reveal

---

### IMAGE · Back to the start
- Kicker: The return
- Title: Concept lúc đầu
- Sub-line: Giờ bạn vẫn chọn nó chứ, và vì sao?
- On-slide: The mentee's concepts again, the two picks ringed: the mentee's with "Lý do của bạn", the instructor's with "Lý do của mình"
- Speaker notes:
  - Cảm ơn bạn. Bài tập về nhà nằm ở slide trước, và cả hai output (decision sheet và token set) đều là đầu vào cho buổi Figma.
  - Nhắc lại ý chính một lần nữa: bạn sẽ dành phần lớn sự nghiệp để đánh giá công việc bạn không làm ra, và năm layer là cách để ý kiến của bạn bảo vệ được.
  - Nếu bạn gặp một câu hỏi lớp chưa trả lời được, ghi lại và gửi trước buổi tiếp theo.
- Ví dụ: Không cần. Dùng concept của mentee.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: The three placeholders at full size, concept 1 and concept 3 ringed in `--sienna`, each with its one-sentence reason in `--ink-muted`.

---

### DIAGRAM · Kurosu and Kashimura, 1995
- Kicker: The finding
- Title: Hiệu ứng thẩm mỹ
- Sub-line: Đẹp thì dễ được tin là dễ dùng. Kurosu và Kashimura, 1995: 26 biến thể giao diện ATM. Độ hấp dẫn tương quan với độ dễ dùng cảm nhận, không đáng kể với các yếu tố dùng thật.
- On-slide: 26 ATM interface variations · appeal correlated with **perceived** ease of use, and not with **actual** usability factors
- Speaker notes:
  - Hitachi Design Center, 1995: người tham gia đánh giá 26 biến thể giao diện ATM theo độ hấp dẫn và độ dễ dùng, trước khi dùng thử.
  - Độ hấp dẫn tương quan mạnh với độ dễ dùng cảm nhận, còn tương quan với các yếu tố dùng thật thì không đáng kể.
  - Tractinsky lặp lại ở Israel (1997) và thấy cùng mối quan hệ; bản năm 2000 cho thấy nó còn sau khi người ta dùng thật.
  - Tất cả là điểm tự chấm chứ không phải kết quả làm task, nên không chứng minh cái đẹp gây ra điểm số.
  > Designer cũng tin như vậy. Bạn cũng tin như vậy ở đầu buổi học.
  - Với người dùng, đây là điều có thật và hữu ích: thiết kế đẹp đổi được sự khoan dung, nhưng sự khoan dung này có giới hạn và vấn đề nghiêm trọng vẫn lộ ra.
  - Với designer, đây là cái bẫy: vẻ đẹp che vấn đề khỏi người đánh giá.
  - NN/g cho rằng trong usability test, hiệu ứng này có thể che lỗi và làm lỗi khó được phát hiện, nhưng đó là quan sát của người làm nghề, chưa có nghiên cứu có đối chứng, nên dạy như một giả thuyết để kiểm trên concept của chính mình.
  - Hai biểu đồ trên slide chỉ minh hoạ chiều của kết quả, không phải dữ liệu gốc của nghiên cứu.
  > Lần gần nhất bạn khen một thiết kế đẹp, bạn đã thử dùng nó chưa?
- Ví dụ: có (nghiên cứu Kurosu và Kashimura 1995 và các bản lặp lại, trong lesson)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Two scatter plots on shared axes, drawn plainly. "Appeal vs perceived usability" steep and tight, `--sienna`. "Appeal vs actual usability" shallow and scattered, `--ink-muted`. Both are illustrative of the direction of the finding, not the study's data: label each "illustrative" in `--font-mono`. No chart junk, no gridlines beyond the axes.

---

### DIAGRAM · The floor rose
- Kicker: Why this matters now
- Title: Mặt bằng thẩm mỹ
- Sub-line: Màn hình nào cũng trông ổn thì bạn chọn bằng gì?
- On-slide: A signal only works while it separates the options. Looking fine no longer does.
- Speaker notes:
  - Các công cụ tạo sinh nâng mặt bằng thẩm mỹ lên cho mọi người, nên gần như mọi thứ bây giờ đều trông ổn.
  - Chỉ cần trông ổn thì không còn đủ để phân biệt các lựa chọn.
  > Một designer chỉ có gu làm công cụ đánh giá đã lặng lẽ mất công cụ đánh giá duy nhất của mình.
  - Concept bạn chọn lúc đầu cũng thuộc vùng “trông ổn”, nên nó qua được chỉ bằng cảm giác.
  - Nếu concept đó do AI vẽ thì tiêu chí vẫn như vậy.
  > Nguồn gốc không quan trọng. Tiêu chí giống nhau ở cả hai.
- Ví dụ: Không cần. Nhắc lại concept của mentee.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: A distribution curve of "visual quality" shown twice: a wide, low old curve in `--ink-muted`, and a compressed curve piled against the ceiling in `--sienna`. Nothing beneath the curves.

---

## 8. Layer 5 · Components

---

### SECTION DIVIDER · Layer 5
- Kicker: Layer 05
- Title: Components
- On-slide: Vì sao nó tồn tại?
- Speaker notes:
  - Layer nặng nhất và gần nhất với nỗi bực hằng ngày của bạn.
  - Layer này dễ chạy quá giờ nhất và đáng để chạy quá.
  - Đây là layer duy nhất có yếu tố chính trị, vì bạn đang học cách đánh giá công việc của quản lý.
- Ví dụ: Không cần. Slide chia phần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Five-plane locator, plane 5 in `--sienna`.

---

### COMPARE · Jakob's Law
- Kicker: Familiarity
- Title: Jakob’s Law
- Sub-line: Người dùng mang thói quen từ app khác sang app của bạn.
- On-slide: LEFT a conventional control. RIGHT a novel one doing the same job
- Speaker notes:
  - Người dùng dành phần lớn thời gian ở các sản phẩm khác và muốn sản phẩm của bạn chạy giống những cái họ đã biết.
  - Một component lạ khiến người dùng tốn thời gian học, và chi phí đó cần một lợi ích bạn gọi tên được.
  - Nielsen nói ông phát biểu luật này năm 2000 và nêu lại năm 2023 với ví dụ ô tìm kiếm: nhìn thấy rõ, nằm ở trên, tốt nhất ở bên phải.
  - Luật nói về việc nhất quán với quy ước, không nói quy ước nào cũng đúng, và không có con số đi kèm.
  > Bên phải mua được gì?
  - Thường là không có gì mà designer diễn đạt được.
  - Luật này không phản đối sáng tạo mà đòi hỏi khả năng biện minh cho nó.
  > Component nào trong concept của bạn khác thói quen người dùng, và bạn gọi tên được lợi ích của nó chưa?
- Ví dụ: bản nháp (một designer tự vẽ bộ chọn ngày dạng vòng tròn cho form đặt lịch trong khi cả team và người dùng đã quen lịch dạng lưới)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SCHEMATIC, matched frames, same task in each. LEFT a standard control drawn from the kit. RIGHT the same function as an invented control. Neither marked. Let the mentee work out which one they'd rather hand to a user.

---

### DIAGRAM · A component is inherited reasoning
- Kicker: What's baked in
- Title: Component có sẵn
- Sub-line: Đã có người nghĩ giúp bạn rồi.
- On-slide: Default · hover · focus · active · disabled · loading · error · empty
- Speaker notes:
  > Dùng hệ thống không phải là ràng buộc với sáng tạo. Đó là tái sử dụng suy nghĩ.
  - Khi hiểu điều này, bạn không còn coi design system là một cái lồng, và chuyển biến đó đáng giá cả layer.
  - State là thứ junior hay bỏ qua.
  > Component chỉ được định nghĩa ở trạng thái default là một bức tranh, không phải một component.
  - State bị thiếu trở thành chỗ để developer tự ứng biến, nghĩa là designer đã ngừng đưa ra quyết định giữa chừng.
  - Một component có lý do nằm sau những chỗ trông lạ: năm 2020 đội GOV.UK đổi ô nhập số từ type="number" sang type="text" inputmode="numeric", vì trình đọc màn hình báo ô không có nhãn, phần mềm đọc chính tả không điền được, và Chrome nuốt chữ cái mà không báo.
  - Bằng chứng ở đây là lỗi trình duyệt và trợ năng, không phải dữ liệu người tham gia, nhưng lý do được công bố và có thể hỏi lại.
  - Một nút từ thư viện công khai thường có khoảng ba trong tám state ở bản thiết kế đầu.
  > Component của bạn có bao nhiêu trong tám state?
- Ví dụ: có (GOV.UK đổi type="number" sang inputmode="numeric", blog của GDS ngày 24/2/2020) và bản nháp (một file Figma chỉ có nút ở state default và hover, và developer tự quyết định disabled và loading)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SCHEMATIC. One button exploded into its eight states in a grid, each labelled in mono. Default drawn solid. The other seven drawn in `--sienna` hairline outline only, so what's usually missing is literally an outline waiting to be filled. Có thể thêm ảnh component thật của GOV.UK từ `assets/real-layer-5-components/` (button, date input, character count) bên cạnh lưới tám state, để thấy một component thật nằm ở đâu trong lưới đó.

---

### DIAGRAM · Tesler's Law
- Kicker: The best law for this conversation
- Title: Tesler’s Law
- Sub-line: Độ phức tạp không biến mất, chỉ là ai đó phải gánh.
- On-slide: Either the user absorbs it, or the system does.
- Speaker notes:
  - Đây là luật hữu ích nhất của buổi cho các cuộc trao đổi với developer và BA.
  - Nó biến một cuộc tranh luận về gu thành một câu hỏi phân bổ.
  - "Mình nghĩ cái này nên đơn giản hơn" mời người nghe phản đối.
  > "Độ phức tạp này phải nằm ở đâu đó, và hiện giờ nó nằm ở người dùng. Có thể để nó nằm ở phía mình không?"
  - Larry Tesler nêu ý này ở Xerox PARC vào giữa thập niên 1980, và lập luận "một kỹ sư tốn thêm một tuần để hàng triệu người đỡ mất mỗi người một phút" là lập luận của ông chứ không phải số liệu.
  - Bruce Tognazzini phản biện một phần: khi công cụ đơn giản hơn, người ta nhận những việc phức tạp hơn.
  - Kỹ sư dễ đồng ý với cách đặt thứ hai vì họ vốn đã nghĩ theo cách đó.
  > Độ phức tạp trên màn hình của bạn đang nằm ở ai?
- Ví dụ: bản nháp (form đăng ký bắt người dùng tự nhập mã vùng, trong khi hệ thống có thể suy ra từ số điện thoại)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SCHEMATIC. A single mass on a beam between two labelled ends, "user" and "system". Shown twice: mass at the user end, mass at the system end. Identical mass in both, `--ink` fill. The beam tilts; the mass never shrinks.

---

### DIAGRAM · The hard case
- Kicker: What if it's actually bad?
- Title: Khi component khó hiểu
- Sub-line: Đừng vội nghĩ là tại mình.
- On-slide: TWO POSSIBILITIES: **The component is well-reasoned** and you haven't learned to read it · **The component is sloppy** and your confusion is accurate. ONE TEST: run the five layers on the component itself.
- Speaker notes:
  - Component thường tệ thật, và nên nói thẳng điều đó thay vì giả vờ hệ thống luôn đúng.
  - Đây lại là Gulf of Evaluation, ở một bậc cao hơn: bạn không đánh giá được màn hình và cũng không đánh giá được hệ thống tạo ra nó.
  - Đáp án không phải "tin hệ thống" và cũng không phải "chỉ trích hệ thống".
  - Chạy năm layer lên chính component: spacing bên trong có nằm trên thang không, có một primary rõ không, chữ có lấy từ cùng thang không, vai trò màu và contrast có giữ ở mọi state không, mọi state có được định nghĩa không.
  - Nếu các quyết định hợp lý thì khoảng cách nằm ở bạn và đó là vấn đề học, một tin tốt.
  - Nếu hai quyết định không hợp lý thì khoảng cách nằm ở component, và bạn có ngôn ngữ cụ thể thay cho một cảm giác mơ hồ.
  > Đây là bề mặt thứ ba hôm nay: màn hình bạn không làm ra, concept bạn vẽ, và thư viện component nằm bên dưới cả hai. Vẫn là một công cụ.
- Ví dụ: có (date input của GOV.UK, vì lịch sử thiết kế của nó đã được công bố: ba ô riêng, và bộ chọn lịch không bao giờ là cách nhập duy nhất) và bản nháp (một designer thấy dropdown của thư viện công khai khó hiểu, chạy năm layer và thấy disabled state không đạt contrast)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SCHEMATIC. The five-plane stack rotated ninety degrees and aimed at a single component instead of a screen, so the instrument is visibly being reused. Two of the five planes flagged in `--sienna` with mono labels reading "doesn't resolve". The other three plain.

---

### STATEMENT · The guardrail
- Kicker: Say this out loud
- Title: Ask.\n*Don't indict.*
- On-slide: > *"I ran our button against these five checks and the internal spacing and the disabled state don't resolve for me. Can you walk me through the reasoning?"*
- Speaker notes:
  > Hỏi, đừng kết tội.
  > "Mình chạy button của team qua năm check này, spacing bên trong và disabled state chưa hợp lý với mình. Anh chị giải thích giúp mình lý do được không?"
  - Câu hỏi này khiến một junior trông cẩn thận.
  - Cùng một quan sát, nếu nói thành "design system của mình hỏng", sẽ khiến họ trông như một vấn đề, và điều đó được nhớ lâu hơn việc họ đúng hay sai.
  > Một junior đúng nhưng không còn ai muốn làm việc cùng thì chưa thắng gì.
- Ví dụ: Không cần. Ví dụ nằm trong chính câu mẫu.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Two speech bubbles using the deck's series bubble shape. The question in `--sienna`, open and generously sized. The accusation in `--ink-ghost`, smaller and tighter. Same words are not used in both; the contrast is in the framing, not the volume.

---

### STATEMENT · Dev sentence 05
- Kicker: Say this
- Title: *"Our button already handles\ndisabled and loading. If I make\na new one, we maintain two\nof them forever."*
- On-slide: all five sentences, stacked small beneath
- Speaker notes:
  > "Button hiện có đã xử lý disabled và loading. Nếu mình làm cái mới, team phải bảo trì hai cái mãi mãi."
  - Câu này kết bằng chi phí, thứ ngôn ngữ mà người nghe vốn đã quen suy nghĩ.
  > Trong cả năm câu, không câu nào có chữ "trông".
- Ví dụ: có (câu nói với developer của Layer 5, trong lesson)
- Câu hỏi hay gặp: None.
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
  - Đây là phần thưởng của việc mang một màn hình suốt buổi.
  > Bước nào tạo khác biệt lớn nhất?
  - Câu trả lời khác nhau và cái nào cũng đáng nghe.
  - Sửa spacing trước làm lộ vấn đề hierarchy, nên các layer chạy theo thứ tự đọc, và bạn vừa thấy điều đó xảy ra thay vì được kể.
  - Không có phần tử, chữ hay ảnh nào được thêm vào.
- Ví dụ: có (màn hình theo dõi đơn hàng qua sáu trạng thái, trong lesson)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: REAL. Six thumbnails of the same screen in a row, each labelled in mono with the layer just applied. The progression must be legible at a glance from across a table. This is the deck's closing image and worth building carefully.

---

### TWO-COLUMN · Two outputs
- Kicker: What you take away
- Title: Hai output của buổi
- Sub-line: Bạn làm gì, và vì sao làm vậy.
- On-slide: LEFT **Decision sheet** what changed · which layer · which rule · the sentence you'd say to a dev. RIGHT **Token set** spacing scale · type scale · colour roles · what's still undefined
- Speaker notes:
  - Concept đã chọn chưa phải phần quan trọng nhất, vì ai cũng cho xem được một concept.
  - Chỉ có lý do mới tranh luận được hiệu quả.
  - Token set không phải một bảng màu tự nghĩ ra mà là hệ thống ngầm của một màn hình thật, được đo ra và viết xuống. Ở bài tập về nhà, bạn đo một màn hình tham chiếu rồi vẽ lại với theme của product để có bảng token này.
  > Người viết hệ thống ngầm ra thành văn bản trở nên hữu ích hơn nhiều so với công sức họ bỏ ra.
  - Token set là đầu vào cho nhiệm vụ 1 của buổi Figma, nơi chúng trở thành variables, và sau đó giúp công cụ tạo sinh không tự bịa ra một hệ thống riêng ở mỗi màn hình.
  - Decision sheet là đầu vào cho critique, nơi câu hỏi chuyển từ "bạn có thích không" sang "lý do được nêu có đứng vững không".
- Ví dụ: có (hai output của lesson)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: The deck uses `assets/diagrams/series-map.html` (vị trí bài trong chuỗi, hai output, và token set là input của task đầu tiên bên Figma) in place of the two hand-drawn document specimens. The specimens remain in the slide file, hidden.

---

### STATEMENT · The one thing
- Kicker: Tổng kết
- Title: Bạn sẽ dành phần lớn sự nghiệp để đánh giá công việc bạn không làm ra.
- Sub-line: Lần tới ngồi trong buổi review, bạn có điều để nói ngoài “em thấy chưa ổn lắm”.
- On-slide: The five layers are not a checklist for making screens. They're how you form an opinion you can defend.
- Speaker notes:
  > Bạn sẽ dành phần lớn sự nghiệp để đánh giá công việc bạn không làm ra.
  - Đến đây, phụ đề ở trang bìa mới có đủ nghĩa.
  - Mọi bề mặt hôm nay đều có nguồn từ trước: màn hình bạn không làm, concept bạn vẽ từ process map, component của người khác.
  - Không thứ nào trong buổi này được tạo từ trang trắng, và đó là điều kiện thật của công việc.
  > Bảo vệ được một ý kiến là năng lực hiếm hơn mức đáng ra phải có.
- Ví dụ: Không cần. Slide kết, không giới thiệu khái niệm mới.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SCHEMATIC. The three surfaces from the session as three small specimens (a grid of screens, one screen, one component), all three feeding into the five-plane instrument in `--sienna`. The instrument is the constant; the surfaces change.

---

## 10. Practice and homework

---

### MILESTONE · Practice
- Kicker: Practice
- Num: 16 min
- Title: Choose between\n*your* concepts
- Prompt: Run the five layers on each concept. Fill one row per layer. Pick one and say why the others lost.
- On-slide: nothing else
- Speaker notes:
  - Practice chạy trên hai hoặc ba concept bạn vẽ cho một bước trong process map, không chạy trên màn hình giao đồ ăn. Màn hình giao đồ ăn là bề mặt để dạy, còn flow của bạn là bề mặt để thực hành.
  - Chạy năm layer lên từng concept theo thứ tự, dừng ở layer đầu tiên không ổn, và điền decision sheet với mỗi layer một dòng.
  - Layer 1 và 2 được đối chiếu với process map: gì thuộc cùng nhau ở bước này, và hành động chính duy nhất là gì.
  - Mỗi dòng của decision sheet gồm quyết định, layer, luật và câu nói với developer.
  - Sau khi chọn một concept, mỗi concept còn lại cần một dòng giải thích vì sao thua theo layer chứ không theo gu.
  - Ở phần share-back, mình đóng vai developer và hỏi "says who?" cho từng dòng cho đến khi lý do đứng được mà không cần chữ "trông".
  - Token set được hoàn thành ở bài tập về nhà.
  - Blur và desaturate áp dụng được lên concept của bạn trong vài giây.
  > Chọn một concept bằng cảm giác trước và nói lý do trong một câu.
- Ví dụ: có (practice của lesson: chọn giữa các concept của chính mình)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Full-bleed milestone treatment. Large "16 min", title, prompt. No diagram.

---

### DIAGRAM · Homework
- Kicker: After the session
- Title: Bài tập về nhà
- Sub-line: Vẽ lại một màn hình thật bằng theme của bạn.
- On-slide: **01 · Reference screen** · **02 · Five-layer audit** · **03 · Redraw with your theme** · **04 · Three forced changes**
- Speaker notes:
  - Bài tập về nhà là vẽ lại một màn hình thật với theme của product bạn, để học cách người ta sắp xếp bố cục và áp dụng UI.
  - **Màn hình tham chiếu**
    - Một màn hình thật cùng loại tác vụ với product, không nhất thiết cùng ngành. Chụp ảnh, ghi nguồn, và viết một câu về công việc của màn hình trước khi vẽ, để không chép bố cục cùng với lập luận của người khác.
  - **Đo bằng năm layer**
    - Mỗi layer một dòng có số thật: gap đo được và có nằm trên thang không, phần tử primary, số cỡ chữ và weight, vai trò từng màu và contrast chữ phụ, component có sẵn. Đo trước, vẽ sau.
  - **Vẽ lại với theme của bạn**
    - Giữ cấu trúc nhóm và thứ bậc của bản gốc, thay token bằng token của product: màu theo role, font, thang spacing. Viết token ra thành bảng và ghi ít nhất một thứ chưa được định nghĩa. Bảng token này là đầu vào cho buổi Figma.
  - **Ba chỗ theme buộc bạn đổi quyết định**
    - Ví dụ màu brand không đạt contrast ở chỗ bản gốc dùng xám, hoặc font rộng hơn làm dòng ngắt khác đi. Mỗi chỗ ghi bản gốc làm gì, bạn đổi gì, thuộc layer nào và vì sao. Kèm hai câu nói với developer cho hai layer bản gốc làm tốt nhất.
  - Bản vẽ lại chỉ để học. Không dùng nguyên cho product thật và không đăng công khai, trừ khi nguồn là design system mở có giấy phép và đã ghi nguồn. Thời gian khoảng 2 đến 3 giờ.
  > Màn hình này làm công việc gì cho người dùng, và theme của bạn buộc bạn đổi quyết định nào?
- Ví dụ: bản nháp (màn hình theo dõi của một app khác, vẽ lại với màu brand không đạt contrast…)
- Câu hỏi hay gặp: “Em chép nguyên bố cục có được không?” Được khi để học. Nhưng viết một câu về công việc của màn hình trước, để bạn chép lập luận chứ không chỉ chép hình.
- 🎨 Visual hint: Four numbered cards in a row (Design System Card Row), the redraw card emphasised in `--ink` fill with the number in `--yellow`. No specimen.


---

## 11. End

---

### END
- Title: UI Fundamentals
- Subtitle: Judging design decisions you didn't make.
- On-slide: Winnie Nguyen · 2026
- Speaker notes:
  - None.
- Ví dụ: Không cần. Slide kết thúc.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Same visual language as the cover, quieter. The tracking screen now shown in its corrected state, small.
