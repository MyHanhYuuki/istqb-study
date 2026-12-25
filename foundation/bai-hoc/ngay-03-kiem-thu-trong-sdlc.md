# Ngày 3: kiểm thử trong vòng đời phát triển (Ch2)

Giáo án buổi 3: học SDLC ảnh hưởng tới test thế nào, thực hành tốt, test-first, DevOps, shift left, retrospective, rồi test level, test type, confirmation / regression và maintenance testing.

- **Chứng chỉ**: CTFL v4.0.1
- **Chương**: 2
- **LO**: FL-2.1.1 → FL-2.3.1 (10 LO: K1 2 · K2 8)
- **Loại**: lý thuyết
- **Thời gian**: ≈ 120 phút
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
| Regression testing | Xác nhận thay đổi (kể cả bản sửa) không gây hậu quả xấu ở chỗ khác: cùng component, component khác, hệ thống kết nối, cả môi trường; làm impact analysis trước; rất hợp để automation | FL-2.2.3 |
| Maintenance testing | Test thay đổi trên hệ thống **đang vận hành**: kiểm thay đổi thành công và regression ở phần không đổi | FL-2.3.1 |
| Phạm vi maintenance testing | Phụ thuộc mức risk của thay đổi, kích thước hệ thống, kích thước thay đổi | FL-2.3.1 |
| 3 nhóm trigger | Modification (enhancement, sửa lỗi, hot fix) · upgrade / migration môi trường vận hành (kể cả chuyển đổi dữ liệu) · retirement (lưu trữ dữ liệu, khôi phục) | FL-2.3.1 |

## Giải thích chi tiết

Mỗi chủ đề dưới đây là một khái niệm hoặc cặp khái niệm hay ra đề của buổi hôm nay, đọc sau bảng "Điểm phải nhớ" và trước khi làm kiểm tra cuối buổi.

### TDD, ATDD và BDD khác nhau thế nào (FL-2.1.3)

Theo syllabus CTFL v4.0.1 mục 2.1.3, cả ba đều là test-first (test được định nghĩa trước khi viết code để dẫn dắt việc phát triển), nhưng mỗi cách lấy test từ một nguồn khác nhau:
- **TDD** nói về việc **test case dẫn dắt việc code** ở mức code.
- **ATDD** nói về việc **test sinh từ acceptance criteria** trong lúc thiết kế hệ thống.
- **BDD** nói về việc **mô tả hành vi mong muốn bằng ngôn ngữ tự nhiên đơn giản**, rồi chuyển tự động thành test chạy được.

| | **TDD** | **ATDD** | **BDD** |
|---|---|---|---|
| Ý chính | Dẫn dắt việc code bằng test case, thay cho thiết kế phần mềm dài dòng | Lấy test từ acceptance criteria, như một phần của quá trình thiết kế hệ thống | Diễn đạt hành vi mong muốn bằng test case viết bằng ngôn ngữ tự nhiên dễ hiểu với stakeholder |
| Vấn đề nằm ở | Code: viết đúng và gọn từng phần nhỏ | Phần ứng dụng sắp làm có đáp ứng acceptance criteria không | Mọi stakeholder hiểu chung hành vi của ứng dụng |
| Cách xử lý / dùng khi nào theo syllabus | Viết test trước → viết code cho test pass → refactor cả test và code | Viết test trước khi phát triển phần ứng dụng tương ứng (chi tiết ở 4.5.3, ngày 7) | Thường dùng dạng Given / When / Then; test case sau đó được chuyển tự động thành test chạy được |
| Ngoại lệ / lưu ý syllabus nêu | Cả ba áp dụng nguyên tắc early testing, theo shift left, hỗ trợ mô hình iterative | Như cột trái | Test của cả ba có thể giữ lại làm automated test cho lần sửa, refactor sau |
| Nguồn gốc / ví dụ syllabus dẫn | Beck 2003 | Gärtner 2011 | Chelimsky 2010 |

**Ví dụ để phân biệt:**
- Developer viết unit test cho hàm tính phí vận chuyển, chạy thấy fail, viết hàm cho pass rồi dọn code → đó là **TDD**.
- Trong buổi refinement, nhóm lấy acceptance criteria "đơn trên 300.000 đ được miễn phí ship" để viết test trước khi làm tính năng → đó là **ATDD**.
- Nhóm viết "Given giỏ hàng 350.000 đ, When khách thanh toán, Then phí ship bằng 0" rồi tool chuyển thành test tự động → đó là **BDD**.

**Mẹo nhận ra trong đề thi:**
- Đề nói "refactor", "unit", "directs the coding" → **TDD**.
- Đề nói "acceptance criteria", "system design process" → **ATDD**.
- Đề nói "Given / When / Then", "natural language", "behavior", "easy to understand by stakeholders" → **BDD**.
- **Bẫy:** đề mẫu A câu 10 hỏi về ATDD; lựa chọn có Given / When / Then và lựa chọn "dựa trên hành vi mong muốn, dễ hiểu" là BDD, lựa chọn "test mức component, hướng code" là TDD; chỉ "test tạo từ acceptance criteria để dẫn dắt phát triển" là ATDD.
- **Bẫy:** đề mẫu B câu 11, C câu 10, D câu 10 trộn tên thật với tên tự chế (vd "Coverage-Driven", "Integration Test-Driven", "Performance-Driven Development"); chỉ chọn TDD, ATDD hoặc BDD.

