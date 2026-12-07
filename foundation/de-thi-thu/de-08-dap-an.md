# Đáp án đề thi thử CTFL số 08

Bảng đáp án, bảng chấm theo chương và lời giải từng câu của [đề 08](de-08.md), giải thích dẫn mục syllabus CTFL v4.0.1.

- **Cách chấm**: mỗi câu 1 điểm; câu chọn hai (5, 15) phải đúng cả hai lựa chọn
- **Điểm đỗ**: 26/40; mục tiêu trước khi đăng ký thi là ≥ 32/40
- **Chương dưới 70 %**: đưa vào buổi ôn tiếp theo, ghi câu sai vào [sổ tay lỗi sai](../so-tay-loi-sai.md)
- **Ghi điểm**: bảng "Thi thử" trong [tiến độ](../tien-do.md)

## Bảng đáp án

| Câu | Đáp án | LO | K |
|---|---|---|---|
| 1 | c | FL-1.1.1 | K1 |
| 2 | a | FL-1.5.2 | K1 |
| 3 | d | FL-1.2.3 | K2 |
| 4 | a | FL-1.2.1 | K2 |
| 5 | b, d | FL-1.4.1 | K2 |
| 6 | c | FL-1.4.4 | K2 |
| 7 | d | FL-1.4.5 | K2 |
| 8 | a | FL-1.5.3 | K2 |
| 9 | d | FL-2.1.2 | K1 |
| 10 | c | FL-2.1.3 | K1 |
| 11 | a | FL-2.1.4 | K2 |
| 12 | d | FL-2.1.5 | K2 |
| 13 | b | FL-2.2.1 | K2 |
| 14 | b | FL-2.2.3 | K2 |
| 15 | a, c | FL-3.1.1 | K1 |
| 16 | c | FL-3.2.3 | K1 |
| 17 | a | FL-3.1.3 | K2 |
| 18 | d | FL-3.2.4 | K2 |
| 19 | c | FL-4.1.1 | K2 |
| 20 | b | FL-4.2.1 | K3 |
| 21 | b | FL-4.2.2 | K3 |
| 22 | c | FL-4.2.3 | K3 |
| 23 | b | FL-4.2.4 | K3 |
| 24 | b | FL-4.3.1 | K2 |
| 25 | d | FL-4.3.2 | K2 |
| 26 | a | FL-4.4.2 | K2 |
| 27 | c | FL-4.4.3 | K2 |
| 28 | b | FL-4.5.2 | K2 |
| 29 | d | FL-4.5.3 | K3 |
| 30 | a | FL-5.1.6 | K1 |
| 31 | c | FL-5.1.3 | K2 |
| 32 | c | FL-5.2.2 | K2 |
| 33 | d | FL-5.2.4 | K2 |
| 34 | a | FL-5.3.2 | K2 |
| 35 | c | FL-5.1.7 | K2 |
| 36 | b | FL-5.1.4 | K3 |
| 37 | d | FL-5.1.5 | K3 |
| 38 | b | FL-5.5.1 | K3 |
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

Câu K3 (bài tính, áp dụng): 20, 21, 22, 23, 29, 36, 37, 38. Sai từ 2 câu K3 trở lên thì làm lại dạng bài đó trước khi thi đề tiếp.

## Lời giải chương 1

**Câu 1: c**

- **Đúng (c)**: thêm test cho tới khi mọi state và transition của mô hình được chạy qua là "ensuring required coverage of a test object" (mục 1.1.1).
- **a sai**: building confidence là mục tiêu chung; tình huống nêu rõ tiêu chí phủ mô hình.
- **b sai**: evaluating work products là review requirement, design…; ở đây là chạy test trên hệ thống.
- **d sai**: tình huống không nhắc tới hợp đồng hay luật.

**Câu 2: a**

- **Đúng (a)**: trong whole team approach, tester làm việc với developer để thống nhất test strategy và quyết định cách tự động hóa test (mục 1.5.2).
- **b sai**: mọi người cùng chịu trách nhiệm về chất lượng.
- **c sai**: whole team approach đề cao làm việc chung không gian để giao tiếp; tách chỗ ngồi đi ngược lại.
- **d sai**: tester tham gia từ sớm, không đợi code lên production.

