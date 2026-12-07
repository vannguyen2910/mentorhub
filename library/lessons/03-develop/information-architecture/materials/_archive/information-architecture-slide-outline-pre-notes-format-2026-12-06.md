---
title: "Information Architecture"
lesson_file: "information-architecture-lesson.md"
level: ""
slide_count: 49
duration: "120–135 min"      # [to confirm] khớp với lesson cũ; deck không ghi tổng giờ
status: matches-built-deck
built_deck: "https://claude.ai/artifact/2GcoGVH1bSg29CUWZ1NcY6"
last_synced: 2026-12-05
---

> **Source of truth:** `information-architecture-lesson.md`
> Outline này được dựng lại từ deck Slides mới (46 slide, dựng theo skill slide-deck, deck wins theo Deck edit rule trong `CLAUDE.md`). Phần Inherited vs Evidence-Based (3 slide: `divider-01`, `definition`, `compare-ia`) đã bị xoá ngày 2026-11-30, và thêm hai slide mở bài trước agenda: `ia-what` (IA là gì: tổ chức, đặt tên, điều hướng) và một slide giá trị (`value-themes`: ba lý do khách tìm thấy, sửa khi còn rẻ, dễ thuyết phục; số liệu nằm ở notes, nguồn ở `_review/value-of-ia-research-2026-11-30.md`). Bản cũ (47 slide, từ deck Claude Design) nằm ở `_archive/information-architecture-slide-outline-pre-deck-sync-2026-11-28.md`.
> Speaker notes chép nguyên văn từ deck, mỗi đoạn là một dòng `>`; chưa tách thành bullet nên `notes-audit.py` sẽ báo thiếu bullet. Ví dụ `bản nháp` vẫn chờ Winnie xác nhận.

---

## Session metadata

| Field | Value |
|---|---|
| Program | private-training / ux-class `[to confirm]` |
| Track / session | Deck ghi "Buổi 5"; lesson cũ ghi session 04 và 05 (ui-ux-fundamentals) và (junior-to-mid-level) `[to confirm]` |
| Stage | Develop |
| Prior session | Develop Solutions & Ideate (chọn solution) |
| Next session | Design |
| Running example | Food delivery (sitemap, card sort, user flow, process map); Travel Buddy ở phần AI |

---

## Slide structure: 49 slides

- Arc: **Mở bài** (slide 1 đến 5, gồm `ia-what` và `value-themes` trước agenda) → **Phần 1** Sitemap (6 đến 11) → **Phần 2** Card Sorting (12 đến 20) → **Phần 3** User Flows (21 đến 29) → **Phần 4** Process Map (30 đến 38) → **Phần 5** AI cho flow (39 đến 47) → **Bài tập về nhà** (48) → **Kết** (49).
- Phần 1 và 2 có thêm bốn slide từ research 2026-11-29 (`_review/sitemap-card-sorting-research-2026-11-29.md`): `sitemap-vs-ia`, `sitemap-inventory`, `cardsort-cards`, `cardsort-structure`.
- 2026-12-05: slide `example-sitemap` chuyển từ Phần 1 xuống Phần 2, ngay sau `example-cardsort`, vì sitemap này dựng từ card sort.
- 2026-12-05: thêm ba slide thảo luận ở chỗ chuyển phần: `disc-sitemap` (11), `disc-flow` (29), `disc-ai` (38). Ước tính thêm 10 đến 15 phút; thiếu giờ thì ẩn `disc-flow` trước.
- Mọi activity dồn xuống cuối deck (Winnie chốt 2026-11-28). Sau đó Winnie xoá slide Activity 30 phút, nên deck chỉ còn một bài tập về nhà (slide 48) cho user flow hoặc process map. Các Build, Hoạt động và Bảo vệ của outline cũ không còn trong deck.
- Deck mới không còn Tree Testing, Defend Your IA và `ia-decision-record.md` ở dạng slide; cover vẫn nhắc `ia-decision-record.md` ở notes `[to confirm]`.
- Phần 5 có hai slide thêm từ bài Explore Ideas: `ai-order` (bạn nghĩ trước, AI đến sau) và `ai-views` (một nguồn, nhiều view).
- Deck mới không ghi thời lượng từng Phần. Số phút của outline cũ đã bỏ.
- Title slide có thể dài hơn 6 từ ở slide tiêu đề câu (ví dụ `cardsort-results`); `/notes-audit` có thể báo.

---

## Slides

### COVER
- Year: 2026 · Winnie Nguyen
- Stage: Develop
- Title: Information\n*Architecture*
- Subtitle: Cấu trúc từ bằng chứng, và cách thuyết phục người khác thay đổi nó.
- Author: Winnie Nguyen
- Credentials:
  - Senior Product Designer at NAB
  - Master of UX & Service Design
  - Giảng viên Product Design
- Right panel photo: ảnh bàn tay vẽ sơ đồ luồng trên giấy (Winnie cung cấp 2026-11-28; nguồn và giấy phép `[to confirm]`)
- Ví dụ: Không cần (slide mở đầu).
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Buổi trước chúng ta đã chọn ra solution để theo tiếp. Hôm nay chúng ta làm rõ nó nằm ở đâu trong sản phẩm, ở cấp độ cấu trúc.

  > Hôm nay chúng ta không vẽ màn hình. Thay vào đó, chúng ta làm việc với cây, bộ thẻ và luồng. Đầu ra là một user flow hoặc process map cho Solution của bạn.

  > Câu hỏi cho bạn: Bạn đã bao giờ thử vẽ lại menu của sản phẩm mình đang làm chưa?

- 🎨 Visual hint: theo deck (slide 1, id `cover`).

---

### STATEMENT · Buổi trước bạn đã chọn solution. Nhưng chưa nói nó nằm ở đâu trong sản phẩm.
- Kicker: Buổi trước mình dừng ở đâu
- Title: Buổi trước bạn đã chọn solution.\n*Nhưng chưa nói nó nằm ở đâu trong sản phẩm.*
- On-slide: Solution đã chọn từ buổi Develop Solutions, giờ đặt lại thành một câu hỏi về cấu trúc.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Buổi trước chúng ta đi từ insight đến opportunity, rồi chọn ra solution đáng làm tiếp. Solution đó là điểm xuất phát của buổi hôm nay.

  > Slide này chuyển chúng ta từ “làm gì” sang “nó nằm ở đâu trong cấu trúc”. Câu trả lời thường là ở ba nơi, của ba team, và đó là chất liệu của cả buổi hôm nay.

  > Câu hỏi cho bạn: Solution bạn chọn ở buổi trước sẽ nằm ở đâu trong sản phẩm của bạn?

- 🎨 Visual hint: theo deck (slide 2, id `statement-last`).

---

### ? · Information Architecture là gì?
- Kicker: Định nghĩa
- Title: Information Architecture *là gì?*
- On-slide: Cách tổ chức, đặt tên và sắp xếp nội dung để người dùng tìm được thứ họ cần. | Tổ chức | Cái gì nằm ở đâu. | Theo dõi đơn nằm trong Orders hay Account? | Đặt tên | Mỗi mục gọi là gì. | “Order issues” hay “Đơn có vấn đề”? | Điều hướng | Đi tới đó bằng cách nào. | Từ Home tới màn hình theo dõi đơn mất mấy chạm? | Designer đề xuất, owner quyết định cuối.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- Speaker notes:

  > IA, viết tắt của information architecture, là cách tổ chức, đặt tên và sắp xếp nội dung để người dùng tìm được thứ họ cần. Điểm cần nhớ: IA là phần cấu trúc nằm sau giao diện. Người dùng không nhìn thấy nó, nhưng họ cảm nhận được ngay khi không tìm ra thứ mình cần.

  > Để dễ hình dung, hãy nghĩ tới một siêu thị. Hàng hoá xếp vào từng khu và từng lối đi, đó là tổ chức. Mỗi lối đi có một tấm biển, đó là đặt tên. Biển chỉ đường và sơ đồ ở cửa giúp bạn đi từ cổng tới đúng kệ, đó là điều hướng. Đẹp hay không là chuyện của giao diện. Siêu thị xếp sai chỗ thì khách vẫn lạc, dù biển đẹp tới đâu.

  > Bây giờ lấy app giao đồ ăn mà chúng ta dùng xuyên suốt buổi, và xem mỗi phần có thể sai ở đâu.

  > Về tổ chức: tính năng theo dõi đơn nằm trong Orders hay trong Account? Nếu đặt sai chỗ, khách đang lo đơn trễ sẽ phải đoán. Về đặt tên: mục hỗ trợ gọi là “Order issues” hay “Đơn có vấn đề”? Tên đặt theo cách nghĩ của team thì khách thường không nhận ra mình đang cần mục đó. Về điều hướng: từ Home tới màn hình theo dõi đơn mất mấy chạm? Mỗi chạm thêm là một cơ hội để khách bỏ cuộc.

  > Có ba hiểu lầm hay gặp. Thứ nhất, IA không phải là giao diện hay menu đẹp, mà là logic nằm bên dưới menu. Thứ hai, điều hướng chỉ là một phần của IA, không phải toàn bộ. Thứ ba, không có ai thiết kế IA không có nghĩa là không có IA: cấu trúc vẫn tồn tại, và thường chia theo cách công ty tổ chức team thay vì theo việc của khách. Chúng ta sẽ gặp lại điều này ở phần sitemap.

  > IA không phải việc của riêng designer. Designer đề xuất, còn người quyết định cuối thường là PO hoặc owner của từng mục. Vì vậy một cấu trúc mới cần đủ bằng chứng để thuyết phục owner, không chỉ đẹp trên giấy. Đó là lý do buổi hôm nay đi từ sản phẩm thật, qua khách hàng, tới bằng chứng: sitemap cho thấy cái gì đang có, card sorting cho thấy khách nhóm thế nào, user flow và process map cho thấy cái giá của cấu trúc.

  > Câu hỏi cho bạn: Trong sản phẩm của bạn, mục nào đang có cái tên mà khách hàng có thể không hiểu?

