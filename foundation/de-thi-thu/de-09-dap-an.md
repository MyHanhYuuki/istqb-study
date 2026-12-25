# Đáp án đề thi thử CTFL số 09

Bảng đáp án, bảng chấm theo chương và lời giải từng câu của [đề 09](de-09.md), giải thích dẫn mục syllabus CTFL v4.0.1.

- **Cách chấm**: mỗi câu 1 điểm; câu chọn hai (13, 40) phải đúng cả hai lựa chọn
- **Điểm đỗ**: 26/40; mục tiêu trước khi đăng ký thi là ≥ 32/40
- **Chương dưới 70 %**: đưa vào buổi ôn tiếp theo, ghi câu sai vào [sổ tay lỗi sai](../so-tay-loi-sai.md)
- **Ghi điểm**: bảng "Thi thử" trong [tiến độ](../tien-do.md)
- **Ngôn ngữ**: lời giải song ngữ (tiếng Anh trên, tiếng Việt dưới); mỗi câu ghi đáp án, K-level và LO

## Bảng đáp án

| Câu | Đáp án | LO | K |
|---|---|---|---|
| 1 | c | FL-1.1.2 | K2 |
| 2 | b | FL-1.2.1 | K2 |
| 3 | c | FL-1.2.2 | K1 |
| 4 | b | FL-1.2.3 | K2 |
| 5 | d | FL-1.3.1 | K2 |
| 6 | a | FL-1.4.3 | K2 |
| 7 | b | FL-1.5.1 | K2 |
| 8 | d | FL-1.5.2 | K1 |
| 9 | a | FL-2.1.1 | K2 |
| 10 | c | FL-2.1.2 | K1 |
| 11 | d | FL-2.1.3 | K1 |
| 12 | b | FL-2.1.6 | K2 |
| 13 | b, e | FL-2.2.2 | K2 |
| 14 | c | FL-2.3.1 | K2 |
| 15 | a | FL-3.1.1 | K1 |
| 16 | d | FL-3.1.2 | K2 |
| 17 | b | FL-3.2.2 | K2 |
| 18 | a | FL-3.2.3 | K1 |
| 19 | c | FL-4.1.1 | K2 |
| 20 | b | FL-4.2.1 | K3 |
| 21 | a | FL-4.2.2 | K3 |
| 22 | d | FL-4.2.3 | K3 |
| 23 | c | FL-4.2.4 | K3 |
| 24 | b | FL-4.3.1 | K2 |
| 25 | d | FL-4.3.3 | K2 |
| 26 | a | FL-4.4.1 | K2 |
| 27 | c | FL-4.4.3 | K2 |
| 28 | a | FL-4.5.1 | K2 |
| 29 | b | FL-4.5.3 | K3 |
| 30 | c | FL-5.1.1 | K2 |
| 31 | a | FL-5.1.2 | K1 |
| 32 | d | FL-5.1.4 | K3 |
| 33 | d | FL-5.1.5 | K3 |
| 34 | d | FL-5.1.7 | K2 |
| 35 | a | FL-5.2.3 | K2 |
| 36 | b | FL-5.2.4 | K2 |
| 37 | c | FL-5.3.3 | K2 |
| 38 | a | FL-5.5.1 | K3 |
| 39 | c | FL-6.1.1 | K2 |
| 40 | a, d | FL-6.2.1 | K1 |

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

**Đáp án: c** · K2 · FL-1.1.2

Correct (c): locating the defect (diagnosis) and fixing the code is debugging, an activity separate from testing; re-running the same failed test after the fix is confirmation testing (sections 1.1.2, 2.2.3).<br>
*Đúng (c): tìm vị trí defect (diagnosis) và sửa code là debugging, một hoạt động tách biệt với testing; chạy lại đúng test đã fail sau khi sửa là confirmation testing (mục 1.1.2, 2.2.3).*

a) wrong: test analysis analyzes the test basis to identify test conditions, not to find the faulty line of code.<br>
*a) sai: test analysis phân tích test basis để xác định test condition, không phải tìm dòng code sai.*

b) wrong: the syllabus says testing and debugging are separate activities; testing does not include fixing defects.<br>
*b) sai: syllabus nói testing và debugging là hai hoạt động riêng; testing không bao gồm sửa defect.*

d) wrong: re-running a test after the fix is confirmation testing, part of testing, not debugging.<br>
*d) sai: chạy lại test sau khi sửa là confirmation testing, thuộc testing, không phải debugging.*

Tip: debugging = reproduce, diagnose, fix; then testing comes back with confirmation testing and regression testing.<br>
*Mẹo: debugging = reproduce, diagnose, fix; sau đó testing quay lại với confirmation testing và regression testing.*

### Câu 2

**Đáp án: b** · K2 · FL-1.2.1

Correct (b): testing is a cost-effective way of detecting defects, and the contribution of testing is not limited to the test team: any stakeholder can use testing skills (sections 1.2, 1.2.1); defects are found early and then fixed by debugging.<br>
*Đúng (b): testing là cách phát hiện defect hiệu quả về chi phí, và đóng góp của testing không giới hạn ở test team: bất kỳ stakeholder nào cũng dùng được kỹ năng test (mục 1.2, 1.2.1); defect tìm sớm rồi được sửa bằng debugging.*

a) wrong: no test technique "guarantees" that every result is correct (principle 1).<br>
*a) sai: không test technique nào "guarantee" mọi kết quả đúng (nguyên tắc 1).*

c) wrong: fixing defects is debugging, not testing; testing only contributes indirectly to higher quality.<br>
*c) sai: sửa defect là debugging, không phải testing; testing chỉ gián tiếp góp phần nâng chất lượng.*

d) wrong: testing represents the users indirectly, but it does not make acceptance testing with users unnecessary.<br>
*d) sai: testing là đại diện gián tiếp cho người dùng, nhưng không làm acceptance testing với người dùng trở nên thừa.*

### Câu 3

**Đáp án: c** · K1 · FL-1.2.2

Correct (c): test results are used in both testing and QA: in testing to fix defects, in QA as feedback on how well the development and test processes are performing (section 1.2.2).<br>
*Đúng (c): test result được dùng ở cả testing và QA: trong testing để sửa defect, trong QA để phản hồi về mức độ hiệu quả của quy trình phát triển và quy trình test (mục 1.2.2).*

a) wrong: finding and fixing defects from test results is how testing (QC) uses test results, not QA.<br>
*a) sai: tìm và sửa defect từ kết quả test là cách testing (QC) dùng test result, không phải QA.*

b) wrong: choosing which failure to reproduce first is a matter for testing and debugging, which are product-oriented.<br>
*b) sai: chọn failure nào cần tái hiện trước là việc của testing và debugging, hướng sản phẩm.*