**Câu 3: d**

- **Đúng (d)** (mục 1.2.3):
  - **1 → root cause**: lý do nền tảng (lập kế hoạch quá tải gây áp lực thời gian) dẫn tới error;
  - **2 → error**: hành động sai của con người (đọc nhầm quy tắc);
  - **3 → defect**: chỗ sai nằm trong work product (code so sánh "> 30");
  - **4 → failure**: hành vi sai quan sát được khi chạy (không báo động ở đúng 30 giây).
- **a sai**: đảo root cause và error; root cause là hoàn cảnh dẫn tới error, không phải hành động sai.
- **b sai**: đảo error và defect.
- **c sai**: đảo defect và failure.
- **Mẹo**: hỏi "ở đâu?": trong đầu người (error), trong work product (defect), khi chạy (failure), lý do sâu xa (root cause).

**Câu 4: a**

- **Đúng (a)**: testing có thể được yêu cầu để đáp ứng yêu cầu hợp đồng, pháp lý hoặc tuân thủ tiêu chuẩn quản lý (mục 1.2.1); ở đây cơ quan quản lý đòi bằng chứng test trước khi cấp phép.
- **b sai**: đại diện gián tiếp cho người dùng là khi tester mang góc nhìn người dùng vào dự án.
- **c sai**: phát hiện defect rồi debugging là đóng góp có thật nhưng không phải điểm chính của tình huống.
- **d sai**: số liệu cho quyết định release là đóng góp khác; điểm mấu chốt ở đây là yêu cầu bắt buộc của cơ quan quản lý.

**Câu 5: b, d**

- **Đúng (b)**: xác định coverage item để định hướng input của test case thuộc test design (mục 1.4.1).
- **Đúng (d)**: thiết kế môi trường test và xác định hạ tầng, công cụ cần thiết cũng thuộc test design.
- **a sai**: phân tích test basis (quy tắc chấm điểm) để tìm defect và đánh giá testability thuộc test analysis.
- **c sai**: dựng và kiểm tra môi trường test (máy chủ test) thuộc test implementation.
- **e sai**: tạo test data (hồ sơ giáo viên, học sinh) thuộc test implementation; design chỉ xác định test data requirements.
- **Bẫy**: "designing" môi trường (design) khác "setting up" môi trường (implementation).

**Câu 6: c**

- **Đúng (c)**: traceability chính xác hỗ trợ đánh giá coverage; coverage criteria có thể đóng vai trò KPI cho thấy test objective đạt tới đâu (mục 1.4.4). Liên kết acceptance criterion với test case cho biết tiêu chí nào chưa có test.
- **a sai**: xác định tác động của thay đổi là lợi ích có thật, nhưng tình huống không có thay đổi nào.
- **b sai**: traceability không bảo đảm test pass.
- **d sai**: hỗ trợ audit là lợi ích có thật, nhưng tình huống nói về việc chứng minh độ phủ acceptance criteria trước release, không có cơ quan bên ngoài.

**Câu 7: d**

- **Đúng (d)**: test management role tập trung vào test planning, test monitoring và test control, test completion (mục 1.4.5).
  - **2**: viết test completion report thuộc test completion;
  - **4**: điều chỉnh lịch test khi môi trường giao trễ là test control.
- **1, 3 thuộc testing role**: thiết kế test case (test design), viết script tự động (test implementation).
- **a, b, c sai**: đều lẫn 1 hoặc 3.
- **Mẹo**: một người có thể đảm nhận cả hai vai trò cùng lúc; phân loại theo việc, không theo chức danh.

**Câu 8: a**

- **Đúng (a)**: ngoài việc nhận ra loại failure khác nhờ khác nền tảng và bias, tester độc lập có thể kiểm chứng, chất vấn hoặc bác bỏ giả định mà stakeholder đặt ra khi đặc tả và cài đặt hệ thống (mục 1.5.3).
- **b sai**: độc lập không thay thế sự am hiểu; tester vẫn cần kiến thức miền.
- **c sai**: ngược lại, một nhược điểm của độc lập là developer có thể mất ý thức trách nhiệm về chất lượng, không cẩn thận hơn.
- **d sai**: ngược lại, tester độc lập có thể bị cô lập, giao tiếp với đội phát triển kém đi.

