---
title: "UI Foundations: Building in Figma"
lesson_file: "ui-foundations-figma-lesson.md"
level: "Beginner"
slide_count: 45
duration: "60 min"
status: draft
built_deck: "https://claude.ai/artifact/LGLDrbqwhnSiXAHq955s1F"
last_synced: 2026-12-19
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

**Slide structure:** 45 slide, khớp thứ tự deck: COVER, AGENDA, năm phần (mỗi phần mở bằng SECTION DIVIDER; auto layout, components và breakpoints kết bằng RECAP), quick check, PRACTICE, END. Người dạy demo trong Figma theo từng slide; thời lượng nằm trong speaker notes, tổng 57 phút và 3 phút dự phòng.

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

  - Hôm nay chúng ta dựng concept đã chọn thành một file Figma mà người khác mở lên là hiểu.
  - Bạn đã có concept, decision sheet và token set từ buổi UI Fundamentals, nên hôm nay không bàn lại vì sao chọn giá trị nào.
  - Buổi dài sáu mươi phút: mỗi slide đi kèm phần làm trực tiếp trong Figma, bạn làm trên file của mình sau buổi.

  Thời lượng: 1 phút.

  > Câu hỏi cho bạn: bạn đã mở file của mình và token set chưa?
- Ví dụ: Không cần. Slide mở đầu.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Cover layout, fixed. White left panel with year line, stage label, title (accent on line 2) and subtitle. Right panel is the real photo with dark gradient overlay, name and three credential lines bottom-left.

---

### 02 · AGENDA · Nội dung buổi học
- Kicker: Agenda
- Title: Nội dung\n*buổi học*
- On-slide:
  - 01
  - File check
  - 02
  - Variables
  - 03
  - Auto layout
  - 04
  - Components
  - 05
  - Breakpoints
  - 06
  - Handoff
- Speaker notes:

  - Buổi có năm phần.

  1. Variables

  - Chuyển token set thành giá trị có tên, chín phút.

  2. Auto layout

  - Dựng màn hình tự co giãn, mười sáu phút.

  3. Components

  - Biến phần tử lặp lại thành component, mười tám phút.

  4. Breakpoints

  - Cho cùng một thiết kế chạy ở hai kích thước, sáu phút.

  5. Handoff

  - Dev Mode và checklist trước khi gửi file, bốn phút.
  - Thứ tự này có lý do: auto layout lấy spacing từ variables, còn breakpoint dùng mode của chính những variables đó.

  Thời lượng: 1 phút.

  > Câu hỏi cho bạn: trong năm phần, phần nào bạn thấy lạ nhất?
- Ví dụ: Không cần. Slide agenda.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Typographic

---

### 03 · SECTION DIVIDER · Variables
- Num: 02
- Kicker: Chuyển phần
- Title: *Variables*
- Sub: Từ ba mã màu gõ tay đến một giá trị có tên
- Speaker notes:

  - Chúng ta bắt đầu từ chỗ nhỏ nhất: một giá trị chỉ nên viết ra một lần.

  Thời lượng: 0,5 phút.

  > Câu hỏi cho bạn: bạn đã nghe tới variables trong Figma chưa?

  > Câu hỏi cho bạn: theo bạn, variable là gì?

  > Câu hỏi cho bạn: bạn nghĩ nó giúp được việc gì trong file của mình?
  - Chúng ta xem một màn hình mẫu trước.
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

  - Màn hình này có ba nút cam. Nhìn bằng mắt thì cùng một màu, nhưng mã là E8590C, E8590D và E75A0C.
  - Đó là ba giá trị gõ tay: đổi màu thương hiệu thì phải sửa riêng từng chỗ.
  - Sửa đến chỗ thứ tư là dễ sót, vì không có gì cho biết còn chỗ nào dùng màu đó.
  - Chữ xám cũng có ba mã gần giống nhau: 333333, 3A3A3A và 2F2F2F.
  - File mẫu này dựng sẵn các lỗi người mới hay gặp, những lỗi khác sẽ lộ ra ở các phần sau.

  Demo trong Figma (cả slide 1,5 phút):

  - Chọn lần lượt ba nút cam và đọc mã Fill.
  - Chọn cả ba nút, xem mục Selection colors liệt kê ba mã.

  > Câu hỏi cho bạn: trong file của bạn, màu nào đang được gõ tay ở nhiều chỗ?
- Ví dụ: có (file mẫu xấu: ba nút cam)
- Câu hỏi hay gặp: Nhìn bằng mắt thì giống nhau, sao vẫn coi là sai? Vì mắt không phân biệt được E8590C và E8590D, nhưng việc đổi màu hàng loạt thì cần biết chính xác chỗ nào dùng giá trị nào.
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

  - Figma có sáu loại variable, hôm nay chúng ta dùng hai.

  1. Color

  - Dùng cho vai trò màu: fill, stroke, màu chữ.

  2. Number

  - Dùng cho padding, gap, bo góc và cỡ chữ. Spacing không cần style riêng, number là đủ.

  3. Bốn loại còn lại

  - String, boolean, timing và easing: biết là có, hôm nay chưa dùng.
  - Mỗi variable có scope, tức là nó chỉ hiện ở đúng loại thuộc tính. Ví dụ variable spacing chỉ hiện ở gap và padding.
  - Đặt scope sớm thì panel chọn variable gọn hơn và ít gắn nhầm.

  Demo trong Figma (cả slide 1,5 phút):

  - Mở panel Variables, bấm tạo variable để thấy các loại.
  - Tạo space/16 kiểu number, mở phần scope và chỉ bật Gap và Padding.

  > Câu hỏi cho bạn: trong token set của bạn, giá trị nào là color, giá trị nào là number?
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

  - Hai thứ này dùng chung được, không phải chọn một.

  1. Styles

  - Gom nhiều thuộc tính vào một tên, ví dụ text style gồm font, cỡ chữ và line height.
  - Style không alias sang style khác được.

  2. Variables

  - Một giá trị có tên, có alias và có mode.
  - Variable gắn được vào text style và color style.
  - Quy tắc cho hôm nay: giá trị đơn như màu, spacing, cỡ chữ thì đặt variable. Nhóm thuộc tính của chữ vẫn có thể là text style, lấy cỡ chữ từ variable.

  Demo trong Figma (cả slide 1 phút):

  - Tạo một text style, rồi gắn variable cỡ chữ vào style đó.

  > Câu hỏi cho bạn: trong file của bạn, thứ nào đang là style mà nên là variable?
