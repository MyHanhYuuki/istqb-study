# Đáp án đề thi thử CTFL số 05

Bảng đáp án, bảng chấm theo chương và lời giải từng câu của [đề 05](de-05.md), giải thích dẫn mục syllabus CTFL v4.0.1.

- **Cách chấm**: mỗi câu 1 điểm; câu chọn hai (15, 35) phải đúng cả hai lựa chọn
- **Điểm đỗ**: 26/40; mục tiêu trước khi đăng ký thi là ≥ 32/40
- **Chương dưới 70 %**: đưa vào buổi ôn tiếp theo, ghi câu sai vào [sổ tay lỗi sai](../so-tay-loi-sai.md)
- **Ghi điểm**: bảng "Thi thử" trong [tiến độ](../tien-do.md)

## Bảng đáp án

| Câu | Đáp án | LO | K |
|---|---|---|---|
| 1 | b | FL-1.2.1 | K2 |
| 2 | a | FL-1.2.2 | K1 |
| 3 | c | FL-1.3.1 | K2 |
| 4 | d | FL-1.4.1 | K2 |
| 5 | a | FL-1.4.3 | K2 |
| 6 | c | FL-1.4.5 | K2 |
| 7 | b | FL-1.5.1 | K2 |
| 8 | d | FL-1.5.2 | K1 |
| 9 | a | FL-2.1.2 | K1 |
| 10 | c | FL-2.1.3 | K1 |
| 11 | b | FL-2.1.6 | K2 |
| 12 | d | FL-2.2.1 | K2 |
| 13 | a | FL-2.2.2 | K2 |
| 14 | c | FL-2.3.1 | K2 |
| 15 | a, d | FL-3.1.2 | K2 |
| 16 | b | FL-3.2.1 | K1 |
| 17 | a | FL-3.2.2 | K2 |
| 18 | c | FL-3.2.3 | K1 |
| 19 | d | FL-4.1.1 | K2 |
| 20 | b | FL-4.2.1 | K3 |
| 21 | a | FL-4.2.2 | K3 |
| 22 | c | FL-4.2.3 | K3 |
| 23 | c | FL-4.2.4 | K3 |
| 24 | d | FL-4.3.1 | K2 |
| 25 | b | FL-4.3.3 | K2 |
| 26 | a | FL-4.4.1 | K2 |
| 27 | d | FL-4.4.3 | K2 |
| 28 | c | FL-4.5.1 | K2 |
| 29 | b | FL-4.5.3 | K3 |
| 30 | b | FL-5.1.1 | K2 |
| 31 | d | FL-5.1.2 | K1 |
| 32 | a | FL-5.1.4 | K3 |
| 33 | a | FL-5.1.5 | K3 |
| 34 | c | FL-5.1.7 | K2 |
| 35 | b, e | FL-5.2.3 | K2 |
| 36 | a | FL-5.3.3 | K2 |
| 37 | d | FL-5.4.1 | K2 |
| 38 | b | FL-5.5.1 | K3 |
| 39 | b | FL-6.1.1 | K2 |
| 40 | d | FL-6.2.1 | K1 |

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

**Đáp án: b** · K2 · FL-1.2.1

Correct (b): testing provides a cost-effective means of detecting defects; the defects are removed by debugging (a non-testing activity), so testing contributes indirectly to the higher quality of the test object (section 1.2.1).<br>
*Đúng (b): testing là cách phát hiện defect hiệu quả về chi phí; defect được gỡ bỏ bằng debugging (hoạt động không phải testing), nên testing góp phần gián tiếp vào chất lượng cao hơn của test object (mục 1.2.1).*

a) wrong: testers do not remove defects; removing defects is debugging, and the contribution of testing to quality is indirect.<br>
*a) sai: tester không gỡ defect; gỡ defect là debugging, và đóng góp của testing vào chất lượng là gián tiếp.*

c) wrong: testing cannot prove that no defects remain (principle 1, section 1.3).<br>
*c) sai: testing không chứng minh được không còn defect (nguyên tắc 1, mục 1.3).*

d) wrong: testers indirectly represent users, but that does not replace acceptance testing.<br>
*d) sai: tester đại diện gián tiếp cho người dùng, nhưng điều đó không thay thế acceptance testing.*

Tip: "detect" is the job of testing, "remove" is the job of debugging; the word "indirectly" signals the right answer.<br>
*Mẹo: "detect" là việc của testing, "remove" là việc của debugging; chữ "indirectly" là dấu hiệu của đáp án đúng.*

### Câu 2

**Đáp án: a** · K1 · FL-1.2.2

Correct (a): testing is a major form of quality control; other forms include formal methods (model checking, proof of correctness), simulation and prototyping (section 1.2.2).<br>
*Đúng (a): testing là một dạng chính của quality control; các dạng khác gồm formal methods (model checking, proof of correctness), simulation và prototyping (mục 1.2.2).*

b, c, d wrong: defining a standard process, training people to follow the process and auditing process compliance are all process-oriented and preventive, i.e. QA, not quality control.<br>
*b, c, d sai: định nghĩa quy trình chuẩn, đào tạo theo quy trình, audit việc tuân thủ quy trình đều hướng quy trình, mang tính phòng ngừa, tức là QA chứ không phải quality control.*

Tip: QC is product-oriented and corrective (checking what was produced); QA is process-oriented and preventive (doing things the right way to produce a good product).<br>
*Mẹo: QC hướng sản phẩm, khắc phục (kiểm cái đã làm ra); QA hướng quy trình, phòng ngừa (làm đúng cách để ra sản phẩm tốt).*

### Câu 3

**Đáp án: c** · K2 · FL-1.3.1

Correct (c): testing shows the presence of defects but cannot prove their absence; even when all tests pass, testing only reduces the probability of undiscovered defects remaining (section 1.3, principle 1).<br>
*Đúng (c): testing cho thấy có defect, nhưng không chứng minh được không còn defect; kể cả khi mọi test pass, testing chỉ giảm xác suất còn defect chưa phát hiện (mục 1.3, nguyên tắc 1).*

a) wrong: the absence-of-defects fallacy says that a thoroughly verified system may still not meet the users' needs; it is a common trap because the name sounds similar.<br>
*a) sai: absence-of-defects fallacy nói về việc hệ thống đã được verify kỹ vẫn có thể không đáp ứng nhu cầu người dùng; đây là bẫy hay gặp vì tên nghe giống.*

