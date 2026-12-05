---
title: "Design System"
lesson_file: "design-system-lesson.md"
level: "Intermediate"
slide_count: 44
duration: "90 min"
status: matches-built-deck
built_deck: "https://claude.ai/artifact/NKyhZFYpLiJNdA9jDBDvbi"
last_synced: 2026-12-01
---

## Session metadata

| Field | Value |
|---|---|
| Program | UX class (ui-ux-fundamentals:07, mid-to-senior:06) |
| Track / session | Buổi design system, 90 phút, lý thuyết 45 phút và thực hành 40 phút trên file của học viên |
| Stage | Develop |
| Prior session | UI Foundations: Building in Figma (không bắt buộc với học viên mạnh UI) |
| Next session | AI Prototype Development. Mang file Figma có tokens, component, template và bản chữ của design system |
| Running example | App đặt lịch hẹn, ba màn hình Chọn dịch vụ, Chọn giờ, Xác nhận (bản nháp); Carbon Button cho phần Figma và code |

**Slide structure:** 44 slide. Thứ tự: COVER, AGENDA, năm phần lý thuyết (mỗi phần mở bằng SECTION DIVIDER) với một quick check sau phần Setup in Figma và một quick check trước Q&A, rồi Q&A, END, và khối thực hành ở cuối cùng của deck: SECTION DIVIDER Build, ba MILESTONE và PRACTICE. Deck đang dùng là `built_deck`; deck cũ `slides/Design System.html` (16 slide, tiếng Anh) theo cấu trúc trước khi viết lại.

---

## Slides

### COVER · Design System
- Year: 2026 · Winnie Nguyen
- Stage: Develop
- Title: Design\n*System*
- Subtitle: Từ màn hình đã có đến một hệ thống AI đọc được
- Author: Winnie Nguyen
- Credentials:
  - Senior Product Designer at NAB
  - Master of UX & Service Design
  - Product Design Instructor
- Right panel photo: `../assets/ds-cover-wireframe.jpg`, wireframe vẽ tay xếp trên bàn tối (nguồn trong `../assets/SOURCES.md`)
- Speaker notes:
  > Hôm nay mình biến các màn hình bạn đã có thành một design system nhỏ, đủ để buổi sau AI dùng được.
  - Buổi này có ba câu hỏi: tách giao diện thế nào cho có hệ thống, design system trên Figma có giống bản của developer không, và nó giúp gì cho AI prototype
  - Phần đầu là lý thuyết, khoảng bốn mươi lăm phút
  - Phần sau là bốn mươi phút làm trên file của chính bạn
  - Có bạn đã học UI Foundations, có bạn vào thẳng buổi này, nên phần thực hành chia hai nhánh
  > Bạn đã mở file dự án của mình chưa?
- Ví dụ: Không cần. Slide mở đầu.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Cover layout, fixed. White left panel with year line, stage label, title (accent on line 2) and subtitle. Right panel is the real photo with dark gradient overlay, name and three credential lines bottom-left.

---

### AGENDA · Nội dung buổi học
- Kicker: Agenda
- Title: Nội dung\n*buổi học*
- On-slide:
  - 01
  - Why a system
  - 02
  - Atomic Design
  - 03
  - Setup in Figma
  - 04
  - Figma and code
  - 05
  - System for AI
  - 06
  - Build your system
- Speaker notes:
  > Sáu phần, năm phần đầu là lý thuyết và phần cuối là làm.
  - Phần một bắt đầu từ một lỗi nhỏ ai cũng từng gặp: cùng một nút nhưng mỗi màn hình một kiểu
  - Phần hai là Atomic Design, cách tách giao diện thành các phần lắp ghép được
  - Phần ba đưa cách nghĩ đó vào một file Figma
  - Phần bốn so design system trên Figma với bản developer dùng trong code
  - Phần năm nói AI đọc gì từ file Figma, và vì sao file có hệ thống thì AI làm tốt hơn
  - Phần sáu là bốn mươi phút dựng trên file của bạn, theo một checklist rút ra từ phần năm
  > Checklist của phần thực hành chính là checklist để AI đọc được file của bạn.
- Ví dụ: Không cần. Slide agenda.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: TYPOGRAPHIC. Sáu dòng số lớn, số tím nghiêng, tên phần màu ink.

---

### SECTION DIVIDER · Why a system
- Num: 01
- Kicker: Chuyển phần
- Title: Why a\n*system*
- Sub: Vì sao màn hình thứ mười không khớp màn hình đầu tiên
- Speaker notes:
  > Mình bắt đầu bằng một lỗi nhỏ mà gần như file nào cũng có.
  - Lỗi này không do ai làm ẩu, mà do mỗi lần vẽ lại chọn giá trị từ đầu
- Ví dụ: Không cần. Slide chuyển phần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Typographic

---

### DIAGRAM · Một nút, ba kiểu
- Kicker: Ví dụ
- Title: Một nút,\n*ba kiểu*
- On-slide:
  - Bo góc 8, 12 và 8
  - Hai mã xanh gần giống nhau
  - Khoảng cách lúc 16, lúc 20
- Speaker notes:
  > Đây là ba màn hình của một app đặt lịch hẹn: Chọn dịch vụ, Chọn giờ và Xác nhận. Bạn thử tìm xem nút Tiếp tục khác nhau ở đâu.
  - Nút trên ba màn hình có bo góc 8, 12 và 8
  - Màu nền là #2F6FED ở hai màn hình và #2563EB ở màn hình còn lại
  - Khoảng cách giữa các thẻ lúc 16, lúc 20
  - Không có lỗi nào lớn, nhưng người dùng thấy app hơi lệch, và developer phải hỏi lại cả ba chỗ
  - Mỗi màn hình được vẽ vào một ngày khác nhau, và mỗi lần designer chọn một giá trị trông ổn
  - Khi app có ba mươi màn hình, những chỗ lệch nhỏ này cộng lại thành một sản phẩm không nhất quán
  > Trong file của bạn, nút chính đang có bao nhiêu kiểu?
- Ví dụ: bản nháp (app đặt lịch hẹn, nút Tiếp tục ba kiểu)
- Câu hỏi hay gặp: Lệch vài pixel có đáng sửa không? Một chỗ thì không đáng, nhưng nó cho thấy chưa có nguồn giá trị chung, và lỗi sẽ lặp lại ở mọi màn hình mới.
- 🎨 Visual hint: SCHEMATIC. Ba khung mobile cạnh nhau, nút Tiếp tục ở đáy mỗi khung; vòng tròn cam chỉ ba chỗ lệch (bo góc, màu, khoảng cách).

---

