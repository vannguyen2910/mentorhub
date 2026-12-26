---
title: "UI Foundations: Building in Figma"
lesson_file: "ui-foundations-figma-lesson.md"
level: "Beginner"
slide_count: 42
duration: "60 min"
status: draft
built_deck: "https://claude.ai/artifact/LGLDrbqwhnSiXAHq955s1F"
last_synced: 2026-12-26
---

## Session metadata

| Field | Value |
|---|---|
| Program | Private training |
| Track / session | Buổi demo trên Figma, 60 phút, một học viên; học viên dựng file của mình sau buổi |
| Stage | Develop |
| Prior session | UI Fundamentals. Output: chosen-concept.png (concept thô, chưa làm sạch), decision sheet và token set (rút ra từ bài vẽ lại một màn hình tham chiếu với theme của học viên). |
| Next session | Design System |
| Running example | File mẫu "xấu" (màn hình "Lịch hẹn của tôi" với 8 lỗi) để demo; concept của học viên ở bài tập sau buổi |

**Slide structure:** 42 slide, khớp thứ tự deck: COVER, AGENDA, năm phần (mỗi phần mở bằng SECTION DIVIDER; auto layout, components và breakpoints kết bằng RECAP), quick check, PRACTICE, END. Người dạy demo trong Figma theo từng slide; thời lượng nằm ở trường `Thời lượng` của từng slide, không nằm trong notes; tổng 53,5 phút và 6,5 phút dự phòng.

**Notes:** đồng bộ nguyên văn từ deck ngày 2026-12-26. Dòng `>` là câu nói, bullet là các mục và phần demo.

---

## Slides

### 01 · COVER · UI Foundations: Building in Figma
- Year: 2026 · Winnie Nguyen
- Stage: Develop
- Title: UI Foundations:\n*Building in Figma*
- Subtitle: Dựng concept của bạn thành file Figma chạy ở hai kích thước
- Author: Winnie Nguyen
- Credentials:
  - Senior Product Designer at NAB
  - Master of UX & Service Design
  - Product Design Instructor
- Right panel photo: Ảnh thật, một màn hình laptop mở file thiết kế với các frame xếp ngay ngắn, ánh sáng ấm, tập trung
- Speaker notes:

  > Hôm nay chúng ta dựng concept đã chọn thành một file Figma mà người khác mở lên là hiểu. Concept, decision sheet và token set đã có từ buổi UI Fundamentals, nên buổi này không bàn lại vì sao chọn giá trị nào.

  > Buổi học đi theo từng slide, mỗi slide có phần làm trực tiếp trong Figma. Trong buổi, chúng ta cùng xem cách làm trên file mẫu. Sau buổi, mỗi người làm lại trên file của mình.

  > Câu hỏi cho lớp: file concept và token set của mình đã mở sẵn chưa?
- Thời lượng: 1 phút
- Ví dụ: Không cần. Slide mở đầu.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Cover layout, fixed. White left panel with year line, stage label, title (accent on line 2) and subtitle. Right panel is the real photo with dark gradient overlay, name and three credential lines bottom-left.

---

### 02 · AGENDA · Nội dung buổi học
- Kicker: Agenda
- Title: Nội dung\n*buổi học*
- On-slide:
  - 01 Variables
  - 02 Auto layout
  - 03 Components
  - 04 Breakpoints
  - 05 Handoff
- Speaker notes:

  > Từ một concept đến một file bàn giao được, chúng ta đi qua năm phần:

  - Variables: chuyển token set thành những giá trị có tên trong Figma
  - Auto layout: dựng màn hình tự co giãn khi nội dung hoặc kích thước đổi
  - Components: biến phần tử lặp lại thành một bản gốc dùng ở nhiều chỗ
  - Breakpoints: cho cùng một thiết kế chạy ở hai kích thước
  - Handoff: xem file bằng Dev Mode và rà checklist trước khi gửi

  > Thứ tự này có lý do. Auto layout lấy spacing từ variables, còn breakpoint dùng mode của chính những variables đó. Vì vậy phần đầu làm kỹ thì các phần sau nhẹ hơn nhiều.

  > Câu hỏi cho lớp: trong năm phần này, phần nào mình thấy lạ nhất?
- Thời lượng: 1 phút
- Ví dụ: Không cần. Slide agenda.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Typographic

---

### 03 · SECTION DIVIDER · Variables
- Num: 01
- Kicker: Chuyển phần
- Title: *Variables*
- Sub: Từ ba mã màu gõ tay đến một giá trị có tên
- Speaker notes:

  > Chúng ta bắt đầu từ thứ nhỏ nhất trong file: một mã màu. Phần này đi từ ba mã màu gõ tay đến một giá trị có tên, sửa một chỗ là những chỗ dùng nó đổi theo.

  > Câu hỏi cho lớp: nếu ngày mai phải đổi màu thương hiệu, file của mình cần sửa bao nhiêu chỗ?
- Thời lượng: 0,5 phút
- Ví dụ: Không cần. Slide chuyển phần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Typographic

---

### 04 · IMAGE · Ba nút cam, ba giá trị
- Kicker: File mẫu
- Title: Ba nút cam,\n*ba giá trị*
- On-slide:
  - File mẫu: ba sắc cam và nhiều xám gần giống nhau, tất cả gõ tay
- Speaker notes:

  > Nhìn màn hình này, ai cũng nghĩ ba nút cam cùng một màu. Mở mã ra thì không phải vậy.

  > Ba nút là ba giá trị gõ tay:

  - Nút thứ nhất: E8590C
  - Nút thứ hai: E8590D, chỉ lệch ký tự cuối
  - Nút thứ ba: E75A0C

  > Khi đổi màu thương hiệu, chúng ta phải sửa riêng từng nút. Sửa đến chỗ thứ tư là dễ sót, vì trong file không có gì cho biết còn chỗ nào dùng màu đó. Chữ xám cũng gặp đúng lỗi này với ba mã 333333, 3A3A3A và 2F2F2F.

  > File mẫu này cố ý dựng sẵn những lỗi người mới hay gặp. Các lỗi còn lại sẽ lộ ra ở những phần sau.

  - Demo trong Figma: chọn lần lượt ba nút cam và đọc mã Fill. Sau đó chọn cả ba nút, mục Selection colors sẽ liệt kê đủ ba mã.

  > Câu hỏi cho lớp: trong file của mình, màu nào đang được gõ tay ở nhiều chỗ?
- Thời lượng: 1,5 phút
- Ví dụ: có (file mẫu xấu: ba nút cam)
- Câu hỏi hay gặp: Nhìn bằng mắt thì giống nhau, sao vẫn coi là sai? Vì mắt không phân biệt được E8590C và E8590D, nhưng việc đổi màu hàng loạt thì cần biết chính xác chỗ nào dùng giá trị nào.
- Hình: `../assets/bad-file-sample-screen.png`
- 🎨 Visual hint: REAL. `assets/bad-file-sample-screen.png`, ảnh chụp màn hình file mẫu, gần như toàn khung, khoanh nhẹ ba nút cam.

---

### 05 · NUMBERED · Variables có sáu loại
- Kicker: Định nghĩa
- Title: Variables có sáu loại
- On-slide:
  - Color, number, string
  - Boolean, timing, easing
  - Tối đa 5.000 variable mỗi collection
