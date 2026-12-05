# Chương 5. Managing the Test Activities

Lý thuyết chương 5 của syllabus CTFL v4.0.1: lập kế hoạch test, ước lượng, sắp thứ tự test case, quản lý risk, giám sát và báo cáo, configuration management, defect report.

- **Số câu trong đề**: 9 (K1 1 · K2 5 · K3 3) theo Exam Structure Tables v1.21
- **Thời lượng học theo syllabus**: 335 phút
- **Learning objective**: FL-5.1.1 → FL-5.5.1
- **Nguồn**: syllabus v4.0.1 chương 5; đề mẫu A–D

Ghi chú cách trích đề: ở cả 4 đề mẫu, chương 5 nằm ở câu 30–38; ba LO K3 (FL-5.1.4, FL-5.1.5, FL-5.5.1) đề nào cũng có đúng 1 câu mỗi LO. Đề mẫu A có thêm phần "Additional Questions", trích là "Đề mẫu A câu bổ sung A19".

## Thuật ngữ cần thuộc

| Thuật ngữ | Nghĩa ngắn | Ghi chú phân biệt |
|---|---|---|
| test plan | tài liệu mô tả test objective, nguồn lực, quy trình của một dự án test | khác test strategy / test policy ở cấp tổ chức: test plan tuân theo hoặc giải thích vì sao lệch khỏi chúng (5.1.1) |
| test planning | hoạt động lập test plan | buộc nghĩ trước về risk, lịch, người, tool, chi phí (5.1.1) |
| test approach | cách test cụ thể: test level, test type, technique, entry / exit criteria, metrics… | là một phần nội dung test plan (5.1.1) |
| entry criteria | điều kiện tiên quyết để bắt đầu một activity | trong Agile gọi là Definition of Ready (5.1.3) |
| exit criteria | điều cần đạt để tuyên bố một activity xong | trong Agile gọi là Definition of Done (5.1.3) |
| test pyramid | mô hình các tầng test với độ chi tiết (granularity) khác nhau | tầng càng cao: granularity thấp, isolation thấp, chạy lâu (5.1.6) |
| testing quadrants | mô hình 4 góc phần tư của Brian Marick nhóm test level với test type | hai trục: business / technology facing và support the team / critique the product (5.1.7) |
| risk | sự kiện, mối nguy, tình huống tiềm ẩn mà nếu xảy ra gây tác động xấu | đặc trưng bởi risk likelihood và risk impact (5.2.1) |
| risk level | thước đo của risk, tạo từ likelihood và impact | định lượng: likelihood × impact; định tính: risk matrix (5.2.3) |
| project risk | risk về quản lý và điều hành dự án | ảnh hưởng lịch, ngân sách, phạm vi (5.2.2) |
| product risk | risk về đặc tính chất lượng của sản phẩm | ảnh hưởng user, doanh thu, uy tín, có thể cả an toàn (5.2.2) |
| risk analysis | gồm risk identification + risk assessment | khác risk control (5.2) |
| risk control | gồm risk mitigation + risk monitoring | phản ứng với risk đã phân tích (5.2.4) |
| risk-based testing | test approach chọn, xếp ưu tiên, quản lý hoạt động test dựa trên risk analysis và risk control | (5.2) |
| test monitoring | thu thập thông tin về việc test để đánh giá tiến độ, mức đạt exit criteria | khác test control: control dùng thông tin đó để ra chỉ đạo, hành động sửa (5.3) |
| test control | đưa ra control directive và hành động khắc phục | (5.3) |
| test progress report | báo cáo tiến độ định kỳ trong lúc test | hỗ trợ test control (5.3.2) |
| test completion report | báo cáo tổng kết khi xong một dự án / test level / test type | làm một lần, theo mẫu (5.3.2) |
| configuration item, baseline | đối tượng được CM quản lý; phiên bản đã duyệt, chỉ đổi qua change control | (5.4) |
| defect management, defect report | quy trình xử lý anomaly từ lúc phát hiện tới khi đóng; báo cáo một anomaly | ISO/IEC/IEEE 29119-3 gọi defect report là incident report (5.5) |

## 5.1 Test Planning

### FL-5.1.1 (K2) Exemplify the purpose and content of a test plan — Mục đích và nội dung test plan

**Lý thuyết** (theo syllabus mục 5.1.1)

- Test plan mô tả test objective, nguồn lực và quy trình cho một dự án test.
- Mục đích của test plan:
  - ghi lại phương tiện và lịch để đạt test objective;
  - giúp đảm bảo hoạt động test đáp ứng tiêu chí đã đặt ra;
  - là kênh giao tiếp với thành viên team và stakeholder khác;
  - chứng minh việc test tuân theo test policy và test strategy hiện có, hoặc giải thích vì sao lệch.
- Quá trình lập plan giúp tester nghĩ trước về thách thức: risk, lịch, con người, tool, chi phí, effort.
- Nội dung điển hình:
  - context of testing: test scope, test objective, test basis;
  - assumptions và constraints;
  - stakeholders: vai trò, trách nhiệm, nhu cầu tuyển và đào tạo;
  - communication: hình thức, tần suất, mẫu tài liệu;
  - risk register: product risk, project risk;
  - test approach: test level, test type, test technique, test deliverable, entry / exit criteria, independence of testing, metrics, yêu cầu test data, yêu cầu test environment, chỗ lệch khỏi test policy / strategy;
  - budget và schedule.
- Chi tiết thêm trong chuẩn ISO/IEC/IEEE 29119-3.

**Giải thích và ví dụ**

Phân loại vài câu trong test plan của một app đặt vé:

| Câu trong plan | Thuộc phần |
|---|---|
| "Phạm vi: module đặt vé và thanh toán, không gồm module khuyến mãi" | context of testing |
| "Giả định: môi trường staging sẵn sàng từ tuần 2" | assumptions and constraints |
| "Báo cáo tiến độ gửi qua email mỗi thứ Sáu, theo mẫu X" | communication |
| "Risk: cổng thanh toán của đối tác chậm giao bản sandbox" | risk register |
| "Component test phải đạt 100 % branch coverage; dùng BVA cho trường số tiền" | test approach |
| "Không làm system integration test dù test strategy yêu cầu, vì…" | test approach (deviation) |

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Team Agile thường giữ test plan gọn trên wiki (1–3 trang) và cập nhật theo release, không viết tài liệu dày.
- Phần đáng viết kỹ nhất thường là scope, risk, test approach và entry / exit criteria.

**Thực tế hay gặp**

- Test plan copy từ dự án cũ, không ai đọc, không cập nhật khi phạm vi đổi.
- Nhồi danh sách test case vào test plan, plan dài mà không trả lời được "test cái gì, tới mức nào".

**Lưu ý khi thi**

- Test plan chứa *yêu cầu* về test data và môi trường, không chứa test data cụ thể của từng test case.
- Mức coverage, test level, technique, entry / exit criteria đều nằm trong test approach.
- Test plan có thể lệch khỏi test strategy, miễn là giải thích lý do.
- Mẫu tài liệu (documentation templates), mẫu báo cáo thuộc phần communication.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: C câu 30, A câu bổ sung A19; dạng hay gặp: chọn ý KHÔNG phải mục đích của test plan (ý sai: định nghĩa sẵn test data và expected result cho từng test, thứ thuộc test case), hoặc cho một đoạn trích test plan rồi hỏi nó thuộc phần nào; từ khóa: "purpose of a test plan", "NOT a purpose", "which part of the test plan".

**Câu 1** (FL-5.1.1, K2)

Which of the following is a purpose of a test plan?

a) Specifying the concrete input values and expected results of each test case

b) Demonstrating that testing will adhere to the existing test strategy, or explaining why it will deviate from it

c) Recording the steps needed to reproduce each failure found during testing

d) Defining the organization-wide test policy for all future projects

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: b**

- Vì sao đúng: một mục đích của test plan là chứng minh việc test tuân theo test policy và test strategy hiện có, hoặc giải thích vì sao lệch (5.1.1).
- a) sai: input cụ thể và expected result là nội dung của test case; test plan chỉ nêu *yêu cầu* về test data.
- c) sai: bước tái hiện failure thuộc defect report (5.5).
- d) sai: test policy ở cấp tổ chức; test plan tuân theo nó chứ không định nghĩa nó.
- Mẹo: test plan trả lời "test cái gì, bằng cách nào, ai, khi nào, tốn bao nhiêu"; chi tiết từng test hay từng defect đều không thuộc plan.

</details>

**Câu 2** (FL-5.1.1, K2)

The following extract comes from a test plan:

"Component tests shall use boundary value analysis for all amount fields and achieve at least 90% branch coverage. System integration testing with the payment provider will be performed by an independent test team."

In which part of the test plan does this extract BEST belong?

a) Context of testing

b) Communication

c) Risk register

d) Test approach

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: d**

- Vì sao đúng: test level, test technique, mức coverage (một dạng exit criteria) và independence of testing đều thuộc test approach (5.1.1).
- a) sai: context of testing gồm test scope, test objective, test basis; đoạn trích không nói phạm vi hay mục tiêu.
- b) sai: communication là hình thức, tần suất giao tiếp và mẫu tài liệu.
- c) sai: risk register liệt kê product risk và project risk; đoạn trích là cách test, không phải danh sách risk.
- Mẹo: thấy technique, coverage, test level, entry / exit criteria, independence → test approach.

</details>

### FL-5.1.2 (K1) Recognize how a tester adds value to iteration and release planning — Tester góp gì vào release và iteration planning

**Lý thuyết** (theo syllabus mục 5.1.2)

- Trong SDLC lặp có hai loại planning: release planning và iteration planning.
- Release planning nhìn tới lúc release sản phẩm, định nghĩa và cập nhật product backlog, có thể tách user story lớn thành nhiều story nhỏ; là cơ sở cho test approach và test plan qua mọi iteration.
- Tester trong release planning:
  - tham gia viết user story và acceptance criteria test được;
  - tham gia phân tích project risk và quality risk;
  - ước lượng test effort cho user story;
  - xác định test approach và lên kế hoạch test cho release.
- Iteration planning nhìn tới cuối một iteration, làm việc với iteration backlog.
- Tester trong iteration planning:
  - tham gia phân tích risk chi tiết của user story;
  - xác định testability của user story;
  - chia user story thành task, nhất là task test;
  - ước lượng test effort cho mọi task test;
  - xác định và làm rõ khía cạnh functional và non-functional của test object.

**Giải thích và ví dụ**

- Release planning: tester nhận ra story "xuất báo cáo doanh thu" thiếu tiêu chí hiệu năng, đề nghị thêm acceptance criterion "xuất 10 000 dòng dưới 5 giây".
- Iteration planning: tester tách story "đăng nhập bằng Google" thành task: viết test cho callback lỗi, chuẩn bị tài khoản test, automate happy path; ước lượng từng task.

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Tester tham gia planning poker cùng dev, nêu effort test để story point phản ánh cả công test.
- Mỗi story có subtask test riêng trên board.

**Thực tế hay gặp**

- Tester không được mời vào planning, story vào sprint mà không ai ước lượng công test, cuối sprint dồn test.

**Lưu ý khi thi**

- Ưu tiên user story do Product Owner / business quyết định, không phải tester.
- Tester lo cả functional và non-functional.
- Đáp án có "guarantee", "ensure 100 %" thường sai: test không đảm bảo chất lượng tuyệt đối.
- Release planning: viết story, acceptance criteria, risk mức dự án, test approach cho release. Iteration planning: risk chi tiết của story, testability, chia task, ước lượng task.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 30; dạng hay gặp: chọn cách tester tạo giá trị trong iteration / release planning (đáp án đề A: tham gia phân tích risk chi tiết của user story); nhiễu: tester quyết định priority của story, chỉ lo functional, "đảm bảo" chất lượng release; từ khóa: "add value", "iteration and release planning".

**Câu 3** (FL-5.1.2, K1)

Which of the following is a way in which a tester adds value to release planning?

a) Participating in writing testable user stories and acceptance criteria

b) Deciding the business priority of the user stories in the product backlog

c) Guaranteeing that the release will be free of critical defects

d) Splitting user stories into development tasks for the developers

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: a**

- Vì sao đúng: trong release planning, tester tham gia viết user story và acceptance criteria test được (5.1.2).
- b) sai: priority của user story do Product Owner / business quyết định.
- c) sai: test không "guarantee" sản phẩm không có defect (nguyên tắc 1 ở chương 1).
- d) sai: chia story thành task diễn ra ở iteration planning, và tester tập trung vào task test.
- Mẹo: loại ngay phương án "guarantee / ensure 100 %" và phương án giao cho tester quyền của Product Owner.

</details>

**Câu 4** (FL-5.1.2, K1)

During iteration planning, which of the following activities is MOST typical for a tester?

a) Defining and updating the product backlog for the whole release

b) Determining the testability of user stories and estimating the effort for the testing tasks

c) Approving the release date together with the customer

d) Clarifying only the functional aspects of the test object, leaving non-functional aspects to the developers

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: b**