## Lời giải chương 2

**Câu 9: d**

- **Đúng (d)**: mỗi test level có test objective riêng và khác nhau, để test đủ toàn diện mà không trùng lặp (mục 2.1.2); đội đặt cùng mục tiêu cho mọi level là vi phạm thực hành này.
- **a, b, c sai**: đều là good testing practice, nhưng tình huống không cho thấy đội vi phạm chúng.

**Câu 10: c**

- **Đúng (c)** (mục 2.1.3):
  - **1 → ATDD**: lấy test từ acceptance criteria trong quá trình thiết kế hệ thống;
  - **2 → BDD**: mô tả hành vi bằng ngôn ngữ tự nhiên Given/When/Then, tự động chuyển thành test chạy được;
  - **3 → TDD**: dẫn dắt việc viết code bằng test case thay cho thiết kế chi tiết.
- **a, b, d sai**: hoán đổi ít nhất hai cách tiếp cận.

**Câu 11: a**

- **Đúng (a)**: một lợi ích của DevOps với testing là các quy trình tự động như CI/CD giúp dựng môi trường test ổn định (mục 2.1.4); môi trường do script tạo cho mọi build thay cho máy chủ cài tay mỗi nơi một kiểu.
- **b sai**: dù DevOps có nhiều test tự động, manual testing, nhất là từ góc nhìn người dùng, vẫn cần.
- **c sai**: pipeline và công cụ CI/CD phải được xây dựng và bảo trì; đó là thách thức của DevOps.
- **d sai**: DevOps làm tăng khả năng quan sát các đặc tính phi chức năng, không đẩy non-functional testing ra sau release.
- **Mẹo**: thách thức của DevOps là pipeline, công cụ CI/CD và chi phí tự động hóa; các lợi ích là phản hồi nhanh, shift left, môi trường ổn định, giảm test thủ công lặp lại, giảm rủi ro regression.

**Câu 12: d**

- **Đúng (d)**: shift left có thể tốn thêm đào tạo, effort, chi phí ở giai đoạn đầu nhưng được kỳ vọng tiết kiệm effort, chi phí về sau; stakeholder cần được thuyết phục và đồng thuận (mục 2.1.5).
- **a sai**: syllabus nói rõ shift left có thể làm tăng chi phí ban đầu.
- **b sai**: shift left không có nghĩa là bỏ qua testing ở giai đoạn sau.
- **c sai**: review spec của tester và test phi chức năng từ component level đều là hoạt động test.

**Câu 13: b**

- **Đúng (b)**: acceptance testing tập trung vào validation và chứng minh sẵn sàng triển khai, lý tưởng do người dùng dự kiến thực hiện; beta testing (người dùng thật dùng ở môi trường của họ trước khi phát hành rộng) là một hình thức của acceptance testing (mục 2.2.1). Khách hàng cho biết app có đáp ứng nhu cầu không, tức là validation.
- **a sai**: system testing kiểm hành vi tổng thể so với đặc tả, thường do đội test độc lập làm trong môi trường test.
- **c sai**: system integration testing kiểm interface với hệ thống, dịch vụ bên ngoài; tình huống không nhắm tới interface.
- **d sai**: component integration testing kiểm interface giữa các component.
- **Bẫy**: "môi trường thật, ngoài đội dự án" không làm nó thành integration testing; người thực hiện và mục tiêu (người dùng, đáp ứng nhu cầu) quyết định test level.

**Câu 14: b**

- **Đúng (b)**: confirmation testing gồm chạy lại test đã fail vì defect (1) và có thể thêm test mới để phủ các thay đổi cần cho việc sửa (2) (mục 2.2.3).
- **3, 4 là regression testing**: kiểm thay đổi không gây hậu quả xấu ở phần khác của hệ thống (3) hay ở hệ thống kết nối (4).
- **a sai**: bỏ sót test mới cho thay đổi phục vụ việc sửa.
- **c sai**: 3 là regression.
- **d sai**: chỉ gồm regression.