### NUMBERED · What is a design system
- Kicker: Định nghĩa
- Title: Design system\n*là gì?*
- On-slide:
  - What: bộ giá trị, phần tử dùng chung và quy tắc dùng chúng
  - Gồm: tokens, components, templates và hướng dẫn
  - Why: màn hình mới vẫn khớp màn hình cũ mà không phải đo lại
  - Nếu thiếu: mỗi người, mỗi màn hình và cả AI tự chọn giá trị
  - When: khi có từ vài màn hình hoặc hơn một người cùng làm
  - Không cần khi: chỉ phác ý tưởng một lần rồi bỏ
- Speaker notes:
  > Design system là nơi trả lời câu hỏi: nút chính màu gì, bo góc bao nhiêu, cách thẻ bao xa. Trả lời một lần, dùng ở mọi màn hình.
  - Nó gồm bốn thứ: tokens là các giá trị, components là phần tử dùng chung, templates là bố cục, và hướng dẫn cho biết dùng cái nào khi nào
  - Một UI kit đẹp chưa phải design system, vì UI kit chỉ là bộ sưu tập phần tử, còn design system có thêm quy tắc dùng
  - Với app đặt lịch hẹn, chỉ cần một token cho màu nút chính và một component nút là ba màn hình đã khớp nhau
  - Phác ý tưởng một buổi rồi bỏ thì không cần dựng hệ thống, vì dựng xong cũng không dùng lại
  - AI giúp được ở đâu: AI chọn giá trị trong danh sách có sẵn thay vì tự chế, nếu danh sách đó có tên rõ ràng
  > Dự án của bạn đã đến lúc cần một hệ thống chưa, hay vẫn đang phác ý tưởng?
- Ví dụ: bản nháp (app đặt lịch hẹn, một token và một component sửa được ba màn hình)
- Câu hỏi hay gặp: Có cần dựng một design system lớn như của các công ty không? Không. Buổi này chỉ dựng ba đến năm component và một template, vừa đủ cho dự án của bạn.
- 🎨 Visual hint: TYPOGRAPHIC. Numbered, sáu hàng ngắn với nhãn What, Gồm, Why, Nếu thiếu, When, Không cần khi; icon layers nhỏ góc phải.

---

### COMPARE · UI kit và design system
- Kicker: So sánh
- Title: UI kit và\n*design system*
- On-slide:
  - UI kit: bộ sưu tập phần tử
  - UI kit: người vẽ tự quyết dùng cái nào
  - Design system: phần tử, tokens và quy tắc dùng
  - Design system: cách dùng đã được viết ra
  - Ví dụ một quy tắc: mỗi màn hình chỉ có một nút primary
- Speaker notes:
  > Một file UI kit có hai mươi kiểu nút. Khi cần nút cho màn hình Xác nhận, bạn chọn cái nào?
  - UI kit cho bạn phần tử đẹp để kéo ra dùng
  - Nó không nói khi nào dùng kiểu nào, nên mỗi người vẫn chọn một kiểu
  - Design system thêm quy tắc, ví dụ mỗi màn hình chỉ một nút primary
  - Giá trị bên trong phần tử cũng đến từ một nơi chung là tokens
  > File bạn đang dùng là UI kit hay đã có quy tắc dùng đi kèm?
- Ví dụ: bản nháp (file hai mươi kiểu nút, quy tắc một nút primary)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: TYPOGRAPHIC. Hai cột UI kit và Design system, mỗi cột hai dòng.

---

### SECTION DIVIDER · Atomic Design
- Num: 02
- Kicker: Chuyển phần
- Title: Atomic\n*Design*
- Sub: Tách giao diện thành phần nhỏ lắp ghép được
- Speaker notes:
  > Muốn có hệ thống thì trước hết phải biết tách màn hình ra thành những phần nào.
  - Atomic Design của Brad Frost là cách tách phổ biến nhất, và cũng hay bị hiểu sai nhất
- Ví dụ: Không cần. Slide chuyển phần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Typographic

---

### PROCESS · Năm cấp của Atomic Design
- Kicker: Năm cấp
- Title: Năm cấp của\n*Atomic Design*
- On-slide:
  - Atoms: nút, label, ô nhập, icon
  - Molecules: ô tìm kiếm, một dòng giờ trống
  - Organisms: header, danh sách giờ trống
  - Templates: khung màn hình Chọn giờ, chưa có nội dung
  - Pages: màn hình Chọn giờ ngày 12/12 với sáu giờ thật
- Speaker notes:
  > Lấy màn hình Chọn giờ của app đặt lịch hẹn. Mình tách nó từ trên xuống.
  - Page là màn hình có nội dung thật: ngày 12/12, tên dịch vụ, sáu giờ còn trống
  - Bỏ nội dung thật đi thì còn template, chỉ là khung: chỗ cho header, lịch, danh sách giờ và nút
  - Mỗi khu vực độc lập trong khung là một organism, ví dụ danh sách giờ trống
  - Trong danh sách có nhiều molecule giống nhau: một dòng gồm giờ và nút chọn
  - Tách tiếp thì còn atoms: chữ giờ, nút, icon, những thứ không tách được nữa mà vẫn có nghĩa
  - Frost mượn hình ảnh này từ hoá học: nguyên tử ghép thành phân tử, phân tử ghép thành cơ thể
  > Trên màn hình bạn đang làm, đâu là một organism?
- Ví dụ: bản nháp (màn hình Chọn giờ tách thành năm cấp)
- Câu hỏi hay gặp: Một thẻ nhỏ là molecule hay organism? Xem chức năng chứ không xem kích thước: nếu nó là một khu vực độc lập, dùng được riêng, thì đó là organism.
- 🎨 Visual hint: SCHEMATIC. Năm bước từ trái sang phải, mỗi bước một hình thu nhỏ của màn hình Chọn giờ ở cấp đó; bước Pages nhấn màu tím.

---

### DIAGRAM · Tokens nằm dưới atoms
- Kicker: Tầng dưới cùng
- Title: Tokens nằm\n*dưới atoms*
- On-slide:
  - Tokens là giá trị: màu, cỡ chữ, khoảng cách
  - Atom chỉ nhất quán khi giá trị lấy từ tokens
  - Trong Figma, tokens chính là variables
- Speaker notes:
  > Quay lại nút Tiếp tục ba kiểu. Cả ba đều là atom, nhưng chúng vẫn lệch nhau. Vì sao?
  - Vì giá trị bên trong mỗi nút được gõ tay, không lấy từ cùng một nơi
  - Frost gọi design tokens là các hạt nhỏ hơn nguyên tử: một token như color-brand-blue chỉ có ý nghĩa khi được gắn vào một atom, ví dụ màu nền của nút
  - Trong Figma, tokens chính là variables
  - Nếu chỉ dựng atoms mà bỏ qua tokens, bạn có component nút nhưng vẫn có thể có ba màu xanh
  - **Thứ tự dựng là tokens trước, rồi mới tới atoms**
  > File của bạn đang có variables, hay màu vẫn được gõ tay?
