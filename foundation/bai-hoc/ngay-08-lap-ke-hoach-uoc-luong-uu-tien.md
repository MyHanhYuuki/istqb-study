# Ngày 8: lập kế hoạch test, ước lượng và sắp thứ tự test case

Giáo án buổi 8: nửa đầu chương 5 (test plan, planning trong Agile, entry / exit criteria, ước lượng, prioritization, test pyramid, testing quadrants), trọng tâm là hai dạng bài tính K3.

- **Learning objective**: FL-5.1.1 → FL-5.1.7 (K1 2 · K2 3 · K3 2)
- **Thời lượng**: ≈ 120 phút
- **Số câu trong đề liên quan**: 4–5 câu ở mỗi đề mẫu A–D (nằm trong câu 30–34), luôn có 2 câu K3: ước lượng và prioritization
- **Chuẩn bị**: [lý thuyết chương 5](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md) · [công thức mục 6–7](../on-tap-nhanh/cong-thuc.md#6-ước-lượng-test-effort) · [sổ tay lỗi sai](../so-tay-loi-sai.md) · giấy nháp, máy tính cầm tay

## Mục tiêu buổi học

Học xong bạn làm được:

- Cho ví dụ đúng phần của test plan (context, stakeholders, communication, risk register, test approach, budget và schedule) cho một câu trích bất kỳ (FL-5.1.1, K2).
- Nhận ra việc của tester ở release planning và ở iteration planning (FL-5.1.2, K1).
- Xếp một tiêu chí vào entry hay exit criteria, kể cả trường hợp "hết ngân sách" (FL-5.1.3, K2).
- Tính test effort bằng three-point, ratios, extrapolation; nhận ra Wideband Delphi / Planning Poker (FL-5.1.4, K3).
- Xếp thứ tự chạy test có priority và dependency, và theo additional coverage; nhắc lại test pyramid; xếp một loại test vào đúng quadrant (FL-5.1.5 K3, FL-5.1.6 K1, FL-5.1.7 K2).

## Lộ trình buổi học

| Bước | Việc làm | Thời gian | Link |
|---|---|---|---|
| 1 | Đọc lại sổ tay lỗi sai của ngày 7 (Ch4) | 10 phút | [sổ tay lỗi sai](../so-tay-loi-sai.md) |
| 2 | Test plan và tester trong planning: đọc phần "Lý thuyết" và "Lưu ý khi thi" | 10 phút | [FL-5.1.1](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-511-k2-exemplify-the-purpose-and-content-of-a-test-plan--mục-đích-và-nội-dung-test-plan) · [FL-5.1.2](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-512-k1-recognize-how-a-tester-adds-value-to-iteration-and-release-planning--tester-góp-gì-vào-release-và-iteration-planning) |
| 3 | Entry và exit criteria, kèm bảng so sánh ở sổ lỗi hay sai | 10 phút | [FL-5.1.3](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-513-k2-compare-and-contrast-entry-criteria-and-exit-criteria--entry-criteria-và-exit-criteria) · [lỗi hay sai mục 8](../kinh-nghiem/loi-hay-sai.md#8-entry-criteria-và-exit-criteria) |
| 4 | Ước lượng: học hộp công thức, tự làm lại 4 bài mẫu trong lý thuyết | 25 phút | [FL-5.1.4](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-514-k3-use-estimation-techniques-to-calculate-the-required-test-effort--ước-lượng-test-effort) |
| 5 | Prioritization: tự làm lại 2 bài mẫu trong lý thuyết | 20 phút | [FL-5.1.5](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-515-k3-apply-test-case-prioritization--sắp-thứ-tự-chạy-test-case) |
| 6 | Test pyramid và testing quadrants: thuộc bảng 2 × 2 | 10 phút | [FL-5.1.6](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-516-k1-recall-the-concepts-of-the-test-pyramid--test-pyramid) · [FL-5.1.7](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-517-k2-summarize-the-testing-quadrants-and-their-relationships-with-test-levels-and-test-types--testing-quadrants) |
| 7 | Làm mẫu của buổi này: che lời giải, tự làm trước rồi đối chiếu | 10 phút | [Làm mẫu](#làm-mẫu) |
| 8 | Kiểm tra cuối buổi: 10 câu, bấm 15 phút, chấm và chữa | 20 phút | [Kiểm tra cuối buổi](#kiểm-tra-cuối-buổi) |
| 9 | Cập nhật tiến độ, checklist LO, sổ tay lỗi sai | 5 phút | [Tự đánh giá](#tự-đánh-giá) |

## Điểm phải nhớ

| Ý | Nội dung cần nhớ | LO |
|---|---|---|
| Nội dung test plan | context (scope, objective, test basis); assumptions và constraints; stakeholders; communication; risk register; test approach; budget và schedule | FL-5.1.1 |
| Test approach | test level, test type, technique, deliverable, entry / exit criteria, independence, metrics, yêu cầu test data và môi trường, chỗ lệch khỏi policy / strategy | FL-5.1.1 |
| Release planning | tester viết story và acceptance criteria test được, phân tích project và quality risk, ước lượng effort cho story, xác định test approach và plan cho release | FL-5.1.2 |
| Iteration planning | tester phân tích risk chi tiết của story, xác định testability, chia story thành task (nhất là task test), ước lượng effort cho mọi task test, làm rõ functional và non-functional | FL-5.1.2 |
| Entry | nguồn lực sẵn sàng, testware sẵn sàng, chất lượng ban đầu của test object (smoke test pass); Agile: Definition of Ready | FL-5.1.3 |
| Exit | thước đo độ kỹ (coverage, defect còn mở, defect density, test fail) và tiêu chí có / không; hết thời gian / ngân sách hợp lệ khi stakeholder chấp nhận risk; Agile: Definition of Done | FL-5.1.3 |
| Three-point | E = (a + 4m + b) / 6 · SD = (b − a) / 6 · viết E ± SD | FL-5.1.4 |
| Ratios | test mới = (test / dev của dự án cũ) × dev mới; "averaged data" là trung bình test chia trung bình dev | FL-5.1.4 |
| Extrapolation | dùng số đo *thực tế* của chính dự án hiện tại | FL-5.1.4 |
| Nhóm kỹ thuật | metrics-based: ratios, extrapolation; expert-based: Wideband Delphi (Planning Poker là biến thể), three-point | FL-5.1.4 |
| Prioritization | risk-based, coverage-based (biến thể additional coverage), requirements-based; test priority cao phụ thuộc test priority thấp thì test priority thấp chạy trước; xét cả nguồn lực sẵn có | FL-5.1.5 |
| Test pyramid | tầng càng cao: granularity thấp, isolation thấp, chạy lâu, ít test; số tầng không cố định | FL-5.1.6 |
| Quadrants | Q1 tech + support: component, component integration · Q2 business + support: functional, story test, API testing, prototype · Q3 business + critique: exploratory, usability, UAT · Q4 tech + critique: smoke, non-functional (trừ usability) | FL-5.1.7 |

Cách chọn kỹ thuật ước lượng khi đọc đề (diễn giải):

```mermaid
flowchart TD
    Q{"Đề cho số liệu gì?"} -->|"3 con số: lạc quan, khả năng nhất, bi quan"| T["Three-point: E = (a + 4m + b) / 6"]
    Q -->|"Dữ liệu dự án cũ của tổ chức"| R["Ratios: tỉ lệ test / dev × dev mới"]
    Q -->|"Số đo thực tế của các iteration đã qua"| X["Extrapolation: thay số thực tế vào mô hình đề cho"]
    Q -->|"Nhiều người ước lượng riêng rồi thảo luận"| D["Wideband Delphi / Planning Poker: không có công thức"]
```

## Làm mẫu

Số liệu tự đặt, khác các ví dụ trong lý thuyết.

### Bài mẫu 1: ba cách tính test effort

Phần a, three-point (FL-5.1.4). Đề: ước lượng test cho một chu kỳ test tích hợp với cổng gửi SMS OTP: lạc quan nhất 9 person-hours, khả năng nhất 15, bi quan nhất 33. Cần chạy 3 chu kỳ giống nhau.

- Bước 1, gán theo nghĩa: a = 9, m = 15, b = 33.
- Bước 2, E = (9 + 4 × 15 + 33) / 6 = (9 + 60 + 33) / 6 = 102 / 6 = 17 person-hours.
- Bước 3, SD = (33 − 9) / 6 = 24 / 6 = 4, tức 17 ± 4 (từ 13 đến 21) cho một chu kỳ.
- Bước 4, ba chu kỳ: 17 × 3 = 51 person-hours.
- Kiểm số: trung bình cộng (9 + 15 + 33) / 3 = 19 là sai; nhân 4 nhầm vào a: (4 × 9 + 15 + 33) / 6 = 14 cũng sai.

Phần b, ratios (FL-5.1.4). Đề: số liệu 3 dự án cũ (person-days): P1 dev 240, test 90; P2 dev 360, test 120; P3 dev 300, test 90. Dự án mới dev 840. Dùng dữ liệu trung bình.

- Bước 1, trung bình dev = (240 + 360 + 300) / 3 = 900 / 3 = 300; trung bình test = (90 + 120 + 90) / 3 = 300 / 3 = 100.
- Bước 2, tỉ lệ test / dev = 100 / 300 = 1 / 3 (dev : test = 3 : 1).
- Bước 3, test effort = 840 × 1 / 3 = 280 person-days.
- Biến thể: tỉ lệ đã gồm cả test planning, và 30 person-days planning đã làm xong thì phần còn lại là 280 − 30 = 250.
- Kiểm số: trung bình của từng tỉ lệ (0,375; 0,333; 0,3 → khoảng 0,336) cho khoảng 282, sai cách đề yêu cầu; nhân ngược 840 × 3 = 2520 là sai chiều.

Phần c, extrapolation (FL-5.1.4). Đề: test effort thực tế của iteration 1–4 là 14, 17, 16, 21 person-days. Mô hình: iteration tới = trung bình thực tế của 3 iteration gần nhất.

- Bước 1, lấy 3 iteration gần nhất: 17, 16, 21 (bỏ iteration 1).
- Bước 2, (17 + 16 + 21) / 3 = 54 / 3 = 18 person-days.
- Kiểm số: lấy trung bình cả 4 iteration (68 / 4 = 17) là sai mô hình; dùng số ước lượng thay số thực tế cũng sai.

### Bài mẫu 2: thứ tự chạy có priority và dependency

Đề (FL-5.1.5): app đặt lịch khám, priority 1 = cao nhất.

| Test case | Nội dung | Priority | Phụ thuộc |
|---|---|---|---|
| T1 | Tạo hồ sơ bệnh nhân | 3 | không |
| T2 | Đặt lịch khám | 1 | T5 |
| T3 | Hủy lịch khám | 2 | T2 |
| T4 | Xem danh sách bác sĩ | 3 | không |
| T5 | Đăng nhập bệnh nhân | 2 | T1 |
| T6 | Gửi nhắc lịch qua SMS | 1 | T2 |
| T7 | Đổi mật khẩu | 2 | T5 |

- Bước 1, priority 1 có T2 và T6; T6 cần T2, nên T2 là đích đầu tiên.
- Bước 2, lần ngược chuỗi của T2: T2 cần T5, T5 cần T1; T1 không cần gì.
- Bước 3, chạy chuỗi từ gốc: T1 → T5 → T2, rồi T6 (priority 1, T2 đã chạy).
- Bước 4, priority 2 còn T3 (cần T2, đã chạy) và T7 (cần T5, đã chạy): hai test cùng priority, thứ tự giữa chúng tùy ý.
- Bước 5, priority 3 còn T4: chạy cuối.
- Kết quả: T1 → T5 → T2 → T6 → T3 / T7 → T4. Test thứ ba là T2, thứ tư là T6, cuối cùng là T4.
- Bẫy: thấy T1 và T4 cùng chạy được ngay, cùng priority 3, rồi chọn T4 trước. Khi đó T2 lùi xuống vị trí thứ tư mà không có lý do; T4 không mở đường cho test priority cao nào.
- Đề thường không hỏi vào vị trí có hai test cùng priority (ở đây là vị trí 5 và 6); nếu đề hỏi đúng vị trí đó, đọc lại xem có quy tắc phụ nào không.

## Kiểm tra cuối buổi

Bấm 15 phút, làm hết rồi mới mở đáp án.

**Câu 1**

A test manager is writing the test plan for the system testing of a hospital appointment system. Which of the following statements BEST belongs to the test approach section of the test plan?

a) Test status will be reported by e-mail to the project board every Monday, using the company template

b) The head of the outpatient department will act as business representative and needs half a day of training

c) The test budget is limited to 60 person-days, and system testing ends in week 12

d) System testing will be performed by an independent test team and will use decision table testing for the booking rules

Select ONE option.

**Câu 2**

A tester joins the planning meetings of a team that delivers a hotel booking app in two-week iterations. In which of the following activities does the tester add value in the same way as described for RELEASE planning?

a) Splitting the "cancel booking" story of the current sprint into test tasks such as preparing test data

