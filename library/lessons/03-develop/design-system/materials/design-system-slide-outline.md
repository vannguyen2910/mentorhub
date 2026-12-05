---
title: "Design System"
lesson_file: "design-system-lesson.md"
level: ""
slide_count: 56
duration: "60+ min"
status: matches-built-deck
built_deck: "https://claude.ai/artifact/2XttocTrWFmJaygtuRUnFM"
last_synced: 2026-12-05
---

> **Source of truth:** `design-system-lesson.md`
> Reverse-sync ngày 2026-12-05 từ deck đã dựng (56 slide). Chữ trên slide và speaker notes lấy nguyên văn từ deck.
> Bản outline cũ: `_archive/design-system-slide-outline-pre-deck-sync-2026-12-05.md`.

---

## Session metadata

| Field | Value |
|---|---|
| Program | ux-class |
| Track / session | UI/UX Fundamentals 07, Mid to Senior 06 |
| Stage | Develop |
| Prior session | Concept validation |
| Next session | AI Prototype |
| Running example | App đặt lịch hẹn |

---

## Slide structure: 56 slides

- Open (slide 1 đến 3): Cover, Agenda, Ice breaker.
- 01 Why a system (4 đến 8) → 02 Atomic Design (9 đến 22) → 03 Screens first (23 đến 33, có 5 slide ví dụ).
- 04 Setup in Figma (34 đến 41) → 05 Figma and code (42 đến 49) → 06 System for AI (50 đến 55, có Q&A).
- Close (56): Practice.
- Đang ẩn trên deck: `ui-kit`, `disc-1`, `token-definition`.
- Thảo luận: ba điểm dừng `disc-1`, `disc-2`, `disc-3`, cùng Ice breaker và "Chuyện của bạn".
- Deck không có slide `MILESTONE`, không có quick check và không ghi thời lượng.

---

## Slides

## Mở đầu

### COVER · Design System
- Slide: 1 · `cover`
- Kicker: Develop
- Title: Design\nSystem
- On-slide:
  - 2026 · Winnie Nguyen
  - Từ màn hình đã có đến một hệ thống AI đọc được
- Speaker notes:
  - Hôm nay mình sẽ đi từ vài màn hình đến một design system nhỏ, để buổi sau bạn đưa được cho AI dùng.
  - Bạn không cần dựng một hệ thống lớn. Nó giúp màn hình làm sau đồng bộ với màn hình làm trước là đã có ích.
  - Mình sẽ cùng trả lời mấy câu hỏi này.
  - Tách giao diện thế nào cho có hệ thống?
  - Vẽ gì trước khi dựng hệ thống?
  - Rồi dựng nó trên Figma như thế nào?
  - Bản trên Figma có giống bản của developer không?
  - Nó giúp gì cho AI prototype?
  - Buổi này hơn một giờ, giữa chừng có vài lúc mình dừng lại để bạn thảo luận và kể chuyện của bạn.
  - Bài tập về nhà là vẽ vài màn hình chính rồi dựng design system từ đó, và bạn sẽ còn dùng nó ở các buổi sau.
  - Bạn nên mở sẵn file Figma của dự án mình để vừa học vừa đối chiếu.
- 🎨 Visual hint: REAL, Wireframe vẽ tay xếp trên bàn tối.

### NUMBERED · Nội dung buổi học
- Slide: 2 · `agenda`
- Kicker: Agenda
- Title: Nội dung\nbuổi học
- On-slide:
  - 01
  - Why a system
  - 02
  - Atomic Design
  - 03
  - Screens first
  - 04
  - Setup in Figma
  - 05
  - Figma and code
  - 06
  - System for AI
- Speaker notes:
  - Buổi học có sáu phần, bắt đầu từ lý do cần một hệ thống và kết thúc ở cách AI đọc hệ thống đó.
  - **1. Why a system**
  - Mình bắt đầu từ một lỗi ai cũng từng gặp: cùng một nút mà mỗi màn hình một kiểu.
  - Mình cũng sẽ thống nhất với nhau cách hiểu hai từ design system và token.
  - **2. Atomic Design**
  - Đây là cách tách giao diện thành các phần lắp ghép được.
  - Mình đi qua năm cấp, mỗi cấp có ảnh ví dụ.
  - **3. Screens first**
  - Mình vẽ màn hình chính trước, rồi tìm phần nào lặp lại.
  - **4. Setup in Figma**
  - Những phần lặp đó được đưa vào một file Figma.
  - Phần này nói về variables, property, cách đặt tên và cấu trúc file.
  - **5. Figma and code**
  - Ở đây mình so design system trên Figma với bản mà developer dùng trong code.
  - Bạn sẽ thấy hai bên hay lệch ở đâu và designer có thể làm gì.
  - **6. System for AI**
  - Mình xem AI đọc gì từ file Figma, và vì sao file có hệ thống thì AI làm tốt hơn.
  - Cuối phần này có một checklist để bạn kiểm tra file của mình.
- 🎨 Visual hint: TYPOGRAPHIC, chỉ có chữ. Hiện theo 6 click.

### STATEMENT · Ice breaker
- Slide: 3 · `ice-breaker`
- Kicker: None.
- Title: Ice breaker
- On-slide:
  - Hiện tại trong công ty của bạn đang sử dụng Design System như thế nào?
- Speaker notes:
  - slide trên deck không có notes.
- 🎨 Visual hint: SCHEMATIC, Ba khung màn hình xếp chồng lệch nhau, một khung có đường rối và dấu hỏi.

## Vì sao cần một hệ thống

### SECTION DIVIDER · Why a system
- Slide: 4 · `divider-01`
- Num: 01
- Kicker: None.
- Title: Why a\nsystem
- On-slide:
  - Vì sao màn hình thứ mười không khớp màn hình đầu tiên
- Speaker notes:
  - Mình bắt đầu bằng một lỗi nhỏ mà gần như file nào cũng có.
  - Thường không phải do ai làm ẩu đâu. Mỗi lần vẽ, mình lại chọn giá trị từ đầu nên nó lệch dần.
  - Mình sẽ xem lỗi đó trông thế nào, rồi nói về design system, token và UI kit.
- 🎨 Visual hint: TYPOGRAPHIC, chỉ có chữ.

### COMPARE · Một nút, ba kiểu
- Slide: 5 · `one-button`
- Kicker: Ví dụ
- Title: Một nút, ba kiểu
- On-slide:
  - Chọn dịch vụ
  - Tiếp tục
  - Bo góc 8 · #2F6FED · cách 16
  - Chọn giờ
  - Tiếp tục
  - Bo góc 12 · #2F6FED · cách 20
  - Xác nhận
  - Tiếp tục
  - Bo góc 8 · #2563EB · cách 16
- Speaker notes:
  - Đây là ba màn hình của một app đặt lịch hẹn.
  - Bạn thử tìm xem nút Tiếp tục khác nhau ở đâu trước khi mình mở từng chỗ.
  - **1. Chọn dịch vụ**
  - Nút bo góc 8, nền #2F6FED, các thẻ cách nhau 16.
  - Nhìn riêng màn hình này thì không có gì sai.
  - **2. Chọn giờ**
  - Bo góc thành 12, khoảng cách thành 20.
  - Hai con số này nhỏ đến mức người vẽ khó tự nhận ra.
  - **3. Xác nhận**
  - Bo góc và khoảng cách quay về 8 và 16, nhưng màu nền lại là #2563EB.
  - Hai mã xanh nhìn gần giống nhau, phải bấm vào mới biết là khác.
  - Mỗi chỗ chỉ lệch một chút, nhưng người dùng vẫn cảm thấy app không đồng đều, còn developer thì phải hỏi lại.
  - Mỗi màn hình được vẽ một ngày khác nhau, và lần nào designer cũng chọn một giá trị trông ổn.
  - App lên đến ba mươi màn hình thì mấy chỗ lệch nhỏ này sẽ dồn lại thành việc lớn.
  - Ba màn hình này sẽ quay lại nhiều lần trong buổi.
- 🎨 Visual hint: SCHEMATIC, khối và thẻ viền như trên deck. Hiện theo 3 click.

### DIAGRAM · Design system là gì?
- Slide: 6 · `definition`
- Kicker: Định nghĩa
- Title: Design system\nlà gì?
- On-slide:
  - WHAT
  - Bộ quy ước chung giúp cả team thiết kế và làm sản phẩm theo cùng một cách
  - Quy ước được viết ra để ai cũng mở xem và dùng lại được
  - Sản phẩm thay đổi thì design system cũng cần người cập nhật
  - Khi chưa chắc nên làm thế nào, cả team tra ở đây
  - WHY
  - Màn hình mới làm nhanh hơn và vẫn đồng bộ với màn hình cũ
  - Designer, developer và PM gọi cùng một component bằng cùng một tên
  - Bạn bớt chỉnh giao diện lặt vặt, có thêm thời gian cho bài toán của user
  - Người mới vào team đọc quy ước là có thể bắt đầu làm
  - WHEN
  - Sản phẩm còn phát triển lâu dài và có nhiều màn hình lặp lại
  - Có từ hai người trở lên cùng thiết kế hoặc cùng làm sản phẩm
  - Bản thử làm một lần rồi bỏ thì bạn chưa cần đến nó
  - Hãy bắt đầu nhỏ với những phần đang lặp lại nhiều nhất
- Speaker notes:
  - **1. What**
  - Design system là một bộ quy ước chung để cả team thiết kế và làm sản phẩm nhất quán.
  - Vì quy ước đã được viết ra, người mới vào team đỡ phải hỏi hay đoán.
  - Bên trong nó có những gì thì mình sẽ đi từng phần ở các slide sau.
  - Design system cũng là chỗ để tra lại: ví dụ bạn không chắc nút phụ dùng khi nào thì mở ra xem là biết.
  - **2. Why**
  - Với app đặt lịch, thống nhất một màu chính và một kiểu nút là đủ để ba màn hình khớp nhau.
  - Muốn đổi màu thương hiệu, bạn đổi giá trị ở một chỗ thay vì sửa từng màn hình.
  - Developer đỡ phải hỏi lại màn hình nào mới đúng.
  - Nếu danh sách đó được đặt tên rõ, AI cũng có cái để chọn thay vì tự nghĩ ra giá trị mới.
  - Người mới vào đọc quy ước là làm được màn hình đầu tiên mà ít phải hỏi lại.
  - **3. When**
  - Sản phẩm có từ vài màn hình, hoặc hơn một người cùng làm, là lúc nên có.
  - Còn nếu bạn chỉ phác ý tưởng một buổi rồi bỏ thì chưa cần, dựng xong cũng đâu dùng lại.
  - Không cần dựng đủ ngay từ đầu. Bắt đầu từ phần đang lặp nhiều nhất, như nút và ô nhập, rồi thêm dần.
  - (tùy chọn) Nếu có người hỏi làm một mình có cần không: vẫn đáng, vì bạn của tháng sau cũng không nhớ hôm nay đã chọn màu nào.
  - Tiếp theo mình nói về thứ nhỏ nhất trong hệ thống: token.
