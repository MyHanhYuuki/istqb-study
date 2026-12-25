# Đáp án đề thi thử CTFL số 08

Bảng đáp án, bảng chấm theo chương và lời giải từng câu của [đề 08](de-08.md), giải thích dẫn mục syllabus CTFL v4.0.1.

- **Cách chấm**: mỗi câu 1 điểm; câu chọn hai (5, 15) phải đúng cả hai lựa chọn
- **Điểm đỗ**: 26/40; mục tiêu trước khi đăng ký thi là ≥ 32/40
- **Chương dưới 70 %**: đưa vào buổi ôn tiếp theo, ghi câu sai vào [sổ tay lỗi sai](../so-tay-loi-sai.md)
- **Ghi điểm**: bảng "Thi thử" trong [tiến độ](../tien-do.md)
- **Ngôn ngữ**: lời giải song ngữ (tiếng Anh trên, tiếng Việt dưới); mỗi câu ghi đáp án, K-level và LO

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

### Câu 1

**Đáp án: c** · K1 · FL-1.1.1

Correct (c): adding tests until every state and transition of the model has been exercised is "ensuring required coverage of a test object" (section 1.1.1).<br>
*Đúng (c): thêm test cho tới khi mọi state và transition của mô hình được chạy qua là "ensuring required coverage of a test object" (mục 1.1.1).*

a) wrong: building confidence is a general objective; the scenario states a model coverage criterion.<br>
*a) sai: building confidence là mục tiêu chung; tình huống nêu rõ tiêu chí phủ mô hình.*

b) wrong: evaluating work products means reviewing requirements, designs…; here tests run on the system.<br>
*b) sai: evaluating work products là review requirement, design…; ở đây là chạy test trên hệ thống.*

d) wrong: the scenario does not mention a contract or the law.<br>
*d) sai: tình huống không nhắc tới hợp đồng hay luật.*

### Câu 2

**Đáp án: a** · K1 · FL-1.5.2

Correct (a): in the whole team approach, testers work with developers to agree on the test strategy and decide on test automation approaches (section 1.5.2).<br>
*Đúng (a): trong whole team approach, tester làm việc với developer để thống nhất test strategy và quyết định cách tự động hóa test (mục 1.5.2).*

b) wrong: everyone shares responsibility for quality.<br>
*b) sai: mọi người cùng chịu trách nhiệm về chất lượng.*

c) wrong: the whole team approach values a shared workspace for communication; sitting apart goes against it.<br>
*c) sai: whole team approach đề cao làm việc chung không gian để giao tiếp; tách chỗ ngồi đi ngược lại.*

d) wrong: testers are involved early and do not wait for the code to reach production.<br>
*d) sai: tester tham gia từ sớm, không đợi code lên production.*

### Câu 3

**Đáp án: d** · K2 · FL-1.2.3

Correct (d) (section 1.2.3):<br>
*Đúng (d) (mục 1.2.3):*

- 1 → root cause: the underlying reason (overloaded planning creating time pressure) that leads to the error;<br>
  *1 → root cause: lý do nền tảng (lập kế hoạch quá tải gây áp lực thời gian) dẫn tới error;*

- 2 → error: a human mistake (misreading the rule);<br>
  *2 → error: hành động sai của con người (đọc nhầm quy tắc);*

- 3 → defect: the fault in the work product (code comparing "> 30");<br>
  *3 → defect: chỗ sai nằm trong work product (code so sánh "> 30");*

- 4 → failure: wrong behavior observed at run time (no alarm at exactly 30 seconds).<br>
  *4 → failure: hành vi sai quan sát được khi chạy (không báo động ở đúng 30 giây).*

a) wrong: it swaps root cause and error; the root cause is the circumstance leading to the error, not the mistaken action.<br>
*a) sai: đảo root cause và error; root cause là hoàn cảnh dẫn tới error, không phải hành động sai.*

b) wrong: it swaps error and defect.<br>
*b) sai: đảo error và defect.*

c) wrong: it swaps defect and failure.<br>
*c) sai: đảo defect và failure.*

Tip: ask "where?": in a person's head (error), in a work product (defect), at run time (failure), the deeper reason (root cause).<br>
*Mẹo: hỏi "ở đâu?": trong đầu người (error), trong work product (defect), khi chạy (failure), lý do sâu xa (root cause).*

### Câu 4

**Đáp án: a** · K2 · FL-1.2.1

Correct (a): testing may be required to meet contractual or legal requirements, or to comply with regulatory standards (section 1.2.1); here the regulator demands test evidence before granting the licence.<br>
*Đúng (a): testing có thể được yêu cầu để đáp ứng yêu cầu hợp đồng, pháp lý hoặc tuân thủ tiêu chuẩn quản lý (mục 1.2.1); ở đây cơ quan quản lý đòi bằng chứng test trước khi cấp phép.*

b) wrong: indirect representation of users is when testers bring the users' perspective into the project.<br>
*b) sai: đại diện gián tiếp cho người dùng là khi tester mang góc nhìn người dùng vào dự án.*

c) wrong: detecting defects that are then debugged is a real contribution, but not the main point of the scenario.<br>
*c) sai: phát hiện defect rồi debugging là đóng góp có thật nhưng không phải điểm chính của tình huống.*

d) wrong: measures for the release decision are a different contribution; the key point here is the mandatory demand of the regulator.<br>
*d) sai: số liệu cho quyết định release là đóng góp khác; điểm mấu chốt ở đây là yêu cầu bắt buộc của cơ quan quản lý.*

### Câu 5

**Đáp án: b, d** · K2 · FL-1.4.1

Correct (b): identifying coverage items to guide the test case inputs is part of test design (section 1.4.1).<br>
*Đúng (b): xác định coverage item để định hướng input của test case thuộc test design (mục 1.4.1).*

Correct (d): designing the test environment and identifying the necessary infrastructure and tools are also part of test design.<br>
*Đúng (d): thiết kế môi trường test và xác định hạ tầng, công cụ cần thiết cũng thuộc test design.*

a) wrong: analyzing the test basis (the grading rules) to find defects and evaluate testability is part of test analysis.<br>
*a) sai: phân tích test basis (quy tắc chấm điểm) để tìm defect và đánh giá testability thuộc test analysis.*

c) wrong: setting up and checking the test environment (test servers) is part of test implementation.<br>
*c) sai: dựng và kiểm tra môi trường test (máy chủ test) thuộc test implementation.*

e) wrong: creating test data (teacher and student records) is part of test implementation; design only identifies the test data requirements.<br>
*e) sai: tạo test data (hồ sơ giáo viên, học sinh) thuộc test implementation; design chỉ xác định test data requirements.*

Trap: "designing" the environment (design) differs from "setting up" the environment (implementation).<br>
*Bẫy: "designing" môi trường (design) khác "setting up" môi trường (implementation).*

