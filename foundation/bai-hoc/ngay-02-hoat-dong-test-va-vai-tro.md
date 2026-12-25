# Ngày 2: hoạt động test, testware, vai trò và kỹ năng (Ch1 phần 2)

Giáo án buổi 2: học test process (7 nhóm hoạt động và testware của từng nhóm), ảnh hưởng của context, traceability, hai vai trò trong testing, kỹ năng, whole team approach và tính độc lập.

- **Chứng chỉ**: CTFL v4.0.1
- **Chương**: 1
- **LO**: FL-1.4.1 → FL-1.5.3 (8 LO: K1 1 · K2 7)
- **Loại**: lý thuyết
- **Thời gian**: ≈ 120 phút
- **Số câu trong đề**: chương 1 có 8 câu (K1 2 · K2 6); trong đề mẫu A–D, nhóm LO hôm nay chiếm 5 câu mỗi đề (câu 4–8), FL-1.4.1 và FL-1.5.2 có ở cả 4 đề
- **Chuẩn bị**: [lý thuyết chương 1](../ly-thuyet/ch01-nen-tang-kiem-thu.md) (mục 1.4, 1.5) · [sổ tay lỗi sai](../so-tay-loi-sai.md) · [bài ngày 01](ngay-01-nen-tang-kiem-thu.md)

## Mục tiêu buổi học

Học xong bạn làm được:

1. Xếp đúng một task vào 1 trong 7 nhóm hoạt động test và chọn đúng testware do hoạt động đó tạo ra (FL-1.4.1, FL-1.4.3, K2).
2. Giải thích các yếu tố context ảnh hưởng tới test process và giá trị của traceability (FL-1.4.2, FL-1.4.4, K2).
3. Phân biệt việc của test management role và testing role (FL-1.4.5, K2).
4. Cho ví dụ kỹ năng chung của tester kèm mục đích; nhớ lợi ích của whole team approach (FL-1.5.1 K2, FL-1.5.2 K1).
5. Phân biệt lợi ích và bất lợi của tính độc lập trong test, xếp được các mức độc lập (FL-1.5.3, K2).

## Lộ trình buổi học