d) wrong: testing cannot prove that a product meets every requirement, and this is not how QA uses test results either.<br>
*d) sai: testing không chứng minh được sản phẩm đáp ứng mọi requirement, và đây cũng không phải cách QA dùng test result.*

Tip: QC is product-oriented and corrective (test results → fix defects); QA is process-oriented and preventive (test results → feedback on the processes).<br>
*Mẹo: QC hướng sản phẩm, khắc phục (test result → sửa defect); QA hướng quy trình, phòng ngừa (test result → phản hồi về quy trình).*

### Câu 4

**Đáp án: b** · K2 · FL-1.2.3

Correct (b): the syllabus says errors and defects are not the only causes of failures; environmental conditions such as radiation or electromagnetic fields can cause defects in firmware and lead to failures (section 1.2.3).<br>
*Đúng (b): syllabus nói error và defect không phải nguyên nhân duy nhất gây failure; điều kiện môi trường như bức xạ, trường điện từ có thể gây defect trong firmware và dẫn tới failure (mục 1.2.3).*

a) wrong: impossible heart rates are wrong behavior observed while the system runs, i.e. a failure, even though no person caused it.<br>
*a) sai: nhịp tim vô lý là hành vi sai quan sát được khi hệ thống chạy, tức là failure, dù không do con người.*

c) wrong: the scenario shows that the cause is the environment; not every failure originates from a human error.<br>
*c) sai: tình huống cho thấy nguyên nhân là môi trường; không phải mọi failure đều bắt nguồn từ error của con người.*

d) wrong: impossible heart rates are a failure (an observed result), not a defect; the electromagnetic field is an environmental condition, not an error (an error is a human mistake).<br>
*d) sai: nhịp tim vô lý là failure (kết quả quan sát được), không phải defect; trường điện từ là điều kiện môi trường, không phải error (error là hành động sai của con người).*

### Câu 5

**Đáp án: d** · K2 · FL-1.3.1

Correct (d): testing is context dependent: there is no single test approach that fits every case; a safety system (fire alarm) and a seat booking module differ in risk, regulations and the rigor required (section 1.3).<br>
*Đúng (d): testing is context dependent: không có một cách tiếp cận test áp dụng chung cho mọi trường hợp; hệ thống an toàn (báo cháy) và module đặt ghế khác nhau về rủi ro, quy định, mức độ nghiêm ngặt cần có (mục 1.3).*

a) wrong: the absence-of-defects fallacy says that fixing all defects may still not meet the users' needs; it does not explain copying the approach of another system.<br>
*a) sai: absence-of-defects fallacy nói về việc sửa hết defect vẫn có thể không đáp ứng nhu cầu người dùng; không giải thích việc chép nguyên cách tiếp cận của hệ thống khác.*

b) wrong: tests wear out is about repeating the same tests on the same system; the question is about the test approach, not about re-running old tests.<br>
*b) sai: tests wear out nói về việc lặp lại cùng test trên cùng hệ thống; đề hỏi về test approach, không phải chạy lại test cũ.*

c) wrong: early testing is about testing early to reduce costs; it is not related to choosing the approach by context.<br>
*c) sai: early testing nói về việc test sớm để giảm chi phí; không liên quan tới việc chọn cách tiếp cận theo bối cảnh.*

Tip: "reuse unchanged the test approach of another project / domain" → testing is context dependent.<br>
*Mẹo: "dùng lại nguyên cách test của dự án / lĩnh vực khác" → testing is context dependent.*

### Câu 6

**Đáp án: a** · K2 · FL-1.4.3

Correct (a): 1C, 2D, 3A, 4B (section 1.4.3).<br>
*Đúng (a): 1C, 2D, 3A, 4B (mục 1.4.3).*

1 → C: prioritized test conditions (e.g., acceptance criteria) are a work product of test analysis.<br>
*1 → C: test condition đã ưu tiên (ví dụ acceptance criteria) là sản phẩm của test analysis.*

2 → D: the test execution schedule is a work product of test implementation.<br>
*2 → D: test execution schedule là sản phẩm của test implementation.*

3 → A: the risk register is a work product of test planning (often part of the test plan).<br>
*3 → A: risk register là sản phẩm của test planning (thường nằm trong test plan).*

4 → B: documentation of control directives is a work product of test monitoring and test control.<br>
*4 → B: tài liệu control directive là sản phẩm của test monitoring and test control.*

Trap: "test schedule" (planning) differs from "test execution schedule" (implementation); "information about risks" is an output of monitoring and control, but the risk register belongs to planning.<br>
*Bẫy: "test schedule" (planning) khác "test execution schedule" (implementation); "information about risks" là đầu ra của monitoring and control, nhưng risk register thuộc planning.*

### Câu 7

**Đáp án: b** · K2 · FL-1.5.1

Correct (b): understanding the permit business and talking to the clerks in their own language is domain knowledge, which according to the syllabus serves to understand and communicate with end users and business representatives (section 1.5.1).<br>
*Đúng (b): hiểu nghiệp vụ cấp phép và nói chuyện với nhân viên bằng ngôn ngữ của họ là domain knowledge, theo syllabus để hiểu và giao tiếp với người dùng cuối, đại diện nghiệp vụ (mục 1.5.1).*

a) wrong: analytical thinking and creativity serve to increase effectiveness; the scenario stresses business experience, not a way of analyzing.<br>
*a) sai: analytical thinking, creativity nhằm tăng effectiveness; tình huống nhấn vào kinh nghiệm nghiệp vụ, không phải cách phân tích.*

c) wrong: technical knowledge (e.g., using suitable tools) serves to increase efficiency.<br>
*c) sai: technical knowledge (ví dụ dùng tool phù hợp) nhằm tăng efficiency.*

d) wrong: testing knowledge means using test techniques; the scenario does not mention any test technique.<br>
*d) sai: testing knowledge là dùng test technique; tình huống không nhắc tới kỹ thuật test nào.*

Tip: technical knowledge → efficiency; testing knowledge, analytical thinking → effectiveness; domain knowledge → understanding and communicating with end users.<br>
*Mẹo: technical knowledge → efficiency; testing knowledge, analytical thinking → effectiveness; domain knowledge → hiểu và giao tiếp với người dùng cuối.*

### Câu 8

**Đáp án: d** · K1 · FL-1.5.2

Correct (d): in the whole team approach, any team member with the necessary knowledge and skills can perform any task, and everyone is responsible for quality (section 1.5.2).<br>
*Đúng (d): trong whole team approach, bất kỳ thành viên nào có kiến thức và kỹ năng cần thiết đều có thể làm bất kỳ việc gì, và mọi người cùng chịu trách nhiệm về chất lượng (mục 1.5.2).*

