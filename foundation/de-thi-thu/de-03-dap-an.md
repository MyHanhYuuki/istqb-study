# Đáp án đề thi thử CTFL số 03

Bảng đáp án, bảng chấm theo chương và lời giải từng câu của [đề 03](de-03.md), giải thích dẫn mục syllabus CTFL v4.0.1.

- **Cách chấm**: mỗi câu 1 điểm; câu chọn hai (8, 31) phải đúng cả hai lựa chọn
- **Điểm đỗ**: 26/40; mục tiêu trước khi đăng ký thi là ≥ 32/40
- **Chương dưới 70 %**: đưa vào buổi ôn tiếp theo, ghi câu sai vào [sổ tay lỗi sai](../so-tay-loi-sai.md)
- **Ghi điểm**: bảng "Thi thử" trong [tiến độ](../tien-do.md)

## Bảng đáp án

| Câu | Đáp án | LO | K |
|---|---|---|---|
| 1 | b | FL-1.1.1 | K1 |
| 2 | c | FL-1.2.2 | K1 |
| 3 | a | FL-1.2.3 | K2 |
| 4 | d | FL-1.3.1 | K2 |
| 5 | b | FL-1.4.1 | K2 |
| 6 | c | FL-1.4.4 | K2 |
| 7 | a | FL-1.4.5 | K2 |
| 8 | a, c | FL-1.5.3 | K2 |
| 9 | d | FL-2.1.2 | K1 |
| 10 | c | FL-2.1.3 | K1 |
| 11 | a | FL-2.1.5 | K2 |
| 12 | d | FL-2.2.1 | K2 |
| 13 | b | FL-2.2.3 | K2 |
| 14 | c | FL-2.3.1 | K2 |
| 15 | a | FL-3.1.1 | K1 |
| 16 | c | FL-3.2.3 | K1 |
| 17 | d | FL-3.1.3 | K2 |
| 18 | c | FL-3.2.4 | K2 |
| 19 | a | FL-4.1.1 | K2 |
| 20 | d | FL-4.2.1 | K3 |
| 21 | b | FL-4.2.2 | K3 |
| 22 | c | FL-4.2.3 | K3 |
| 23 | b | FL-4.2.4 | K3 |
| 24 | d | FL-4.3.2 | K2 |
| 25 | b | FL-4.3.1 | K2 |
| 26 | a | FL-4.4.2 | K2 |
| 27 | c | FL-4.4.3 | K2 |
| 28 | d | FL-4.5.2 | K2 |
| 29 | a | FL-4.5.3 | K3 |
| 30 | d | FL-5.3.1 | K1 |
| 31 | b, d | FL-5.1.3 | K2 |
| 32 | b | FL-5.1.4 | K3 |
| 33 | a | FL-5.1.5 | K3 |
| 34 | c | FL-5.2.2 | K2 |
| 35 | d | FL-5.2.4 | K2 |
| 36 | a | FL-5.3.2 | K2 |
| 37 | b | FL-5.4.1 | K2 |
| 38 | d | FL-5.5.1 | K3 |
| 39 | b | FL-6.1.1 | K2 |
| 40 | a | FL-6.2.1 | K1 |

## Bảng chấm theo chương

| Chương | Câu | Số câu | K1 / K2 / K3 | Điểm của bạn | Ngưỡng 70 % |
|---|---|---|---|---|---|
| 1 Fundamentals of Testing | 1–8 | 8 | 2 / 6 / 0 | | 6 |
| 2 Testing Throughout the SDLC | 9–14 | 6 | 2 / 4 / 0 | | 5 |
| 3 Static Testing | 15–18 | 4 | 2 / 2 / 0 | | 3 |
| 4 Test Analysis and Design | 19–29 | 11 | 0 / 6 / 5 | | 8 |
| 5 Managing the Test Activities | 30–38 | 9 | 1 / 5 / 3 | | 7 |
| 6 Test Tools | 39–40 | 2 | 1 / 1 / 0 | | 2 |
| **Tổng** | 1–40 | **40** | 8 / 24 / 8 | | đỗ: 26 |

Câu K3 (bài tính, áp dụng): 20, 21, 22, 23, 29, 32, 33, 38. Sai từ 2 câu K3 trở lên thì làm lại dạng bài đó trước khi thi đề tiếp.

## Lời giải chương 1

### Câu 1

**Đáp án: b** · K1 · FL-1.1.1

Correct (b): deliberately entering unusual combinations to make the system fail and then reporting the defects is "causing failures and finding defects", a typical test objective (section 1.1.1).<br>
*Đúng (b): cố tình nhập tổ hợp bất thường để làm hệ thống chạy sai rồi báo defect là "causing failures and finding defects", một mục tiêu test điển hình (mục 1.1.1).*

a) wrong: building confidence is a real objective, but the activity here aims to make the system fail, not to build confidence.<br>
*a) sai: building confidence là mục tiêu có thật, nhưng hoạt động ở đây nhằm làm hệ thống fail, không nhằm tạo niềm tin.*

c) wrong: the scenario mentions no laws or regulations.<br>
*c) sai: tình huống không nhắc tới luật hay quy định.*

d) wrong: validation checks whether the test object meets the stakeholders' expectations, usually with real users; here the tester actively looks for failures.<br>
*d) sai: validation kiểm tra test object có đáp ứng mong đợi của stakeholder, thường với người dùng thật; ở đây tester chủ động tìm failure.*

Tip: for scenario questions on test objectives, find the main verb of the activity (make it fail, confirm with users, check against regulations, measure coverage) and match it to the corresponding objective.<br>
*Mẹo: câu mục tiêu test dạng tình huống: tìm động từ chính của hoạt động (làm fail, xác nhận với người dùng, đối chiếu quy định, đo coverage) rồi ghép với mục tiêu tương ứng.*

### Câu 2

**Đáp án: c** · K1 · FL-1.2.2

Correct (c): testing is a form of quality control (product-oriented, corrective); QA is process-oriented and preventive, focused on implementing and improving processes (section 1.2.2).<br>
*Đúng (c): testing là một dạng quality control (hướng sản phẩm, khắc phục); QA hướng quy trình, phòng ngừa, tập trung triển khai và cải tiến quy trình (mục 1.2.2).*

a) wrong: it swaps the two concepts, a classic trap.<br>
*a) sai: đảo ngược hai khái niệm, đây là bẫy kinh điển.*

b) wrong: the syllabus states clearly that testing and QA are not the same.<br>
*b) sai: syllabus nói rõ testing và QA không giống nhau.*

d) wrong: test results are used by both: testing uses them to fix defects, QA uses them as feedback on how well the processes perform.<br>
*d) sai: kết quả test được dùng cho cả hai: testing dùng để sửa defect, QA dùng làm phản hồi về chất lượng quy trình.*