| Bước | Việc làm | Thời gian | Link |
|---|---|---|---|
| 1 | Đọc lại sổ tay lỗi sai của buổi 1, tự nói lại 7 nguyên tắc không nhìn tài liệu | 10 phút | [sổ tay lỗi sai](../so-tay-loi-sai.md) · [điểm phải nhớ ngày 01](ngay-01-nen-tang-kiem-thu.md#điểm-phải-nhớ) |
| 2 | Nhóm 1: 7 nhóm hoạt động test, task của từng nhóm, testware tương ứng (học hai LO cùng lúc bằng bảng bên dưới) | 25 phút | [FL-1.4.1](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-141-k2-explain-the-different-test-activities-and-related-tasks--hoạt-động-test-và-nhiệm-vụ) · [FL-1.4.3](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-143-k2-differentiate-the-testware-that-supports-the-test-activities--testware-theo-hoạt-động) |
| 3 | Nhóm 2: context, traceability, hai vai trò | 20 phút | [FL-1.4.2](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-142-k2-explain-the-impact-of-context-on-the-test-process--ảnh-hưởng-của-context) · [FL-1.4.4](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-144-k2-explain-the-value-of-maintaining-traceability--giá-trị-của-traceability) · [FL-1.4.5](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-145-k2-compare-the-different-roles-in-testing--các-vai-trò-trong-testing) |
| 4 | Nhóm 3: kỹ năng, whole team approach, tính độc lập | 15 phút | [FL-1.5.1](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-151-k2-give-examples-of-the-generic-skills-required-for-testing--kỹ-năng-chung-của-tester) · [FL-1.5.2](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-152-k1-recall-the-advantages-of-the-whole-team-approach--lợi-ích-của-whole-team-approach) · [FL-1.5.3](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-153-k2-distinguish-the-benefits-and-drawbacks-of-independence-of-testing--lợi-và-hại-của-tính-độc-lập) |
| 5 | Làm các câu "Câu hỏi luyện kiểu đề thật" cuối 8 mục LO trên, che đáp án | 25 phút | 8 link ở bước 2–4 |
| 6 | Kiểm tra cuối buổi: 10 câu, bấm 12 phút | 15 phút | [kiểm tra cuối buổi](#kiểm-tra-cuối-buổi) |
| 7 | Chấm, chữa, cập nhật tiến độ; đủ 14 LO chương 1 thì tính tổng điểm hai buổi | 10 phút | [tự đánh giá](#tự-đánh-giá) |

## Điểm phải nhớ

Hoạt động, task và testware (FL-1.4.1, FL-1.4.3; syllabus 1.4.1, 1.4.3):

| Hoạt động | Task tiêu biểu | Testware tạo ra |
|---|---|---|
| Test planning | Xác định test objective, chọn approach phù hợp ràng buộc | Test plan, test schedule, risk register, entry / exit criteria |
| Test monitoring và test control | So tiến độ thực tế với kế hoạch; hành động để đạt objective | Test progress report, chỉ thị điều khiển, thông tin risk |
| Test analysis ("test cái gì") | Phân tích test basis, xác định và ưu tiên test condition, đánh giá testability | Test condition đã ưu tiên (vd acceptance criteria), defect report về test basis |
| Test design ("test thế nào") | Biến test condition thành test case; xác định coverage item; test data requirement; thiết kế test environment | Test case, test charter, coverage item, test data requirement, test environment requirement |
| Test implementation | Tạo testware để chạy test; gom test procedure, test suite; lập test execution schedule; dựng và kiểm test environment | Test procedure, test script, test suite, test data, test execution schedule, test environment item (stub, driver, simulator, service virtualization) |
| Test execution | Chạy test theo lịch; so actual với expected; ghi log; phân tích anomaly | Test log, defect report |
| Test completion | Tạo change request cho defect chưa xử lý; lưu trữ testware; tắt test environment về trạng thái đã thỏa thuận; rút kinh nghiệm | Test completion report, action item cải tiến, lessons learned, change request |

| Ý | Nội dung cần nhớ | LO |
|---|---|---|
| Hoạt động không cứng thứ tự | Có vẻ tuần tự nhưng thường làm lặp hoặc song song, cần điều chỉnh theo dự án | FL-1.4.1 |
| 8 nhóm yếu tố context | Stakeholder · team member · business domain · technical factor · project constraint · organizational factor · SDLC · tool | FL-1.4.2 |
| Context ảnh hưởng tới | Test strategy, test technique, mức automation, coverage yêu cầu, mức chi tiết testware, test reporting | FL-1.4.2 |
| Traceability nối | Test basis ↔ testware (test condition, risk, test case) ↔ test result ↔ defect | FL-1.4.4 |
| Giá trị traceability | Đánh giá coverage · test case ↔ requirement để biết requirement đã được phủ · test result ↔ risk để đánh giá residual risk · xác định impact của thay đổi · hỗ trợ audit, IT governance · báo cáo dễ hiểu cho stakeholder | FL-1.4.4 |
| Test management role | Chịu trách nhiệm chung về test process, đội test, dẫn dắt; chủ yếu planning, monitoring, control, completion | FL-1.4.5 |
| Testing role | Chịu trách nhiệm phần kỹ thuật; chủ yếu analysis, design, implementation, execution | FL-1.4.5 |
| Vai trò không phải chức danh | Team leader, test manager, development manager đều có thể làm test management role; một người có thể giữ cả hai vai trò | FL-1.4.5 |
| Kỹ năng và mục đích | Testing knowledge → hiệu quả (effectiveness) · thoroughness, curiosity, tỉ mỉ → tìm defect khó · giao tiếp, lắng nghe → làm việc với stakeholder, báo defect · tư duy phân tích, phản biện, sáng tạo → effectiveness · technical knowledge → hiệu suất (efficiency), vd dùng tool · domain knowledge → hiểu và trao đổi với người dùng | FL-1.5.1 |
| Truyền đạt tin xấu | Tester hay mang tin xấu; confirmation bias; báo defect theo cách xây dựng | FL-1.5.1 |
| Whole team approach | Từ Extreme Programming; ai có đủ kỹ năng thì làm được mọi task; mọi người chịu trách nhiệm chất lượng; chung workspace (thật hoặc ảo) để dễ giao tiếp; lợi ích: team dynamics, giao tiếp, cộng tác, synergy | FL-1.5.2 |
| Khi nào không hợp | Ví dụ safety-critical cần mức độc lập cao | FL-1.5.2 |
| Bốn mức độc lập | Tác giả tự test (không độc lập) → đồng nghiệp cùng đội (một phần) → tester ngoài đội, trong tổ chức (cao) → tester ngoài tổ chức (rất cao); tốt nhất kết hợp nhiều mức | FL-1.5.3 |
| Độc lập: lợi và hại | Lợi: nhận ra loại failure khác nhờ khác nền tảng, góc nhìn, bias; dám phản biện giả định. Hại: bị cô lập, thiếu cộng tác, quan hệ đối đầu; developer mất ý thức trách nhiệm chất lượng; tester bị coi là nút thắt, bị đổ lỗi chậm release | FL-1.5.3 |

## Giải thích chi tiết

Mỗi chủ đề dưới đây là một khái niệm hoặc cặp khái niệm hay ra đề của buổi hôm nay, đọc sau bảng "Điểm phải nhớ" và trước khi làm kiểm tra cuối buổi.

### Test analysis và test design khác nhau thế nào (FL-1.4.1, FL-1.4.3)

Theo syllabus CTFL v4.0.1 mục 1.4.1, hai hoạt động này nối tiếp nhau nhưng trả lời hai câu hỏi khác nhau:
- **Test analysis** nói về "**test cái gì**": từ test basis tìm ra feature test được và định nghĩa test condition.
- **Test design** nói về "**test thế nào**": biến test condition thành test case và các testware khác.

| | **Test analysis** | **Test design** |
|---|---|---|
| Ý chính | Phân tích test basis, xác định feature test được, định nghĩa và ưu tiên test condition theo risk | Triển khai test condition thành test case, test charter; xác định coverage item làm cơ sở chọn input |
| Vấn đề nằm ở | Chưa biết phải test những gì, cái gì quan trọng hơn | Đã biết test cái gì, chưa biết input, kết quả mong đợi, dữ liệu và môi trường cần gì |
| Cách xử lý / dùng khi nào theo syllabus | Đánh giá test basis và test object để tìm defect và đánh giá testability; thường dùng test technique hỗ trợ (1.4.1) | Dùng test technique hỗ trợ; định nghĩa test data requirement, thiết kế test environment, xác định hạ tầng và tool cần thiết (1.4.1) |
| Ngoại lệ / lưu ý syllabus nêu | Trả lời "test cái gì" theo tiêu chí coverage đo được; defect report về test basis chỉ có nếu defect không được sửa ngay | Test charter (cho exploratory testing) cũng là đầu ra của design, không chỉ test case |
| Nguồn gốc / ví dụ syllabus dẫn | Testware: test condition đã ưu tiên (vd acceptance criteria), defect report về test basis (1.4.3) | Testware: test case đã ưu tiên, test charter, coverage item, test data requirement, test environment requirement (1.4.3) |

**Ví dụ để phân biệt:**
- Đọc user story của app gọi xe, ghi ra "cần test giá cước giờ cao điểm" và xếp ưu tiên cao vì rủi ro tính tiền sai → đó là **test analysis**.
- Phát hiện user story không nói giờ cao điểm bắt đầu lúc mấy giờ, báo lại cho product owner → vẫn là **test analysis** (đánh giá test basis).
- Dùng BVA lấy các mốc 16:59 và 17:00, viết test case "đặt xe lúc 17:00, 5 km, giá mong đợi X" → đó là **test design**.
- Ghi "cần dữ liệu 3 tài xế đang online ở quận 1" → đó là **test design** (test data requirement), chưa phải tạo dữ liệu thật.

**Mẹo nhận ra trong đề thi:**
- Đề nói "identify what to test", "define test conditions", "prioritize test conditions", "evaluate test basis", "assess testability" → **test analysis**.
- Đề nói "derive test cases", "coverage items", "test data requirements", "test environment requirements", "test charter" → **test design**.
- **Bẫy:** đề mẫu A câu 4 có lựa chọn "dùng BVA để lấy test data cho test case ở mức tiền tối thiểu"; có chữ "test case" và "coverage item" nên là test design, còn đáp án analysis là "quyết định cần test việc chia tiền giữa nhiều người".
- **Bẫy:** đề mẫu B câu 4 liệt kê test data requirement, test condition, test environment requirement và test case; thấy "test condition" dễ chọn analysis, nhưng cả nhóm thuộc test design (design dùng test condition làm đầu vào).
- **Bẫy:** đề mẫu C câu 4 (Select TWO) hỏi EP và BVA dùng nhiều nhất ở đâu; đáp án là test analysis và test design, không phải implementation hay execution.

Nguồn: Syllabus CTFL v4.0.1, mục 1.4.1, 1.4.3; đề mẫu A câu 4, B câu 4, C câu 4, D câu 4.

### Test design và test implementation khác nhau thế nào (FL-1.4.1, FL-1.4.3)

Theo syllabus CTFL v4.0.1 mục 1.4.1, hai hoạt động hay bị tráo vì cùng nói về test data và test environment, nhưng trả lời hai câu hỏi khác nhau:
- **Test design** nói về **cần gì**: test case, coverage item, yêu cầu về dữ liệu và môi trường.
- **Test implementation** nói về **làm ra để chạy được**: tạo hoặc lấy testware cần cho test execution.

| | **Test design** | **Test implementation** |
|---|---|---|
| Ý chính | Trả lời "test thế nào": test case, coverage item, test data requirement, thiết kế test environment | Chuẩn bị mọi thứ để chạy test: gom test case thành test procedure, test suite; viết test script thủ công và tự động |
| Vấn đề nằm ở | Đặc tả: dữ liệu và môi trường phải **như thế nào** | Hiện thực: dữ liệu thật, môi trường thật, thứ tự chạy |
| Cách xử lý / dùng khi nào theo syllabus | Dùng test technique để tạo test case (1.4.1, chương 4) | Ưu tiên và sắp test procedure vào test execution schedule (5.1.5); dựng test environment và kiểm nó được cài đúng (1.4.1) |
| Ngoại lệ / lưu ý syllabus nêu | Đầu ra là **requirement**: test data requirement, test environment requirement | Đầu ra là **item**: test data, test environment item như stub, driver, simulator, service virtualization |
| Nguồn gốc / ví dụ syllabus dẫn | Test case đã ưu tiên, test charter, coverage item (1.4.3) | Test procedure, test script, test suite, test execution schedule (1.4.3) |

**Ví dụ để phân biệt:**
- Viết "cần một tài khoản ví điện tử có số dư dưới 10.000 đ" → đó là **test design** (test data requirement).
- Tạo tài khoản đó trong database test → đó là **test implementation** (test data).
- Ghi "cần giả lập cổng thanh toán vì cổng thật tính phí" → đó là **test design** (test environment requirement).
- Dựng service virtualization cho cổng thanh toán và chạy thử xem kết nối được chưa → đó là **test implementation** (test environment item).
- Sắp 40 test case thành 5 test procedure, xếp lịch chạy phần thanh toán trước → đó là **test implementation**.

**Mẹo nhận ra trong đề thi:**
- Đề có chữ "requirements", "derive test cases", "coverage items" → **test design**.
- Đề có chữ "test procedures", "test suites", "test scripts", "test execution schedule", "build the test environment", "stubs, drivers", dữ liệu đã có sẵn trong database → **test implementation**.
- **Bẫy:** đề mẫu D câu 5 tả testware bằng lời thay vì gọi tên: dữ liệu trong database dùng làm input và expected result là test data (implementation); danh sách phần tử cần để dựng môi trường là test environment requirement (design); chuỗi test case theo thứ tự chạy là test procedure (implementation).
- **Bẫy:** đề mẫu C câu 5 cài test execution schedule để kéo về test execution; theo đáp án nó là đầu ra của test implementation, còn coverage item thuộc test design.
- **Bẫy:** đề mẫu D câu 4: "tổ chức test case thành test procedure" là implementation, "tạo test case từ test condition" là design.

Nguồn: Syllabus CTFL v4.0.1, mục 1.4.1, 1.4.3; đề mẫu C câu 5, D câu 4, D câu 5.

### Test management role và testing role khác nhau thế nào (FL-1.4.5)

Theo syllabus CTFL v4.0.1 mục 1.4.5, syllabus chỉ xét hai vai trò chính, và chúng trả lời hai câu hỏi khác nhau:
- **Test management role** nói về **ai chịu trách nhiệm chung** cho test process, đội test và việc dẫn dắt hoạt động test.
- **Testing role** nói về **ai chịu trách nhiệm phần kỹ thuật** (engineering) của testing.

| | **Test management role** | **Testing role** |
|---|---|---|
| Ý chính | Trách nhiệm chung về test process, test team, dẫn dắt | Trách nhiệm chung về khía cạnh kỹ thuật của testing |
| Vấn đề nằm ở | Kế hoạch, tiến độ, điều chỉnh, khép lại | Phân tích, thiết kế, chuẩn bị và chạy test |
| Cách xử lý / dùng khi nào theo syllabus | Chủ yếu test planning, test monitoring, test control, test completion | Chủ yếu test analysis, test design, test implementation, test execution |
| Ngoại lệ / lưu ý syllabus nêu | Trong Agile, một số task quản lý test có thể do Agile team làm; task trải trên nhiều team hoặc cả tổ chức có thể do test manager ngoài team làm | Việc giao cho từng vai trò còn phụ thuộc context dự án, sản phẩm, kỹ năng người đảm nhận và tổ chức |
| Nguồn gốc / ví dụ syllabus dẫn | Team leader, test manager, development manager đều có thể đảm nhận | Một người có thể giữ cả hai vai trò cùng lúc |

**Ví dụ để phân biệt:**
- Viết test plan, ước lượng effort cho release app ngân hàng → đó là **test management role**.
- Thấy tiến độ chậm, quyết định dồn người sang test chức năng chuyển khoản → đó là **test management role** (test control).
- Viết test completion report gửi stakeholder → đó là **test management role** (test completion).
- Phân tích user story chuyển khoản, cấu hình test environment, chạy test → đó là **testing role**.

**Mẹo nhận ra trong đề thi:**
- Xếp task vào hoạt động trước, rồi mới suy ra vai trò: planning, monitoring, control, completion → **test management role**.
- Analysis, design, implementation, execution → **testing role**.
- **Bẫy:** đề mẫu A câu 6 (Select TWO): cấu hình test environment và phân tích test basis là testing role; lập test plan là vai trò quản lý, còn duy trì product backlog là việc của product owner.
- **Bẫy:** đề mẫu D câu 6: đánh giá testability, định nghĩa test environment requirement đều thuộc analysis hoặc design nên là testing role; chỉ "tạo test completion report" là test management role.
- **Bẫy:** đề mẫu C câu 6: lựa chọn "testing role lo monitoring và control" sai vì tráo hoạt động; "trong Agile, testing role do một người ngoài team đảm nhận" sai; đáp án nói task quản lý trải nhiều team do test manager ngoài team làm, một số task do chính team làm.
- **Bẫy:** đề hay ghép vai trò với chức danh; syllabus nói vai trò không gắn với chức danh cố định.

Nguồn: Syllabus CTFL v4.0.1, mục 1.4.5; đề mẫu A câu 6, C câu 6, D câu 6.

### Traceability hiểu thế nào (FL-1.4.4)

Theo syllabus CTFL v4.0.1 mục 1.4.4, traceability là mối nối được thiết lập và duy trì suốt test process giữa test basis và mọi thứ sinh ra từ nó.

| Khía cạnh | Giải thích |
|---|---|
| Nối những gì | Phần tử test basis ↔ testware gắn với chúng (test condition, risk, test case) ↔ test result ↔ defect |
| Vì sao cần | Để test monitoring và test control hiệu quả |
| Giá trị chính | Hỗ trợ đánh giá coverage; càng hữu ích nếu test basis có tiêu chí coverage đo được, dùng như KPI cho thấy test objective đạt tới đâu |
| Ví dụ syllabus dẫn | Test case ↔ requirement: kiểm requirement đã được test case phủ chưa; test result ↔ risk: đánh giá mức residual risk |
| Giá trị khác | Xác định impact của thay đổi; hỗ trợ audit; đáp ứng tiêu chí IT governance; làm test progress report và test completion report dễ hiểu nhờ có trạng thái của từng phần tử test basis |
| Thông tin cung cấp | Đánh giá chất lượng sản phẩm, năng lực quy trình, tiến độ dự án so với mục tiêu kinh doanh |
| Ngoại lệ / lưu ý | Syllabus không nêu ngoại lệ |

**Ví dụ từng bước:**
- Requirement R7 của app đặt vé máy bay: "hoàn tiền trong 7 ngày khi hủy vé".
- Test analysis ra test condition C7 gắn với R7 và risk RK3 "hoàn tiền sai".
- Test design ra test case T7a, T7b gắn với C7.
- Chạy: T7a pass, T7b fail, mở defect D21 gắn với T7b.
- Báo cáo đọc được: R7 đã có test phủ, chưa đạt vì D21 còn mở, RK3 vẫn còn residual risk.
- Khi R7 đổi thành "hoàn tiền trong 5 ngày", lần ngược từ R7 biết ngay C7, T7a, T7b phải sửa (impact của thay đổi).

**Mẹo nhận ra trong đề thi:**
- Đề nói "requirements are covered" → traceability test case ↔ requirement.
- Đề nói "residual risk" → traceability **mọi** risk ↔ test result.
- Đề nói "impact of changes", "audit", "IT governance", "progress against business goals" → đều là giá trị của traceability.
- **Bẫy:** đề mẫu B câu 6 có lựa chọn "trace risk đã mitigate với test case đã pass để xác định residual risk"; sai vì phải trace tất cả risk với test result, risk nào không có test pass mới lộ ra là residual risk.
- **Bẫy:** cũng câu đó, "trace tester với test case fail để đo kỹ năng tester" và "trace risk với test condition để quyết định risk nào đáng test" đều sai; đáp án là trace user requirement với test result để đo tiến độ so với mục tiêu kinh doanh.

Nguồn: Syllabus CTFL v4.0.1, mục 1.4.4; đề mẫu B câu 6.

### Lợi ích và bất lợi của tính độc lập trong test khác nhau thế nào (FL-1.5.3)

Theo syllabus CTFL v4.0.1 mục 1.5.3, cùng một đặc điểm "tester đứng tách khỏi tác giả" sinh ra hai mặt:
- **Lợi ích** nói về **chất lượng việc tìm defect**: người khác nền tảng, khác bias thấy được thứ tác giả không thấy.
- **Bất lợi** nói về **quan hệ và trách nhiệm trong nhóm**: tách xa thì dễ cô lập, đối đầu, đổ lỗi.

| | **Lợi ích** | **Bất lợi** |
|---|---|---|
| Ý chính | Tester độc lập dễ nhận ra loại failure và defect khác với developer nhờ khác nền tảng, góc nhìn kỹ thuật và bias | Tester độc lập có thể bị cô lập khỏi đội phát triển |
| Vấn đề nằm ở | Cognitive bias của tác giả khác của tester (Salman 1995) | Khoảng cách giữa tester và developer |
| Cách xử lý / dùng khi nào theo syllabus | Tester độc lập kiểm tra, phản biện, bác bỏ giả định của stakeholder khi đặc tả và hiện thực hệ thống | Syllabus không nêu cách khắc phục riêng; syllabus khuyên hầu hết dự án kết hợp nhiều mức độc lập: developer làm component và component integration testing, đội test làm system và system integration testing, đại diện kinh doanh làm acceptance testing |
| Ngoại lệ / lưu ý syllabus nêu | Độc lập không thay được sự am hiểu: developer vẫn tìm được hiệu quả nhiều defect trong code của mình | Hậu quả cụ thể: thiếu cộng tác, vấn đề giao tiếp, quan hệ đối đầu; developer mất ý thức trách nhiệm chất lượng; tester bị coi là nút thắt, bị đổ lỗi chậm release |
| Nguồn gốc / ví dụ syllabus dẫn | Bốn mức: tác giả (không độc lập), đồng nghiệp cùng đội (một phần), tester ngoài đội trong tổ chức (cao), tester ngoài tổ chức (rất cao) | Safety-critical có thể cần mức độc lập cao dù whole team approach có lợi (1.5.2) |

**Ví dụ để phân biệt:**
- Tester ngoài đội hỏi lại giả định "người dùng luôn có mạng khi thanh toán" mà dev và BA mặc định → đó là **lợi ích**.
- Tester nền tảng nghiệp vụ kế toán bắt được lỗi làm tròn mà dev không để ý → đó là **lợi ích**.
- Đội test ngồi tòa nhà khác, chỉ nói chuyện qua ticket, hai bên bắt đầu đổ lỗi nhau → đó là **bất lợi**.
- Developer nghĩ "có QA lo rồi" nên không tự test → đó là **bất lợi**.

**Mẹo nhận ra trong đề thi:**
- Đề nói "different perspectives", "different biases", "challenge assumptions" → **lợi ích**.
- Đề nói "isolated", "different location", "adversarial", "confrontational", "bottleneck", "blamed for delays", "developers think testers are accountable for quality" → **bất lợi**.
- **Bẫy:** đề mẫu D câu 8 đưa "tester làm việc ở địa điểm khác developer" vào danh sách; nghe như dấu hiệu độc lập tốt nhưng đó là sự cô lập, thuộc bất lợi; đáp án chỉ gồm phản biện giả định và bias khác nhau.
- **Bẫy:** đề mẫu C câu 8: "developer quen code nên chỉ tìm được ít defect" sai (syllabus nói ngược lại); "độc lập bắt buộc phải là tester ngoài tổ chức" sai; "tester trong đội dễ bị đổ lỗi hơn" sai vì tester ngoài đội mới dễ bị cô lập và đổ lỗi.

Nguồn: Syllabus CTFL v4.0.1, mục 1.5.2, 1.5.3; đề mẫu C câu 8, D câu 8.

## Kiểm tra cuối buổi

10 câu (K1 2 · K2 8), bấm 12 phút.

**Câu 1** · K2 · FL-1.4.1

A new version of a concert streaming app has been released, and the testers are wrapping up their work for this milestone.<br>
*Một phiên bản mới của ứng dụng phát trực tiếp hòa nhạc đã được phát hành, và các tester đang khép lại công việc cho mốc này.*

Which of their tasks belongs to test completion?<br>
*Việc nào của họ thuộc test completion?*

a) Setting up the servers of the test lab and checking that they work as intended<br>
*Dựng các server của phòng lab test và kiểm tra chúng hoạt động như dự định*

b) Returning the test lab to the state agreed with the operations team<br>
*Đưa phòng lab test về trạng thái đã thỏa thuận với nhóm vận hành*

c) Checking the observed outcomes of each test against the predicted outcomes<br>
*Kiểm tra kết quả quan sát được của từng test so với kết quả dự đoán*