## Lời giải chương 3

**Câu 15: a, c**

- **Đúng (a)**: source code có cú pháp hình thức, phù hợp static analysis (mục 3.1.1).
- **Đúng (c)**: script SQL định nghĩa schema là code có cú pháp hình thức, có tool để kiểm.
- **b sai**: ảnh chụp bản vẽ tay không có cấu trúc để tool phân tích; con người vẫn có thể review.
- **d sai**: bản ghi âm không có cấu trúc để tool kiểm.
- **e sai**: video thao tác của người dùng không có cấu trúc hình thức để tool phân tích.
- **Mẹo**: review: mọi thứ đọc và hiểu được; static analysis: work product có cấu trúc hình thức (thường là code hoặc model) và có tool phù hợp.

**Câu 16: c**

- **Đúng (c)**: reviewer thực hiện review; reviewer có thể là người trong dự án, chuyên gia nghiệp vụ (subject matter expert) hoặc bất kỳ stakeholder nào (mục 3.2.3).
- **a sai**: moderator bảo đảm buổi họp hiệu quả: hòa giải, quản lý thời gian, môi trường an toàn.
- **b sai**: review leader chịu trách nhiệm chung, quyết định ai tham gia, tổ chức khi nào và ở đâu.
- **d sai**: scribe thu thập anomaly và ghi thông tin review.
- **Bẫy**: người ngoài dự án vẫn có thể là reviewer.

**Câu 17: a**

- **Đúng (a)**: mâu thuẫn giữa hai tài liệu requirement (hạn mức 1 000 so với 500 EUR) là requirement defect, loại static testing tìm dễ và rẻ hơn (mục 3.1.3).
- **b sai**: lỗi chập chờn khi máy chủ ngân hàng phản hồi chậm chỉ lộ ra khi chạy hệ thống thật cùng các điều kiện thời gian.
- **c sai**: lỗi hiển thị trên một mẫu máy tính bảng cần chạy ứng dụng trên thiết bị đó.
- **d sai**: chênh lệch số dư là failure quan sát khi chạy; dynamic testing phát hiện trực tiếp, rồi mới phân tích tìm defect.

**Câu 18: d**

- **Đúng (d)**: informal review không theo quy trình định nghĩa, không yêu cầu đầu ra tài liệu chính thức; mục tiêu chính là phát hiện anomaly (mục 3.2.4).
- **a sai**: walkthrough do tác giả dẫn dắt, nhiều mục tiêu (đào tạo, đồng thuận, ý tưởng mới).
- **b sai**: technical review do moderator dẫn dắt, reviewer có chuyên môn, mục tiêu đồng thuận và quyết định vấn đề kỹ thuật; đồng nghiệp là senior chưa đủ để thành technical review.
- **c sai**: inspection là loại hình thức nhất, theo đủ quy trình, thu thập metric.

## Lời giải chương 4

**Câu 19: c**

- **Đúng (c)**: white-box test phụ thuộc cách phần mềm được thiết kế, nên khi thuật toán viết lại, test phủ nhánh của code cũ phải thiết kế lại (mục 4.1).
- **a sai**: black-box test độc lập với implementation; hành vi không đổi thì vẫn dùng được.
- **b sai**: checklist dựa trên failure trong quá khứ về hành vi phân bổ, không gắn với cấu trúc code.
- **d sai**: acceptance criteria không đổi, nên acceptance test vẫn dùng được.

**Câu 20: b**

