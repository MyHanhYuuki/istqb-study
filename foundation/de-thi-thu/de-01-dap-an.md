# Đáp án đề thi thử CTFL v4.0: đề 01

Bảng đáp án, giải thích từng câu theo syllabus CTFL v4.0.1 và bảng chấm điểm theo chương cho [đề 01](de-01.md).

- **Cách chấm**: 1 điểm mỗi câu; câu "Select TWO options" phải chọn đúng cả 2 lựa chọn mới được điểm
- **Điểm đỗ**: 26/40 (65 %); mục tiêu trước khi đăng ký thi là ≥ 32/40
- **Nguồn**: syllabus CTFL v4.0.1 (mục ghi trong từng câu); Exam Structure & Rules Tables v1.21
- **Ghi chú**: câu hỏi tự soạn; chỗ ghi "cùng dạng với đề mẫu B câu N" chỉ nói về dạng câu, không chép nội dung

## Bảng đáp án

| Câu | Đáp án | LO | K |
|---|---|---|---|
| 1 | c | FL-1.1.1 | K1 |
| 2 | b | FL-1.1.2 | K2 |
| 3 | b | FL-1.2.3 | K2 |
| 4 | d | FL-1.3.1 | K2 |
| 5 | a | FL-1.4.1 | K2 |
| 6 | c | FL-1.4.3 | K2 |
| 7 | c | FL-1.4.5 | K2 |
| 8 | b | FL-1.5.2 | K1 |
| 9 | d | FL-2.1.1 | K2 |
| 10 | a | FL-2.1.2 | K1 |
| 11 | c | FL-2.1.3 | K1 |
| 12 | a | FL-2.1.5 | K2 |
| 13 | d | FL-2.2.2 | K2 |
| 14 | b | FL-2.3.1 | K2 |
| 15 | c | FL-3.1.1 | K1 |
| 16 | a | FL-3.1.3 | K2 |
| 17 | d | FL-3.2.3 | K1 |
| 18 | b | FL-3.2.4 | K2 |
| 19 | a | FL-4.1.1 | K2 |
| 20 | d | FL-4.2.1 | K3 |
| 21 | a | FL-4.2.2 | K3 |
| 22 | c | FL-4.2.3 | K3 |
| 23 | b | FL-4.2.4 | K3 |
| 24 | b | FL-4.3.1 | K2 |
| 25 | d | FL-4.3.3 | K2 |
| 26 | d | FL-4.4.1 | K2 |
| 27 | b, e | FL-4.4.2 | K2 |
| 28 | a | FL-4.5.2 | K2 |
| 29 | b | FL-4.5.3 | K3 |
| 30 | b | FL-5.1.1 | K2 |
| 31 | d | FL-5.1.4 | K3 |
| 32 | a | FL-5.1.5 | K3 |
| 33 | c | FL-5.1.6 | K1 |
| 34 | a, d | FL-5.2.2 | K2 |
| 35 | c | FL-5.2.4 | K2 |
| 36 | c | FL-5.3.2 | K2 |
| 37 | a | FL-5.4.1 | K2 |
| 38 | b | FL-5.5.1 | K3 |
| 39 | c | FL-6.1.1 | K2 |
| 40 | d | FL-6.2.1 | K1 |

## Giải thích từng câu

### Câu 1

**Đáp án: c** · K1 · FL-1.1.1

Why it is correct: testing cannot prove that no defects remain (principle 1, section 1.3); "proving that no defects remain" is not in the list of test objectives in section 1.1.1.<br>
*Vì sao đúng: testing không chứng minh được là không còn defect (nguyên tắc 1, mục 1.3); "chứng minh không còn defect" không nằm trong danh sách test objective ở mục 1.1.1.*

a) wrong: "evaluating work products such as requirements, user stories, designs, and code" is the first objective in the list.<br>
*a) sai: "evaluating work products such as requirements, user stories, designs, and code" là objective đầu tiên của danh sách.*

b) wrong: "reducing the risk level of inadequate software quality" is an objective in the list.<br>
*b) sai: "reducing the risk level of inadequate software quality" là objective có trong danh sách.*

d) wrong: "building confidence in the quality of the test object" is an objective in the list.<br>
*d) sai: "building confidence in the quality of the test object" là objective có trong danh sách.*

Tip: words such as "prove", "guarantee" or "no defects" almost always mark a wrong option (or the answer to a NOT question).<br>
*Mẹo: gặp chữ "prove", "guarantee", "no defects" thì gần như chắc chắn là lựa chọn sai (hoặc là đáp án của câu NOT).*

### Câu 2

**Đáp án: b** · K2 · FL-1.1.2

Why it is correct: debugging consists of reproducing a failure, diagnosis (finding the defect) and fixing the defect (section 1.1.2); reading the code to find the faulty rounding statement and correcting it is diagnosis plus fixing.<br>
*Vì sao đúng: debugging gồm tái hiện failure, chẩn đoán (tìm defect) và sửa defect (mục 1.1.2); đọc code tìm câu lệnh làm tròn sai rồi sửa là chẩn đoán + sửa.*

a) wrong: re-running a failed test to see whether the problem is gone is confirmation testing, a test activity.<br>
*a) sai: chạy lại test đã fail để xem đã hết lỗi là confirmation testing, một hoạt động test.*

c) wrong: re-running other tests after the fix is regression testing, also testing.<br>
*c) sai: chạy lại các test khác sau khi sửa là regression testing, cũng là test.*

d) wrong: logging a defect report is part of test execution (reporting anomalies, sections 1.4.1 and 5.5), not debugging.<br>
*d) sai: ghi defect report là phần của test execution (báo cáo anomaly, mục 1.4.1 và 5.5), không phải debugging.*

Tip: ask "who does what with the code": finding and fixing the cause in the code is debugging; every check of results, before or after the fix, is testing.<br>
*Mẹo: hỏi "ai làm và làm gì với code": tìm và sửa nguyên nhân trong code là debugging; mọi việc kiểm tra kết quả, kể cả trước và sau khi sửa, là testing.*

### Câu 3

**Đáp án: b** · K2 · FL-1.2.3

Why it is correct: the correct chain according to section 1.2.3:<br>
*Vì sao đúng: chuỗi đúng theo mục 1.2.3:*

- root cause: no training (the situation that led to the mistake; the syllabus names "lack of adequate training" as a reason why people make errors);<br>
  *root cause: không được đào tạo (tình huống dẫn tới sai lầm; syllabus nêu "lack adequate training" là lý do con người mắc error);*
- error: the wrong assumption "next day = add 24 hours";<br>
  *error: giả định sai "ngày hôm sau = cộng 24 giờ";*
- defect: the code that adds 24 hours;<br>
  *defect: đoạn code cộng 24 giờ;*
- failure: reminders one hour off on the day the clocks change.<br>
  *failure: nhắc việc lệch 1 giờ vào ngày đổi giờ.*

a) wrong: lack of training is the root cause, not the error; reminders off by one hour are a failure, not a defect.<br>
*a) sai: thiếu đào tạo là root cause, không phải error; nhắc lệch giờ là failure, không phải defect.*

c) wrong: the code is the defect, not the failure; lack of training is not a defect.<br>
*c) sai: đoạn code là defect, không phải failure; thiếu đào tạo không phải defect.*

d) wrong: the wrong assumption is the error and the code is the defect; this option shifts each concept back one step.<br>
*d) sai: giả định sai là error, đoạn code là defect; lựa chọn này lùi mỗi khái niệm một bậc.*

Tip: order them in time: underlying reason → a person makes a mistake → the wrong thing sits in the product → the system behaves wrongly and the user sees it.<br>
*Mẹo: xếp theo thời gian: lý do gốc → con người làm sai → thứ sai nằm trong sản phẩm → hệ thống chạy sai mà người dùng thấy.*

### Câu 4

