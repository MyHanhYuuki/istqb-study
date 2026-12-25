# Khái niệm CTFL ở dự án thật và ở đề thi

So sánh cách các khái niệm của syllabus xuất hiện ở dự án thật với cách đề thi hỏi, để không mang thói quen dự án vào bài thi.

- **Nhãn chung**: mọi cột "Thực tế" là **kinh nghiệm thực tế (không phải nội dung syllabus)**
- **Cột "Khi thi"**: luôn theo syllabus CTFL v4.0.1, ghi mục để đối chiếu
- **Nguyên tắc**: thực tế làm khác cũng không sao, nhưng khi chọn đáp án thì chọn theo syllabus
- **Liên quan**: [lỗi hay sai](loi-hay-sai.md) · [lý thuyết theo chương](../ly-thuyet/README.md)

## Từ ngữ ở dự án khác từ ngữ của syllabus

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** các từ dưới đây hay dùng ở công ty, nhưng trong đề phải quy về thuật ngữ syllabus.

| Ở dự án hay nói | Trong đề / syllabus | Ghi chú |
|---|---|---|
| "QA" (chức danh của tester) | Testing ≠ quality assurance | QA trong syllabus là cách tiếp cận theo quy trình, phòng ngừa, trách nhiệm của mọi người (1.2.2) |
| "Bug" | Defect (còn gọi fault, bug) | Một số chỗ dùng "bug" cho cả failure; đề phân biệt rõ (1.2.3) |
| "Retest" | Confirmation testing | Đề dùng chữ confirmation testing (2.2.3) |
| "Unit test" | Component testing (còn gọi unit testing) | (2.2.1) |
| "Integration test" chung chung | Component integration testing hoặc system integration testing | Phải xem đang test giao tiếp giữa component hay với hệ thống ngoài (2.2.1) |
| "E2E test" | Tầng trên của test pyramid; thường gần system test | Syllabus nêu tên tầng có thể khác nhau (5.1.6) |
| "Sanity test" | Không có trong syllabus | Đề dùng "smoke test", vd smoke test pass là entry criteria (5.1.3) |
| "Bug report", "ticket" | Defect report | ISO/IEC/IEEE 29119-3 gọi là incident report (5.5) |
| "Code review", "PR review" | Một loại review (informal đến technical tùy cách làm) | Đề hỏi loại review theo đặc điểm, không theo tên công ty đặt (3.2.4) |
| "Lint", "quét code" | Static analysis | Là static testing, không chạy code (3.1) |

## Bảng đối chiếu theo chương

### Chương 1

| Khái niệm | Thực tế hay thấy (kinh nghiệm) | Khi thi (syllabus) |
|---|---|---|
| 7 nguyên tắc | Ít ai nhắc tên nguyên tắc; "test hết" vẫn hay bị yêu cầu khi gần release | Exhaustive testing là không thể; dùng technique, prioritization, risk-based testing để tập trung (1.3) |
| Test process | Các hoạt động bị gộp: analysis, design, implementation thường làm cùng lúc khi viết test case | Vẫn phân biệt 7 nhóm hoạt động và task của từng nhóm; thực tế lặp, song song là đúng với syllabus (1.4.1) |
| Testware | Nhiều đội chỉ có test case trên công cụ quản lý test và vài trang wiki | Đề hỏi work product thuộc hoạt động nào, vd test charter thuộc test design, test log thuộc test execution (1.4.3) |
| Traceability | Liên kết requirement ↔ test case ↔ defect trong công cụ quản lý; hay bị bỏ khi gấp | Giá trị: đánh giá coverage, phân tích tác động thay đổi, audit, báo cáo dễ hiểu (1.4.4) |
| Vai trò | "Test lead" vừa quản lý vừa viết test | Một người có thể giữ cả test management role và testing role (1.4.5) |
| Independence | Dev tự test component, tester test system, PO / khách hàng duyệt | Đúng mô hình nhiều mức độc lập của syllabus; nhớ cả nhược điểm: cô lập, dev mất trách nhiệm, tester bị coi là nút thắt (1.5.3) |
| Whole team | Đội Scrum cùng chịu trách nhiệm chất lượng, ngồi chung kênh chat | Không phải lúc nào cũng phù hợp, vd safety-critical cần độc lập cao (1.5.2) |

### Chương 2

| Khái niệm | Thực tế hay thấy (kinh nghiệm) | Khi thi (syllabus) |
|---|---|---|
| SDLC | "Agile" trên giấy, thực tế lai waterfall | Đề hỏi tác động của từng loại mô hình: tuần tự thì dynamic test muộn; Agile thì tài liệu nhẹ, automation nhiều, test thủ công thiên về experience-based (2.1.1) |
| TDD / BDD / ATDD | BDD thường chỉ còn là viết Gherkin cho automation | TDD: test trước, code, refactor; ATDD: test từ acceptance criteria; BDD: Given/When/Then dễ hiểu cho stakeholder, tự động hóa được (2.1.3) |
| DevOps / CI | Pipeline chạy unit test và quét code mỗi lần merge | Lợi ích và rủi ro theo 2.1.4; vẫn cần test thủ công từ góc nhìn user |
| Shift left | Tester được mời review story trong refinement | Shift left không có nghĩa bỏ test giai đoạn sau; cần stakeholder đồng thuận (2.1.5) |
| Retrospective | Hay thành buổi than phiền, không ai theo dõi hành động | Kết quả nên ghi lại, thường nằm trong test completion report; cải tiến phải được theo dõi (2.1.6) |
| Acceptance test | PO bấm thử trên staging là xong "UAT" | Có nhiều dạng: UAT, operational, contractual, regulatory, alpha, beta; lý tưởng do user dự kiến thực hiện (2.2.1) |
| Maintenance | Hotfix đẩy thẳng production, test sơ sài | Trigger: modification, upgrade / migration, retirement; phạm vi theo risk, kích thước hệ thống, kích thước thay đổi (2.3) |