a) wrong: everyone in the team is responsible for quality, including testers.<br>
*a) sai: mọi người trong đội đều chịu trách nhiệm về chất lượng, kể cả tester.*

b) wrong: the whole team approach puts testers together with the team; high independence is a characteristic of a separate test team (section 1.5.3).<br>
*b) sai: whole team approach cho tester ngồi chung với đội; mức độc lập cao là đặc điểm của đội test riêng (mục 1.5.3).*

c) wrong: testers work with business representatives to help them create suitable acceptance tests, not only to execute tests.<br>
*c) sai: tester cộng tác với business representative để giúp họ tạo acceptance test phù hợp, không chỉ chạy test.*

## Lời giải chương 2

### Câu 9

**Đáp án: a** · K2 · FL-2.1.1

Correct (a): Agile assumes that change may occur throughout the project, so it favors lightweight work product documentation (section 2.1.1).<br>
*Đúng (a): Agile giả định thay đổi có thể xảy ra suốt dự án, nên ưu tiên tài liệu work product nhẹ (lightweight) (mục 2.1.1).*

b) wrong: Agile favors extensive test automation, but manual testing still exists, mostly using experience-based test techniques.<br>
*b) sai: Agile ưu tiên test automation rộng, nhưng manual testing vẫn có, phần lớn dùng experience-based test technique.*

c) wrong: every iteration delivers a working increment, so dynamic testing is done in every iteration.<br>
*c) sai: mỗi iteration giao increment chạy được, nên dynamic testing làm trong mọi iteration.*

d) wrong: on the contrary, Agile favors extensive test automation to make regression testing easier.<br>
*d) sai: ngược lại, Agile ưu tiên test automation rộng để regression testing dễ hơn.*

### Câu 10

**Đáp án: c** · K1 · FL-2.1.2

Correct (c): test analysis and test design for a test level start during the corresponding development phase so that testing adheres to the principle of early testing (section 2.1.2).<br>
*Đúng (c): test analysis và test design cho một test level bắt đầu trong giai đoạn phát triển tương ứng để testing tuân theo nguyên tắc early testing (mục 2.1.2).*

a) wrong: "comprehensive while avoiding redundancy" is the purpose of the practice that each test level has specific objectives.<br>
*a) sai: "comprehensive while avoiding redundancy" là mục đích của thực hành mỗi test level có test objective riêng.*

b) wrong: dynamic testing needs runnable code; here only analysis and design are done.<br>
*b) sai: dynamic testing cần code chạy được; ở đây mới làm analysis và design.*

d) wrong: this practice does not give testers the right to approve work products.<br>
*d) sai: thực hành này không trao cho tester quyền phê duyệt work product.*

Tip: learn the 4 practices with their reasons: a corresponding test activity → quality control; specific objectives → avoiding redundancy; early analysis and design → early testing; reviewing drafts → shift left.<br>
*Mẹo: thuộc 4 thực hành kèm lý do: corresponding test activity → quality control; objective riêng → tránh trùng lặp; analysis và design sớm → early testing; review bản nháp → shift left.*

### Câu 11

**Đáp án: d** · K1 · FL-2.1.3

Correct (d): for TDD, ATDD and BDD alike, the tests may be kept as automated tests to ensure code quality during future adaptations and refactoring (section 2.1.3).<br>
*Đúng (d): với cả TDD, ATDD, BDD, test có thể được giữ lại thành test tự động để bảo đảm chất lượng code khi sửa đổi, refactor về sau (mục 2.1.3).*

a) wrong: the tests are not discarded after the code passes them.<br>
*a) sai: test không bị bỏ đi sau khi code pass.*

b) wrong: BDD even requires the tests to be translated into automatically executable tests; test-first is not manual-only.<br>
*b) sai: BDD còn yêu cầu test được chuyển thành test chạy tự động; test-first không chỉ chạy tay.*

c) wrong: the kept tests become part of the regression suite; they do not replace regression testing.<br>
*c) sai: test được giữ lại chính là một phần của bộ regression, không thay thế regression testing.*

### Câu 12

**Đáp án: b** · K2 · FL-2.1.6

Correct (b): the results of a retrospective should be recorded and are normally part of the test completion report (section 2.1.6).<br>
*Đúng (b): kết quả retrospective cần được ghi lại và thường là một phần của test completion report (mục 2.1.6).*

a) wrong: the participants include developers, architects, the product owner and business analysts, not only testers.<br>
*a) sai: người tham gia gồm cả developer, architect, product owner, business analyst, không chỉ tester.*

c) wrong: a retrospective discusses what went well, what should be improved and how to implement the improvements; it is not a list of defects.<br>
*c) sai: retrospective bàn điều gì làm tốt, điều gì cần cải tiến và cách áp dụng; không phải danh sách defect.*

d) wrong: a retrospective is a continuous improvement mechanism and is still needed when the exit criteria are met.<br>
*d) sai: retrospective là cơ chế cải tiến liên tục, vẫn cần dù đạt exit criteria.*

### Câu 13

**Đáp án: b, e** · K2 · FL-2.2.2

Correct (b): many non-functional tests are derived from functional tests, using the same tests but checking an extra non-functional constraint while the function runs, e.g., response time (section 2.2.2).<br>
*Đúng (b): nhiều non-functional test lấy từ functional test, dùng cùng test nhưng kiểm thêm ràng buộc phi chức năng khi thực hiện chức năng, ví dụ thời gian phản hồi (mục 2.2.2).*

Correct (e): the main objective of functional testing is to check functional completeness, functional correctness and functional appropriateness.<br>
*Đúng (e): mục tiêu chính của functional testing là kiểm functional completeness, functional correctness và functional appropriateness.*

a) wrong: all four test types can be applied at every test level; white-box testing is also based on the architecture, work flows and data flows.<br>
*a) sai: cả bốn test type áp dụng được ở mọi test level; white-box còn dựa trên kiến trúc, work flow, data flow.*

c) wrong: deriving tests from the internal structure (work flows, data flows) is white-box testing.<br>
*c) sai: lấy test từ cấu trúc bên trong (work flow, data flow) là white-box testing.*

d) wrong: the syllabus encourages starting non-functional testing early where possible (reviews, component testing); finding non-functional defects late is a serious threat.<br>
*d) sai: syllabus khuyến khích non-functional testing bắt đầu sớm khi có thể (review, component testing); phát hiện defect phi chức năng muộn là mối đe dọa lớn.*

### Câu 14

**Đáp án: c** · K2 · FL-2.3.1