- 🎨 Visual hint: SCHEMATIC, Ba tầng xếp chồng. Hiện theo 3 click.

### COMPARE · UI kit và design system
- Slide: 7 · `ui-kit`
- Kicker: So sánh
- Title: UI kit và design system
- On-slide:
  - UI kit
  - Một bộ sưu tập phần tử
  - Người vẽ tự quyết dùng cái nào
  - Design system
  - Phần tử, tokens và quy tắc dùng
  - Cách dùng đã được viết ra
  - Ví dụ một quy tắc: mỗi màn hình chỉ có một nút primary.
- Speaker notes:
  - Giả sử file UI kit có hai mươi kiểu nút, bạn chọn cái nào cho màn hình Xác nhận?
  - **1. UI kit**
  - UI kit là một bộ sưu tập phần tử đã vẽ sẵn.
  - Bạn có phần tử đẹp để kéo ra dùng, và nó giúp làm nhanh ở giai đoạn đầu.
  - Khi nào dùng kiểu nào thì kit không nói, nên mỗi người vẫn chọn một kiểu.
  - **2. Design system**
  - Design system có thêm quy tắc dùng, và giá trị trong từng phần tử được lấy từ một nơi chung là tokens.
  - Cách dùng đã được viết ra, nên người mới vào team không phải đoán.
  - Ví dụ quy tắc mỗi màn hình chỉ một nút primary.
  - Có quy tắc đó thì ở màn hình Xác nhận, bạn biết ngay nút nào là nút chính.
  - UI kit vẫn dùng được làm điểm bắt đầu, phần mình phải thêm là quy tắc và tokens của sản phẩm.
- 🎨 Visual hint: SCHEMATIC, khối và thẻ viền như trên deck. Hiện theo 3 click.

### STATEMENT · UI kit là đủ?
- Slide: 8 · `disc-1`
- Kicker: None.
- Title: UI kit là đủ?
- On-slide:
  - “Đã có UI kit đẹp rồi thì không cần design system nữa.” Bạn đồng ý không?
- Speaker notes:
  - Mình vừa phân biệt UI kit với design system. Giờ thử bàn về một câu hay nghe nhé.
  - Câu trên slide: “Đã có UI kit đẹp rồi thì không cần design system nữa.” Bạn đồng ý hay không?
  - Mỗi người gõ “đồng ý” hoặc “không” kèm một lý do vào chat, rồi vài bạn bật mic.
  - Câu trả lời hay gặp:
  - Đồng ý, vì sản phẩm nhỏ và chỉ một người làm.
  - Không, vì kit không nói khi nào dùng kiểu nào.
  - Không, vì màu và khoảng cách của kit chưa chắc khớp sản phẩm.
  - Tuỳ, kit đủ cho giai đoạn phác ý tưởng.
  - Hỏi tiếp: team bạn đang phải đoán điều gì mà kit không nói?
  - Dù chọn bên nào, muốn dựng quy tắc thì phải biết màn hình tách được thành những phần nào, đó là Atomic Design.
- 🎨 Visual hint: SCHEMATIC, Hai người đang trò chuyện, một bong bóng có tia sáng, một bong bóng có dấu hỏi.

## Atomic Design

### SECTION DIVIDER · Atomic Design
- Slide: 9 · `divider-02`
- Num: 02
- Kicker: None.
- Title: Atomic\nDesign
- On-slide:
  - Tách giao diện thành phần nhỏ lắp ghép được
- Speaker notes:
  - Muốn có hệ thống thì trước hết phải biết màn hình tách ra được những phần nào.
  - Atomic Design của Brad Frost là cách tách phổ biến nhất, và cũng hay bị hiểu sai nhất.
  - Phần này đi qua định nghĩa, năm cấp, vị trí của tokens và những lỗi hay gặp.
- 🎨 Visual hint: TYPOGRAPHIC, chỉ có chữ.

### DIAGRAM · Atomic Design là gì?
- Slide: 10 · `atomic-definition`
- Kicker: Định nghĩa
- Title: Atomic Design\nlà gì?
- On-slide:
  - WHAT
  - Phương pháp của Brad Frost để xây design system theo thứ bậc
  - Dùng như một cách tư duy, bạn đi qua lại giữa các cấp
  - Ý tưởng mượn từ hoá học, các phần nhỏ ghép thành phần lớn
  - WHY
  - Nhìn cùng lúc cả màn hình và từng phần tạo nên nó
  - Phần nhỏ làm một việc thì dễ dùng lại và dễ kiểm tra
  - Tách cấu trúc (template) khỏi nội dung thật (page)
  - Cả team có chung từ vựng khi nói về giao diện
  - WHEN
  - Áp dụng được cho cả web lẫn app, dùng công nghệ nào cũng được
  - Team có thể đổi tên các cấp cho dễ gọi, miễn là giữ thứ bậc
  - Dùng khi dựng mới, hoặc khi sắp xếp lại giao diện đang có
- Speaker notes:
  - Atomic Design là một cách để gọi tên các phần của giao diện và thấy cái nào chứa cái nào.
  - **1. What**
  - Frost gọi đây là phương pháp gồm năm giai đoạn cùng diễn ra để xây design system có thứ bậc.
  - Ông mượn hình ảnh hoá học: atoms ghép thành molecules, rồi thành organisms.
  - Từ templates trở đi, ông chuyển sang từ quen thuộc của ngành để đồng nghiệp và khách hàng dễ hiểu.
  - **2. Why**
  - Bạn chuyển qua lại được giữa chi tiết và tổng thể.
  - Ví dụ xem riêng nút Tiếp tục, rồi xem nó trên cả màn hình Chọn giờ.
  - Template giữ cấu trúc nội dung, còn page đưa nội dung thật vào để thử, như một tên dịch vụ dài bốn mươi ký tự.
  - Cả team cũng có chung từ vựng khi nói về một phần của màn hình.
  - Phần nhỏ chỉ làm một việc thì dễ dùng lại, và kiểm tra riêng từng cái cũng dễ hơn.
  - **3. When**
  - Giao diện nào cũng áp dụng được, cả web lẫn app, không gắn với công nghệ nào.
  - Bạn cứ xem đây là một mental model, cần cấp nào thì quay lại cấp đó.
  - Team thấy tên atoms, molecules khó nói thì đổi tên được, miễn giữ thứ bậc.
  - Sản phẩm đã có sẵn giao diện thì vẫn dùng được để sắp xếp lại.
  - Slide sau là năm cấp trên cùng một ví dụ.
- 🎨 Visual hint: SCHEMATIC, Một nguyên tử với ba quỹ đạo. Hiện theo 3 click.

### DIAGRAM · Năm cấp của Atomic Design
- Slide: 11 · `five-levels`
- Kicker: Năm cấp
- Title: Năm cấp của Atomic Design
- On-slide:
  - Atoms
  - nút, label, ô nhập, icon
  - Molecules
  - ô tìm kiếm, một dòng giờ trống
  - Organisms
  - header, danh sách giờ trống
  - Templates
  - khung màn hình Chọn giờ, chưa có nội dung
  - Pages
  - màn hình Chọn giờ ngày 12/12 với sáu giờ thật
- Speaker notes:
  - Mình lấy màn hình Chọn giờ của app đặt lịch hẹn làm ví dụ cho năm cấp.
  - Mỗi cấp được ghép từ cấp trước nó.
  - **1. Atoms**
  - Chữ giờ, nút, icon là những thứ không tách nhỏ hơn được mà vẫn có nghĩa.
  - **2. Molecules**
  - Một dòng gồm giờ và nút chọn là vài atom làm chung một việc.
  - **3. Organisms**
  - Danh sách giờ trống là một khu vực riêng, gồm nhiều dòng giống nhau.
  - **4. Templates**
  - Đây mới chỉ là khung, có chỗ cho header, lịch, danh sách giờ và nút.
  - Khung này dùng lại được cho ngày khác và dịch vụ khác.
  - **5. Pages**
  - Khung được đổ nội dung thật: ngày 12/12, tên dịch vụ, sáu giờ còn trống.
  - Đến bước này bạn mới biết bố cục có ổn với nội dung thật hay không.
  - Frost mượn hình ảnh hoá học, nguyên tử ghép thành phân tử rồi thành cơ thể.
  - Năm slide tiếp theo đi vào từng cấp bằng ảnh ví dụ.
- 🎨 Visual hint: SCHEMATIC, Atoms; Molecules; Organisms; Templates; Pages. Hiện theo 5 click.

### IMAGE · Atoms là gì?
- Slide: 12 · `level-atoms`
- Kicker: Cấp 1 / 5
- Title: Atoms là gì?
- On-slide:
  - Là gì: phần tử nhỏ nhất, tách nữa là mất chức năng
  - Thường gặp: button, link, label, ô nhập, icon, tag
  - Trong ảnh: nút chính, nút phụ, nút cảnh báo và link Back
  - Ảnh: GOV.UK Design System (Open Government Licence v3.0)
- Speaker notes:
  - Cấp đầu tiên là những mảnh nhỏ nhất.
  - **1. Là gì**
  - Atom là phần tử nhỏ nhất, tách nhỏ hơn nữa thì không còn làm được việc gì.
  - Ví dụ một nút tách ra chỉ còn hình chữ nhật và chữ, không còn bấm để làm gì.
  - **2. Thường gặp**
  - Button, link, label, ô nhập, icon, tag, hoặc một dòng chữ như heading và đoạn văn.
  - **3. Trong ảnh**
  - Ảnh lấy từ GOV.UK Design System của chính phủ Anh.
  - Ba nút là cùng một atom button, chỉ khác variant: chính, phụ và cảnh báo.
  - Link Back là một atom khác, dùng để quay lại bước trước.
  - Một atom đứng riêng thì chưa cho bạn biết nhiều. Màu nền hay bo góc của nó được lấy từ tokens.
  - Với app đặt lịch, nút Tiếp tục là atom nên làm trước, vì màn hình nào cũng dùng.
