# Research: Sitemap và Card Sorting (2026-11-29)

Mục đích: tìm nội dung còn thiếu cho Phần 2 (Sitemap) và Phần 3 (Card Sorting) của deck IA, cho học viên junior đến mid. Đây là research và đề xuất, chưa sửa deck, outline hay lesson. Quyết định của Winnie: 2 đến 3 slide mỗi Phần, chỉ dạy kiến thức, không thêm activity, ví dụ thật lấy từ case công khai.

Quy ước: **Phát hiện** là điều nguồn nói. **Suy luận** là kết luận của chương trình. Chỗ chưa kiểm chứng ghi `[to confirm]`. Phần lớn nguồn là blog, slide và trang vendor; bài gốc của Nielsen Norman Group (NN/g) mình chỉ đọc qua kết quả tìm kiếm, chưa đọc toàn văn.

## 1. Sitemap

**Deck đang có:** định nghĩa, sơ đồ Food delivery, ví dụ Travel Buddy. **Còn thiếu:** cách làm, độ sâu của cây, sitemap khác IA và navigation chỗ nào, lỗi hay gặp.

### Sitemap khác IA và navigation
- **Phát hiện.** NN/g nói người làm nghề hay lẫn IA với sitemap, và sitemap chỉ là một phần của IA. Navigation là "phần nổi" nằm trên IA của site. Hai cách nói gần nhau: IA là chiến lược và hệ thống, sitemap là một artifact mô tả một phần của hệ thống đó.
- **Phát hiện.** Nghiên cứu cũ của NN/g về trang sitemap: ở lần thứ hai chỉ 7% người dùng tìm đến sitemap khi được yêu cầu tìm hiểu cấu trúc site, giảm từ 27% ở lần thứ nhất. Giới hạn: đây là nghiên cứu về trang sitemap cho khách truy cập website, không phải về sitemap làm công cụ nội bộ.
- **Suy luận.** Sitemap trong bài là công cụ cho team (kiểm kê, lộ dấu hiệu sơ đồ tổ chức), không phải trang để khách đọc, và không bù được cho IA yếu.

### Cách làm
- **Phát hiện.** Nhiều hướng dẫn bắt đầu bằng content inventory, mỗi trang hoặc màn hình một dòng, thường gồm: ID, cấp trong cây, URL, loại nội dung, từ khoá, mô tả. NN/g nói inventory thường làm ở đầu dự án redesign.
- **Phát hiện.** Độ sâu: một hướng dẫn của đại học nói hầu hết website nằm gọn trong hai cấp, và chỉ thêm cấp ba khi còn quá nhiều trang con. Một hướng dẫn khác nói trang càng xa trang chủ càng khó tìm, nên xếp cây theo mức quan trọng của trang. Bài NN/g về flat vs deep hierarchy mình chưa đọc được nội dung, nên chưa dùng.
- **Suy luận.** Cột "owner" của deck (ghi owner cho từng mục cấp 1) là thứ các hướng dẫn trên không có. Đó là phần riêng của bài này.

### Lỗi hay gặp
- **Phát hiện.** Navigation không khớp cấu trúc thật của site (Adobe, phỏng vấn một IA practitioner); NN/g liệt kê "No Structure" đứng đầu nhóm lỗi cấu trúc. Không có số liệu đi kèm.
- **Suy luận, chờ Winnie xác nhận.** Các lỗi mình thấy hợp với bài: vẽ theo trí nhớ, xếp nhãn theo tên team, đi quá ba cấp, lẫn trang với tính năng, quên ghi owner.

### Đề xuất slide Phần 2 (chọn 2 đến 3)
| # | Slide | Layout | Nội dung | Ví dụ |
|---|---|---|---|---|
| S1 | Kiểm kê trước khi vẽ | PROCESS | Bảng inventory: ID, cấp, tên, màn hình, owner, loại | `bản nháp`: 5 dòng của app giao đồ ăn (Home, Search, Orders, Current, Track) |
| S2 | Sitemap, IA, navigation | DIAGRAM | Ba lớp: IA là hệ thống, sitemap là một bản vẽ, navigation là phần user thấy; kèm số 7% làm cảnh báo | Case công khai: NN/g (sitemap study) |
| S3 | Lỗi hay gặp khi vẽ sitemap | NUMBERED | Năm lỗi ở trên, mỗi lỗi một dòng và cách tránh | `bản nháp` |

## 2. Card Sorting