- Ví dụ: Không cần. Slide so sánh khái niệm.
- Câu hỏi hay gặp: Có phải bỏ styles không? Không, styles vẫn dùng cho nhóm thuộc tính.
- 🎨 Visual hint: Two-column compare: Styles và Variables, mỗi bên ba dòng.

---

### 07 · IMAGE · Panel Variables
- Kicker: Trong Figma
- Title: Panel Variables
- On-slide:
  - Collections: Colors, Radius, Sizings, Spacing, Themes
  - Groups: primary, secondary, info...
  - Alias: contrast-text là alias của white/main
- Speaker notes:

  - Đây là panel Variables của một file design system mẫu.

  1. Collections

  - Bên trái là danh sách collection: Colors, Radius, Sizings, Spacing, Themes.

  2. Groups

  - Trong mỗi collection, variable được gom theo vai trò như primary, success, error.

  3. Alias

  - Dòng contrast-text hiện white/main thay vì mã màu. Đó là alias: đổi white/main thì mọi chỗ dùng nó đổi theo.

  Demo trong Figma (cả slide 3 phút):

  - Tạo collection Primitives với blue-500.
  - Tạo collection Semantic với color/action/fill, alias sang blue-500.
  - Gắn color/action/fill cho ba nút cam.
  - Đổi giá trị blue-500, ba nút đổi theo.

  > Câu hỏi cho bạn: token set của bạn có năm nhóm giá trị thì bạn chia thành những collection nào?
- Ví dụ: có (ảnh chụp từ file design system mẫu của người hướng dẫn)
- Câu hỏi hay gặp: None.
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

  1. Bốn nhóm style

  - Text, Color, Effect và Layout guide.

  2. Text style desktop

  - Từ h1 cỡ 64 đến caption cỡ 12, mỗi style gom font, cỡ chữ và line height.

  3. Nút cộng

  - Menu tạo năm loại style, có thêm Animation.

  Demo trong Figma (cả slide 1,5 phút):

  - Bỏ chọn mọi layer để thấy Styles ở panel bên phải.
  - Bấm dấu cộng, xem các loại style.

  > Câu hỏi cho bạn: trong file của bạn đang có những style nào?
- Ví dụ: có (ba ảnh chụp từ file design system mẫu)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: REAL. Ba ảnh chụp xếp ngang, mỗi ảnh một chú thích ngắn.

---

### 09 · SECTION DIVIDER · Auto layout
- Num: 03
- Kicker: Chuyển phần
- Title: Auto\n*layout*
- Sub: Layout co giãn theo luật, không theo đặt tay
- Speaker notes:

  - Auto layout giúp màn hình tự sắp lại khi nội dung hay kích thước đổi. Spacing sẽ lấy từ variables vừa tạo.

  Thời lượng: 0,5 phút.

  > Câu hỏi cho bạn: bạn đã dùng auto layout bao giờ chưa?

  > Câu hỏi cho bạn: theo bạn, auto layout khác đặt tay ở chỗ nào?

  > Câu hỏi cho bạn: bạn đã gặp lúc nào đổi chữ mà cả bố cục bị lệch chưa?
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

  - Ở file mẫu, hàng “Nhắc tôi trước 30 phút” bị cắt còn “Nhắc tôi trước 3”. Lý do nằm ở cách mỗi khung quyết định kích thước.

  1. Fixed

  - Một con số cố định, ví dụ 120. Gõ số vào ô width hoặc kéo tay là layer thành Fixed.

  2. Hug

  - Ôm theo nội dung bên trong, như nút hay chip.

  3. Fill

  - Lấp đầy phần còn lại của khung cha, và chỉ có khi khung cha dùng auto layout.

  4. Hug + Fill

  - Cha chờ con, con chờ cha, nên chữ bị cắt mà Figma không báo lỗi.
  - Cách sửa: cha để Fixed hoặc Fill, hoặc con để Hug.

  Demo trong Figma (cả slide 2,5 phút):

  - Chọn hàng “Nhắc tôi trước 30 phút”, cho khung cha Hug và chữ Fill để chữ bị cắt.
  - Đổi khung cha sang Fixed, chữ hiện đủ.

  > Câu hỏi cho bạn: trong màn hình của bạn, khung nào đang Hug mà bên trong có con Fill?
- Ví dụ: có (file mẫu xấu: hàng "Nhắc tôi trước 30 phút")
- Câu hỏi hay gặp: Vì sao Fill không hiện trong panel? Vì khung cha chưa phải auto layout, hoặc layer con đang ở Ignore auto layout (trước đây gọi là absolute position).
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

  - Trong phần Auto layout, bấm mũi tên cạnh con số ở ô W hoặc H để mở menu này.

  1. Mở menu

  - Mũi tên nhỏ nằm ngay cạnh con số.

  2. Ba kiểu kích thước

  - Fixed width, Hug contents và Fill container. Dấu tích cho biết kiểu đang dùng.

  3. Min và max

  - Add min width và Add max width nằm cùng menu, nên con vẫn để Fill mà có giới hạn.
  - Ví dụ nút Fill đặt min 160 và max 400: khung hẹp thì nút dừng ở 160, khung rộng thì dừng ở 400.
  - Trên màn hình nhỏ, con Fill thiếu min width là chỗ chữ và nút hay bị bóp.

  Demo trong Figma (cả slide 2 phút):

  - Bấm mũi tên ở ô W, chuyển qua Fixed, Hug, Fill.
  - Chọn Add min width, nhập 160.

  > Câu hỏi cho bạn: khung nào trong concept của bạn đang Fill mà chưa có min?
- Ví dụ: có (ảnh chụp menu Resizing của một frame Fill)
- Câu hỏi hay gặp: None.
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

  - Một nút Fill có min 160 và max 400, đặt trong ba khung rộng 192, 320 và 560.
  - Khung hẹp thì nút dừng ở 160, khung vừa thì lấp đầy, khung rộng thì dừng ở 400.
  - Padding cũng đặt một kích thước tối thiểu: padding 30 mỗi bên thì khung không hẹp hơn 60.

  Demo trong Figma (cả slide 1,5 phút):

  - Đặt nút Fill, min 160, max 400.
  - Kéo khung cha ở ba chiều rộng 192, 320, 560.

  > Câu hỏi cho bạn: nút nào của bạn cần cả min lẫn max?
