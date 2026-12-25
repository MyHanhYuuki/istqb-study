# Ngày 8: lập kế hoạch test, ước lượng và sắp thứ tự test case

Giáo án buổi 8: nửa đầu chương 5 (test plan, planning trong Agile, entry / exit criteria, ước lượng, prioritization, test pyramid, testing quadrants), trọng tâm là hai dạng bài tính K3.

- **Chứng chỉ**: CTFL v4.0.1
- **Chương**: 5
- **LO**: FL-5.1.1 → FL-5.1.7 (K1 2 · K2 3 · K3 2)
- **Loại**: lý thuyết
- **Thời gian**: ≈ 120 phút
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

## Giải thích chi tiết

Mỗi chủ đề dưới đây là một khái niệm hoặc một cặp khái niệm hay ra đề của buổi hôm nay, đọc sau bảng "Điểm phải nhớ" và trước phần làm mẫu.

### Nội dung test plan hiểu thế nào (FL-5.1.1)

Theo syllabus CTFL v4.0.1 mục 5.1.1, test plan mô tả test objective, nguồn lực và quy trình của một test project; dạng câu hỏi thường gặp là xếp một câu trích vào đúng phần của plan.

| Khía cạnh | Giải thích |
|---|---|
| Mục đích | Ghi phương tiện và lịch để đạt test objective; giúp hoạt động test đáp ứng tiêu chí đã đặt; là phương tiện giao tiếp với team và stakeholder; chứng minh test tuân theo test policy, test strategy hoặc giải thích vì sao lệch |
| Giá trị của việc lập plan | Buộc tester nghĩ trước thách thức về risk, lịch, con người, tool, chi phí, effort |
| Context of testing | Test scope, test objective, test basis |
| Assumptions and constraints | Giả định và ràng buộc của test project |
| Stakeholders | Vai trò, trách nhiệm, mức liên quan tới testing, nhu cầu tuyển và đào tạo |
| Communication | Hình thức, tần suất giao tiếp, mẫu tài liệu |
| Risk register | Product risk, project risk |
| Test approach | Test level, test type, test technique, test deliverable, entry / exit criteria, independence of testing, metrics, yêu cầu test data, yêu cầu môi trường, chỗ lệch khỏi test policy và test strategy |
| Budget and schedule | Ngân sách và lịch |
| Chi tiết hơn | ISO/IEC/IEEE 29119-3 |

**Ví dụ từng bước (câu trích tự đặt, test plan system testing của app đặt lịch khám):**
- "Không test module thanh toán ở đợt này" → **context** (test scope).
- "Hai tester mới cần học quy trình khám trước tuần 2" → **stakeholders** (nhu cầu đào tạo).
- "Báo cáo tiến độ gửi thứ Sáu hằng tuần theo mẫu chung" → **communication** (tần suất, mẫu tài liệu).
- "Dùng BVA cho ô tuổi bệnh nhân; system test kết thúc khi mọi test ưu tiên cao đã chạy" → **test approach** (technique, exit criteria).
- "Bỏ system integration testing dù strategy yêu cầu, vì đợt này không có hệ thống ngoài" → **test approach** (deviation), đồng thời đúng mục đích "giải thích vì sao lệch".

**Mẹo nhận ra trong đề thi:**
- Đề nói "scope", "objectives", "test basis" → **context**.
- Đề nói "roles", "responsibilities", "training needs" → **stakeholders**.
- Đề nói "frequency", "templates", "forms of communication" → **communication**.
- Đề nói "test levels", "techniques", "entry / exit criteria", "environment requirements" → **test approach**.
- **Bẫy:** đề mẫu C câu 30 hỏi điều KHÔNG phải mục đích test plan; định nghĩa test data và expected result cho từng component test là việc của test design / implementation (diễn giải); đặt exit criteria, định dạng báo cáo tiến độ, giải thích việc lệch strategy đều thuộc plan.
- **Bẫy:** entry / exit criteria không phải một phần riêng của plan mà nằm **trong** test approach theo danh sách ở 5.1.1.

Nguồn: Syllabus CTFL v4.0.1, mục 5.1.1; đề mẫu C câu 30.

### Release planning và iteration planning khác nhau thế nào (FL-5.1.2)

Theo syllabus CTFL v4.0.1 mục 5.1.2, SDLC lặp thường có hai kiểu planning, khác nhau ở tầm nhìn:
- **Release planning** nói về việc nhìn tới **release** của sản phẩm.
- **Iteration planning** nói về việc nhìn tới **cuối một iteration**.

| | **Release planning** | **Iteration planning** |
|---|---|---|
| Ý chính | Nhìn tới release; định nghĩa và định nghĩa lại product backlog | Nhìn tới cuối một iteration; làm việc với iteration backlog |
| Vấn đề nằm ở | Có thể tách story lớn thành nhiều story nhỏ | Story của iteration được phân tích chi tiết và chia thành task |
| Cách xử lý / dùng khi nào theo syllabus | Tester viết user story và acceptance criteria test được; tham gia phân tích project risk và quality risk; ước lượng test effort gắn với story; xác định test approach; lập kế hoạch test cho release | Tester tham gia phân tích risk chi tiết của story; xác định testability của story; chia story thành task (nhất là task test); ước lượng test effort cho mọi task test; xác định và làm rõ khía cạnh functional, non-functional |
| Ngoại lệ / lưu ý syllabus nêu | Là cơ sở cho test approach và test plan xuyên suốt mọi iteration | syllabus không nêu thêm |
| Nguồn gốc / ví dụ syllabus dẫn | Dẫn tới 4.5 (story, acceptance criteria), 5.2 (risk), 5.1.4 (ước lượng) | syllabus không nêu ví dụ cụ thể |

