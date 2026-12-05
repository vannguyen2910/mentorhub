---
title: "Design-to-Dev Handoff"
subtitle: "Gói handoff để người khác dựng được mà không phải đoán"
type: lesson
program: ux-class
stage: Deliver
tags: [handoff, annotation, accessibility, iteration, ai-workflow]
level: junior
duration: "90 min"
date: 2026-11-25
draft: true
previous-session: "Solution Validation & User Testing (kết quả test và vòng iterate đầu tiên)"
next-session: "Reflection & Next Steps"
programs: [ui-ux-fundamentals:11]
source: "brief: design-to-dev-handoff-brief.md (duyệt 2026-11-25)"
---

## Overview

Một màn hình trông xong trên Figma chưa chắc đã dựng được. Khi thiếu breakpoint, spacing hay state, dev sẽ phải đoán, và mỗi lần đoán là một chỗ lệch khỏi thiết kế. Buổi này dạy bạn đóng gói thiết kế để đội kỹ thuật dựng từ đó mà không cần hỏi lại từng chi tiết.

Handoff không kết thúc khi file được gửi đi. Sau khi dev dựng xong, bạn audit bản build đó theo gói handoff, rồi đưa kết quả audit vào vòng iterate tiếp theo. Cùng logic đó áp dụng cho AI tool: nếu AI được đưa một gói rõ ràng về hệ thống và các quy tắc, nó dựng đúng hơn, và lỗi của nó được ghi lại theo layer để lần sau không lặp lại.

Buổi học đi theo bốn phần. Phần đầu nói về khoảng cách giữa trông xong và dựng được. Phần hai là cách annotate. Phần ba là kiểm tra accessibility trước và sau khi build. Phần bốn là gói handoff cho AI. Sau đó bạn làm trên prototype của mình.

---

## Learning Objectives

Sau buổi này, bạn sẽ có thể:

1. **Giải thích** khoảng cách giữa một thiết kế trông xong và một thiết kế dev dựng được, và chỉ ra ít nhất ba thông tin dev sẽ phải đoán nếu thiếu.
2. **Annotate** breakpoint, spacing, state và hành vi của một màn hình để không giá trị nào phải đoán.
3. **Kiểm tra** contrast, vùng chạm và thứ tự focus trên file trước khi handoff, rồi kiểm tra lại trên bản build.
4. **Đóng gói** một handoff gồm file, spec dạng markdown, checklist và rules mà đội kỹ thuật có thể dựng từ đó.
5. **Audit** một bản dev đã build theo gói handoff và ghi các lệch thành đầu vào cho vòng iterate.
6. **Viết** rules file (`AGENTS.md`) và một mục iteration log cho prototype của mình, ghi lỗi theo layer để AI tool đọc được hệ thống.

---

## Materials Needed

- File Figma của prototype từ buổi trước, hoặc bản hand-built prototype bạn đã làm
- Kết quả test từ buổi Solution Validation & User Testing (nếu có)
- Checklist accessibility và cheat sheet (phát trong buổi)
- Bản build mẫu (một trang HTML đơn giản) để audit trong phần thực hành
- Một trình soạn thảo văn bản để viết spec markdown và `AGENTS.md`

---

## Pre-Class Preparation

1. Mang prototype của bạn: ít nhất hai màn hình có liên kết với nhau và một state khác ngoài default.
2. Mang kết quả test gần nhất (nếu có): ba vấn đề bạn đã ghi nhận.
3. Đọc trước (không bắt buộc): tài liệu về cách đặt tên breakpoint và mode trong Figma, khoảng mười phút.

---

## Run-of-Show

### Mở đầu

**Time:** 8 phút

Hãy nhìn hai bản của cùng một màn hình. Bản một chỉ có hình. Bản hai có chú thích về breakpoint, spacing và state. Dev sẽ phải đoán gì ở bản đầu?

Không có câu trả lời đúng hay sai. Mục tiêu là thấy được những chỗ bị đoán.

---

### Phần 01: Từ trông xong đến dựng được

**Time:** 10 phút

**Ví dụ trước.** Một nút "Đặt lịch" trông đẹp trên bản chính. Dev hỏi ba câu: nút đổi màu thế nào khi bấm, khi bị vô hiệu hóa, khi đang gửi yêu cầu? Nếu file không có câu trả lời, dev sẽ tự chọn.

**Khái niệm.** Dev cần ba nhóm thông tin từ một file:
- Kích thước và cách co giãn theo breakpoint
- Spacing và cách các phần tử xếp với nhau
- Mọi state của một thành phần, và hành vi khi nội dung dài hơn dự kiến

**Check (30 giây).** Kể tên một state mà màn hình của bạn chưa vẽ.

---

### Phần 02: Annotate để không ai phải đoán

**Time:** 10 phút

**Ví dụ trước.** Một danh sách có ba cột ở màn hình rộng. Khi màn hình hẹp lại, cột thứ ba đi đâu? Nếu annotation chỉ ghi "responsive", dev vẫn phải đoán.

