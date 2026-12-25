# Tóm tắt 1 trang mỗi chương CTFL v4.0.1

Mỗi chương gói trong một trang: bảng và sơ đồ cho các ý hay ra đề, ghi mục syllabus để tra lại.

- **Chứng chỉ**: CTFL v4.0.1
- **Chương**: 1–6
- **LO**: FL-1.1.1 → FL-6.2.1 (64 LO)
- **Loại**: ôn nhanh
- **Thời gian**: ≈ 30 phút
- **Nguồn**: syllabus CTFL v4.0.1; số câu theo Exam Structure Tables v1.21
- **Dùng khi**: ôn cuối mỗi buổi, ôn trước đề mẫu, 24 giờ trước khi thi
- **Chi tiết**: [lý thuyết theo chương](../ly-thuyet/README.md) · [công thức](cong-thuc.md) · [lỗi hay sai](../kinh-nghiem/loi-hay-sai.md)
- **Diễn giải**: câu nhớ và cách gom nhóm là lời của mình, không phải chữ syllabus

## Chương 1: Fundamentals of Testing (8 câu: K1 2 · K2 6)

**Test objectives điển hình** (1.1.1): đánh giá work product · gây failure và tìm defect · bảo đảm coverage cần thiết · giảm risk chất lượng kém · verify requirement · verify tuân thủ hợp đồng, luật, quy định · cung cấp thông tin để stakeholder quyết định · tạo niềm tin vào chất lượng · validate test object hoạt động như stakeholder mong đợi.

| # | Nguyên tắc (1.3) | Ý chính |
|---|---|---|
| 1 | Testing shows the presence, not the absence of defects | Không chứng minh được hết defect |
| 2 | Exhaustive testing is impossible | Dùng technique, prioritization, risk-based testing |
| 3 | Early testing saves time and money | Static và dynamic test bắt đầu càng sớm càng tốt |
| 4 | Defects cluster together | Pareto; đầu vào cho risk-based testing |
| 5 | Tests wear out | Lặp lại test cũ kém hiệu quả dần; trừ regression tự động |
| 6 | Testing is context dependent | Không có một cách test cho mọi nơi |
| 7 | Absence-of-defects fallacy | Hết defect chưa chắc hệ thống đáp ứng nhu cầu; cần validation |

```mermaid
flowchart LR
    P["Test planning"] --> A["Test analysis: test cái gì"]
    A --> D["Test design: test thế nào"]
    D --> I["Test implementation"]
    I --> E["Test execution"]
    E --> C["Test completion"]
    MC["Test monitoring và test control"] -.-> P
    MC -.-> A
    MC -.-> D
    MC -.-> I
    MC -.-> E
    MC -.-> C
```

| Hoạt động (1.4.1, 1.4.3) | Testware chính |
|---|---|
| Planning | Test plan, test schedule, risk register, entry / exit criteria |
| Monitoring và control | Test progress report, control directive, thông tin risk |
| Analysis | Test condition (đã ưu tiên), defect report về test basis |
| Design | Test case, test charter, coverage item, yêu cầu test data và môi trường |
| Implementation | Test procedure, test script, test suite, test data, lịch chạy, stub, driver, simulator |
| Execution | Test log, defect report |
| Completion | Test completion report, action item cải tiến, lessons learned, change request |

- **Error → defect → failure**; root cause là lý do gốc (1.2.3).
- **Testing** product-oriented, corrective; **QA** process-oriented, preventive (1.2.2).
- **Vai trò** (1.4.5): test management (planning, monitoring, control, completion) · testing (analysis, design, implementation, execution).
- **Độc lập** (1.5.3): author → đồng nghiệp cùng đội → tester ngoài đội trong tổ chức → tester ngoài tổ chức.
- **Whole team** (1.5.2): ai đủ kỹ năng cũng làm được việc, mọi người chịu trách nhiệm chất lượng.

## Chương 2: Testing Throughout the SDLC (6 câu: K1 2 · K2 4)

| Test-first (2.1.3) | Điểm nhận diện |
|---|---|
| TDD | Test trước, code cho pass, rồi refactor; dẫn dắt việc code |
| ATDD | Test từ acceptance criteria, viết trước khi làm phần đó |
| BDD | Hành vi viết bằng ngôn ngữ tự nhiên dạng Given/When/Then, chuyển thành test tự động |