- 🎨 Visual hint: REAL, Ba nút và một link Back của GOV.UK Design System. Hiện theo 3 click.

### IMAGE · Molecules là gì?
- Slide: 13 · `level-molecules`
- Kicker: Cấp 2 / 5
- Title: Molecules là gì?
- On-slide:
  - Là gì: vài atom ghép lại để làm một việc
  - Thường gặp: trường nhập có label, ô tìm kiếm, checkbox có chữ, breadcrumbs
  - Trong ảnh: tiêu đề, dòng gợi ý và ô nhập thành một trường nhập
  - Ảnh: GOV.UK Design System (Open Government Licence v3.0)
- Speaker notes:
  - Ghép vài atom lại thì được cấp thứ hai.
  - **1. Là gì**
  - Molecule là vài atom ghép lại và cùng làm một việc.
  - **2. Thường gặp**
  - Trường nhập có label, ô tìm kiếm gồm ô nhập và nút, checkbox kèm chữ, hoặc breadcrumbs gồm nhiều link.
  - **3. Trong ảnh**
  - Tiêu đề, dòng gợi ý và ô nhập là ba atom.
  - Ghép lại thì chúng làm một việc là hỏi và nhận câu trả lời.
  - Brad Frost lấy ví dụ ô tìm kiếm, trong đó label giải thích ô nhập còn nút để gửi đi.
  - Vì chỉ làm một việc nên molecule dễ dùng lại ở nhiều nơi.
  - Với app đặt lịch, dòng giờ trống có nút Chọn là một molecule.
  - Cách kiểm tra nhanh: bạn nói được việc của nó trong một câu ngắn.
- 🎨 Visual hint: REAL, Trường nhập gồm tiêu đề, dòng gợi ý và ô nhập. Hiện theo 3 click.

### IMAGE · Organisms là gì?
- Slide: 14 · `level-organisms`
- Kicker: Cấp 3 / 5
- Title: Organisms là gì?
- On-slide:
  - Là gì: khu vực riêng, phức tạp hơn của giao diện
  - Thường gặp: header, footer, form, banner, lưới thẻ sản phẩm
  - Trong ảnh: banner cookie gồm tiêu đề, đoạn chữ và nhóm nút
  - Ảnh: GOV.UK Design System (Open Government Licence v3.0)
- Speaker notes:
  - Cấp thứ ba bắt đầu trông giống một phần của màn hình.
  - **1. Là gì**
  - Organism là một khu vực riêng của giao diện, phức tạp hơn molecule.
  - **2. Thường gặp**
  - Header, footer, một form hoàn chỉnh, banner thông báo, hoặc lưới thẻ sản phẩm.
  - **3. Trong ảnh**
  - Banner cookie gồm tiêu đề, hai đoạn chữ và một nhóm có hai nút với một link.
  - Nó đứng riêng ở đầu trang và có việc của riêng nó.
  - Organism có thể ghép từ nhiều phần khác nhau, như header gồm logo, menu và ô tìm kiếm.
  - Nó cũng có thể lặp lại một molecule, như lưới sản phẩm lặp lại cùng một thẻ.
  - Với app đặt lịch, header và danh sách giờ trống là hai organism.
  - Chia được màn hình thành vài khu vực như vậy thì việc dựng cũng chia được theo từng phần.
- 🎨 Visual hint: REAL, Banner cookie gồm tiêu đề, hai đoạn chữ và nhóm nút. Hiện theo 3 click.

### IMAGE · Templates là gì?
- Slide: 15 · `level-templates`
- Kicker: Cấp 4 / 5
- Title: Templates là gì?
- On-slide:
  - Là gì: bố cục đặt component vào chỗ, chưa có nội dung thật
  - Thường gặp: trang hai cột, trang form, trang danh sách, khung dashboard
  - Trong ảnh: link Back, cột hai phần ba và cột một phần ba
  - Ảnh: GOV.UK Design System (Open Government Licence v3.0)
- Speaker notes:
  - Từ cấp này Brad Frost bỏ hình ảnh hoá học và dùng từ quen thuộc của ngành, để khách hàng và đồng nghiệp dễ hiểu.
  - **1. Là gì**
  - Template đặt các component vào một bố cục.
  - Nó cho thấy cái gì nằm ở đâu trước khi có nội dung thật.
  - **2. Thường gặp**
  - Trang hai cột, trang form từng câu hỏi, trang danh sách, hoặc khung dashboard.
  - **3. Trong ảnh**
  - Đây là bố cục hai cột của GOV.UK.
  - Chữ trong cột chỉ mô tả cột đó rộng bao nhiêu, chưa phải nội dung thật.
  - Ở cấp này mình lo cấu trúc, ví dụ ảnh cỡ nào, tiêu đề dài tối đa bao nhiêu ký tự.
  - Một template tốt dùng được cho nhiều màn hình giống nhau về bố cục.
  - Trong homework, bạn sẽ dựng một template chỉ bằng component của mình.
- 🎨 Visual hint: REAL, Bố cục hai cột, chữ trong cột chỉ để giữ chỗ. Hiện theo 3 click.

### IMAGE · Pages là gì?
- Slide: 16 · `level-pages`
- Kicker: Cấp 5 / 5
- Title: Pages là gì?
- On-slide:
  - Là gì: template có nội dung thật, dùng để kiểm tra hệ thống
  - Thường gặp: trang chủ, trang chi tiết sản phẩm, trang xác nhận đơn
  - Trong ảnh: trang kiểm tra câu trả lời với tên và địa chỉ mẫu
  - Ảnh: GOV.UK Design System (Open Government Licence v3.0)
- Speaker notes:
  - Cấp cuối đưa nội dung thật vào khung.
  - **1. Là gì**
  - Page là template đã đổ nội dung thật, và là thứ người dùng thật sự nhìn thấy.
  - **2. Thường gặp**
  - Trang chủ có bài viết thật, trang chi tiết sản phẩm có ảnh và giá thật, hoặc trang xác nhận đơn hàng.
  - **3. Trong ảnh**
  - Trang này có tên, địa chỉ ba dòng, số điện thoại và email.
  - Đó là dữ liệu mẫu, nhưng đủ giống thật để thử bố cục.
  - Nếu tên dài hay địa chỉ ba dòng làm vỡ bố cục, mình quay lại sửa molecule hoặc organism.
  - Page còn cho thấy các biến thể của một template, như giỏ hàng có một món và có mười món.
  - Với app đặt lịch, thử luôn trường hợp không còn giờ trống nào.
  - Vì vậy ngoài việc trình bày, bạn dùng page để kiểm tra xem hệ thống đã ổn chưa.
- 🎨 Visual hint: REAL, Trang kiểm tra câu trả lời với dữ liệu mẫu. Hiện theo 3 click.

### DIAGRAM · Tokens nằm dưới atoms
- Slide: 17 · `tokens`
- Kicker: Tầng dưới cùng
- Title: Tokens nằm\ndưới atoms
- On-slide:
  - Tokens là giá trị: màu, cỡ chữ, khoảng cách
  - Atom chỉ nhất quán khi giá trị lấy từ tokens
  - Trong Figma, tokens chính là variables
  - Pages
  - Templates
  - Organisms
  - Molecules
  - Atoms
  - Tokens
  - color/action/primary · space/16
- Speaker notes:
  - Quay lại nút Tiếp tục ba kiểu: cả ba đều là atom mà vẫn lệch nhau, vì giá trị trong mỗi nút được gõ tay.
  - **1. Tokens là giá trị**
  - Frost ví design tokens như những hạt còn nhỏ hơn cả nguyên tử.
  - Đó là màu, cỡ chữ, khoảng cách và những giá trị tương tự.
  - **2. Atom nhất quán nhờ tokens**
  - Một token như color-brand-blue chỉ có ý nghĩa khi gắn vào một atom, ví dụ làm màu nền của nút.
  - Có component nút mà chưa có tokens thì bạn vẫn có thể có ba màu xanh.
  - Vì vậy mình dựng tokens trước rồi mới tới atoms.
  - **3. Trong Figma**
  - Tokens chính là variables.
  - Đến phần Setup in Figma mình sẽ xem variables được tổ chức thế nào.
  - Với năm cấp và tầng tokens bên dưới, bạn gọi tên được gần như mọi phần trên một màn hình.
- 🎨 Visual hint: SCHEMATIC, khối và thẻ viền như trên deck. Hiện theo 3 click.

### DIAGRAM · Token là gì?
- Slide: 18 · `token-definition`
- Kicker: Định nghĩa
- Title: Token\nlà gì?
- On-slide:
  - WHAT
  - Một cặp tên và giá trị để lưu lại một quyết định thiết kế
  - Dùng cho màu, chữ, khoảng cách, chuyển động
  - Đọc tên là biết giá trị đó dùng để làm gì
  - Ví dụ: color/action/primary = #2F6FED
  - WHY
  - Đổi một chỗ, mọi nơi dùng tên đó đổi theo
  - Làm được nhiều theme, như light và dark
  - Designer và developer bàn giao bằng tên token cho dễ hiểu
  - Có sẵn danh sách để chọn nên ít phát sinh giá trị mới
  - WHEN
  - Khi một giá trị được dùng lại ở nhiều nơi
  - Khi chọn token, hãy chọn theo vai trò của nó
  - Giá trị chỉ dùng một lần thì chưa cần đặt token
  - Bắt đầu từ màu nút chính, bo góc và khoảng cách