- Ví dụ: bản nháp (nút Fill trong ba khung cha 192, 320, 560; số liệu do chương trình đặt)
- Câu hỏi hay gặp: Bản auto layout mới có đổi cách Hug và Fill chạy không? Đang cần kiểm trong app; kết luận được ghi vào lesson trước khi dạy.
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

  - Panel Auto layout nhìn từ trên xuống.

  1. Flow

  - Hướng sắp xếp các con, nút mũi tên cong là Wrap.

  2. Resizing

  - W 960 theo số, H 252 là Hug.

  3. Alignment, Gap, Padding

  - Lưới chín ô để căn, gap 24 giữa các con, padding 40.

  Demo trong Figma (cả slide 1,5 phút):

  - Chọn ba layer, bấm Shift A.
  - Đổi Flow dọc và ngang.
  - Gắn variable spacing cho Gap và Padding.

  > Câu hỏi cho bạn: khi mở file của mình, bạn chỉnh mục nào trong panel này nhiều nhất?
- Ví dụ: có (ảnh chụp panel Auto layout)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: REAL. Ảnh chụp panel Auto layout bên phải; ba dòng chú thích bên trái.

---

### 14 · DIAGRAM · Wrap cho danh sách tag
- Kicker: Cách làm
- Title: Wrap cho danh sách tag
- On-slide:
  - Không Wrap: tất cả trên một hàng
  - Wrap: xuống dòng khi hết chỗ
- Speaker notes:

  - Danh sách tag trong khung hẹp.

  1. Không Wrap

  - Hết chỗ thì tag bị đẩy ra ngoài khung.

  2. Wrap

  - Tag xuống dòng và khoảng cách vẫn đều.
  - Cùng nhóm này có gap tự động: Between, Around, Evenly.

  Demo trong Figma (cả slide 1 phút):

  - Thu hẹp danh sách tag để tag tràn ra ngoài.
  - Bật Wrap, tag xuống dòng.

  > Câu hỏi cho bạn: danh sách nào của bạn dài ra khi có thêm dữ liệu?
- Ví dụ: bản nháp (danh sách tag trong khung hẹp)
- Câu hỏi hay gặp: Wrap khác gì tạo hai hàng? Hai hàng thủ công không tự xuống dòng khi nội dung đổi.
- 🎨 Visual hint: SCHEMATIC. Hai thẻ: khung có tag tràn và khung có tag xuống hai hàng.

---

### 15 · IMAGE · Auto layout và Wrap
- Kicker: Trong Figma
- Title: Auto layout và Wrap
- On-slide:
  - Wrap: con xuống dòng khi hết chỗ
  - Hai ô Gap: ngang và dọc
  - Resizing W Fill, H Hug; Padding
- Speaker notes:

  - Đây là panel Auto layout của một danh sách tag.

  1. Wrap

  - Nút mũi tên cong ở cuối hàng Flow. Bật lên thì các con xuống dòng khi hết chỗ, thay vì bị đẩy ra ngoài khung.
  - Đừng tạo nhiều hàng thủ công, nội dung đổi là hỏng.

  2. Hai ô Gap

  - Một ô cho khoảng cách ngang giữa các con, một ô cho khoảng cách dọc giữa các hàng. Cả hai đang là 12.

  3. Resizing và Padding

  - W 360 Fill, H 114 Hug: thêm tag thì khung cao thêm.
  - Gap và padding là hai chỗ nên gắn variable spacing đầu tiên.

  Demo trong Figma (cả slide 1,5 phút):

  - Đặt hai ô Gap là 12.
  - Thêm một tag, khung cao thêm theo Hug.

  > Câu hỏi cho bạn: danh sách nào trong concept của bạn cần Wrap?
- Ví dụ: có (ảnh chụp panel Auto layout với Wrap bật)
- Câu hỏi hay gặp: None.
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

  - Badge “10% OFF” trên thẻ này được ghim ở góc ảnh.

  1. Layer được chọn

  - Badge nằm trong một khung auto layout.

  2. Ignore auto layout

  - Nút cạnh ô Y. Bật lên thì badge rời khỏi flow và không đẩy các item khác. Tên cũ là absolute position.

  3. Constraints

  - Left và Top: badge giữ nguyên khoảng cách tới cạnh trái và cạnh trên khi khung đổi kích thước.
  - Hai cách giải hai bài toán khác nhau: constraints neo vào cạnh, còn auto layout xếp các phần tử lần lượt theo luật.

  Demo trong Figma (cả slide 1,5 phút):

  - Thêm badge vào thẻ sản phẩm, badge đẩy các item khác.
  - Bật Ignore auto layout, đặt constraints Right và Top.

  > Câu hỏi cho bạn: phần tử nào trong concept của bạn nên ghim vào một góc?
- Ví dụ: có (ảnh chụp badge trên thẻ sản phẩm)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: REAL. Ảnh panel Position, hai khung đỏ quanh nút Ignore và mục Constraints (`assets/screens/constraints-ignore-where.png`).

---

### 17 · COMPARE · Constraints và auto layout
- Kicker: So sánh
- Title: Constraints và auto layout
- On-slide:
  - Constraints: neo vào cạnh khung cha
  - Auto layout: sắp xếp theo luật
- Speaker notes:

  1. Constraints

  - Neo phần tử tự do vào cạnh khung cha, hợp với badge và nút nổi.

  2. Auto layout

  - Xếp các phần tử lần lượt theo luật, hợp với danh sách, nút và thẻ.

  Demo trong Figma (cả slide 1 phút):

  - Kéo rộng thẻ, so badge ghim góc với các item trong flow.

  > Câu hỏi cho bạn: phần tử nào của bạn đang đặt tay mà nên theo luật?
- Ví dụ: Không cần. Slide so sánh khái niệm.
- Câu hỏi hay gặp: Dùng cái nào trước? Danh sách và thẻ dùng auto layout; phần tử nổi dùng constraint.
- 🎨 Visual hint: Two-column compare: Constraints và Auto layout, mỗi bên ba dòng.

---

### 18 · NUMBERED · Layout guide và lưới 8
- Kicker: Cách làm
- Title: Layout guide và lưới 8
- On-slide:
  - Grid: ô vuông đều
  - Columns: cột của màn hình
  - Rows: hàng và baseline