Nguồn: Syllabus CTFL v4.0.1, mục 2.1.3; đề mẫu A câu 10, B câu 11, C câu 10, D câu 10.

### Shift left hiểu thế nào (FL-2.1.5)

Theo syllabus CTFL v4.0.1 mục 2.1.5, shift left là tên gọi khác của nguyên tắc early testing (1.3): làm testing sớm hơn trong SDLC.

| Khía cạnh | Giải thích |
|---|---|
| Định nghĩa | Test sớm hơn, vd không chờ code xong hay component được tích hợp mới test |
| Không có nghĩa là | Bỏ qua test ở giai đoạn sau của SDLC |
| Thực hành tốt syllabus nêu | Review đặc tả theo góc nhìn tester (tìm chỗ mơ hồ, thiếu, mâu thuẫn) · viết test case trước code, chạy code trong test harness lúc đang code · dùng CI, tốt hơn nữa là CD, có phản hồi nhanh và automated component test đi kèm code khi commit · static analysis source code trước dynamic testing hoặc trong quy trình tự động · làm non-functional testing từ component test level khi có thể |
| Chi phí | Có thể tốn thêm đào tạo, effort, chi phí ở đầu, nhưng được kỳ vọng tiết kiệm về sau |
| Điều kiện | Stakeholder phải được thuyết phục và đồng thuận với khái niệm này |
| Liên quan | TDD, ATDD, BDD đều theo shift left (2.1.3); CI trong DevOps thúc đẩy shift left (2.1.4) |
| Ngoại lệ | Syllabus không nêu ngoại lệ |

**Ví dụ từng bước (app ví điện tử):**
- Tester review đặc tả chuyển tiền, chỉ ra chưa nói hạn mức mỗi ngày → shift left (review đặc tả).
- Developer viết component test cho hàm kiểm hạn mức trước khi viết hàm → shift left (test trước code).
- Mỗi lần commit, CI chạy static analysis và automated component test → shift left (CI, static analysis trước dynamic).
- Đo thời gian phản hồi của component tính phí ngay ở component testing → shift left (non-functional sớm).
- Cuối release, đội test vẫn làm system testing đầy đủ → đúng tinh thần shift left: thêm test sớm, không bỏ test muộn.

**Mẹo nhận ra trong đề thi:**
- Đề nói "earlier", "before the code is written", "review requirements", "static analysis before dynamic testing", "performance test at component level" → **shift left**.
- **Bẫy:** đề mẫu A câu 11 hỏi cái NOT phải shift left; đáp án là viết test script trước khi dựng quy trình configuration management (theo giải thích đề, test script phải nằm dưới configuration management nên làm trước là vô nghĩa); review requirement sớm, viết component test trước code, test performance ở component testing đều là shift left.
- **Bẫy:** đề mẫu C câu 11 hỏi mô tả đúng nhất; đáp án là đưa hoạt động test lên sớm hơn khi có lợi về chi phí để giảm tổng chi phí chất lượng; các lựa chọn "tự động hóa hoạt động bên trái", "tester rảnh thì tự động hóa regression", "đào tạo tester để tự động hóa nhiều hơn về sau" đều lệch ý.
- **Bẫy:** lựa chọn kiểu "shift left nên bỏ bớt system testing" là sai vì syllabus nói rõ không được bỏ test muộn.

Nguồn: Syllabus CTFL v4.0.1, mục 1.3, 2.1.3, 2.1.5; đề mẫu A câu 11, C câu 11.

### Component integration testing và system integration testing khác nhau thế nào (FL-2.2.1)

Theo syllabus CTFL v4.0.1 mục 2.2.1, hai level cùng có chữ "integration" nhưng trả lời hai câu hỏi khác nhau:
- **Component integration testing** nói về giao tiếp **giữa các component bên trong** một hệ thống.
- **System integration testing** nói về giao tiếp **giữa hệ thống đang test với hệ thống khác và dịch vụ bên ngoài**.

| | **Component integration testing** | **System integration testing** |
|---|---|---|
| Ý chính | Test interface và tương tác giữa các component (còn gọi unit integration testing) | Test interface giữa system under test với hệ thống khác và external service |
| Vấn đề nằm ở | Ranh giới bên trong hệ thống | Ranh giới bên ngoài hệ thống |
| Cách xử lý / dùng khi nào theo syllabus | Phụ thuộc nhiều vào integration strategy: bottom-up, top-down, big-bang | Cần test environment phù hợp, tốt nhất giống môi trường vận hành |
| Ngoại lệ / lưu ý syllabus nêu | Thường do developer làm (ví dụ về nhiều mức độc lập, 1.5.3) | Thường do đội test làm cùng system testing (1.5.3) |
| Nguồn gốc / ví dụ syllabus dẫn | Đề mẫu A câu 13: failure trong giao tiếp giữa các component | Đề mẫu B câu 13: interface với hệ thống ngân hàng bên ngoài |

**Ví dụ để phân biệt:**
- Module giỏ hàng gọi module tính khuyến mãi trong cùng app bán sách, truyền sai mã giảm giá → đó là **component integration testing**.
- Giao diện web của hệ thống nhân sự ghi dữ liệu xuống database của chính hệ thống đó → đó là **component integration testing**.
- App bán sách gọi API cổng thanh toán của ngân hàng và API tính phí của hãng vận chuyển → đó là **system integration testing**.

