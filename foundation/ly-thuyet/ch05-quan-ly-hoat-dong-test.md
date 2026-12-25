# Chương 5. Managing the Test Activities

Lý thuyết chương 5 của syllabus CTFL v4.0.1: lập kế hoạch test, ước lượng, sắp thứ tự test case, quản lý risk, giám sát và báo cáo, configuration management, defect report.

- **Chứng chỉ**: CTFL v4.0.1
- **Chương**: 5
- **LO**: FL-5.1.1 → FL-5.5.1 (16 LO: K1 4 · K2 9 · K3 3)
- **Loại**: lý thuyết
- **Thời gian**: 335 phút (thời lượng học tối thiểu theo syllabus)
- **Số câu trong đề**: 9 (K1 1 · K2 5 · K3 3) theo Exam Structure Tables v1.21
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

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Team Agile thường giữ test plan gọn trên wiki (1–3 trang) và cập nhật theo release, không viết tài liệu dày.
> - Phần đáng viết kỹ nhất thường là scope, risk, test approach và entry / exit criteria.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Test plan copy từ dự án cũ, không ai đọc, không cập nhật khi phạm vi đổi.
> - Nhồi danh sách test case vào test plan, plan dài mà không trả lời được "test cái gì, tới mức nào".

**Lưu ý khi thi**

- Test plan chứa *yêu cầu* về test data và môi trường, không chứa test data cụ thể của từng test case.
- Mức coverage, test level, technique, entry / exit criteria đều nằm trong test approach.
- Test plan có thể lệch khỏi test strategy, miễn là giải thích lý do.
- Mẫu tài liệu (documentation templates), mẫu báo cáo thuộc phần communication.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: C câu 30, A câu bổ sung A19; dạng hay gặp: chọn ý KHÔNG phải mục đích của test plan (ý sai: định nghĩa sẵn test data và expected result cho từng test, thứ thuộc test case), hoặc cho một đoạn trích test plan rồi hỏi nó thuộc phần nào; từ khóa: "purpose of a test plan", "NOT a purpose", "which part of the test plan".

**Câu 1** · K2 · FL-5.1.1

Which of the following is a purpose of a test plan?<br>
*Điều nào sau đây là một mục đích của test plan?*

a) Specifying the concrete input values and expected results of each test case<br>
*Đặc tả các giá trị input cụ thể và kết quả mong đợi của từng test case*

b) Demonstrating that testing will adhere to the existing test strategy, or explaining why it will deviate from it<br>
*Chứng minh rằng việc test sẽ tuân theo test strategy hiện có, hoặc giải thích vì sao sẽ lệch khỏi nó*

c) Recording the steps needed to reproduce each failure found during testing<br>
*Ghi lại các bước cần để tái hiện từng failure tìm thấy trong lúc test*

d) Defining the organization-wide test policy for all future projects<br>
*Định nghĩa test policy toàn tổ chức cho mọi dự án sau này*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-5.1.1

b) is correct: one purpose of a test plan is to demonstrate that testing will adhere to the existing test policy and test strategy, or to explain why it will deviate (5.1.1).<br>
*b) đúng: một mục đích của test plan là chứng minh việc test tuân theo test policy và test strategy hiện có, hoặc giải thích vì sao lệch (5.1.1).*

a) is wrong: concrete inputs and expected results are the content of test cases; the test plan only states *requirements* for test data.<br>
*a) sai: input cụ thể và expected result là nội dung của test case; test plan chỉ nêu **yêu cầu** về test data.*

c) is wrong: the steps to reproduce a failure belong to the defect report (5.5).<br>
*c) sai: bước tái hiện failure thuộc defect report (5.5).*

d) is wrong: the test policy is at organization level; the test plan follows it, it does not define it.<br>
*d) sai: test policy ở cấp tổ chức; test plan tuân theo nó chứ không định nghĩa nó.*

Tip: a test plan answers "what is tested, how, by whom, when, at what cost"; details of individual tests or defects do not belong in the plan.<br>
*Mẹo: test plan trả lời "test cái gì, bằng cách nào, ai, khi nào, tốn bao nhiêu"; chi tiết từng test hay từng defect đều không thuộc plan.*

Nguồn: CTFL v4.0.1, mục 5.1.1
</details>

**Câu 2** · K2 · FL-5.1.1

The following extract comes from a test plan:<br>
*Đoạn trích sau lấy từ một test plan:*

"Component tests shall use boundary value analysis for all amount fields and achieve at least 90% branch coverage. System integration testing with the payment provider will be performed by an independent test team."<br>
*"Component test phải dùng boundary value analysis cho mọi trường số tiền và đạt ít nhất 90% branch coverage. System integration testing với nhà cung cấp dịch vụ thanh toán sẽ do một nhóm test độc lập thực hiện."*

In which part of the test plan does this extract BEST belong?<br>
*Đoạn trích này thuộc phần nào của test plan là ĐÚNG NHẤT?*

a) Context of testing<br>
*Bối cảnh kiểm thử (context of testing)*

b) Communication<br>
*Giao tiếp (communication)*

c) Risk register<br>
*Risk register*

d) Test approach<br>
*Cách tiếp cận test (test approach)*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-5.1.1

d) is correct: test levels, test techniques, the coverage level (a form of exit criteria) and independence of testing all belong to the test approach (5.1.1).<br>
*d) đúng: test level, test technique, mức coverage (một dạng exit criteria) và independence of testing đều thuộc test approach (5.1.1).*

a) is wrong: the context of testing covers test scope, test objectives and test basis; the extract says nothing about scope or objectives.<br>
*a) sai: context of testing gồm test scope, test objective, test basis; đoạn trích không nói phạm vi hay mục tiêu.*

b) is wrong: communication covers the forms and frequency of communication and documentation templates.<br>
*b) sai: communication là hình thức, tần suất giao tiếp và mẫu tài liệu.*

c) is wrong: the risk register lists product risks and project risks; the extract describes how to test, not a list of risks.<br>
*c) sai: risk register liệt kê product risk và project risk; đoạn trích là cách test, không phải danh sách risk.*

Tip: technique, coverage, test level, entry / exit criteria, independence → test approach.<br>
*Mẹo: thấy technique, coverage, test level, entry / exit criteria, independence → test approach.*

Nguồn: CTFL v4.0.1, mục 5.1.1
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

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Tester tham gia planning poker cùng dev, nêu effort test để story point phản ánh cả công test.
> - Mỗi story có subtask test riêng trên board.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Tester không được mời vào planning, story vào sprint mà không ai ước lượng công test, cuối sprint dồn test.

**Lưu ý khi thi**

- Ưu tiên user story do Product Owner / business quyết định, không phải tester.
- Tester lo cả functional và non-functional.
- Đáp án có "guarantee", "ensure 100 %" thường sai: test không đảm bảo chất lượng tuyệt đối.
- Release planning: viết story, acceptance criteria, risk mức dự án, test approach cho release. Iteration planning: risk chi tiết của story, testability, chia task, ước lượng task.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 30; dạng hay gặp: chọn cách tester tạo giá trị trong iteration / release planning (đáp án đề A: tham gia phân tích risk chi tiết của user story); nhiễu: tester quyết định priority của story, chỉ lo functional, "đảm bảo" chất lượng release; từ khóa: "add value", "iteration and release planning".

**Câu 3** · K1 · FL-5.1.2

Which of the following is a way in which a tester adds value to release planning?<br>
*Điều nào sau đây là một cách tester tạo thêm giá trị cho release planning?*

a) Participating in writing testable user stories and acceptance criteria<br>
*Tham gia viết các user story và acceptance criteria test được (testable)*

b) Deciding the business priority of the user stories in the product backlog<br>
*Quyết định độ ưu tiên nghiệp vụ của các user story trong product backlog*

c) Guaranteeing that the release will be free of critical defects<br>
*Bảo đảm rằng bản phát hành sẽ không có defect nghiêm trọng nào*

d) Splitting user stories into development tasks for the developers<br>
*Chia user story thành các task phát triển cho developer*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K1 · FL-5.1.2

a) is correct: in release planning, testers take part in writing testable user stories and acceptance criteria (5.1.2).<br>
*a) đúng: trong release planning, tester tham gia viết user story và acceptance criteria test được (5.1.2).*

b) is wrong: the priority of user stories is decided by the Product Owner / the business.<br>
*b) sai: priority của user story do Product Owner / business quyết định.*

c) is wrong: testing does not "guarantee" a product free of defects (principle 1 in chapter 1).<br>
*c) sai: test không "guarantee" sản phẩm không có defect (nguyên tắc 1 ở chương 1).*

d) is wrong: splitting stories into tasks happens in iteration planning, and testers focus on the testing tasks.<br>
*d) sai: chia story thành task diễn ra ở iteration planning, và tester tập trung vào task test.*

Tip: eliminate right away options with "guarantee / ensure 100 %" and options that give the tester the Product Owner's authority.<br>
*Mẹo: loại ngay phương án "guarantee / ensure 100 %" và phương án giao cho tester quyền của Product Owner.*

Nguồn: CTFL v4.0.1, mục 5.1.2
</details>

**Câu 4** · K1 · FL-5.1.2

During iteration planning, which of the following activities is MOST typical for a tester?<br>
*Trong iteration planning, hoạt động nào sau đây là ĐIỂN HÌNH NHẤT của tester?*

a) Defining and updating the product backlog for the whole release<br>
*Định nghĩa và cập nhật product backlog cho toàn bộ bản phát hành*

b) Determining the testability of user stories and estimating the effort for the testing tasks<br>
*Xác định testability của các user story và ước lượng effort cho các task test*

c) Approving the release date together with the customer<br>
*Cùng khách hàng phê duyệt ngày phát hành*

d) Clarifying only the functional aspects of the test object, leaving non-functional aspects to the developers<br>
*Chỉ làm rõ các khía cạnh functional của test object, để các khía cạnh non-functional cho developer*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K1 · FL-5.1.2

b) is correct: in iteration planning, testers determine the testability of user stories, break stories into tasks (especially testing tasks) and estimate the effort for all testing tasks (5.1.2).<br>
*b) đúng: ở iteration planning, tester xác định testability của user story, chia story thành task (nhất là task test), ước lượng effort cho mọi task test (5.1.2).*

a) is wrong: defining and updating the product backlog belongs to release planning, not to the tester's work in iteration planning.<br>
*a) sai: định nghĩa và cập nhật product backlog thuộc release planning, không phải việc của tester ở iteration planning.*

c) is wrong: it is not a tester role in the syllabus.<br>
*c) sai: không phải vai trò tester trong syllabus.*

d) is wrong: testers clarify both functional and non-functional aspects.<br>
*d) sai: tester làm rõ cả khía cạnh functional và non-functional.*

Tip: "iteration" → story / task level (testability, tasks, estimates); "release" → backlog level, acceptance criteria, risks, test approach.<br>
*Mẹo: "iteration" → mức story / task (testability, task, estimate); "release" → mức backlog, acceptance criteria, risk, test approach.*

Nguồn: CTFL v4.0.1, mục 5.1.2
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

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Definition of Ready / Done viết trên wiki team, kiểm tra ở refinement và sprint review.
> - Quality gate trong CI là exit criteria tự động: test pass, coverage đạt ngưỡng, không có cảnh báo static analysis mức cao.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Nhận build chưa qua smoke test vào system test, mất một ngày mới phát hiện build hỏng.
> - Exit criteria bị nới lỏng sát ngày release mà không ai ghi lại risk được chấp nhận.

**Lưu ý khi thi**

- Hỏi "điều kiện để bắt đầu" → entry; "để tuyên bố xong" → exit. Đọc kỹ đề hỏi cho activity nào.
- Sẵn sàng (availability) của môi trường, dữ liệu, người, test basis → entry.
- Coverage, defect density, số defect còn mở, "regression đã automate" → exit.
- "Hết thời gian / ngân sách" là exit criterion hợp lệ (khi stakeholder chấp nhận risk); "ngân sách được duyệt" lại là entry.
- DoR = entry, DoD = exit.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 31 (chọn 2), B câu 30, D câu 30 (chọn 2); dạng hay gặp: chọn 2 exit criteria lẫn với ý mang tính entry (môi trường sẵn sàng, đăng nhập được vào test object), chọn entry criterion cho một bước trong pipeline DevOps, một đáp án đúng có thể là "hết ngân sách"; từ khóa: "exit criteria", "entry criterion", "Select TWO".

**Câu 5** · K2 · FL-5.1.3

Which TWO of the following are typical EXIT criteria for system testing?<br>
*HAI điều nào sau đây là EXIT criteria điển hình cho system testing?*

a) The test environment is ready and the test data has been loaded<br>
*Môi trường test đã sẵn sàng và test data đã được nạp*

b) All smoke tests on the new build have passed<br>
*Mọi smoke test trên build mới đều đã pass*

c) No critical defects remain unresolved<br>
*Không còn defect nghiêm trọng (critical) nào chưa được xử lý*