- Speaker notes:

  > Muốn ba nút cam dùng chung một giá trị thì phải đặt tên cho giá trị đó. Trong Figma, giá trị có tên gọi là variable, và có sáu loại.

  > Hôm nay chúng ta dùng hai loại đầu, bốn loại sau chỉ cần biết là có:

  - Color: màu cho fill, stroke và chữ, ví dụ color/action/fill
  - Number: padding, gap, bo góc và font size, ví dụ space/16. Spacing không cần style riêng, number là đủ
  - String: một chuỗi chữ, ví dụ nội dung nút theo từng ngôn ngữ
  - Boolean: hai trạng thái bật và tắt, ví dụ ẩn hoặc hiện badge
  - Timing: thời lượng của animation
  - Easing: đường cong chuyển động của animation

  > Mỗi variable có scope, tức là nó chỉ hiện ở đúng loại thuộc tính mình cho phép. Đặt scope sớm thì danh sách chọn gọn hơn và ít gắn nhầm.

  - Demo trong Figma: mở panel Variables, bấm tạo variable để thấy các loại. Tạo space/16 kiểu number, mở phần scope và chỉ bật Gap và Padding.

  > Câu hỏi cho lớp: trong token set của mình, giá trị nào là color, giá trị nào là number?
- Thời lượng: 1,5 phút
- Ví dụ: có (token set của học viên)
- Câu hỏi hay gặp: Spacing có cần style riêng không? Không, spacing là variable kiểu number.
- 🎨 Visual hint: TYPOGRAPHIC. Sáu thẻ xếp hai hàng, mỗi thẻ một loại và một tên ví dụ.

---

### 06 · COMPARE · Styles và variables
- Kicker: So sánh
- Title: Styles và variables
- On-slide:
  - Styles: gom nhiều thuộc tính, không alias
  - Variables: một giá trị, có alias và mode
  - Variables gắn được vào text style
- Speaker notes:

  > Figma vốn đã có styles, vậy có cần thêm variables không? Có, vì hai thứ này lo hai việc khác nhau và dùng chung được.

  > Khác nhau ở chỗ mỗi thứ giữ được gì:

  - Styles: gom nhiều thuộc tính vào một tên. Một text style giữ cả font, font size và line height. Style không alias sang style khác được
  - Variables: mỗi variable giữ một giá trị có tên, có alias giữa primitive và semantic, có mode như Light và Dark. Variable gắn được vào text style và color style

  > Quy tắc cho hôm nay: giá trị đơn như màu, spacing, font size thì đặt thành variable. Nhóm thuộc tính của chữ vẫn để là text style, còn font size bên trong lấy từ variable.

  - Demo trong Figma: tạo một text style, rồi gắn variable font size vào style đó.

  > Câu hỏi cho lớp: trong file của mình, thứ nào đang là style mà nên là variable?
- Thời lượng: 1 phút
- Ví dụ: Không cần. Slide so sánh khái niệm.
- Câu hỏi hay gặp: Có phải bỏ styles không? Không, styles vẫn dùng cho nhóm thuộc tính.
- Hình: `../assets/ui-foundations-figma-styles-variables.html`
- 🎨 Visual hint: SCHEMATIC. Hai thẻ trên nền tím: text style gom ba thuộc tính; variable semantic trỏ tới primitive theo mode Light và Dark.

---

### 07 · IMAGE · Panel Variables
- Kicker: Trong Figma
- Title: Panel Variables
- On-slide:
  - Collections: Colors, Radius, Sizings, Spacing, Themes
  - Groups: primary, secondary, info...
  - Alias: contrast-text là alias của white/main
- Speaker notes:

  > Giờ chúng ta xem những variable đó nằm ở đâu. Đây là panel Variables của một file design system mẫu.

  > Đọc panel này từ ngoài vào trong:

  - Collections: danh sách bên trái, mỗi collection là một nhóm giá trị như Colors, Radius, Sizings, Spacing, Themes
  - Groups: trong mỗi collection, variable được gom theo vai trò như primary, success, error
  - Alias: dòng contrast-text hiện white/main thay vì mã màu. Đổi white/main thì những chỗ dùng contrast-text đổi theo

  - Demo trong Figma: tạo collection Primitives với blue-500. Tạo tiếp collection Semantic với color/action/fill, alias sang blue-500. Gắn color/action/fill cho ba nút cam, rồi đổi giá trị blue-500 để cả ba nút đổi theo. Đây là lúc lỗi ở đầu phần này được sửa xong.

  > Câu hỏi cho lớp: các giá trị trong token set của mình nên chia thành những collection nào?
- Thời lượng: 3 phút
- Ví dụ: có (ảnh chụp từ file design system mẫu của người hướng dẫn)
- Câu hỏi hay gặp: None.
- Hình: `../assets/screens/variables-panel.png`
- 🎨 Visual hint: REAL. Ảnh chụp panel Variables, đặt bên phải; ba dòng chú thích bên trái.

---

### 08 · IMAGE · Styles trong một file
- Kicker: Trong Figma
- Title: Styles trong một file
- On-slide:
  - Bốn nhóm style
  - Text style desktop: h1 64/80 đến caption 12/18
  - Nút cộng: Text, Color, Effect, Animation, Layout guide
- Speaker notes:

  > Variables giữ giá trị đơn, còn những thứ gom nhiều thuộc tính thì tìm ở đâu? Ở panel Styles.

  > Ba ảnh trên slide là ba chỗ cần nhận ra:

  - Bốn nhóm style: Text, Color, Effect và Layout guide
  - Text style desktop: từ h1 cỡ 64 đến caption cỡ 12, mỗi style gom font, font size và line height
  - Nút cộng: menu tạo style có năm loại, thêm Animation so với bốn nhóm trong ảnh đầu

  > Panel này chỉ hiện khi không chọn layer nào. Nếu tìm không thấy Styles, thường là vì đang chọn một layer.

  - Demo trong Figma: bỏ chọn mọi layer để thấy Styles ở panel bên phải, rồi bấm dấu cộng xem các loại style.

  > Câu hỏi cho lớp: trong file của mình đang có những style nào?
- Thời lượng: 1,5 phút
- Ví dụ: có (ba ảnh chụp từ file design system mẫu)
- Câu hỏi hay gặp: None.
- Hình: `../assets/screens/styles-panel.png`, `../assets/screens/text-styles.png`, `../assets/screens/styles-add-menu.png`
- 🎨 Visual hint: REAL. Ba ảnh chụp xếp ngang, mỗi ảnh một chú thích ngắn.

---

### 09 · SECTION DIVIDER · Auto layout
- Num: 02
- Kicker: Chuyển phần
- Title: Auto\n*layout*
- Sub: Layout co giãn theo luật, không theo đặt tay
- Speaker notes:

  > Giá trị đã có tên, giờ chúng ta dùng chúng để dựng layout. Auto layout giúp màn hình tự sắp lại khi nội dung hoặc kích thước đổi, còn spacing thì lấy từ những variables vừa tạo.

  > Câu hỏi cho lớp: có lần nào mình chỉ đổi một dòng chữ mà cả bố cục bị lệch chưa?
- Thời lượng: 0,5 phút
- Ví dụ: Không cần. Slide chuyển phần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Typographic

---

### 10 · DIAGRAM · Hug, Fill, Fixed
- Kicker: Cách làm
- Title: Hug, Fill,\n*Fixed*
- On-slide:
  - Fixed: số cố định
  - Hug: ôm theo nội dung
  - Fill: lấp đầy khung cha
  - Cha Hug và con Fill: mâu thuẫn
- Speaker notes:

  > Ở file mẫu, hàng “Nhắc tôi trước 30 phút” bị cắt còn “Nhắc tôi trước 3”. Muốn biết vì sao, chúng ta xem mỗi khung quyết định kích thước thế nào.

  > Mỗi khung có ba cách quyết định kích thước:

  - Fixed: một con số cố định, ví dụ 120. Gõ số vào ô width hoặc kéo tay là layer thành Fixed
  - Hug: ôm theo nội dung bên trong, như nút hay chip
  - Fill: lấp đầy phần còn lại của khung cha, chỉ có khi khung cha dùng auto layout

  > Lỗi xảy ra khi cha Hug mà con Fill. Cha chờ con, con chờ cha, nên chữ bị cắt mà Figma không báo lỗi. Cách sửa: cho cha Fixed hoặc Fill, hoặc cho con Hug.

  - Demo trong Figma: chọn hàng “Nhắc tôi trước 30 phút”, cho khung cha Hug và chữ Fill để chữ bị cắt. Đổi khung cha sang Fixed, chữ hiện đủ.

  > Câu hỏi cho lớp: trong màn hình của mình, khung nào đang Hug mà bên trong có con Fill?