**Ví dụ để phân biệt (tự đặt):**
- Đầu quý, tester cùng PO viết acceptance criteria cho các story của tính năng "ví điện tử" và ước lượng effort test cho từng story → đó là **release planning**.
- Đầu sprint 4, tester tách story "nạp tiền" thành task "test API nạp tiền", "test hiệu năng nạp tiền" và ước lượng từng task → đó là **iteration planning**.
- Cách nhớ (diễn giải): release planning làm việc ở mức **story**, iteration planning ở mức **task**.

**Mẹo nhận ra trong đề thi:**
- Đề nói "product backlog", "release", "estimate per user story", "test approach for all iterations" → **release planning**.
- Đề nói "iteration backlog", "break down into tasks", "testability", "detailed risk analysis" → **iteration planning**.
- **Bẫy:** đề mẫu A câu 30: tester góp giá trị khi tham gia nhận diện và đánh giá risk chi tiết của story; "tester quyết định priority của story" syllabus không giao cho tester, "chỉ tập trung functional" sai vì phải làm rõ cả non-functional, "bảo đảm chất lượng cao" là phát biểu tuyệt đối.
- **Bẫy:** câu 2 cuối bài đặt tình huống team làm theo iteration hai tuần nhưng hỏi hoạt động giống **release** planning; đọc kỹ đề hỏi kiểu planning nào.

Nguồn: Syllabus CTFL v4.0.1, mục 5.1.2; đề mẫu A câu 30.

### Entry criteria và exit criteria khác nhau thế nào (FL-5.1.3)

Theo syllabus CTFL v4.0.1 mục 5.1.3, hai loại tiêu chí trả lời hai câu hỏi khác nhau về **cùng một hoạt động**:
- **Entry criteria** nói về điều kiện tiên quyết để **bắt đầu** hoạt động.
- **Exit criteria** nói về điều phải đạt để **tuyên bố xong** hoạt động.

| | **Entry criteria** | **Exit criteria** |
|---|---|---|
| Ý chính | Điều kiện tiên quyết trước khi làm | Điều phải đạt để coi là hoàn thành |
| Vấn đề nằm ở | Không đạt thì hoạt động dễ khó hơn, tốn thời gian, chi phí và rủi ro hơn | Cần đo được độ kỹ hoặc trả lời được có / không |
| Cách xử lý / dùng khi nào theo syllabus | Nhóm điển hình: nguồn lực sẵn sàng (người, tool, môi trường, test data, ngân sách, thời gian); testware sẵn sàng (test basis, requirement test được, user story, test case); chất lượng ban đầu của test object (vd mọi smoke test đã pass) | Nhóm điển hình: thước đo độ kỹ (coverage đạt được, số defect chưa xử lý, defect density, số test fail); tiêu chí có / không (đã chạy test theo plan, đã static test, mọi defect đã báo cáo, mọi regression test đã tự động) |
| Ngoại lệ / lưu ý syllabus nêu | Định nghĩa cho từng test level, khác nhau theo test objective | Hết thời gian hoặc ngân sách cũng là exit criteria hợp lệ nếu stakeholder đã xem xét và chấp nhận risk go-live không test thêm |
| Nguồn gốc / ví dụ syllabus dẫn | Agile: **Definition of Ready** (điều kiện để story bắt đầu được dev / test) | Agile: **Definition of Done** (thước đo khách quan cho một hạng mục có thể release) |

**Ví dụ để phân biệt (tự đặt):**
- Pipeline có ba bước: viết code, merge vào nhánh test, chạy component test; "static analysis không còn cảnh báo nghiêm trọng" là điều kiện trước khi merge → **entry** của bước merge.
- "Component test đạt 90 % branch coverage" → **exit** của component testing.
- "Bộ component test đã biên dịch, sẵn sàng chạy" → **entry** của bước chạy component test, không phải của bước merge.
- Cách nhớ (diễn giải): cùng một câu có thể là exit của hoạt động trước và entry của hoạt động sau; luôn xác định **hoạt động nào** đang được hỏi.

**Mẹo nhận ra trong đề thi:**
- Đề nói "available", "ready", "approved", "smoke tests passed", "test basis available" → **entry**.
- Đề nói "coverage achieved", "defect density", "planned tests executed", "regression tests automated", "budget runs out" → **exit**.
- **Bẫy:** đề mẫu D câu 30 (chọn hai): "ngân sách được duyệt" là entry, "ngân sách đã hết" là exit hợp lệ; coverage tối thiểu 80 % là exit.
- **Bẫy:** đề mẫu A câu 31 (chọn hai): môi trường test sẵn sàng và tester đăng nhập được là entry; defect density ước tính đã đạt và regression test đã tự động là exit.
- **Bẫy:** đề mẫu B câu 30 hỏi entry của bước merge trong pipeline; "không có conflict khi merge" chỉ biết sau khi merge, "test đã biên dịch" hợp với entry của bước sau, "coverage 80 %" hợp với exit của bước sau.

Nguồn: Syllabus CTFL v4.0.1, mục 5.1.3; đề mẫu A câu 31, B câu 30, D câu 30.

