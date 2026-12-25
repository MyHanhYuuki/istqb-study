# Chương 1: nhiệm vụ của Test Analyst trong quy trình test

Bài lý thuyết chương 1 CTAL-TA v4.0: Test Analyst (TA) tham gia SDLC thế nào, làm gì trong bốn hoạt động test, và chịu trách nhiệm những work product nào (test case, môi trường, oracle, dữ liệu, keyword script, công cụ quản lý testware).

- **Chứng chỉ**: CTAL-TA v4.0
- **Chương**: 1
- **LO**: TA-1.1.1, TA-1.2.1, TA-1.2.2, TA-1.2.3, TA-1.2.4, TA-1.3.1, TA-1.3.2, TA-1.3.3, TA-1.3.4, TA-1.3.5, TA-1.3.6, TA-1.3.7
- **Loại**: lý thuyết
- **Thời gian**: 120 phút (syllabus dành 225 phút cho chương 1)

## Mục tiêu

Học xong bạn làm được:

- Tóm tắt TA tham gia khác nhau thế nào trong mô hình sequential, incremental, iterative (TA-1.1.1, K2).
- Tóm tắt việc của TA trong test analysis, test design, test implementation, test execution (TA-1.2.1 đến TA-1.2.4, K2).
- Phân biệt high-level và low-level test case; giải thích 9 tiêu chí chất lượng test case (TA-1.3.1, TA-1.3.2, K2).
- Cho ví dụ yêu cầu về test environment và test data; giải thích test oracle problem và cách xử lý (TA-1.3.3 đến TA-1.3.5, K2).
- Viết test script bằng keyword đúng quy tắc (TA-1.3.6, K3).
- Tóm tắt các loại công cụ quản lý testware và việc TA làm với chúng (TA-1.3.7, K2).

## Phân bổ trong đề thi

| Nhóm LO | K-level | Số câu | Điểm mỗi câu |
|---|---|---|---|
| TA-1.1.1 | K2 | 1 | 1 |
| TA-1.2.1 đến TA-1.2.4 | K2 | 2 | 1 |
| TA-1.3.1 đến TA-1.3.5, TA-1.3.7 | K2 | 4 | 1 |
| TA-1.3.6 | K3 | 1 | 2 |
| **Tổng chương 1** | | **8** | **9 điểm** |

Nguồn: Exam Structures & Rules Tables v1.21, bảng CTAL-TA v4.0.

## Điểm phải nhớ

| Ý | Nội dung | Mục |
|---|---|---|
| Sequential | Việc của TA đổi theo thời gian: đầu SDLC hỗ trợ test planning, test analysis khi test basis đang viết, design và implementation song song với thiết kế và code, cuối cùng execution và completion | 1.1 |
| Incremental | Mỗi increment TA làm lại cùng bộ hoạt động; test tập trung vào tính năng mới hoặc sửa; regression risk tăng nên chú ý refactor và lắp regression suite | 1.1 |
| Iterative | Vai trò động, thích nghi; sửa test condition và test case theo sản phẩm; iteration càng dày thì bảo trì regression test càng quan trọng | 1.1 |
| Chung mọi SDLC | TA nên tham gia từ các phase đầu | 1.1 |
| Bốn hoạt động chính của TA | Test analysis, test design, test implementation, test execution (trong 7 hoạt động của CTFL) | 1.2 |
| Entry criteria của test analysis | Đã lập test plan (scope, objective, approach rõ); test basis đã xác định; product risk đã đánh giá và ghi lại nếu cần | 1.2.1 |
| Test design xong khi nào | Theo exit criteria lập trong test planning; ngoài ra mức residual risk hoặc ràng buộc dự án (ngân sách, thời gian) | 1.2.2 |
| Test environment sẵn sàng | Kiểm bằng cách thiết kế và chạy **smoke test** | 1.2.3 |
| Anomaly | Không phải lúc nào cũng do defect: thiếu precondition, sai test data, lỗi test script hoặc môi trường, hiểu sai đặc tả | 1.2.4 |
| High-level test case | Còn gọi abstract hoặc logical; nêu test condition được phủ, không có giá trị cụ thể | 1.3.1 |
| Low-level test case | Còn gọi concrete hoặc physical; có precondition, input, expected result, postcondition cụ thể | 1.3.1 |
| 9 tiêu chí chất lượng test case | Correctness, Feasibility, Necessity, Understandability, Traceability, Consistency, Precision, Completeness, Conciseness | 1.3.2 |
| Thông tin mỗi test environment item | Unique identifier, description, responsibility, period needed, fidelity | 1.3.3 |
| Test oracle problem | Không có oracle hiệu quả về chi phí; nguyên nhân: dữ liệu phức tạp, non-determinism, hành vi xác suất, requirement thiếu hoặc mơ hồ | 1.3.4 |
| Cách xử lý oracle problem | Pseudo-oracle, model-based testing, property-based testing, metamorphic testing, human oracle | 1.3.4 |
| Keyword | Hai loại: action và verification; tối thiểu hai lớp: domain layer và test interface layer | 1.3.6 |
| Quy tắc đặt keyword | Có động từ (+ danh từ), động từ dạng mệnh lệnh, nghĩa duy nhất, có tài liệu, dùng từ vựng nghiệp vụ, tái sử dụng được | 1.3.6 |
| Ai cài keyword | TA viết test script bằng keyword; TTA, TAE hoặc developer cài đặt keyword | 1.3.6 |
| 5 loại công cụ testware | Test management, defect management, test data management, configuration management, requirement management | 1.3.7 |

## Giải thích chi tiết

Mỗi mục dưới đây là một cặp hoặc một nhóm khái niệm dễ nhầm của chương 1.

### Sequential, incremental và iterative khác nhau thế nào với TA (TA-1.1.1)

Theo syllabus CTAL-TA v4.0 mục 1.1, ba nhóm mô hình trả lời câu hỏi "việc của TA được sắp xếp theo thời gian ra sao":
- **Sequential** nói về các phase nối tiếp, ít chồng lấn: việc của TA **thay đổi dần theo phase**.
- **Incremental** nói về các phần nhỏ phát triển và test độc lập: TA **lặp lại cùng bộ hoạt động** cho từng increment.
- **Iterative** nói về chu kỳ prototype, test, chỉnh, triển khai lặp lại: TA **thích nghi liên tục** theo sản phẩm.

