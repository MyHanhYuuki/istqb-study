# Ngày 3: kiểm thử trong vòng đời phát triển (Ch2)

Giáo án buổi 3: học SDLC ảnh hưởng tới test thế nào, thực hành tốt, test-first, DevOps, shift left, retrospective, rồi test level, test type, confirmation / regression và maintenance testing.

- **Learning objective**: FL-2.1.1 → FL-2.3.1 (10 LO: K1 2 · K2 8)
- **Thời lượng**: ≈ 120 phút
- **Số câu trong đề**: chương 2 có 6 câu (K1 2 · K2 4); trong đề mẫu A–D là câu 9–14, FL-2.1.2 và FL-2.1.3 có ở cả 4 đề, FL-2.1.6 ở 3 đề (A, C, D)
- **Chuẩn bị**: [lý thuyết chương 2](../ly-thuyet/ch02-kiem-thu-trong-sdlc.md) · [sổ tay lỗi sai](../so-tay-loi-sai.md) · [lỗi hay sai mục 4–5](../kinh-nghiem/loi-hay-sai.md#4-confirmation-testing-và-regression-testing)

## Mục tiêu buổi học

Học xong bạn làm được:

1. Giải thích SDLC được chọn ảnh hưởng tới testing thế nào; nhớ các thực hành tốt áp dụng cho mọi SDLC và các cách test-first (FL-2.1.1 K2, FL-2.1.2 K1, FL-2.1.3 K1).
2. Tóm tắt lợi ích, thách thức của DevOps với testing; giải thích shift left và retrospective (FL-2.1.4, FL-2.1.5, FL-2.1.6, K2).
3. Xếp một tình huống vào đúng test level và đúng test type (FL-2.2.1, FL-2.2.2, K2).
4. Phân biệt confirmation testing với regression testing (FL-2.2.3, K2).
5. Tóm tắt maintenance testing, trigger và phạm vi của nó (FL-2.3.1, K2).

## Lộ trình buổi học

| Bước | Việc làm | Thời gian | Link |
|---|---|---|---|
| 1 | Đọc lại sổ tay lỗi sai (buổi 1–2), tự nói lại bảng hoạt động – testware | 10 phút | [sổ tay lỗi sai](../so-tay-loi-sai.md) · [điểm phải nhớ ngày 02](ngay-02-hoat-dong-test-va-vai-tro.md#điểm-phải-nhớ) |
| 2 | Lướt thuật ngữ chương 2 | 5 phút | [thuật ngữ cần thuộc](../ly-thuyet/ch02-kiem-thu-trong-sdlc.md#thuật-ngữ-cần-thuộc) |
| 3 | Nhóm 1: SDLC và testing, thực hành tốt, test-first | 20 phút | [FL-2.1.1](../ly-thuyet/ch02-kiem-thu-trong-sdlc.md#fl-211-k2-explain-the-impact-of-the-chosen-software-development-lifecycle-on-testing--sdlc-ảnh-hưởng-tới-testing) · [FL-2.1.2](../ly-thuyet/ch02-kiem-thu-trong-sdlc.md#fl-212-k1-recall-good-testing-practices-that-apply-to-all-software-development-lifecycles--thực-hành-tốt-cho-mọi-sdlc) · [FL-2.1.3](../ly-thuyet/ch02-kiem-thu-trong-sdlc.md#fl-213-k1-recall-the-examples-of-test-first-approaches-to-development--ví-dụ-về-test-first) |
| 4 | Nhóm 2: DevOps, shift left, retrospective | 20 phút | [FL-2.1.4](../ly-thuyet/ch02-kiem-thu-trong-sdlc.md#fl-214-k2-summarize-how-devops-might-have-an-impact-on-testing--devops-tác-động-tới-testing) · [FL-2.1.5](../ly-thuyet/ch02-kiem-thu-trong-sdlc.md#fl-215-k2-explain-shift-left--shift-left) · [FL-2.1.6](../ly-thuyet/ch02-kiem-thu-trong-sdlc.md#fl-216-k2-explain-how-retrospectives-can-be-used-as-a-mechanism-for-process-improvement--retrospective-để-cải-tiến-quy-trình) |
| 5 | Nhóm 3: test level, test type, confirmation / regression, maintenance | 25 phút | [FL-2.2.1](../ly-thuyet/ch02-kiem-thu-trong-sdlc.md#fl-221-k2-distinguish-the-different-test-levels--phân-biệt-các-test-level) · [FL-2.2.2](../ly-thuyet/ch02-kiem-thu-trong-sdlc.md#fl-222-k2-distinguish-the-different-test-types--phân-biệt-các-test-type) · [FL-2.2.3](../ly-thuyet/ch02-kiem-thu-trong-sdlc.md#fl-223-k2-distinguish-confirmation-testing-from-regression-testing--confirmation-testing-và-regression-testing) · [FL-2.3.1](../ly-thuyet/ch02-kiem-thu-trong-sdlc.md#fl-231-k2-summarize-maintenance-testing-and-its-triggers--maintenance-testing-và-trigger) |
| 6 | Làm các câu "Câu hỏi luyện kiểu đề thật" của nhóm 3 (dạng hay ra nhất), còn thời gian thì làm nhóm 1–2 | 15 phút | 4 link ở bước 5 |
| 7 | Kiểm tra cuối buổi: 10 câu, bấm 12 phút | 15 phút | [kiểm tra cuối buổi](#kiểm-tra-cuối-buổi) |
| 8 | Chấm, chữa, cập nhật tiến độ | 10 phút | [tự đánh giá](#tự-đánh-giá) |

## Điểm phải nhớ

| Ý | Nội dung cần nhớ | LO |
|---|---|---|
| SDLC ảnh hưởng tới | Phạm vi và thời điểm hoạt động test (level, type) · mức chi tiết tài liệu test · chọn technique và approach · mức automation · vai trò của tester | FL-2.1.1 |
| Sequential | Đầu dự án tester review requirement, làm analysis, design; dynamic testing thường muộn vì code có sau | FL-2.1.1 |
| Iterative / incremental | Mỗi iteration có thể có cả static và dynamic testing ở mọi level; giao nhanh cần phản hồi nhanh và regression nhiều | FL-2.1.1 |
| Agile | Tài liệu nhẹ, automation nhiều để regression dễ; test thủ công thường dùng experience-based technique | FL-2.1.1 |
| 4 thực hành tốt mọi SDLC | Mỗi hoạt động phát triển có hoạt động test tương ứng (mọi hoạt động đều qua QC) · mỗi test level có objective riêng (đủ mà không trùng) · analysis và design của một level bắt đầu trong pha phát triển tương ứng · tester review work product ngay khi có bản nháp | FL-2.1.2 |
| TDD | Test dẫn dắt việc code (thay vì design dài); viết test → viết code cho test pass → refactor | FL-2.1.3 |
| ATDD | Test sinh từ acceptance criteria trong quá trình thiết kế hệ thống; viết test trước khi làm phần đó | FL-2.1.3 |
| BDD | Hành vi mong muốn viết bằng ngôn ngữ tự nhiên đơn giản, thường Given / When / Then; tự động chuyển thành test chạy được | FL-2.1.3 |
| Chung của 3 cách | Áp dụng early testing, theo shift left, hỗ trợ mô hình iterative; test có thể giữ lại thành automated test | FL-2.1.3 |
| DevOps: lợi ích | Phản hồi nhanh về chất lượng code · CI thúc shift left (code kèm component test, static analysis) · CI/CD giúp test environment ổn định · thấy rõ hơn đặc tính non-functional · bớt test thủ công lặp lại · giảm risk regression | FL-2.1.4 |
| DevOps: thách thức | Phải dựng delivery pipeline · phải đưa vào và bảo trì tool CI/CD · automation tốn nguồn lực, khó dựng và duy trì; vẫn cần test thủ công từ góc nhìn người dùng | FL-2.1.4 |
| Shift left | Test sớm hơn nhưng không bỏ test muộn; cách làm: review spec theo góc tester, viết test trước code, CI/CD, static analysis trước dynamic, non-functional từ component level; tốn thêm lúc đầu, tiết kiệm về sau; cần stakeholder đồng thuận | FL-2.1.5 |
| Retrospective | Cuối dự án / iteration / mốc release hoặc khi cần; mọi vai trò tham gia; 3 câu hỏi: giữ gì, cải thiện gì, làm thế nào; kết quả ghi lại, thường vào test completion report; phải theo dõi việc cải tiến | FL-2.1.6 |
| Lợi ích retro cho test | Effectiveness / efficiency tăng · testware tốt hơn · gắn kết, học hỏi · test basis tốt hơn · dev và test hợp tác tốt hơn | FL-2.1.6 |

5 test level và 4 test type (FL-2.2.1, FL-2.2.2; syllabus 2.2.1, 2.2.2):

| Test level | Trọng tâm | Dấu hiệu nhận ra trong đề |
|---|---|---|
| Component (unit) | Component riêng lẻ, cần harness hoặc unit test framework, thường do developer làm | "in isolation", "unit test framework" |
| Component integration | Interface, tương tác giữa các component; phụ thuộc chiến lược bottom-up, top-down, big-bang | "between components", "integration strategy" |
| System | Hành vi và năng lực của cả hệ thống: chức năng end-to-end và non-functional; có thể do đội test độc lập làm | "entire system", "end-to-end" |
| System integration | Interface với hệ thống khác, dịch vụ bên ngoài; môi trường gần với vận hành | "external system / service" |
| Acceptance | Validation, sẵn sàng triển khai; dạng: UAT, operational, contractual, regulatory, alpha, beta | "readiness for deployment", "intended users" |

| Test type | Đánh giá gì | Ghi nhớ |
|---|---|---|
| Functional | Hệ thống làm "cái gì": completeness, correctness, appropriateness | |
| Non-functional | Hệ thống "tốt đến đâu": 8 đặc tính ISO/IEC 25010 (performance efficiency, compatibility, usability, reliability, security, maintainability, portability, safety) | Có thể bắt đầu sớm; nhiều test dựng từ test chức năng kèm ràng buộc |
| Black-box | Dựa trên đặc tả, không dựa cấu trúc bên trong | |
| White-box | Dựa trên cấu trúc: code, kiến trúc, **work flow, data flow** | Không chỉ là code |

| Ý | Nội dung cần nhớ | LO |
|---|---|---|
| Test level và test type | Cả 4 type áp dụng được ở mọi level, chỉ khác trọng tâm | FL-2.2.2 |
| Confirmation testing | Xác nhận defect gốc đã sửa xong: chạy lại test từng fail, thêm test cho phần phải đổi; gấp thì chỉ chạy lại bước tái hiện failure | FL-2.2.3 |
| Regression testing | Xác nhận thay đổi (kể cả bản sửa) không gây hậu quả xấu ở chỗ khác: cùng component, component khác, hệ thống kết nối, cả môi trường; làm impact analysis trước; ứng viên mạnh cho automation | FL-2.2.3 |
| Maintenance testing | Test thay đổi trên hệ thống **đang vận hành**: kiểm thay đổi thành công và regression ở phần không đổi | FL-2.3.1 |
| Phạm vi maintenance testing | Phụ thuộc mức risk của thay đổi, kích thước hệ thống, kích thước thay đổi | FL-2.3.1 |
| 3 nhóm trigger | Modification (enhancement, sửa lỗi, hot fix) · upgrade / migration môi trường vận hành (kể cả chuyển đổi dữ liệu) · retirement (lưu trữ dữ liệu, khôi phục) | FL-2.3.1 |

## Kiểm tra cuối buổi

10 câu (K1 2 · K2 8), bấm 12 phút. Mỗi LO một câu, nên tỉ lệ K1 thấp hơn đề thật một chút.

**Câu 1**

A company runs one project using the V-model and another project using Scrum.

Which of the following is NOT expected to differ between the two projects because of the chosen SDLC?

a) The extent of test automation

b) The level of detail of the test documentation

c) The role and responsibilities of the testers

d) The validity of the seven testing principles

Select ONE option.

**Câu 2**

A business analyst is writing the requirements specification of a parking garage access system.

When should the testers start reviewing this specification, in line with the good testing practices that apply to every SDLC?

a) Once the specification has been formally approved by all stakeholders

b) As soon as a draft of the specification is available

c) When system test execution starts, so that the review matches the delivered build

d) After the component tests have been completed