- Thời lượng: 2,5 phút
- Ví dụ: có (file mẫu xấu: hàng "Nhắc tôi trước 30 phút")
- Câu hỏi hay gặp: Vì sao Fill không hiện trong panel? Vì khung cha chưa phải auto layout, hoặc layer con đang ở Ignore auto layout (trước đây gọi là absolute position).
- Hình: `../assets/diagrams/hug-fill-fixed.html`
- 🎨 Visual hint: SCHEMATIC. `assets/diagrams/hug-fill-fixed.html`: bốn cặp cha và con; ô cuối màu cam, chữ bị cắt.

---

### 11 · IMAGE · Menu Resizing
- Kicker: Trong Figma
- Title: Menu Resizing
- On-slide:
  - Mở menu: mũi tên cạnh con số
  - Fixed width, Hug contents, Fill container
  - Min và max: Fill có giới hạn
- Speaker notes:

  > Ba kiểu kích thước vừa rồi nằm chung trong một menu nhỏ, dễ bỏ qua nếu chưa ai chỉ.

  > Trong menu này có:

  - Chỗ mở menu: mũi tên nhỏ cạnh con số ở ô W hoặc H, trong phần Auto layout
  - Ba kiểu kích thước: Fixed width, Hug contents và Fill container. Dấu tích cho biết kiểu đang dùng
  - Min và max: Add min width và Add max width, để con vẫn Fill mà có giới hạn

  > Ví dụ nút Fill đặt min 160 và max 400. Khung hẹp thì nút dừng ở 160, khung rộng thì dừng ở 400.

  > Trên màn hình nhỏ, con Fill mà thiếu min width là chỗ chữ và nút hay bị bóp. Vì vậy đặt Fill xong thì hỏi luôn: hẹp nhất là bao nhiêu thì vẫn đọc được?

  - Demo trong Figma: bấm mũi tên ở ô W, chuyển qua Fixed, Hug, Fill. Sau đó chọn Add min width và nhập 160.

  > Câu hỏi cho lớp: khung nào trong concept của mình đang Fill mà chưa có min?
- Thời lượng: 2 phút
- Ví dụ: có (ảnh chụp menu Resizing của một frame Fill)
- Câu hỏi hay gặp: None.
- Hình: `../assets/screens/resizing-menu-where.jpg`
- 🎨 Visual hint: REAL. Ảnh chụp menu Resizing, khung đỏ quanh hai dòng min và max (`assets/screens/resizing-menu-where.jpg`).

---

### 12 · DIAGRAM · Min và max
- Kicker: Cách làm
- Title: Min và\n*max*
- On-slide:
  - Fill cần giới hạn
  - Min: không bóp quá nhỏ
  - Max: không giãn quá rộng
- Speaker notes:

  > Min 160, max 400 nghe thì dễ, nhưng khi khung cha đổi kích thước thì nút trông thế nào? Chúng ta đặt cùng một nút Fill vào ba khung.

  > Kết quả ở từng khung:

  - Khung cha 192: phần còn lại vừa đúng 160, nút chạm min. Khung hẹp hơn nữa thì nút vẫn giữ 160
  - Khung cha 320: nút Fill bình thường và rộng 288
  - Khung cha 560: phần còn lại rộng hơn 400, nên nút dừng ở 400

  > Padding cũng tạo ra một kích thước tối thiểu. Padding 30 mỗi bên thì khung không hẹp hơn 60.

  - Demo trong Figma: đặt nút Fill, min 160, max 400. Kéo khung cha qua ba chiều rộng 192, 320, 560 và nhìn ô W của nút.

  > Câu hỏi cho lớp: nút nào của mình cần cả min lẫn max?
- Thời lượng: 1,5 phút
- Ví dụ: bản nháp (nút Fill trong ba khung cha 192, 320, 560; số liệu do chương trình đặt)
- Câu hỏi hay gặp: Bản auto layout mới có đổi cách Hug và Fill chạy không? Đang cần kiểm trong app; kết luận được ghi vào lesson trước khi dạy.
- Hình: `../assets/diagrams/min-max-width.html`
- 🎨 Visual hint: SCHEMATIC. `assets/diagrams/min-max-width.html`: ba hàng cha 192, 320, 560 với cùng một con Fill; hàng một và ba nhấn cam.

---

### 13 · IMAGE · Panel Auto layout
- Kicker: Trong Figma
- Title: Panel Auto layout
- On-slide:
  - Flow: hướng và Wrap
  - Resizing: W theo số, H Hug
  - Gap 24, Padding 40
- Speaker notes:

  > Hug, Fill, min và max mới là một phần của panel Auto layout. Giờ chúng ta đọc cả panel, từ trên xuống.

  > Ba nhóm cần nhớ:

  - Flow: hướng sắp xếp các con, dọc hoặc ngang. Nút mũi tên cong bên phải là Wrap
  - Resizing: ở đây W là 960 theo số, còn H 252 là Hug
  - Alignment, Gap, Padding: lưới chín ô để căn, gap 24 giữa các con, padding 40 ở hai trục

  > Gap và Padding là chỗ nên gắn variable spacing thay vì gõ số. Làm vậy thì đổi spacing một lần là cả file theo.

  - Demo trong Figma: chọn ba layer, bấm Shift A. Đổi Flow dọc rồi ngang. Sau đó gắn variable spacing cho Gap và Padding.

  > Câu hỏi cho lớp: khi mở file của mình, mục nào trong panel này được chỉnh nhiều nhất?
- Thời lượng: 1,5 phút
- Ví dụ: có (ảnh chụp panel Auto layout)
- Câu hỏi hay gặp: None.
- Hình: `../assets/screens/auto-layout-panel.png`
- 🎨 Visual hint: REAL. Ảnh chụp panel Auto layout bên phải; ba dòng chú thích bên trái.

---

### 14 · DIAGRAM · Wrap cho danh sách tag
- Kicker: Cách làm
- Title: Wrap cho danh sách tag
- On-slide:
  - Không Wrap: tất cả trên một hàng
  - Wrap: xuống dòng khi hết chỗ
- Speaker notes:

  > Một hàng tag đang vừa đẹp, thêm một tag nữa thì sao?

  > Có hai trường hợp:

  - Không Wrap: các tag nằm trên một hàng, hết chỗ thì tag cuối bị đẩy ra ngoài khung
  - Wrap: hết chỗ thì tag xuống dòng, khoảng cách giữa các tag vẫn đều

  > Wrap hợp với những danh sách mà mình không biết trước có bao nhiêu mục, như tag hay bộ lọc.

  > Gap tự động (tùy chọn): cũng trong nhóm này có Between, Around và Evenly, để Figma tự chia khoảng cách thay cho một con số.

  - Demo trong Figma: thu hẹp danh sách tag để tag tràn ra ngoài. Bật Wrap, tag xuống dòng.

  > Câu hỏi cho lớp: danh sách nào của mình sẽ dài ra khi có thêm dữ liệu?
- Thời lượng: 1 phút
- Ví dụ: bản nháp (danh sách tag trong khung hẹp)
- Câu hỏi hay gặp: Wrap khác gì tạo hai hàng? Hai hàng thủ công không tự xuống dòng khi nội dung đổi.
- Hình: `../assets/ui-foundations-figma-wrap.html`
- 🎨 Visual hint: SCHEMATIC. Cùng một khung và bốn tag: bên trái tag cuối tràn ra ngoài khung, bên phải tag cuối xuống dòng.

---

### 15 · IMAGE · Auto layout và Wrap
- Kicker: Trong Figma
- Title: Auto layout và Wrap
- On-slide:
  - Wrap: con xuống dòng khi hết chỗ
  - Hai ô Gap: ngang và dọc
  - Resizing W Fill, H Hug; Padding
