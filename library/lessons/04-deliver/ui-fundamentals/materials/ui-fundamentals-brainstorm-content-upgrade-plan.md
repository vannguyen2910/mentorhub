# UI Fundamentals: Kế hoạch nâng cấp nội dung và ảnh thực tế

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans. Steps dùng checkbox `- [ ]`.

**Goal:** Thay phần lớn "graphic trừu tượng + lý thuyết" của deck bằng bằng chứng thật (nghiên cứu, số liệu, case sản phẩm thật) và ảnh thật (màn hình sản phẩm, ảnh chụp, ví dụ before/after), mà không tăng thời lượng 90 phút.

**Architecture:** Nghiên cứu đi trước, vào một file research riêng. Từ đó mới sửa `*-lesson.md` (nguồn sự thật), rồi `*-slide-outline.md`, rồi deck trên Claude, theo đúng quy tắc sync của repo. Ảnh chia hai bậc: bậc công khai (giấy phép mở, được commit và lên site) và bậc dạy trực tiếp (ảnh chụp app thương mại, chỉ dùng trên deck, không commit).

**Tech Stack:** Markdown, `build-home.py`, `notes-audit.py`, `consistency.py`, deck Slides trên Claude (`project/slides/*.html`), Figma (nếu hết giới hạn).

**Spec:** Yêu cầu của Winnie ngày 2026-12-09: "nội dung hơi nghèo và thiếu thực tế, deep research hơn về UI fundamentals, lấy thêm nhiều hình ảnh minh hoạ, không chỉ graphic không thực tế". Nền: `ui-fundamentals-lesson.md`, `ui-fundamentals-slide-outline.md`, `assets/SOURCES.md`.

## Global Constraints

- Thời lượng giữ **90 phút** (hiện 86 phút scripted). Thêm ví dụ thật thì thay hoặc rút ví dụ cũ, không cộng thêm slide dài.
- `*-lesson.md` là nguồn sự thật. Sửa lesson trước, outline sau, deck cuối. Sửa một file thì kiểm file ghép đôi trong cùng lần làm.
- Trước khi đổi cấu trúc lesson: chép bản cũ sang `materials/_archive/` với hậu tố `-pre-real-evidence-2026-12-09`.
- Không nhắc tên mentee. Không đưa tên công cụ AI cụ thể (dùng "AI chat tool"). Tên sản phẩm thật dùng làm ví dụ UI thì được.
- Tiếng Việt: đọc `_system/rules/vi-voice.md` trước, chạy `vi-edit` sau khi viết. Slide Title ≤ 6 từ, Kicker là vai trò slide, không có "Phần N".
- Speaker notes: đọc `_system/rules/slide-deck-rules.md` mục Speaker notes trước khi sửa outline; sau khi sửa chạy `python3 _system/scripts/notes-audit.py <outline.md>` và báo kết quả.
- Mỗi con số hoặc kết luận nghiên cứu phải có nguồn (tên, năm, link). Không có nguồn thì không đưa vào lesson.
- Mỗi ảnh phải có dòng trong `assets/SOURCES.md`: nguồn, giấy phép, slide dùng. Ảnh chưa rõ giấy phép chỉ vào bậc dạy trực tiếp.
- Sau khi sửa dưới `library/`: chạy `python3 _system/scripts/build-home.py` và báo đã rebuild.

## Review Focus

1. Ví dụ thật nhưng **sai phạm vi**: dùng case của một sản phẩm lớn để "chứng minh" một luật mà nghiên cứu gốc không nói (đúng kiểu Hick và Miller mà lesson đang dạy tránh). Mong đợi: mỗi case ghi rõ nghiên cứu gốc nói gì và không nói gì.
2. Ảnh app thương mại bị đưa lên site công khai qua `docs/`. Mong đợi: bậc dạy trực tiếp không nằm trong `library/**/assets/`.
3. Lesson phình quá 90 phút. Mong đợi: bảng Session Plan vẫn cộng ra ≤ 90.
4. Ảnh thật làm hỏng nguyên tắc "đổi đúng một biến". Ảnh sản phẩm thật có nhiều lỗi cùng lúc nên không dùng để dạy một layer riêng lẻ; chỉ dùng cho bước "nhìn và chẩn đoán layer nào hỏng trước".
5. Deck và outline lệch nhau sau khi sửa. Mong đợi: `sync-deck.py` dry run không báo drift.

## File Structure