- **Phân vùng** (mục 4.2.1): P1 < 0.0, P2 F (0.0–49.9), P3 C (50.0–64.9), P4 B (65.0–79.9), P5 A (80.0–100.0), P6 > 100.0, P7 không phải số. Tổng 7.
- **Đã chạy**: -1.0 → P1, 49.9 → P2, 65.0 → P4, 79.9 → P4, 100.0 → P5, 100.1 → P6.
- **Còn thiếu**: P3 (điểm C) và P7 (input không phải số).
- **Đúng (b)**: cần thêm tối thiểu 2 test case.
- **a sai**: quên phân vùng input không phải số.
- **c, d sai**: thừa; mỗi phân vùng còn thiếu chỉ cần một giá trị.
- **Bẫy**: 65.0 thuộc B, không phải C; phân vùng không hợp lệ "không phải số" vẫn là coverage item.

**Câu 21: b**

```mermaid
flowchart LR
    A["Urgent: 0 ... 19"] --- B["Reorder: 20 ... 99"] --- C["No message: 100 ... 9999"]
```

- **Coverage item 3-value BVA** (mục 4.2.2): mỗi biên cùng hai hàng xóm.
  - **0**: {0, 1} (−1 nằm ngoài miền giá trị, không tồn tại);
  - **19 và 20**: {18, 19, 20, 21};
  - **99 và 100**: {98, 99, 100, 101};
  - **9999**: {9998, 9999} (10000 nằm ngoài miền).
- **Tổng**: 12 coverage item.
- **Đã phủ**: 0, 19, 20, 99, 100, 9999 (50 không phải coverage item).
- **Còn thiếu**: 1, 18, 21, 98, 101, 9998.
- **Đúng (b)**: cần thêm tối thiểu 6 test input.
- **a sai**: 4 khi quên hàng xóm trong miền của hai biên mép miền (1 và 9998).
- **c sai**: 8 khi tính thêm −1 và 10000; theo quy ước đề mẫu B câu 21, biên ở mép miền giá trị không có hàng xóm ngoài miền.
- **d sai**: 12 là tổng số coverage item, chưa trừ các giá trị đã chạy.

**Câu 22: c**

- **Bảng đầy đủ** (mục 4.2.3): 2 (C1) × 3 (C2) × 2 (C3) = 12 cột.
- **Tổ hợp không khả thi**: voucher chỉ có mệnh giá 10, 25, 50 EUR nên "voucher + trên 1 000 EUR" không thể xảy ra, với cả ví đã và chưa xác minh: 2 cột.
- **Đúng (c)**: coverage item là các cột khả thi: 12 − 2 = 10.
- **a sai**: 6 = 3 × 2, bỏ quên C1.
- **b sai**: 8 khi loại cả 4 cột voucher hoặc loại nhầm thêm cột khả thi.
- **d sai**: 12 là bảng đầy đủ, chưa bỏ cột không khả thi.
- **Mẹo**: limited-entry và extended-entry đều tính số cột bằng tích số giá trị của các điều kiện, rồi trừ cột không khả thi.

**Câu 23: b**

- **Valid transition** (mục 4.2.4): T1 Idle → Idle (scanPassport [no booking]), T2 Idle → Identified (scanPassport [booking found]), T3 Identified → Identified (selectSeat), T4 Identified → Idle (cancel), T5 Identified → Printing (confirm), T6 Printing → Idle (printDone), T7 Printing → Idle (cancel). Tổng 7.
- **TC1**: T1, T2, T3, T5, rồi "cancel" ở state Printing là T7.
- **Đúng (b)**: 5/7 ≈ 71 %; thiếu T4 và T6.
- **a sai**: 3/5 khi không tính hai self-transition; self-transition vẫn là valid transition.
- **c sai**: 6/7 khi coi "cancel" ở Printing đã phủ luôn "cancel" ở Identified; cùng event nhưng khác state nguồn là hai transition khác nhau.
- **d sai**: chưa có printDone.
- **Bẫy**: guard condition tách cùng một event thành các transition khác nhau.

**Câu 24: b**

- **Statement cần chạy** (mục 4.3.1): dòng 4 và 6 (giờ làm > 40 và là manager), dòng 10 (pay > 5000), dòng 12 (pay ≤ 5000).
- **Lập luận**: dòng 10 và dòng 12 loại trừ nhau, nên cần ít nhất 2 test; 2 test là đủ, ví dụ T1 (45 giờ, rate 200, manager → pay 9000 → dòng 4, 6, 10) và T2 (20 giờ, rate 10 → pay 200 → dòng 12).
- **Đúng (b)**: 2.
- **a sai**: một test không thể chạy cả dòng 10 và dòng 12.
- **c sai**: 3 là số test tối thiểu cho 100 % branch coverage (cần thêm nhánh false của "hours > 40" và nhánh false của "isManager").
- **d sai**: thừa.

