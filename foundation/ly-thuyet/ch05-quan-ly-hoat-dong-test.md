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

**Đề hay cho**

- Đề mẫu C câu 30: chọn ý KHÔNG phải mục đích của test plan; ý sai là định nghĩa sẵn test data và expected result chi tiết cho từng test (thứ đó thuộc test case).
- Đề mẫu A câu bổ sung A19: cho một đoạn trích test plan (test level sẽ làm, yêu cầu coverage theo quy định) và hỏi đoạn đó thuộc phần nào của plan.
- Từ khóa hay gặp: "purpose of a test plan", "NOT a purpose", "which part of the test plan".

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

**Đề hay cho**

- Đề mẫu A câu 30: chọn cách tester tạo giá trị trong iteration / release planning; đáp án đúng là tham gia phân tích risk chi tiết của user story.
- Phương án nhiễu: tester quyết định priority của user story, tester chỉ lo phần functional, tester "đảm bảo" chất lượng release.
- Từ khóa hay gặp: "add value", "iteration and release planning".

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

**Đề hay cho**

- Đề mẫu A câu 31 (chọn 2): chọn 2 exit criteria cho system test, lẫn với các ý mang tính entry criteria (môi trường sẵn sàng, đăng nhập được vào test object).
- Đề mẫu B câu 30: một pipeline DevOps 3 bước, chọn entry criterion phù hợp nhất cho bước đưa code vào version control; các phương án còn lại hợp với bước khác hoặc là exit criteria.
- Đề mẫu D câu 30 (chọn 2): chọn 2 exit criteria; một đáp án đúng là hết ngân sách.
- Từ khóa hay gặp: "exit criteria", "entry criterion", "Select TWO".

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

### FL-5.1.4 (K3) Use estimation techniques to calculate the required test effort — Ước lượng test effort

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

**Đề hay cho**

- Đề mẫu A câu 32: three-point estimation với số liệu person-hours, tính E.
- Đề mẫu D câu 31: three-point estimation cho 1 test case, sau đó nhân lên cho nhiều test case.
- Đề mẫu B câu 31: estimation based on ratios từ bảng 4 dự án cũ, lấy trung bình dev và test effort rồi áp tỉ lệ.
- Đề mẫu C câu 31: extrapolation bằng công thức có trọng số dựa trên effort thực tế của 2 iteration gần nhất, đọc số từ biểu đồ.
- Đề mẫu A câu bổ sung A20: Planning Poker sau 3 vòng chưa đồng thuận tuyệt đối, team có quy tắc khi chênh lệch nhỏ; hỏi bước tiếp theo hợp lý nhất.
- Từ khóa hay gặp: "three-point", "most optimistic / most likely / most pessimistic", "ratio", "extrapolation", "final estimate".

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

**Đề hay cho**

- Đề mẫu A câu 33: bảng test case có priority và dependency (app tìm nhà hàng), hỏi test chạy thứ ba.
- Đề mẫu B câu 32: 7 test case cho luồng tìm – xem – thêm giỏ – đặt hàng của 2 sản phẩm, có quy tắc phụ thuộc theo chức năng, hỏi test chạy thứ tư.
- Đề mẫu C câu 32: sơ đồ mũi tên phụ thuộc giữa 7 test case với 3 mức priority, hỏi test chạy thứ sáu.
- Đề mẫu D câu 32: traceability matrix test case – requirement, dùng additional coverage prioritization, hỏi test chạy cuối cùng.
- Từ khóa hay gặp: "executed as the third / fourth / last", "dependency", "additional coverage".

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

### FL-5.1.6 (K1) Recall the concepts of the test pyramid — Test pyramid

**Lý thuyết** (theo syllabus mục 5.1.6)