**Đáp án: d** · K2 · FL-1.3.1

Why it is correct: "tests wear out": repeating the same tests finds fewer and fewer new defects; the remedy is to modify tests and test data and to write new tests (section 1.3, principle 5). In the scenario, the old suite catches nothing while the defects sit in the recently changed parts.<br>
*Vì sao đúng: "tests wear out": chạy lặp lại cùng bộ test thì càng ngày càng ít phát hiện defect mới; cách khắc phục là sửa test, sửa test data và viết test mới (mục 1.3, nguyên tắc 5). Tình huống: bộ test cũ không bắt lỗi, còn lỗi lại nằm ở phần mới đổi.*

a) wrong: defect clustering is real but does not explain why the old suite lost its effectiveness; running old tests only where defects cluster still does not cover the changed parts.<br>
*a) sai: defect clustering có thật nhưng không giải thích việc bộ test cũ hết hiệu quả; chỉ chạy test cũ ở chỗ tập trung defect vẫn không phủ phần mới thay đổi.*

b) wrong: the absence-of-defects fallacy is about a system that meets its specification but not the users' needs; here customers report failures, so real defects exist.<br>
*b) sai: absence-of-defects fallacy nói về việc hệ thống đúng spec nhưng không đáp ứng nhu cầu người dùng; ở đây khách hàng báo failure, tức là có defect thật.*

c) wrong: exhaustive testing is impossible, but shrinking the suite does not fix tests that no longer catch defects in the changed parts.<br>
*c) sai: exhaustive testing là không thể, nhưng thu nhỏ bộ test không giải quyết việc test không còn bắt được lỗi ở phần thay đổi.*

Tip: "the same suite, nothing found for a long time" is the standard sign of tests wear out (called the "pesticide paradox" in the 2018 syllabus).<br>
*Mẹo: "cùng một bộ test, lâu rồi không bắt được gì" là dấu hiệu chuẩn của tests wear out (tên cũ ở syllabus 2018 là "pesticide paradox").*

### Câu 5

**Đáp án: a** · K2 · FL-1.4.1

Why it is correct: test analysis includes analyzing the test basis to identify testable features, defining and prioritizing test conditions, and evaluating the test basis and test object to identify defects and assess testability (section 1.4.1).<br>
*Vì sao đúng: test analysis gồm phân tích test basis để xác định feature test được, định nghĩa và ưu tiên test condition, đánh giá test basis và test object để tìm defect và đánh giá testability (mục 1.4.1).*

b) wrong: identifying coverage items and test data requirements belongs to test design.<br>
*b) sai: xác định coverage item và test data requirement thuộc test design.*

c) wrong: arranging test procedures in a test execution schedule belongs to test implementation.<br>
*c) sai: sắp test procedure vào test execution schedule thuộc test implementation.*

d) wrong: analyzing anomalies to find their likely causes belongs to test execution.<br>
*d) sai: phân tích anomaly để tìm nguyên nhân khả dĩ thuộc test execution.*

Tip: analysis = "what to test" (test conditions, evaluating the test basis); design = "how to test" (test cases, coverage items, test data requirements); implementation = getting ready to run (procedures, suites, schedule, environment).<br>
*Mẹo: analysis = "test cái gì" (test condition, đánh giá test basis); design = "test thế nào" (test case, coverage item, test data requirement); implementation = chuẩn bị để chạy (procedure, suite, schedule, môi trường).*

### Câu 6

**Đáp án: c** · K2 · FL-1.4.3

Why it is correct: test completion work products include the test completion report, improvement action items, lessons learned and change requests (for example product backlog items) for unresolved defects (sections 1.4.3 and 1.4.1).<br>
*Vì sao đúng: work product của test completion gồm test completion report, action item cải tiến, lessons learned và change request (ví dụ product backlog item) cho các defect chưa giải quyết (mục 1.4.3, mục 1.4.1).*

a) wrong: test charters are work products of test design.<br>
*a) sai: test charter là work product của test design.*

b) wrong: (prioritized) test conditions are work products of test analysis.<br>
*b) sai: test condition (có ưu tiên) là work product của test analysis.*

d) wrong: test logs are work products of test execution, including the final regression run.<br>
*d) sai: test log là work product của test execution, kể cả lần chạy regression cuối.*

Tip: "unresolved defects → change requests / backlog items" always belongs to test completion.<br>
*Mẹo: "unresolved defects → change requests / backlog items" luôn gắn với test completion.*

### Câu 7

**Đáp án: c** · K2 · FL-1.4.5

Why it is correct: the test management role focuses on test planning, test monitoring, test control and test completion; the testing role focuses on test analysis, design, implementation and execution (section 1.4.5). The development lead defines the test approach (planning), tracks progress (monitoring) and reschedules tasks (control), so he holds the test management role.<br>
*Vì sao đúng: test management role tập trung vào test planning, test monitoring, test control, test completion; testing role tập trung vào test analysis, design, implementation, execution (mục 1.4.5). Trưởng nhóm dev định nghĩa test approach (planning), theo dõi tiến độ (monitoring) và dời việc (control), nên đang giữ test management role.*

a) wrong: the syllabus states that the test management role can be taken by a team leader, a development manager, and so on; a role is not tied to a job title.<br>
*a) sai: syllabus nói rõ test management role có thể do team leader, development manager… đảm nhận; vai trò không gắn với chức danh.*

b) wrong: the tester in the scenario does analysis, design and execution, which is the testing role.<br>
*b) sai: tester trong tình huống làm analysis, design, execution, tức là testing role.*

d) wrong: defining the test approach is part of test planning, which belongs to the test management role.<br>
*d) sai: định nghĩa test approach là việc của test planning, thuộc test management role.*

Tip: in v4.0 questions, "role" differs from "job title"; look at the activities a person performs to identify the role.<br>
*Mẹo: trong đề v4.0, "role" khác "job title"; nhìn hoạt động người đó làm để xác định role.*

### Câu 8

**Đáp án: b** · K1 · FL-1.5.2

Why it is correct: the whole team approach improves team dynamics, enhances communication and collaboration, and creates synergy by using the different skill sets (section 1.5.2).<br>
*Vì sao đúng: whole team approach cải thiện team dynamics, tăng giao tiếp và cộng tác, tạo synergy nhờ tận dụng các bộ kỹ năng khác nhau (mục 1.5.2).*

a) wrong: the syllabus says the opposite: testers work with business representatives to help them create suitable acceptance tests.<br>
*a) sai: syllabus nói ngược lại: tester cộng tác với business representative để giúp họ tạo acceptance test phù hợp.*

c) wrong: the syllabus notes that the whole team approach may not fit some contexts, for example safety-critical systems that need a high level of independence.<br>
*c) sai: syllabus nêu whole team approach có thể không phù hợp trong một số bối cảnh, ví dụ safety-critical cần mức độc lập cao.*

d) wrong: in the whole team approach everyone shares responsibility for quality.<br>
*d) sai: trong whole team approach mọi người cùng chịu trách nhiệm về chất lượng.*

Tip: keywords of the whole team approach: "everyone is responsible for quality", "synergy", "communication and collaboration".<br>
*Mẹo: từ khóa của whole team approach: "everyone is responsible for quality", "synergy", "communication and collaboration".*

### Câu 9

**Đáp án: d** · K2 · FL-2.1.1

Why it is correct: Agile assumes that change happens throughout the project, so it favors lightweight documentation and extensive test automation to make regression testing easier (section 2.1.1).<br>
*Vì sao đúng: Agile giả định thay đổi xảy ra suốt dự án, nên ưu tiên tài liệu nhẹ và test automation rộng để regression testing dễ hơn (mục 2.1.1).*

a) wrong: on the contrary, Agile favors lightweight work product documentation.<br>
*a) sai: ngược lại, Agile ưu tiên tài liệu nhẹ (lightweight work product documentation).*