b) wrong: exhaustive testing is impossible means not every combination can be tested, so tests are selected by techniques and risk; 420 tests are indeed not exhaustive, but what is directly contradicted is "proven no defects", the exact wording of principle 1.<br>
*b) sai: exhaustive testing is impossible nói về việc không thể test mọi tổ hợp, nên cần chọn test theo kỹ thuật và rủi ro; 420 test đúng là không vét cạn, nhưng điều bị phủ nhận trực tiếp là "proven no defects", đúng chữ của nguyên tắc 1.*

d) wrong: tests wear out says that a suite repeated many times finds few new defects.<br>
*d) sai: tests wear out nói về bộ test lặp lại nhiều lần thì ít tìm được defect mới.*

Tip: "proven to contain no defects" → principle 1; "no defects but users unhappy" → absence-of-defects fallacy.<br>
*Mẹo: "proven to contain no defects" → nguyên tắc 1; "no defects but users unhappy" → absence-of-defects fallacy.*

### Câu 4

**Đáp án: d** · K2 · FL-1.4.1

Correct (d): assembling test procedures into test suites belongs to test implementation, together with creating testware such as test data, writing test scripts and arranging the execution schedule (section 1.4.1).<br>
*Đúng (d): gom test procedure thành test suite thuộc test implementation, cùng với tạo testware như test data, viết test script và xếp lịch chạy (mục 1.4.1).*

a) wrong: identifying coverage items belongs to test design.<br>
*a) sai: xác định coverage item thuộc test design.*

b) wrong: defining and prioritizing test conditions belongs to test analysis.<br>
*b) sai: định nghĩa và ưu tiên test condition thuộc test analysis.*

c) wrong: comparing actual results with expected results belongs to test execution.<br>
*c) sai: so sánh kết quả thực tế với kết quả mong đợi thuộc test execution.*

Tip: analysis = "what to test" (test conditions); design = "how to test" (test cases, coverage items); implementation = getting ready to run (procedures, scripts, data, schedule, environment).<br>
*Mẹo: analysis = "what to test" (test condition); design = "how to test" (test case, coverage item); implementation = chuẩn bị để chạy (procedure, script, data, schedule, môi trường).*

### Câu 5

**Đáp án: a** · K2 · FL-1.4.3

Correct (a): work products of test monitoring and test control include test progress reports, documentation of control directives and risk information (section 1.4.3); reprioritizing tests is an example of a control directive (section 5.3).<br>
*Đúng (a): work product của test monitoring và test control gồm test progress report, tài liệu control directive và thông tin về rủi ro (mục 1.4.3); sắp xếp lại ưu tiên test là ví dụ control directive (mục 5.3).*

b) wrong: entry criteria and exit criteria are work products of test planning.<br>
*b) sai: entry criteria và exit criteria là work product của test planning.*

c) wrong: test charters are work products of test design.<br>
*c) sai: test charter là work product của test design.*

d) wrong: test logs are work products of test execution.<br>
*d) sai: test log là work product của test execution.*

### Câu 6

**Đáp án: c** · K2 · FL-1.4.5

Correct (c): in Agile, some test management tasks may be handled by the Agile team; tasks that span several teams or the whole organization may be performed by test managers outside the development team (section 1.4.5).<br>
*Đúng (c): trong Agile, một số việc của test management role có thể do nhóm Agile đảm nhận; việc trải qua nhiều nhóm hoặc toàn tổ chức có thể do test manager ở ngoài nhóm phát triển thực hiện (mục 1.4.5).*

a) wrong: the test management role does not disappear; it is only distributed differently.<br>
*a) sai: test management role không biến mất, chỉ được phân bổ khác đi.*

b) wrong: the test management role can be taken by a team leader, a development manager and so on, not only a test manager.<br>
*b) sai: test management role có thể do team leader, development manager… đảm nhận, không chỉ test manager.*

d) wrong: test planning belongs to the test management role; the testing role focuses on test analysis, design, implementation and execution.<br>
*d) sai: test planning thuộc test management role; testing role tập trung vào test analysis, design, implementation, execution.*

### Câu 7

**Đáp án: b** · K2 · FL-1.5.1

Correct (b): using tools (an API, a script) to create data is technical knowledge, which increases the efficiency of testing, for example by using appropriate test tools (section 1.5.1).<br>
*Đúng (b): dùng công cụ (API, script) để tạo dữ liệu là technical knowledge, giúp tăng efficiency của testing, ví dụ nhờ dùng test tool phù hợp (mục 1.5.1).*

a) wrong: testing knowledge increases effectiveness through test techniques; the scenario applies no test design technique.<br>
*a) sai: testing knowledge tăng effectiveness nhờ test technique; tình huống không áp dụng kỹ thuật thiết kế test.*

c) wrong: domain knowledge helps to understand and communicate with end users and business representatives.<br>
*c) sai: domain knowledge giúp hiểu và giao tiếp với người dùng cuối, business representative.*

d) wrong: thoroughness and carefulness help to find hard-to-find defects; the scenario is about saving time.<br>
*d) sai: thoroughness, cẩn thận giúp tìm defect khó phát hiện; tình huống là tiết kiệm thời gian.*

Tip: the syllabus pairs them: testing knowledge → effectiveness; technical knowledge → efficiency.<br>
*Mẹo: syllabus ghép cặp: testing knowledge → effectiveness; technical knowledge → efficiency.*

### Câu 8

**Đáp án: d** · K1 · FL-1.5.2

Correct (d): in the whole team approach, team members share the same workspace (physical or virtual), because co-location facilitates communication and interaction (section 1.5.2).<br>
*Đúng (d): trong whole team approach, các thành viên dùng chung không gian làm việc (thật hoặc ảo), vì làm việc cùng chỗ giúp giao tiếp và tương tác tốt hơn (mục 1.5.2).*

a) wrong: everyone in the team is responsible for quality.<br>
*a) sai: mọi người trong nhóm cùng chịu trách nhiệm về chất lượng.*

b) wrong: testers work closely with business representatives, for example to help them create suitable acceptance tests.<br>
*b) sai: tester hợp tác chặt với business representative, ví dụ giúp họ tạo acceptance test phù hợp.*

c) wrong: on the contrary, safety-critical systems may need a high level of independence, so the whole team approach is not always appropriate.<br>
*c) sai: ngược lại, với hệ thống safety-critical có thể cần mức độc lập cao, nên whole team approach không phải lúc nào cũng phù hợp.*

## Lời giải chương 2

### Câu 9