- Speaker notes:

  - Layout guide là tên mới của layout grid. Nó chỉ để nhìn, không ép layout.

  1. Grid

  - Ô vuông đều, để đối chiếu khoảng cách với thang 8.

  2. Columns

  - Cột của màn hình, để căn khối nội dung.

  3. Rows

  - Hàng ngang, để căn chữ theo baseline.

  Demo trong Figma (cả slide 1 phút):

  - Thêm layout guide cho frame.
  - Chuyển giữa Grid, Columns bốn cột và Rows.

  > Câu hỏi cho bạn: màn hình của bạn cần lưới cột nào?
- Ví dụ: Không cần. Slide giới thiệu tính năng.
- Câu hỏi hay gặp: Layout guide có tự căn khối không? Không, chỉ là hướng dẫn nhìn.
- 🎨 Visual hint: TYPOGRAPHIC. Ba thẻ cùng cấp: Grid, Columns, Rows.

---

### 19 · DIAGRAM · Dựng một settings row
- Kicker: Ví dụ
- Title: Dựng một settings row
- On-slide:
  - Layer: ngang, Label Fill, Control Hug
  - Property: boolean, instance swap, variant
- Speaker notes:

  - Một dòng cài đặt có nhãn bên trái và công tắc bên phải.

  1. Layer

  - Label để Fill, Control để Hug, nên chữ dài thì Control vẫn nằm bên phải.

  2. Property và variable

  - Description là boolean, Control là instance swap, State là variant. Padding và màu lấy từ variables.

  Demo trong Figma (cả slide 1,5 phút):

  - Tạo nhãn và công tắc, bấm Shift A.
  - Cho Label Fill, Control Hug.
  - Nhập nhãn thật dài rồi kéo khung.

  > Câu hỏi cho bạn: trong concept của bạn, dòng nào có cấu trúc giống dòng này?
- Ví dụ: bản nháp (settings row)
- Câu hỏi hay gặp: Vì sao Label Fill? Để Control không bị đẩy xuống khi chữ dài.
- 🎨 Visual hint: SCHEMATIC. Hai thẻ: cấu trúc layer và property cùng variable.

---

### 20 · RECAP · Auto layout
- Kicker: Recap · Auto layout
- Title: Recap
- On-slide:
  - Mỗi trục chỉ một bên quyết định kích thước
  - Min, max và Wrap để chịu được màn hình hẹp
  - Thứ cần ghim thì bật Ignore auto layout
  - Đến lượt bạn: Khung nào trong màn hình của bạn vẫn còn đặt tay?
- Speaker notes:

  - Chúng ta dừng một chút trước khi sang component.

  1. Hug, Fill, Fixed

  - Mỗi trục chỉ nên có một bên quyết định kích thước.

  2. Min, max và Wrap

  - Để khung chịu được màn hình hẹp và nội dung dài.

  3. Ngoài flow

  - Thứ cần ghim thì bật Ignore auto layout rồi đặt constraints.
  - Còn chỗ nào chưa rõ thì bạn hỏi luôn.

  Thời lượng: 0,5 phút.

  > Câu hỏi cho bạn: khung nào trong màn hình của bạn vẫn còn đặt tay?
- Ví dụ: Không cần. Slide tóm tắt.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Ba hàng icon line-art, khung tím nhạt ở cuối.

---

### 21 · SECTION DIVIDER · Components
- Num: 04
- Kicker: Chuyển phần
- Title: *Components*
- Sub: Dựng một lần, dùng nhiều chỗ
- Speaker notes:

  - Phần dài nhất của buổi. Chúng ta dùng lại chính màn hình vừa dựng.

  Thời lượng: 0,5 phút.

  > Câu hỏi cho bạn: bạn đã tạo component trong Figma chưa?

  > Câu hỏi cho bạn: theo bạn, component là gì?

  > Câu hỏi cho bạn: trong màn hình của bạn, phần tử nào đang được chép đi chép lại?
- Ví dụ: Không cần. Slide chuyển phần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Typographic

---

### 22 · NUMBERED · What is main component · Main component là gì?
- Kicker: Định nghĩa
- Title: Main component là gì?
- On-slide:
  - What: bản gốc của một component
  - Why: sửa một lần, mọi instance đổi theo
  - When: phần tử xuất hiện từ hai lần
- Speaker notes:

  - Main component là bản gốc, các bản dùng ở màn hình là instance.

  1. What

  - Một layer được biến thành component, để ở page Components.
  - Mỗi instance giữ liên kết với bản gốc, chỉ đổi phần riêng của nó, ví dụ chữ Save hay Cancel.

  2. Why

  - Sửa một lần thay vì sửa từng chỗ.

  3. When

  - Phần tử xuất hiện từ hai lần trở lên. Chỉ dùng một lần thì thường chưa cần.

  Demo trong Figma (cả slide 1 phút):

  - Mở page Components, chỉ bản gốc và một instance trên màn hình.

  > Câu hỏi cho bạn: phần tử nào trong concept của bạn xuất hiện từ hai lần trở lên?
- Ví dụ: có (file mẫu xấu: component Button không ai dùng)
- Câu hỏi hay gặp: Phần tử dùng một lần có cần component không? Thường chưa cần.
- 🎨 Visual hint: TYPOGRAPHIC. Ba thẻ What, Why, When, mỗi thẻ một ý.

---

### 23 · IMAGE · Nút Create component
- Kicker: Trong Figma
- Title: Nút Create component
- On-slide:
  - Chọn một khung đã dựng xong
  - Biểu tượng bốn hình thoi cạnh tên layer
  - Option K cũng tạo component
- Speaker notes:

  - Đây là chỗ tạo component trong Figma.

  1. Chọn layer

  - Chọn khung đã dựng xong, ví dụ thẻ Vertical Card này.

  2. Biểu tượng bốn hình thoi

  - Ở đầu panel Design, cạnh tên layer. Bấm vào thì khung thành main component và chuyển màu tím trong panel Layers.

  3. Phím tắt

  - Option K, trên Windows là Ctrl Alt K.

  Demo trong Figma (cả slide 1,5 phút):

  - Chọn thẻ đã dựng, bấm biểu tượng bốn hình thoi.
  - Xem layer chuyển màu tím trong panel Layers.

  > Câu hỏi cho bạn: layer nào trong màn hình của bạn đã sẵn sàng thành component?