- Speaker notes:

  > Giờ xem Wrap nằm ở đâu, và khi bật lên thì panel có thêm gì. Đây là panel Auto layout của một danh sách tag.

  > Có ba chỗ cần nhìn:

  - Wrap: nút mũi tên cong ở cuối hàng Flow
  - Hai ô Gap: một ô cho khoảng cách ngang giữa các con, một ô cho khoảng cách dọc giữa các hàng. Ở đây cả hai là 12
  - Resizing và Padding: W 360 là Fill, H 114 là Hug, nên thêm tag thì khung cao thêm

  > Đừng tạo nhiều hàng thủ công để giả làm Wrap. Chỉ cần một tag dài hơn là các hàng đó phải xếp lại từ đầu.

  > Gap và Padding là hai chỗ nên gắn variable spacing đầu tiên.

  - Demo trong Figma: đặt hai ô Gap là 12. Thêm một tag, khung cao thêm theo Hug.

  > Câu hỏi cho lớp: danh sách nào trong concept của mình cần Wrap?
- Thời lượng: 1,5 phút
- Ví dụ: có (ảnh chụp panel Auto layout với Wrap bật)
- Câu hỏi hay gặp: None.
- Hình: `../assets/screens/layout-panel-where.png`
- 🎨 Visual hint: REAL. Ảnh cột Auto layout, khung đỏ quanh nút Wrap và hai ô Gap (`assets/screens/layout-panel-where.png`).

---

### 16 · IMAGE · Ignore và Constraints
- Kicker: Trong Figma
- Title: Ignore và Constraints
- On-slide:
  - Badge trong khung auto layout
  - Ignore auto layout: rời khỏi flow
  - Constraints: neo cạnh trái và cạnh trên
- Speaker notes:

  > Auto layout xếp mọi thứ nối tiếp nhau. Còn badge “10% OFF” cần nằm yên ở góc ảnh thì làm sao?

  > Làm theo ba bước:

  - Layer được chọn: badge đang nằm trong một khung auto layout
  - Ignore auto layout: nút cạnh ô Y. Bật lên thì badge rời khỏi flow và không đẩy các item khác. Tên cũ của nút này là absolute position
  - Constraints: đặt Left và Top thì badge giữ nguyên khoảng cách tới cạnh trái và cạnh trên khi khung đổi kích thước

  > Chỉ dùng Ignore cho thứ thật sự cần ghim. Nếu bật cho nhiều phần tử, chúng ta lại quay về đặt tay.

  - Demo trong Figma: thêm badge vào thẻ sản phẩm, badge đẩy các item khác. Bật Ignore auto layout, rồi đặt constraints Right và Top để ghim badge vào góc phải.

  > Câu hỏi cho lớp: phần tử nào trong concept của mình nên ghim vào một góc?
- Thời lượng: 1,5 phút
- Ví dụ: có (ảnh chụp badge trên thẻ sản phẩm)
- Câu hỏi hay gặp: None.
- Hình: `../assets/screens/constraints-ignore-where.png`
- 🎨 Visual hint: REAL. Ảnh panel Position, hai khung đỏ quanh nút Ignore và mục Constraints (`assets/screens/constraints-ignore-where.png`).

---

### 17 · COMPARE · Constraints và auto layout
- Kicker: So sánh
- Title: Constraints và auto layout
- On-slide:
  - Constraints: neo vào cạnh khung cha
  - Auto layout: sắp xếp theo luật
- Speaker notes:

  > Vậy khi nào dùng constraints, khi nào dùng auto layout? Nhìn xem phần tử đó đứng một mình hay đi cùng các phần tử khác.

  > Hai cách giải hai bài toán khác nhau:

  - Constraints: neo một phần tử tự do vào cạnh khung cha, bằng Left, Right, Center hoặc Scale. Hợp với badge và nút nổi
  - Auto layout: xếp các phần tử lần lượt theo quy tắc, bằng Hug, Fill, Fixed và gap. Hợp với danh sách, nút và thẻ

  > Nếu phân vân, thử hỏi: nội dung dài thêm thì phần tử này có cần dịch chỗ không? Có thì dùng auto layout, không thì ghim bằng constraints.

  - Demo trong Figma: kéo rộng thẻ sản phẩm, so badge ghim ở góc với các item trong flow.

  > Câu hỏi cho lớp: phần tử nào của mình đang đặt tay mà nên đưa vào auto layout?
- Thời lượng: 1 phút
- Ví dụ: Không cần. Slide so sánh khái niệm.
- Câu hỏi hay gặp: Dùng cái nào trước? Danh sách và thẻ dùng auto layout; phần tử nổi dùng constraint.
- Hình: `../assets/ui-foundations-figma-constraints-auto-layout.html`
- 🎨 Visual hint: SCHEMATIC. Bên trái badge ghim cách cạnh phải khi khung rộng ra; bên phải danh sách tự dời khi mục đầu cao lên.

---

### 18 · RECAP · Auto layout
- Kicker: Recap · Auto layout
- Title: Recap
- On-slide:
  - Mỗi trục chỉ một bên quyết định kích thước
  - Min, max và Wrap để chịu được màn hình hẹp
  - Thứ cần ghim thì bật Ignore auto layout
  - Đến lượt bạn: Khung nào trong màn hình của bạn vẫn còn đặt tay?
- Speaker notes:

  > Trước khi sang component, chúng ta dừng một chút để xem lại phần auto layout.

  > Ba điều cần nhớ:

  - Hug, Fill, Fixed: mỗi trục chỉ nên có một bên quyết định kích thước, cha hoặc con
  - Min, max và Wrap: giúp khung chịu được màn hình hẹp và nội dung dài
  - Ignore auto layout: thứ cần ghim thì đưa ra khỏi flow, rồi đặt constraints

  > Chỗ nào chưa rõ thì hỏi luôn ở đây, vì phần component dùng lại đúng những khung này.

  > Câu hỏi cho lớp: khung nào trong màn hình của mình vẫn còn đặt tay?
- Thời lượng: 0,5 phút
- Ví dụ: Không cần. Slide tóm tắt.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Ba hàng icon line-art, khung tím nhạt ở cuối.

---

### 19 · SECTION DIVIDER · Components
- Num: 03
- Kicker: Chuyển phần
- Title: *Components*
- Sub: Dựng một lần, dùng nhiều chỗ
- Speaker notes:

  > Màn hình đã co giãn được, nhưng nút và thẻ vẫn đang được chép qua chép lại. Phần này dài nhất buổi: chúng ta lấy chính màn hình vừa dựng và biến những phần tử lặp lại thành component.

  > Câu hỏi cho lớp: trong màn hình của mình, phần tử nào đang được chép đi chép lại nhiều nhất?
- Thời lượng: 0,5 phút
- Ví dụ: Không cần. Slide chuyển phần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Typographic

---

### 20 · NUMBERED · What is main component · Main component là gì?
- Kicker: Định nghĩa
- Title: Main component là gì?
- On-slide:
  - What: bản gốc của một component
  - Why: sửa một lần, mọi instance đổi theo
  - When: phần tử xuất hiện từ hai lần
- Speaker notes:

  > Chép một nút ra năm chỗ thì sau này phải sửa năm lần. Main component giải quyết đúng chuyện đó.

  > Ba câu hỏi để hiểu main component:

  - What: main component là bản gốc, để ở page Components. Các bản dùng trên màn hình là instance, giữ liên kết với bản gốc và chỉ đổi phần riêng của nó, ví dụ chữ Save hay Cancel
  - Why: sửa bản gốc một lần thì các instance đổi theo, không phải sửa từng chỗ
  - When: phần tử xuất hiện từ hai lần trở lên thì nên thành component

  > Phần tử chỉ dùng một lần thì thường chưa cần. Cái gì cũng tạo component thì page Components sẽ khó quản lý.

  - Demo trong Figma: mở page Components, chỉ bản gốc và một instance trên màn hình.

  > Câu hỏi cho lớp: phần tử nào trong concept của mình xuất hiện từ hai lần trở lên?