| File | Việc |
|---|---|
| `research/ui-fundamentals-research.md` (mới) | Hồ sơ nghiên cứu: theo layer, mỗi layer có case, bằng chứng, nguồn, phạm vi áp dụng. Riêng tư, không đưa vào `SUMMARY`. |
| `assets/SOURCES.md` | Thêm bảng ảnh thật mới, thêm cột "Bậc" (công khai / dạy trực tiếp). |
| `assets/real-*/` (mới, theo layer) | Ảnh giấy phép mở, công khai. |
| `materials/ui-fundamentals-lesson.md` | Thay ví dụ trừu tượng bằng case thật, giữ thời lượng. |
| `materials/ui-fundamentals-slide-outline.md` | Slide mới hoặc đổi layout sang IMAGE / COMPARE với ảnh thật. |
| Deck trên Claude (`project/slides/*.html`, `deck.json`) | Dựng slide theo outline. |
| `materials/ui-fundamentals-practice.md`, `assets/cheat-sheets/` | Kiểm tra lại nếu tên ví dụ hoặc output đổi. |

---

### Task 1: Chấm điểm "nghèo ở đâu" theo từng slide

**Files:**
- Create: `research/ui-fundamentals-research.md` (mục 1)
- Read: `materials/ui-fundamentals-slide-outline.md` (44 slide), `assets/SOURCES.md`

**Interfaces:**
- Produces: bảng `Gap table` gồm cột `slide id | layer | hiện có (schematic / REAL / chữ) | thiếu gì | loại bằng chứng cần (nghiên cứu, case, ảnh)`. Task 2 và 3 lấy danh sách việc từ bảng này.

- [ ] **Step 1:** Với mỗi slide trong 44 slide của `deck.json` (`order`), ghi một dòng vào Gap table. Slide chỉ có schematic hoặc chữ thì đánh dấu `thiếu thật`.
- [ ] **Step 2:** Chọn tối đa 12 slide ưu tiên: ít nhất 2 slide mỗi layer (5 layer) và 1 slide phần Frame. Tiêu chí: slide đang dạy một nguyên tắc mà chưa có một ví dụ ngoài đời.
- [ ] **Step 3:** Verify: Gap table có đủ 44 dòng và danh sách ưu tiên ≤ 12. Lệnh: `grep -c '^| ' research/ui-fundamentals-research.md` rồi so với 44 + dòng tiêu đề.

### Task 2: Deep research theo layer

**Files:**
- Modify: `research/ui-fundamentals-research.md` (mục 2 đến 7)

**Interfaces:**
- Consumes: danh sách slide ưu tiên từ Task 1.
- Produces: mỗi layer một mục có đúng 4 khối: `Case thật` (≥ 2, có link và năm), `Bằng chứng` (≥ 1 nghiên cứu hoặc số liệu có nguồn), `Phạm vi` (nghiên cứu nói gì, không nói gì), `Câu nói với dev` (nếu bằng chứng đổi câu cũ).

- [ ] **Step 1:** Chạy deep research theo từng layer, mỗi layer một lượt: dùng `Agent` với `model: haiku` cho tìm kiếm và đọc nguồn, `model: sonnet` cho tổng hợp (theo model-routing). Câu hỏi gốc mỗi layer:
  - Layer 1 Space: nghiên cứu về whitespace và grouping (Nielsen Norman Group, Gestalt trong HCI), thang 8pt trong Material, Apple HIG, GOV.UK.
  - Layer 2 Hierarchy: eye tracking thật về F-pattern và giới hạn của nó (NN/g), Von Restorff trong UI, case một màn hình sản phẩm giao đồ ăn thật (GrabFood, ShopeeFood, Be) lead bằng trạng thái hay bằng bản đồ.
  - Layer 3 Type: nghiên cứu về measure và line height (Bringhurst, Butterick, NN/g), WCAG 1.4.12 text spacing, số cỡ chữ thực tế của một design system mở (GOV.UK, Carbon).
  - Layer 4 Colour: WebAIM Million (tỉ lệ trang lỗi contrast), WCAG 2.2 SC 1.4.3 và 1.4.11, mù màu (tỉ lệ người dùng), case sản phẩm sửa contrast.
  - Reveal: Kurosu & Kashimura 1995, bản lặp lại của Tractinsky 1997 và 2000, tổng quan sau này (phạm vi và phản biện).
  - Layer 5 Components: Jakob (NN/g), case GOV.UK đo lại component (research của họ về button, date input), Tesler.
