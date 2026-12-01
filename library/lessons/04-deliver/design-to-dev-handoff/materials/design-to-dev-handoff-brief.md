---
title: "Design-to-Dev Handoff"
type: lesson
audience: ux-class
level: junior
duration: "90 min"
status: brief, chưa duyệt
---

## Purpose
Sau buổi này, học viên gói được một handoff mà đội kỹ thuật dựng được mà không phải đoán: file, spec (dạng markdown), checklist accessibility, các rule, và (khi đã có bản build) một UX audit so với gói đó. Học viên cũng gói được phần handoff cho AI (rules file, design system artifacts, iteration log) để AI tool dựng prototype đúng hệ thống. Handoff là một vòng lặp: sau khi dev build, kết quả audit quay lại thành vòng iterate tiếp theo.

## Structure
Thứ tự: theory ngắn về khoảng cách giữa "trông xong" và "dựng được", annotate, accessibility, gói handoff, rồi thực hành trên prototype của học viên, gồm cả phần audit bản dev đã build.

1. Mở đầu, 8 phút: hai bản màn hình giống nhau, một bản chỉ có hình, một bản có chú thích. Hỏi học viên: dev sẽ phải đoán gì ở bản đầu? Đầu vào là prototype từ buổi Hand-Built Prototype và kết quả test từ Solution Validation.
2. Theory 1, Dev cần gì từ một file, 10 phút: file đẹp khác file dựng được. Các loại thông tin dev cần: kích thước theo breakpoint, spacing, mọi state (default, hover, focus, disabled, error, loading, empty), hành vi khi co giãn và khi nội dung dài hơn dự kiến, quy tắc dùng lại component.
3. Theory 2, Annotate để không ai phải đoán, 10 phút: cách annotate breakpoint, spacing và state; cách ghi hành vi dưới dạng "khi X thì Y"; cách tách cái đã chốt với cái còn mở (`[to confirm]`).
4. Theory 3, Accessibility trước khi handoff, 8 phút: kiểm trên file, trước khi dev build. Ba mục: contrast, vùng chạm, thứ tự focus. Và kiểm sau khi build: cùng ba mục nhưng trên trình duyệt, bằng bàn phím.
5. Theory 4, Gói handoff cho AI, 9 phút: khác gói truyền thống ở chỗ người nhận là AI tool, nên gói phải có rules file (`AGENTS.md` ngắn, trỏ tới `preferences.md`, rules dựng màn hình), design system artifacts (`tokens.css`, component inventory, interaction pattern), PRD cho màn hình đang làm, và iteration log ghi lỗi theo layer (rule, template, token, prompt). Prototype chỉ để kiểm chứng hành vi; code production là việc của dev.
6. Bridge, 4 phút: gói handoff gồm những gì (file, spec markdown, checklist, rules, UX audit khi có bản build, gói cho AI). Phát cheat sheet.
7. Practice, 37 phút: (a) 17 phút, học viên annotate prototype của mình (breakpoint, spacing, state, hành vi), chạy checklist accessibility trên file, viết spec markdown. (b) 10 phút, học viên viết `AGENTS.md` router và một mục đầu tiên của iteration log cho prototype của mình, ghi lỗi (nếu có) theo layer. (c) 10 phút, học viên nhận một bản build mẫu (do Winnie chuẩn bị, có lỗi cài sẵn) và audit theo spec đi kèm trang mẫu và checklist accessibility, ghi các lệch như vòng iterate.
8. Kết, 4 phút: rà success check; ghi phần còn dở thành homework.

Tổng 90 phút (8 + 37 + 4 + 37 + 4), với Theory gồm bốn phần 10 + 10 + 8 + 9 phút (đổi 2026-11-27 khi thêm phần handoff prototype). Không có buffer riêng; nếu quá giờ, phần (c) rút còn 5 phút và đưa phần ghi chép vào homework.

Cách dạy: theory-first, nhưng mỗi phần theory dùng ngay trong Practice. Winnie chỉ ra chỗ thiếu khi học viên annotate, không chữa thay.

## Learning objectives
1. Giải thích được khoảng cách giữa một thiết kế trông xong và một thiết kế dev dựng được, và chỉ ra ít nhất ba thông tin dev sẽ phải đoán nếu thiếu.
2. Annotate được breakpoint, spacing, state và hành vi của một màn hình để không có giá trị nào phải đoán.
3. Chạy được kiểm tra accessibility cơ bản (contrast, vùng chạm, thứ tự focus) trên file trước khi handoff.
4. Đóng gói được một handoff gồm file, spec markdown, checklist và rule mà đội kỹ thuật có thể dựng từ đó.
5. Audit được một bản dev đã build theo gói handoff và ghi lệch thành đầu vào cho vòng iterate tiếp theo.
6. Viết được rules file (`AGENTS.md` router) và một mục iteration log cho prototype của mình, ghi lỗi theo layer (rule, template, token, prompt), để AI tool đọc được hệ thống khi dựng lại.