Correct (c): testing a change to an operational system includes evaluating that the change was implemented successfully and checking for regressions in the unchanged parts (usually most of the system) (section 2.3).<br>
*Đúng (c): test thay đổi trên hệ thống đang vận hành gồm đánh giá thay đổi được triển khai thành công và kiểm tra regression ở phần không đổi (thường là phần lớn hệ thống) (mục 2.3).*

a) wrong: it skips regression in the unchanged parts.<br>
*a) sai: bỏ qua regression ở phần không đổi.*

b) wrong: a planned enhancement (release-based) is also a trigger for maintenance testing, not only a hot fix.<br>
*b) sai: planned enhancement (release-based) cũng là trigger của maintenance testing, không chỉ hot fix.*

d) wrong: the scope of maintenance testing depends on the risk level, the size of the system and the size of the change; it does not by default re-run all the old tests.<br>
*d) sai: phạm vi maintenance testing phụ thuộc mức rủi ro, kích thước hệ thống và kích thước thay đổi, không mặc định chạy lại toàn bộ test cũ.*

## Lời giải chương 3

### Câu 15

**Đáp án: a** · K1 · FL-3.1.1

Correct (a): static analysis needs a work product with a structure to check against, e.g., a model, code or text with a formal syntax (section 3.1.1).<br>
*Đúng (a): static analysis cần work product có cấu trúc để kiểm, ví dụ model, code hoặc văn bản có cú pháp hình thức (mục 3.1.1).*

b, c) wrong: meeting minutes and a free-text test charter can be reviewed, but they have no formal syntax for a tool to analyze.<br>
*b, c) sai: biên bản họp và test charter viết tự do review được, nhưng không có cú pháp hình thức để tool phân tích.*

d) wrong: third-party executable code that must not be analyzed for legal reasons is an example of a work product not suitable for static testing.<br>
*d) sai: code chạy được của bên thứ ba bị cấm phân tích vì lý do pháp lý là ví dụ work product không phù hợp cho static testing.*

Trap: "can be reviewed" (anything that can be read and understood) differs from "can be statically analyzed" (needs a formal structure).<br>
*Bẫy: "review được" (mọi thứ đọc hiểu được) khác "static analysis được" (cần cấu trúc hình thức).*

### Câu 16

**Đáp án: d** · K2 · FL-3.1.2

Correct (d): early static testing creates a shared understanding among stakeholders and improves communication, which is why the syllabus recommends involving a wide variety of stakeholders (section 3.1.2).<br>
*Đúng (d): static testing sớm tạo hiểu biết chung giữa các stakeholder và cải thiện giao tiếp, vì vậy syllabus khuyên mời nhiều loại stakeholder (mục 3.1.2).*

a) wrong: there is no way to guarantee finding all defects.<br>
*a) sai: không có cách nào bảo đảm tìm hết defect.*

b) wrong: static testing complements dynamic testing and acceptance testing; it does not replace them.<br>
*b) sai: static testing bổ sung chứ không thay thế dynamic testing hay acceptance testing.*

c) wrong: there is no rule that every stakeholder must approve each defect report.<br>
*c) sai: không có quy định mọi stakeholder phải phê duyệt từng defect report.*

### Câu 17

**Đáp án: b** · K2 · FL-3.2.2

Correct (b): in fixing and reporting, a defect report is created for each defect so that the corrections can be followed up; when the exit criteria are reached, the work product is accepted and the review results are reported (section 3.2.2).<br>
*Đúng (b): ở fixing and reporting, mỗi defect có defect report để theo dõi việc sửa; khi đạt exit criteria thì work product được chấp nhận, kết quả review được báo cáo (mục 3.2.2).*

a) wrong: review initiation takes place before the review: it makes sure the participants have the work product, understand their roles and receive everything needed.<br>
*a) sai: review initiation diễn ra trước khi review: bảo đảm người tham gia có work product, hiểu vai trò, nhận đủ tài liệu.*

c) wrong: individual review is when each reviewer reviews alone and logs anomalies.<br>
*c) sai: individual review là lúc từng reviewer tự review, ghi anomaly.*

d) wrong: communication and analysis is the meeting that analyzes and discusses anomalies and decides on status, ownership and quality level; the scenario takes place after that meeting.<br>
*d) sai: communication and analysis là buổi họp phân tích, thảo luận anomaly, quyết định trạng thái, người phụ trách và mức chất lượng; tình huống diễn ra sau buổi họp đó.*

Tip: "defect report, exit criteria reached, work product accepted, results reported" → fixing and reporting; "decide status, ownership, quality level" → communication and analysis.<br>
*Mẹo: "defect report, exit criteria reached, work product accepted, results reported" → fixing and reporting; "decide status, ownership, quality level" → communication and analysis.*

### Câu 18

**Đáp án: a** · K1 · FL-3.2.3

Correct (a): the moderator (facilitator) makes sure the review meeting runs effectively: mediation, time management and a safe environment in which everyone can speak freely (section 3.2.3).<br>
*Đúng (a): moderator (facilitator) bảo đảm buổi họp review hiệu quả: hòa giải, quản lý thời gian, giữ môi trường an toàn để mọi người nói thẳng (mục 3.2.3).*

b) wrong: the review leader takes overall responsibility: choosing the participants and organizing when and where.<br>
*b) sai: review leader chịu trách nhiệm chung: chọn người tham gia, tổ chức khi nào, ở đâu.*

c) wrong: the scribe collates anomalies and records review information.<br>
*c) sai: scribe tổng hợp anomaly và ghi thông tin review.*

d) wrong: the manager decides what is reviewed and provides resources.<br>
*d) sai: manager quyết định review gì và cấp nguồn lực.*

## Lời giải chương 4

### Câu 19

**Đáp án: c** · K2 · FL-4.1.1

Correct (c): designing tests from the discount rules described in the pricing policy (a specification of behavior, without looking at the internal structure) is black-box testing (section 4.1).<br>
*Đúng (c): thiết kế test từ quy tắc giảm giá được mô tả trong chính sách giá (đặc tả hành vi, không xét cấu trúc bên trong) là black-box (mục 4.1).*

a) wrong: being based on the branches of a function is white-box testing (branch testing).<br>
*a) sai: dựa trên nhánh của hàm là white-box (branch testing).*

b) wrong: being based on a list of failures seen in similar apps is experience-based testing (error guessing).<br>
*b) sai: dựa trên danh sách failure từng gặp ở ứng dụng tương tự là experience-based (error guessing).*

d) wrong: a time-boxed session guided by a test charter is exploratory testing, which is experience-based.<br>
*d) sai: phiên có giới hạn thời gian theo test charter là exploratory testing, thuộc experience-based.*