- Ví dụ: bản nháp (nút Tiếp tục ba kiểu vì không có token chung)
- Câu hỏi hay gặp: Styles có thay được variables không? Styles vẫn dùng được cho text và hiệu ứng, nhưng variables có alias và mode, nên hợp với vai trò tokens hơn.
- 🎨 Visual hint: SCHEMATIC. Năm cấp xếp chồng như bậc thang, thêm một tầng mỏng màu cam ở dưới cùng ghi Tokens, các mũi tên từ tokens đi lên atoms.

---

### STATEMENT · Cách nghĩ, không phải quy trình
- Kicker: Lưu ý
- Title: Atomic Design là cách nghĩ,\n*không phải quy trình từng bước*
- Lead: Đặt vào page thật sẽ thấy chỗ cần quay lại sửa
- Speaker notes:
  > Nhiều người đọc năm cấp rồi làm đúng năm bước: xong hết atoms mới làm molecules. Frost nói rõ không phải vậy.
  - Trong sách Atomic Design, chương hai, Frost gọi đây là một mental model, không phải quy trình tuyến tính
  - Khi đặt các phần tử vào page thật, bạn sẽ thấy nút quá to, thẻ thiếu chỗ cho tên dài, rồi quay lại sửa component
  - Page là bài test cho cả hệ thống: page trông không ổn nghĩa là hệ thống còn vấn đề
  - Hôm nay mình đọc theo hai chiều: tách màn hình đã có từ trên xuống, rồi dựng hệ thống từ dưới lên
  > Khi page của bạn trông sai, bạn sẽ sửa ở page hay sửa ở component?
- Ví dụ: Không cần. Slide nhấn một ý của slide trước, ví dụ nằm ở slide Năm cấp và Tokens.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Typographic

---

### PROCESS · Hai chiều đọc
- Kicker: Cách làm
- Title: Tách từ trên,\n*dựng từ dưới*
- On-slide:
  - Tách: page, template, organisms, molecules, atoms, tokens
  - Dựng: tokens, atoms, molecules, organisms, template
  - Kiểm tra: đặt vào page rồi quay lại sửa
- Speaker notes:
  > Bạn đã có màn hình rồi, nên bạn bắt đầu bằng việc tách nó ra, chưa phải dựng.
  - Khi tách, bạn đi từ page xuống template, organisms, molecules, atoms rồi tới tokens
  - Tách từ màn hình thật cho bạn biết phần tử nào thật sự dùng nhiều lần
  - Khi dựng, bạn đi ngược lại: tokens trước, rồi tới component và template
  - Với màn hình Chọn giờ, tách ra sẽ thấy nút và dòng giờ cần dựng đầu tiên
  > Trong phần thực hành, bước đầu của bạn đi theo chiều nào?
- Ví dụ: bản nháp (màn hình Chọn giờ, nút và dòng giờ)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SCHEMATIC. Hai mũi tên dọc ngược chiều trên cùng sáu cấp từ tokens đến page.

---

### COMPARE · Molecule hay organism
- Kicker: Phân loại
- Title: Molecule hay\n*organism?*
- On-slide:
  - Molecule: vài atom ghép lại làm một việc
  - Ví dụ: một dòng giờ trống để chọn giờ
  - Organism: một khu vực độc lập của giao diện
  - Ví dụ: thẻ tóm tắt lịch hẹn, dù nó nhỏ
- Speaker notes:
  > Thẻ tóm tắt lịch hẹn chỉ có ba dòng chữ. Nó là molecule hay organism?
  - Kích thước không quyết định cấp của một phần tử, chức năng mới quyết định
  - Một dòng giờ trống làm một việc là chọn giờ, nên nó là molecule
  - Thẻ tóm tắt đứng riêng thành một khu vực và đọc được độc lập, nên nó là organism
  - Có những phần tử nằm giữa hai cấp, ví dụ nút chỉ có icon
  - Cả nhóm thống nhất một cách xếp và đặt tên nhất quán là đủ
  > Trên màn hình của bạn, phần tử nào khó xếp cấp nhất?
- Ví dụ: bản nháp (dòng giờ trống và thẻ tóm tắt lịch hẹn)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SCHEMATIC. Hai khung cạnh nhau: dòng giờ trống bên trái, thẻ tóm tắt lịch hẹn bên phải.

---

### NUMBERED · Hệ thống lớn đặt tên
- Kicker: Ví dụ thật
- Title: Hệ thống lớn\n*đặt tên*
- On-slide:
  - Atlassian: Foundations, Components, Primitives
  - GOV.UK: Styles, Components, Patterns
  - Carbon: Elements, Components, Patterns
  - Tên page của bạn: Foundations, Components, Templates
- Speaker notes:
  > Nếu mở design system của các công ty lớn, bạn gần như không thấy thư mục nào tên atoms hay molecules.
  - Atlassian chia thành Foundations và Components, components nhóm theo chức năng như Forms, Navigation, Messaging
  - GOV.UK có Styles, Components và Patterns; ở đây pattern là cả một luồng tác vụ, ví dụ cách hỏi địa chỉ
  - Carbon gọi tokens màu, chữ và khoảng cách là Elements; phần này lấy từ đoạn trích, chưa mở trang gốc
  - Frost từng nói nhóm của ông cũng không thật sự dùng các nhãn này, nhưng chúng vẫn có ích như một cách nghĩ
  - Cấu trúc phổ biến là foundations, components rồi patterns hoặc templates, và file của bạn hôm nay sẽ theo cấu trúc đó
  > Atomic Design giúp bạn tách và lắp; tên page thì chọn sao cho cả team hiểu.
- Ví dụ: có (Atlassian, GOV.UK, Carbon)
- Câu hỏi hay gặp: Vậy có nên đặt tên component theo a/m/o không? Không bắt buộc. Quan trọng là thứ bậc rõ và cả team dùng một quy tắc.
- 🎨 Visual hint: TYPOGRAPHIC. Bốn hàng, ba hàng đầu là ba hệ thống, hàng cuối nhấn tím là cấu trúc dùng hôm nay.

---

### NUMBERED · Lỗi hay gặp
- Kicker: Lỗi hay gặp
- Title: Lỗi hay gặp\n*khi áp dụng*
- On-slide:
  - Dựng hệ thống trước khi có màn hình
  - Làm năm cấp như checklist tuần tự
  - Xếp theo kích thước thay vì chức năng
  - Có atoms nhưng không có tokens
- Speaker notes:
  > Bốn lỗi này hay gặp nhất ở người mới áp dụng Atomic Design.
  - Dựng hệ thống trước khi có màn hình: bạn đoán phần tử nào sẽ lặp lại, rồi dựng những component không bao giờ dùng
  - Làm năm cấp như checklist: mất thời gian hoàn thiện atoms trong khi chưa biết page cần gì
  - Xếp theo kích thước: một thẻ nhỏ bị xếp vào molecule dù nó là một khu vực độc lập
  - Có atoms mà không có tokens: component nút vẫn có ba màu xanh
  - Còn một lỗi nữa là cả nhóm tranh luận mãi một thứ là molecule hay organism; nếu cả nhóm đặt tên nhất quán thì chọn bên nào cũng được
  - Ví von LEGO giúp hình dung chuyện lắp ghép, nhưng LEGO không có tokens và không có trạng thái như hover hay disabled
  > Bạn thấy mình dễ rơi vào lỗi nào nhất?