b) wrong: postponing dynamic testing to the end is typical of sequential models; in iterative models each iteration can include static and dynamic testing at all test levels.<br>
*b) sai: hoãn dynamic testing tới cuối là đặc điểm của mô hình tuần tự; trong mô hình lặp, mỗi iteration có thể có static và dynamic testing ở mọi test level.*

c) wrong: in Agile, most manual testing uses experience-based techniques; they are not replaced by formal black-box techniques.<br>
*c) sai: trong Agile, phần lớn manual testing dùng experience-based technique, không bị thay bằng black-box hình thức.*

Tip: Agile ↔ lightweight documentation + extensive automation + experience-based manual testing.<br>
*Mẹo: Agile ↔ lightweight documentation + extensive automation + experience-based manual testing.*

### Câu 10

**Đáp án: a** · K1 · FL-2.1.2

Why it is correct: "for every software development activity, there is a corresponding test activity" is the first good practice in the list in section 2.1.2.<br>
*Vì sao đúng: "mỗi hoạt động phát triển có một hoạt động test tương ứng" là thực hành tốt đầu tiên trong danh sách ở mục 2.1.2.*

b) wrong: the syllabus says that test levels have specific and different objectives, so testing is comprehensive without redundancy.<br>
*b) sai: syllabus nói các test level có objective riêng và khác nhau, để test đủ rộng mà không trùng lặp.*

c) wrong: test analysis and design for a test level begin during the corresponding development phase (early testing principle), not after it.<br>
*c) sai: test analysis và design của một test level bắt đầu trong giai đoạn phát triển tương ứng (theo nguyên tắc early testing), không phải sau.*

d) wrong: testers take part in reviews as soon as drafts are available.<br>
*d) sai: tester tham gia review ngay khi có bản nháp (as soon as drafts are available).*

Tip: all four good practices point to "early" and "corresponding"; an option that says wait, later or identical is wrong.<br>
*Mẹo: 4 thực hành tốt đều hướng về "sớm" và "tương ứng"; lựa chọn nào bảo chờ, bảo sau, bảo giống nhau là sai.*

### Câu 11

**Đáp án: c** · K1 · FL-2.1.3

Why it is correct: TDD: write the test first, write code to make the test pass, then refactor both test and code (section 2.1.3).<br>
*Vì sao đúng: TDD: viết test trước, viết code cho test pass, rồi refactor cả test và code (mục 2.1.3).*

a) wrong: that is ATDD (tests derived from acceptance criteria during system design).<br>
*a) sai: đó là ATDD (test lấy từ acceptance criteria trong quá trình thiết kế hệ thống).*

b) wrong: that is BDD (Given/When/Then in natural language, then translated into executable tests).<br>
*b) sai: đó là BDD (Given/When/Then bằng ngôn ngữ tự nhiên, sau đó chuyển thành test chạy được).*

d) wrong: writing tests after the code is complete is not a test-first approach.<br>
*d) sai: viết test sau khi code xong không phải cách tiếp cận test-first.*

Tip: TDD goes with "refactor", ATDD with "acceptance criteria", BDD with "Given/When/Then".<br>
*Mẹo: TDD gắn với "refactor", ATDD gắn với "acceptance criteria", BDD gắn với "Given/When/Then".*

### Câu 12

**Đáp án: a** · K2 · FL-2.1.5

Why it is correct: performing non-functional testing starting at the component test level is a shift-left practice named in the syllabus (section 2.1.5).<br>
*Vì sao đúng: thực hiện non-functional testing từ component test level là một thực hành shift left được syllabus nêu (mục 2.1.5).*

b) wrong: postponing testing is the opposite of shift left.<br>
*b) sai: hoãn test là ngược với shift left.*

c) wrong: shift left does not mean cutting tests in later phases.<br>
*c) sai: shift left không có nghĩa là bỏ bớt test ở giai đoạn sau.*

d) wrong: static analysis should be done before dynamic testing or as part of an automated process; leaving it until after system testing is "shift right".<br>
*d) sai: static analysis nên làm trước dynamic testing hoặc trong quy trình tự động; để sau system testing là "shift right".*

Tip: shift left = do it earlier, but it "does not mean that testing later in the SDLC should be neglected".<br>
*Mẹo: shift left = làm sớm hơn, nhưng "does not mean that testing later in the SDLC should be neglected".*

### Câu 13

**Đáp án: d** · K2 · FL-2.2.2

Why it is correct: white-box testing derives tests from the internal structure or implementation, for example code, architecture, work flows and data flows (section 2.2.2); covering every call path between two services in the architecture is based on structure.<br>
*Vì sao đúng: white-box testing lấy test từ cấu trúc bên trong hoặc cách cài đặt, ví dụ code, architecture, work flow, data flow (mục 2.2.2); phủ mọi đường gọi giữa hai service theo kiến trúc là dựa vào cấu trúc.*

a) wrong: deriving tests from user documentation, not from internal structure, is black-box (functional) testing.<br>
*a) sai: lấy test từ tài liệu người dùng, không dựa vào cấu trúc bên trong, là black-box (functional) testing.*

b) wrong: running on several operating system versions is non-functional testing (compatibility, portability).<br>
*b) sai: chạy trên nhiều phiên bản hệ điều hành là non-functional testing (compatibility, portability).*

c) wrong: measuring how long new users take to finish a task is non-functional testing (usability).<br>
*c) sai: đo thời gian người dùng mới hoàn thành tác vụ là non-functional testing (usability).*

Tip: white-box is not only code; "architecture", "work flows" and "data flows" are structures too. A common trap is to think that everything that is not code is black-box.<br>
*Mẹo: white-box không chỉ là code; "architecture", "work flows", "data flows" cũng là cấu trúc. Bẫy thường gặp là nghĩ mọi thứ không phải code đều là black-box.*

### Câu 14

**Đáp án: b** · K2 · FL-2.3.1

Why it is correct: an upgrade or migration of the operational environment triggers maintenance testing; the new environment must be tested and, when data from another application is migrated, data conversion must be tested too (section 2.3).<br>
*Vì sao đúng: upgrade hoặc migration môi trường vận hành là trigger của maintenance testing, cần test môi trường mới và, khi chuyển dữ liệu từ ứng dụng khác vào, test data conversion (mục 2.3).*

a) wrong: a change of operational environment still needs testing related to the new environment, not only regression testing.<br>
*a) sai: đổi môi trường vận hành vẫn cần test liên quan tới môi trường mới, không chỉ regression.*

c) wrong: testing data archiving, restore and retrieval belongs to the retirement trigger.<br>
*c) sai: test data archiving, restore và retrieval gắn với trigger retirement (ngừng hệ thống).*

d) wrong: confirmation testing only confirms fixed defects; it does not replace testing the new environment and the data conversion.<br>
*d) sai: confirmation testing chỉ xác nhận defect đã sửa; không thay được việc test môi trường mới và chuyển đổi dữ liệu.*

Tip: three groups of triggers: modification (fixes, enhancements, hot fixes), upgrade / migration (environment, data conversion), retirement (archiving, restore).<br>
*Mẹo: 3 nhóm trigger: modification (sửa, nâng cấp, hot fix), upgrade / migration (môi trường, data conversion), retirement (archiving, restore).*

### Câu 15

**Đáp án: c** · K1 · FL-3.1.1

Why it is correct: test charters, contracts, models and project documentation are all among the examples of work products that static testing can examine (section 3.1.1).<br>
*Vì sao đúng: test charter, contract, model, project documentation đều nằm trong ví dụ work product kiểm tra được bằng static testing (mục 3.1.1).*

a) wrong: it contains third-party executable code that may not be analyzed for legal reasons, a work product the syllabus names as unsuitable for static testing.<br>
*a) sai: có third-party executable code không được phân tích vì lý do pháp lý, loại work product syllabus nêu là không phù hợp cho static testing.*