**Khái niệm.** Annotate theo thứ tự: breakpoint trước, rồi spacing, state, và hành vi. Hành vi viết dưới dạng "khi X thì Y". Điều chưa chốt ghi thành `[to confirm]`, để dev biết cần hỏi ai.

**Check (30 giây).** Viết một câu "khi X thì Y" cho màn hình của bạn.

---

### Phần 03: Accessibility trước khi handoff

**Time:** 8 phút

**Ví dụ trước.** Chữ xám nhạt trên nền trắng trông sạch. Ở ngoài nắng hoặc với người thị lực kém, chữ đó gần như không đọc được.

**Khái niệm.** Kiểm ba mục, hai lần:
- **Contrast.** Chữ thường cần tỷ lệ 4.5:1 so với nền. Chữ lớn và thành phần giao diện (viền ô nhập, icon) cần 3:1 (WCAG 2.2, 1.4.3 và 1.4.11).
- **Vùng chạm.** Vùng bấm tối thiểu 24 × 24 CSS px ở mức AA (WCAG 2.2, 2.5.8). Nền tảng iOS và Android khuyến nghị lớn hơn, nhưng đó là hướng dẫn, không phải ngưỡng tuân thủ. [to confirm]
- **Thứ tự focus.** Bấm Tab, thứ tự đi có theo thứ tự đọc không? Focus có thấy rõ không (WCAG 2.2, 2.4.3 và 2.4.7)?

Trên file, kiểm trước khi dev build. Trên bản build, kiểm lại bằng bàn phím và trình duyệt, với cùng ba mục.

**Check (30 giây).** Contrast của chữ phụ trên nền của màn hình bạn là bao nhiêu?

---

### Phần 04: Gói handoff cho AI

**Time:** 9 phút

**Ví dụ trước.** Một AI tool được yêu cầu dựng một màn hình danh sách. Nó tự chọn màu, khoảng cách và kiểu chữ, vì không ai nói với nó hệ thống có gì. Kết quả trông ổn nhưng không khớp với design system.

**Khái niệm.** Gói cho AI giống gói cho dev, nhưng người đọc là AI tool:
- **Rules file (`AGENTS.md`).** Một file ngắn, chỉ trỏ tới các file chi tiết như `preferences.md` và các rules dựng màn hình.
- **Design system artifacts.** `tokens.css`, component inventory, interaction pattern.
- **PRD cho màn hình đang làm.** Mục tiêu, flow, state, điều kiện đúng.
- **Prototype HTML.** Tài liệu tham chiếu hành vi. AI tool đọc được cấu trúc, màu, spacing và state vì HTML là text.
- **Iteration log.** Ghi lỗi theo layer: rule, template, token hoặc prompt.

Prototype chỉ để kiểm chứng hành vi và flow. Code production là việc của dev.

**Handoff prototype.** Prototype cũng nên được gửi kèm, với vai trò tài liệu tham chiếu hành vi. Spec trả lời nó trông thế nào và theo quy tắc gì, còn prototype trả lời dùng thì ra sao.

| Loại prototype | Dev dùng để | Dev không nên lấy |
|---|---|---|
| Prototype click trong Figma | Xem flow, thứ tự màn hình, chuyển cảnh | Kích thước hay hành vi chưa ghi trong spec |
| Prototype bằng code hoặc do AI dựng | Thử state, bàn phím, nội dung dài, breakpoint | Cấu trúc code, xử lý dữ liệu, bảo mật |

Khi gửi prototype, ghi kèm:

- Link đúng phiên bản đã chốt, kèm ngày
- Phạm vi: flow và state nào đã dựng
- Phần giả: dữ liệu giả, nút chưa nối, animation chỉ để minh họa
- Kết quả test: đã sửa gì, còn mở gì
- Khi prototype khác spec thì theo spec

Nếu prototype được dựng trên đúng design system và codebase của team, dev có thể tái dùng một phần. Team cần thống nhất điều này trước khi handoff.

Với AI tool, file prototype HTML dùng được khi đạt các điều kiện sau:

- Màu và spacing lấy từ `tokens.css`, không gõ cứng
- Mỗi state mở được riêng, ví dụ thêm `?state=error` vào địa chỉ
- Ghi rõ phần nào là giả: dữ liệu, nút chưa nối
- Đã tự kiểm contrast, vùng chạm và thứ tự focus, vì AI tool dễ chép nguyên lỗi từ prototype
- Ghi rõ đây là tài liệu tham chiếu. Khi khác spec thì theo spec

**Check (30 giây).** Lỗi nào trong prototype của bạn nên sửa ở rule thay vì sửa từng màn hình?

---

### Bridge

**Time:** 4 phút

1. Nghỉ ngắn (1 phút).
2. Ba câu hỏi nhanh: kể tên ba thông tin dev sẽ phải đoán nếu thiếu; contrast tối thiểu của chữ thường là bao nhiêu; `AGENTS.md` trỏ tới đâu.
3. Cheat sheet bên dưới và ba phần thực hành tiếp theo.

**Cheat sheet:** gói handoff gồm file, spec markdown, checklist accessibility, rules, UX audit khi có bản build, và gói cho AI (`AGENTS.md`, design system artifacts, prototype HTML, PRD, iteration log).

