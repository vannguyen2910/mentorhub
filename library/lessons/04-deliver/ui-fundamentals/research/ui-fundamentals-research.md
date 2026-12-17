# UI Fundamentals: hồ sơ nghiên cứu

Riêng tư, làm việc nội bộ. Không đưa vào site. Kế hoạch: `../materials/ui-fundamentals-brainstorm-content-upgrade-plan.md`.
Quy ước: mỗi bằng chứng ghi nguồn, năm, link và phạm vi (nói gì, không nói gì). `[chưa xác nhận]` nghĩa là chưa tìm được nguồn gốc, không dùng vào lesson.

## 1. Bảng thiếu theo slide (Task 1)

Quan sát chính từ outline hiện tại (44 slide):

- Ở trường `Ví dụ` của speaker notes, phần lớn là **"bản nháp"**: tình huống tự soạn ("một designer ở team product...", "một PM nói..."), không có nguồn ngoài đời. Khoảng một phần ba slide dùng ví dụ "có", và đó gần như toàn là màn hình theo dõi đơn hàng (một màn hình tự dựng, nội dung giả định).
- Về ảnh: phần lớn slide ở register SCHEMATIC hoặc chỉ có chữ. Chỉ có khoảng 6 slide REAL (bìa, worked tracking, blur, map problem, desaturate, all five layers), và đều dùng cùng một màn hình tự dựng, không phải sản phẩm thật. Không có slide nào cho học viên thấy một sản phẩm thật hay một người thật đang dùng. (Đếm tay từ trường `Visual hint`, chưa chạy script.)
- Phần nghiên cứu thật chỉ có hai chỗ: Kurosu và Kashimura 1995 (nhưng được vẽ lại bằng scatter plot tự vẽ), và Hick/Miller (nhắc tên, không dẫn nguồn).
- Không có số liệu ngoài đời (tỉ lệ lỗi contrast, tỉ lệ mù màu, kết quả test của một hệ thống mở).

### Slide ưu tiên (12)

| # | Slide | Layer | Hiện có | Thiếu | Loại cần |
|---|---|---|---|---|---|
| 1 | The Decision Stack | Frame | Schematic, ví dụ nháp | Một màn hình sản phẩm thật bị mô tả là "rối" | Ảnh thật + chẩn đoán |
| 2 | COMPARE Proximity | 1 | Sáu thanh xám 8/8/8 và 8/24/8 | Nghiên cứu về grouping, một form thật | Nghiên cứu + ảnh |
| 3 | COMPARE Common region | 1 | Thanh xám, ví dụ nháp | Một bảng/danh sách thật dùng đường kẻ thay cho spacing | Ảnh thật |
| 4 | The 8pt scale | 1 | Overlay tự vẽ | Quy tắc gốc trong Material, GOV.UK, Carbon; ảnh thang spacing thật | Nguồn + ảnh |
| 5 | Two firsts | 2 | Schematic, ví dụ nháp | Màn hình thật có hai primary | Ảnh thật |
| 6 | Worked: the map problem | 2 | Màn hình tự dựng | Màn hình theo dõi đơn của app thật (GrabFood, ShopeeFood, Be...) | Ảnh thật + case |
| 7 | Two laws quoted wrongly | 2 | Schematic, ví dụ nháp | Nguồn gốc Hick và Miller, một menu thật hơn 8 mục dùng tốt | Nghiên cứu + ảnh |
| 8 | Three and two | 3 | Chữ thật nhưng ví dụ nháp | Thang chữ của một design system mở, số cỡ thật | Số liệu + ảnh |
| 9 | One rule and a tool | 4 | Hai mẫu chữ (chưa có) | Số liệu WebAIM, WCAG, ảnh người dùng ngoài nắng | Số liệu + ảnh |
| 10 | The desaturate test | 4 | Màn hình tự dựng | Màn hình thật dựa vào màu đơn thuần (mù màu mô phỏng) | Ảnh thật |
| 11 | Kurosu and Kashimura | Reveal | Scatter tự vẽ | Mô tả nghiên cứu gốc, bản lặp lại, giới hạn | Nghiên cứu |
| 12 | Jakob's Law | 5 | Schematic, ví dụ nháp | Một component thật bị tự vẽ lại, hoặc nghiên cứu GOV.UK | Case + ảnh |

Các slide còn lại (chia phần, STATEMENT câu nói với dev, kết, end) không cần bằng chứng mới.

## 2. Layer 1 · Space and Layout

Tìm ngày 2026-12-09. Phần lớn nguồn mới đọc qua trích đoạn tìm kiếm, ghi rõ ở từng dòng.