- Speaker notes:
  - Mình vừa nói design system có tokens, vậy token là gì?
  - **1. What**
  - Token là một giá trị thiết kế được đặt tên, ví dụ màu, cỡ chữ, khoảng cách hay bo góc.
  - Thay vì nhớ mã #2F6FED, cả team gọi nó là color/action/primary.
  - Nhìn mã màu thì bạn không biết nó dùng làm gì, còn nhìn tên thì biết.
  - Đọc tên là biết đây là màu cho hành động chính, như nút Tiếp tục.
  - Token dùng cho cả màu, chữ, khoảng cách và chuyển động, mỗi cái ghi lại một quyết định nhỏ.
  - **2. Why**
  - Đổi giá trị của token ở một chỗ là mọi nơi dùng tên đó đổi theo.
  - Nút Tiếp tục ba kiểu lúc nãy lệch vì mỗi màn hình tự gõ màu, bo góc và khoảng cách.
  - Có tên chung thì designer và developer nói về cùng một thứ.
  - Có tên rồi, bạn làm được nhiều theme: cùng một tên, light một giá trị, dark một giá trị.
  - Khi cần một màu, bạn chọn trong danh sách token trước, ít khi phải chế giá trị mới.
  - **3. When**
  - Giá trị nào được dùng lại ở nhiều nơi thì nên thành token.
  - Giá trị chỉ dùng một lần rồi bỏ thì chưa cần.
  - Với app đặt lịch, màu nút chính, bo góc nút và khoảng cách giữa các thẻ là ba token đầu tiên nên đặt.
  - Trong Figma, token chính là variable, mình sẽ gặp lại ở phần Setup in Figma.
  - Bạn chọn theo vai trò nhé. Hai màu nhìn giống nhau nhưng dùng cho hai việc khác nhau thì vẫn nên là hai token.
- 🎨 Visual hint: SCHEMATIC, Một nhãn có tên gắn với một giá trị. Hiện theo 3 click.

### STATEMENT · Dùng Atomic Design như một cách tư duy
- Slide: 19 · `thinking`
- Kicker: Lưu ý
- Title: Dùng Atomic Design\nnhư một cách tư duy
- On-slide:
  - Cứ đặt component vào page thật, chỗ nào chưa ổn thì quay lại sửa
- Speaker notes:
  - Nhiều người đọc năm cấp rồi làm đúng năm bước, xong hết atoms mới tới molecules.
  - Trong sách Atomic Design, chương hai, Frost gọi đây là mental model, không phải quy trình tuyến tính.
  - Mental model là cách hình dung để suy nghĩ, bạn đi qua lại giữa các cấp khi cần.
  - Đặt phần tử vào page thật bạn mới thấy nút quá to hay thẻ thiếu chỗ cho tên dài, rồi quay lại sửa component.
  - Page giống như bài test cho cả hệ thống. Page trông chưa ổn thì thường hệ thống còn chỗ cần xem lại.
  - Sửa ở component thì mọi page dùng nó được sửa theo, còn sửa riêng trên page thì chỗ lệch quay lại.
  - Hôm nay mình đi theo hai chiều: tách màn hình đã có từ trên xuống, rồi dựng hệ thống từ dưới lên.
- 🎨 Visual hint: TYPOGRAPHIC, chỉ có chữ.

### COMPARE · Molecule hay organism?
- Slide: 20 · `molecule-organism`
- Kicker: Phân loại
- Title: Molecule hay organism?
- On-slide:
  - Molecule
  - 09:00
  - Chọn
  - Vài atom ghép thành component tương đối đơn giản
  - Ví dụ: một dòng giờ trống để chọn giờ
  - Organism
  - Giờ trống
  - 09:00
  - Chọn
  - 10:00
  - Chọn
  - 11:00
  - Chọn
  - Component phức tạp hơn, tạo thành một khu vực riêng
  - Ví dụ: danh sách giờ trống gồm nhiều dòng giờ
- Speaker notes:
  - Danh sách giờ trống và một dòng giờ trong đó khác cấp nhau ở đâu?
  - **1. Molecule**
  - Frost mô tả molecule là component tương đối đơn giản, ghép từ vài atom.
  - Một dòng gồm giờ và nút Chọn là molecule.
  - **2. Organism**
  - Organism phức tạp hơn và tạo thành một khu vực riêng.
  - Nó có thể ghép từ molecules, atoms và cả organisms khác, như danh sách giờ lặp lại cùng một molecule.
  - Thẻ tóm tắt lịch hẹn ba dòng chữ còn đơn giản nên thường xếp là molecule.
  - Khi thẻ có thêm giá, địa chỉ, nút đổi giờ và chiếm một khu vực riêng, team có thể xếp nó là organism.
  - Phần tử nằm giữa hai cấp thì cả team thống nhất một cách xếp và đặt tên nhất quán là đủ.
  - Đừng mất cả buổi họp để cãi chuyện này. Thời gian đó đem thử component trên page thật sẽ có ích hơn.
- 🎨 Visual hint: SCHEMATIC, khối và thẻ viền như trên deck. Hiện theo 2 click.

### NUMBERED · Lỗi hay gặp khi áp dụng
- Slide: 21 · `mistakes`
- Kicker: Lỗi hay gặp
- Title: Lỗi hay gặp\nkhi áp dụng
- On-slide:
  - 01
  - Dựng hệ thống trước khi có màn hình
  - 02
  - Làm lần lượt năm cấp của Atomic Design như một checklist
  - 03
  - Không thử trên các màn hình thật
  - 04
  - Dựng atoms khi chưa có tokens
- Speaker notes:
  - Đây là bốn lỗi người mới dùng Atomic Design hay gặp nhất.
  - **1. Dựng hệ thống trước khi có màn hình**
  - Mình phải đoán phần tử nào sẽ lặp lại, nên dễ dựng ra component không bao giờ dùng.
  - Tách từ màn hình thật thì biết ngay cái gì được dùng nhiều lần.
  - **2. Làm năm cấp như checklist**
  - Bạn mất công gọt atoms trong khi còn chưa biết page cần gì.
  - **3. Không thử trên page thật**
  - Frost cũng nhắc là nếu cứ vẽ từng nút riêng lẻ rồi hy vọng ghép lại sẽ ổn thì rất khó thành công.
  - **4. Có atoms mà không có tokens**
  - File đã có component nút, vậy mà vẫn lẫn ba màu xanh.
  - (tùy chọn) Nếu cả nhóm cãi nhau một thứ là molecule hay organism, chọn bên nào cũng được, miễn là đặt tên nhất quán.
  - (tùy chọn) LEGO giúp hình dung chuyện lắp ghép, nhưng LEGO không có tokens, cũng không có hover hay disabled.
  - Lỗi đầu tiên là lỗi mình sẽ xử lý kỹ ở phần Screens first.
- 🎨 Visual hint: TYPOGRAPHIC, chỉ có chữ. Hiện theo 4 click.

### STATEMENT · Cái nào trước?
- Slide: 22 · `disc-2`
- Kicker: None.
- Title: Cái nào trước?
- On-slide:
  - Làm sản phẩm mới, bạn dựng component trước hay vẽ màn hình trước?
- Speaker notes:
  - Giờ mình muốn nghe cách làm của bạn.
  - Câu trên slide: làm sản phẩm mới, bạn dựng component trước hay vẽ màn hình trước?
  - Mỗi người gõ “component” hoặc “màn hình” vào chat, kèm một lý do.
  - Câu trả lời hay gặp:
  - Component trước, để màn hình nào cũng đều ngay từ đầu.
  - Màn hình trước, vì chưa biết cần component gì.
  - Dựng vài token cơ bản rồi vẽ màn hình.
  - Dùng kit có sẵn để vẽ, rồi chỉnh sau.
  - Hỏi tiếp: lần gần nhất bạn dựng một component rồi không dùng tới là khi nào?
  - Phần tiếp theo là cách mình đề xuất: vẽ vài màn hình chính trước, rồi mới quyết cái gì thành component.
- 🎨 Visual hint: SCHEMATIC, Hai người đang trò chuyện, một bong bóng có tia sáng, một bong bóng có dấu hỏi.

## Vẽ màn hình trước

### SECTION DIVIDER · Screens first
- Slide: 23 · `divider-screens`
- Num: 03
- Kicker: None.
- Title: Screens\nfirst
- On-slide:
  - Vẽ màn hình chính trước khi dựng hệ thống
- Speaker notes:
  - Trước khi dựng gì trong Figma, mình cần có màn hình để nhìn.
  - Chưa có màn hình mà lập danh sách component thì mình chỉ đang đoán.
  - Phần này đi từ vài màn hình chính đến danh sách những thứ đáng làm component.
- 🎨 Visual hint: TYPOGRAPHIC, chỉ có chữ.

### DIAGRAM · Tách từ trên, dựng từ dưới
- Slide: 24 · `two-ways`
- Kicker: Cách làm
- Title: Tách từ trên,\ndựng từ dưới
- On-slide:
  - Tách: page, template, organisms, molecules, atoms, tokens
  - Dựng: tokens, atoms, molecules, organisms, template
  - Kiểm tra: đặt vào page rồi quay lại sửa
  - Pages
  - Templates
  - Organisms
  - Molecules
  - Atoms
  - Tokens
  - Tách
  - Dựng
- Speaker notes:
  - Nếu bạn đã có màn hình, hãy bắt đầu bằng việc tách chúng ra trước.
  - **1. Tách**
  - Đi từ page xuống template, organisms, molecules, atoms rồi tới tokens.
  - Tách từ màn hình thật thì bạn biết phần tử nào được dùng nhiều lần.
  - **2. Dựng**
  - Đi ngược lại, tokens trước rồi tới component và template.
  - Làm theo chiều này thì component ở trên luôn lấy giá trị từ tokens bên dưới.
  - **3. Kiểm tra**
  - Đặt kết quả vào page thật, thấy chỗ chưa ổn thì quay lại sửa.
  - Ví dụ tách màn hình Chọn giờ sẽ thấy nút và dòng giờ cần dựng đầu tiên.
  - Sản phẩm mới chưa có màn hình nào thì vẽ vài màn hình chính trước, đó là nội dung phần tiếp theo.
- 🎨 Visual hint: SCHEMATIC, khối và thẻ viền như trên deck. Hiện theo 3 click.

### NUMBERED · Từ màn hình đến component
- Slide: 25 · `screens-steps`
- Kicker: Cách làm
- Title: Từ màn hình\nđến component
- On-slide:
  - 01
  - Chọn 5 đến 7 màn hình của luồng chính
  - 02
  - Vẽ từng màn hình trên Figma
  - 03
  - Đặt các màn hình cạnh nhau
  - 04
  - Khoanh những phần lặp lại