**Deck đang có:** định nghĩa, ba định dạng, cách đọc kết quả (agreement, divergence), hai ví dụ Travel Buddy và ReferPlus. **Còn thiếu:** cách viết thẻ, cỡ mẫu có căn cứ, cách phân tích, từ kết quả đến cấu trúc, lỗi hay gặp, ví dụ thật có số.

### Ba định dạng
- **Phát hiện.** NN/g: open là loại phổ biến nhất; hybrid chỉ dùng trong tình huống cụ thể; closed đôi khi dùng để kiểm chứng, nhưng NN/g thường khuyên dùng tree testing để đánh giá danh mục điều hướng.
- **Suy luận.** Slide `cardsort-formats` đang đúng hướng. Có thể thêm một dòng nối sang tree test (xem mục "Từ kết quả đến cấu trúc").

### Cỡ mẫu
- **Phát hiện.** Tullis và Wood (2004) cho 168 người sort rồi mô phỏng mẫu nhỏ hơn. Với 15 người, tương quan với kết quả đầy đủ khoảng 0,90; với 20 đến 30 người khoảng 0,93 đến 0,95. NN/g khuyên 15 người; hai tác giả gốc khuyên 20 đến 30.
- **Phát hiện.** Bộ thẻ trong nghiên cứu là 46 thẻ sort online. Nghiên cứu 2025 (arXiv) thấy nếu mỗi người chỉ sort một phần của bộ thẻ thì cần nhiều người hơn: từ 5 lên 15 để đạt r ≥ 0,90.
- **Phát hiện, nguồn vendor.** Một số trang khuyên 30 đến 50 người (UserTesting); coi là thực hành của công cụ, không phải bằng chứng.
- **Suy luận.** Slide `cardsort-results` đang ghi "5 người là pilot, khoảng 15 người đáng tin": khớp với NN/g. Nên thêm "20 đến 30 nếu cần ổn định" kèm giới hạn.

### Cách viết thẻ
- **Phát hiện.** Nhãn thẻ phải trung tính. Người tham gia hay nhóm theo từ khoá trùng chứ không theo ý nghĩa (NN/g, "terminology matches"); nên tránh các thẻ chứa cùng một từ và tránh ngôn ngữ nội bộ. Giữ định dạng mọi thẻ giống nhau; chạy thử với một đồng nghiệp trước.
- **Phát hiện, nguồn thứ cấp.** Khoảng 30 đến 60 thẻ (Adobe XD, tái hiện hình của NN/g), hoặc 30 đến 40 thẻ (Lyssna). Sort quá dài làm chất lượng nhóm ở cuối phiên giảm. Chưa tìm được con số này trong bài gốc của NN/g `[to confirm]`.
- **Suy luận.** Bộ thẻ lấy từ sitemap ở Phần 2 (deck đã nói), nên Phần 2 và 3 nối nhau tự nhiên.

### Cách phân tích
- **Phát hiện.** Ba công cụ phân tích hay gặp: bảng chuẩn hoá tên nhóm (gộp tên nhóm người tham gia đặt), ma trận tương đồng (tỉ lệ người xếp hai thẻ cùng nhóm; ô càng đậm càng nhiều người đồng ý) và dendrogram (cây cụm; cụm càng gần bên trái càng nhiều người đồng ý). Quy trình hay gặp: đọc ma trận trước, tự đặt tên các nhóm chính, rồi xem dendrogram có thêm điều gì không.
- **Giới hạn.** Nguồn là slide và bài báo, không phải tài liệu hiện hành của công cụ; vị trí menu có thể đã đổi.
- **Suy luận.** Với junior đến mid, ma trận tương đồng là đủ; dendrogram để thành phần nâng cao.

### Từ kết quả đến cấu trúc (card sort sang tree test)
- **Phát hiện.** Quy trình nhiều nguồn mô tả: card sort để dựng cấu trúc nháp, rồi tree test với một nhóm người mới để kiểm tra. Chỉ số hay dùng: success rate, directness, first click. "Directness" có hai định nghĩa khác nhau giữa các nguồn (không quay lại, hoặc mức tự tin của người dùng), nên kiểm định nghĩa của công cụ trước khi so sánh.
- **Phát hiện, case công khai.**
  - **Guggenheim** (blog Medium của một designer): closed card sort, người tham gia chỉ xếp khớp danh mục hiện có khoảng một nửa (52%); nhãn bị viết lại; tree test sau đó không cải thiện, tác giả cho là do nhóm người tham gia khác. Dùng được như ví dụ "kết quả không luôn đẹp".
  - **QRCA** (trang case của một vendor): open card sort rồi tree test; kết luận định tính là bớt rối và dễ tìm hơn, không có số trước và sau.