- Vì sao đúng: ở iteration planning, tester xác định testability của user story, chia story thành task (nhất là task test), ước lượng effort cho mọi task test (5.1.2).
- a) sai: định nghĩa và cập nhật product backlog thuộc release planning, không phải việc của tester ở iteration planning.
- c) sai: không phải vai trò tester trong syllabus.
- d) sai: tester làm rõ cả khía cạnh functional và non-functional.
- Mẹo: "iteration" → mức story / task (testability, task, estimate); "release" → mức backlog, acceptance criteria, risk, test approach.

</details>

### FL-5.1.3 (K2) Compare and contrast entry criteria and exit criteria — Entry criteria và exit criteria

**Lý thuyết** (theo syllabus mục 5.1.3)

- Entry criteria: điều kiện tiên quyết để bắt đầu một activity; không đạt thì activity dễ khó hơn, lâu hơn, tốn hơn, rủi ro hơn.
- Exit criteria: điều phải đạt để tuyên bố activity đã xong.
- Nên định nghĩa cho từng test level và khác nhau tùy test objective.
- Entry criteria điển hình:
  - nguồn lực sẵn sàng: người, tool, môi trường, test data, ngân sách, thời gian;
  - testware sẵn sàng: test basis, requirement test được, user story, test case;
  - chất lượng ban đầu của test object, ví dụ mọi smoke test đã pass.
- Exit criteria điển hình:
  - thước đo độ kỹ (thoroughness): mức coverage, số defect chưa xử lý, defect density, số test case fail;
  - tiêu chí có / không: đã chạy hết test đã lên kế hoạch, đã làm static testing, mọi defect đã report, mọi regression test đã automate.
- Hết thời gian hoặc hết ngân sách cũng có thể là exit criterion hợp lệ, nếu stakeholder đã xem xét và chấp nhận risk khi go-live.
- Agile: exit criteria thường gọi là Definition of Done; entry criteria cho user story gọi là Definition of Ready.

**Giải thích và ví dụ**

| Ví dụ | Loại |
|---|---|
| Môi trường system test đã dựng xong | entry |
| Bộ smoke test pass trên build mới | entry |
| User story có acceptance criteria test được | entry (Definition of Ready) |
| Đạt 85 % statement coverage ở component test | exit |
| Không còn defect mức critical chưa xử lý | exit |
| Hết ngân sách, stakeholder chấp nhận risk | exit |

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Definition of Ready / Done viết trên wiki team, kiểm tra ở refinement và sprint review.
- Quality gate trong CI là exit criteria tự động: test pass, coverage đạt ngưỡng, không có cảnh báo static analysis mức cao.

**Thực tế hay gặp**

- Nhận build chưa qua smoke test vào system test, mất một ngày mới phát hiện build hỏng.
- Exit criteria bị nới lỏng sát ngày release mà không ai ghi lại risk được chấp nhận.

**Lưu ý khi thi**

- Hỏi "điều kiện để bắt đầu" → entry; "để tuyên bố xong" → exit. Đọc kỹ đề hỏi cho activity nào.
- Sẵn sàng (availability) của môi trường, dữ liệu, người, test basis → entry.
- Coverage, defect density, số defect còn mở, "regression đã automate" → exit.
- "Hết thời gian / ngân sách" là exit criterion hợp lệ (khi stakeholder chấp nhận risk); "ngân sách được duyệt" lại là entry.
- DoR = entry, DoD = exit.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 31 (chọn 2), B câu 30, D câu 30 (chọn 2); dạng hay gặp: chọn 2 exit criteria lẫn với ý mang tính entry (môi trường sẵn sàng, đăng nhập được vào test object), chọn entry criterion cho một bước trong pipeline DevOps, một đáp án đúng có thể là "hết ngân sách"; từ khóa: "exit criteria", "entry criterion", "Select TWO".

**Câu 5** (FL-5.1.3, K2)

Which TWO of the following are typical EXIT criteria for system testing?

a) The test environment is ready and the test data has been loaded

b) All smoke tests on the new build have passed

c) No critical defects remain unresolved

d) Testable requirements are available

e) The planned budget has been spent and the stakeholders have accepted the remaining risk

Select TWO options.

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: c, e**

- Vì sao đúng (5.1.3):
  - c) số defect chưa xử lý là thước đo độ kỹ (thoroughness), thuộc exit criteria.
  - e) hết thời gian hoặc ngân sách là exit criterion hợp lệ nếu stakeholder đã xem xét và chấp nhận risk.
- a) sai: nguồn lực (môi trường, test data) sẵn sàng → entry.
- b) sai: smoke test pass là chất lượng ban đầu của test object → entry, dù nghe như "kết quả test".
- d) sai: testware / test basis sẵn sàng → entry.
- Mẹo: hỏi lại "điều này cần có để *bắt đầu* hay để *tuyên bố xong*?"; smoke test luôn ở đầu.

</details>

**Câu 6** (FL-5.1.3, K2)

An Agile team uses both a Definition of Ready and a Definition of Done for its user stories.

Which of the following items BEST fits the Definition of Ready?

a) All regression tests for the user story have been automated

b) The statement coverage of the new code is at least 80%

c) The user story has testable acceptance criteria

d) All defects found in the user story have been reported

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: c**

- Vì sao đúng: Definition of Ready là entry criteria cho user story; testware sẵn sàng như user story có acceptance criteria test được là entry criterion điển hình (5.1.3).
- a) sai: "mọi regression test đã automate" là tiêu chí có / không của exit → Definition of Done.
- b) sai: mức coverage là thước đo độ kỹ → exit → Definition of Done.
- d) sai: "mọi defect đã report" là exit criterion → Definition of Done.
- Mẹo: DoR = entry = sẵn sàng để bắt đầu; DoD = exit = đủ để gọi là xong.

</details>

### FL-5.1.4 (K3) Use estimation techniques to calculate the required test effort — Ước lượng test effort

> **Hộp công thức cần thuộc** (syllabus 5.1.4)
>
> - **Three-point**: a = most optimistic, m = most likely, b = most pessimistic
>   - E = (a + 4m + b) / 6
>   - SD = (b − a) / 6, kết quả viết E ± SD
>   - ví dụ syllabus: a = 6, m = 9, b = 18 → E = 10, SD = 2 → 10 ± 2 person-hours
> - **Ratios**: test effort mới = (test / dev của dự án cũ) × dev effort mới
>   - ví dụ syllabus: dev : test = 3 : 2, dev 600 → test 400 person-days
>   - đề cho nhiều dự án và nói "averaged data": tỉ lệ = trung bình test / trung bình dev
> - **Extrapolation**: dùng số *thực tế* (actual) đã đo trong dự án hiện tại, thay vào mô hình đề cho
>   - ví dụ syllabus: iteration tới = trung bình effort 3 iteration gần nhất
> - **Wideband Delphi / Planning Poker**: không có công thức; ước lượng riêng → thảo luận độ lệch → ước lượng lại riêng → lặp tới đồng thuận

**Lý thuyết** (theo syllabus mục 5.1.4)

- Ước lượng test effort là dự đoán khối lượng việc test cần để đạt test objective.
- Phải nói rõ với stakeholder: ước lượng dựa trên giả định và luôn có sai số.
- Việc nhỏ ước lượng chính xác hơn việc lớn, nên chia việc lớn thành việc nhỏ rồi ước lượng từng phần.
- Bốn kỹ thuật trong syllabus:

| Kỹ thuật | Nhóm | Cách làm |
|---|---|---|
| Estimation based on ratios | metrics-based | lấy số liệu dự án cũ của tổ chức, ra tỉ lệ "chuẩn" (ví dụ dev : test), áp vào dự án mới; số liệu của chính tổ chức thường là nguồn tốt nhất |
| Extrapolation | metrics-based | đo sớm trong chính dự án hiện tại, đủ dữ liệu thì ngoại suy (thường bằng mô hình toán) cho phần việc còn lại; rất hợp SDLC lặp |
| Wideband Delphi | expert-based | từng chuyên gia ước lượng riêng; lệch ngoài ngưỡng đã thống nhất thì thảo luận, rồi ước lượng lại riêng; lặp tới khi đồng thuận. Planning Poker là biến thể, dùng thẻ số |
| Three-point estimation | expert-based | ước lượng a (lạc quan nhất), m (khả năng nhất), b (bi quan nhất); E = (a + 4m + b) / 6; sai số SD = (b − a) / 6 |

- Ví dụ của syllabus: tỉ lệ dev : test là 3 : 2, dev effort 600 person-days thì test effort ước lượng 400 person-days.

**Giải thích và ví dụ** (số liệu tự đặt)

Bài mẫu 1: three-point estimation

- Đề: ước lượng test cho chức năng xuất hóa đơn: lạc quan 4 person-hours, khả năng nhất 10, bi quan 22.
- Bước 1, gán: a = 4, m = 10, b = 22.
- Bước 2, tính E = (4 + 4 × 10 + 22) / 6 = (4 + 40 + 22) / 6 = 66 / 6 = 11 person-hours.
- Bước 3, tính SD = (22 − 4) / 6 = 18 / 6 = 3.
- Kết quả: 11 ± 3 person-hours, tức khoảng 8 đến 14 person-hours.
- Biến thể: nếu số trên là cho 1 test case và phải chạy 5 test case như nhau thì tổng = 11 × 5 = 55 person-hours. Đọc kỹ đề ước lượng cho 1 đơn vị hay cho tất cả.

Bài mẫu 2: estimation based on ratios

- Đề: số liệu 3 dự án cũ tương tự (person-days): P1 dev 400, test 100; P2 dev 600, test 200; P3 dev 500, test 150. Dự án mới dev ước lượng 700. Dùng dữ liệu trung bình để ước lượng test.
- Bước 1, trung bình dev = (400 + 600 + 500) / 3 = 500; trung bình test = (100 + 200 + 150) / 3 = 150.
- Bước 2, tỉ lệ test / dev = 150 / 500 = 0,3 (tức dev : test = 10 : 3).
- Bước 3, test effort dự án mới = 0,3 × 700 = 210 person-days.
- Bẫy 1: lấy ngược tỉ lệ (700 / 0,3 ≈ 2333) là sai.
- Bẫy 2: lấy trung bình của từng tỉ lệ (0,25; 0,333; 0,3 → khoảng 0,294 → khoảng 206) cho số khác. Đề nói "trung bình dữ liệu effort" thì làm như bước 1; đọc kỹ đề yêu cầu cách nào.

Bài mẫu 3: extrapolation

- Đề: test effort thực tế của 3 iteration gần nhất là 18, 22, 20 person-days. Team ước lượng iteration tới bằng trung bình 3 iteration gần nhất.
- Tính: (18 + 22 + 20) / 3 = 60 / 3 = 20 person-days.
- Biến thể có trọng số: mô hình E(n) = (2 × A(n−1) + A(n−2)) / 3, với A là effort *thực tế*. Biết A(4) = 12, A(3) = 9 thì E(5) = (2 × 12 + 9) / 3 = 33 / 3 = 11 person-days.
- Bẫy: dùng số *ước lượng* E của iteration trước thay vì số *thực tế* A.

Bài mẫu 4: Wideband Delphi / Planning Poker

- Vòng 1, ba chuyên gia ước lượng riêng: 5, 8, 20. Số 20 lệch xa ngưỡng → người ước 5 và 20 giải thích lý do.
- Vòng 2, ước lượng lại riêng: 8, 8, 13. Vẫn chưa đồng thuận → thảo luận tiếp.
- Vòng 3: 8, 8, 8 → đồng thuận, chốt 8.

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Team Scrum hay dùng Planning Poker với story point, cộng thêm dữ liệu velocity (một dạng extrapolation).
- Three-point hợp cho việc lạ, nhiều bất định, ví dụ lần đầu test tích hợp với đối tác.
- Luôn ghi kèm giả định (môi trường sẵn sàng ngày nào, bao nhiêu người) cạnh con số ước lượng.

**Thực tế hay gặp**

- Ước lượng một con số duy nhất cho việc lớn, rồi bị coi như cam kết.
- Quên công test lại (retest) và regression sau khi sửa defect.

**Lưu ý khi thi**

- Thuộc công thức: E = (a + 4m + b) / 6 và SD = (b − a) / 6. Hệ số 4 nhân với m (most likely), không phải với a hay b.
- Đề có thể cho các giá trị không theo thứ tự a, m, b: gán đúng theo nghĩa lạc quan / khả năng nhất / bi quan.
- Ratios và extrapolation là metrics-based; Wideband Delphi, Planning Poker, three-point là expert-based.
- Ratios lấy từ dự án *trước*; extrapolation lấy từ dữ liệu *của dự án hiện tại*.
- Tính xong kiểm tra đơn vị (person-hours / person-days / tiền) và "cho 1 hay cho tất cả".

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 32 (three-point, tính E), D câu 31 (three-point cho 1 test case rồi nhân lên), B câu 31 (ratios từ bảng 4 dự án, lấy trung bình dev và test), C câu 31 (extrapolation có trọng số, đọc effort thực tế từ biểu đồ), A câu bổ sung A20 (Planning Poker sau 3 vòng); dạng hay gặp: bài tính có 4 đáp án số, nhiễu là kết quả của các lỗi hay mắc (quên nhân, lấy trung bình thường, dùng số ước lượng thay số thực tế); từ khóa: "three-point", "most optimistic / most likely / most pessimistic", "ratio", "extrapolation", "final estimate".