### Bốn kỹ thuật ước lượng khác nhau thế nào (FL-5.1.4)

Theo syllabus CTFL v4.0.1 mục 5.1.4, bốn kỹ thuật chia thành hai nhóm theo nguồn số liệu:
- **Ratios** và **extrapolation** là metrics-based: dựa trên số đo.
- **Wideband Delphi** và **three-point estimation** là expert-based: dựa trên ước lượng của chuyên gia.

| | **Ratios** | **Extrapolation** | **Wideband Delphi** | **Three-point** |
|---|---|---|---|---|
| Ý chính | Dùng tỉ lệ "chuẩn" (vd dev : test) từ dự án cũ cho dự án mới | Đo sớm trong dự án hiện tại, ngoại suy cho phần việc còn lại | Chuyên gia ước lượng riêng rẽ, thảo luận khi có ước lượng lệch ra ngoài ngưỡng đã thống nhất, rồi ước lượng lại riêng rẽ, lặp tới khi đồng thuận | Chuyên gia đưa a (lạc quan nhất), m (khả năng nhất), b (bi quan nhất); E là trung bình có trọng số |
| Vấn đề nằm ở (số liệu) | Dữ liệu lịch sử dự án tương tự của **chính tổ chức** (nguồn tốt nhất) | Số đo **thực tế** của dự án hiện tại, thường áp một mô hình toán | Kinh nghiệm chuyên gia | Kinh nghiệm chuyên gia |
| Cách xử lý / dùng khi nào theo syllabus | Metrics-based | Metrics-based; rất hợp SDLC lặp | Expert-based, lặp; Planning Poker là biến thể hay dùng trong Agile, ước lượng bằng thẻ số | Expert-based; E = (a + 4m + b) / 6, SD = (b − a) / 6 |
| Ngoại lệ / lưu ý syllabus nêu | Mọi ước lượng dựa trên giả định và luôn có sai số; việc nhỏ ước lượng chính xác hơn, nên tách việc lớn thành việc nhỏ | Như cột Ratios | Như cột Ratios | Ưu điểm riêng: tính được sai số đo (SD) |
| Nguồn gốc / ví dụ syllabus dẫn | Dev : test = 3 : 2, dev 600 person-day → test 400 person-day | Effort iteration sắp tới = trung bình 3 iteration gần nhất | syllabus không nêu ví dụ số | a = 6, m = 9, b = 18 → E = 10, SD = 2, viết 10 ± 2 person-hour |

**Ví dụ để phân biệt (số liệu tự đặt):**
- Các dự án cũ của công ty có test effort bằng 25 % dev effort; dự án mới dev 400 person-day → test 100 person-day → đó là **ratios**.
- Ba sprint đầu đo được test effort 20, 24, 22 person-day; ước sprint 4 bằng trung bình = 22 → đó là **extrapolation**.
- Ba tester ước riêng 10, 12, 30 person-day; người ước 30 giải thích lý do, cả ba ước lại riêng → đó là **Wideband Delphi**.
- Lead ước a = 8, m = 11, b = 20 → E = (8 + 44 + 20) / 6 = 12, SD = (20 − 8) / 6 = 2 → đó là **three-point**.

**Mẹo nhận ra trong đề thi:**
- Đề nói "historical data", "previous projects", "ratio" → **ratios**.
- Đề nói "measurements in the current project", "last iterations", "actual effort" → **extrapolation**.
- Đề nói "experts in isolation", "repeated until consensus", "cards" → **Wideband Delphi / Planning Poker**.
- Đề nói "optimistic", "most likely", "pessimistic" → **three-point**.
- **Bẫy:** đề mẫu A câu 32: E = (2 + 44 + 14) / 6 = 10; trung bình cộng thường (9) và giá trị m (11) là nhiễu.
- **Bẫy:** đề mẫu D câu 31: three-point cho **một** test case ra 3,5 giờ, đề hỏi bốn test case nên nhân 4 thành 14 giờ.
- **Bẫy:** đề mẫu B câu 31 "averaged data": chia trung bình test cho trung bình dev (90 000 / 900 000 = 10 %) rồi nhân dev mới, không lấy trung bình của từng tỉ lệ.
- **Bẫy:** đề mẫu C câu 31: mô hình ngoại suy dùng A (effort thực tế) của các iteration trước, đọc đúng cột Actual trên biểu đồ, không dùng cột Estimated.

Nguồn: Syllabus CTFL v4.0.1, mục 5.1.4; đề mẫu A câu 32, B câu 31, C câu 31, D câu 31.

### Ba chiến lược test case prioritization khác nhau thế nào (FL-5.1.5)

Theo syllabus CTFL v4.0.1 mục 5.1.5, ba chiến lược hay dùng nhất khác nhau ở thứ quyết định thứ tự:
- **Risk-based prioritization** nói về **kết quả risk analysis**.
- **Coverage-based prioritization** nói về **coverage** mà test đạt được.
- **Requirements-based prioritization** nói về **priority của requirement** truy vết tới test.

