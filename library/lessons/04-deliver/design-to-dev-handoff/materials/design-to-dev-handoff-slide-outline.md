---
title: "Design-to-Dev Handoff"
lesson_file: "design-to-dev-handoff-lesson.md"
level: "Junior"
slide_count: 35
duration: "90 min"
status: draft
built_deck: "https://claude.ai/artifact/RDVTtDsH1evPDLwsngaXkL"
last_synced: 2026-11-27
---

## Session metadata

| Field | Value |
|---|---|
| Program | UX Class |
| Track / session | Lesson Deliver, 90 phút, học viên làm trên prototype của mình |
| Stage | Deliver |
| Prior session | Solution Validation & User Testing. Output: prototype đã test và ba vấn đề đã ghi nhận |
| Next session | Reflection & Next Steps |
| Running example | Màn hình danh sách của prototype học viên. Ví dụ chung: nút "Đặt lịch" với các state |

**Slide structure:** 35 slide. Thứ tự: COVER, AGENDA, ice breaker, bốn phần (mỗi phần mở bằng SECTION DIVIDER), Bridge (kiểm tra nhanh và cheat sheet), AI in Practice, phần thực hành (ba MILESTONE), Q&A, PRACTICE và END.

---

## Slides

### 01 · COVER · Design-to-Dev Handoff
- Year: 2026 · Winnie Nguyen
- Stage: Deliver
- Title: Design-to-Dev\n*Handoff*
- Subtitle: Gói handoff để người khác dựng được mà không phải đoán
- Author: Winnie Nguyen
- Credentials:
  - Senior Product Designer at NAB
  - Master of UX & Service Design
  - Product Design Instructor
- Right panel photo: `assets/cover.jpg`, khối 3D tím và trắng với biểu tượng công cụ thiết kế (nguồn trong `assets/SOURCES.md`)
- Speaker notes:
  > Hôm nay mình học cách đóng gói thiết kế để đội kỹ thuật dựng được mà không phải đoán.
  - Buổi này dành cho việc sau khi thiết kế đã xong, khi dev bắt đầu làm
  - Bạn sẽ làm trên prototype của mình, không làm trên file mẫu
  - Handoff không kết thúc khi gửi file, mà kết thúc khi bản build được audit lại
- Ví dụ: Không cần. Slide mở đầu.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Cover layout, fixed. White left panel with year line, stage label, title (accent on line 2) and subtitle. Right panel is the real photo with dark gradient overlay, name and three credential lines bottom-left.

---

### 02 · AGENDA · Nội dung buổi học
- Kicker: Agenda
- Title: Nội dung\n*buổi học*
- On-slide:
  - 01
  - Từ trông xong đến dựng được
  - 02
  - Annotate để không ai phải đoán
  - 03
  - Accessibility trước khi handoff
  - 04
  - Gói handoff cho AI
- Speaker notes:
  > Bốn phần lý thuyết, mỗi phần kết bằng một câu hỏi ngắn để bạn tự kiểm tra.
  - Sau bốn phần là phần thực hành trên prototype của bạn, khoảng ba mươi bảy phút
  - Phần cuối là ba câu hỏi nhanh và cheat sheet của buổi
  - Bạn có thể ghi lại mọi chỗ mình chưa chắc, phần đó sẽ thành homework
- Ví dụ: Không cần. Slide agenda.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: TYPOGRAPHIC. Agenda four lines, numbers in purple italic.

---

### 03 · STATEMENT · Ice breaker
- Kicker: Khởi động
- Title: Hai bản này,\n*dev sẽ đoán gì?*
- On-slide: Hai bản cùng một màn hình, một bản chỉ có hình, một bản có chú thích.
- Speaker notes:
  > Nhìn hai bản này và cho mình biết dev sẽ phải đoán gì ở bản đầu.
  - Không có câu trả lời đúng hay sai, chỉ có những chỗ bạn thấy thiếu
  - Các câu trả lời được ghi trên bảng và dùng lại ở phần 01
- Ví dụ: Không cần. Câu hỏi khởi động.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: STATEMENT, centred. Title with accent on line 2, lead line below.

---

### 04 · SECTION DIVIDER · Từ trông xong đến dựng được
- Num: 01
- Kicker: Chuyển phần
- Title: Từ trông xong\n*đến dựng được*
- Sub: Một file đẹp chưa chắc là một file dev dựng được.
- Speaker notes:
  > Phần này nói về khoảng cách giữa hai thứ đó.
  - Khoảng cách này thường không nằm ở độ đẹp, mà nằm ở những thông tin không có trên file
- Ví dụ: Không cần. Slide chuyển phần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Section divider, lavender background, large number 01.

---

### 05 · COMPARE · Trông xong và dựng được
- Kicker: So sánh
- Title: Trông xong và\n*dựng được*
- On-slide:
  - Trông xong: màu đẹp, bố cục gọn, hình ảnh sạch, người xem gật đầu
  - Dựng được: kích thước theo breakpoint, spacing, state, hành vi
  - Mỗi chỗ thiếu thông tin là một chỗ dev phải tự chọn, và có thể chọn lệch