**Đáp án: a** · K1 · FL-2.1.2

Correct (a): "for every development activity there is a corresponding test activity", so that all development activities are subject to quality control (section 2.1.2).<br>
*Đúng (a): "mỗi hoạt động phát triển có một hoạt động test tương ứng" để mọi hoạt động phát triển đều được quality control (mục 2.1.2).*

b) wrong: avoiding redundancy is the purpose of another practice: each test level has its own objectives.<br>
*b) sai: tránh dư thừa là mục đích của thực hành khác: mỗi test level có mục tiêu riêng.*

c) wrong: reviewing drafts early is another practice (supporting shift left), not the purpose of the practice asked about.<br>
*c) sai: review bản nháp sớm là một thực hành khác (hỗ trợ shift left), không phải mục đích của thực hành được hỏi.*

d) wrong: test execution needs executable code; the good practice is to start test analysis and design early, not execution.<br>
*d) sai: test execution cần code chạy được; thực hành tốt là bắt đầu test analysis và design sớm, không phải execution.*

Tip: learn the "practice → reason" pairs: corresponding activity → quality control; different objectives → no redundancy; early analysis and design → early testing; reviewing drafts → shift left.<br>
*Mẹo: thuộc cặp "thực hành → lý do": corresponding activity → quality control; different objectives → không dư thừa; analysis và design sớm → early testing; review bản nháp → shift left.*

### Câu 10

**Đáp án: c** · K1 · FL-2.1.3

Correct (c): BDD expresses the desired behavior with easy-to-understand natural-language test cases (usually Given/When/Then), which are then automatically translated into executable tests (section 2.1.3).<br>
*Đúng (c): BDD diễn tả hành vi mong muốn bằng test case ngôn ngữ tự nhiên dễ hiểu (thường Given/When/Then), sau đó test case được tự động chuyển thành test chạy được (mục 2.1.3).*

a) wrong: writing the test first, coding until it passes and then refactoring both is characteristic of TDD.<br>
*a) sai: viết test trước, code cho test pass rồi refactor cả hai là đặc trưng của TDD.*

b) wrong: ATDD goes the other way: tests are derived from acceptance criteria.<br>
*b) sai: ATDD đi theo chiều ngược lại: test được suy ra từ acceptance criteria.*

d) wrong: tests from test-first approaches can be kept as automated tests for future changes, not run manually only once.<br>
*d) sai: test của các cách tiếp cận test-first có thể giữ lại làm test tự động cho các lần sửa sau, không chỉ chạy tay một lần.*

### Câu 11

**Đáp án: b** · K2 · FL-2.1.6

Correct (b): jointly reviewing how test scripts are written and maintained, removing duplicated steps and outdated data is "increased quality of testware (by jointly reviewing the test processes)" (section 2.1.6).<br>
*Đúng (b): cùng xem lại cách viết và bảo trì test script, bỏ bước trùng và dữ liệu cũ là "increased quality of testware (by jointly reviewing the test processes)" (mục 2.1.6).*

a) wrong: test basis quality improves when deficiencies in requirements are addressed; here the team fixes testware, not requirements.<br>
*a) sai: chất lượng test basis tăng khi thiếu sót trong requirement được xử lý; ở đây nhóm sửa testware, không sửa requirement.*

c) wrong: higher independence is not a benefit of retrospectives.<br>
*c) sai: tăng mức độc lập không phải lợi ích của retrospective.*

d) wrong: retrospectives do not reduce the need for confirmation testing.<br>
*d) sai: retrospective không làm giảm nhu cầu confirmation testing.*

### Câu 12

**Đáp án: d** · K2 · FL-2.2.1

Correct (d): system testing focuses on the overall behavior of the whole system, including end-to-end tasks and non-functional characteristics such as usability, in a representative environment; simulations may replace subsystems, and it is often performed by an independent test team (section 2.2.1).<br>
*Đúng (d): system testing tập trung vào hành vi tổng thể của cả hệ thống, gồm các tác vụ end-to-end và đặc tính phi chức năng như usability, trong môi trường đại diện; có thể dùng mô phỏng thay cho hệ thống con, và thường do nhóm test độc lập thực hiện (mục 2.2.1).*

a) wrong: component integration testing checks the interfaces between components, not end-to-end tasks.<br>
*a) sai: component integration testing kiểm giao tiếp giữa các component, không phải tác vụ end-to-end.*

b) wrong: system integration testing checks interfaces with external systems; here the external service has been replaced by a simulation, so the real interface is not tested.<br>
*b) sai: system integration testing kiểm interface với hệ thống ngoài; ở đây dịch vụ ngoài đã được thay bằng simulation, nên interface thật không được test.*

c) wrong: acceptance testing focuses on validation and readiness for deployment, ideally performed by the intended users, not an independent test team.<br>
*c) sai: acceptance testing tập trung vào validation và sẵn sàng triển khai, lý tưởng do người dùng dự kiến thực hiện, không phải nhóm test độc lập.*

Tip: seeing an "external service" does not necessarily mean system integration; check whether the service is tested for real or simulated.<br>
*Mẹo: thấy "external service" chưa chắc là system integration; xem dịch vụ đó được test thật hay bị mô phỏng.*

### Câu 13

**Đáp án: a** · K2 · FL-2.2.2

Correct (a): many non-functional tests are derived from functional tests: the same functional test is used but an additional non-functional constraint is checked, for example that the function runs within a specified time (section 2.2.2).<br>
*Đúng (a): nhiều non-functional test được suy ra từ functional test: dùng cùng test chức năng nhưng kiểm thêm một ràng buộc phi chức năng, ví dụ chức năng chạy trong thời gian quy định (mục 2.2.2).*

b) wrong: what is additionally checked is "how well" (time), not "what".<br>
*b) sai: điều được kiểm thêm là "how well" (thời gian), không phải "what".*

c) wrong: white-box testing derives tests from the internal structure; measuring response time is black-box, non-functional.<br>
*c) sai: white-box suy test từ cấu trúc bên trong; đo thời gian phản hồi là black-box, non-functional.*

d) wrong: the test has been extended with a new check; regression testing checks for side effects after a change, which is not what this test is.<br>
*d) sai: test đã được bổ sung điều kiện kiểm mới; regression testing là kiểm tác dụng phụ sau thay đổi, không phải loại test này.*

### Câu 14

**Đáp án: c** · K2 · FL-2.3.1