### Chương 3

| Khái niệm | Thực tế hay thấy (kinh nghiệm) | Khi thi (syllabus) |
|---|---|---|
| Review | Review qua comment trên tài liệu, ít khi họp đủ vai trò | Đề hỏi quy trình 5 hoạt động, 6 vai trò, 4 loại review theo đặc điểm (3.2.2–3.2.4) |
| Static analysis | Công cụ chạy trong CI, cảnh báo nhiều nên bị tắt bớt | Tìm defect trước dynamic test, ít công sức, đánh giá cả maintainability và security (3.1) |
| Yếu tố thành công | Review cả tài liệu 80 trang một lần | Review từng phần nhỏ; mục tiêu rõ; không dùng review để đánh giá người (3.2.5) |

### Chương 4

| Khái niệm | Thực tế hay thấy (kinh nghiệm) | Khi thi (syllabus) |
|---|---|---|
| EP / BVA | Dùng tự nhiên cho form nhập liệu, ít ai ghi rõ partition | Phải đếm đúng coverage item, nhớ invalid partition, phân biệt 2-value / 3-value (4.2.1, 4.2.2) |
| Decision table | Dùng cho rule giá, khuyến mãi; hay rút gọn bằng cảm tính | Coverage item là cột feasible; thuật toán rút gọn nằm ngoài syllabus (4.2.3) |
| State transition | Trạng thái đơn hàng, tài khoản; ít khi test invalid transition | Ba tiêu chí: all states, valid transitions (0-switch), all transitions (4.2.4) |
| Statement / branch | Công cụ báo "% coverage" mà không nói là loại nào | Đề phân biệt rõ; branch subsumes statement (4.3) |
| Exploratory | "Test tự do" không ghi chép | Có thể theo session-based: time box, test charter, debriefing (4.4.2) |
| Checklist | Checklist dài, không cập nhật | Checklist nên cập nhật theo phân tích defect, không quá dài, không chứa mục kiểm tự động được (4.4.3) |
| User story / AC | Story viết một dòng, AC bổ sung sau khi dev xong | 3 C (Card, Conversation, Confirmation), INVEST; AC dạng scenario-oriented hoặc rule-oriented (4.5.1, 4.5.2) |
| ATDD | Test case viết sau khi code xong | Test case viết **trước** khi làm story, bắt đầu bằng specification workshop; positive trước, rồi negative, rồi non-functional (4.5.3) |

### Chương 5

| Khái niệm | Thực tế hay thấy (kinh nghiệm) | Khi thi (syllabus) |
|---|---|---|
| Test plan | Một trang wiki ngắn hoặc không có | Đề hỏi mục đích và nội dung điển hình của test plan (5.1.1) |
| Entry / exit | Definition of Done có nhưng ít khi kiểm | Phân biệt ví dụ entry và exit; hết thời gian / ngân sách là exit hợp lệ nếu stakeholder chấp nhận rủi ro (5.1.3) |
| Estimation | Story point bằng Planning Poker, ít khi đo lại | 4 kỹ thuật: ratios, extrapolation, Wideband Delphi (Planning Poker là biến thể), three-point (5.1.4) |
| Prioritization | Chạy theo cảm giác hoặc theo thứ tự trong công cụ | Risk-based, coverage-based, requirements-based; tôn trọng dependency và nguồn lực (5.1.5) |
| Test pyramid | Nhiều dự án thành "kem ốc quế ngược": E2E nhiều, unit ít | Tầng dưới nhỏ, cô lập, nhanh, số lượng nhiều; tầng trên chậm, ít (5.1.6) |
| Risk | Risk matrix có trong slide kick-off rồi bị quên | Risk level từ likelihood và impact; định lượng là phép nhân, định tính dùng risk matrix (5.2.1, 5.2.3) |
| Report | Dashboard tự động thay cho báo cáo | Đề hỏi nội dung progress report và completion report, và chọn kênh truyền đạt phù hợp người nhận (5.3.2, 5.3.3) |
| Configuration management | Mọi thứ trong Git là xong | CM cho cả testware: định danh, version, theo dõi thay đổi, baseline (5.4) |
| Defect report | Severity và priority bị dùng lẫn; thiếu expected result | Đủ các mục: ID, tiêu đề, ngày, tác giả, test object và môi trường, context, bước tái hiện, expected / actual, severity, priority, status, references (5.5) |

### Chương 6

| Khái niệm | Thực tế hay thấy (kinh nghiệm) | Khi thi (syllabus) |
|---|---|---|
| Test tool | Chỉ nghĩ tới tool automation | Mọi tool hỗ trợ test đều tính, kể cả spreadsheet (6.1) |
| Automation | Kỳ vọng "tự động hết, bỏ tester thủ công"; script hỏng liên tục | Lợi ích và rủi ro theo 6.2: kỳ vọng phi thực tế, ước lượng sai chi phí bảo trì, phụ thuộc vendor, phụ thuộc quá mức vào tool |

## Khi thực tế và đề thi lệch nhau

1. Nhận ra lựa chọn mô tả đúng **cách công ty làm** nhưng trái với syllabus: loại.
2. Chọn lựa chọn dùng **đúng chữ** của syllabus, kể cả khi nghe lý thuyết.
3. Ghi câu đó vào [sổ tay lỗi sai](../so-tay-loi-sai.md) với lý do "thói quen dự án".

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** người có nhiều năm đi làm hay mất điểm ở Ch1, Ch2, Ch5 vì trả lời theo thói quen; người mới thì hay mất điểm ở K3 Ch4 vì thiếu luyện tính.