d) Specifying which customer accounts and playlists the tests will need<br>
*Xác định các tài khoản khách hàng và playlist mà các test sẽ cần*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-1.4.1

b) is correct: returning the test lab to the agreed state is shutting down the test environment to an agreed state, a test completion task (syllabus 1.4.1), together with creating change requests, archiving testware, learning lessons and writing the test completion report.<br>
*b) đúng: đưa test lab về trạng thái đã thỏa thuận chính là tắt test environment về trạng thái đã thỏa thuận, một task của test completion (syllabus 1.4.1), cùng với tạo change request, lưu trữ testware, rút kinh nghiệm, viết test completion report.*

a) is wrong: setting up and checking the test environment is test implementation.<br>
*a) sai: dựng và kiểm test environment là test implementation.*

c) is wrong: comparing actual results with expected results is test execution.<br>
*c) sai: so kết quả thực tế với kết quả mong đợi là test execution.*

d) is wrong: defining the test data needed is a test data requirement, which belongs to test design.<br>
*d) sai: xác định cần dữ liệu test nào là test data requirement, thuộc test design.*

Nguồn: CTFL v4.0.1, mục 1.4.1
</details>

**Câu 2** · K2 · FL-1.4.1

Which of the following statements about the test activities is correct?<br>
*Phát biểu nào sau đây về các hoạt động test là đúng?*