- Ví dụ: có (ảnh chụp khung Vertical Card được chọn)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: REAL. Ảnh đầu panel Design, khung đỏ quanh biểu tượng Create component (`assets/screens/create-component-where.png`).

---

### 24 · IMAGE · Một bản gốc, nhiều instance
- Kicker: Trong Figma
- Title: Một bản gốc, nhiều instance
- On-slide:
  - Main component: Button
  - Instance: Save, Cancel, Submit
  - Override: mỗi instance chỉ đổi chữ
- Speaker notes:

  1. Main component

  - Button là bản gốc.

  2. Instance

  - Save, Cancel, Submit cùng màu, bo góc và kích thước.

  3. Override

  - Mỗi instance chỉ đổi chữ của riêng nó.

  Demo trong Figma (cả slide 1 phút):

  - Giữ Option và kéo ra ba instance.
  - Đổi chữ thành Save, Cancel, Submit.

  > Câu hỏi cho bạn: nút nào của bạn đang là nhiều bản chép rời nhau?
- Ví dụ: có (ảnh Main và Instance)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: REAL. Ảnh Main và Instance bên phải; ba dòng chú thích bên trái.

---

### 25 · DIAGRAM · Component set và property
- Kicker: Cách làm
- Title: Component set và\n*property*
- On-slide:
  - Variant: chọn một biến thể
  - Boolean: ẩn hoặc hiện
  - Text: nội dung chữ
  - Instance swap: đổi component bên trong
- Speaker notes:

  - Component set gom các biến thể của cùng một nút vào một chỗ.

  1. Variant

  - Chọn một trong nhiều biến thể, ví dụ Size.

  2. Boolean

  - Ẩn hoặc hiện một layer, ví dụ Has icon.

  3. Text

  - Nội dung chữ, ví dụ Label.

  4. Instance swap

  - Đổi component lồng bên trong, ví dụ Icon.
  - Quyết định property trước rồi mới tạo variant, vì thêm sau thường phải làm lại.
  - Chỉ có ẩn và hiện thì dùng Boolean. Từ ba lựa chọn, hoặc nhiều layer đổi cùng lúc, thì dùng Variant.

  Demo trong Figma (cả slide 2 phút):

  - Chọn main component, bấm Add variant.
  - Đặt property Size với ba giá trị S, M, L.

  > Câu hỏi cho bạn: nút của bạn cần property nào trước?
- Ví dụ: có (file mẫu xấu: bốn nút copy)
- Câu hỏi hay gặp: Khi nào dùng Boolean, khi nào dùng Variant? Boolean cho thứ chỉ có hai trạng thái ẩn và hiện; Variant khi có từ ba lựa chọn trở lên hoặc khi nhiều layer đổi cùng lúc.
- 🎨 Visual hint: SCHEMATIC. `assets/diagrams/component-set-properties.html`: component set Button (cam) và bốn node property bên dưới.

---

### 26 · IMAGE · Menu Properties
- Kicker: Trong Figma
- Title: Menu Properties
- On-slide:
  - Dấu cộng cạnh chữ Properties
  - Create property: Variant, Text, Boolean, Instance swap, Slot
  - Expose properties from: Nested instances
- Speaker notes:

  - Đây là chỗ thêm property cho component.

  1. Dấu cộng

  - Cạnh chữ Properties ở đầu panel.

  2. Create property

  - Variant, Text, Boolean, Instance swap và Slot. Slot là chỗ trống để thả nội dung tuỳ ý vào, hôm nay chưa dùng.

  3. Expose properties from

  - Đưa property của một instance bên trong lên component cha, ví dụ đổi chữ của nút ngay từ thẻ.

  Demo trong Figma (cả slide 2 phút):

  - Thêm Boolean Has icon, gắn vào layer icon.
  - Thêm Text Label, gắn vào chữ trên nút.
  - Thử ba property trên một instance.

  > Câu hỏi cho bạn: component nào của bạn cần thêm property đầu tiên?
- Ví dụ: có (ảnh chụp menu Create property của một component)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: REAL. Ảnh menu Create property, khung đỏ quanh dấu cộng và dòng Nested instances (`assets/screens/component-properties-where.png`).

---

### 27 · IMAGE · Một button set thật
- Kicker: Trong Figma
- Title: Một button set thật
- On-slide:
  - Ba chiều: màu, kiểu nút, cỡ
  - Ba cỡ: Large, Medium, Small
  - Hàng cuối: disabled
- Speaker notes:

  - Component Button của một file mẫu, mỗi ô là một variant.

  1. Ba chiều

  - Màu, kiểu nút và cỡ.

  2. Ba cỡ

  - Large, Medium, Small.

  3. Hàng cuối

  - Trạng thái disabled.
  - Buổi hôm nay chỉ cần một chiều, nhiều chiều để buổi Design System.

  Demo trong Figma (cả slide 1 phút):

  - Mở component set của file mẫu, chọn một variant và đọc tên property.

  > Câu hỏi cho bạn: nút của bạn cần mấy chiều biến thể?
- Ví dụ: có (ảnh ma trận Button từ file mẫu)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: REAL. Ảnh ma trận Button bên phải; ba dòng chú thích bên trái.

---

### 28 · COMPARE · Instance và override
- Kicker: Cách làm
- Title: Instance và override
- On-slide:
  - Override: đổi riêng một instance
  - Reset: quay về giá trị của bản gốc
- Speaker notes:

  - Bạn sửa chữ trên một nút ở màn đăng ký thì bản gốc không đổi. Đó là override.

  1. Override

  - Thay đổi chỉ nằm ở instance đó.
  - Phần đã override không đổi theo bản gốc nữa.

  2. Reset

  - Reset overrides đưa instance về giá trị của bản gốc và vẫn giữ liên kết.
  - Detach thì cắt liên kết.

  Demo trong Figma (cả slide 1,5 phút):

  - Đổi chữ trên một instance.
  - Đổi chữ trên bản gốc, instance đó giữ chữ riêng.
  - Reset instance đó, chữ quay về bản gốc.

  > Câu hỏi cho bạn: trong file của bạn, chỗ nào đang sửa tay thay vì dùng property?
- Ví dụ: bản nháp (nút ở màn hình đăng ký)
- Câu hỏi hay gặp: Reset khác detach thế nào? Reset giữ liên kết, detach cắt liên kết.
- 🎨 Visual hint: Two-column compare: Override và Reset, mỗi bên ba dòng.