- [ ] **Step 2:** Mỗi case ghi `Nguồn`, `Năm`, `Nói gì`, `Không nói gì`. Số liệu không tìm được nguồn gốc thì ghi `[chưa xác nhận]` và không dùng ở Task 4.
- [ ] **Step 3:** Bổ sung góc nhìn thị trường Việt Nam cho Layer 2 và 5: ít nhất 1 case từ app Việt (màn hình theo dõi đơn, form thanh toán, ví điện tử). Ghi rõ là quan sát của người viết hay có nguồn.
- [ ] **Step 4:** Verify: mỗi layer có ≥ 2 case và ≥ 1 bằng chứng có link. Lệnh: `grep -c 'http' research/ui-fundamentals-research.md` ≥ 20 (6 mục × ≥ 3 link).

### Task 3: Lấy ảnh thật, hai bậc

**Files:**
- Create: `assets/real-layer-1-space/` đến `assets/real-layer-5-components/`, `assets/real-reveal/`
- Modify: `assets/SOURCES.md`

**Interfaces:**
- Consumes: danh sách slide ưu tiên (Task 1) và các case (Task 2).
- Produces: mỗi ảnh có đường dẫn và một dòng SOURCES.md `| file | nguồn | giấy phép | bậc | slide dùng |`.

- [ ] **Step 1 (bậc công khai):** Tìm ảnh giấy phép mở: màn hình và pattern từ GOV.UK Design System (kiểm OGL), USWDS (public domain), Carbon và Material (Apache 2.0, kiểm từng ảnh), Wikimedia Commons, Pexels / Unsplash (người dùng điện thoại thật, đặt đồ ăn, đọc màn hình). Lưu vào `assets/real-*/`. Mục tiêu: ≥ 2 ảnh thật mỗi layer.
- [ ] **Step 2 (bậc dạy trực tiếp):** Với ảnh app thương mại (màn hình theo dõi đơn của app giao đồ ăn, form thanh toán, case before/after công khai của công ty), **không** lưu trong `library/`. Lưu vào `~/Documents/ui-fundamentals-teaching-screens/` (ngoài repo), ghi đường dẫn trong SOURCES.md, dùng trên deck nội bộ.
- [ ] **Step 3:** Mỗi ảnh thật phải gắn với một câu hỏi chẩn đoán ("layer nào hỏng trước?"), không gắn với một lời giải thích sẵn. Ghi câu hỏi vào cột `slide dùng`.
- [ ] **Step 4:** Với chỗ không có nguồn mở (stimulus mỗi màn hình hỏng đúng một layer, hai mẫu contrast, cover), ghi vào `Chưa có` của SOURCES.md. Những ảnh này dựng trong Figma khi hết giới hạn Starter, theo cách `build(L, opt)` đã nêu ở ghi chú trước.
- [ ] **Step 5:** Verify: `grep -c 'real-' assets/SOURCES.md` ≥ 10; mọi file trong `assets/real-*/` có dòng trong SOURCES.md. Lệnh: `for f in assets/real-*/*; do grep -q "$(basename $f)" assets/SOURCES.md || echo MISSING $f; done` không in gì.

### Task 4: Cập nhật lesson (nguồn sự thật)

**Files:**
- Archive: `materials/_archive/ui-fundamentals-lesson-pre-real-evidence-2026-12-09.md`
- Modify: `materials/ui-fundamentals-lesson.md`

**Interfaces:**
- Consumes: mục `Case thật`, `Bằng chứng`, `Phạm vi` của Task 2.
- Produces: trong mỗi phần Layer, một khối `Worked example` dùng case thật, và các câu `Sentence you say to a dev` giữ nguyên hoặc cập nhật nếu bằng chứng đổi nó.

- [ ] **Step 1:** Chép lesson hiện tại sang `_archive/` với hậu tố trên, thêm ghi chú sync ngắn ở đầu lesson mới.
- [ ] **Step 2:** Mỗi layer: thêm một khối "Ví dụ thật" (case + bằng chứng + phạm vi). Thay ví dụ chung chung hiện có, không cộng dồn. Giữ lưu ý "không phải layer nào cũng có luật" ở Layer 3.
- [ ] **Step 3:** Giữ nguyên Session Plan 10 khối. Nếu một khối dài thêm, rút khối khác. Verify: tổng cột `Duration` ≤ 90. Lệnh: `grep -E '^\| [0-9]+ \|' materials/ui-fundamentals-lesson.md | awk -F'|' '{gsub(/[^0-9]/,"",$5); s+=$5} END{print s}'` in số ≤ 90.
- [ ] **Step 4:** Chạy `vi-edit` cho đoạn tiếng Việt đã viết, đối chiếu `vi-voice.md`. Cập nhật Success Check nếu mục tiêu học tập có thêm (ví dụ: "phân biệt bằng chứng với phạm vi áp dụng").