Correct (c): testing a change to an operational system includes evaluating whether the change was implemented successfully and checking for regressions in the unchanged parts (usually most of the system) (section 2.3).<br>
*Đúng (c): test thay đổi trên hệ thống đang vận hành gồm đánh giá việc triển khai thay đổi có thành công không và kiểm regression ở phần không đổi (thường là phần lớn hệ thống) (mục 2.3).*

a) wrong: it skips regression testing of the unchanged parts.<br>
*a) sai: bỏ qua regression ở phần không đổi.*

b) wrong: the scope of maintenance testing depends on the degree of risk of the change, the size of the system and the size of the change.<br>
*b) sai: phạm vi maintenance testing phụ thuộc mức rủi ro của thay đổi, kích thước hệ thống và kích thước thay đổi.*

d) wrong: a change required by law is still a modification, a trigger of maintenance testing.<br>
*d) sai: thay đổi do luật vẫn là modification, một trigger của maintenance testing.*

## Lời giải chương 3

### Câu 15

**Đáp án: a, d** · K2 · FL-3.1.2

Correct (a): early static testing creates a shared understanding among stakeholders and improves communication (section 3.1.2).<br>
*Đúng (a): static testing sớm tạo được hiểu biết chung giữa các stakeholder, cải thiện giao tiếp (mục 3.1.2).*

Correct (d): when the written requirements are verified, stakeholders can check that they describe their actual needs (section 3.1.2).<br>
*Đúng (d): khi verify requirement đã viết, stakeholder kiểm được requirement có mô tả đúng nhu cầu thực của họ không (mục 3.1.2).*

b) wrong: response time depends on running code and can only be measured by dynamic testing (section 3.1.3).<br>
*b) sai: thời gian phản hồi phụ thuộc việc chạy code, chỉ dynamic testing đo được (mục 3.1.3).*

c) wrong: a review cannot prove that no defects remain.<br>
*c) sai: review không chứng minh được không còn defect.*

e) wrong: static and dynamic testing complement each other; system testing is still needed.<br>
*e) sai: static và dynamic testing bổ sung cho nhau; system testing vẫn cần.*

### Câu 16

**Đáp án: b** · K1 · FL-3.2.1

Correct (b): frequent stakeholder feedback helps to prevent misunderstood requirements and to implement changes earlier, and as a result the development team improves its understanding of what it is building (section 3.2.1).<br>
*Đúng (b): phản hồi thường xuyên của stakeholder giúp ngăn hiểu sai requirement, đưa thay đổi vào sớm, và nhờ đó nhóm phát triển hiểu rõ hơn thứ mình đang xây dựng (mục 3.2.1).*

a) wrong: frequent feedback helps requirement changes to be understood and implemented earlier; it does not stop requirements from changing.<br>
*a) sai: phản hồi thường xuyên giúp thay đổi requirement được hiểu và thực hiện sớm hơn, không làm requirement ngừng thay đổi.*

c) wrong: viewing increments does not replace test levels.<br>
*c) sai: xem increment không thay thế các test level.*

d) wrong: feedback does not transfer responsibility for defects to the stakeholders.<br>
*d) sai: phản hồi không chuyển trách nhiệm về defect sang stakeholder.*

Tip: without feedback, the product can drift from the stakeholders' vision, causing costly rework, missed deadlines, blame games and even project failure.<br>
*Mẹo: thiếu phản hồi thì sản phẩm dễ lệch tầm nhìn của stakeholder, gây làm lại tốn kém, trễ hạn, đổ lỗi, thậm chí thất bại dự án.*

### Câu 17

**Đáp án: a** · K2 · FL-3.2.2

Correct (a): in planning, the scope of the review is defined, including the purpose, the work product, the quality characteristics to evaluate, the areas to focus on, the exit criteria, supporting information, and the effort and timeframes (section 3.2.2).<br>
*Đúng (a): ở planning, xác định phạm vi review gồm mục đích, work product, đặc tính chất lượng cần đánh giá, vùng tập trung, exit criteria, thông tin hỗ trợ, effort và khung thời gian (mục 3.2.2).*

b) wrong: review initiation makes sure everyone and everything is ready: everyone can access the work product, understands their role and has received all materials.<br>
*b) sai: review initiation bảo đảm mọi người và mọi thứ sẵn sàng: ai cũng truy cập được work product, hiểu vai trò, nhận đủ tài liệu.*

c) wrong: individual review is each reviewer evaluating the work product and logging anomalies.<br>
*c) sai: individual review là từng reviewer đánh giá và ghi anomaly.*

d) wrong: communication and analysis is analyzing and discussing anomalies and deciding their status and actions.<br>
*d) sai: communication and analysis là phân tích, thảo luận anomaly, quyết định trạng thái và hành động.*

Tip: "exit criteria, effort, timeframe" → planning; "access, role, materials" → initiation.<br>
*Mẹo: có "exit criteria, effort, timeframe" → planning; có "access, role, materials" → initiation.*

### Câu 18

**Đáp án: c** · K1 · FL-3.2.3

Correct (c): the moderator (facilitator) ensures the effective running of review meetings: mediation, time management, and a safe environment in which everyone can speak freely (section 3.2.3).<br>
*Đúng (c): moderator (facilitator) bảo đảm buổi họp review chạy hiệu quả: hòa giải, quản lý thời gian, môi trường an toàn để mọi người nói thẳng (mục 3.2.3).*

a) wrong: the review leader takes overall responsibility and decides who is involved and when and where the review takes place.<br>
*a) sai: review leader chịu trách nhiệm chung, quyết định ai tham gia, tổ chức khi nào, ở đâu.*

b) wrong: the manager decides what is reviewed and provides resources.<br>
*b) sai: manager quyết định review cái gì và cấp nguồn lực.*

d) wrong: the scribe collates anomalies and records review information.<br>
*d) sai: scribe tổng hợp anomaly và ghi lại thông tin review.*

## Lời giải chương 4

### Câu 19

**Đáp án: d** · K2 · FL-4.1.1

Correct (d): black-box techniques are based on specified behavior and can be used as soon as requirements exist; experience-based techniques rely on the tester's knowledge and experience. White-box techniques depend on how the software is designed, so they can only be applied after the design or implementation exists (section 4.1).<br>
*Đúng (d): black-box dựa trên hành vi đặc tả, dùng được ngay khi có requirement; experience-based dựa trên kiến thức, kinh nghiệm của tester. White-box phụ thuộc cách phần mềm được thiết kế, nên chỉ tạo được sau khi có design hoặc implementation (mục 4.1).*