| Bằng chứng | Nguồn, năm | Phạm vi |
|---|---|---|
| Common region (Palmer): các phần tử trong cùng một vùng có biên được nhìn như một nhóm, và điều này không quy về proximity hay closure được | Palmer, Cognitive Psychology 24(3), 1992. https://pubmed.ncbi.nlm.nih.gov/1516361/ (abstract) | Nghiên cứu về cách thị giác nhóm phần tử. **Không đo** hiểu bài, tốc độ làm tác vụ hay kết quả UI. Chưa đọc quy trình và cỡ mẫu |
| Phần tử gần nhau được đọc là liên quan, phần tử cách nhau bằng khoảng trắng là ít liên quan; người đang làm tác vụ bỏ sót thứ nằm xa | NN/g, "Gestalt Proximity", 2020-08-02. https://www.nngroup.com/articles/gestalt-proximity/ | Bài tự nói không có nghiên cứu có đối chứng hay số liệu. Là nguyên lý kèm ví dụ |
| Form 15 ô được chia thành ba nhóm 4 đến 6 ô, nhãn thẳng hàng, mô tả là dễ điền hơn | NN/g, "Form Design White Space", 2013-11-03. https://www.nngroup.com/articles/form-design-white-space/ | So sánh định tính trên form dựng lại. Không có tỉ lệ hoàn thành hay thời gian. **Không trích như số liệu đo** |
| Gom ô liên quan thành nhóm, khoảng cách trong nhóm hẹp hơn giữa các nhóm | NN/g, "4 Principles to Reduce Cognitive Load". https://nngroup.com/articles/4-principles-reduce-cognitive-load (năm chưa rõ, chưa đọc đủ) | Lời khuyên, chưa có dữ liệu |
| Form một cột nhanh hơn form nhiều cột khoảng 15 giây | Nghiên cứu CXL, qua blog HubSpot. https://blog.hubspot.com/marketing/form-design?app=1 | **[chưa xác nhận]**: trích gián tiếp, chưa đọc bản gốc. Và là về số cột, không phải spacing |
| Thang 8dp: Android dùng lưới 8dp cho layout, component và spacing; phần tử nhỏ (icon, chữ) bám lưới 4dp. Quy tắc: đã dùng lưới thì chỉ dùng 4 và 8 | Android Developers, "Grids and units". https://developer.android.com/design/ui/mobile/guides/layout-and-content/grids-and-units (đã đọc) | Nguồn chính thức của Google. Trang material.io không lấy được nên chưa trích trực tiếp |
| **GOV.UK không dùng thang 8px.** Thang spacing dùng bước 5px (0, 5, 10, 15, 20, 25, 30, 40, 50, 60) trên màn hình lớn, giá trị nhỏ hơn trên màn hình nhỏ | GOV.UK Design System, "Spacing". https://design-system.service.gov.uk/styles/spacing | Trang không nêu lý do. **Slide nào nói GOV.UK dùng 8px thì phải sửa** |
| Carbon dùng thang token 2, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96, 160 px (spacing-03 = 8px), mô tả là bội của 2, 4 và 8, và khuyên tránh lệch khỏi thang | IBM Carbon, "Spacing overview". https://carbondesignsystem.com/guidelines/spacing/overview/ | Là thang có bước 8, không phải một đơn vị nền duy nhất |
| Apple HIG: **không thấy quy tắc 8pt** trong phần đọc được. Con số cứng duy nhất tìm được là vùng chạm tối thiểu 44 × 44 pt. Khuyến nghị 8/16/32 là từ nguồn bên thứ ba | https://developer.apple.com/design/human-interface-guidelines/layout ; https://developer.apple.com/forums/thread/750368 | 8pt trên nền tảng Apple là quy ước cộng đồng, chưa xác nhận từ văn bản của Apple |
| GOV.UK làm lại spacing và typography năm 2018 vì các dịch vụ có spacing khác nhau quá nhiều; thay bằng một thang responsive duy nhất | GOV.UK Design Notes, 2018-02-19. https://designnotes.blog.gov.uk/2018/02/19/developing-new-typography-and-spacing-for-gov-uk-frontend/ | Case before/after có công bố, kèm ảnh chụp. **Không có test người dùng hay số đo** nên dùng như ví dụ, không như bằng chứng cải thiện |

**Không tìm được:** nghiên cứu có phản biện hay NN/g nào đo trực tiếp khoảng trắng đổi hiểu bài hay tốc độ quét trong UI thật; case before/after có số đo mà chỉ đổi spacing hoặc grouping. Mọi con số về chủ đề này trong lesson phải kèm nguồn đã kiểm.