### Câu 3

**Đáp án: a** · K2 · FL-1.2.3

Same question type as sample exam D, question 2.<br>
*Cùng dạng với đề mẫu D câu 2.*

Correct (a): the lack of domain knowledge is the situation that led to the product owner's error, i.e. the root cause; that error produced a defect in the requirement (section 1.2.3).<br>
*Đúng (a): thiếu kiến thức miền là hoàn cảnh dẫn tới error của product owner, tức root cause; error đó tạo ra defect trong requirement (mục 1.2.3).*

b) wrong: cold rooms are a failure (behavior observed during operation), not a defect.<br>
*b) sai: phòng lạnh là failure (hành vi quan sát được khi chạy), không phải defect.*

c) wrong: the developer implemented the requirement correctly, so there is no error at this step; the defect was already in the requirement.<br>
*c) sai: developer làm đúng requirement, không có error ở bước này; defect đã nằm sẵn trong requirement.*

d) wrong: a wrong requirement is a defect in a work product; a failure only occurs when the system runs.<br>
*d) sai: requirement sai là defect trong work product; failure chỉ xảy ra khi hệ thống chạy.*

Tip: the chain is root cause → error (a person) → defect (in a work product) → failure (during execution). Put each detail of the scenario into the right box.<br>
*Mẹo: chuỗi root cause → error (con người) → defect (trong work product) → failure (khi chạy). Gán từng chi tiết của tình huống vào đúng ô.*

### Câu 4

**Đáp án: d** · K2 · FL-1.3.1

Correct (d): testing every combination of inputs is not feasible (except in trivial cases); instead, test techniques, test case prioritization and risk-based testing are used to focus the effort (section 1.3.1, principle 2).<br>
*Đúng (d): test mọi tổ hợp input là không khả thi (trừ trường hợp rất đơn giản); thay vào đó dùng test technique, test case prioritization và risk-based testing để tập trung nỗ lực (mục 1.3.1, nguyên tắc 2).*

a) wrong: "early testing saves time and money" is about defects removed early not causing later defects in derived work products; it says nothing about the number of input combinations.<br>
*a) sai: "early testing saves time and money" nói về việc defect được loại bỏ sớm sẽ không gây thêm defect ở các work product dẫn xuất; không nói gì về số tổ hợp đầu vào.*

b) wrong: "context dependent" is about testing being done differently in different project contexts, not about the number of input combinations.<br>
*b) sai: "context dependent" nói về cách test khác nhau theo bối cảnh dự án, không về số tổ hợp input.*

c) wrong: the absence-of-defects fallacy says that a system with few defects may still not meet the users' needs.<br>
*c) sai: absence-of-defects fallacy nói hệ thống ít defect vẫn có thể không đáp ứng nhu cầu người dùng.*

Tip: "test every combination" + "select based on risk / techniques" signals exhaustive testing is impossible.<br>
*Mẹo: "test every combination" + "select based on risk / techniques" là dấu hiệu của exhaustive testing is impossible.*

### Câu 5

**Đáp án: b** · K2 · FL-1.4.1

Same question type as sample exam D, question 4.<br>
*Cùng dạng với đề mẫu D câu 4.*

Correct (b): 1B, 2C, 3A, 4D (section 1.4.1).<br>
*Đúng (b): 1B, 2C, 3A, 4D (mục 1.4.1).*

1 → B: defining test data requirements belongs to test design (design answers "how to test").<br>
*1 → B: định nghĩa test data requirements thuộc test design (design trả lời "how to test").*

2 → C: building and verifying the test environment belongs to test implementation.<br>
*2 → C: dựng và kiểm tra môi trường test thuộc test implementation.*

3 → A: evaluating the test basis to find defects and assess testability belongs to test analysis.<br>
*3 → A: đánh giá test basis để tìm defect và đánh giá testability thuộc test analysis.*

4 → D: shutting down the test environment to an agreed state belongs to test completion.<br>
*4 → D: tắt môi trường test về trạng thái đã thỏa thuận thuộc test completion.*

Trap: "test data requirements" (design) differ from "test data" (implementation).<br>
*Bẫy: "test data requirements" (design) khác "test data" (implementation).*

### Câu 6

**Đáp án: c** · K2 · FL-1.4.4

Correct (c): traceability helps to determine the impact of changes, i.e. which tests must be updated and re-run (section 1.4.4).<br>
*Đúng (c): traceability giúp xác định tác động của thay đổi, tức là test nào cần sửa và chạy lại (mục 1.4.4).*

a) wrong: traceability does not ensure that tests pass.<br>
*a) sai: traceability không bảo đảm test pass.*

b) wrong: evaluating individual performance is not a benefit of traceability.<br>
*b) sai: đánh giá năng suất cá nhân không phải lợi ích của traceability.*

d) wrong: traceability does not replace debugging.<br>
*d) sai: traceability không thay thế debugging.*

### Câu 7

**Đáp án: a** · K2 · FL-1.4.5

Correct (a): the testing role focuses on test analysis, design, implementation and execution (section 1.4.5).<br>
*Đúng (a): testing role tập trung vào test analysis, design, implementation, execution (mục 1.4.5).*

b, c, d wrong: coordinating the plan, writing the test completion report and test control all belong to the test management role (planning, monitoring & control, completion).<br>
*b, c, d sai: điều phối kế hoạch, viết test completion report, test control đều thuộc test management role (planning, monitoring & control, completion).*

### Câu 8

**Đáp án: a, c** · K2 · FL-1.5.3

Correct (a): the main benefit of independence is that testers recognize different kinds of failures because of different backgrounds, perspectives and biases (section 1.5.3).<br>
*Đúng (a): lợi ích chính của độc lập là tester nhận ra loại failure khác nhờ khác nền tảng, góc nhìn và bias (mục 1.5.3).*

Correct (c): a drawback: testers become isolated, collaboration and communication suffer, and testers are seen as a "bottleneck".<br>
*Đúng (c): nhược điểm: tester bị cô lập, thiếu hợp tác, giao tiếp kém, bị xem là "nút cổ chai".*

b) wrong: on the contrary, developers may lose their sense of responsibility for quality.<br>
*b) sai: ngược lại, developer có thể mất ý thức trách nhiệm về chất lượng.*

d) wrong: independence does not directly reduce the number of defects that developers introduce.<br>
*d) sai: độc lập không trực tiếp làm giảm số defect developer tạo ra.*

e) wrong: independent testers still need domain knowledge (section 1.5.1); independence does not replace understanding.<br>
*e) sai: tester độc lập vẫn cần kiến thức miền (mục 1.5.1); độc lập không thay thế sự am hiểu.*

## Lời giải chương 2

### Câu 9

**Đáp án: d** · K1 · FL-2.1.2