**Câu 25: d**

- **T1 (100, false)**: dòng 2 true → 3; dòng 11 true → 12.
- **T2 (30, true)**: dòng 2 false → 5 true → 6; dòng 11 false.
- **Statement coverage**: dòng 8 ("Fail") chưa chạy, nên chưa đạt 100 % (mục 4.3.1).
- **Branch coverage**: nhánh false của "hasMakeup" chưa chạy, nên chưa đạt 100 % (mục 4.3.2).
- **Đúng (d)**: cả hai đều chưa đạt 100 %; cần thêm test điểm dưới 50 và không có bài thi lại.
- **b sai**: bẫy thói quen "statement đủ, branch thiếu"; ở đây nhánh thiếu có statement riêng (dòng 8).
- **c sai**: không thể xảy ra: 100 % branch coverage luôn kéo theo 100 % statement coverage.
- **a sai**: còn thiếu dòng 8 và nhánh false của "hasMakeup".

**Câu 26: a**

- **Đúng (a)**: exploratory testing hiệu quả hơn khi tester có kinh nghiệm, có kiến thức miền và các kỹ năng như phân tích, tò mò, sáng tạo (mục 4.4.2).
- **b sai**: thiếu kiến thức miền làm phiên kém hiệu quả; syllabus coi domain knowledge là điểm cộng, không phải nguồn bias cần tránh.
- **c sai**: test charter nêu test objective để định hướng phiên, không quy định từng bước; test được thiết kế, chạy và đánh giá đồng thời.
- **d sai**: exploratory testing không chạy test script viết sẵn chi tiết.

**Câu 27: c**

- **Đúng (c)**: mục checklist có thể kém hiệu quả dần vì developer học cách tránh lỗi cũ; cần thêm mục cho defect nghiêm trọng mới; vì vậy checklist cần cập nhật định kỳ dựa trên phân tích defect, nhưng không để quá dài (mục 4.4.3).
- **a sai**: giữ nguyên thì các mục đã "mòn" và không phủ loại defect mới.
- **b sai**: checklist không nên chứa mục kiểm tự động được, nhưng không có nghĩa thay toàn bộ checklist bằng tool.
- **d sai**: syllabus cảnh báo không để checklist quá dài.

**Câu 28: b**

- **Đúng (b)**: acceptance criteria dùng để xác định phạm vi story, đạt đồng thuận, mô tả cả kịch bản tích cực lẫn tiêu cực, làm cơ sở cho acceptance testing, và giúp lập kế hoạch, ước lượng chính xác (mục 4.5.2); thiếu hẳn các trường hợp bị từ chối là chưa mô tả kịch bản tiêu cực.
- **a sai**: phạm vi (nạp tiền bằng thẻ) đã được xác định; điểm thiếu cụ thể là kịch bản tiêu cực.
- **c sai**: tình huống không nói về bất đồng giữa stakeholder.
- **d sai**: thiếu kịch bản tiêu cực có thể làm ước lượng kém chính xác, nhưng mục đích bị vi phạm trực tiếp là mô tả kịch bản tiêu cực.

**Câu 29: d**

- **Tính chung** (mục 4.5.3): available = on hand − reserved; reorder khi available < 50; số lượng đề xuất = 200 − available, làm tròn lên theo thùng 12.
- **d đúng**: available = 60 − 20 = 40 < 50 → đề xuất 160 → 160 / 12 = 13.33 → 14 thùng = 168 đơn vị.
- **a sai**: available = 60 − 15 = 45 < 50, phải đề xuất (14 thùng, 155 / 12 = 12.92 → 13 thùng = 156 đơn vị); bẫy so sánh on hand thay vì available stock.
- **b sai**: hàng ngừng kinh doanh không được đề xuất (AC4), dù phép tính 170 → 15 thùng là đúng.
- **c sai**: 155 / 12 = 12.92 phải làm tròn lên 13 thùng (156), không phải 12.
- **Mẹo**: kiểm từng AC theo thứ tự: điều kiện loại trừ (AC4), công thức trung gian (AC2), ngưỡng (AC1), rồi phép tính cuối (AC3).