## 3. Layer 2 · Hierarchy

| Bằng chứng | Nguồn, năm | Phạm vi |
|---|---|---|
| F-pattern: khi quét trang nhiều chữ mà ít tín hiệu, mắt thường quét một nét ngang trên, một nét ngang ngắn hơn bên dưới, rồi dọc theo mép trái. Còn có layer-cake (chỉ dừng ở heading), spotted, marking... | NN/g, "F-Shaped Pattern for Reading Web Content", phát hiện 2006, đăng 2017-11-12, rà soát 2026-08-19. https://www.nngroup.com/articles/F-shaped-pattern-reading-web-content/ | Eye tracking, heatmap tổng hợp khoảng 45 đến 47 người. NN/g tự nêu giới hạn: hiếm khi đúng hình F, áp dụng cho vùng nội dung chứ không phải điều hướng, và heading, chữ đậm, danh sách tốt có thể ngăn nó. **Không phải mô tả cách người ta đọc mọi màn hình** |
| Layer-cake: mắt dừng chủ yếu ở heading. NN/g coi đây là cách quét hiệu quả nhất, ngoài việc đọc hết từng chữ | Cùng bài trên | Quan sát từ heatmap, không đo mức hiểu |
| Von Restorff: khi có nhiều thứ giống nhau, thứ khác biệt dễ được nhớ nhất. Nghiên cứu gốc: Hedwig von Restorff, 1933 | Laws of UX. https://lawsofux.com/von-restorff-effect/ (chưa đọc đủ) | Là hiệu ứng trí nhớ từ thí nghiệm học danh sách, không phải nghiên cứu UI |
| Cảnh báo lạm dụng nhấn mạnh, nhiều blog nói "khi nhiều thứ được nhấn, không thứ nào nổi" | Laws of UX; LogRocket https://blog.logrocket.com/ux-design/von-restorff-effect-in-ux | Ý kiến người làm nghề. **Không tìm được nghiên cứu có đối chứng** về nhiều nút primary làm loãng nhau. Câu "ba nút primary là không có primary nào" trong lesson hiện là kinh nghiệm, không phải kết quả đo |
| Khách hài lòng hơn khi nhận khoảng thời gian dự kiến thay vì một mốc, trừ khi khoảng quá rộng thì mất hài lòng. Người tham gia cũng kỳ vọng cửa sổ rộng hơn nên giao trễ ít gây bất ngờ | Hu, Dietvorst và Gaertig, Management Science (sắp đăng), tóm tắt bởi Chicago Booth Review, 2025-01-21. https://www.chicagobooth.edu/review/late-deliveries-annoy-customers-dont-have-to | Ứng dụng giao đồ ăn **mô phỏng** với người tham gia online, bài tóm tắt không nêu cỡ mẫu. Không thử app thật, không so status với map. Hợp làm căn cứ cho việc "status và ETA trả lời nỗi lo", không hợp để nói "map không cần" |
| Just Eat Takeaway thiết kế lại theo dõi đơn toàn cầu năm 2023: chia màn hình khoảng ba phần, thay bản đồ trực tiếp vốn gần như không dùng được khi người dùng phóng to chữ hệ thống. Nhóm nêu có người xem tracker liên tục, có người gần như không xem, và tracker rõ cũng có thể làm tăng lo lắng | Jordy Alblas, Just Eat Takeaway UX, Medium, 2023-12. https://medium.com/jetux/redesigning-our-global-order-tracking-experience-1f0fd7c91418 | Chỉ đọc trích đoạn (trang trả 403). Blog công ty, **không có số đo**. Là thay đổi về layout và trợ năng, không chỉ hierarchy |
| Uber công bố làm lại Eats 2019, tracking hiện trạng thái từ xác nhận đơn đến lấy hàng và giao | Uber Newsroom, 2019. https://www.uber.com/ug/en/newsroom/eatsredesign/ | Thông cáo công ty, không nói cái gì dẫn màn hình |
| Baymard đã review trang theo dõi đơn của Uber Eats | https://baymard.com/ecommerce-design-examples/63-order-tracking-page/11469-uber-eats | Phân tích nằm sau paywall, chưa đọc |

**Không tìm được:** nghiên cứu hay bài design nào nói status/ETA hay bản đồ nên dẫn đầu màn hình theo dõi đơn của GrabFood, ShopeeFood, Be, Gojek hay DoorDash. Ý "bản đồ là phần ít hữu ích nhất" trong lesson hiện là **lập luận theo job**, không phải phát hiện nghiên cứu. Cũng chưa có nguồn đã kiểm cho ý "người ta kiểm tra trạng thái vì lo lắng" (chỉ có bài UX Planet là ý kiến và một bản tin chưa rõ nghiên cứu gốc).