| | **Sequential** | **Incremental** | **Iterative** |
|---|---|---|---|
| Ý chính | Phase sau bắt đầu khi phase trước xong | Chia phần mềm thành increment, mỗi increment phát triển và test độc lập | Lặp chu kỳ prototype, test, chỉnh, triển khai |
| Vấn đề nằm ở | Ít chồng lấn, test execution dồn về cuối | Regression risk tăng sau mỗi increment | Sản phẩm thay đổi liên tục |
| Cách xử lý theo syllabus | Đầu SDLC hỗ trợ planning; analysis khi test basis đang được viết; design, implementation song song với thiết kế và code; execution, completion ở cuối | Mỗi increment làm analysis, design, implementation, execution, hỗ trợ test management; tập trung tính năng mới hoặc sửa; chú ý refactor và lắp regression suite | Cộng tác chặt với developer và business; sửa test condition, test case theo sản phẩm; góp ý cải tiến quy trình test mỗi iteration |
| Ngoại lệ / lưu ý | Cách tổ chức có thể khác giữa các increment | | Iteration càng dày, bảo trì regression test càng quan trọng |
| Nguồn gốc | Mô hình có thể kết hợp: Agile kết hợp iterative và incremental | | |

**Ví dụ để phân biệt:**
- Dự án ngân hàng làm theo V-model: tháng 1 TA review đặc tả và viết test condition, tháng 6 mới chạy system test → **sequential**.
- App giao đồ ăn phát hành tính năng "đặt nhóm" ở increment 3, TA test sâu tính năng mới và bổ sung regression suite cho phần đặt món cũ → **incremental**.
- Startup làm prototype màn hình thanh toán, mỗi hai tuần đổi luồng theo phản hồi người dùng, TA sửa test case theo từng vòng → **iterative**.

**Mẹo đề thi:**
- "Little overlap", "tasks change over time" → sequential.
- "Same activities for each increment", "refactoring", "assembly of regression test suites" → incremental.
- "Dynamic and adaptive", "evolving product", "feedback at each iteration" → iterative.
- **Bẫy:** phương án nói TA chỉ bắt đầu khi code xong. Syllabus nói ở mọi SDLC, TA nên tham gia từ phase đầu.

Nguồn: CTAL-TA v4.0, mục 1.1.

### Test analysis và test design khác nhau thế nào (TA-1.2.1, TA-1.2.2)

Theo syllabus mục 1.2.1 và 1.2.2, hai hoạt động trả lời hai câu hỏi khác nhau:
- **Test analysis** trả lời "**test cái gì**": đánh giá test basis, định nghĩa và ưu tiên test condition.
- **Test design** trả lời "**test thế nào**": biến test condition thành test case có tiêu chí pass/fail rõ.

| | **Test analysis** | **Test design** |
|---|---|---|
| Ý chính | Kiểm test basis đủ chưa, thu thêm thông tin (kể cả lời nói khi viết user story), xác định test condition | Mô tả cách test để đạt test objective, thường bằng test case |
| Vấn đề nằm ở | Test basis có defect, testability thấp, test condition chưa truy vết | Chọn high-level hay low-level, đủ coverage chưa, test case dễ hiểu không |
| Cách xử lý theo syllabus | Kiểm entry criteria; đánh giá test basis (có thể mô hình hóa, review); xác định test oracle cần dùng; định nghĩa, ưu tiên test condition theo product risk; với incremental/iterative xác định scope regression bằng impact analysis; mời stakeholder review test condition | Chọn high-level hay low-level; thiết kế test case theo tiêu chí chất lượng; regression thì chọn lại hoặc chỉnh test case cũ theo ưu tiên; ghi traceability; định nghĩa yêu cầu môi trường và test data |
| Ngoại lệ / lưu ý | Có thể đi theo tầng: "chức năng màn hình x" rồi chi tiết "màn hình x từ chối số tài khoản thiếu một chữ số"; Agile có thể viết test condition thành acceptance criteria | Dừng design theo exit criteria, residual risk, ngân sách, thời gian; design nên độc lập công cụ và công nghệ |
| Nguồn gốc | CTFL v4.0.1 mục 1.4 (7 hoạt động) | Như bên trái |

**Ví dụ để phân biệt:**
- "Chuyển khoản vượt hạn mức ngày bị từ chối" là **test condition**, kết quả của test analysis.
- "Hạn mức 50 triệu, đã chuyển 45 triệu, chuyển thêm 6 triệu, mong đợi thông báo vượt hạn mức" là **test case**, kết quả của test design.
- Phát hiện đặc tả không nói hạn mức tính theo ngày lịch hay 24 giờ trượt → defect trong test basis, tìm thấy ở **test analysis**.

**Mẹo đề thi:**
- Có chữ "evaluate the test basis", "testability", "define and prioritize test conditions", "entry criteria" → analysis.
- Có chữ "pass/fail criteria", "high-level or low-level", "test environment requirements", "test data requirements" → design.
- **Bẫy:** "xác định yêu cầu test data" thuộc **design** (1.2.2), còn "tạo dữ liệu nạp vào database" thuộc **implementation** (1.2.3).

Nguồn: CTAL-TA v4.0, mục 1.2.1, 1.2.2.

### Test implementation và test execution khác nhau thế nào (TA-1.2.3, TA-1.2.4)

Theo syllabus mục 1.2.3 và 1.2.4:
- **Test implementation** trả lời "**đã có đủ mọi thứ để chạy chưa**": testware, test procedure, test suite, dữ liệu, môi trường, lịch chạy.
- **Test execution** trả lời "**kết quả thực tế ra sao và nghĩa là gì**": chạy test, so sánh, phân tích anomaly, báo defect, đánh giá kết quả.

