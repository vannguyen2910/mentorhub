# Sitemap cho junior designer: research và đề xuất nội dung dạy

Ngày: 2026-12-06. Trạng thái: đề xuất, chưa sửa lesson, outline hay deck.

## 1. Vấn đề của bản hiện tại

Phần Sitemap hiện có định nghĩa (What/Why/When), một ví dụ app giao đồ ăn và một slide kiểm kê. Junior vẫn thiếu ba thứ khi bắt tay vẽ:

1. Chưa thấy một sitemap trông ra sao ở mức cụ thể (cấp mấy, nhãn gì, nối thế nào).
2. Chưa có quy tắc nhỏ để tự kiểm một cái cây là tốt hay xấu.
3. Chưa thấy lỗi thường gặp, nên vẽ xong không biết sửa chỗ nào.

## 2. Research tóm tắt (nguồn và độ chắc)

| Ý | Nguồn | Độ chắc |
|---|---|---|
| Sitemap là biểu diễn trực quan cách tổ chức nội dung, thường dùng nội bộ để lên kế hoạch, ít khi cho người dùng xem | [NN/g, Information Architecture: Sitemaps](https://www.nngroup.com/articles/information-architecture-sitemaps/) | Cao, định nghĩa từ nguồn gốc |
| Càng sâu càng dễ lạc. Phẳng và sâu cho trải nghiệm rất khác dù cùng nội dung | [NN/g, Flat vs. Deep Hierarchy](https://www.nngroup.com/articles/flat-vs-deep-hierarchy/) | Cao về hướng, mình chưa mở bài gốc nên kiểm lại trước khi trích nguyên văn |
| Mỗi ô nên có số tham chiếu và nhãn; số này dùng lại khi sang wireframe và prototype | [UX Collective, How to create a UX sitemap](https://uxdesign.cc/how-to-create-a-ux-sitemap-a-simple-guideline-8786c16f85c1) | Trung bình, bài thực hành |
| Nhãn ngắn, mô tả đúng việc, tránh tên mơ hồ ("Page 1") và tên quá "kêu" | [Knapsack Creative](https://knapsackcreative.com/blog/dont-make-these-common-sitemap-mistakes), [Miro](https://miro.com/blog/how-to-create-a-sitemap/) | Trung bình |
| Số cấp: các nguồn khác nhau (tối đa 2, 3 đến 4, hoặc 5 cho site rất lớn). Chỉ là kinh nghiệm, không phải chuẩn | Nhiều bài thực hành, xem hai link trên | Thấp. Dạy như "quy tắc ngón tay cái" |
| App di động: sitemap thường gọi là screen tree; tab bar hợp với 3 đến 5 điểm đến ngang hàng | [Balsamiq](https://balsamiq.com/blog/wireframing-mobile-applications/), [UXPin](https://www.uxpin.com/studio/blog/mobile-navigation-examples/) | Trung bình |
| Sitemap nên dựng từ mục tiêu người dùng và nội dung, trước wireframe; bỏ qua bước này là lỗi hay gặp | [MediaJunction](https://www.mediajunction.com/blog/common-website-design-pitfalls) | Thấp đến trung bình |

Không tìm được nguồn tốt nói thẳng về "junior hay mắc lỗi gì". Danh sách lỗi ở mục 4 là tổng hợp từ các nguồn trên cộng kinh nghiệm dạy, nên gắn nhãn "kinh nghiệm" khi dạy, không gắn nhãn nghiên cứu.

## 3. Đề xuất cấu trúc phần Sitemap (7 slide thay vì 4)

Giữ `sitemap-what`, `diagram-sitemap`, `disc-sitemap`. Thêm bốn slide giữa `sitemap-what` và `diagram-sitemap`.

| # | Slide đề xuất | Việc slide làm | Hình |
|---|---|---|---|
| 1 | `sitemap-what` (giữ) | Định nghĩa What/Why/When | Không đổi |
| 2 | **Đọc một sitemap** (mới) | Chỉ vào một cây nhỏ: cấp 0, cấp 1, cấp 2, số tham chiếu, nhãn, đường nối | Hình A |
| 3 | **Ba quy tắc nhỏ** (mới) | Nhãn là việc của khách; 3 đến 4 cấp là điểm xuất phát; 3 đến 5 mục ở cấp 1 với app | Hình B |
| 4 | **Cây tốt và cây xấu** (mới) | Cùng một sản phẩm, hai cây cạnh nhau. Cho lớp đoán cây nào xấu và vì sao | Hình C |
| 5 | **Vẽ từ đâu** (mới) | Ba bước: liệt kê màn hình thật, gom, đặt tên. Nhắc ngắn bước kiểm kê | Hình D (tùy chọn) |
| 6 | `diagram-sitemap` (giữ) | Ví dụ app giao đồ ăn, có dấu hiệu sơ đồ tổ chức | Không đổi |
| 7 | `disc-sitemap` (giữ) | Thảo luận | Không đổi |

Slide kiểm kê cũ (`sitemap-inventory`) bạn đã xoá khỏi deck. Ý của nó nằm gọn vào slide 5.

## 4. Nội dung từng slide mới (bản nháp, tiếng Việt)

### Slide 2. Đọc một sitemap

- Title: Đọc một *sitemap*
- Kicker: Định nghĩa
- Nội dung trên slide: một cây nhỏ của app đặt phòng với ba cấp, mỗi ô có số (1.0, 1.1, 1.1.1) và nhãn. Chú thích bốn chỗ: Cấp, Số, Nhãn, Đường nối.
- Notes: Hầu hết junior thấy sitemap lần đầu là lúc phải tự vẽ. Chúng ta đọc một cái trước. Ô trên cùng là sản phẩm. Hàng thứ hai là cấp 1, những mục khách thấy đầu tiên. Mỗi ô có một số: số này bạn dùng lại ở wireframe và prototype, nên đặt từ đầu. Đường nối chỉ nghĩa là "nằm trong", không chỉ thứ tự bấm. Thứ tự bấm là việc của user flow, ở phần sau.
- Câu hỏi cho lớp: Ô nào trong cây này là màn hình, ô nào chỉ là nhóm?

### Slide 3. Ba quy tắc nhỏ

1. **Nhãn là việc của khách.** Đặt tên theo việc khách muốn làm ("Đơn của tôi"), không theo team ("Operations").
2. **Điểm xuất phát 3 đến 4 cấp.** Sâu hơn thì khách dễ lạc (NN/g). Nguồn khác nhau, nên đây là điểm xuất phát, không phải luật.
3. **App: 3 đến 5 mục ở cấp 1.** Khớp với tab bar. Nhiều hơn thì gom, hoặc đặt vào "Thêm".

- Notes: Nói rõ đây là quy tắc ngón tay cái. Lớp có thể phá khi có lý do, nhưng phải nói được lý do.
- Câu hỏi cho lớp: Sản phẩm của bạn có bao nhiêu mục ở cấp 1?

### Slide 4. Cây tốt và cây xấu

Hai cây cho cùng app giao đồ ăn.

- Cây xấu: cấp 1 có 9 mục, nhãn theo team ("Growth", "Ops"), có chỗ 5 cấp, hai mục trùng ý ("Hỗ trợ" và "Trợ giúp").
- Cây tốt: 5 mục cấp 1 theo việc khách (Khám phá, Tìm kiếm, Đơn của tôi, Ưu đãi, Tài khoản), tối đa 3 cấp.
- Notes: Cho lớp một phút tìm lỗi trước khi mình chỉ. Gắn nhãn "kinh nghiệm dạy" cho phần lỗi, vì không có nghiên cứu đo tần suất lỗi của junior.
- Lỗi hay gặp để nhắc: (a) vẽ theo sơ đồ tổ chức, (b) quá sâu, (c) quá phẳng, (d) nhãn mơ hồ hoặc quá "kêu", (e) vẽ từ trí nhớ thay vì từ sản phẩm thật.
- Câu hỏi cho lớp: Nếu chỉ sửa được một lỗi, bạn sửa lỗi nào trước, vì sao?

### Slide 5. Vẽ từ đâu

1. Liệt kê màn hình và mục có thật, từ sản phẩm đang chạy.
2. Gom những thứ cùng loại, đừng gom theo team.
3. Đặt tên theo khách và đánh số.

- Notes: Với sản phẩm mới chưa có màn hình thì lấy danh sách solution thay cho màn hình, rồi card sort trước (đã có ở phần Card Sorting).

## 5. Hình ảnh đề xuất

| Hình | Là gì | Cách làm |
|---|---|---|
| A. Sitemap chú thích | Cây 3 cấp có số, nhãn và bốn mũi tên chú thích | Diagram `tree` bằng skill diagram-design, đặt ở `assets/` của lesson |
| B. Ba quy tắc | Ba icon line-art nhỏ (nhãn, số cấp, tab bar) | Dùng khuôn `cards-3-lineart` của deck |
| C. Cây tốt và cây xấu | Hai cây cạnh nhau, ô lỗi viền cam | Diagram `tree`, cùng kích thước để so |
| D. Quy trình ba bước | Ba bước ngang | Dùng khuôn "Danh sách số" của deck, không cần hình riêng |
| Tùy chọn | Ảnh chụp một sitemap thật (template Miro hoặc Figma) cho slide 2 | Cần nguồn và giấy phép; mình chưa kiểm nên chưa đưa vào |

## 6. Việc cần bạn quyết

1. Giữ 7 slide hay gọn lại 6 (gộp slide 5 vào slide 3)?
2. Có cần lesson file cập nhật theo không? Hiện lesson vẫn còn mục "Kiểm kê" và "IA, sitemap, navigation" của hai slide đã xoá.
3. Hình A và C mình làm bằng skill diagram-design, bạn muốn style nào (editorial hay giống deck hiện tại)?

## 7. Chưa kiểm

- Mình chưa mở bài NN/g gốc, chỉ đọc đoạn trích trong kết quả tìm kiếm.
- Các con số 3 đến 5 mục và 3 đến 4 cấp đến từ bài thực hành, không phải nghiên cứu đo đạc.
- Ví dụ cây xấu và cây tốt do mình dựng minh họa, không phải số liệu thật.