a, b, c wrong: they all include white-box techniques, while the feature has no design or code yet.<br>
*a, b, c sai: đều có white-box, trong khi feature chưa có design và code.*

Tip: "before design and implementation" signals that white-box techniques are ruled out.<br>
*Mẹo: "before design and implementation" là tín hiệu loại white-box.*

### Câu 20

**Đáp án: b** · K3 · FL-4.2.1

Partitions (section 4.2.1): P1 ≤ 0, P2 1–1,000, P3 1,001–10,000, P4 10,001–50,000, P5 > 50,000. 5 partitions in total.<br>
*Phân vùng (mục 4.2.1): P1 ≤ 0, P2 1–1,000, P3 1,001–10,000, P4 10,001–50,000, P5 > 50,000. Tổng 5 phân vùng.*

Values: 500 → P2; 1,000 → P2; 5,000 → P3; 10,000 → P3; 60,000 → P5.<br>
*Giá trị: 500 → P2; 1,000 → P2; 5,000 → P3; 10,000 → P3; 60,000 → P5.*

Correct (b): P2, P3 and P5 are covered = 3/5 = 60%.<br>
*Đúng (b): phủ P2, P3, P5 = 3/5 = 60 %.*

a) wrong: 40% is 2/5, missing one covered partition.<br>
*a) sai: 40 % là 2/5, bỏ sót một phân vùng đã phủ.*

c) wrong: 80% results from putting 10,000 into P4 by mistake (10,000 still belongs to 1,001–10,000).<br>
*c) sai: 80 % nếu xếp nhầm 10,000 vào P4 (10,000 vẫn thuộc 1,001–10,000).*

d) wrong: there is no value for P1 or P4.<br>
*d) sai: không có giá trị nào cho P1 và P4.*

Trap: a value exactly at the upper boundary of a partition (1,000; 10,000) still belongs to that partition.<br>
*Bẫy: giá trị nằm đúng ở biên trên của phân vùng (1,000; 10,000) vẫn thuộc phân vùng đó.*

### Câu 21

**Đáp án: a** · K3 · FL-4.2.2

```mermaid
flowchart LR
    A["Free: 0 ... 3"] --- B["2.00 EUR: 4 ... 10"] --- C["4.00 EUR: 11 ... 20"] --- D["Not available: 21 ..."]
```

Diagram labels: Free; Not available.<br>
*Nhãn trong sơ đồ: Free = miễn phí; Not available = không giao hàng.*

Coverage items of 2-value BVA (section 4.2.2): the boundary values 0, 3, 4, 10, 11, 20, 21. The distance cannot be negative, so 0 is the edge of the domain with no neighbor −1; the last partition has no upper boundary (the convention of sample exam B, question 21).<br>
*Coverage item 2-value BVA (mục 4.2.2): các giá trị biên 0, 3, 4, 10, 11, 20, 21. Khoảng cách không âm nên 0 là mép miền, không có hàng xóm −1; phân vùng cuối không có biên trên (quy ước theo đề mẫu B câu 21).*

Already tested: 0, 4, 10, 21. 3, 11 and 20 are missing.<br>
*Đã test: 0, 4, 10, 21. Còn thiếu 3, 11, 20.*

Correct (a): 3, 11, 20 is the minimum set.<br>
*Đúng (a): 3, 11, 20 là bộ tối thiểu.*

b) wrong: 11 is missing; 22 is not a boundary value.<br>
*b) sai: thiếu 11; 22 không phải giá trị biên.*

c) wrong: complete, but 2 is extra (a 3-value neighbor), so it is not minimal.<br>
*c) sai: đủ nhưng thừa 2 (hàng xóm của 3-value), không tối thiểu.*

d) wrong: complete, but 5 and 9 are extra, so it is not minimal.<br>
*d) sai: đủ nhưng thừa 5 và 9, không tối thiểu.*

### Câu 22

**Đáp án: c** · K3 · FL-4.2.3

Comparison (section 4.2.3):<br>
*Đối chiếu (mục 4.2.3):*

- a: registered, no unpaid fee, appointment in 3 days → R4, expected "Booking confirmed", not confirmation by phone.<br>
  *a: đã đăng ký, không nợ phí, hẹn sau 3 ngày → R4, mong đợi "Booking confirmed", không phải xác nhận qua điện thoại.*
- b: not registered → R1 (C2 and C3 are "–"), expected "Booking rejected".<br>
  *b: chưa đăng ký → R1 (C2, C3 là "–"), mong đợi "Booking rejected".*
- c: registered, unpaid fee → R2 (C3 is "–"), "Booking rejected": correct.<br>
  *c: đã đăng ký, còn nợ phí → R2 (C3 là "–"), "Booking rejected": đúng.*
- d: registered, no unpaid fee, appointment within 6 hours → R3, expected "Confirmation by phone required".<br>
  *d: đã đăng ký, không nợ phí, hẹn trong 6 giờ → R3, mong đợi "Confirmation by phone required".*

Tip: for each option, go down from C1 and stop as soon as only one column matches; skip "–" cells.<br>
*Mẹo: với mỗi lựa chọn, đi từ C1 xuống, dừng ngay khi chỉ còn một cột khớp; ô "–" bỏ qua.*

### Câu 23

**Đáp án: c** · K3 · FL-4.2.4

Valid transitions (section 4.2.4): T1 Placed → Accepted (restaurantAccepts), T2 Placed → Cancelled (customerCancels), T3 Accepted → PickedUp (courierPicksUp), T4 Accepted → Cancelled (restaurantCancels), T5 PickedUp → Accepted (courierDropsOut), T6 PickedUp → Delivered (courierDelivers). 6 in total.<br>
*Valid transition (mục 4.2.4): T1 Placed → Accepted (restaurantAccepts), T2 Placed → Cancelled (customerCancels), T3 Accepted → PickedUp (courierPicksUp), T4 Accepted → Cancelled (restaurantCancels), T5 PickedUp → Accepted (courierDropsOut), T6 PickedUp → Delivered (courierDelivers). Tổng 6.*

TC1: T1, T3, T6. TC2: T1, T3, T5, T4. TC3: T1, then an attempt of customerCancels in Accepted, which is an invalid transition and covers no new valid transition.<br>
*TC1: T1, T3, T6. TC2: T1, T3, T5, T4. TC3: T1, rồi thử customerCancels ở Accepted, là invalid transition, không phủ valid transition nào mới.*