- Speaker notes:
  - Lỗi đầu tiên lúc nãy là dựng hệ thống khi chưa có màn hình, đây là cách tránh.
  - Làm xong bốn bước này, bạn nhìn thấy rõ phần nào đang lặp lại mà không phải đoán.
  - **1. Chọn màn hình**
  - Chọn 5 đến 7 màn hình của luồng chính, là những màn hình người dùng đi qua nhiều nhất.
  - Với app đặt lịch, đó là Chọn dịch vụ, Chọn giờ và Xác nhận.
  - Màn hình hiếm gặp như cài đặt tài khoản để sau cũng được.
  - **2. Vẽ trên Figma**
  - Vẽ đủ nội dung thật để thấy bố cục, bạn làm theo cách mình quen.
  - Tên dịch vụ dài, giá tiền và giờ trống thật sẽ cho thấy chỗ nào bị chật.
  - Ai đã có màn hình trên Figma thì chọn lại, không cần vẽ lại.
  - **3. Đặt cạnh nhau**
  - Để các màn hình trên cùng một page, thu nhỏ lại và nhìn một lượt.
  - Nhìn từng màn hình riêng thì ổn, đặt cạnh nhau mới thấy lệch bo góc, lệch màu, lệch khoảng cách.
  - **4. Khoanh phần lặp**
  - Phần nào xuất hiện nhiều lần thì khoanh lại, kể cả khi đang lệch nhau một chút.
  - Mấy chỗ lệch đó chính là thứ mình sẽ thống nhất lại trong hệ thống.
  - Slide sau mình làm thử bước này trên ba màn hình đặt lịch.
- 🎨 Visual hint: TYPOGRAPHIC, chỉ có chữ. Hiện theo 4 click.

### IMAGE · Phần nào lặp lại?
- Slide: 26 · `screens-example`
- Kicker: Ví dụ
- Title: Phần nào lặp lại?
- On-slide:
  - ‹ Chọn dịch vụ
  - Tiếp tục
  - ‹ Chọn giờ
  - Tiếp tục
  - ‹ Xác nhận
  - Tiếp tục
  - Header: 3 lần
  - Thẻ: 9 lần
  - Nút chính: 3 lần
- Speaker notes:
  - Quay lại ba màn hình đặt lịch hẹn ở đầu buổi, lần này mình tìm phần lặp.
  - Bạn thử đoán phần nào lặp trước khi mình mở từng chỗ.
  - **1. Header**
  - Màn hình nào cũng có header với nút quay lại và tên bước.
  - Cấu trúc giống nhau và chỉ đổi tên bước, nên mình có thể dùng text property ở đây.
  - **2. Thẻ**
  - Thẻ xuất hiện chín lần, nội dung khác nhau mà khung giống nhau.
  - Thẻ dịch vụ, thẻ giờ và thẻ tóm tắt có thể cùng một khung hoặc là vài biến thể của nó.
  - **3. Nút chính**
  - Nút Tiếp tục có ở cả ba màn hình, và đang lệch bo góc với màu.
  - Đây là lý do rất rõ để gom nó về một component.
  - Ba thứ này nên xét làm component trước.
  - Khi màn hình nhiều hơn ba, khoanh bằng mắt dễ sót, nên slide sau có cách gom lại.
- 🎨 Visual hint: SCHEMATIC, khối và thẻ viền như trên deck. Hiện theo 3 click.

### DIAGRAM · Gom giao diện lại để so sánh
- Slide: 27 · `screens-inventory`
- Kicker: Interface inventory
- Title: Gom giao diện lại\nđể so sánh
- On-slide:
  - WHAT
  - Một bảng gom giao diện đang có, mỗi kiểu phần tử chụp một ảnh
  - Chia theo nhóm như nút, form, điều hướng, icon và màu
  - Bạn chỉ cần dán ảnh vào một page, chưa cần trình bày đẹp
  - WHY
  - Nhìn một lượt là thấy phần nào trùng, phần nào đang lệch
  - Có bằng chứng để giải thích với team vì sao cần một hệ thống
  - Ước lượng được còn bao nhiêu thứ cần gộp và làm lại
  - Đây cũng là bước đầu để xây pattern library cho team
  - WHEN
  - Làm trước khi dựng hệ thống, tốt nhất là cùng developer và PM
  - Lượt đầu mất khoảng 30 đến 90 phút, còn sót thì rà thêm một lượt
  - Làm lại khi sản phẩm có thêm nhiều màn hình mới
- Speaker notes:
  - Khi màn hình nhiều lên, khoanh bằng mắt dễ sót, nên mình gom lại thành một bảng.
  - **1. What**
  - Interface inventory là bảng gom giao diện đang có, mỗi kiểu phần tử lấy một mẫu.
  - Brad Frost gợi ý chia theo nhóm như nút, form, điều hướng, icon, màu.
  - **2. Why**
  - Đặt các mẫu cạnh nhau là thấy chỗ trùng và chỗ lệch.
  - Với ba màn hình đặt lịch, riêng nhóm nút đã lộ ra nút chính có ba kiểu.
  - Frost cũng dùng bảng này để thuyết phục các bên liên quan rằng sản phẩm cần một hệ thống.
  - Nó là bước đầu để làm thư viện pattern của team.
  - Nhìn bảng cũng ước được còn bao nhiêu thứ phải gom và làm lại.
  - **3. When**
  - Làm khi đã có vài màn hình để so, và làm lại khi sản phẩm thêm nhiều màn hình mới.
  - Cách đơn giản là chụp từng phần tử rồi dán vào một page riêng.
  - Bảng chưa cần đẹp, chỉ cần đủ và xếp đúng nhóm.
  - Nên làm trước khi dựng hệ thống, có developer và PM cùng xem.
  - Brad Frost ước lượt đầu mất khoảng 30 đến 90 phút. Còn sót thì rà thêm lượt nữa.
- 🎨 Visual hint: SCHEMATIC, Các phần tử được gom theo nhóm thành lưới. Hiện theo 3 click.

### COMPARE · Cái nào nên thành component?
- Slide: 28 · `screens-signals`
- Kicker: Phán đoán
- Title: Cái nào nên thành component?
- On-slide:
  - Nên làm
  - Lặp lại từ hai, ba lần trở lên
  - Cùng vai trò, nội dung khác nhau
  - Chưa cần
  - Chỉ xuất hiện một lần
  - Còn đang đổi liên tục
  - Dấu hiệu rõ nhất: sửa một thứ phải sửa nhiều nơi.
- Speaker notes:
  - Không phải phần lặp nào cũng cần thành component ngay.
  - Bạn nhìn bảng inventory rồi cân nhắc từng nhóm một.
  - **1. Nên làm**
  - Phần tử lặp từ hai, ba lần trở lên thì đáng cân nhắc.
  - Cùng một vai trò mà nội dung khác nhau, như thẻ dịch vụ và thẻ giờ.
  - **2. Chưa cần**
  - Thứ chỉ xuất hiện một lần thì để nguyên cũng được.
  - Thứ còn đang đổi liên tục thì chờ ổn rồi làm.
  - Dấu hiệu rõ nhất là sửa một thứ mà phải sửa ở nhiều nơi.
  - Con số hai, ba lần là kinh nghiệm làm nghề, bạn dùng để tham khảo thôi.
  - Bạn có thể làm component sớm hơn nếu đã chắc nó sẽ dùng lại, và bỏ đi nếu sau này không cần.
  - Có danh sách này rồi, phần sau đưa chúng vào Figma.
- 🎨 Visual hint: SCHEMATIC, khối và thẻ viền như trên deck. Hiện theo 3 click.

### IMAGE · Màn hình chính của một app
- Slide: 29 · `ex-main-screens`
- Kicker: Ví dụ · Main screens
- Title: Màn hình chính của một app
- On-slide: None.
- Speaker notes:
  - Đây là ví dụ các màn hình chính của một app mua nông sản.
  - Khi đặt chúng cạnh nhau, bạn sẽ thấy mấy phần lặp lại như thanh điều hướng, thẻ sản phẩm, nút chính, bản đồ.
  - Bạn thử chỉ ra một phần xuất hiện từ ba màn hình trở lên.
- 🎨 Visual hint: REAL, Mười một màn hình mobile của một app mua nông sản, đặt cạnh nhau trên Figma.

### IMAGE · Phác màn hình rồi đặt tên từng vùng
- Slide: 30 · `ex-bs-screens`
- Kicker: Ví dụ · Brainstorm 1
- Title: Phác màn hình rồi đặt tên từng vùng
- On-slide: None.
- Speaker notes:
  - Ví dụ này là luồng đặt ghế ở bãi biển.
  - Đầu tiên bạn phác các màn hình chính và ghi chú bên cạnh.
  - Sau đó đặt tên cho từng vùng trên màn hình, như nav, heading, thông tin sản phẩm, nút CTA.
- 🎨 Visual hint: REAL, Bản phác luồng đặt ghế ở bãi biển và sơ đồ các vùng của từng màn hình.

### IMAGE · Tách user journey thành interaction pattern
- Slide: 31 · `ex-bs-patterns`
- Kicker: Ví dụ · Brainstorm 2
- Title: Tách user journey thành interaction pattern
- On-slide: None.
- Speaker notes:
  - Từ user journey đặt ghế, mình tách ra các story như tìm địa điểm, chọn ghế, đặt, thanh toán, mở khoá.
  - Mỗi story cần vài interaction pattern, ví dụ map, search, filter, confirm.
- 🎨 Visual hint: REAL, Sơ đồ user journey đặt ghế chia thành năm story, mỗi story gồm các interaction pattern.

### IMAGE · Mỗi pattern cần component nào?
- Slide: 32 · `ex-bs-components`
- Kicker: Ví dụ · Brainstorm 3
- Title: Mỗi pattern cần component nào?
- On-slide: None.
- Speaker notes:
  - Với mỗi pattern, liệt kê component cần có.
  - Phần tô vàng là bản đồ ghế, riêng bản thu nhỏ xuất hiện ở cả Map và Chair selection.
  - Component nào xuất hiện ở nhiều pattern thì bạn nên dựng trước.
- 🎨 Visual hint: REAL, Danh sách component theo từng interaction pattern, component bản đồ ghế được tô vàng.

### IMAGE · Gom lại thành danh sách dùng chung
- Slide: 33 · `ex-bs-inventory`
- Kicker: Ví dụ · Brainstorm 4
- Title: Gom lại thành danh sách dùng chung
- On-slide: None.
- Speaker notes:
  - Cuối cùng, bạn gom tất cả interaction pattern và component dùng chung vào một danh sách.
  - Search input, form field và CTA là ba component dùng chung trong ví dụ này.
- 🎨 Visual hint: REAL, Danh sách gộp gồm chín interaction pattern và ba component dùng chung.

## Setup trên Figma