- Speaker notes:
  > Một bản trông xong trả lời câu hỏi "có đẹp không". Một bản dựng được trả lời câu hỏi "dev có làm được không".
  - Bản đầu tiên thường đủ để người xem gật đầu, nhưng dev vẫn cần thêm ba nhóm thông tin
  - Mỗi chỗ thiếu thông tin là một chỗ dev phải tự chọn, và mỗi lần tự chọn là một chỗ có thể lệch
  > Ở prototype của bạn, có chỗ nào dev sẽ phải tự chọn không?
- Ví dụ: bản nháp (màn hình danh sách với ba cột ở màn hình rộng, dev không biết cột thứ ba đi đâu khi màn hình hẹp)
- Câu hỏi hay gặp: Thiết kế đẹp là đủ rồi, sao phải ghi thêm? Đẹp là điều kiện cần, dựng được mới là điều kiện đủ để sản phẩm ra đúng như thiết kế.
- 🎨 Visual hint: COMPARE, two columns, sage label for "Dựng được", sienna label for "Trông xong".

---

### 06 · NUMBERED · Dev cần gì từ một file?
- Kicker: Định nghĩa
- Title: Dev cần gì\n*từ file?*
- On-slide:
  - Kích thước theo breakpoint
  - Spacing giữa các phần tử
  - Mọi state của thành phần
  - Hành vi khi nội dung thay đổi
- Speaker notes:
  > Bốn nhóm thông tin này, nếu thiếu, dev sẽ phải đoán.
  - Breakpoint cho biết màn hình thay đổi ở đâu, không chỉ ghi "responsive"
  - Spacing là khoảng cách giữa các phần tử, cần đủ để dev đặt padding và gap
  - State gồm default, hover, focus, disabled, error, loading và empty
  - Hành vi là điều xảy ra khi nội dung dài hơn, ngắn hơn, hoặc không có dữ liệu
- Ví dụ: bản nháp (nút "Đặt lịch" có đủ state, nhưng không ai ghi rõ state loading làm nút đổi thế nào)
- Câu hỏi hay gặp: Có cần vẽ hết mọi state không? Không cần cho mọi thành phần. Vẽ các state có thể xảy ra với người dùng thật.
- 🎨 Visual hint: NUMBERED, four items in two columns.

---

### 07 · STATEMENT · Thiếu một state
- Kicker: Quan điểm
- Title: Thiếu một state,\n*dev phải đoán.*
- On-slide: Thiết kế không vẽ trạng thái đang tải, dev sẽ tự chọn cách hiển thị.
- Speaker notes:
  > Mỗi state thiếu là một quyết định mà dev phải đưa ra thay bạn.
  - Trạng thái đang tải và trạng thái rỗng là hai state hay bị bỏ sót nhất
  - Nếu chưa chắc về một state, ghi `[to confirm]` cạnh nó, để dev biết cần hỏi ai
- Ví dụ: bản nháp (danh sách lịch hẹn không có state rỗng, dev tự hiện một dòng chữ không có hướng dẫn)
- Câu hỏi hay gặp: Ghi `[to confirm]` có làm thiết kế trông chưa xong không? Không. Nó cho dev biết điều gì còn mở và ai sẽ trả lời.
- 🎨 Visual hint: STATEMENT, centred.

---

### 08 · DIAGRAM · Năm trạng thái của một màn hình
- Kicker: Ví dụ
- Title: Năm trạng thái\n*của một màn hình*
- On-slide:
  - Lý tưởng: dữ liệu đầy đủ, đúng như thiết kế
  - Trống: nói việc tiếp theo nên làm là gì
  - Đang tải: khung xám thay cho dữ liệu, không để trắng
  - Lỗi: nói rõ chuyện gì xảy ra, và chỉ một hành động
  - Một phần: tên dài, dữ liệu nhiều, nói rõ đang xem bao nhiêu
- Speaker notes:
  > Năm trạng thái này là một màn hình danh sách. Dev cần cả năm, không chỉ trạng thái lý tưởng.
  - Lý tưởng là trạng thái trên bản thiết kế, và thường là trạng thái duy nhất được vẽ
  - Các trạng thái còn lại mới là nơi dev hay phải đoán
  - Trống: ghi rõ việc tiếp theo, ví dụ tạo lịch hẹn đầu tiên
  - Đang tải: dùng khung xám, không để màn hình trắng. Lỗi: nói rõ chuyện gì xảy ra và chỉ đưa một hành động
  - Một phần: ghi quy tắc khi tên dài, và cho người dùng biết đang xem bao nhiêu trên tổng số
  > Màn hình nào trong prototype của bạn chưa có trạng thái lỗi hoặc trạng thái trống?