b) wrong: an application running in production is not a work product to review or analyze statically; checking it while it runs is dynamic testing.<br>
*b) sai: ứng dụng đang chạy trên production không phải work product đem review hay static analysis; muốn kiểm tra khi chạy là dynamic testing.*

d) wrong: it also contains third-party executable code that may not be analyzed.<br>
*d) sai: cũng chứa third-party executable code không được phân tích.*

Tip: almost every readable work product can be reviewed; the exception in the syllabus is something hard for a person to read that may not be analyzed by tools (third-party executable code for legal reasons).<br>
*Mẹo: hầu như mọi work product đọc hiểu được đều review được; ngoại lệ syllabus nêu là thứ khó cho người đọc và không được đem tool phân tích (third-party executable vì lý do pháp lý).*

### Câu 16

**Đáp án: a** · K2 · FL-3.1.3

Why it is correct: dynamic testing measures characteristics that depend on running the code, for example performance efficiency (section 3.1.3).<br>
*Vì sao đúng: dynamic testing đo được các đặc tính phụ thuộc việc chạy code, ví dụ performance efficiency (mục 3.1.3).*

b) wrong: maintainability does not depend on running code and can be measured by static testing (the syllabus uses exactly this example).<br>
*b) sai: maintainability không phụ thuộc việc chạy code, static testing đo được (syllabus dùng đúng ví dụ này).*

c) wrong: deviations from standards, such as naming conventions, are a defect type that is easier and cheaper to find by static testing.<br>
*c) sai: lệch chuẩn đặt tên (deviation from standards) là loại defect dễ và rẻ hơn khi tìm bằng static testing.*

d) wrong: inconsistency between requirements and design is a defect in a non-executable work product; only static testing applies.<br>
*d) sai: mâu thuẫn giữa requirement và design là defect trong work product không chạy được, chỉ static testing áp dụng được.*

Tip: "you must run it to know" (response time, load, reliability) → dynamic; "you can tell by reading" (complexity, coding standards, document consistency) → static.<br>
*Mẹo: "cần chạy mới biết" (thời gian phản hồi, tải, độ tin cậy) → dynamic; "đọc là biết" (độ phức tạp, chuẩn code, tính nhất quán tài liệu) → static.*

### Câu 17

**Đáp án: d** · K1 · FL-3.2.3

Why it is correct: the manager decides what is to be reviewed and provides resources (staff and time) (section 3.2.3).<br>
*Vì sao đúng: manager quyết định review cái gì và cấp nguồn lực (người, thời gian) (mục 3.2.3).*

a) wrong: the review leader takes overall responsibility for the review: decides who is involved and organizes when and where it takes place.<br>
*a) sai: review leader chịu trách nhiệm chung cho buổi review: chọn người tham gia, tổ chức thời gian và địa điểm.*

b) wrong: the moderator (facilitator) runs the review meeting: mediation, time management, a safe review environment.<br>
*b) sai: moderator (facilitator) điều hành buổi họp: hòa giải, quản lý thời gian, giữ môi trường an toàn.*

c) wrong: the author creates and fixes the work product.<br>
*c) sai: author tạo và sửa work product.*

Tip: the easily confused pair is manager (what + resources) and review leader (who + when + where).<br>
*Mẹo: cặp dễ nhầm là manager (cái gì + nguồn lực) và review leader (ai + khi nào + ở đâu).*

### Câu 18

**Đáp án: b** · K2 · FL-3.2.4

Why it is correct: a walkthrough is led by the author and serves objectives such as educating reviewers, generating new ideas and gaining consensus; individual preparation before the meeting is optional (section 3.2.4).<br>
*Vì sao đúng: walkthrough do author dẫn, phục vụ nhiều mục tiêu như giáo dục người review, tạo ý tưởng mới, đạt đồng thuận; chuẩn bị cá nhân trước buổi họp không bắt buộc (mục 3.2.4).*

a) wrong: an informal review follows no defined process and its main objective is detecting anomalies; it does not stress an author-led session for sharing knowledge.<br>
*a) sai: informal review không theo quy trình xác định, mục tiêu chính là phát hiện anomaly; không nhấn mạnh việc author dẫn để chia sẻ kiến thức.*

c) wrong: a technical review is led by a moderator, the reviewers are technically qualified, and its main objectives are consensus and decisions on technical problems.<br>
*c) sai: technical review do moderator dẫn, người review có chuyên môn kỹ thuật, mục tiêu chính là đồng thuận và ra quyết định về vấn đề kỹ thuật.*

d) wrong: an inspection is the most formal type, follows the complete process, requires individual preparation, and the author cannot act as review leader or scribe.<br>
*d) sai: inspection là loại hình thức nhất, theo đủ quy trình, có chuẩn bị cá nhân, author không được làm review leader hay scribe.*

Tip: "led by the author" + "educating reviewers" → walkthrough.<br>
*Mẹo: "led by the author" + "educating reviewers" → walkthrough.*

### Câu 19

**Đáp án: a** · K2 · FL-4.1.1

Why it is correct: black-box test cases are based on specified behavior and independent of the implementation, so when the code changes but the required behavior does not, the test cases remain usable (section 4.1).<br>
*Vì sao đúng: test case black-box dựa trên hành vi đặc tả, độc lập với cách cài đặt, nên khi code đổi mà hành vi yêu cầu không đổi thì test case vẫn dùng được (mục 4.1).*

b) wrong: only white-box test cases depend on the internal structure; these test cases come from the published tax rules.<br>
*b) sai: chỉ test case white-box phụ thuộc cấu trúc bên trong; test case ở đây lấy từ quy tắc thuế đã công bố.*

c) wrong: test cases derived from a specification (the tax rules) are black-box, not experience-based.<br>
*c) sai: test case lấy từ đặc tả (quy tắc thuế) là black-box, không phải experience-based.*

d) wrong: white-box test cases can only be created after the design or code exists.<br>
*d) sai: white-box chỉ tạo được sau khi có design hoặc code.*

Tip: "code refactored, behavior unchanged" is the classic question about the implementation independence of black-box testing.<br>
*Mẹo: "refactor code, behavior unchanged" là câu hỏi kinh điển cho tính độc lập với implementation của black-box.*

### Câu 20

**Đáp án: d** · K3 · FL-4.2.1

Step 1, identify the partitions (section 4.2.1): 6 partitions.<br>
*Bước 1, chia partition (mục 4.2.1): 6 partition.*

| Partition | Giá trị | Loại |
|---|---|---|
| P1 | nhỏ hơn 0 | invalid |
| P2 | 0–5 | valid (free) |
| P3 | 6–17 | valid (child) |
| P4 | 18–64 | valid (adult) |
| P5 | 65–120 | valid (senior) |
| P6 | lớn hơn 120 | invalid |

Step 2, check each option<br>
*Bước 2, kiểm từng lựa chọn*

- a) 0 → P2, 6 → P3, 18 → P4, 65 → P5, 120 → P5: P1 and P6 are missing, wrong.<br>
  *a) 0 → P2, 6 → P3, 18 → P4, 65 → P5, 120 → P5: thiếu P1 và P6, sai.*
- b) -3 → P1, 4 → P2, 15 → P3, 30 → P4, 64 → P4, 130 → P6: P5 is missing, wrong.<br>
  *b) -3 → P1, 4 → P2, 15 → P3, 30 → P4, 64 → P4, 130 → P6: thiếu P5, sai.*
- c) covers all 6 partitions but uses 7 values (2 and 5 are both in P2), not minimal, wrong.<br>
  *c) phủ đủ 6 partition nhưng dùng 7 giá trị (2 và 5 cùng P2), không tối thiểu, sai.*
