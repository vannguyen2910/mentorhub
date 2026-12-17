# Ảnh "chức năng nằm ở đâu trong Figma" Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Mỗi slide dạy một chức năng Figma có thêm ảnh chụp giao diện Figma, khoanh đúng chỗ chức năng đó nằm (panel, menu, nút), để người học tìm được trong file của mình.

**Architecture:** Kiểm kê slide nào thiếu ảnh vị trí, chụp ảnh giao diện Figma thật, khoanh vùng, tải lên artifact, chèn vào slide theo mẫu `shot-*` đã có, rồi đồng bộ outline và lesson. Chỉ đụng nội dung deck, không đổi cấu trúc buổi học.

**Tech Stack:** Artifact Slides (`project/slides/*.html`, ảnh qua `/_blob/<id>`), Figma desktop app, `build-home.py`.

**Spec:** Artifact `https://claude.ai/artifact/LGLDrbqwhnSiXAHq955s1F` (49 slide, bạn là Editor, artifact thuộc organization khác) và `library/lessons/03-develop/ui-foundations-figma/materials/*-slide-outline.md`.

## Global Constraints

- Tên công cụ AI cụ thể không xuất hiện trong nội dung; nhãn Figma (Auto layout, Variables, Dev Mode) giữ nguyên tiếng Anh.
- Tiếng Việt theo `_system/rules/vi-voice.md`; Title ≤ 6 từ, Kicker là vai trò slide ("Trong Figma", không "Phần N").
- Nhãn giao diện trong ảnh là của phiên bản Figma lúc chụp; ghi phiên bản đó vào speaker notes.
- Speaker notes dạng nội dung chung, không chỉ dẫn cho người trình bày; mỗi slide giữ câu "Câu hỏi cho bạn".
- Mỗi lần ghi vào artifact là một lần `edit_version` (cần `base_version`, `shared_live`, `artifact_title` đúng) và có thể cần bạn duyệt; slide activity vẫn nằm cuối deck.
- Ảnh chỉ chứa giao diện Figma và file mẫu, không có tên hay dữ liệu thật của mentee.

## Model theo việc (theo quy tắc routing của bạn)

| Việc | Model |
|---|---|
| Đọc nốt slide, kiểm kê, so ảnh với danh sách | `haiku` |
| Viết caption, sửa slide HTML, sửa notes, đồng bộ outline và lesson | `sonnet` |
| Không dùng `opus` hay `fable` | — |

## Review Focus

- Phiên bản Figma lúc chụp khác phiên bản người học dùng (menu đổi tên): ghi phiên bản vào notes, ảnh không che nhãn.
- Ảnh quá nhỏ khi chiếu: chữ trong ảnh phải đọc được ở khung `shot-frame`; chụp cắt gọn vùng panel, không chụp cả màn hình.
- Chức năng chỉ hiện sau khi chọn đúng layer (Ignore auto layout, Wrap, min/max): ảnh phải cho thấy layer đang chọn, không chỉ panel trống.
- Tên đã đổi (absolute position thành Ignore auto layout, layout grid thành layout guide): ảnh và notes dùng tên mới.
- Sửa artifact đồng thời với người khác: đọc lại `version` trước mỗi lần ghi.

---

### Task 1: Kiểm kê slide thiếu ảnh vị trí (haiku)

**Files:**
- Create: `library/lessons/03-develop/ui-foundations-figma/learning/figma-location-inventory.md`

**Interfaces:**
- Produces: bảng `slideId | chức năng | vị trí trong Figma (panel > nút) | đã có ảnh? | tên file ảnh dự kiến`. Task 2 và 3 dùng bảng này.

- [ ] **Step 1:** Đọc 27 slide chưa đọc qua `read_shared_artifact` với `path` từng file: `milestone-components`, `main-component`, `shot-main-instance`, `component-set`, `shot-button-matrix`, `instance-override`, `edit-main`, `compare-copy-component`, `slots-nested`, `shot-textfield`, `example-button-set`, `shortcuts`, `divider-breakpoints`, `breakpoint-mode`, `example-pricing-card`, `milestone-breakpoints`, `divider-handoff`, `dev-mode`, `handoff-checklist`, `accessibility`, `quick-check`, `practice-homework`, `end`, `deck.css`.
- [ ] **Step 2:** Với mỗi slide dạy một thao tác, điền cột vị trí bằng đường dẫn giao diện (ví dụ `Design panel > Auto layout > ô W > mũi tên > Add min width`). Slide `shot-*` đã có ảnh thì đánh dấu "có".
- [ ] **Step 3:** Ứng viên thiếu ảnh đã biết từ phần đã đọc: Resizing menu (Fixed/Hug/Fill, min/max) trong `hug-fill-fixed` và `min-max`; nút Ignore auto layout; nút Wrap; Alignment và Gap tự động; Constraints; Layout guide; gắn variable vào ô Padding/Gap; Create component, Add variant, Component properties; Dev Mode. Xác nhận hoặc loại từng dòng.
- [ ] **Step 4:** Mở file, đếm số dòng "chưa có ảnh". Kết quả đạt: mỗi slide dạy thao tác đều có một dòng.

### Task 2: Chụp và khoanh ảnh giao diện Figma (sonnet, cần bạn cấp quyền)