b) Giving an effort estimate for each test task on the sprint board

c) Helping the product owner write testable acceptance criteria for the stories planned for the next version

d) Analyzing in detail the risks of the three stories that the team has just pulled into the sprint

Select ONE option.

**Câu 3**

For the system testing of a hotel booking application, the following criteria have been agreed. Which TWO of them are ENTRY criteria for system testing?

a) The test environment, including the payment sandbox, is available and configured

b) Every high-priority requirement has at least one passed test

c) No open defects with severity "critical" remain

d) The smoke test suite has passed on the build handed over for testing

e) Every regression test planned for the release runs automatically in the pipeline

Select TWO options.

**Câu 4**

The test manager of a pharmacy delivery app drafts the exit criteria for system testing. Which of the following is a binary (yes / no) completion criterion rather than a measure of thoroughness?

a) At least 95 % of the requirements are covered by passed tests

b) The planned static analysis of the source code has been performed

c) No more than five medium-severity defects remain unresolved

d) The defect density is below 0.5 defects per thousand lines of code

Select ONE option.

**Câu 5**

A team will test the integration of a mobile app with four different payment providers. For EACH provider, the testers estimate the effort as follows:

- Most optimistic: 6 person-hours
- Most likely: 12 person-hours
- Most pessimistic: 24 person-hours