| | **Test implementation** | **Test execution** |
|---|---|---|
| Ý chính | Chuẩn bị testware cho execution | Chạy test theo lịch, so actual với expected, ghi log |
| Vấn đề nằm ở | Ràng buộc và phụ thuộc giữa các test quyết định thứ tự chạy | Anomaly có thể không phải do defect |
| Cách xử lý theo syllabus | Gom test procedure, test script thành suite; đề xuất test case để tự động hóa; thêm bước setup precondition, kiểm kết quả, reset; ưu tiên theo risk; giúp TM lập test execution schedule; tạo dữ liệu nạp vào database; kiểm môi trường bằng smoke test; cập nhật traceability | Chạy test thủ công (exploratory, test procedure, regression, confirmation); có thể chạy script tự động; phân tích anomaly; log kết quả; báo defect; cập nhật traceability theo kết quả |
| Ngoại lệ / lưu ý | Có thể phải theo quy định (vd RTCA DO-178C), testware làm bằng chứng tuân thủ | Chạy và phân tích script tự động có thể là việc của developer, TAE, TTA |
| Nguồn gốc | CTFL v4.0.1 mục 5.1.5 (thứ tự chạy) | Mục 3.4.1 (session-based), 5.3.1 (defect cluster) |

Ngoài việc chính, ở execution TA còn **đánh giá kết quả** (1.2.4):
- nhận ra defect cluster để test thêm vùng đó;
- chạy lại thủ công test tự động bị fail để loại false-positive;
- đề xuất test bổ sung từ điều học được;
- nhận diện risk mới;
- đề xuất cải tiến test design, implementation, thậm chí hệ thống đang test;
- đề xuất cải tiến regression suite (refactor, chỉnh scope, tự động hóa).

**Ví dụ để phân biệt:**
- Viết script nạp 200 tài khoản mẫu vào database staging, chạy một bộ smoke test để chắc môi trường lên đủ → **implementation**.
- Test "chuyển khoản" fail; TA phát hiện tài khoản nguồn trong dữ liệu đã bị khóa từ lần chạy trước, không phải lỗi hệ thống → phân tích anomaly ở **execution** (nguyên nhân: sai test data).

**Mẹo đề thi:**
- "Smoke test to verify the environment", "test execution schedule", "organize into test suites", "reset steps" → implementation.
- "Analyze anomalies", "false-positive", "defect clusters", "identify new risks" → execution.
- **Bẫy:** phương án "mọi test fail đều là defect của test object". Syllabus liệt kê nguyên nhân khác: precondition thiếu, test data sai, lỗi script, lỗi môi trường, hiểu sai đặc tả.

Nguồn: CTAL-TA v4.0, mục 1.2.3, 1.2.4.

### High-level test case và low-level test case khác nhau thế nào (TA-1.3.1)

Theo syllabus mục 1.3.1:
- **High-level test case** (abstract, logical) trả lời "**phủ test condition nào, trong hoàn cảnh nào**".
- **Low-level test case** (concrete, physical) trả lời "**chuẩn bị dữ liệu gì, làm bước gì, mong đợi kết quả cụ thể nào**".

| | **High-level** | **Low-level** |
|---|---|---|
| Ý chính | Mô tả hoàn cảnh test, chỉ ra test condition được phủ; giá trị ở mức trừu tượng | Tinh chỉnh chi tiết của high-level: precondition, input, expected result, postcondition cụ thể |
| Vấn đề nằm ở | Không có dữ liệu cụ thể, người chạy phải tự chọn | Tốn công bảo trì khi dữ liệu đổi |
| Cách xử lý theo syllabus | Thường thiết kế trước, làm nền cho low-level; hợp để chắc mọi test condition đều được phủ; có thể giữ high-level và để TA chọn giá trị khi chạy (vd làm test objective trong charter) | Một high-level có thể thành một hoặc nhiều low-level; chuyển sang low-level thường dời từ design sang implementation, nhất là khi cần test data riêng |
| Ngoại lệ / lưu ý | Chuyển sang low-level không chỉ là điền giá trị mà là bước từ khái niệm sang kỹ thuật | Thực tế nhiều test case là **hybrid**, do cân bằng giữa maintainability và comprehensibility |
| Nguồn gốc | Koomen et al., 2006 | Như bên trái |

**Ví dụ để phân biệt:**
- "Đặt hơn một cuốn sách, tổng tiền đủ mức giảm giá; mong đợi: có giảm giá" → **high-level** (đúng ý ví dụ syllabus).
- "Đặt sách B1 (10 USD) và B2 (20 USD), tổng 30 USD; mong đợi: giảm 10 %, còn 27 USD" → **low-level**.
- "Đăng nhập bằng tài khoản premium bất kỳ, mua gói 12 tháng, mong đợi giá sau giảm 199.000 đ" → hybrid: dữ liệu tài khoản trừu tượng, kết quả cụ thể.

**Mẹo đề thi:**
- "Abstract", "logical", "which test conditions are covered" → high-level.
- "Concrete", "physical", "specific input data and expected results" → low-level.
- **Bẫy:** "high-level test case không có expected result". Sai: có expected result, chỉ ở mức trừu tượng.

Nguồn: CTAL-TA v4.0, mục 1.3.1.

### Chín tiêu chí chất lượng test case: phân biệt các cặp dễ nhầm (TA-1.3.2)

Theo syllabus mục 1.3.2, chín tiêu chí là bước đầu để test case dễ bảo trì. Đề K2 thường mô tả một lỗi rồi hỏi tiêu chí nào bị vi phạm.

| Tiêu chí | Hỏi câu gì | Dấu hiệu vi phạm |
|---|---|---|
| Correctness | Test case có kiểm đúng test condition không | Expected result mâu thuẫn đặc tả |
| Feasibility | Có chạy được không | Cần dữ liệu hoặc môi trường không tồn tại |
| Necessity | Có mục tiêu rõ, nêu ở tiêu đề hoặc tóm tắt không | Test trùng nhau, test cho thứ không cần test |
| Understandability | Người khác đọc, sửa, chạy được không | Viết theo kiểu chỉ tác giả hiểu; test quá phức tạp chưa tách |
| Traceability | Truy được về test condition, requirement, risk không | Đổi requirement mà không biết test nào phải sửa |
| Consistency | Ngôn ngữ, định dạng, cấu trúc đồng nhất không | Cùng một nút gọi ba tên khác nhau; dùng glossary để khắc phục |
| Precision | Chỉ có một cách hiểu không | Từ mơ hồ "suitable", "as needed", "several" |
| Completeness | Đủ thuộc tính, test data, expected result rõ không | Thiếu dữ liệu hoặc thiếu kết quả mong đợi |
| Conciseness | Độ lớn phù hợp test basis không | Một test case quá to, fail giữa chừng chặn mọi bước sau |