**Mẹo nhận ra trong đề thi:**
- Đề nói "between components", "integration strategy", "bottom-up / top-down / big-bang", "user interface and database" → **component integration testing**.
- Đề nói "external system", "external service", "third-party", "interface with another system" → **system integration testing**.
- **Bẫy:** đề mẫu B câu 13 hỏi cái gì là system testing; hai lựa chọn nhiễu đều là integration: interface với hệ thống ngân hàng bên ngoài là system integration testing, tương tác giữa UI và database là component integration testing; đáp án là security testing do đội test độc lập làm.
- **Bẫy:** thấy chữ "system" trong "system integration" dễ chọn system testing; system testing là hành vi của **cả** hệ thống, system integration là **chỗ nối** với hệ thống khác.

Nguồn: Syllabus CTFL v4.0.1, mục 1.5.3, 2.2.1; đề mẫu A câu 13, B câu 13.

### Functional testing và non-functional testing khác nhau thế nào (FL-2.2.2)

Theo syllabus CTFL v4.0.1 mục 2.2.2, hai test type này trả lời hai câu hỏi khác nhau:
- **Functional testing** nói về việc hệ thống **làm cái gì**.
- **Non-functional testing** nói về việc hệ thống **làm tốt đến đâu**.

| | **Functional testing** | **Non-functional testing** |
|---|---|---|
| Ý chính | Đánh giá các chức năng component hoặc hệ thống phải thực hiện | Đánh giá các thuộc tính ngoài đặc tính chức năng |
| Vấn đề nằm ở | Functional completeness, functional correctness, functional appropriateness | 8 đặc tính ISO/IEC 25010: performance efficiency, compatibility, usability, reliability, security, maintainability, portability, safety |
| Cách xử lý / dùng khi nào theo syllabus | Áp dụng ở mọi test level, trọng tâm khác nhau | Có khi nên bắt đầu sớm (trong review, component testing); nhiều test dựng lại từ test chức năng, thêm kiểm một ràng buộc non-functional |
| Ngoại lệ / lưu ý syllabus nêu | Syllabus không nêu ngoại lệ | Phát hiện defect non-functional muộn có thể đe dọa thành công dự án; đôi khi cần môi trường rất riêng, vd usability lab |
| Nguồn gốc / ví dụ syllabus dẫn | Syllabus không nêu ví dụ cụ thể | Kiểm một chức năng chạy trong thời gian quy định; kiểm một chức năng chuyển được sang nền tảng mới |

**Ví dụ để phân biệt:**
- Đặt bàn nhà hàng cho 4 người lúc 19:00, kiểm bàn được giữ đúng → đó là **functional testing**.
- Cùng thao tác đặt bàn, kiểm thêm xác nhận về trong 2 giây khi 500 người đặt cùng lúc → đó là **non-functional testing** (performance efficiency), dựng từ test chức năng.
- Kiểm app đặt bàn chạy được trên trình duyệt đời cũ của máy POS → đó là **non-functional testing** (compatibility hoặc portability, tùy cách đề mô tả).

**Mẹo nhận ra trong đề thi:**
- Đề nói "what the system does", "correct result", "calculates", "sorts in order" → **functional testing**.
- Đề nói "within N seconds", "how easily can be changed", "moved to another platform", "how easy to use", "secure" → **non-functional testing**.
- **Bẫy:** đề mẫu D câu 13 dùng cùng một hàm sắp xếp cho cả 4 lựa chọn; chỉ "sắp đúng thứ tự tăng dần" là functional; "xong trong một giây" là performance efficiency, "dễ đổi từ tăng sang giảm" là maintainability, "vẫn đúng khi chuyển từ 32-bit sang 64-bit" là portability (theo giải thích của đề).
- **Bẫy:** test có thao tác chức năng nhưng kèm ràng buộc thời gian, nền tảng vẫn là non-functional; nhìn vào thứ được **đo**, không nhìn thao tác.

Nguồn: Syllabus CTFL v4.0.1, mục 2.2.2; đề mẫu D câu 13.

### Confirmation testing và regression testing khác nhau thế nào (FL-2.2.3)

Theo syllabus CTFL v4.0.1 mục 2.2.3, sau mỗi thay đổi (thêm tính năng hoặc sửa defect) cần cả hai, nhưng chúng trả lời hai câu hỏi khác nhau:
- **Confirmation testing** nói về việc **defect gốc đã được sửa thành công chưa**.
- **Regression testing** nói về việc **thay đổi có gây hậu quả xấu ở chỗ khác không**.

| | **Confirmation testing** | **Regression testing** |
|---|---|---|
| Ý chính | Xác nhận defect gốc đã được sửa | Xác nhận thay đổi, kể cả bản sửa đã qua confirmation testing, không gây hậu quả xấu |
| Vấn đề nằm ở | Phần code đã đổi để sửa defect | Phần không đổi: cùng component, component khác trong hệ thống, hệ thống kết nối, cả môi trường |
| Cách xử lý / dùng khi nào theo syllabus | Tùy risk: chạy lại mọi test từng fail vì defect đó, có thể thêm test mới cho phần code phải đổi khi sửa | Nên làm impact analysis trước để biết phạm vi; rất hợp để automation, nên đưa vào CI |
| Ngoại lệ / lưu ý syllabus nêu | Thiếu thời gian, tiền: có thể chỉ chạy lại các bước tái hiện failure và kiểm failure không còn | Bộ regression chạy nhiều lần và số test thường tăng mỗi iteration, release; automation nên bắt đầu sớm |
| Nguồn gốc / ví dụ syllabus dẫn | Cần ở mọi test level nếu có sửa defect ở level đó | Cần ở mọi test level nếu có thay đổi ở level đó |