Correct (d): test analysis and design for a test level begin during the corresponding development phase; this is good practice for every SDLC, so both teams apply it (section 2.1.2).<br>
*Đúng (d): test analysis và design cho một test level bắt đầu trong giai đoạn phát triển tương ứng; đây là thực hành tốt cho mọi SDLC, nên cả hai nhóm đều áp dụng (mục 2.1.2).*

a) wrong: dynamic testing needs executable software; approved requirements are not enough.<br>
*a) sai: dynamic testing cần có phần mềm chạy được; requirement được duyệt chưa đủ.*

b) wrong: each test level has its own specific test objectives and its own test basis (section 2.2.1).<br>
*b) sai: mỗi test level có mục tiêu kiểm thử riêng và test basis riêng (mục 2.2.1).*

c) wrong: testers should take part in reviews as soon as drafts are available, not wait for a baseline.<br>
*c) sai: tester nên tham gia review ngay khi có bản nháp, không đợi baseline.*

### Câu 10

**Đáp án: c** · K1 · FL-2.1.3

Correct (c): all three approaches define tests before the code is written, so they all apply the early testing principle and follow a shift-left approach (section 2.1.3).<br>
*Đúng (c): cả ba cách tiếp cận đều định nghĩa test trước khi viết code, nên đều áp dụng nguyên tắc early testing và theo hướng shift left (mục 2.1.3).*

a) wrong: Given/When/Then is characteristic of BDD; TDD writes tests at code level, not in this format.<br>
*a) sai: Given/When/Then là đặc trưng của BDD; TDD viết test ở mức code, không theo định dạng này.*

b) wrong: deriving tests from acceptance criteria is characteristic of ATDD; TDD does not do this.<br>
*b) sai: lấy test từ acceptance criteria là đặc trưng của ATDD; TDD không làm vậy.*

d) wrong: ATDD and BDD involve business representatives and testers, not only developers at the component test level (that is TDD).<br>
*d) sai: ATDD và BDD có sự tham gia của business representative và tester, không chỉ developer ở component test level (đó là TDD).*

Tip: what TDD, ATDD and BDD share is "tests before code" (early testing, shift left), and the tests can be kept as automated tests for future changes.<br>
*Mẹo: điểm chung của TDD, ATDD, BDD là "test trước code" (early testing, shift left), có thể giữ lại làm test tự động cho các lần sửa đổi sau.*

### Câu 11

**Đáp án: a** · K2 · FL-2.1.5

Correct (a): running static analysis on the source code before dynamic testing (or in an automated pipeline) is a shift-left example from the syllabus (section 2.1.5).<br>
*Đúng (a): chạy static analysis trên source code trước dynamic testing (hoặc trong pipeline tự động) là ví dụ shift left trong syllabus (mục 2.1.5).*

b) wrong: testing in production after deployment moves testing later (often called shift right), not shift left.<br>
*b) sai: test trên production sau deploy là đẩy test về phía sau (thường gọi shift right), không phải shift left.*

c) wrong: waiting for a stable UI before writing tests means doing it later.<br>
*c) sai: chờ UI ổn định mới viết test là làm muộn hơn.*

d) wrong: extending acceptance testing compensates for the consequences; it does not move testing earlier.<br>
*d) sai: kéo dài acceptance testing là bù hậu quả, không đưa test sớm lên.*

### Câu 12

**Đáp án: d** · K2 · FL-2.2.1

Correct (d): component integration testing focuses on the interfaces and interactions between components of the same system (section 2.2.1); plate recognition passing data to the barrier controller involves two internal components.<br>
*Đúng (d): component integration testing tập trung vào giao tiếp và tương tác giữa các component trong cùng hệ thống (mục 2.2.1); nhận dạng biển số truyền dữ liệu cho bộ điều khiển barie là hai component nội bộ.*

a) wrong: the interaction with another company's card processor is an interface with an external system, which belongs to system integration testing.<br>
*a) sai: tương tác với bộ xử lý thẻ của công ty khác là interface với hệ thống ngoài, thuộc system integration testing.*

b) wrong: the fee calculation of one module is component testing (or system testing if checked through the whole system).<br>
*b) sai: tính phí của một module là component testing (hoặc system testing nếu kiểm qua toàn hệ thống).*

c) wrong: checking against contract terms is contractual acceptance testing.<br>
*c) sai: kiểm tra theo điều khoản hợp đồng là contractual acceptance testing.*

Tip: "between components" → component integration; "external systems / services" → system integration.<br>
*Mẹo: "between components" → component integration; "external systems / services" → system integration.*

### Câu 13

**Đáp án: b** · K2 · FL-2.2.3

Correct (b): the syllabus recommends an impact analysis first to determine the scope of regression testing; impact analysis shows which parts of the software could be affected, here season tickets and group fares that share the pricing function (section 2.2.3).<br>
*Đúng (b): syllabus khuyên làm impact analysis trước để biết phạm vi regression testing; impact analysis cho thấy phần nào của phần mềm có thể bị ảnh hưởng, ở đây là vé tháng và giá vé nhóm dùng chung hàm tính giá (mục 2.2.3).*

a) wrong: confirmation testing is always needed after a defect fix, regardless of the regression results.<br>
*a) sai: confirmation testing luôn cần sau khi sửa defect, không phụ thuộc kết quả regression.*

c) wrong: the syllabus recommends that confirmation testing is done by the person who ran the original test (section 1.1.2), not the developer who fixed it.<br>
*c) sai: syllabus khuyên confirmation testing do chính người chạy test ban đầu thực hiện (mục 1.1.2), không phải developer sửa lỗi.*

d) wrong: confirmation testing (re-running the test that failed because of the defect) is still required; automated regression does not replace confirming the fix.<br>
*d) sai: confirmation testing (chạy lại test đã fail vì defect) vẫn bắt buộc; regression tự động không thay thế việc xác nhận bản sửa.*

Tip: confirmation = "is it fixed?"; regression = "did the fix break anything else?", with the scope set by impact analysis.<br>
*Mẹo: confirmation = "đã sửa được chưa"; regression = "sửa xong có làm hỏng chỗ khác không", phạm vi xác định bằng impact analysis.*

### Câu 14

**Đáp án: c** · K2 · FL-2.3.1

Correct (c): retirement of the system is a trigger for maintenance testing, which requires testing data archiving and restoring it when needed (section 2.3.1).<br>
*Đúng (c): ngừng sử dụng hệ thống (retirement) là trigger của maintenance testing, cần test việc lưu trữ dữ liệu và khôi phục khi cần (mục 2.3.1).*

a) wrong: new development from scratch is not maintenance.<br>
*a) sai: phát triển mới từ đầu không phải maintenance.*