**Ví dụ phân biệt hai cặp hay nhầm:**
- Bước "nhập một số tiền phù hợp" → vi phạm **Precision** (từ mơ hồ, nhiều cách hiểu), không phải Completeness.
- Bước "nhập 500.000 đ" nhưng không có kết quả mong đợi → vi phạm **Completeness**.
- Test case 40 bước từ đăng ký đến hoàn tiền; bước 5 fail thì 35 bước sau không chạy được → vi phạm **Conciseness**.
- Test case viết "nút Gửi" ở chỗ này, "nút Submit" ở chỗ khác → vi phạm **Consistency**.

**Mẹo đề thi:**
- Từ "ambiguous", "more than one interpretation", "false-positive / false-negative" → Precision.
- Từ "glossary", "same terms and format" → Consistency.
- Từ "smaller test cases", "failure would not block further tests" → Conciseness.
- **Bẫy:** syllabus ưu tiên test case **nhỏ** tập trung vào ít coverage item; phương án "gộp thành test case lớn để giảm số lượng" là sai hướng.

Nguồn: CTAL-TA v4.0, mục 1.3.2.

### Test environment requirements và test data requirements khác nhau thế nào (TA-1.3.3, TA-1.3.5)

Theo syllabus mục 1.3.3 và 1.3.5:
- **Test environment requirements** trả lời "**chạy test ở đâu, trên hạ tầng gì**".
- **Test data requirements** trả lời "**chạy test với dữ liệu gì**".

| | **Test environment requirements** | **Test data requirements** |
|---|---|---|
| Ý chính | Mô tả các test environment item: hardware, middleware, software, virtualized service, network, interface, tool, security, configuration, venue | Xác định và yêu cầu dữ liệu cần chuẩn bị, theo mục đích, định dạng, ngữ cảnh dùng |
| Vấn đề nằm ở | Môi trường ảnh hưởng testability, phát hiện defect, chi phí, độ tin cậy kết quả; test pass ở môi trường test thì phải pass ở production | Dữ liệu thật thiếu đa dạng, dữ liệu nhạy cảm, dữ liệu phụ thuộc, dữ liệu hết hạn |
| Cách xử lý theo syllabus | Phân tích test condition, test case, test data; test level và test type (cân bằng linh hoạt và giống production); độ sẵn sàng và độc lập của thành phần (cần test double như stub, driver); mỗi item ghi unique identifier, description, responsibility, period needed, fidelity; thêm nhu cầu chung: setup, backup và restore, security, khả năng thay đổi, vai trò và quyền | Xét: giống production data, confidentiality (pseudonymized, anonymized, GDPR, HIPAA), purpose (trạng thái hệ thống, quyền user), coverage criteria (cả dữ liệu invalid), data format (CSV, JSON, XML, database), traceability, maintainability (tách logic test khỏi dữ liệu), dependencies, availability (service virtualization), time sensitivity và data aging |
| Ngoại lệ / lưu ý | Viết gọn, có thể dùng sơ đồ hoặc bảng, tham chiếu môi trường có sẵn; stakeholder review và phê duyệt | Synthetic data cho phép kiểm soát đa dạng nhưng có thể bỏ sót defect chỉ xuất hiện với dữ liệu thật; persona giúp tạo dữ liệu thực tế |
| Nguồn gốc | ISO/IEC/IEEE 29119-3:2021; Koomen et al., 2006 | ISO/IEC/IEEE 29119-3:2021 mục 8.5 |

**Ví dụ để phân biệt:**
- "Cần một máy chủ giả lập cổng thanh toán, từ 3/3 đến 20/3, nhóm DevOps chịu trách nhiệm, fidelity: trả mã lỗi như cổng thật nhưng không trừ tiền" → **environment requirement** (đủ 5 thuộc tính: id, mô tả, trách nhiệm, thời gian, fidelity).
- "Cần 50 khách hàng có thẻ hết hạn tháng trước, số CMND đã giả danh (pseudonymized)" → **data requirement** (time sensitivity, confidentiality).

**Mẹo đề thi:**
- "Pseudonymized": thay thông tin cá nhân bằng định danh nhân tạo. "Anonymized": xóa hẳn thông tin nhận diện. Hai từ này dễ đảo nhau, đọc kỹ định nghĩa ở 1.3.5.
- "Fidelity" là mức giống hay khác môi trường production.
- **Bẫy:** service virtualization xuất hiện ở test data (availability), giải quyết dữ liệu thiếu do dịch vụ ngoài không truy cập được.

Nguồn: CTAL-TA v4.0, mục 1.3.3, 1.3.5.

### Test oracle problem và các cách xử lý (TA-1.3.4)

Theo syllabus mục 1.3.4, test oracle trả lời "**kết quả mong đợi lấy từ đâu**". Lý tưởng là test basis; kinh nghiệm con người cũng là oracle; có khi cần oracle tự động vì chi phí. Khi không có oracle hiệu quả về chi phí, đó là **test oracle problem**.

| Cách xử lý | Ý chính | Dùng khi nào / lưu ý |
|---|---|---|
| Pseudo-oracle | Hệ thống phát triển độc lập, cùng đặc tả (hệ thống cũ, bản đơn giản hóa) | Làm riêng cho hệ thống phức tạp thì đắt, nhưng điển hình cho hệ thống critical |
| Model-based testing | Oracle nằm trong test model, sinh expected output và test từ model | Kỹ thuật behavior-based thường kèm oracle tự động |
| Property-based testing | Dùng thuộc tính đã đặc tả để kiểm quan hệ giữa input và expected result của **từng** test case | Hợp tự động hóa; hiệu quả phụ thuộc quan hệ, có thể khó xác định |
| Metamorphic testing | Quan hệ giữa source test case và follow-up test case (mục 3.3.2) | Không cần biết kết quả tuyệt đối |
| Human oracle | Con người xác định kết quả | Đắt và khan hiếm, nhưng được ưu tiên trong exploratory testing |

- Nguyên nhân oracle problem: dữ liệu phức tạp, non-determinism (vd hệ thống AI), hành vi xác suất, requirement thiếu hoặc mơ hồ.
- **Assertion** có thể đặt trong code automation hoặc ngay trong test object; khi đặt trong test object thường chỉ kiểm những gì cần để tác vụ chạy tiếp.