### Câu 6

**Đáp án: c** · K2 · FL-1.4.4

Correct (c): accurate traceability supports coverage evaluation; coverage criteria can act as KPIs that show to what extent the test objectives have been achieved (section 1.4.4). Linking acceptance criteria to test cases shows which criteria have no test yet.<br>
*Đúng (c): traceability chính xác hỗ trợ đánh giá coverage; coverage criteria có thể đóng vai trò KPI cho thấy test objective đạt tới đâu (mục 1.4.4). Liên kết acceptance criterion với test case cho biết tiêu chí nào chưa có test.*

a) wrong: determining the impact of changes is a real benefit, but there is no change in the scenario.<br>
*a) sai: xác định tác động của thay đổi là lợi ích có thật, nhưng tình huống không có thay đổi nào.*

b) wrong: traceability does not ensure that tests pass.<br>
*b) sai: traceability không bảo đảm test pass.*

d) wrong: supporting audits is a real benefit, but the scenario is about proving acceptance criteria coverage before the release, with no external authority.<br>
*d) sai: hỗ trợ audit là lợi ích có thật, nhưng tình huống nói về việc chứng minh độ phủ acceptance criteria trước release, không có cơ quan bên ngoài.*

### Câu 7

**Đáp án: d** · K2 · FL-1.4.5

Correct (d): the test management role focuses on test planning, test monitoring and test control, and test completion (section 1.4.5).<br>
*Đúng (d): test management role tập trung vào test planning, test monitoring và test control, test completion (mục 1.4.5).*

- 2: writing the test completion report belongs to test completion;<br>
  *2: viết test completion report thuộc test completion;*

- 4: adjusting the test schedule when the environment is delivered late is test control.<br>
  *4: điều chỉnh lịch test khi môi trường giao trễ là test control.*

1, 3 belong to the testing role: designing test cases (test design), writing automated scripts (test implementation).<br>
*1, 3 thuộc testing role: thiết kế test case (test design), viết script tự động (test implementation).*

a, b, c) wrong: each includes 1 or 3.<br>
*a, b, c) sai: đều lẫn 1 hoặc 3.*

Tip: one person can hold both roles at the same time; classify by the task, not by the job title.<br>
*Mẹo: một người có thể đảm nhận cả hai vai trò cùng lúc; phân loại theo việc, không theo chức danh.*

### Câu 8

**Đáp án: a** · K2 · FL-1.5.3

Correct (a): besides recognizing different kinds of failures thanks to a different background and biases, an independent tester can verify, challenge or disprove assumptions made by stakeholders during the specification and implementation of the system (section 1.5.3).<br>
*Đúng (a): ngoài việc nhận ra loại failure khác nhờ khác nền tảng và bias, tester độc lập có thể kiểm chứng, chất vấn hoặc bác bỏ giả định mà stakeholder đặt ra khi đặc tả và cài đặt hệ thống (mục 1.5.3).*

b) wrong: independence does not replace familiarity; the tester still needs domain knowledge.<br>
*b) sai: độc lập không thay thế sự am hiểu; tester vẫn cần kiến thức miền.*

c) wrong: on the contrary, a drawback of independence is that developers may lose a sense of responsibility for quality, not become more careful.<br>
*c) sai: ngược lại, một nhược điểm của độc lập là developer có thể mất ý thức trách nhiệm về chất lượng, không cẩn thận hơn.*

d) wrong: on the contrary, independent testers may be isolated, and communication with the development team may get worse.<br>
*d) sai: ngược lại, tester độc lập có thể bị cô lập, giao tiếp với đội phát triển kém đi.*

## Lời giải chương 2

### Câu 9

**Đáp án: d** · K1 · FL-2.1.2

Correct (d): each test level has specific and different test objectives, so that testing is comprehensive enough without redundancy (section 2.1.2); a team that sets the same objectives for every level violates this practice.<br>
*Đúng (d): mỗi test level có test objective riêng và khác nhau, để test đủ toàn diện mà không trùng lặp (mục 2.1.2); đội đặt cùng mục tiêu cho mọi level là vi phạm thực hành này.*

a, b, c) wrong: all are good testing practices, but the scenario does not show the team violating them.<br>
*a, b, c) sai: đều là good testing practice, nhưng tình huống không cho thấy đội vi phạm chúng.*

### Câu 10

**Đáp án: c** · K1 · FL-2.1.3

Correct (c) (section 2.1.3):<br>
*Đúng (c) (mục 2.1.3):*

- 1 → ATDD: tests are derived from acceptance criteria during system design;<br>
  *1 → ATDD: lấy test từ acceptance criteria trong quá trình thiết kế hệ thống;*

- 2 → BDD: behavior is described in natural language Given/When/Then and automatically translated into executable tests;<br>
  *2 → BDD: mô tả hành vi bằng ngôn ngữ tự nhiên Given/When/Then, tự động chuyển thành test chạy được;*

- 3 → TDD: coding is directed through test cases instead of detailed design.<br>
  *3 → TDD: dẫn dắt việc viết code bằng test case thay cho thiết kế chi tiết.*

a, b, d) wrong: each swaps at least two approaches.<br>
*a, b, d) sai: hoán đổi ít nhất hai cách tiếp cận.*

### Câu 11

**Đáp án: a** · K2 · FL-2.1.4

Correct (a): one benefit of DevOps for testing is that automated processes such as CI/CD help to establish stable test environments (section 2.1.4); environments created by a script for every build replace servers set up by hand, each one differently.<br>
*Đúng (a): một lợi ích của DevOps với testing là các quy trình tự động như CI/CD giúp dựng môi trường test ổn định (mục 2.1.4); môi trường do script tạo cho mọi build thay cho máy chủ cài tay mỗi nơi một kiểu.*

b) wrong: although DevOps has many automated tests, manual testing, especially from the user's perspective, is still needed.<br>
*b) sai: dù DevOps có nhiều test tự động, manual testing, nhất là từ góc nhìn người dùng, vẫn cần.*

c) wrong: the pipeline and the CI/CD tools must be built and maintained; that is a challenge of DevOps.<br>
*c) sai: pipeline và công cụ CI/CD phải được xây dựng và bảo trì; đó là thách thức của DevOps.*

d) wrong: DevOps increases the visibility of non-functional characteristics; it does not push non-functional testing after the release.<br>
*d) sai: DevOps làm tăng khả năng quan sát các đặc tính phi chức năng, không đẩy non-functional testing ra sau release.*

Tip: the challenges of DevOps are the pipeline, the CI/CD tools and the cost of automation; the benefits are fast feedback, shift left, stable environments, less repetitive manual testing and a lower regression risk.<br>
*Mẹo: thách thức của DevOps là pipeline, công cụ CI/CD và chi phí tự động hóa; các lợi ích là phản hồi nhanh, shift left, môi trường ổn định, giảm test thủ công lặp lại, giảm rủi ro regression.*