b) wrong: the system is not yet in operation; this is testing during development.<br>
*b) sai: hệ thống chưa vận hành, đây là test trong phát triển.*

d) wrong: an effort estimate is not a trigger.<br>
*d) sai: ước lượng effort không phải trigger.*

Tip: three groups of triggers: modification (fixes, enhancements, hot fixes), upgrade / migration of the operational environment, retirement.<br>
*Mẹo: ba nhóm trigger: modification (sửa, nâng cấp, hot fix), upgrade / migration môi trường vận hành, retirement.*

## Lời giải chương 3

### Câu 15

**Đáp án: a** · K1 · FL-3.1.1

Correct (a): any work product that can be read and understood can be static tested: requirements, code, test plans, test cases, backlog items, test charters, contracts, models and so on (section 3.1.1).<br>
*Đúng (a): mọi work product đọc và hiểu được đều có thể static test: requirement, code, test plan, test case, backlog item, test charter, hợp đồng, model… (mục 3.1.1).*

b) wrong: it is not limited to formal notations; natural-language documents (requirements, contracts) can also be reviewed.<br>
*b) sai: không giới hạn ở ký hiệu hình thức; tài liệu ngôn ngữ tự nhiên (requirement, hợp đồng) cũng review được.*

c) wrong: no baseline is needed; reviewing drafts as early as possible is better.<br>
*c) sai: không cần baseline, review bản nháp càng sớm càng tốt.*

d) wrong: testware (test plans, test cases, test charters) can also be reviewed.<br>
*d) sai: testware (test plan, test case, test charter) cũng review được.*

### Câu 16

**Đáp án: c** · K1 · FL-3.2.3

Correct (c): the scribe (recorder) collates anomalies and records review information such as decisions and new anomalies found during the meeting (section 3.2.3).<br>
*Đúng (c): scribe (recorder) thu thập anomaly và ghi thông tin review như quyết định, anomaly mới phát hiện trong buổi họp (mục 3.2.3).*

a) wrong: the moderator ensures the meeting runs effectively (facilitation, time management, a safe environment).<br>
*a) sai: moderator bảo đảm buổi họp hiệu quả (điều phối, quản lý thời gian, môi trường an toàn).*

b) wrong: the review leader takes overall responsibility and decides who is involved and when and where the review takes place.<br>
*b) sai: review leader chịu trách nhiệm chung, quyết định ai tham gia, tổ chức khi nào, ở đâu.*

d) wrong: the manager decides what is reviewed and provides resources.<br>
*d) sai: manager quyết định review cái gì và cấp nguồn lực.*

### Câu 17

**Đáp án: d** · K2 · FL-3.1.3

Correct (d): static testing finds defects directly in work products; dynamic testing causes failures, and the related defects are identified through later analysis (section 3.1.3).<br>
*Đúng (d): static testing tìm defect trực tiếp trong work product; dynamic testing gây ra failure, rồi defect liên quan mới được xác định qua phân tích sau đó (mục 3.1.3).*

a) wrong: static testing can also be applied to non-executable work products.<br>
*a) sai: static testing áp dụng được cả cho work product không chạy được.*

b) wrong: static testing is the good way to find defects on code paths that are rarely executed or hard to reach with dynamic testing.<br>
*b) sai: static testing mới là cách tốt để tìm defect trên đường chạy hiếm khi được thực thi hoặc khó chạm tới bằng dynamic testing.*

c) wrong: dynamic testing needs running software; for non-executable work products such as requirements, only static testing applies.<br>
*c) sai: dynamic testing cần chạy phần mềm; work product không chạy được như requirement chỉ static testing áp dụng được.*

Tip: static → defects directly, no execution needed; dynamic → failures first, defects later.<br>
*Mẹo: static → defect trực tiếp, không cần chạy; dynamic → failure trước, defect sau.*

### Câu 18

**Đáp án: c** · K2 · FL-3.2.4

Correct (c): a technical review is performed by technically qualified reviewers, led by a moderator, with the objectives of reaching consensus and making decisions on technical problems (section 3.2.4).<br>
*Đúng (c): technical review do reviewer có chuyên môn kỹ thuật thực hiện, moderator dẫn dắt, mục tiêu đạt đồng thuận và ra quyết định về vấn đề kỹ thuật (mục 3.2.4).*

a) wrong: an informal review has no defined process and no trained moderator.<br>
*a) sai: informal review không có quy trình định nghĩa, không có moderator được đào tạo.*

b) wrong: a walkthrough is led by the author.<br>
*b) sai: walkthrough do tác giả dẫn dắt.*

d) wrong: the main objective of an inspection is to find as many anomalies as possible, following the full process and collecting metrics.<br>
*d) sai: inspection mục tiêu chính là tìm tối đa anomaly, theo quy trình đầy đủ và thu thập metric.*

## Lời giải chương 4

### Câu 19

**Đáp án: a** · K2 · FL-4.1.1

Correct (a): white-box testing is based on the internal structure; because the test cases depend on how the software is designed, they can only be created after the design or implementation exists (section 4.1).<br>
*Đúng (a): white-box dựa trên cấu trúc bên trong; vì test case phụ thuộc cách phần mềm được thiết kế, chúng chỉ tạo được sau khi có design hoặc implementation (mục 4.1).*

b) wrong: being based on specified behavior and staying usable when the code changes but the behavior does not is a characteristic of black-box testing.<br>
*b) sai: dựa trên hành vi đặc tả, vẫn dùng được khi code đổi mà hành vi không đổi là đặc điểm của black-box.*

c) wrong: relying on the tester's knowledge of likely defects is experience-based testing.<br>
*c) sai: dựa vào kiến thức của tester về defect có thể xảy ra là experience-based.*

d) wrong: white-box testing can be applied at every test level (section 2.2.2); the structure can be an architecture or a work flow, not only source code.<br>
*d) sai: white-box testing áp dụng được ở mọi test level (mục 2.2.2), cấu trúc có thể là kiến trúc, work flow, không chỉ source code.*

### Câu 20

**Đáp án: d** · K3 · FL-4.2.1

Same question type as sample exam D, question 20.<br>
*Cùng dạng với đề mẫu D câu 20.*

Partitions: P1 0, P2 1–4, P3 5–9, P4 10–40, P5 41–99 (error message). There are 5 partitions (section 4.2.1).<br>
*Phân vùng: P1 0, P2 1–4, P3 5–9, P4 10–40, P5 41–99 (báo lỗi). Có 5 phân vùng (mục 4.2.1).*

Already covered: 7 → P3, 0 → P1. P2, P4 and P5 are missing.<br>
*Đã có: 7 → P3, 0 → P1. Còn thiếu P2, P4, P5.*

Correct (d): 3 → P2, 10 → P4, 41 → P5, all 5/5.<br>
*Đúng (d): 3 → P2, 10 → P4, 41 → P5, đủ 5/5.*