---

### Practice

**Time:** 37 phút

Ba phần chạy liền nhau. Phần (a) và (b) làm trên prototype của bạn, phần (c) làm trên bản build mẫu.

**(a) 17 phút: Annotate và kiểm tra.** Annotate breakpoint, spacing, state và hành vi của màn hình chính. Chạy checklist accessibility trên file. Viết spec markdown cho màn hình đó.

**(b) 10 phút: Rules file và iteration log.** Viết `AGENTS.md` ngắn, trỏ tới ít nhất hai file trong gói. Ghi một mục đầu tiên trong iteration log, với lỗi (nếu có) và layer.

**(c) 10 phút: Audit bản build mẫu.** Mở [bản build mẫu](../assets/sample-build.html) và audit trang theo spec bên dưới cùng checklist accessibility. Mỗi lệch ghi thành một dòng trong iteration log, kèm layer cần sửa.

**Spec của bản build mẫu: màn hình "Lịch hẹn của tôi"**

- **Breakpoint.** Dưới 600 px: một cột, padding trang 16 px. Từ 600 px: hai cột, padding trang 24 px. Nội dung rộng tối đa 800 px.
- **Spacing.** Giữa các thẻ 12 px, trong thẻ 16 px.
- **Màu.** Chữ chính `#1F2328`, chữ phụ `#57606A`, nền `#FFFFFF`, nút chính `#1D4ED8` với chữ trắng, chữ báo lỗi `#B42318`.
- **Thành phần.** Nút "Đặt lịch mới" nằm bên phải tiêu đề. Mỗi thẻ có tên dịch vụ, thời gian, địa điểm, nút Sửa và nút Hủy.
- **Hành vi.** Khi tên dịch vụ dài hơn một dòng thì rút gọn bằng dấu "…". Các nút chưa nối chức năng.
- **State.** Xem từng state bằng cách thêm `?state=loading`, `?state=empty` hoặc `?state=error` vào cuối địa chỉ trang.
  - Default: danh sách lịch hẹn.
  - Loading: dòng "Đang tải lịch hẹn…" và ba thẻ giữ chỗ.
  - Empty: dòng "Bạn chưa có lịch hẹn nào."
  - Error: dòng "Không tải được lịch hẹn." và nút "Thử lại".
- **Vùng chạm.** Mọi nút tối thiểu 44 × 44 px.
- **Focus.** Thứ tự Tab: "Đặt lịch mới", rồi từng thẻ từ trái sang phải và từ trên xuống, trong mỗi thẻ Sửa trước Hủy. Focus có viền 3 px màu `#1D4ED8`.

---

### Kết

**Time:** 4 phút

Rà lại success check của buổi. Phần còn dở trở thành homework. Một câu để nghĩ về vòng iterate: sau bản audit, bạn sẽ sửa rule nào trước?

---

## AI in Practice

### 🤖 Try this with AI

> Dán vào AI chat tool:
> *"Đây là các annotation tôi đã viết cho một màn hình (dán annotation). Soạn một bảng spec gồm: breakpoint, spacing, state, hành vi. Chỉ dùng thông tin tôi đã viết. Với mỗi chỗ thiếu, ghi là `[to confirm]`, không tự điền."*

### 🧠 Critical thinking prompt

- Bảng spec AI soạn có dòng nào không có trong annotation của bạn không?
- AI có điền giá trị vào chỗ thiếu thay vì ghi `[to confirm]` không?
- Dev đọc bảng spec đó có cần hỏi lại không? Hỏi về điều gì?

### ✍️ Prompt engineering tip

Đưa AI tool annotation bạn đã viết trước, rồi mới yêu cầu nó soạn bảng. Nếu bạn yêu cầu bảng ngay từ đầu, bạn sẽ không biết phần nào là của bạn và phần nào là AI tự thêm.

### ⚖️ Ethics consideration

Khi đưa thiết kế của công ty cho AI tool, bạn cần biết công cụ đó lưu hay dùng dữ liệu của bạn để làm gì. Kiểm tra chính sách trước khi đưa file thật vào.

---

## Assessment

### Quick knowledge check

1. Kể tên ba thông tin dev sẽ phải đoán nếu một màn hình thiếu chúng.
2. Contrast tối thiểu cho chữ thường và chữ lớn là bao nhiêu?
3. Vì sao iteration log phải ghi lỗi theo layer?

### Reflection prompt (homework)

> *"Trong gói handoff của bạn, phần nào bạn đoán nhiều nhất khi làm? Bạn sẽ đưa thông tin đó vào rule nào để lần sau không phải đoán nữa?"*

---

## Further Resources

- W3C, *Web Content Accessibility Guidelines (WCAG) 2.2*: 1.4.3, 1.4.11, 2.4.3, 2.4.7, 2.5.8
- Tài liệu về design tokens và variables trong Figma (Help Center)
- Lesson AI Prototype Development (Lesson 1 và 3 trong `03-develop/`): rules file và iteration

---

*Winnie Nguyen · UX Class · Last updated November 2026*
