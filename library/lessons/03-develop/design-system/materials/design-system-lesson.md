---
title: "Design System"
summary: "Hiểu design system gồm gì, dựng trên Figma ra sao, khác gì bản trong code, và chuẩn bị để AI đọc được ở buổi prototype."
subtitle: "Từ màn hình đã có đến một hệ thống AI đọc được"
type: lesson
program: ux-class
tags: [design-system, atomic-design, components, system-thinking, intermediate, figma]
level: intermediate
duration: "60+ min"
date: 2026-12-05
draft: true
source: adapted-from-private-session
slides: "https://claude.ai/artifact/2XttocTrWFmJaygtuRUnFM"
previous-session: "Concept validation (user/stakeholder feedback)"
next-session: "AI Prototype"
programs: [ui-ux-fundamentals:07, mid-to-senior:06]
---

> Bản trên main trước khi gộp (deck 40 slide, 2026-12-01): `_archive/design-system-lesson-pre-merge-main-2026-12-05.md`; research ở `../learning/research.md`.

> Đồng bộ ngày 2026-12-05 từ deck 56 slide (trong đó 3 slide đang ẩn). Bản cũ (tiếng Anh, 45 phút): `_archive/design-system-lesson-pre-deck-sync-2026-12-05.md`. Phần giảng chi tiết nằm trong speaker notes của slide outline.

## Abstract

Tài liệu này mô tả buổi Design System dành cho designer đã có màn hình hoặc concept được kiểm chứng. Buổi học đi từ một lỗi quen thuộc (cùng một nút nhưng mỗi màn hình một kiểu) đến một design system nhỏ đặt trong Figma, đủ rõ để developer và công cụ AI đọc được.

Nội dung gồm sáu phần: lý do cần một hệ thống, Atomic Design, vẽ màn hình trước khi dựng hệ thống, set up trên Figma, đối chiếu Figma với code, và design system cho AI.

---

## Learning Objectives

Sau buổi học, học viên có thể:

1. **Phân biệt** design system, token và UI kit
2. **Tách** một màn hình thành tokens, atoms, molecules, organisms, templates và pages
3. **Chọn** phần nên thành component từ interface inventory của 5 đến 7 màn hình luồng chính
4. **Set up** variables (primitive và semantic), component property, cách đặt tên và cấu trúc file trên Figma
5. **Nhận ra** các chỗ Figma và code thường lệch nhau, và các việc designer làm được để bớt lệch
6. **Rà** một file Figma theo checklist tám mục trước khi đưa cho công cụ AI

---

## Materials Needed

- File Figma của dự án đang làm
- Ba màn hình ví dụ của app đặt lịch hẹn: Chọn dịch vụ, Chọn giờ, Xác nhận (có sẵn trên slide)
- Gói Figma Starter đủ cho bài thực hành; publish library và Dev Mode được demo trên gói Pro

---

## Session Plan

Thời lượng cả buổi là hơn một giờ. Thời lượng từng phần: **[to confirm]**.

| # | Phần | Slide | Nội dung | Tương tác |
|---|---|---|---|---|
| 0 | Mở đầu | 1 đến 3 | Cover, agenda | Ice breaker: công ty đang dùng design system thế nào |
| 1 | Why a system | 4 đến 8 | Một nút ba kiểu, design system (slide UI kit đang ẩn) | Thảo luận "UI kit là đủ?" (đang ẩn) |
| 2 | Atomic Design | 9 đến 22 | Năm cấp, tokens, lỗi hay gặp, tách và dựng | Thảo luận: component hay màn hình trước? |
| 3 | Screens first | 23 đến 33 | Vẽ màn hình, tìm phần lặp, interface inventory | |
| 4 | Setup in Figma | 34 đến 41 | Variables, property, tên, cấu trúc file | |
| 5 | Figma and code | 42 đến 49 | Đối chiếu, trạng thái, cầu nối | Kể chuyện handoff; thảo luận: dọn hay đưa luôn? |
| 6 | System for AI | 50 đến 55 | AI đọc gì, checklist | Q&A |
| 7 | Practice | 56 | Giao bài tập về nhà | |