- 🎨 Visual hint: theo deck (slide 3, id `ia-what`).

---

### ? · Học xong, bạn được gì
- Kicker: Giá trị của buổi
- Title: Học xong, *bạn được gì*
- On-slide: Khách tìm thấy | Người dùng tới đúng chỗ họ cần, thay vì đoán theo cách công ty tổ chức. | Cây chưa kiểm: trung vị 62% tìm đúng chỗ trong tree test | Sửa khi còn rẻ | Cấu trúc sai thì sửa trên giấy nhẹ hơn nhiều so với sửa sau khi đã vẽ màn hình. | Khoảng 86% chi phí được định đoạt ở giai đoạn đầu | Dễ thuyết phục | Quyết định có nguồn thì owner dễ đồng ý hơn một cái cây chỉ trông hợp lý. | Wayfair và GoDaddy: conversion tăng 11,5% đến 15% | Cả ba đều xảy ra trước khi bạn vẽ màn hình đầu tiên.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Trước khi vào từng phương pháp, chúng ta nói buổi này giúp bạn được gì. Có ba lý do, và cả ba đều xảy ra trước khi bạn vẽ màn hình đầu tiên.

  > Lý do thứ nhất: khách tìm thấy. Mục tiêu của cấu trúc là người dùng tới đúng chỗ họ cần, và điều này không tự có. Trong 98 bài tree test mà Albert và Tullis xem lại, trung vị tỉ lệ người tìm đúng chỗ là 62%, khoảng giữa trải từ 37% đến 83%. Nielsen Norman Group dẫn lại con số này và nhắc rằng tree test khắt khe hơn sản phẩm thật, vì chỉ có cây chữ. Vì vậy chúng ta xem 62% là mức tham chiếu, không phải chuẩn đạt hay trượt. Một case khác: team Smart Pension test app của họ và thấy tỉ lệ task thành công trung bình tăng từ 44% lên 75% sau khi làm lại cấu trúc. Đây là bài do chính team viết, chưa ai kiểm chứng độc lập.

  > Lý do thứ hai: sửa khi còn rẻ. Nếu cấu trúc sai, sửa một cái cây hay một flow trên giấy nhẹ hơn nhiều so với sửa sau khi đã vẽ xong bộ màn hình. Nghiên cứu của Tan, Otto và Wood trên Design Science cho thấy các quyết định trước khi đóng băng thiết kế quyết định khoảng 86% chi phí dự kiến, và một yêu cầu bị bỏ sót mà phát hiện muộn có hệ số làm lại hơn 10 lần. Cần nói rõ đây là nghiên cứu về hệ thống kỹ thuật, không riêng sản phẩm số, nên chúng ta dùng nó để thấy hướng chứ không để tính tiền. Con số “100 lần” hay gặp trên mạng đang bị tranh cãi, nên chúng ta không dùng.

  > Lý do thứ ba: dễ thuyết phục. Người quyết định cuối thường là PO hoặc owner của từng mục, và họ cần một lý do có nguồn, không chỉ một cái cây trông hợp lý. Một vài case công khai: Wayfair nhóm lại danh mục theo mục tiêu của khách và ghi nhận conversion tăng 15%. GoDaddy chạy card sort và tree test trước khi đổi, và ghi nhận conversion toàn cầu tăng 11,5%. Cả hai là bài của practitioner, không có nhóm đối chứng, nên chúng ta xem đây là ví dụ, không phải bằng chứng rằng cấu trúc là nguyên nhân duy nhất.

  > Câu hỏi cho bạn: Trong ba lý do này, lý do nào bạn đang cần nhất ở dự án hiện tại?

- 🎨 Visual hint: theo deck (slide 4, id `value-themes`).

---

### NUMBERED · Mục tiêu buổi học
- Kicker: Tổng quan buổi
- Title: Mục tiêu\n*buổi học*
- On-slide: Bạn đi từ một câu hỏi đến một quyết định bạn bảo vệ được. | 01 | Sitemap | Sơ đồ các màn hình của sản phẩm | 02 | Card sorting | Khách hàng nhóm các category như thế nào | 03 | User flow | Các bước user đi để hoàn thành một task | 04 | Process map | Ai làm gì phía sau màn hình | 05 | AI cho flow | Dùng AI mà vẫn giữ file md làm nguồn chuẩn
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Hôm nay có năm phần, đi theo thứ tự từ 01 đến 05. Thứ tự này có lý do: chúng ta vẽ cây hiện tại trước khi sort, vì thẻ card sort lấy từ sitemap.

  > Phần 1 và 2 là sitemap và card sorting, đi từ cây đang có sang cách khách hàng tự nhóm. Phần 3 và 4 là user flow và process map, cho thấy cấu trúc bắt user trả giá gì và ai làm gì phía sau màn hình. Phần 5 là cách dùng AI cho flow.

  > Cuối buổi, bạn đi từ một câu hỏi đến một quyết định mà bạn bảo vệ được.

- 🎨 Visual hint: theo deck (slide 5, id `agenda`).

---

### SECTION DIVIDER · Sitemap
- Num: 01
- Kicker: Sitemap
- Title: Sitemap
- Sub: Vẽ cây hiện tại của sản phẩm, trước khi có ý kiến về cách sửa.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Phần này chỉ có một việc: vẽ cây hiện tại của sản phẩm, từ sản phẩm thật. Chúng ta cần một bản đồ đầy đủ của những gì đang chạy để nhìn vào, trước khi nói về cách sửa.

  > Chúng ta chưa có ý kiến về cách sửa. Sitemap là chất liệu cho card sort ở phần sau.

  > Vẽ từ sản phẩm thật, không vẽ từ trí nhớ.

- 🎨 Visual hint: theo deck (slide 6, id `divider-02`).

---

### NUMBERED · What is X · Sitemap là gì?
- Kicker: Định nghĩa
- Title: Sitemap\n*là gì?*
- On-slide:
  - What: Sơ đồ phân cấp các màn hình và mục của sản phẩm, từ cha đến con. Nhìn vào là biết cái gì nằm ở đâu.
  - Why: Cả team nhìn toàn bộ sản phẩm trên một trang, để thấy chỗ trùng, chỗ thiếu, và menu đang chia theo team hay theo việc của khách.
  - When: Trước khi vẽ wireframe, hoặc khi rà một sản phẩm đã chạy. Vẽ từ sản phẩm thật, không vẽ từ trí nhớ.
- Ví dụ: có (Food delivery, slide kế tiếp)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > - Chúng ta bắt đầu bằng việc vẽ cây hiện tại của sản phẩm.

  > 1. WHAT

  > - Sitemap là sơ đồ phân cấp các màn hình và mục của sản phẩm, từ cha đến con. Nhìn vào là biết cái gì nằm ở đâu.

  > - NN/g xem sitemap là công cụ lập kế hoạch và tham chiếu: nó cho thấy các trang và mục khớp với navigation thế nào.

  > 2. WHY

  > - Cả team nhìn toàn bộ sản phẩm trên một trang, nên dễ thấy chỗ trùng và chỗ thiếu. Designer, PM và dev cũng nói chuyện trên cùng một bản đồ.

  > - Nó còn phơi ra menu đang chia theo team trong công ty hay theo việc của khách. Chúng ta sẽ thấy điều này ở ví dụ app giao đồ ăn.

  > 3. WHEN

  > - Trước khi vẽ wireframe, hoặc khi rà một sản phẩm đã chạy.

  > - Chúng ta vẽ sitemap của sản phẩm đang chạy, không phải bản mong muốn, nên bạn vẽ từ sản phẩm thật chứ không vẽ từ trí nhớ.

- 🎨 Visual hint: theo deck (slide 7, id `sitemap-what`).

---

### DIAGRAM · IA, sitemap và navigation
- Kicker: Phân biệt
- Title: IA, sitemap và *navigation*
- On-slide: IA | Hệ thống tổ chức, đặt tên và sắp xếp nội dung. | Sitemap | Một bản vẽ của IA: cây các màn hình và mục. | Navigation | Phần user thấy và bấm: menu, tab, đường dẫn. | Sitemap là công cụ cho team. Một nghiên cứu của NN/g cho thấy chỉ 7% người dùng tìm đến trang sitemap của website.
- Ví dụ: có (NN/g: 7% người dùng tìm đến trang sitemap)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Ba thứ này hay bị gọi nhầm là một. IA là hệ thống: cách tổ chức, đặt tên và sắp xếp nội dung. Sitemap chỉ là một bản vẽ của hệ thống đó, một cái cây các màn hình và mục. Navigation là phần user thấy và bấm, như menu và tab. Theo Nielsen Norman Group, navigation giống phần nổi của tảng băng nằm trên IA.

  > Vì vậy một menu đẹp chưa chứng minh IA đúng, vì menu có thể không khớp với cấu trúc thật bên dưới. Về sitemap, Nielsen Norman Group từng đo trang sitemap trên website: ở lần thứ hai chỉ 7% người dùng tìm đến nó khi cần hiểu cấu trúc site, giảm từ 27% ở lần thứ nhất. Đó là trang sitemap cho khách truy cập, không phải sitemap làm công cụ nội bộ. Sitemap trong buổi này là công cụ cho team.

  > Câu hỏi cho bạn: Trong sản phẩm của bạn, menu hiện tại có khớp với cấu trúc thật bên dưới không?

- 🎨 Visual hint: SCHEMATIC · theo deck (slide 8, id `sitemap-vs-ia`).

---