**Files:**
- Create: `library/lessons/03-develop/ui-foundations-figma/assets/screens/<slideId>-where.png` cho từng dòng thiếu ảnh

**Interfaces:**
- Consumes: bảng của Task 1.
- Produces: file PNG đã cắt gọn và khoanh đỏ vùng chức năng, rộng tối đa 574 px (khớp `shot-autolayout`).

- [ ] **Step 1:** Mở file mẫu trong Figma desktop app (file nằm ở drafts Personal Workplace theo ghi chú 2026-11-24). Chụp bằng computer-use: `request_access` cho Figma, chọn đúng layer cho từng chức năng, `app_screenshot` rồi `app_zoom` vùng panel. Không dùng Figma MCP vì tài khoản Starter đã chạm giới hạn gọi.
- [ ] **Step 2:** Với chức năng nằm trong menu, mở menu trước khi chụp (ví dụ ô W đã mở rộng cho min/max).
- [ ] **Step 3:** Khoanh vùng bằng một khung đỏ 3 px quanh nút hoặc ô cần chỉ; lưu vào `assets/screens/`.
- [ ] **Step 4:** Kiểm tra từng ảnh: chữ đọc được ở 574 px, thấy layer đang chọn, nhãn khớp bảng Task 1. Nếu bạn muốn tự chụp, thay Step 1 bằng việc bạn thả ảnh vào thư mục `assets/screens/` với đúng tên file trong bảng.

### Task 3: Chèn ảnh vào slide trong artifact (sonnet)

**Files:**
- Modify: `project/slides/<slideId>.html` trong artifact, theo bảng Task 1
- Modify: `project/deck.json` chỉ khi thêm slide mới vào `order` (mặc định không thêm)

**Interfaces:**
- Consumes: PNG của Task 2.
- Produces: slide có ảnh vị trí; slide đã có bố cục card thì thêm ảnh bằng lớp `shot-frame` và `shot-cap` đã dùng trong `shot-styles`; slide chưa đủ chỗ thì tách thành một slide `shot-<tên>` mới mang kicker "Trong Figma" và đặt ngay sau slide gốc.

- [ ] **Step 1:** Tải ảnh lên artifact bằng `publish_files` (đường `project/ds/...` hoặc asset store) hoặc `upload_asset`; lấy id `/_blob/<id>`. Nếu công cụ không có quyền tải, dừng và báo bạn tải ảnh lên bằng giao diện Slides, rồi cung cấp id.
- [ ] **Step 2:** Với mỗi slide, một `edit_version`: chèn `<div class="shot-frame" style="width:Wpx; height:Hpx"><img src="/_blob/<id>" alt="<mô tả vị trí>" width="W" height="H" style="width:Wpx; height:Hpx; object-fit:contain"></div>` và `<p class="shot-cap">`; alt nói rõ chức năng nằm ở đâu.
- [ ] **Step 3:** Thêm vào `<aside>` một đoạn "Chức năng nằm ở: <đường dẫn giao diện>" và nhãn phiên bản Figma; giữ câu hỏi cuối.
- [ ] **Step 4:** Mở deck bằng `read_shared_artifact` xem lại HTML của từng slide đã sửa. Kết quả đạt: không có thẻ `<img>` thiếu `alt`, không có slide nào có hai nhãn "Trong Figma".

### Task 4: Đồng bộ outline và lesson, build site (sonnet)

**Files:**
- Modify: `library/lessons/03-develop/ui-foundations-figma/materials/*-slide-outline.md`
- Modify: `library/lessons/03-develop/ui-foundations-figma/materials/*-lesson.md`

**Interfaces:**
- Consumes: danh sách slide đã sửa hoặc thêm ở Task 3.

- [ ] **Step 1:** Đọc `_system/rules/slide-deck-rules.md` mục Speaker notes rule. Theo quy tắc deck: deck thắng, cập nhật outline trước (visual hint ảnh, thứ tự, `slide_count` nếu có slide mới), rồi lesson (Session Plan, timing).
- [ ] **Step 2:** Nếu cấu trúc đổi, chép bản cũ vào `materials/_archive/` với hậu tố `-pre-figma-screenshots-2026-12-17`.
- [ ] **Step 3:** Chạy `python3 _system/scripts/notes-audit.py <outline.md>` và báo kết quả trong câu trả lời.
- [ ] **Step 4:** Chạy `python3 _system/scripts/build-home.py` và `python3 _system/scripts/consistency.py`; kết quả đạt là không có dòng lỗi mới.
- [ ] **Step 5:** Commit khi bạn yêu cầu: `git add library/lessons/03-develop/ui-foundations-figma` rồi `git commit -m "UI Foundations Figma: thêm ảnh vị trí chức năng"`.

## Self-review

- Phủ yêu cầu: thêm ảnh minh họa vị trí (Task 2, 3), dễ dạy (notes ở Task 3), model phù hợp (bảng model), đồng bộ theo quy tắc repo (Task 4).
- Rủi ro đã ghi: chụp bằng computer-use cần bạn cấp quyền, ghi artifact cần bạn duyệt từng lần, và tải ảnh lên artifact của organization khác có thể bị từ chối; Task 3 Step 1 nêu cách dừng.
- Phạm vi: không đổi nội dung dạy, không thêm slide ngoài những slide `shot-*` cần thiết.
