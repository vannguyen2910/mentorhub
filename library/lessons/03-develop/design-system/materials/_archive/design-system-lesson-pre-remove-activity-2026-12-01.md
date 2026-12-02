---
title: "Design System"
summary: "Biến các màn hình đã có thành một design system nhỏ trên Figma, hiểu nó khác gì bản trong code, và chuẩn bị để AI đọc được ở buổi prototype."
subtitle: "Từ màn hình đã có đến một hệ thống AI đọc được"
type: lesson
program: ux-class
tags: [design-system, atomic-design, components, design-tokens, figma, ai-prototype, intermediate]
level: intermediate
duration: "90 min"
date: 2026-12-01
draft: true
slides: "https://claude.ai/artifact/NKyhZFYpLiJNdA9jDBDvbi"
previous-session: "UI Foundations: Building in Figma (không bắt buộc: học viên mạnh UI có thể vào thẳng buổi này)"
next-session: "AI Prototype Development. Mang file Figma có tokens, component và template, cùng bản chữ của design system."
programs: [ui-ux-fundamentals:07, mid-to-senior:06]
---

> **Ghi chú đồng bộ (2026-12-01).** Lesson viết lại hoàn toàn bằng tiếng Việt sau một vòng research (`../learning/research.md`). Bản tiếng Anh cũ và outline cũ nằm ở `_archive/*-pre-vi-rewrite-2026-12-01.md`. Deck `slides/Design System.html` vẫn theo cấu trúc cũ, cần dựng lại theo outline mới.

> **Cập nhật 2026-12-01.** Thêm phần "Dựng design system trên Figma" thành phần lý thuyết riêng (mục 3), chia lại thời lượng, và dời Hỏi đáp lên trước thực hành để khối activity nằm cuối deck. Bản trước: `_archive/*-pre-40-slides-2026-12-01.md`.

## Overview

Một designer mở ba màn hình của cùng một app và thấy nút "Tiếp tục" có ba kiểu: bo góc 8, bo góc 12 và một nút xanh đậm hơn hẳn. Không ai cố ý làm vậy. Mỗi màn hình được vẽ vào một ngày khác nhau, và mỗi lần người vẽ lại chọn giá trị "trông ổn". Design system giải quyết đúng chuyện này: một bộ giá trị và phần tử dùng chung, đặt tên rõ ràng, để màn hình thứ mười vẫn khớp với màn hình đầu tiên.

Buổi này có bốn câu hỏi:

1. **Tách giao diện thế nào cho có hệ thống?** Atomic Design của Brad Frost cho một cách nghĩ: phần tử nhỏ lắp thành phần lớn hơn, và tokens nằm dưới cùng.
2. **Dựng nó trên Figma ra sao?** Cấu trúc file, hai collection variables, property của component và những gì gói Starter làm được.
3. **Design system trên Figma có phải là design system developer dùng không?** Không hẳn. Hai bên là hai bản riêng, cần giữ khớp nhau, và designer có thể làm vài việc để chúng ít lệch.
4. **Design system giúp gì cho buổi AI prototype?** AI đọc file Figma theo tên variable, tên component và property. File càng có hệ thống thì AI càng ít tự chế giá trị.

Sau phần lý thuyết, học viên dựng một design system nhỏ trên chính file dự án của mình. Lớp có hai kiểu học viên: người đã học UI Foundations (file đã có variables và component) và người mạnh UI vào thẳng buổi này (file có thể chưa có gì). Vì vậy phần thực hành chia hai nhánh trên cùng một checklist.

**Hình dạng buổi.** Mở đầu 5 phút, bốn phần lý thuyết (Atomic Design 11 phút, setup trên Figma 8 phút, Figma và code 9 phút, design system cho AI 7 phút) xen hai quick check 5 phút, hỏi đáp 3 phút, thực hành 40 phút, giao homework 2 phút. Tất cả bài tập dồn về phần thực hành ở cuối buổi.

---

## Learning Objectives

Sau buổi này, học viên có thể:

1. **Tách** một màn hình của mình thành tokens, atoms, molecules, organisms và template, và giải thích vì sao Atomic Design là cách nghĩ chứ không phải quy trình làm tuần tự.
2. **Tổ chức** một file Figma thành design system nhỏ: page Foundations, Components, Templates; variables chia primitive và semantic; component đặt tên có cấu trúc và có đủ trạng thái.
3. **Đối chiếu** các khái niệm trên Figma với khái niệm trong code (variant với prop, variable với token, mode với theme) và chỉ ra năm chỗ hai bên thường không khớp.
4. **Kiểm tra** file theo checklist "AI đọc được": không còn giá trị gõ tay, không còn instance bị detach, tên component và property có nghĩa.
5. **Viết** bản chữ tối thiểu của design system (danh sách token, component inventory) để mang sang buổi AI prototype.

---

## Success Check

File của học viên có ba page Foundations, Components, Templates. Màu và spacing ở phần đã dựng lấy từ variables. Có ít nhất ba component đặt tên có cấu trúc, mỗi component có đủ trạng thái và một dòng mô tả. Có một template dựng hoàn toàn từ các component đó.

---

## Materials Needed

- File Figma dự án của học viên, có ít nhất hai đến ba màn hình của cùng một luồng.
- File mẫu của buổi này cho học viên chưa có file dự án (mô tả ở mục File mẫu). `[to confirm]` File chưa dựng.
- Figma gói nào cũng được. Phần thực hành chạy trên Starter. Publish library, Dev Mode và Code Connect chỉ demo trên tài khoản Pro của người hướng dẫn. Xem mục Limitations.
- Plugin miễn phí FigmaLint để tìm giá trị gõ tay và instance bị detach. `[to confirm]` Thử plugin trên file mẫu trước buổi.
- Trang Button của Carbon mở sẵn ba tab: Figma kit (carbondesignsystem.com/designing/kits/figma), trang usage (carbondesignsystem.com/components/button/usage), và package `@carbon/react` trên npm.
- Deck 44 slide (link ở front matter). Sơ đồ được dựng trực tiếp trong deck; ảnh bìa và ảnh chụp Carbon nằm trong `../assets/` (nguồn ở `SOURCES.md`).

---

## Pre-Class Preparation

Gửi trước buổi, học viên làm khoảng 10 phút:

1. Mở file dự án, gom hai đến ba màn hình của cùng một luồng vào một page. Đây là nguyên liệu để tách ở phần thực hành.
2. Tự đánh dấu file thuộc nhánh nào:
   - **Nhánh A:** file chưa có variables, hoặc chưa có component (màu gõ tay, phần tử dùng nhiều lần được copy và paste).
   - **Nhánh B:** file đã có variables và component, ví dụ file từ buổi UI Foundations.
3. Kiểm tra gói Figma của tài khoản đang dùng.
4. Cài plugin FigmaLint.
5. Ai chưa có file dự án thì nhân bản file mẫu về tài khoản của mình.

---

## Session Plan

| Thời gian | Block | Nội dung |
|---|---|---|
| 0:00 đến 0:05 | Mở đầu, 5 phút | Ví dụ một nút ba kiểu, design system là gì và khác UI kit thế nào, học viên xác nhận nhánh A hay B |
| 0:05 đến 0:16 | Atomic Design, 11 phút | Năm cấp, tokens nằm dưới atoms, cách nghĩ chứ không phải quy trình, hai chiều đọc, molecule hay organism, các hệ thống lớn đặt tên thế nào, lỗi hay gặp |
| 0:16 đến 0:24 | Setup trên Figma, 8 phút | Cấu trúc file, primitive và semantic, bốn loại property, đặt tên và mô tả component, Starter và Pro |
| 0:24 đến 0:27 | Quick check 1, 3 phút | Một câu về Atomic Design và setup trên Figma |
| 0:27 đến 0:36 | Figma và code, 9 phút | Carbon Button ở ba nơi, bảng đối chiếu, năm chỗ không khớp, trạng thái của nút, các cầu nối, việc designer làm. Demo Dev Mode |
| 0:36 đến 0:43 | Design system cho AI, 7 phút | Vì sao AI ra kết quả lệch, AI đọc gì từ file Figma, file lộn xộn và file đọc được, checklist, bản chữ tối thiểu |
| 0:43 đến 0:45 | Quick check 2, 2 phút | Một câu về file cho AI |
| 0:45 đến 0:48 | Hỏi đáp, 3 phút | Câu hỏi về phần lý thuyết |
| 0:48 đến 1:28 | Thực hành, 40 phút | Bước 1 tách màn hình (5 phút), Bước 2 dựng theo nhánh (25 phút), Bước 3 dựng template và kiểm tra (10 phút) |
| 1:28 đến 1:30 | Homework, 2 phút | Giao homework |