**Ví dụ để phân biệt:**
- Viết lại hệ thống tính phí bảo hiểm; chạy cùng input trên hệ thống cũ để so kết quả → **pseudo-oracle**.
- Hàm sắp xếp: với mọi input, output phải tăng dần và có cùng số phần tử → **property-based testing** (thuộc tính kiểm trên từng test case).
- Hàm tính quãng đường: đảo điểm đi và điểm đến thì quãng đường không đổi → **metamorphic testing** (quan hệ giữa hai test case).

**Mẹo đề thi:**
- Phân biệt property-based và metamorphic: property-based kiểm quan hệ input–output trong **một** test case; metamorphic kiểm quan hệ **giữa** source test case và follow-up test case.
- **Bẫy:** "human oracle luôn là lựa chọn tệ nhất". Syllabus nói human oracle đắt nhưng được ưu tiên trong một số cách tiếp cận, vd exploratory testing.

Nguồn: CTAL-TA v4.0, mục 1.3.4 (Barr et al., 2014).

### Action keyword và verification keyword; domain layer và test interface layer (TA-1.3.6)

Theo syllabus mục 1.3.6, keyword được phân theo **hai trục độc lập**:
- **Loại**: action (tác động) hay verification (kiểm kết quả).
- **Lớp trừu tượng**: domain layer (nghiệp vụ) hay test interface layer (giao tiếp kỹ thuật, lớp thấp nhất).
- Thêm một trục nữa: **atomic** hay **composite** (ghép từ keyword khác). Composite thường ở lớp cao, atomic thường ở test interface layer, nhưng cấu trúc và lớp là hai thuộc tính độc lập.

| | **Action keyword** | **Verification keyword** |
|---|---|---|
| Ý chính | Tương tác với test object, test environment hoặc hệ thống khác | Assertion: so actual result với expected result |
| Ví dụ | `Authenticate Member`, `Submit Order`, `Activate Simulator` | `Verify Access`, `Verify Order Total` |

| | **Domain layer** | **Test interface layer** |
|---|---|---|
| Ý chính | Hành động nghiệp vụ, dùng thuật ngữ của lĩnh vực ứng dụng, che chi tiết kỹ thuật | Giao tiếp với test object, môi trường, hệ thống khác qua test interface |
| Ví dụ | `Transfer Money` | `Click Button`, `Send POST Request` |

Việc của TA trong keyword-driven testing:
- đặc tả keyword và tham số;
- viết keyword test case (test script bằng keyword);
- thêm bước precondition, verification, dọn môi trường sau test;
- bảo trì keyword test case khi test object đổi;
- chạy keyword script, tự động hoặc thủ công;
- phân tích keyword test case bị fail.

Keyword phải: có động từ (+ danh từ), động từ dạng **mệnh lệnh**, **nghĩa duy nhất**, có tài liệu đủ, dùng **từ vựng nghiệp vụ**, **tái sử dụng** được.

**Mẹo đề thi:**
- Keyword `Login Successful` (không phải mệnh lệnh, giống mô tả trạng thái) → vi phạm quy tắc. Đúng là `Verify Login`.
- `Enter Data` mơ hồ, có thể nghĩa nhiều thứ → vi phạm "unique in meaning".
- Hai keyword `Add Item` và `Put Item In Cart` cùng nghĩa → dư thừa; syllabus nói keyword dễ bị đặc tả trùng (Rwemalika et al., 2019).
- **Bẫy:** "keyword-driven chỉ dùng cho automation". Syllabus nói test thủ công cũng hưởng lợi và giúp chuyển sang tự động sau này.

Nguồn: CTAL-TA v4.0, mục 1.3.6.

### Các loại công cụ quản lý testware (TA-1.3.7)

| Công cụ | Dùng để |
|---|---|
| Test management | Kho testware (test condition, test case, script, suite, test run); traceability matrix, lập lịch chạy, ghi kết quả, báo cáo tiến độ và chất lượng |
| Defect management | Ghi, ưu tiên, theo dõi xử lý defect |
| Test data management | Tạo, bảo trì test data, kể cả bảo vệ dữ liệu nhạy cảm |
| Configuration management | Hỗ trợ việc test trong phát triển, phát hành, vận hành, gồm quản lý cấu hình và độ sẵn sàng của test environment |
| Requirement management | Lưu và theo dõi requirement mức cao: định nghĩa rõ, có version, truy vết suốt SDLC |

TA hỗ trợ quản lý testware bằng cách: chọn đúng tập testware theo phiên bản SUT; định cấu trúc tổ chức test case (theo chức năng hoặc kỹ thuật); thêm metadata (công sức chạy, môi trường cần); bảo đảm traceability từ requirement tới defect; chọn đúng suite cho regression; quản lý cấu hình test case, kể cả nhận diện test case lỗi thời.

**Bẫy:** khi có failure, công cụ cho phép xem kết quả các lần chạy trước để phân tích thời điểm defect xuất hiện. Phương án gán việc này cho requirement management là sai.

Nguồn: CTAL-TA v4.0, mục 1.3.7.

## Làm mẫu: viết test script bằng keyword (TA-1.3.6, K3)

Đề bài (tự đặt): user story "Là hội viên thư viện, tôi muốn gia hạn sách đang mượn để giữ sách thêm 14 ngày". Acceptance criteria:
- AC1: sách chưa quá hạn và không có người đặt trước thì gia hạn được, hạn trả mới = hạn cũ + 14 ngày.
- AC2: sách đã có người đặt trước thì không gia hạn được, hiện thông báo "Đã có người đặt trước".

Danh sách keyword có sẵn ở domain layer:

| Keyword | Loại | Tham số |
|---|---|---|
| `Log In Member` | action | member id |
| `Borrow Book` | action | member id, book id, due date |
| `Reserve Book` | action | member id, book id |
| `Renew Book` | action | book id |
| `Verify Due Date` | verification | book id, expected date |
| `Verify Message` | verification | expected text |
| `Log Out` | action | |

**Bước 1: xác định tương tác.** AC2 cần một hội viên **khác** đặt trước sách, nên precondition gồm: M1 mượn sách, M2 đặt trước.

**Bước 2: viết test script cho AC2.**