| | **Risk-based** | **Coverage-based** | **Requirements-based** |
|---|---|---|---|
| Ý chính | Test phủ risk quan trọng nhất chạy trước | Test đạt coverage cao nhất (vd statement coverage) chạy trước | Test gắn với requirement quan trọng nhất chạy trước |
| Vấn đề nằm ở (ai / cái gì quyết định) | Risk analysis (5.2.3) | Số coverage item mà test phủ | Priority requirement do stakeholder đặt |
| Cách xử lý / dùng khi nào theo syllabus | Xếp theo risk level | Biến thể **additional coverage**: test coverage cao nhất chạy đầu, mỗi test tiếp theo là test có coverage **bổ sung** cao nhất | Xếp theo priority requirement qua traceability |
| Ngoại lệ / lưu ý syllabus nêu | Áp cho cả ba: test priority cao phụ thuộc test priority thấp thì test priority thấp phải chạy trước; thứ tự còn phải tính tới nguồn lực sẵn có (tool, môi trường, người chỉ có trong một khung thời gian) | Như cột Risk-based | Như cột Risk-based |
| Nguồn gốc / ví dụ syllabus dẫn | Dẫn tới 5.2.3 | Ví dụ coverage là statement coverage | syllabus không nêu ví dụ cụ thể |

**Ví dụ để phân biệt (số liệu tự đặt, 4 test, 6 requirement):**
- T1 phủ R1, R2, R3, R4; T2 phủ R1, R2, R3; T3 phủ R5, R6; T4 phủ R6.
- **Coverage-based** thường: T1 (4) → T2 (3) → T3 (2) → T4 (1).
- **Additional coverage**: T1 chạy đầu; còn thiếu R5, R6 nên T2 thêm 0, T3 thêm 2, T4 thêm 1 → T3 chạy thứ hai, không phải T2.
- **Dependency**: nếu T3 có priority 1 nhưng cần dữ liệu do T4 (priority 4) tạo ra, thì T4 phải chạy trước T3.

**Mẹo nhận ra trong đề thi:**
- Đề nói "risk level", "most important risks" → **risk-based**.
- Đề nói "highest coverage", "additional coverage", "statement coverage" → **coverage-based**.
- Đề nói "requirement priorities defined by stakeholders", "traced to" → **requirements-based**.
- **Bẫy:** đề mẫu D câu 32 dùng additional coverage trên ma trận truy vết; sau test đầu tiên chỉ đếm requirement **chưa** được phủ.
- **Bẫy:** đề mẫu A câu 33, B câu 32, C câu 32: dependency kéo test priority thấp lên trước test priority cao phụ thuộc vào nó; xếp xong cả chuỗi rồi mới đọc vị trí đề hỏi.

Nguồn: Syllabus CTFL v4.0.1, mục 5.1.5; đề mẫu A câu 33, B câu 32, C câu 32, D câu 32.

### Test pyramid và testing quadrants khác nhau thế nào (FL-5.1.6, FL-5.1.7)

Theo syllabus CTFL v4.0.1 mục 5.1.6 và 5.1.7, hai mô hình trả lời hai câu hỏi khác nhau:
- **Test pyramid** nói về **granularity** của test theo tầng: tầng nào nhiều test nhỏ, tầng nào ít test lớn.
- **Testing quadrants** nói về việc **nhóm** test level với test type, hoạt động, kỹ thuật, work product theo hai trục.

| | **Test pyramid** | **Testing quadrants** |
|---|---|---|
| Ý chính | Test có granularity khác nhau; mỗi tầng là một nhóm test | Trục business facing / technology facing kết hợp với support the team / critique the product cho ra Q1–Q4 |
| Vấn đề nằm ở | Tầng càng cao: granularity thấp hơn, isolation thấp hơn, chạy lâu hơn; tầng dưới nhỏ, cô lập, nhanh, cần nhiều; tầng trên end-to-end, chậm, cần ít | Q1 component, component integration (tự động, trong CI); Q2 functional, example, user story test, UX prototype, API testing, simulation (kiểm acceptance criteria, tay hoặc tự động); Q3 exploratory, usability, UAT (hướng user, thường tay); Q4 smoke, non-functional trừ usability (thường tự động) |
| Cách xử lý / dùng khi nào theo syllabus | Hỗ trợ team trong test automation và phân bổ test effort | Hỗ trợ test management hình dung để đủ test type, test level trong SDLC; thấy test type nào liên quan test level nào hơn; mô tả test type cho mọi stakeholder (dev, tester, business) |
| Ngoại lệ / lưu ý syllabus nêu | Số tầng và tên tầng có thể khác nhau; dùng được cả test level khác | Mô hình gắn với Agile software development |
| Nguồn gốc / ví dụ syllabus dẫn | Cohn 2009: unit, service, UI; mô hình khác: unit (component), integration (component integration), end-to-end | Brian Marick (Marick 2003, Crispin 2008) |

**Ví dụ để phân biệt (tự đặt):**
- Team app giao đồ ăn định viết khoảng 800 unit test, 120 test API, 15 test end-to-end → đó là **test pyramid** (phân bổ số lượng theo tầng).
- Trước release, test manager rà xem đã có test hiệu năng (Q4) và usability (Q3) chưa → đó là **testing quadrants**.

**Mẹo nhận ra trong đề thi:**
- Đề nói "granularity", "isolation", "execution time", "layers", "number of tests" → **pyramid**.
- Đề nói "business facing", "technology facing", "support the team", "critique the product", "Q1–Q4" → **quadrants**.
- **Bẫy:** đề mẫu C câu 33: pyramid cho thấy granularity khác nhau; priority, coverage criteria, dependency là nhiễu.
- **Bẫy:** đề mẫu A câu 34 và B câu 33: usability là non-functional nhưng ở Q3; component integration ở Q1; reliability ở Q4; functional ở Q2.
- **Bẫy:** đề mẫu C câu 34: quadrants nhóm test level và test type theo nhiều tiêu chí như nhắm tới stakeholder; "mức granularity" là ý của pyramid.
- **Bẫy:** đề mẫu D câu 33: lợi ích là giúp stakeholder không chuyên kỹ thuật hiểu các test type; "chia test process thành bốn phase theo bốn test level" là nhiễu.