d) Testable requirements are available<br>
*Đã có các requirement test được*

e) The planned budget has been spent and the stakeholders have accepted the remaining risk<br>
*Ngân sách dự kiến đã dùng hết và các stakeholder đã chấp nhận rủi ro còn lại*

Select TWO options.<br>
*Chọn HAI đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c, e** · K2 · FL-5.1.3

c) and e) are correct (5.1.3):<br>
*c) và e) đúng (5.1.3):*

c) the number of unresolved defects is a measure of thoroughness, which belongs to exit criteria.<br>
*c) số defect chưa xử lý là thước đo độ kỹ (thoroughness), thuộc exit criteria.*

e) running out of time or budget is a valid exit criterion if the stakeholders have reviewed and accepted the risk.<br>
*e) hết thời gian hoặc ngân sách là exit criterion hợp lệ nếu stakeholder đã xem xét và chấp nhận risk.*

a) is wrong: availability of resources (environment, test data) → entry.<br>
*a) sai: nguồn lực (môi trường, test data) sẵn sàng → entry.*

b) is wrong: passed smoke tests describe the initial quality of the test object → entry, even though it sounds like a "test result".<br>
*b) sai: smoke test pass là chất lượng ban đầu của test object → entry, dù nghe như "kết quả test".*

d) is wrong: availability of testware / test basis → entry.<br>
*d) sai: testware / test basis sẵn sàng → entry.*

Tip: ask again "is this needed to *start*, or to *declare done*?"; smoke tests are always at the start.<br>
*Mẹo: hỏi lại "điều này cần có để **bắt đầu** hay để **tuyên bố xong**?"; smoke test luôn ở đầu.*

Nguồn: CTFL v4.0.1, mục 5.1.3
</details>

**Câu 6** · K2 · FL-5.1.3

An Agile team uses both a Definition of Ready and a Definition of Done for its user stories.<br>
*Một Agile team dùng cả Definition of Ready và Definition of Done cho các user story.*

Which of the following items BEST fits the Definition of Ready?<br>
*Mục nào sau đây phù hợp NHẤT với Definition of Ready?*

a) All regression tests for the user story have been automated<br>
*Mọi regression test của user story đều đã được tự động hóa*

b) The statement coverage of the new code is at least 80%<br>
*Statement coverage của code mới đạt ít nhất 80%*

c) The user story has testable acceptance criteria<br>
*User story có các acceptance criteria test được*

d) All defects found in the user story have been reported<br>
*Mọi defect tìm thấy trong user story đều đã được báo cáo*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-5.1.3

c) is correct: the Definition of Ready is the entry criteria for a user story; available testware such as a user story with testable acceptance criteria is a typical entry criterion (5.1.3).<br>
*c) đúng: Definition of Ready là entry criteria cho user story; testware sẵn sàng như user story có acceptance criteria test được là entry criterion điển hình (5.1.3).*

a) is wrong: "all regression tests automated" is a completion (yes / no) criterion of exit → Definition of Done.<br>
*a) sai: "mọi regression test đã automate" là tiêu chí có / không của exit → Definition of Done.*

b) is wrong: the coverage level is a thoroughness measure → exit → Definition of Done.<br>
*b) sai: mức coverage là thước đo độ kỹ → exit → Definition of Done.*

d) is wrong: "all defects reported" is an exit criterion → Definition of Done.<br>
*d) sai: "mọi defect đã report" là exit criterion → Definition of Done.*

Tip: DoR = entry = ready to start; DoD = exit = enough to call it done.<br>
*Mẹo: DoR = entry = sẵn sàng để bắt đầu; DoD = exit = đủ để gọi là xong.*

Nguồn: CTFL v4.0.1, mục 5.1.3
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

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Team Scrum hay dùng Planning Poker với story point, cộng thêm dữ liệu velocity (một dạng extrapolation).
> - Three-point hợp cho việc lạ, nhiều bất định, ví dụ lần đầu test tích hợp với đối tác.
> - Luôn ghi kèm giả định (môi trường sẵn sàng ngày nào, bao nhiêu người) cạnh con số ước lượng.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Ước lượng một con số duy nhất cho việc lớn, rồi bị coi như cam kết.
> - Quên công test lại (retest) và regression sau khi sửa defect.

**Lưu ý khi thi**

- Thuộc công thức: E = (a + 4m + b) / 6 và SD = (b − a) / 6. Hệ số 4 nhân với m (most likely), không phải với a hay b.
- Đề có thể cho các giá trị không theo thứ tự a, m, b: gán đúng theo nghĩa lạc quan / khả năng nhất / bi quan.
- Ratios và extrapolation là metrics-based; Wideband Delphi, Planning Poker, three-point là expert-based.
- Ratios lấy từ dự án *trước*; extrapolation lấy từ dữ liệu *của dự án hiện tại*.
- Tính xong kiểm tra đơn vị (person-hours / person-days / tiền) và "cho 1 hay cho tất cả".

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 32 (three-point, tính E), D câu 31 (three-point cho 1 test case rồi nhân lên), B câu 31 (ratios từ bảng 4 dự án, lấy trung bình dev và test), C câu 31 (extrapolation có trọng số, đọc effort thực tế từ biểu đồ), A câu bổ sung A20 (Planning Poker sau 3 vòng); dạng hay gặp: bài tính có 4 đáp án số, nhiễu là kết quả của các lỗi hay mắc (quên nhân, lấy trung bình thường, dùng số ước lượng thay số thực tế); từ khóa: "three-point", "most optimistic / most likely / most pessimistic", "ratio", "extrapolation", "final estimate".

**Câu 7** · K3 · FL-5.1.4

A test manager uses three-point estimation for the test execution of a new interface. For ONE test cycle, the experts gave the following estimates:<br>
*Một test manager dùng three-point estimation cho việc thực thi test một interface mới. Cho MỘT chu kỳ test, các chuyên gia đưa ra ước lượng sau:*

- Most optimistic: 8 person-hours<br>
  *Lạc quan nhất: 8 person-hour*

- Most pessimistic: 32 person-hours<br>
  *Bi quan nhất: 32 person-hour*

- Most likely: 11 person-hours<br>
  *Khả năng cao nhất: 11 person-hour*

Two identical test cycles are planned.<br>
*Hai chu kỳ test giống hệt nhau được lên kế hoạch.*

What is the final estimate of the test effort for BOTH test cycles?<br>
*Ước lượng cuối cùng cho test effort của CẢ HAI chu kỳ test là bao nhiêu?*

a) 14 person-hours<br>
*14 person-hour*

b) 28 person-hours<br>
*28 person-hour*

c) 34 person-hours<br>
*34 person-hour*

d) 25 person-hours<br>
*25 person-hour*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · FL-5.1.4

b) is correct (5.1.4):<br>
*b) đúng (5.1.4):*

assign by meaning: a = 8, m = 11, b = 32 (the question deliberately lists the pessimistic value before the most likely one);<br>
*gán đúng nghĩa: a = 8, m = 11, b = 32 (đề cố tình ghi bi quan trước khả năng nhất);*

E for 1 cycle = (8 + 4 × 11 + 32) / 6 = (8 + 44 + 32) / 6 = 84 / 6 = 14 person-hours;<br>
*E cho 1 chu kỳ = (8 + 4 × 11 + 32) / 6 = (8 + 44 + 32) / 6 = 84 / 6 = 14 person-hours;*

2 cycles = 14 × 2 = 28 person-hours (SD per cycle = (32 − 8) / 6 = 4).<br>
*2 chu kỳ = 14 × 2 = 28 person-hours (SD mỗi chu kỳ = (32 − 8) / 6 = 4).*

a) is wrong: 14 is E for 1 cycle; it forgets to multiply by 2.<br>
*a) sai: 14 là E cho 1 chu kỳ, quên nhân 2.*

c) is wrong: 34 is the plain average (8 + 11 + 32) / 3 = 17, times 2; three-point estimation uses a weighted average.<br>
*c) sai: 34 là trung bình cộng thường (8 + 11 + 32) / 3 = 17, nhân 2; three-point dùng trung bình có trọng số.*

d) is wrong: 25 is the result of applying the factor 4 to the optimistic value instead of the most likely one: (4 × 8 + 11 + 32) / 6 = 12.5, times 2.<br>
*d) sai: 25 là kết quả khi nhân 4 vào số lạc quan thay vì most likely: (4 × 8 + 11 + 32) / 6 = 12,5, nhân 2.*

Tip: write a, m, b down by *meaning*, not in the order the question lists them; after calculating, reread whether the question asks "for ONE" or "for BOTH / ALL".<br>
*Mẹo: viết a, m, b ra giấy theo **nghĩa**, không theo thứ tự đề ghi; tính xong đọc lại câu hỏi "for ONE" hay "for BOTH / ALL".*

Nguồn: CTFL v4.0.1, mục 5.1.4
</details>

**Câu 8** · K3 · FL-5.1.4

You want to estimate the test effort for a new project using estimation based on ratios. You calculate the test-to-development effort ratio from the AVERAGED development effort and the AVERAGED test effort of three similar historical projects:<br>
*Bạn muốn ước lượng test effort cho một dự án mới bằng estimation based on ratios. Bạn tính tỉ lệ effort test trên effort phát triển từ effort phát triển TRUNG BÌNH và effort test TRUNG BÌNH của ba dự án tương tự trước đây:*

| Project | Development effort (person-days) | Test effort (person-days) |
|---|---|---|
| P1 | 800 | 200 |
| P2 | 1,000 | 400 |
| P3 | 1,200 | 360 |

The development effort for the new project is estimated at 1,500 person-days.<br>
*Effort phát triển của dự án mới được ước lượng là 1,500 person-day.*

What is your estimate of the test effort for the new project?<br>
*Ước lượng của bạn cho test effort của dự án mới là bao nhiêu?*

a) 450 person-days<br>
*450 person-day*

b) 475 person-days<br>
*475 person-day*

c) 480 person-days<br>
*480 person-day*

d) 4,688 person-days<br>
*4,688 person-day*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · FL-5.1.4

c) is correct (5.1.4):<br>
*c) đúng (5.1.4):*

average development effort = (800 + 1 000 + 1 200) / 3 = 3 000 / 3 = 1 000;<br>
*trung bình dev = (800 + 1 000 + 1 200) / 3 = 3 000 / 3 = 1 000;*

average test effort = (200 + 400 + 360) / 3 = 960 / 3 = 320;<br>
*trung bình test = (200 + 400 + 360) / 3 = 960 / 3 = 320;*

test / development ratio = 320 / 1 000 = 0.32;<br>
*tỉ lệ test / dev = 320 / 1 000 = 0,32;*

test effort of the new project = 0.32 × 1 500 = 480 person-days.<br>
*test effort dự án mới = 0,32 × 1 500 = 480 person-days.*

a) is wrong: 450 uses the ratio of P3 alone (360 / 1 200 = 0.3), not the averaged data.<br>
*a) sai: 450 dùng tỉ lệ của riêng P3 (360 / 1 200 = 0,3), không dùng dữ liệu trung bình.*

b) is wrong: 475 is the average of the 3 individual ratios (0.25; 0.4; 0.3 → about 0.317) times 1 500; the question asks for the ratio from the *averaged* efforts, and the two methods give different numbers.<br>
*b) sai: 475 là trung bình của 3 tỉ lệ riêng (0,25; 0,4; 0,3 → khoảng 0,317) nhân 1 500; đề yêu cầu tỉ lệ từ effort **trung bình**, hai cách cho số khác nhau.*

d) is wrong: 4 688 inverts the ratio (1 500 / 0.32); test effort cannot be 3 times the development effort when the historical data is only about 1/3.<br>
*d) sai: 4 688 là lấy ngược tỉ lệ (1 500 / 0,32); test effort không thể gấp 3 lần dev effort trong khi dữ liệu cũ chỉ khoảng 1/3.*

Tip: always check the "reasonable size": if historically test ≈ 1/3 of development, the result must be ≈ 1/3 of 1 500.<br>
*Mẹo: luôn kiểm "độ lớn hợp lý": dữ liệu cũ test ≈ 1/3 dev thì kết quả phải ≈ 1/3 của 1 500.*

Nguồn: CTFL v4.0.1, mục 5.1.4
</details>

**Câu 9** · K3 · FL-5.1.4

From iteration 4 onwards, a team estimates the test effort of the next iteration with the following extrapolation model, where E(n) is the estimated effort and A(n) is the ACTUAL effort of iteration n:<br>
*Từ iteration 4 trở đi, một nhóm ước lượng test effort của iteration tiếp theo bằng mô hình ngoại suy (extrapolation) sau, trong đó E(n) là effort ước lượng và A(n) là effort THỰC TẾ của iteration n:*

E(n) = (3 × A(n−1) + 2 × A(n−2) + A(n−3)) / 6<br>
*E(n) = (3 × A(n−1) + 2 × A(n−2) + A(n−3)) / 6*