## Lời giải chương 5

**Câu 30: a**

- **Đúng (a)**: test pyramid hỗ trợ đội trong test automation và phân bổ test effort, cho thấy các test objective khác nhau được hỗ trợ bởi các mức tự động hóa khác nhau (mục 5.1.6).
- **b sai**: ưu tiên theo rủi ro là test case prioritization (mục 5.1.5).
- **c sai**: business facing / technology facing là testing quadrants (mục 5.1.7).
- **d sai**: ước lượng theo tỉ lệ là estimation technique (mục 5.1.4).

**Câu 31: c**

- **Đúng (c)**: entry criteria là điều kiện tiên quyết để bắt đầu một hoạt động; sẵn có nguồn lực, trong đó có test data, là entry criteria điển hình (mục 5.1.3).
- **a sai**: kiểm test data khi kết thúc chu kỳ không ngăn được việc bắt đầu test khi chưa có dữ liệu; điều kiện cần là để bắt đầu, không phải để kết thúc.
- **b sai**: số defect chưa xử lý là exit criteria (thước đo thoroughness), không ngăn được việc bắt đầu khi thiếu dữ liệu.
- **d sai**: đúng loại "entry" nhưng mức requirements coverage là thước đo thoroughness, thuộc exit criteria.
- **Mẹo**: entry = nguồn lực, testware, chất lượng ban đầu của test object; exit = thoroughness (coverage, defect còn mở…) và tiêu chí có / không (đã chạy hết test theo kế hoạch…).

**Câu 32: c**

- **Đúng (c)**: chỉ 3 (thuật toán làm cạn pin cảm biến) liên quan tới chất lượng sản phẩm, tức product risk (mục 5.2.2).
- **1 là project risk**: scope creep, nhóm technical issues của project risk.
- **2 là project risk**: tool hỗ trợ kém, cũng thuộc technical issues của project risk.
- **4 là project risk**: xung đột giữa các đội, nhóm people issues.
- **a, b, d sai**: lẫn project risk.
- **Bẫy**: chữ "technical" không có nghĩa là product risk; scope creep và poor tool support là technical issues của project risk.

**Câu 33: d**

- **Đúng (d)**: mua bảo hiểm để bên khác chịu thiệt hại tài chính là risk transfer, một phương án phản ứng khác, không phải giảm rủi ro bằng testing (mục 5.2.4).
- **a sai**: chọn tester có kinh nghiệm và kỹ năng phù hợp với loại rủi ro là mitigation by testing.
- **b sai**: áp dụng mức độc lập phù hợp của testing là mitigation by testing.
- **c sai**: thực hiện review và static analysis là mitigation by testing.
- **Mẹo**: các biện pháp mitigation by testing gồm: chọn tester phù hợp, mức độc lập phù hợp, review và static analysis, test technique và coverage phù hợp, test type phù hợp, dynamic testing kể cả regression.

**Câu 34: a**

- **Đúng (a)**: mỗi đối tượng cần thông tin khác nhau trong báo cáo, và điều này ảnh hưởng tới mức độ chính thức và tần suất báo cáo (mục 5.3.2); ban giám đốc cần bản tóm tắt, đội cần chi tiết hằng ngày.
- **b sai**: test completion report chỉ lập khi kết thúc; trong lúc test, các bên vẫn cần progress report để theo dõi và điều khiển.
- **c sai**: một mẫu chính thức cho mọi đối tượng chính là nguyên nhân của vấn đề.
- **d sai**: ban giám đốc cần thông tin tiến độ để ra quyết định trong lúc test, không chỉ khi đạt exit criteria.

**Câu 35: c**