Nguồn: Syllabus CTFL v4.0.1, mục 5.1.6, 5.1.7; đề mẫu A câu 34, B câu 33, C câu 33, C câu 34, D câu 33.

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

**Câu 1** · K2 · FL-5.1.1

A test manager is writing the test plan for the system testing of a hospital appointment system. Which of the following statements BEST belongs to the test approach section of the test plan?<br>
*Một test manager đang viết test plan cho system testing của một hệ thống đặt lịch khám bệnh viện. Phát biểu nào sau đây thuộc phần test approach của test plan là ĐÚNG NHẤT?*

a) Test status will be reported by e-mail to the project board every Monday, using the company template<br>
*Tình trạng test sẽ được báo cáo qua e-mail cho ban dự án mỗi thứ Hai, theo mẫu của công ty*

b) The head of the outpatient department will act as business representative and needs half a day of training<br>
*Trưởng khoa khám ngoại trú sẽ làm đại diện nghiệp vụ và cần nửa ngày đào tạo*

c) The test budget is limited to 60 person-days, and system testing ends in week 12<br>
*Ngân sách test giới hạn ở 60 person-day, và system testing kết thúc vào tuần 12*

d) System testing will be performed by an independent test team and will use decision table testing for the booking rules<br>
*System testing sẽ do một nhóm test độc lập thực hiện và sẽ dùng decision table testing cho các quy tắc đặt lịch*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-5.1.1

d) is correct: independence of testing and test techniques are part of the test approach (syllabus 5.1.1).<br>
*d) đúng: independence of testing và test technique là thành phần của test approach (syllabus 5.1.1).*

a) is wrong: the form, frequency and template of reporting belong to the communication section.<br>
*a) sai: hình thức, tần suất, mẫu báo cáo thuộc phần communication.*

b) is wrong: roles and training needs belong to the stakeholders section.<br>
*b) sai: vai trò và nhu cầu đào tạo thuộc phần stakeholders.*

c) is wrong: it belongs to budget and schedule.<br>
*c) sai: thuộc budget và schedule.*

Nguồn: CTFL v4.0.1, mục 5.1.1
</details>

**Câu 2** · K1 · FL-5.1.2

A tester joins the planning meetings of a team that delivers a hotel booking app in two-week iterations. In which of the following activities does the tester add value in the same way as described for RELEASE planning?<br>
*Một tester tham gia các buổi lập kế hoạch của một nhóm giao app đặt phòng khách sạn theo iteration hai tuần. Trong hoạt động nào sau đây tester tạo thêm giá trị theo cách giống như được mô tả cho RELEASE planning?*

a) Splitting the "cancel booking" story of the current sprint into test tasks such as preparing test data<br>
*Chia story "hủy đặt phòng" của sprint hiện tại thành các task test như chuẩn bị test data*

b) Giving an effort estimate for each test task on the sprint board<br>
*Đưa ra ước lượng effort cho từng task test trên sprint board*

c) Helping the product owner write testable acceptance criteria for the stories planned for the next version<br>
*Giúp product owner viết acceptance criteria test được cho các story dự kiến cho phiên bản tiếp theo*

d) Analyzing in detail the risks of the three stories that the team has just pulled into the sprint<br>
*Phân tích chi tiết rủi ro của ba story mà nhóm vừa kéo vào sprint*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K1 · FL-5.1.2

c) is correct: taking part in writing testable user stories and acceptance criteria for the stories of a release is the tester's work in release planning (syllabus 5.1.2).<br>
*c) đúng: tham gia viết user story và acceptance criteria test được cho các story của bản phát hành là việc của tester ở release planning (syllabus 5.1.2).*

a) is wrong: breaking stories into tasks (especially testing tasks) belongs to iteration planning.<br>
*a) sai: chia story thành task (nhất là task test) thuộc iteration planning.*

b) is wrong: estimating the effort for all testing tasks belongs to iteration planning; in release planning the tester estimates the effort associated with user stories.<br>
*b) sai: ước lượng effort cho mọi task test thuộc iteration planning; ở release planning tester ước lượng effort gắn với user story.*

d) is wrong: *detailed* risk analysis of stories already in the iteration belongs to iteration planning; release planning does project and quality risk analysis at release level.<br>
*d) sai: risk analysis **chi tiết** của story đã vào iteration thuộc iteration planning; release planning làm project và quality risk analysis ở mức release.*

Nguồn: CTFL v4.0.1, mục 5.1.2
</details>

**Câu 3** · K2 · FL-5.1.3

For the system testing of a hotel booking application, the following criteria have been agreed. Which TWO of them are ENTRY criteria for system testing?<br>
*Cho system testing của một ứng dụng đặt phòng khách sạn, các tiêu chí sau đã được thống nhất. HAI tiêu chí nào là ENTRY criteria cho system testing?*

a) The test environment, including the payment sandbox, is available and configured<br>
*Test environment, kể cả payment sandbox, đã sẵn sàng và được cấu hình*