Tổng 90 phút. Nếu thực hành chậm, Bước 2 rút còn hai component; Bước 3 không cắt vì template là thứ buổi AI prototype cần.

---

## Core Content

### 1. Mở đầu: vì sao cần một hệ thống

**Ví dụ trước** (bản nháp). Một app đặt lịch hẹn có ba màn hình: Chọn dịch vụ, Chọn giờ, Xác nhận. Nút "Tiếp tục" trên ba màn hình có bo góc 8, 12 và 8, màu `#2F6FED`, `#2F6FED` và `#2563EB`. Khoảng cách giữa các thẻ lúc 16, lúc 20. Không có lỗi nào lớn, nhưng người dùng thấy app "hơi lệch", và developer phải hỏi lại cả ba chỗ.

Chuyện này xảy ra vì mỗi lần vẽ, designer chọn lại giá trị từ đầu. Khi màn hình tăng lên hai mươi, ba mươi, những chỗ lệch nhỏ cộng lại thành một sản phẩm không nhất quán.

**Design system là gì.**

- **What:** một bộ giá trị (tokens), phần tử dùng chung (components) và quy tắc dùng chúng, có tên rõ ràng.
- **Gồm:** tokens, components, patterns hoặc templates, và tài liệu hướng dẫn.
- **Why:** màn hình mới vẫn khớp với màn hình cũ mà không phải đo lại.
- **Nếu thiếu:** mỗi người, mỗi màn hình, và cả AI, tự chọn giá trị.
- **When:** khi sản phẩm có từ vài màn hình trở lên, hoặc có hơn một người cùng làm.
- **Không cần khi:** chỉ phác ý tưởng một lần rồi bỏ. Lúc đó dựng hệ thống là làm thừa.

Một design system không phải một file UI kit đẹp. UI kit là bộ sưu tập phần tử. Design system có thêm quy tắc: dùng phần tử nào, khi nào, và giá trị nào là đúng.

---

### 2. Atomic Design

**Năm cấp.** Brad Frost mượn hình ảnh từ hoá học để chia giao diện thành năm cấp (Frost, "Atomic Web Design", bradfrost.com):

| Cấp | Là gì | Ví dụ trong app đặt lịch |
|---|---|---|
| Atoms | Phần tử nhỏ nhất, không tách được nữa mà vẫn có nghĩa | Nút, label, ô nhập, icon, avatar |
| Molecules | Vài atom ghép lại làm một việc | Ô tìm kiếm (ô nhập và nút), một dòng giờ trống (giờ và nút chọn) |
| Organisms | Một khu vực độc lập của giao diện, ghép từ molecules, atoms, hoặc organisms khác | Header, danh sách giờ trống, thẻ tóm tắt lịch hẹn |
| Templates | Bố cục màn hình, đặt các organism vào chỗ, chưa có nội dung thật | Khung màn hình Chọn giờ với chỗ cho header, lịch, danh sách giờ, nút |
| Pages | Template có nội dung thật | Màn hình Chọn giờ của ngày 12/12, có tên dịch vụ và sáu giờ trống thật |

**Tokens nằm dưới atoms.** Frost gọi design tokens là "subatomic particles": những giá trị như màu, cỡ chữ, khoảng cách. Một token như `color-brand-blue` chỉ có ý nghĩa khi được gắn vào một atom, ví dụ màu nền của nút (Frost, "Design Tokens + Atomic Design", bradfrost.com). Trong Figma, tokens chính là variables.

Vì vậy nếu chỉ dựng atoms mà bỏ qua tokens, nút vẫn có thể có ba màu khác nhau. Atom chỉ nhất quán khi giá trị bên trong nó lấy từ cùng một nơi.

**Cách nghĩ, không phải quy trình.** Trong sách Atomic Design, chương 2, Frost viết rõ đây là một mental model, không phải quy trình tuyến tính. Năm cấp không phải là "bước 1 làm atoms, bước 2 làm molecules". Khi đặt các phần tử vào page thật, mình sẽ thấy chỗ chưa ổn và quay lại sửa molecules, organisms, templates. Page là bài test của cả hệ thống: page trông không ổn nghĩa là hệ thống còn vấn đề.