---

### 29 · NUMBERED · Ba bước sửa bản gốc
- Kicker: Cách làm
- Title: Ba bước sửa bản gốc
- On-slide:
  - 01 Mở bản gốc
  - 02 Sửa một lần
  - 03 Instance đổi theo
- Speaker notes:

  1. Mở bản gốc

  - Chọn một instance rồi dùng Go to main component.

  2. Sửa một lần

  - Đổi bo góc, padding hoặc thêm variant trên bản gốc.

  3. Instance đổi theo

  - Trừ phần đã override.

  Demo trong Figma (cả slide 1 phút):

  - Đổi bo góc trên bản gốc, cho mọi instance đổi theo.

  > Câu hỏi cho bạn: thay đổi nào gần đây bạn phải sửa ở nhiều chỗ?
- Ví dụ: có (file mẫu xấu: bốn nút với bo góc 8, 10, 12, 9)
- Câu hỏi hay gặp: Detach hoàn tác được không? Không dễ; nên tránh.
- 🎨 Visual hint: TYPOGRAPHIC. Ba thẻ đánh số 01, 02, 03.

---

### 30 · IMAGE · Sửa một lần, đổi mọi nơi
- Kicker: Trong Figma
- Title: Sửa một lần, đổi mọi nơi
- On-slide:
  - Mở bản gốc: From this file
  - Sửa một lần trên bản gốc
  - Instance đổi theo, trừ phần override
- Speaker notes:

  - Muốn đổi bo góc của mọi thẻ thì sửa ở bản gốc.

  1. Mở bản gốc

  - Chọn một instance, bấm nút From this file ở đầu panel, tức là Go to main component.

  2. Sửa một lần

  - Đổi bo góc, padding hoặc thêm variant ngay trên bản gốc.

  3. Instance đổi theo

  - Mọi instance còn liên kết sẽ cập nhật, trừ phần đã override.

  Demo trong Figma (cả slide 1 phút):

  - Chọn một instance, bấm From this file để về bản gốc.

  > Câu hỏi cho bạn: đổi bo góc nút chính bây giờ thì file của bạn phải sửa bao nhiêu chỗ?
- Ví dụ: có (ảnh chụp instance Vertical Card)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: REAL. Ảnh đầu panel của instance, khung đỏ quanh nút và chú thích (`assets/screens/go-to-main-where.png`).

---

### 31 · NUMBERED · Nested instance và slot
- Kicker: Cách làm
- Title: Nested instance và slot
- On-slide:
  - Nested: đưa property của con lên cha
  - Slot: chỗ trống cho nội dung
  - Preferred: gợi ý instance
- Speaker notes:

  1. Nested

  - Đưa property của instance con lên component cha.

  2. Slot

  - Chỗ trống để thả nội dung vào. Cmd hoặc Ctrl + Shift + S.

  3. Preferred

  - Danh sách component nên dùng ở chỗ đó.

  Demo trong Figma (cả slide 1 phút):

  - Lồng nút vào thẻ, bật Expose properties from.
  - Đổi chữ nút ngay từ panel của thẻ.

  > Câu hỏi cho bạn: component nào của bạn đang chứa một component khác?
- Ví dụ: bản nháp (thẻ có nút bên trong)
- Câu hỏi hay gặp: Slot khác instance swap thế nào? Instance swap đổi một thứ cố định; slot cho thả nội dung tùy ý.
- 🎨 Visual hint: TYPOGRAPHIC. Ba thẻ cùng cấp: Nested, Slot, Preferred.

---

### 32 · IMAGE · Property của TextField
- Kicker: Trong Figma
- Title: Property của TextField
- On-slide:
  - Variant, Size, State
  - Boolean: Value, Label, Help Text, Adornment
  - Nested: helper text có State và Icon riêng
- Speaker notes:

  1. Variant

  - Variant, Size và State.

  2. Boolean

  - Ẩn hiện Value, Label, Help Text, Adornment và Select Arrow, khỏi phải tạo variant cho từng tổ hợp.

  3. Nested

  - Helper text lồng bên trong, property của nó được đưa lên component cha.

  Demo trong Figma (cả slide 1 phút):

  - Chọn một instance TextField, bật tắt Label và Help Text.

  > Câu hỏi cho bạn: trong các property này, ô nhập của bạn cần những gì?
- Ví dụ: có (ảnh TextField và panel property)
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: REAL. Ảnh canvas và panel property bên phải; ba dòng chú thích bên trái.

---

### 33 · DIAGRAM · Dựng một button set
- Kicker: Ví dụ
- Title: Dựng một button set
- On-slide:
  - Variant: Style, Size, State
  - Property: Label, Has icon
  - Variable: color/action/fill
- Speaker notes:

  1. Variant

  - Style, Size và State. Hover là một state của cùng nút, không phải component riêng.

  2. Property và variable

  - Label là text, Has icon là boolean, màu lấy từ variables vai trò.

  Demo trong Figma (cả slide 2 phút):

  - Thêm property State, tạo variant Hover.
  - Gắn color/action/fill cho variant.
  - Chuyển state trên một instance.

  > Câu hỏi cho bạn: nút chính của bạn đã đủ những state nào?
- Ví dụ: bản nháp (button set)
- Câu hỏi hay gặp: Có phải làm hết 24 tổ hợp không? Không, buổi này chỉ cần một chiều.
- 🎨 Visual hint: SCHEMATIC. Hai thẻ: variant và property cùng variable.

---

### 34 · NUMBERED · Ba phím tắt đáng nhớ
- Kicker: Tham khảo
- Title: Ba phím tắt đáng nhớ
- On-slide:
  - Shift A: thêm auto layout
  - Option K: tạo component
  - Cmd D: nhân bản variant
- Speaker notes:

  1. Shift A

  - Thêm auto layout cho các layer đang chọn.

  2. Option K

  - Tạo component, trên Windows là Ctrl Alt K.

  3. Cmd D

  - Nhân bản variant, trên Windows là Ctrl D.

  Demo trong Figma (cả slide 0,5 phút):

  - Bấm lần lượt Shift A, Option K, Cmd D trên một layer nháp.

  > Câu hỏi cho bạn: phím nào bạn chưa dùng bao giờ?