- Thời lượng: 1 phút
- Ví dụ: có (file mẫu xấu: component Button không ai dùng)
- Câu hỏi hay gặp: Phần tử dùng một lần có cần component không? Thường chưa cần.
- 🎨 Visual hint: TYPOGRAPHIC. Ba thẻ What, Why, When, mỗi thẻ một ý.

---

### 21 · IMAGE · Nút Create component
- Kicker: Trong Figma
- Title: Nút Create component
- On-slide:
  - Chọn một khung đã dựng xong
  - Biểu tượng bốn hình thoi cạnh tên layer
  - Option K cũng tạo component
- Speaker notes:

  > Đã biết phần tử nào nên thành component, giờ bấm ở đâu để tạo?

  > Tạo component gồm hai việc, và có phím tắt để làm nhanh:

  - Chọn layer: chọn một khung đã dựng xong, ví dụ thẻ Vertical Card này
  - Biểu tượng bốn hình thoi: ở đầu panel Design, cạnh tên layer. Bấm vào thì khung thành main component và chuyển màu tím trong panel Layers
  - Phím tắt: Option K, trên Windows là Ctrl Alt K

  > Nên dựng auto layout và gắn variables xong rồi mới tạo component. Khi đó bản gốc sạch thì các instance cũng sạch.

  - Demo trong Figma: chọn thẻ đã dựng, bấm biểu tượng bốn hình thoi. Nhìn sang panel Layers để thấy layer chuyển màu tím.

  > Câu hỏi cho lớp: layer nào trong màn hình của mình đã sẵn sàng thành component?
- Thời lượng: 1,5 phút
- Ví dụ: có (ảnh chụp khung Vertical Card được chọn)
- Câu hỏi hay gặp: None.
- Hình: `../assets/screens/create-component-where.png`
- 🎨 Visual hint: REAL. Ảnh đầu panel Design, khung đỏ quanh biểu tượng Create component (`assets/screens/create-component-where.png`).

---

### 22 · IMAGE · Một bản gốc, nhiều instance
- Kicker: Trong Figma
- Title: Một bản gốc, nhiều instance
- On-slide:
  - Main component: Button
  - Instance: Save, Cancel, Submit
  - Override: mỗi instance chỉ đổi chữ
- Speaker notes:

  > Có bản gốc rồi, giờ xem các instance giống và khác bản gốc ở điểm nào.

  > Trên hình có một bản gốc và ba instance:

  - Main component: Button bên trái là bản gốc, có nhãn Main component phía trên
  - Instance: Save, Cancel và Submit có cùng màu, bo góc và kích thước với bản gốc
  - Override: mỗi instance chỉ đổi chữ của riêng nó

  > Nhìn hình thì khó phân biệt instance với một bản chép thường. Khác biệt nằm ở liên kết: sửa bản gốc thì instance đổi theo, còn bản chép thì không.

  - Demo trong Figma: giữ Option và kéo từ bản gốc ra ba instance. Đổi chữ thành Save, Cancel, Submit.

  > Câu hỏi cho lớp: nút nào của mình đang là nhiều bản chép rời nhau?
- Thời lượng: 1 phút
- Ví dụ: có (ảnh Main và Instance)
- Câu hỏi hay gặp: None.
- Hình: `../assets/screens/main-and-instances.png`
- 🎨 Visual hint: REAL. Ảnh Main và Instance bên phải; ba dòng chú thích bên trái.

---

### 23 · DIAGRAM · Component set và property
- Kicker: Cách làm
- Title: Component set và\n*property*
- On-slide:
  - Variant: chọn một biến thể
  - Boolean: ẩn hoặc hiện
  - Text: nội dung chữ
  - Instance swap: đổi component bên trong
- Speaker notes:

  > Một nút thường có nhiều cỡ, lúc có icon lúc không. Có cần tạo riêng từng component cho mỗi kiểu không? Không, chúng ta gom chúng vào một component set.

  > Component set có bốn loại property hay dùng:

  - Variant: chọn một trong nhiều biến thể, ví dụ Size là S, M hoặc L
  - Boolean: ẩn hoặc hiện một layer, ví dụ Has icon
  - Text: nội dung chữ, ví dụ Label
  - Instance swap: đổi component lồng bên trong, ví dụ Icon

  > Nếu chỉ có ẩn và hiện thì dùng Boolean. Từ ba lựa chọn trở lên, hoặc nhiều layer cùng đổi một lúc, thì dùng Variant.

  > Nên quyết định property trước rồi mới tạo variant, vì thêm property sau thường phải làm lại.

  - Demo trong Figma: chọn main component, bấm Add variant. Đặt property Size với ba giá trị S, M, L.

  > Câu hỏi cho lớp: nút của mình cần property nào trước?
- Thời lượng: 2 phút
- Ví dụ: có (file mẫu xấu: bốn nút copy)
- Câu hỏi hay gặp: Khi nào dùng Boolean, khi nào dùng Variant? Boolean cho thứ chỉ có hai trạng thái ẩn và hiện; Variant khi có từ ba lựa chọn trở lên hoặc khi nhiều layer đổi cùng lúc.
- Hình: `../assets/diagrams/component-set-properties.html`
- 🎨 Visual hint: SCHEMATIC. `assets/diagrams/component-set-properties.html`: component set Button (cam) và bốn node property bên dưới.

---

### 24 · IMAGE · Menu Properties
- Kicker: Trong Figma
- Title: Menu Properties
- On-slide:
  - Dấu cộng cạnh chữ Properties
  - Create property: Variant, Text, Boolean, Instance swap, Slot
  - Expose properties from: Nested instances
- Speaker notes:

  > Bốn loại property đó thêm ở đâu? Chúng ta mở một component và nhìn đầu panel bên phải.

  > Trên hình có ba chỗ:

  - Dấu cộng: cạnh chữ Properties ở đầu panel của component
  - Create property: danh sách gồm Variant, Text, Boolean, Instance swap và Slot
  - Expose properties from: đưa property của một instance bên trong lên component cha, ví dụ đổi chữ của nút ngay từ thẻ mà không phải bấm vào nút

  > Slot (tùy chọn): chỗ trống để thả nội dung tuỳ ý vào component. Hôm nay chúng ta chưa dùng tới.

  - Demo trong Figma: thêm Boolean Has icon, gắn vào layer icon. Thêm Text Label, gắn vào chữ trên nút. Lấy một instance ra và thử cả ba property, gồm Size đã tạo ở bước trước.

  > Câu hỏi cho lớp: component nào của mình cần thêm property đầu tiên?
- Thời lượng: 2 phút
- Ví dụ: có (ảnh chụp menu Create property của một component)
- Câu hỏi hay gặp: None.
- Hình: `../assets/screens/component-properties-where.png`
- 🎨 Visual hint: REAL. Ảnh menu Create property, khung đỏ quanh dấu cộng và dòng Nested instances (`assets/screens/component-properties-where.png`).

---

### 25 · IMAGE · Một button set thật
- Kicker: Trong Figma
- Title: Một button set thật
- On-slide:
  - Ba chiều: màu, kiểu nút, cỡ
  - Ba cỡ: Large, Medium, Small
  - Hàng cuối: disabled
- Speaker notes:

  > Khi một nút có đủ màu, kiểu và cỡ thì component set trông ra sao? Đây là component Button của một file mẫu, mỗi ô là một variant.

  > Cách đọc ma trận này:

  - Ba chiều: màu xếp theo hàng, kiểu nút và cỡ xếp theo cột
  - Ba cỡ: Large, Medium và Small trong mỗi kiểu
  - Hàng cuối: trạng thái disabled của cả bộ

  > Số variant tăng rất nhanh, vì mỗi chiều thêm vào là nhân lên với các chiều còn lại. Buổi hôm nay chỉ cần một chiều, nhiều chiều để dành cho buổi Design System.

  - Demo trong Figma: mở component set của file mẫu, chọn một variant và đọc tên property.

  > Câu hỏi cho lớp: nút của mình thật sự cần mấy chiều biến thể?