### PROCESS · Kiểm kê trước khi vẽ
- Kicker: Cách làm
- Title: Kiểm kê *trước khi vẽ*
- On-slide: Mỗi màn hình hoặc mục là một dòng. Ví dụ từ app giao đồ ăn. | ID | Cấp | Màn hình | Owner | Loại | S01 | 1 | Orders | Operations | Danh sách | S02 | 2 | Current | Operations | Danh sách | S03 | 2 | Order detail | Operations | Chi tiết | S04 | 3 | Track | Operations | Theo dõi | S05 | 2 | Help Centre | Customer Service | Hỗ trợ | Cột Owner là chỗ lộ dấu hiệu sơ đồ tổ chức: cả một nhánh thuộc về một team.
- Ví dụ: bản nháp (inventory của app giao đồ ăn: Orders, Current, Order detail, Track, Help Centre)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Trước khi vẽ cây, chúng ta kiểm kê. Bạn mở sản phẩm thật, đi qua từng màn hình hoặc mục, và ghi mỗi mục một dòng: ID, cấp trong cây, tên màn hình, owner và loại nội dung. Nhiều hướng dẫn còn thêm URL, từ khoá và mô tả, nhưng với một app thì năm cột này đủ để bắt đầu.

  > Bảng trên là ví dụ của một app giao đồ ăn (bản nháp). Orders là cấp 1, Current và Order detail là cấp 2, Track là cấp 3, còn Help Centre là một mục khác thuộc nhánh Account. Về độ sâu, một hướng dẫn nói hầu hết website nằm gọn trong hai cấp và chỉ thêm cấp ba khi còn quá nhiều trang con. Một hướng dẫn khác nhắc rằng trang càng xa trang chủ thì càng khó tìm.

  > Cột Owner là cột các hướng dẫn thường không có, nhưng ở buổi này nó quan trọng nhất. Khi cả một nhánh thuộc về một team, đó là dấu hiệu sơ đồ tổ chức: cấu trúc chia theo team thay vì theo việc của khách.

  > Câu hỏi cho bạn: Mục cấp 1 nào trong sản phẩm của bạn có owner là một team?

- 🎨 Visual hint: theo deck (slide 9, id `sitemap-inventory`).

---

### DIAGRAM · Sitemap food delivery
- Kicker: Ví dụ
- Title: Sitemap food delivery
- On-slide: Food Delivery App | Home | Search | Offers | Growth | Orders | Operations | Account | Customer Service | Current | Order detail | Track | Help Centre | Order issues | Hai chỗ khách có thể tìm đơn trễ, do hai team giữ
- Ví dụ: có (Food delivery trên slide)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Khách đang lo vì đơn trễ. Nếu bạn là khách, bạn sẽ bấm vào đâu đầu tiên?

  > Hai mục tô tím là hai chỗ khách có thể đi. Tracking nằm ở Orders, do team Operations giữ. Tin nhắn “đơn trễ” nằm ở Help, do team Customer Service giữ. Còn hoàn tiền thì nằm ở Account. Một nỗi lo của khách bị chia cho ba team.

  > Đây là khảo cổ, không phải phán xét, nên chúng ta không đổ lỗi cho team nào.

- 🎨 Visual hint: SCHEMATIC · theo deck (slide 10, id `diagram-sitemap`).

---

### MILESTONE · Discussion: Lạc trong app
- Title: Lạc trong app
- On-slide:
  - Sub: Kể một lần bạn tìm một mục trong app mà phải bấm qua vài chỗ mới thấy.
- Kiểu thảo luận: Kể chuyện
- Ví dụ: None.
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Sitemap vừa rồi cho thấy một nỗi lo của khách bị chia cho nhiều team. Chuyện này chắc bạn cũng từng gặp khi là người dùng.

  > Kể một lần bạn tìm một mục trong app mà phải bấm qua vài chỗ mới thấy. Bạn gõ ngắn vào chat, hoặc bật mic kể cho cả lớp.

  > Câu trả lời hay gặp:

  > - Tìm chỗ đổi mật khẩu hoặc xoá tài khoản.

  > - Tìm hoá đơn, lịch sử giao dịch hoặc chỗ xin hoàn tiền.

  > - Tìm chỗ liên hệ hỗ trợ khi đơn có vấn đề.

  > - Một cài đặt nằm trong menu mà bạn không nghĩ tới.

  > Hỏi tiếp: Lúc đó bạn nghĩ mục ấy nên nằm ở đâu, và gọi là gì?

  > Chỗ bạn nghĩ nó nên nằm chính là điều card sorting giúp chúng ta nghe được từ khách. Chúng ta sang phần đó.

- 🎨 Visual hint: Nền tím; line-art hai người trò chuyện · theo deck (slide 11, id `disc-sitemap`).

---

### SECTION DIVIDER · Card Sorting
- Num: 02
- Kicker: Card Sorting
- Title: Card Sorting
- Sub: Khách hàng sẽ nhóm và đặt tên cho những gì bạn vừa vẽ ra sao.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Phần này dùng đúng các thẻ từ sitemap bạn vừa vẽ, nên bạn giữ file đó mở.

  > Card sort không cho chúng ta biết thiết kế thế nào. Nó cho biết khách nghĩ thế nào.

  > Câu hỏi cho bạn: Khách hàng sẽ nhóm và đặt tên cho những gì bạn vừa vẽ ra sao?

- 🎨 Visual hint: theo deck (slide 12, id `divider-03`).

---

### NUMBERED · What is X · Card Sorting là gì?
- Kicker: Định nghĩa
- Title: Card Sorting\n*là gì?*
- On-slide:
  - What: User sắp xếp sticky note thành nhóm, rồi tự đặt tên cho nhóm.
  - Why: Phơi bày mental model của user, thay cho cấu trúc không còn phù hợp.
  - When: Cấu trúc mới hoặc bị nghi ngờ, phân loại khó hiểu, hoặc trước khi chốt sitemap.
- Ví dụ: bản nháp (app giao đồ ăn: khách tìm “hoàn tiền” trong Orders, team đặt dưới Help)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Một app giao đồ ăn có ba nhóm: Orders, Help, Account. Khách tìm “hoàn tiền” ở đâu?

  > Card sorting là người dùng sắp xếp các thẻ nội dung thành nhóm theo cách họ nghĩ, rồi đặt tên cho nhóm. Mục tiêu là làm lộ ra mental model của họ, thay vì cấu trúc theo team hay hệ thống cũ. Mental model là hình dung sẵn trong đầu user về việc mọi thứ nên nằm ở đâu và gọi là gì. Ví dụ, khách tìm “hoàn tiền” trong Orders, trong khi team đặt nó dưới Help. Người dùng không đọc sitemap của chúng ta, họ dùng hình dung của chính họ.

  > Chúng ta dùng card sorting khi cấu trúc mới hoặc đang bị nghi ngờ, khi nhãn khó hiểu, hoặc trước khi quyết định sitemap.

  > Câu hỏi cho bạn: Bạn đang cần biết nhóm, hay cần biết nhãn?

- 🎨 Visual hint: theo deck (slide 13, id `cardsort-what`).

---

### COMPARE · Ba định dạng card sort
- Kicker: So sánh
- Title: Ba định dạng *card sort*
- On-slide: Open | Họ tự tạo nhóm và đặt tên | Dùng khi bạn không tin cấu trúc hiện tại | Lộ ra mental model, bằng chính lời của họ | Closed | Họ sort vào nhóm của bạn | Dùng để test nhãn | Cho biết tên gọi có dễ hiểu không | Hybrid | Nhóm của bạn, cộng thêm chỗ để họ tự thêm | Dùng để tìm chỗ còn thiếu | Chọn định dạng theo câu hỏi bạn cần trả lời.
- Ví dụ: bản nháp (sitemap ba nhóm Orders, Help, Account)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Giả sử một app giao đồ ăn có sitemap ba nhóm: Orders, Help, Account. Câu hỏi của team là gì? Khách nhóm thế nào, hay tên gọi của mình có dễ hiểu không?

  > Open sort: họ tự tạo nhóm và đặt tên. Chúng ta dùng khi không tin cấu trúc hiện có, vì nó lộ ra mental model bằng chính lời của họ.

  > Closed sort: họ sort vào nhóm của chúng ta. Đây là bài test nhãn, không phải test cấu trúc.

  > Hybrid: nhóm của chúng ta cộng thêm chỗ để họ tự thêm, dùng để tìm chỗ còn thiếu. Cách này thực tế nhất khi phần lớn cây vẫn ổn.

  > Chọn định dạng theo câu hỏi bạn cần trả lời. Phần đông senior mặc định chọn open, và với dự án nhỏ, bạn bắt đầu bằng open sort 5 người rồi quyết định.

  > Câu hỏi cho bạn: Bạn đang cần biết nhóm, hay cần biết nhãn?

- 🎨 Visual hint: theo deck (slide 14, id `cardsort-formats`).

---

### PROCESS · Viết thẻ cho đúng
- Kicker: Cách làm
- Title: Viết thẻ\n*cho đúng*
- On-slide: Kết quả chỉ tốt khi bộ thẻ tốt. | 01 | Lấy thẻ từ sitemap | Mỗi thẻ là một nội dung có thật, khoảng 30 đến 60 thẻ. | 02 | Dùng nhãn trung tính | Tránh các thẻ có chữ trùng nhau, vì người sort sẽ gom theo chữ. | 03 | Giữ một định dạng | Mọi thẻ cùng kiểu chữ, cùng cỡ, không ghi chú thêm. | 04 | Chạy thử với một người | Một đồng nghiệp sort thử trước khi gửi cho người tham gia.
- Ví dụ: bản nháp (thẻ “Hoàn tiền” và “Hoàn tiền đơn trễ” cùng chữ)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Card sort chỉ tốt khi thẻ tốt. Thẻ lấy từ chính sitemap bạn vừa vẽ, mỗi thẻ là một nội dung hoặc màn hình có thật. Nhiều hướng dẫn nêu khoảng 30 đến 60 thẻ, và sort quá dài thì nhóm ở cuối phiên thường kém chất lượng hơn. Con số này chưa kiểm được trong bài gốc của Nielsen Norman Group.

  > Nhãn phải trung tính. Ví dụ hai thẻ “Hoàn tiền” và “Hoàn tiền đơn trễ” cùng chứa chữ “Hoàn tiền”, nên người tham gia dễ gom chúng chỉ vì chữ giống nhau, không vì ý nghĩa (bản nháp). Nielsen Norman Group gọi đó là việc nhóm theo từ khoá trùng. Chúng ta cũng tránh ngôn ngữ nội bộ của team.

  > Mọi thẻ nên cùng một định dạng, vì thẻ khác kiểu sẽ tự thu hút sự chú ý. Cuối cùng, nhờ một đồng nghiệp sort thử trước khi gửi cho người tham gia.

  > Câu hỏi cho bạn: Thẻ nào trong bộ của bạn có chữ trùng với thẻ khác?