**Câu 7** (FL-5.1.4, K3)

A test manager uses three-point estimation for the test execution of a new interface. For ONE test cycle, the experts gave the following estimates:

- Most optimistic: 8 person-hours
- Most pessimistic: 32 person-hours
- Most likely: 11 person-hours

Two identical test cycles are planned.

What is the final estimate of the test effort for BOTH test cycles?

a) 14 person-hours

b) 28 person-hours

c) 34 person-hours

d) 25 person-hours

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: b**

- Vì sao đúng (5.1.4):
  - gán đúng nghĩa: a = 8, m = 11, b = 32 (đề cố tình ghi bi quan trước khả năng nhất);
  - E cho 1 chu kỳ = (8 + 4 × 11 + 32) / 6 = (8 + 44 + 32) / 6 = 84 / 6 = 14 person-hours;
  - 2 chu kỳ = 14 × 2 = 28 person-hours (SD mỗi chu kỳ = (32 − 8) / 6 = 4).
- a) sai: 14 là E cho 1 chu kỳ, quên nhân 2.
- c) sai: 34 là trung bình cộng thường (8 + 11 + 32) / 3 = 17, nhân 2; three-point dùng trung bình có trọng số.
- d) sai: 25 là kết quả khi nhân 4 vào số lạc quan thay vì most likely: (4 × 8 + 11 + 32) / 6 = 12,5, nhân 2.
- Mẹo: viết a, m, b ra giấy theo *nghĩa*, không theo thứ tự đề ghi; tính xong đọc lại câu hỏi "for ONE" hay "for BOTH / ALL".

</details>

**Câu 8** (FL-5.1.4, K3)

You want to estimate the test effort for a new project using estimation based on ratios. You calculate the test-to-development effort ratio from the AVERAGED development effort and the AVERAGED test effort of three similar historical projects:

| Project | Development effort (person-days) | Test effort (person-days) |
|---|---|---|
| P1 | 800 | 200 |
| P2 | 1,000 | 400 |
| P3 | 1,200 | 360 |

The development effort for the new project is estimated at 1,500 person-days.

What is your estimate of the test effort for the new project?

a) 450 person-days

b) 475 person-days

c) 480 person-days

d) 4,688 person-days

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: c**

- Vì sao đúng (5.1.4):
  - trung bình dev = (800 + 1 000 + 1 200) / 3 = 3 000 / 3 = 1 000;
  - trung bình test = (200 + 400 + 360) / 3 = 960 / 3 = 320;
  - tỉ lệ test / dev = 320 / 1 000 = 0,32;
  - test effort dự án mới = 0,32 × 1 500 = 480 person-days.
- a) sai: 450 dùng tỉ lệ của riêng P3 (360 / 1 200 = 0,3), không dùng dữ liệu trung bình.
- b) sai: 475 là trung bình của 3 tỉ lệ riêng (0,25; 0,4; 0,3 → khoảng 0,317) nhân 1 500; đề yêu cầu tỉ lệ từ effort *trung bình*, hai cách cho số khác nhau.
- d) sai: 4 688 là lấy ngược tỉ lệ (1 500 / 0,32); test effort không thể gấp 3 lần dev effort trong khi dữ liệu cũ chỉ khoảng 1/3.
- Mẹo: luôn kiểm "độ lớn hợp lý": dữ liệu cũ test ≈ 1/3 dev thì kết quả phải ≈ 1/3 của 1 500.

</details>

**Câu 9** (FL-5.1.4, K3)

From iteration 4 onwards, a team estimates the test effort of the next iteration with the following extrapolation model, where E(n) is the estimated effort and A(n) is the ACTUAL effort of iteration n:

E(n) = (3 × A(n−1) + 2 × A(n−2) + A(n−3)) / 6

The estimates for iterations 1 to 3 were made by expert judgement. The data so far (in person-days):

| Iteration | Estimated E(n) | Actual A(n) |
|---|---|---|
| 1 | 20 | 24 |
| 2 | 22 | 18 |
| 3 | 21 | 27 |
| 4 | 23.5 | 21 |

What is the estimated test effort for iteration 5?

a) 22.0 person-days

b) 21.5 person-days

c) 22.4 person-days

d) 22.5 person-days

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: d**

- Vì sao đúng (extrapolation, 5.1.4):
  - A(4) = 21, A(3) = 27, A(2) = 18;
  - E(5) = (3 × 21 + 2 × 27 + 18) / 6 = (63 + 54 + 18) / 6 = 135 / 6 = 22,5 person-days.
  - kiểm chéo mô hình với dòng 4: E(4) = (3 × 27 + 2 × 18 + 24) / 6 = 141 / 6 = 23,5, khớp bảng.
- a) sai: 22,0 là trung bình thường của 3 số thực tế gần nhất (21 + 27 + 18) / 3; đó là mô hình của ví dụ syllabus, không phải mô hình đề cho.
- b) sai: 21,5 là đặt trọng số ngược (3 × A(2) + 2 × A(3) + A(4)) / 6 = 129 / 6; trọng số lớn nhất thuộc iteration *gần nhất*.
- c) sai: khoảng 22,4 là dùng cột *ước lượng* E thay vì cột *thực tế* A: (3 × 23,5 + 2 × 21 + 22) / 6 = 134,5 / 6.
- Mẹo: khoanh cột "Actual" trước khi tính; dùng dòng có sẵn E(n) để thử lại mô hình nếu đề cho.

</details>

### FL-5.1.5 (K3) Apply test case prioritization — Sắp thứ tự chạy test case

**Lý thuyết** (theo syllabus mục 5.1.5)

- Test case và test procedure sau khi gom vào test suite được xếp vào test execution schedule, quy định thứ tự chạy.
- Ba chiến lược hay dùng nhất:
  - risk-based prioritization: theo kết quả risk analysis, test phủ risk quan trọng nhất chạy trước;
  - coverage-based prioritization: test đạt coverage cao nhất chạy trước; biến thể additional coverage prioritization: chạy test coverage cao nhất trước, mỗi test tiếp theo là test thêm được nhiều coverage *chưa được phủ* nhất;
  - requirements-based prioritization: theo priority của requirement mà test truy vết tới; priority do stakeholder đặt.
- Dependency: nếu test priority cao phụ thuộc test priority thấp hơn thì test priority thấp phải chạy trước.
- Thứ tự còn phụ thuộc nguồn lực sẵn có, ví dụ tool, môi trường hoặc người chỉ có trong một khung giờ.

**Giải thích và ví dụ** (số liệu tự đặt)

Bài mẫu 1: priority + dependency (1 = cao nhất)

| Test case | Nội dung | Priority | Phụ thuộc |
|---|---|---|---|
| TC1 | Thanh toán đơn hàng | 1 | TC4 |
| TC2 | Tìm kiếm sản phẩm (khách vãng lai) | 2 | không |
| TC3 | Đăng ký tài khoản | 3 | không |
| TC4 | Thêm sản phẩm vào giỏ | 2 | TC5 |
| TC5 | Đăng nhập | 2 | TC3 |
| TC6 | Xem lịch sử đơn | 3 | TC1 |

- Bước 1, tìm test priority cao nhất: TC1 (priority 1).
- Bước 2, lần ngược chuỗi phụ thuộc của TC1: TC1 cần TC4, TC4 cần TC5, TC5 cần TC3. TC3 không phụ thuộc gì.
- Bước 3, chạy chuỗi đó từ gốc để TC1 chạy sớm nhất có thể: TC3 → TC5 → TC4 → TC1.
- Bước 4, còn lại TC2 (priority 2, không phụ thuộc) và TC6 (priority 3, TC1 đã chạy): TC2 trước, TC6 sau.
- Thứ tự cuối: TC3 → TC5 → TC4 → TC1 → TC2 → TC6. Ví dụ đề hỏi "chạy thứ năm" thì đáp án TC2.
- Bẫy: chọn "trong các test chạy được ngay, lấy cái priority cao nhất" sẽ chạy TC2 đầu tiên, làm TC1 (priority 1) bị chậm lại. Lời giải của đề mẫu C câu 32 theo hướng chạy test priority 1 sớm nhất có thể, gồm cả các test tiên quyết của nó.

Bài mẫu 2: additional coverage prioritization

| Test case | Requirement phủ | Số lượng |
|---|---|---|
| TC1 | R1, R2 | 2 |
| TC2 | R2, R3, R4 | 3 |
| TC3 | R5 | 1 |
| TC4 | R5, R6 | 2 |

- Bước 1, test phủ nhiều nhất: TC2 (3). Đã phủ R2, R3, R4; còn R1, R5, R6.
- Bước 2, coverage *thêm* của từng test còn lại: TC1 thêm R1 (1); TC3 thêm R5 (1); TC4 thêm R5, R6 (2) → chọn TC4. Còn R1.
- Bước 3: TC1 thêm R1 (1); TC3 thêm 0 → chọn TC1.
- Bước 4: TC3 chạy cuối.
- Thứ tự: TC2 → TC4 → TC1 → TC3.
- So sánh: coverage-based thường (không tính "thêm") chỉ xếp theo tổng: TC2 (3), rồi TC1 và TC4 (cùng 2), rồi TC3; hai cách cho kết quả khác nhau ở vị trí 2–3.

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Bộ regression tự động chia tag: smoke chạy trước ở mỗi commit, test risk cao chạy tiếp, phần còn lại chạy ban đêm.
- Khi thời gian ít, chạy theo risk-based: luồng tiền, đăng nhập, dữ liệu cá nhân trước.
- Test automation tốt nên giảm phụ thuộc giữa test (mỗi test tự chuẩn bị dữ liệu), để sắp thứ tự linh hoạt hơn.

**Thực tế hay gặp**

- Test E2E phụ thuộc nhau, một test đầu chuỗi fail kéo theo cả chuỗi fail, khó biết lỗi thật nằm đâu.
- Môi trường đối tác chỉ mở vài giờ mỗi ngày, test tích hợp phải dời lịch theo khung đó.

**Lưu ý khi thi**

- Vẽ nhanh chuỗi phụ thuộc trên giấy nháp trước khi xếp.
- Nhiệm vụ: chạy test priority cao *sớm nhất có thể*, nhưng không vi phạm dependency.
- Kiểm tra quy ước priority của đề: "số nhỏ = priority cao" hay ngược lại.
- Additional coverage: mỗi bước chỉ đếm phần *chưa phủ*, không đếm tổng.
- Đề hỏi một vị trí cụ thể: xếp hết cả chuỗi rồi mới đọc vị trí, tránh dừng sớm sai.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 33 (bảng priority + dependency, hỏi test thứ ba), B câu 32 (7 test case luồng mua hàng, hỏi test thứ tư), C câu 32 (sơ đồ mũi tên phụ thuộc, hỏi test thứ sáu), D câu 32 (traceability matrix, additional coverage, hỏi test cuối); dạng hay gặp: xếp lịch chạy rồi hỏi một vị trí; từ khóa: "executed as the third / fourth / last", "dependency", "additional coverage".

**Câu 10** (FL-5.1.5, K3)

You are preparing the test execution schedule for an online banking application. The table shows the test cases, their priorities (1 = highest priority, 3 = lowest priority) and their logical dependencies. A test case can only be executed after the test case it depends on has been executed.

| Test case | Test condition | Priority | Depends on |
|---|---|---|---|
| TC1 | Log in | 3 | none |
| TC2 | Transfer money to a saved payee | 1 | TC4 |
| TC3 | View account balance | 2 | TC1 |
| TC4 | Add a new payee | 3 | TC1 |
| TC5 | Download account statement | 2 | TC3 |
| TC6 | Change password | 3 | TC1 |

Which test case should be executed THIRD?

a) TC3

b) TC5

c) TC2

d) TC4

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: c**

- Vì sao đúng (5.1.5: test priority cao phụ thuộc test priority thấp hơn thì test priority thấp chạy trước):
  - test priority cao nhất là TC2 (1); chuỗi phụ thuộc: TC2 cần TC4, TC4 cần TC1;
  - để TC2 chạy sớm nhất: TC1 → TC4 → TC2;
  - còn lại priority 2: TC3 (đã chạy được), rồi TC5 (cần TC3); cuối cùng TC6 (priority 3);
  - lịch đầy đủ: TC1 → TC4 → TC2 → TC3 → TC5 → TC6; vị trí thứ ba là TC2.