- Ví dụ: bản nháp (màn hình danh sách lịch hẹn với năm trạng thái, do mình dựng lại theo ý tưởng của một bài viết khác, không sao chép hình)
- Câu hỏi hay gặp: Có cần vẽ đủ năm trạng thái cho mọi màn hình không? Chỉ cần cho màn hình có dữ liệu động, như danh sách và bảng.
- 🎨 Visual hint: DIAGRAM SCHEMATIC. Five cards in one row, each with a line-art wireframe of one state.

---

### 09 · PHOTO · Thẻ sản phẩm qua năm trạng thái
- Kicker: Ví dụ thật
- Title: Thẻ sản phẩm\n*qua năm trạng thái*
- On-slide: Ảnh thẻ sản phẩm ở năm trạng thái: bình thường, giới hạn số, số lớn, tên dài và đang tải. Nguồn ghi ở dưới slide.
- Speaker notes:
  > Đây là một thẻ sản phẩm có năm trạng thái thật.
  - Số giới hạn và số lớn cho thấy dev cần biết nút sẽ hiển thị thế nào khi con số dài
  - Tên dài bị cắt bằng dấu “…”, là quy tắc hành vi mà dev không thể đoán nếu file không ghi
  > Thẻ nào trong prototype của bạn sẽ vỡ khi tên dài hơn hai dòng?
- Ví dụ: có (Elena Shabanova, Medium, dùng với sự cho phép của tác giả)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: REAL. Screenshot of a product card in five states, credit line at the bottom.

---

### 10 · SECTION DIVIDER · Annotate để không ai phải đoán
- Num: 02
- Kicker: Chuyển phần
- Title: Annotate để\n*không ai phải đoán*
- Sub: Ghi lại thứ dev cần, đúng chỗ nó xuất hiện.
- Speaker notes:
  > Phần này nói về cách ghi chú để thông tin đến đúng người, đúng lúc.
- Ví dụ: Không cần. Slide chuyển phần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Section divider, lavender background, large number 02.

---

### 11 · PROCESS · Thứ tự annotate
- Kicker: Cách làm
- Title: Thứ tự\n*annotate*
- On-slide:
  - Breakpoint: đặt khung cho mọi thứ còn lại
  - Spacing: khoảng cách ở từng breakpoint
  - State: gắn vào từng thành phần
  - Hành vi: điều gì xảy ra trong từng trường hợp
- Speaker notes:
  > Đi từ khung lớn vào trong: breakpoint trước, rồi đến khoảng cách, state và hành vi.
  - Breakpoint đặt khung cho mọi thứ còn lại, nên làm trước
  - Spacing thường phụ thuộc breakpoint, ví dụ khoảng cách hẹp hơn ở màn hình nhỏ
  - State và hành vi làm sau cùng, vì chúng gắn vào từng thành phần
- Ví dụ: bản nháp (màn hình danh sách: breakpoint hai, spacing trong thẻ, state của thẻ, hành vi khi tên dài)
- Câu hỏi hay gặp: Có bắt buộc theo thứ tự này không? Không bắt buộc, nhưng thứ tự này giúp bạn ít quên hơn.
- 🎨 Visual hint: PROCESS, four steps with the first marked active.

---

### 12 · PHOTO · Một frame Figma có annotation
- Kicker: Ví dụ thật
- Title: Một frame Figma\n*có annotation*
- On-slide: Ảnh frame Figma của một màn hình chi tiết, có sticky note cho từng khối. Nguồn ghi ở dưới slide.
- Speaker notes:
  > Đây là một frame Figma thật, có ghi chú nằm ngay cạnh từng khối.
  - Cách làm này giúp dev biết lý do của từng phần, không chỉ biết kích thước
  - Ghi chú cũng là chỗ để ghi những điều còn mở, như [to confirm]
  > Ghi chú nào trong frame này bạn sẽ viết khác đi?
- Ví dụ: có (Vaibhav Verma, Medium, dùng với sự cho phép của tác giả)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: REAL. Screenshot of an annotated Figma frame with sticky notes.

---

### 13 · FORMULA · Hành vi viết thế nào?
- Kicker: Cách viết
- Title: Hành vi viết\n*thế nào?*
- On-slide:
  - Khi nội dung dài hơn một dòng,
  - thì tiêu đề rút gọn và giữ nguyên chiều cao hàng.
  - Chưa chắc thì ghi [to confirm].
- Speaker notes:
  > Viết hành vi theo dạng "khi X thì Y", để dev biết điều gì xảy ra trong từng trường hợp.
  - Mỗi dòng chỉ có một điều kiện và một kết quả
  - Nếu hành vi có nhiều điều kiện, tách thành nhiều dòng
  > Hành vi nào trên màn hình của bạn bạn chưa viết theo dạng này?