### Task 5: Đồng bộ outline và slide

**Files:**
- Archive: `materials/_archive/ui-fundamentals-slide-outline-pre-real-evidence-2026-12-09.md`
- Modify: `materials/ui-fundamentals-slide-outline.md`

**Interfaces:**
- Consumes: Task 4 (lesson) và đường dẫn ảnh Task 3.
- Produces: slide mới hoặc đổi layout, mỗi slide có `Title`, `Kicker`, `Visual` trỏ ảnh thật (hoặc `[bậc dạy trực tiếp: <tên ảnh>]`), speaker notes đủ định dạng.

- [ ] **Step 1:** Đọc `_system/rules/slide-deck-rules.md` mục Speaker notes và catalogue layout.
- [ ] **Step 2:** Với mỗi slide ưu tiên: đổi layout sang IMAGE hoặc COMPARE có ảnh thật, hoặc thêm một slide "chẩn đoán" ngay sau slide nguyên tắc. Chốt tổng slide, cập nhật `slide_count` trong front matter và `Num:` của MILESTONE.
- [ ] **Step 3:** Notes theo mẫu: dòng `>` nguyên văn, bullet, trường `Ví dụ` (lấy từ case thật) và `Câu hỏi hay gặp`. Không có chỉ dẫn sân khấu (theo ghi chú đã lưu).
- [ ] **Step 4:** Verify: `python3 _system/scripts/notes-audit.py library/lessons/04-deliver/ui-fundamentals/materials/ui-fundamentals-slide-outline.md` không còn mục `thiếu ví dụ` ở các slide ưu tiên; dán kết quả vào báo cáo.

### Task 6: Dựng deck trên Claude

**Files:**
- Modify: `project/slides/*.html`, `project/deck.json` của artifact `a18c77ff-17b5-40a4-853b-26d4ecca51b8`

**Interfaces:**
- Consumes: outline Task 5.
- Produces: deck có cùng thứ tự slide với outline.

- [ ] **Step 1:** Cần Winnie đăng nhập claude.ai trong Browser pane (deck thuộc workspace ngoài tổ chức, quyền Editor). Đọc từng slide cần sửa bằng `read_shared_artifact` với `path`.
- [ ] **Step 2:** Sửa bằng `edit_version` (`base_version` lấy từ `get_artifact`, `shared_live` đúng giá trị `read`). Ảnh công khai upload bằng `upload_asset`; ảnh bậc dạy trực tiếp do Winnie tự thêm nếu công cụ không cho.
- [ ] **Step 3:** Mở deck trong Browser pane, kiểm từng slide mới: ảnh hiện, chữ không tràn, thứ tự đúng.
- [ ] **Step 4:** Verify: `python3 _system/scripts/sync-deck.py library/lessons/04-deliver/ui-fundamentals` (dry run) không báo drift so với outline.

### Task 7: Đóng việc

**Files:**
- Modify nếu cần: `materials/ui-fundamentals-practice.md`, `assets/cheat-sheets/ui-fundamentals-cheat-sheet.svg`, `assets/SOURCES.md`

- [ ] **Step 1:** Kiểm practice sheet và cheat sheet có nhắc ví dụ hay tên file vừa đổi không.
- [ ] **Step 2:** Chạy `python3 _system/scripts/build-home.py`, rồi `python3 _system/scripts/consistency.py`. Sửa mọi dòng báo lỗi.
- [ ] **Step 3:** Cập nhật memory `ui-fundamentals-real-assets` (stimulus set còn nợ hay đã xong).
- [ ] **Step 4:** Commit từng nhóm (research, assets, lesson+outline, deck) khi Winnie yêu cầu.

---

## Self-review

- **Spec coverage:** "nội dung nghèo" → Task 1, 2, 4. "deep research" → Task 2. "nhiều hình ảnh minh hoạ thực tế" → Task 3, 5, 6. Giữ 90 phút → Global Constraints và Task 4 step 3.
- **Chưa quyết, cần Winnie chốt trước Task 3:** (a) chấp nhận ảnh app thương mại ở bậc dạy trực tiếp, không lên site? (b) có muốn ưu tiên app Việt (GrabFood, ShopeeFood, Be) cho case Layer 2?
- **Không kiểm trong plan này:** giấy phép từng ảnh (kiểm lúc Task 3), và việc Figma Starter còn giới hạn lượt gọi hay không.