Using three-point estimation, what is the estimated total test effort for all four providers?

a) 13 person-hours

b) 48 person-hours

c) 56 person-hours

d) 52 person-hours

Select ONE option.

**Câu 6**

Which of the following does the test pyramid model show?

a) Tests can have different granularity; tests in the lower layers are small, isolated and fast

b) The order in which the test levels must be executed in a sequential development model

c) The priority of test cases, based on the risk level of the risks they cover

d) Which test types are business facing and which are technology facing

Select ONE option.

**Câu 7**

A team plans the following tests for a new travel booking app. Which of them belongs to the quadrant that is business facing and critiques the product?

a) Load testing of the flight search API with 2,000 concurrent users

b) Component integration tests between the booking and the pricing components

c) Usability testing sessions in which real travellers use the new app

d) Example-based tests written together with the product owner from the acceptance criteria of each story

Select ONE option.

**Câu 8**

From iteration 3 onwards, a team uses the following extrapolation model, where E(n) is the estimated test effort and A(n) is the actual (measured) test effort of iteration n:

E(n) = (A(n−1) + A(n−2)) / 2

The table shows the data in person-days.

| Iteration | Estimated effort | Actual effort |
|---|---|---|
| 1 | 20 | 24 |
| 2 | 22 | 27 |
| 3 | 25.5 | 21 |
| 4 | 24 | 30 |
| 5 | 25.5 | 24 |