- Ví dụ: bản nháp (tiêu đề thẻ dài: khi tên dài hơn một dòng, thì rút gọn và giữ chiều cao thẻ)
- Câu hỏi hay gặp: Có phải mô tả mọi trường hợp không? Chỉ những trường hợp có thể xảy ra với người dùng thật.
- 🎨 Visual hint: FORMULA, three rows escalating ink → ochre → sienna.

---

### 14 · DIAGRAM · Một chú thích đầy đủ
- Kicker: Ví dụ
- Title: Một chú thích\n*đầy đủ*
- On-slide: Màn hình đặt lịch với bốn chú thích. Breakpoint: từ 768 px chuyển thành hai cột. Spacing: padding trang 24 px, các dòng cách nhau 16 px. State của nút: default, đang gửi, đã đặt, lỗi. Hành vi: khi tên dài hơn một dòng thì rút gọn bằng “…”.
- Speaker notes:
  > Chú thích nào trên thẻ này bạn sẽ ghi đầu tiên?
  - Chú thích đặt ngay cạnh thành phần, không gom hết xuống cuối file
  - Mỗi chú thích có số, để dev đối chiếu với spec markdown
  - Chỗ chưa chắc ghi `[to confirm]` và tên người sẽ trả lời
- Ví dụ: bản nháp (màn hình đặt lịch với bốn chú thích, dùng làm mẫu cho phần thực hành)
- Câu hỏi hay gặp: Chú thích có làm file rối không? Đặt đúng chỗ thì không. Chú thích gom một chỗ mới làm file rối.
- 🎨 Visual hint: SCHEMATIC. A booking screen with four numbered callouts and four annotation cards.

---

### 15 · SECTION DIVIDER · Accessibility trước khi handoff
- Num: 03
- Kicker: Chuyển phần
- Title: Accessibility\n*trước khi handoff*
- Sub: Kiểm trên file trước, kiểm lại trên bản build sau.
- Speaker notes:
  > Phần này nói về ba mục cần kiểm, và vì sao phải kiểm hai lần.
- Ví dụ: Không cần. Slide chuyển phần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Section divider, lavender background, large number 03.

---

### 16 · COMPARE · Kiểm hai lần
- Kicker: So sánh
- Title: Kiểm hai lần,\n*cùng ba mục*
- On-slide:
  - Trên file: trước khi dev build, đo contrast và vùng chạm trên thiết kế, có lỗi thì sửa file
  - Trên bản build: sau khi dev build, kiểm bằng bàn phím và trình duyệt, có lỗi thì ghi vào iteration log
  - Dùng một checklist cho cả hai lần để so được kết quả
- Speaker notes:
  > Kiểm trên file để sửa khi còn rẻ, kiểm trên bản build để biết dev đã dựng đúng chưa.
  - Dùng cùng một checklist cho cả hai lần, để kết quả so sánh được
  - Lỗi phát hiện trên file thì sửa file, lỗi trên bản build thì ghi vào iteration log
- Ví dụ: bản nháp (nút "Đặt lịch" đạt contrast trên file nhưng khi build dev dùng màu khác và không đạt)
- Câu hỏi hay gặp: Kiểm hai lần có tốn thời gian không? Lần đầu mất thêm vài phút. Lần sau nhanh hơn vì đã có checklist.
- 🎨 Visual hint: COMPARE, two columns with neutral labels.

---

### 17 · NUMBERED · Ba mục cần kiểm
- Kicker: Checklist
- Title: Ba mục\n*cần kiểm*
- On-slide:
  - Contrast: chữ thường 4.5:1, chữ lớn và thành phần giao diện 3:1
  - Vùng chạm: tối thiểu 24 × 24 CSS px (WCAG 2.2, mức AA)
  - Thứ tự focus: đi theo thứ tự đọc, viền focus thấy rõ
- Speaker notes:
  > Ba mục này đủ để bắt được phần lớn lỗi accessibility trước khi handoff.
  - Contrast lấy theo WCAG 2.2, mục 1.4.3 cho chữ và 1.4.11 cho thành phần giao diện
  - Vùng chạm lấy theo WCAG 2.2, mục 2.5.8, mức AA, tối thiểu 24 × 24 CSS px [to confirm]
  - Nền tảng iOS và Android khuyến nghị vùng chạm lớn hơn, nhưng đó là hướng dẫn, không phải ngưỡng tuân thủ
  - Thứ tự focus theo WCAG 2.2, mục 2.4.3, và focus phải thấy rõ theo mục 2.4.7
- Ví dụ: bản nháp (chữ phụ xám nhạt trên nền trắng cho tỷ lệ dưới 4.5:1)
- Câu hỏi hay gặp: Có cần công cụ kiểm contrast không? Có, dùng công cụ để đo tỷ lệ, rồi ghi số vào checklist.
- 🎨 Visual hint: Three line-art feature cards: contrast, touch target, focus order.

---