- a) sai: TC3 đứng thứ tư; đặt TC3 lên trước là ưu tiên một test priority 2 hơn test priority 1.
- b) sai: TC5 là kết quả của cách "tham lam" (mỗi bước chọn test priority cao nhất trong các test chạy được ngay: TC1, TC3, TC5…), làm TC2 bị đẩy về sau.
- d) sai: TC4 đứng thứ hai, là tiền đề của TC2.
- Mẹo: luôn bắt đầu từ test priority cao nhất, lần ngược chuỗi phụ thuộc của nó, rồi mới xử lý phần còn lại (cách giải của đề mẫu C câu 32).

</details>

**Câu 11** (FL-5.1.5, K3)

The traceability matrix shows which requirements (R1 to R11) are covered by each test case. "X" means that the test case covers the requirement.

| | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | R9 | R10 | R11 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC1 | X | X | X | X | | | | X | | | |
| TC2 | | | | | X | | | X | | | X |
| TC3 | X | X | X | X | X | X | | | | | |
| TC4 | | | | | | X | X | | X | X | |

You prioritize the test cases using additional coverage prioritization and execute all four test cases.

Which test case should be executed THIRD?

a) TC1

b) TC2

c) TC3

d) TC4

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: b**

- Vì sao đúng (additional coverage prioritization, 5.1.5):
  - bước 1, test phủ nhiều nhất: TC3 (6 requirement: R1–R6); còn chưa phủ: R7, R8, R9, R10, R11;
  - bước 2, phần *thêm*: TC1 thêm R8 (1); TC2 thêm R8, R11 (2); TC4 thêm R7, R9, R10 (3) → chọn TC4; còn chưa phủ: R8, R11;
  - bước 3: TC1 thêm R8 (1); TC2 thêm R8, R11 (2) → chọn TC2;
  - bước 4: TC1.
  - thứ tự: TC3 → TC4 → TC2 → TC1; vị trí thứ ba là TC2.
- a) sai: TC1 có tổng coverage lớn thứ hai (5) nhưng phần thêm rất ít, nên chạy cuối.
- c) sai: TC3 chạy đầu tiên.
- d) sai: TC4 là thứ ba nếu xếp theo coverage *tổng* (TC3 6, TC1 5, TC4 4, TC2 3); đề yêu cầu coverage *thêm*.
- Mẹo: sau mỗi bước, gạch các cột đã phủ rồi đếm lại; không bao giờ dùng lại tổng ban đầu.

</details>

**Câu 12** (FL-5.1.5, K3)

The test cases for an insurance application are prioritized by risk-based prioritization. The table shows the risk level of the risk covered by each test case and the dependencies.

| Test case | Test condition | Risk level | Depends on |
|---|---|---|---|
| TC1 | Create a customer record | Low | none |
| TC2 | Calculate the premium for a quote | High | none |
| TC3 | Send a renewal reminder e-mail | Medium | none |
| TC4 | Issue a policy for an existing customer | High | TC1 |

Which of the following execution orders BEST follows risk-based prioritization while respecting the dependency?

a) TC2, TC4, TC1, TC3

b) TC2, TC3, TC1, TC4

c) TC2, TC1, TC4, TC3

d) TC1, TC3, TC2, TC4

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: c**

- Vì sao đúng (5.1.5): test phủ risk quan trọng nhất chạy trước; TC2 (High) không phụ thuộc gì nên chạy ngay; TC4 (High) cần TC1, nên TC1 (Low) phải chạy ngay trước TC4; TC3 (Medium) chạy sau cả hai test High.
- a) sai: TC4 chạy trước TC1, vi phạm dependency.
- b) sai: TC3 (Medium) chạy trước TC4 (High) dù không có lý do phụ thuộc nào.
- d) sai: TC3 (Medium) chạy trước cả hai test High.
- Mẹo: với phương án dạng chuỗi, loại trước các chuỗi vi phạm dependency, rồi tìm chuỗi đưa mọi test priority cao lên sớm nhất.

</details>

### FL-5.1.6 (K1) Recall the concepts of the test pyramid — Test pyramid

Test pyramid 3 tầng theo một mô hình syllabus nêu (unit, integration, end-to-end); đọc từ trên xuống:

```mermaid
flowchart TB
    E2E["End-to-end / UI tests: ít test, chậm, granularity thấp, isolation thấp, kiểm phần chức năng lớn"]
    INT["Integration / service tests: số lượng, tốc độ ở mức giữa"]
    UNIT["Unit / component tests: rất nhiều test, nhanh, granularity cao, isolation cao, kiểm phần chức năng nhỏ"]
    E2E --- INT
    INT --- UNIT
```

| Đi lên tầng trên | Thay đổi |
|---|---|
| Granularity (độ chi tiết) | giảm |
| Isolation (độc lập khỏi phần khác) | giảm |
| Thời gian chạy | tăng |
| Số test cần để đủ coverage | giảm |

**Lý thuyết** (theo syllabus mục 5.1.6)

- Test pyramid là mô hình cho thấy các test có granularity (độ chi tiết) khác nhau.
- Hỗ trợ team trong test automation và phân bổ test effort.
- Tầng càng cao: granularity càng thấp, isolation càng thấp (phụ thuộc nhiều thành phần khác), thời gian chạy càng lâu.
- Tầng đáy: test nhỏ, cô lập, nhanh, kiểm một phần nhỏ chức năng, cần nhiều test để đủ coverage.
- Tầng đỉnh: test end-to-end phức tạp, chậm, kiểm phần chức năng lớn, cần ít test.
- Số tầng và tên tầng có thể khác nhau: mô hình gốc (Cohn 2009) là unit tests, service tests, UI tests; mô hình khác là unit (component), integration (component integration), end-to-end.

**Giải thích và ví dụ**

- Một web shop: khoảng 800 unit test (vài giây), 120 API test (vài phút), 15 E2E test bằng Playwright (khoảng 10 phút) (số liệu tự đặt).

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Dùng pyramid để quyết định test mới nên viết ở tầng nào: kiểm tra logic tính toán thì unit / API, kiểm tra luồng người dùng thì E2E.

**Thực tế hay gặp**

- "Ice-cream cone": rất nhiều test UI, ít unit test, bộ test chậm và hay flaky.

**Lưu ý khi thi**

- Pyramid nói về granularity, isolation, tốc độ, số lượng test; không nói về priority hay coverage criteria.
- Tầng cao: granularity *thấp*, isolation *thấp*, chạy *lâu*, số lượng *ít*.
- Không có số tầng cố định.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: C câu 33, A câu bổ sung A21; dạng hay gặp: test pyramid cho thấy điều gì (đáp án gắn với granularity; nhiễu nói về priority, coverage criteria, dependency) hoặc chọn phát biểu đúng (nhiều test hơn ở tầng thấp); từ khóa: "granularity", "isolation", "execution time".

**Câu 13** (FL-5.1.6, K1)

Which of the following statements about the test pyramid is TRUE?

a) Tests in the higher layers are more isolated and faster than tests in the lower layers

b) The test pyramid always consists of exactly three layers: unit, service and UI

c) Tests in the lower layers are small and fast, so usually many of them are needed to achieve reasonable coverage

d) The test pyramid defines the order in which the test cases must be prioritized

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: c**

- Vì sao đúng: tầng đáy gồm test nhỏ, cô lập, nhanh, kiểm phần chức năng nhỏ, nên cần nhiều test để đủ coverage (5.1.6).
- a) sai: đảo ngược; tầng cao isolation thấp hơn và chạy lâu hơn.
- b) sai: số tầng và tên tầng có thể khác nhau; unit / service / UI chỉ là mô hình gốc của Cohn.
- d) sai: pyramid nói về granularity và phân bổ effort automation, không nói về thứ tự ưu tiên test case (đó là 5.1.5).
- Mẹo: "always exactly" về số tầng là sai; pyramid không liên quan priority.

</details>

**Câu 14** (FL-5.1.6, K1)

According to the test pyramid model, which of the following characteristics is expected for end-to-end tests compared with unit tests?

a) Higher granularity, higher isolation and shorter execution time

b) Lower granularity, higher isolation and longer execution time

c) The same granularity, but a smaller piece of functionality is checked

d) Lower granularity, lower isolation and longer execution time

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: d**

- Vì sao đúng: tầng càng cao thì granularity càng thấp, isolation càng thấp và thời gian chạy càng lâu (5.1.6).
- a) sai: đó là đặc điểm của unit test so với end-to-end test.
- b) sai: trộn đúng một nửa; end-to-end phụ thuộc nhiều thành phần nên isolation thấp, không cao.
- c) sai: end-to-end kiểm phần chức năng *lớn*, và granularity khác nhau giữa các tầng chính là ý chính của mô hình.
- Mẹo: nhớ một câu "lên cao thì thấp – thấp – lâu" (granularity thấp, isolation thấp, chạy lâu).

</details>

### FL-5.1.7 (K2) Summarize the testing quadrants and their relationships with test levels and test types — Testing quadrants

Lưới 2 × 2 của testing quadrants (theo 5.1.7):

| | **Support the team** (dẫn dắt phát triển) | **Critique the product** (đo hành vi so với kỳ vọng) |
|---|---|---|
| **Business facing** | **Q2**: functional test, example, user story test, user experience prototype, API testing, simulation · kiểm acceptance criteria · manual hoặc automated | **Q3**: exploratory testing, usability testing, user acceptance testing · hướng người dùng · thường manual |
| **Technology facing** | **Q1**: component test, component integration test · nên automate, đưa vào CI | **Q4**: smoke test, non-functional test (trừ usability) · thường automated |

**Lý thuyết** (theo syllabus mục 5.1.7)

- Mô hình của Brian Marick, nhóm test level với test type, activity, technique, work product phù hợp trong Agile.
- Giúp quản lý test hình dung để đủ test type và test level trong SDLC; giúp hiểu một số test type liên quan tới một số test level hơn.
- Giúp mô tả, phân biệt test type cho mọi stakeholder: developer, tester, business representative.
- Hai trục: business facing / technology facing; support the team (dẫn dắt phát triển) / critique the product (đo hành vi so với kỳ vọng).

| Quadrant | Trục | Gồm | Đặc điểm |
|---|---|---|---|
| Q1 | technology facing, support the team | component test, component integration test | nên automate, đưa vào CI |
| Q2 | business facing, support the team | functional test, example, user story test, user experience prototype, API testing, simulation | kiểm acceptance criteria; manual hoặc automated |
| Q3 | business facing, critique the product | exploratory testing, usability testing, user acceptance testing | hướng người dùng, thường manual |
| Q4 | technology facing, critique the product | smoke test, non-functional test (trừ usability) | thường automated |

**Giải thích và ví dụ**

- Unit test hàm tính phí ship → Q1.
- Test kịch bản Given/When/Then của user story → Q2.
- Cho 5 người dùng thật thử app và quan sát → Q3.
- Load test 1 000 user đồng thời, security scan → Q4.

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Dùng quadrants như checklist khi lập test approach cho release: có thiếu Q3 (exploratory, usability) hay Q4 (performance, security) không.

**Thực tế hay gặp**

- Team chỉ có Q1 và Q2 tự động, bỏ quên hẳn Q4 tới khi hệ thống chậm trên production.

**Lưu ý khi thi**

- Usability là non-functional nhưng nằm ở Q3, không phải Q4.
- Smoke test nằm ở Q4 theo syllabus.
- Component integration test là Q1, còn API testing được liệt kê ở Q2.
- Quadrants không chia quy trình thành 4 phase hay 4 test level.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 34, B câu 33, C câu 34, D câu 33; dạng hay gặp: ghép 4 loại test với 4 quadrant, loại test nào thuộc một quadrant cho trước, quan hệ quadrants với test level / test type, quadrants có ích gì (giúp mọi stakeholder, kể cả người không chuyên kỹ thuật, hiểu test type); từ khóa: "technology facing", "business facing", "support the team", "critique the product".

**Câu 15** (FL-5.1.7, K2)

Which of the following tests belongs to quadrant Q4 (technology facing, critique the product)?

a) Usability testing with five representative users

b) A load test with 2,000 concurrent virtual users

c) Component integration tests executed in the CI pipeline

d) Tests of the examples written for the acceptance criteria of a user story

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: b**

- Vì sao đúng: load test là non-functional test (performance efficiency), thuộc Q4 (5.1.7).
- a) sai: usability là non-functional nhưng syllabus xếp vào Q3 ("non-functional tests except usability tests" mới là Q4).
- c) sai: component integration test thuộc Q1.
- d) sai: example và user story test kiểm acceptance criteria → Q2.
- Mẹo: usability là bẫy kinh điển của Q4; nhớ "Q4 = smoke + non-functional trừ usability".

</details>

**Câu 16** (FL-5.1.7, K2)

Consider the following tests:

1. Exploratory testing of the new shopping cart
2. Component tests of the discount calculation function
3. API tests that check the acceptance criteria of a user story
4. Smoke tests executed after each deployment

Which of the following BEST matches the tests with the testing quadrants?

a) 1Q2, 2Q1, 3Q4, 4Q3

b) 1Q3, 2Q2, 3Q1, 4Q4

c) 1Q3, 2Q1, 3Q2, 4Q4