- Thời lượng: 1 phút
- Ví dụ: có (ảnh ma trận Button từ file mẫu)
- Câu hỏi hay gặp: None.
- Hình: `../assets/screens/button-component-set.webp`
- 🎨 Visual hint: REAL. Ảnh ma trận Button bên phải; ba dòng chú thích bên trái.

---

### 26 · COMPARE · Instance và override
- Kicker: Cách làm
- Title: Instance và override
- On-slide:
  - Override: đổi riêng một instance
  - Reset: quay về giá trị của bản gốc
- Speaker notes:

  > Đổi chữ trên một nút ở màn đăng ký thì bản gốc có đổi không? Không. Thay đổi đó chỉ nằm ở instance, gọi là override.

  > Hai việc này đi cùng nhau:

  - Override: đổi chữ, màu hoặc ẩn icon ở một chỗ. Phần đã override không đổi theo bản gốc nữa
  - Reset: Reset overrides đưa instance về giá trị của bản gốc, và instance vẫn giữ liên kết

  > Reset khác với detach. Detach cắt hẳn liên kết, từ đó sửa bản gốc thì chỗ này không cập nhật theo. Vì vậy khi thấy một instance trông sai, thử Reset trước.

  - Demo trong Figma: đổi chữ trên một instance. Đổi chữ trên bản gốc, instance đó vẫn giữ chữ riêng. Reset instance đó, chữ quay về bản gốc.

  > Câu hỏi cho lớp: trong file của mình, chỗ nào đang sửa tay thay vì dùng property?
- Thời lượng: 1,5 phút
- Ví dụ: bản nháp (nút ở màn hình đăng ký)
- Câu hỏi hay gặp: Reset khác detach thế nào? Reset giữ liên kết, detach cắt liên kết.
- Hình: `../assets/ui-foundations-figma-instance-override.html`
- 🎨 Visual hint: SCHEMATIC. Một bản gốc và ba nút: còn liên kết, đã override, đã detach.

---

### 27 · NUMBERED · Sửa một lần, đổi mọi nơi
- Kicker: Cách làm
- Title: Sửa một lần, đổi mọi nơi
- On-slide:
  - 01 Mở bản gốc
  - 02 Sửa một lần
  - 03 Instance đổi theo
- Speaker notes:

  > Override chỉ đổi một chỗ. Còn muốn đổi mọi chỗ cùng lúc thì làm sao?

  > Làm theo ba bước:

  - Mở bản gốc: chọn một instance rồi dùng Go to main component
  - Sửa một lần: đổi bo góc, padding hoặc thêm variant ngay trên bản gốc
  - Instance đổi theo: các instance còn liên kết đều cập nhật, trừ phần đã override

  > Nếu sửa bản gốc mà một chỗ không đổi, kiểm tra hai khả năng: chỗ đó đã override, hoặc đã bị detach.

  - Demo trong Figma: đổi bo góc trên bản gốc, cho các instance đổi theo.

  > Câu hỏi cho lớp: thay đổi nào gần đây mình phải sửa ở nhiều chỗ?
- Thời lượng: 1 phút
- Ví dụ: có (file mẫu xấu: bốn nút với bo góc 8, 10, 12, 9)
- Câu hỏi hay gặp: Detach hoàn tác được không? Không dễ; nên tránh.
- 🎨 Visual hint: TYPOGRAPHIC. Ba thẻ đánh số 01, 02, 03.

---

### 28 · IMAGE · Sửa một lần, đổi mọi nơi
- Kicker: Trong Figma
- Title: Sửa một lần, đổi mọi nơi
- On-slide:
  - Mở bản gốc: From this file
  - Sửa một lần trên bản gốc
  - Instance đổi theo, trừ phần override
- Speaker notes:

  > File lớn có hàng chục component, tìm bản gốc bằng cách nào cho nhanh? Đi từ chính instance đang chọn.

  > Trên hình là đường đi:

  - Mở bản gốc: chọn một instance, bấm nút From this file ở đầu panel, tức là Go to main component
  - Sửa một lần: Figma đưa chúng ta tới bản gốc, đổi bo góc hoặc padding ở đó
  - Instance đổi theo: quay lại màn hình, các thẻ còn liên kết đã cập nhật, trừ phần đã override

  - Demo trong Figma: chọn một instance, bấm From this file để về bản gốc.

  > Câu hỏi cho lớp: nếu bây giờ đổi bo góc nút chính, file của mình phải sửa bao nhiêu chỗ?
- Thời lượng: 1 phút
- Ví dụ: có (ảnh chụp instance Vertical Card)
- Câu hỏi hay gặp: None.
- Hình: `../assets/screens/go-to-main-where.png`
- 🎨 Visual hint: REAL. Ảnh đầu panel của instance, khung đỏ quanh nút và chú thích (`assets/screens/go-to-main-where.png`).

---

### 29 · IMAGE · Property của TextField
- Kicker: Trong Figma
- Title: Property của TextField
- On-slide:
  - Variant, Size, State
  - Boolean: Value, Label, Help Text, Adornment
  - Nested: helper text có State và Icon riêng
- Speaker notes:

  > Nút thì đơn giản, còn một ô nhập có label, icon và dòng trợ giúp thì property trông thế nào? Đây là component TextField của file mẫu.

  > Property được chia làm ba nhóm:

  - Variant: gồm Variant, Size và State
  - Boolean: ẩn hoặc hiện Value, Label, Help Text, Start và End Adornment, Select Arrow
  - Nested: Helper text là một component lồng bên trong, có State và Icon riêng, được đưa lên component cha

  > Nhờ có Boolean, chúng ta khỏi phải tạo variant cho từng tổ hợp có label, không label, có icon, không icon.

  - Demo trong Figma: chọn một instance TextField, bật tắt Label và Help Text.

  > Câu hỏi cho lớp: trong các property này, ô nhập của mình cần những gì?
- Thời lượng: 1 phút
- Ví dụ: có (ảnh TextField và panel property)
- Câu hỏi hay gặp: None.
- Hình: `../assets/screens/textfield-properties.webp`
- 🎨 Visual hint: REAL. Ảnh canvas và panel property bên phải; ba dòng chú thích bên trái.

---

### 30 · DIAGRAM · Dựng một button set
- Kicker: Ví dụ
- Title: Dựng một button set
- On-slide:
  - Variant: Style, Size, State
  - Property: Label, Has icon
  - Variable: color/action/fill
- Speaker notes:

  > Giờ chúng ta ghép mọi thứ lại và dựng một button set hoàn chỉnh.

  > Mỗi phần lo một việc:

  - Variant: Style có Primary, Secondary, Ghost. Size có S, M, L. State có Default, Hover, Pressed, Disabled
  - Property: Label là text, Has icon là boolean
  - Variable: màu lấy từ color/action/fill và color/action/text, padding ngang lấy từ space/button/x

  > Hover là một state của cùng nút đó, không phải một component riêng. Tách Hover thành component riêng thì sửa nút chính xong lại phải sửa thêm lần nữa.

  - Demo trong Figma: thêm property State, tạo variant Hover. Gắn color/action/fill cho variant. Lấy một instance ra và chuyển qua các state.

  > Câu hỏi cho lớp: nút chính của mình đã đủ những state nào?
- Thời lượng: 2 phút
- Ví dụ: bản nháp (button set)
- Câu hỏi hay gặp: Có phải làm hết 36 tổ hợp không? Không, buổi này chỉ cần một chiều.
- Hình: `../assets/ui-foundations-figma-button-set.html`
- 🎨 Visual hint: SCHEMATIC. Lưới nút theo ba Style và bốn State ở size M; danh sách property và variable bên phải.