### Câu 12

**Đáp án: d** · K2 · FL-2.1.5

Correct (d): shift left may need extra training, effort and costs early on, but it is expected to save effort and costs later; stakeholders need to be convinced and to buy in (section 2.1.5).<br>
*Đúng (d): shift left có thể tốn thêm đào tạo, effort, chi phí ở giai đoạn đầu nhưng được kỳ vọng tiết kiệm effort, chi phí về sau; stakeholder cần được thuyết phục và đồng thuận (mục 2.1.5).*

a) wrong: the syllabus says clearly that shift left can increase the early costs.<br>
*a) sai: syllabus nói rõ shift left có thể làm tăng chi phí ban đầu.*

b) wrong: shift left does not mean neglecting testing in later phases.<br>
*b) sai: shift left không có nghĩa là bỏ qua testing ở giai đoạn sau.*

c) wrong: testers reviewing specifications and non-functional tests at the component level are both test activities.<br>
*c) sai: review spec của tester và test phi chức năng từ component level đều là hoạt động test.*

### Câu 13

**Đáp án: b** · K2 · FL-2.2.1

Correct (b): acceptance testing focuses on validation and on demonstrating readiness for deployment, ideally performed by the intended users; beta testing (real users in their own environment before a wide release) is a form of acceptance testing (section 2.2.1). The customers tell whether the app meets their needs, which is validation.<br>
*Đúng (b): acceptance testing tập trung vào validation và chứng minh sẵn sàng triển khai, lý tưởng do người dùng dự kiến thực hiện; beta testing (người dùng thật dùng ở môi trường của họ trước khi phát hành rộng) là một hình thức của acceptance testing (mục 2.2.1). Khách hàng cho biết app có đáp ứng nhu cầu không, tức là validation.*

a) wrong: system testing checks the overall behavior against the specification, usually by an independent test team in a test environment.<br>
*a) sai: system testing kiểm hành vi tổng thể so với đặc tả, thường do đội test độc lập làm trong môi trường test.*

c) wrong: system integration testing checks the interfaces to external systems and services; the scenario does not target interfaces.<br>
*c) sai: system integration testing kiểm interface với hệ thống, dịch vụ bên ngoài; tình huống không nhắm tới interface.*

d) wrong: component integration testing checks the interfaces between components.<br>
*d) sai: component integration testing kiểm interface giữa các component.*

Trap: "a real environment, outside the project team" does not make it integration testing; who performs it and what the goal is (users, meeting their needs) determine the test level.<br>
*Bẫy: "môi trường thật, ngoài đội dự án" không làm nó thành integration testing; người thực hiện và mục tiêu (người dùng, đáp ứng nhu cầu) quyết định test level.*

### Câu 14

**Đáp án: b** · K2 · FL-2.2.3

Correct (b): confirmation testing consists of re-running the tests that failed because of the defect (1), and may add new tests to cover the changes needed for the fix (2) (section 2.2.3).<br>
*Đúng (b): confirmation testing gồm chạy lại test đã fail vì defect (1) và có thể thêm test mới để phủ các thay đổi cần cho việc sửa (2) (mục 2.2.3).*

3, 4 are regression testing: they check that the change has no adverse consequences in other parts of the system (3) or in connected systems (4).<br>
*3, 4 là regression testing: kiểm thay đổi không gây hậu quả xấu ở phần khác của hệ thống (3) hay ở hệ thống kết nối (4).*

a) wrong: it misses the new test for the change made for the fix.<br>
*a) sai: bỏ sót test mới cho thay đổi phục vụ việc sửa.*

c) wrong: 3 is regression.<br>
*c) sai: 3 là regression.*

d) wrong: it contains only regression.<br>
*d) sai: chỉ gồm regression.*

## Lời giải chương 3

### Câu 15

**Đáp án: a, c** · K1 · FL-3.1.1

Correct (a): source code has a formal syntax and is suitable for static analysis (section 3.1.1).<br>
*Đúng (a): source code có cú pháp hình thức, phù hợp static analysis (mục 3.1.1).*

Correct (c): SQL scripts defining a schema are code with a formal syntax, and tools exist to check them.<br>
*Đúng (c): script SQL định nghĩa schema là code có cú pháp hình thức, có tool để kiểm.*

b) wrong: a photo of a hand drawing has no structure for a tool to analyze; people can still review it.<br>
*b) sai: ảnh chụp bản vẽ tay không có cấu trúc để tool phân tích; con người vẫn có thể review.*

d) wrong: an audio recording has no structure for a tool to check.<br>
*d) sai: bản ghi âm không có cấu trúc để tool kiểm.*

e) wrong: a video of user actions has no formal structure for a tool to analyze.<br>
*e) sai: video thao tác của người dùng không có cấu trúc hình thức để tool phân tích.*

Tip: review: anything that can be read and understood; static analysis: work products with a formal structure (usually code or models) and a suitable tool.<br>
*Mẹo: review: mọi thứ đọc và hiểu được; static analysis: work product có cấu trúc hình thức (thường là code hoặc model) và có tool phù hợp.*

### Câu 16

**Đáp án: c** · K1 · FL-3.2.3

Correct (c): reviewers perform the review; a reviewer may be someone on the project, a subject matter expert or any other stakeholder (section 3.2.3).<br>
*Đúng (c): reviewer thực hiện review; reviewer có thể là người trong dự án, chuyên gia nghiệp vụ (subject matter expert) hoặc bất kỳ stakeholder nào (mục 3.2.3).*

a) wrong: the moderator makes sure the meeting runs effectively: mediation, time management, a safe environment.<br>
*a) sai: moderator bảo đảm buổi họp hiệu quả: hòa giải, quản lý thời gian, môi trường an toàn.*

b) wrong: the review leader takes overall responsibility and decides who takes part and when and where the review takes place.<br>
*b) sai: review leader chịu trách nhiệm chung, quyết định ai tham gia, tổ chức khi nào và ở đâu.*

d) wrong: the scribe collects anomalies and records review information.<br>
*d) sai: scribe thu thập anomaly và ghi thông tin review.*

Trap: a person from outside the project can still be a reviewer.<br>
*Bẫy: người ngoài dự án vẫn có thể là reviewer.*

### Câu 17

**Đáp án: a** · K2 · FL-3.1.3

Correct (a): a contradiction between two requirement documents (a limit of 1,000 vs 500 EUR) is a requirement defect, the kind that static testing finds more easily and cheaply (section 3.1.3).<br>
*Đúng (a): mâu thuẫn giữa hai tài liệu requirement (hạn mức 1 000 so với 500 EUR) là requirement defect, loại static testing tìm dễ và rẻ hơn (mục 3.1.3).*