d) 1Q4, 2Q1, 3Q2, 4Q3

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: c**

- Vì sao đúng (5.1.7):
  - 1 exploratory testing → Q3 (business facing, critique the product);
  - 2 component test → Q1 (technology facing, support the team);
  - 3 API testing kiểm acceptance criteria → Q2 (business facing, support the team);
  - 4 smoke test → Q4 (technology facing, critique the product).
- a) sai: exploratory không ở Q2; smoke test không ở Q3.
- b) sai: component test ở Q1, không ở Q2; API testing syllabus xếp ở Q2, không ở Q1.
- d) sai: exploratory ở Q3, smoke test ở Q4; phương án đảo hai quadrant "critique the product".
- Mẹo: hai bẫy hay gặp là API testing (Q2, không phải Q1) và smoke test (Q4).

</details>

## 5.2 Risk Management

Hai nhóm hoạt động risk management theo 5.2 (mũi tên quay lại là ý "risk monitoring phát hiện risk mới" của 5.2.4):

```mermaid
flowchart LR
    subgraph RAN["Risk analysis (5.2.3)"]
        RI["Risk identification: brainstorming, workshop, interview, cause-effect diagram"] --> RAS["Risk assessment: phân loại, likelihood, impact, risk level, ưu tiên"]
    end
    subgraph RCO["Risk control (5.2.4)"]
        RM["Risk mitigation: làm hành động đã đề xuất"] --> RMO["Risk monitoring: mitigation có hiệu quả không"]
    end
    RAS --> RM
    RMO -.->|"risk mới, thông tin mới"| RI
```

### FL-5.2.1 (K1) Identify risk level by using risk likelihood and risk impact — Risk level từ likelihood và impact

Risk matrix likelihood × impact (ví dụ 3 × 3 tự đặt; syllabus chỉ nói cách định tính dùng risk matrix, không quy định số ô hay giá trị từng ô):

| Likelihood ↓ / Impact → | Low | Medium | High |
|---|---|---|---|
| **High** | Medium | High | High |
| **Medium** | Low | Medium | High |
| **Low** | Low | Low | Medium |

- Định lượng: risk level = likelihood × impact.
- Tính ngược: impact = risk level / likelihood; likelihood = risk level / impact.

**Lý thuyết** (theo syllabus mục 5.2 và 5.2.1, 5.2.3)

- Risk management giúp tổ chức tăng khả năng đạt mục tiêu, nâng chất lượng sản phẩm, tăng niềm tin của stakeholder.
- Hai hoạt động chính: risk analysis (risk identification + risk assessment) và risk control (risk mitigation + risk monitoring).
- Risk-based testing: test approach chọn, xếp ưu tiên, quản lý hoạt động test dựa trên risk analysis và risk control.
- Risk là sự kiện, mối nguy, đe dọa hoặc tình huống tiềm ẩn mà nếu xảy ra sẽ gây tác động xấu.
- Hai yếu tố: risk likelihood (xác suất xảy ra, lớn hơn 0 và nhỏ hơn 1) và risk impact (hậu quả).
- Hai yếu tố này cho ra risk level; risk level càng cao càng cần xử lý.
- Cách định lượng: risk level = likelihood × impact; cách định tính: dùng risk matrix (5.2.3).

**Giải thích và ví dụ** (số liệu tự đặt)

- Định lượng: risk "tính sai thuế" có likelihood 20 %, impact 50 triệu đồng → risk level = 0,2 × 50 = 10 triệu đồng.
- Tính ngược: biết risk level 6 triệu, likelihood 30 % → impact = 6 / 0,3 = 20 triệu.
- Định tính: ma trận 3 × 3, likelihood "cao" và impact "trung bình" → ô "cao".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Đa số team dùng thang định tính 1–3 hoặc 1–5 cho likelihood và impact, nhân lại để xếp hạng risk.

**Thực tế hay gặp**

- Chỉ nhìn impact ("mất tiền là nghiêm trọng") mà bỏ qua likelihood, test dàn trải vào những chỗ gần như không thể lỗi.

**Lưu ý khi thi**

- Likelihood và impact độc lập nhau: impact cao không kéo theo likelihood cao hay thấp.
- Likelihood nằm giữa 0 và 1, không bằng 0 và không bằng 1.
- Tính ngược: impact = level / likelihood; likelihood = level / impact.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: D câu 34, A câu bổ sung A22; dạng hay gặp: cho risk level (tiền) và likelihood (phần trăm) rồi tính ngược impact, hoặc biết impact rất cao thì suy ra được gì về likelihood (không suy ra được, hai yếu tố độc lập); từ khóa: "risk level", "risk likelihood", "risk impact".

**Câu 17** (FL-5.2.1, K1)

For the risk "interest on fixed-term deposits is calculated incorrectly", the risk level has been calculated as $12,000 and the risk impact has been estimated as $80,000.

What is the risk likelihood?

a) 15%

b) 1.5%

c) 85%

d) 6.7%

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: a**

- Vì sao đúng: risk level = likelihood × impact, nên likelihood = 12 000 / 80 000 = 0,15 = 15 % (5.2.1, 5.2.3).
- b) sai: lệch một chữ số thập phân khi đổi 0,15 sang phần trăm.
- c) sai: 85 % là 1 − 0,15, tức xác suất risk *không* xảy ra.
- d) sai: lấy ngược phép chia (80 000 / 12 000 ≈ 6,67) rồi đọc thành phần trăm.
- Mẹo: kiểm lại bằng phép nhân: 0,15 × 80 000 = 12 000.

</details>

**Câu 18** (FL-5.2.1, K1)

A team uses the following risk matrix to determine risk levels:

| Likelihood / Impact | Low | Medium | High |
|---|---|---|---|
| High | Medium | High | High |
| Medium | Low | Medium | High |
| Low | Low | Low | Medium |

Four product risks were assessed:

- R1: likelihood High, impact Low
- R2: likelihood Low, impact High
- R3: likelihood Medium, impact High
- R4: likelihood Low, impact Medium

Which of the following statements is TRUE?

a) R1 has a higher risk level than R2, because its likelihood is higher

b) R4 has the same risk level as R2, because both have a low likelihood

c) R2 has the highest risk level, because its impact is the highest

d) R3 has the highest risk level

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: d**

- Vì sao đúng: tra ma trận: R1 = Medium, R2 = Medium, R3 = High, R4 = Low; chỉ R3 ở mức High (risk level tạo từ cả likelihood và impact, 5.2.1).
- a) sai: R1 và R2 cùng mức Medium.
- b) sai: R4 = Low còn R2 = Medium; cùng likelihood không có nghĩa cùng risk level.
- c) sai: R2 có impact High nhưng likelihood Low, nên chỉ Medium; R3 cũng có impact High và likelihood cao hơn.
- Mẹo: không bao giờ xếp risk chỉ theo một yếu tố; luôn kết hợp likelihood và impact.

</details>

### FL-5.2.2 (K2) Distinguish between project risks and product risks — Project risk và product risk

**Lý thuyết** (theo syllabus mục 5.2.2)

- Project risk liên quan tới quản lý và điều hành dự án:
  - vấn đề tổ chức: giao work product trễ, ước lượng sai, cắt giảm chi phí;
  - vấn đề con người: thiếu kỹ năng, mâu thuẫn, giao tiếp kém, thiếu người;
  - vấn đề kỹ thuật: scope creep, tool hỗ trợ kém;
  - vấn đề nhà cung cấp: bên thứ ba giao hàng thất bại, công ty hỗ trợ phá sản.
- Project risk xảy ra thì ảnh hưởng lịch, ngân sách hoặc phạm vi, tức khả năng đạt mục tiêu dự án.
- Product risk liên quan tới đặc tính chất lượng của sản phẩm (ví dụ theo ISO 25010): thiếu hoặc sai chức năng, tính toán sai, lỗi runtime, kiến trúc kém, thuật toán kém hiệu quả, response time không đạt, trải nghiệm người dùng kém, lỗ hổng bảo mật.
- Product risk xảy ra có thể gây: người dùng không hài lòng; mất doanh thu, niềm tin, uy tín; thiệt hại cho bên thứ ba; chi phí bảo trì cao, help desk quá tải; chế tài hình sự; trường hợp cực đoan là thiệt hại vật chất, thương tích, tử vong.

**Giải thích và ví dụ**

| Risk | Loại | Lý do |
|---|---|---|
| Tester chính nghỉ giữa dự án | project | con người |
| Đối tác giao API sandbox trễ 2 tuần | project | nhà cung cấp |
| Yêu cầu cứ thêm mà deadline giữ nguyên | project | scope creep (kỹ thuật) |
| Tính lãi sai khi kỳ hạn 13 tháng | product | tính toán sai |
| Trang tìm kiếm phản hồi 8 giây | product | response time |
| Lộ dữ liệu khách qua API | product | security vulnerability |

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Giữ hai danh sách riêng trong risk register: project risk do PM theo dõi, product risk dẫn dắt test approach.

**Thực tế hay gặp**

- Gom mọi thứ vào một danh sách "risk" chung, test team không biết risk nào cần test.

**Lưu ý khi thi**

- Câu hỏi: "risk này ảnh hưởng *dự án* (lịch, tiền, người, phạm vi) hay *sản phẩm* (chất lượng khi người dùng dùng)?"
- "Poor architecture", "inefficient algorithms" nghe kỹ thuật nhưng là product risk.
- "Scope creep", "poor tool support" là project risk (nhóm technical issues).
- Stakeholder kỳ vọng sai, chuyển tester sang dự án khác → project risk.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: D câu 35 (chọn 2), A câu bổ sung A23; dạng hay gặp: chọn 2 product risk trong danh sách lẫn project risk (scope creep, cắt chi phí, tool hỗ trợ kém), hoặc chọn nhóm project risk lẫn product risk (bảo mật, response time, accessibility); từ khóa: "project risks", "product risks", "Select TWO".

**Câu 19** (FL-5.2.2, K2)

Which TWO of the following are product risks?

a) The vendor of the test environment may go bankrupt

b) The search function may return results in more than 5 seconds under normal load

c) New requirements keep being added while the deadline stays fixed

d) The premium may be calculated incorrectly for customers older than 65

e) The testers may lack experience with the new test automation tool

Select TWO options.

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: b, d**

- Vì sao đúng (5.2.2): product risk gắn với đặc tính chất lượng của sản phẩm.
  - b) response time không đạt → product risk.
  - d) tính toán sai → product risk.
- a) sai: nhà cung cấp phá sản là vấn đề supplier → project risk.
- c) sai: scope creep là vấn đề kỹ thuật của dự án → project risk.
- e) sai: thiếu kỹ năng là vấn đề con người → project risk.
- Mẹo: hỏi "nếu xảy ra, người dùng cuối có thấy nó trong sản phẩm không?"; thấy → product risk, chỉ team thấy (lịch, tiền, người) → project risk.

</details>

**Câu 20** (FL-5.2.2, K2)

Which of the following is a project risk?

a) The delivery of the third-party payment module may be delayed by three weeks

b) Personal data may be exposed through an unprotected API

c) The chosen sorting algorithm may be too inefficient for large data sets

d) The screen layout may be difficult to use for elderly users

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: a**

- Vì sao đúng: bên thứ ba giao hàng trễ là vấn đề nhà cung cấp, ảnh hưởng lịch dự án → project risk (5.2.2).
- b) sai: lỗ hổng bảo mật → product risk.
- c) sai: thuật toán kém hiệu quả nghe như chuyện kỹ thuật nội bộ nhưng syllabus xếp vào product risk.
- d) sai: trải nghiệm người dùng kém → product risk.
- Mẹo: "inefficient algorithm", "poor architecture" là bẫy; chúng là product risk vì ảnh hưởng chất lượng sản phẩm.

</details>

### FL-5.2.3 (K2) Explain how product risk analysis may influence thoroughness and test scope — Phân tích product risk ảnh hưởng độ kỹ và phạm vi test

**Lý thuyết** (theo syllabus mục 5.2.3)

- Mục tiêu (góc nhìn test): nhận biết product risk để tập trung test effort, giảm residual risk; nên bắt đầu sớm trong SDLC.
- Product risk analysis = risk identification + risk assessment.
- Risk identification: lập danh sách risk đầy đủ; kỹ thuật: brainstorming, workshop, interviews, cause-effect diagram.
- Risk assessment: phân loại risk, xác định likelihood, impact, risk level, xếp ưu tiên, đề xuất cách xử lý; phân loại giúp giao hành động mitigation vì risk cùng loại thường xử lý giống nhau.
- Kết quả phân tích dùng để:
  - xác định test scope;
  - xác định test level và đề xuất test type;
  - xác định test technique và coverage cần đạt;
  - ước lượng test effort cho từng task;
  - xếp ưu tiên test để tìm defect nghiêm trọng sớm nhất;
  - xác định có cần thêm hoạt động ngoài test để giảm risk không.

**Giải thích và ví dụ**