Select ONE option.

**Câu 3**

Which test-first approach directs the coding through test cases instead of extensive software design?

a) Acceptance test-driven development (ATDD)

b) Behavior-driven development (BDD)

c) Test-driven development (TDD)

d) Domain-driven design (DDD)

Select ONE option.

**Câu 4**

After a DevOps delivery pipeline was introduced for an online radio service, the response time of every build is measured automatically and shown on the team dashboard.

Which benefit of DevOps for testing does this illustrate BEST?

a) Non-functional characteristics, such as performance, become more visible

b) Less repetitive manual testing is needed

c) Code is submitted to the pipeline together with its component tests

d) Automated processes keep the test environments stable

Select ONE option.

**Câu 5**

The project manager of a sports league scheduling system says: "Now that we apply shift left, we can drop most of our system testing."

Which response is consistent with the syllabus?

a) This is correct, because defects found earlier will no longer appear at the system level

b) This is not correct, because shift left means testing earlier, but it does not mean that testing later in the SDLC should be neglected

c) This is correct, as long as continuous integration and continuous delivery are used

d) This is not correct, because shift left applies only to static testing

Select ONE option.

**Câu 6**

In a retrospective of a pet adoption portal team, the testers explain that vague acceptance criteria caused many misunderstandings and rework. The business analysts agree to add concrete examples to every acceptance criterion from the next iteration on.