b) Every high-priority requirement has at least one passed test<br>
*Mọi requirement priority cao đều có ít nhất một test đã pass*

c) No open defects with severity "critical" remain<br>
*Không còn defect mở nào có severity "critical"*

d) The smoke test suite has passed on the build handed over for testing<br>
*Bộ smoke test đã pass trên build được bàn giao để test*

e) Every regression test planned for the release runs automatically in the pipeline<br>
*Mọi regression test dự kiến cho bản phát hành đều chạy tự động trong pipeline*

Select TWO options.<br>
*Chọn HAI đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a, d** · K2 · FL-5.1.3

a) and d) are correct: an available environment is "availability of resources"; passed smoke tests are the initial quality level of the test object; both are entry criteria (syllabus 5.1.3).<br>
*a) và d) đúng: môi trường sẵn sàng là "availability of resources"; smoke test pass là chất lượng ban đầu của test object; cả hai là entry criteria (syllabus 5.1.3).*

b) is wrong: requirements coverage by passed tests is a measure of thoroughness (coverage), which belongs to exit criteria.<br>
*b) sai: mức phủ requirement bằng test đã pass là thước đo độ kỹ (coverage), thuộc exit criteria.*

c) is wrong: the number of unresolved defects is an exit criterion.<br>
*c) sai: số defect chưa xử lý là exit criteria.*

e) is wrong: "all regression tests automated" is a yes / no completion criterion of exit criteria.<br>
*e) sai: "mọi regression test đã automate" là tiêu chí có / không của exit criteria.*

Nguồn: CTFL v4.0.1, mục 5.1.3
</details>

**Câu 4** · K2 · FL-5.1.3

The test manager of a pharmacy delivery app drafts the exit criteria for system testing. Which of the following is a binary (yes / no) completion criterion rather than a measure of thoroughness?<br>
*Test manager của một app giao thuốc soạn exit criteria cho system testing. Tiêu chí nào sau đây là tiêu chí hoàn thành dạng nhị phân (có / không) chứ không phải thước đo độ kỹ (thoroughness)?*

a) At least 95 % of the requirements are covered by passed tests<br>
*Ít nhất 95 % requirement được các test đã pass bao phủ*

b) The planned static analysis of the source code has been performed<br>
*Việc static analysis source code theo kế hoạch đã được thực hiện*

c) No more than five medium-severity defects remain unresolved<br>
*Còn không quá năm defect severity trung bình chưa được xử lý*

d) The defect density is below 0.5 defects per thousand lines of code<br>
*Defect density dưới 0.5 defect trên một nghìn dòng code*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-5.1.3

b) is correct: syllabus 5.1.3 divides typical exit criteria into measures of thoroughness and binary (yes / no) completion criteria; "the planned static testing has been performed" is a yes / no criterion.<br>
*b) đúng: syllabus 5.1.3 chia exit criteria điển hình thành thước đo độ kỹ (thoroughness) và tiêu chí hoàn thành dạng có / không; "đã làm static testing theo kế hoạch" là tiêu chí có / không.*

a) is wrong: the coverage level achieved is a measure of thoroughness.<br>
*a) sai: mức coverage đạt được là thước đo độ kỹ.*

c) is wrong: the number of unresolved defects is a measure of thoroughness.<br>
*c) sai: số defect chưa xử lý là thước đo độ kỹ.*

d) is wrong: defect density is a measure of thoroughness.<br>
*d) sai: defect density là thước đo độ kỹ.*

Also remember (5.1.3): running out of time or budget can also be a valid exit criterion when the stakeholders have reviewed and accepted the risk of going live.<br>
*Ghi nhớ thêm (5.1.3): hết thời gian hoặc ngân sách cũng có thể là exit criterion hợp lệ khi stakeholder đã xem xét và chấp nhận risk go-live.*

Nguồn: CTFL v4.0.1, mục 5.1.3
</details>

**Câu 5** · K3 · FL-5.1.4

A team will test the integration of a mobile app with four different payment providers. For EACH provider, the testers estimate the effort as follows:<br>
*Một nhóm sẽ test việc tích hợp một app mobile với bốn nhà cung cấp dịch vụ thanh toán khác nhau. Cho MỖI nhà cung cấp, các tester ước lượng effort như sau:*

- Most optimistic: 6 person-hours<br>
  *Lạc quan nhất: 6 person-hour*

- Most likely: 12 person-hours<br>
  *Khả năng cao nhất: 12 person-hour*

- Most pessimistic: 24 person-hours<br>
  *Bi quan nhất: 24 person-hour*

Using three-point estimation, what is the estimated total test effort for all four providers?<br>
*Dùng three-point estimation, tổng test effort ước lượng cho cả bốn nhà cung cấp là bao nhiêu?*

a) 13 person-hours<br>
*13 person-hour*

b) 48 person-hours<br>
*48 person-hour*

c) 56 person-hours<br>
*56 person-hour*

d) 52 person-hours<br>
*52 person-hour*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K3 · FL-5.1.4

d) is correct: E = (6 + 4 × 12 + 24) / 6 = 78 / 6 = 13 person-hours for one provider; 4 providers: 13 × 4 = 52 (syllabus 5.1.4).<br>
*d) đúng: E = (6 + 4 × 12 + 24) / 6 = 78 / 6 = 13 person-hours cho một provider; 4 provider: 13 × 4 = 52 (syllabus 5.1.4).*