## 4. Layer 3 · Type

| Bằng chứng | Nguồn, năm | Phạm vi |
|---|---|---|
| Độ dài dòng: Butterick khuyên trung bình 45 đến 90 ký tự gồm cả khoảng trắng | Butterick, Practical Typography. https://practicaltypography.com/line-length.html | Quy ước của một typographer, không dẫn thí nghiệm. Không nói về line height |
| Bringhurst: 45 đến 75 ký tự mỗi dòng, 66 là lý tưởng cho cột đơn chữ có chân ở cỡ chữ văn bản | Bringhurst, The Elements of Typographic Style, 1992. Qua https://webtypography.net/2.1.2 (chưa đọc sách) | Quy ước cho trang in cột đơn, không phải layout web co giãn |
| Dyson và Haselgrove: hiểu bài tốt hơn ở khoảng 55 ký tự/dòng so với 100; tốc độ đọc trên màn hình nhanh nhất ở khoảng 100 nhưng người đọc thích 45 đến 72 | Dyson và Haselgrove, IJHCS, 2001, và công trình sau của Dyson. Qua https://ialab.it.monash.edu/~mwybrow/papers/braganza-www-2009.pdf | **[chưa xác nhận]**: chưa đọc bài gốc. Thí nghiệm phòng lab, mẫu nhỏ; tốc độ, mức hiểu và sở thích chỉ về các hướng khác nhau. Không dùng con số chính xác khi chưa đọc |
| Baymard: 50 đến 75 ký tự là tối ưu cho chữ thân bài | Baymard Institute. https://baymard.com/research-articles/line-length-readability | Chỉ đọc trích đoạn, năm chưa rõ |
| WCAG 2.2 SC 1.4.12: nội dung vẫn phải dùng được khi người dùng đặt line height ≥ 1,5 lần cỡ chữ, khoảng cách đoạn 2 lần, letter spacing 0,12 lần, word spacing 0,16 lần | W3C, WCAG 2.2. https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html | Là bài kiểm tra khi người dùng ghi đè, **không phải line height nên chọn**. Không nói 1,5 là tối ưu |
| GOV.UK type scale: các mốc 16, 19, 24, 27, 36, 48, 80 pt (mobile và desktop khác nhau, 80 chỉ cho trường hợp đặc biệt); loại cỡ 14px trở xuống vì lý do trợ năng | GDS. https://design-system.service.gov.uk/styles/type-scale ; https://designnotes.blog.gov.uk/2022/12/12/making-the-gov-uk-frontend-typography-scale-more-accessible | Giá trị từng mốc cần kiểm lại trên trang trước khi trích |
| IBM Carbon có hai bộ chữ. Productive (nền 14px): token ở 12, 14, 20, 28, 32, 42, 54. Expressive (nền 16px, heading co giãn): 14, 16, 20, 28, 42, 54, 60, 92 | IBM Carbon. https://carbondesignsystem.com/elements/typography/type-sets/ | Carbon khuyên không dùng chữ co giãn trong UI sản phẩm. Đây là khuyến nghị, không phải luật |
| Material 3: năm role (display, headline, title, body, label), mỗi role ba cỡ, tổng 15 style. Ví dụ Compose: displayLarge 57/64, headlineLarge 32/40 | Google. https://developer.android.com/reference/kotlin/androidx/compose/material3/Typography | Đây là mặc định Compose tính bằng sp, chưa lấy được bảng đầy đủ. Material 3 Expressive có 21 style trên Roboto Flex: phải nói rõ phiên bản khi trích |
| Thang modular không có "luật": Tim Brown trình bày như một công cụ, về sau nói ông chỉnh bằng mắt, không tỉ lệ nào tốt hơn, tỉ lệ vàng không có phép màu | Brown, A List Apart, 2011. https://alistapart.com/article/more-meaningful-typography | Không tìm được nghiên cứu có đối chứng cho việc tỉ lệ thang làm chữ dễ đọc hơn. Đây là **quy ước nghề**, đúng với điều lesson đã nói ở Layer 3 |

**Không tìm được:** bài NN/g gốc về độ dài dòng; nghiên cứu học thuật về line height; bảng cỡ mặc định iOS của Apple (con số 17, 16, 15... chỉ là trí nhớ của mô hình, **không dùng**).