The estimates for iterations 1 to 3 were made by expert judgement. The data so far (in person-days):<br>
*Ước lượng cho iteration 1 tới 3 được làm bằng expert judgement. Dữ liệu tới nay (tính bằng person-day):*

| Iteration | Estimated E(n) | Actual A(n) |
|---|---|---|
| 1 | 20 | 24 |
| 2 | 22 | 18 |
| 3 | 21 | 27 |
| 4 | 23.5 | 21 |

What is the estimated test effort for iteration 5?<br>
*Test effort ước lượng cho iteration 5 là bao nhiêu?*

a) 22.0 person-days<br>
*22.0 person-day*

b) 21.5 person-days<br>
*21.5 person-day*

c) 22.4 person-days<br>
*22.4 person-day*

d) 22.5 person-days<br>
*22.5 person-day*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K3 · FL-5.1.4

d) is correct (extrapolation, 5.1.4):<br>
*d) đúng (extrapolation, 5.1.4):*

A(4) = 21, A(3) = 27, A(2) = 18;<br>
*A(4) = 21, A(3) = 27, A(2) = 18;*

E(5) = (3 × 21 + 2 × 27 + 18) / 6 = (63 + 54 + 18) / 6 = 135 / 6 = 22.5 person-days.<br>
*E(5) = (3 × 21 + 2 × 27 + 18) / 6 = (63 + 54 + 18) / 6 = 135 / 6 = 22,5 person-days.*

cross-check of the model with row 4: E(4) = (3 × 27 + 2 × 18 + 24) / 6 = 141 / 6 = 23.5, matching the table.<br>
*kiểm chéo mô hình với dòng 4: E(4) = (3 × 27 + 2 × 18 + 24) / 6 = 141 / 6 = 23,5, khớp bảng.*

a) is wrong: 22.0 is the plain average of the 3 latest actual values (21 + 27 + 18) / 3; that is the model of the syllabus example, not the model given in the question.<br>
*a) sai: 22,0 là trung bình thường của 3 số thực tế gần nhất (21 + 27 + 18) / 3; đó là mô hình của ví dụ syllabus, không phải mô hình đề cho.*

b) is wrong: 21.5 reverses the weights (3 × A(2) + 2 × A(3) + A(4)) / 6 = 129 / 6; the largest weight belongs to the *most recent* iteration.<br>
*b) sai: 21,5 là đặt trọng số ngược (3 × A(2) + 2 × A(3) + A(4)) / 6 = 129 / 6; trọng số lớn nhất thuộc iteration **gần nhất**.*

c) is wrong: about 22.4 uses the *estimated* column E instead of the *actual* column A: (3 × 23.5 + 2 × 21 + 22) / 6 = 134.5 / 6.<br>
*c) sai: khoảng 22,4 là dùng cột **ước lượng** E thay vì cột **thực tế** A: (3 × 23,5 + 2 × 21 + 22) / 6 = 134,5 / 6.*

Tip: circle the "Actual" column before calculating; if the question gives a row with E(n), use it to test the model.<br>
*Mẹo: khoanh cột "Actual" trước khi tính; dùng dòng có sẵn E(n) để thử lại mô hình nếu đề cho.*

Nguồn: CTFL v4.0.1, mục 5.1.4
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

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Bộ regression tự động chia tag: smoke chạy trước ở mỗi commit, test risk cao chạy tiếp, phần còn lại chạy ban đêm.
> - Khi thời gian ít, chạy theo risk-based: luồng tiền, đăng nhập, dữ liệu cá nhân trước.
> - Test automation tốt nên giảm phụ thuộc giữa test (mỗi test tự chuẩn bị dữ liệu), để sắp thứ tự linh hoạt hơn.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Test E2E phụ thuộc nhau, một test đầu chuỗi fail kéo theo cả chuỗi fail, khó biết lỗi thật nằm đâu.
> - Môi trường đối tác chỉ mở vài giờ mỗi ngày, test tích hợp phải dời lịch theo khung đó.

**Lưu ý khi thi**

- Vẽ nhanh chuỗi phụ thuộc trên giấy nháp trước khi xếp.
- Nhiệm vụ: chạy test priority cao *sớm nhất có thể*, nhưng không vi phạm dependency.
- Kiểm tra quy ước priority của đề: "số nhỏ = priority cao" hay ngược lại.
- Additional coverage: mỗi bước chỉ đếm phần *chưa phủ*, không đếm tổng.
- Đề hỏi một vị trí cụ thể: xếp hết cả chuỗi rồi mới đọc vị trí, tránh dừng sớm sai.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 33 (bảng priority + dependency, hỏi test thứ ba), B câu 32 (7 test case luồng mua hàng, hỏi test thứ tư), C câu 32 (sơ đồ mũi tên phụ thuộc, hỏi test thứ sáu), D câu 32 (traceability matrix, additional coverage, hỏi test cuối); dạng hay gặp: xếp lịch chạy rồi hỏi một vị trí; từ khóa: "executed as the third / fourth / last", "dependency", "additional coverage".

**Câu 10** · K3 · FL-5.1.5

You are preparing the test execution schedule for an online banking application. The table shows the test cases, their priorities (1 = highest priority, 3 = lowest priority) and their logical dependencies. A test case can only be executed after the test case it depends on has been executed.<br>
*Bạn đang chuẩn bị test execution schedule cho một ứng dụng ngân hàng trực tuyến. Bảng cho biết các test case, độ ưu tiên (1 = ưu tiên cao nhất, 3 = ưu tiên thấp nhất) và các phụ thuộc logic. Một test case chỉ được thực thi sau khi test case mà nó phụ thuộc đã được thực thi.*

| Test case | Test condition | Priority | Depends on |
|---|---|---|---|
| TC1 | Log in | 3 | none |
| TC2 | Transfer money to a saved payee | 1 | TC4 |
| TC3 | View account balance | 2 | TC1 |
| TC4 | Add a new payee | 3 | TC1 |
| TC5 | Download account statement | 2 | TC3 |
| TC6 | Change password | 3 | TC1 |

Which test case should be executed THIRD?<br>
*Test case nào nên được thực thi THỨ BA?*

a) TC3<br>
*TC3*

b) TC5<br>
*TC5*

c) TC2<br>
*TC2*

d) TC4<br>
*TC4*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · FL-5.1.5

c) is correct (5.1.5: if a higher-priority test depends on a lower-priority test, the lower-priority test runs first):<br>
*c) đúng (5.1.5: test priority cao phụ thuộc test priority thấp hơn thì test priority thấp chạy trước):*

the highest-priority test is TC2 (1); dependency chain: TC2 needs TC4, TC4 needs TC1;<br>
*test priority cao nhất là TC2 (1); chuỗi phụ thuộc: TC2 cần TC4, TC4 cần TC1;*

to run TC2 as early as possible: TC1 → TC4 → TC2;<br>
*để TC2 chạy sớm nhất: TC1 → TC4 → TC2;*

the remaining priority 2 tests: TC3 (can already run), then TC5 (needs TC3); finally TC6 (priority 3);<br>
*còn lại priority 2: TC3 (đã chạy được), rồi TC5 (cần TC3); cuối cùng TC6 (priority 3);*

full schedule: TC1 → TC4 → TC2 → TC3 → TC5 → TC6; the third position is TC2.<br>
*lịch đầy đủ: TC1 → TC4 → TC2 → TC3 → TC5 → TC6; vị trí thứ ba là TC2.*

a) is wrong: TC3 is fourth; putting TC3 first favours a priority 2 test over a priority 1 test.<br>
*a) sai: TC3 đứng thứ tư; đặt TC3 lên trước là ưu tiên một test priority 2 hơn test priority 1.*

b) is wrong: TC5 is the result of the "greedy" approach (at each step picking the highest-priority test that can run right away: TC1, TC3, TC5…), which pushes TC2 back.<br>
*b) sai: TC5 là kết quả của cách "tham lam" (mỗi bước chọn test priority cao nhất trong các test chạy được ngay: TC1, TC3, TC5…), làm TC2 bị đẩy về sau.*

d) is wrong: TC4 is second, as the prerequisite of TC2.<br>
*d) sai: TC4 đứng thứ hai, là tiền đề của TC2.*

Tip: always start from the highest-priority test, trace back its dependency chain, and only then handle the rest.<br>
*Mẹo: luôn bắt đầu từ test priority cao nhất, lần ngược chuỗi phụ thuộc của nó, rồi mới xử lý phần còn lại.*

Nguồn: CTFL v4.0.1, mục 5.1.5
</details>

**Câu 11** · K3 · FL-5.1.5

The traceability matrix shows which requirements (R1 to R11) are covered by each test case. "X" means that the test case covers the requirement.<br>
*Ma trận traceability cho biết mỗi test case bao phủ những requirement nào (R1 tới R11). "X" nghĩa là test case bao phủ requirement đó.*

| | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | R9 | R10 | R11 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC1 | X | X | X | X | | | | X | | | |
| TC2 | | | | | X | | | X | | | X |
| TC3 | X | X | X | X | X | X | | | | | |
| TC4 | | | | | | X | X | | X | X | |

You prioritize the test cases using additional coverage prioritization and execute all four test cases.<br>
*Bạn ưu tiên các test case bằng additional coverage prioritization và thực thi cả bốn test case.*

Which test case should be executed THIRD?<br>
*Test case nào nên được thực thi THỨ BA?*

a) TC1<br>
*TC1*

b) TC2<br>
*TC2*

c) TC3<br>
*TC3*

d) TC4<br>
*TC4*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · FL-5.1.5

b) is correct (additional coverage prioritization, 5.1.5):<br>
*b) đúng (additional coverage prioritization, 5.1.5):*

step 1, the test with the highest coverage: TC3 (6 requirements: R1–R6); still uncovered: R7, R8, R9, R10, R11;<br>
*bước 1, test phủ nhiều nhất: TC3 (6 requirement: R1–R6); còn chưa phủ: R7, R8, R9, R10, R11;*

step 2, the *additional* part: TC1 adds R8 (1); TC2 adds R8, R11 (2); TC4 adds R7, R9, R10 (3) → choose TC4; still uncovered: R8, R11;<br>
*bước 2, phần **thêm**: TC1 thêm R8 (1); TC2 thêm R8, R11 (2); TC4 thêm R7, R9, R10 (3) → chọn TC4; còn chưa phủ: R8, R11;*

step 3: TC1 adds R8 (1); TC2 adds R8, R11 (2) → choose TC2;<br>
*bước 3: TC1 thêm R8 (1); TC2 thêm R8, R11 (2) → chọn TC2;*

step 4: TC1.<br>
*bước 4: TC1.*

order: TC3 → TC4 → TC2 → TC1; the third position is TC2.<br>
*thứ tự: TC3 → TC4 → TC2 → TC1; vị trí thứ ba là TC2.*

a) is wrong: TC1 has the second-highest total coverage (5) but adds very little, so it runs last.<br>
*a) sai: TC1 có tổng coverage lớn thứ hai (5) nhưng phần thêm rất ít, nên chạy cuối.*

c) is wrong: TC3 runs first.<br>
*c) sai: TC3 chạy đầu tiên.*

d) is wrong: TC4 is third if you order by *total* coverage (TC3 6, TC1 5, TC4 4, TC2 3); the question asks for *additional* coverage.<br>
*d) sai: TC4 là thứ ba nếu xếp theo coverage **tổng** (TC3 6, TC1 5, TC4 4, TC2 3); đề yêu cầu coverage **thêm**.*

Tip: after each step, cross out the columns already covered and count again; never reuse the initial totals.<br>
*Mẹo: sau mỗi bước, gạch các cột đã phủ rồi đếm lại; không bao giờ dùng lại tổng ban đầu.*

Nguồn: CTFL v4.0.1, mục 5.1.5
</details>

**Câu 12** · K3 · FL-5.1.5

The test cases for an insurance application are prioritized by risk-based prioritization. The table shows the risk level of the risk covered by each test case and the dependencies.<br>
*Các test case của một ứng dụng bảo hiểm được ưu tiên theo risk-based prioritization. Bảng cho biết mức rủi ro (risk level) của rủi ro mà mỗi test case bao phủ và các phụ thuộc.*

| Test case | Test condition | Risk level | Depends on |
|---|---|---|---|
| TC1 | Create a customer record | Low | none |
| TC2 | Calculate the premium for a quote | High | none |
| TC3 | Send a renewal reminder e-mail | Medium | none |
| TC4 | Issue a policy for an existing customer | High | TC1 |

Which of the following execution orders BEST follows risk-based prioritization while respecting the dependency?<br>
*Thứ tự thực thi nào sau đây tuân theo risk-based prioritization TỐT NHẤT mà vẫn tôn trọng phụ thuộc?*

a) TC2, TC4, TC1, TC3<br>
*TC2, TC4, TC1, TC3*