- **Suy luận.** Deck đã bỏ Tree Testing, nên chỉ cần một slide nối: card sort cho cấu trúc nháp, và bước kế tiếp là kiểm tra bằng tree test (không dạy chi tiết).

### Lỗi hay gặp
- **Phát hiện.** Quá nhiều thẻ; nhãn dẫn dắt hoặc từ khoá trùng; ngôn ngữ nội bộ; cỡ mẫu quá nhỏ; coi kết quả là câu trả lời cuối thay vì thêm câu hỏi mới (UXmatters). Sort không cho thấy lý do người tham gia nhóm như vậy, trừ khi làm có người hướng dẫn và hỏi "vì sao".

### Đề xuất slide Phần 3 (chọn 2 đến 3)
| # | Slide | Layout | Nội dung | Ví dụ |
|---|---|---|---|---|
| C1 | Viết thẻ cho đúng | NUMBERED | Lấy thẻ từ sitemap; nhãn trung tính; tránh từ trùng; 30 đến 60 thẻ; chạy thử với một người | `bản nháp`: thẻ "Hoàn tiền" so với "Hoàn tiền đơn trễ" |
| C2 | Bao nhiêu người, bao nhiêu thẻ | DIAGRAM | 5, 15, 20 đến 30 người và tương quan 0,90 đến 0,95; nêu giới hạn (46 thẻ, một nghiên cứu) | Case công khai: Tullis và Wood qua NN/g |
| C3 | Từ kết quả đến cấu trúc | PROCESS | Chuẩn hoá tên nhóm, ma trận tương đồng, vẽ cây nháp, kiểm tra bằng tree test với người mới | Case công khai: Guggenheim (52% khớp, tree test không cải thiện) |

Nếu chỉ chọn hai: C1 và C3; C2 có thể gộp vào footnote của `cardsort-results` đang có.

## Câu hỏi cho Winnie
1. Case Guggenheim và QRCA là blog và trang vendor. Winnie muốn dùng làm ví dụ, hay chỉ dùng số liệu của NN/g và Tullis và Wood?
2. Trong lesson có nhắc tên công cụ sort không? Convention của repo là dùng tên chung ("công cụ card sort online").
3. Dendrogram có đưa vào không, hay dừng ở ma trận tương đồng?
4. Mỗi Phần 2 hay 3 slide, và slide nào Winnie chọn?

## Nguồn
- NN/g, sitemap trong IA: https://www.nngroup.com/articles/information-architecture-sitemaps/
- NN/g, IA khác navigation: https://www.nngroup.com/articles/ia-vs-navigation/
- NN/g, nghiên cứu về trang sitemap (7% và 27%): https://www.nngroup.com/alertbox/sitemaps.html
- NN/g, các lỗi IA: https://www.nngroup.com/articles/top-10-information-architecture-mistakes/
- NN/g, định nghĩa card sorting: https://www.nngroup.com/articles/card-sorting-definition/
- NN/g, cỡ mẫu card sorting (Tullis và Wood): https://www.nngroup.com/articles/card-sorting-how-many-users-to-test/
- NN/g, terminology matches: https://www.nngroup.com/articles/card-sorting-terminology-matches/
- NN/g, kiểm tra IA và navigation: https://www.nngroup.com/articles/navigation-ia-tests/
- MSU Extension, cách tạo sitemap: https://www.canr.msu.edu/news/how-to-create-a-sitemap
- Adobe XD, sitemap và IA: https://xd.adobe.com/ideas/process/information-architecture/sitemap-and-information-architecture
- Adobe XD, card sorting best practices: https://xd.adobe.com/ideas/process/information-architecture/card-sorting-best-practices
- Lyssna, card sorting best practices: https://www.lyssna.com/guides/card-sorting/card-sorting-best-practices/
- UXmatters, lỗi card sorting: https://uxmatters.com/mt/archives/2007/09/card-sorting-mistakes-made-and-lessons-learned.php
- arXiv 2025, card sorting với ít thẻ hơn: https://arxiv.org/pdf/2509.03232
- UXPA Journal (Paea), phân tích card sort: https://uxpajournal.org/wp-content/uploads/sites/7/pdf/JUS_Paea_May2018.pdf
- Case QRCA (UXtweak): https://uxtweak.com/customers/qrca-utilizing-behavioral-data-to-restructure-website-navigation
- Case Guggenheim (Medium): https://medium.com/clay-cardozos-portfolio/ux-case-study-drawing-on-information-architecture-to-ease-the-path-into-the-art-world-22063d021423
- Raw Studio, card sort và tree test: https://raw.studio/blog/card-sorting-and-tree-testing/