- Risk "tính phí bảo hiểm sai" mức cao → dùng decision table testing + BVA, coverage cao, chạy sớm, ước lượng nhiều effort hơn.
- Risk "màu nút lệch thiết kế" mức thấp → chỉ kiểm nhanh trong exploratory session.

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Buổi risk workshop đầu release với PO, dev, tester; kết quả ghi vào test plan và gắn tag risk cho test case.

**Thực tế hay gặp**

- Mọi chức năng test với cùng một mức độ, hết thời gian khi chưa đụng tới phần risk cao.

**Lưu ý khi thi**

- "Influence thoroughness and scope" → đáp án nói về chọn scope, technique, coverage, độ kỹ (rigor), ưu tiên, effort.
- Đáp án về giám sát risk, báo cáo risk, giảm risk level là risk control / monitoring, không phải ảnh hưởng tới scope.
- Risk analysis = identification + assessment; risk control = mitigation + monitoring.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: C câu 35, A câu bổ sung A24; dạng hay gặp: chọn ví dụ cho thấy risk analysis ảnh hưởng độ kỹ và phạm vi test (ví dụ đúng của A24: risk hiệu năng cao nên quyết định test hiệu năng chi tiết sớm); nhiễu nói về risk monitoring, risk mitigation (thuộc risk control); từ khóa: "thoroughness", "scope of testing", "influence".

**Câu 21** (FL-5.2.3, K2)

Which of the following is an example of how the results of product risk analysis influence the thoroughness and the scope of testing?

a) Every week, the risk owners check whether the mitigation actions are still effective

b) The risk register is attached to the test completion report

c) The project manager buys insurance against an outage of the data center

d) Because incorrect tax calculation was assessed as a high risk, decision table testing with full coverage is planned for the tax module, while the low-risk help pages only get a short exploratory session

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: d**

- Vì sao đúng: kết quả risk analysis được dùng để chọn technique, mức coverage, phạm vi và độ kỹ của test cho từng vùng (5.2.3).
- a) sai: kiểm hiệu quả của mitigation là risk monitoring (risk control), không phải ảnh hưởng tới scope.
- b) sai: đính kèm risk register vào báo cáo là chuyện báo cáo, không thay đổi độ kỹ hay phạm vi test.
- c) sai: mua bảo hiểm là risk transfer (risk control), không liên quan test.
- Mẹo: đáp án đúng của LO này luôn có một quyết định về *test*: technique, coverage, test level, test type, effort, thứ tự.

</details>

**Câu 22** (FL-5.2.3, K2)

Which of the following activities is part of product risk ANALYSIS rather than risk control?

a) Holding a workshop to identify risks, then estimating their likelihood and impact

b) Executing boundary value tests to reduce the risk level of a pricing rule

c) Monitoring whether the residual risk level decreases from one build to the next

d) Accepting a low-level risk and documenting the decision

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: a**

- Vì sao đúng: product risk analysis = risk identification (workshop, brainstorming, interview, cause-effect diagram) + risk assessment (likelihood, impact, risk level) (5.2.3).
- b) sai: thực hiện test để giảm risk level là risk mitigation → risk control (5.2.4).
- c) sai: theo dõi residual risk là risk monitoring → risk control.
- d) sai: risk acceptance là một lựa chọn phản ứng trong risk control.
- Mẹo: "identify, assess, likelihood, impact" → analysis; "reduce, monitor, accept, transfer" → control.

</details>

### FL-5.2.4 (K2) Explain what measures can be taken in response to analyzed product risks — Biện pháp xử lý product risk

**Lý thuyết** (theo syllabus mục 5.2.4)

- Product risk control gồm risk mitigation (thực hiện hành động đã đề xuất để giảm risk level) và risk monitoring (đảm bảo mitigation hiệu quả, lấy thêm thông tin để đánh giá risk tốt hơn, phát hiện risk mới).
- Các lựa chọn phản ứng: risk mitigation bằng test, risk acceptance, risk transfer, contingency plan.
- Biện pháp mitigation bằng test:
  - chọn tester đúng kinh nghiệm, kỹ năng cho loại risk;
  - áp dụng mức independence of testing phù hợp;
  - làm review và static analysis;
  - áp dụng test technique và coverage level phù hợp;
  - áp dụng test type đúng đặc tính chất lượng bị ảnh hưởng;
  - làm dynamic testing, kể cả regression testing.

**Giải thích và ví dụ**

| Risk | Phản ứng | Loại |
|---|---|---|
| Tính sai tiền với số tiền sát ngưỡng miễn phí ship | BVA quanh ngưỡng | mitigation bằng test |
| Báo cáo tháng chậm khi dữ liệu lớn | performance efficiency testing | mitigation bằng test |
| Cháy trung tâm dữ liệu | mua bảo hiểm, thuê nhà cung cấp cloud | transfer |
| Font hiển thị hơi lệch trên trình duyệt cũ ít người dùng | chấp nhận, không xử lý | acceptance |
| Cổng thanh toán chính có thể sập ngày khuyến mãi | chuẩn bị cổng dự phòng | contingency plan |

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Ghi phản ứng cho từng risk trong risk register, kèm người chịu trách nhiệm theo dõi.

**Thực tế hay gặp**

- Mọi risk đều được "giải quyết" bằng thêm test, kể cả risk không test được (thiên tai, đối tác phá sản).

**Lưu ý khi thi**

- Hành động test cụ thể (test type, technique, review, independence) → mitigation.
- Chuyển hậu quả sang bên khác (bảo hiểm, hợp đồng) → transfer.
- Không làm gì, chấp nhận → acceptance.
- Kế hoạch dự phòng khi risk xảy ra → contingency plan.
- Biến động thị trường, sở thích khách hàng thường không test được → hay là acceptance.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 35, B câu 34; dạng hay gặp: cho một risk và phản ứng (ví dụ team test độc lập làm performance testing) rồi hỏi loại phản ứng, hoặc ghép 4 risk với 4 phản ứng (acceptance, performance testing, BVA, transfer); từ khóa: "response to risk", "mitigation", "acceptance", "transfer", "contingency".

**Câu 23** (FL-5.2.4, K2)

Which of the following is an example of risk transfer?

a) Applying boundary value analysis to the discount thresholds

b) Agreeing in the contract that the hosting provider pays for the losses caused by server outages

c) Preparing a backup payment gateway that can be switched on if the main gateway fails

d) Deciding not to test a rarely used legacy report and accepting possible errors in it

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: b**

- Vì sao đúng: chuyển hậu quả tài chính của risk sang một bên khác qua hợp đồng (hoặc bảo hiểm) là risk transfer (5.2.4).
- a) sai: áp dụng test technique phù hợp là risk mitigation bằng test.
- c) sai: chuẩn bị phương án dự phòng để dùng khi risk xảy ra là contingency plan.
- d) sai: chấp nhận risk, không xử lý là risk acceptance.
- Mẹo: transfer = "người khác chịu"; contingency = "có sẵn phương án B"; acceptance = "chấp nhận"; mitigation = "làm gì đó (thường là test) để giảm".

</details>

**Câu 24** (FL-5.2.4, K2)

Consider the following product risks:

1. The shipping fee may be calculated incorrectly when the order value is exactly at the free-shipping threshold
2. A competitor may launch a cheaper product before our release
3. The primary database server may fail during the sales campaign
4. The response time may exceed 3 seconds at peak load

and the following responses:

A. Do nothing and accept the consequences
B. Keep a standby server ready to take over
C. Perform load testing
D. Design tests with boundary value analysis

Which of the following BEST matches the risks with the responses?

a) 1C, 2A, 3B, 4D

b) 1D, 2B, 3A, 4C

c) 1D, 2A, 3C, 4B

d) 1D, 2A, 3B, 4C

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: d**

- Vì sao đúng (5.2.4):
  - 1 sai ở đúng ngưỡng → BVA, mitigation bằng test technique phù hợp (D);
  - 2 hành động của đối thủ không test được → acceptance (A);
  - 3 server có thể hỏng → giữ sẵn server dự phòng, contingency plan (B);
  - 4 response time lúc tải cao → load testing, mitigation bằng test type phù hợp (C).
- a) sai: load test không phát hiện sai ở một ngưỡng giá trị; BVA không đo response time.
- b) sai: không thể "giữ server dự phòng" cho hành động của đối thủ; và bỏ mặc risk server hỏng ngày khuyến mãi là không hợp lý khi đã có phương án dự phòng.
- c) sai: load test không ngăn server hỏng; server dự phòng không làm response time đạt yêu cầu.
- Mẹo: ghép những cặp chắc nhất trước (ngưỡng → BVA, tải → load test), thường chỉ còn một phương án.

</details>

## 5.3 Test Monitoring, Test Control and Test Completion

### FL-5.3.1 (K1) Recall metrics used for testing — Metrics dùng trong test

**Lý thuyết** (theo syllabus mục 5.3 và 5.3.1)

- Test monitoring thu thập thông tin về việc test để đánh giá tiến độ và đo mức đạt exit criteria (ví dụ coverage của product risk, requirement, acceptance criteria).
- Test control dùng thông tin đó để đưa ra control directive và hành động khắc phục; ví dụ: xếp lại ưu tiên khi một risk thành issue, đánh giá lại entry / exit criteria do rework, chỉnh lịch khi môi trường giao trễ, thêm nguồn lực.
- Test completion thu thập dữ liệu từ hoạt động test đã xong để tổng kết kinh nghiệm, testware; diễn ra ở mốc như xong test level, xong iteration, xong (hoặc hủy) dự án, release, xong bản bảo trì.
- Metrics dùng để thể hiện tiến độ so với lịch và ngân sách, chất lượng hiện tại của test object, hiệu quả hoạt động test.
- Các nhóm metrics thường gặp:

| Nhóm | Ví dụ |
|---|---|
| Project progress | task completion, resource usage, test effort |
| Test progress | tiến độ viết test case, tiến độ chuẩn bị môi trường, số test chạy / chưa chạy, pass / fail, thời gian chạy |
| Product quality | availability, response time, mean time to failure |
| Defect | số và priority của defect tìm / sửa, defect density, defect detection percentage |
| Risk | residual risk level |
| Coverage | requirements coverage, code coverage |
| Cost | chi phí test, organizational cost of quality |

**Giải thích và ví dụ**

- Báo cáo ngày: 180/220 test đã chạy (test progress), 12 defect mở trong đó 2 critical (defect), 95 % requirement đã có test (coverage), response time trung bình 1,2 giây (product quality) (số liệu tự đặt).

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Dashboard tự động từ tool test management và CI: số test pass / fail theo build, defect theo severity.

**Thực tế hay gặp**

- Đo nhiều metric dễ lấy (số test case) mà ít metric có ý nghĩa (residual risk, coverage requirement).

**Lưu ý khi thi**

- Mean time to failure, availability, response time → product quality, không phải defect metric.
- Defect detection percentage, defect density → defect metrics.
- Requirements coverage → coverage metric.
- Monitoring = thu thập, đo; control = hành động, chỉ đạo.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: B câu 35, A câu bổ sung A25 (chọn 2); dạng hay gặp: chọn metric thuộc nhóm product quality, hoặc chọn 2 metric phản ánh mức chất lượng của test object (theo đáp án A25: số defect tìm thấy trong system test và defect density được tính); từ khóa: "product quality metric", "metrics", "quality level of the test object".

**Câu 25** (FL-5.3.1, K1)

Which of the following is a product quality metric?

a) Number of test cases executed per day

b) Defect detection percentage

c) Mean time to failure

d) Percentage of requirements covered by test cases

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: c**

- Vì sao đúng: syllabus 5.3.1 liệt kê availability, response time, mean time to failure là product quality metrics.
- a) sai: số test chạy mỗi ngày là test progress metric.
- b) sai: defect detection percentage là defect metric.
- d) sai: requirements coverage là coverage metric.
- Mẹo: product quality metric mô tả chính sản phẩm khi chạy (bao lâu hỏng, phản hồi nhanh không, sẵn sàng không), không mô tả hoạt động test.

</details>

**Câu 26** (FL-5.3.1, K1)

Which of the following is a defect metric?

a) Defect density

b) Availability

c) Task completion rate

d) Residual risk level

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: a**

- Vì sao đúng: defect density (số defect chia kích thước work product) là defect metric (5.3.1).
- b) sai: availability là product quality metric.
- c) sai: task completion là project progress metric.
- d) sai: residual risk level là risk metric.
- Mẹo: chữ "defect" trong tên metric gần như luôn là defect metric; còn "mean time to failure" có chữ "failure" nhưng là product quality.

</details>

### FL-5.3.2 (K2) Summarize the purposes, content, and audiences for test reports — Mục đích, nội dung, người nhận của test report

**Lý thuyết** (theo syllabus mục 5.3.2)

- Test reporting tóm tắt và truyền đạt thông tin test trong và sau khi test.
- Test progress report: hỗ trợ test control đang diễn ra; phải đủ thông tin để chỉnh lịch, nguồn lực, test plan khi lệch kế hoạch; thường làm định kỳ (ngày, tuần).
- Nội dung test progress report:
  - giai đoạn test;
  - tiến độ (nhanh hay chậm so với lịch) và các sai lệch đáng chú ý;
  - trở ngại cho việc test và cách xoay xở (workaround);
  - test metrics;
  - risk mới và risk thay đổi trong giai đoạn;
  - kế hoạch test cho giai đoạn tới.