b) TC2, TC3, TC1, TC4<br>
*TC2, TC3, TC1, TC4*

c) TC2, TC1, TC4, TC3<br>
*TC2, TC1, TC4, TC3*

d) TC1, TC3, TC2, TC4<br>
*TC1, TC3, TC2, TC4*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · FL-5.1.5

c) is correct (5.1.5): tests covering the most important risks run first; TC2 (High) depends on nothing, so it runs immediately; TC4 (High) needs TC1, so TC1 (Low) must run right before TC4; TC3 (Medium) runs after both High tests.<br>
*c) đúng (5.1.5): test phủ risk quan trọng nhất chạy trước; TC2 (High) không phụ thuộc gì nên chạy ngay; TC4 (High) cần TC1, nên TC1 (Low) phải chạy ngay trước TC4; TC3 (Medium) chạy sau cả hai test High.*

a) is wrong: TC4 runs before TC1, which violates the dependency.<br>
*a) sai: TC4 chạy trước TC1, vi phạm dependency.*

b) is wrong: TC3 (Medium) runs before TC4 (High) without any dependency reason.<br>
*b) sai: TC3 (Medium) chạy trước TC4 (High) dù không có lý do phụ thuộc nào.*

d) is wrong: TC3 (Medium) runs before both High tests.<br>
*d) sai: TC3 (Medium) chạy trước cả hai test High.*

Tip: with sequence options, first eliminate the sequences that violate a dependency, then find the one that brings every high-priority test forward the earliest.<br>
*Mẹo: với phương án dạng chuỗi, loại trước các chuỗi vi phạm dependency, rồi tìm chuỗi đưa mọi test priority cao lên sớm nhất.*

Nguồn: CTFL v4.0.1, mục 5.1.5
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

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Dùng pyramid để quyết định test mới nên viết ở tầng nào: kiểm tra logic tính toán thì unit / API, kiểm tra luồng người dùng thì E2E.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - "Ice-cream cone": rất nhiều test UI, ít unit test, bộ test chậm và hay flaky.

**Lưu ý khi thi**

- Pyramid nói về granularity, isolation, tốc độ, số lượng test; không nói về priority hay coverage criteria.
- Tầng cao: granularity *thấp*, isolation *thấp*, chạy *lâu*, số lượng *ít*.
- Không có số tầng cố định.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: C câu 33, A câu bổ sung A21; dạng hay gặp: test pyramid cho thấy điều gì (đáp án gắn với granularity; nhiễu nói về priority, coverage criteria, dependency) hoặc chọn phát biểu đúng (nhiều test hơn ở tầng thấp); từ khóa: "granularity", "isolation", "execution time".

**Câu 13** · K1 · FL-5.1.6

Which of the following statements about the test pyramid is TRUE?<br>
*Phát biểu nào sau đây về test pyramid là ĐÚNG?*

a) Tests in the higher layers are more isolated and faster than tests in the lower layers<br>
*Test ở các tầng cao hơn được cô lập hơn và nhanh hơn test ở các tầng thấp hơn*

b) The test pyramid always consists of exactly three layers: unit, service and UI<br>
*Test pyramid luôn gồm đúng ba tầng: unit, service và UI*

c) Tests in the lower layers are small and fast, so usually many of them are needed to achieve reasonable coverage<br>
*Test ở các tầng thấp hơn nhỏ và nhanh, nên thường cần nhiều test để đạt coverage hợp lý*

d) The test pyramid defines the order in which the test cases must be prioritized<br>
*Test pyramid quy định thứ tự ưu tiên các test case*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K1 · FL-5.1.6

c) is correct: the bottom layer consists of small, isolated, fast tests that check a small piece of functionality, so many tests are needed for reasonable coverage (5.1.6).<br>
*c) đúng: tầng đáy gồm test nhỏ, cô lập, nhanh, kiểm phần chức năng nhỏ, nên cần nhiều test để đủ coverage (5.1.6).*

a) is wrong: it is reversed; higher layers have lower isolation and longer execution time.<br>
*a) sai: đảo ngược; tầng cao isolation thấp hơn và chạy lâu hơn.*

b) is wrong: the number and naming of the layers may differ; unit / service / UI is only Cohn's original model.<br>
*b) sai: số tầng và tên tầng có thể khác nhau; unit / service / UI chỉ là mô hình gốc của Cohn.*

d) is wrong: the pyramid is about granularity and the distribution of automation effort, not about the priority order of test cases (that is 5.1.5).<br>
*d) sai: pyramid nói về granularity và phân bổ effort automation, không nói về thứ tự ưu tiên test case (đó là 5.1.5).*

Tip: "always exactly" about the number of layers is wrong; the pyramid has nothing to do with priority.<br>
*Mẹo: "always exactly" về số tầng là sai; pyramid không liên quan priority.*

Nguồn: CTFL v4.0.1, mục 5.1.6
</details>

**Câu 14** · K1 · FL-5.1.6

According to the test pyramid model, which of the following characteristics is expected for end-to-end tests compared with unit tests?<br>
*Theo mô hình test pyramid, đặc điểm nào sau đây được kỳ vọng ở end-to-end test so với unit test?*

a) Higher granularity, higher isolation and shorter execution time<br>
*Granularity cao hơn, isolation cao hơn và thời gian thực thi ngắn hơn*

b) Lower granularity, higher isolation and longer execution time<br>
*Granularity thấp hơn, isolation cao hơn và thời gian thực thi dài hơn*

c) The same granularity, but a smaller piece of functionality is checked<br>
*Cùng granularity, nhưng kiểm một phần chức năng nhỏ hơn*

d) Lower granularity, lower isolation and longer execution time<br>
*Granularity thấp hơn, isolation thấp hơn và thời gian thực thi dài hơn*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K1 · FL-5.1.6

d) is correct: the higher the layer, the lower the granularity, the lower the isolation and the longer the execution time (5.1.6).<br>
*d) đúng: tầng càng cao thì granularity càng thấp, isolation càng thấp và thời gian chạy càng lâu (5.1.6).*

a) is wrong: those are the characteristics of unit tests compared with end-to-end tests.<br>
*a) sai: đó là đặc điểm của unit test so với end-to-end test.*

b) is wrong: it is only half right; end-to-end tests depend on many components, so their isolation is low, not high.<br>
*b) sai: trộn đúng một nửa; end-to-end phụ thuộc nhiều thành phần nên isolation thấp, không cao.*

c) is wrong: end-to-end tests check a *large* piece of functionality, and the different granularity between layers is the main idea of the model.<br>
*c) sai: end-to-end kiểm phần chức năng **lớn**, và granularity khác nhau giữa các tầng chính là ý chính của mô hình.*

Tip: remember "higher up means low – low – long" (low granularity, low isolation, long execution).<br>
*Mẹo: nhớ một câu "lên cao thì thấp – thấp – lâu" (granularity thấp, isolation thấp, chạy lâu).*

Nguồn: CTFL v4.0.1, mục 5.1.6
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

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Dùng quadrants như checklist khi lập test approach cho release: có thiếu Q3 (exploratory, usability) hay Q4 (performance, security) không.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Team chỉ có Q1 và Q2 tự động, bỏ quên hẳn Q4 tới khi hệ thống chậm trên production.

**Lưu ý khi thi**

- Usability là non-functional nhưng nằm ở Q3, không phải Q4.
- Smoke test nằm ở Q4 theo syllabus.
- Component integration test là Q1, còn API testing được liệt kê ở Q2.
- Quadrants không chia quy trình thành 4 phase hay 4 test level.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 34, B câu 33, C câu 34, D câu 33; dạng hay gặp: ghép 4 loại test với 4 quadrant, loại test nào thuộc một quadrant cho trước, quan hệ quadrants với test level / test type, quadrants có ích gì (giúp mọi stakeholder, kể cả người không chuyên kỹ thuật, hiểu test type); từ khóa: "technology facing", "business facing", "support the team", "critique the product".

**Câu 15** · K2 · FL-5.1.7

Which of the following tests belongs to quadrant Q4 (technology facing, critique the product)?<br>
*Test nào sau đây thuộc quadrant Q4 (technology facing, critique the product)?*

a) Usability testing with five representative users<br>
*Usability testing với năm người dùng đại diện*

b) A load test with 2,000 concurrent virtual users<br>
*Một load test với 2,000 virtual user đồng thời*

c) Component integration tests executed in the CI pipeline<br>
*Các component integration test chạy trong CI pipeline*

d) Tests of the examples written for the acceptance criteria of a user story<br>
*Test các example được viết cho acceptance criteria của một user story*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-5.1.7

b) is correct: a load test is a non-functional test (performance efficiency) and belongs to Q4 (5.1.7).<br>
*b) đúng: load test là non-functional test (performance efficiency), thuộc Q4 (5.1.7).*

a) is wrong: usability is non-functional, but the syllabus places it in Q3 (Q4 has "non-functional tests except usability tests").<br>
*a) sai: usability là non-functional nhưng syllabus xếp vào Q3 ("non-functional tests except usability tests" mới là Q4).*

c) is wrong: component integration tests belong to Q1.<br>
*c) sai: component integration test thuộc Q1.*

d) is wrong: examples and user story tests check acceptance criteria → Q2.<br>
*d) sai: example và user story test kiểm acceptance criteria → Q2.*

Tip: usability is the classic Q4 trap; remember "Q4 = smoke tests + non-functional tests except usability".<br>
*Mẹo: usability là bẫy kinh điển của Q4; nhớ "Q4 = smoke + non-functional trừ usability".*

Nguồn: CTFL v4.0.1, mục 5.1.7
</details>

**Câu 16** · K2 · FL-5.1.7

Consider the following tests:<br>
*Xét các test sau:*

1. Exploratory testing of the new shopping cart<br>
   *Exploratory testing giỏ hàng mới*

2. Component tests of the discount calculation function<br>
   *Component test cho hàm tính giảm giá*

3. API tests that check the acceptance criteria of a user story<br>
   *API test kiểm các acceptance criteria của một user story*

4. Smoke tests executed after each deployment<br>
   *Smoke test thực thi sau mỗi lần triển khai*

Which of the following BEST matches the tests with the testing quadrants?<br>
*Phương án nào sau đây ghép các test với testing quadrant ĐÚNG NHẤT?*

a) 1Q2, 2Q1, 3Q4, 4Q3<br>
*1Q2, 2Q1, 3Q4, 4Q3*

b) 1Q3, 2Q2, 3Q1, 4Q4<br>
*1Q3, 2Q2, 3Q1, 4Q4*

c) 1Q3, 2Q1, 3Q2, 4Q4<br>
*1Q3, 2Q1, 3Q2, 4Q4*

d) 1Q4, 2Q1, 3Q2, 4Q3<br>
*1Q4, 2Q1, 3Q2, 4Q3*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-5.1.7

c) is correct (5.1.7):<br>
*c) đúng (5.1.7):*

1 exploratory testing → Q3 (business facing, critique the product);<br>
*1 exploratory testing → Q3 (business facing, critique the product);*

2 component tests → Q1 (technology facing, support the team);<br>
*2 component test → Q1 (technology facing, support the team);*

3 API testing checking acceptance criteria → Q2 (business facing, support the team);<br>
*3 API testing kiểm acceptance criteria → Q2 (business facing, support the team);*

4 smoke tests → Q4 (technology facing, critique the product).<br>
*4 smoke test → Q4 (technology facing, critique the product).*

a) is wrong: exploratory testing is not in Q2; smoke tests are not in Q3.<br>
*a) sai: exploratory không ở Q2; smoke test không ở Q3.*

b) is wrong: component tests are in Q1, not Q2; the syllabus places API testing in Q2, not Q1.<br>
*b) sai: component test ở Q1, không ở Q2; API testing syllabus xếp ở Q2, không ở Q1.*

d) is wrong: exploratory testing is in Q3 and smoke tests in Q4; this option swaps the two "critique the product" quadrants.<br>
*d) sai: exploratory ở Q3, smoke test ở Q4; phương án đảo hai quadrant "critique the product".*

Tip: the two common traps are API testing (Q2, not Q1) and smoke tests (Q4).<br>
*Mẹo: hai bẫy hay gặp là API testing (Q2, không phải Q1) và smoke test (Q4).*

Nguồn: CTFL v4.0.1, mục 5.1.7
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

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Đa số team dùng thang định tính 1–3 hoặc 1–5 cho likelihood và impact, nhân lại để xếp hạng risk.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Chỉ nhìn impact ("mất tiền là nghiêm trọng") mà bỏ qua likelihood, test dàn trải vào những chỗ gần như không thể lỗi.

**Lưu ý khi thi**

- Likelihood và impact độc lập nhau: impact cao không kéo theo likelihood cao hay thấp.
- Likelihood nằm giữa 0 và 1, không bằng 0 và không bằng 1.
- Tính ngược: impact = level / likelihood; likelihood = level / impact.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: D câu 34, A câu bổ sung A22; dạng hay gặp: cho risk level (tiền) và likelihood (phần trăm) rồi tính ngược impact, hoặc biết impact rất cao thì suy ra được gì về likelihood (không suy ra được, hai yếu tố độc lập); từ khóa: "risk level", "risk likelihood", "risk impact".