Correct (c): T1, T3, T4, T5, T6 are covered = 5/6 ≈ 83%. T2 is missing.<br>
*Đúng (c): phủ T1, T3, T4, T5, T6 = 5/6 ≈ 83 %. Thiếu T2.*

a) wrong: 50% = 3/6, counting only TC1.<br>
*a) sai: 50 % = 3/6, chỉ tính TC1.*

b) wrong: 67% = 4/6, missing one transition of TC2.<br>
*b) sai: 67 % = 4/6, bỏ sót một transition của TC2.*

d) wrong: 100% results from mistaking customerCancels in TC3 for T2; T2 only starts from Placed.<br>
*d) sai: 100 % nếu nhầm customerCancels trong TC3 là T2; T2 chỉ xuất phát từ Placed.*

Trap: the same event name in a different state is a different transition; an event not defined for the current state is an invalid transition.<br>
*Bẫy: cùng tên event nhưng ở trạng thái khác là transition khác; event không có trong trạng thái hiện tại là invalid transition.*

### Câu 24

**Đáp án: d** · K2 · FL-4.3.1

Analysis: with 400 / 10 = 40 > 30, the test runs every line 1–7 and reaches 100% statement coverage; the false branch of line 4 has not run, so 100% branch coverage is not reached.<br>
*Phân tích: với 400 / 10 = 40 > 30, test chạy mọi dòng 1–7, đạt 100 % statement coverage; nhánh false của dòng 4 chưa chạy, nên chưa đạt 100 % branch coverage.*

Correct (d): executing a statement does not guarantee that every defect is detected, for example a data-dependent defect such as division by zero only shows when the denominator is 0 (section 4.3.1).<br>
*Đúng (d): chạy một statement không bảo đảm phát hiện mọi defect, ví dụ defect phụ thuộc dữ liệu như chia cho 0 chỉ lộ khi mẫu số bằng 0 (mục 4.3.1).*

a) wrong: line 3 was executed.<br>
*a) sai: dòng 3 đã được chạy.*

b) wrong: the test did not run the false branch, so 100% branch coverage was not reached; the cause of the failure is in the code, not the environment.<br>
*b) sai: test chưa chạy nhánh false, nên chưa đạt 100 % branch coverage; nguyên nhân failure nằm trong code, không phải môi trường.*

c) wrong: 100% statement coverage does not guarantee that all decision logic has been tested.<br>
*c) sai: 100 % statement coverage không bảo đảm đã test hết logic quyết định.*

### Câu 25

**Đáp án: b** · K2 · FL-4.3.3

Correct (b): a weakness of white-box testing: if the software does not implement a requirement, white-box testing may not detect the resulting defect of omission, because there is no code to cover (section 4.3.3).<br>
*Đúng (b): điểm yếu của white-box: nếu phần mềm không cài đặt một requirement, white-box có thể không phát hiện defect do thiếu sót đó, vì không có code để phủ (mục 4.3.3).*

a) wrong: white-box techniques can be used in static testing, for example dry runs of code.<br>
*a) sai: white-box dùng được trong static testing, ví dụ dry run code.*

c) wrong: on the contrary, this is a strength: white-box testing finds defects even when the spec is vague, outdated or incomplete.<br>
*c) sai: ngược lại, đây là điểm mạnh: white-box tìm được defect cả khi spec mơ hồ, lỗi thời, thiếu.*

d) wrong: on the contrary, white-box testing provides an objective measure of coverage.<br>
*d) sai: ngược lại, white-box cung cấp thước đo coverage khách quan.*

### Câu 26

**Đáp án: a** · K2 · FL-4.4.1

Correct (a): anticipating errors based on failures that occurred in similar applications (badly formatted input, negative numbers) is error guessing (section 4.4.1).<br>
*Đúng (a): dự đoán lỗi dựa trên failure đã xảy ra ở ứng dụng tương tự (input sai định dạng, số âm) là error guessing (mục 4.4.1).*

b) wrong: one test for each range of values is equivalence partitioning (black-box).<br>
*b) sai: một test cho mỗi khoảng giá trị là equivalence partitioning (black-box).*

c) wrong: making each decision take both outcomes is branch testing (white-box).<br>
*c) sai: mỗi quyết định chạy cả hai kết quả là branch testing (white-box).*

d) wrong: a session with a time box and a charter is session-based exploratory testing.<br>
*d) sai: phiên có time box và charter là session-based exploratory testing.*

### Câu 27

**Đáp án: d** · K2 · FL-4.4.3

Correct (d): a checklist should not contain items better suited as entry or exit criteria, items that can be checked automatically, or items that are too general (section 4.4.3). "All planned tests executed and passed" is an exit criterion.<br>
*Đúng (d): checklist không nên chứa mục phù hợp làm entry criteria hay exit criteria, mục kiểm tự động được, hoặc mục quá chung (mục 4.4.3). "All planned tests executed and passed" là exit criterion.*

a, b, c wrong: they are all specific questions that can be checked separately and directly, which suits a checklist.<br>
*a, b, c sai: đều là câu hỏi cụ thể, kiểm riêng và trực tiếp được, phù hợp với checklist.*

### Câu 28

**Đáp án: c** · K2 · FL-4.5.1

Correct (c): the story bundles many features and cannot be completed in one iteration, so it violates Small in INVEST (section 4.5.1).<br>
*Đúng (c): story gom nhiều tính năng, không hoàn thành được trong một iteration, vi phạm Small trong INVEST (mục 4.5.1).*

a) wrong: the scenario does not say the story depends on another story.<br>
*a) sai: tình huống không nói story phụ thuộc story khác.*

b) wrong: Negotiable means the details of the story can be negotiated; it has nothing to do with size.<br>
*b) sai: Negotiable nói story có thể thương lượng chi tiết, không liên quan kích thước.*

d) wrong: the story clearly states its value for the patient ("manage all my visits in one place").<br>
*d) sai: story có nêu rõ giá trị cho bệnh nhân ("manage all my visits in one place").*

### Câu 29

**Đáp án: b** · K3 · FL-4.5.3

Correct (b): lowering from 3,000 to 2,500 EUR: a multiple of 100 within 100–5,000 (AC1); a lower limit takes effect immediately (AC2); AC3 applies only when raising the limit, so no SMS code is requested (section 4.5.3).<br>
*Đúng (b): hạ từ 3,000 xuống 2,500 EUR: là bội số của 100, trong 100–5,000 (AC1); hạ hạn mức nên có hiệu lực ngay (AC2); AC3 chỉ áp dụng khi nâng hạn mức, nên không hỏi mã SMS (mục 4.5.3).*