Trong buổi này, học viên đọc theo hai chiều:

- **Đọc từ trên xuống** khi tách màn hình đã có: màn hình, rồi template, rồi organisms, molecules, atoms, tokens.
- **Dựng từ dưới lên** khi làm hệ thống: tokens, rồi atoms, molecules, organisms, rồi template.

**Các hệ thống lớn đặt tên thế nào.** Rất ít hệ thống dùng chữ atoms, molecules làm tên thư mục. Frost cũng từng nói nhóm của ông không thật sự dùng các nhãn này trong công việc, nhưng chúng vẫn có ích như một cách nghĩ (trích lại qua blog của Qt, `[to confirm]` trên trang của Frost). Điều ông giữ là thứ bậc: cái nào chứa cái nào.

| Hệ thống | Cách chia |
|---|---|
| Atlassian | Foundations, Components (nhóm theo chức năng), Primitives |
| GOV.UK | Styles, Components, Patterns. Pattern ở đây là cả một luồng tác vụ, ví dụ hỏi địa chỉ |
| IBM Carbon | Elements (tokens màu, chữ, spacing), Components, Patterns `[to confirm]` |

Rút ra: cấu trúc phổ biến là **foundations (tokens), components, patterns hoặc templates**. Trong Figma của học viên, tên page sẽ là Foundations, Components, Templates. Atomic Design là cách nghĩ để tách và lắp, không bắt buộc phải là tên page.

**Lỗi hay gặp.**

- Dựng taxonomy trước khi có màn hình. Nên tách từ màn hình thật đã có, vì lúc đó mình biết phần tử nào thật sự lặp lại.
- Làm năm cấp như checklist tuần tự, xong atoms mới được làm molecules.
- Xếp theo kích thước thay vì chức năng. Một thẻ nhỏ vẫn là organism nếu nó là một khu vực độc lập.
- Tranh luận mãi một thứ là molecule hay organism. Một dòng giờ trống làm một việc là chọn giờ nên là molecule, còn thẻ tóm tắt lịch hẹn là một khu vực độc lập nên là organism dù nó nhỏ. Với phần tử nằm giữa hai cấp, cả nhóm đặt tên nhất quán thì chọn bên nào cũng được.
- Dừng ở atoms, không có tokens.

**Ví von LEGO và chỗ nó dừng lại.** LEGO giúp hình dung "mảnh nhỏ lắp thành khối lớn". Nhưng LEGO không có tokens (màu của mảnh không đổi theo theme) và không có trạng thái (một mảnh không có hover hay disabled). Hai thứ đó là phần design system có mà LEGO không có.

---

### 3. Dựng design system trên Figma

Phần này cũng là hướng dẫn dùng lại ở phần thực hành.

**Cấu trúc file đích.** Một file, không tách library riêng (vì gói Starter chưa chắc publish được library):

| Page | Chứa gì |
|---|---|
| Cover | Tên dự án, ngày cập nhật, ghi chú gói Figma đang dùng |
| Foundations | Bảng variables (hiện màu và khoảng cách thành mẫu nhìn được), text styles |
| Components | Mỗi component set một section, có mô tả bên cạnh |
| Templates | Template của luồng đã chọn, dựng từ components |
| Pages | Màn hình có nội dung thật, dựng từ template |

**Variables, hai collection.**

- **Primitive:** giá trị thô, đặt tên theo giá trị. `blue/500`, `space/4`, `space/8`, `space/16`.
- **Semantic:** đặt tên theo vai trò, alias về primitive. `color/action/primary` alias tới `blue/500`; `space/card/padding` alias tới `space/16`.
- Component chỉ dùng variable semantic. Khi đổi màu thương hiệu, chỉ cần đổi chỗ primitive trỏ tới.

Gói Professional cho tối đa 10 mode mỗi collection, Organization 20. Bảng gói của Figma không ghi rõ số mode cho Starter `[to confirm]`, nên buổi này không bắt buộc dùng mode.

**Component.**