- Ví dụ: Không cần. Ví dụ cho từng lỗi nằm trong bullet và trong các slide trước của phần này.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: TYPOGRAPHIC. Bốn hàng đánh số, mỗi hàng một lỗi.

---

### SECTION DIVIDER · Setup in Figma
- Num: 03
- Kicker: Chuyển phần
- Title: Setup\n*in Figma*
- Sub: Đưa tokens và component vào một file
- Speaker notes:
  > Giờ mình đưa cách nghĩ vừa rồi vào một file Figma cụ thể.
  - Phần này là bản hướng dẫn bạn sẽ dùng lại khi thực hành
- Ví dụ: Không cần. Slide chuyển phần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Typographic

---

### DIAGRAM · Cấu trúc file đích
- Kicker: Cấu trúc
- Title: Cấu trúc\n*file đích*
- On-slide:
  - Cover: tên dự án và ngày cập nhật
  - Foundations: variables và text styles
  - Components: mỗi component set một section
  - Templates và Pages: nơi kiểm tra hệ thống
- Speaker notes:
  > File của bạn sau buổi này nên có năm page, mỗi page một việc.
  - Cover có tên dự án, ngày cập nhật và gói Figma đang dùng
  - Foundations chứa bảng variables hiện thành mẫu màu và khoảng cách, cùng text styles
  - Components có mỗi component set một section, mô tả nằm bên cạnh
  - Templates và Pages là nơi kiểm tra hệ thống
  - Tất cả nằm trong một file, không tách library riêng, vì gói Starter chưa chắc publish được library
  > File của bạn đang thiếu page nào trong năm page này?
- Ví dụ: Không cần. Cấu trúc áp dụng thẳng lên file của học viên.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SCHEMATIC. Cây file với năm page: Cover, Foundations, Components, Templates, Pages.

---

### DIAGRAM · Primitive và semantic
- Kicker: Variables
- Title: Primitive và\n*semantic*
- On-slide:
  - Primitive: giá trị thô, blue/500, space/16
  - Semantic: vai trò, color/action/primary
  - Semantic alias tới primitive
  - Component chỉ dùng variable semantic
- Speaker notes:
  > Nếu thương hiệu đổi từ xanh sang tím, bạn phải sửa bao nhiêu chỗ?
  - Primitive là giá trị thô, đặt tên theo giá trị như blue/500 hay space/16
  - Semantic đặt tên theo vai trò, như color/action/primary hay space/card/padding
  - Semantic alias tới primitive, tức là mượn giá trị của primitive thay vì giữ giá trị riêng
  - Component chỉ dùng semantic, nên đổi màu thương hiệu chỉ cần đổi chỗ alias trỏ tới
  - Gói Professional cho tối đa mười mode mỗi collection, còn Starter chưa xác nhận nên hôm nay không bắt buộc dùng mode
  > File của bạn đang đặt tên màu theo giá trị hay theo vai trò?
- Ví dụ: có (color/action/primary alias tới blue/500)
- Câu hỏi hay gặp: Có cần mode không? Không bắt buộc hôm nay, vì số mode cho gói Starter chưa xác nhận.
- 🎨 Visual hint: SCHEMATIC. Hai collection xếp cạnh nhau, mũi tên alias từ semantic sang primitive.

---

### NUMBERED · Bốn loại property
- Kicker: Component
- Title: Bốn loại\n*property*
- On-slide:
  - Variant: kiểu và trạng thái
  - Boolean: bật hoặc tắt icon
  - Text: đổi nhãn
  - Instance swap: đổi icon
- Speaker notes:
  > Một nút có ba kiểu, ba kích thước và bốn trạng thái. Bạn không muốn dựng ba mươi sáu component rời.
  - Variant gom các kiểu, kích thước và trạng thái vào một component set
  - Boolean bật tắt một phần có sẵn, ví dụ icon bên trái nút
  - Text cho phép đổi nhãn ngay ở panel bên phải mà không phải chọn vào layer
  - Instance swap đổi icon này sang icon khác mà vẫn giữ component
  - Dùng đúng loại property giúp số variant gọn hơn và tên dễ đọc hơn
  > Component nút của bạn đang dùng variant cho thứ gì đáng lẽ là boolean?
- Ví dụ: bản nháp (nút ba kiểu, ba kích thước, bốn trạng thái)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: TYPOGRAPHIC. Bốn hàng đánh số, mỗi hàng một loại property.

---

### NUMBERED · Tên và mô tả component
- Kicker: Đặt tên
- Title: Tên và mô tả\n*component*
- On-slide:
  - Nhóm bằng dấu /: Button, Input/Text, Card/Booking
  - Variant bằng property: type=primary, size=md
  - Mô tả: dùng khi nào
  - Mô tả: không dùng khi nào
- Speaker notes:
  > Người khác mở panel Assets của bạn, họ có tìm được thẻ lịch hẹn trong ba mươi giây không?
  - Dấu / trong tên giúp Figma gom component thành nhóm
  - Kiểu và trạng thái nằm trong property, ví dụ type=primary, size=md, state=hover
  - Ô Description của component ghi một dòng dùng khi nào và một dòng không dùng khi nào
  - Component nền chỉ để dựng component khác thường đặt tên bắt đầu bằng dấu chấm; cách ẩn này chưa chắc còn ổn định
  > Component nào của bạn chưa ai hiểu nếu chỉ đọc tên?
- Ví dụ: có (Button, Input/Text, Card/Booking)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: TYPOGRAPHIC. Bên trái cây tên component, bên phải một ô Description hai dòng.

---

### COMPARE · Starter và Pro
- Kicker: Gói Figma
- Title: Starter làm\n*được gì*
- On-slide:
  - Thực hành trên Starter: variables và component trong một file
  - Thực hành trên Starter: kiểm tra bằng FigmaLint hoặc bằng tay
  - Demo trên Pro: publish library
  - Demo trên Pro: Dev Mode hiện code syntax
- Speaker notes:
  > Lớp mình có bạn dùng Starter, nên phần thực hành được thiết kế để chạy trên Starter.
  - Variables và component dựng trong cùng một file
  - Check designs của Figma chỉ có ở gói Organization trở lên
  - Thay vào đó, bạn dùng plugin FigmaLint hoặc chọn từng frame và xem giá trị nào chưa gắn variable
  - Publish library và Dev Mode được demo trên tài khoản Pro
  - Thông tin gói thay đổi theo thời gian, nên trang giá của Figma là nơi kiểm tra cuối cùng
  > Tài khoản bạn đang dùng gói nào?
