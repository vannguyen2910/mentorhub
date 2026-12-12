---
title: "UI Fundamentals: Practice"
type: practice
program: standalone
lesson: ui-fundamentals
duration: "16 min in class + homework"
draft: true
---

## Goal

Bạn chọn một trong các concept của chính mình cho một bước trong process map, và nói được vì sao bằng một lý do không có chữ "trông". Sau buổi này bạn có một decision sheet ghi lý do từng quyết định, và ở bài tập về nhà bạn vẽ lại một màn hình thật với theme của product để có một token set. Cả hai là đầu vào cho buổi dựng trong Figma.

## Before you start

Phần này làm trước buổi học.

- Sitemap và process map từ bài Information Architecture Basics.
- Giấy và bút, hoặc một công cụ vẽ bất kỳ. Concept chỉ cần là thanh xám và hình đơn giản, chưa cần chữ thật.
- Một component từ thư viện công khai mà bạn thấy khó hiểu (ví dụ GOV.UK Design System, Material, Carbon). Đừng tìm hiểu lý do trước, vì sự khó hiểu chính là nguyên liệu của Layer 5.
- Cheat sheet 5 layer: `assets/cheat-sheets/ui-fundamentals-cheat-sheet.svg`.

### Pre-class 1 · Chọn flow và bước then chốt · 15 phút · YOU

- Đọc lại process map và chọn main flow.
- Chọn một bước then chốt, nơi người dùng phải hành động hoặc ra quyết định.
- Viết một câu về việc người dùng cần làm ở bước đó. Câu này là "job" mà Layer 2 dùng để kiểm tra hierarchy.

### Pre-class 2 · Vẽ 2 đến 3 concept · 30 phút · YOU

- Mỗi concept là một màn hình cho bước vừa chọn.
- Các concept khác nhau về cấu trúc, không chỉ khác màu hay font.
- Dùng thanh xám cho chữ và hình đơn giản cho nút, không viết nội dung thật.
- Dừng ở mức thô. Concept càng bóng bẩy thì bạn càng dễ bảo vệ nó bằng gu.

## Steps

Phần này làm trong buổi học, 16 phút.

### Step 1 · Chọn theo cảm giác · 2 phút · YOU

- Chọn concept bạn sẽ đưa vào sản phẩm và nói lý do trong một câu.
- Winnie ghi lại câu này để so sánh ở cuối buổi.

### Step 2 · Chạy 5 layer · 8 phút · YOU

- Chạy lần lượt Space, Hierarchy, Type, Colour, Component lên từng concept.
- Dừng ở layer đầu tiên không ổn của mỗi concept.
- Với mỗi quyết định, điền một dòng vào decision sheet (mẫu bên dưới).
- Layer 1 và 2 đối chiếu với process map: gì thuộc cùng nhóm ở bước này, và hành động chính duy nhất là gì.
- Thử blur và desaturate lên concept của bạn. Mỗi thử nghiệm chỉ mất vài giây.

### Step 3 · Chọn một concept · 1 phút · YOU

- Chọn một concept.
- Với mỗi concept còn lại, viết một dòng giải thích vì sao thua, theo layer chứ không theo gu.

### Step 4 · Giải thích với developer · 5 phút · YOU

- Winnie đóng vai developer và hỏi "says who?" cho từng dòng của decision sheet.
- Bạn trả lời cho đến khi lý do đứng được mà không cần chữ "trông".
- Cuối bước, so câu ở Step 1 với lý do bây giờ: lý do có thay đổi không?

## Homework

Bài tập về nhà: vẽ lại một màn hình thật với theme của product bạn, để học cách người ta sắp xếp bố cục và áp dụng UI. Bản vẽ lại chỉ để học, không dùng nguyên cho product thật và không đăng công khai, trừ khi nguồn là design system mở có giấy phép và bạn đã ghi nguồn.

### Step 5 · Chọn màn hình tham chiếu · 20 phút · YOU

- Chọn một màn hình thật cùng loại tác vụ với product của bạn, không nhất thiết cùng ngành. Ví dụ product có màn hình theo dõi thì chọn màn hình theo dõi của một app khác.
- Chụp ảnh, ghi nguồn, rồi viết một câu: màn hình này làm công việc gì cho người dùng.
- **File:** `reference.png` và `reference-notes.md`