- Đặt tên có `/` để nhóm: `Button`, `Input/Text`, `Card/Booking`. Variant đặt bằng property: `type=primary`, `size=md`, `state=hover`.
- Dùng đúng loại property: variant cho kiểu và trạng thái, boolean cho bật tắt icon, text cho nhãn, instance swap cho icon.
- Thêm mô tả trong ô Description của component: một dòng dùng khi nào, một dòng không dùng khi nào.
- Component nền chỉ để dựng component khác (ví dụ `.Button/Base`): Figma từng ẩn component có tên bắt đầu bằng `.` hoặc `_` khỏi publish, nhưng forum báo cách này không còn ổn định `[to confirm]`.

**Kiểm tra.** Tính năng Check designs của Figma (tìm giá trị gõ tay, component bị detach) chỉ có ở gói Organization và Enterprise. Trên Starter và Professional, học viên dùng plugin FigmaLint hoặc kiểm tra bằng tay: chọn một frame, xem panel bên phải có giá trị nào không gắn variable.

**Phần chỉ demo** (tài khoản Pro của người hướng dẫn): publish library và dùng ở file khác, Dev Mode hiện code syntax của variable.

---

### 4. Design system trên Figma và trong code

**Ví dụ trước.** Mở ba tab của Carbon Button: Figma kit, trang usage và package React. Cùng một nút, nhưng ở ba nơi. Trên Figma, nút là một component set có variants. Trong code, nút là một component nhận props. Trang usage giải thích khi nào dùng nút nào. Ba nơi này do các nhóm khác nhau giữ, và chúng phải khớp nhau.

**Mỗi bên có gì.**

| Figma | Code |
|---|---|
| Component, component set | Component trong thư viện (React, web components) |
| Variant, component property | Prop |
| Variable | Design token, CSS custom property |
| Mode | Theme (light, dark, compact) |
| Auto layout | Flexbox |
| Text style | Class hoặc token typography |
| Library được publish | Package có số phiên bản, trang tài liệu như Storybook |

Bảng này là kiến thức chung để dạy khái niệm, không phải ánh xạ chính xác một đổi một.

**Cái nào là bản chuẩn?** Nhiều team xem code là sản phẩm thật, vì người dùng chạm vào code chứ không chạm vào Figma. Figma là bản mô hình để bàn và quyết định. Nathan Curtis (EightShapes) đề xuất hai bên thống nhất cùng một "API" cho component: cùng tên, cùng props, cùng giá trị mặc định `[to confirm]`. Với designer, điều quan trọng là biết hai bên là hai bản riêng, và sửa bên này không tự sửa bên kia.

**Năm chỗ hai bên thường không khớp.**

1. **Trạng thái.** Trên Figma, hover, focus, disabled thường chỉ là variant để xem. Trong code, chúng là trạng thái thật, và developer cần biết từng trạng thái trông thế nào. Ví dụ màn hình Chọn giờ cần nút Đặt lịch disabled khi chưa chọn giờ, và loading khi hệ thống đang xử lý.
2. **Co giãn.** Frame Figma có kích thước cố định. Code co giãn theo màn hình, nên cần biết phần tử giãn ra, xuống dòng hay bị cắt.
3. **Accessibility.** Thứ tự focus, vai trò của phần tử, phím tắt không nhìn thấy trên frame.
4. **Logic.** Bấm xong thì sao, đang tải thì hiện gì, nhập sai thì báo thế nào.
5. **Nội dung thật.** Tên dịch vụ dài 40 ký tự, chữ tiếng Việt có dấu cao hơn, bản dịch dài hơn bản gốc.

**Các cầu nối** (giới thiệu một câu mỗi cái, không hướng dẫn cài đặt).

- **Design tokens theo chuẩn DTCG.** Nhóm cộng đồng Design Tokens của W3C ra bản đặc tả ổn định đầu tiên ngày 28/10/2025. Đây là báo cáo của nhóm cộng đồng, chưa phải chuẩn chính thức của W3C. Nó định nghĩa cách ghi tokens bằng JSON để công cụ nào cũng đọc được.
- **Code syntax của variable.** Mỗi variable trong Figma có thể đặt thêm tên dùng trong code, để Dev Mode hiện `--color-action-primary` thay vì tên trong Figma.
- **Dev Mode.** Chế độ xem cho developer trong Figma, hiện thông số và đoạn code. Có ở gói Professional trở lên.
- **Code Connect.** Nối component trong Figma với component thật trong code, để Dev Mode và công cụ AI thấy đúng đoạn code của team. Gói dùng được còn mâu thuẫn giữa các trang của Figma `[to confirm]`.
- **Tokens Studio và Style Dictionary.** Plugin và công cụ chuyển tokens thành file cho từng nền tảng (CSS, iOS, Android).

