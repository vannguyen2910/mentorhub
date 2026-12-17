# Kiểm kê: slide nào cần ảnh "chức năng nằm ở đâu"

Nguồn: deck `UI Foundations: Building in Figma` (artifact `LGLDrbqwhnSiXAHq955s1F`, version đọc 1797472760-8653), đọc ngày 2026-12-17.
Đã đọc 40 trong 49 slide. Chưa đọc (không dạy thao tác trong Figma, bỏ qua): `example-button-set`, `example-pricing-card`, `milestone-components`, `milestone-breakpoints`, `divider-breakpoints`, `divider-handoff`, `quick-check`, `practice-homework`, `end`, và `deck.css`.

## Đã có ảnh giao diện Figma (giữ nguyên)

| Slide | Ảnh |
|---|---|
| bad-file-colors | màn hình file mẫu |
| shot-variables | panel Variables |
| shot-styles | panel Styles, text style, menu dấu cộng |
| shot-autolayout | panel Auto layout (chưa mở menu W) |
| shot-main-instance | main component và instance |
| shot-button-matrix | lưới variant Button |
| shot-textfield | property của TextField |

## Cần ảnh vị trí (ưu tiên từ trên xuống)

| # | Slide | Chức năng | Vị trí trong Figma cần chỉ | Tên file ảnh |
|---|---|---|---|---|
| 1 | hug-fill-fixed | Fixed, Hug, Fill | Design panel > Auto layout > ô W hoặc H > mũi tên bên cạnh > menu | `hug-fill-fixed-where.png` |
| 2 | min-max | Min và max width | cùng menu ở ô W > Add min width, Add max width | `min-max-where.png` |
| 3 | ignore-auto-layout | Ignore auto layout | layer con được chọn, nút Ignore auto layout trong phần Auto layout | `ignore-auto-layout-where.png` |
| 4 | wrap | Wrap và gap tự động | nút mũi tên cong cạnh Flow; ô Gap > Between, Around, Evenly | `wrap-where.png` |
| 5 | constraints | Constraints | Design panel > Constraints (layer có cha thường) | `constraints-where.png` |
| 6 | layout-guide | Layout guide | Design panel > Layout guide > dấu cộng > Grid, Columns, Rows | `layout-guide-where.png` |
| 7 | milestone-variables, shot-autolayout | Gắn variable vào Padding và Gap | biểu tượng gắn variable cạnh ô Padding, Gap | `bind-variable-where.png` |
| 8 | main-component | Tạo component | layer được chọn > nút Create component trên thanh công cụ; biểu tượng main và instance trong Layers | `create-component-where.png` |
| 9 | component-set | Add variant, Component properties | Design panel > Properties > dấu cộng (Variant, Boolean, Text, Instance swap) | `component-properties-where.png` |
| 10 | instance-override | Reset overrides, Detach instance | instance được chọn > nút Reset all overrides; menu Detach instance | `reset-detach-where.png` |
| 11 | edit-main | Go to main component | instance được chọn > nút Go to main component (menu chuột phải hoặc Design panel) | `go-to-main-where.png` |
| 12 | slots-nested | Expose properties from | Design panel > Properties > nút Nested instances | `expose-properties-where.png` |
| 13 | breakpoint-mode | Thêm mode, chọn mode cho frame | Variables panel > dấu cộng cạnh cột mode; Layer > Variable modes của frame | `breakpoint-mode-where.png` |
| 14 | dev-mode | Bật Dev Mode | công tắc Dev Mode ở thanh công cụ | `dev-mode-where.png` |

Slide không cần ảnh vị trí: agenda, các divider, milestone, alias-chain, styles-vs-variables, compare-copy-component, shortcuts (đã nêu phím), handoff-checklist, accessibility, example-settings-row.

## Ghi chú cho bước chụp

- Nhãn trong notes cần kiểm trong app (đổi tên, vị trí menu): Go to main component, Expose properties from, Reset overrides, Variables panel, tên Ignore auto layout. Ảnh chụp là bằng chứng cho từng nhãn; ghi lại nhãn thật vào notes khi chèn.
- 14 ảnh. Có thể gộp 7 vào 1 nếu cùng khung chụp, và gộp 10 với 11 nếu cùng một instance được chọn.
