# Grab làm ví dụ xuyên suốt: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Mỗi layer có một slide soi màn hình Grab thật, theo một mạch: đặt một ly matcha từ lúc tìm quán đến lúc nhận hàng.

**Architecture:** Giữ nguyên màn hình dựng sẵn "Giao đồ ăn" cho các so sánh trước và sau, vì ở đó mỗi lần chỉ đổi một biến. Grab là bài kiểm trên app thật: thêm 5 slide, mỗi layer một slide, không thay slide nào.

**Tech Stack:** Deck Claude Slides (`a18c77ff-17b5-40a4-853b-26d4ecca51b8`), outline và lesson markdown, headless Chrome để cắt ảnh.

**Spec:** Yêu cầu của Winnie ngày 2026-12-11. Ảnh gốc: `05_Learning/SRH/User Experience Design - Principles & Methods (Engl.)/food-deliver-app/work/assets/`.

## Global Constraints

- Chỉ ảnh đã cắt và che mới được chép vào `assets/real-grab/` và tải lên deck. Ảnh gốc không vào repo, vì `assets/` được chép ra website.
- Phải che hoặc cắt bỏ: bản đồ khu nhà (tên đường, tên tiệm), Booking ID, địa chỉ, tên và ảnh tài xế, biển số, thông tin thẻ, ảnh đại diện. Cắt luôn status bar.
- Nhận xét về Grab là quan sát trên một phiên đặt hàng ngày 23 Nov 2026. Không nói ý định của team Grab, không nói người dùng làm gì khi chưa có dữ liệu.
- Kicker là "Ví dụ Grab". Title tối đa 6 từ. Chữ nhỏ nhất 24px. Slide hiện theo click: ảnh và câu hỏi trước, nhận xét sau.
- Notes theo Speaker notes rule trong `_system/rules/slide-deck-rules.md`.
- Deck đang được sửa song song: đọc lại `deck.json` ngay trước khi đăng, chỉ gửi file mới và `deck.json`.

## Review Focus

- Ảnh còn lộ thông tin cá nhân sau khi cắt: xem từng ảnh ở kích thước gốc trước khi tải lên.
- Chữ trong screenshot không đọc được khi chiếu: cắt vào đúng vùng đang nói tới, không đặt cả màn hình nhỏ.
- Lớp hiểu thành "Grab làm sai": mỗi slide đặt câu hỏi, và nêu cả chỗ làm tốt.
- Slide mới trùng ý với slide dựng sẵn ngay trước nó: câu hỏi phải bắt lớp tự áp dụng, không giảng lại.
- Quá giờ: 5 slide thêm khoảng 5 phút, từ 80 lên 85 phút trong khung 90.

## Nội dung 5 slide

| Slide id | Đặt sau | Title | Ảnh (journey/file) | Câu hỏi trên slide | Nhận xét hiện sau |
|---|---|---|---|---|---|
| `grab-space` | `tracking-spacing` | Nhóm bằng đường biên | 2/03-delivery-details, vùng Delivery options | Có mấy lựa chọn giao hàng, nhờ đâu bạn biết? | Mỗi lựa chọn một khung, tên, thời gian và giá nằm chung trong khung |
| `grab-hierarchy` | `map-problem` | Cái gì đọc đầu tiên | 3/01-order-confirmed và 3/05-driver-arriving-map | Bạn đang đói, mắt dừng ở đâu trước? | Giờ giao được viết to, nhưng khối đỏ GrabMore ở đáy là mảng màu mạnh nhất |
| `grab-type` | `diagnostic` | Đếm cỡ chữ thật | 3/10-completed-order-details, vùng Order Summary | Bạn đếm được mấy cỡ chữ, mấy độ đậm? | Tên món đậm hơn, tuỳ chọn món nhỏ và xám; số đếm do lớp tự làm |
| `grab-colour` | `contrast` | Một màu mấy việc | 2/03-delivery-details và 2/07-offers | Màu xanh lá đang làm những việc gì? | Nút chính, mục đang chọn, trạng thái đúng giờ; ưu đãi chưa dùng được chuyển xám nhạt |
| `grab-component` | `jakob` | Checkbox chỉ chọn một | 1/10-item-options | Ô vuông này cho bạn chọn mấy cái? | "Optional, max 1" đi với ô vuông, trong khi thói quen chung là ô vuông chọn nhiều, ô tròn chọn một |

---

### Task 1: Ảnh đã cắt và che

**Files:**
- Create: `library/lessons/04-deliver/ui-fundamentals/assets/real-grab/{delivery-options,order-confirmed,driver-arriving,order-summary,offers,item-options}.png`
- Modify: `library/lessons/04-deliver/ui-fundamentals/assets/SOURCES.md`

**Interfaces:**
- Produces: 6 file PNG tên như trên, cao tối đa 1300px.

- [ ] **Step 1:** Cắt 6 ảnh bằng headless Chrome theo cột Ảnh ở bảng trên. Riêng `driver-arriving` chỉ giữ thẻ "Arriving by 4:17 PM" và khối đỏ bên dưới, bỏ toàn bộ bản đồ.
- [ ] **Step 2:** Mở từng ảnh ở kích thước gốc. Đạt khi không còn mục nào trong danh sách che ở Global Constraints.
- [ ] **Step 3:** Thêm 6 dòng vào `SOURCES.md`: nguồn "Screenshot app Grab do Winnie chụp, 23 Nov 2026", giấy phép "Giao diện của Grab, dùng minh hoạ khi dạy [to confirm]".

### Task 2: 5 slide trên deck

**Files:**
- Create: `project/slides/{grab-space,grab-hierarchy,grab-type,grab-colour,grab-component}.html`
- Modify: `project/deck.json` (thứ tự theo cột "Đặt sau")

**Interfaces:**
- Consumes: 6 PNG của Task 1, tải lên bằng `upload_asset`.
- Produces: 5 slide id như bảng, deck 55 slide.

- [ ] **Step 1:** Dựng 5 slide cùng một bố cục: ảnh bên trái (cao 640px), câu hỏi và nhận xét bên phải, class của `deck.css`.
- [ ] **Step 2:** Viết notes cho từng slide: câu hỏi cho lớp, 3 đến 4 bullet, một câu nối về concept của người học.
- [ ] **Step 3:** Dựng thử bằng headless Chrome. Đạt khi không tràn khung và đọc được chữ trong ảnh.
- [ ] **Step 4:** Chạy `lint_vi.py` trên 5 file. Đạt khi 0 ERROR.
- [ ] **Step 5:** Đăng 5 file và `deck.json`.

### Task 3: Đồng bộ outline và lesson

**Files:**
- Modify: `materials/ui-fundamentals-slide-outline.md`, `materials/ui-fundamentals-lesson.md`

- [ ] **Step 1:** Thêm 5 entry vào outline đúng vị trí, đổi số slide từ 50 thành 55.
- [ ] **Step 2:** Trong lesson, thêm sync note, nâng thời lượng 80 lên 85 phút ở Session Plan và các chỗ ghi 80.
- [ ] **Step 3:** Chạy `notes-audit.py` và `build-home.py`. Đạt khi build không lỗi.

Không commit: Winnie chưa yêu cầu.

## Không làm trong lượt này

- Không thay màn hình dựng sẵn bằng Grab. Muốn thay thì phải vẽ lại Grab trong Figma để có bản trước và sau.
- Không dùng 22 screenshot còn lại. Ứng viên cho đợt sau: 3/11 (nút Reorder, Tesler), 2/04 (thẻ hết hạn), 1/01 (trang chủ nhiều thứ cạnh tranh).