**Câu 17** · K1 · FL-5.2.1

For the risk "interest on fixed-term deposits is calculated incorrectly", the risk level has been calculated as $12,000 and the risk impact has been estimated as $80,000.<br>
*Với rủi ro "lãi tiền gửi có kỳ hạn bị tính sai", risk level đã được tính là $12,000 và risk impact được ước lượng là $80,000.*

What is the risk likelihood?<br>
*Risk likelihood là bao nhiêu?*

a) 15%<br>
*15%*

b) 1.5%<br>
*1.5%*

c) 85%<br>
*85%*

d) 6.7%<br>
*6.7%*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K1 · FL-5.2.1

a) is correct: risk level = likelihood × impact, so likelihood = 12 000 / 80 000 = 0.15 = 15 % (5.2.1, 5.2.3).<br>
*a) đúng: risk level = likelihood × impact, nên likelihood = 12 000 / 80 000 = 0,15 = 15 % (5.2.1, 5.2.3).*

b) is wrong: it is off by one decimal place when converting 0.15 to a percentage.<br>
*b) sai: lệch một chữ số thập phân khi đổi 0,15 sang phần trăm.*

c) is wrong: 85 % is 1 − 0.15, that is, the probability that the risk does *not* occur.<br>
*c) sai: 85 % là 1 − 0,15, tức xác suất risk **không** xảy ra.*

d) is wrong: it inverts the division (80 000 / 12 000 ≈ 6.67) and reads it as a percentage.<br>
*d) sai: lấy ngược phép chia (80 000 / 12 000 ≈ 6,67) rồi đọc thành phần trăm.*

Tip: check by multiplying back: 0.15 × 80 000 = 12 000.<br>
*Mẹo: kiểm lại bằng phép nhân: 0,15 × 80 000 = 12 000.*

Nguồn: CTFL v4.0.1, mục 5.2.1
</details>

**Câu 18** · K1 · FL-5.2.1

A team uses the following risk matrix to determine risk levels:<br>
*Một nhóm dùng risk matrix sau để xác định risk level:*

| Likelihood / Impact | Low | Medium | High |
|---|---|---|---|
| High | Medium | High | High |
| Medium | Low | Medium | High |
| Low | Low | Low | Medium |

Four product risks were assessed:<br>
*Bốn product risk đã được đánh giá:*

- R1: likelihood High, impact Low<br>
  *R1: likelihood High, impact Low*

- R2: likelihood Low, impact High<br>
  *R2: likelihood Low, impact High*

- R3: likelihood Medium, impact High<br>
  *R3: likelihood Medium, impact High*

- R4: likelihood Low, impact Medium<br>
  *R4: likelihood Low, impact Medium*

Which of the following statements is TRUE?<br>
*Phát biểu nào sau đây là ĐÚNG?*

a) R1 has a higher risk level than R2, because its likelihood is higher<br>
*R1 có risk level cao hơn R2, vì likelihood của nó cao hơn*

b) R4 has the same risk level as R2, because both have a low likelihood<br>
*R4 có cùng risk level với R2, vì cả hai đều có likelihood thấp*

c) R2 has the highest risk level, because its impact is the highest<br>
*R2 có risk level cao nhất, vì impact của nó cao nhất*

d) R3 has the highest risk level<br>
*R3 có risk level cao nhất*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K1 · FL-5.2.1

d) is correct: reading the matrix: R1 = Medium, R2 = Medium, R3 = High, R4 = Low; only R3 is High (the risk level is determined by both likelihood and impact, 5.2.1).<br>
*d) đúng: tra ma trận: R1 = Medium, R2 = Medium, R3 = High, R4 = Low; chỉ R3 ở mức High (risk level tạo từ cả likelihood và impact, 5.2.1).*

a) is wrong: R1 and R2 are both Medium.<br>
*a) sai: R1 và R2 cùng mức Medium.*

b) is wrong: R4 = Low while R2 = Medium; the same likelihood does not mean the same risk level.<br>
*b) sai: R4 = Low còn R2 = Medium; cùng likelihood không có nghĩa cùng risk level.*

c) is wrong: R2 has High impact but Low likelihood, so it is only Medium; R3 also has High impact and a higher likelihood.<br>
*c) sai: R2 có impact High nhưng likelihood Low, nên chỉ Medium; R3 cũng có impact High và likelihood cao hơn.*

Tip: never rank risks by one factor only; always combine likelihood and impact.<br>
*Mẹo: không bao giờ xếp risk chỉ theo một yếu tố; luôn kết hợp likelihood và impact.*

Nguồn: CTFL v4.0.1, mục 5.2.1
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

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Giữ hai danh sách riêng trong risk register: project risk do PM theo dõi, product risk dẫn dắt test approach.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Gom mọi thứ vào một danh sách "risk" chung, test team không biết risk nào cần test.

**Lưu ý khi thi**

- Câu hỏi: "risk này ảnh hưởng *dự án* (lịch, tiền, người, phạm vi) hay *sản phẩm* (chất lượng khi người dùng dùng)?"
- "Poor architecture", "inefficient algorithms" nghe kỹ thuật nhưng là product risk.
- "Scope creep", "poor tool support" là project risk (nhóm technical issues).
- Stakeholder kỳ vọng sai, chuyển tester sang dự án khác → project risk.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: D câu 35 (chọn 2), A câu bổ sung A23; dạng hay gặp: chọn 2 product risk trong danh sách lẫn project risk (scope creep, cắt chi phí, tool hỗ trợ kém), hoặc chọn nhóm project risk lẫn product risk (bảo mật, response time, accessibility); từ khóa: "project risks", "product risks", "Select TWO".

**Câu 19** · K2 · FL-5.2.2

Which TWO of the following are product risks?<br>
*HAI điều nào sau đây là product risk?*

a) The vendor of the test environment may go bankrupt<br>
*Nhà cung cấp môi trường test có thể phá sản*

b) The search function may return results in more than 5 seconds under normal load<br>
*Chức năng tìm kiếm có thể trả kết quả sau hơn 5 giây khi tải bình thường*

c) New requirements keep being added while the deadline stays fixed<br>
*Requirement mới liên tục được thêm vào trong khi hạn chót giữ nguyên*

d) The premium may be calculated incorrectly for customers older than 65<br>
*Phí bảo hiểm có thể bị tính sai cho khách hàng trên 65 tuổi*

e) The testers may lack experience with the new test automation tool<br>
*Các tester có thể thiếu kinh nghiệm với công cụ test automation mới*

Select TWO options.<br>
*Chọn HAI đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b, d** · K2 · FL-5.2.2

b) and d) are correct (5.2.2): product risks are related to the quality characteristics of the product.<br>
*b) và d) đúng (5.2.2): product risk gắn với đặc tính chất lượng của sản phẩm.*

b) response time not met → product risk.<br>
*b) response time không đạt → product risk.*

d) incorrect calculation → product risk.<br>
*d) tính toán sai → product risk.*

a) is wrong: a supplier going bankrupt is a supplier issue → project risk.<br>
*a) sai: nhà cung cấp phá sản là vấn đề supplier → project risk.*

c) is wrong: scope creep is a technical issue of the project → project risk.<br>
*c) sai: scope creep là vấn đề kỹ thuật của dự án → project risk.*

e) is wrong: lack of skills is a people issue → project risk.<br>
*e) sai: thiếu kỹ năng là vấn đề con người → project risk.*

Tip: ask "if it happens, will the end user see it in the product?"; if yes → product risk; if only the team sees it (schedule, money, people) → project risk.<br>
*Mẹo: hỏi "nếu xảy ra, người dùng cuối có thấy nó trong sản phẩm không?"; thấy → product risk, chỉ team thấy (lịch, tiền, người) → project risk.*

Nguồn: CTFL v4.0.1, mục 5.2.2
</details>

**Câu 20** · K2 · FL-5.2.2

Which of the following is a project risk?<br>
*Điều nào sau đây là một project risk?*

a) The delivery of the third-party payment module may be delayed by three weeks<br>
*Việc bàn giao module thanh toán của bên thứ ba có thể bị trễ ba tuần*

b) Personal data may be exposed through an unprotected API<br>
*Dữ liệu cá nhân có thể bị lộ qua một API không được bảo vệ*

c) The chosen sorting algorithm may be too inefficient for large data sets<br>
*Thuật toán sắp xếp được chọn có thể quá kém hiệu quả với tập dữ liệu lớn*

d) The screen layout may be difficult to use for elderly users<br>
*Bố cục màn hình có thể khó dùng với người dùng lớn tuổi*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-5.2.2

a) is correct: a late delivery by a third party is a supplier issue that affects the project schedule → project risk (5.2.2).<br>
*a) đúng: bên thứ ba giao hàng trễ là vấn đề nhà cung cấp, ảnh hưởng lịch dự án → project risk (5.2.2).*

b) is wrong: a security vulnerability → product risk.<br>
*b) sai: lỗ hổng bảo mật → product risk.*

c) is wrong: an inefficient algorithm sounds like an internal technical matter, but the syllabus classifies it as a product risk.<br>
*c) sai: thuật toán kém hiệu quả nghe như chuyện kỹ thuật nội bộ nhưng syllabus xếp vào product risk.*

d) is wrong: poor user experience → product risk.<br>
*d) sai: trải nghiệm người dùng kém → product risk.*

Tip: "inefficient algorithm", "poor architecture" are traps; they are product risks because they affect product quality.<br>
*Mẹo: "inefficient algorithm", "poor architecture" là bẫy; chúng là product risk vì ảnh hưởng chất lượng sản phẩm.*

Nguồn: CTFL v4.0.1, mục 5.2.2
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

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Buổi risk workshop đầu release với PO, dev, tester; kết quả ghi vào test plan và gắn tag risk cho test case.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Mọi chức năng test với cùng một mức độ, hết thời gian khi chưa đụng tới phần risk cao.

**Lưu ý khi thi**

- "Influence thoroughness and scope" → đáp án nói về chọn scope, technique, coverage, độ kỹ (rigor), ưu tiên, effort.
- Đáp án về giám sát risk, báo cáo risk, giảm risk level là risk control / monitoring, không phải ảnh hưởng tới scope.
- Risk analysis = identification + assessment; risk control = mitigation + monitoring.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: C câu 35, A câu bổ sung A24; dạng hay gặp: chọn ví dụ cho thấy risk analysis ảnh hưởng độ kỹ và phạm vi test (ví dụ đúng của A24: risk hiệu năng cao nên quyết định test hiệu năng chi tiết sớm); nhiễu nói về risk monitoring, risk mitigation (thuộc risk control); từ khóa: "thoroughness", "scope of testing", "influence".

**Câu 21** · K2 · FL-5.2.3

Which of the following is an example of how the results of product risk analysis influence the thoroughness and the scope of testing?<br>
*Điều nào sau đây là ví dụ về cách kết quả product risk analysis ảnh hưởng tới độ kỹ (thoroughness) và phạm vi (scope) của testing?*

a) Every week, the risk owners check whether the mitigation actions are still effective<br>
*Hằng tuần, người phụ trách rủi ro (risk owner) kiểm tra xem các biện pháp giảm thiểu còn hiệu quả không*

b) The risk register is attached to the test completion report<br>
*Risk register được đính kèm vào test completion report*

c) The project manager buys insurance against an outage of the data center<br>
*Project manager mua bảo hiểm cho sự cố ngừng hoạt động của data center*

d) Because incorrect tax calculation was assessed as a high risk, decision table testing with full coverage is planned for the tax module, while the low-risk help pages only get a short exploratory session<br>
*Vì việc tính thuế sai được đánh giá là rủi ro cao, decision table testing với coverage đầy đủ được lên kế hoạch cho module thuế, còn các trang trợ giúp rủi ro thấp chỉ có một session exploratory ngắn*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-5.2.3

d) is correct: the results of risk analysis are used to choose the techniques, coverage level, scope and thoroughness of testing for each area (5.2.3).<br>
*d) đúng: kết quả risk analysis được dùng để chọn technique, mức coverage, phạm vi và độ kỹ của test cho từng vùng (5.2.3).*

a) is wrong: checking the effectiveness of mitigation actions is risk monitoring (risk control), not an influence on scope.<br>
*a) sai: kiểm hiệu quả của mitigation là risk monitoring (risk control), không phải ảnh hưởng tới scope.*

b) is wrong: attaching the risk register to a report is about reporting; it does not change the thoroughness or scope of testing.<br>
*b) sai: đính kèm risk register vào báo cáo là chuyện báo cáo, không thay đổi độ kỹ hay phạm vi test.*