| Test level (2.2.1) | Tập trung | Thường do ai |
|---|---|---|
| Component (unit) | Component riêng lẻ, cần test harness / unit test framework | Developer |
| Component integration | Giao tiếp giữa các component; phụ thuộc chiến lược tích hợp | Developer (theo ví dụ ở 1.5.3) |
| System | Hành vi toàn hệ thống, functional end-to-end và non-functional | Có thể là đội test độc lập |
| System integration | Giao tiếp với hệ thống và dịch vụ bên ngoài | Đội test |
| Acceptance | Validation, sẵn sàng triển khai; UAT, operational, contractual, regulatory, alpha, beta | Lý tưởng là user dự kiến |

- **Test type** (2.2.2): functional ("làm gì") · non-functional ("làm tốt thế nào", ISO 25010) · black-box (theo đặc tả) · white-box (theo cấu trúc); cả 4 dùng được ở mọi level.
- **Confirmation** kiểm defect đã sửa; **regression** kiểm thay đổi không gây hậu quả xấu (2.2.3).
- **Shift left** (2.1.5): review đặc tả, viết test trước code, CI / CD, static analysis trước dynamic test, non-functional từ component level.
- **DevOps** (2.1.4): phản hồi nhanh, CI thúc đẩy shift left, môi trường ổn định, giảm test thủ công lặp lại; rủi ro: phải dựng pipeline, duy trì tool CI / CD, automation tốn nguồn lực.
- **Maintenance trigger** (2.3): modification · upgrade / migration · retirement.

## Chương 3: Static Testing (4 câu: K1 2 · K2 2)

```mermaid
flowchart LR
    P["Planning"] --> I["Review initiation"] --> IR["Individual review"] --> CA["Communication and analysis"] --> FR["Fixing and reporting"]
```

| Loại review (3.2.4) | Người dẫn | Mục tiêu chính | Độ formal |
|---|---|---|---|
| Informal review | | Phát hiện anomaly | Thấp nhất, không quy trình định nghĩa |
| Walkthrough | Author | Nhiều: đánh giá, đào tạo, đồng thuận, ý tưởng, phát hiện anomaly | |
| Technical review | Moderator | Đồng thuận, quyết định vấn đề kỹ thuật | |
| Inspection | (author không được làm review leader / scribe) | Tìm tối đa anomaly, thu metrics | Cao nhất, đủ quy trình |

- **Vai trò** (3.2.3): manager · author · moderator (facilitator) · scribe (recorder) · reviewer · review leader.
- **Static vs dynamic** (3.1.3): static tìm defect trực tiếp, dùng cho work product không chạy được; dynamic gây failure.
- **Giá trị** (3.1.2): tìm defect sớm, tìm được defect dynamic không tìm được (code không tới được), tạo hiểu biết chung, giảm tổng chi phí.
- **Thành công** (3.2.5): mục tiêu rõ, đúng loại review, review phần nhỏ, đủ thời gian chuẩn bị, quản lý ủng hộ, đào tạo, không đánh giá người.

## Chương 4: Test Analysis and Design (11 câu: K2 6 · K3 5)

```mermaid
flowchart TD
    Q{"Dựa vào đâu để thiết kế test?"} -- "Đặc tả hành vi" --> BB["Black-box: EP, BVA, decision table, state transition"]
    Q -- "Cấu trúc bên trong" --> WB["White-box: statement, branch"]
    Q -- "Kinh nghiệm tester" --> EB["Experience-based: error guessing, exploratory, checklist"]
    Q -- "Cộng tác với business" --> CB["Collaboration-based: user story, acceptance criteria, ATDD"]
```

| Kỹ thuật | Coverage item | Câu nhớ |
|---|---|---|
| EP (4.2.1) | Partition, cả invalid | Mỗi partition một test là đủ |
| BVA 2-value (4.2.2) | Biên + hàng xóm ở partition kề | Bắt tay qua ranh giới |
| BVA 3-value (4.2.2) | Biên + hai hàng xóm | Nhớ bỏ trùng |
| Decision table (4.2.3) | Cột feasible | Bỏ cột infeasible |
| State transition (4.2.4) | State / valid transition / mọi ô của state table | All states < valid < all transitions |
| Statement (4.3.1) | Executable statement | Không bảo đảm mọi nhánh |
| Branch (4.3.2) | Branch, có và không điều kiện | Branch ⇒ statement |