### SECTION DIVIDER · Setup in Figma
- Slide: 34 · `divider-03`
- Num: 04
- Kicker: None.
- Title: Setup\nin Figma
- On-slide:
  - Đưa tokens và component vào một file
- Speaker notes:
  - Giờ mình đưa những phần lặp vừa tìm được vào một file Figma cụ thể.
  - Bạn có thể dùng lại phần này làm hướng dẫn khi dựng file của mình.
  - Mình sẽ đi qua variables, property, cách đặt tên component rồi đến cấu trúc file.
- 🎨 Visual hint: TYPOGRAPHIC, chỉ có chữ.

### IMAGE · Variables trong Figma
- Slide: 35 · `ex-variables`
- Kicker: Ví dụ thật
- Title: Variables trong Figma
- On-slide:
  - Collection chia theo loại: Colors, Radius, Sizings, Spacing, Themes
  - Tên có nhóm: primary/main, primary/dark
  - contrast-text là alias tới white/main
  - Ảnh: file Figma mẫu
- Speaker notes:
  - Đây là panel Variables của một file mẫu.
  - Bạn chú ý cách họ chia nhóm là được, tên thì không cần chép theo.
  - **1. Collection**
  - Cột trái là các collection, chia theo loại giá trị.
  - File này đặt tên Core và Themes thay vì primitive và semantic.
  - Tên khác cũng được, miễn là giá trị gốc tách khỏi cách dùng.
  - **2. Tên có nhóm**
  - Dấu / gom nhóm trong collection màu, ví dụ primary/main và primary/dark.
  - Nhờ nhóm mà danh sách dài vẫn tìm được nhanh.
  - **3. Alias**
  - Dòng contrast-text không giữ mã màu riêng mà alias tới white/main.
  - Đổi white/main thì nó đổi theo.
  - Trong file thật, đây là cách một variable mượn giá trị của variable khác.
- 🎨 Visual hint: REAL, Panel Variables với các collection và bảng màu primary. Hiện theo 3 click.

### NUMBERED · Năm loại property cho component
- Slide: 36 · `properties`
- Kicker: Component
- Title: Năm loại\nproperty cho component
- On-slide:
  - Variant
  - Kiểu và trạng thái
  - Boolean
  - Bật hoặc tắt icon
  - Text
  - Đổi nhãn
  - Instance swap
  - Đổi icon
  - Slot
  - Vùng linh hoạt để thêm, sửa, sắp lại nội dung
- Speaker notes:
  - Một nút có ba kiểu, ba kích thước và bốn trạng thái, và bạn không muốn dựng ba mươi sáu component rời.
  - **1. Variant**
  - Gom kiểu, kích thước và trạng thái vào một component set.
  - Đây là những lựa chọn làm nút trông khác hẳn đi.
  - **2. Boolean**
  - Bật tắt một phần có sẵn, ví dụ icon bên trái nút.
  - Việc gì chỉ có hai trạng thái hiện hoặc ẩn thì dùng loại này.
  - **3. Text**
  - Đổi nhãn ngay ở panel bên phải mà không phải chọn vào layer.
  - **4. Instance swap**
  - Đổi icon này sang icon khác mà vẫn giữ component.
  - **5. Slot**
  - Tạo một vùng linh hoạt để thêm, sửa, sắp lại nội dung bên trong, như phần thân của một thẻ.
  - Chọn đúng loại property thì bạn có ít variant hơn và tên cũng dễ đọc hơn.
  - Với nút Tiếp tục, bạn cần variant cho kiểu và trạng thái, boolean cho icon, text cho nhãn.
- 🎨 Visual hint: TYPOGRAPHIC, chỉ có chữ. Hiện theo 5 click.

### IMAGE · Property của một Button
- Slide: 37 · `ex-properties`
- Kicker: Ví dụ thật
- Title: Property của một Button
- On-slide:
  - Variant property: Variant, Color, Size, State
  - Boolean property: Label, Start Icon, End Icon
  - Link tài liệu code nằm ngay trên component
  - Ảnh: file Figma mẫu
- Speaker notes:
  - Nút Post đang được chọn, panel bên phải là property của component Button.
  - **1. Variant property**
  - Bốn dòng đầu là Variant, Color, Size và State.
  - Mỗi dòng có một danh sách giá trị để chọn.
  - **2. Boolean property**
  - Ba công tắc bên dưới bật tắt label và icon.
  - Người dùng component chỉ cần gạt, không phải tìm layer để ẩn.
  - **3. Link tài liệu code**
  - Ngay dưới tên component là link tới tài liệu Button của Material UI, một thư viện React.
  - Variant, Color và Size trùng với prop của Material UI nên developer đọc là hiểu.
  - Còn State trong code là hành vi, đi cùng với prop như disabled.
  - Đây là ví dụ cho việc đặt tên theo phía code, mình sẽ quay lại ở phần Figma and code.
- 🎨 Visual hint: REAL, Nút Post được chọn và panel property của component Button. Hiện theo 3 click.

### NUMBERED · Tên và mô tả component
- Slide: 38 · `component-names`
- Kicker: Đặt tên
- Title: Tên và mô tả\ncomponent
- On-slide:
  - Nhóm bằng dấu /
  - Button, Input/Text, Card/Booking
  - Variant bằng property
  - type=primary, size=md
  - Mô tả: dùng khi nào
  - Một dòng trong ô Description
  - Mô tả: không dùng khi nào
  - Một dòng ngay bên dưới