b) wrong: an intermittent failure when the bank server responds slowly only shows when the real system runs under those timing conditions.<br>
*b) sai: lỗi chập chờn khi máy chủ ngân hàng phản hồi chậm chỉ lộ ra khi chạy hệ thống thật cùng các điều kiện thời gian.*

c) wrong: a display problem on one tablet model needs the app to run on that device.<br>
*c) sai: lỗi hiển thị trên một mẫu máy tính bảng cần chạy ứng dụng trên thiết bị đó.*

d) wrong: a balance difference is a failure observed at run time; dynamic testing reveals it directly, and only then is it analyzed to find the defect.<br>
*d) sai: chênh lệch số dư là failure quan sát khi chạy; dynamic testing phát hiện trực tiếp, rồi mới phân tích tìm defect.*

### Câu 18

**Đáp án: d** · K2 · FL-3.2.4

Correct (d): an informal review does not follow a defined process and requires no formal documented output; its main objective is detecting anomalies (section 3.2.4).<br>
*Đúng (d): informal review không theo quy trình định nghĩa, không yêu cầu đầu ra tài liệu chính thức; mục tiêu chính là phát hiện anomaly (mục 3.2.4).*

a) wrong: a walkthrough is led by the author and has many objectives (education, consensus, new ideas).<br>
*a) sai: walkthrough do tác giả dẫn dắt, nhiều mục tiêu (đào tạo, đồng thuận, ý tưởng mới).*

b) wrong: a technical review is led by a moderator, with technically qualified reviewers, aiming at consensus and decisions on technical problems; a senior colleague is not enough to make it a technical review.<br>
*b) sai: technical review do moderator dẫn dắt, reviewer có chuyên môn, mục tiêu đồng thuận và quyết định vấn đề kỹ thuật; đồng nghiệp là senior chưa đủ để thành technical review.*

c) wrong: an inspection is the most formal type, follows the complete process and collects metrics.<br>
*c) sai: inspection là loại hình thức nhất, theo đủ quy trình, thu thập metric.*

## Lời giải chương 4

### Câu 19

**Đáp án: c** · K2 · FL-4.1.1

Correct (c): white-box tests depend on how the software is designed, so when the algorithm is rewritten, the tests covering the branches of the old code must be redesigned (section 4.1).<br>
*Đúng (c): white-box test phụ thuộc cách phần mềm được thiết kế, nên khi thuật toán viết lại, test phủ nhánh của code cũ phải thiết kế lại (mục 4.1).*

a) wrong: black-box tests are independent of the implementation; if the behavior does not change, they remain usable.<br>
*a) sai: black-box test độc lập với implementation; hành vi không đổi thì vẫn dùng được.*

b) wrong: a checklist based on past failures is about allocation behavior, not tied to the code structure.<br>
*b) sai: checklist dựa trên failure trong quá khứ về hành vi phân bổ, không gắn với cấu trúc code.*

d) wrong: the acceptance criteria do not change, so the acceptance tests remain usable.<br>
*d) sai: acceptance criteria không đổi, nên acceptance test vẫn dùng được.*

### Câu 20

**Đáp án: b** · K3 · FL-4.2.1

Partitions (section 4.2.1): P1 < 0.0, P2 F (0.0–49.9), P3 C (50.0–64.9), P4 B (65.0–79.9), P5 A (80.0–100.0), P6 > 100.0, P7 non-numeric. 7 in total.<br>
*Phân vùng (mục 4.2.1): P1 < 0.0, P2 F (0.0–49.9), P3 C (50.0–64.9), P4 B (65.0–79.9), P5 A (80.0–100.0), P6 > 100.0, P7 không phải số. Tổng 7.*

Executed: -1.0 → P1, 49.9 → P2, 65.0 → P4, 79.9 → P4, 100.0 → P5, 100.1 → P6.<br>
*Đã chạy: -1.0 → P1, 49.9 → P2, 65.0 → P4, 79.9 → P4, 100.0 → P5, 100.1 → P6.*

Still missing: P3 (grade C) and P7 (non-numeric input).<br>
*Còn thiếu: P3 (điểm C) và P7 (input không phải số).*

Correct (b): at least 2 additional test cases are needed.<br>
*Đúng (b): cần thêm tối thiểu 2 test case.*

a) wrong: it forgets the non-numeric input partition.<br>
*a) sai: quên phân vùng input không phải số.*

c, d) wrong: more than needed; each missing partition needs only one value.<br>
*c, d) sai: thừa; mỗi phân vùng còn thiếu chỉ cần một giá trị.*

Trap: 65.0 belongs to B, not to C; the invalid partition "non-numeric" is still a coverage item.<br>
*Bẫy: 65.0 thuộc B, không phải C; phân vùng không hợp lệ "không phải số" vẫn là coverage item.*

### Câu 21

**Đáp án: b** · K3 · FL-4.2.2

```mermaid
flowchart LR
    A["Urgent: 0 ... 19"] --- B["Reorder: 20 ... 99"] --- C["No message: 100 ... 9999"]
```

Diagram labels: Urgent; Reorder; No message.<br>
*Nhãn trong sơ đồ: Urgent = khẩn cấp; Reorder = đặt hàng lại; No message = không có thông báo.*

Coverage items for 3-value BVA (section 4.2.2): each boundary with its two neighbors.<br>
*Coverage item 3-value BVA (mục 4.2.2): mỗi biên cùng hai hàng xóm.*

- 0: {0, 1} (−1 is outside the domain and cannot occur);<br>
  *0: {0, 1} (−1 nằm ngoài miền giá trị, không tồn tại);*

- 19 and 20: {18, 19, 20, 21};<br>
  *19 và 20: {18, 19, 20, 21};*

- 99 and 100: {98, 99, 100, 101};<br>
  *99 và 100: {98, 99, 100, 101};*

- 9999: {9998, 9999} (10000 is outside the domain).<br>
  *9999: {9998, 9999} (10000 nằm ngoài miền).*

Total: 12 coverage items.<br>
*Tổng: 12 coverage item.*

Covered: 0, 19, 20, 99, 100, 9999 (50 is not a coverage item).<br>
*Đã phủ: 0, 19, 20, 99, 100, 9999 (50 không phải coverage item).*

Still missing: 1, 18, 21, 98, 101, 9998.<br>
*Còn thiếu: 1, 18, 21, 98, 101, 9998.*

Correct (b): at least 6 additional test inputs are needed.<br>
*Đúng (b): cần thêm tối thiểu 6 test input.*

a) wrong: 4 if the in-domain neighbors of the two domain-edge boundaries (1 and 9998) are forgotten.<br>
*a) sai: 4 khi quên hàng xóm trong miền của hai biên mép miền (1 và 9998).*