**Ví dụ từng bước (bảng lịch sử chạy test, tự đặt):**
- Lần chạy 1: T1 pass, T2 fail, T3 pass. Dev sửa defect của T2, ra bản mới.
- Lần chạy 2: T2 chạy lại vì lần trước fail → **confirmation**; T1, T3 chạy lại dù lần trước pass → **regression**. Kết quả: T2 pass, T3 fail.
- Lần chạy 3: T3 chạy lại vì lần 2 fail → **confirmation**; T1, T2 lần 2 đều pass → **regression**.
- Quy tắc rút ra: một test ở lần chạy sau là confirmation nếu **ngay lần trước nó fail**, là regression nếu **ngay lần trước nó pass**.

**Mẹo nhận ra trong đề thi:**
- Đề nói "defect has been fixed", "rerun the failed test", "reproduce the failure" → **confirmation testing**.
- Đề nói "unchanged parts", "adverse effects", "side effects", "impact analysis", "automated regression suite" → **regression testing**.
- **Bẫy:** đề mẫu A câu 14 cho bảng 3 lần chạy của 3 test case; áp quy tắc trên để tách lần chạy nào là regression, đừng đếm mọi lần chạy lại là regression.
- **Bẫy:** đề mẫu B câu 14: đáp án là regression lo hậu quả xấu ở code không đổi, confirmation lo code đã đổi; lựa chọn "regression kiểm môi trường vận hành không đổi" và lựa chọn tráo "sửa lỗi thì regression, thêm tính năng thì confirmation" đều sai; số confirmation test cũng tăng theo dự án, không giảm.
- **Bẫy:** đề mẫu C câu 14: phần mềm dẫn đường được cập nhật để sửa lỗi gợi ý đi ngược chiều → confirmation testing **rồi** regression testing, đúng thứ tự đó.

Nguồn: Syllabus CTFL v4.0.1, mục 2.2.3; đề mẫu A câu 14, B câu 14, C câu 14.

### Maintenance testing và maintainability testing khác nhau thế nào (FL-2.3.1, FL-2.2.2)

Theo syllabus CTFL v4.0.1 mục 2.3 và 2.2.2, hai thuật ngữ gần giống chữ nhưng trả lời hai câu hỏi khác nhau:
- **Maintenance testing** nói về việc **test một thay đổi thật** trên hệ thống **đang vận hành**.
- **Maintainability testing** nói về việc **đo hệ thống dễ sửa đổi đến đâu**; đây là một dạng non-functional testing theo đặc tính maintainability của ISO/IEC 25010.

| | **Maintenance testing** | **Maintainability testing** |
|---|---|---|
| Ý chính | Đánh giá thay đổi được triển khai thành công và kiểm regression ở phần không đổi (thường là phần lớn hệ thống) | Đánh giá một đặc tính chất lượng: mức dễ sửa đổi của hệ thống |
| Vấn đề nằm ở | Một thay đổi cụ thể trên hệ thống đã vận hành | Đặc tính của sản phẩm, không cần có thay đổi nào đang diễn ra |
| Cách xử lý / dùng khi nào theo syllabus | Phạm vi phụ thuộc mức risk của thay đổi, kích thước hệ thống, kích thước thay đổi; trigger: modification, upgrade hoặc migration môi trường vận hành, retirement (2.3) | Là một trong 8 đặc tính non-functional (2.2.2); syllabus không mô tả chi tiết cách test |
| Ngoại lệ / lưu ý syllabus nêu | Có thể làm impact analysis **trước** khi thay đổi để quyết định có nên thay đổi không; bảo trì gồm cả release có kế hoạch và hot fix | Syllabus chỉ liệt kê tên đặc tính; ví dụ "dễ đổi từ sắp tăng sang sắp giảm" lấy từ giải thích đề mẫu D câu 13 |
| Nguồn gốc / ví dụ syllabus dẫn | Migration cần test cả môi trường mới và chuyển đổi dữ liệu; retirement có thể cần test lưu trữ, khôi phục dữ liệu | ISO/IEC 25010 |

**Ví dụ để phân biệt:**
- Hệ thống đặt vé tàu đang chạy được chuyển từ máy chủ riêng lên cloud → đó là **maintenance testing** (trigger migration).
- Gỡ chức năng hoàn tiền của hệ thống đổi ngoại tệ đang chạy vì hay trả sai số tiền → đó là **maintenance testing** (trigger modification).
- Đo xem đổi công thức tính thuế trong hệ thống mất bao nhiêu công sửa code → đó là **maintainability testing**.

**Mẹo nhận ra trong đề thi:**
- Đề nói "operational system", "hot fix", "migration", "upgrade platform", "retire", "archive data" → **maintenance testing**.
- Đề nói "how easily can be changed / modified", "difficult to change" → **maintainability testing**.
- **Bẫy:** đề mẫu D câu 14: developer kêu hệ thống khó sửa và tester kiểm lại là maintainability testing, không phải trigger; team đang phát triển user story mới chưa vận hành thì là test tính năng mới rồi regression (theo giải thích đề); bật tùy chọn ngôn ngữ có sẵn không thuộc ba nhóm trigger; chỉ việc gỡ chức năng hoàn tiền là modification.