- **Đúng (c)**: Q3 (business facing, critique the product) gồm exploratory testing, usability testing, user acceptance testing; các test này hướng người dùng và thường làm thủ công (mục 5.1.7).
- **a sai**: Q1 gồm component test và component integration test.
- **b sai**: Q2 gồm functional test, example, user story test, user experience prototype, API testing, simulation; hỗ trợ đội phát triển.
- **d sai**: Q4 gồm smoke test và non-functional test (trừ usability).
- **Mẹo**: giáo viên dùng thử trong tình huống thực tế (UAT) và exploratory testing đều đánh giá sản phẩm từ góc nhìn nghiệp vụ: Q3.

**Câu 36: b**

- **Bước 1, three-point** (mục 5.1.4): E = (a + 4m + b) / 6 = (900 + 4 × 1 050 + 1 500) / 6 = 6 600 / 6 = 1 100 person-days phát triển.
- **Bước 2, tỉ lệ**: dự án trước test / phát triển = 240 / 800 = 0.3.
- **Tính**: 1 100 × 0.3 = 330 person-days.
- **Đúng (b)**: 330.
- **a sai**: 315 = 1 050 × 0.3, dùng giá trị most likely thay cho E.
- **c sai**: 345 = 1 150 × 0.3, dùng trung bình cộng thường (900 + 1 050 + 1 500) / 3.
- **d sai**: 450 = 1 500 × 0.3, dùng giá trị pessimistic.

**Câu 37: d**

- **Quy tắc** (mục 5.1.5): chạy theo risk level; test rủi ro cao phụ thuộc test rủi ro thấp thì chạy test bị phụ thuộc trước.
- **Lập luận**: hai test High là TC6 (không phụ thuộc) và TC2 (cần TC4, mà TC4 cần TC5). Chạy TC6, rồi chuỗi TC5, TC4, TC2. Sau đó Medium: TC3. Cuối: TC1.
- **Đúng (d)**: TC6, TC5, TC4, TC2, TC3, TC1.
- **a sai**: TC2 chạy trước TC5, TC4, vi phạm phụ thuộc.
- **b sai**: TC3 (Medium) chạy trước TC2 (High) dù TC2 có thể chạy sớm hơn.
- **c sai**: TC3 (Medium) chạy trước TC4 và TC2; TC4 phải chạy sớm vì TC2 (High) phụ thuộc nó.

**Câu 38: b**

- **Severity** (mức tác động, mục 5.5): lưu sai điểm vào kho lưu trữ, không có cách khắc phục → High theo quy tắc của dự án.
- **Priority** (mức khẩn cấp phải sửa): chức năng chỉ dùng vào tháng 8, không dùng trong kỳ thi tuần sau → priority 2.
- **Đúng (b)**: severity High, priority 2.
- **a sai**: severity cao không kéo theo priority 1; quy tắc priority dựa vào thời điểm chức năng được dùng.
- **c, d sai**: Medium chỉ áp dụng khi có workaround.
- **Mẹo**: severity và priority độc lập nhau; đọc kỹ quy tắc của dự án trong đề và áp dụng từng tiêu chí riêng.

## Lời giải chương 6

**Câu 39: b**

- **Đúng (b)**: bất kỳ công cụ nào hỗ trợ testing đều là test tool trong bối cảnh testing; syllabus lấy ví dụ chính bảng tính (mục 6.1).
- **a sai**: không cần được thiết kế riêng cho testing.
- **c sai**: không cần chạy test tự động mới là test tool.
- **d sai**: static testing tools hỗ trợ review và static analysis; bảng tính ở đây dùng để quản lý test case, requirement, kết quả.

**Câu 40: a**

- **Đúng (a)**: dùng phần mềm mã nguồn mở có thể bị bỏ rơi, không còn bản cập nhật, là một rủi ro của test automation (mục 6.2).
- **b sai**: kỳ vọng phi thực tế là rủi ro khác, không khớp tình huống.
- **c sai**: ước lượng sai effort bảo trì script không phải điều đã xảy ra ở đây.
- **d sai**: phụ thuộc tool quá mức, bỏ qua tư duy phản biện là rủi ro khác.