c) wrong: 8 if −1 and 10000 are added; by the convention of sample exam B, question 21, a boundary at the edge of the domain has no neighbor outside the domain.<br>
*c) sai: 8 khi tính thêm −1 và 10000; theo quy ước đề mẫu B câu 21, biên ở mép miền giá trị không có hàng xóm ngoài miền.*

d) wrong: 12 is the total number of coverage items, before subtracting the values already executed.<br>
*d) sai: 12 là tổng số coverage item, chưa trừ các giá trị đã chạy.*

### Câu 22

**Đáp án: c** · K3 · FL-4.2.3

Full table (section 4.2.3): 2 (C1) × 3 (C2) × 2 (C3) = 12 columns.<br>
*Bảng đầy đủ (mục 4.2.3): 2 (C1) × 3 (C2) × 2 (C3) = 12 cột.*

Infeasible combinations: vouchers exist only as 10, 25 and 50 EUR, so "voucher + more than 1,000 EUR" cannot occur, for both verified and unverified wallets: 2 columns.<br>
*Tổ hợp không khả thi: voucher chỉ có mệnh giá 10, 25, 50 EUR nên "voucher + trên 1 000 EUR" không thể xảy ra, với cả ví đã và chưa xác minh: 2 cột.*

Correct (c): the coverage items are the feasible columns: 12 − 2 = 10.<br>
*Đúng (c): coverage item là các cột khả thi: 12 − 2 = 10.*

a) wrong: 6 = 3 × 2, forgetting C1.<br>
*a) sai: 6 = 3 × 2, bỏ quên C1.*

b) wrong: 8 if all 4 voucher columns are removed, or a feasible column is removed by mistake.<br>
*b) sai: 8 khi loại cả 4 cột voucher hoặc loại nhầm thêm cột khả thi.*

d) wrong: 12 is the full table, before removing the infeasible columns.<br>
*d) sai: 12 là bảng đầy đủ, chưa bỏ cột không khả thi.*

Tip: for both limited-entry and extended-entry tables, the number of columns is the product of the number of values of the conditions, minus the infeasible columns.<br>
*Mẹo: limited-entry và extended-entry đều tính số cột bằng tích số giá trị của các điều kiện, rồi trừ cột không khả thi.*

### Câu 23

**Đáp án: b** · K3 · FL-4.2.4

Valid transitions (section 4.2.4): T1 Idle → Idle (scanPassport [no booking]), T2 Idle → Identified (scanPassport [booking found]), T3 Identified → Identified (selectSeat), T4 Identified → Idle (cancel), T5 Identified → Printing (confirm), T6 Printing → Idle (printDone), T7 Printing → Idle (cancel). 7 in total.<br>
*Valid transition (mục 4.2.4): T1 Idle → Idle (scanPassport [no booking]), T2 Idle → Identified (scanPassport [booking found]), T3 Identified → Identified (selectSeat), T4 Identified → Idle (cancel), T5 Identified → Printing (confirm), T6 Printing → Idle (printDone), T7 Printing → Idle (cancel). Tổng 7.*

TC1: T1, T2, T3, T5, then "cancel" in the Printing state is T7.<br>
*TC1: T1, T2, T3, T5, rồi "cancel" ở state Printing là T7.*

Correct (b): 5/7 ≈ 71 %; T4 and T6 are missing.<br>
*Đúng (b): 5/7 ≈ 71 %; thiếu T4 và T6.*

a) wrong: 3/5 if the two self-transitions are not counted; a self-transition is still a valid transition.<br>
*a) sai: 3/5 khi không tính hai self-transition; self-transition vẫn là valid transition.*

c) wrong: 6/7 if "cancel" in Printing is taken to also cover "cancel" in Identified; the same event with a different source state gives two different transitions.<br>
*c) sai: 6/7 khi coi "cancel" ở Printing đã phủ luôn "cancel" ở Identified; cùng event nhưng khác state nguồn là hai transition khác nhau.*

d) wrong: printDone has not occurred.<br>
*d) sai: chưa có printDone.*

Trap: guard conditions split the same event into different transitions.<br>
*Bẫy: guard condition tách cùng một event thành các transition khác nhau.*

### Câu 24

**Đáp án: b** · K2 · FL-4.3.1

Statements to execute (section 4.3.1): lines 4 and 6 (hours > 40 and manager), line 10 (pay > 5000), line 12 (pay ≤ 5000).<br>
*Statement cần chạy (mục 4.3.1): dòng 4 và 6 (giờ làm > 40 và là manager), dòng 10 (pay > 5000), dòng 12 (pay ≤ 5000).*

Reasoning: lines 10 and 12 exclude each other, so at least 2 tests are needed; 2 tests are enough, e.g., T1 (45 hours, rate 200, manager → pay 9000 → lines 4, 6, 10) and T2 (20 hours, rate 10 → pay 200 → line 12).<br>
*Lập luận: dòng 10 và dòng 12 loại trừ nhau, nên cần ít nhất 2 test; 2 test là đủ, ví dụ T1 (45 giờ, rate 200, manager → pay 9000 → dòng 4, 6, 10) và T2 (20 giờ, rate 10 → pay 200 → dòng 12).*

Correct (b): 2.<br>
*Đúng (b): 2.*

a) wrong: one test cannot run both line 10 and line 12.<br>
*a) sai: một test không thể chạy cả dòng 10 và dòng 12.*

c) wrong: 3 is the minimum number of tests for 100 % branch coverage (the false branches of "hours > 40" and of "isManager" are also needed).<br>
*c) sai: 3 là số test tối thiểu cho 100 % branch coverage (cần thêm nhánh false của "hours > 40" và nhánh false của "isManager").*

d) wrong: more than needed.<br>
*d) sai: thừa.*

### Câu 25

**Đáp án: d** · K2 · FL-4.3.2

T1 (100, false): line 2 true → 3; line 11 true → 12.<br>
*T1 (100, false): dòng 2 true → 3; dòng 11 true → 12.*

T2 (30, true): line 2 false → 5 true → 6; line 11 false.<br>
*T2 (30, true): dòng 2 false → 5 true → 6; dòng 11 false.*

Statement coverage: line 8 ("Fail") has not run, so it is not 100 % (section 4.3.1).<br>
*Statement coverage: dòng 8 ("Fail") chưa chạy, nên chưa đạt 100 % (mục 4.3.1).*

Branch coverage: the false branch of "hasMakeup" has not run, so it is not 100 % (section 4.3.2).<br>
*Branch coverage: nhánh false của "hasMakeup" chưa chạy, nên chưa đạt 100 % (mục 4.3.2).*

Correct (d): neither is 100 %; a test with a score below 50 and no makeup exam is needed.<br>
*Đúng (d): cả hai đều chưa đạt 100 %; cần thêm test điểm dưới 50 và không có bài thi lại.*