### Câu 20

**Đáp án: b** · K3 · FL-4.2.1

Partitions (section 4.2.1): P1 below 30 (low error), P2 30–99, P3 100–139, P4 140–179, P5 180–220, P6 above 220 (high error). 6 partitions in total, including 2 invalid partitions.<br>
*Phân vùng (mục 4.2.1): P1 dưới 30 (lỗi thấp), P2 30–99, P3 100–139, P4 140–179, P5 180–220, P6 trên 220 (lỗi cao). Tổng 6 phân vùng, kể cả 2 phân vùng invalid.*

Covered: 25 → P1; 99 → P2; 100 → P3; 150 and 179 → P4. 4 partitions covered.<br>
*Đã phủ: 25 → P1; 99 → P2; 100 → P3; 150 và 179 → P4. Phủ 4 phân vùng.*

Correct (b): 4 / 6 = 67 %.<br>
*Đúng (b): 4 / 6 = 67 %.*

a) wrong: 50 % = 3/6 counts one partition too few (usually by putting 99 and 100 in the same partition).<br>
*a) sai: 50 % = 3/6, đếm thiếu một phân vùng (thường do nhầm 99 và 100 cùng phân vùng).*

c) wrong: 83 % = 5/6 counts 5 values as 5 partitions; 150 and 179 are both in P4.<br>
*c) sai: 83 % = 5/6, đếm 5 giá trị thành 5 phân vùng; 150 và 179 cùng P4.*

d) wrong: there is no value yet in P5 or P6.<br>
*d) sai: chưa có giá trị nào trong P5 và P6.*

Tip: EP coverage counts the partitions reached, not the number of tests; two values in the same partition count once.<br>
*Mẹo: EP coverage đếm phân vùng được chạm tới, không đếm số test; hai giá trị cùng phân vùng chỉ tính một.*

### Câu 21

**Đáp án: a** · K3 · FL-4.2.2

Partitions: below 250 (no permit needed), 250–800, 801–1200, above 1200 (not allowed).<br>
*Phân vùng: dưới 250 (không cần giấy phép), 250–800, 801–1200, trên 1200 (không cho phép).*

Coverage items for 2-value BVA (section 4.2.2): 249, 250, 800, 801, 1200, 1201, 6 in total.<br>
*Coverage item 2-value BVA (mục 4.2.2): 249, 250, 800, 801, 1200, 1201, tổng 6.*

Already executed: 250, 800, 1201. Missing: 249, 801, 1200.<br>
*Đã có: 250, 800, 1201. Còn thiếu 249, 801, 1200.*

Correct (a): 249, 801, 1200 cover exactly the 3 missing items.<br>
*Đúng (a): 249, 801, 1200 đủ 3 item còn thiếu.*

b) wrong: 799 and 1199 are inner neighbors (3-value), not 2-value items; 1200 is missing.<br>
*b) sai: 799 và 1199 là hàng xóm phía trong (3-value), không phải item 2-value; thiếu 1200.*

c) wrong: 251 is not a 2-value item; 249 is missing.<br>
*c) sai: 251 không phải item 2-value; thiếu 249.*

d) wrong: 802 is not an item; 801 is missing.<br>
*d) sai: 802 không phải item; thiếu 801.*

Tip: 2-value BVA takes only the boundary and its neighbor in the adjacent partition; inner values (251, 799, 802, 1199) only appear in 3-value BVA.<br>
*Mẹo: 2-value BVA chỉ lấy biên và hàng xóm ở phân vùng kề; giá trị phía trong (251, 799, 802, 1199) chỉ xuất hiện ở 3-value.*

### Câu 22

**Đáp án: d** · K3 · FL-4.2.3

Match each test with a rule (section 4.2.3):<br>
*Đối chiếu từng test với rule (mục 4.2.3):*

- a: member, ≥ 4 seats → R1 (C3 is "–"): 20 %, popcorn; matches.<br>
  *a: thành viên, ≥ 4 ghế → R1 (C3 là "–"): 20 %, có bắp rang; khớp.*

- b: member, 2 seats, weekend → R3: 0 %, popcorn; matches.<br>
  *b: thành viên, 2 ghế, cuối tuần → R3: 0 %, có bắp rang; khớp.*

- c: non-member, 6 seats, weekday → R4: 10 %, no popcorn; matches.<br>
  *c: không thành viên, 6 ghế, ngày thường → R4: 10 %, không bắp rang; khớp.*

- d: non-member, 4 seats, weekend → R5: 0 %, but the test says 10 %; wrong.<br>
  *d: không thành viên, 4 ghế, cuối tuần → R5: 0 %, nhưng test ghi 10 %; sai.*

Correct (d): the expected result is incorrect.<br>
*Đúng (d): kết quả mong đợi sai.*

Trap: "4 or more", so 4 seats is T; R4 and R5 differ only in C3 (weekday or weekend).<br>
*Bẫy: "4 or more" nên 4 ghế là T; R4 và R5 chỉ khác nhau ở C3 (ngày thường hay cuối tuần).*

Tip: for an "incorrect expected result" question, find the rule for each option and compare both actions (discount and popcorn).<br>
*Mẹo: với câu "expected result sai", xác định rule cho từng lựa chọn rồi so cả hai action (giảm giá và bắp rang).*

### Câu 23

**Đáp án: c** · K3 · FL-4.2.4

Valid transitions (section 4.2.4): T1 Available → Held (select), T2 Held → Held (changeSeat), T3 Held → Available (timeout), T4 Held → Booked (pay), T5 Booked → Available (cancel), T6 Booked → CheckedIn (scanTicket). 6 in total.<br>
*Valid transition (mục 4.2.4): T1 Available → Held (select), T2 Held → Held (changeSeat), T3 Held → Available (timeout), T4 Held → Booked (pay), T5 Booked → Available (cancel), T6 Booked → CheckedIn (scanTicket). Tổng 6.*

TC1 covers: T1, T4, T6. TC2 covers: T1, T2, T3.<br>
*TC1 phủ: T1, T4, T6. TC2 phủ: T1, T2, T3.*

Correct (c): T1, T2, T3, T4, T6 are covered = 5/6 ≈ 83 %; T5 (cancel) is missing.<br>
*Đúng (c): phủ T1, T2, T3, T4, T6 = 5/6 ≈ 83 %; thiếu T5 (cancel).*

b) wrong: 67 % = 4/6 forgets to count the self-transition changeSeat.<br>
*b) sai: 67 % = 4/6, quên tính self-transition changeSeat.*

d) wrong: no test has run cancel yet.<br>
*d) sai: chưa có test nào chạy cancel.*