Nguồn: Syllabus CTFL v4.0.1, mục 2.2.2, 2.3; đề mẫu D câu 13, D câu 14.

## Kiểm tra cuối buổi

10 câu (K1 2 · K2 8), bấm 12 phút. Mỗi LO một câu, nên tỉ lệ K1 thấp hơn đề thật một chút.

**Câu 1** · K2 · FL-2.1.1

A company runs one project using the V-model and another project using Scrum.<br>
*Một công ty chạy một dự án theo V-model và một dự án khác theo Scrum.*

Which of the following is NOT expected to differ between the two projects because of the chosen SDLC?<br>
*Điều nào sau đây KHÔNG được kỳ vọng là khác nhau giữa hai dự án do SDLC được chọn?*

a) The extent of test automation<br>
*Mức độ test automation*

b) The level of detail of the test documentation<br>
*Mức chi tiết của tài liệu test*

c) The role and responsibilities of the testers<br>
*Vai trò và trách nhiệm của tester*

d) The validity of the seven testing principles<br>
*Giá trị áp dụng của bảy nguyên tắc kiểm thử*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-2.1.1

d) is correct: the 7 principles are general guidelines that apply to all testing (syllabus 1.3) and do not depend on the SDLC; syllabus 2.1.1 does not list them among the things affected by the SDLC.<br>
*d) đúng: 7 nguyên tắc là hướng dẫn chung áp dụng cho mọi việc test (syllabus 1.3), không phụ thuộc SDLC; syllabus 2.1.1 không liệt kê chúng trong những thứ bị SDLC ảnh hưởng.*

a), b), c) are wrong: the extent of automation, the level of detail of test documentation, and the role and responsibilities of testers are all in the list of things affected by the SDLC (2.1.1).<br>
*a), b), c) sai: mức automation, mức chi tiết tài liệu test, vai trò và trách nhiệm của tester đều có trong danh sách bị SDLC ảnh hưởng (2.1.1).*

Nguồn: CTFL v4.0.1, mục 2.1.1
</details>

**Câu 2** · K1 · FL-2.1.2

A business analyst is writing the requirements specification of a parking garage access system.<br>
*Một business analyst đang viết requirements specification của một hệ thống kiểm soát ra vào bãi đỗ xe.*

When should the testers start reviewing this specification, in line with the good testing practices that apply to every SDLC?<br>
*Theo các thực hành kiểm thử tốt áp dụng cho mọi SDLC, khi nào tester nên bắt đầu review bản đặc tả này?*

a) Once the specification has been formally approved by all stakeholders<br>
*Khi bản đặc tả đã được mọi stakeholder phê duyệt chính thức*

b) As soon as a draft of the specification is available<br>
*Ngay khi có bản nháp của bản đặc tả*

c) When system test execution starts, so that the review matches the delivered build<br>
*Khi bắt đầu thực thi system test, để việc review khớp với build được giao*

d) After the component tests have been completed<br>
*Sau khi component test đã hoàn tất*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K1 · FL-2.1.2

b) is correct: syllabus 2.1.2 states the good practice: testers take part in reviewing work products as soon as drafts are available, to detect defects early and support shift left.<br>
*b) đúng: syllabus 2.1.2 nêu thực hành tốt: tester tham gia review work product ngay khi có bản nháp, để phát hiện defect sớm, hỗ trợ shift left.*

a) is wrong: waiting for the formally approved version is later than the good practice requires.<br>
*a) sai: chờ bản đã duyệt chính thức là muộn hơn thực hành tốt yêu cầu.*

c) is wrong: reviewing a specification is static testing and can be done very early; there is no need to wait for a build.<br>
*c) sai: review đặc tả là static testing, làm được từ rất sớm, không cần chờ build.*

d) is wrong: it is also an unnecessary wait; in addition, test analysis and design for a level should start during the corresponding development phase.<br>
*d) sai: cũng là chờ muộn không cần thiết; ngoài ra test analysis và design của một level nên bắt đầu ngay trong pha phát triển tương ứng.*

Nguồn: CTFL v4.0.1, mục 2.1.2
</details>

**Câu 3** · K1 · FL-2.1.3

Which test-first approach directs the coding through test cases instead of extensive software design?<br>
*Cách tiếp cận test-first nào dẫn dắt việc viết code bằng test case thay vì bằng thiết kế phần mềm chi tiết?*

a) Acceptance test-driven development (ATDD)<br>
*Acceptance test-driven development (ATDD)*

b) Behavior-driven development (BDD)<br>
*Behavior-driven development (BDD)*

c) Test-driven development (TDD)<br>
*Test-driven development (TDD)*

d) Domain-driven design (DDD)<br>
*Domain-driven design (DDD)*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K1 · FL-2.1.3

c) is correct: syllabus 2.1.3 describes TDD as directing the coding through test cases instead of extensive software design, in a cycle of write test → write code → refactor.<br>
*c) đúng: syllabus 2.1.3 mô tả TDD là dẫn dắt việc code bằng test case thay cho design dài, theo chu trình viết test → viết code → refactor.*

a) is wrong: ATDD derives tests from acceptance criteria as part of the system design process.<br>
*a) sai: ATDD sinh test từ acceptance criteria trong quá trình thiết kế hệ thống.*

b) is wrong: BDD describes behavior in natural language, usually Given / When / Then.<br>
*b) sai: BDD mô tả hành vi bằng ngôn ngữ tự nhiên, thường Given / When / Then.*