### 18 · STATEMENT · Accessibility không phải bước cuối
- Kicker: Quan điểm
- Title: Accessibility không\n*phải bước cuối.*
- On-slide: Sửa một lỗi contrast trên file rẻ hơn nhiều so với sửa sau khi đã build.
- Speaker notes:
  > Nếu đợi đến khi build mới kiểm, bạn sẽ phải sửa cả code lẫn thiết kế.
  - Lỗi phát hiện trên file có thể sửa trong vài phút
  - Lỗi phát hiện sau build cần dev sửa lại và kiểm lại, nên tốn thời gian hơn nhiều
- Ví dụ: Không cần. Đây là quan điểm, không phải ví dụ cụ thể.
- Câu hỏi hay gặp: Khi nào thì bắt đầu kiểm? Ngay khi có màu và chữ, không cần đợi màn hình hoàn chỉnh.
- 🎨 Visual hint: STATEMENT, centred.

---

### 19 · SECTION DIVIDER · Gói handoff cho AI
- Num: 04
- Kicker: Chuyển phần
- Title: Gói handoff\n*cho AI*
- Sub: AI tool cũng là người nhận, và cần một gói rõ ràng như dev.
- Speaker notes:
  > Phần này nói về cách đóng gói hệ thống để AI tool dựng đúng, và vòng iterate sau đó.
- Ví dụ: Không cần. Slide chuyển phần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Section divider, lavender background, large number 04.

---

### 20 · COMPARE · Gói cho dev và gói cho AI
- Kicker: So sánh
- Title: Gói cho dev,\n*gói cho AI*
- On-slide:
  - Cho dev: file Figma, spec markdown, checklist accessibility, rules, UX audit khi có bản build
  - Cho AI tool: AGENTS.md, design system artifacts, prototype HTML, PRD cho màn hình đang làm, checklist đầu ra, iteration log
  - Cùng một mục đích: người nhận dựng đúng mà không phải đoán
- Speaker notes:
  > Hai gói này có cùng mục đích: người nhận dựng đúng mà không phải đoán.
  - Gói cho dev đi theo file và spec, còn gói cho AI đi theo rules và artifacts
  - Cả hai đều được audit sau khi có bản build
- Ví dụ: bản nháp (AI tool được đưa `tokens.css` nhưng không có rule nào nói phải dùng token thay vì màu cứng)
- Câu hỏi hay gặp: AI tool có đọc được file Figma không? Tùy công cụ. Với gói này, bạn đưa artifacts dưới dạng file, không dựa vào việc AI tool tự đọc file.
- 🎨 Visual hint: COMPARE, two columns with neutral labels.

---

### 21 · PROCESS · Ví dụ spec
- Kicker: Ví dụ spec
- Title: Spec của\n*một nút bấm*
- On-slide:
  - Default: nền #1D4ED8, chữ trắng, bo 8 px, cao 44 px
  - Hover: nền #1E40AF, con trỏ đổi thành hình bàn tay
  - Focus: viền 3 px #1D4ED8, cách mép nút 2 px, tương phản ít nhất 3:1 với nền
  - Disabled: nền #D0D7DE, chữ #57606A, không bấm được và không nhận focus
- Speaker notes:
  > Đây là một spec nút bấm, viết theo đúng cấu trúc bạn sẽ dùng cho prototype của mình.
  - Default là trạng thái mặc định. Ghi rõ màu, bo góc và chiều cao để dev không phải đoán
  - Hover và focus là hai trạng thái hay bị bỏ sót. Focus phải nhìn thấy rõ, và viền focus phải đủ tương phản với nền
  - Disabled ghi rõ là không bấm được và không nhận focus. Chỗ này dễ bị hiểu nhầm nhất
  - Giá trị trên slide là ví dụ bản nháp, chờ Winnie xác nhận trước khi dạy
  > Nút chính trong prototype của bạn đã có đủ bốn trạng thái này chưa?
- Ví dụ: bản nháp (spec nút bấm với bốn trạng thái, giá trị do mình đặt theo màu của bản build mẫu)
- Câu hỏi hay gặp: Có cần ghi đủ mọi trạng thái không? Ghi đủ các trạng thái người dùng có thể gặp với nút chính, các nút khác theo cùng cấu trúc.
- 🎨 Visual hint: PROCESS-style list, four rows separated by hairlines, state name left and spec right.

---

### 22 · PHOTO · Năm trạng thái của nút bấm
- Kicker: Ví dụ thật
- Title: Năm trạng thái\n*của nút bấm*
- On-slide: Ảnh năm khung trạng thái của một nút: Enabled, Disabled, Hover, Focused, Pressed. Nguồn ghi ở dưới slide.
- Speaker notes:
  > Đây là ví dụ thật từ một file Figma, không phải ví dụ dựng lại.
  - Năm trạng thái đặt cạnh nhau, cùng một vị trí, để dev so được từng trạng thái
  - Chú ý trạng thái Focused: viền và nền đổi rõ, để người dùng bàn phím biết đang ở đâu
  > Nút chính trong prototype của bạn đã có đủ những trạng thái này chưa?