**Hệ quả:** ví dụ "Three and two" nên lấy thang chữ thật từ một hệ thống mở (GOV.UK hoặc Carbon) thay cho ví dụ nháp 15/16/17px.

## 5. Layer 4 · Colour

| Bằng chứng | Nguồn, năm | Phạm vi |
|---|---|---|
| WebAIM Million 2026 (khảo sát tháng 2/2026): chữ contrast thấp trên 83,9% trang chủ (79,1% năm 2025). Lỗi thường gặp khác: thiếu alt 53,1%, thiếu nhãn ô nhập 51,0%, link rỗng 46,3%, nút rỗng 30,6%. 95,9% trang chủ có lỗi WCAG 2 phát hiện được | WebAIM, "The WebAIM Million", cập nhật 2026-03-30. https://webaim.org/projects/million/ | Kiểm tra tự động trên trang chủ của một triệu site hàng đầu. Công cụ tự động chỉ bắt một phần WCAG. Không nói về mọi trang hay kiểm tra thủ công |
| WCAG 2.2 SC 1.4.3 (AA): chữ thường 4,5:1; chữ lớn 3:1 (từ 18pt, hoặc 14pt đậm, khoảng 24px và 18,5px). Không làm tròn: 4,499:1 là trượt | W3C. https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html | Áp dụng cho chữ và ảnh chứa chữ. Logo và chữ ngẫu nhiên được loại |
| WCAG 2.2 SC 1.4.11 (AA): 3:1 so với màu liền kề cho thành phần UI cần để nhận ra điều khiển hoặc trạng thái, và đồ hoạ cần để hiểu nội dung | W3C. https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html | Không áp dụng cho chữ, control bị vô hiệu, đồ hoạ trang trí, logo |
| WCAG 2.2 SC 1.4.1 (A): màu không được là dấu hiệu duy nhất. Ví dụ trượt: "lỗi hiển thị màu đỏ" mà không có dấu hiệu khác. Ví dụ đạt: nhãn đỏ kèm icon | W3C. https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html | Là quy tắc, không phải case có thật. **Không tìm được** sự cố công khai có tên về lỗi chỉ-dựa-vào-màu |
| Tỉ lệ rối loạn nhìn màu đỏ-lục: khoảng 8% nam gốc châu Âu và khoảng 0,4% nữ; nam gốc Hoa và Nhật 4 đến 6,5% | Birch, JOSA A, 2012, trích trong BMC Ophthalmology, 2017. https://bmcophthalmol.biomedcentral.com/articles/10.1186/s12886-017-0579-z | Chỉ loại đỏ-lục, và thay đổi theo quần thể. Chưa đọc abstract gốc của Birch |
| Hộp tóm tắt lỗi của GOV.UK có tiền tố ẩn "Error:" cho trình đọc màn hình và "Error:" trong tiêu đề trang | https://design-system.service.gov.uk/components/error-summary/ | Cho thấy dấu hiệu không dựa vào màu, nhưng trang không nêu quy tắc màu |
| Mô phỏng mù màu đỏ-lục (deuteranomaly, mức 1.0) bằng ma trận trên linear RGB, dùng để vẽ slide "Đừng chỉ dựa vào màu" | Machado, Oliveira, Fernandes, IEEE TVCG, 2009. https://www.inf.ufrgs.br/~oliveira/pubs_files/CVD_Simulation/CVD_Simulation.html | Là mô hình mô phỏng, không thay kiểm với người dùng. Chưa đọc lại bài gốc trong lần này [to confirm] |
| Squint test và greyscale: làm mờ hoặc đưa về thang xám, phần tử còn nổi là hierarchy thật | NN/g, "Visual Hierarchy". https://www.nngroup.com/articles/visual-hierarchy-ux-definition/ ; Polypane https://polypane.app/blog/debug-your-visual-hierarchy-with-the-squint-test/ (năm chưa rõ) | Chỉ kiểm hierarchy và grouping. **Không kiểm** mức dễ đọc hay độ tuân thủ contrast. Không tìm được nghiên cứu kiểm chứng giá trị của phép thử |
| Role màu thay cho palette: Carbon dùng token theo vai trò (layer-background-01, text-primary, text-error, border-subtle, support-error); Material 3 dùng cặp role (primary, on-primary, primary-container...) và cùng role dùng cho theme sáng và tối | https://carbondesignsystem.com/elements/color/tokens ; https://developer.android.com/design/ui/wear/guides/styles/color/roles-tokens | Mã hex mâu thuẫn giữa các trang Carbon (text-primary hiện #6f6f6f ở một trang, #161616 ở trang khác): kiểm trên site sống. Ý "cặp role đạt ít nhất 3:1" là của nguồn thứ cấp, chưa kiểm trên m3.material.io |
| Tranh luận công thức contrast: tỉ số WCAG 2 là công thức độ chói đơn giản, nhiều người cho là không khớp cảm nhận. APCA (Myndex) đề xuất thang Lc khác; vị thế trong WCAG 3 chưa chốt | Roselli, 2026-04. https://adrianroselli.com/2026/04/wcag3-contrast-as-of-april-2026.html ; Myndex (ý kiến của tác giả). https://myndex.github.io/TuttleAndButtle/WCAG3NotReady-Rebuttal.html | Chưa tìm được kiểm chứng độc lập cho APCA; phần lớn tài liệu ủng hộ do chính tác giả viết. Tỉ số WCAG 2 vẫn là phép thử chuẩn hiện nay |