- d) -1 → P1, 3 → P2, 10 → P3, 40 → P4, 70 → P5, 121 → P6: all 6 partitions with 6 values, correct.<br>
  *d) -1 → P1, 3 → P2, 10 → P3, 40 → P4, 70 → P5, 121 → P6: đủ 6 partition với 6 giá trị, đúng.*

Tip: the minimum number of tests for EP on one variable = the number of partitions (invalid ones included); a common trap is an option that uses boundary values but puts 2 values into the same partition.<br>
*Mẹo: số test tối thiểu cho EP 1 biến = số partition (tính cả invalid); bẫy hay gặp là lựa chọn dùng giá trị biên nhưng dồn 2 giá trị vào cùng một partition.*

### Câu 21

**Đáp án: a** · K3 · FL-4.2.2

Step 1, partitions and boundary values (section 4.2.2):<br>
*Bước 1, partition và giá trị biên (mục 4.2.2):*

| Partition | Giá trị | Boundary value |
|---|---|---|
| invalid thấp | ≤ 5 | 5 |
| standard | 6–60 | 6, 60 |
| long-term | 61–120 | 61, 120 |
| invalid cao | ≥ 121 | 121 |

Step 2, coverage items of 2-value BVA: each boundary value and its closest neighbor in the adjacent partition, 6 items in total: 5, 6, 60, 61, 120, 121.<br>
*Bước 2, coverage item của 2-value BVA: mỗi biên gồm chính nó và hàng xóm gần nhất ở partition kề, tổng cộng 6 item: 5, 6, 60, 61, 120, 121.*

Step 3, compare with the executed tests: 6 ✓, 30 (not an item), 60 ✓, 62 (not an item), 120 ✓. Covered 3/6 = 50%.<br>
*Bước 3, đối chiếu test đã chạy: 6 ✓, 30 (không phải item), 60 ✓, 62 (không phải item), 120 ✓. Phủ 3/6 = 50 %.*

b) wrong: 60% is 3/5, one item is missing from the count.<br>
*b) sai: 60 % là 3/5, đếm thiếu một item.*

c) wrong: 67% = 4/6, treating 62 as a boundary value (the boundary is 61).<br>
*c) sai: 67 % = 4/6, nhầm 62 là giá trị biên (biên là 61).*

d) wrong: 75% = 3/4, forgetting the boundaries of the two invalid partitions (5 and 121).<br>
*d) sai: 75 % = 3/4, quên biên của hai partition invalid (5 và 121).*

Tip: always draw the number line and list all items before counting; invalid partitions have boundary values too.<br>
*Mẹo: luôn vẽ trục số và liệt kê đủ item trước khi đếm; partition invalid cũng có giá trị biên.*

### Câu 22

**Đáp án: c** · K3 · FL-4.2.3

Step 1, map the test cases to rules (the coverage items are the feasible columns, section 4.2.3):<br>
*Bước 1, ánh xạ test case vào rule (coverage item là các cột khả thi, mục 4.2.3):*

| Test | Flexible<br>*Linh hoạt* | ≥ 24 h | Loyalty<br>*Thân thiết* | Rule |
|---|---|---|---|---|
| TC1 | T | F | F | R1 (flexible thì 2 điều kiện sau không quan trọng) |
| TC2 | F | T | T | R2 |
| TC3 | F | F | F | R5 |
| TC4 | T | T | T | R1 (trùng) |
| TC5 | F | T (đúng 24 h là "at least 24 hours") | F | R3 |

Step 2, count: R1, R2, R3 and R5 are covered; R4 is not. Coverage = 4/5 = 80%.<br>
*Bước 2, đếm: phủ R1, R2, R3, R5; chưa phủ R4. Coverage = 4/5 = 80 %.*

a) wrong: 60% = 3/5, which happens when "exactly 24 hours" is taken as F and TC5 falls into R5 (same as TC3).<br>
*a) sai: 60 % = 3/5, xảy ra khi coi "đúng 24 giờ" là F, TC5 rơi vào R5 (trùng TC3).*

b) wrong: 62.5% = 5/8, counting the 8 combinations of a full table; the coverage items are the columns of the given table, not all combinations.<br>
*b) sai: 62,5 % = 5/8, đếm theo 8 tổ hợp của bảng đầy đủ; coverage item là các cột của bảng đã cho, không phải mọi tổ hợp.*

d) wrong: 100% counts 5 test cases for 5 rules; TC4 hits the same rule as TC1.<br>
*d) sai: 100 % là đếm 5 test case cho 5 rule; TC4 trùng rule với TC1.*

Tip: same question type as sample exam B, question 22; read words such as "at least" and "more than" carefully in conditions with boundary values.<br>
*Mẹo: cùng dạng với đề mẫu B câu 22; đọc kỹ từ "at least", "more than" ở điều kiện có giá trị biên.*

### Câu 23

**Đáp án: b** · K3 · FL-4.2.4

Step 1, count the valid transitions: 6 (Created→Paid, Created→Cancelled, Paid→Shipped, Paid→Cancelled, Shipped→Delivered, Delivered→Returned) (section 4.2.4).<br>
*Bước 1, đếm valid transition: 6 (Created→Paid, Created→Cancelled, Paid→Shipped, Paid→Cancelled, Shipped→Delivered, Delivered→Returned) (mục 4.2.4).*

Step 2, find the final states: Cancelled and Returned have no outgoing transitions, so a test case that enters them stops there.<br>
*Bước 2, tìm trạng thái cuối: Cancelled và Returned không có transition đi ra, nên một test case đã vào đó thì dừng.*

Step 3, reason about the minimum number of tests<br>
*Bước 3, lập luận số test tối thiểu*

- 2 transitions lead into Cancelled (from Created and from Paid), and each test case can enter Cancelled only once, so at least 2 test cases must end in Cancelled;<br>
  *có 2 transition đi vào Cancelled (từ Created và từ Paid), mỗi test case chỉ vào Cancelled được 1 lần, nên cần ít nhất 2 test case kết thúc ở Cancelled;*
- the transition Delivered→Returned ends in Returned, so one more test case that does not enter Cancelled is needed;<br>
  *transition Delivered→Returned kết thúc ở Returned, nên cần thêm 1 test case không đi vào Cancelled;*
- minimum 3 test cases.<br>
  *tối thiểu 3 test case.*

Step 4, sample test set<br>
*Bước 4, bộ test mẫu*

- TC1: cancel;<br>
  *TC1: cancel;*
- TC2: pay, cancel;<br>
  *TC2: pay, cancel;*
- TC3: pay, ship, deliver, return.<br>
  *TC3: pay, ship, deliver, return.*

a) wrong: 2 test cases are not enough, because 3 transitions (2 cancel and return) lead into states with no way out.<br>
*a) sai: 2 test case không đủ, vì 3 transition (2 cancel và return) cùng dẫn vào trạng thái không có đường ra.*

c) wrong: 4 test cases achieve coverage but are not the minimum.<br>
*c) sai: 4 test case phủ được nhưng không tối thiểu.*

d) wrong: 6 is the number of transitions; one test case usually covers several transitions.<br>
*d) sai: 6 là số transition, mỗi test case thường phủ nhiều transition.*

Tip: for "minimum number of test cases" questions, count the transitions that lead into dead-end states (no way out); that is usually the lower bound.<br>
*Mẹo: với câu "minimum number of test cases", đếm số transition dẫn vào trạng thái cụt (không có đường ra); đó thường là cận dưới.*

### Câu 24

**Đáp án: b** · K2 · FL-4.3.1

Why it is correct: statement coverage = executable statements exercised / total executable statements (section 4.3.1). T1 ∪ T2 = {1–12} ∪ {1–5, 13–17} = {1–17}, i.e. 17 statements; 17/20 = 85%.<br>
*Vì sao đúng: statement coverage = số statement thực thi được đã chạy / tổng số statement thực thi được (mục 4.3.1). T1 ∪ T2 = {1–12} ∪ {1–5, 13–17} = {1–17}, tức 17 statement; 17/20 = 85 %.*