d) is wrong: DDD is in the list of development approaches in section 2.1, but it is not one of the test-first approaches of 2.1.3.<br>
*d) sai: DDD có trong danh sách phương pháp phát triển ở mục 2.1 nhưng không phải cách test-first của 2.1.3.*

Nguồn: CTFL v4.0.1, mục 2.1.3
</details>

**Câu 4** · K2 · FL-2.1.4

After a DevOps delivery pipeline was introduced for an online radio service, the response time of every build is measured automatically and shown on the team dashboard.<br>
*Sau khi đưa vào một delivery pipeline DevOps cho một dịch vụ radio trực tuyến, thời gian phản hồi của mỗi build được đo tự động và hiển thị trên dashboard của nhóm.*

Which benefit of DevOps for testing does this illustrate BEST?<br>
*Tình huống này minh họa ĐÚNG NHẤT lợi ích nào của DevOps đối với testing?*

a) Non-functional characteristics, such as performance, become more visible<br>
*Các đặc tính non-functional, như hiệu năng, được nhìn thấy rõ hơn*

b) Less repetitive manual testing is needed<br>
*Cần ít test thủ công lặp lại hơn*

c) Code is submitted to the pipeline together with its component tests<br>
*Code được nộp vào pipeline cùng với component test của nó*

d) Automated processes keep the test environments stable<br>
*Các quy trình tự động giữ cho test environment ổn định*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-2.1.4

a) is correct: response time is a non-functional characteristic (performance efficiency); syllabus 2.1.4 states that DevOps increases the visibility of non-functional characteristics.<br>
*a) đúng: response time là đặc tính non-functional (performance efficiency); syllabus 2.1.4 nêu DevOps làm tăng khả năng nhìn thấy đặc tính non-functional.*

b) is wrong: it is a real benefit, but the scenario says nothing about reducing manual testing.<br>
*b) sai: đây là lợi ích có thật nhưng tình huống không nói về việc bớt test thủ công.*

c) is wrong: the scenario does not say developers submit code with component tests.<br>
*c) sai: tình huống không nói developer nộp code kèm component test.*

d) is wrong: the scenario says nothing about the test environment.<br>
*d) sai: tình huống không nói về test environment.*

Tip: an "illustrate BEST" question has several options that are correct knowledge; choose the one that matches the details of the scenario.<br>
*Mẹo: câu "illustrate BEST" có nhiều lựa chọn đúng kiến thức; chọn cái khớp chi tiết tình huống.*

Nguồn: CTFL v4.0.1, mục 2.1.4
</details>

**Câu 5** · K2 · FL-2.1.5

The project manager of a sports league scheduling system says: "Now that we apply shift left, we can drop most of our system testing."<br>
*Project manager của một hệ thống xếp lịch giải đấu thể thao nói: "Giờ chúng ta đã áp dụng shift left, chúng ta có thể bỏ phần lớn system testing."*

Which response is consistent with the syllabus?<br>
*Câu trả lời nào nhất quán với syllabus?*

a) This is correct, because defects found earlier will no longer appear at the system level<br>
*Đúng, vì các defect tìm thấy sớm hơn sẽ không còn xuất hiện ở mức system*

b) This is not correct, because shift left means testing earlier, but it does not mean that testing later in the SDLC should be neglected<br>
*Không đúng, vì shift left nghĩa là test sớm hơn, nhưng không có nghĩa là việc test ở giai đoạn sau trong SDLC bị bỏ bê*

c) This is correct, as long as continuous integration and continuous delivery are used<br>
*Đúng, miễn là có dùng continuous integration và continuous delivery*

d) This is not correct, because shift left applies only to static testing<br>
*Không đúng, vì shift left chỉ áp dụng cho static testing*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-2.1.5

b) is correct: syllabus 2.1.5 says shift left means testing earlier, but it does not mean that testing later in the lifecycle should be neglected.<br>
*b) đúng: syllabus 2.1.5 nói shift left là test sớm hơn nhưng không có nghĩa bỏ bê việc test ở giai đoạn sau.*

a) is wrong: early testing reduces the defects that slip through, but it does not guarantee that no defects remain (principle 1); system testing still has its own objectives.<br>
*a) sai: test sớm giảm defect lọt xuống sau nhưng không bảo đảm hết defect (nguyên tắc 1); system testing vẫn có objective riêng.*

c) is wrong: CI/CD is one way to apply shift left; it does not allow system testing to be dropped.<br>
*c) sai: CI/CD là một cách làm shift left, không cho phép bỏ system testing.*

d) is wrong: shift left also includes early dynamic testing, for example writing tests before code and non-functional tests from the component level.<br>
*d) sai: shift left gồm cả dynamic testing sớm, vd viết test trước code, non-functional test từ component level.*

Nguồn: CTFL v4.0.1, mục 2.1.5
</details>

**Câu 6** · K2 · FL-2.1.6

In a retrospective of a pet adoption portal team, the testers explain that vague acceptance criteria caused many misunderstandings and rework. The business analysts agree to add concrete examples to every acceptance criterion from the next iteration on.<br>
*Trong retrospective của nhóm làm cổng nhận nuôi thú cưng, các tester giải thích rằng acceptance criteria mơ hồ đã gây nhiều hiểu lầm và phải làm lại. Các business analyst đồng ý thêm ví dụ cụ thể vào mọi acceptance criterion từ iteration tiếp theo.*