- Ví dụ: Không cần. Slide tham khảo.
- Câu hỏi hay gặp: Có phím đổi tên layer không? Không có phím riêng, dùng bấm đúp.
- 🎨 Visual hint: TYPOGRAPHIC. Ba thẻ cùng cấp, mỗi thẻ một phím lớn.

---

### 35 · RECAP · Components
- Kicker: Recap · Components
- Title: Ba điều giữ lại
- On-slide:
  - Sửa bản gốc, mọi instance đổi theo
  - Chốt property trước, tạo variant sau
  - Không detach để sửa nhanh
  - Đến lượt bạn: Phần nào trong màn hình của bạn vẫn là bản chép?
- Speaker notes:

  - Chúng ta dừng một chút trước khi sang breakpoints.

  1. Một bản gốc

  - Sửa một lần, mọi instance đổi theo.

  2. Property trước, variant sau

  - Để không phải dựng lại.

  3. Không detach để sửa nhanh

  - Nội dung hay đổi nên là property.
  - Còn chỗ nào chưa rõ thì bạn hỏi luôn.

  Thời lượng: 0,5 phút.

  > Câu hỏi cho bạn: phần nào trong màn hình của bạn vẫn là bản chép?
- Ví dụ: Không cần. Slide tóm tắt.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Ba hàng icon line-art, khung tím nhạt ở cuối.

---

### 36 · SECTION DIVIDER · Breakpoints
- Num: 05
- Kicker: Chuyển phần
- Title: *Breakpoints*
- Sub: Một thiết kế, hai kích thước
- Speaker notes:

  - Phần này cho cùng một thiết kế chạy ở hai kích thước màn hình.

  Thời lượng: 0,5 phút.

  > Câu hỏi cho bạn: bạn đã nghe tới breakpoint chưa?

  > Câu hỏi cho bạn: theo bạn, breakpoint là gì?

  > Câu hỏi cho bạn: bạn đã từng làm thêm bản desktop cho một màn hình mobile chưa?
- Ví dụ: Không cần. Slide chuyển phần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Typographic

---

### 37 · DIAGRAM · Breakpoint là một mode
- Kicker: Cách làm
- Title: Breakpoint là\n*một mode*
- On-slide:
  - Compact dưới 600dp
  - Medium 600 đến 839dp
  - Expanded 840 đến 1199dp
  - Một collection, ba mode
- Speaker notes:

  - Một cách quen tay là nhân bản frame mobile, kéo rộng ra rồi sửa từng chỗ. Hai tuần sau, màu nút đổi ở mobile mà desktop vẫn cũ.
  - Figma không tự co theo breakpoint như web. Ở đây mỗi breakpoint là một frame cộng một mode của variables.

  1. Compact

  - Dưới 600dp.

  2. Medium

  - Từ 600 đến 839dp.

  3. Expanded

  - Từ 840 đến 1199dp.
  - Tạo collection Breakpoint với ba mode, rồi đặt mode cho từng frame.
  - Số cột đổi nhờ auto layout với Fill và min width, còn mode đổi giá trị như padding và cỡ chữ.

  Demo trong Figma (cả slide 2,5 phút):

  - Tạo collection Breakpoint với các mode Compact, Medium, Expanded.
  - Tạo screen/padding, mỗi mode một giá trị.
  - Nhân bản frame, đặt mode khác cho từng frame trong mục Appearance.

  > Câu hỏi cho bạn: màn hình của bạn cần kích thước thứ hai nào trước?
- Ví dụ: bản nháp (designer nhân bản frame mobile thành desktop; tình huống do chương trình đặt)
- Câu hỏi hay gặp: Có cần đủ ba mode không? Với hai kích thước thì hai mode là đủ; mode thứ ba có thể thêm sau.
- 🎨 Visual hint: SCHEMATIC. `assets/diagrams/breakpoints-modes.html`: ba frame (Compact một cột, Medium hai cột, Expanded ba cột) và node Breakpoint (cam) nối nét đứt tới từng frame.

---

### 38 · DIAGRAM · Một pricing card, hai kích thước
- Kicker: Ví dụ
- Title: Một pricing card, hai kích thước
- On-slide:
  - Cấu trúc: dọc, gap 16, CTA Fill
  - Property: Highlighted, Period, Plan
  - Breakpoint: ba card ngang hoặc dọc
- Speaker notes:

  1. Cấu trúc

  - Card xếp dọc, gap 16, nút CTA để Fill.

  2. Property

  - Highlighted là boolean, Period là text, Plan là variant.

  3. Breakpoint

  - Expanded ba card ngang, Compact ba card dọc, mode đổi padding.

  Demo trong Figma (cả slide 2,5 phút):

  - Đặt ba card trong khung bật Wrap, mỗi card Fill và có min width.
  - Kéo khung hẹp và rộng để xem số cột đổi.
  - Đổi mode để padding đổi.

  > Câu hỏi cho bạn: thẻ nào của bạn phải đổi cách xếp khi màn hình rộng ra?
- Ví dụ: bản nháp (pricing card)
- Câu hỏi hay gặp: Số cột đổi nhờ mode không? Không, nhờ auto layout với Fill và min width.
- 🎨 Visual hint: SCHEMATIC. Ba thẻ cùng cấp: Cấu trúc, Property, Breakpoint.

---

### 39 · RECAP · Breakpoints
- Kicker: Recap · Breakpoints
- Title: Ba điều giữ lại
- On-slide:
  - Mỗi kích thước là một frame đặt một mode
  - Mode đổi giá trị, không đổi chiều rộng frame
  - Sửa ở component và variables, không sửa từng frame
  - Đến lượt bạn: Ở kích thước thứ hai, chỗ nào còn vỡ?
- Speaker notes:

  - Chúng ta dừng một chút trước khi sang handoff.

  1. Frame cộng mode

  - Mỗi kích thước là một frame đặt một mode.

  2. Mode đổi giá trị

  - Không đổi chiều rộng frame.

  3. Sửa ở gốc

  - Sửa component và variables, không sửa riêng từng frame.
  - Còn chỗ nào chưa rõ thì bạn hỏi luôn.

  Thời lượng: 0,5 phút.

  > Câu hỏi cho bạn: ở kích thước thứ hai, chỗ nào còn vỡ?
- Ví dụ: Không cần. Slide tóm tắt.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Ba hàng icon line-art, khung tím nhạt ở cuối.