What is the estimated test effort for iteration 6?

a) 24 person-days

b) 24.75 person-days

c) 25 person-days

d) 27 person-days

Select ONE option.

**Câu 9**

The table shows test cases of an online learning platform, their priorities (1 = highest) and their dependencies.

| Test case | Description | Priority | Depends on |
|---|---|---|---|
| T1 | Search courses | 2 | none |
| T2 | Create account | 3 | none |
| T3 | Pay for a course | 1 | T5 |
| T4 | Download invoice | 3 | T3 |
| T5 | Log in | 3 | T2 |
| T6 | Change language | 3 | none |

Which test case will be executed FOURTH?

a) T1

b) T3

c) T4

d) T5

Select ONE option.

**Câu 10**

A tester orders five test cases of a concert ticketing system using additional coverage prioritization. An "X" marks a requirement that the test case covers.

| Test case | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
|---|---|---|---|---|---|---|---|---|
| TC1 | X | X | X | X | | | | |
| TC2 | X | X | | | X | | | |
| TC3 | | | | | X | X | X | |
| TC4 | | | X | | | | | X |
| TC5 | | | | | | X | | |

Which test case will be executed THIRD?

a) TC2

b) TC3

c) TC4

d) TC5

Select ONE option.

<details>
<summary>Đáp án và giải thích</summary>