Which typical benefit of retrospectives for testing does this outcome illustrate BEST?<br>
*Kết quả này minh họa ĐÚNG NHẤT lợi ích điển hình nào của retrospective đối với testing?*

a) Increased quality of testware<br>
*Chất lượng testware được nâng cao*

b) Evaluation of the individual team members<br>
*Đánh giá từng thành viên trong nhóm*

c) Better prioritization of the product backlog<br>
*Sắp xếp ưu tiên product backlog tốt hơn*

d) Improved quality of the test basis<br>
*Chất lượng test basis được cải thiện*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-2.1.6

d) is correct: acceptance criteria are test basis; syllabus 2.1.6 names the benefit "improved quality of the test basis" when deficiencies in the scope and quality of requirements are addressed through retrospectives.<br>
*d) đúng: acceptance criteria là test basis; syllabus 2.1.6 nêu lợi ích "test basis tốt hơn" khi thiếu sót về phạm vi và chất lượng của requirement được xử lý nhờ retro.*

a) is wrong: better testware comes from reviewing the test process and testware together; the scenario improves the input documents of testing, not the testware.<br>
*a) sai: testware tốt hơn là khi cùng review test process, testware; tình huống cải thiện tài liệu đầu vào của test chứ không phải testware.*

b) is wrong: retrospectives are not for evaluating individuals; the syllabus names no such benefit.<br>
*b) sai: retro không nhằm đánh giá cá nhân; syllabus không nêu lợi ích này.*

c) is wrong: backlog prioritization is not in the list of retrospective benefits; it belongs to planning.<br>
*c) sai: sắp ưu tiên backlog không có trong danh sách lợi ích của retro, đó là việc của buổi lập kế hoạch.*

Also from syllabus 2.1.6: retrospective results are recorded, usually in the test completion report, and the recommended improvements must be followed up.<br>
*Thêm từ syllabus 2.1.6: kết quả retro được ghi lại, thường vào test completion report, và cải tiến đề xuất phải được theo dõi thực hiện.*

Nguồn: CTFL v4.0.1, mục 2.1.6
</details>

**Câu 7** · K2 · FL-2.2.1

Two kinds of tests are planned for a library lending system:<br>
*Hai loại test được lên kế hoạch cho một hệ thống cho mượn sách thư viện:*

1. Before committing, the developer of the fine calculation module checks that the module computes the correct fine for each number of overdue days; a stub replaces the database<br>
   *Trước khi commit, developer của module tính tiền phạt kiểm tra rằng module tính đúng tiền phạt cho từng số ngày quá hạn; một stub thay cho database*

2. Librarians, who will use the system every day, check whether it supports their daily loan and return work well enough to be deployed<br>
   *Các thủ thư, những người sẽ dùng hệ thống hằng ngày, kiểm tra xem nó có hỗ trợ đủ tốt công việc cho mượn và nhận trả hằng ngày của họ để có thể triển khai hay không*

Which test levels do these tests BEST correspond to?<br>
*Các test này tương ứng ĐÚNG NHẤT với những test level nào?*

a) 1: component integration testing; 2: system testing<br>
*1: component integration testing; 2: system testing*

b) 1: component testing; 2: system integration testing<br>
*1: component testing; 2: system integration testing*

c) 1: component testing; 2: acceptance testing<br>
*1: component testing; 2: acceptance testing*

d) 1: component integration testing; 2: acceptance testing<br>
*1: component integration testing; 2: acceptance testing*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-2.2.1

c) is correct (syllabus 2.2.1): test 1 checks a single component in isolation, done by the developer, with a stub replacing the rest → component testing; test 2 is done by the intended users, aims at validation and shows readiness for deployment → acceptance testing.<br>
*c) đúng (syllabus 2.2.1): test 1 kiểm một component riêng lẻ, do developer làm, có stub thay phần còn lại → component testing; test 2 do chính người dùng dự định (intended users) làm, nhằm validation và chứng minh sẵn sàng triển khai → acceptance testing.*

a) is wrong: test 1 does not test interfaces between components; test 2 is not system testing because its objective is validation by the intended users, not checking the behavior of the whole system against the specification.<br>
*a) sai: test 1 không kiểm interface giữa các component; test 2 không phải system testing vì mục tiêu là validation do người dùng dự định làm, không phải kiểm hành vi của cả hệ thống theo đặc tả.*

b) is wrong: test 2 does not test interfaces with external systems or services.<br>
*b) sai: test 2 không kiểm interface với hệ thống hay dịch vụ bên ngoài.*

d) is wrong: test 1 runs one module with a stub; it does not test interactions between components.<br>
*d) sai: test 1 chạy một module với stub, không kiểm tương tác giữa các component.*

Attributes that distinguish test levels according to 2.2.1: test object, test objectives, test basis, defects and failures, approach and responsibilities.<br>
*Thuộc tính phân biệt test level theo 2.2.1: test object, test objective, test basis, defect và failure, approach và trách nhiệm.*

Nguồn: CTFL v4.0.1, mục 2.2.1
</details>

**Câu 8** · K2 · FL-2.2.2

Testers of an order processing system derive tests from the data flows between the order, stock and invoice modules, with the goal of covering each data flow to an acceptable level.<br>
*Các tester của một hệ thống xử lý đơn hàng lấy test từ các luồng dữ liệu (data flow) giữa các module đơn hàng, kho và hóa đơn, với mục tiêu bao phủ từng luồng dữ liệu tới mức chấp nhận được.*