---

### 40 · SECTION DIVIDER · Handoff
- Num: 06
- Kicker: Chuyển phần
- Title: *Handoff*
- On-slide:
  - Từ file Figma đến người dựng sản phẩm
- Speaker notes:

  - Phần cuối nói về chuyện sau khi file dựng xong: người làm ra sản phẩm mở file và đọc nó.

  Thời lượng: 0,5 phút.

  > Câu hỏi cho bạn: bạn đã bàn giao file cho developer bao giờ chưa?

  > Câu hỏi cho bạn: theo bạn, developer cần đọc được gì từ file?

  > Câu hỏi cho bạn: lần đó họ hỏi lại bạn điều gì?
- Ví dụ: Không cần. Slide chuyển phần.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: Typographic

---

### 41 · NUMBERED · What is Dev Mode · Dev Mode là gì
- Kicker: Định nghĩa
- Title: Dev Mode là gì
- On-slide:
  - Ai dùng được: từ gói Professional
  - Developer thấy: số đo, code, variable
  - Auto layout 2026: gần flexbox hơn
- Speaker notes:

  - Dev Mode là chế độ xem dành cho người dựng sản phẩm.

  1. Ai dùng được

  - Gói Starter không có. Từ gói Professional trở lên mới có.

  2. Developer thấy gì

  - Số đo, code snippet và tên variable của từng layer, không phải hỏi lại designer.

  3. Auto layout

  - Bản auto layout mới gần flexbox hơn, nên code đọc từ file sát hơn.
  - Tên layer và tên variable là thứ developer đọc, nên phần đặt tên quyết định chất lượng bàn giao.

  Demo trong Figma (cả slide 1,5 phút):

  - Bật Dev Mode bằng Shift D.
  - Chọn một layer, xem số đo, code và tên variable.

  > Câu hỏi cho bạn: developer mở file của bạn bây giờ thì đọc được gì từ tên layer?
- Ví dụ: Không cần. Slide định nghĩa.
- Câu hỏi hay gặp: Gói Starter dùng Dev Mode được không? Không.
- 🎨 Visual hint: TYPOGRAPHIC. Ba thẻ cùng cấp: Ai dùng được, Developer thấy gì, Auto layout 2026.

---

### 42 · COMPARE · Checklist trước khi bàn giao
- Kicker: Cách làm
- Title: Checklist trước khi bàn giao
- On-slide:
  - Cấu trúc: tên layer, page đã chốt, không nháp lẫn
  - Giá trị: variables, không detach, đủ trạng thái
- Speaker notes:

  - Trước khi gửi file, bạn rà sáu điều này.

  1. Cấu trúc

  - Layer đặt tên theo vai trò, có page cho bản đã chốt, không còn frame nháp lẫn vào.

  2. Giá trị

  - Màu và spacing từ variables, không còn instance bị detach, component đủ trạng thái.
  - Đây là checklist tổng hợp cho buổi này, không phải chuẩn chính thức của Figma.

  Demo trong Figma (cả slide 1,5 phút):

  - Rà file vừa demo theo sáu điều trên slide.

  > Câu hỏi cho bạn: trong sáu điều này, file của bạn chưa đạt điều nào?
- Ví dụ: có (file mẫu xấu: tám lỗi là mặt trái của checklist)
- Câu hỏi hay gặp: Checklist này có chính thức không? Không, là tổng hợp.
- 🎨 Visual hint: Two-column compare: Cấu trúc và Giá trị, mỗi bên ba dòng.

---

### 43 · NUMBERED · Bốn câu hỏi trước khi kết
- Kicker: Kiểm tra nhanh
- Title: Bốn câu hỏi trước khi kết
- On-slide:
  - Variables: blue-500 hay color/action/fill?
  - Auto layout: cha Hug và con Fill gây ra gì?
  - Component: đổi chữ mà không detach dùng gì?
  - Breakpoint: đổi mode có đổi chiều rộng frame không?
- Speaker notes:

  - Mỗi phần một câu, bạn trả lời trước rồi mình chốt.

  1. Variables

  - color/action/fill, vì component chỉ nên dùng lớp vai trò.

  2. Auto layout

  - Cha chờ con, con chờ cha, nên chữ bị cắt. Sửa bằng cha Fixed hoặc Fill, hoặc con Hug.

  3. Component

  - Text property, không detach.

  4. Breakpoint

  - Không. Mode chỉ đổi giá trị của variable.

  Thời lượng: 2 phút.

  > Câu hỏi cho bạn: trong bốn câu, câu nào bạn chưa chắc?
- Ví dụ: Không cần. Slide kiểm tra.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: TYPOGRAPHIC. Bốn thẻ cùng cấp, mỗi thẻ một câu hỏi.

---

### 44 · PRACTICE · Hoàn thiện file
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

  - Buổi này đạt khi file có page và tên layer rõ, màu và spacing lấy từ variables, và một component set chạy được ở hai kích thước.

  1. Hoàn thiện file

  - Làm variables, auto layout, component và breakpoint trên file của mình.
  - Rà màu, spacing gõ tay và tên layer mặc định.

  2. Gửi lại

  - Link Figma quyền xem, ba chỗ còn cần sửa và cách sửa cho từng chỗ.
  - Gửi trước buổi Design System, vì buổi đó dùng lại file này.

  Thời lượng: 0,5 phút.

  > Câu hỏi cho bạn: bạn sẽ bắt đầu từ phần nào?
- Ví dụ: Không cần. Slide giao bài tập.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: TWO CARDS. Card 1 "Hoàn thiện file" (bốn bullet), card 2 "Gửi lại" (bốn bullet); mỗi card có icon outline.

---

### 45 · END · Viết một lần, dùng nhiều chỗ
- Kicker: Takeaway
- Title: Viết *một lần*,\ndùng nhiều chỗ
- On-slide:
  - UI Foundations: Building in Figma
- Speaker notes:

  - Variables, auto layout và component đều làm một việc: viết một lần, dùng ở nhiều chỗ.
  - File hôm nay là đầu vào của buổi Design System.
  - Cảm ơn bạn. Guide dọn file và file mẫu sẽ được gửi sau buổi.

  Thời lượng: 0,5 phút.

- Ví dụ: Không cần. Slide kết.
- Câu hỏi hay gặp: None.
- 🎨 Visual hint: End layout, light paper-deeper background.