| Bước | Keyword | Tham số |
|---|---|---|
| 1 | `Log In Member` | M2 |
| 2 | `Reserve Book` | M2, B7 |
| 3 | `Log Out` | |
| 4 | `Log In Member` | M1 |
| 5 | `Renew Book` | B7 |
| 6 | `Verify Message` | "Đã có người đặt trước" |
| 7 | `Verify Due Date` | B7, 2027-03-10 |

- Precondition (ngoài script): B7 đã được M1 mượn với hạn trả 2027-03-10 (có thể dùng `Borrow Book` M1, B7, 2027-03-10 ở bước setup).
- Bước 7 kiểm hạn trả **không đổi**: AC2 nói không gia hạn được, nên ngoài thông báo còn phải kiểm kết quả thật (verification keyword là assertion so actual với expected, mục 1.3.6).

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** lỗi hay gặp ở chức năng kiểu này là hiện đúng thông báo nhưng dữ liệu vẫn bị cập nhật, nên luôn kiểm cả trạng thái sau thao tác.

**Bước 3: kiểm keyword theo quy tắc.**
- Nếu ai đó đề xuất keyword `Renewal Rejected` → sai quy tắc: không phải động từ mệnh lệnh, và nó gộp hành động với kết quả. Tách thành `Renew Book` + `Verify Message`.
- Nếu đề xuất `Click Renew Button` → đúng cú pháp nhưng ở **test interface layer**; dùng trong script nghiệp vụ là sai lớp trừu tượng.

**Bước 4: thiếu keyword thì đặc tả ngay.** Muốn kiểm số lần gia hạn còn lại mà danh sách chưa có → đặc tả `Verify Remaining Renewals` (verification, tham số book id, expected count), đúng như syllabus nói TA có thể thêm keyword thiếu khi viết test case.

## Câu luyện tập

**Câu 1** · K2 · TA-1.1.1

In which situation does the test analyst need to pay the MOST attention to refactoring and assembling regression test suites, because each new part of the software is developed and tested independently?<br>
*Trong tình huống nào test analyst cần chú ý NHIỀU NHẤT đến việc refactor và lắp ráp regression test suite, vì mỗi phần mới của phần mềm được phát triển và test độc lập?*

a) A sequential development model in which test execution takes place in the late phases<br>
*Mô hình phát triển tuần tự (sequential), trong đó test execution diễn ra ở các phase cuối*

b) An incremental development model in which each increment adds new features<br>
*Mô hình phát triển tăng dần (incremental), trong đó mỗi increment thêm tính năng mới*

c) A project in which the test analyst only reviews the requirements specification<br>
*Dự án mà test analyst chỉ review đặc tả requirement*

d) A sequential development model in which the test basis is produced in the early phases<br>
*Mô hình tuần tự, trong đó test basis được viết ở các phase đầu*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · TA-1.1.1

b) is correct: in incremental models each increment is developed and tested independently, the regression risk grows, so the TA must pay particular attention to refactoring and assembling regression test suites.<br>
*b) đúng: ở mô hình incremental, mỗi increment được phát triển và test độc lập, regression risk tăng, nên TA phải đặc biệt chú ý refactor và lắp regression test suite.*

a) and d) describe sequential models, where TA tasks change over time; regression suite assembly is not the highlighted concern.<br>
*a) và d) mô tả mô hình sequential, nơi việc của TA thay đổi theo thời gian; lắp regression suite không phải điểm syllabus nhấn mạnh.*

c) is not an SDLC model and contradicts the idea of TA involvement in all test activities.<br>
*c) không phải mô hình SDLC và trái với ý TA tham gia mọi hoạt động test.*

Nguồn: CTAL-TA v4.0, mục 1.1
</details>

**Câu 2** · K2 · TA-1.2.1

Which of the following is an entry criterion that the test analyst checks before starting test analysis?<br>
*Điều nào sau đây là entry criterion mà test analyst kiểm tra trước khi bắt đầu test analysis?*

a) The test environment has been verified with a smoke test<br>
*Test environment đã được kiểm bằng smoke test*

b) The low-level test cases have been reviewed by the developers and approved by the product owner<br>
*Các low-level test case đã được developer review và product owner phê duyệt*

c) The product risks identified so far have been assessed and, where needed, documented<br>
*Các product risk đã nhận diện đã được đánh giá và ghi lại nếu cần*

d) The test execution schedule has been agreed with the test manager<br>
*Test execution schedule đã được thống nhất với test manager*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · TA-1.2.1

c) is correct: the syllabus lists three entry criteria for test analysis: test planning performed (scope, objectives, approach clear), test basis defined, and identified product risks evaluated and documented if required.<br>
*c) đúng: syllabus nêu ba entry criteria của test analysis: đã lập test plan (scope, objective, approach rõ), test basis đã xác định, product risk đã nhận diện được đánh giá và ghi lại nếu cần.*

a) belongs to test implementation (smoke test of the environment).<br>
*a) thuộc test implementation (smoke test môi trường).*

b) low-level test cases are produced later, in test design or implementation.<br>
*b) low-level test case có sau, ở test design hoặc implementation.*

d) the test execution schedule is defined during test implementation.<br>
*d) test execution schedule được lập ở test implementation.*

Nguồn: CTAL-TA v4.0, mục 1.2.1, 1.2.3
</details>

**Câu 3** · K2 · TA-1.2.4

During test execution, an automated test of the checkout function fails. The test analyst re-runs the same test manually and the checkout works correctly. Which task is the test analyst performing?<br>
*Trong test execution, một test tự động của chức năng thanh toán bị fail. Test analyst chạy lại thủ công đúng test đó và thanh toán hoạt động đúng. Test analyst đang làm việc gì?*

a) Checking that the test automation did not produce a false-positive result<br>
*Kiểm tra rằng test automation không tạo ra kết quả false-positive*

b) Performing confirmation testing of a fixed defect<br>
*Thực hiện confirmation testing cho một defect đã sửa*

c) Defining the test execution order and the resource allocation for the next scheduled test run<br>
*Xác định thứ tự chạy test và phân bổ nguồn lực cho lần chạy test theo lịch tiếp theo*

d) Recognizing a defect cluster in the checkout component<br>
*Nhận ra defect cluster trong thành phần thanh toán*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · TA-1.2.4