a) wrong: 60% = 12/20, counting only T1.<br>
*a) sai: 60 % = 12/20, chỉ tính T1.*

c) wrong: 100% requires statements 18–20 as well, which no test exercises.<br>
*c) sai: 100 % đòi hỏi chạy cả statement 18–20, chưa test nào chạy.*

d) wrong: 110% = (12 + 10)/20 counts statements 1–5 twice; coverage never exceeds 100%.<br>
*d) sai: 110 % = (12 + 10)/20, cộng trùng statement 1–5; coverage không bao giờ vượt 100 %.*

Tip: same question type as sample exam B, question 24; the coverage of a test suite is a union, not a sum.<br>
*Mẹo: cùng dạng với đề mẫu B câu 24; coverage của bộ test là phép hợp, không phải phép cộng.*

### Câu 25

**Đáp án: d** · K2 · FL-4.3.3

Why it is correct: a general strength of white-box testing is that it considers the entire implementation, so it can detect defects even when the specification is vague, outdated or incomplete (section 4.3.3).<br>
*Vì sao đúng: điểm mạnh chung của white-box là xét toàn bộ phần cài đặt, nên phát hiện được defect kể cả khi đặc tả mơ hồ, lỗi thời hoặc thiếu (mục 4.3.3).*

a) wrong: this is a weakness: if the software does not implement a requirement, white-box testing may not detect the resulting defect of omission.<br>
*a) sai: đây là điểm yếu: nếu phần mềm không cài đặt một requirement, white-box có thể không phát hiện defect thiếu sót (defect of omission).*

b) wrong: white-box testing is based on the code and does not need an updated specification.<br>
*b) sai: white-box dựa vào code, không cần đặc tả cập nhật.*

c) wrong: white-box techniques can also be used in static testing, for example dry runs of code not yet ready for execution, or pseudocode.<br>
*c) sai: white-box dùng được cả trong static testing, ví dụ dry run code chưa sẵn sàng chạy, pseudocode.*

Tip: white-box is strong when the spec is poor and weak when the code lacks a feature.<br>
*Mẹo: white-box mạnh khi spec kém, yếu khi code thiếu tính năng.*

### Câu 26

**Đáp án: d** · K2 · FL-4.4.1

Why it is correct: a fault attack is a way to implement error guessing: create or obtain a list of possible errors, defects and failures, then design tests that expose those defects or cause those failures (section 4.4.1).<br>
*Vì sao đúng: fault attack là cách triển khai error guessing: lập hoặc thu thập danh sách error, defect, failure có thể xảy ra rồi thiết kế test để lộ defect hoặc gây failure tương ứng (mục 4.4.1).*

a) wrong: that is session-based exploratory testing (time box, test charter, debriefing).<br>
*a) sai: đó là session-based exploratory testing (time box, test charter, debriefing).*

b) wrong: that is checklist-based testing (for example usability heuristics).<br>
*b) sai: đó là checklist-based testing (ví dụ heuristics usability).*

c) wrong: that is boundary value analysis, a black-box technique.<br>
*c) sai: đó là boundary value analysis, một kỹ thuật black-box.*

Tip: "list of possible errors, defects and failures" → fault attack / error guessing; "list of test conditions to check" → checklist-based testing.<br>
*Mẹo: "list of possible errors, defects and failures" → fault attack / error guessing; "list of test conditions to check" → checklist-based.*

### Câu 27

**Đáp án: b, e** · K2 · FL-4.4.2

Why they are correct<br>
*Vì sao đúng*

- b) exploratory testing can incorporate other techniques, for example equivalence partitioning (section 4.4.2);<br>
  *b) exploratory testing có thể kết hợp kỹ thuật khác, ví dụ equivalence partitioning (mục 4.4.2);*
- e) exploratory testing is useful to complement other, more formal techniques (section 4.4.2).<br>
  *e) exploratory testing hữu ích để bổ sung cho các kỹ thuật hình thức hơn (mục 4.4.2).*

a) wrong: exploratory testing is useful precisely when specifications are few or inadequate; tests are designed while they are executed.<br>
*a) sai: exploratory testing hữu ích chính khi đặc tả ít hoặc không đầy đủ; test được thiết kế cùng lúc khi chạy.*

c) wrong: exploratory testing is more effective when the tester is experienced and has domain knowledge, analytical skills, curiosity and creativity.<br>
*c) sai: exploratory testing hiệu quả hơn khi tester có kinh nghiệm, kiến thức domain, kỹ năng phân tích, tò mò, sáng tạo.*

d) wrong: in session-based testing the test charter contains test objectives that guide the testing; test objectives are still needed.<br>
*d) sai: trong session-based testing, test charter chứa test objective để dẫn hướng; test objective vẫn cần.*

Tip: same question type as sample exam B, question 26 (choose 2 about exploratory testing); remember its two use cases: poor specifications and time pressure.<br>
*Mẹo: cùng dạng với đề mẫu B câu 26 (chọn 2 về exploratory testing); nhớ 2 tình huống dùng: spec kém, áp lực thời gian.*

### Câu 28

**Đáp án: a** · K2 · FL-4.5.2

Why it is correct: acceptance criteria are used to define the scope of the user story, reach consensus, describe positive and negative scenarios, serve as a basis for user story acceptance testing, and support planning and estimation (section 4.5.2).<br>
*Vì sao đúng: acceptance criteria dùng để xác định phạm vi user story, đạt đồng thuận, mô tả kịch bản tích cực và tiêu cực, làm cơ sở cho acceptance testing của user story, giúp lập kế hoạch và ước lượng (mục 4.5.2).*

b) wrong: acceptance criteria describe both positive and negative scenarios.<br>
*b) sai: acceptance criteria mô tả cả kịch bản tích cực và tiêu cực.*

c) wrong: a bullet-point list is rule-oriented; scenario-oriented criteria use Given/When/Then.<br>
*c) sai: danh sách gạch đầu dòng là rule-oriented; scenario-oriented dùng Given/When/Then.*

d) wrong: teams may use a custom format, as long as the acceptance criteria are well defined and unambiguous.<br>
*d) sai: nhóm có thể dùng định dạng riêng, miễn là acceptance criteria rõ ràng, không mơ hồ.*

Tip: Given/When/Then → scenario-oriented; bullet list or input-output table → rule-oriented.<br>
*Mẹo: Given/When/Then → scenario-oriented; bullet list, bảng input-output → rule-oriented.*

### Câu 29

**Đáp án: b** · K3 · FL-4.5.3

Why it is correct: check each condition of b: second renewal (AC1 allows at most 2), nobody has reserved the book (AC2), fines of €8 do not exceed €10 (AC4), new due date = 10 March + 14 days = 24 March (AC3, counted from the current due date). The expected result matches every AC.<br>
*Vì sao đúng: kiểm từng điều kiện của b: gia hạn lần 2 (AC1 cho tối đa 2 lần), không ai đặt trước (AC2), tiền phạt €8 không vượt €10 (AC4), hạn mới = 10/3 + 14 ngày = 24/3 (AC3, tính từ hạn hiện tại). Kết quả mong đợi khớp mọi AC.*

a) wrong: the book has already been renewed twice, so this is the third renewal and AC1 requires a rejection.<br>
*a) sai: sách đã gia hạn 2 lần, lần này là lần 3, theo AC1 phải bị từ chối.*

c) wrong: it counts 14 days from the renewal date (5 March + 14 = 19 March); AC3 requires counting from the current due date.<br>
*c) sai: tính 14 ngày từ ngày gia hạn (5/3 + 14 = 19/3); AC3 yêu cầu tính từ hạn hiện tại.*

d) wrong: the book is reserved by another member, so AC2 requires a rejection.<br>
*d) sai: sách đã có người đặt trước, theo AC2 phải bị từ chối.*