- Test pyramid là mô hình cho thấy các test có granularity (độ chi tiết) khác nhau.
- Hỗ trợ team trong test automation và phân bổ test effort.
- Tầng càng cao: granularity càng thấp, isolation càng thấp (phụ thuộc nhiều thành phần khác), thời gian chạy càng lâu.
- Tầng đáy: test nhỏ, cô lập, nhanh, kiểm một phần nhỏ chức năng, cần nhiều test để đủ coverage.
- Tầng đỉnh: test end-to-end phức tạp, chậm, kiểm phần chức năng lớn, cần ít test.
- Số tầng và tên tầng có thể khác nhau: mô hình gốc (Cohn 2009) là unit tests, service tests, UI tests; mô hình khác là unit (component), integration (component integration), end-to-end.

**Giải thích và ví dụ**

- Một web shop: khoảng 800 unit test (vài giây), 120 API test (vài phút), 15 E2E test bằng Playwright (khoảng 10 phút) (số liệu tự đặt).

**Đề hay cho**

- Đề mẫu C câu 33: test pyramid cho thấy điều gì; đáp án gắn với granularity; các phương án nhiễu nói về priority, coverage criteria, dependency.
- Đề mẫu A câu bổ sung A21: chọn phát biểu đúng về test pyramid (nhiều test hơn ở tầng thấp).
- Từ khóa hay gặp: "granularity", "isolation", "execution time".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Dùng pyramid để quyết định test mới nên viết ở tầng nào: kiểm tra logic tính toán thì unit / API, kiểm tra luồng người dùng thì E2E.

**Thực tế hay gặp**

- "Ice-cream cone": rất nhiều test UI, ít unit test, bộ test chậm và hay flaky.

**Lưu ý khi thi**

- Pyramid nói về granularity, isolation, tốc độ, số lượng test; không nói về priority hay coverage criteria.
- Tầng cao: granularity *thấp*, isolation *thấp*, chạy *lâu*, số lượng *ít*.
- Không có số tầng cố định.

### FL-5.1.7 (K2) Summarize the testing quadrants and their relationships with test levels and test types — Testing quadrants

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

**Đề hay cho**

- Đề mẫu A câu 34: ghép 4 loại test (usability, component, functional, reliability) với 4 quadrant.
- Đề mẫu B câu 33: loại test nào thuộc Q1.
- Đề mẫu C câu 34: quan hệ giữa quadrants, test level và test type.
- Đề mẫu D câu 33: quadrants có ích gì cho việc test (giúp stakeholder không chuyên kỹ thuật hiểu test type và test type nào hợp với test level nào).
- Từ khóa hay gặp: "technology facing", "business facing", "support the team", "critique the product".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Dùng quadrants như checklist khi lập test approach cho release: có thiếu Q3 (exploratory, usability) hay Q4 (performance, security) không.

**Thực tế hay gặp**

- Team chỉ có Q1 và Q2 tự động, bỏ quên hẳn Q4 tới khi hệ thống chậm trên production.

**Lưu ý khi thi**

- Usability là non-functional nhưng nằm ở Q3, không phải Q4.
- Smoke test nằm ở Q4 theo syllabus.
- Component integration test là Q1, còn API testing được liệt kê ở Q2.
- Quadrants không chia quy trình thành 4 phase hay 4 test level.

## 5.2 Risk Management

### FL-5.2.1 (K1) Identify risk level by using risk likelihood and risk impact — Risk level từ likelihood và impact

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

**Đề hay cho**

- Đề mẫu D câu 34: cho risk level (tiền) và likelihood (phần trăm), tính ngược risk impact.
- Đề mẫu A câu bổ sung A22: biết impact rất cao, hỏi có suy ra được gì về likelihood (hai yếu tố độc lập).
- Từ khóa hay gặp: "risk level", "risk likelihood", "risk impact".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Đa số team dùng thang định tính 1–3 hoặc 1–5 cho likelihood và impact, nhân lại để xếp hạng risk.

**Thực tế hay gặp**

- Chỉ nhìn impact ("mất tiền là nghiêm trọng") mà bỏ qua likelihood, test dàn trải vào những chỗ gần như không thể lỗi.

**Lưu ý khi thi**

- Likelihood và impact độc lập nhau: impact cao không kéo theo likelihood cao hay thấp.
- Likelihood nằm giữa 0 và 1, không bằng 0 và không bằng 1.
- Tính ngược: impact = level / likelihood; likelihood = level / impact.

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