Which typical benefit of retrospectives for testing does this outcome illustrate BEST?

a) Increased quality of testware

b) Evaluation of the individual team members

c) Better prioritization of the product backlog

d) Improved quality of the test basis

Select ONE option.

**Câu 7**

Two kinds of tests are planned for a library lending system:

1. Before committing, the developer of the fine calculation module checks that the module computes the correct fine for each number of overdue days; a stub replaces the database
2. Librarians, who will use the system every day, check whether it supports their daily loan and return work well enough to be deployed

Which test levels do these tests BEST correspond to?

a) 1: component integration testing; 2: system testing

b) 1: component testing; 2: system integration testing

c) 1: component testing; 2: acceptance testing

d) 1: component integration testing; 2: acceptance testing

Select ONE option.

**Câu 8**

Testers of an order processing system derive tests from the data flows between the order, stock and invoice modules, with the goal of covering each data flow to an acceptable level.

Which test type is this?

a) Black-box testing

b) White-box testing

c) Non-functional testing

d) System integration testing

Select ONE option.

**Câu 9**

Midway through the development of a greenhouse control system, the database server used by the system is upgraded to a new version. The application code is not changed.

Which testing is MOST appropriate?

a) Regression testing, with its extent determined by an impact analysis

b) Confirmation testing of all tests that failed before the upgrade