Which test type is this?<br>
*Đây là test type nào?*

a) Black-box testing<br>
*Black-box testing*

b) White-box testing<br>
*White-box testing*

c) Non-functional testing<br>
*Non-functional testing*

d) System integration testing<br>
*System integration testing*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-2.2.2

b) is correct: syllabus 2.2.2 says white-box testing is based on the internal structure, including code, architecture, work flows and data flows, with the objective of covering the structure to an acceptable level.<br>
*b) đúng: syllabus 2.2.2 nói white-box testing dựa trên cấu trúc bên trong, gồm cả code, kiến trúc, work flow và data flow, với mục tiêu phủ cấu trúc tới mức chấp nhận được.*

a) is wrong: black-box testing is based on specifications, not on structure.<br>
*a) sai: black-box dựa trên đặc tả, không dựa cấu trúc.*

c) is wrong: the scenario does not measure "how well" characteristics.<br>
*c) sai: tình huống không đo đặc tính "tốt đến đâu".*

d) is wrong: system integration testing is a test level, not a test type; the data flows here are between modules inside the system.<br>
*d) sai: system integration testing là test level, không phải test type; data flow ở đây là giữa các module bên trong hệ thống.*

Nguồn: CTFL v4.0.1, mục 2.2.2
</details>

**Câu 9** · K2 · FL-2.2.3

Midway through the development of a greenhouse control system, the database server used by the system is upgraded to a new version. The application code is not changed.<br>
*Giữa chừng quá trình phát triển một hệ thống điều khiển nhà kính, database server mà hệ thống dùng được nâng cấp lên phiên bản mới. Code ứng dụng không thay đổi.*

Which testing is MOST appropriate?<br>
*Việc test nào là PHÙ HỢP NHẤT?*

a) Regression testing, with its extent determined by an impact analysis<br>
*Regression testing, với phạm vi được xác định bằng impact analysis*

b) Confirmation testing of all tests that failed before the upgrade<br>
*Confirmation testing mọi test đã fail trước khi nâng cấp*

c) No testing, because the application code has not changed<br>
*Không test gì, vì code ứng dụng không thay đổi*

d) Maintenance testing, because the database is part of the operational environment<br>
*Maintenance testing, vì database là một phần của môi trường vận hành*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-2.2.3

a) is correct: syllabus 2.2.3 says regression testing is not limited to the test object and can also involve the environment, and an impact analysis should be done first to determine the regression scope.<br>
*a) đúng: syllabus 2.2.3 nói regression testing không chỉ giới hạn ở test object mà có thể liên quan tới môi trường, và nên làm impact analysis trước để biết phạm vi regression.*

b) is wrong: confirmation testing confirms that defects were fixed; no defect was fixed here.<br>
*b) sai: confirmation testing xác nhận defect đã sửa; không có defect nào được sửa ở đây.*

c) is wrong: an environment change can have adverse consequences even if the code does not change.<br>
*c) sai: thay đổi môi trường có thể gây hậu quả xấu dù code không đổi.*

d) is wrong: maintenance testing applies to systems in operation (2.3); this system is still under development.<br>
*d) sai: maintenance testing áp dụng cho hệ thống đang vận hành (2.3); hệ thống này còn đang phát triển.*

Nguồn: CTFL v4.0.1, mục 2.2.3
</details>

**Câu 10** · K2 · FL-2.3.1

The team of an operational public transport card system plans maintenance testing for a change to the fare rules.<br>
*Nhóm của một hệ thống thẻ giao thông công cộng đang vận hành lên kế hoạch maintenance testing cho một thay đổi về quy tắc tính giá vé.*

Which TWO factors does the scope of maintenance testing typically depend on?<br>
*Phạm vi của maintenance testing thường phụ thuộc vào HAI yếu tố nào?*

a) The degree of risk of the change<br>
*Mức độ rủi ro của thay đổi*

b) The number of testers who tested the original release<br>
*Số tester đã test bản phát hành ban đầu*

c) The SDLC used for the original development<br>
*SDLC dùng cho lần phát triển ban đầu*

d) The size of the change<br>
*Kích thước của thay đổi*

e) The age of the test automation tool<br>
*Tuổi của công cụ test automation*

Select TWO options.<br>
*Chọn HAI đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a, d** · K2 · FL-2.3.1

a) and d) are correct: syllabus 2.3 says the scope of maintenance testing typically depends on the degree of risk of the change, the size of the existing system and the size of the change.<br>
*a) và d) đúng: syllabus 2.3 nói phạm vi maintenance testing thường phụ thuộc mức risk của thay đổi, kích thước hệ thống hiện có và kích thước thay đổi.*

b) is wrong: the number of testers of the first release is not in the list.<br>
*b) sai: số tester của bản phát hành đầu không có trong danh sách.*

c) is wrong: the SDLC used for the original development is not a factor that determines the scope of maintenance testing according to 2.3.<br>
*c) sai: SDLC dùng khi phát triển ban đầu không phải yếu tố quyết định phạm vi maintenance testing theo 2.3.*

e) is wrong: the age of the tool is not in the list.<br>
*e) sai: tuổi của tool không có trong danh sách.*

Nguồn: CTFL v4.0.1, mục 2.3
</details>

<details><summary>Bảng đáp án / Answer key</summary>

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