Tip: in ATDD questions, check every acceptance criterion against every option; questions often hide one violated condition in the precondition.<br>
*Mẹo: với câu ATDD, kiểm từng acceptance criterion cho từng lựa chọn; đề hay giấu một điều kiện vi phạm trong phần precondition.*

### Câu 30

**Đáp án: b** · K2 · FL-5.1.1

Why it is correct: test logs are work products of test execution (section 1.4.3), not content of a test plan.<br>
*Vì sao đúng: test log là work product của test execution (mục 1.4.3), không phải nội dung của test plan.*

a) wrong: a risk register (product and project risks) is typical test plan content (section 5.1.1).<br>
*a) sai: risk register (product risk, project risk) là nội dung điển hình của test plan (mục 5.1.1).*

c) wrong: communication (forms, frequency, document templates) is test plan content.<br>
*c) sai: communication (hình thức, tần suất, mẫu tài liệu) là nội dung của test plan.*

d) wrong: budget and schedule are test plan content.<br>
*d) sai: budget and schedule là nội dung của test plan.*

Tip: a test plan describes intentions (context, assumptions, stakeholders, communication, risk register, test approach, budget, schedule); actual results live in logs and reports.<br>
*Mẹo: test plan nói về dự định (context, giả định, stakeholder, communication, risk register, test approach, budget, schedule); kết quả thực tế nằm ở log và report.*

### Câu 31

**Đáp án: d** · K3 · FL-5.1.4

Why it is correct: according to section 5.1.4, E = (a + 4m + b) / 6 and SD = (b − a) / 6:<br>
*Vì sao đúng: theo mục 5.1.4, E = (a + 4m + b) / 6 và SD = (b − a) / 6:*

- E = (12 + 4 × 18 + 36) / 6 = 120 / 6 = 20;<br>
  *E = (12 + 4 × 18 + 36) / 6 = 120 / 6 = 20;*
- SD = (36 − 12) / 6 = 4;<br>
  *SD = (36 − 12) / 6 = 4;*
- estimate: 20 ± 4 person-days (16 to 24).<br>
  *ước lượng: 20 ± 4 person-day (16 đến 24).*

a) wrong: it uses the most likely value (18) instead of E.<br>
*a) sai: lấy most likely (18) thay cho E.*

b) wrong: SD computed wrongly as (36 − 12) / 4 = 6.<br>
*b) sai: SD tính sai là (36 − 12) / 4 = 6.*

c) wrong: 22 is the plain average (12 + 18 + 36) / 3, without the weight 4 for m.<br>
*c) sai: 22 là trung bình cộng thường (12 + 18 + 36) / 3, không có trọng số 4 cho m.*

Tip: remember "1-4-1 divided by 6" for E and "range (b − a) divided by 6" for SD.<br>
*Mẹo: nhớ "1-4-1 chia 6" cho E và "khoảng (b − a) chia 6" cho SD.*

### Câu 32

**Đáp án: a** · K3 · FL-5.1.5

Why it is correct: execute by priority, but if a high-priority test depends on a lower-priority test, that test must run first (section 5.1.5). At each step pick the highest-priority test among those whose dependencies are met:<br>
*Vì sao đúng: chạy theo priority, nhưng test có priority cao mà phụ thuộc test priority thấp hơn thì test kia phải chạy trước (mục 5.1.5). Lần lượt chọn test có priority cao nhất trong các test đã đủ điều kiện:*

| Lượt | Test đủ điều kiện | Chọn |
|---|---|---|
| 1 | TC5 | TC5 |
| 2 | TC3 | TC3 |
| 3 | TC4 (2), TC6 (3) | TC4 |
| 4 | TC1 (1), TC6 (3) | **TC1** |
| 5 | TC6 | TC6 |
| 6 | TC2 | TC2 |

b) wrong: TC3 runs second.<br>
*b) sai: TC3 chạy thứ hai.*

c) wrong: TC4 runs third.<br>
*c) sai: TC4 chạy thứ ba.*

d) wrong: TC6 runs fifth, because once TC4 is done, TC1 (priority 1) becomes eligible.<br>
*d) sai: TC6 chạy thứ năm, vì sau khi TC4 xong thì TC1 (priority 1) đã đủ điều kiện.*

Tip: same question type as sample exam B, question 32; build a "step / eligible tests / chosen" table so that no dependency is missed.<br>
*Mẹo: cùng dạng với đề mẫu B câu 32; lập bảng "lượt / test đủ điều kiện / chọn" để không sót phụ thuộc.*

### Câu 33

**Đáp án: c** · K1 · FL-5.1.6

Why it is correct: the higher the layer, the lower the test granularity and isolation, and the longer the execution time (section 5.1.6).<br>
*Vì sao đúng: càng lên cao, test granularity càng thấp, isolation càng thấp, thời gian chạy càng dài (mục 5.1.6).*

a) wrong: the bottom of the pyramid holds many small, isolated, fast tests; slow end-to-end tests sit at the top.<br>
*a) sai: đáy pyramid là test nhỏ, độc lập, nhanh, số lượng nhiều; test end-to-end chậm nằm ở đỉnh.*

b) wrong: the number and names of layers can differ; Cohn's original model has 3 layers, but there are many variants.<br>
*b) sai: số tầng và tên tầng có thể khác nhau; mô hình gốc của Cohn có 3 tầng, nhưng còn nhiều biến thể.*

d) wrong: the top layer usually needs only a few tests.<br>
*d) sai: tầng đỉnh thường chỉ cần ít test.*

Tip: bottom: many, small, fast, isolated; top: few, large, slow, less isolated.<br>
*Mẹo: đáy: nhiều, nhỏ, nhanh, cô lập; đỉnh: ít, lớn, chậm, ít cô lập.*

### Câu 34

**Đáp án: a, d** · K2 · FL-5.2.2

Why they are correct: product risks relate to the quality characteristics of the product (section 5.2.2):<br>
*Vì sao đúng: product risk gắn với đặc tính chất lượng của sản phẩm (mục 5.2.2):*

- a) a quiz score calculated wrongly is an incorrect calculation, a product risk;<br>
  *a) tính điểm sai là incorrect calculation, product risk;*
- d) videos stalling under heavy load is inadequate response time (performance efficiency), a product risk.<br>
  *d) video bị khựng khi tải lớn là inadequate response time (performance efficiency), product risk.*

b) wrong: a bankrupt supplier is a project risk (supplier issue).<br>
*b) sai: nhà cung cấp phá sản là project risk (supplier issue).*

c) wrong: wrong estimates are a project risk (organizational issue: inaccurate estimates).<br>
*c) sai: ước lượng sai là project risk (organizational issue: inaccurate estimates).*

e) wrong: losing people is a project risk (people issue: shortage of staff).<br>
*e) sai: mất người là project risk (people issue: shortage of staff).*

Tip: ask "is this risk in the product or in the way the project is run?"; the product runs wrongly, slowly or is hard to use → product; people, money, schedule, suppliers → project.<br>
*Mẹo: hỏi "rủi ro này nằm trong sản phẩm hay trong cách làm dự án?"; sản phẩm chạy sai, chậm, khó dùng → product; người, tiền, lịch, nhà cung cấp → project.*

### Câu 35

**Đáp án: c** · K2 · FL-5.2.4

Why it is correct: actions that reduce product risk by testing include selecting testers with experience suited to the risk type, performing reviews and static analysis, and applying test types suited to the affected quality characteristic (section 5.2.4); c combines exactly these actions for the security risk.<br>
*Vì sao đúng: các hành động giảm product risk bằng testing gồm chọn tester có kinh nghiệm phù hợp loại risk, thực hiện review và static analysis, áp dụng test type phù hợp với đặc tính chất lượng bị ảnh hưởng (mục 5.2.4); c gom đúng các hành động này cho rủi ro security.*