c) No testing, because the application code has not changed

d) Maintenance testing, because the database is part of the operational environment

Select ONE option.

**Câu 10**

The team of an operational public transport card system plans maintenance testing for a change to the fare rules.

Which TWO factors does the scope of maintenance testing typically depend on?

a) The degree of risk of the change

b) The number of testers who tested the original release

c) The SDLC used for the original development

d) The size of the change

e) The age of the test automation tool

Select TWO options.

<details>
<summary>Đáp án và giải thích</summary>

| Câu | Đáp án | LO |
|---|---|---|
| 1 | d | FL-2.1.1 (K2) |
| 2 | b | FL-2.1.2 (K1) |
| 3 | c | FL-2.1.3 (K1) |
| 4 | a | FL-2.1.4 (K2) |
| 5 | b | FL-2.1.5 (K2) |
| 6 | d | FL-2.1.6 (K2) |
| 7 | c | FL-2.2.1 (K2) |
| 8 | b | FL-2.2.2 (K2) |
| 9 | a | FL-2.2.3 (K2) |
| 10 | a, d | FL-2.3.1 (K2) |

**Câu 1: d**

- Vì sao đúng: 7 nguyên tắc là hướng dẫn chung áp dụng cho mọi việc test (syllabus 1.3), không phụ thuộc SDLC; syllabus 2.1.1 không liệt kê chúng trong những thứ bị SDLC ảnh hưởng.
- a), b), c) sai: mức automation, mức chi tiết tài liệu test, vai trò và trách nhiệm của tester đều có trong danh sách bị SDLC ảnh hưởng (2.1.1).

**Câu 2: b**