Trap: an arrow back to the same state (Held → Held) is still a valid transition.<br>
*Bẫy: mũi tên quay về chính trạng thái (Held → Held) vẫn là một valid transition.*

### Câu 24

**Đáp án: b** · K2 · FL-4.3.1

Correct (b): 100 % statement coverage means every statement has run at least once, but running a statement does not guarantee detecting every defect; data-dependent defects such as a division by zero fail only with specific values (section 4.3.1).<br>
*Đúng (b): 100 % statement coverage nghĩa là mọi statement đã chạy ít nhất một lần, nhưng chạy statement không bảo đảm phát hiện mọi defect; defect phụ thuộc dữ liệu như chia cho 0 chỉ fail với giá trị cụ thể (mục 4.3.1).*

a) wrong: statement coverage does not guarantee that every defect causes a failure.<br>
*a) sai: statement coverage không bảo đảm mọi defect gây failure.*

c) wrong: the coverage items of statement testing are executable statements, including calculations.<br>
*c) sai: statement testing có coverage item là executable statement, gồm cả phép tính.*

d) wrong: the division statement did run (with a distance other than 0); the defect shows only when the data is 0.<br>
*d) sai: statement chia vẫn được chạy (với distance khác 0); defect chỉ lộ khi dữ liệu bằng 0.*

### Câu 25

**Đáp án: d** · K2 · FL-4.3.3

Correct (d): a weakness of white-box testing: if the software does not implement a requirement, white-box testing may not detect this defect of omission, because the tests are derived from the code that exists (section 4.3.3).<br>
*Đúng (d): điểm yếu của white-box: nếu phần mềm không cài đặt một requirement, white-box có thể không phát hiện defect bỏ sót (defect of omission), vì test lấy từ code có thật (mục 4.3.3).*

a) wrong: branch coverage covers only the branches present in the code; a function that was never written has no branches.<br>
*a) sai: branch coverage chỉ phủ các nhánh đang có trong code; chức năng không được viết thì không có nhánh nào.*

b) wrong: static analysis checks existing code against rules; it does not know that the reminder requirement is missing.<br>
*b) sai: static analysis kiểm code hiện có theo quy tắc; nó không biết requirement nhắc thư bị thiếu.*

c) wrong: considering the entire implementation is a strength when the specification is vague, but it does not help find omitted functions.<br>
*c) sai: xem xét toàn bộ implementation là điểm mạnh khi spec mơ hồ, nhưng không giúp tìm chức năng bị bỏ sót.*

### Câu 26

**Đáp án: a** · K2 · FL-4.4.1

Correct (a): error guessing is based on the tester's knowledge of how the application has worked in the past and of the types of errors developers tend to make (section 4.4.1).<br>
*Đúng (a): error guessing dựa trên kiến thức của tester về cách ứng dụng chạy trong quá khứ và loại error developer hay mắc (mục 4.4.1).*

b) wrong: exploratory testing designs, executes and evaluates tests at the same time while learning about the test object; here the tester designs tests from existing knowledge of past errors.<br>
*b) sai: exploratory testing là thiết kế, chạy, đánh giá test đồng thời trong khi học về test object; ở đây tester thiết kế test từ hiểu biết có sẵn về lỗi cũ.*

c) wrong: no checklist is used.<br>
*c) sai: không có checklist nào được dùng.*

d) wrong: the test design does not start from a state model.<br>
*d) sai: thiết kế test không xuất phát từ state model.*

### Câu 27

**Đáp án: c** · K2 · FL-4.4.3

Correct (c): a checklist should not contain items that can be checked automatically; checking HTML with an automated validator is a job for a tool, not an item for a tester (section 4.4.3).<br>
*Đúng (c): checklist không nên chứa item kiểm được tự động; kiểm HTML bằng validator tự động là việc của tool, không phải item cho tester (mục 4.4.3).*

a, b, d) wrong: these are questions that can be checked separately and directly, about error messages, correcting data and displaying files, which suit a checklist.<br>
*a, b, d) sai: đây là các câu hỏi kiểm được riêng lẻ và trực tiếp về thông báo lỗi, khả năng sửa dữ liệu, hiển thị file, phù hợp với checklist.*

Tip: leave out of a checklist: items that can be checked automatically, items that are entry / exit criteria, items that are too general.<br>
*Mẹo: loại khỏi checklist: item kiểm tự động được, item là entry / exit criteria, item quá chung chung.*

### Câu 28

**Đáp án: a** · K2 · FL-4.5.1

Correct (a): if a stakeholder does not know how to test a user story, the story may not be clear enough, may not reflect something valuable to them, or they may just need help with testing (section 4.5.1).<br>
*Đúng (a): nếu stakeholder không biết test user story thế nào, có thể story chưa đủ rõ, không phản ánh giá trị với họ, hoặc họ chỉ cần được giúp về cách test (mục 4.5.1).*

b) wrong: user stories are written collaboratively from the three perspectives of business, development and testing; a story must be testable (INVEST).<br>
*b) sai: user story viết cộng tác từ ba góc nhìn business, development, testing; story phải testable (INVEST).*

c) wrong: splitting into technical tasks does not solve the story being unclear.<br>
*c) sai: tách task kỹ thuật không giải quyết việc story chưa rõ.*

d) wrong: "Negotiable" in INVEST means the story can still be negotiated, not a reason to remove it.<br>
*d) sai: "Negotiable" trong INVEST nghĩa là story còn thương lượng được, không phải lý do loại bỏ.*

### Câu 29

**Đáp án: b** · K3 · FL-4.5.3

(Same question type as sample exam C, question 29)<br>
*(cùng dạng với đề mẫu C câu 29)*

Correct (b): this test targets exactly AC3: only the 15 km with GPS count, which is below 20 km, so no badge; counting the 10 km on the treadmill as well would give 25 km and a Bronze badge (section 4.5.3).<br>
*Đúng (b): test này nhắm đúng AC3: chỉ 15 km có GPS được tính, dưới 20 km nên không có huy hiệu; nếu tính cả 10 km treadmill sẽ thành 25 km và có Bronze (mục 4.5.3).*

a) wrong: it checks only AC2; the whole distance is recorded with GPS, so it does not check AC3.<br>
*a) sai: chỉ kiểm AC2; toàn bộ quãng đường có GPS nên không kiểm AC3.*

c) wrong: it is related to AC3, but the expected result is wrong; distance without GPS does not count, so there is no badge.<br>
*c) sai: có liên quan AC3 nhưng kết quả mong đợi sai; quãng đường không GPS không được tính, nên không có huy hiệu.*