a) Test analysis answers the question "how to test?"<br>
*Test analysis trả lời câu hỏi "test như thế nào?"*

b) Test design answers the question "what to test?" in terms of measurable coverage criteria<br>
*Test design trả lời câu hỏi "test cái gì?" theo các tiêu chí coverage đo được*

c) The test activities must always be performed in the same fixed sequence, whatever the project<br>
*Các hoạt động test luôn phải được thực hiện theo cùng một trình tự cố định, bất kể dự án nào*

d) Although they may appear to follow a logical sequence, the test activities are often implemented iteratively or in parallel<br>
*Dù có vẻ đi theo một trình tự logic, các hoạt động test thường được thực hiện lặp lại hoặc song song*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-1.4.1

d) is correct: syllabus 1.4.1 says the test activities may appear sequential but are often implemented iteratively or in parallel, and need to be tailored to the system and the project.<br>
*d) đúng: syllabus 1.4.1 nói các hoạt động test trông như tuần tự nhưng thường được làm lặp hoặc song song, và cần điều chỉnh theo hệ thống, dự án.*

a) is wrong: test analysis answers "what to test?"; "how to test?" is test design.<br>
*a) sai: test analysis trả lời "test cái gì?"; "test thế nào?" là test design.*

b) is wrong: it is reversed; "what to test?" in terms of measurable coverage criteria is test analysis.<br>
*b) sai: đảo chiều; "test cái gì?" theo tiêu chí coverage đo được là test analysis.*