a) wrong: that is risk acceptance, not mitigation.<br>
*a) sai: đó là risk acceptance, không phải mitigation.*

b) wrong: that is risk transfer.<br>
*b) sai: đó là risk transfer.*

d) wrong: that is a contingency plan.<br>
*d) sai: đó là contingency plan.*

Tip: the 4 responses to risk in the syllabus: mitigation by testing, acceptance, transfer, contingency plan; only mitigation by testing means "do testing".<br>
*Mẹo: 4 phản ứng với risk theo syllabus: mitigation by testing, acceptance, transfer, contingency plan; chỉ mitigation by testing là "làm test".*

### Câu 36

**Đáp án: c** · K2 · FL-5.3.2

Why it is correct: lessons learned are content of the test completion report and are not in the list of test progress report contents (section 5.3.2).<br>
*Vì sao đúng: lessons learned là nội dung của test completion report, không có trong danh sách nội dung test progress report (mục 5.3.2).*

a) wrong: impediments and workarounds appear in both reports.<br>
*a) sai: impediments và workaround có trong cả hai loại báo cáo.*

b) wrong: test metrics appear in both (the completion report uses metrics from the progress reports).<br>
*b) sai: test metrics có trong cả hai (completion report dùng metrics từ các progress report).*

d) wrong: "testing planned for the next period" appears only in the progress report.<br>
*d) sai: "testing planned for the next period" chỉ có trong progress report.*

Tip: the progress report looks ahead to the next period (next period, new risks); the completion report looks back at everything (summary, deviations, unmitigated risks, lessons learned).<br>
*Mẹo: progress report nhìn về kỳ tới (next period, new risks); completion report nhìn lại toàn bộ (summary, deviations, unmitigated risks, lessons learned).*

### Câu 37

**Đáp án: a** · K2 · FL-5.4.1

Why it is correct: CM ensures that all configuration items, including test items, are uniquely identified, version controlled, tracked for changes and related to each other to maintain traceability (section 5.4).<br>
*Vì sao đúng: CM bảo đảm mọi configuration item, kể cả test item, được định danh duy nhất, quản lý phiên bản, theo dõi thay đổi và liên kết với nhau để giữ traceability (mục 5.4).*

b) wrong: assigning a priority to defects is part of defect management, not CM.<br>
*b) sai: gán priority cho defect là việc của defect management, không phải CM.*

c) wrong: a baseline can still be changed, but only through a formal change control process.<br>
*c) sai: baseline vẫn thay đổi được, nhưng chỉ qua quy trình change control chính thức.*

d) wrong: generating test cases from requirements is the job of a test design tool, not CM.<br>
*d) sai: sinh test case từ requirement là việc của test design tool, không phải CM.*

Tip: CM keywords: "uniquely identified, version controlled, tracked for changes, baseline, change control, revert".<br>
*Mẹo: từ khóa CM: "uniquely identified, version controlled, tracked for changes, baseline, change control, revert".*

### Câu 38

**Đáp án: b** · K3 · FL-5.5.1

Why it is correct: a defect report needs the "identification of the test object and test environment" (section 5.5); the report gives no build version or environment (server, browser), so the person fixing it will find it hard to reproduce the exact conditions.<br>
*Vì sao đúng: defect report cần "identification of the test object and test environment" (mục 5.5); báo cáo không ghi phiên bản build hay môi trường (server, trình duyệt), người sửa khó tái hiện đúng điều kiện.*

a) wrong: the actual result is present, under the label "Observed result" (€120.00).<br>
*a) sai: actual result có, ghi dưới nhãn "Observed result" (€120.00).*

c) wrong: the context is present (test case TC-PAY-014, system testing).<br>
*c) sai: context có (test case TC-PAY-014, system testing).*

d) wrong: the priority is present (High).<br>
*d) sai: priority có (High).*

Tip: same LO as sample exam B, question 38; check the report against the content list in section 5.5 in order: ID, title, date/author, test object + environment, context, description + steps, expected/actual, severity, priority, status, references.<br>
*Mẹo: cùng LO với đề mẫu B câu 38; đối chiếu báo cáo với danh sách nội dung ở mục 5.5 theo thứ tự: ID, title, date/author, test object + environment, context, description + steps, expected/actual, severity, priority, status, references.*

### Câu 39

**Đáp án: c** · K2 · FL-6.1.1

Why it is correct: test execution and test coverage tools support automated test execution and coverage measurement (section 6.1).<br>
*Vì sao đúng: test execution and test coverage tools hỗ trợ chạy test tự động và đo coverage (mục 6.1).*

a) wrong: test management tools manage the SDLC, requirements, tests, defects and configuration; they do not measure branch coverage.<br>
*a) sai: test management tools quản lý SDLC, requirement, test, defect, configuration; không đo branch coverage.*

b) wrong: static testing tools support reviews and static analysis; they do not measure coverage during test runs.<br>
*b) sai: static testing tools hỗ trợ review và static analysis, không đo coverage khi chạy test.*

d) wrong: collaboration tools support communication.<br>
*d) sai: collaboration tools hỗ trợ giao tiếp.*

Tip: "coverage measured during execution" always goes with test execution and test coverage tools.<br>
*Mẹo: "coverage đo khi chạy" luôn đi cùng nhóm test execution and test coverage tools.*

### Câu 40

**Đáp án: d** · K1 · FL-6.2.1

Why it is correct: dependency on the tool vendor, when the vendor goes out of business, retires the tool, sells it or gives poor support, is a risk of test automation (section 6.2).<br>
*Vì sao đúng: phụ thuộc vào nhà cung cấp tool, khi họ ngừng kinh doanh, ngừng tool, bán tool hoặc hỗ trợ kém, là một risk của test automation (mục 6.2).*

a) wrong: unrealistic expectations are a different risk; the scenario does not say the team expected the wrong things from the tool.<br>
*a) sai: kỳ vọng phi thực tế là risk khác, tình huống không nói nhóm kỳ vọng sai về tool.*

b) wrong: the scenario does not suggest that manual testing would have been more appropriate.<br>
*b) sai: tình huống không nói tới việc lẽ ra nên test thủ công.*

c) wrong: the scenario says nothing about estimating the effort to introduce the tool.<br>
*c) sai: tình huống không nói về ước lượng công sức đưa tool vào.*

Tip: "vendor stops support / goes out of business / retires the tool" → dependency on the tool vendor.<br>
*Mẹo: "vendor stops support / goes out of business / retires the tool" → dependency on the tool vendor.*

## Bảng chấm điểm theo chương

Điền số câu đúng của từng chương; mốc 70 % là số câu đúng tối thiểu để không phải ôn lại chương đó.

| Chương | Câu | Số câu | K1 · K2 · K3 | Mốc 70 % | Số câu đúng | Cần ôn lại |
|---|---|---|---|---|---|---|
| 1. Fundamentals of Testing | 1–8 | 8 | 2 · 6 · 0 | 6 | | |
| 2. Testing Throughout the SDLC | 9–14 | 6 | 2 · 4 · 0 | 5 | | |
| 3. Static Testing | 15–18 | 4 | 2 · 2 · 0 | 3 | | |
| 4. Test Analysis and Design | 19–29 | 11 | 0 · 6 · 5 | 8 | | |
| 5. Managing the Test Activities | 30–38 | 9 | 1 · 5 · 3 | 7 | | |
| 6. Test Tools | 39–40 | 2 | 1 · 1 · 0 | 2 | | |
| **Tổng** | 1–40 | 40 | 8 · 24 · 8 | đỗ khi ≥ 26 | | |

- **Câu K3 của đề**: 20, 21, 22, 23, 29 (chương 4) và 31, 32, 38 (chương 5); sai từ 3 câu K3 trở lên thì luyện lại bài tính trước khi làm đề 02.
- **Câu chọn 2**: 27 và 34.