d) wrong: it checks the boundary of AC1, not AC3.<br>
*d) sai: kiểm biên của AC1, không liên quan AC3.*

Tip: a "which test checks AC x" question needs two things: the test really reaches that AC, and its expected result is correct against every AC.<br>
*Mẹo: câu "test AC nào" cần hai điều: test thực sự chạm tới AC đó và kết quả mong đợi đúng với mọi AC.*

## Lời giải chương 5

### Câu 30

**Đáp án: c** · K2 · FL-5.1.1

Correct (c): one purpose of a test plan is to demonstrate that testing complies with the test policy and test strategy, or to explain why it deviates from them; "deviations from the test policy and test strategy" are part of the test approach in the test plan (section 5.1.1).<br>
*Đúng (c): một mục đích của test plan là chứng minh testing tuân theo test policy và test strategy, hoặc giải thích vì sao lệch khỏi chúng; "deviations from the test policy and test strategy" nằm trong test approach của test plan (mục 5.1.1).*

a) wrong: a test plan may deviate from the strategy, as long as it explains why.<br>
*a) sai: test plan được phép lệch khỏi strategy, miễn là giải thích.*

b) wrong: the decision must be in the plan before testing, not only recorded at the end.<br>
*b) sai: quyết định phải nằm trong kế hoạch trước khi test, không chỉ ghi lại sau cùng.*

d) wrong: dropping a test level without explanation gives stakeholders a wrong idea of the test scope.<br>
*d) sai: bỏ một test level mà không giải thích làm stakeholder hiểu sai phạm vi test.*

### Câu 31

**Đáp án: a** · K1 · FL-5.1.2

Correct (a): in release planning, testers write testable user stories and acceptance criteria, take part in project and quality risk analysis, estimate the effort per user story, determine the test approach and plan the testing for the release (section 5.1.2).<br>
*Đúng (a): ở release planning, tester viết user story và acceptance criteria testable, tham gia phân tích project risk và quality risk, ước lượng effort theo user story, xác định test approach và lập kế hoạch test cho release (mục 5.1.2).*

b, c, d) wrong: breaking stories into test tasks, determining the testability of the stories in the iteration backlog and estimating the effort per test task belong to iteration planning.<br>
*b, c, d) sai: chia story thành task test, xác định testability của story trong iteration backlog, ước lượng effort cho từng task test là việc ở iteration planning.*

### Câu 32

**Đáp án: d** · K3 · FL-5.1.4

Technique: extrapolation (section 5.1.4); the question gives the model: the average actual effort of the last 3 iterations.<br>
*Kỹ thuật: extrapolation (mục 5.1.4); đề cho mô hình: trung bình effort thực tế của 3 iteration gần nhất.*

Calculation: the actual values of iterations 3, 4, 5 are 33, 30, 39; (33 + 30 + 39) / 3 = 102 / 3 = 34.<br>
*Tính: iteration 3, 4, 5 thực tế là 33, 30, 39; (33 + 30 + 39) / 3 = 102 / 3 = 34.*

Correct (d): 34 person-days.<br>
*Đúng (d): 34 person-days.*

a) wrong: 30.3 is the actual average of iterations 2, 3, 4 (the wrong window).<br>
*a) sai: 30.3 là trung bình thực tế của iteration 2, 3, 4 (chọn sai cửa sổ).*

b) wrong: 33 is the average estimated effort of iterations 3, 4, 5 (the wrong column).<br>
*b) sai: 33 là trung bình effort ước lượng của iteration 3, 4, 5 (dùng nhầm cột).*

c) wrong: 33.2 is the actual average of all 5 iterations.<br>
*c) sai: 33.2 là trung bình thực tế của cả 5 iteration.*

### Câu 33

**Đáp án: d** · K3 · FL-5.1.5

Rule (section 5.1.5): run by requirement priority, but if a high-priority test depends on a lower-priority test, the test it depends on runs first.<br>
*Quy tắc (mục 5.1.5): chạy theo priority của requirement, nhưng test priority cao phụ thuộc test priority thấp thì test bị phụ thuộc chạy trước.*

Reasoning: TC2 (High) needs TC1, and TC1 needs TC4 → TC4, TC1, TC2. Next TC6 (High, it needs TC2, already done) → fourth. Then TC5 (Medium), TC3 (Low).<br>
*Lập luận: TC2 (High) cần TC1, TC1 cần TC4 → TC4, TC1, TC2. Tiếp theo TC6 (High, cần TC2 đã xong) → thứ tư. Sau đó TC5 (Medium), TC3 (Low).*

Full order: TC4, TC1, TC2, TC6, TC5, TC3.<br>
*Thứ tự đầy đủ: TC4, TC1, TC2, TC6, TC5, TC3.*

Correct (d): TC6.<br>
*Đúng (d): TC6.*

a) wrong: TC2 runs third.<br>
*a) sai: TC2 chạy thứ ba.*

b) wrong: TC3 (Low) runs last.<br>
*b) sai: TC3 (Low) chạy cuối.*

c) wrong: TC5 is fourth if the tests are ordered by priority only, ignoring dependencies (High: TC2, TC6; Medium: TC1, TC5).<br>
*c) sai: TC5 đứng thứ tư nếu chỉ xếp theo priority mà bỏ qua phụ thuộc (High: TC2, TC6; Medium: TC1, TC5).*

### Câu 34

**Đáp án: d** · K2 · FL-5.1.7

Correct (d): Q2 (business facing, support the team) contains functional tests, examples, user story tests, user experience prototypes, API tests and simulations (section 5.1.7); a prototype used to check that the team has understood the requirements supports the team.<br>
*Đúng (d): Q2 (business facing, support the team) gồm functional test, example, user story test, user experience prototype, API test, simulation (mục 5.1.7); prototype dùng để kiểm đội đã hiểu đúng requirement, tức hỗ trợ đội.*

a) wrong: Q1 contains component tests and component integration tests; being done early is not enough to place it in Q1.<br>
*a) sai: Q1 gồm component test và component integration test; làm sớm không đủ để xếp vào Q1.*

b) wrong: Q3 contains exploratory testing, usability testing and user acceptance testing, which evaluate an existing product; here it is only a prototype for understanding the requirements.<br>
*b) sai: Q3 gồm exploratory testing, usability testing, user acceptance testing, đánh giá sản phẩm đã có; ở đây mới là prototype để hiểu requirement.*

c) wrong: Q4 contains smoke tests and non-functional tests (except usability), and it is technology facing.<br>
*c) sai: Q4 gồm smoke test và non-functional test (trừ usability), hướng công nghệ.*