- Test completion report: làm ở test completion, khi xong dự án, test level hoặc test type và lý tưởng là đã đạt exit criteria; dùng test progress report và dữ liệu khác.
- Nội dung test completion report:
  - test summary;
  - đánh giá việc test và chất lượng sản phẩm so với test plan ban đầu (test objective, exit criteria);
  - sai lệch so với test plan (lịch, thời lượng, effort);
  - trở ngại và workaround;
  - test metrics từ các progress report;
  - risk chưa giảm, defect chưa sửa;
  - bài học kinh nghiệm.
- Người nhận khác nhau cần thông tin khác nhau, ảnh hưởng mức hình thức và tần suất: báo cáo trong team thường xuyên và không hình thức; test completion report theo mẫu và chỉ một lần.
- ISO/IEC/IEEE 29119-3 có mẫu cho test progress report (gọi là test status report) và test completion report.

**Giải thích và ví dụ**

| | Test progress report | Test completion report |
|---|---|---|
| Khi nào | định kỳ trong lúc test | một lần, khi xong |
| Mục đích | hỗ trợ test control | tổng kết, cung cấp thông tin cho lần test sau |
| Đặc trưng | kế hoạch cho giai đoạn tới | bài học kinh nghiệm, risk chưa giảm, defect chưa sửa |
| Hình thức | thường không hình thức (trong team) | theo mẫu |

- PO cần biết "còn risk gì, release được chưa"; dev lead cần branch coverage và defect theo module.

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Progress: tin nhắn ngắn hằng ngày trong kênh team + dashboard; completion: trang wiki theo mẫu khi đóng release.

**Thực tế hay gặp**

- Một báo cáo đầy số liệu kỹ thuật gửi cho tất cả, quản lý không đọc vì không thấy câu trả lời "đi được chưa".

**Lưu ý khi thi**

- "Testing planned for the next period" → progress report.
- "Lessons learned", "unmitigated risks, defects not fixed" → completion report.
- Test completion dùng progress report làm đầu vào.
- Chi tiết từng defect (bước tái hiện) không thuộc test report.
- Business representative ít quan tâm metric kỹ thuật như branch coverage.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: C câu 36, D câu 36, A câu bổ sung A26; dạng hay gặp: hoạt động nào dùng test progress report nhiều nhất (test control), chọn ý KHÔNG phải mục đích của test report (ý sai: chi tiết từng defect, bước tái hiện), thông tin nào ít hữu ích nhất cho business representative (metric code coverage); từ khóa: "test progress report", "test completion report", "audience", "LEAST useful".

**Câu 27** (FL-5.3.2, K2)

Which of the following information is typically included in a test completion report, but NOT in a test progress report?

a) Impediments to testing and their workarounds

b) Lessons learned

c) Test metrics

d) Testing planned for the next reporting period

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: b**

- Vì sao đúng: lessons learned là nội dung của test completion report, tổng kết sau khi xong (5.3.2).
- a) sai: trở ngại và workaround có trong cả hai loại báo cáo.
- c) sai: test metrics có trong cả hai; completion report còn dùng metrics từ các progress report.
- d) sai: kế hoạch cho giai đoạn tới là nội dung của progress report, ngược với yêu cầu đề.
- Mẹo: progress report nhìn tới trước (giai đoạn tới, risk mới); completion report nhìn lại (bài học, risk chưa giảm, defect chưa sửa, sai lệch so với plan).

</details>

**Câu 28** (FL-5.3.2, K2)

Which of the following is the MAIN purpose of a test progress report?

a) To support the ongoing test control by providing enough information to adjust the schedule, resources or test plan

b) To give developers the steps needed to reproduce each failure

c) To summarize lessons learned once the project has been closed

d) To define the test approach, including test levels and test techniques

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: a**

- Vì sao đúng: test progress report hỗ trợ test control đang diễn ra, phải đủ thông tin để chỉnh lịch, nguồn lực hoặc test plan khi lệch kế hoạch (5.3.2).
- b) sai: bước tái hiện từng failure là việc của defect report (giải thích đề mẫu D câu 36 dùng đúng bẫy này).
- c) sai: tổng kết bài học sau khi đóng dự án là test completion report.
- d) sai: test approach nằm trong test plan (5.1.1).
- Mẹo: "progress" ↔ "control"; đề hỏi hoạt động nào dùng progress report nhiều nhất thì chọn test control.

</details>

### FL-5.3.3 (K2) Exemplify how to communicate the status of testing — Truyền đạt tình trạng test

**Lý thuyết** (theo syllabus mục 5.3.3)

- Cách truyền đạt tốt nhất tùy mối quan tâm quản lý test, test strategy của tổ chức, quy định pháp lý, hoặc do chính team tự tổ chức (self-organizing) quyết định.
- Các lựa chọn:
  - nói trực tiếp với thành viên team và stakeholder;
  - dashboard: CI/CD dashboard, task board, burn-down chart;
  - kênh điện tử: email, chat;
  - tài liệu online;
  - test report chính thức.
- Có thể dùng một hoặc nhiều cách.
- Team phân tán (khác vị trí, lệch múi giờ) thường hợp với cách giao tiếp hình thức hơn, vì khó gặp trực tiếp.
- Stakeholder khác nhau quan tâm thông tin khác nhau, nên điều chỉnh nội dung theo người nhận.

**Giải thích và ví dụ**

- Team cùng văn phòng: daily stand-up nói miệng + task board.
- Team ở Việt Nam, khách ở Đức: dashboard CI/CD cho khách xem bất cứ lúc nào + email tổng kết hằng tuần.
- Theo dõi việc còn lại trong sprint: burn-down chart.

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Kênh chat riêng cho kết quả pipeline, bot đăng trạng thái mỗi lần chạy regression.

**Thực tế hay gặp**

- Báo cáo bằng lời trong cuộc gọi, không ghi lại, người vắng mặt không nắm được tình trạng.

**Lưu ý khi thi**

- Team phân tán, lệch múi giờ → face-to-face kém khả thi nhất; dashboard, email, tài liệu online hợp hơn.
- "Work completed / remaining in iteration" → burn-down chart.
- Không có một cách "tốt nhất" cho mọi trường hợp; đáp án tuyệt đối hóa thường sai.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 36, B câu 36; dạng hay gặp: work product nào cho thấy việc đã xong và còn lại trong iteration (burn-down chart), hoặc team và khách ở hai châu lục, dùng CI/CD, hỏi cách KÉM hiệu quả nhất để báo tiến độ; từ khóa: "communicate test progress", "LEAST effective", "distributed".

**Câu 29** (FL-5.3.3, K2)

A self-organizing team of six people works in the same room. The team wants the status of testing to be visible continuously during each iteration, with minimal overhead.

Which of the following ways of communicating the test status is MOST suitable?

a) A formal test status report following the ISO/IEC/IEEE 29119-3 template, sent once a month

b) A task board combined with verbal updates in the daily meeting

c) A test completion report produced only at the end of each iteration

d) Defect reports sent by e-mail to all team members

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: b**

- Vì sao đúng: syllabus 5.3.3 nêu các lựa chọn như nói trực tiếp với thành viên team và dashboard (task board, burn-down chart); team cùng chỗ, tự tổ chức, muốn liên tục và gọn nhẹ thì hai cách này hợp nhất.
- a) sai: báo cáo hình thức hằng tháng vừa nặng vừa không "liên tục".
- c) sai: completion report chỉ có ở cuối, không cho thấy tình trạng trong iteration.
- d) sai: defect report mô tả từng anomaly, không phải tình trạng test tổng thể.
- Mẹo: chọn cách truyền đạt theo bối cảnh (cùng chỗ hay phân tán, mức quy định, nhu cầu người nhận); team cùng chỗ → trực tiếp + board.

</details>

**Câu 30** (FL-5.3.3, K2)

Which of the following statements about communicating the status of testing is TRUE?

a) A formal test report is always the most effective way to communicate test status

b) Dashboards should be avoided, because stakeholders cannot ask questions about them

c) The same content should be sent to all stakeholders, so that everybody has the same information

d) Teams distributed across locations and time zones may need more formal communication, because face-to-face communication is not always possible

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: d**

- Vì sao đúng: syllabus 5.3.3 nói team phân tán (khác vị trí, lệch múi giờ) thường cần cách giao tiếp hình thức hơn, vì không phải lúc nào cũng gặp trực tiếp được.
- a) sai: không có một cách luôn tốt nhất; tùy mối quan tâm của quản lý, test strategy, quy định pháp lý hoặc quyết định của team.
- b) sai: dashboard (CI/CD dashboard, task board, burn-down chart) là một lựa chọn syllabus nêu.
- c) sai: stakeholder khác nhau quan tâm thông tin khác nhau, nên điều chỉnh nội dung theo người nhận.
- Mẹo: đáp án có "always", "should be avoided", "the same for all" thường sai ở LO này.

</details>

## 5.4 Configuration Management

### FL-5.4.1 (K2) Summarize how configuration management supports testing — Configuration management hỗ trợ test thế nào

**Lý thuyết** (theo syllabus mục 5.4)

- Trong test, configuration management (CM) giúp xác định, kiểm soát, theo dõi các work product (test plan, test strategy, test condition, test case, test script, test result, test log, test report) như configuration item.
- Với configuration item phức tạp (ví dụ test environment), CM ghi lại các thành phần, quan hệ giữa chúng và phiên bản.
- Configuration item được duyệt để test thì trở thành baseline, chỉ thay đổi qua quy trình change control chính thức.
- CM lưu các item đã đổi khi tạo baseline mới; có thể quay về baseline cũ để tái hiện kết quả test trước đó.
- CM đảm bảo:
  - mọi configuration item, kể cả test item, được định danh duy nhất, quản lý phiên bản, theo dõi thay đổi, liên kết với item khác để giữ traceability;
  - mọi tài liệu và phần mềm được tham chiếu rõ ràng, không mơ hồ trong testware.
- CI, continuous delivery, continuous deployment thường nằm trong pipeline DevOps tự động, có CM tự động.

**Giải thích và ví dụ**

- Test script `checkout.spec.ts` sửa theo requirement mới → commit phiên bản mới trong Git: CM.
- Khách báo lỗi trên bản 2.3.1 → lấy đúng tag 2.3.1 (code, cấu hình, thư viện) để tái hiện: CM.
- Môi trường test "staging-v5" ghi lại phiên bản database, OS, các service phụ thuộc.

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Code, test script, cấu hình môi trường (Docker, IaC) đều nằm trong Git; build có tag phiên bản; báo cáo test ghi rõ build số mấy.

**Thực tế hay gặp**

- Bug không tái hiện được vì không ai biết tester đã test trên build nào, dữ liệu nào.
- Test data sửa tay trên môi trường chung, không có phiên bản, kết quả test hôm qua và hôm nay không so được.

**Lưu ý khi thi**

- Từ khóa "version", "identify", "track changes", "baseline", "revert / reproduce" → CM.
- Status của defect là defect management, không phải CM.
- Traceability management, maintenance testing, requirements engineering là phương án nhiễu hay gặp.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 37, B câu 37, C câu 37, D câu 37; dạng hay gặp: cập nhật test script và tạo phiên bản mới là quy trình nào, ví dụ đúng nhất về CM hỗ trợ test (từ phiên bản môi trường truy ra phiên bản library, stub, driver), chọn ý KHÔNG phải CM (ý đó là defect có status), dựng lại bản release từ số phiên bản; từ khóa: "version", "baseline", "uniquely identified", "reassemble the release".

**Câu 31** (FL-5.4.1, K2)

A tester needs to re-run exactly the same test suite that was executed against release 5.2 one year ago, on the same versions of the application, the test data and the stubs, in order to compare the results with a new release.

Which of the following makes this possible?

a) Defect management

b) Test monitoring

c) Traceability between the test basis and the test cases

d) Configuration management

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: d**

- Vì sao đúng: CM định danh duy nhất, quản lý phiên bản mọi configuration item (test script, test data, môi trường, stub) và cho phép quay về baseline cũ để tái hiện kết quả test trước đó (5.4).
- a) sai: defect management xử lý anomaly từ lúc phát hiện tới lúc đóng; không lưu phiên bản testware.
- b) sai: test monitoring thu thập thông tin để đánh giá tiến độ; không dựng lại phiên bản cũ.
- c) sai: traceability cho biết test nào phủ requirement nào; nó được CM giữ, nhưng tự nó không cho lấy lại đúng phiên bản các item.
- Mẹo: "exactly the same version", "revert", "reproduce an earlier result" → configuration management.

</details>

**Câu 32** (FL-5.4.1, K2)

Which of the following is NOT an example of how configuration management supports testing?

a) Each test script is uniquely identified and kept under version control