a) is wrong: 13 is the result for one provider; it forgets to multiply by 4.<br>
*a) sai: 13 là kết quả cho một provider, quên nhân 4.*

b) is wrong: 48 = 12 × 4 uses only the most likely value.<br>
*b) sai: 48 = 12 × 4, chỉ lấy most likely.*

c) is wrong: 56 = the plain average (6 + 12 + 24) / 3 = 14, times 4.<br>
*c) sai: 56 = trung bình cộng (6 + 12 + 24) / 3 = 14, nhân 4.*

Nguồn: CTFL v4.0.1, mục 5.1.4
</details>

**Câu 6** · K1 · FL-5.1.6

Which of the following does the test pyramid model show?<br>
*Mô hình test pyramid cho thấy điều nào sau đây?*

a) Tests can have different granularity; tests in the lower layers are small, isolated and fast<br>
*Test có thể có granularity khác nhau; test ở các tầng thấp nhỏ, được cô lập và nhanh*

b) The order in which the test levels must be executed in a sequential development model<br>
*Thứ tự các test level phải được thực thi trong một mô hình phát triển tuần tự*

c) The priority of test cases, based on the risk level of the risks they cover<br>
*Độ ưu tiên của test case, dựa trên risk level của các rủi ro mà chúng bao phủ*

d) Which test types are business facing and which are technology facing<br>
*Test type nào là business facing và test type nào là technology facing*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K1 · FL-5.1.6

a) is correct: the test pyramid shows that tests may have different granularity; the lower layers consist of small, isolated, fast tests (syllabus 5.1.6).<br>
*a) đúng: test pyramid cho thấy test có granularity khác nhau; tầng thấp gồm test nhỏ, cô lập, nhanh (syllabus 5.1.6).*

b) is wrong: the pyramid does not prescribe the order of executing test levels.<br>
*b) sai: pyramid không quy định thứ tự chạy test level.*

c) is wrong: risk-based priority is the topic of prioritization (5.1.5).<br>
*c) sai: priority theo risk là chủ đề prioritization (5.1.5).*

d) is wrong: business / technology facing is an axis of the testing quadrants (5.1.7).<br>
*d) sai: business / technology facing là trục của testing quadrants (5.1.7).*

Nguồn: CTFL v4.0.1, mục 5.1.6
</details>

**Câu 7** · K2 · FL-5.1.7

A team plans the following tests for a new travel booking app. Which of them belongs to the quadrant that is business facing and critiques the product?<br>
*Một nhóm lên kế hoạch các test sau cho một app đặt tour du lịch mới. Test nào thuộc quadrant business facing và critique the product?*

a) Load testing of the flight search API with 2,000 concurrent users<br>
*Load testing API tìm chuyến bay với 2,000 người dùng đồng thời*

b) Component integration tests between the booking and the pricing components<br>
*Component integration test giữa component đặt chỗ và component tính giá*

c) Usability testing sessions in which real travellers use the new app<br>
*Các phiên usability testing trong đó khách du lịch thật dùng app mới*

d) Example-based tests written together with the product owner from the acceptance criteria of each story<br>
*Các test dựa trên example, viết cùng product owner từ acceptance criteria của từng story*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-5.1.7

c) is correct: usability testing belongs to Q3, business facing and critique the product (syllabus 5.1.7).<br>
*c) đúng: usability testing thuộc Q3, business facing và critique the product (syllabus 5.1.7).*

a) is wrong: load testing is non-functional, Q4.<br>
*a) sai: load testing là non-functional, Q4.*

b) is wrong: component integration tests belong to Q1.<br>
*b) sai: component integration test thuộc Q1.*

d) is wrong: examples and tests written from the acceptance criteria of stories belong to Q2 (business facing, support the team).<br>
*d) sai: example và test viết từ acceptance criteria của story thuộc Q2 (business facing, support the team).*

Nguồn: CTFL v4.0.1, mục 5.1.7
</details>

**Câu 8** · K3 · FL-5.1.4

From iteration 3 onwards, a team uses the following extrapolation model, where E(n) is the estimated test effort and A(n) is the actual (measured) test effort of iteration n:<br>
*Từ iteration 3 trở đi, một nhóm dùng mô hình ngoại suy sau, trong đó E(n) là test effort ước lượng và A(n) là test effort thực tế (đo được) của iteration n:*

E(n) = (A(n−1) + A(n−2)) / 2<br>
*E(n) = (A(n−1) + A(n−2)) / 2*

The table shows the data in person-days.<br>
*Bảng cho biết dữ liệu tính bằng person-day.*

| Iteration | Estimated effort | Actual effort |
|---|---|---|
| 1 | 20 | 24 |
| 2 | 22 | 27 |
| 3 | 25.5 | 21 |
| 4 | 24 | 30 |
| 5 | 25.5 | 24 |

What is the estimated test effort for iteration 6?<br>
*Test effort ước lượng cho iteration 6 là bao nhiêu?*

a) 24 person-days<br>
*24 person-day*

b) 24.75 person-days<br>
*24.75 person-day*

c) 25 person-days<br>
*25 person-day*

d) 27 person-days<br>
*27 person-day*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K3 · FL-5.1.4

d) is correct: E(6) = (A(5) + A(4)) / 2 = (24 + 30) / 2 = 27, using the actual effort (syllabus 5.1.4, extrapolation).<br>
*d) đúng: E(6) = (A(5) + A(4)) / 2 = (24 + 30) / 2 = 27, dùng effort thực tế (syllabus 5.1.4, extrapolation).*