**Hệ quả cho lesson:**
- Slide "One rule and a tool" nên mở bằng con số WebAIM (83,9%) thay cho khẳng định chung chung, và nhắc phép thử chuẩn vẫn là tỉ số WCAG 2 dù có tranh luận.
- Slide desaturate: ghi rõ phép thử này kiểm hierarchy, không kiểm contrast hay trợ năng.

## 6. Reveal (Aesthetic-Usability Effect)

Nguồn của lượt nghiên cứu thứ ba, tìm ngày 2026-12-09. Mức xác nhận: trang NN/g và blog GOV.UK đã đọc; các bài CHI và Interacting with Computers chỉ đọc mục lục hoặc abstract.

| Bằng chứng | Nguồn, năm | Phạm vi |
|---|---|---|
| Kurosu và Kashimura (Hitachi) cho người tham gia chấm 26 biến thể giao diện ATM về độ dễ dùng và độ đẹp. Độ đẹp tương quan với độ dễ dùng *cảm nhận* (r = 0,59 theo báo cáo), còn tương quan với các yếu tố dùng thật thì không đáng kể | CHI '95, "Apparent Usability vs. Inherent Usability", 1995. https://chi1995.chistatic.hosting.acm.org/proceedings/shortppr/mk_bdy.htm (mới đọc mục lục) | Nói: có tương quan trong thí nghiệm chấm điểm bản vẽ ATM chưa dùng. **Không nói**: cái đẹp gây ra điểm dễ dùng, hay điều này đúng khi làm tác vụ thật |
| Tractinsky lặp lại ở Israel với bản tiếng Hebrew, ba thí nghiệm. Tương quan vẫn mạnh, độ lớn khác theo văn hoá nhưng không theo hướng dự đoán | Tractinsky, CHI '97, 1997. https://chi1997.acm.org/proceedings/paper/nt.html (mục lục) | Nói: kết quả đứng được ở một nền văn hoá khác. **Không nói**: là quy luật chung mọi văn hoá |
| Tractinsky, Katz và Ikar đo cảm nhận trước và sau khi dùng một ứng dụng thay ATM. Tương quan vẫn giữ sau khi dùng; độ dễ dùng thật không làm đổi cảm nhận | Interacting with Computers 13(2), 2000, "What is beautiful is usable". https://academic.oup.com/iwc/article-abstract/13/2/127/898608 (abstract) | Nói: trả lời phản biện "chỉ là ấn tượng đầu". Vẫn là điểm tự chấm, không phải hiệu suất làm tác vụ |
| NN/g: người dùng thấy sản phẩm hấp dẫn là dễ dùng hơn và "bỏ qua" lỗi nhỏ, không bỏ qua lỗi lớn. Trong usability test, hiệu ứng này có thể che lỗi | NN/g, "Aesthetic-Usability Effect", 2024. https://www.nngroup.com/articles/aesthetic-usability-effect/ (đã đọc) | Là quan sát của người làm nghề, không phải thí nghiệm có đối chứng. Nghiên cứu duy nhất bài dẫn là bản 1995 |

**Cần xử lý trước khi dùng con số:**
- Cỡ mẫu Kurosu và Kashimura **mâu thuẫn giữa nguồn**: NN/g ghi 252 người, một bản tóm tắt khác ghi 156 sinh viên. Số 26 layout thì khớp. Đọc bài gốc trước khi nêu số người, nếu không thì chỉ nói "26 layout".
- Không tìm được nghiên cứu có phản biện nào đo trực tiếp việc giao diện đẹp làm tăng tỉ lệ bỏ sót lỗi khi test. Ý "đẹp che lỗi" chỉ là giả thuyết của NN/g: khi dạy phải nói rõ như vậy. Có một luận văn sinh viên Cornell (N = 69) không lặp lại được kết quả, trọng số thấp.
- Slide hiện có ("Kurosu and Kashimura, 1995", hai scatter plot "Appeal vs perceived") **không được vẽ từ dữ liệu gốc**. Phải ghi rõ là minh hoạ hoặc bỏ số.