**Đề hay cho**

- Đề mẫu D câu 35 (chọn 2): chọn 2 product risk trong danh sách lẫn project risk (scope creep, cắt chi phí, tool hỗ trợ kém).
- Đề mẫu A câu bổ sung A23: chọn nhóm project risk trong danh sách lẫn product risk (bảo mật, response time, khả năng tiếp cận cho người khuyết tật).
- Từ khóa hay gặp: "project risks", "product risks", "Select TWO".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Giữ hai danh sách riêng trong risk register: project risk do PM theo dõi, product risk dẫn dắt test approach.

**Thực tế hay gặp**

- Gom mọi thứ vào một danh sách "risk" chung, test team không biết risk nào cần test.

**Lưu ý khi thi**

- Câu hỏi: "risk này ảnh hưởng *dự án* (lịch, tiền, người, phạm vi) hay *sản phẩm* (chất lượng khi người dùng dùng)?"
- "Poor architecture", "inefficient algorithms" nghe kỹ thuật nhưng là product risk.
- "Scope creep", "poor tool support" là project risk (nhóm technical issues).
- Stakeholder kỳ vọng sai, chuyển tester sang dự án khác → project risk.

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

**Đề hay cho**

- Đề mẫu C câu 35: chọn ví dụ cho thấy risk analysis ảnh hưởng độ kỹ và phạm vi test; phương án nhiễu nói về risk monitoring, risk mitigation (thuộc risk control).
- Đề mẫu A câu bổ sung A24: cùng dạng, ví dụ đúng là risk hiệu năng cao nên quyết định test hiệu năng chi tiết sớm.
- Từ khóa hay gặp: "thoroughness", "scope of testing", "influence".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Buổi risk workshop đầu release với PO, dev, tester; kết quả ghi vào test plan và gắn tag risk cho test case.

**Thực tế hay gặp**

- Mọi chức năng test với cùng một mức độ, hết thời gian khi chưa đụng tới phần risk cao.

**Lưu ý khi thi**

- "Influence thoroughness and scope" → đáp án nói về chọn scope, technique, coverage, độ kỹ (rigor), ưu tiên, effort.
- Đáp án về giám sát risk, báo cáo risk, giảm risk level là risk control / monitoring, không phải ảnh hưởng tới scope.
- Risk analysis = identification + assessment; risk control = mitigation + monitoring.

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

**Đề hay cho**

- Đề mẫu A câu 35: một risk response time với phản ứng là team test độc lập làm performance testing và alpha / beta testing; hỏi đó là loại phản ứng nào.
- Đề mẫu B câu 34: ghép 4 risk (vòng lặp chậm, khách đổi sở thích, ngập phòng server, báo cáo sai cho bệnh nhân trên một độ tuổi) với 4 phản ứng (acceptance, performance testing, BVA, transfer).
- Từ khóa hay gặp: "response to risk", "mitigation", "acceptance", "transfer", "contingency".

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

**Đề hay cho**

- Đề mẫu B câu 35: chọn metric thuộc nhóm product quality.
- Đề mẫu A câu bổ sung A25 (chọn 2): chọn 2 metric phản ánh mức chất lượng của test object; theo đáp án, số defect tìm thấy trong system test và số defect chia kích thước work product (defect density) được tính.
- Từ khóa hay gặp: "product quality metric", "metrics", "quality level of the test object".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Dashboard tự động từ tool test management và CI: số test pass / fail theo build, defect theo severity.

**Thực tế hay gặp**

- Đo nhiều metric dễ lấy (số test case) mà ít metric có ý nghĩa (residual risk, coverage requirement).

**Lưu ý khi thi**

- Mean time to failure, availability, response time → product quality, không phải defect metric.
- Defect detection percentage, defect density → defect metrics.
- Requirements coverage → coverage metric.
- Monitoring = thu thập, đo; control = hành động, chỉ đạo.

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

**Đề hay cho**