- 🎨 Visual hint: theo deck (slide 15, id `cardsort-cards`).

---

### DIAGRAM · Đọc kết quả card sort
- Kicker: Cách đọc
- Title: Đọc kết quả *card sort*
- On-slide: Agreement cho bạn biết các nhóm. Divergence cho bạn biết vấn đề nằm ở đâu. | Thẻ “Đồ ăn của tôi bị trễ”: 15 người sort (số minh họa) | Nó đang ở đâu | 9 người · agreement | Hỗ trợ | 4 người | Đơn hàng | 2 người | Sáu người còn lại là divergence: thẻ này cần tìm được từ nhiều chỗ.
- Ví dụ: bản nháp (15 người sort thẻ “đồ ăn của tôi bị trễ”, số minh họa)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Mười lăm người sort thẻ “đồ ăn của tôi bị trễ”: chín người xếp vào “Nó đang ở đâu”, bốn vào “Hỗ trợ”, hai vào “Đơn hàng”. Đây là số minh họa.

  > Chín người đồng ý là một nhóm rõ, kèm tên nhóm họ đặt. Đó là agreement. Sáu người còn lại cho biết thẻ này cần tìm được từ ba chỗ. Divergence cũng là dữ liệu: thẻ bị rải ra nhiều nhóm nghĩa là khách muốn tìm nó từ nhiều chỗ, không phải khách sort sai.

  > Agreement cho chúng ta biết các nhóm, còn divergence cho biết vấn đề nằm ở đâu.

  > Mỗi lần báo kết quả, bạn nói cỡ mẫu ngay câu đầu: 5 người là pilot, khoảng 15 người mới đáng tin với open sort.

- 🎨 Visual hint: SCHEMATIC · theo deck (slide 16, id `cardsort-results`).

---

### PROCESS · Từ kết quả đến cấu trúc
- Kicker: Cách làm
- Title: Từ kết quả\n*đến cấu trúc*
- On-slide: Card sort cho một cấu trúc nháp, chưa phải cấu trúc cuối. | 01 | Chuẩn hoá tên nhóm | Gộp các tên cùng nghĩa mà người tham gia đã đặt. | 02 | Đọc ma trận tương đồng | Cặp thẻ nào nhiều người xếp chung, cặp nào bị tách ra. | 03 | Vẽ cây nháp | Đặt tên các nhóm chính rồi dựng cây từ đó. | 04 | Kiểm tra với người mới | Tree test với nhóm khác, đo tỉ lệ tìm đúng chỗ.
- Ví dụ: có (Guggenheim: closed sort khớp 52%, tree test không cải thiện; blog công khai, chưa kiểm chứng độc lập)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Card sort cho chúng ta một cấu trúc nháp, chưa phải cấu trúc cuối. Bước đầu là chuẩn hoá tên nhóm: người tham gia đặt nhiều tên cho cùng một ý, nên chúng ta gộp các tên cùng nghĩa. Sau đó đọc ma trận tương đồng, trong đó ô càng đậm thì càng nhiều người xếp hai thẻ chung nhóm. Từ đó chúng ta tự đặt tên các nhóm chính và vẽ cây nháp.

  > Bước cuối là kiểm tra cây nháp với một nhóm người mới bằng tree test, đo tỉ lệ người tìm đúng chỗ. Chúng ta không dùng lại những người đã sort, vì họ đã biết cấu trúc.

  > Một case công khai, từ bài blog của một designer và chưa được kiểm chứng độc lập: ở bảo tàng Guggenheim, closed sort cho thấy người tham gia chỉ xếp khớp danh mục hiện có khoảng một nửa, 52%. Team viết lại nhãn, nhưng tree test sau đó không cải thiện, và tác giả cho là do nhóm người tham gia khác. Vì vậy kết quả card sort là một câu hỏi mới chứ chưa phải câu trả lời cuối.

  > Câu hỏi cho bạn: Bạn sẽ kiểm tra cây nháp với ai, và tìm họ ở đâu?

- 🎨 Visual hint: theo deck (slide 17, id `cardsort-structure`).

---

### IMAGE · Travel Buddy
- Kicker: Ví dụ
- Title: Travel Buddy
- On-slide: Do AI dựng từ Solution Pool. Mỗi thẻ mang ID của solution. Đường cam là giả thuyết cần test.
- Ví dụ: có (Travel Buddy, năm nhóm từ Solution Pool)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Đây là một card sort do AI dựng cho Travel Buddy, từ Solution Pool.

  > Có năm nhóm: Discover (6 thẻ), Plan / Trip (7), Connect (5), Journal / Memories (5), Settings / Account (3). Mỗi thẻ là một solution và mang ID từ Solution Pool, như D1, P3, C2, nên chúng ta lần ngược lại được nguồn.

  > Sản phẩm mới chưa có sitemap thì thẻ lấy từ danh sách solution, như ví dụ này. Khi đó chúng ta card sort trước, rồi mới dựng sitemap.

  > Đường cam là giả thuyết cần test: user có gộp Discover và Plan / Trip thành một nhóm không? Đây là bản nháp của team, chưa phải kết quả của user. Open sort với user mới cho biết họ nhóm thế nào.

  > Câu hỏi cho bạn: Bạn sẽ test giả thuyết nào trước?

- 🎨 Visual hint: REAL · theo deck (slide 18, id `example-cardsort`).

---

### IMAGE · Travel Buddy: bảy nhóm
- Kicker: Ví dụ · Sitemap
- Title: Travel Buddy: bảy nhóm
- On-slide: Do AI dựng từ card sort. Hai nhóm đầu là lối vào và hub, năm nhóm sau là content pillar.
- Ví dụ: có (Travel Buddy, bảy nhóm dưới một app)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Đây là sitemap do AI dựng cho Travel Buddy, từ kết quả card sort.

  > Có bảy nhóm dưới một app: Onboarding, Dashboard, Discover, Plan / Trip, Connect, Journal / Memories, Profile & Settings. Hai nhóm đầu là lối vào và điểm quay về, năm nhóm sau là content pillar. Mỗi nhóm liệt kê các màn hình bên trong.

  > Đường cam là giả thuyết rủi ro nhất: user có thể gộp Discover và Plan / Trip, trùng với giả thuyết ở card sort.

  > Câu hỏi cho bạn: Nhóm nào trong sitemap của bạn là giả thuyết rủi ro nhất?

- 🎨 Visual hint: REAL · theo deck (slide 19, id `example-sitemap`).

---

### IMAGE · ReferPlus 2019
- Kicker: Ví dụ
- Title: ReferPlus 2019
- On-slide: Hai nhóm user là recruiter và headhunter, dùng chung một sản phẩm | Cách làm: gặp trực tiếp, dùng whiteboard, với team nội bộ | Đầu ra: cấu trúc navigation và sitemap
- Ví dụ: có (ReferPlus 2019, card sort trên whiteboard với team nội bộ)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Đây là một bài card sort mình làm năm 2019 cho ReferPlus, một sản phẩm có hai nhóm user là recruiter và headhunter dùng chung.

  > Chúng mình làm trực tiếp trên whiteboard, với team nội bộ, và đầu ra là cấu trúc navigation và sitemap.

  > Đây là phương pháp tốt, nhưng người tham gia là nội bộ nên bài sort chỉ phản ánh giả định của team, chưa phải bằng chứng người dùng.

  > Câu hỏi cho bạn: Cần thêm gì để kết quả này dựa trên bằng chứng từ người dùng? Câu trả lời mong đợi là cùng bài sort với recruiter và headhunter thật, rồi tree test.

- 🎨 Visual hint: REAL · theo deck (slide 20, id `referplus`).

---

### SECTION DIVIDER · User Flows
- Num: 03
- Kicker: User Flows
- Title: User Flows
- Sub: Màn hình đẹp nằm trong flow sai thì vẫn là thiết kế hỏng.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Ở phần này, user flow chỉ có một việc: cho thấy cấu trúc hiện tại tốn gì ở một task cốt lõi, như “xem đơn đang giao”. Chúng ta giữ phần này gọn, vì bạn đã học flow ở buổi khác. Mục tiêu duy nhất là dùng flow để đo cái giá của cấu trúc.

  > Màn hình đẹp nằm trong flow sai thì vẫn là thiết kế hỏng.

- 🎨 Visual hint: theo deck (slide 21, id `divider-04`).

---

### NUMBERED · What is X · User flow là gì?
- Kicker: Định nghĩa
- Title: User flow\n*là gì?*
- On-slide:
  - What: Các bước một user đi qua để xong một task, từ điểm vào đến kết quả. Nó không phải wireframe.
  - Why: Xác định đường đi của task trước khi vẽ màn hình, và tìm friction cùng state còn thiếu khi sửa còn rẻ.
  - When: Trước khi wireframe, khi rà soát sản phẩm cũ, khi tìm chỗ user bỏ đi hoặc bị lạc, và khi bàn giao cho engineering.