| Câu | Đáp án | LO |
|---|---|---|
| 1 | d | FL-5.1.1 (K2) |
| 2 | c | FL-5.1.2 (K1) |
| 3 | a, d | FL-5.1.3 (K2) |
| 4 | b | FL-5.1.3 (K2) |
| 5 | d | FL-5.1.4 (K3) |
| 6 | a | FL-5.1.6 (K1) |
| 7 | c | FL-5.1.7 (K2) |
| 8 | d | FL-5.1.4 (K3) |
| 9 | a | FL-5.1.5 (K3) |
| 10 | c | FL-5.1.5 (K3) |

**Câu 1: d**

- Vì sao đúng: independence of testing và test technique là thành phần của test approach (syllabus 5.1.1).
- a) sai: hình thức, tần suất, mẫu báo cáo thuộc phần communication.
- b) sai: vai trò và nhu cầu đào tạo thuộc phần stakeholders.
- c) sai: thuộc budget và schedule.

**Câu 2: c**

- Vì sao đúng: tham gia viết user story và acceptance criteria test được cho các story của bản phát hành là việc của tester ở release planning (syllabus 5.1.2).
- a) sai: chia story thành task (nhất là task test) thuộc iteration planning.
- b) sai: ước lượng effort cho mọi task test thuộc iteration planning; ở release planning tester ước lượng effort gắn với user story.
- d) sai: risk analysis *chi tiết* của story đã vào iteration thuộc iteration planning; release planning làm project và quality risk analysis ở mức release.

**Câu 3: a, d**

- Vì sao đúng: môi trường sẵn sàng là "availability of resources"; smoke test pass là chất lượng ban đầu của test object; cả hai là entry criteria (syllabus 5.1.3).
- b) sai: mức phủ requirement bằng test đã pass là thước đo độ kỹ (coverage), thuộc exit criteria.
- c) sai: số defect chưa xử lý là exit criteria.
- e) sai: "mọi regression test đã automate" là tiêu chí có / không của exit criteria.

**Câu 4: b**

- Vì sao đúng: syllabus 5.1.3 chia exit criteria điển hình thành thước đo độ kỹ (thoroughness) và tiêu chí hoàn thành dạng có / không; "đã làm static testing theo kế hoạch" là tiêu chí có / không.
- a) sai: mức coverage đạt được là thước đo độ kỹ.
- c) sai: số defect chưa xử lý là thước đo độ kỹ.
- d) sai: defect density là thước đo độ kỹ.
- Ghi nhớ thêm (5.1.3): hết thời gian hoặc ngân sách cũng có thể là exit criterion hợp lệ khi stakeholder đã xem xét và chấp nhận risk go-live.

**Câu 5: d**

- Vì sao đúng: E = (6 + 4 × 12 + 24) / 6 = 78 / 6 = 13 person-hours cho một provider; 4 provider: 13 × 4 = 52 (syllabus 5.1.4).
- a) sai: 13 là kết quả cho một provider, quên nhân 4.
- b) sai: 48 = 12 × 4, chỉ lấy most likely.
- c) sai: 56 = trung bình cộng (6 + 12 + 24) / 3 = 14, nhân 4.

**Câu 6: a**

- Vì sao đúng: test pyramid cho thấy test có granularity khác nhau; tầng thấp gồm test nhỏ, cô lập, nhanh (syllabus 5.1.6).
- b) sai: pyramid không quy định thứ tự chạy test level.
- c) sai: priority theo risk là chủ đề prioritization (5.1.5).
- d) sai: business / technology facing là trục của testing quadrants (5.1.7).

**Câu 7: c**

- Vì sao đúng: usability testing thuộc Q3, business facing và critique the product (syllabus 5.1.7).
- a) sai: load testing là non-functional, Q4.
- b) sai: component integration test thuộc Q1.
- d) sai: example và test viết từ acceptance criteria của story thuộc Q2 (business facing, support the team).

**Câu 8: d**

- Vì sao đúng: E(6) = (A(5) + A(4)) / 2 = (24 + 30) / 2 = 27, dùng effort thực tế (syllabus 5.1.4, extrapolation).
- a) sai: 24 chỉ là effort thực tế của iteration 5.
- b) sai: 24,75 = (25,5 + 24) / 2, dùng số ước lượng E thay vì số thực tế A.
- c) sai: 25 = (21 + 30 + 24) / 3, lấy ba iteration trong khi mô hình chỉ dùng hai.