Success check: file có annotation đầy đủ cho breakpoint, spacing và state; checklist accessibility có kết quả cho cả ba mục; spec markdown có đủ mục để dev không phải hỏi lại; bản audit ghi lệch theo từng mục của gói; `AGENTS.md` trỏ đúng tới các file có trong gói và có ít nhất một mục iteration log.

## Key decisions
- Level: junior. Lý do: intermediate đã có sẵn kiến thức về handoff, lesson này dạy quy trình và thói quen. Học viên dùng prototype đã làm ở buổi trước làm đầu vào.
- Vị trí: sau Solution Validation & User Testing, trước Reflection & Next Steps. Đây là lesson thứ 11 của chuỗi UI/UX Fundamentals (`ui-ux-fundamentals:11`). Solution Validation hiện có `next-session: "Reflection & Next Steps"`, cần cập nhật khi lesson được duyệt.
- Chủ đề lặp lại: iteration. Handoff không phải điểm kết thúc. UX audit bản build là đầu vào của vòng sau, không phải nghiệm thu.
- Accessibility hai lần: kiểm trên file (trước build) và kiểm trên bản build (sau build), dùng cùng một checklist để so sánh được.
- Gói handoff theo kiểu truyền thống: file Figma, spec dạng markdown, checklist, rules (đặt tên, spacing, state), và UX audit khi có bản build. Không dạy Dev Mode chi tiết và không dạy code.
- AI in Practice (LP-4): học viên tự annotate và tự viết spec trước. AI chat tool chỉ được dùng để soạn bảng spec từ annotation học viên đã viết; học viên đối chiếu từng dòng với file và ghi dòng nào AI bịa hoặc bỏ sót. Không dùng AI để chạy accessibility check.
- Gói AI (thêm 2026-11-25, Winnie chọn đưa vào brief này): nằm trong Theory 4 và phần (b) của Practice. Vòng lặp iterate là dựng, review, phân loại theo layer, sửa đúng layer, propagate, audit lại. Các mảnh rules file, design system artifacts và PRD được lấy từ lesson AI Prototype Development (Lesson 1 và 3) để không viết lại hai nguồn. Mục AI in Practice vẫn giữ quy tắc: học viên viết rules và log trước, AI chỉ soạn bản nháp.
- Bản build mẫu cho phần (c) do Winnie chuẩn bị, có lỗi cài sẵn (state thiếu, vùng chạm nhỏ, focus nhảy sai). Không dùng sản phẩm thật của học viên.
- Cắt: Dev Mode chi tiết, code export, design token pipeline (thuộc Design System), kiểm thử tự động, đánh giá với screen reader đầy đủ. Accessibility chỉ ở mức cơ bản, đủ để học viên không bỏ sót ba mục đã chọn.
- Ngôn ngữ: tiếng Việt, theo `vi-voice`. Tên file, slug và front matter dùng tiếng Anh.
- Lesson viết generic: không nêu tên học viên hay chi tiết nhận dạng nào.

## Sources
Nguồn sẽ dùng để nêu như sự thật (kiểm lại trước khi viết lesson):
- W3C, WCAG 2.2: 1.4.3 Contrast (Minimum) (4.5:1 cho chữ thường, 3:1 cho chữ lớn); 1.4.11 Non-text Contrast (3:1 cho thành phần giao diện và trạng thái); 2.4.3 Focus Order; 2.4.7 Focus Visible; 2.5.8 Target Size (Minimum) (tối thiểu 24 x 24 CSS px, mức AA).
- Ghi chú về vùng chạm khuyến nghị cao hơn của nền tảng (Apple HIG, Material Design) là hướng dẫn, không phải ngưỡng tuân thủ. Chưa kiểm lại; ghi `[to confirm]` đến khi tra.

Chưa tìm nguồn cho: tỷ lệ handoff thiếu thông tin trong thực tế, thời gian dev phải hỏi lại, hay hiệu quả của checklist. Không nêu con số nào cho đến khi có nguồn.

## [to confirm]
- Ngưỡng vùng chạm: chọn 24 px (WCAG 2.2 AA) làm mức tối thiểu cho lesson và nêu 44 pt / 48 dp là khuyến nghị nền tảng. Cần Winnie xác nhận.
- Có dùng Figma Dev Mode trong buổi không, hay học viên chỉ cần file và spec? Đề xuất: không dạy Dev Mode, chỉ nói đến nó trong phần Bridge.
- Đã chốt 2026-11-27: bản build mẫu là `assets/sample-build.html`, spec nằm trong lesson, đáp án ở `learning/sample-build-answer-key.md`.
- Liên kết với "Reflection & Next Steps": cập nhật `next-session` của Solution Validation khi lesson được duyệt.
- Audience: đề xuất `ux-class`. Nếu dạy cho private training thì phần Practice đổi thành làm trên prototype của chính mentee.