### Step 6 · Đo bản gốc bằng năm layer · 40 phút · YOU

- Chỉ đo, chưa vẽ. Mỗi layer một dòng, có số thật.
- Space: các gap đo được, và gap nào không nằm trên thang chia. Hierarchy: phần tử primary và cách nó nổi lên. Type: số cỡ chữ và số weight. Colour: mỗi màu làm vai trò gì, contrast của chữ phụ. Component: những component nào là component có sẵn.
- **File:** `reference-audit.md`

### Step 7 · Vẽ lại với theme của bạn · 60 phút · YOU

- Giữ cấu trúc nhóm và thứ bậc của bản gốc. Thay token bằng token của product bạn: màu theo role, font, thang spacing.
- Mọi giá trị spacing nằm trên thang 8. Chữ dùng tối đa ba cỡ và hai weight. Mỗi màu có một role.
- Viết token của theme ra thành một bảng, và ghi ít nhất một thứ vẫn chưa được định nghĩa. Dùng `assets/layer-4-colour/token-audit-template.svg` làm bố cục.
- **File:** `redrawn-screen.png` và `theme-tokens.md`

### Step 8 · Ba chỗ theme buộc bạn đổi quyết định · 20 phút · YOU

- Tìm ba chỗ mà theme của bạn khiến bạn phải làm khác bản gốc. Ví dụ màu brand không đạt contrast ở chỗ bản gốc dùng xám, hoặc font của bạn rộng hơn nên dòng bị ngắt khác đi.
- Mỗi chỗ ghi: bản gốc làm gì, bạn đổi gì, thuộc layer nào, và vì sao.
- **File:** `theme-changes.md`

### Step 9 · Hai câu nói với developer · 10 phút · YOU

- Chọn hai layer mà bản gốc làm tốt nhất và viết cho mỗi layer một câu nói với developer. Câu nêu ràng buộc hoặc chi phí, không dùng chữ "trông".
- **File:** thêm vào cuối `reference-audit.md`

## Decision sheet

Mỗi dòng ghi một quyết định.

| Layer | Quyết định (concept chọn) | Luật hoặc nguyên tắc | Câu nói với developer | Vì sao concept khác thua |
|---|---|---|---|---|
| 1 · Space | | | | |
| 2 · Hierarchy | | | | |
| 3 · Type | | | | |
| 4 · Colour | | | | |
| 5 · Component | | | | |

## Output

- `decision-sheet.md` (làm trong buổi học)
- `reference.png` và `reference-notes.md`
- `reference-audit.md`
- `redrawn-screen.png` và `theme-tokens.md`
- `theme-changes.md`

## Self-check

- [ ] Decision sheet có đủ năm dòng, và mỗi dòng có một lý do không dùng chữ "trông".
- [ ] Mỗi concept còn lại có một dòng vì sao thua, theo layer.
- [ ] Bảng đo bản gốc có số thật ở mỗi layer, không có dòng nào chỉ là nhận xét chung.
- [ ] Mọi giá trị spacing trong bản vẽ lại nằm trên thang 8.
- [ ] Token của theme ghi ít nhất một thứ chưa được định nghĩa, và chữ phụ đạt contrast 4,5:1.
- [ ] Có đủ ba chỗ theme buộc bạn đổi quyết định, mỗi chỗ gắn với một layer.
- [ ] Hai câu nói với developer không chứa chữ "trông".

## If you get stuck

- **Chưa có concept nào khác biệt về cấu trúc:** thử đổi vị trí của hành động chính (đầu trang, cuối trang, cố định ở đáy) hoặc cách nhóm nội dung (một danh sách dài hay hai nhóm). Hai cách đó khác nhau về cấu trúc.
- **Không tìm ra layer nào không ổn:** chạy blur rồi desaturate lên concept. Nếu vẫn không thấy gì, ghi rõ "layer này đạt" cùng lý do. Decision sheet vẫn cần một dòng cho layer đó.
- **Không biết bước nào là bước then chốt:** chọn bước mà nếu người dùng làm sai thì họ mất công hoặc mất tiền.