a) wrong: 4 → P2, 9 → P3, 41 → P5; P4 is missing.<br>
*a) sai: 4 → P2, 9 → P3, 41 → P5; thiếu P4.*

b) wrong: 2 → P2, 15 → P4; P5 is missing.<br>
*b) sai: 2 → P2, 15 → P4; thiếu P5.*

c) wrong: 1 → P2, 12 → P4, 40 → P4; P5 is missing.<br>
*c) sai: 1 → P2, 12 → P4, 40 → P4; thiếu P5.*

Trap: partition P1 with a single value (0) is still a full partition.<br>
*Bẫy: phân vùng P1 chỉ có một giá trị (0) vẫn là một phân vùng đầy đủ.*

Tip: draw the partitions on a number line, mark the covered ones, and pick any one value in each missing partition. Distractors often use boundary values that land in the wrong partition.<br>
*Mẹo: ghi phân vùng lên trục số, đánh dấu phân vùng đã phủ, chỉ cần một giá trị bất kỳ trong mỗi phân vùng còn thiếu. Đáp án nhiễu hay dùng giá trị biên nhưng rơi nhầm phân vùng.*

### Câu 21

**Đáp án: b** · K3 · FL-4.2.2

```mermaid
flowchart LR
    A["Too low: ... 15.0, 15.5"] --- B["Accepted: 16.0 ... 28.0"] --- C["Too high: 28.5, 29.0 ..."]
```

Diagram labels: Too low; Accepted; Too high.<br>
*Nhãn trong sơ đồ: Too low = quá thấp; Accepted = được chấp nhận; Too high = quá cao.*

Boundary values: the maximum of the low partition 15.5; the minimum and maximum of the valid partition 16.0 and 28.0; the minimum of the high partition 28.5. The input step is 0.5, so "neighbors" are 0.5 apart.<br>
*Giá trị biên: max của phân vùng thấp 15.5; min và max của phân vùng hợp lệ 16.0, 28.0; min của phân vùng cao 28.5. Bước nhập 0.5 nên "hàng xóm" cách 0.5.*

2-value BVA: each boundary plus its closest neighbor in the adjacent partition, which merges to 15.5, 16.0, 28.0, 28.5 (section 4.2.2).<br>
*2-value BVA: mỗi biên + hàng xóm gần nhất ở phân vùng kề, gộp lại là 15.5, 16.0, 28.0, 28.5 (mục 4.2.2).*

Correct (b): all 4 coverage items, the fewest values.<br>
*Đúng (b): đủ 4 coverage item, ít nhất.*

a) wrong: 15.5 and 28.5 are missing, only 50%.<br>
*a) sai: thiếu 15.5 và 28.5, chỉ đạt 50 %.*

c) wrong: it uses a step of 1.0; 15.0 and 29.0 are not boundary values, and 15.5 and 28.5 are missing.<br>
*c) sai: dùng bước 1.0; 15.0 và 29.0 không phải biên, thiếu 15.5 và 28.5.*

d) wrong: it reaches 100% but has 6 values (adding 16.5 and 27.5 from 3-value BVA), so it is not minimal.<br>
*d) sai: đạt 100 % nhưng có 6 giá trị (thêm 16.5, 27.5 của 3-value), không phải tối thiểu.*

### Câu 22

**Đáp án: c** · K3 · FL-4.2.3

Same question type as sample exam D, question 22.<br>
*Cùng dạng với đề mẫu D câu 22.*

Covered: TC1 → R1 (member, weekday); TC2 → R3 (non-member, group ≥ 3). R2 and R4 are missing.<br>
*Đã phủ: TC1 → R1 (thành viên, ngày thường); TC2 → R3 (không phải thành viên, nhóm ≥ 3). Còn thiếu R2 và R4.*

Correct (c): TC3 member + weekend → R2 (C3 is "–", the group of 3 does not matter); TC4 non-member + alone → R4 (C2 is "–").<br>
*Đúng (c): TC3 thành viên + cuối tuần → R2 (C3 là "–", nhóm 3 người không ảnh hưởng); TC4 không phải thành viên + đi một mình → R4 (C2 là "–").*

a) wrong: TC3 → R1 (already covered), R2 is missing.<br>
*a) sai: TC3 → R1 (đã có), thiếu R2.*

b) wrong: TC4 → R3 (already covered), R4 is missing.<br>
*b) sai: TC4 → R3 (đã có), thiếu R4.*

d) wrong: both tests fall into R4, R2 is missing.<br>
*d) sai: cả hai test đều rơi vào R4, thiếu R2.*

Tip: for a "–" cell any value will do; only compare the conditions that have T / F.<br>
*Mẹo: với ô "–", giá trị nào cũng được; chỉ cần đối chiếu các điều kiện có T / F.*

### Câu 23

**Đáp án: b** · K3 · FL-4.2.4

Same question type as sample exam D, question 23.<br>
*Cùng dạng với đề mẫu D câu 23.*

Valid transitions: T1 Idle → Parked (CarArrives), T2 Parked → Paid (Pay), T3 Parked → Paid (PayLostTicketFee), T4 Paid → Parked (GraceExpired), T5 Paid → Idle (ExitScan). 5 in total.<br>
*Valid transition: T1 Idle → Parked (CarArrives), T2 Parked → Paid (Pay), T3 Parked → Paid (PayLostTicketFee), T4 Paid → Parked (GraceExpired), T5 Paid → Idle (ExitScan). Tổng 5.*

TC1 covers T1, T2, T5. T3 and T4 are missing.<br>
*TC1 phủ: T1, T2, T5. Còn thiếu T3, T4.*

Correct (b): T1, T2, T4, T3, T5, adding T3 and T4.<br>
*Đúng (b): T1, T2, T4, T3, T5, phủ thêm T3 và T4.*

a) wrong: no GraceExpired, T4 is missing.<br>
*a) sai: không có GraceExpired, thiếu T4.*

c) wrong: no PayLostTicketFee, T3 is missing.<br>
*c) sai: không có PayLostTicketFee, thiếu T3.*

d) wrong: no GraceExpired, T4 is missing.<br>
*d) sai: không có GraceExpired, thiếu T4.*

Tip: two arrows that both connect Parked → Paid are two different transitions because the events differ.<br>
*Mẹo: hai mũi tên cùng nối Parked → Paid là hai transition khác nhau vì khác event.*

### Câu 24

**Đáp án: d** · K2 · FL-4.3.2

Correct (d): 100% branch coverage guarantees 100% statement coverage, but not vice versa (section 4.3.2).<br>
*Đúng (d): 100 % branch coverage bảo đảm 100 % statement coverage, ngược lại thì không (mục 4.3.2).*