b) wrong: the habit trap "statements complete, a branch missing"; here the missing branch has its own statement (line 8).<br>
*b) sai: bẫy thói quen "statement đủ, branch thiếu"; ở đây nhánh thiếu có statement riêng (dòng 8).*

c) wrong: impossible: 100 % branch coverage always implies 100 % statement coverage.<br>
*c) sai: không thể xảy ra: 100 % branch coverage luôn kéo theo 100 % statement coverage.*

a) wrong: line 8 and the false branch of "hasMakeup" are still missing.<br>
*a) sai: còn thiếu dòng 8 và nhánh false của "hasMakeup".*

### Câu 26

**Đáp án: a** · K2 · FL-4.4.2

Correct (a): exploratory testing is more effective when the testers are experienced, have domain knowledge and skills such as analytical skills, curiosity and creativity (section 4.4.2).<br>
*Đúng (a): exploratory testing hiệu quả hơn khi tester có kinh nghiệm, có kiến thức miền và các kỹ năng như phân tích, tò mò, sáng tạo (mục 4.4.2).*

b) wrong: lack of domain knowledge makes the sessions less effective; the syllabus treats domain knowledge as a plus, not as a source of bias to avoid.<br>
*b) sai: thiếu kiến thức miền làm phiên kém hiệu quả; syllabus coi domain knowledge là điểm cộng, không phải nguồn bias cần tránh.*

c) wrong: a test charter states test objectives to guide the session; it does not prescribe each step; tests are designed, executed and evaluated at the same time.<br>
*c) sai: test charter nêu test objective để định hướng phiên, không quy định từng bước; test được thiết kế, chạy và đánh giá đồng thời.*

d) wrong: exploratory testing does not execute detailed pre-written test scripts.<br>
*d) sai: exploratory testing không chạy test script viết sẵn chi tiết.*

### Câu 27

**Đáp án: c** · K2 · FL-4.4.3

Correct (c): checklist items may become less effective over time because developers learn to avoid the old mistakes; items for newly found high-severity defects are needed; therefore checklists should be updated regularly based on defect analysis, but they should not become too long (section 4.4.3).<br>
*Đúng (c): mục checklist có thể kém hiệu quả dần vì developer học cách tránh lỗi cũ; cần thêm mục cho defect nghiêm trọng mới; vì vậy checklist cần cập nhật định kỳ dựa trên phân tích defect, nhưng không để quá dài (mục 4.4.3).*

a) wrong: unchanged, the items stay "worn out" and do not cover the new defect types.<br>
*a) sai: giữ nguyên thì các mục đã "mòn" và không phủ loại defect mới.*

b) wrong: a checklist should not contain items that can be checked automatically, but that does not mean replacing the whole checklist with tools.<br>
*b) sai: checklist không nên chứa mục kiểm tự động được, nhưng không có nghĩa thay toàn bộ checklist bằng tool.*

d) wrong: the syllabus warns against letting a checklist become too long.<br>
*d) sai: syllabus cảnh báo không để checklist quá dài.*

### Câu 28

**Đáp án: b** · K2 · FL-4.5.2

Correct (b): acceptance criteria are used to define the scope of a story, reach consensus, describe both positive and negative scenarios, serve as a basis for acceptance testing, and allow accurate planning and estimation (section 4.5.2); the rejected cases missing entirely means the negative scenarios are not described.<br>
*Đúng (b): acceptance criteria dùng để xác định phạm vi story, đạt đồng thuận, mô tả cả kịch bản tích cực lẫn tiêu cực, làm cơ sở cho acceptance testing, và giúp lập kế hoạch, ước lượng chính xác (mục 4.5.2); thiếu hẳn các trường hợp bị từ chối là chưa mô tả kịch bản tiêu cực.*

a) wrong: the scope (top-up by card) has been defined; what is specifically missing is the negative scenarios.<br>
*a) sai: phạm vi (nạp tiền bằng thẻ) đã được xác định; điểm thiếu cụ thể là kịch bản tiêu cực.*

c) wrong: the scenario does not talk about disagreement among stakeholders.<br>
*c) sai: tình huống không nói về bất đồng giữa stakeholder.*

d) wrong: missing negative scenarios may make estimates less accurate, but the purpose directly violated is describing negative scenarios.<br>
*d) sai: thiếu kịch bản tiêu cực có thể làm ước lượng kém chính xác, nhưng mục đích bị vi phạm trực tiếp là mô tả kịch bản tiêu cực.*

### Câu 29

**Đáp án: d** · K3 · FL-4.5.3

General calculation (section 4.5.3): available = on hand − reserved; reorder when available < 50; suggested quantity = 200 − available, rounded up to packs of 12.<br>
*Tính chung (mục 4.5.3): available = on hand − reserved; reorder khi available < 50; số lượng đề xuất = 200 − available, làm tròn lên theo thùng 12.*

d) correct: available = 60 − 20 = 40 < 50 → suggest 160 → 160 / 12 = 13.33 → 14 packs = 168 units.<br>
*d) đúng: available = 60 − 20 = 40 < 50 → đề xuất 160 → 160 / 12 = 13.33 → 14 thùng = 168 đơn vị.*

a) wrong: available = 60 − 15 = 45 < 50, so a reorder must be suggested (155 / 12 = 12.92 → 13 packs = 156 units); the trap is comparing stock on hand instead of available stock.<br>
*a) sai: available = 60 − 15 = 45 < 50, phải đề xuất (155 / 12 = 12.92 → 13 thùng = 156 đơn vị); bẫy so sánh on hand thay vì available stock.*

b) wrong: a discontinued item must not get a suggestion (AC4), even though the calculation 170 → 15 packs is right.<br>
*b) sai: hàng ngừng kinh doanh không được đề xuất (AC4), dù phép tính 170 → 15 thùng là đúng.*

c) wrong: 155 / 12 = 12.92 must be rounded up to 13 packs (156), not 12.<br>
*c) sai: 155 / 12 = 12.92 phải làm tròn lên 13 thùng (156), không phải 12.*

Tip: check the ACs in order: the exclusion condition (AC4), the intermediate formula (AC2), the threshold (AC1), then the final calculation (AC3).<br>
*Mẹo: kiểm từng AC theo thứ tự: điều kiện loại trừ (AC4), công thức trung gian (AC2), ngưỡng (AC1), rồi phép tính cuối (AC3).*

## Lời giải chương 5

### Câu 30

**Đáp án: a** · K1 · FL-5.1.6

Correct (a): the test pyramid supports the team in test automation and in test effort allocation, showing that different test objectives are supported by different levels of automation (section 5.1.6).<br>
*Đúng (a): test pyramid hỗ trợ đội trong test automation và phân bổ test effort, cho thấy các test objective khác nhau được hỗ trợ bởi các mức tự động hóa khác nhau (mục 5.1.6).*