- **White-box** (4.3.3): xét cả phần cài đặt, dùng được khi đặc tả mơ hồ; yếu với defect do **thiếu** requirement.
- **Error guessing** (4.4.1): dựa trên lịch sử, lỗi dev hay mắc, failure ở ứng dụng tương tự; fault attack.
- **Exploratory** (4.4.2): thiết kế, chạy, đánh giá cùng lúc; session-based với time box, test charter, debriefing.
- **Checklist-based** (4.4.3): item dạng câu hỏi, kiểm riêng lẻ được; cập nhật theo phân tích defect.
- **User story** (4.5.1): 3 C (Card, Conversation, Confirmation) · INVEST.
- **Acceptance criteria** (4.5.2): scenario-oriented (Given/When/Then) hoặc rule-oriented (danh sách, bảng input-output).
- **ATDD** (4.5.3): specification workshop → viết test case → positive, rồi negative, rồi non-functional; không vượt ngoài story.

## Chương 5: Managing the Test Activities (9 câu: K1 1 · K2 5 · K3 3)

| Testing quadrants (5.1.7) | Support the team | Critique the product |
|---|---|---|
| **Business facing** | Q2: functional test, example, user story test, prototype UX, API test, simulation | Q3: exploratory, usability, UAT (thường thủ công) |
| **Technology facing** | Q1: component, component integration test (tự động, trong CI) | Q4: smoke test, non-functional trừ usability (thường tự động) |

```mermaid
flowchart TB
    T["Tầng trên: E2E / UI, ít, chậm, mỗi test phủ phần chức năng lớn"] --- M["Tầng giữa: service / integration"] --- B["Tầng dưới: unit / component, nhiều, nhanh, cô lập"]
```

- **Test plan** (5.1.1): context · giả định và ràng buộc · stakeholder · communication · risk register · test approach · ngân sách và lịch.
- **Entry / exit** (5.1.3): entry = điều kiện để bắt đầu (DoR); exit = điều kiện để xong (DoD).
- **Estimation** (5.1.4): ratios · extrapolation · Wideband Delphi (Planning Poker) · three-point E = (a + 4m + b) / 6, SD = (b − a) / 6.
- **Prioritization** (5.1.5): risk-based · coverage-based (additional coverage) · requirements-based; dependency đi trước.
- **Risk** (5.2): risk level = likelihood × impact; risk analysis = identification + assessment; risk control = mitigation + monitoring.
- **Project risk**: tổ chức, con người, kỹ thuật, nhà cung cấp; **product risk**: đặc tính chất lượng (5.2.2).
- **Ứng phó product risk** (5.2.4): mitigation bằng testing, chấp nhận, chuyển giao, contingency plan.
- **Monitoring / control / completion** (5.3): thu thông tin → control directive → tổng kết ở mốc dự án.
- **Metrics** (5.3.1): project progress · test progress · product quality · defect · risk · coverage · cost.
- **Report** (5.3.2): progress report định kỳ, hỗ trợ control; completion report một lần, theo mẫu.
- **CM** (5.4): định danh, version, theo dõi thay đổi, baseline cho mọi configuration item, cả testware.
- **Defect report** (5.5): ID · tiêu đề · ngày, tổ chức, tác giả · test object và môi trường · context · mô tả và bước tái hiện · expected / actual · severity · priority · status · references.

## Chương 6: Test Tools (2 câu: K1 1 · K2 1)

| Loại tool (6.1) | Hỗ trợ |
|---|---|
| Test management | Quản lý SDLC, requirement, test, defect, configuration |
| Static testing | Review và static analysis |
| Test design và test implementation | Sinh test case, test data, test procedure |
| Test execution và test coverage | Chạy test tự động, đo coverage |
| Non-functional testing | Test khó hoặc không thể làm thủ công |
| DevOps | Delivery pipeline, build tự động, CI / CD |
| Collaboration | Giao tiếp |
| Scalability và chuẩn hóa triển khai | Máy ảo, container |
| Tool khác | Kể cả spreadsheet |

| Lợi ích automation (6.2) | Rủi ro automation (6.2) |
|---|---|
| Bớt việc thủ công lặp lại | Kỳ vọng phi thực tế |
| Nhất quán, lặp lại được, tránh lỗi người | Ước lượng sai thời gian, chi phí, công bảo trì script |
| Đánh giá khách quan (coverage) | Dùng tool khi test thủ công hợp hơn |
| Dễ lấy thông tin cho quản lý, báo cáo | Phụ thuộc tool quá mức, bỏ tư duy phản biện |
| Rút ngắn thời gian chạy, phản hồi sớm | Phụ thuộc vendor; open-source bị bỏ rơi |
| Tester có thêm thời gian thiết kế test tốt hơn | Không tương thích nền tảng; không đạt quy định / chuẩn an toàn |