- Speaker notes:
  - Người khác mở panel Assets của bạn, liệu họ tìm được thẻ lịch hẹn trong ba mươi giây không?
  - **1. Dấu /**
  - Figma dựa vào dấu này để gom component thành nhóm.
  - Ví dụ Input/Text và Input/Date sẽ nằm cạnh nhau.
  - **2. Property**
  - Kiểu và trạng thái nằm trong property, ví dụ type=primary, size=md, state=hover.
  - Tên component nhờ vậy ngắn, không phải ghép đủ thứ như ButtonPrimaryBigHover.
  - **3. Dùng khi nào**
  - Ô Description của component có một dòng cho ý này.
  - **4. Không dùng khi nào**
  - Ngay bên dưới là một dòng nữa cho ý ngược lại.
  - Ví dụ nút primary không dùng cho hành động huỷ.
  - (tùy chọn) Component nền chỉ để dựng component khác thì chọn Hide when publishing, để nó không hiện ở file khác.
  - (tùy chọn) Muốn publish library thì cần gói trả phí.
- 🎨 Visual hint: TYPOGRAPHIC, chỉ có chữ. Hiện theo 4 click.

### IMAGE · Tên có dấu gạch chéo
- Slide: 39 · `ex-names`
- Kicker: Ví dụ thật
- Title: Tên có dấu gạch chéo
- On-slide:
  - Dấu / gom nhóm: App/Welcome, App/TopAuthors
  - App/Welcome có bản rộng và bản hẹp
  - Mỗi khối là một khu vực riêng, ở cấp organism
  - Ảnh: file Figma mẫu
- Speaker notes:
  - Đây là các component của một màn hình dashboard trong file mẫu, tên đều bắt đầu bằng App/.
  - **1. Gom nhóm**
  - Dấu / giúp panel Assets gom chúng lại, nên tìm App là thấy cả bộ.
  - **2. Hai bản**
  - App/Welcome có bản rộng và bản hẹp, cùng nội dung nhưng xếp khác nhau.
  - Hai bản nằm chung một component nên sửa nội dung không phải đi tìm ở hai nơi.
  - **3. Cấp organism**
  - Mỗi khối phức tạp hơn molecule và tạo thành một khu vực riêng.
  - Bạn không cần ghi chữ organism vào tên, đọc lên biết đó là khối gì là được.
  - Với app đặt lịch, tên kiểu Card/Booking đã đủ cho người khác tìm ra.
- 🎨 Visual hint: REAL, Các component có tên bắt đầu bằng App/ trong một file Figma mẫu. Hiện theo 3 click.

### DIAGRAM · Cấu trúc file đích
- Slide: 40 · `file-structure`
- Kicker: Cấu trúc
- Title: Cấu trúc file đích
- On-slide:
  - File
  - Cover
  - Tên dự án và ngày cập nhật
  - Foundations
  - Variables và text styles
  - Components
  - Mỗi component set một section
  - Templates
  - Nơi kiểm tra hệ thống
  - Pages
  - Màn hình có nội dung thật
- Speaker notes:
  - Sau buổi này, bạn có thể chia file thành năm page như sau.
  - **1. Cover**
  - Ghi tên dự án, ngày cập nhật và gói Figma đang dùng.
  - Người mở file lần đầu biết ngay đây là gì và còn mới không.
  - **2. Foundations**
  - Chứa bảng variables hiện thành mẫu màu và khoảng cách, cùng text styles.
  - **3. Components**
  - Mỗi component set một section, mô tả đặt bên cạnh.
  - **4. Templates**
  - Đây là nơi bắt đầu kiểm tra hệ thống.
  - Template chỉ dựng từ component, thiếu gì sẽ lộ ra ở đây.
  - **5. Pages**
  - Màn hình có nội dung thật nằm ở đây để kiểm tra tiếp.
  - Mình giữ tất cả trong một file vì gói Starter không publish được library.
  - Các page đi theo đúng thứ bậc đã học, từ giá trị đến màn hình thật.
- 🎨 Visual hint: SCHEMATIC, khối và thẻ viền như trên deck. Hiện theo 5 click.

### IMAGE · Thư viện component
- Slide: 41 · `ex-library`
- Kicker: Ví dụ thật
- Title: Thư viện component
- On-slide:
  - Component gom theo page: Buttons, Inputs, Feedback
  - Mỗi component set có tên và một vùng riêng
  - Các biến thể xếp thành lưới nên rất dễ so sánh
  - Ảnh: Minimals Design System
- Speaker notes:
  - Đây là các page component của một file Figma mẫu, Minimals Design System.
  - **1. Gom theo page**
  - Mỗi page là một nhóm: Buttons, Inputs, Feedback.
  - **2. Vùng riêng**
  - Trong page, mỗi component set có tên và một chỗ của nó.
  - Mở page ra là thấy hệ thống đang có gì mà không phải lục trên màn hình.
  - **3. Lưới biến thể**
  - Biến thể xếp theo màu, kích thước và trạng thái nên chỗ còn thiếu lộ ra ngay.
  - Một ô trống trong lưới là một trạng thái chưa ai quyết.
  - Bạn không cần làm lớn như vậy. Bắt đầu với ba đến năm component bày theo cách này là ổn.
  - Chọn ba đến năm component xuất hiện nhiều nhất trong bảng inventory để bắt đầu.
- 🎨 Visual hint: REAL, Các page Buttons và Inputs với component set trong một file Figma mẫu. Hiện theo 3 click.

## Figma và code

### SECTION DIVIDER · Figma and code
- Slide: 42 · `divider-04`
- Num: 05
- Kicker: None.
- Title: Figma\nand code
- On-slide:
  - Hai bản của cùng một hệ thống
- Speaker notes:
  - Bạn dựng xong design system trên Figma, vậy developer có dùng đúng cái đó không?
  - Chưa chắc, vì developer còn có một bản riêng trong code.
  - Phần này đi qua chỗ giống, chỗ lệch và việc designer làm được để hai bản khớp hơn.
- 🎨 Visual hint: TYPOGRAPHIC, chỉ có chữ.

### STATEMENT · Discussion
- Slide: 43 · `story-handoff`
- Kicker: None.
- Title: Discussion
- On-slide:
  - Lần gần nhất developer hoặc AI làm khác ý bạn, kết quả lệch ở đâu? Kể trong một câu: bạn đã đưa gì, và nhận lại gì.
- Speaker notes:
  - Lần gần nhất bạn bàn giao thiết kế cho developer, hoặc nhờ AI dựng giao diện, kết quả khác ý bạn ở đâu?
  - Bạn kể trong một câu: đã đưa gì và nhận lại gì.
  - Câu trả lời hay gặp:
  - Developer hỏi lại về trạng thái của nút hoặc ô nhập.
  - Chữ dài làm vỡ bố cục vì không ai nói phải xuống dòng hay cắt.
  - Màn hình co giãn khác với frame đã vẽ.
  - AI tự chọn màu, khoảng cách và kiểu nút.
  - Hỏi tiếp: nếu được làm lại, bạn muốn ghi sẵn điều gì trong file?
  - Phần nào file chưa ghi rõ thì developer và AI đều phải đoán.
  - Phần này đi qua những chỗ phải đoán đó, từ bản trong code tới những gì AI đọc được.
- 🎨 Visual hint: SCHEMATIC, Một người nghĩ tới hình tròn, màn hình bên kia lại hiện hình vuông.

### COMPARE · Một nút, ba nơi
- Slide: 44 · `one-button-code`
- Kicker: Ví dụ thật
- Title: Một nút, ba nơi
- On-slide:
  - Figma libraries
  - Trang usage
  - Code
- Speaker notes:
  - Đây là nút Button của Carbon, design system của IBM, ở ba nơi.
  - **1. Figma libraries**
  - Nút là một component set có variants cho kiểu và kích thước.
  - Đây là nơi designer kéo ra dùng.
  - **2. Trang usage**
  - Trang này giải thích khi nào dùng nút primary, secondary hay ghost.
  - Đây là phần quy tắc dùng mà đầu buổi mình nói UI kit còn thiếu.
  - **3. Code**
  - Nút là một component React nhận props.
  - Đây là bản mà người dùng thật sự bấm vào.
  - Ba nơi này thường do các nhóm khác nhau phụ trách, nên cần giữ cho chúng đồng bộ.
  - Sửa nút trên Figma không làm nút trong code đổi theo.
- 🎨 Visual hint: REAL, Trang thư viện Figma của Carbon; Trang hướng dẫn Button của Carbon; Tab Code của Button, có React và Web Components. Hiện theo 3 click.

### COMPARE · Figma và code đối chiếu
- Slide: 45 · `mapping`
- Kicker: So sánh
- Title: Figma và code đối chiếu
- On-slide:
  - Figma
  - Code
  - Variant, property
  - Prop
  - Variable
  - Token, CSS variable
  - Mode
  - Theme
  - Auto layout
  - Flexbox
- Speaker notes:
  - Nhiều khái niệm trên Figma có một khái niệm gần giống trong code.
  - Biết từ tương ứng thì bạn nói chuyện với developer dễ hơn.
  - (tùy chọn) Component trên Figma cũng tương ứng với component trong thư viện code của developer.
  - **1. Variant và property**
  - Bên code gọi là prop, ví dụ size bằng md, state bằng disabled.
  - **2. Variable**
  - Tương ứng với design token hay CSS variable.
  - color/action/primary trên Figma có thể là một biến CSS cùng ý nghĩa trong code.
  - **3. Mode**
  - Tương ứng với theme, ví dụ light và dark.
  - **4. Auto layout**
  - Gần với flexbox, nên dùng auto layout thì developer dựng lại dễ hơn.
  - Bảng này giúp bạn hiểu khái niệm thôi, hai bên không tương ứng hoàn toàn.
  - Nhiều team xem code mới là sản phẩm thật, vì đó là thứ người dùng đang dùng.
- 🎨 Visual hint: SCHEMATIC, tương ứng với. Hiện theo 4 click.

### DIAGRAM · Trạng thái của một nút
- Slide: 46 · `states`
- Kicker: Trạng thái
- Title: Trạng thái của một nút
- On-slide:
  - Đặt lịch
  - default
  - Đặt lịch
  - hover
  - Đặt lịch
  - focus
  - Đặt lịch
  - disabled
  - Đặt lịch
  - error
  - Đặt lịch
  - loading
  - Trên Figma
  - Mỗi trạng thái là một variant để xem
  - Cần vẽ: default, hover, focus, disabled
  - Trong code
  - Trạng thái đổi theo hành vi thật
  - Thêm khi có: error, loading
- Speaker notes:
  - Ở màn hình Chọn giờ mà người dùng chưa chọn giờ nào, nút Đặt lịch trông thế nào?
  - **1. Trạng thái cần vẽ**
  - Default, hover, focus và disabled.
  - Focus giúp người dùng bàn phím biết mình đang ở đâu.
  - Nếu frame chỉ có nút default, developer phải tự đoán nút disabled.
  - **2. Thêm khi có**
  - Error và loading, ví dụ loading hiện khi bấm Đặt lịch và hệ thống đang xử lý.
  - **3. Trên Figma**
  - Mỗi trạng thái là một variant để xem.
  - **4. Trong code**
  - Trạng thái đổi theo thao tác thật của người dùng.
  - Trạng thái nào bạn không vẽ thì AI dựng prototype cũng phải đoán.
  - Vẽ đủ cho nút chính trước, rồi làm tới ô nhập và các phần tử bấm được khác.
- 🎨 Visual hint: SCHEMATIC, khối và thẻ viền như trên deck. Hiện theo 4 click.

### NUMBERED · Các cầu nối giữa hai bên
- Slide: 47 · `bridges`
- Kicker: Cầu nối
- Title: Các cầu nối\ngiữa hai bên
- On-slide:
  - Design tokens dạng JSON
  - Chuẩn DTCG, bản ổn định 2025.10
  - Code syntax của variable
  - Developer thấy tên dùng trong code
  - Dev Mode
  - Thông số và đoạn code cho developer
  - Code Connect
  - Nối component Figma với component thật
- Speaker notes:
  - Có vài công cụ giúp hai bên đồng bộ hơn. Hôm nay bạn chỉ cần biết mỗi cái làm gì.
  - **1. Design tokens dạng JSON**
  - Nhóm cộng đồng của W3C ra bản DTCG ổn định đầu tiên ngày 28/10/2025 để công cụ nào cũng đọc được tokens.
  - Đây chưa phải chuẩn chính thức của W3C.
  - **2. Code syntax**
  - Bạn đặt thêm tên dùng trong code cho variable, để developer thấy --color-action-primary.
  - **3. Dev Mode**
  - Chế độ xem cho developer có thông số và đoạn code, từ gói Professional trở lên.
  - **4. Code Connect**
  - Công cụ này gắn component trên Figma với component thật, và cần gói Professional trở lên và Full hoặc Dev seat.
  - Mình demo trên tài khoản Pro vì một số bạn đang dùng Starter.
  - (tùy chọn) Tokens Studio và Style Dictionary giúp chuyển tokens thành file cho từng nền tảng như CSS, iOS, Android.
  - Hôm nay chưa cần cài gì, chỉ cần đặt tên sao cho sau này dùng được.
- 🎨 Visual hint: TYPOGRAPHIC, chỉ có chữ. Hiện theo 4 click.

### NUMBERED · Designer làm gì để ít lệch
- Slide: 48 · `designer-actions`
- Kicker: Cách làm
- Title: Designer làm gì\nđể ít lệch
- On-slide:
  - 01
  - Đặt tên property giống tên prop
  - 02
  - Vẽ đủ trạng thái
  - 03
  - Dùng variable, không gõ tay
  - 04
  - Một dòng mô tả cạnh component
- Speaker notes:
  - Bốn việc này không cần biết code và bạn làm được ngay hôm nay.
  - **1. Tên property**
  - Tên property nên giống tên prop, như size với sm, md, lg thay vì Size với Small, Big.
  - Team đã có code thì hỏi developer tên prop trước.
  - **2. Trạng thái**
  - Bạn cần vẽ default, hover, focus, disabled, thêm error và loading nếu cần.
  - **3. Variable**
  - Màu và khoảng cách dùng variable, đổi một chỗ là cả hệ thống đổi theo.
  - **4. Mô tả**
  - Dòng mô tả nói dùng khi nào, không dùng khi nào, và hành vi đặc biệt như “chỉ một nút primary trên mỗi màn hình”.
  - Làm được việc nào là developer đỡ phải hỏi lại bạn việc đó.
  - Cả bốn việc đều có trong checklist file AI đọc được ở phần sau.
- 🎨 Visual hint: TYPOGRAPHIC, chỉ có chữ. Hiện theo 4 click.

### STATEMENT · File còn lộn xộn, bạn làm gì?
- Slide: 49 · `disc-3`
- Kicker: None.
- Title: File còn lộn xộn, bạn làm gì?
- On-slide:
  - Mai bạn cần nhờ AI dựng prototype. Bạn dọn file trước hay đưa luôn cho AI?
- Speaker notes:
  - Giờ thử đặt mấy việc vừa rồi vào một tình huống gấp.
  - Mai bạn cần nhờ AI dựng prototype mà file còn lộn xộn. Bạn dọn trước hay đưa luôn?
  - Mỗi người gõ “dọn” hoặc “đưa luôn” vào chat, ai muốn thì nói thêm sẽ dọn phần nào.
  - Câu trả lời hay gặp:
  - Đưa luôn, vì không kịp, sai đâu sửa đó.
  - Dọn trước, vì sửa kết quả còn lâu hơn.
  - Chỉ dọn phần của luồng cần dựng.
  - Chỉ đặt lại tên màu và nút chính.
  - Hỏi tiếp: nếu chỉ có ba mươi phút, bạn dọn việc gì đầu tiên?
  - Phần cuối cho biết AI đọc gì từ file, để bạn biết dọn chỗ nào đáng công nhất.
- 🎨 Visual hint: SCHEMATIC, Hai người đang trò chuyện, một bong bóng có tia sáng, một bong bóng có dấu hỏi.

## Design system cho AI

### SECTION DIVIDER · System for AI
- Slide: 50 · `divider-05`
- Num: 06
- Kicker: None.
- Title: System\nfor AI
- On-slide:
  - AI dựa vào tên trong file để hiểu thiết kế của bạn
- Speaker notes:
  - Buổi sau bạn sẽ dựng prototype cùng AI, và design system hôm nay ảnh hưởng nhiều đến kết quả.
  - AI đọc file của bạn qua tên variable, tên component và property.
  - Phần này nói vì sao AI ra kết quả lệch, nó đọc gì, và bạn chuẩn bị file thế nào.
- 🎨 Visual hint: TYPOGRAPHIC, chỉ có chữ.

### STATEMENT · Nếu file không có token, AI sẽ tự chọn giá trị
- Slide: 51 · `ai-guesses`
- Kicker: Vì sao lệch
- Title: Nếu file không có token,\nAI sẽ tự chọn giá trị
- On-slide:
  - Mỗi lần bạn viết prompt mới, AI có thể chọn một kiểu khác
- Speaker notes:
  - Hardik Pandya ở Atlassian kể một lỗi khi dựng giao diện cùng AI.
  - Màu link trên thanh nav là #2563EB, còn trong phần nội dung lại là #1D4ED8.
  - AI không nhớ quyết định của phiên trước, nên mỗi lần lại chọn một giá trị trông có vẻ đúng.
  - Mỗi lần có prompt mới, AI lại bắt đầu từ đầu, giống một người mới vào team mà chưa được đưa tài liệu.
  - Ông xử lý bằng ba thứ: spec file ghi sẵn quyết định, bộ token để AI tra như var(--color-link), và script quét các giá trị gõ tay.
  - Chuyện này giống nút Tiếp tục ba kiểu ở đầu buổi, chỉ là xảy ra nhanh hơn.
  - Khi bạn có danh sách token đặt tên rõ, AI sẽ có cái để chọn.
  - Hiện mới có chia sẻ của người làm nghề, chưa có nghiên cứu đo lường.
- 🎨 Visual hint: TYPOGRAPHIC, chỉ có chữ.

### DIAGRAM · AI đọc gì từ Figma
- Slide: 52 · `ai-reads`
- Kicker: Cơ chế
- Title: AI đọc gì từ Figma
- On-slide:
  - File Figma
  - variables, component, annotation
  - Công cụ AI
  - đọc rồi dựng prototype
  - Đi qua MCP
  - Variables và code syntax
  - Tên component và property
  - Annotation về accessibility, tương tác
  - Code thật, nếu có Code Connect
- Speaker notes:
  - MCP giống một cái USB cắm giữa file design và công cụ AI, để AI đọc được file của bạn.
  - **1. Variables và code syntax**
  - Theo blog của Figma, AI nhận được variables và styles đang dùng trong frame, kể cả code syntax.
  - **2. Tên component và property**
  - Button với state bằng disabled thì có nghĩa, còn Frame 12 thì không.
  - **3. Annotation**
  - Phần ghi chú về accessibility, tương tác và nội dung cũng được gửi đi.
  - **4. Code Connect**
  - Có nó thì AI thấy code thật của component, không có thì AI chỉ biết style và tự viết code.
  - Tài liệu cho developer của Figma khuyên chuẩn bị component, variables, tên layer rõ nghĩa, auto layout và annotation.
  - (tùy chọn) Công cụ AI dựng giao diện ngay trong Figma nhận design system qua Make kit: component từ package code, variables và styles từ library đã publish, kèm guidelines.
  - (tùy chọn) Tạo kit cần gói trả phí.
  - Những thứ AI đọc đều do bạn đặt tên, nên bạn hoàn toàn chuẩn bị trước được.
- 🎨 Visual hint: SCHEMATIC, khối và thẻ viền như trên deck. Hiện theo 4 click.

### COMPARE · Clean up Figma files
- Slide: 53 · `messy-clean`
- Kicker: So sánh
- Title: Clean up Figma files
- On-slide:
  - Lộn xộn
  - Layer: Frame 12
  - Màu: #2F6FED gõ tay
  - Nút: instance bị detach
  - Property: Size=Big
  - Đọc được
  - Layer: card
  - Màu: color/action/primary
  - Nút: instance
  - Property: size=lg
- Speaker notes:
  - Hai file trông giống hệt nhau trên màn hình, nhưng AI nhận được hai thứ rất khác.
  - **1. Lộn xộn**
  - AI chỉ thấy một Frame 12 và một mã màu, không biết đó là gì và dùng vào đâu.
  - Instance bị detach thì còn lại một nhóm layer, mất tên component và property.
  - Property đặt Size=Big không khớp với cách code thường gọi kích thước.
  - **2. Đọc được**
  - AI thấy một card, một màu hành động chính và một Button.
  - size=lg gần với tên prop nên đoạn code sinh ra dễ dùng hơn.
  - File đang lộn xộn thì kết quả AI trả về cũng dễ lộn xộn theo.
  - Slide sau gom các điểm này thành checklist.
- 🎨 Visual hint: SCHEMATIC, khối và thẻ viền như trên deck. Hiện theo 2 click.

### NUMBERED · Checklist file AI đọc được
- Slide: 54 · `checklist`
- Kicker: Checklist
- Title: Checklist file\nAI đọc được
- On-slide:
  - 01
  - Màu và khoảng cách lấy từ variables
  - 02
  - Variable đặt tên theo vai trò
  - 03
  - Instance không bị detach
  - 04
  - Tên component và property có nghĩa
  - 05
  - Đủ trạng thái và một dòng mô tả
  - 06
  - Layer có tên theo vai trò
  - 07
  - Frame dùng auto layout
  - 08
  - Một template dựng từ components
- Speaker notes:
  - Bạn dùng tám mục này để rà file trước buổi AI prototype.
  - **1. Variables**
  - Màu và khoảng cách không còn giá trị gõ tay.
  - **2. Tên theo vai trò**
  - Tên blue-500 không nói cho AI biết dùng vào đâu, color/action/primary thì có.
  - **3. Instance**
  - Phần tử lặp lại giữ nguyên là instance, không detach.
  - **4. Tên có nghĩa**
  - Tên component và property giống tên sẽ dùng trong code.
  - **5. Trạng thái và mô tả**
  - Mỗi component đủ trạng thái và có một dòng mô tả.
  - **6. Tên layer**
  - Đặt theo vai trò như card, title, cta thay vì Frame 123.
  - **7. Auto layout**
  - AI dựa vào đó để biết thiết kế co giãn ra sao ở các kích thước khác nhau.
  - **8. Template**
  - Có một template dựng hoàn toàn từ components.
  - Chỗ nào trong file còn lộn xộn thì dễ đi thẳng vào prototype.
  - Chưa đủ tám mục cũng không sao. Bạn cứ sửa từ mục 1 là đã thấy khác.
- 🎨 Visual hint: TYPOGRAPHIC, chỉ có chữ. Hiện theo 8 click.

### END · Q&A
- Slide: 55 · `qa`
- Kicker: None.
- Title: Q&A
- On-slide:
  - Bạn muốn hỏi về
  - Nội dung hôm nay
  - Hướng đi nghề nghiệp của design
  - Khoá học
- Speaker notes:
  - Trước khi giao homework, bạn còn câu hỏi nào về hôm nay không?
  - Bạn hỏi về nội dung hôm nay, hướng đi nghề nghiệp hay khoá học đều được.
  - Câu hay được hỏi là có nên tách library riêng không.
  - Với dự án cá nhân và gói Starter thì một file là đủ.
  - Câu thứ hai là khi nào nên dùng mode.
  - Đó là khi có hơn một theme, hoặc hơn một kích thước màn hình cần giá trị khác nhau.
  - (tùy chọn) Nếu chưa ai hỏi, mình gợi lại ba màn hình đặt lịch và hỏi phần nào bạn sẽ làm trước.
- 🎨 Visual hint: SCHEMATIC, khối và thẻ viền như trên deck.

## Thực hành và homework

### PRACTICE · Vẽ màn hình, rồi dựng design system
- Slide: 56 · `practice`
- Kicker: Practice
- Title: Vẽ màn hình,\nrồi dựng design system
- On-slide:
  - Vẽ màn hình
  - Chọn một dự án của bạn
  - Vẽ 5 đến 7 main screens
  - Làm trên Figma
  - Đã có màn hình thì chọn lại
  - Phân tích
  - Dựa trên các main screens
  - Chỉ ra tokens và atoms
  - Chỉ ra molecules và organisms
  - Chỉ ra templates và pages
  - Dựng design system
  - Dựng master component trên Figma
  - Gắn tokens vào component
  - Màn hình dùng instance của master
- Speaker notes:
  - Homework đi theo đúng thứ tự hôm nay, bạn có màn hình trước rồi mới dựng hệ thống.
  - **1. Vẽ màn hình**
  - Chọn một dự án của bạn và vẽ 5 đến 7 main screens trên Figma.
  - Ai đã có màn hình trên Figma thì chọn lại các màn hình chính, không cần vẽ lại.
  - **2. Phân tích**
  - Đặt các màn hình cạnh nhau rồi chỉ ra cái nào là token, atom, molecule, organism, template và page.
  - Phân vân giữa molecule và organism thì chọn một bên, miễn là đặt tên nhất quán.
  - **3. Dựng design system**
  - Dựng master component trên Figma và gắn tokens vào đó.
  - Thay phần lặp trên màn hình bằng instance của master.
  - Làm nhỏ cũng được, vài token và ba đến năm component là đủ để bắt đầu.
  - Xong thì gửi link file có quyền xem.
- 🎨 Visual hint: SCHEMATIC, khối và thẻ viền như trên deck. Hiện theo 3 click.