a) wrong: raising from 1,000 to 1,500 must take effect after 24 hours (AC2).<br>
*a) sai: nâng từ 1,000 lên 1,500 phải có hiệu lực sau 24 giờ (AC2).*

c) wrong: 2,050 is not a step of 100 EUR (AC1), so it must be rejected.<br>
*c) sai: 2,050 không phải bước 100 EUR (AC1), phải bị từ chối.*

d) wrong: raising to 2,500 (above 2,000) requires an SMS code (AC3); without the code it cannot be accepted.<br>
*d) sai: nâng lên 2,500 (trên 2,000) cần mã SMS (AC3); không nhập mã thì không được chấp nhận.*

Tip: check each option against all 3 ACs; an option that satisfies one AC can still break another.<br>
*Mẹo: soát mỗi lựa chọn với đủ 3 AC; lựa chọn đúng một AC vẫn có thể sai ở AC khác.*

## Lời giải chương 5

### Câu 30

**Đáp án: b** · K2 · FL-5.1.1

Correct (b): the test scope (in scope, out of scope) and the test basis belong to the "context of testing" (test scope, test objectives, test basis) (section 5.1.1).<br>
*Đúng (b): phạm vi test (in scope, out of scope) và test basis thuộc "context of testing" (test scope, test objectives, test basis) (mục 5.1.1).*

a) wrong: the test approach covers test levels, test types, test techniques, entry / exit criteria, the level of independence and so on.<br>
*a) sai: test approach gồm test level, test type, test technique, entry / exit criteria, mức độc lập…*

c) wrong: communication covers the forms and frequency of communication and documentation templates.<br>
*c) sai: communication gồm hình thức, tần suất giao tiếp và mẫu tài liệu.*

d) wrong: the risk register is the list of product risks and project risks.<br>
*d) sai: risk register là danh sách product risk và project risk.*

### Câu 31

**Đáp án: d** · K1 · FL-5.1.2

Correct (d): in release planning, testers take part in writing testable user stories and acceptance criteria, participate in project and quality risk analyses, estimate test effort, determine the test approach and plan the testing for the release (section 5.1.2).<br>
*Đúng (d): trong release planning, tester tham gia viết user story và acceptance criteria testable, tham gia phân tích project risk và quality risk, ước lượng effort test, xác định test approach và lập kế hoạch test cho release (mục 5.1.2).*

a) wrong: deciding the business value and backlog order is the job of the product owner.<br>
*a) sai: quyết định giá trị kinh doanh và thứ tự backlog là việc của product owner.*

b) wrong: detailed test scripts are written in test implementation, not in release planning.<br>
*b) sai: test script chi tiết được viết ở test implementation, không phải ở release planning.*

c) wrong: approving the release on behalf of the customer is not a tester's contribution to planning.<br>
*c) sai: phê duyệt release thay khách hàng không phải đóng góp của tester vào planning.*

### Câu 32

**Đáp án: a** · K3 · FL-5.1.4

Formula (section 5.1.4, extrapolation): the average actual effort of the last 3 iterations.<br>
*Công thức (mục 5.1.4, extrapolation): trung bình effort thực tế của 3 iteration gần nhất.*

Calculation: (22 + 25 + 28) / 3 = 75 / 3 = 25.0 person-hours.<br>
*Tính (22 + 25 + 28) / 3 = 75 / 3 = 25.0 person-hours.*

Correct (a): 25.0.<br>
*Đúng (a): 25.0.*

b) wrong: 26.0 is the average of the first 3 iterations (30 + 26 + 22) / 3.<br>
*b) sai: 26.0 là trung bình của 3 iteration đầu (30 + 26 + 22) / 3.*

c) wrong: 26.2 is the average of all 5 iterations (131 / 5).<br>
*c) sai: 26.2 là trung bình cả 5 iteration (131 / 5).*

d) wrong: 28.0 is only the effort of the latest iteration.<br>
*d) sai: 28.0 chỉ là effort của iteration gần nhất.*

### Câu 33

**Đáp án: a** · K3 · FL-5.1.5

Rule (section 5.1.5, stated in the question): always run the highest-priority test not yet run; if it depends on other tests, those run immediately before it, even if their priority is lower.<br>
*Quy tắc (mục 5.1.5, đề nêu rõ): luôn chạy test priority cao nhất chưa chạy; nếu nó phụ thuộc test khác thì các test đó chạy ngay trước nó, dù priority thấp hơn.*

Reasoning: TC2 (priority 1) needs TC4, and TC4 needs TC1, so TC1 and TC4 run before TC2. Then TC5 (2), then TC3 (3).<br>
*Lập luận: TC2 (priority 1) cần TC4, TC4 lại cần TC1, nên TC1, TC4 chạy trước TC2. Sau đó TC5 (2), rồi TC3 (3).*

Order: TC1, TC4, TC2, TC5, TC3. The third test is TC2.<br>
*Thứ tự: TC1, TC4, TC2, TC5, TC3. Test thứ ba là TC2.*

b) wrong: TC3 runs last.<br>
*b) sai: TC3 chạy cuối.*

c) wrong: TC4 runs second.<br>
*c) sai: TC4 chạy thứ hai.*

d) wrong: TC5 runs fourth; putting TC5 earlier ignores that TC2 has the highest priority.<br>
*d) sai: TC5 chạy thứ tư; xếp TC5 lên trước là bỏ qua việc TC2 có priority cao nhất.*

### Câu 34

**Đáp án: c** · K2 · FL-5.1.7

Correct (c): Q1 (technology facing, support the team) contains component tests and component integration tests, which should be automated and included in CI (section 5.1.7).<br>
*Đúng (c): Q1 (technology facing, support the team) gồm component test và component integration test, nên tự động hóa và đưa vào CI (mục 5.1.7).*

a) wrong: exploratory testing belongs to Q3.<br>
*a) sai: exploratory testing thuộc Q3.*

b) wrong: tests checking the acceptance criteria of user stories belong to Q2.<br>
*b) sai: test kiểm acceptance criteria của user story thuộc Q2.*

d) wrong: smoke tests belong to Q4 (technology facing, critique the product).<br>
*d) sai: smoke test thuộc Q4 (technology facing, critique the product).*

### Câu 35

**Đáp án: b, e** · K2 · FL-5.2.3

