---
title: "Design System"
lesson_file: "design-system-lesson.md"
level: "Intermediate"
slide_count: 30
duration: "90 min"
status: draft
built_deck: ""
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

**Slide structure:** 30 slide. Thứ tự: COVER, AGENDA, năm phần (mỗi phần mở bằng SECTION DIVIDER), Q&A, PRACTICE, END. Phần 01 đến 04 là lý thuyết. Phần 05 là thực hành, gồm một slide cấu trúc file và ba MILESTONE; mọi activity dồn về phần này ở cuối deck. Deck cũ `slides/Design System.html` (16 slide, tiếng Anh) theo cấu trúc trước khi viết lại và cần dựng lại.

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
- Right panel photo: Ảnh thật, bàn làm việc với nhiều mẫu thẻ UI in ra xếp thành hàng ngay ngắn, ánh sáng tự nhiên, cảm giác có trật tự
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
  - Figma and code
  - 04
  - System for AI
  - 05
  - Build your system
- Speaker notes:
  > Năm phần, bốn phần đầu là lý thuyết và phần cuối là làm.
  - Phần một bắt đầu từ một lỗi nhỏ ai cũng từng gặp: cùng một nút nhưng mỗi màn hình một kiểu
  - Phần hai là Atomic Design, cách tách giao diện thành các phần lắp ghép được
  - Phần ba so design system trên Figma với bản developer dùng trong code
  - Phần bốn nói AI đọc gì từ file Figma, và vì sao file có hệ thống thì AI làm tốt hơn
  - Phần năm là bốn mươi phút dựng trên file của bạn, theo một checklist rút ra từ phần bốn
  > Checklist của phần thực hành chính là checklist để AI đọc được file của bạn.
- Ví dụ: Không cần. Slide agenda.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: TYPOGRAPHIC. Năm dòng số lớn, số tím nghiêng, tên phần màu ink.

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
- Ví dụ: Không cần. Slide nhấn một ý của slide trước, ví dụ nằm ở slide 07 và 08.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Typographic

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
- Ví dụ: Không cần. Ví dụ cho từng lỗi nằm trong bullet và trong slide 07, 08.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: TYPOGRAPHIC. Bốn hàng đánh số, mỗi hàng một lỗi.

---

### SECTION DIVIDER · Figma and code
- Num: 03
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
- On-slide: Carbon Button trên Figma kit, trang usage và package React
- Speaker notes:
  > Đây là nút Button của Carbon, design system của IBM, ở ba nơi.
  - Trên Figma kit, nút là một component set có variants cho kiểu và kích thước
  - Trong code, nút là một component React nhận props
  - Trang usage giải thích khi nào dùng nút primary, secondary hay ghost
  - Ba nơi này do các nhóm khác nhau giữ, và chúng phải khớp nhau
  - Sửa nút trên Figma không làm nút trong code đổi theo
  > Nếu team của bạn đổi bo góc nút trên Figma, ai sẽ đổi nó trong code?
- Ví dụ: có (Carbon Button, Figma kit, trang usage, package @carbon/react)
- Câu hỏi hay gặp: Team không có developer thì sao? Khi làm AI prototype, AI sẽ là người viết code, nên câu hỏi giữ hai bên khớp nhau vẫn còn nguyên.
- 🎨 Visual hint: REAL. Ba ảnh chụp màn hình xếp ngang: component Button trong Figma kit Carbon, trang usage của Button, trang npm @carbon/react. `[to confirm]` Chụp ảnh trước buổi.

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
- 🎨 Visual hint: SCHEMATIC. Hai cột Figma và Code, bốn hàng nối bằng mũi tên hai chiều. `[to confirm]` Sơ đồ chưa dựng, lưu ở assets/diagrams.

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
- Num: 04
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
- 🎨 Visual hint: SCHEMATIC. File Figma bên trái, công cụ AI bên phải, một đầu nối USB ở giữa; bốn nhãn chạy qua đầu nối. `[to confirm]` Sơ đồ chưa dựng.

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
- Ví dụ: Không cần. Checklist rút từ slide 17 và 20, học viên áp dụng ngay ở phần thực hành.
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

### SECTION DIVIDER · Build
- Num: 05
- Kicker: Chuyển phần
- Title: Build\n*your system*
- Sub: Bốn mươi phút trên file của bạn
- Speaker notes:
  > Giờ bạn dựng design system trên file của mình.
  - Ba bước: tách màn hình, dựng theo nhánh, rồi dựng template và kiểm tra
- Ví dụ: Không cần. Slide chuyển phần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Typographic

---

### DIAGRAM · Cấu trúc file đích
- Kicker: Cấu trúc
- Title: Cấu trúc\n*file đích*
- On-slide:
  - Cover, Foundations, Components, Templates, Pages
  - Hai collection: primitive và semantic
  - Component chỉ dùng variable semantic
- Speaker notes:
  > File của bạn sau buổi này nên có năm page, mỗi page một việc.
  - Cover có tên dự án, ngày cập nhật và gói Figma đang dùng
  - Foundations chứa bảng variables hiện thành mẫu màu và khoảng cách, cùng text styles
  - Components có mỗi component set một section, mô tả nằm bên cạnh
  - Templates và Pages là nơi kiểm tra hệ thống
  - Variables chia hai collection: primitive đặt tên theo giá trị như blue/500, semantic đặt theo vai trò như color/action/primary và alias tới primitive
  - Tất cả nằm trong một file, không tách library riêng, vì gói Starter chưa chắc publish được library
  - Check designs của Figma chỉ có ở gói Organization trở lên, nên hôm nay mình kiểm tra bằng plugin FigmaLint hoặc bằng tay
  > File của bạn đang thiếu page nào trong năm page này?
- Ví dụ: có (blue/500 và color/action/primary)
- Câu hỏi hay gặp: Có cần mode không? Không bắt buộc hôm nay, vì số mode cho gói Starter chưa xác nhận.
- 🎨 Visual hint: SCHEMATIC. Cây file với năm page; bên cạnh, hai collection nối bằng mũi tên alias. `[to confirm]` Sơ đồ chưa dựng.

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
- 🎨 Visual hint: Milestone layout, sienna background.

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
- 🎨 Visual hint: Milestone layout, sienna background.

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
- 🎨 Visual hint: Milestone layout, sienna background.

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

### PRACTICE · Bản chữ của hệ thống
- Kicker: Practice
- Title: Bản chữ\n*của hệ thống*
- On-slide:
  - Hoàn thiện hệ thống
  - Đủ trạng thái cho mọi component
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

---

### END · Cảm ơn
- Kicker: Hẹn gặp buổi sau
- Title: *Cảm ơn*
- Sign: Winnie Nguyen
- Speaker notes:
  > Buổi sau mình đưa design system này cho AI và dựng prototype từ nó.
  - Mang theo file Figma, template và hai file chữ trong thư mục design-system
- Ví dụ: Không cần. Slide kết.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: End layout, paper-deeper background.