c) is wrong: buying insurance is risk transfer (risk control), unrelated to testing.<br>
*c) sai: mua bảo hiểm là risk transfer (risk control), không liên quan test.*

Tip: the correct answer for this LO always contains a decision about *testing*: technique, coverage, test level, test type, effort, order.<br>
*Mẹo: đáp án đúng của LO này luôn có một quyết định về **test**: technique, coverage, test level, test type, effort, thứ tự.*

Nguồn: CTFL v4.0.1, mục 5.2.3
</details>

**Câu 22** · K2 · FL-5.2.3

Which of the following activities is part of product risk ANALYSIS rather than risk control?<br>
*Hoạt động nào sau đây thuộc product risk ANALYSIS chứ không thuộc risk control?*

a) Holding a workshop to identify risks, then estimating their likelihood and impact<br>
*Tổ chức một workshop để nhận diện rủi ro, rồi ước lượng likelihood và impact của chúng*

b) Executing boundary value tests to reduce the risk level of a pricing rule<br>
*Thực thi các boundary value test để giảm risk level của một quy tắc tính giá*

c) Monitoring whether the residual risk level decreases from one build to the next<br>
*Theo dõi xem residual risk level có giảm từ build này sang build sau không*

d) Accepting a low-level risk and documenting the decision<br>
*Chấp nhận một rủi ro mức thấp và ghi lại quyết định*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-5.2.3

a) is correct: product risk analysis = risk identification (workshops, brainstorming, interviews, cause-effect diagrams) + risk assessment (likelihood, impact, risk level) (5.2.3).<br>
*a) đúng: product risk analysis = risk identification (workshop, brainstorming, interview, cause-effect diagram) + risk assessment (likelihood, impact, risk level) (5.2.3).*

b) is wrong: performing tests to reduce the risk level is risk mitigation → risk control (5.2.4).<br>
*b) sai: thực hiện test để giảm risk level là risk mitigation → risk control (5.2.4).*

c) is wrong: tracking residual risk is risk monitoring → risk control.<br>
*c) sai: theo dõi residual risk là risk monitoring → risk control.*

d) is wrong: risk acceptance is one of the response options in risk control.<br>
*d) sai: risk acceptance là một lựa chọn phản ứng trong risk control.*

Tip: "identify, assess, likelihood, impact" → analysis; "reduce, monitor, accept, transfer" → control.<br>
*Mẹo: "identify, assess, likelihood, impact" → analysis; "reduce, monitor, accept, transfer" → control.*

Nguồn: CTFL v4.0.1, mục 5.2.3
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

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Ghi phản ứng cho từng risk trong risk register, kèm người chịu trách nhiệm theo dõi.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Mọi risk đều được "giải quyết" bằng thêm test, kể cả risk không test được (thiên tai, đối tác phá sản).

**Lưu ý khi thi**

- Hành động test cụ thể (test type, technique, review, independence) → mitigation.
- Chuyển hậu quả sang bên khác (bảo hiểm, hợp đồng) → transfer.
- Không làm gì, chấp nhận → acceptance.
- Kế hoạch dự phòng khi risk xảy ra → contingency plan.
- Biến động thị trường, sở thích khách hàng thường không test được → hay là acceptance.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 35, B câu 34; dạng hay gặp: cho một risk và phản ứng (ví dụ team test độc lập làm performance testing) rồi hỏi loại phản ứng, hoặc ghép 4 risk với 4 phản ứng (acceptance, performance testing, BVA, transfer); từ khóa: "response to risk", "mitigation", "acceptance", "transfer", "contingency".

**Câu 23** · K2 · FL-5.2.4

Which of the following is an example of risk transfer?<br>
*Điều nào sau đây là ví dụ của risk transfer?*

a) Applying boundary value analysis to the discount thresholds<br>
*Áp dụng boundary value analysis cho các ngưỡng giảm giá*

b) Agreeing in the contract that the hosting provider pays for the losses caused by server outages<br>
*Thỏa thuận trong hợp đồng rằng nhà cung cấp hosting bồi thường thiệt hại do server ngừng hoạt động*

c) Preparing a backup payment gateway that can be switched on if the main gateway fails<br>
*Chuẩn bị một cổng thanh toán dự phòng có thể bật lên nếu cổng chính hỏng*

d) Deciding not to test a rarely used legacy report and accepting possible errors in it<br>
*Quyết định không test một báo cáo cũ ít dùng và chấp nhận các lỗi có thể có trong đó*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-5.2.4

b) is correct: moving the financial consequences of a risk to another party through a contract (or insurance) is risk transfer (5.2.4).<br>
*b) đúng: chuyển hậu quả tài chính của risk sang một bên khác qua hợp đồng (hoặc bảo hiểm) là risk transfer (5.2.4).*

a) is wrong: applying a suitable test technique is risk mitigation by testing.<br>
*a) sai: áp dụng test technique phù hợp là risk mitigation bằng test.*

c) is wrong: preparing a fallback to use when the risk occurs is a contingency plan.<br>
*c) sai: chuẩn bị phương án dự phòng để dùng khi risk xảy ra là contingency plan.*

d) is wrong: accepting the risk without acting on it is risk acceptance.<br>
*d) sai: chấp nhận risk, không xử lý là risk acceptance.*

Tip: transfer = "someone else bears it"; contingency = "plan B is ready"; acceptance = "accept it"; mitigation = "do something (usually testing) to reduce it".<br>
*Mẹo: transfer = "người khác chịu"; contingency = "có sẵn phương án B"; acceptance = "chấp nhận"; mitigation = "làm gì đó (thường là test) để giảm".*

Nguồn: CTFL v4.0.1, mục 5.2.4
</details>

**Câu 24** · K2 · FL-5.2.4

Consider the following product risks:<br>
*Xét các product risk sau:*

1. The shipping fee may be calculated incorrectly when the order value is exactly at the free-shipping threshold<br>
   *Phí giao hàng có thể bị tính sai khi giá trị đơn hàng đúng bằng ngưỡng miễn phí giao hàng*

2. A competitor may launch a cheaper product before our release<br>
   *Một đối thủ có thể tung ra sản phẩm rẻ hơn trước bản phát hành của chúng ta*

3. The primary database server may fail during the sales campaign<br>
   *Database server chính có thể hỏng trong đợt khuyến mãi*

4. The response time may exceed 3 seconds at peak load<br>
   *Thời gian phản hồi có thể vượt 3 giây lúc tải cao điểm*

and the following responses:<br>
*và các phản ứng sau:*

A. Do nothing and accept the consequences<br>
*A. Không làm gì và chấp nhận hậu quả*

B. Keep a standby server ready to take over<br>
*B. Giữ sẵn một server dự phòng để thay thế*

C. Perform load testing<br>
*C. Thực hiện load testing*

D. Design tests with boundary value analysis<br>
*D. Thiết kế test bằng boundary value analysis*

Which of the following BEST matches the risks with the responses?<br>
*Phương án nào sau đây ghép rủi ro với phản ứng ĐÚNG NHẤT?*

a) 1C, 2A, 3B, 4D<br>
*1C, 2A, 3B, 4D*

b) 1D, 2B, 3A, 4C<br>
*1D, 2B, 3A, 4C*

c) 1D, 2A, 3C, 4B<br>
*1D, 2A, 3C, 4B*

d) 1D, 2A, 3B, 4C<br>
*1D, 2A, 3B, 4C*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-5.2.4

d) is correct (5.2.4):<br>
*d) đúng (5.2.4):*

1 wrong at exactly the threshold → BVA, mitigation with a suitable test technique (D);<br>
*1 sai ở đúng ngưỡng → BVA, mitigation bằng test technique phù hợp (D);*

2 a competitor's action cannot be tested → acceptance (A);<br>
*2 hành động của đối thủ không test được → acceptance (A);*

3 the server may fail → keep a standby server ready, contingency plan (B);<br>
*3 server có thể hỏng → giữ sẵn server dự phòng, contingency plan (B);*

4 response time at peak load → load testing, mitigation with a suitable test type (C).<br>
*4 response time lúc tải cao → load testing, mitigation bằng test type phù hợp (C).*

a) is wrong: a load test does not detect an error at one threshold value; BVA does not measure response time.<br>
*a) sai: load test không phát hiện sai ở một ngưỡng giá trị; BVA không đo response time.*

b) is wrong: you cannot "keep a standby server" for a competitor's action; and ignoring a server failure risk during a sales campaign is unreasonable when a fallback exists.<br>
*b) sai: không thể "giữ server dự phòng" cho hành động của đối thủ; và bỏ mặc risk server hỏng ngày khuyến mãi là không hợp lý khi đã có phương án dự phòng.*

c) is wrong: a load test does not prevent a server failure; a standby server does not make the response time acceptable.<br>
*c) sai: load test không ngăn server hỏng; server dự phòng không làm response time đạt yêu cầu.*

Tip: match the surest pairs first (threshold → BVA, load → load test); usually only one option remains.<br>
*Mẹo: ghép những cặp chắc nhất trước (ngưỡng → BVA, tải → load test), thường chỉ còn một phương án.*

Nguồn: CTFL v4.0.1, mục 5.2.4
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

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Dashboard tự động từ tool test management và CI: số test pass / fail theo build, defect theo severity.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Đo nhiều metric dễ lấy (số test case) mà ít metric có ý nghĩa (residual risk, coverage requirement).

**Lưu ý khi thi**

- Mean time to failure, availability, response time → product quality, không phải defect metric.
- Defect detection percentage, defect density → defect metrics.
- Requirements coverage → coverage metric.
- Monitoring = thu thập, đo; control = hành động, chỉ đạo.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: B câu 35, A câu bổ sung A25 (chọn 2); dạng hay gặp: chọn metric thuộc nhóm product quality, hoặc chọn 2 metric phản ánh mức chất lượng của test object (theo đáp án A25: số defect tìm thấy trong system test và defect density được tính); từ khóa: "product quality metric", "metrics", "quality level of the test object".

**Câu 25** · K1 · FL-5.3.1

Which of the following is a product quality metric?<br>
*Điều nào sau đây là một product quality metric?*

a) Number of test cases executed per day<br>
*Số test case thực thi mỗi ngày*

b) Defect detection percentage<br>
*Defect detection percentage*

c) Mean time to failure<br>
*Mean time to failure*

d) Percentage of requirements covered by test cases<br>
*Tỉ lệ phần trăm requirement được test case bao phủ*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K1 · FL-5.3.1

c) is correct: syllabus 5.3.1 lists availability, response time and mean time to failure as product quality metrics.<br>
*c) đúng: syllabus 5.3.1 liệt kê availability, response time, mean time to failure là product quality metrics.*

a) is wrong: the number of tests executed per day is a test progress metric.<br>
*a) sai: số test chạy mỗi ngày là test progress metric.*

b) is wrong: defect detection percentage is a defect metric.<br>
*b) sai: defect detection percentage là defect metric.*

d) is wrong: requirements coverage is a coverage metric.<br>
*d) sai: requirements coverage là coverage metric.*

Tip: a product quality metric describes the product itself when running (how long until it fails, how fast it responds, whether it is available), not the testing activity.<br>
*Mẹo: product quality metric mô tả chính sản phẩm khi chạy (bao lâu hỏng, phản hồi nhanh không, sẵn sàng không), không mô tả hoạt động test.*

Nguồn: CTFL v4.0.1, mục 5.3.1
</details>

**Câu 26** · K1 · FL-5.3.1

Which of the following is a defect metric?<br>
*Điều nào sau đây là một defect metric?*

a) Defect density<br>
*Defect density*

b) Availability<br>
*Availability*

c) Task completion rate<br>
*Tỉ lệ hoàn thành task (task completion rate)*

d) Residual risk level<br>
*Residual risk level*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K1 · FL-5.3.1

a) is correct: defect density (the number of defects divided by the size of the work product) is a defect metric (5.3.1).<br>
*a) đúng: defect density (số defect chia kích thước work product) là defect metric (5.3.1).*

b) is wrong: availability is a product quality metric.<br>
*b) sai: availability là product quality metric.*

c) is wrong: task completion is a project progress metric.<br>
*c) sai: task completion là project progress metric.*

d) is wrong: residual risk level is a risk metric.<br>
*d) sai: residual risk level là risk metric.*

Tip: the word "defect" in a metric's name almost always means a defect metric; "mean time to failure" contains "failure" but is a product quality metric.<br>
*Mẹo: chữ "defect" trong tên metric gần như luôn là defect metric; còn "mean time to failure" có chữ "failure" nhưng là product quality.*

Nguồn: CTFL v4.0.1, mục 5.3.1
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

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Progress: tin nhắn ngắn hằng ngày trong kênh team + dashboard; completion: trang wiki theo mẫu khi đóng release.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Một báo cáo đầy số liệu kỹ thuật gửi cho tất cả, quản lý không đọc vì không thấy câu trả lời "đi được chưa".

**Lưu ý khi thi**