a) is correct: manually re-executing failed automated tests to make sure the automation did not produce a false-positive result is one of the evaluation tasks listed in 1.2.4.<br>
*a) đúng: chạy lại thủ công test tự động bị fail để chắc automation không cho kết quả false-positive là một việc đánh giá kết quả nêu ở 1.2.4.*

b) confirmation testing checks a fix; no defect has been fixed here.<br>
*b) confirmation testing kiểm một bản sửa; ở đây chưa có defect nào được sửa.*

c) the execution order is defined in test implementation.<br>
*c) thứ tự chạy được xác định ở test implementation.*

d) one failure that is not reproduced is not a cluster of defects.<br>
*d) một failure không tái hiện được không phải là cụm defect.*

Nguồn: CTAL-TA v4.0, mục 1.2.4
</details>

**Câu 4** · K2 · TA-1.3.2

A reviewer finds this step in a test case: "Enter a suitable number of items and check that the total is updated as needed." Which quality criterion for test cases is MOST clearly violated?<br>
*Reviewer thấy bước này trong một test case: "Nhập một số lượng phù hợp và kiểm tra rằng tổng tiền được cập nhật khi cần." Tiêu chí chất lượng test case nào bị vi phạm RÕ NHẤT?*

a) Conciseness<br>
*Conciseness (gọn, đúng độ lớn)*

b) Feasibility<br>
*Feasibility (chạy được)*

c) Necessity<br>
*Necessity (cần thiết)*

d) Precision<br>
*Precision (chính xác, một cách hiểu)*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · TA-1.3.2

d) is correct: "suitable" and "as needed" are ambiguous terms; precision requires only one interpretation, to avoid false-positive and false-negative results.<br>
*d) đúng: "phù hợp" và "khi cần" là từ mơ hồ; precision đòi hỏi chỉ một cách hiểu để tránh kết quả false-positive và false-negative.*

a) conciseness is about granularity (one large test case versus several small ones).<br>
*a) conciseness nói về độ lớn (một test case to hay nhiều test case nhỏ).*

b) the step can be executed; it is just interpreted differently by different testers.<br>
*b) bước này vẫn chạy được, chỉ là mỗi tester hiểu một kiểu.*

c) nothing suggests the test case is a duplicate or lacks an objective.<br>
*c) không có dấu hiệu test case bị trùng hay thiếu mục tiêu.*

Nguồn: CTAL-TA v4.0, mục 1.3.2
</details>

**Câu 5** · K2 · TA-1.3.4

A team is testing a new pricing engine that replaces a legacy system. Both are built to the same pricing specification, and the legacy system is still available. Which solution to the test oracle problem does this situation suggest?<br>
*Một nhóm đang test engine tính giá mới thay cho hệ thống cũ. Cả hai được xây theo cùng đặc tả tính giá, và hệ thống cũ vẫn còn dùng được. Tình huống này gợi ý cách xử lý test oracle problem nào?*

a) Human oracle<br>
*Human oracle (con người làm oracle)*

b) Metamorphic testing<br>
*Metamorphic testing*

c) Property-based testing<br>
*Property-based testing*

d) Pseudo-oracle<br>
*Pseudo-oracle*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · TA-1.3.4

d) is correct: a pseudo-oracle is an independently developed system fulfilling the same specification, for example a legacy system.<br>
*d) đúng: pseudo-oracle là hệ thống phát triển độc lập, cùng đặc tả, ví dụ hệ thống cũ.*

a) a human oracle uses people to determine expected results; here a system provides them.<br>
*a) human oracle dùng con người xác định kết quả mong đợi; ở đây một hệ thống cung cấp kết quả.*

b) metamorphic testing relates source and follow-up test cases of the same test object.<br>
*b) metamorphic testing liên hệ source test case và follow-up test case của cùng một test object.*

c) property-based testing checks specified properties between input and result of each test case.<br>
*c) property-based testing kiểm thuộc tính đã đặc tả giữa input và kết quả của từng test case.*

Nguồn: CTAL-TA v4.0, mục 1.3.4
</details>

**Câu 6** · K2 · TA-1.3.5

Test cases for a health insurance portal must use customer records in which the names and national ID numbers have been replaced by artificial identifiers, so that the records can still be linked to each other. Which test data requirement is being addressed?<br>
*Test case cho cổng bảo hiểm y tế phải dùng hồ sơ khách hàng trong đó tên và số định danh đã được thay bằng định danh nhân tạo, để các hồ sơ vẫn liên kết được với nhau. Yêu cầu test data nào đang được xử lý?*

a) Confidentiality, by using pseudonymized data<br>
*Confidentiality (bảo mật), bằng dữ liệu đã giả danh (pseudonymized)*

b) Confidentiality, by using anonymized data<br>
*Confidentiality, bằng dữ liệu đã ẩn danh (anonymized)*

c) Time sensitivity and data aging<br>
*Time sensitivity và data aging (dữ liệu nhạy thời gian và lão hóa)*

d) Availability, by using service virtualization for the external services<br>
*Availability (sẵn có), bằng service virtualization cho các dịch vụ bên ngoài*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · TA-1.3.5

a) is correct: pseudonymized data replaces personal information with artificial identifiers.<br>
*a) đúng: pseudonymized data thay thông tin cá nhân bằng định danh nhân tạo.*

b) anonymized data removes identifiable information; it does not replace it with identifiers.<br>
*b) anonymized data xóa thông tin nhận diện, không thay bằng định danh.*

c) nothing in the scenario concerns outdated or time-sensitive data.<br>
*c) tình huống không nói đến dữ liệu lỗi thời hay nhạy thời gian.*

d) service virtualization simulates unavailable services; it does not protect personal data.<br>
*d) service virtualization giả lập dịch vụ không truy cập được, không bảo vệ dữ liệu cá nhân.*

Nguồn: CTAL-TA v4.0, mục 1.3.5
</details>

**Câu 7** · K3 · TA-1.3.6

A user story states: "As a hotel guest, I want to cancel my booking so that I receive a refund." Acceptance criterion: "A booking cancelled more than 48 hours before check-in is refunded in full."<br>
*Một user story: "Là khách khách sạn, tôi muốn hủy đặt phòng để được hoàn tiền." Acceptance criterion: "Đặt phòng hủy trước giờ nhận phòng hơn 48 giờ được hoàn toàn bộ tiền."*