- Vì sao đúng: syllabus 2.1.2 nêu thực hành tốt: tester tham gia review work product ngay khi có bản nháp, để phát hiện defect sớm, hỗ trợ shift left.
- a) sai: chờ bản đã duyệt chính thức là muộn hơn thực hành tốt yêu cầu.
- c) sai: review đặc tả là static testing, làm được từ rất sớm, không cần chờ build.
- d) sai: cũng là chờ muộn không cần thiết; ngoài ra test analysis và design của một level nên bắt đầu ngay trong pha phát triển tương ứng.

**Câu 3: c**

- Vì sao đúng: syllabus 2.1.3 mô tả TDD là dẫn dắt việc code bằng test case thay cho design dài, theo chu trình viết test → viết code → refactor.
- a) sai: ATDD sinh test từ acceptance criteria trong quá trình thiết kế hệ thống.
- b) sai: BDD mô tả hành vi bằng ngôn ngữ tự nhiên, thường Given / When / Then.
- d) sai: DDD có trong danh sách phương pháp phát triển ở mục 2.1 nhưng không phải cách test-first của 2.1.3.

**Câu 4: a**

- Vì sao đúng: response time là đặc tính non-functional (performance efficiency); syllabus 2.1.4 nêu DevOps làm tăng khả năng nhìn thấy đặc tính non-functional.
- b) sai: đây là lợi ích có thật nhưng tình huống không nói về việc bớt test thủ công.
- c) sai: tình huống không nói developer nộp code kèm component test.
- d) sai: tình huống không nói về test environment.
- Mẹo: câu "illustrate BEST" có nhiều lựa chọn đúng kiến thức; chọn cái khớp chi tiết tình huống.

**Câu 5: b**

- Vì sao đúng: syllabus 2.1.5 nói shift left là test sớm hơn nhưng không có nghĩa bỏ bê việc test ở giai đoạn sau.
- a) sai: test sớm giảm defect lọt xuống sau nhưng không bảo đảm hết defect (nguyên tắc 1); system testing vẫn có objective riêng.
- c) sai: CI/CD là một cách làm shift left, không cho phép bỏ system testing.
- d) sai: shift left gồm cả dynamic testing sớm, vd viết test trước code, non-functional test từ component level.

**Câu 6: d**

- Vì sao đúng: acceptance criteria là test basis; syllabus 2.1.6 nêu lợi ích "test basis tốt hơn" khi thiếu sót về phạm vi và chất lượng của requirement được xử lý nhờ retro.
- a) sai: testware tốt hơn là khi cùng review test process, testware; tình huống cải thiện tài liệu đầu vào của test chứ không phải testware.
- b) sai: retro không nhằm đánh giá cá nhân; syllabus không nêu lợi ích này.
- c) sai: sắp ưu tiên backlog không có trong danh sách lợi ích của retro, đó là việc của buổi lập kế hoạch.
- Thêm từ syllabus 2.1.6: kết quả retro được ghi lại, thường vào test completion report, và cải tiến đề xuất phải được theo dõi thực hiện.

**Câu 7: c**

- Vì sao đúng (syllabus 2.2.1): test 1 kiểm một component riêng lẻ, do developer làm, có stub thay phần còn lại → component testing; test 2 do chính người dùng dự định (intended users) làm, nhằm validation và chứng minh sẵn sàng triển khai → acceptance testing.
- a) sai: test 1 không kiểm interface giữa các component; test 2 không phải system testing vì mục tiêu là validation do người dùng dự định làm, không phải kiểm hành vi của cả hệ thống theo đặc tả.
- b) sai: test 2 không kiểm interface với hệ thống hay dịch vụ bên ngoài.
- d) sai: test 1 chạy một module với stub, không kiểm tương tác giữa các component.
- Thuộc tính phân biệt test level theo 2.2.1: test object, test objective, test basis, defect và failure, approach và trách nhiệm.

**Câu 8: b**

- Vì sao đúng: syllabus 2.2.2 nói white-box testing dựa trên cấu trúc bên trong, gồm cả code, kiến trúc, work flow và data flow, với mục tiêu phủ cấu trúc tới mức chấp nhận được.
- a) sai: black-box dựa trên đặc tả, không dựa cấu trúc.
- c) sai: tình huống không đo đặc tính "tốt đến đâu".
- d) sai: system integration testing là test level, không phải test type; data flow ở đây là giữa các module bên trong hệ thống.