c) is wrong: it contradicts the syllabus statement above; the test process is also tailored to the context (1.4, 1.4.2).<br>
*c) sai: trái với câu trên của syllabus; test process còn được điều chỉnh theo context (1.4, 1.4.2).*

Nguồn: CTFL v4.0.1, mục 1.4.1
</details>

**Câu 3** · K2 · FL-1.4.2

The testers of a port container terminal system have never applied test techniques and need training before they can use them in the next release.<br>
*Các tester của một hệ thống cảng container chưa từng áp dụng kỹ thuật test và cần được đào tạo trước khi có thể dùng chúng trong bản phát hành tới.*

Which contextual factor of the test process does this situation describe?<br>
*Tình huống này mô tả yếu tố bối cảnh (contextual factor) nào của test process?*

a) Business domain<br>
*Business domain*

b) Technical factors<br>
*Technical factors*

c) Team members<br>
*Team members*

d) Project constraints<br>
*Project constraints*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-1.4.2

c) is correct: syllabus 1.4.2 places skills, knowledge, experience and training needs in the "team members" group.<br>
*c) đúng: syllabus 1.4.2 xếp kỹ năng, kiến thức, kinh nghiệm, nhu cầu đào tạo vào nhóm "team members".*

a) is wrong: the business domain is about the criticality of the test object, risks, market needs and legal regulations.<br>
*a) sai: business domain là mức trọng yếu của test object, risk, nhu cầu thị trường, quy định pháp lý.*