- Ví dụ: Không cần. Đây là thông tin gói.
- Câu hỏi hay gặp: Starter publish được library không? Chưa xác nhận, nên hôm nay mình không dựa vào tính năng này.
- 🎨 Visual hint: TYPOGRAPHIC. Hai cột Starter và Pro.

---

### MILESTONE · Quick check
- Kicker: Ôn nhanh
- Title: Quick check
- On-slide: Xem còn nhớ gì từ phần Atomic Design và Setup in Figma
- Speaker notes:
  > Mình dừng một chút để xem còn nhớ gì. Quiz không chấm điểm, chọn sai cũng không sao.
  - Mỗi người gõ đáp án vào chat
- Ví dụ: Không cần. Slide mở quiz.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Nền tím, line-art hai người trò chuyện, theo khuôn quick check.

---

### NUMBERED · Quick check 1
- Kicker: Quick check
- Title: Câu hỏi 1
- On-slide:
  - Bạn muốn đổi màu thương hiệu từ xanh sang tím mà không sửa từng component. Cách dựng nào giúp được?
  - A. Component dùng thẳng mã #2F6FED
  - B. Component dùng variable primitive blue/500
  - C. Component dùng variable semantic, alias tới primitive
  - D. Dựng mỗi màu thành một variant riêng
  - E. Detach instance rồi đổi màu từng cái
  - Hiện sau một click: Đáp án C. Đổi chỗ alias trỏ tới là mọi component đổi theo
- Speaker notes:
  > Bạn muốn đổi màu thương hiệu từ xanh sang tím mà không sửa từng component. Cách dựng nào giúp được?
  - Đáp án đúng là C
  - C đúng vì component chỉ biết tên theo vai trò, còn giá trị đổi ở một chỗ
- Ví dụ: Không cần. Câu hỏi ôn lại phần đã dạy.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Năm đáp án dạng hàng, khung đáp án hiện sau một click.

---

### SECTION DIVIDER · Figma and code
- Num: 04
- Kicker: Chuyển phần
- Title: Figma\n*and code*
- Sub: Hai bản của cùng một hệ thống
- Speaker notes:
  > Bạn dựng xong design system trên Figma. Developer có dùng đúng cái đó không?
  - Câu trả lời ngắn là không hẳn, vì developer có một bản riêng trong code
- Ví dụ: Không cần. Slide chuyển phần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Typographic

---

### IMAGE · Một nút, ba nơi
- Kicker: Ví dụ thật
- Title: Một nút,\n*ba nơi*
- On-slide: Figma libraries, trang usage và tab Code của Carbon
- Speaker notes:
  > Đây là nút Button của Carbon, design system của IBM, ở ba nơi.
  - Trên Figma kit, nút là một component set có variants cho kiểu và kích thước
  - Trong code, nút là một component React nhận props
  - Trang usage giải thích khi nào dùng nút primary, secondary hay ghost
  - Ba nơi này do các nhóm khác nhau giữ, và chúng phải khớp nhau
  - Sửa nút trên Figma không làm nút trong code đổi theo
  > Nếu team của bạn đổi bo góc nút trên Figma, ai sẽ đổi nó trong code?
- Ví dụ: có (Carbon: trang thư viện Figma, trang usage và tab Code của Button)
- Câu hỏi hay gặp: Team không có developer thì sao? Khi làm AI prototype, AI sẽ là người viết code, nên câu hỏi giữ hai bên khớp nhau vẫn còn nguyên.
- 🎨 Visual hint: REAL. Ba ảnh chụp trong `../assets/`: carbon-figma-kit.png, carbon-usage.png, carbon-code.png.

---

### DIAGRAM · Figma và code đối chiếu
- Kicker: So sánh
- Title: Figma và code\n*đối chiếu*
- On-slide:
  - Variant, property ↔ prop
  - Variable ↔ token, CSS variable
  - Mode ↔ theme
  - Auto layout ↔ flexbox
- Speaker notes:
  > Nhiều khái niệm trên Figma có một khái niệm gần giống trong code.
  - Component trên Figma tương ứng với component trong thư viện code của developer
  - Variant và component property tương ứng với prop: size bằng md, state bằng disabled
  - Variable tương ứng với design token hay CSS variable
  - Mode tương ứng với theme, ví dụ light và dark
  - Auto layout gần với flexbox, nên dùng auto layout giúp developer dựng lại dễ hơn
  - Bảng này để hiểu khái niệm, không phải ánh xạ chính xác một đổi một
  - Nhiều team xem code là sản phẩm thật, vì người dùng chạm vào code chứ không chạm vào Figma
  > Trong file của bạn, property nào đã có tên giống một prop trong code?
- Ví dụ: có (size bằng md, state bằng disabled của nút)
- Câu hỏi hay gặp: Có cần biết code để làm design system không? Không. Chỉ cần biết hai bên có tên tương ứng và đặt tên sao cho developer đọc là hiểu.
- 🎨 Visual hint: SCHEMATIC. Hai cột Figma và Code, bốn hàng nối bằng mũi tên hai chiều.

---

### NUMBERED · Năm chỗ không khớp
- Kicker: Chỗ lệch
- Title: Năm chỗ\n*không khớp*
- On-slide:
  - Trạng thái: hover, focus, disabled
  - Co giãn theo màn hình
  - Accessibility: focus, vai trò, phím tắt
  - Logic: bấm xong, đang tải, nhập sai
  - Nội dung thật: chữ dài, chữ có dấu
- Speaker notes:
  > Đây là năm chỗ developer hay phải hỏi lại designer, vì trên frame không có.
  - Trạng thái: trên Figma, hover hay disabled thường chỉ là variant để xem, còn trong code đó là trạng thái thật
  - Co giãn: frame có kích thước cố định, còn code co giãn theo màn hình, nên cần biết phần tử giãn ra, xuống dòng hay bị cắt
  - Accessibility: thứ tự focus, vai trò của phần tử và phím tắt không nhìn thấy trên frame
  - Logic: bấm Đặt lịch xong thì hiện gì, đang tải thì hiện gì, chọn giờ đã hết thì báo thế nào
  - Nội dung thật: tên dịch vụ dài bốn mươi ký tự, chữ tiếng Việt có dấu cao hơn chữ không dấu
  - Năm chỗ này là danh sách những thứ bạn cần vẽ thêm hoặc ghi chú thêm cạnh component
  > Trong năm chỗ này, file của bạn đang thiếu chỗ nào nhiều nhất?
- Ví dụ: bản nháp (màn hình Chọn giờ: giờ đã hết, đang tải, tên dịch vụ dài)
- Câu hỏi hay gặp: Có cần vẽ tất cả trạng thái không? Vẽ những trạng thái người dùng thật sự gặp. Nút cần disabled nếu có lúc chưa bấm được; ô nhập cần error nếu có validate.
- 🎨 Visual hint: TYPOGRAPHIC. Năm hàng đánh số, mỗi hàng một chỗ lệch.