- Ví dụ: bản nháp (đặt và xác nhận một slot)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Một user flow cho task “Đặt và xác nhận một slot” không vẽ mười màn hình. Nó chỉ vẽ sáu bước và hai điểm quyết định.

  > Điều cần nói ngay từ đầu là user flow không phải wireframe, vì nhiều người vẽ hộp màn hình rồi gọi đó là flow. Nó là các bước một user đi qua để xong một task, từ điểm vào đến kết quả. Điểm cốt lõi là “một người, một task”.

  > Mục tiêu là xác định đường đi của task trước khi vẽ màn hình, và tìm ma sát cùng state còn thiếu khi sửa vẫn còn rẻ.

  > Chúng ta dùng flow trước wireframe, khi rà soát sản phẩm cũ, khi tìm chỗ user rơi rụng, và khi bàn giao cho engineering.

  > Câu hỏi cho bạn: Flow trong dự án của bạn có đúng là một người, một task không?

- 🎨 Visual hint: theo deck (slide 22, id `flow-what`).

---

### COMPARE · Phạm vi của user flow
- Kicker: Phạm vi
- Title: Phạm vi của *user flow*
- On-slide: Trong phạm vi | Một user, một task, một điểm vào | Màn hình, hành động, quyết định | Những gì user nhìn thấy | Ngoài phạm vi | Các actor khác (admin, support, payment provider) | Việc hệ thống làm phía sau | Bàn giao nội bộ, thuộc về Process Map | Khi không có user flow | Thiết kế màn hình mà không biết trước và sau nó là gì | State lỗi và edge case chỉ lộ ra khi dev | Stakeholder cãi chi tiết màn hình khi chưa thống nhất cấu trúc của task
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Phần lớn vấn đề thiết kế nằm ở flow, không nằm ở màn hình.

  > Một user flow chỉ lo một user, một task và một điểm vào. Nó gồm màn hình, hành động và quyết định, tức là những gì user nhìn thấy. Các actor khác, việc hệ thống làm phía sau và bàn giao nội bộ thì để sang Process Map. Giữ phạm vi hẹp như vậy thì flow mới dễ đọc.

  > Nếu bỏ qua flow, chúng ta trả giá theo ba cách. Thiết kế màn hình mà không biết trước và sau nó là gì. State lỗi và edge case chỉ lộ ra khi dev. Còn stakeholder thì cãi chi tiết màn hình trong lúc chưa thống nhất cấu trúc của task.

- 🎨 Visual hint: theo deck (slide 23, id `flow-scope`).

---

### PROCESS · Cách vẽ một user flow
- Kicker: Phương pháp
- Title: Cách vẽ một *user flow*
- On-slide: 01 | Đặt khung | Đặt tên task cụ thể, không phải “checkout” | Vẽ pill Start và End trước | 02 | Vẽ flow | Happy path trước | Thêm nhánh lỗi và edge case | Ghi chú chỗ có friction | 03 | Kiểm tra | Mỗi diamond có hai mũi tên ra, đều có nhãn | Không để hình nào bị bỏ lẻ
- Ví dụ: bản nháp (đặt và xác nhận một slot, user đã dùng app trước đó)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Chúng ta vẽ theo ba nhóm việc, với sáu bước. Không phải “checkout”, mà là “đặt và xác nhận một slot, user đã dùng app trước đó”. Đặt tên task cụ thể để flow không quá rộng, rồi vẽ Start và End trước.

  > Tiếp theo là vẽ flow: happy path trước, rồi thêm nhánh lỗi và edge case. Bước nhánh lỗi là nơi lộ state còn thiếu, nên đi chậm ở đây. Sau đó ghi chú chỗ có ma sát, và ghi rõ nó tốn gì.

  > Cuối cùng là kiểm tra: mỗi diamond có hai mũi tên ra, đều có nhãn, và không có hình nào bị bỏ lẻ. Mỗi nhánh phải có đích, không để mũi tên treo.

- 🎨 Visual hint: theo deck (slide 24, id `flow-method`).

---

### NUMBERED · Năm hình của user flow
- Kicker: Cấu tạo
- Title: Năm hình\n*của user flow*
- On-slide: Dùng hình nhất quán thì cả team đọc được flow mà không cần giải thích. | Pill | Điểm bắt đầu và kết thúc, ví dụ “User mở app” | Rectangle | Một màn hình hoặc hành động của user, ví dụ “Xem danh sách slot” | Diamond | Điểm quyết định, ví dụ “Slot còn trống không?” | Arrow | Hướng đi của flow, gắn nhãn cho nhánh như Yes / No | Note | Ngữ cảnh không nhét vừa một hình, ví dụ “Friction: phải bấm 3 lần mới tới đây”
- Ví dụ: có (ví dụ trên từng hình: “User mở app”, “Slot còn trống không?”)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Chỉ năm hình là đủ để vẽ một user flow.

  > Pill là điểm bắt đầu và kết thúc. Rectangle là một màn hình hoặc hành động của user. Diamond là điểm quyết định, và có đúng hai mũi tên ra, đều có nhãn như Yes và No. Arrow là hướng đi của flow. Note là ngữ cảnh không nhét vừa một hình, ví dụ “Friction: phải bấm 3 lần mới tới đây”.

  > Dùng hình nhất quán thì cả team đọc được flow mà không cần giải thích. Nếu cần hình thứ sáu, đó thường là một bước của hệ thống, tức là chuyện của process map.

- 🎨 Visual hint: theo deck (slide 25, id `flow-shapes`).

---

### DIAGRAM · Đặt và xác nhận một slot
- Kicker: Ví dụ
- Title: Đặt và xác nhận một slot
- On-slide: Start | Chọn slot | Slot còn trống? | Thanh toán | Xem lại đặt chỗ | Thanh toán OK? | Đã xác nhận | End | YES | NO | YES | NO | Flow chỉ cho thấy những gì user thấy, nên không giải thích được vì sao hiện “pending”.
- Ví dụ: có (đặt và xác nhận một slot; màn hình hiện “pending”)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Ở bước cuối, màn hình xác nhận hiện “pending”, không phải “confirmed”. Tại sao lại là pending?

  > Flow đi từ trái sang phải, rồi xuống và quay ngược ở hàng hai. Hai chỗ đáng chú ý là diamond “Slot còn trống?” và nhánh lỗi thanh toán.

  > Trước khi sang Process Map, bạn thử đoán vì sao lại là pending. Gợi ý đáp án: đơn vượt hạn mức tự duyệt và đang chờ Ops team. Màn hình không có lỗi, quy trình phía sau mới là nguyên nhân.

  > Flow chỉ cho thấy những gì user thấy, nên không giải thích được vì sao hiện “pending”. Câu trả lời nằm ở phần Process Map.

- 🎨 Visual hint: SCHEMATIC · theo deck (slide 26, id `flow-example`).

---

### NUMBERED · Ba điều flow cho bạn thấy
- Kicker: Đọc flow
- Title: Ba điều flow\n*cho bạn thấy*
- On-slide: Task cốt lõi mà dài hơn 7 bước thì nhiều khả năng lỗi nằm ở IA, không phải ở thiết kế màn hình. | 01 | Điểm quyết định bắt user làm việc mà hệ thống có thể tự xử lý | 02 | Flow dài hơn mức cần thiết vì nội dung nằm sai chỗ trong IA | 03 | Thiếu state: empty, error, loading, success
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Task cốt lõi của bạn có bao nhiêu bước? Nếu nó dài hơn bảy bước thì nhiều khả năng lỗi nằm ở IA, không phải ở thiết kế màn hình.

  > Có ba điều cần tìm trong một flow. Một là quyết định mà user phải làm thay cho việc hệ thống có thể tự xử lý. Hai là flow dài hơn mức cần thiết vì nội dung nằm sai chỗ trong IA. Ba là thiếu state: empty, error, loading, success.

  > Câu hỏi cho bạn: Task cốt lõi của bạn có bao nhiêu bước, và bước nào thuộc một trong ba nhóm này?

- 🎨 Visual hint: theo deck (slide 27, id `flow-good`).

---

### COMPARE · Đánh giá từng bước bằng JTBD
- Kicker: JTBD → Flow
- Title: Đánh giá từng bước *bằng JTBD*
- On-slide: Với mỗi bước, hãy hỏi: bước này giúp user tiến gần job của họ, hay chỉ là friction do hệ thống tự tạo ra? | User cần xác nhận nhanh trước khi mất slot | Không đặt màn hình upsell trên đường đi chính | User lo lắng về những hành động không thể hoàn tác | Thêm bước review trước khi xác nhận cuối cùng | User muốn trông chuyên nghiệp khi chia sẻ sản phẩm của mình | Đặt “share” ngay lúc hoàn thành task, đừng giấu trong settings
- Ví dụ: bản nháp (job: biết đơn có tới kịp trước 7 giờ không)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Chúng ta dùng JTBD map từ buổi trước. Với mỗi bước, hãy hỏi: bước này giúp user tiến tới job của họ, hay chỉ là ma sát do hệ thống tự tạo?

  > Ví dụ job “Tôi muốn biết đơn có tới kịp trước 7 giờ không.” Hệ quả cho flow là hiển thị giờ dự kiến ở màn hình đầu tiên, không cần bấm vào từng đơn.

  > Trên slide có ba cặp. User cần xác nhận nhanh thì không đặt upsell ở đường chính. User lo việc không thể hoàn tác thì thêm bước review. User muốn trông chuyên nghiệp khi chia sẻ thì đưa “share” ra lúc hoàn thành. Mỗi cặp nhu cầu của user và hệ quả cho flow là một quyết định thiết kế.

  > Câu hỏi cho bạn: Job nào trong JTBD map của bạn, và hệ quả cho flow của nó là gì?

- 🎨 Visual hint: theo deck (slide 28, id `flow-jtbd`).

---

### MILESTONE · Discussion: Đơn đang chờ ai?
- Title: Đơn đang chờ ai?
- On-slide:
  - Sub: Kể một lần app báo “đang xử lý”. Theo bạn, lúc đó ai đang làm gì?