b) is wrong: technical factors are the type of software, the architecture and the technology.<br>
*b) sai: technical factors là loại phần mềm, kiến trúc, công nghệ.*

d) is wrong: project constraints are scope, time, budget and resources; the scenario is about the skills and training of the team.<br>
*d) sai: project constraints là phạm vi, thời gian, ngân sách, nguồn lực; tình huống nói về kỹ năng và đào tạo của người trong đội.*

Nguồn: CTFL v4.0.1, mục 1.4.2
</details>

**Câu 4** · K2 · FL-1.4.3

To test a port container terminal system, the team creates a service virtualization that imitates the interface of the customs authority.<br>
*Để test một hệ thống cảng container, nhóm tạo một service virtualization mô phỏng interface của cơ quan hải quan.*

In which test activity is this work product typically created?<br>
*Work product này thường được tạo ra trong hoạt động test nào?*

a) Test implementation<br>
*Test implementation*

b) Test design<br>
*Test design*

c) Test analysis<br>
*Test analysis*

d) Test execution<br>
*Test execution*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-1.4.3

a) is correct: syllabus 1.4.3 places test environment elements (stubs, drivers, simulators, service virtualization) among the work products of test implementation.<br>
*a) đúng: syllabus 1.4.3 xếp test environment item (stub, driver, simulator, service virtualization) vào work product của test implementation.*

b) is wrong: test design only creates test environment **requirements** (which environment is needed); it does not build it.<br>
*b) sai: test design chỉ tạo test environment **requirement** (cần môi trường gì), chưa dựng thứ đó.*

c) is wrong: test analysis creates test conditions and defect reports about the test basis.<br>
*c) sai: test analysis tạo test condition và defect report về test basis.*

d) is wrong: test execution creates test logs and defect reports.<br>
*d) sai: test execution tạo test log và defect report.*

Nguồn: CTFL v4.0.1, mục 1.4.3
</details>

**Câu 5** · K2 · FL-1.4.4

Before go-live of an emergency dispatch system, the test manager must tell the stakeholders which level of risk still remains in the system.<br>
*Trước khi go-live một hệ thống điều phối cấp cứu, test manager phải cho các stakeholder biết mức rủi ro nào vẫn còn lại trong hệ thống.*

Which kind of traceability is MOST useful for this purpose?<br>
*Loại traceability nào HỮU ÍCH NHẤT cho mục đích này?*

a) Traceability between the test cases and the testers who designed them<br>
*Traceability giữa các test case và những tester đã thiết kế chúng*

b) Traceability between the test results and the risks<br>
*Traceability giữa kết quả test và các rủi ro*

c) Traceability between the defects and the developers who fixed them<br>
*Traceability giữa các defect và những developer đã sửa chúng*

d) Traceability between the test procedures and the test environments<br>
*Traceability giữa các test procedure và các test environment*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-1.4.4

b) is correct: syllabus 1.4.4 gives the example of traceability from test results to risks, used to evaluate the level of residual risk in a test object.<br>
*b) đúng: syllabus 1.4.4 nêu ví dụ traceability từ test result tới risk dùng để đánh giá mức residual risk của test object.*

a) is wrong: traceability is not meant to track individual testers; the syllabus gives no such example.<br>
*a) sai: traceability không nhằm theo dõi cá nhân tester; syllabus không nêu ví dụ này.*

c) is wrong: linking defects to the people who fixed them does not show which risks remain.<br>
*c) sai: nối defect với người sửa không cho biết risk nào còn lại.*

d) is wrong: linking test procedures to environments does not answer the question about risk.<br>
*d) sai: nối test procedure với môi trường không trả lời câu hỏi về risk.*

Nguồn: CTFL v4.0.1, mục 1.4.4
</details>

**Câu 6** · K2 · FL-1.4.5

In a company that develops a fleet tracking system, one person takes on the test management role for the next release.<br>
*Ở một công ty phát triển hệ thống theo dõi đội xe, một người đảm nhận vai trò test management cho bản phát hành tới.*

Which TWO test activities will this role MAINLY focus on?<br>
*Vai trò này sẽ tập trung CHỦ YẾU vào HAI hoạt động test nào?*

a) Test planning<br>
*Test planning*

b) Test analysis<br>
*Test analysis*

c) Test design<br>
*Test design*

d) Test execution<br>
*Test execution*

e) Test completion<br>
*Test completion*

Select TWO options.<br>
*Chọn HAI đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a, e** · K2 · FL-1.4.5