---

## 1. Why a system

Ba màn hình đặt lịch dùng cùng nút "Tiếp tục" nhưng lệch bo góc (8 và 12), khoảng cách (16 và 20) và màu (#2F6FED và #2563EB). Mỗi lần vẽ lại, designer chọn một giá trị trông ổn.

- **Design system** là bộ quy ước chung được viết ra để dùng lại, và cần người chăm sóc. Hệ thống đáng làm khi sản phẩm còn phát triển lâu dài hoặc có hơn một người cùng làm. Bản thử nghiệm sắp bỏ thì chưa cần.
- **Token** là một cặp tên và giá trị ghi lại một quyết định thiết kế nhỏ, ví dụ `color/action/primary = #2F6FED`.
- **UI kit** là bộ sưu tập phần tử. Design system có thêm tokens và quy tắc dùng.

## 2. Atomic Design

Atomic Design là phương pháp của Brad Frost để xây design system theo thứ bậc [1]. Frost mô tả đây là mental model chứ không phải quy trình tuyến tính [1].

| Cấp | Định nghĩa ngắn | Ví dụ trên app đặt lịch |
|---|---|---|
| Atoms | Phần tử nhỏ nhất, tách nữa là mất chức năng | Nút, label, ô nhập, icon |
| Molecules | Vài atom ghép lại để làm một việc | Một dòng giờ trống |
| Organisms | Khu vực riêng, phức tạp hơn | Header, danh sách giờ trống |
| Templates | Bố cục đặt component vào chỗ, chưa có nội dung thật | Khung màn hình Chọn giờ |
| Pages | Template có nội dung thật, dùng để kiểm tra hệ thống | Màn hình Chọn giờ ngày 12/12 với sáu giờ thật |

Tokens nằm dưới atoms. Ví dụ ảnh của từng cấp lấy từ GOV.UK Design System [2].

Bốn lỗi hay gặp: dựng hệ thống trước khi có màn hình, làm năm cấp như checklist tuần tự, không thử trên các màn hình thật, và có atoms mà không có tokens. Khi làm, designer tách từ page xuống tokens, dựng ngược lại từ tokens lên, rồi đặt vào page để kiểm tra.

## 3. Screens first

1. Chọn 5 đến 7 màn hình của luồng chính.
2. Vẽ từng màn hình trên Figma.
3. Đặt các màn hình cạnh nhau.
4. Khoanh những phần lặp lại.

Ví dụ trên slide: các main screens của một app mua nông sản, và một bài brainstorm đi từ bản phác luồng đặt ghế ở bãi biển đến vùng màn hình, interaction pattern, component theo từng pattern và danh sách gộp (ảnh trong `../assets/`).

**Interface inventory** là bảng gom giao diện đang có, mỗi kiểu phần tử một ảnh chụp. Frost ước lượt đầu mất khoảng 30 đến 90 phút [1]. Phần tử lặp từ hai, ba lần trở lên đáng cân nhắc thành component. Mốc này là kinh nghiệm làm nghề, không phải quy tắc.

## 4. Setup in Figma

- **Variables:** primitive giữ giá trị thô (`blue/500`), semantic đặt theo vai trò (`color/action/primary`) và alias tới primitive. Component chỉ dùng semantic.
- **Property:** Variant, Boolean, Text, Instance swap, Slot.
- **Tên:** nhóm bằng dấu `/`, biến thể nằm trong property, mô tả ghi khi nào dùng và khi nào không.
- **Cấu trúc file:** Cover, Foundations, Components, Templates, Pages.

Atlassian, GOV.UK và Carbon chia theo Foundations, Components, Patterns hoặc tên gần giống, thay vì atoms và molecules [2][3][4].

## 5. Figma and code

| Figma | Code |
|---|---|
| Variant, property | Prop |
| Variable | Token, CSS variable |
| Mode | Theme |
| Auto layout | Flexbox |

Năm chỗ hay lệch: trạng thái, co giãn, accessibility, logic và nội dung thật. Các cầu nối gồm design tokens dạng JSON theo DTCG 2025.10 [5], code syntax của variable, Dev Mode và Code Connect.

Designer bớt được độ lệch bằng bốn việc: đặt tên property giống prop, vẽ đủ trạng thái, dùng variable thay vì gõ tay, và ghi một dòng mô tả cạnh component.

## 6. System for AI

Hardik Pandya (Atlassian) mô tả trường hợp AI chọn hai mã màu link khác nhau trong cùng một giao diện [6]. Đây là chia sẻ của người làm nghề, chưa phải nghiên cứu đo lường.

Công cụ AI đọc variables và code syntax, tên component và property, annotation, và code thật nếu có Code Connect [7].

**Checklist file AI đọc được:**

1. Màu và khoảng cách lấy từ variables
2. Variable đặt tên theo vai trò
3. Instance không bị detach
4. Tên component và property có nghĩa
5. Đủ trạng thái và một dòng mô tả
6. Layer có tên theo vai trò
7. Frame dùng auto layout
8. Một template dựng từ components

**Bản chữ của design system** là file Markdown gồm danh sách token, component inventory, vài quy tắc dùng và quy tắc accessibility. File này là đầu vào cho buổi AI Prototype.

---

## Assessment

### Homework: vẽ màn hình, phân tích, rồi dựng design system

| Bước | Việc cần làm |
|---|---|
| Vẽ màn hình | Chọn một dự án, vẽ hoặc chọn lại 5 đến 7 main screens trên Figma |
| Phân tích | Dựa trên các main screens, chỉ ra token, atom, molecule, organism, template và page |
| Dựng design system | Dựng master component trên Figma, gắn token vào component, dùng instance trên màn hình, gửi link có quyền xem |

---

## Limitations

- Thời lượng từng phần chưa được đo. **[to confirm]**
- Deck đã bỏ hai quick check, slide năm chỗ lệch giữa Figma và code, và slide bản chữ của design system. Phần chữ về năm chỗ lệch (mục 5) và bản chữ (mục 6) còn giữ trong tài liệu: **[to confirm]**.
- Deck đã bỏ slide cách các hệ thống lớn đặt tên (Atlassian, GOV.UK, Carbon); có giữ đoạn này ở mục 4 không: **[to confirm]**.
- Deck đã bỏ slide về gói Figma và slide sơ đồ primitive và semantic; có đưa lại không: **[to confirm]**.
- Gói và tính năng của Figma thay đổi theo thời gian, nên cần đối chiếu trang giá trước khi dạy.
- Phần AI dựa trên tài liệu của nhà cung cấp và chia sẻ của người làm nghề.
- Bản cũ có 5 activity, các case study (Airbnb, Shopify, IBM, Atlassian, Spotify), mục AI in Practice và hai homework. Deck không dùng các phần này; việc giữ lại phần nào: **[to confirm]**.

## Connection to the series

Buổi trước kiểm chứng concept. Buổi này biến màn hình của concept đó thành một hệ thống nhỏ. Buổi AI Prototype dùng thẳng file Figma và bản chữ của design system.

## References

Link và ngày truy cập của [3], [4], [6], [7] chưa được ghi lại trong deck: **[to confirm]**.

1. Brad Frost, *Atomic Design*. https://atomicdesign.bradfrost.com/
2. GOV.UK Design System (Open Government Licence v3.0).
3. IBM, Carbon Design System.
4. Atlassian Design System.
5. W3C Design Tokens Community Group, bản ổn định 2025.10 (công bố 28/10/2025; chưa phải chuẩn chính thức của W3C).
6. Hardik Pandya, bài chia sẻ về dựng giao diện cùng AI.
7. Figma, blog và tài liệu cho developer về MCP.