- Đề mẫu C câu 36: hoạt động nào trong test process dùng test progress report nhiều nhất.
- Đề mẫu D câu 36: chọn ý KHÔNG phải mục đích của test report; ý sai là cung cấp chi tiết từng defect như các bước tái hiện (đó là việc của defect report).
- Đề mẫu A câu bổ sung A26: thông tin nào trong progress report ít hữu ích nhất cho business representative (một metric kỹ thuật về code coverage).
- Từ khóa hay gặp: "test progress report", "test completion report", "audience", "LEAST useful".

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

**Đề hay cho**

- Đề mẫu A câu 36: work product nào cho thấy lượng việc đã xong và còn lại trong iteration.
- Đề mẫu B câu 36: team ở Bắc Mỹ, khách ở châu Âu, dùng CI/CD; hỏi cách KÉM hiệu quả nhất để báo tiến độ cho khách.
- Từ khóa hay gặp: "communicate test progress", "LEAST effective", "distributed".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Kênh chat riêng cho kết quả pipeline, bot đăng trạng thái mỗi lần chạy regression.

**Thực tế hay gặp**

- Báo cáo bằng lời trong cuộc gọi, không ghi lại, người vắng mặt không nắm được tình trạng.

**Lưu ý khi thi**

- Team phân tán, lệch múi giờ → face-to-face kém khả thi nhất; dashboard, email, tài liệu online hợp hơn.
- "Work completed / remaining in iteration" → burn-down chart.
- Không có một cách "tốt nhất" cho mọi trường hợp; đáp án tuyệt đối hóa thường sai.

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

**Đề hay cho**

- Đề mẫu A câu 37: cập nhật test script theo requirement mới và tạo phiên bản mới trong repository là quy trình nào.
- Đề mẫu B câu 37: ví dụ đúng nhất về CM hỗ trợ test (từ phiên bản môi trường truy ra phiên bản library, stub, driver).
- Đề mẫu C câu 37: chọn ý KHÔNG phải ví dụ CM hỗ trợ test; ý đó thuộc defect management (defect có status).
- Đề mẫu D câu 37: từ số phiên bản người dùng báo, team dựng lại toàn bộ file của bản release để dev phân tích lỗi; hỏi điều gì giúp làm được.
- Từ khóa hay gặp: "version", "baseline", "uniquely identified", "reassemble the release".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Code, test script, cấu hình môi trường (Docker, IaC) đều nằm trong Git; build có tag phiên bản; báo cáo test ghi rõ build số mấy.

**Thực tế hay gặp**

- Bug không tái hiện được vì không ai biết tester đã test trên build nào, dữ liệu nào.
- Test data sửa tay trên môi trường chung, không có phiên bản, kết quả test hôm qua và hôm nay không so được.

**Lưu ý khi thi**

- Từ khóa "version", "identify", "track changes", "baseline", "revert / reproduce" → CM.
- Status của defect là defect management, không phải CM.
- Traceability management, maintenance testing, requirements engineering là phương án nhiễu hay gặp.

## 5.5 Defect Management

### FL-5.5.1 (K3) Prepare a defect report — Viết defect report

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

**Đề hay cho**

- Đề mẫu A câu 38: một defect report bị dev trả về vì không tái hiện được; hỏi thông tin quan trọng nào bị thiếu (gợi ý: đối chiếu checklist, xem trường nào không có).
- Đề mẫu B câu 38: từ log chạy 5 test của hàm sắp xếp, chọn mô tả failure tốt nhất cho defect report (mô tả đúng pattern chung của các test fail, không chung chung, không đổ cho test case).
- Đề mẫu C câu 38: defect report của web shop thiếu thông tin quan trọng nhất nào (theo giải thích đề: browser, thiết bị và phiên bản, tức test environment).
- Đề mẫu D câu 38: thêm thông tin gì giúp dev tái hiện nhanh nhất (dữ liệu cụ thể như user và sách bị ảnh hưởng); phương án nhiễu: dump bộ nhớ sau mỗi bước (quá nhiều, khó đọc), điền priority (không giúp tái hiện).
- Từ khóa hay gặp: "MISSING", "MOST important information", "reproduce", "BEST description of the failure".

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