**Câu 9: a**

- Vì sao đúng: syllabus 2.2.3 nói regression testing không chỉ giới hạn ở test object mà có thể liên quan tới môi trường, và nên làm impact analysis trước để biết phạm vi regression.
- b) sai: confirmation testing xác nhận defect đã sửa; không có defect nào được sửa ở đây.
- c) sai: thay đổi môi trường có thể gây hậu quả xấu dù code không đổi.
- d) sai: maintenance testing áp dụng cho hệ thống đang vận hành (2.3); hệ thống này còn đang phát triển.

**Câu 10: a, d**

- Vì sao đúng: syllabus 2.3 nói phạm vi maintenance testing thường phụ thuộc mức risk của thay đổi, kích thước hệ thống hiện có và kích thước thay đổi.
- b) sai: số tester của bản phát hành đầu không có trong danh sách.
- c) sai: SDLC dùng khi phát triển ban đầu không phải yếu tố quyết định phạm vi maintenance testing theo 2.3.
- e) sai: tuổi của tool không có trong danh sách.

</details>

## Tự đánh giá

| Điểm | Kết luận | Việc tiếp theo |
|---|---|---|
| ≥ 8/10 | Qua | Tick LO, sang ngày 4 |
| 6–7 | Chưa chắc | Sai câu 7–10: đọc lại [lỗi hay sai mục 4–5](../kinh-nghiem/loi-hay-sai.md#5-test-level-và-test-type) và các mục 2.2–2.3 trong lý thuyết; sai câu 1–6: đọc lại bảng điểm phải nhớ phần 2.1 |
| < 6 | Chưa qua | Học lại bước 3–5, làm thêm câu luyện chương 2 trong lý thuyết, làm lại cả 10 câu sau 1 ngày |

- Tick FL-2.1.1 → FL-2.3.1 trong [checklist 64 LO](../lo-trinh/checklist-64-lo.md#chương-2-testing-throughout-the-software-development-lifecycle), ghi mức "Tự tin" 1–3.
- Ghi điểm và thời gian vào dòng ngày 3 của [tiến độ](../tien-do.md).
- Câu sai ghi vào [sổ tay lỗi sai](../so-tay-loi-sai.md), nguồn "bài học ngày 03 câu N".

## Bẫy của chủ đề này

1. **Automation không thay regression testing**: theo giải thích đề mẫu B câu 9, giao increment thường xuyên cần regression nhiều; automation chỉ là cách làm regression, không thay thế nó. Ở mô hình tuần tự, đầu dự án chỉ static testing được vì chưa có code chạy.
2. **Thực hành tốt bị tráo chi tiết**: theo giải thích đề mẫu D câu 9, thứ bắt đầu trong pha phát triển tương ứng là test analysis và test design, không phải implementation hay execution; mỗi test level có objective riêng để tránh trùng lặp. Đề mẫu B câu 10 và C câu 9 cùng LO này.
3. **Tên test-first tự chế**: đề mẫu C câu 10 dùng các tên không tồn tại kiểu "component / integration / system test-driven development"; chỉ có TDD, ATDD, BDD.
4. **DevOps không bỏ được test**: theo giải thích đề mẫu B câu 12, developer vẫn phải làm component testing trong CI; syllabus còn nói vẫn cần test thủ công từ góc nhìn người dùng.
5. **Shift left và retrospective**: đề mẫu A câu 11 hỏi "NOT an example of shift left", đáp án là viết test script trước khi có configuration management. Theo giải thích đề mẫu A câu 12 và D câu 12, retro bàn về quy trình chứ không thu phản hồi sản phẩm từ người dùng cuối, không gọi tên cá nhân, không phải buổi lập kế hoạch iteration.
6. **Bảng lịch sử chạy test và maintenance**: đề mẫu A câu 14 cho bảng nhiều lần chạy; test chạy lại sau khi lần trước fail là confirmation, còn lại là regression. Theo giải thích đề mẫu D câu 14, đánh giá độ dễ sửa đổi là maintainability testing (non-functional), không phải maintenance testing; đổi cấu hình ngôn ngữ có sẵn không phải trigger.