- Kiểu thảo luận: Kể chuyện
- Ví dụ: None.
- Câu hỏi hay gặp: None.
- Speaker notes:

  > User flow cho chúng ta thấy những gì user làm và thấy. Nhưng có những lúc user không làm gì được, chỉ chờ.

  > Kể một lần app báo “đang xử lý”. Theo bạn, lúc đó ai đang làm gì? Bạn không cần biết chắc, cứ đoán.

  > Câu trả lời hay gặp:

  > - Ngân hàng hoặc cổng thanh toán đang kiểm tra giao dịch.

  > - Một người trong team vận hành đang duyệt bằng tay.

  > - Hệ thống đang chờ bên thứ ba trả kết quả.

  > - Không biết, và app cũng không nói.

  > Hỏi tiếp: Lúc chờ như vậy, bạn muốn app nói cho bạn biết điều gì?

  > Những người và hệ thống bạn vừa đoán là thứ user flow không vẽ ra. Phần Process Map đưa họ lên sơ đồ.

- 🎨 Visual hint: Nền tím; line-art hai người trò chuyện · theo deck (slide 29, id `disc-flow`).

---

### SECTION DIVIDER · Process Map
- Num: 04
- Kicker: Process Map
- Title: Process Map
- Sub: Lùi ra xa để thấy ai làm gì phía sau màn hình
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Nếu cùng một task, ai khác ngoài user đang làm việc? Bạn thử kể ba đến bốn actor trước khi chúng ta sang slide tiếp theo.

  > Process map là cùng một task với user flow, nhưng thu nhỏ lại để nhìn toàn cảnh. Câu hỏi của cả phần này là: ai làm gì phía sau màn hình, và công việc chờ ở đâu?

- 🎨 Visual hint: theo deck (slide 30, id `divider-05`).

---

### NUMBERED · What is X · Process Map là gì?
- Kicker: Định nghĩa
- Title: Process Map\n*là gì?*
- On-slide:
  - What: Công việc chuyển qua lại giữa các actor, từ trigger đến kết quả, gồm cả phần user không thấy.
  - Why: Nhìn rõ handoff, phụ thuộc và bottleneck, và tìm bước user không hề cần.
  - When: Khi có hơn một actor, khi flow ổn nhưng user vẫn bị trễ, trước khi bàn giao cho engineering, hoặc để thống nhất ai chịu trách nhiệm bước nào.
- Ví dụ: bản nháp (đặt và xác nhận một slot: màn hình “pending”, đơn chờ ở lane Ops team)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Nhớ lại màn hình “pending” ở ví dụ đặt và xác nhận một slot. User flow chỉ cho thấy những gì user thấy, nên không cho biết đơn đang nằm ở đâu.

  > Process map là công việc chuyển qua lại giữa các actor, từ trigger đến kết quả, gồm cả phần user không thấy. Ở ví dụ đặt slot, đơn nằm chờ ở lane Ops team. User flow đi theo một người, còn process map cho thấy cả vận hành.

  > Mục tiêu là lộ ra handoff, phụ thuộc, nút thắt cổ chai, và tìm bước tồn tại vì cách tổ chức hoặc hệ thống được xây, không vì user cần.

  > Chúng ta dùng khi có nhiều actor, khi flow ổn mà user vẫn bị trễ hoặc bối rối, trước khi giao cho engineering, và để căn chỉnh design, engineering và ops. Process map không thay thế user flow, nó đặt flow vào bối cảnh.

  > Màn hình không sai. Quy trình mới sai.

- 🎨 Visual hint: theo deck (slide 31, id `pm-what`).

---

### COMPARE · Phạm vi của process map
- Kicker: Phạm vi
- Title: Phạm vi của *process map*
- On-slide: Trong phạm vi | Nhiều actor | Front-stage và back-stage | Từ đầu đến cuối, từ trigger đến kết quả | Ngoài phạm vi | Layout và chi tiết màn hình | Cảm xúc và quyết định của một user | Tóm lại | Cùng task | Cùng flow | Khung nhìn rộng hơn
- Ví dụ: có (ví dụ đặt slot ở Phần 4)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Ở ví dụ đặt slot, process map bàn về điều gì, và không bàn về điều gì?

  > Trong phạm vi: nhiều actor, front-stage và back-stage, và đi từ trigger đến kết quả.

  > Ngoài phạm vi: layout và chi tiết màn hình, cùng cảm xúc và quyết định của một user. Hai thứ này vẫn thuộc user flow, process map không thay thế chúng. Giữ phạm vi này giúp map dễ đọc: nếu map bắt đầu bàn về màn hình, bạn đang lẫn với flow.

  > Tóm lại, cùng task, cùng flow, chỉ là khung nhìn rộng hơn.

- 🎨 Visual hint: theo deck (slide 32, id `pm-scope`).

---

### PROCESS · Cách dựng một process map
- Kicker: Phương pháp
- Title: Cách dựng một\n*process map*
- On-slide: Mỗi mũi tên băng qua lane là một nguy cơ trễ. | 01 | Bắt đầu từ user flow | Các bước của nó trở thành lớp front-stage. | 02 | Liệt kê các actor | User, hệ thống, team nội bộ, bên thứ ba. Mỗi actor một swimlane. | 03 | Đặt mỗi bước vào lane của người sở hữu | Kể cả những bước user không bao giờ thấy. | 04 | Đánh dấu các handoff | Mỗi mũi tên băng qua một lane. Ghi rõ thứ được chuyển đi. | 05 | Tìm các bước chờ, lặp, mồ côi | Bất cứ chỗ nào công việc bị kẹt hoặc lặp vòng. | 06 | So với user flow | Bước nào user chỉ cảm nhận được dưới dạng độ trễ?
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Bắt đầu từ user flow bạn vừa vẽ: các bước của nó trở thành lớp front-stage. Sau đó chúng ta liệt kê các actor, mỗi actor một swimlane.

  > Bước ba là đặt mỗi bước vào lane của người sở hữu, kể cả những bước user không bao giờ thấy. Bước bốn là đánh dấu handoff: mỗi mũi tên băng qua lane, và ghi rõ thứ được chuyển đi.

  > Bước năm là tìm chỗ chờ, lặp, mồ côi. Bước sáu là so với user flow để thấy bước nào user chỉ cảm nhận như độ trễ. Đây là bước cho thấy giá trị của cả phương pháp.

  > Câu hỏi cho bạn: Bước nào trong flow của bạn mà user chỉ cảm nhận như độ trễ?

- 🎨 Visual hint: theo deck (slide 33, id `pm-build`).

---

### NUMBERED · Các hình của process map
- Kicker: Cấu tạo
- Title: Các hình\n*của process map*
- On-slide: Hai thứ mới so với user flow: hình bình hành và mũi tên handoff. | Swimlane | Mỗi lane một actor: User, System, Ops team, Payment provider | Rectangle | Một hành động của actor đó, ví dụ “Ops team review đặt chỗ” | Diamond | Điểm quyết định, ví dụ “Vượt hạn mức tự động duyệt?” | Parallelogram | Bước tự động của hệ thống: khóa slot, gửi email, kiểm tra thẻ | Handoff arrow | Công việc băng qua các lane, ví dụ System → Ops team: “cần duyệt”
- Ví dụ: có (Ops team review, vượt hạn mức tự động duyệt)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Hãy tự phân loại ba hành động: gửi email xác nhận, Ops review đơn, kiểm tra thẻ. Hành động nào là hình gì?

  > Swimlane là khung chứa mọi thứ, mỗi lane một actor. Rectangle là hành động của actor đó, còn Diamond là quyết định, ví dụ vượt hạn mức tự duyệt hay không.

  > Có hai thứ mới so với user flow. Hình bình hành là bước tự động của hệ thống, và handoff arrow là công việc băng qua các lane.

  > Đáp án: gửi email xác nhận và kiểm tra thẻ là hình bình hành. Ops review đơn là hình chữ nhật trong lane Ops.

- 🎨 Visual hint: theo deck (slide 34, id `pm-shapes`).

---

### DIAGRAM · Đặt và xác nhận một slot
- Kicker: Ví dụ · Cùng task
- Title: Đặt và xác nhận một slot
- On-slide: User | System | Payment provider | Ops team | Bấm Pay | Khoá slot | Kiểm tra thẻ | Vượt hạn mức | cần duyệt | Thấy “pending” | Ops review | Xác nhận | Email xác nhận | Màn hình “pending” khớp với bước chờ ở lane Ops team: đơn vượt hạn mức tự duyệt.
- Ví dụ: bản nháp (đặt và xác nhận một slot, bốn lane: User, System, Payment provider, Ops team; cùng task với slide 22)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Quay lại task “đặt và xác nhận một slot”. Ở user flow, user thấy màn hình hiện “pending” mà không biết vì sao. Process map của cùng task trả lời câu hỏi đó.

  > Có bốn lane: User, System, Payment provider và Ops team. User bấm Pay, System khoá slot, rồi Payment provider kiểm tra thẻ. Sau đó System thấy đơn vượt hạn mức tự duyệt, nên cùng lúc làm hai việc: hiện “pending” cho user và chuyển đơn sang Ops team để review. Handoff sang Ops team là chỗ đơn phải chờ.

  > Chỉ khi Ops team duyệt xong, System mới xác nhận và user mới nhận email xác nhận. Vì vậy cách sửa nằm ở quy trình, không nằm ở màn hình: nâng hạn mức tự duyệt, hoặc nói rõ cho user rằng đơn đang chờ duyệt và chờ trong bao lâu.

  > Câu hỏi cho bạn: Task của bạn có bước nào phải chờ một team khác duyệt, mà user chỉ thấy là “đang xử lý”?

- 🎨 Visual hint: SCHEMATIC · theo deck (slide 35, id `pm-example`).

---