**Câu 9: a**

- Vì sao đúng: T3 (priority 1) cần T5, T5 cần T2; chạy T2 → T5 → T3 trước, rồi T1 (priority 2) là test thứ tư; sau đó T4 và T6 (priority 3) (syllabus 5.1.5).
- b) sai: T3 ở vị trí thứ ba; nếu chạy T1 trước theo kiểu "lấy test priority cao nhất đang chạy được" thì T3 mới rơi vào vị trí thứ tư, làm chậm test priority 1.
- c) sai: T4 priority 3, chạy sau T1.
- d) sai: T5 ở vị trí thứ hai.

**Câu 10: c**

- Vì sao đúng: TC1 phủ nhiều nhất (4) nên chạy đầu, còn chưa phủ R5–R8; lượt 2: TC3 thêm 3 (R5, R6, R7), TC2, TC4, TC5 mỗi test thêm 1, chọn TC3; còn R8; lượt 3: chỉ TC4 thêm được R8, nên TC4 chạy thứ ba (syllabus 5.1.5, additional coverage).
- a) sai: TC2 có tổng coverage 3 (bằng TC3) nên dễ bị chọn nếu chỉ xếp theo tổng; theo additional coverage, sau TC1 nó chỉ thêm R5, sau TC3 thì thêm 0.
- b) sai: TC3 chạy thứ hai.
- d) sai: TC5 chỉ phủ R6, đã được TC3 phủ, thêm 0.

</details>

## Tự đánh giá

| Điểm | Việc tiếp theo |
|---|---|
| ≥ 8/10 | Qua; ghi điểm, chuyển sang ngày 9 |
| 6–7/10 | Sai câu 5, 8 → đọc lại [FL-5.1.4](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-514-k3-use-estimation-techniques-to-calculate-the-required-test-effort--ước-lượng-test-effort); sai câu 9, 10 → đọc lại [FL-5.1.5](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-515-k3-apply-test-case-prioritization--sắp-thứ-tự-chạy-test-case); sai câu 3, 4 → [lỗi hay sai mục 8](../kinh-nghiem/loi-hay-sai.md#8-entry-criteria-và-exit-criteria); rồi làm lại phần [Làm mẫu](#làm-mẫu) không nhìn lời giải |
| < 6/10 | Học lại bước 2–6 của lộ trình hôm nay trước khi sang ngày 9 |

- Tick FL-5.1.1 → FL-5.1.7 trong [checklist 64 LO](../lo-trinh/checklist-64-lo.md), cột "Tự tin": LO K3 chỉ ghi 3 khi làm đúng cả hai câu tính cùng LO.
- Ghi điểm vào dòng ngày 8 của [tiến độ](../tien-do.md).
- Mỗi câu sai ghi một dòng vào [sổ tay lỗi sai](../so-tay-loi-sai.md), nguồn câu ghi "Bài học ngày 8 câu N".

## Bẫy của chủ đề này

- **Three-point không phải trung bình cộng**: hệ số 4 nhân với m; đề có thể cho ước lượng của một đơn vị rồi hỏi tổng (đề mẫu A câu 32, đề mẫu D câu 31).
- **Ratios từ "averaged data"**: lấy trung bình dev và trung bình test riêng rồi mới chia, không lấy trung bình của từng tỉ lệ (đề mẫu B câu 31).
- **Extrapolation dùng số thực tế**: mô hình E(n) theo A(n−1), A(n−2) là effort đã đo; số liệu có thể nằm trên biểu đồ (đề mẫu C câu 31).
- **Dependency kéo test priority thấp lên trước**: xếp hết chuỗi rồi mới đọc vị trí đề hỏi (đề mẫu A câu 33, B câu 32, C câu 32); additional coverage chỉ đếm phần chưa phủ (đề mẫu D câu 32).
- **Entry lẫn exit trong câu chọn hai**: môi trường sẵn sàng là entry; "hết ngân sách" có thể là exit hợp lệ (đề mẫu A câu 31, D câu 30).
- **Quadrant**: usability ở Q3 dù là non-functional; smoke test ở Q4; API testing ở Q2 (đề mẫu A câu 34, B câu 33, C câu 34, D câu 33).