---

### COMPARE · Trạng thái của một nút
- Kicker: Trạng thái
- Title: Trạng thái\n*của một nút*
- On-slide:
  - Figma: mỗi trạng thái là một variant để xem
  - Code: trạng thái đổi theo hành vi thật
  - Cần vẽ: default, hover, focus, disabled
  - Thêm khi có: error, loading
- Speaker notes:
  > Màn hình Chọn giờ, người dùng chưa chọn giờ nào. Nút Đặt lịch trông thế nào?
  - Nếu frame chỉ có nút default, developer phải tự đoán nút disabled
  - Trên Figma, trạng thái là variant để xem, còn trong code nó đổi theo thao tác của người dùng
  - Focus giúp người dùng bàn phím biết mình đang ở đâu
  - Loading xuất hiện khi bấm Đặt lịch và hệ thống đang xử lý
  - AI dựng prototype cũng phải đoán những trạng thái bạn không vẽ
  > Nút chính của bạn đang thiếu trạng thái nào?
- Ví dụ: bản nháp (nút Đặt lịch khi chưa chọn giờ)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SCHEMATIC. Một hàng sáu nút theo sáu trạng thái, bốn trạng thái đầu đậm hơn.

---

### NUMBERED · Các cầu nối
- Kicker: Cầu nối
- Title: Các cầu nối\n*giữa hai bên*
- On-slide:
  - Design tokens dạng JSON, chuẩn DTCG
  - Code syntax của variable
  - Dev Mode
  - Code Connect
- Speaker notes:
  > Có vài công cụ giúp hai bên khớp nhau hơn. Hôm nay mình chỉ cần biết chúng làm gì.
  - Design tokens theo chuẩn DTCG: nhóm cộng đồng của W3C ra bản ổn định đầu tiên ngày 28/10/2025, để công cụ nào cũng đọc được tokens dạng JSON; đây chưa phải chuẩn chính thức của W3C
  - Code syntax: đặt thêm tên dùng trong code cho mỗi variable, để developer thấy --color-action-primary thay vì tên trong Figma
  - Dev Mode: chế độ xem cho developer, có thông số và đoạn code, có ở gói Professional trở lên
  - Code Connect: nối component trên Figma với component thật trong code; gói dùng được còn mâu thuẫn giữa các trang của Figma
  - Phần demo dùng tài khoản Pro, vì một số bạn đang dùng gói Starter
  > Bạn không cần cài những thứ này hôm nay, nhưng cần đặt tên sao cho chúng dùng được sau này.
- Ví dụ: có (demo Dev Mode hiện code syntax của một variable)
- Câu hỏi hay gặp: Gói Starter có Dev Mode không? Bảng gói của Figma không đánh dấu Starter, nên coi như không có cho đến khi thử được.
- 🎨 Visual hint: TYPOGRAPHIC. Bốn hàng, mỗi hàng một cầu nối và một dòng giải thích ngắn.

---

### NUMBERED · Designer làm gì
- Kicker: Cách làm
- Title: Designer làm gì\n*để ít lệch*
- On-slide:
  - Đặt tên property giống tên prop
  - Vẽ đủ trạng thái
  - Dùng variable, không gõ tay
  - Một dòng mô tả cạnh component
- Speaker notes:
  > Bốn việc này không cần biết code, và làm được ngay hôm nay.
  - Đặt tên property giống tên prop: size với sm, md, lg, thay vì Size với Small, Big; nếu team có code rồi thì hỏi developer tên prop trước
  - Vẽ đủ trạng thái: default, hover, focus, disabled, thêm error và loading nếu cần
  - Dùng variable cho màu và khoảng cách, để đổi một chỗ là cả hệ thống đổi theo
  - Mỗi component có một dòng mô tả: dùng khi nào, không dùng khi nào, hành vi đặc biệt như "chỉ một nút primary trên mỗi màn hình"
  - Bốn việc này cũng là bốn mục trong checklist của phần thực hành
  > Việc nào trong bốn việc này file của bạn chưa làm?
- Ví dụ: có (property Size với Small, Big đổi thành size với sm, md, lg)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: TYPOGRAPHIC. Bốn hàng đánh số.

---

### SECTION DIVIDER · System for AI
- Num: 05
- Kicker: Chuyển phần
- Title: System\n*for AI*
- Sub: AI đọc file của bạn theo tên
- Speaker notes:
  > Buổi sau bạn dựng prototype cùng AI. Phần này giải thích vì sao design system hôm nay quyết định chất lượng của buổi đó.
  - AI không nhìn file như người, mà đọc tên variable, tên component và property
- Ví dụ: Không cần. Slide chuyển phần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Typographic

---

### STATEMENT · AI tự chọn giá trị
- Kicker: Vì sao lệch
- Title: Không có danh sách,\n*AI tự chọn giá trị*
- Lead: Mỗi prompt mới bắt đầu lại từ đầu
- Speaker notes:
  > Một case study ghi lại chuyện màu link lệch giữa hai component do AI dựng: một bên #2563EB, một bên #1D4ED8.
  - Lỗi chỉ hết khi AI được yêu cầu dùng var(--color-link) ở mọi nơi
  - AI không cố ý làm sai; nó không có danh sách giá trị nên mỗi lần chọn một giá trị trông đúng
  - Đây chính là nút Tiếp tục ba kiểu ở đầu buổi, chỉ là xảy ra nhanh hơn
  - Khi file có một bộ variables đặt tên rõ, AI chọn trong danh sách đó thay vì tự chế
  - Bằng chứng hiện mới là chia sẻ của người làm nghề, chưa có nghiên cứu đo lường
  > Lỗi bạn tự làm khi vẽ tay, AI cũng làm, chỉ là nhanh hơn.