### IMAGE · Process flow diagram
- Kicker: Thực tế
- Title: Process flow diagram
- On-slide: Nguồn: aha.io · Process flow diagram template
- Ví dụ: có (process flow diagram mẫu có swimlane, nguồn aha.io)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Đây là một process flow có swimlane. Trong sáu mươi giây, bạn thử tìm các điểm quyết định, rồi tìm chỗ đổi lane.

  > Mỗi lane là một actor, và mỗi mũi tên băng qua lane là một handoff. Sau sáu mươi giây, chúng ta cùng đếm: có bao nhiêu điểm quyết định, mũi tên nào băng qua lane, bước nào user không thấy. Nguồn là template của Aha!, nên đây là template tham khảo chứ không phải dự án của bạn.

  > Nhiều handoff thường nghĩa là nhiều độ trễ.

- 🎨 Visual hint: REAL · theo deck (slide 36, id `pm-real`).

---

### COMPARE · User Flow vs Process Map
- Kicker: So sánh
- Title: User Flow vs *Process Map*
- On-slide: User Flow | Process Map | Góc nhìn | Một user | Cả tổ chức | Câu hỏi | User trải qua những gì? | Ai làm gì, và công việc chờ ở đâu? | Hiển thị | Chỉ front-stage | Front-stage và back-stage | Hình dùng | Pill, Rectangle, Diamond, Arrow, Note | Thêm Swimlane, Parallelogram, Handoff arrow | Thứ tự | Vẽ trước | Vẽ sau, thu nhỏ khung
- Ví dụ: bản nháp (đặt và xác nhận một slot, cùng task với slide 22 và 30)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Chúng ta so sánh hai sơ đồ theo năm dòng. Về góc nhìn, user flow là một user, còn process map là cả tổ chức. Câu hỏi của user flow là user trải qua những gì, còn của process map là ai làm gì và công việc chờ ở đâu. User flow chỉ có front-stage, process map có cả front-stage và back-stage. Về hình, process map dùng thêm swimlane, parallelogram và handoff arrow. Về thứ tự, chúng ta vẽ flow trước, rồi vẽ map sau, thu nhỏ khung.

  > Thử lại với task “đặt và xác nhận một slot”. User flow chỉ có những gì user thấy: chọn slot, thanh toán, xác nhận. Flow này có vấn đề gì không? Thường bạn sẽ thấy nó ổn và rõ ràng.

  > Process map của cùng task có bốn lane: User, System, Payment provider và Ops team. Có hai handoff mà user không thấy: System sang Payment provider để kiểm tra thẻ, và System sang Ops team để review. Màn hình “pending” chỉ đứng yên khi đơn đang chờ Ops team, và user chỉ cảm nhận là app chậm. Cách sửa nằm ở quy trình, bằng cách nói rõ đơn đang chờ duyệt và chờ trong bao lâu, không phải làm đẹp màn hình.

  > Câu hỏi cho bạn: Task của bạn có actor nào mà user không bao giờ thấy, và khi nào bạn dừng ở user flow mà không cần process map?

- 🎨 Visual hint: theo deck (slide 37, id `flow-vs-pm`).

---

### MILESTONE · Discussion: Thử nhờ AI vẽ flow?
- Title: Thử nhờ AI vẽ flow?
- On-slide:
  - Sub: Bạn đã bao giờ thử nhờ AI vẽ một flow chưa? Nếu rồi thì kết quả ra sao?
- Kiểu thảo luận: So với thực tế
- Ví dụ: None.
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Chúng ta đã đi qua user flow và process map. Trước khi nói chuyện dùng AI, mình muốn nghe trải nghiệm của bạn.

  > Bạn đã bao giờ thử nhờ AI vẽ một flow chưa? Nếu rồi thì kết quả ra sao? Ai chưa thử thì nói bạn đoán nó sẽ ra sao.

  > Câu trả lời hay gặp:

  > - Ra rất nhanh và nhìn gọn gàng.

  > - Chung chung, không giống sản phẩm của mình.

  > - Thiếu nhánh lỗi và các trường hợp đặc biệt.

  > - Tự thêm bước hoặc màn hình không có thật.

  > - Dùng làm bản nháp được, nhưng phải sửa nhiều.

  > Hỏi tiếp: Bạn kiểm tra bằng cách nào để biết bước nào trong đó là thật?

  > Chúng ta sang phần AI cho flow, xem cần đưa gì vào và kiểm tra gì ở đầu ra.

- 🎨 Visual hint: Nền tím; line-art hai người trò chuyện · theo deck (slide 38, id `disc-ai`).

---

### SECTION DIVIDER · AI cho flow
- Num: 05
- Kicker: AI cho flow
- Title: AI cho flow
- Sub: Đầu vào bạn đưa cho AI, và đầu ra bạn kiểm tra trước khi vẽ.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Bạn đã vẽ được user flow và process map bằng tay. Giờ là cách dùng AI mà không để nó bịa ra sản phẩm.

  > Đây là một quy trình làm việc với file, không phải một prompt. Phần này nói về đầu vào bạn đưa cho AI và đầu ra bạn chỉnh trước khi vẽ.

- 🎨 Visual hint: theo deck (slide 39, id `divider-06`).

---

### STATEMENT · Sơ đồ càng đẹp, càng khó nghi ngờ
- Kicker: Vấn đề
- Title: Sơ đồ càng đẹp, *càng khó nghi ngờ*
- On-slide: Bạn hỏi AI | “Vẽ user flow cho việc đổi khung giờ giao.” | AI trả về | Một flow gọn sáu bước. Sản phẩm thật có bảy, vì còn bước xác nhận cut-off. | Cách sửa nằm ở đầu vào bạn đưa cho AI và đầu ra bạn kiểm tra trước khi vẽ.
- Ví dụ: bản nháp (AI vẽ flow đổi khung giờ giao có sáu bước, sản phẩm thật có bảy)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Hỏi AI “vẽ user flow cho việc đổi khung giờ giao” và nó trả về một flow gọn, hợp lý trong vài giây, với sáu bước. Sản phẩm thật có bảy bước, vì còn bước xác nhận cut-off. Nghĩa là sơ đồ đó không gắn với sản phẩm của bạn, và người xem không còn phân biệt được đâu là thật.

  > Sơ đồ càng đẹp thì càng khó nghi ngờ. Vậy làm sao bạn biết bước nào là thật?

  > Cách sửa nằm ở đầu vào bạn đưa cho AI và đầu ra bạn kiểm tra trước khi vẽ.

  > Câu hỏi cho bạn: Làm sao bạn biết bước nào trong một sơ đồ AI vẽ là thật?

- 🎨 Visual hint: theo deck (slide 40, id `ai-problem`).

---

### NUMBERED · Bạn nghĩ trước, AI đến sau
- Kicker: Thứ tự làm việc
- Title: Bạn nghĩ trước,\n*AI đến sau*
- On-slide: Nghiên cứu của Wharton (Nature Human Behaviour, 2025): nhóm brainstorm có AI cho tập ý hẹp hơn nhóm không có AI. | 01 | Bạn viết ý của mình trước | Cây, nhóm thẻ hoặc flow nháp. Rồi mới mở AI. | 02 | AI mở rộng và phản biện | Đổi đầu vào, hỏi “điều ngược lại là gì?”, thay vì xin thêm ý cùng loại. | 03 | Mọi thứ AI đưa ra là hypothesis | Chưa gắn được vào một dòng có nguồn thì chưa đưa vào map.
- Ví dụ: có (nghiên cứu Wharton, Nature Human Behaviour 2025)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Nhóm nghiên cứu ở Wharton (đăng trên Nature Human Behaviour năm 2025) làm năm thí nghiệm brainstorming với một công cụ AI chat. AI nâng mức sáng tạo của từng ý, nhưng nhóm dùng AI lại cho tập ý hẹp hơn nhóm không dùng. Ở một đề bài, ý của nhóm dùng AI trùng nhau tới 94%, còn nhóm không dùng AI thì không ý nào trùng. Đây chỉ là nhiệm vụ brainstorming đơn giản, nên chúng ta xem nó là một tín hiệu, chưa phải bằng chứng cho thiết kế sản phẩm thật.

  > Vì vậy bạn nên nghĩ trước: viết cây, nhóm thẻ hoặc flow của mình rồi mới mở AI. Nếu hỏi AI trước, câu trả lời của nó thành ý số một và bạn dễ bám theo.

  > Sau khi có ý của mình, AI làm tốt việc mở rộng và phản biện. Hãy đổi đầu vào, ví dụ đưa ràng buộc khác hoặc hỏi “điều ngược lại là gì?”, thay vì xin thêm các ý cùng loại.

  > Cuối cùng, mọi thứ AI đưa ra là hypothesis. Chưa gắn được vào một dòng có nguồn thì chúng ta chưa đưa vào map.

  > Câu hỏi cho bạn: Ở Phần 1 và 2, bạn đã hỏi AI trước hay nghĩ trước?

- 🎨 Visual hint: theo deck (slide 41, id `ai-order`).

---

### DIAGRAM · Bạn và AI thay phiên nhau
- Kicker: Quy trình
- Title: Bạn và AI *thay phiên nhau*
- On-slide: Bạn | AI | Files dự án | đã chốt | File md | (AI nháp) | File md | đã chỉnh | Diagram HTML | (agent) | File md là nguồn sự thật. Diagram chỉ là một cách nhìn vào file.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Đây là cách mình làm, gồm bốn bước. Bạn chỉ AI vào các file đã có: Solution Pool, Opportunities và các file liên quan đến solution đã chốt. AI tạo một file md cho process map.

  > Bạn chỉnh trực tiếp trên file md. Đây là bước quan trọng nhất. Sau đó một agent chuyên vẽ diagram biến file md đã chỉnh thành diagram HTML.

  > File md là nguồn sự thật. Diagram chỉ là một cách nhìn vào file.

- 🎨 Visual hint: SCHEMATIC · theo deck (slide 42, id `ai-process`).

---