a) and e) are correct: syllabus 1.4.5 says the test management role focuses mainly on test planning, test monitoring, test control and test completion; among the options only planning (a) and completion (e) appear.<br>
*a) và e) đúng: syllabus 1.4.5 nói test management role tập trung chủ yếu vào test planning, test monitoring, test control và test completion; trong các lựa chọn chỉ có planning (a) và completion (e).*

b), c), d) are wrong: test analysis, test design and test execution (together with test implementation) are the focus of the testing role.<br>
*b), c), d) sai: test analysis, test design, test execution (cùng test implementation) là trọng tâm của testing role.*

Remember: the two roles share the 7 groups of test activities; a role is not a job title, and one person can hold both.<br>
*Ghi nhớ: hai vai trò chia nhau 7 nhóm hoạt động test; vai trò không phải chức danh, một người có thể giữ cả hai.*

Nguồn: CTFL v4.0.1, mục 1.4.5
</details>

**Câu 7** · K2 · FL-1.5.1

Which of the following correctly pairs a generic skill of a tester with its purpose?<br>
*Phương án nào sau đây ghép đúng một kỹ năng chung (generic skill) của tester với mục đích của nó?*

a) Domain knowledge, to increase the efficiency of testing by automating tests<br>
*Kiến thức nghiệp vụ (domain knowledge), để tăng efficiency của testing bằng cách tự động hóa test*

b) Thoroughness and curiosity, to communicate effectively with business representatives<br>
*Sự kỹ lưỡng và tò mò, để giao tiếp hiệu quả với đại diện nghiệp vụ*

c) Testing knowledge, to be able to talk with business representatives in their own terms<br>
*Kiến thức kiểm thử (testing knowledge), để có thể nói chuyện với đại diện nghiệp vụ bằng ngôn ngữ của họ*

d) Technical knowledge, to increase the efficiency of testing, for example by using appropriate test tools<br>
*Kiến thức kỹ thuật (technical knowledge), để tăng efficiency của testing, ví dụ bằng cách dùng test tool phù hợp*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-1.5.1

d) is correct: syllabus 1.5.1 pairs technical knowledge with increasing the efficiency of testing, for example by using appropriate tools.<br>
*d) đúng: syllabus 1.5.1 ghép technical knowledge với việc tăng efficiency của testing, vd dùng tool phù hợp.*

a) is wrong: domain knowledge is used to understand and communicate with end users and business representatives.<br>
*a) sai: domain knowledge dùng để hiểu và trao đổi với người dùng cuối, đại diện nghiệp vụ.*

b) is wrong: thoroughness and curiosity are used to find defects, especially those that are hard to find; communicating with stakeholders is the purpose of communication skills.<br>
*b) sai: thoroughness, curiosity dùng để tìm defect, nhất là defect khó tìm; giao tiếp với stakeholder là mục đích của kỹ năng giao tiếp.*

c) is wrong: testing knowledge is used to increase effectiveness, for example by using test techniques; talking with business representatives is the purpose of domain knowledge.<br>
*c) sai: testing knowledge dùng để tăng effectiveness, vd dùng test technique; trao đổi với đại diện nghiệp vụ là mục đích của domain knowledge.*

Nguồn: CTFL v4.0.1, mục 1.5.1
</details>

**Câu 8** · K1 · FL-1.5.2

In the whole team approach, why do the team members share the same workspace, physical or virtual?<br>
*Trong whole team approach, vì sao các thành viên dùng chung không gian làm việc, thật hoặc ảo?*

a) Because co-location facilitates communication and interaction<br>
*Vì làm việc cùng chỗ giúp việc giao tiếp và tương tác dễ dàng hơn*

b) So that managers can monitor the work of each team member<br>
*Để quản lý có thể giám sát công việc của từng thành viên*

c) Because regulations require developers and testers to sit together<br>
*Vì quy định bắt buộc developer và tester ngồi cùng nhau*

d) To keep the testers independent of the developers<br>
*Để giữ tester độc lập với developer*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K1 · FL-1.5.2

a) is correct: syllabus 1.5.2 says team members share a workspace (physical or virtual) because co-location facilitates communication and interaction.<br>
*a) đúng: syllabus 1.5.2 nói thành viên chung workspace (thật hoặc ảo) vì ngồi cùng nhau giúp giao tiếp và tương tác.*

b) is wrong: the syllabus names no monitoring purpose.<br>
*b) sai: syllabus không nêu mục đích giám sát.*

c) is wrong: there is no such regulation in the syllabus.<br>
*c) sai: không có quy định nào như vậy trong syllabus.*

d) is wrong: sharing a workspace is not about independence; on the contrary, a need for high independence is a reason not to use the whole team approach.<br>
*d) sai: ngồi chung không nhằm giữ độc lập; ngược lại, độc lập cao là lý do có khi không dùng whole team approach.*

Nguồn: CTFL v4.0.1, mục 1.5.2
</details>

**Câu 9** · K1 · FL-1.5.2

In which of the following situations may the whole team approach NOT be appropriate?<br>
*Trong tình huống nào sau đây whole team approach có thể KHÔNG phù hợp?*

a) The team works in a shared virtual workspace<br>
*Nhóm làm việc trong một không gian làm việc ảo dùng chung*

b) Business representatives are members of the team<br>
*Đại diện nghiệp vụ là thành viên của nhóm*

c) The product is safety-critical and a high level of test independence is needed<br>
*Sản phẩm là hệ thống an toàn trọng yếu (safety-critical) và cần mức độc lập kiểm thử cao*

d) The team follows Extreme Programming practices<br>
*Nhóm theo các thực hành Extreme Programming*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K1 · FL-1.5.2

c) is correct: syllabus 1.5.2 says the whole team approach is not always appropriate, for example in safety-critical situations where a high level of test independence is needed.<br>
*c) đúng: syllabus 1.5.2 nói whole team approach không phải lúc nào cũng hợp, vd tình huống safety-critical cần mức độc lập test cao.*

a) is wrong: a virtual workspace is still a shared workspace of the whole team approach.<br>
*a) sai: workspace ảo vẫn là một dạng chung workspace của whole team approach.*

b) is wrong: testers working with business representatives is part of the whole team approach.<br>
*b) sai: tester cộng tác với đại diện nghiệp vụ là một phần của whole team approach.*