- Ví dụ: có (Dorjan Vulaj, Medium, dùng với sự cho phép của tác giả)
- Câu hỏi hay gặp: Có cần ghi đủ năm trạng thái cho mọi nút không? Nút chính thì có, các nút khác theo cùng cấu trúc.
- 🎨 Visual hint: REAL. Screenshot of five button states, credit line at the bottom.

---

### 23 · STATEMENT · Prototype để kiểm chứng
- Kicker: Quan điểm
- Title: Prototype để\n*kiểm chứng.*
- On-slide: Code production là việc của dev, không phải của prototype.
- Speaker notes:
  > Prototype chỉ cho thấy hành vi và flow, nên đừng để dev hiểu nhầm là code để merge.
  - Gói handoff phải ghi rõ điều này ở phần đầu
  - Prototype do AI dựng có thể chạy được, nhưng cấu trúc code thường không đạt chuẩn của sản phẩm
- Ví dụ: Không cần. Đây là quan điểm.
- Câu hỏi hay gặp: Vậy prototype có ích gì? Nó cho dev và business thấy hành vi trước khi đầu tư vào code thật.
- 🎨 Visual hint: STATEMENT, centred.

---

### 24 · COMPARE · Handoff prototype
- Kicker: Cách làm
- Title: Handoff\n*prototype*
- On-slide:
  - Prototype click trong Figma. Dùng để: xem flow, thứ tự màn hình, chuyển cảnh. Đừng lấy: kích thước hay hành vi chưa ghi trong spec
  - Prototype code hoặc AI dựng. Dùng để: thử state, bàn phím, nội dung dài, breakpoint. Đừng lấy: cấu trúc code, xử lý dữ liệu, bảo mật
  - Gửi kèm: link đúng phiên bản đã chốt kèm ngày; phạm vi flow và state đã dựng; phần giả; kết quả test; khi khác spec thì theo spec
- Speaker notes:
  > Chúng ta nên handoff prototype, nhưng với vai trò tài liệu tham chiếu hành vi.
  - Spec trả lời nó trông thế nào và theo quy tắc gì, prototype trả lời dùng thì ra sao
  - Prototype click trong Figma cho dev thấy flow, thứ tự màn hình và chuyển cảnh
  - Prototype bằng code hoặc do AI dựng cho phép thử state, bàn phím, nội dung dài và breakpoint
  - Nếu prototype dựng trên đúng design system và codebase của team, dev có thể tái dùng một phần, và team cần thống nhất trước
  - Với AI tool, prototype HTML dùng được khi đạt năm điều kiện
  - Màu và spacing lấy từ tokens.css, không gõ cứng
  - Mỗi state mở được riêng, ví dụ thêm ?state=error vào địa chỉ
  - Ghi rõ phần nào là giả: dữ liệu, nút chưa nối
  - Đã tự kiểm contrast, vùng chạm và thứ tự focus, vì AI tool dễ chép nguyên lỗi từ prototype
  - Ghi rõ đây là tài liệu tham chiếu. Khi khác spec thì theo spec
  > Prototype của bạn còn phần nào giả mà dev chưa biết?
- Ví dụ: Không cần. Nội dung là cách làm, chưa có nguồn ngoài.
- Câu hỏi hay gặp: Prototype khác spec thì theo cái nào? Theo spec, prototype chỉ minh họa.
- 🎨 Visual hint: COMPARE. Two stacked cards for the two prototype types on the left, one checklist card on the right.

---

### 25 · PROCESS · Vòng iterate
- Kicker: Cách làm
- Title: Vòng\n*iterate*
- On-slide:
  - Dựng
  - Review
  - Phân loại lỗi theo layer: rule, template, token, prompt
  - Sửa đúng layer, rồi cập nhật các màn hình liên quan
  - Audit lại
- Speaker notes:
  > Sau mỗi lần audit, lỗi được sửa ở đúng layer, không sửa từng màn hình.
  - Lỗi do rule thiếu thì sửa rule, và các màn hình sau sẽ tự đúng theo
  - Lỗi do token thì sửa token, và mọi chỗ dùng token đó được cập nhật
  - Lỗi do prompt thì sửa prompt hoặc thêm vào thư viện prompt
  - Iteration log ghi lại thay đổi, lý do và layer, để lần sau không lặp lại
- Ví dụ: bản nháp (ba màn hình cùng có khoảng cách không đều: sửa spacing trong rule, không sửa từng màn hình)
- Câu hỏi hay gặp: Có phải lúc nào cũng cần audit lại không? Nên audit lại sau mỗi thay đổi ở rule hoặc token.
- 🎨 Visual hint: PROCESS, five steps, the fourth marked active.

---