### COMPARE · Đưa gì, nhận lại gì
- Kicker: Đầu vào và đầu ra
- Title: Đưa gì, *nhận lại gì*
- On-slide: Đầu vào · bạn chuẩn bị | Files dự án | Solution Pool, Opportunities | Solution đã chốt | Các file liên quan đến solution bạn đã chọn | Yêu cầu | Tạo một file md cho process map | Đầu ra · AI trả về | File md | Các bước theo lane, handoff và chỗ chưa biết | Bạn chỉnh | Sửa trực tiếp trên file md, không sửa trên diagram | Diagram HTML | Agent vẽ từ file md đã chỉnh
- Ví dụ: có (Solution Pool, Opportunities, Solution đã chốt)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Có hai việc cần làm rõ: đưa gì cho AI, và nhận lại gì.

  > Đầu vào là các file bạn đã có từ những buổi trước, không phải một mô tả một dòng: Solution Pool, Opportunities, và các file liên quan đến solution đã chọn. Yêu cầu chỉ có một: tạo file md cho process map.

  > Đầu ra đầu tiên là file md, chưa phải sơ đồ, gồm các bước theo lane, handoff và chỗ chưa biết. Bạn sửa trên file md, không sửa trên diagram. Diagram HTML chỉ được vẽ sau khi bạn chỉnh xong.

- 🎨 Visual hint: theo deck (slide 43, id `ai-io`).

---

### DIAGRAM · Mỗi dòng ghi lane và nguồn
- Kicker: Ví dụ file md
- Title: Mỗi dòng ghi *lane và nguồn*
- On-slide: ID | Lane | Label | Next | Nguồn | Status | S01 | Traveler | Mở app | S02 | Solution đã chốt | stated | S02 | Travel Buddy | Hiện tip ngay, không cần tài khoản | S03 | Solution đã chốt | stated | S03 | Traveler | Muốn lưu tip hoặc nhắn tin? | S04 / S05 | Opportunities | stated | S04 | Traveler | Trả lời ba câu hỏi, đặt kiểm soát vị trí | S06 | Opportunities | stated | S05 | Local | Viết tip | S06 | Solution Pool | stated | S06 | Travel Buddy | Kiểm duyệt tip trước khi hiện | ? | — | unknown | Dòng unknown giữ nguyên cho đến khi bạn tìm được câu trả lời.
- Ví dụ: bản nháp (file md của sản phẩm du lịch, dòng S06 là unknown)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Đây là dạng nội dung bạn nên thấy trong file md. Số liệu là minh họa, lấy theo một sản phẩm du lịch. Mỗi dòng ghi lane, bước tiếp theo và file nguồn.

  > Chúng ta đọc từ S01 đến S05: mỗi bước đều có nguồn từ Solution đã chốt, Opportunities hoặc Solution Pool, và trạng thái stated.

  > Dòng S06 là unknown: các file không nói ai kiểm duyệt tip. AI không được đoán, và đây là câu hỏi bạn mang đi hỏi team. Nếu một file md không có dòng unknown nào thì đó là dấu hiệu đáng ngờ. Dòng unknown giữ nguyên cho đến khi bạn tìm được câu trả lời, và bạn sửa ngay trên file md rồi mới cho agent vẽ.

- 🎨 Visual hint: SCHEMATIC · theo deck (slide 44, id `ai-md`).

---

### IMAGE · Từ file md sang diagram
- Kicker: Kết quả
- Title: Từ file md sang diagram
- On-slide: Ví dụ: process map của một sản phẩm du lịch, do agent vẽ từ file md.
- Ví dụ: có (process map sản phẩm du lịch do agent vẽ từ file md)
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Đây là diagram agent vẽ ra từ file md đã chỉnh, một đoạn Journal của sản phẩm du lịch.

  > Có bốn lane: Traveler, Travel Buddy, Local, Companion / Contact. Hình lục giác là điểm quyết định, nét đứt là nhánh phụ, và những ô viền cam là chỗ chúng ta muốn người xem nhìn vào trước.

  > Mọi bước trong diagram phải có một dòng trong file md. Nếu không có, đó là bước agent tự thêm.

- 🎨 Visual hint: REAL · theo deck (slide 45, id `ai-result`).

---

### DIAGRAM · Một nguồn, nhiều view
- Kicker: Cách nhìn
- Title: Một nguồn, *nhiều view*
- On-slide: Nguồn duy nhất | File md | Mỗi bước một hàng, có nguồn | User flow, cho prototype | Process map, cho process nằm sau màn hình | Đổi nội dung | Sửa một hàng trong file md rồi chạy lại. User flow và process map cùng đổi theo. | Đổi cách hiển thị | Yêu cầu agent đổi thứ tự lane, gộp hoặc tách giai đoạn, hoặc chuyển từ user flow sang process map. File md giữ nguyên. | Không sửa tay trên HTML: lần chạy sau sẽ mất thay đổi đó, và diagram không còn khớp file md.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Một nguồn, nhiều view. File md là nguồn dữ liệu duy nhất. User flow và process map là các cách nhìn do agent vẽ thành HTML từ file md. Chúng ta dùng cách này khi cùng một flow cần hiển thị theo nhiều cách, ví dụ user flow cho prototype và process map cho team phía sau.

  > Có hai kiểu thay đổi. Đổi nội dung là sửa một hàng trong file md rồi chạy lại, và cả hai view đổi theo. Đổi cách hiển thị là yêu cầu agent đổi thứ tự lane, gộp hoặc tách giai đoạn, hoặc chuyển từ user flow sang process map, còn file md giữ nguyên.

  > Quy tắc cho agent chỉ có một: không sửa HTML trực tiếp. Nếu sửa tay thì lần chạy sau sẽ mất thay đổi đó, và diagram không còn khớp file md. Muốn đổi, sửa file md trước rồi vẽ lại. Mỗi bước trên diagram phải có một hàng trong file md.

  > Câu hỏi cho bạn: Flow của bạn hiện có mấy nơi đang giữ cùng một dữ liệu?

- 🎨 Visual hint: SCHEMATIC · theo deck (slide 46, id `ai-views`).

---

### NUMBERED · Ba điểm dừng kiểm tra
- Kicker: Kiểm tra
- Title: Ba điểm dừng *kiểm tra*
- On-slide: A | Sau khi AI tạo file md | Mỗi dòng có ghi nguồn từ file dự án | Mọi dòng unknown còn hiển thị | Dòng không có nguồn chỉ là hypothesis | B | Sau khi bạn chỉnh | Người khác đọc file md có hiểu đúng flow | Lane và handoff đã đúng chưa | C | Sau khi vẽ | Diagram có đúng các bước trong file md | Không có bước nào agent tự thêm | AI không biết ràng buộc thật của hệ thống. Nó có thể đề xuất bỏ một bước mà hệ thống bắt buộc phải có. Hỏi người sở hữu trước.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Mỗi chỗ dừng là một câu hỏi có đáp án có hoặc không.

  > Chỗ A, sau khi AI tạo file md: mỗi dòng có ghi nguồn từ file dự án không, và dòng unknown còn hiển thị không? Dòng nào không có nguồn thì chỉ là hypothesis, câu trả lời không có ID là câu đoán, nên chúng ta chưa đưa vào map.

  > Chỗ B, sau khi bạn chỉnh: người khác đọc file md có hiểu đúng flow không, và lane cùng handoff đã hỏi đúng người chưa?

  > Chỗ C, sau khi vẽ: diagram có đúng các bước trong file md không?

  > AI không biết ràng buộc thật của hệ thống. Nó có thể đề xuất bỏ một bước mà hệ thống bắt buộc phải có, nên bạn hỏi người sở hữu trước.

- 🎨 Visual hint: theo deck (slide 47, id `ai-checks`).

---

### PRACTICE · User flow hoặc process map
- Kicker: Practice
- Title: *User flow hoặc process map*
- On-slide: User flow | Chọn một task cốt lõi của Solution | Vẽ từ điểm vào đến kết quả, có nhánh lỗi | Ghi chú chỗ có friction | Process map | Bắt đầu từ user flow của task đó | Mỗi actor một swimlane, đánh dấu handoff | Tìm bước user chỉ cảm nhận như độ trễ | Chọn một. Áp dụng vào Solution bạn đã chọn ở buổi trước, rồi mang kết quả sang buổi sau.
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Bài tập về nhà: bạn hoàn thành một user flow hoặc một process map cho Solution bạn đã chọn ở buổi trước. Chỉ cần một trong hai, và bạn chọn cái phù hợp với câu hỏi đang cần trả lời.

  > Nếu chọn user flow, bạn chọn một task cốt lõi, vẽ từ điểm vào đến kết quả, có nhánh lỗi, và ghi chú chỗ có friction.

  > Nếu chọn process map, bạn bắt đầu từ user flow của task đó, cho mỗi actor một swimlane, đánh dấu handoff, và tìm bước mà user chỉ cảm nhận như độ trễ.

  > Bạn có thể dùng AI theo quy trình ở Phần 5, và nhớ file md là nguồn chuẩn. Mang kết quả sang buổi sau.

- 🎨 Visual hint: TWO CARDS · theo deck (slide 48, id `homework`).

---

### END · Cấu trúc đúng giúp người dùng tìm được đường, trước khi họ nhìn thấy giao diện.
- Kicker: Takeaway
- Title: Cấu trúc đúng giúp người dùng tìm được đường,\n*trước khi họ nhìn thấy giao diện.*
- On-slide: Winnie Nguyen · nguyenphuctuongvan@gmail.com
- Ví dụ: Không cần.
- Câu hỏi hay gặp: None.
- Speaker notes:

  > Buổi Design làm việc trong cấu trúc chúng ta vừa làm hôm nay, nên bài tập về nhà là điều kiện đầu vào. Chúng ta thống nhất ngày chia sẻ kết quả.

  > Câu hỏi cho bạn: Bạn còn câu hỏi nào không? Cảm ơn bạn.

- 🎨 Visual hint: theo deck (slide 49, id `takeaway`).