---

### 31 · NUMBERED · Ba phím tắt đáng nhớ
- Kicker: Tham khảo
- Title: Ba phím tắt đáng nhớ
- On-slide:
  - Shift A: thêm auto layout
  - Option K: tạo component
  - Cmd D: nhân bản variant
- Speaker notes:

  > Từ đầu buổi, chúng ta lặp lại vài thao tác khá nhiều lần. Ba phím này giúp làm nhanh hơn:

  - Shift A: thêm auto layout, Figma bọc các layer đang chọn vào một khung
  - Option K: tạo component từ layer đang chọn, trên Windows là Ctrl Alt K
  - Cmd D: nhân bản variant đang chọn, trên Windows là Ctrl D

  > Không cần nhớ thêm phím nào khác cho buổi này. Dùng quen ba phím này trước đã.

  - Demo trong Figma: bấm lần lượt Shift A, Option K, Cmd D trên một layer nháp.

  > Câu hỏi cho lớp: phím nào mình chưa dùng bao giờ?
- Thời lượng: 0,5 phút
- Ví dụ: Không cần. Slide tham khảo.
- Câu hỏi hay gặp: Có phím đổi tên layer không? Không có phím riêng, dùng bấm đúp.
- 🎨 Visual hint: TYPOGRAPHIC. Ba thẻ cùng cấp, mỗi thẻ một phím lớn.

---

### 32 · RECAP · Components
- Kicker: Recap · Components
- Title: Ba điều giữ lại
- On-slide:
  - Sửa bản gốc, mọi instance đổi theo
  - Chốt property trước, tạo variant sau
  - Không detach để sửa nhanh
  - Đến lượt bạn: Phần nào trong màn hình của bạn vẫn là bản chép?
- Speaker notes:

  > Trước khi sang breakpoints, chúng ta xem lại phần dài nhất của buổi.

  > Ba điều cần nhớ:

  - Một bản gốc: sửa bản gốc thì các instance đổi theo, trừ phần đã override
  - Property trước, variant sau: quyết định property từ đầu để không phải dựng lại
  - Không detach để sửa nhanh: nội dung nào hay đổi thì cho thành property

  > Chỗ nào chưa rõ thì hỏi luôn ở đây, vì phần sau dùng lại chính những component này ở kích thước thứ hai.

  > Câu hỏi cho lớp: phần nào trong màn hình của mình vẫn là bản chép?
- Thời lượng: 0,5 phút
- Ví dụ: Không cần. Slide tóm tắt.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Ba hàng icon line-art, khung tím nhạt ở cuối.

---

### 33 · SECTION DIVIDER · Breakpoints
- Num: 04
- Kicker: Chuyển phần
- Title: *Breakpoints*
- Sub: Một thiết kế, hai kích thước
- Speaker notes:

  > Component và auto layout đã xong ở một kích thước. Giờ chúng ta cho cùng thiết kế đó chạy ở kích thước thứ hai mà không phải vẽ lại từ đầu.

  > Câu hỏi cho lớp: đã bao giờ mình phải làm thêm bản desktop cho một màn hình mobile chưa, và lần đó bắt đầu từ đâu?
- Thời lượng: 0,5 phút
- Ví dụ: Không cần. Slide chuyển phần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Typographic

---

### 34 · DIAGRAM · Breakpoint là một mode
- Kicker: Cách làm
- Title: Breakpoint là\n*một mode*
- On-slide:
  - Compact dưới 600dp
  - Medium 600 đến 839dp
  - Expanded 840 đến 1199dp
  - Một collection, ba mode
- Speaker notes:

  > Cách quen tay là nhân bản frame mobile, kéo rộng ra rồi sửa từng chỗ. Hai tuần sau, màu nút đổi ở mobile mà desktop vẫn cũ.

  > Figma không tự co theo breakpoint như web. Ở đây, mỗi breakpoint là một frame cộng với một mode của variables:

  - Compact: dưới 600dp, các thẻ xếp một cột
  - Medium: từ 600 đến 839dp, xếp hai cột
  - Expanded: từ 840 đến 1199dp, xếp ba cột

  > Số cột và giá trị đổi bằng hai cách khác nhau. Số cột đổi nhờ auto layout với Fill và min width, còn mode thì đổi giá trị như padding và font size.

  - Demo trong Figma: tạo collection Breakpoint với ba mode Compact, Medium, Expanded. Tạo screen/padding, mỗi mode một giá trị. Nhân bản frame, rồi đặt mode khác cho từng frame trong mục Appearance.

  > Câu hỏi cho lớp: màn hình của mình cần kích thước thứ hai nào trước?
- Thời lượng: 2,5 phút
- Ví dụ: bản nháp (designer nhân bản frame mobile thành desktop; tình huống do chương trình đặt)
- Câu hỏi hay gặp: Có cần đủ ba mode không? Với hai kích thước thì hai mode là đủ; mode thứ ba có thể thêm sau.
- Hình: `../assets/diagrams/breakpoints-modes.html`
- 🎨 Visual hint: SCHEMATIC. `assets/diagrams/breakpoints-modes.html`: ba frame (Compact một cột, Medium hai cột, Expanded ba cột) và node Breakpoint (cam) nối nét đứt tới từng frame.

---

### 35 · DIAGRAM · Một pricing card, hai kích thước
- Kicker: Ví dụ
- Title: Một pricing card, hai kích thước
- On-slide:
  - Cấu trúc: dọc, gap 16, CTA Fill
  - Property: Highlighted, Period, Plan
  - Breakpoint: ba card ngang hoặc dọc
- Speaker notes:

  > Chúng ta thử ngay trên một pricing card: cùng một component, dùng ở hai kích thước.

  > Trên slide có ba phần, đều là những thứ đã học:

  - Cấu trúc: card xếp dọc, gap 16, nút CTA để Fill
  - Property: Highlighted là boolean, Period là text, Plan là variant gồm Free, Pro, Team
  - Breakpoint: Expanded có ba card ngang, Compact có ba card dọc, mode đổi padding

  > Chỉ có một PricingCard cho cả hai kích thước. Nếu phải tạo thêm PricingCard Mobile, thường là vì auto layout bên trong chưa đủ linh hoạt.

  - Demo trong Figma: đặt ba card trong một khung bật Wrap, mỗi card Fill và có min width. Kéo khung hẹp rồi rộng để xem số cột đổi. Sau đó đổi mode để padding đổi.

  > Câu hỏi cho lớp: thẻ nào của mình phải đổi cách xếp khi màn hình rộng ra?
- Thời lượng: 2,5 phút
- Ví dụ: bản nháp (pricing card)
- Câu hỏi hay gặp: Số cột đổi nhờ mode không? Không, nhờ auto layout với Fill và min width.
- Hình: `../assets/ui-foundations-figma-pricing-card.html`
- 🎨 Visual hint: SCHEMATIC. Ba card ngang ở Expanded, ba card dọc ở Compact; danh sách property bên phải.

---

### 36 · RECAP · Breakpoints
- Kicker: Recap · Breakpoints
- Title: Ba điều giữ lại
- On-slide:
  - Mỗi kích thước là một frame đặt một mode
  - Mode đổi giá trị, không đổi chiều rộng frame
  - Sửa ở component và variables, không sửa từng frame
  - Đến lượt bạn: Ở kích thước thứ hai, chỗ nào còn vỡ?
- Speaker notes:

  > Trước khi sang handoff, chúng ta xem lại cách làm hai kích thước.

  > Ba điều cần nhớ:

  - Frame cộng mode: mỗi kích thước là một frame được đặt một mode
  - Mode đổi giá trị: padding, font size đổi theo mode, còn chiều rộng frame thì không
  - Sửa ở gốc: sửa component và variables, không sửa riêng từng frame

  > Nếu một chỗ chỉ sai ở một kích thước, xem lại auto layout và giá trị của mode đó trước khi chỉnh tay trên frame.

  > Câu hỏi cho lớp: ở kích thước thứ hai, chỗ nào trong màn hình của mình còn vỡ?