### 26 · DIAGRAM · Rules file và iteration log
- Kicker: Ví dụ
- Title: Rules file,\n*iteration log*
- On-slide:
  - AGENTS.md trỏ tới preferences.md, build-rules.md và components.md
  - Một dòng iteration log. Lỗi: khoảng cách giữa các thẻ không đều. Layer: rule. Sửa: thêm spacing vào rules dựng màn hình
- Speaker notes:
  > Lỗi nào trong prototype của bạn nên vào iteration log trước?
  - AGENTS.md là một file ngắn, được đọc mỗi lần AI tool làm việc
  - Các file chi tiết chỉ được đọc khi cần, để prompt không phải nhắc lại hệ thống
  - Iteration log là nơi lỗi được ghi lại, đủ để lần sau AI tool không lặp lại
- Ví dụ: bản nháp (một dòng trong iteration log: lỗi spacing, layer là rule, sửa trong rules dựng màn hình)
- Câu hỏi hay gặp: AGENTS.md có cần dài không? Không. Dài là dấu hiệu nó đang chứa nội dung lẽ ra thuộc file khác.
- 🎨 Visual hint: SCHEMATIC. A small file tree: AGENTS.md at the top, three linked files below, and an iteration log card.

---

### 27 · NUMBERED · Kiểm tra nhanh
- Kicker: Kiểm tra nhanh
- Title: Ba câu\n*trước khi làm*
- On-slide:
  - Kể ba thông tin dev phải đoán nếu file không ghi.
  - Contrast tối thiểu của chữ thường là bao nhiêu?
  - AGENTS.md trỏ tới đâu?
- Speaker notes:
  > Ba câu này trả lời nhanh, trước khi bạn bắt đầu phần thực hành.
  - Câu một: breakpoint, spacing, state và hành vi đều là đáp án đúng
  - Câu hai: 4.5:1 cho chữ thường, 3:1 cho chữ lớn
  - Câu ba: AGENTS.md trỏ tới các file chi tiết, như preferences.md và rules dựng màn hình
  > Câu nào bạn còn chưa chắc?
- Ví dụ: Không cần. Slide kiểm tra.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: NUMBERED, three questions in one list.

---

### 28 · DIAGRAM · Gói handoff gồm những gì?
- Kicker: Tổng kết
- Title: Gói handoff\n*gồm gì?*
- On-slide:
  - Cho dev: file Figma đã annotate, spec markdown, checklist contrast, vùng chạm và focus, rules đặt tên, spacing, state, UX audit khi có bản build
  - Cho AI tool: AGENTS.md ngắn trỏ tới file chi tiết, tokens.css, component inventory và interaction pattern, PRD cho màn hình đang làm, prototype HTML để tham chiếu hành vi, iteration log
- Speaker notes:
  > Đây là cheat sheet của buổi, và bạn có thể giữ nó trong lúc làm phần thực hành.
  - Cheat sheet này là bản tóm tắt, không có nội dung mới so với các phần trước
  - Mỗi mục trong gói có một người nhận rõ ràng: dev hoặc AI tool
  - Mục nào thiếu thì ghi `[to confirm]` và tên người sẽ trả lời
- Ví dụ: Không cần. Slide tổng kết.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SCHEMATIC. A stack of nine labelled cards in two groups: for dev and for AI tool.

---

### 29 · FORMULA · Soạn spec cùng AI
- Kicker: AI in Practice
- Title: Soạn spec\n*cùng AI*
- On-slide:
  - Prompt: “Đây là các annotation tôi đã viết cho một màn hình (dán annotation). Soạn một bảng spec gồm breakpoint, spacing, state, hành vi. Chỉ dùng thông tin tôi đã viết. Chỗ nào thiếu thì ghi [to confirm], không tự điền.”
  - Có dòng nào không nằm trong annotation của bạn?
  - AI có tự điền giá trị vào chỗ thiếu không?
  - Đọc bảng này, dev còn phải hỏi lại điều gì?
- Speaker notes:
  > Bạn viết annotation trước, rồi mới nhờ AI soạn bảng spec.
  - Nếu nhờ AI từ đầu, bạn sẽ không biết phần nào là của bạn và phần nào AI tự thêm
  - Bảng AI soạn là bản nháp, bạn đối chiếu từng dòng với file
  - AI không dùng để chạy accessibility check
  - Trước khi đưa thiết kế thật vào, kiểm tra công cụ lưu và dùng dữ liệu thế nào
  > Dòng nào trong bảng AI soạn mà bạn không viết?
- Ví dụ: Không cần. Prompt lấy từ lesson.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: FORMULA. Prompt card on the left, three check questions on the right.

---

### 30 · MILESTONE · Annotate và kiểm tra
- Kicker: Activity
- Num: 17 phút
- Title: Annotate và\n*kiểm tra*
- Prompt: Annotate màn hình chính của prototype, chạy checklist accessibility trên file, và viết spec markdown.
- On-slide: nothing else
- Speaker notes:
  > Mười bảy phút, trên prototype của bạn. Chọn màn hình chính trước.
  - Annotate theo thứ tự breakpoint, spacing, state, hành vi
  - Chạy checklist trên file, ghi số contrast và vùng chạm
  - Spec markdown có đủ mục để dev không phải hỏi lại
  > Màn hình nào bạn chọn, và điều gì bạn chưa chắc nhất?