a) wrong: only the reverse is true; an `if` without `else` can reach 100% statement coverage without running the false branch.<br>
*a) sai: chiều ngược lại mới đúng; `if` không có `else` có thể đạt 100 % statement mà chưa chạy nhánh false.*

b) wrong: branch coverage = branches exercised / total branches.<br>
*b) sai: branch coverage = số branch đã chạy / tổng số branch.*

c) wrong: coverage does not guarantee finding all defects; some defects only show up with specific data.<br>
*c) sai: coverage không bảo đảm tìm hết defect; một số defect chỉ lộ với dữ liệu cụ thể.*

### Câu 25

**Đáp án: b** · K2 · FL-4.3.1

Statements that must run: line 4 (when currentTemp < targetTemp − 0.5) and line 7 (when currentTemp > targetTemp + 0.5).<br>
*Statement cần chạy: dòng 4 (khi currentTemp < targetTemp − 0.5) và dòng 7 (khi currentTemp > targetTemp + 0.5).*

Correct (b): the two conditions exclude each other, so one test cannot run both line 4 and line 7; at least 2 tests are needed (for example 18/21 and 24/21) (section 4.3.1).<br>
*Đúng (b): hai điều kiện loại trừ nhau, một test không thể chạy cả dòng 4 và dòng 7, nên cần ít nhất 2 test (ví dụ 18/21 và 24/21) (mục 4.3.1).*

a) wrong: 1 test can run only one of the two lines.<br>
*a) sai: 1 test chỉ chạy được một trong hai dòng.*

c, d wrong: 3 or 4 tests are more than needed; 4 is the number of T/F combinations of the two decisions, not a requirement of statement coverage.<br>
*c, d sai: 3 hoặc 4 test là thừa; 4 là số tổ hợp T/F của hai quyết định, không phải yêu cầu của statement coverage.*

### Câu 26

**Đáp án: a** · K2 · FL-4.4.2

Correct (a): exploratory testing is useful when specifications are few or inadequate, or when there is significant time pressure (section 4.4.2).<br>
*Đúng (a): exploratory testing hữu ích khi spec ít hoặc không đầy đủ, hay khi áp lực thời gian lớn (mục 4.4.2).*

b) wrong: a requirement for evidence with predefined test cases suits scripted testing.<br>
*b) sai: yêu cầu bằng chứng test case định trước phù hợp với test có kịch bản.*

c) wrong: nightly automated regression needs scripted, repeatable tests.<br>
*c) sai: regression tự động hằng đêm cần test có kịch bản, lặp lại được.*

d) wrong: when identical repetition is required, exploratory testing does not fit.<br>
*d) sai: cần lặp lại giống hệt thì exploratory không phù hợp.*

### Câu 27

**Đáp án: c** · K2 · FL-4.4.3

Correct (c): in the absence of detailed test cases, a checklist provides guidelines and a degree of consistency; high-level checklists lead to variability in testing, possibly greater coverage but less repeatability (section 4.4.3).<br>
*Đúng (c): khi không có test case chi tiết, checklist cho hướng dẫn và một mức nhất quán; checklist mức cao dẫn tới biến thiên khi test, có thể phủ rộng hơn nhưng kém lặp lại (mục 4.4.3).*

a) wrong: a high-level checklist does not prescribe specific steps, so the two testers will test differently; repeatability is lower.<br>
*a) sai: checklist mức cao không quy định bước cụ thể, nên hai tester sẽ test khác nhau; repeatability thấp hơn.*

b) wrong: checklists can support many test types, both functional and non-functional (for example usability).<br>
*b) sai: checklist hỗ trợ được nhiều test type, cả functional và non-functional (ví dụ usability).*

d) wrong: on the contrary, a checklist may become less effective over time because developers learn to avoid the listed errors; it needs regular updates.<br>
*d) sai: ngược lại, checklist có thể kém hiệu quả dần vì developer học cách tránh các lỗi đã liệt kê; cần cập nhật định kỳ.*

Tip: high-level checklist → "greater coverage, less repeatability".<br>
*Mẹo: high-level checklist → "greater coverage, less repeatability".*

### Câu 28

**Đáp án: d** · K2 · FL-4.5.2

Correct (d): scenario-oriented acceptance criteria use the Given/When/Then format as in BDD (section 4.5.2).<br>
*Đúng (d): scenario-oriented acceptance criteria dùng định dạng Given/When/Then như trong BDD (mục 4.5.2).*

a) wrong: a list of rules to verify (bullet point verification list) is rule-oriented.<br>
*a) sai: danh sách các quy tắc cần kiểm (bullet point verification list) là rule-oriented.*

b) wrong: this is a user story, not an acceptance criterion.<br>
*b) sai: đây là user story, không phải acceptance criterion.*

c) wrong: this is a test case.<br>
*c) sai: đây là test case.*

### Câu 29

**Đáp án: a** · K3 · FL-4.5.3

Correct (a): 60 minutes is a valid step (AC1); the total of 2 + 1 = 3 hours ≤ 4 hours (AC2); the charge is 2 × 1.50 + 0.30 = 3.30 EUR (AC3) (section 4.5.3).<br>
*Đúng (a): 60 phút là mức hợp lệ (AC1); tổng 2 + 1 = 3 giờ ≤ 4 giờ (AC2); phí = 2 × 1.50 + 0.30 = 3.30 EUR (AC3) (mục 4.5.3).*

b) wrong: the charge 3 × 1.50 + 0.30 = 4.80 is calculated correctly, but the total 3 + 1.5 = 4.5 hours exceeds 4 hours (AC2), so it must be rejected.<br>
*b) sai: phí 3 × 1.50 + 0.30 = 4.80 tính đúng, nhưng tổng 3 + 1.5 = 4.5 giờ vượt 4 giờ (AC2), phải bị từ chối.*

c) wrong: 45 minutes is not a valid extension step (AC1), so it must be rejected.<br>
*c) sai: 45 phút không phải mức gia hạn hợp lệ (AC1), phải bị từ chối.*

d) wrong: it forgets the service fee; the correct charge is 1.50 + 0.30 = 1.80 EUR (AC3).<br>
*d) sai: quên phí dịch vụ; đúng phải là 1.50 + 0.30 = 1.80 EUR (AC3).*

Tip: in ATDD questions, check every option against every AC; an option with a correct charge can still be wrong because it violates another condition.<br>
*Mẹo: với câu ATDD, kiểm từng lựa chọn với từng AC; lựa chọn tính tiền đúng vẫn có thể sai vì vi phạm một điều kiện khác.*

## Lời giải chương 5

### Câu 30

**Đáp án: d** · K1 · FL-5.3.1

Correct (d): mean time to failure is a product quality metric, in the same group as availability and response time (section 5.3.1).<br>
*Đúng (d): mean time to failure là product quality metric, cùng nhóm với availability, response time (mục 5.3.1).*