Trap: business people taking part makes Q3 tempting; the syllabus puts user experience prototypes in Q2.<br>
*Bẫy: có người nghiệp vụ tham gia dễ khiến chọn Q3; syllabus đặt user experience prototype ở Q2.*

### Câu 35

**Đáp án: a** · K2 · FL-5.2.3

Correct (a): the results of product risk analysis are used to choose test techniques and the coverage level to achieve, i.e. more thorough testing for high risks, lighter testing for low risks (section 5.2.3).<br>
*Đúng (a): kết quả phân tích product risk dùng để chọn test technique và mức coverage cần đạt, tức test kỹ hơn ở rủi ro cao, nhẹ hơn ở rủi ro thấp (mục 5.2.3).*

b) wrong: risk-based testing deliberately allocates different effort by risk level.<br>
*b) sai: risk-based testing cố ý phân bổ công sức khác nhau theo risk level.*

c) wrong: prioritization should aim at finding serious defects as early as possible, i.e. testing high risks first.<br>
*c) sai: ưu tiên phải nhằm tìm defect nghiêm trọng càng sớm càng tốt, tức test rủi ro cao trước.*

d) wrong: product risk analysis should start early in the SDLC.<br>
*d) sai: product risk analysis nên bắt đầu sớm trong SDLC.*

### Câu 36

**Đáp án: b** · K2 · FL-5.2.4

Correct (b): product risk control consists of risk mitigation and risk monitoring; risk monitoring makes sure the mitigation actions are effective, gathers more information to improve the assessment and identifies emerging risks (section 5.2.4).<br>
*Đúng (b): product risk control gồm risk mitigation và risk monitoring; risk monitoring nhằm bảo đảm biện pháp mitigation có hiệu quả, thu thêm thông tin để cải thiện đánh giá và phát hiện rủi ro mới (mục 5.2.4).*

a) wrong: running tests (including regression) is risk mitigation by testing.<br>
*a) sai: chạy test (kể cả regression) là risk mitigation by testing.*

c) wrong: estimating likelihood and impact is risk assessment, part of risk analysis.<br>
*c) sai: ước lượng likelihood và impact là risk assessment, thuộc risk analysis.*

d) wrong: an agreement that the payment provider bears the consequences is risk transfer.<br>
*d) sai: thỏa thuận để nhà cung cấp thanh toán chịu hậu quả là risk transfer.*

### Câu 37

**Đáp án: c** · K2 · FL-5.3.3

Correct (c): the way of communicating test status depends on the concerns of each stakeholder; different groups care about different information, so it must be tailored: a dashboard and face-to-face communication for the team; a summary of status and risks for the city council (section 5.3.3).<br>
*Đúng (c): cách truyền đạt test status phụ thuộc mối quan tâm của từng stakeholder; các nhóm khác nhau quan tâm thông tin khác nhau nên cần điều chỉnh: dashboard, trao đổi trực tiếp cho đội; tóm tắt trạng thái và rủi ro cho hội đồng thành phố (mục 5.3.3).*

a) wrong: one detailed report for everyone ignores the different needs of the recipients.<br>
*a) sai: một báo cáo chi tiết cho mọi người bỏ qua nhu cầu khác nhau của người nhận.*

b) wrong: verbal communication is a valid option in the syllabus.<br>
*b) sai: verbal communication là một lựa chọn hợp lệ trong syllabus.*

d) wrong: raw test logs are not suitable information for decision makers.<br>
*d) sai: test log thô không phải thông tin phù hợp cho cấp quyết định.*

### Câu 38

**Đáp án: a** · K3 · FL-5.5.1

Correct (a): severity is the degree of impact of a defect on the interests of stakeholders or on the requirements (section 5.5); two customers holding tickets for the same seat is a large impact, and it cannot be rated "Low" just because it is easy to fix or rare.<br>
*Đúng (a): severity là mức tác động của defect lên lợi ích của stakeholder hoặc requirement (mục 5.5); hai khách cùng có vé một ghế là tác động lớn, không thể đánh "Low" chỉ vì sửa dễ hay ít xảy ra.*

b) wrong: severity and priority are two independent fields; there is no rule that they must be equal.<br>
*b) sai: severity và priority là hai trường độc lập; không có quy tắc chúng phải bằng nhau.*

c) wrong: a defect report needs both the expected result and the actual result.<br>
*c) sai: defect report cần cả expected result và actual result.*

d) wrong: the title summarizes the observed anomaly; the cause is identified by the developer during debugging.<br>
*d) sai: tiêu đề tóm tắt anomaly quan sát được; nguyên nhân do developer xác định khi debugging.*

## Lời giải chương 6

### Câu 39

**Đáp án: c** · K2 · FL-6.1.1

Correct (c): non-functional testing tools make it possible to perform non-functional tests that are difficult or impossible to do manually, such as simulating 50,000 devices syncing at the same time (section 6.1).<br>
*Đúng (c): non-functional testing tools giúp thực hiện non-functional test khó hoặc không thể làm bằng tay, như mô phỏng 50.000 thiết bị đồng bộ cùng lúc (mục 6.1).*

a) wrong: test execution and coverage tools run automated tests and measure coverage; the goal here is a high load.<br>
*a) sai: test execution and coverage tools chạy test tự động và đo coverage; mục tiêu ở đây là tải lớn.*

b) wrong: DevOps tools support the delivery pipeline, automated builds and CI/CD.<br>
*b) sai: DevOps tools hỗ trợ delivery pipeline, build tự động, CI/CD.*

d) wrong: tools supporting scalability and deployment standardization are virtual machines and containers for setting up environments; "50,000" easily suggests scalability, but this tool generates load, it does not set up environments.<br>
*d) sai: tools supporting scalability and deployment standardization là máy ảo, container để dựng môi trường; từ "50,000" dễ gợi chữ scalability nhưng tool này tạo tải, không dựng môi trường.*

### Câu 40

**Đáp án: a, d** · K1 · FL-6.2.1

Correct (a): unrealistic expectations about the functionality and ease of use of the tool are a risk (section 6.2).<br>
*Đúng (a): kỳ vọng không thực tế về chức năng và độ dễ dùng của tool là rủi ro (mục 6.2).*

Correct (d): using open-source software that may be abandoned and no longer updated is a risk.<br>
*Đúng (d): dùng phần mềm open-source có thể bị bỏ dở, không còn cập nhật, là rủi ro.*

b, c, e) wrong: more objective assessment (coverage), shorter test execution times for faster feedback and fewer simple human errors thanks to consistency are all benefits.<br>
*b, c, e) sai: đánh giá khách quan hơn (coverage), giảm thời gian chạy test để phản hồi nhanh, giảm lỗi đơn giản của con người nhờ nhất quán đều là lợi ích.*