b) wrong: risk-based ordering is test case prioritization (section 5.1.5).<br>
*b) sai: ưu tiên theo rủi ro là test case prioritization (mục 5.1.5).*

c) wrong: business facing / technology facing is the testing quadrants (section 5.1.7).<br>
*c) sai: business facing / technology facing là testing quadrants (mục 5.1.7).*

d) wrong: estimation based on ratios is an estimation technique (section 5.1.4).<br>
*d) sai: ước lượng theo tỉ lệ là estimation technique (mục 5.1.4).*

### Câu 31

**Đáp án: c** · K2 · FL-5.1.3

Correct (c): entry criteria are the preconditions for starting an activity; the availability of resources, including test data, is a typical entry criterion (section 5.1.3).<br>
*Đúng (c): entry criteria là điều kiện tiên quyết để bắt đầu một hoạt động; sẵn có nguồn lực, trong đó có test data, là entry criteria điển hình (mục 5.1.3).*

a) wrong: checking the test data at the end of a cycle does not prevent starting without data; the condition needed is for starting, not for ending.<br>
*a) sai: kiểm test data khi kết thúc chu kỳ không ngăn được việc bắt đầu test khi chưa có dữ liệu; điều kiện cần là để bắt đầu, không phải để kết thúc.*

b) wrong: the number of unresolved defects is an exit criterion (a measure of thoroughness); it does not prevent starting without data.<br>
*b) sai: số defect chưa xử lý là exit criteria (thước đo thoroughness), không ngăn được việc bắt đầu khi thiếu dữ liệu.*

d) wrong: the right type, "entry", but a level of requirements coverage is a measure of thoroughness and belongs to exit criteria.<br>
*d) sai: đúng loại "entry" nhưng mức requirements coverage là thước đo thoroughness, thuộc exit criteria.*

Tip: entry = resources, testware, initial quality of the test object; exit = thoroughness (coverage, open defects…) and yes/no criteria (all planned tests run…).<br>
*Mẹo: entry = nguồn lực, testware, chất lượng ban đầu của test object; exit = thoroughness (coverage, defect còn mở…) và tiêu chí có / không (đã chạy hết test theo kế hoạch…).*

### Câu 32

**Đáp án: c** · K2 · FL-5.2.2

Correct (c): only 3 (the algorithm draining the sensor batteries) concerns product quality, i.e. a product risk (section 5.2.2).<br>
*Đúng (c): chỉ 3 (thuật toán làm cạn pin cảm biến) liên quan tới chất lượng sản phẩm, tức product risk (mục 5.2.2).*

1 is a project risk: scope creep, in the technical issues group of project risks.<br>
*1 là project risk: scope creep, nhóm technical issues của project risk.*

2 is a project risk: poor tool support, also in the technical issues group of project risks.<br>
*2 là project risk: tool hỗ trợ kém, cũng thuộc technical issues của project risk.*

4 is a project risk: conflicts between teams, in the people issues group.<br>
*4 là project risk: xung đột giữa các đội, nhóm people issues.*

a, b, d) wrong: they include project risks.<br>
*a, b, d) sai: lẫn project risk.*

Trap: the word "technical" does not mean a product risk; scope creep and poor tool support are technical issues among project risks.<br>
*Bẫy: chữ "technical" không có nghĩa là product risk; scope creep và poor tool support là technical issues của project risk.*

### Câu 33

**Đáp án: d** · K2 · FL-5.2.4

Correct (d): taking out insurance so that another party bears the financial loss is risk transfer, a different response option, not risk mitigation by testing (section 5.2.4).<br>
*Đúng (d): mua bảo hiểm để bên khác chịu thiệt hại tài chính là risk transfer, một phương án phản ứng khác, không phải giảm rủi ro bằng testing (mục 5.2.4).*

a) wrong: choosing testers with the right experience and skills for the risk type is mitigation by testing.<br>
*a) sai: chọn tester có kinh nghiệm và kỹ năng phù hợp với loại rủi ro là mitigation by testing.*

b) wrong: applying the right level of independence of testing is mitigation by testing.<br>
*b) sai: áp dụng mức độc lập phù hợp của testing là mitigation by testing.*

c) wrong: performing reviews and static analysis is mitigation by testing.<br>
*c) sai: thực hiện review và static analysis là mitigation by testing.*

Tip: mitigation by testing includes: suitable testers, a suitable level of independence, reviews and static analysis, suitable test techniques and coverage levels, suitable test types, dynamic testing including regression testing.<br>
*Mẹo: các biện pháp mitigation by testing gồm: chọn tester phù hợp, mức độc lập phù hợp, review và static analysis, test technique và coverage phù hợp, test type phù hợp, dynamic testing kể cả regression.*

### Câu 34

**Đáp án: a** · K2 · FL-5.3.2

Correct (a): each audience needs different information in reports, and this affects the degree of formality and the frequency of reporting (section 5.3.2); the board needs a summary, the team needs daily details.<br>
*Đúng (a): mỗi đối tượng cần thông tin khác nhau trong báo cáo, và điều này ảnh hưởng tới mức độ chính thức và tần suất báo cáo (mục 5.3.2); ban giám đốc cần bản tóm tắt, đội cần chi tiết hằng ngày.*

b) wrong: the test completion report is prepared only at the end; during testing, the stakeholders still need progress reports to monitor and control.<br>
*b) sai: test completion report chỉ lập khi kết thúc; trong lúc test, các bên vẫn cần progress report để theo dõi và điều khiển.*

c) wrong: one formal template for every audience is exactly the cause of the problem.<br>
*c) sai: một mẫu chính thức cho mọi đối tượng chính là nguyên nhân của vấn đề.*

d) wrong: the board needs progress information to make decisions during testing, not only once the exit criteria are met.<br>
*d) sai: ban giám đốc cần thông tin tiến độ để ra quyết định trong lúc test, không chỉ khi đạt exit criteria.*

### Câu 35

**Đáp án: c** · K2 · FL-5.1.7

Correct (c): Q3 (business facing, critique the product) contains exploratory testing, usability testing and user acceptance testing; these tests are user-oriented and often manual (section 5.1.7).<br>
*Đúng (c): Q3 (business facing, critique the product) gồm exploratory testing, usability testing, user acceptance testing; các test này hướng người dùng và thường làm thủ công (mục 5.1.7).*

a) wrong: Q1 contains component tests and component integration tests.<br>
*a) sai: Q1 gồm component test và component integration test.*

b) wrong: Q2 contains functional tests, examples, user story tests, user experience prototypes, API testing and simulations; it supports the development team.<br>
*b) sai: Q2 gồm functional test, example, user story test, user experience prototype, API testing, simulation; hỗ trợ đội phát triển.*