a) wrong: the number of tests run / not run is a test progress metric.<br>
*a) sai: số test đã chạy / chưa chạy là test progress metric.*

b) wrong: defect detection percentage is a defect metric.<br>
*b) sai: defect detection percentage là defect metric.*

c) wrong: the effort spent on testing is a project progress metric.<br>
*c) sai: effort dành cho test là project progress metric.*

Tip: product quality metrics measure the product itself in operation; the other groups measure the test activities or the defects.<br>
*Mẹo: product quality metric đo bản thân sản phẩm khi vận hành; các nhóm còn lại đo hoạt động test hoặc defect.*

### Câu 31

**Đáp án: b, d** · K2 · FL-5.1.3

Correct (b): all planned tests executed and a coverage level reached are completion / thoroughness criteria, i.e. exit criteria (section 5.1.3).<br>
*Đúng (b): đã chạy hết test theo kế hoạch và đạt mức coverage là completion / thoroughness criteria, tức exit criteria (mục 5.1.3).*

Correct (d): the number of unresolved defects is a thoroughness measure, part of the exit criteria.<br>
*Đúng (d): số defect chưa xử lý là thước đo thoroughness, thuộc exit criteria.*

a) wrong: an available environment is an entry criterion (resources).<br>
*a) sai: môi trường sẵn sàng là entry criteria (nguồn lực).*

c) wrong: passed smoke tests are an entry criterion (initial quality of the test object).<br>
*c) sai: smoke test pass là entry criteria (chất lượng ban đầu của test object).*

e) wrong: trained testers are a resource, part of the entry criteria.<br>
*e) sai: tester được đào tạo là nguồn lực, thuộc entry criteria.*

### Câu 32

**Đáp án: b** · K3 · FL-5.1.4

Same question type as sample exam D, question 31.<br>
*Cùng dạng với đề mẫu D câu 31.*

Formula (section 5.1.4): E = (a + 4m + b) / 6; SD = (b − a) / 6.<br>
*Công thức (mục 5.1.4): E = (a + 4m + b) / 6; SD = (b − a) / 6.*

Calculation: E = (8 + 4 × 14 + 26) / 6 = 90 / 6 = 15; SD = (26 − 8) / 6 = 3.<br>
*Tính: E = (8 + 4 × 14 + 26) / 6 = 90 / 6 = 15; SD = (26 − 8) / 6 = 3.*

Correct (b): 15 ± 3 person-days.<br>
*Đúng (b): 15 ± 3 person-days.*

a) wrong: 16 is the plain average (8 + 14 + 26) / 3.<br>
*a) sai: 16 là trung bình cộng thường (8 + 14 + 26) / 3.*

c) wrong: 14 is only the most likely value.<br>
*c) sai: 14 chỉ là giá trị most likely.*

d) wrong: 6 is (b − a) / 3, the wrong denominator.<br>
*d) sai: 6 là (b − a) / 3, chia sai mẫu số.*

### Câu 33

**Đáp án: a** · K3 · FL-5.1.5

Rule (section 5.1.5): execute by priority, but if a high-priority test depends on a lower-priority test, the test it depends on must run first.<br>
*Quy tắc (mục 5.1.5): chạy theo priority, nhưng test priority cao phụ thuộc test priority thấp thì test bị phụ thuộc phải chạy trước.*

Reasoning: TC2 (priority 1) needs TC1 and TC5 to run first; between them, TC1 (3) ranks above TC5 (5), so TC1 goes first. After TC2 come TC3 (2) and then TC4 (4).<br>
*Lập luận: TC2 (priority 1) cần TC1 và TC5 chạy trước; giữa hai test này, TC1 (3) cao hơn TC5 (5) nên TC1 trước. Sau TC2 là TC3 (2) rồi TC4 (4).*

Correct (a): TC1, TC5, TC2, TC3, TC4.<br>
*Đúng (a): TC1, TC5, TC2, TC3, TC4.*

b) wrong: TC2 runs before TC1 and TC5, violating the dependencies.<br>
*b) sai: chạy TC2 trước khi có TC1, TC5, vi phạm phụ thuộc.*

c) wrong: the dependencies are respected, but TC5 (priority 5) comes before TC1 (priority 3).<br>
*c) sai: đúng phụ thuộc nhưng TC5 (priority 5) đứng trước TC1 (priority 3).*

d) wrong: TC2 runs before TC5, violating a dependency.<br>
*d) sai: TC2 chạy trước TC5, vi phạm phụ thuộc.*

### Câu 34

**Đáp án: c** · K2 · FL-5.2.2

Same question type as sample exam D, question 35.<br>
*Cùng dạng với đề mẫu D câu 35.*

Correct (c): 2 (wrong unit displayed) and 4 (slow response time) are risks to product quality, i.e. product risks (section 5.2.2).<br>
*Đúng (c): 2 (hiển thị sai đơn vị) và 4 (thời gian phản hồi chậm) là rủi ro về chất lượng sản phẩm, tức product risk (mục 5.2.2).*

1, 3 and 5 are project risks: late supplier delivery (supplier), lack of skills (people), budget cut (organizational).<br>
*1, 3, 5 là project risk: nhà cung cấp giao trễ (supplier), thiếu kỹ năng (people), cắt ngân sách (organizational).*

a) wrong: it includes 5 (a project risk).<br>
*a) sai: lẫn 5 (project risk).*

b, d wrong: they contain only project risks.<br>
*b, d sai: chỉ gồm project risk.*

Tip: ask "does this risk affect the product in use, or the management and execution of the project?".<br>
*Mẹo: hỏi "rủi ro này ảnh hưởng đến sản phẩm khi dùng, hay đến việc quản lý và thực hiện dự án?".*

### Câu 35

**Đáp án: d** · K2 · FL-5.2.4

Correct (d): the response options for product risks are risk mitigation by testing, risk acceptance, risk transfer and contingency plan (section 5.2.4):<br>
*Đúng (d): các phương án phản ứng với product risk gồm risk mitigation by testing, risk acceptance, risk transfer và contingency plan (mục 5.2.4):*

- 1: applying a suitable test technique (decision table testing) is mitigation by testing;<br>
  *1: áp dụng test technique phù hợp (decision table testing) là mitigation by testing;*
- 2: buying insurance moves the financial consequences to another party, which is risk transfer;<br>
  *2: mua bảo hiểm chuyển hậu quả tài chính cho bên khác là risk transfer;*
- 3: preparing a manual calculation procedure in case failures occur is a contingency plan;<br>
  *3: chuẩn bị quy trình tính tay phòng khi failure xảy ra là contingency plan;*
- 4: knowing the risk and doing nothing is risk acceptance.<br>
  *4: biết rủi ro mà không làm gì là risk acceptance.*