The following domain-layer keywords exist: `Create Booking` (guest, check-in date, amount), `Set System Time` (date-time), `Cancel Booking` (booking id), `Verify Refund` (booking id, expected amount).<br>
*Có sẵn các keyword ở domain layer: `Create Booking` (khách, ngày nhận phòng, số tiền), `Set System Time` (ngày giờ), `Cancel Booking` (mã đặt phòng), `Verify Refund` (mã đặt phòng, số tiền mong đợi).*

Which keyword test case BEST covers the acceptance criterion?<br>
*Keyword test case nào phủ acceptance criterion TỐT NHẤT?*

a) `Create Booking` (G1, 2027-05-10 14:00, 200) → `Cancel Booking` (B1) → `Refund Successful` (B1)<br>
*`Create Booking` (G1, 2027-05-10 14:00, 200) → `Cancel Booking` (B1) → `Refund Successful` (B1)*

b) `Create Booking` (G1, 2027-05-10 14:00, 200) → `Set System Time` (2027-05-08 13:00) → `Cancel Booking` (B1) → `Verify Refund` (B1, 200)<br>
*`Create Booking` (G1, 2027-05-10 14:00, 200) → `Set System Time` (2027-05-08 13:00) → `Cancel Booking` (B1) → `Verify Refund` (B1, 200)*

c) `Create Booking` (G1, 2027-05-10 14:00, 200) → `Set System Time` (2027-05-09 15:00) → `Cancel Booking` (B1) → `Verify Refund` (B1, 200)<br>
*`Create Booking` (G1, 2027-05-10 14:00, 200) → `Set System Time` (2027-05-09 15:00) → `Cancel Booking` (B1) → `Verify Refund` (B1, 200)*

d) `Create Booking` (G1, 2027-05-10 14:00, 200) → `Set System Time` (2027-05-08 13:00) → `Click Cancel Button` → `Verify Refund` (B1, 200)<br>
*`Create Booking` (G1, 2027-05-10 14:00, 200) → `Set System Time` (2027-05-08 13:00) → `Click Cancel Button` → `Verify Refund` (B1, 200)*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · TA-1.3.6

b) is correct: from 2027-05-08 13:00 to 2027-05-10 14:00 is 49 hours, so the cancellation is more than 48 hours before check-in; all keywords are imperative, on the domain layer, and the verification keyword checks the full refund.<br>
*b) đúng: từ 13:00 ngày 08/05 đến 14:00 ngày 10/05/2027 là 49 giờ, tức hủy trước hơn 48 giờ; mọi keyword đều ở dạng mệnh lệnh, cùng domain layer, và keyword verification kiểm hoàn đủ tiền.*

a) `Refund Successful` is not an imperative verb form, and without setting the time the precondition "more than 48 hours" is not controlled.<br>
*a) `Refund Successful` không phải động từ mệnh lệnh, và không đặt giờ hệ thống thì điều kiện "hơn 48 giờ" không được kiểm soát.*

c) from 2027-05-09 15:00 to check-in is only 23 hours, so it does not cover the criterion for a full refund.<br>
*c) từ 15:00 ngày 09/05 đến giờ nhận phòng chỉ còn 23 giờ, nên không phủ tiêu chí hoàn đủ tiền.*

d) `Click Cancel Button` belongs to the test interface layer and is mixed with domain-layer keywords; it also has no booking id parameter.<br>
*d) `Click Cancel Button` thuộc test interface layer, bị trộn với keyword domain layer, lại không có tham số mã đặt phòng.*

Nguồn: CTAL-TA v4.0, mục 1.3.6
</details>

**Câu 8** · K2 · TA-1.3.7

A failure is reported in production. The test analyst wants to find out in which build the failure first appeared by checking the results of earlier test runs. Which type of tool BEST supports this?<br>
*Một failure được báo từ production. Test analyst muốn biết failure xuất hiện lần đầu ở build nào bằng cách xem kết quả các lần chạy test trước. Loại công cụ nào hỗ trợ việc này TỐT NHẤT?*

a) Requirement management tool<br>
*Công cụ quản lý requirement*

b) Test data management tool<br>
*Công cụ quản lý test data*

c) Test management tool<br>
*Công cụ quản lý test*

d) Defect management tool<br>
*Công cụ quản lý defect*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · TA-1.3.7

c) is correct: test management tools hold test runs and record test results, which lets the TA check previous runs and find when the defect appeared.<br>
*c) đúng: công cụ quản lý test lưu test run và ghi kết quả, cho phép TA xem các lần chạy trước và tìm thời điểm defect xuất hiện.*

a) requirement management tools track requirements, not test run results.<br>
*a) công cụ quản lý requirement theo dõi requirement, không lưu kết quả chạy test.*

b) test data management tools create and maintain test data.<br>
*b) công cụ quản lý test data tạo và bảo trì dữ liệu test.*

d) defect management tools track defect resolution; the defect is not yet linked to earlier runs.<br>
*d) công cụ quản lý defect theo dõi việc xử lý defect; defect chưa gắn với các lần chạy trước.*

Nguồn: CTAL-TA v4.0, mục 1.3.7
</details>

## Bẫy của chương

- "Test design tạo dữ liệu nạp vào database": sai, design **định nghĩa yêu cầu** test data, implementation mới **tạo** dữ liệu.
- "High-level test case không có expected result": sai, có nhưng ở mức trừu tượng.
- "Anomaly nào cũng là defect của test object": sai, liệt kê ít nhất 5 nguyên nhân khác.
- "Keyword-driven testing chỉ có ích khi tự động hóa": sai, test thủ công cũng hưởng lợi.
- "TA cài đặt keyword": sai, TA viết script bằng keyword; TTA, TAE hoặc developer cài.
- Nhầm pseudonymized với anonymized; nhầm property-based với metamorphic.

## Nguồn

- Syllabus CTAL-TA v4.0 (2025-05-02), chương 1, mục 1.1 đến 1.3.7.
- Exam Structures & Rules Tables v1.21 (2026-11-09), bảng CTAL-TA v4.0.
- Câu luyện tập tự soạn theo LO, không lấy từ đề mẫu chính thức.