**Designer làm gì để hai bên ít lệch.**

- Đặt tên variant và property giống tên prop: `size` với lựa chọn `sm`, `md`, `lg`, không phải `Size` với `Small`, `Medium`, `Big`. Nếu team đã có code thì hỏi developer tên prop trước khi đặt.
- Vẽ đủ trạng thái: default, hover, focus, disabled, và error, loading nếu có.
- Dùng variable, không gõ tay mã màu hay khoảng cách.
- Ghi một dòng mô tả cạnh component: dùng khi nào, không dùng khi nào, hành vi đặc biệt.

---

### 5. Design system giúp gì cho AI prototype

**Ví dụ trước.** Một case study ghi lại chuyện màu link bị lệch giữa hai component do AI dựng: một bên `#2563EB`, một bên `#1D4ED8`. Lỗi chỉ hết khi AI được yêu cầu dùng `var(--color-link)` ở mọi nơi (clearly.design, `[to confirm]`). AI không cố ý làm sai. Nó không có một danh sách giá trị để chọn, nên mỗi lần lại chọn một giá trị "trông đúng". Đây chính là chuyện nút "Tiếp tục" ba kiểu ở đầu buổi, chỉ nhanh hơn.

**Vì sao AI ra kết quả lệch.** Mỗi prompt mới bắt đầu lại từ đầu. Nếu file có một bộ variables đặt tên rõ, AI chọn trong danh sách đó thay vì tự chế (Smashing Magazine, "How to make your design system AI-ready", 6/2026). Giới hạn của bằng chứng: đây là chia sẻ của người làm nghề, chưa có nghiên cứu đo lường.

**AI đọc gì từ file Figma.** Khi công cụ AI kết nối với Figma qua MCP (giống một cái USB cắm giữa file design và công cụ AI), Figma gửi cho AI những thứ sau (Figma blog, "Design systems and AI: MCP"):

- Variables và styles đang dùng trong frame, kể cả code syntax của variable.
- Tên component và property của các instance.
- Annotation về accessibility, tương tác và nội dung.
- Nếu có Code Connect: đoạn code thật của component. Không có thì AI chỉ biết style và tự viết code.

Figma không nói rõ AI có đọc auto layout và mô tả component hay không. Người làm nghề vẫn khuyên làm đủ hai thứ này `[to confirm]`.

Công cụ AI dựng giao diện ngay trong Figma cũng cần design system: muốn nó dùng đủ components và quy tắc thì phải đóng gói library thành một "kit", và kit cần gói trả phí. Không có kit thì nó chỉ lấy được màu và kiểu chữ (uichemy, 10/2026, `[to confirm]` với tài liệu của Figma).

**Checklist file AI đọc được.** Đây cũng là checklist của phần thực hành.

1. Màu, khoảng cách, cỡ chữ lấy từ variables. Không còn giá trị gõ tay.
2. Variables semantic đặt tên theo vai trò (`color/action/primary`), không theo giá trị (`blue-500`).
3. Phần tử lặp lại là instance của component, không bị detach.
4. Tên component và property có nghĩa, giống tên sẽ dùng trong code.
5. Mỗi component có đủ trạng thái và một dòng mô tả.
6. Layer có tên theo vai trò, không phải `Frame 123`.
7. Có một template dựng hoàn toàn từ components.

Hai file trông giống nhau trên màn hình có thể cho AI hai thứ rất khác: `Frame 12` so với `card`, mã `#2F6FED` gõ tay so với `color/action/primary`, `Size=Big` so với `size=lg`. File lộn xộn thì AI chép lại y nguyên: instance bị detach, mã màu gõ tay, layer không tên đều đi thẳng vào prototype.

**Bản chữ tối thiểu của design system.** Công cụ AI coding đọc chữ tốt hơn đoán từ hình. Smashing khuyên viết spec bằng Markdown. Bản tối thiểu cho buổi sau gồm:

1. **Danh sách token:** tên, giá trị, vai trò. Ví dụ `color/action/primary` = `#2F6FED`, dùng cho nút chính và link.
2. **Component inventory:** mỗi component một dòng gồm variants, trạng thái, dùng khi nào, không dùng khi nào.
3. **Vài quy tắc dùng:** ví dụ "mỗi màn hình chỉ một nút primary".
4. **Quy tắc accessibility:** cặp màu đạt tương phản, focus state, kích thước vùng chạm tối thiểu.

Đây là homework của buổi này, và là đầu vào cho thư mục `design-system/` của buổi AI Prototype.

---

## File mẫu

Cho học viên chưa có file dự án. `[to confirm]` File chưa dựng; mô tả dưới đây là bản nháp.

- App đặt lịch hẹn, ba màn hình mobile: Chọn dịch vụ, Chọn giờ, Xác nhận.
- Lỗi có chủ đích, để học viên nhánh B có việc sửa:
  1. Nút "Tiếp tục" có ba kiểu (bo góc 8 và 12, hai mã xanh khác nhau).
  2. Mã màu gõ tay ở nút và link.
  3. Khoảng cách giữa thẻ lúc 16, lúc 20.
  4. Một thẻ giờ trống là instance đã bị detach.
  5. Layer tên `Frame 12`, `Rectangle 3`.
  6. Nút không có trạng thái disabled, dù màn hình Chọn giờ cần khi chưa chọn giờ.
  7. Property đặt tên `Size` với lựa chọn `Small`, `Big`.
- Có sẵn một bộ màu và thang spacing ở dạng bảng chữ, để học viên nhánh A tạo variables.

---

## Activities

Tất cả bài tập nằm trong phần thực hành ở cuối buổi.

### Bước 1: Tách màn hình (5 phút)

Học viên chọn một màn hình của mình và đánh dấu trực tiếp trên canvas (sticky note hoặc khung màu):

- Template: khung bố cục gồm những khu vực nào.
- Organisms: các khu vực độc lập.
- Molecules và atoms: phần tử lặp lại bên trong.
- Tokens: các giá trị màu và khoảng cách đang dùng. Đếm xem có bao nhiêu giá trị khác nhau cho cùng một vai trò.

**Kết quả:** danh sách ba đến năm component sẽ dựng ở Bước 2, ưu tiên phần tử xuất hiện trên nhiều màn hình nhất.

**Người hướng dẫn kiểm tra:** học viên có đang chia theo kích thước thay vì chức năng không.

### Bước 2: Dựng theo nhánh (25 phút)

Cả hai nhánh dùng chung checklist "file AI đọc được" ở mục 5.

**Nhánh A, file chưa có variables hoặc component.**

1. Tạo page Foundations, Components, Templates.
2. Tạo hai collection: primitive (màu, khoảng cách) và semantic (vai trò), semantic alias về primitive.
3. Dựng ba component từ danh sách ở Bước 1, mỗi component dùng variables semantic, có variant cho trạng thái, có mô tả.

**Nhánh B, file đã có variables và component.**

1. Sắp lại page theo cấu trúc Foundations, Components, Templates.
2. Đổi tên variable theo giá trị (`blue-main`) thành tên theo vai trò, và đổi tên variant và property cho giống tên prop trong code.
3. Thêm trạng thái còn thiếu (focus, disabled, error) và mô tả cho từng component.
4. Chạy FigmaLint hoặc kiểm tra bằng tay, sửa giá trị gõ tay và instance bị detach.

**Kết quả:** ít nhất ba component đạt checklist.

### Bước 3: Dựng template và kiểm tra (10 phút)

1. Dựng template của một màn hình chỉ bằng các component vừa làm.
2. Đặt nội dung thật vào để thành page. Nếu page trông không ổn, sửa ở component, không sửa ở page.
3. Rà lại checklist bảy mục.

**Kết quả:** một template và một page, đạt Success Check.

---

## Homework

Viết bản chữ của design system, mang sang buổi AI Prototype. Đặt trong thư mục `design-system/` của project (thư mục này được tạo ở buổi AI Prototype; nếu chưa có, tạo trước).