d) is wrong: the whole team approach comes from Extreme Programming, so XP is not a reason not to use it.<br>
*d) sai: whole team approach bắt nguồn từ Extreme Programming, nên XP không phải lý do để không dùng.*

Nguồn: CTFL v4.0.1, mục 1.5.2
</details>

**Câu 10** · K2 · FL-1.5.3

The components of a dental clinic scheduling system can be tested by:<br>
*Các component của một hệ thống đặt lịch phòng khám nha khoa có thể được test bởi:*

1. Testers of an external testing company<br>
   *Tester của một công ty kiểm thử bên ngoài*

2. The author of the component<br>
   *Chính tác giả của component*

3. A developer from the same team as the author<br>
   *Một developer cùng nhóm với tác giả*

4. Testers from the company's test department, outside the author's team<br>
   *Tester của phòng test trong công ty, ngoài nhóm của tác giả*

Which option lists them from the LOWEST to the HIGHEST level of independence?<br>
*Phương án nào liệt kê họ theo thứ tự từ mức độc lập THẤP NHẤT tới CAO NHẤT?*

a) 2, 3, 4, 1<br>
*2, 3, 4, 1*

b) 3, 2, 4, 1<br>
*3, 2, 4, 1*

c) 2, 4, 3, 1<br>
*2, 4, 3, 1*

d) 2, 3, 1, 4<br>
*2, 3, 1, 4*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-1.5.3

a) is correct: syllabus 1.5.3: authors testing their own work means no independence; a colleague from the same team means some independence; testers outside the team but within the organization mean high independence; testers from outside the organization mean very high independence. Order 2 → 3 → 4 → 1.<br>
*a) đúng: syllabus 1.5.3: tác giả tự test là không độc lập; đồng nghiệp cùng đội là một phần độc lập; tester ngoài đội nhưng trong tổ chức là độc lập cao; tester ngoài tổ chức là rất cao. Thứ tự 2 → 3 → 4 → 1.*

b) is wrong: it puts the colleague below the author.<br>
*b) sai: đặt đồng nghiệp thấp hơn chính tác giả.*

c) is wrong: it puts the company's test department below the colleague from the same team.<br>
*c) sai: đặt phòng test của công ty thấp hơn đồng nghiệp cùng đội.*

d) is wrong: it puts the external company below the internal test department.<br>
*d) sai: đặt công ty bên ngoài thấp hơn phòng test nội bộ.*

Nguồn: CTFL v4.0.1, mục 1.5.3
</details>

<details><summary>Bảng đáp án / Answer key</summary>

| Câu | Đáp án | LO |
|---|---|---|
| 1 | b | FL-1.4.1 (K2) |
| 2 | d | FL-1.4.1 (K2) |
| 3 | c | FL-1.4.2 (K2) |
| 4 | a | FL-1.4.3 (K2) |
| 5 | b | FL-1.4.4 (K2) |
| 6 | a, e | FL-1.4.5 (K2) |
| 7 | d | FL-1.5.1 (K2) |
| 8 | a | FL-1.5.2 (K1) |
| 9 | c | FL-1.5.2 (K1) |
| 10 | a | FL-1.5.3 (K2) |

</details>

## Tự đánh giá

| Điểm | Kết luận | Việc tiếp theo |
|---|---|---|
| ≥ 8/10 | Qua | Tick LO, chương 1 xong; sang ngày 3 |
| 6–7 | Chưa chắc | Sai câu 1, 2, 4, 6: học lại bảng hoạt động – task – testware; sai câu 7–10: đọc lại [mục 1.5 trong lý thuyết](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-151-k2-give-examples-of-the-generic-skills-required-for-testing--kỹ-năng-chung-của-tester) |
| < 6 | Chưa qua | Học lại bước 2–4, tự chép bảng hoạt động – testware ra giấy không nhìn tài liệu, làm lại cả 10 câu |

- Tick FL-1.4.1 → FL-1.5.3 trong [checklist 64 LO](../lo-trinh/checklist-64-lo.md#chương-1-fundamentals-of-testing), ghi mức "Tự tin" 1–3.
- Ghi điểm và thời gian vào dòng ngày 2 của [tiến độ](../tien-do.md); cộng với điểm ngày 1 để biết tỉ lệ đúng chương 1 (mục tiêu ≥ 70 %).
- Câu sai ghi vào [sổ tay lỗi sai](../so-tay-loi-sai.md), nguồn "bài học ngày 02 câu N".

## Bẫy của chủ đề này

1. **Tráo hoạt động**: cùng một chủ đề nhưng mỗi hoạt động tạo một thứ khác, vd test environment requirement (design) với test environment item (implementation), test condition (analysis) với test case (design). Theo giải thích đề mẫu C câu 4, EP và BVA dùng nhiều nhất ở test analysis và test design; đề mẫu C câu 5 và D câu 5 hỏi testware thuộc hoạt động nào.
2. **Yếu tố context "nghe có lý"**: theo giải thích đề mẫu A câu 5, SDLC, product risk và yêu cầu quy định ảnh hưởng đáng kể tới test approach; số defect của dự án trước và cách dựng test environment thì không đáng kể.
3. **Residual risk cần trace mọi risk**: theo giải thích đề mẫu B câu 6, muốn đánh giá residual risk phải có traceability giữa tất cả risk và test result, không chỉ những risk đã có test pass.
4. **Vai trò theo hoạt động, không theo chức danh**: theo giải thích đề mẫu D câu 6, test completion report là đầu ra chính của test completion nên thuộc test management role; đề mẫu A câu 6 là câu Select TWO về việc của testing role.
5. **Whole team approach có điều kiện**: "ai cũng làm được mọi task" chỉ đúng khi người đó có kỹ năng và kiến thức cần thiết (giải thích đề mẫu B câu 8).
6. **Biến bất lợi thành lợi ích**: theo giải thích đề mẫu C câu 8 và D câu 8, tester độc lập dễ rơi vào quan hệ đối đầu, bị coi là nút thắt và bị đổ lỗi chậm release; lựa chọn khen sự tách biệt là bẫy.