- "Testing planned for the next period" → progress report.
- "Lessons learned", "unmitigated risks, defects not fixed" → completion report.
- Test completion dùng progress report làm đầu vào.
- Chi tiết từng defect (bước tái hiện) không thuộc test report.
- Business representative ít quan tâm metric kỹ thuật như branch coverage.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: C câu 36, D câu 36, A câu bổ sung A26; dạng hay gặp: hoạt động nào dùng test progress report nhiều nhất (test control), chọn ý KHÔNG phải mục đích của test report (ý sai: chi tiết từng defect, bước tái hiện), thông tin nào ít hữu ích nhất cho business representative (metric code coverage); từ khóa: "test progress report", "test completion report", "audience", "LEAST useful".

**Câu 27** · K2 · FL-5.3.2

Which of the following information is typically included in a test completion report, but NOT in a test progress report?<br>
*Thông tin nào sau đây thường có trong test completion report nhưng KHÔNG có trong test progress report?*

a) Impediments to testing and their workarounds<br>
*Các trở ngại (impediment) cho việc test và cách xử lý tạm thời (workaround)*

b) Lessons learned<br>
*Bài học kinh nghiệm (lessons learned)*

c) Test metrics<br>
*Test metrics*

d) Testing planned for the next reporting period<br>
*Việc test dự kiến cho kỳ báo cáo tiếp theo*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-5.3.2

b) is correct: lessons learned are content of the test completion report, the summary after completion (5.3.2).<br>
*b) đúng: lessons learned là nội dung của test completion report, tổng kết sau khi xong (5.3.2).*

a) is wrong: impediments and workarounds are in both types of report.<br>
*a) sai: trở ngại và workaround có trong cả hai loại báo cáo.*

c) is wrong: test metrics are in both; the completion report also uses metrics from the progress reports.<br>
*c) sai: test metrics có trong cả hai; completion report còn dùng metrics từ các progress report.*

d) is wrong: the plan for the next period is content of the progress report, the opposite of what the question asks.<br>
*d) sai: kế hoạch cho giai đoạn tới là nội dung của progress report, ngược với yêu cầu đề.*

Tip: a progress report looks forward (next period, new risks); a completion report looks back (lessons, unmitigated risks, unfixed defects, deviations from the plan).<br>
*Mẹo: progress report nhìn tới trước (giai đoạn tới, risk mới); completion report nhìn lại (bài học, risk chưa giảm, defect chưa sửa, sai lệch so với plan).*

Nguồn: CTFL v4.0.1, mục 5.3.2
</details>

**Câu 28** · K2 · FL-5.3.2

Which of the following is the MAIN purpose of a test progress report?<br>
*Điều nào sau đây là mục đích CHÍNH của test progress report?*

a) To support the ongoing test control by providing enough information to adjust the schedule, resources or test plan<br>
*Hỗ trợ test control đang diễn ra bằng cách cung cấp đủ thông tin để điều chỉnh lịch, nguồn lực hoặc test plan*

b) To give developers the steps needed to reproduce each failure<br>
*Cung cấp cho developer các bước cần để tái hiện từng failure*

c) To summarize lessons learned once the project has been closed<br>
*Tổng kết bài học kinh nghiệm sau khi dự án đã đóng*

d) To define the test approach, including test levels and test techniques<br>
*Định nghĩa test approach, gồm test level và test technique*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-5.3.2

a) is correct: the test progress report supports ongoing test control and must give enough information to adjust the schedule, resources or test plan when there are deviations (5.3.2).<br>
*a) đúng: test progress report hỗ trợ test control đang diễn ra, phải đủ thông tin để chỉnh lịch, nguồn lực hoặc test plan khi lệch kế hoạch (5.3.2).*

b) is wrong: the steps to reproduce each failure belong to the defect report (5.5).<br>
*b) sai: bước tái hiện từng failure là việc của defect report (5.5).*

c) is wrong: summarizing lessons learned after the project has closed is the test completion report.<br>
*c) sai: tổng kết bài học sau khi đóng dự án là test completion report.*

d) is wrong: the test approach is in the test plan (5.1.1).<br>
*d) sai: test approach nằm trong test plan (5.1.1).*

Tip: "progress" ↔ "control"; if asked which activity uses the progress report most, choose test control.<br>
*Mẹo: "progress" ↔ "control"; đề hỏi hoạt động nào dùng progress report nhiều nhất thì chọn test control.*

Nguồn: CTFL v4.0.1, mục 5.3.2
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

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Kênh chat riêng cho kết quả pipeline, bot đăng trạng thái mỗi lần chạy regression.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Báo cáo bằng lời trong cuộc gọi, không ghi lại, người vắng mặt không nắm được tình trạng.

**Lưu ý khi thi**

- Team phân tán, lệch múi giờ → face-to-face kém khả thi nhất; dashboard, email, tài liệu online hợp hơn.
- "Work completed / remaining in iteration" → burn-down chart.
- Không có một cách "tốt nhất" cho mọi trường hợp; đáp án tuyệt đối hóa thường sai.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 36, B câu 36; dạng hay gặp: work product nào cho thấy việc đã xong và còn lại trong iteration (burn-down chart), hoặc team và khách ở hai châu lục, dùng CI/CD, hỏi cách KÉM hiệu quả nhất để báo tiến độ; từ khóa: "communicate test progress", "LEAST effective", "distributed".

**Câu 29** · K2 · FL-5.3.3

A self-organizing team of six people works in the same room. The team wants the status of testing to be visible continuously during each iteration, with minimal overhead.<br>
*Một team tự tổ chức gồm sáu người làm việc trong cùng một phòng. Team muốn tình trạng test được nhìn thấy liên tục trong mỗi iteration, với chi phí phụ tối thiểu.*

Which of the following ways of communicating the test status is MOST suitable?<br>
*Cách truyền đạt tình trạng test nào sau đây là PHÙ HỢP NHẤT?*

a) A formal test status report following the ISO/IEC/IEEE 29119-3 template, sent once a month<br>
*Một test status report chính thức theo mẫu ISO/IEC/IEEE 29119-3, gửi mỗi tháng một lần*

b) A task board combined with verbal updates in the daily meeting<br>
*Một task board kết hợp cập nhật bằng lời trong buổi họp hằng ngày*

c) A test completion report produced only at the end of each iteration<br>
*Một test completion report chỉ lập ở cuối mỗi iteration*

d) Defect reports sent by e-mail to all team members<br>
*Các defect report gửi qua e-mail cho mọi thành viên*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-5.3.3

b) is correct: syllabus 5.3.3 names options such as verbal communication with team members and dashboards (task boards, burn-down charts); for a co-located, self-organizing team that wants continuous, lightweight status, these two fit best.<br>
*b) đúng: syllabus 5.3.3 nêu các lựa chọn như nói trực tiếp với thành viên team và dashboard (task board, burn-down chart); team cùng chỗ, tự tổ chức, muốn liên tục và gọn nhẹ thì hai cách này hợp nhất.*

a) is wrong: a formal monthly report is heavy and not "continuous".<br>
*a) sai: báo cáo hình thức hằng tháng vừa nặng vừa không "liên tục".*

c) is wrong: a completion report exists only at the end and does not show the status during the iteration.<br>
*c) sai: completion report chỉ có ở cuối, không cho thấy tình trạng trong iteration.*

d) is wrong: defect reports describe individual anomalies, not the overall test status.<br>
*d) sai: defect report mô tả từng anomaly, không phải tình trạng test tổng thể.*

Tip: choose the means of communication by context (co-located or distributed, regulation level, the recipient's needs); co-located team → verbal + board.<br>
*Mẹo: chọn cách truyền đạt theo bối cảnh (cùng chỗ hay phân tán, mức quy định, nhu cầu người nhận); team cùng chỗ → trực tiếp + board.*

Nguồn: CTFL v4.0.1, mục 5.3.3
</details>

**Câu 30** · K2 · FL-5.3.3

Which of the following statements about communicating the status of testing is TRUE?<br>
*Phát biểu nào sau đây về việc truyền đạt tình trạng testing là ĐÚNG?*

a) A formal test report is always the most effective way to communicate test status<br>
*Một test report chính thức luôn là cách hiệu quả nhất để truyền đạt tình trạng test*

b) Dashboards should be avoided, because stakeholders cannot ask questions about them<br>
*Nên tránh dùng dashboard, vì stakeholder không thể đặt câu hỏi về chúng*

c) The same content should be sent to all stakeholders, so that everybody has the same information<br>
*Nên gửi cùng một nội dung cho mọi stakeholder, để ai cũng có cùng thông tin*

d) Teams distributed across locations and time zones may need more formal communication, because face-to-face communication is not always possible<br>
*Các team phân tán ở nhiều địa điểm và múi giờ có thể cần cách giao tiếp hình thức hơn, vì không phải lúc nào cũng gặp trực tiếp được*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-5.3.3

d) is correct: syllabus 5.3.3 says distributed teams (different locations, time zones) often need more formal communication, because face-to-face communication is not always possible.<br>
*d) đúng: syllabus 5.3.3 nói team phân tán (khác vị trí, lệch múi giờ) thường cần cách giao tiếp hình thức hơn, vì không phải lúc nào cũng gặp trực tiếp được.*

a) is wrong: there is no single best way; it depends on management concerns, the test strategy, regulatory standards or the team's decisions.<br>
*a) sai: không có một cách luôn tốt nhất; tùy mối quan tâm của quản lý, test strategy, quy định pháp lý hoặc quyết định của team.*

b) is wrong: dashboards (CI/CD dashboards, task boards, burn-down charts) are an option named in the syllabus.<br>
*b) sai: dashboard (CI/CD dashboard, task board, burn-down chart) là một lựa chọn syllabus nêu.*

c) is wrong: different stakeholders are interested in different information, so the content is tailored to the recipient.<br>
*c) sai: stakeholder khác nhau quan tâm thông tin khác nhau, nên điều chỉnh nội dung theo người nhận.*

Tip: options with "always", "should be avoided", "the same for all" are usually wrong for this LO.<br>
*Mẹo: đáp án có "always", "should be avoided", "the same for all" thường sai ở LO này.*

Nguồn: CTFL v4.0.1, mục 5.3.3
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

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Code, test script, cấu hình môi trường (Docker, IaC) đều nằm trong Git; build có tag phiên bản; báo cáo test ghi rõ build số mấy.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Bug không tái hiện được vì không ai biết tester đã test trên build nào, dữ liệu nào.
> - Test data sửa tay trên môi trường chung, không có phiên bản, kết quả test hôm qua và hôm nay không so được.

**Lưu ý khi thi**

- Từ khóa "version", "identify", "track changes", "baseline", "revert / reproduce" → CM.
- Status của defect là defect management, không phải CM.
- Traceability management, maintenance testing, requirements engineering là phương án nhiễu hay gặp.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 37, B câu 37, C câu 37, D câu 37; dạng hay gặp: cập nhật test script và tạo phiên bản mới là quy trình nào, ví dụ đúng nhất về CM hỗ trợ test (từ phiên bản môi trường truy ra phiên bản library, stub, driver), chọn ý KHÔNG phải CM (ý đó là defect có status), dựng lại bản release từ số phiên bản; từ khóa: "version", "baseline", "uniquely identified", "reassemble the release".

**Câu 31** · K2 · FL-5.4.1

A tester needs to re-run exactly the same test suite that was executed against release 5.2 one year ago, on the same versions of the application, the test data and the stubs, in order to compare the results with a new release.<br>
*Một tester cần chạy lại đúng bộ test đã thực thi trên release 5.2 cách đây một năm, trên đúng các phiên bản của ứng dụng, test data và stub, để so sánh kết quả với một release mới.*

Which of the following makes this possible?<br>
*Điều nào sau đây làm được việc này?*

a) Defect management<br>
*Quản lý defect (defect management)*

b) Test monitoring<br>
*Giám sát test (test monitoring)*

c) Traceability between the test basis and the test cases<br>
*Traceability giữa test basis và test case*

d) Configuration management<br>
*Quản lý cấu hình (configuration management)*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-5.4.1

d) is correct: configuration management uniquely identifies and version-controls every configuration item (test scripts, test data, environment, stubs) and allows reverting to an earlier baseline to reproduce earlier test results (5.4).<br>
*d) đúng: CM định danh duy nhất, quản lý phiên bản mọi configuration item (test script, test data, môi trường, stub) và cho phép quay về baseline cũ để tái hiện kết quả test trước đó (5.4).*

a) is wrong: defect management handles anomalies from discovery to closure; it does not store versions of testware.<br>
*a) sai: defect management xử lý anomaly từ lúc phát hiện tới lúc đóng; không lưu phiên bản testware.*

b) is wrong: test monitoring gathers information to assess progress; it does not rebuild old versions.<br>
*b) sai: test monitoring thu thập thông tin để đánh giá tiến độ; không dựng lại phiên bản cũ.*