- Thời lượng: 0,5 phút
- Ví dụ: Không cần. Slide tóm tắt.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Ba hàng icon line-art, khung tím nhạt ở cuối.

---

### 37 · SECTION DIVIDER · Handoff
- Num: 05
- Kicker: Chuyển phần
- Title: *Handoff*
- On-slide:
  - Từ file Figma đến người dựng sản phẩm
- Speaker notes:

  > File đã dựng xong, nhưng người dùng file tiếp theo là developer. Phần cuối nói về lúc họ mở file ra và đọc nó.

  > Câu hỏi cho lớp: lần gần nhất bàn giao file, developer đã hỏi lại mình điều gì?
- Thời lượng: 0,5 phút
- Ví dụ: Không cần. Slide chuyển phần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Typographic

---

### 38 · NUMBERED · What is Dev Mode · Dev Mode là gì
- Kicker: Định nghĩa
- Title: Dev Mode là gì
- On-slide:
  - Ai dùng được: từ gói Professional
  - Developer thấy: số đo, code, variable
  - Auto layout 2026: gần flexbox hơn
- Speaker notes:

  > Developer không xem file giống chúng ta. Họ mở Dev Mode, chế độ xem dành cho người dựng sản phẩm.

  > Ba điều cần biết về Dev Mode:

  - Ai dùng được: từ gói Professional trở lên, gói Starter không có
  - Developer thấy gì: số đo, code snippet và tên variable của từng layer, nên bớt phải hỏi lại designer
  - Auto layout 2026: gần flexbox hơn, nên code đọc từ Dev Mode khớp thuộc tính flexbox hơn

  > Tên layer và tên variable là thứ developer đọc. Một layer tên Frame 427 không nói được gì, còn color/action/fill thì họ biết ngay phải dùng token nào.

  - Demo trong Figma: bật Dev Mode bằng Shift D. Chọn một layer, xem số đo, code và tên variable.

  > Câu hỏi cho lớp: nếu developer mở file của mình bây giờ, họ đọc được gì từ tên layer?
- Thời lượng: 1,5 phút
- Ví dụ: Không cần. Slide định nghĩa.
- Câu hỏi hay gặp: Gói Starter dùng Dev Mode được không? Không.
- 🎨 Visual hint: TYPOGRAPHIC. Ba thẻ cùng cấp: Ai dùng được, Developer thấy gì, Auto layout 2026.

---

### 39 · COMPARE · Checklist trước khi bàn giao
- Kicker: Cách làm
- Title: Checklist trước khi bàn giao
- On-slide:
  - Cấu trúc: tên layer, page đã chốt, không nháp lẫn
  - Giá trị: variables, không detach, đủ trạng thái
- Speaker notes:

  > Biết developer nhìn thấy gì rồi, trước khi gửi file chúng ta rà lại hai nhóm.

  > Mỗi nhóm có ba điều:

  - Cấu trúc: layer đặt tên theo vai trò, có page riêng cho bản đã chốt, không còn frame nháp lẫn vào
  - Giá trị: màu và spacing lấy từ variables, không còn instance bị detach, component có đủ trạng thái

  > Đây là checklist tổng hợp cho buổi này, không phải chuẩn chính thức của Figma. Team đã có checklist riêng thì dùng của team, rồi thêm điều nào còn thiếu.

  > File đạt khi cả sáu điều đều trả lời được là có.

  - Demo trong Figma: rà file vừa demo theo sáu điều trên slide.

  > Câu hỏi cho lớp: trong sáu điều này, file của mình chưa đạt điều nào?
- Thời lượng: 1,5 phút
- Ví dụ: có (file mẫu xấu: tám lỗi là mặt trái của checklist)
- Câu hỏi hay gặp: Checklist này có chính thức không? Không, là tổng hợp.
- 🎨 Visual hint: Two-column compare: Cấu trúc và Giá trị, mỗi bên ba dòng.

---

### 40 · NUMBERED · Bốn câu hỏi trước khi kết
- Kicker: Kiểm tra nhanh
- Title: Bốn câu hỏi trước khi kết
- On-slide:
  - Variables: blue-500 hay color/action/fill?
  - Auto layout: cha Hug và con Fill gây ra gì?
  - Component: đổi chữ mà không detach dùng gì?
  - Breakpoint: đổi mode có đổi chiều rộng frame không?
- Speaker notes:

  > Mỗi phần đã học có một câu hỏi. Cả lớp trả lời trước, sau đó chúng ta mới xem đáp án.

  > Đáp án cho bốn câu:

  - Variables: dùng color/action/fill, vì component chỉ nên dùng variable theo vai trò. Khi đổi blue-500 sang màu khác, component không phải sửa
  - Auto layout: cha chờ con, con chờ cha, nên chữ bị cắt. Sửa bằng cách cho cha Fixed hoặc Fill, hoặc cho con Hug
  - Component: dùng text property, không detach
  - Breakpoint: không. Mode chỉ đổi giá trị của variable, còn chiều rộng frame vẫn phải tự đặt

  > Câu nào nhiều người trả lời khác nhau thì mở lại file mẫu và làm lại thao tác đó, đừng chỉ đọc đáp án.

  > Câu hỏi cho lớp: trong bốn câu, câu nào mình chưa chắc?
- Thời lượng: 2 phút
- Ví dụ: Không cần. Slide kiểm tra.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: TYPOGRAPHIC. Bốn thẻ cùng cấp, mỗi thẻ một câu hỏi.

---

### 41 · PRACTICE · Hoàn thiện file
- Kicker: Practice
- Title: Hoàn thiện\n*file của bạn*
- On-slide:
  - Hoàn thiện file
  - Làm bốn phần trên file của bạn
  - Rà màu và spacing gõ tay
  - Kiểm tra component ở hai kích thước
  - Đặt tên layer còn sót
  - Gửi lại
  - Link file Figma, quyền xem
  - Ba chỗ còn cần sửa
  - Cách sửa cho từng chỗ
  - Gửi trước buổi Design System
- Speaker notes:

  > Từ đầu buổi đến giờ chúng ta làm trên file mẫu. Bài tập là làm lại trên file concept của mình.

  > Có hai việc:

  - Hoàn thiện file: làm đủ variables, auto layout, component và breakpoint. Sau đó rà màu và spacing còn gõ tay, kiểm tra component ở hai kích thước, và đặt tên cho những layer còn tên mặc định
  - Gửi lại: link file Figma với quyền xem, ba chỗ còn cần sửa và cách sửa cho từng chỗ

  > Gửi trước buổi Design System, vì buổi đó dùng lại chính file này.

  > File đạt khi page và tên layer rõ, màu và spacing lấy từ variables, và có một component set chạy được ở hai kích thước.

  > Câu hỏi cho lớp: mình sẽ bắt đầu từ phần nào?
- Thời lượng: 0,5 phút
- Ví dụ: Không cần. Slide giao bài tập.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: TWO CARDS. Card 1 "Hoàn thiện file" (bốn bullet), card 2 "Gửi lại" (bốn bullet); mỗi card có icon outline.

---

### 42 · END · Viết một lần, dùng nhiều chỗ
- Kicker: Kết thúc
- Title: Viết *một lần*,\ndùng nhiều chỗ
- On-slide:
  - UI Foundations: Building in Figma
- Speaker notes:

  > Variables, auto layout và component có một điểm chung: viết một lần, dùng ở nhiều chỗ. File làm hôm nay sẽ là đầu vào của buổi Design System.

  > Cảm ơn cả lớp. Guide dọn file và file mẫu sẽ được gửi sau buổi.

  > Câu hỏi cho lớp: ngày mai mở file của mình ra, việc đầu tiên sẽ sửa là gì?
- Thời lượng: 0,5 phút
- Ví dụ: Không cần. Slide kết.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: End layout, light paper-deeper background.