## 7. Layer 5 · Components

| Bằng chứng | Nguồn, năm | Phạm vi |
|---|---|---|
| Jakob's Law: người dùng dành phần lớn thời gian trên site khác nên kỳ vọng site của bạn chạy giống những gì họ đã biết. Ví dụ chính: ô tìm kiếm hiện rõ, ở trên, tốt nhất bên phải. Nielsen nói ông phát biểu năm 2000 | J. Nielsen, "Jakob's Law of the Internet User Experience", 2023-09-08. https://jakobnielsenphd.substack.com/p/jakobs-law (đã đọc). Link bài NN/g trả về 404 | Nói: nhất quán với quy ước. **Không nói**: quy ước luôn đúng, và không có con số |
| GOV.UK đổi ô nhập số từ `type="number"` sang `type="text" inputmode="numeric" pattern="[0-9]*"`. Lý do: NVDA đọc ô không có nhãn, Dragon không đọc chính tả được, Chrome nuốt chữ cái không báo, Chrome hiện số tăng dần kiểu mũ | H. Laakso, GDS, 2020-02-24. https://technology.blog.gov.uk/2020/02/24/why-the-gov-uk-design-system-team-changed-the-input-type-for-numbers/ (đã đọc) | Là một lý do có công bố vì sao component được làm như vậy: bằng chứng chủ yếu là lỗi trình duyệt và trợ năng, không có dữ liệu người tham gia. Nghiên cứu 2017 của họ không thấy vấn đề lớn với `type=number`, nhưng bài không nêu chi tiết |
| Mẫu ngày của GOV.UK: ba ô riêng, và bộ chọn lịch không bao giờ là cách nhập duy nhất. Dẫn nghiên cứu 2013 về ngày sinh để tránh dropdown | https://design-system.service.gov.uk/patterns/dates (chỉ đọc trích đoạn tìm kiếm) | Chưa lấy được bản nghiên cứu 2013: ý "tránh dropdown" mới chỉ là tóm tắt của chính trang mẫu |
| Character count: thử với 17 người dùng gồm người kỹ năng số thấp và người khuyết tật. Một người tưởng phần tô sáng là lỗi chính tả | GOV.UK Design System wiki, "Character count testing and user research" (năm chưa rõ). Link tìm được là redirect của dependabot, cần tìm bản gốc ở `alphagov` | Định tính, n nhỏ, không có effect size |
| Tesler's Law: độ phức tạp không biến mất, chỉ chuyển giữa hệ thống và người dùng. Xuất xứ: Larry Tesler, Xerox PARC, giữa thập niên 1980. Lời giải thích của chính Tesler nằm trong phỏng vấn của Dan Saffer, "Designing for Interaction" (2010) | https://lawsofux.com/teslers-law/ (đã đọc), https://en.wikipedia.org/wiki/Law_of_conservation_of_complexity | Là nguyên tắc thiết kế từ phỏng vấn, không phải luật đo được. Ý "một kỹ sư tốn thêm một tuần để tránh hàng triệu người mỗi người tốn thêm một phút" là lập luận của Tesler, không phải số liệu. Tognazzini phản biện: đơn giản hoá làm người ta nhận tác vụ phức tạp hơn |

**Không tìm được:** case study có công bố về việc giữ nguyên hay ghi đè component chuẩn và kết quả. Wayfair, Segment, Figma chỉ là tài liệu liên quan gần, mang tính ý kiến hoặc quảng bá. Vì vậy slide "The hard case" phải tiếp tục là tình huống tự soạn, ghi nhãn "minh hoạ".

## 8. Thị trường Việt Nam