c) is wrong: traceability shows which tests cover which requirements; it is maintained by configuration management, but on its own it does not retrieve the right versions of the items.<br>
*c) sai: traceability cho biết test nào phủ requirement nào; nó được CM giữ, nhưng tự nó không cho lấy lại đúng phiên bản các item.*

Tip: "exactly the same version", "revert", "reproduce an earlier result" → configuration management.<br>
*Mẹo: "exactly the same version", "revert", "reproduce an earlier result" → configuration management.*

Nguồn: CTFL v4.0.1, mục 5.4
</details>

**Câu 32** · K2 · FL-5.4.1

Which of the following is NOT an example of how configuration management supports testing?<br>
*Điều nào sau đây KHÔNG phải là ví dụ về cách configuration management hỗ trợ testing?*

a) Each test script is uniquely identified and kept under version control<br>
*Mỗi test script được định danh duy nhất và được quản lý phiên bản*

b) The record of the test environment lists the versions of the operating system, the database and the stubs<br>
*Hồ sơ của test environment liệt kê các phiên bản hệ điều hành, database và stub*

c) The status of a defect changes from "open" to "awaiting confirmation testing"<br>
*Trạng thái của một defect đổi từ "open" sang "awaiting confirmation testing"*

d) Test cases approved for testing become a baseline that can only be changed through formal change control<br>
*Các test case được duyệt để test trở thành một baseline chỉ được thay đổi qua quy trình kiểm soát thay đổi chính thức (formal change control)*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-5.4.1

c) is correct (that is, it is not configuration management): changing the status of a defect is defect management (5.5), not configuration management.<br>
*c) đúng (tức là không phải CM): thay đổi status của defect là việc của defect management (5.5), không phải configuration management.*

a) is configuration management: every configuration item is uniquely identified, version-controlled and tracked for changes.<br>
*a) là CM: mọi configuration item được định danh duy nhất, quản lý phiên bản, theo dõi thay đổi.*

b) is configuration management: for a complex item such as a test environment, configuration management records its parts, relationships and versions.<br>
*b) là CM: với item phức tạp như test environment, CM ghi lại thành phần, quan hệ và phiên bản.*

d) is configuration management: approved items become a baseline that can be changed only through formal change control.<br>
*d) là CM: item đã duyệt thành baseline, chỉ đổi qua change control chính thức.*

Tip: "status" is the keyword of defect management; "version, baseline, change control, identify" are the keywords of configuration management.<br>
*Mẹo: "status" là từ khóa của defect management; "version, baseline, change control, identify" là từ khóa của CM.*

Nguồn: CTFL v4.0.1, mục 5.4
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

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Dùng template trong Jira / GitHub Issues có sẵn các trường: môi trường, build, bước, expected / actual, đính kèm.
> - Đính kèm video ngắn hoặc trace (ví dụ Playwright trace) thay cho mô tả dài.
> - Thu hẹp điều kiện tái hiện trước khi báo: lỗi xảy ra với mọi user hay một loại user, mọi trình duyệt hay một trình duyệt.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Thiếu phiên bản build và môi trường, dev không tái hiện được, report bị đóng "cannot reproduce".
> - Title mơ hồ, một report gộp nhiều lỗi khác nhau.
> - Nhầm severity với priority: lỗi chính tả trên logo trang chủ có severity thấp nhưng priority cao.

**Lưu ý khi thi**

- Dạng "thiếu gì": đi lần lượt checklist trường của syllabus, gạch những trường đã có; trường còn lại và giúp tái hiện nhất là đáp án.
- Test environment và test object (tên + phiên bản) là thông tin hay bị bỏ trống trong đề.
- Severity = mức ảnh hưởng; priority = độ gấp phải sửa. Hai trường độc lập.
- Thông tin giúp *tái hiện* (bước, dữ liệu, môi trường) quan trọng hơn thông tin quản lý (priority, status) khi đề hỏi về tái hiện.
- Nhiều artefact quá (dump mọi bước) không phải "tốt hơn": defect report cần đủ và dễ đọc.
- Mô tả failure tốt nêu pattern cụ thể (ví dụ "bỏ mất phần tử trùng"), không nói chung chung "không sắp xếp được".

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 38, B câu 38, C câu 38, D câu 38; dạng hay gặp: defect report bị trả về vì không tái hiện được, hỏi thông tin quan trọng nào bị thiếu (A, C: test environment và test item / browser, thiết bị, phiên bản), từ log test chọn mô tả failure tốt nhất (B: nêu đúng pattern chung, không chung chung, không đổ cho test case), thêm thông tin gì giúp tái hiện nhanh nhất (D: dữ liệu cụ thể; nhiễu: dump bộ nhớ mỗi bước, điền priority); từ khóa: "MISSING", "MOST important information", "reproduce", "BEST description of the failure".

**Câu 33** · K3 · FL-5.5.1

You receive the following defect report back from the developers with the comment "cannot reproduce":<br>
*Bạn nhận lại defect report sau từ developer với nhận xét "cannot reproduce":*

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

Which critical information is MISSING from this defect report?<br>
*Thông tin quan trọng nào BỊ THIẾU trong defect report này?*

a) Identification of the test object (version) and of the test environment<br>
*Định danh test object (phiên bản) và test environment*

b) Expected result and actual result<br>
*Kết quả mong đợi và kết quả thực tế*

c) Severity and priority<br>
*Severity và priority*

d) References to the test case and the requirement<br>
*Tham chiếu tới test case và requirement*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K3 · FL-5.5.1

a) is correct: go through the 5.5 checklist: identifier, title, date / author, context, steps, expected / actual results, severity, priority and references are all present; "identification of the test object and test environment" (which build, which environment, which browser) is missing. The developer tried on another build or environment and so could not reproduce it.<br>
*a) đúng: đi lần lượt checklist 5.5: identifier, title, ngày / tác giả, context, các bước, expected / actual, severity, priority, references đều có; thiếu "identification of the test object and test environment" (build nào, môi trường nào, trình duyệt nào). Developer thử trên build hoặc môi trường khác nên không tái hiện được.*

b) is wrong: both the expected and actual results are present.<br>
*b) sai: expected và actual đều đã có.*

c) is wrong: severity and priority are present, and they do not help reproduction.<br>
*c) sai: severity và priority đã có, và chúng không giúp tái hiện.*

d) is wrong: the references are present.<br>
*d) sai: references đã có.*

Tip: for a "MISSING" question, tick off each field already in the table; the remaining one is often the test object / test environment.<br>
*Mẹo: với dạng "MISSING", gạch từng trường đã có trong bảng; trường còn lại thường là test object / test environment.*

Nguồn: CTFL v4.0.1, mục 5.5
</details>

**Câu 34** · K3 · FL-5.5.1

The requirement REQ-SH-04 states: "Orders with a value of 50.00 or more are shipped free of charge; otherwise the shipping fee is 5.00."<br>
*Requirement REQ-SH-04 ghi: "Đơn hàng có giá trị từ 50.00 trở lên được miễn phí giao hàng; ngược lại phí giao hàng là 5.00."*

The log of a test run (build: checkout 3.1.7, environment: staging-2, test set: TS-SHIP) is shown below:<br>
*Log của một lần chạy test (build: checkout 3.1.7, môi trường: staging-2, bộ test: TS-SHIP) như dưới đây:*

| Test case | Order value | Expected fee | Actual fee | Result |
|---|---|---|---|---|
| TC1 | 49.99 | 5.00 | 5.00 | passed |
| TC2 | 50.00 | 0.00 | 5.00 | failed |
| TC3 | 50.01 | 0.00 | 0.00 | passed |
| TC4 | 75.00 | 0.00 | 0.00 | passed |
| TC5 | 0.01 | 5.00 | 5.00 | passed |

Which of the following provides the BEST description of the failure for the defect report?<br>
*Phương án nào sau đây mô tả failure TỐT NHẤT cho defect report?*

a) The shipping fee calculation is wrong. Reference: TC2.<br>
*Phần tính phí giao hàng bị sai. Tham chiếu: TC2.*

b) TC2 has an incorrect expected result and should be corrected, because 50.00 is not above the threshold.<br>
*TC2 có kết quả mong đợi sai và cần được sửa, vì 50.00 không ở trên ngưỡng.*

c) The system charges a shipping fee for all order values. Reference: TC1, TC2, TC5.<br>
*Hệ thống tính phí giao hàng cho mọi giá trị đơn hàng. Tham chiếu: TC1, TC2, TC5.*

d) Free shipping is not applied when the order value is exactly 50.00; values below and above the threshold are handled correctly. Reference: TC2, REQ-SH-04.<br>
*Không áp dụng miễn phí giao hàng khi giá trị đơn hàng đúng bằng 50.00; các giá trị dưới và trên ngưỡng được xử lý đúng. Tham chiếu: TC2, REQ-SH-04.*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K3 · FL-5.5.1

d) is correct: a failure description must help reproduction and resolution (5.5): it states the exact condition (exactly the boundary value 50.00), shows the scope (values below and above the boundary are correct) and references the test case and the requirement.<br>
*d) đúng: mô tả failure phải giúp tái hiện và giải quyết (5.5): nêu đúng điều kiện (đúng giá trị biên 50.00), cho thấy phạm vi (dưới và trên biên đều đúng) và có reference tới test case, requirement.*

a) is wrong: it is too general; the developer does not know at which value it fails.<br>
*a) sai: quá chung chung, developer không biết sai ở giá trị nào.*

b) is wrong: the requirement says "50.00 or more", so the expected 0.00 of TC2 is correct; blaming the test case is factually wrong.<br>
*b) sai: requirement ghi "50.00 or more" nên expected 0.00 của TC2 là đúng; đổ lỗi cho test case là sai sự thật.*

c) is wrong: TC1 and TC5 *must* charge a fee (below 50.00) and passed; TC3 and TC4 show that the system does give free shipping.<br>
*c) sai: TC1 và TC5 **phải** tính phí (dưới 50.00) và đã pass; TC3, TC4 cho thấy hệ thống có miễn phí ship.*

Tip: compare the failed tests with nearby passed tests to find the pattern; this is a typical boundary defect (using "> 50.00" instead of ">= 50.00"; an interpretation of the possible cause).<br>
*Mẹo: so các test fail với các test pass gần nó để tìm pattern; đây chính là lỗi kiểu BVA (dùng "> 50.00" thay vì ">= 50.00", diễn giải về nguyên nhân có thể).*

Nguồn: CTFL v4.0.1, mục 5.5
</details>

**Câu 35** · K3 · FL-5.5.1

During system testing of build 4.8.1 of an HR portal, you observe the following: when an employee submits a leave request for half a day (duration 0.5), the error "Duration must be a whole number" is shown and the request is not saved. Leave requests for full days are accepted.<br>
*Trong system testing build 4.8.1 của một cổng nhân sự (HR portal), bạn quan sát thấy: khi nhân viên gửi yêu cầu nghỉ nửa ngày (thời lượng 0.5), lỗi "Duration must be a whole number" được hiển thị và yêu cầu không được lưu. Yêu cầu nghỉ cả ngày được chấp nhận.*

Which of the following is the BEST title for the defect report?<br>
*Điều nào sau đây là tiêu đề (title) TỐT NHẤT cho defect report?*

a) Leave request does not work<br>
*Yêu cầu nghỉ phép không hoạt động*

b) Developer forgot to handle decimals in the duration field – fix urgently<br>
*Developer quên xử lý số thập phân ở trường thời lượng – sửa gấp*

c) Half-day (0.5) leave request rejected with "Duration must be a whole number"<br>
*Yêu cầu nghỉ nửa ngày (0.5) bị từ chối với thông báo "Duration must be a whole number"*

d) Error message in HR portal<br>
*Thông báo lỗi trong HR portal*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · FL-5.5.1

c) is correct: the title is a "short summary of the anomaly" (5.5); a good title states the symptom and the condition so that readers understand it immediately and can tell it apart from other reports.<br>
*c) đúng: title là "short summary of the anomaly" (5.5); title tốt nêu triệu chứng và điều kiện xảy ra để người đọc hiểu ngay, phân biệt được với report khác.*

a) is wrong: it is too general and not accurate (full-day requests still work).<br>
*a) sai: quá chung chung và không đúng (yêu cầu nghỉ cả ngày vẫn hoạt động).*

b) is wrong: it guesses the cause and blames a person; priority does not go in the title.<br>
*b) sai: đoán nguyên nhân và đổ lỗi cho người; priority không đặt trong title.*

d) is wrong: it does not say what is wrong, in which function or under which condition.<br>
*d) sai: không nói lỗi gì, ở chức năng nào, điều kiện nào.*

Tip: a good title answers "what is wrong, and when"; no guessed cause, no emotion, no orders.<br>
*Mẹo: title tốt trả lời "cái gì sai, khi nào"; không đoán nguyên nhân, không chứa cảm xúc hay mệnh lệnh.*

Nguồn: CTFL v4.0.1, mục 5.5
</details>