- Ví dụ: có (màu link #2563EB và #1D4ED8, clearly.design, chưa mở trang gốc)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Typographic

---

### DIAGRAM · AI đọc gì từ Figma
- Kicker: Cơ chế
- Title: AI đọc gì\n*từ Figma*
- On-slide:
  - Variables và code syntax
  - Tên component và property
  - Annotation về accessibility, tương tác
  - Code thật, nếu có Code Connect
- Speaker notes:
  > MCP giống một cái USB, cắm giữa file design và công cụ AI để AI đọc được file của bạn.
  - Theo blog của Figma, AI nhận được variables và styles đang dùng trong frame, kể cả code syntax
  - AI nhận tên component và property của các instance, nên tên Button với state bằng disabled có nghĩa, còn Frame 12 thì không
  - Annotation về accessibility, tương tác và nội dung cũng được gửi đi
  - Có Code Connect thì AI thấy đoạn code thật của component; không có thì AI chỉ biết style và tự viết code
  - Figma chưa nói rõ AI có đọc auto layout và mô tả component không, nhưng người làm nghề vẫn khuyên làm đủ
  - Công cụ AI dựng giao diện ngay trong Figma cũng cần library được đóng gói thành kit mới dùng đủ components, và kit cần gói trả phí
  > Nếu AI chỉ đọc được tên, tên trong file của bạn đang nói gì với nó?
- Ví dụ: có (Button với state bằng disabled so với Frame 12)
- Câu hỏi hay gặp: Gói Starter có dùng MCP được không? Chưa xác nhận; buổi AI Prototype sẽ kiểm tra theo công cụ học viên chọn.
- 🎨 Visual hint: SCHEMATIC. File Figma bên trái, công cụ AI bên phải, một đầu nối USB ở giữa; bốn nhãn chạy qua đầu nối.

---

### COMPARE · File lộn xộn và file đọc được
- Kicker: So sánh
- Title: Lộn xộn và\n*đọc được*
- On-slide:
  - Layer: Frame 12, so với card
  - Màu: #2F6FED gõ tay, so với color/action/primary
  - Nút: instance bị detach, so với instance
  - Property: Size=Big, so với size=lg
- Speaker notes:
  > Hai file trông giống hệt nhau trên màn hình. AI nhận được hai thứ rất khác nhau.
  - Ở file lộn xộn, AI thấy một Frame 12 và một mã màu, nên không biết đó là gì và dùng vào đâu
  - Ở file đọc được, AI thấy một card, một màu hành động chính và một Button
  - Instance bị detach chỉ còn là một nhóm layer, không còn tên component và property
  - AI chép lại những gì nó nhận được, kể cả phần lộn xộn
  > File của bạn đang gần cột nào hơn?
- Ví dụ: bản nháp (Frame 12 so với card)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: COMPARE. Hai cột, cột trái màu cam nhạt, cột phải màu tím nhạt.

---

### NUMBERED · Checklist file AI đọc được
- Kicker: Checklist
- Title: Checklist\n*file AI đọc được*
- On-slide:
  - Màu và khoảng cách lấy từ variables
  - Variable đặt tên theo vai trò
  - Instance không bị detach
  - Tên component và property có nghĩa
  - Đủ trạng thái và một dòng mô tả
  - Layer có tên theo vai trò
  - Một template dựng từ components
- Speaker notes:
  > Bảy mục này là checklist của phần thực hành.
  - Màu và khoảng cách lấy từ variables, không còn giá trị gõ tay
  - Variable semantic đặt theo vai trò, như color/action/primary, vì blue-500 không nói cho AI biết dùng nó vào đâu
  - Phần tử lặp lại là instance, không bị detach, vì instance bị detach chỉ còn là một nhóm layer
  - Tên component và property giống tên sẽ dùng trong code
  - Đủ trạng thái và một dòng mô tả cho mỗi component
  - Layer có tên theo vai trò như card, title, cta, không phải Frame 123
  - Có một template dựng hoàn toàn từ components
  - **File lộn xộn thì AI chép lại y nguyên vào prototype**
  > Nếu chấm file của bạn bây giờ, bạn đạt mấy mục trên bảy?
- Ví dụ: Không cần. Checklist rút từ slide Designer làm gì và AI đọc gì, học viên áp dụng ngay ở phần thực hành.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: TYPOGRAPHIC. Bảy hàng đánh số, dạng checklist.

---

### NUMBERED · Bản chữ của design system
- Kicker: Mang sang buổi sau
- Title: Bản chữ của\n*design system*
- On-slide:
  - Danh sách token: tên, giá trị, vai trò
  - Component inventory: variants, trạng thái, khi nào dùng
  - Vài quy tắc dùng
  - Quy tắc accessibility
- Speaker notes:
  > Công cụ AI coding đọc chữ tốt hơn đoán từ hình, nên mình viết design system ra thành chữ.
  - Danh sách token: mỗi dòng gồm tên, giá trị và vai trò, ví dụ color/action/primary bằng #2F6FED, dùng cho nút chính và link
  - Component inventory: mỗi component một dòng gồm variants, trạng thái, dùng khi nào và không dùng khi nào
  - Vài quy tắc dùng, ví dụ mỗi màn hình chỉ một nút primary
  - Quy tắc accessibility: cặp màu đạt tương phản, focus state và kích thước vùng chạm tối thiểu
  - Đây là homework hôm nay, và là đầu vào cho thư mục design-system của buổi AI Prototype
  > Viết được một dòng cho mỗi component nghĩa là bạn hiểu component đó dùng để làm gì.
- Ví dụ: bản nháp (token color/action/primary, quy tắc một nút primary mỗi màn hình)
- Câu hỏi hay gặp: Viết bằng tiếng Việt hay tiếng Anh? Tên token và component giữ tiếng Anh như trong file; phần giải thích viết ngôn ngữ nào cũng được.
- 🎨 Visual hint: TYPOGRAPHIC. Bốn hàng đánh số, bên phải một khối nhỏ dạng file markdown với ba dòng mẫu.

---

### MILESTONE · Quick check cuối buổi
- Kicker: Ôn nhanh
- Title: Quick check
- On-slide: Một câu về file cho AI trước khi hỏi đáp
- Speaker notes:
  > Mình dừng một chút để xem còn nhớ gì. Quiz không chấm điểm, chọn sai cũng không sao.
  - Mỗi người gõ đáp án vào chat
- Ví dụ: Không cần. Slide mở quiz.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Nền tím, line-art hai người trò chuyện, theo khuôn quick check.

---

### NUMBERED · Quick check 2
- Kicker: Quick check
- Title: Câu hỏi 2
- On-slide:
  - Bạn sắp đưa file Figma cho công cụ AI. Việc nào giúp AI đọc đúng file? (chọn tất cả đáp án đúng)
  - A. Đặt tên variable theo vai trò
  - B. Giữ phần tử dùng nhiều lần là instance
  - C. Detach instance để chỉnh cho đẹp
  - D. Đặt property state với giá trị rõ nghĩa
  - E. Gõ tay mã màu để AI đọc cho chính xác
  - Hiện sau một click: Đáp án A, B, D. AI đọc theo tên variable, component và property
- Speaker notes:
  > Bạn sắp đưa file Figma cho công cụ AI. Việc nào giúp AI đọc đúng file? (chọn tất cả đáp án đúng)
  - Đáp án đúng là A, B, D
  - Câu này có nhiều đáp án đúng; C làm mất tên component, E làm mất tên variable
- Ví dụ: Không cần. Câu hỏi ôn lại phần đã dạy.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Năm đáp án dạng hàng, khung đáp án hiện sau một click.

---

### Q&A · Hỏi đáp
- Kicker: Bạn muốn hỏi về
- Title: Q&A
- On-slide:
  - Nội dung hôm nay
  - Hướng đi nghề nghiệp của design
  - Khoá học
- Speaker notes:
  > Trước khi giao homework, bạn còn câu hỏi nào về hôm nay không?
  - Câu hỏi hay gặp nhất ở buổi này là có nên tách library riêng không; với dự án cá nhân và gói Starter, một file là đủ
  - Câu hỏi thứ hai là khi nào nên dùng mode; khi có hơn một theme hoặc hơn một kích thước màn hình cần giá trị khác nhau
- Ví dụ: Không cần. Slide hỏi đáp.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SPLIT. Panel trái vàng với chữ Q&A, panel phải ba thẻ cố định.

---

### END · Cảm ơn
- Kicker: Hết phần lý thuyết
- Title: *Cảm ơn*
- Sign: Winnie Nguyen
- Speaker notes:
  > Phần lý thuyết dừng ở đây, giờ mình làm trên file của bạn.
  - Buổi sau mình đưa design system này cho AI và dựng prototype từ nó
- Ví dụ: Không cần. Slide kết.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: End layout, paper-deeper background.

---

### SECTION DIVIDER · Build
- Num: 06
- Kicker: Chuyển phần
- Title: Build\n*your system*
- Sub: Dựng hệ thống trên file của bạn
- Speaker notes:
  > Giờ bạn dựng design system trên file của mình.
  - Ba bước: tách màn hình, dựng theo nhánh, rồi dựng template và kiểm tra
- Ví dụ: Không cần. Slide chuyển phần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Typographic

---

### MILESTONE · Tách màn hình
- Kicker: Activity
- Num: 5 min
- Title: Tách\n*màn hình*
- Prompt: Đánh dấu template, organisms, molecules, atoms và tokens trên một màn hình của bạn. Chọn ba đến năm component sẽ dựng.
- On-slide: nothing else
- Speaker notes:
  > Chọn một màn hình và đánh dấu trực tiếp lên canvas, từ khung lớn xuống phần tử nhỏ nhất.
  - Template gồm những khu vực nào, mỗi khu vực độc lập là một organism
  - Bên trong organism, phần tử nào lặp lại là molecule hoặc atom
  - Đếm xem cùng một vai trò, ví dụ màu nút chính, đang có bao nhiêu giá trị khác nhau
  - Kết quả là danh sách ba đến năm component, ưu tiên phần tử xuất hiện trên nhiều màn hình nhất
  - Mỗi phần được xếp theo chức năng, không theo kích thước
  > Phần tử nào xuất hiện trên nhiều màn hình nhất của bạn?
- Ví dụ: Không cần. Đây là phần làm việc trên file của học viên.
- Câu hỏi hay gặp: Không chắc là molecule hay organism thì sao? Chọn một bên và ghi lại, quan trọng là đặt tên nhất quán.
- 🎨 Visual hint: Milestone layout, nền trắng vì ba slide activity đứng liền nhau.

---

### MILESTONE · Dựng theo nhánh
- Kicker: Activity
- Num: 25 min
- Title: Dựng\n*theo nhánh*
- Prompt: Nhánh A tạo variables và ba component. Nhánh B sắp lại page, đổi tên, thêm trạng thái và sửa giá trị gõ tay.
- On-slide: nothing else
- Speaker notes:
  > Hai nhánh dùng chung checklist bảy mục, chỉ khác điểm xuất phát.
  - Nhánh A dành cho file chưa có variables hoặc component: tạo ba page, tạo hai collection primitive và semantic, rồi dựng ba component dùng variables semantic, có variant cho trạng thái và có mô tả
  - Nhánh B dành cho file đã có: sắp lại page, đổi tên variable theo vai trò, đổi tên property giống prop, thêm trạng thái còn thiếu và mô tả
  - Nhánh B chạy FigmaLint hoặc kiểm tra bằng tay để sửa giá trị gõ tay và instance bị detach
  - Ai dùng file mẫu thì file mẫu có sẵn bảy lỗi để sửa theo nhánh B
  - Chậm thì rút còn hai component, nhưng mỗi component phải đạt checklist
  > Bạn đang ở nhánh nào, và component đầu tiên bạn dựng là gì?
- Ví dụ: Không cần. Đây là phần làm việc trên file của học viên.
- Câu hỏi hay gặp: Đổi tên variable có làm hỏng layer đang dùng nó không? Không, layer vẫn gắn với variable đó, chỉ tên đổi.
- 🎨 Visual hint: Milestone layout, nền trắng vì ba slide activity đứng liền nhau.

---

### MILESTONE · Template và kiểm tra
- Kicker: Activity
- Num: 10 min
- Title: Template\n*và kiểm tra*
- Prompt: Dựng template của một màn hình chỉ bằng component vừa làm, đặt nội dung thật vào, rồi rà checklist bảy mục.
- On-slide: nothing else
- Speaker notes:
  > Template là bài test của những gì bạn vừa dựng.
  - Dựng template của một màn hình chỉ bằng các component vừa làm
  - Đặt nội dung thật vào để thành page, ví dụ tên dịch vụ dài và giờ đã hết
  - Page trông không ổn thì sửa ở component, không sửa ở page
  - Rà lại checklist bảy mục trước khi kết thúc
  - Template này là thứ buổi AI Prototype dùng, nên phần này không cắt
  > Khi đặt nội dung thật vào, component nào bị vỡ đầu tiên?
- Ví dụ: Không cần. Đây là phần làm việc trên file của học viên.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Milestone layout, nền trắng vì ba slide activity đứng liền nhau.

---

### PRACTICE · Bản chữ của hệ thống
- Kicker: Practice
- Title: Bản chữ\n*của hệ thống*
- On-slide:
  - Hoàn thiện hệ thống
  - Đủ trạng thái cho mọi component
  - Một dòng mô tả cho mỗi component
  - Thêm template thứ hai nếu cần
  - Rà lại checklist bảy mục
  - Viết thành chữ
  - tokens.md
  - component-inventory.md
  - Quy tắc dùng và accessibility
  - Đặt trong thư mục design-system
- Speaker notes:
  > Homework hôm nay là viết design system của bạn ra thành chữ để mang sang buổi AI Prototype.
  - tokens.md có mỗi dòng một variable semantic, gồm tên, giá trị và vai trò
  - component-inventory.md có mỗi component một dòng, gồm tên, variants, trạng thái, khi nào dùng và khi nào không dùng
  - Cuối component-inventory.md ghi ba đến năm quy tắc dùng và quy tắc accessibility
  - File Figma cần đủ trạng thái cho mọi component đã dựng, thêm template thứ hai nếu luồng có hơn một kiểu màn hình
  - Hai file đặt trong thư mục design-system của project; chưa có thư mục thì tạo trước
  > Component nào bạn thấy khó viết một dòng mô tả nhất?
- Ví dụ: Không cần. Slide giao bài tập.
- Câu hỏi hay gặp: Chưa có project folder thì sao? Tạo một thư mục design-system bất kỳ; buổi AI Prototype sẽ chuyển nó vào project.
- 🎨 Visual hint: TWO CARDS. Card 1 "Hoàn thiện hệ thống" (bốn bullet), card 2 "Viết thành chữ" (bốn bullet); mỗi card có icon outline.