1. `tokens.md`: danh sách variables semantic, mỗi dòng gồm tên, giá trị, vai trò.
2. `component-inventory.md`: mỗi component một dòng gồm tên, variants, trạng thái, dùng khi nào, không dùng khi nào.
3. Ba đến năm quy tắc dùng và quy tắc accessibility, ghi ở cuối `component-inventory.md`.
4. Hoàn thiện file Figma: đủ trạng thái cho mọi component đã dựng, thêm một template thứ hai nếu luồng có hơn một kiểu màn hình.

`[to confirm]` Buổi AI Prototype lesson 1 và lesson 2 hiện ghi `component-inventory.md` được tạo ở lesson 2, trong thư mục `learning/`. Cần thống nhất tên và vị trí file giữa hai buổi.

---

## AI in Practice

Buổi này không dùng AI để dựng. AI chỉ là lý do để làm file có hệ thống. Nếu còn thời gian, học viên có thể đưa `component-inventory.md` cho AI chat tool và hỏi: "Còn component nào trong màn hình này chưa có trong inventory?", rồi tự kiểm tra lại câu trả lời.

---

## Assessment

### Quick knowledge check

1. Design tokens nằm ở đâu trong năm cấp của Atomic Design? (Dưới atoms. Atom chỉ nhất quán khi giá trị bên trong lấy từ tokens.)
2. Vì sao Frost nói Atomic Design không phải quy trình tuyến tính? (Đặt vào page thật sẽ thấy chỗ cần sửa ở các cấp dưới, nên mình đi lại nhiều lần.)
3. Variant trên Figma tương ứng với gì trong code? (Prop.)
4. Kể hai chỗ design system trên Figma và trong code thường không khớp. (Trạng thái, co giãn, accessibility, logic, nội dung thật.)
5. Vì sao `color/action/primary` tốt hơn `blue-500` cho component? (Tên theo vai trò vẫn đúng khi màu đổi, và AI biết dùng nó cho việc gì.)

---

## Limitations

- **Gói Figma.** Thông tin gói lấy từ figma.com/pricing và bảng so sánh gói ở help.figma.com (12/2026). Những điểm chưa xác nhận: Starter có publish và dùng library được không, số mode của Starter, Starter có trường code syntax của variable không, Code Connect dùng được từ gói nào. Thử trong app trước buổi.
- **Tính năng mới.** Slots (Schema 2025 ghi early access, một nguồn nói GA từ 6/2026), extended collections, import và export variables chưa xác nhận trạng thái.
- **AI đọc gì.** Danh sách lấy từ blog của Figma. Auto layout và mô tả component chưa được Figma xác nhận là đầu vào của MCP.
- **Bằng chứng về AI và design system** chỉ là chia sẻ của người làm nghề, chưa có nghiên cứu đo lường.
- **Ví dụ app đặt lịch hẹn** là bản nháp, chưa lấy từ buổi dạy thật.

---

## References

- Brad Frost, "Atomic Web Design": bradfrost.com/blog/post/atomic-web-design
- Brad Frost, *Atomic Design*, chương 2: atomicdesign.bradfrost.com/chapter-2
- Brad Frost, "Design Tokens + Atomic Design" và "Extending Atomic Design": bradfrost.com/blog
- Atlassian Design System: atlassian.design/components
- GOV.UK Design System: design-system.service.gov.uk
- Carbon Design System, Figma kit và Button: carbondesignsystem.com
- W3C Design Tokens Community Group, bản ổn định 2025.10: w3.org/community/design-tokens, designtokens.org/tr/2025.10
- Figma Code Connect: developers.figma.com/docs/code-connect
- Figma blog, "Design systems and AI: MCP": figma.com/blog/design-systems-ai-mcp
- Smashing Magazine, "How to make your design system AI-ready" (6/2026): smashingmagazine.com/2026/06/how-make-design-system-ai-ready
- Figma pricing và bảng so sánh gói: figma.com/pricing, help.figma.com/hc/en-us/articles/360040328273
- Research đầy đủ, kèm mức chắc chắn của từng nguồn: `../learning/research.md`

## Further Resources

- Nathan Curtis, EightShapes, các bài về component API giữa design và code: medium.com/eightshapes-llc
- Polaris Button: polaris.shopify.com/components/actions/button
- Tokens Studio: docs.tokens.studio