a) is wrong: 24 is only the actual effort of iteration 5.<br>
*a) sai: 24 chỉ là effort thực tế của iteration 5.*

b) is wrong: 24.75 = (25.5 + 24) / 2 uses the estimated values E instead of the actual values A.<br>
*b) sai: 24,75 = (25,5 + 24) / 2, dùng số ước lượng E thay vì số thực tế A.*

c) is wrong: 25 = (21 + 30 + 24) / 3 takes three iterations, while the model uses only two.<br>
*c) sai: 25 = (21 + 30 + 24) / 3, lấy ba iteration trong khi mô hình chỉ dùng hai.*

Nguồn: CTFL v4.0.1, mục 5.1.4
</details>

**Câu 9** · K3 · FL-5.1.5

The table shows test cases of an online learning platform, their priorities (1 = highest) and their dependencies.<br>
*Bảng cho biết các test case của một nền tảng học trực tuyến, độ ưu tiên của chúng (1 = cao nhất) và các phụ thuộc.*

| Test case | Description | Priority | Depends on |
|---|---|---|---|
| T1 | Search courses | 2 | none |
| T2 | Create account | 3 | none |
| T3 | Pay for a course | 1 | T5 |
| T4 | Download invoice | 3 | T3 |
| T5 | Log in | 3 | T2 |
| T6 | Change language | 3 | none |

Which test case will be executed FOURTH?<br>
*Test case nào sẽ được thực thi THỨ TƯ?*

a) T1<br>
*T1*

b) T3<br>
*T3*

c) T4<br>
*T4*

d) T5<br>
*T5*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K3 · FL-5.1.5

a) is correct: T3 (priority 1) needs T5, and T5 needs T2; run T2 → T5 → T3 first, then T1 (priority 2) is the fourth test; after that T4 and T6 (priority 3) (syllabus 5.1.5).<br>
*a) đúng: T3 (priority 1) cần T5, T5 cần T2; chạy T2 → T5 → T3 trước, rồi T1 (priority 2) là test thứ tư; sau đó T4 và T6 (priority 3) (syllabus 5.1.5).*

b) is wrong: T3 is in third position; only if T1 is run first, in the "take the highest-priority test that can run now" manner, does T3 fall to fourth, delaying the priority 1 test.<br>
*b) sai: T3 ở vị trí thứ ba; nếu chạy T1 trước theo kiểu "lấy test priority cao nhất đang chạy được" thì T3 mới rơi vào vị trí thứ tư, làm chậm test priority 1.*

c) is wrong: T4 is priority 3 and runs after T1.<br>
*c) sai: T4 priority 3, chạy sau T1.*

d) is wrong: T5 is in second position.<br>
*d) sai: T5 ở vị trí thứ hai.*

Nguồn: CTFL v4.0.1, mục 5.1.5
</details>

**Câu 10** · K3 · FL-5.1.5

A tester orders five test cases of a concert ticketing system using additional coverage prioritization. An "X" marks a requirement that the test case covers.<br>
*Một tester sắp thứ tự năm test case của một hệ thống bán vé hòa nhạc bằng additional coverage prioritization. Dấu "X" đánh dấu requirement mà test case bao phủ.*

| Test case | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
|---|---|---|---|---|---|---|---|---|
| TC1 | X | X | X | X | | | | |
| TC2 | X | X | | | X | | | |
| TC3 | | | | | X | X | X | |
| TC4 | | | X | | | | | X |
| TC5 | | | | | | X | | |

Which test case will be executed THIRD?<br>
*Test case nào sẽ được thực thi THỨ BA?*

a) TC2<br>
*TC2*

b) TC3<br>
*TC3*

c) TC4<br>
*TC4*

d) TC5<br>
*TC5*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · FL-5.1.5

c) is correct: TC1 has the highest coverage (4), so it runs first, leaving R5–R8 uncovered; round 2: TC3 adds 3 (R5, R6, R7), TC2, TC4 and TC5 add 1 each, so TC3 is chosen; R8 remains; round 3: only TC4 adds R8, so TC4 runs third (syllabus 5.1.5, additional coverage).<br>
*c) đúng: TC1 phủ nhiều nhất (4) nên chạy đầu, còn chưa phủ R5–R8; lượt 2: TC3 thêm 3 (R5, R6, R7), TC2, TC4, TC5 mỗi test thêm 1, chọn TC3; còn R8; lượt 3: chỉ TC4 thêm được R8, nên TC4 chạy thứ ba (syllabus 5.1.5, additional coverage).*

a) is wrong: TC2 has a total coverage of 3 (equal to TC3), so it is easy to choose if you order by total only; with additional coverage it adds only R5 after TC1, and 0 after TC3.<br>
*a) sai: TC2 có tổng coverage 3 (bằng TC3) nên dễ bị chọn nếu chỉ xếp theo tổng; theo additional coverage, sau TC1 nó chỉ thêm R5, sau TC3 thì thêm 0.*

b) is wrong: TC3 runs second.<br>
*b) sai: TC3 chạy thứ hai.*

d) is wrong: TC5 covers only R6, already covered by TC3, so it adds 0.<br>
*d) sai: TC5 chỉ phủ R6, đã được TC3 phủ, thêm 0.*

Nguồn: CTFL v4.0.1, mục 5.1.5
</details>

<details><summary>Bảng đáp án / Answer key</summary>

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