Correct (b): product risk analysis results are used to determine the test techniques to employ and the coverage to achieve (section 5.2.3).<br>
*Đúng (b): kết quả phân tích product risk dùng để xác định test technique cần dùng và coverage cần đạt (mục 5.2.3).*

Correct (e): the results are also used to determine whether activities other than testing could be employed to reduce the risk.<br>
*Đúng (e): kết quả cũng dùng để xác định có cần hoạt động khác ngoài testing để giảm rủi ro không.*

a) wrong: finding the root causes of failures that already happened is root cause analysis (section 1.2.3).<br>
*a) sai: tìm root cause của failure đã xảy ra là root cause analysis (mục 1.2.3).*

c) wrong: an organization-level test policy is not defined from the risk analysis of one product.<br>
*c) sai: test policy cấp tổ chức không được định nghĩa từ phân tích rủi ro của một sản phẩm.*

d) wrong: low risk does not mean no defects; testing cannot prove that either.<br>
*d) sai: rủi ro thấp không có nghĩa không có defect; testing cũng không chứng minh được điều đó.*

### Câu 36

**Đáp án: a** · K2 · FL-5.3.3

Correct (a): different stakeholders are interested in different information, so communication must be tailored; a co-located team suits a dashboard and direct conversation, a management board suits a concise formal report (section 5.3.3).<br>
*Đúng (a): các stakeholder khác nhau quan tâm thông tin khác nhau, nên cần điều chỉnh cách truyền đạt; nhóm cùng văn phòng hợp với dashboard và trao đổi trực tiếp, ban lãnh đạo hợp với báo cáo chính thức ngắn gọn (mục 5.3.3).*

b) wrong: sending the same detailed defect list to everyone does not suit each audience.<br>
*b) sai: gửi cùng một danh sách defect chi tiết cho mọi người không phù hợp với từng đối tượng.*

c) wrong: formal reports are still an option, even in iterative projects.<br>
*c) sai: báo cáo chính thức vẫn là một lựa chọn, kể cả trong dự án lặp.*

d) wrong: waiting for the test completion report does not support test control during the work.<br>
*d) sai: chờ đến test completion report thì không hỗ trợ test control trong lúc thực hiện.*

### Câu 37

**Đáp án: d** · K2 · FL-5.4.1

Correct (d): a configuration item approved for testing becomes a baseline and can only be changed through a formal change control process; for a complex item such as a test environment, CM records its components, relationships and versions (section 5.4).<br>
*Đúng (d): configuration item được phê duyệt cho testing trở thành baseline và chỉ được thay đổi qua quy trình change control chính thức; với item phức tạp như test environment, CM ghi lại các thành phần, quan hệ và phiên bản (mục 5.4).*

a) wrong: a test environment is a configuration item.<br>
*a) sai: test environment là configuration item.*

b) wrong: CM keeps the old baseline, which allows reverting to it to reproduce earlier test results.<br>
*b) sai: CM lưu lại baseline cũ, nhờ đó có thể quay về để tái hiện kết quả test trước.*

c) wrong: upgrading the environment does not mean redesigning all test cases; CM helps to know which result belongs to which version.<br>
*c) sai: nâng cấp môi trường không làm toàn bộ test case phải thiết kế lại; CM giúp biết kết quả nào gắn với phiên bản nào.*

### Câu 38

**Đáp án: b** · K3 · FL-5.5.1

Correct (b): the actual result must describe objectively what was observed (for example "Order total shown: 12.00 EUR"), enough to reproduce and handle it; the current text is speculation that blames others (section 5.5, and section 1.5.1 on constructive communication).<br>
*Đúng (b): actual result phải mô tả khách quan điều quan sát được (ví dụ "Order total shown: 12.00 EUR"), đủ để tái hiện và xử lý; câu hiện tại là suy đoán và đổ lỗi cho người khác (mục 5.5, mục 1.5.1 về giao tiếp mang tính xây dựng).*

a) wrong: there is no basis for lowering the severity; a voucher that is not deducted is a wrong charge.<br>
*a) sai: không có căn cứ hạ severity; voucher không được trừ là sai tính tiền.*

c) wrong: a report is about the failure; it does not name the person who caused the defect.<br>
*c) sai: báo cáo nói về failure, không nêu tên người gây ra defect.*

d) wrong: a reference to the test plan does not help to understand or reproduce the failure.<br>
*d) sai: tham chiếu test plan không giúp hiểu hay tái hiện failure.*

## Lời giải chương 6

### Câu 39

**Đáp án: b** · K2 · FL-6.1.1

Correct (b): simulating 5,000 concurrent users is a load test, which is difficult or impossible to do manually; that is the role of non-functional testing tools (section 6.1).<br>
*Đúng (b): mô phỏng 5,000 người dùng đồng thời là load test, việc khó hoặc không thể làm bằng tay; đó là vai trò của non-functional testing tools (mục 6.1).*

a) wrong: test design and implementation tools generate test cases, test data and test procedures.<br>
*a) sai: test design and implementation tools sinh test case, test data, test procedure.*

c) wrong: DevOps tools support the delivery pipeline, automated builds and CI/CD.<br>
*c) sai: DevOps tools hỗ trợ delivery pipeline, build tự động, CI/CD.*

d) wrong: test execution and coverage tools run automated tests and measure coverage; they are not specialized in generating heavy load.<br>
*d) sai: test execution and coverage tools chạy test tự động và đo coverage, không chuyên tạo tải lớn.*

### Câu 40

**Đáp án: d** · K1 · FL-6.2.1

Correct (d): easier access to information about testing (statistics, graphs, aggregated data on progress and failure rates) is a benefit of automation (section 6.2).<br>
*Đúng (d): tiếp cận dễ hơn thông tin về testing (thống kê, biểu đồ, số liệu tổng hợp về tiến độ, tỉ lệ failure) là lợi ích của automation (mục 6.2).*

a) wrong: over-reliance on the tool and ignoring critical thinking is a risk.<br>
*a) sai: dựa vào tool quá mức, bỏ qua tư duy phản biện là rủi ro.*

b) wrong: misjudging the effort to introduce a tool (training, maintenance) is a risk; a tool always needs effort to introduce.<br>
*b) sai: ước lượng sai effort đưa tool vào (đào tạo, bảo trì) là rủi ro; tool luôn cần effort để đưa vào.*

c) wrong: dependency on the tool vendor (who may stop support or sell the tool) is a risk.<br>
*c) sai: phụ thuộc nhà cung cấp tool (có thể ngừng hỗ trợ, bán tool) là rủi ro.*