a) wrong: it swaps 2 and 3; insurance is not a plan for when an incident happens but a transfer of the risk.<br>
*a) sai: đổi chỗ 2 và 3; bảo hiểm không phải kế hoạch dự phòng khi có sự cố mà là chuyển rủi ro.*

b) wrong: the manual procedure does not reduce likelihood or impact through testing; it is only used once a failure has occurred.<br>
*b) sai: quy trình tính tay không giảm likelihood hay impact qua testing, nó chỉ dùng khi failure đã xảy ra.*

c) wrong: buying insurance is an action, not acceptance; doing nothing is acceptance, not transfer.<br>
*c) sai: mua bảo hiểm là hành động, không phải chấp nhận rủi ro; không làm gì là acceptance, không phải transfer.*

Tip: "before it happens, through testing" → mitigation; "move it to another party" → transfer; "what to do once it happens" → contingency; "do nothing" → acceptance.<br>
*Mẹo: "trước khi xảy ra, bằng test" → mitigation; "chuyển cho bên khác" → transfer; "khi đã xảy ra thì làm gì" → contingency; "không làm gì" → acceptance.*

### Câu 36

**Đáp án: a** · K2 · FL-5.3.2

Correct (a): a test progress report includes the test period, progress, impediments and workarounds, test metrics, new or changed risks within the period, and the testing planned for the next period (section 5.3.2).<br>
*Đúng (a): test progress report gồm giai đoạn test, tiến độ, impediment và workaround, test metric, rủi ro mới hoặc thay đổi trong giai đoạn, việc test dự kiến cho giai đoạn sau (mục 5.3.2).*

b) wrong: lessons learned belong to the test completion report.<br>
*b) sai: lessons learned thuộc test completion report.*

c) wrong: the steps to reproduce each defect belong in the defect report, not in the test report.<br>
*c) sai: các bước tái hiện từng defect nằm trong defect report, không trong báo cáo test.*

d) wrong: the final evaluation of product quality against the original test plan belongs to the test completion report.<br>
*d) sai: đánh giá cuối cùng chất lượng sản phẩm so với test plan ban đầu thuộc test completion report.*

### Câu 37

**Đáp án: b** · K2 · FL-5.4.1

Correct (b): configuration management identifies and version-controls the configuration items (test object, testware, environment), so that test results can be linked to the exact versions and traceability is maintained (section 5.4.1).<br>
*Đúng (b): configuration management định danh, quản lý phiên bản các configuration item (test object, testware, môi trường) để kết quả test liên kết được với đúng phiên bản và giữ được traceability (mục 5.4.1).*

a) wrong: prioritizing by risk is risk-based prioritization (section 5.1.5).<br>
*a) sai: ưu tiên theo rủi ro là risk-based prioritization (mục 5.1.5).*

c) wrong: assigning defects is defect management.<br>
*c) sai: phân công defect là quản lý defect.*

d) wrong: estimating from historical data is estimation (section 5.1.4).<br>
*d) sai: ước lượng theo dữ liệu lịch sử là estimation (mục 5.1.4).*

### Câu 38

**Đáp án: d** · K3 · FL-5.5.1

Same question type as sample exam D, question 38.<br>
*Cùng dạng với đề mẫu D câu 38.*

Correct (d): the report lacks logs, screenshots / video and an important environmental condition (the network connection). The syllabus asks for a failure description sufficient to reproduce it, with logs, screenshots and recordings (section 5.5).<br>
*Đúng (d): báo cáo thiếu log, ảnh / video và điều kiện môi trường quan trọng (kết nối mạng). Syllabus yêu cầu mô tả failure đủ để tái hiện, kèm log, ảnh chụp, bản ghi (mục 5.5).*

a) wrong: an emotional title does not help reproduction.<br>
*a) sai: tiêu đề cảm tính không giúp tái hiện.*

b) wrong: references to the test case and requirement are useful for traceability but do not help to reproduce this failure.<br>
*b) sai: tham chiếu test case và requirement hữu ích cho truy vết nhưng không giúp tái hiện failure lần này.*

c) wrong: "Re-opened" is used when a closed defect's failure reappears after confirmation testing; changing the status provides no information.<br>
*c) sai: "Re-opened" dùng khi defect đã đóng mà failure xuất hiện lại sau confirmation test; đổi status không cung cấp thông tin.*

Tip: for "help the developer reproduce" questions, choose the option that adds technical facts (logs, environment, data, exact steps).<br>
*Mẹo: câu "giúp developer tái hiện" thì chọn lựa chọn bổ sung dữ kiện kỹ thuật (log, môi trường, dữ liệu, bước chính xác).*

## Lời giải chương 6

### Câu 39

**Đáp án: b** · K2 · FL-6.1.1

Correct (b): virtual machines and containerization tools belong to the group "tools supporting scalability and deployment standardization" (section 6.1).<br>
*Đúng (b): máy ảo và công cụ container thuộc nhóm "tools supporting scalability and deployment standardization" (mục 6.1).*

a) wrong: test execution and coverage tools run automated tests and measure coverage.<br>
*a) sai: test execution and coverage tools chạy test tự động và đo coverage.*

c) wrong: management tools manage the SDLC, requirements, tests, defects and configuration.<br>
*c) sai: management tools quản lý SDLC, requirement, test, defect, cấu hình.*

d) wrong: non-functional testing tools support non-functional testing that is hard to do manually (for example load testing).<br>
*d) sai: non-functional testing tools hỗ trợ test phi chức năng khó làm thủ công (ví dụ load test).*

### Câu 40

**Đáp án: a** · K1 · FL-6.2.1

Correct (a): saving time by reducing repetitive manual work (running regression tests, re-entering the same test data, comparing results) is a benefit of automation (section 6.2).<br>
*Đúng (a): tiết kiệm thời gian nhờ giảm việc thủ công lặp lại (chạy regression test, nhập lại cùng test data, so sánh kết quả) là lợi ích của automation (mục 6.2).*

b) wrong: a tool only checks what the script checks; over-reliance on the tool while ignoring human critical thinking is a risk, not a benefit.<br>
*b) sai: tool chỉ kiểm những gì script kiểm; tin tool quá mức, bỏ qua tư duy phản biện của con người là một rủi ro, không phải lợi ích.*

c) wrong: dependency on the tool vendor is a risk; there is no guarantee of long-term support.<br>
*c) sai: phụ thuộc nhà cung cấp tool là rủi ro, không có bảo đảm hỗ trợ lâu dài.*

d) wrong: misjudging the time and cost to introduce a tool is a risk; in practice it usually costs more than expected.<br>
*d) sai: ước lượng sai thời gian, chi phí đưa tool vào là rủi ro; thực tế thường tốn hơn dự kiến.*