d) wrong: Q4 contains smoke tests and non-functional tests (except usability).<br>
*d) sai: Q4 gồm smoke test và non-functional test (trừ usability).*

Tip: teachers trying the portal in realistic situations (UAT) and exploratory testing both evaluate the product from a business perspective: Q3.<br>
*Mẹo: giáo viên dùng thử trong tình huống thực tế (UAT) và exploratory testing đều đánh giá sản phẩm từ góc nhìn nghiệp vụ: Q3.*

### Câu 36

**Đáp án: b** · K3 · FL-5.1.4

Step 1, three-point (section 5.1.4): E = (a + 4m + b) / 6 = (900 + 4 × 1,050 + 1,500) / 6 = 6,600 / 6 = 1,100 person-days of development.<br>
*Bước 1, three-point (mục 5.1.4): E = (a + 4m + b) / 6 = (900 + 4 × 1 050 + 1 500) / 6 = 6 600 / 6 = 1 100 person-days phát triển.*

Step 2, ratio: in the previous project test / development = 240 / 800 = 0.3.<br>
*Bước 2, tỉ lệ: dự án trước test / phát triển = 240 / 800 = 0.3.*

Calculation: 1,100 × 0.3 = 330 person-days.<br>
*Tính: 1 100 × 0.3 = 330 person-days.*

Correct (b): 330.<br>
*Đúng (b): 330.*

a) wrong: 315 = 1,050 × 0.3, using the most likely value instead of E.<br>
*a) sai: 315 = 1 050 × 0.3, dùng giá trị most likely thay cho E.*

c) wrong: 345 = 1,150 × 0.3, using the simple average (900 + 1,050 + 1,500) / 3.<br>
*c) sai: 345 = 1 150 × 0.3, dùng trung bình cộng thường (900 + 1 050 + 1 500) / 3.*

d) wrong: 450 = 1,500 × 0.3, using the pessimistic value.<br>
*d) sai: 450 = 1 500 × 0.3, dùng giá trị pessimistic.*

### Câu 37

**Đáp án: d** · K3 · FL-5.1.5

Rule (section 5.1.5): run by risk level; if a high-risk test depends on a lower-risk test, the test it depends on runs first.<br>
*Quy tắc (mục 5.1.5): chạy theo risk level; test rủi ro cao phụ thuộc test rủi ro thấp thì chạy test bị phụ thuộc trước.*

Reasoning: the two High tests are TC6 (no dependency) and TC2 (it needs TC4, and TC4 needs TC5). Run TC6, then the chain TC5, TC4, TC2. Then Medium: TC3. Last: TC1.<br>
*Lập luận: hai test High là TC6 (không phụ thuộc) và TC2 (cần TC4, mà TC4 cần TC5). Chạy TC6, rồi chuỗi TC5, TC4, TC2. Sau đó Medium: TC3. Cuối: TC1.*

Correct (d): TC6, TC5, TC4, TC2, TC3, TC1.<br>
*Đúng (d): TC6, TC5, TC4, TC2, TC3, TC1.*

a) wrong: TC2 runs before TC5 and TC4, which violates the dependency.<br>
*a) sai: TC2 chạy trước TC5, TC4, vi phạm phụ thuộc.*

b) wrong: TC3 (Medium) runs before TC2 (High), although TC2 could run earlier.<br>
*b) sai: TC3 (Medium) chạy trước TC2 (High) dù TC2 có thể chạy sớm hơn.*

c) wrong: TC3 (Medium) runs before TC4 and TC2; TC4 must run early because TC2 (High) depends on it.<br>
*c) sai: TC3 (Medium) chạy trước TC4 và TC2; TC4 phải chạy sớm vì TC2 (High) phụ thuộc nó.*

### Câu 38

**Đáp án: b** · K3 · FL-5.5.1

Severity (the degree of impact, section 5.5): wrong grades are stored in the archive and there is no workaround → High according to the project rules.<br>
*Severity (mức tác động, mục 5.5): lưu sai điểm vào kho lưu trữ, không có cách khắc phục → High theo quy tắc của dự án.*

Priority (the urgency to fix): the function is used only in August, not during next week's exam period → priority 2.<br>
*Priority (mức khẩn cấp phải sửa): chức năng chỉ dùng vào tháng 8, không dùng trong kỳ thi tuần sau → priority 2.*

Correct (b): severity High, priority 2.<br>
*Đúng (b): severity High, priority 2.*

a) wrong: a high severity does not imply priority 1; the priority rule is based on when the function is used.<br>
*a) sai: severity cao không kéo theo priority 1; quy tắc priority dựa vào thời điểm chức năng được dùng.*

c, d) wrong: Medium applies only when a workaround exists.<br>
*c, d) sai: Medium chỉ áp dụng khi có workaround.*

Tip: severity and priority are independent; read the project rules in the question carefully and apply each criterion separately.<br>
*Mẹo: severity và priority độc lập nhau; đọc kỹ quy tắc của dự án trong đề và áp dụng từng tiêu chí riêng.*

## Lời giải chương 6

### Câu 39

**Đáp án: b** · K2 · FL-6.1.1

Correct (b): any tool that assists in testing is a test tool in the context of testing; the syllabus itself uses a spreadsheet as an example (section 6.1).<br>
*Đúng (b): bất kỳ công cụ nào hỗ trợ testing đều là test tool trong bối cảnh testing; syllabus lấy ví dụ chính bảng tính (mục 6.1).*

a) wrong: it does not need to be designed specifically for testing.<br>
*a) sai: không cần được thiết kế riêng cho testing.*

c) wrong: it does not need to run automated tests to be a test tool.<br>
*c) sai: không cần chạy test tự động mới là test tool.*

d) wrong: static testing tools support reviews and static analysis; the spreadsheet here is used to manage test cases, requirements and results.<br>
*d) sai: static testing tools hỗ trợ review và static analysis; bảng tính ở đây dùng để quản lý test case, requirement, kết quả.*

### Câu 40

**Đáp án: a** · K1 · FL-6.2.1

Correct (a): using open-source software that may be abandoned and no longer updated is a risk of test automation (section 6.2).<br>
*Đúng (a): dùng phần mềm mã nguồn mở có thể bị bỏ rơi, không còn bản cập nhật, là một rủi ro của test automation (mục 6.2).*

b) wrong: unrealistic expectations are a different risk, not matching the scenario.<br>
*b) sai: kỳ vọng phi thực tế là rủi ro khác, không khớp tình huống.*

c) wrong: a wrong estimate of the script maintenance effort is not what happened here.<br>
*c) sai: ước lượng sai effort bảo trì script không phải điều đã xảy ra ở đây.*

d) wrong: relying on the tool too much and ignoring critical thinking is a different risk.<br>
*d) sai: phụ thuộc tool quá mức, bỏ qua tư duy phản biện là rủi ro khác.*