| Bằng chứng | Nguồn | Phạm vi |
|---|---|---|
| **Không tìm được** case study UX có công bố về GrabFood hay ShopeeFood tại Việt Nam, và không có cho MoMo, ZaloPay, VNPay, Be, Tiki. Chỉ có bài về GrabFood ở Indonesia (2022) và Thái Lan (2018) | Ví dụ: https://medium.com/@clarafelicia0911/grab-food-a-ux-research-case-study-2022-7d44ac8e7ff (blog, thị trường Indonesia, chưa đọc) | Hệ quả: ví dụ app Việt trong lesson phải là **quan sát của chính mình chụp màn hình**, ghi nhãn "quan sát", không gọi là nghiên cứu |
| Just Eat Takeaway thiết kế lại trải nghiệm theo dõi đơn toàn cầu, lấy ETA và cập nhật làm trọng tâm trên màn hình nhỏ | https://medium.com/jetux/redesigning-our-global-order-tracking-experience-1f0fd7c91418 (trích đoạn, năm chưa rõ) | Blog công ty, không phải Việt Nam, không qua bình duyệt. Hợp làm mô hình tham chiếu cho Layer 2 |
| Thị phần giao đồ ăn khác nhau theo nguồn: NielsenIQ cho ShopeeFood 56%, GrabFood 36%; Decision Lab (2025) cho ShopeeFood 49%, GrabFood 42% | https://www.decisionlab.co/racing-ahead-vietnams-competitive-food-delivery-landscape ; https://e.vnexpress.net/news/business/data-speaks/shopeefood-and-grabfood-dominate-vietnam-s-food-delivery-market-with-90-share-4911896.html | Không dùng một con số riêng lẻ mà không ghi nguồn |
| 87,3% dân số Việt Nam dùng điện thoại di động năm 2025 (84,8% năm 2024), theo khảo sát hộ gia đình của Tổng cục Thống kê | https://vietnamnet.vn/en/more-than-80-of-vietnam-s-population-uses-smartphones-2537308.html (trích đoạn, cần kiểm bản gốc của GSO) | Chỉ là tỉ lệ dùng điện thoại, không nói gì về cỡ màn hình hay contrast |
| Global Findex 2024, Việt Nam: 36,1% người không có smartphone nêu lý do "khó đọc hoặc gõ trên smartphone" (39 trên 108 ca hợp lệ) | https://microdata.worldbank.org/catalog/7998/variable/F1/V183?name=con32 (trích đoạn) | **Không nói** "36% người Việt thấy điện thoại khó đọc": đó là lý do không sở hữu smartphone, mẫu nhỏ, và nguồn tự cảnh báo không phải thống kê dân số |
| Ước tính khoảng 6,2 triệu người dùng Android cấu hình thấp (63,2% tuổi 18 đến 24) | https://www.start.io/audience/low-end-android-users-in-vietnam | Số của nhà quảng cáo, chỉ mang tính hướng |

**Không tìm được:** nghiên cứu nào về đọc ngoài trời, contrast, cỡ chữ hay vùng chạm cho người dùng Việt.

## 9. Những chỗ lesson hiện tại cần sửa theo nghiên cứu

1. **Thang 8pt:** nói rõ nguồn là Material/Android (8dp, 4dp cho phần nhỏ) và Carbon; GOV.UK dùng bước 5px. Không nói "các hệ thống đều dùng 8".
2. **Von Restorff và "ba primary là không primary":** là hiệu ứng trí nhớ cộng với kinh nghiệm nghề. Chưa có nghiên cứu đo. Dạy như kinh nghiệm, không như kết quả đo.
3. **Màn hình theo dõi đơn, "bản đồ ít hữu ích nhất":** là lập luận theo job. Căn cứ có thể dùng: nghiên cứu khoảng thời gian dự kiến (Chicago Booth, mô phỏng) và case Just Eat Takeaway (blog công ty, không số đo). Không có bằng chứng riêng cho app Việt.
4. **Kurosu và Kashimura:** chỉ nêu 26 layout cho tới khi đọc bài gốc (cỡ mẫu mâu thuẫn 156 và 252). Nói "đẹp che lỗi" là giả thuyết của NN/g.
5. **Slide "The hard case" (component thư viện):** không có case công bố, giữ là tình huống minh hoạ và ghi nhãn. Có thể thay bằng case GOV.UK đổi `type="number"` (có thật, có nguồn, nói rõ vì sao một component được làm như vậy).
6. **Hick và Miller:** lượt nghiên cứu này **chưa** tra nguồn gốc hai luật. Cần một lượt riêng trước khi sửa slide "Two laws".
7. **Ảnh thật của app Việt:** không có nghiên cứu công bố để dẫn, nên chỉ dùng như quan sát tự chụp, ghi nhãn "quan sát".

## 10. Việc còn lại của Task 2

- Hick's Law và Miller's Law: nguồn gốc và phạm vi (Hick 1952, Hyman 1953, Miller 1956).
- Đọc bài gốc Kurosu và Kashimura 1995 để chốt cỡ mẫu.
- Kiểm bản gốc các nguồn đang `chưa đọc đủ` nếu định dùng con số.