- Ví dụ: Không cần. Đây là phần làm việc trên prototype của học viên.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Milestone layout, white background because the three activity slides sit together.

---

### 31 · MILESTONE · Rules file và iteration log
- Kicker: Activity
- Num: 10 phút
- Title: Rules file và\n*iteration log*
- Prompt: Viết AGENTS.md ngắn trỏ tới hai file trong gói, và ghi một mục đầu tiên trong iteration log.
- On-slide: nothing else
- Speaker notes:
  > Mười phút. AGENTS.md chỉ trỏ tới file, không chứa nội dung chi tiết.
  - Trỏ tới ít nhất hai file: một file về quyết định visual và một file về rules dựng màn hình
  - Iteration log có một mục, ghi lỗi (nếu có), layer và lý do
  > Lỗi nào bạn ghi đầu tiên, và layer nào sẽ sửa nó?
- Ví dụ: Không cần. Đây là phần làm việc trên prototype của học viên.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Milestone layout, white background because the three activity slides sit together.

---

### 32 · MILESTONE · Audit bản build mẫu
- Kicker: Activity
- Num: 10 phút
- Title: Audit bản\n*build mẫu*
- Prompt: Mở bản build mẫu, audit theo spec đi kèm và checklist accessibility, rồi ghi các lệch vào iteration log.
- On-slide: nothing else
- Speaker notes:
  > Mười phút. Bản build mẫu là một trang HTML đơn giản có spec đi kèm, và bạn tìm các chỗ trang đó lệch so với spec.
  - Kiểm ba mục accessibility bằng bàn phím và trình duyệt
  - Spec của trang mẫu nằm trong lesson, và mỗi lệch ghi thành một dòng
  - Lệch nào ở rule thì ghi rule, lệch nào ở token thì ghi token
  > Bạn tìm được bao nhiêu lỗi, và lỗi nào làm bạn ngạc nhiên nhất?
- Ví dụ: có (bản build mẫu "Lịch hẹn của tôi", `assets/sample-build.html`)
- Câu hỏi hay gặp: Nếu không tìm thấy lỗi nào thì sao? Mở lần lượt từng state trong spec, rồi bấm Tab từ đầu trang.
- 🎨 Visual hint: Milestone layout, white background because the three activity slides sit together.

---

### 33 · Q&A · Câu hỏi của bạn
- Kicker: Q&A
- Title: Hỏi và\n*đáp*
- On-slide: Nội dung hôm nay · Hướng đi nghề nghiệp của design · Khoá học
- Speaker notes:
  > Có câu hỏi nào về handoff, accessibility hay gói cho AI không?
  - Câu hỏi về việc làm việc với dev có thể được trả lời ngay trong buổi
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: SPLIT. Q&A panel per the standard layout.

---

### 34 · PRACTICE · Hoàn thiện gói handoff
- Kicker: Practice
- Title: Hoàn thiện\n*gói của bạn*
- On-slide:
  - Hoàn thiện annotation và spec
  - Chạy lại checklist accessibility
  - Viết hết iteration log
  - Đưa gói cho một người dev đọc thử
  - Gửi lại file, spec và checklist
  - Ghi lại ba chỗ dev sẽ phải đoán
  - Ghi cách sửa cho từng chỗ
  - Gửi trước buổi Reflection
- Speaker notes:
  > Success check của buổi có ba ý: annotation đủ cho breakpoint, spacing và state; checklist có kết quả cho cả ba mục; spec đủ để dev không phải hỏi lại.
  - Homework gồm hai việc: hoàn thiện gói, và đưa cho một người đọc thử
  - Người đọc thử là dev, hoặc bất kỳ ai biết code, không cần là designer
  - Phần reflection là câu hỏi cuối bài practice
- Ví dụ: Không cần.
- Câu hỏi hay gặp: Không tìm được người đọc thử thì sao? Gửi cho bạn bè làm frontend, hoặc tự đọc lại spec sau một ngày.
- 🎨 Visual hint: PRACTICE, two cards, each with four bullets.

---

### 35 · END · Viết để người khác dựng được
- Kicker: Takeaway
- Title: Viết để người\n*khác dựng được.*
- On-slide: Handoff là một vòng lặp, không phải một lần gửi file.
- Speaker notes:
  > Mỗi thứ bạn ghi lại là một thứ dev không phải đoán, và mỗi lỗi bạn ghi lại là một lỗi lần sau không lặp lại.
  - Buổi sau, bạn sẽ nhìn lại gói này trong buổi Reflection & Next Steps
- Visual hint: END layout, light paper-deeper background.