b) The record of the test environment lists the versions of the operating system, the database and the stubs

c) The status of a defect changes from "open" to "awaiting confirmation testing"

d) Test cases approved for testing become a baseline that can only be changed through formal change control

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: c**

- Vì sao đúng (tức là không phải CM): thay đổi status của defect là việc của defect management (5.5), không phải configuration management.
- a) là CM: mọi configuration item được định danh duy nhất, quản lý phiên bản, theo dõi thay đổi.
- b) là CM: với item phức tạp như test environment, CM ghi lại thành phần, quan hệ và phiên bản.
- d) là CM: item đã duyệt thành baseline, chỉ đổi qua change control chính thức.
- Mẹo: "status" là từ khóa của defect management; "version, baseline, change control, identify" là từ khóa của CM.

</details>

## 5.5 Defect Management

### FL-5.5.1 (K3) Prepare a defect report — Viết defect report

Vòng đời defect report. Các status lấy từ danh sách ví dụ của syllabus 5.5; các mũi tên chuyển trạng thái là diễn giải (syllabus chỉ nêu workflow log → phân tích, phân loại → quyết định sửa hoặc giữ nguyên → đóng, không vẽ sơ đồ; tool thực tế đặt tên và luồng khác nhau).

```mermaid
stateDiagram-v2
    state "Waiting to be fixed" as Waiting
    state "Awaiting confirmation testing" as Awaiting
    state "Re-opened" as Reopened
    [*] --> Open : tester log anomaly
    Open --> Rejected : không phải defect
    Open --> Duplicate : trùng report khác
    Open --> Deferred : hoãn sửa
    Open --> Waiting : quyết định sửa
    Deferred --> Waiting : tới lúc sửa
    Waiting --> Awaiting : developer đã sửa
    Awaiting --> Closed : confirmation test pass
    Awaiting --> Reopened : confirmation test fail
    Reopened --> Waiting : sửa lại
    Rejected --> [*]
    Duplicate --> [*]
    Closed --> [*]
```

Checklist 11 trường của defect report từ dynamic testing (5.5), nhóm theo công dụng:

| Nhóm | Trường |
|---|---|
| Định danh | unique identifier; title; ngày, tổ chức, tác giả và vai trò |
| Giúp tái hiện | test object và test environment; context (test case, activity, phase, technique, test data); mô tả failure (bước, log, dump, screenshot, recording); expected và actual result |
| Giúp quản lý | severity; priority; status; references |

**Lý thuyết** (theo syllabus mục 5.5)

- Cần quy trình defect management vì tìm defect là một test objective chính.
- Anomaly được báo có thể là defect thật hoặc thứ khác (false-positive, change request); điều này được làm rõ trong quá trình xử lý.
- Tối thiểu gồm workflow xử lý từng anomaly từ lúc phát hiện tới lúc đóng, và quy tắc phân loại: log → phân tích và phân loại → quyết định (sửa hoặc giữ nguyên) → đóng.
- Mọi stakeholder liên quan phải theo quy trình; defect từ static testing (nhất là static analysis) nên xử lý tương tự.
- Mục tiêu của defect report:
  - cho người xử lý đủ thông tin để giải quyết;
  - là phương tiện theo dõi chất lượng work product;
  - cho ý tưởng cải tiến quy trình phát triển và test.
- Nội dung điển hình của defect report từ dynamic testing:
  - unique identifier;
  - title tóm tắt anomaly;
  - ngày quan sát, tổ chức phát hành, tác giả và vai trò;
  - định danh test object và test environment;
  - context: test case đang chạy, activity, phase SDLC, technique, checklist, test data;
  - mô tả failure để tái hiện và giải quyết: các bước test, test log, database dump, screenshot, recording;
  - expected result và actual result;
  - severity (mức ảnh hưởng tới stakeholder hoặc requirement);
  - priority để sửa;
  - status (open, deferred, duplicate, waiting to be fixed, awaiting confirmation testing, re-opened, closed, rejected);
  - references (ví dụ tới test case).
- Một số trường tool điền tự động (identifier, date, author, status ban đầu); ISO/IEC/IEEE 29119-3 gọi defect report là incident report.

**Giải thích và ví dụ** (tình huống tự đặt)

Tình huống: tester chạy test case TC-210 trên app thư viện, nhập ngày trả sách 29/02/2028 (năm nhuận) thì app báo "ngày không hợp lệ" và không cho gia hạn.

Bước 1, gom thông tin theo checklist 11 trường của syllabus, rồi viết:

| Trường | Nội dung |
|---|---|
| ID | LIB-482 (tool tự sinh) |
| Title | Gia hạn sách báo "ngày không hợp lệ" khi chọn ngày 29/02 năm nhuận |
| Ngày, tác giả, vai trò | 2028-02-10, tester A, system tester |
| Test object, environment | Library Web v3.4.1 build 512; staging-02; Chrome 131 / Windows 11 |
| Context | system test, TC-210, BVA cho trường ngày trả, test data: user `reader07`, sách mã B-1001 |
| Các bước tái hiện | 1) đăng nhập `reader07`; 2) mở "Sách đang mượn" → B-1001; 3) bấm "Gia hạn"; 4) chọn ngày 29/02/2028; 5) bấm "Xác nhận". Đính kèm screenshot, log console |
| Expected result | gia hạn thành công, ngày trả mới 29/02/2028 |
| Actual result | thông báo "ngày không hợp lệ", ngày trả không đổi |
| Severity | medium: chỉ ảnh hưởng một ngày mỗi 4 năm, có cách chọn ngày khác |
| Priority | low hoặc theo PO quyết định |
| Status | open |
| References | TC-210, REQ-ren-03 |

Bước 2, tự kiểm lại trước khi gửi:

- Người khác đọc có tái hiện được không (đủ bước, đủ test data, đủ môi trường và phiên bản)?
- Title có nói rõ triệu chứng và điều kiện, không chung chung kiểu "lỗi gia hạn"?
- Mô tả có tách expected và actual?
- Có thử thu hẹp điều kiện (ngày 28/02, 01/03 có lỗi không) để mô tả đúng pattern của failure?
- Có tránh đổ lỗi, chỉ mô tả sự kiện?

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Dùng template trong Jira / GitHub Issues có sẵn các trường: môi trường, build, bước, expected / actual, đính kèm.
- Đính kèm video ngắn hoặc trace (ví dụ Playwright trace) thay cho mô tả dài.
- Thu hẹp điều kiện tái hiện trước khi báo: lỗi xảy ra với mọi user hay một loại user, mọi trình duyệt hay một trình duyệt.

**Thực tế hay gặp**

- Thiếu phiên bản build và môi trường, dev không tái hiện được, report bị đóng "cannot reproduce".
- Title mơ hồ, một report gộp nhiều lỗi khác nhau.
- Nhầm severity với priority: lỗi chính tả trên logo trang chủ có severity thấp nhưng priority cao.

**Lưu ý khi thi**

- Dạng "thiếu gì": đi lần lượt checklist trường của syllabus, gạch những trường đã có; trường còn lại và giúp tái hiện nhất là đáp án.
- Test environment và test object (tên + phiên bản) là thông tin hay bị bỏ trống trong đề.
- Severity = mức ảnh hưởng; priority = độ gấp phải sửa. Hai trường độc lập.
- Thông tin giúp *tái hiện* (bước, dữ liệu, môi trường) quan trọng hơn thông tin quản lý (priority, status) khi đề hỏi về tái hiện.
- Nhiều artefact quá (dump mọi bước) không phải "tốt hơn": defect report cần đủ và dễ đọc.
- Mô tả failure tốt nêu pattern cụ thể (ví dụ "bỏ mất phần tử trùng"), không nói chung chung "không sắp xếp được".

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 38, B câu 38, C câu 38, D câu 38; dạng hay gặp: defect report bị trả về vì không tái hiện được, hỏi thông tin quan trọng nào bị thiếu (A, C: test environment và test item / browser, thiết bị, phiên bản), từ log test chọn mô tả failure tốt nhất (B: nêu đúng pattern chung, không chung chung, không đổ cho test case), thêm thông tin gì giúp tái hiện nhanh nhất (D: dữ liệu cụ thể; nhiễu: dump bộ nhớ mỗi bước, điền priority); từ khóa: "MISSING", "MOST important information", "reproduce", "BEST description of the failure".

**Câu 33** (FL-5.5.1, K3)

You receive the following defect report back from the developers with the comment "cannot reproduce":

| Field | Content |
|---|---|
| ID | HR-1207 |
| Title | Half-day leave request rejected with "Duration must be a whole number" |
| Date, author | 2026-11-03, system tester |
| Context | System testing, test case TC-HR-88, user emp_042 |
| Steps | 1. Log in as emp_042; 2. Open "New leave request"; 3. Enter start date 2026-11-10 (morning), duration 0.5 day; 4. Click "Submit" |
| Expected result | The request is saved with the status "Pending" |
| Actual result | The error "Duration must be a whole number" is shown and the request is not saved |
| Severity / Priority | Major / High |
| References | TC-HR-88, REQ-LV-12 |

Which critical information is MISSING from this defect report?

a) Identification of the test object (version) and of the test environment

b) Expected result and actual result

c) Severity and priority

d) References to the test case and the requirement

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: a**

- Vì sao đúng: đi lần lượt checklist 5.5: identifier, title, ngày / tác giả, context, các bước, expected / actual, severity, priority, references đều có; thiếu "identification of the test object and test environment" (build nào, môi trường nào, trình duyệt nào). Developer thử trên build hoặc môi trường khác nên không tái hiện được.
- b) sai: expected và actual đều đã có.
- c) sai: severity và priority đã có, và chúng không giúp tái hiện.
- d) sai: references đã có.
- Mẹo: với dạng "MISSING", gạch từng trường đã có trong bảng; trường còn lại thường là test object / test environment.

</details>

**Câu 34** (FL-5.5.1, K3)

The requirement REQ-SH-04 states: "Orders with a value of 50.00 or more are shipped free of charge; otherwise the shipping fee is 5.00."

The log of a test run (build: checkout 3.1.7, environment: staging-2, test set: TS-SHIP) is shown below:

| Test case | Order value | Expected fee | Actual fee | Result |
|---|---|---|---|---|
| TC1 | 49.99 | 5.00 | 5.00 | passed |
| TC2 | 50.00 | 0.00 | 5.00 | failed |
| TC3 | 50.01 | 0.00 | 0.00 | passed |
| TC4 | 75.00 | 0.00 | 0.00 | passed |
| TC5 | 0.01 | 5.00 | 5.00 | passed |

Which of the following provides the BEST description of the failure for the defect report?

a) The shipping fee calculation is wrong. Reference: TC2.

b) TC2 has an incorrect expected result and should be corrected, because 50.00 is not above the threshold.

c) The system charges a shipping fee for all order values. Reference: TC1, TC2, TC5.

d) Free shipping is not applied when the order value is exactly 50.00; values below and above the threshold are handled correctly. Reference: TC2, REQ-SH-04.

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: d**

- Vì sao đúng: mô tả failure phải giúp tái hiện và giải quyết (5.5): nêu đúng điều kiện (đúng giá trị biên 50.00), cho thấy phạm vi (dưới và trên biên đều đúng) và có reference tới test case, requirement.
- a) sai: quá chung chung, developer không biết sai ở giá trị nào.
- b) sai: requirement ghi "50.00 or more" nên expected 0.00 của TC2 là đúng; đổ lỗi cho test case là sai sự thật.
- c) sai: TC1 và TC5 *phải* tính phí (dưới 50.00) và đã pass; TC3, TC4 cho thấy hệ thống có miễn phí ship.
- Mẹo: so các test fail với các test pass gần nó để tìm pattern; đây chính là lỗi kiểu BVA (dùng "> 50.00" thay vì ">= 50.00", diễn giải về nguyên nhân có thể).

</details>

**Câu 35** (FL-5.5.1, K3)

During system testing of build 4.8.1 of an HR portal, you observe the following: when an employee submits a leave request for half a day (duration 0.5), the error "Duration must be a whole number" is shown and the request is not saved. Leave requests for full days are accepted.

Which of the following is the BEST title for the defect report?

a) Leave request does not work

b) Developer forgot to handle decimals in the duration field – fix urgently

c) Half-day (0.5) leave request rejected with "Duration must be a whole number"

d) Error message in HR portal

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: c**

- Vì sao đúng: title là "short summary of the anomaly" (5.5); title tốt nêu triệu chứng và điều kiện xảy ra để người đọc hiểu ngay, phân biệt được với report khác.
- a) sai: quá chung chung và không đúng (yêu cầu nghỉ cả ngày vẫn hoạt động).
- b) sai: đoán nguyên nhân và đổ lỗi cho người; priority không đặt trong title.
- d) sai: không nói lỗi gì, ở chức năng nào, điều kiện nào.
- Mẹo: title tốt trả lời "cái gì sai, khi nào"; không đoán nguyên nhân, không chứa cảm xúc hay mệnh lệnh.

</details>
