# Đáp án đề thi thử CTFL v4.0: đề 02

Bảng đáp án, giải thích từng câu theo syllabus CTFL v4.0.1 và bảng chấm điểm theo chương cho [đề 02](de-02.md).

- **Cách chấm**: 1 điểm mỗi câu; câu "Select TWO options" phải chọn đúng cả 2 lựa chọn mới được điểm
- **Điểm đỗ**: 26/40 (65 %); mục tiêu trước khi đăng ký thi là ≥ 32/40
- **Nguồn**: syllabus CTFL v4.0.1 (mục ghi trong từng câu); Exam Structure & Rules Tables v1.21
- **Ghi chú**: câu hỏi tự soạn; chỗ ghi "cùng dạng với đề mẫu B câu N" chỉ nói về dạng câu, không chép nội dung

## Bảng đáp án

| Câu | Đáp án | LO | K |
|---|---|---|---|
| 1 | b | FL-1.1.1 | K1 |
| 2 | a | FL-1.2.1 | K2 |
| 3 | c | FL-1.2.2 | K1 |
| 4 | a | FL-1.3.1 | K2 |
| 5 | d | FL-1.4.2 | K2 |
| 6 | b | FL-1.4.4 | K2 |
| 7 | c | FL-1.5.1 | K2 |
| 8 | b | FL-1.5.3 | K2 |
| 9 | d | FL-2.1.2 | K1 |
| 10 | c | FL-2.1.3 | K1 |
| 11 | a | FL-2.1.4 | K2 |
| 12 | a, d | FL-2.1.6 | K2 |
| 13 | c | FL-2.2.1 | K2 |
| 14 | a | FL-2.2.3 | K2 |
| 15 | d | FL-3.1.2 | K2 |
| 16 | b | FL-3.2.1 | K1 |
| 17 | c | FL-3.2.2 | K2 |
| 18 | c | FL-3.2.5 | K1 |
| 19 | d | FL-4.1.1 | K2 |
| 20 | b | FL-4.2.1 | K3 |
| 21 | c | FL-4.2.2 | K3 |
| 22 | c | FL-4.2.3 | K3 |
| 23 | b | FL-4.2.4 | K3 |
| 24 | c | FL-4.3.1 | K2 |
| 25 | b | FL-4.3.2 | K2 |
| 26 | a | FL-4.4.3 | K2 |
| 27 | d | FL-4.5.1 | K2 |
| 28 | b | FL-4.5.2 | K2 |
| 29 | d | FL-4.5.3 | K3 |
| 30 | a | FL-5.1.3 | K2 |
| 31 | b | FL-5.1.4 | K3 |
| 32 | c | FL-5.1.5 | K3 |
| 33 | d | FL-5.1.7 | K2 |
| 34 | a | FL-5.2.1 | K1 |
| 35 | d | FL-5.2.2 | K2 |
| 36 | a | FL-5.2.3 | K2 |
| 37 | d | FL-5.3.3 | K2 |
| 38 | a | FL-5.5.1 | K3 |
| 39 | b | FL-6.1.1 | K2 |
| 40 | c, e | FL-6.2.1 | K1 |

## Giải thích từng câu

### Câu 1 (FL-1.1.1, K1)

**Đáp án: b**

- **Vì sao đúng**: khách hàng thật dùng thử trong môi trường thật để xem có làm được việc của họ không là validation: kiểm tra test object có đầy đủ và chạy như stakeholder mong đợi (mục 1.1.1; mục 1.1 phân biệt verification và validation).
- **a) sai**: tình huống không nhắc tới hợp đồng, luật hay quy định.
- **c) sai**: verification là đối chiếu với requirement đã đặc tả; ở đây thước đo là nhu cầu thực của khách hàng.
- **d) sai**: tình huống không đo coverage.
- **Mẹo**: "real users, real environment, can they do their tasks" → validation; "against the specification" → verification.

### Câu 2 (FL-1.2.1, K2)

**Đáp án: a**

- **Vì sao đúng**: testing là cách đánh giá trực tiếp chất lượng test object ở các giai đoạn của SDLC; kết quả đo được dùng cho các quyết định chuyển giai đoạn, ví dụ quyết định release (mục 1.2.1).
- **b) sai**: testing không trực tiếp gỡ defect; việc gỡ defect là debugging, testing chỉ góp phần gián tiếp vào chất lượng.
- **c) sai**: "indirect representation of users" là đóng góp có thật, nhưng tình huống nói về số liệu chất lượng dùng cho quyết định release.
- **d) sai**: tình huống không nhắc tới quy định pháp lý.
- **Mẹo**: "go/no-go", "release decision", "quality measures" → testing đánh giá trực tiếp chất lượng.

### Câu 3 (FL-1.2.2, K1)

**Đáp án: c**

- **Vì sao đúng**: QA hướng quy trình, phòng ngừa, tập trung vào triển khai và cải tiến quy trình (mục 1.2.2); cải tiến quy trình phát triển để bớt defect là QA.
- **a) sai**: phát hiện defect trong bản release là testing (hướng sản phẩm, khắc phục).
- **b) sai**: chạy regression test là testing.
- **d) sai**: review user story là static testing, vẫn là testing.
- **Mẹo**: QA = process + preventive; testing = product + corrective, là một dạng quality control.

### Câu 4 (FL-1.3.1, K2)

**Đáp án: a**

- **Vì sao đúng**: một số ít component chứa phần lớn defect (nguyên tắc defects cluster together, minh họa nguyên lý Pareto); cụm defect dự đoán hoặc quan sát được là đầu vào quan trọng cho risk-based testing (mục 1.3).
- **b) sai**: early testing nói về làm test sớm để giảm chi phí; tình huống không nói về thời điểm test.
- **c) sai**: tests wear out nói về bộ test lặp lại mất tác dụng; ở đây bộ test vẫn tìm ra nhiều defect.
- **d) sai**: exhaustive testing là không thể nên phải tập trung nỗ lực, nhưng lý do chọn payroll là sự tập trung của defect, đúng nội dung nguyên tắc 4.
- **Mẹo**: số liệu kiểu "70 % defect ở 10 % code" là dấu hiệu chuẩn của defect clustering.

### Câu 5 (FL-1.4.2, K2)

**Đáp án: d**

- **Vì sao đúng**: ngân sách và nhân lực thuộc project constraints (scope, time, budget, resources); các yếu tố bối cảnh ảnh hưởng tới test strategy, kỹ thuật, mức automation, coverage yêu cầu, độ chi tiết testware, báo cáo (mục 1.4.2).
- **a) sai**: business domain gồm mức quan trọng của test object, rủi ro, nhu cầu thị trường, quy định pháp lý; cắt ngân sách không thuộc nhóm này, và cũng không có quy tắc "chỉ dùng black-box hình thức".
- **b) sai**: organizational factors là cơ cấu tổ chức, chính sách, thực hành hiện có; syllabus không nói thiếu ngân sách thì phải thuê ngoài.
- **c) sai**: technical factors là loại phần mềm, kiến trúc, công nghệ; ngân sách không buộc đổi kiến trúc.
- **Mẹo**: nhớ 8 nhóm yếu tố bối cảnh: stakeholders, team members, business domain, technical factors, project constraints, organizational factors, SDLC, tools.

### Câu 6 (FL-1.4.4, K2)

**Đáp án: b**

- **Vì sao đúng**: traceability tốt giúp đánh giá coverage, xác định tác động của thay đổi, hỗ trợ audit và đáp ứng tiêu chí IT governance (mục 1.4.4).
- **a) sai**: không thứ gì chứng minh được phần mềm không còn defect (nguyên tắc 1).
- **c) sai**: syllabus khuyến khích định nghĩa coverage criteria đo được trong test basis để traceability phát huy tác dụng.
- **d) sai**: thứ tự chạy test do test case prioritization quyết định (mục 5.1.5), không phải mục đích của traceability.
- **Mẹo**: các giá trị của traceability: coverage, impact of changes, audits, IT governance, báo cáo dễ hiểu.

### Câu 7 (FL-1.5.1, K2)

**Đáp án: c**

- **Vì sao đúng**: trình bày failure bằng sự kiện, không đổ lỗi, lắng nghe và thống nhất bước tiếp theo là kỹ năng giao tiếp, active listening, làm việc nhóm (mục 1.5.1); syllabus nhấn mạnh thông tin về defect cần được truyền đạt một cách xây dựng.
- **a) sai**: domain knowledge giúp hiểu và giao tiếp với người dùng cuối; tình huống không dựa vào hiểu biết nghiệp vụ.
- **b) sai**: technical knowledge giúp test hiệu quả hơn bằng tool; không phải trọng tâm ở đây.
- **d) sai**: tỉ mỉ, chú ý chi tiết giúp tìm defect khó tìm; tình huống nói về cách truyền đạt.
- **Mẹo**: tình huống có "triage meeting", "bad news", "without blaming" → communication skills.

### Câu 8 (FL-1.5.3, K2)

**Đáp án: b**

- **Vì sao đúng**: nhược điểm của độc lập gồm tester bị cô lập, thiếu cộng tác, quan hệ đối đầu, developer mất ý thức trách nhiệm về chất lượng, tester bị xem là nút thắt (mục 1.5.3).
- **a) sai**: đây là lợi ích chính của độc lập.
- **c) sai**: đây cũng là lợi ích (verify, challenge, disprove assumptions).
- **d) sai**: đây là khuyến nghị của syllabus, không phải nhược điểm.
- **Mẹo**: câu DRAWBACK thường có 2 lựa chọn là lợi ích, 1 lựa chọn là khuyến nghị; chỉ một lựa chọn là hệ quả xấu.

### Câu 9 (FL-2.1.2, K1)

**Đáp án: d**

- **Vì sao đúng**: các test level có objective riêng và khác nhau, để test đủ rộng mà tránh trùng lặp (mục 2.1.2).
- **a) sai**: lặp lại test của level trước gây trùng lặp, ngược với thực hành tốt.
- **b) sai**: test analysis và design cho một level bắt đầu trong giai đoạn phát triển tương ứng, không chờ level khác xong.
- **c) sai**: tester review ngay khi có bản nháp.
- **Mẹo**: 4 thực hành tốt: hoạt động test tương ứng, objective khác nhau theo level, analysis/design bắt đầu sớm, review từ bản nháp.

### Câu 10 (FL-2.1.3, K1)

**Đáp án: c**

- **Vì sao đúng**: BDD mô tả hành vi mong muốn bằng test case viết ngôn ngữ tự nhiên đơn giản, thường dạng Given/When/Then, rồi chuyển tự động thành test chạy được (mục 2.1.3).
- **a) sai**: TDD dẫn dắt code bằng test case, viết test trước rồi refactor; không gắn với Given/When/Then dễ đọc cho stakeholder.
- **b) sai**: ATDD lấy test từ acceptance criteria trong thiết kế hệ thống; Given/When/Then có thể dùng cho acceptance criteria nhưng mô tả đặc trưng trong syllabus thuộc BDD.
- **d) sai**: DDD là phương pháp thiết kế, syllabus chỉ liệt kê nó trong các method, không phải test-first approach.
- **Mẹo**: 3 test-first approach của syllabus là TDD, ATDD, BDD; DDD, FDD là nhiễu.

### Câu 11 (FL-2.1.4, K2)

**Đáp án: a**

- **Vì sao đúng**: phản hồi nhanh về chất lượng code và việc thay đổi có ảnh hưởng xấu tới code cũ là lợi ích đầu tiên của DevOps cho testing (mục 2.1.4).
- **b) sai**: syllabus nói vẫn cần manual testing, nhất là từ góc nhìn người dùng.
- **c) sai**: test automation cần thêm nguồn lực và có thể khó xây dựng, bảo trì (một thách thức của DevOps).
- **d) sai**: delivery pipeline phải được định nghĩa và xây dựng (một thách thức).
- **Mẹo**: DevOps có cả benefit (fast feedback, shift left, môi trường ổn định, giảm manual lặp lại, giảm rủi ro regression) và risk (pipeline, tool CI/CD, chi phí automation).

### Câu 12 (FL-2.1.6, K2)

**Đáp án: a, d**

- **Vì sao đúng**: lợi ích điển hình của retrospective cho testing (mục 2.1.6):
  - a) tăng hiệu quả test nhờ thực hiện đề xuất cải tiến;
  - d) cải thiện chất lượng test basis khi các thiếu sót của requirement được xử lý.
- **b) sai**: retrospective bàn điều gì tốt, điều gì cần cải tiến, không nhằm tìm người có lỗi.
- **c) sai**: kết quả retrospective nên được ghi lại và thường là một phần của test completion report.
- **e) sai**: syllabus không hứa "guaranteed"; lợi ích phụ thuộc việc theo dõi thực hiện cải tiến.
- **Mẹo**: 5 lợi ích: effectiveness / efficiency, chất lượng testware, team bonding và học hỏi, chất lượng test basis, cộng tác dev–test.

### Câu 13 (FL-2.2.1, K2)

**Đáp án: c**

- **Vì sao đúng**: system integration testing tập trung vào interface của hệ thống với hệ thống khác và dịch vụ bên ngoài, cần môi trường giống môi trường vận hành (mục 2.2.1).
- **a) sai**: component integration testing kiểm tra interface giữa các component bên trong hệ thống.
- **b) sai**: system testing tập trung vào hành vi và năng lực tổng thể của chính hệ thống.
- **d) sai**: acceptance testing nhằm validation và sẵn sàng triển khai, lý tưởng do người dùng dự kiến thực hiện.
- **Mẹo**: "external services / other systems" → system integration; "between components" → component integration.

### Câu 14 (FL-2.2.3, K2)

**Đáp án: a**

- **Vì sao đúng**: confirmation testing xác nhận defect gốc đã được sửa (chạy lại test đã fail); regression testing xác nhận thay đổi không gây hậu quả xấu ở chỗ khác (mục 2.2.3).
- **b) sai**: chạy lại test đã fail vì chính defect đó là confirmation testing, không phải regression.
- **c) sai**: đảo ngược hai khái niệm.
- **d) sai**: syllabus nói regression testing vẫn cần sau khi đã confirmation test bản sửa.
- **Mẹo**: confirmation = "đã sửa được chưa"; regression = "sửa xong có làm hỏng chỗ khác không".

### Câu 15 (FL-3.1.2, K2)

**Đáp án: d**

- **Vì sao đúng**: static testing tìm được defect mà dynamic testing không tìm được, ví dụ unreachable code, design pattern không cài đúng, defect trong work product không chạy được (mục 3.1.2).
- **a) sai**: static và dynamic testing bổ sung cho nhau, không thay thế (mục 3.1.3).
- **b) sai**: syllabus nói review có thể tốn kém, nhưng tổng chi phí dự án thường thấp hơn nhờ bớt chi phí sửa lỗi muộn.
- **c) sai**: static testing dùng được cho cả verification và validation (mục 3.1).
- **Mẹo**: lựa chọn có "always", "replaces", "only" ở chương 3 thường sai.

### Câu 16 (FL-3.2.1, K1)

**Đáp án: b**

- **Vì sao đúng**: phản hồi sớm và thường xuyên không loại bỏ nhu cầu test ở các level sau; syllabus không nêu lợi ích nào như vậy (mục 3.2.1).
- **a) sai**: truyền đạt sớm vấn đề chất lượng là lợi ích có trong syllabus.
- **c) sai**: ngăn hiểu sai requirement là lợi ích có trong syllabus.
- **d) sai**: giúp tập trung vào tính năng mang lại giá trị nhất là lợi ích có trong syllabus.
- **Mẹo**: câu NOT về lợi ích thường có một lựa chọn hứa "không cần làm X nữa"; đó gần như luôn là đáp án.

### Câu 17 (FL-3.2.2, K2)

**Đáp án: c**

- **Vì sao đúng**: trong communication and analysis, các anomaly được phân tích, quyết định trạng thái, người chịu trách nhiệm, hành động cần làm, và quyết định mức chất lượng của work product, thường trong buổi review meeting (mục 3.2.2).
- **a) sai**: review initiation bảo đảm mọi người có quyền truy cập work product, hiểu vai trò, có đủ tài liệu.
- **b) sai**: individual review là từng người tự review và ghi anomaly.
- **d) sai**: fixing and reporting là tạo defect report, sửa, báo cáo kết quả review khi đạt exit criteria.
- **Mẹo**: 5 hoạt động theo thứ tự: planning → review initiation → individual review → communication and analysis → fixing and reporting.

### Câu 18 (FL-3.2.5, K1)

**Đáp án: c**

- **Vì sao đúng**: review từng phần nhỏ để người review không mất tập trung trong individual review hoặc review meeting là một yếu tố thành công (mục 3.2.5); 3.000 dòng trong 3 giờ vi phạm đúng yếu tố này.
- **a) sai**: tình huống không cho thấy quản lý thiếu hỗ trợ.
- **b) sai**: tình huống không nói về objective hay exit criteria.
- **d) sai**: review vẫn được tổ chức đều; vấn đề là khối lượng mỗi lần.
- **Mẹo**: "lose concentration" → small chunks; "no time to prepare" → adequate time; "people do not know their role" → training.

### Câu 19 (FL-4.1.1, K2)

**Đáp án: d**

- **Vì sao đúng**: experience-based technique dùng kiến thức, kinh nghiệm của tester, hiệu quả phụ thuộc nhiều vào kỹ năng của tester, và có thể phát hiện defect mà black-box, white-box bỏ sót (mục 4.1).
- **a) sai**: dựa vào cấu trúc bên trong là white-box.
- **b) sai**: experience-based bổ sung cho black-box và white-box, không thay thế.
- **c) sai**: lấy từ đặc tả và độc lập với cài đặt là đặc điểm của black-box.
- **Mẹo**: experience-based = "complementary" + "depends heavily on the tester's skills".

### Câu 20 (FL-4.2.1, K3)

**Đáp án: b**

- **Bước 1, đếm partition của từng tập**:

| Tập partition | Partition | Số lượng |
|---|---|---|
| Age group | child, teenager, adult, senior | 4 |
| Showing | matinee, evening | 2 |
| Payment method | card, e-wallet, voucher | 3 |

- **Bước 2, áp dụng Each Choice**: mỗi partition của mỗi tập xuất hiện ít nhất một lần, không xét tổ hợp (mục 4.2.1); số test tối thiểu bằng số partition của tập lớn nhất, tức **4**.
- **Bước 3, bộ test mẫu**:

| Test | Age group | Showing | Payment |
|---|---|---|---|
| 1 | child | matinee | card |
| 2 | teenager | evening | e-wallet |
| 3 | adult | matinee | voucher |
| 4 | senior | evening | card |

- **a) sai**: 3 không đủ cho 4 nhóm tuổi.
- **c) sai**: 9 = 4 + 2 + 3, coi mỗi partition cần một test riêng, quên rằng một test phủ được partition của nhiều tập.
- **d) sai**: 24 = 4 × 2 × 3, là số tổ hợp đầy đủ, Each Choice không đòi hỏi tổ hợp.
- **Mẹo**: Each Choice = max, all combinations = tích; đề hay để cả tổng, max và tích trong lựa chọn.

### Câu 21 (FL-4.2.2, K3)

**Đáp án: c**

- **Bước 1, partition và giá trị biên** (mục 4.2.2):

| Partition | Giá trị | Boundary value |
|---|---|---|
| invalid thấp | ≤ 4 | 4 |
| nạp ngay | 5–50 | 5, 50 |
| cần xác nhận | 51–200 | 51, 200 |
| invalid cao | ≥ 201 | 201 |

- **Bước 2, 3-value BVA**: mỗi boundary value có 3 coverage item: chính nó và hai hàng xóm.

| Boundary value | Coverage item |
|---|---|
| 4 | 3, 4, 5 |
| 5 | 4, 5, 6 |
| 50 | 49, 50, 51 |
| 51 | 50, 51, 52 |
| 200 | 199, 200, 201 |
| 201 | 200, 201, 202 |

- **Bước 3, bỏ trùng**: {3, 4, 5, 6, 49, 50, 51, 52, 199, 200, 201, 202} = **12** item.
- **a) sai**: 6 là số item của 2-value BVA.
- **b) sai**: 10 là kết quả khi chỉ lấy 3-value cho biên của partition hợp lệ (5, 50, 51, 200), quên biên 4 và 201 của partition invalid, nên thiếu 3 và 202.
- **d) sai**: 18 = 6 × 3, chưa bỏ các item trùng.
- **Mẹo**: cùng dạng với đề mẫu B câu 21 (3-value BVA); luôn liệt kê rồi gộp tập hợp, đừng nhân nhẩm.

### Câu 22 (FL-4.2.3, K3)

**Đáp án: c**

- **Bước 1, đối chiếu từng test case với rule** (mục 4.2.3):

| Lựa chọn | Gold | ≥ 3 đêm | Còn phòng | Rule |
|---|---|---|---|---|
| a | T | F | F | R5 (Gold, "–", F) |
| b | F | T | T | R3 |
| c | F | T | F | **không có rule** |
| d | T | T | T | R1 |

- **Bước 2, kết luận**: bảng không quy định gì cho khách không phải Gold khi hết phòng hạng cao (F, T, F và F, F, F). Đây là khoảng trống (gap) trong requirement; decision table testing giúp lộ ra các gap và mâu thuẫn như vậy.
- **a) sai**: thuộc R5, vì điều kiện số đêm là "–" khi khách Gold và hết phòng.
- **b) sai**: thuộc R3.
- **d) sai**: thuộc R1.
- **Mẹo**: bảng đầy đủ 3 điều kiện nhị phân có 2³ = 8 tổ hợp; cột có "–" phủ 2 tổ hợp. Đếm: R1–R4 phủ 4, R5 phủ 2, tổng 6, nên thiếu 2 tổ hợp.

### Câu 23 (FL-4.2.4, K3)

**Đáp án: b**

- **Bước 1, lập state table** (3 trạng thái × 4 event = 12 ô, mục 4.2.4):

| Trạng thái | valid card | invalid card | pass | reset |
|---|---|---|---|---|
| Locked | Unlocked | Blocked | – | – |
| Unlocked | – | – | Locked | – |
| Blocked | – | – | – | Locked |

- 4 valid transition, 8 invalid transition (ô "–").
- **Bước 2, đếm phần đã phủ**:
  - TC1 phủ đủ 4 valid transition: Locked→Unlocked, Unlocked→Locked, Locked→Blocked, Blocked→Locked;
  - TC2: "valid card" trùng; "reset" ở Unlocked là invalid transition được thử, test case dừng ở đó.
- **Bước 3, tính**: (4 valid + 1 invalid) / 12 = 5/12 ≈ **42 %**.
- **a) sai**: 33 % = 4/12, quên invalid transition đã thử.
- **c) sai**: 50 % = 6/12, đếm "valid card" của TC2 thêm một lần.
- **d) sai**: 100 % là valid transitions coverage (4/4), không phải all transitions coverage.
- **Mẹo**: all transitions coverage lấy mẫu số là **mọi ô** của state table; sơ đồ không vẽ invalid transition nên phải tự lập bảng.

### Câu 24 (FL-4.3.1, K2)

**Đáp án: c**

- **Vì sao đúng**: với qty = 120: điều kiện 1 đúng (chạy `price = 8`), total = 960 > 500 (chạy lệnh in). Mọi statement thực thi được đều chạy, chỉ với 1 test (mục 4.3.1).
- **a) sai**: qty = 50: không chạy `price = 8`; total = 500 không lớn hơn 500 nên không chạy lệnh in.
- **b) sai**: qty = 60: total = 600 có chạy lệnh in, nhưng không chạy `price = 8`.
- **d) sai**: đạt 100 % nhưng dùng 2 test, không tối thiểu.
- **Mẹo**: với statement coverage chỉ cần làm cho mọi nhánh **có lệnh** được đi qua; nhánh false của `if` không có `else` không chứa statement nào.

### Câu 25 (FL-4.3.2, K2)

**Đáp án: b**

- **Vì sao đúng**: branch coverage cần mọi kết quả của mỗi quyết định (mục 4.3.2). T1 (15, "yes") đã phủ `age < 18` = true và `member = "yes"` = true. Còn thiếu hai kết quả false; test b (18, "no") phủ cả hai.
- **a) sai**: age = 17 vẫn cho `age < 18` = true, thiếu nhánh false của quyết định 1.
- **c) sai**: member = "yes" lặp lại nhánh true, thiếu nhánh false của quyết định 2.
- **d) sai**: lặp lại đúng các nhánh T1 đã phủ.
- **Mẹo**: 18 là giá trị nhỏ nhất làm `age < 18` sai; đề hay đặt 17 bên cạnh để bẫy người đọc nhanh.

### Câu 26 (FL-4.4.3, K2)

**Đáp án: a**

- **Vì sao đúng**: checklist nên được cập nhật định kỳ dựa trên phân tích defect, nhưng cần tránh để checklist quá dài (mục 4.4.3).
- **b) sai**: checklist không nên chứa mục kiểm tra tự động được.
- **c) sai**: checklist mức cao dẫn tới biến thiên nhiều hơn, có thể phủ rộng hơn nhưng **kém** lặp lại.
- **d) sai**: checklist không nên chứa mục phù hợp làm entry criteria hay exit criteria.
- **Mẹo**: 3 loại mục không nên có trong checklist: kiểm tự động được, là entry / exit criteria, quá chung chung.

### Câu 27 (FL-4.5.1, K2)

**Đáp án: d**

- **Vì sao đúng**: 3 C: Card (phương tiện mô tả), Conversation (giải thích cách dùng), Confirmation (acceptance criteria) (mục 4.5.1).
- **a) sai**: Card là phương tiện ghi user story (thẻ, mục trên board điện tử), không phải acceptance criteria.
- **b) sai**: viết user story là cộng tác của ba góc nhìn business, development và testing.
- **c) sai**: syllabus nói stakeholder không biết test thế nào có thể cho thấy story chưa rõ, chưa mang giá trị, hoặc họ cần giúp đỡ; không có quy tắc phải loại bỏ.
- **Mẹo**: Confirmation ↔ acceptance criteria; INVEST là tiêu chí story tốt (Independent, Negotiable, Valuable, Estimable, Small, Testable).

### Câu 28 (FL-4.5.2, K2)

**Đáp án: b**

- **Vì sao đúng**: danh sách gạch đầu dòng các quy tắc cần kiểm là rule-oriented (bullet point verification list) (mục 4.5.2).
- **a) sai**: scenario-oriented dùng dạng Given/When/Then.
- **c) sai**: "example-oriented" không phải định dạng được syllabus nêu.
- **d) sai**: "model-oriented" không phải định dạng được syllabus nêu.
- **Mẹo**: cùng dạng với đề mẫu B câu 28 (đề mẫu cho Given/When/Then); chỉ có 2 định dạng phổ biến: scenario-oriented và rule-oriented.

### Câu 29 (FL-4.5.3, K3)

**Đáp án: d**

- **Vì sao đúng**: 2 sao không có comment vi phạm AC3, nên hệ thống phải từ chối; đây là test tiêu cực và kết quả mong đợi đúng (mục 4.5.3: sau test tích cực, nhóm làm test tiêu cực).
- **a) sai**: kết quả mong đợi đúng (4 sao không cần comment, trong 24 giờ), nhưng đây là test **tích cực**.
- **b) sai**: 1 sao có comment 120 ký tự (≤ 200), trong 24 giờ, nên phải được chấp nhận; kết quả mong đợi "rejected" là sai.
- **c) sai**: gửi sau 30 giờ vi phạm AC2, phải bị từ chối; kết quả mong đợi "accepted" là sai.
- **Mẹo**: câu ATDD có 2 tầng kiểm: (1) kết quả mong đợi có khớp acceptance criteria không; (2) test thuộc loại đề hỏi (positive, negative, non-functional) không.

### Câu 30 (FL-5.1.3, K2)

**Đáp án: a**

- **Vì sao đúng**: entry criteria điển hình gồm sẵn sàng nguồn lực (môi trường…), sẵn sàng testware và mức chất lượng ban đầu của test object, ví dụ smoke test đều pass (mục 5.1.3).
- **b) sai**: mức coverage đạt được là thước đo thoroughness, một exit criterion.
- **c) sai**: số defect chưa giải quyết là exit criterion.
- **d) sai**: "all regression tests are automated" là exit criterion dạng yes/no.
- **Mẹo**: entry = "có đủ để bắt đầu không" (resources, testware, initial quality); exit = "đã làm đủ chưa" (coverage, defects, yes/no).

### Câu 31 (FL-5.1.4, K3)

**Đáp án: b**

- **Vì sao đúng**: ước lượng theo tỉ lệ (mục 5.1.4):
  - dev : test = 5 : 2, nên test = 900 × 2 / 5 = 360 person-day cho toàn bộ hoạt động test;
  - đã dùng 60 cho test planning, còn lại 360 − 60 = **300** person-day.
- **a) sai**: 257 ≈ 900 × 2 / 7, coi 2 là phần của tổng dev + test, đọc sai tỉ lệ.
- **c) sai**: 360 là toàn bộ test effort, chưa trừ phần planning đã làm.
- **d) sai**: 420 = 360 + 60, cộng thêm thay vì trừ, trong khi tỉ lệ đã bao gồm planning.
- **Mẹo**: cùng dạng với đề mẫu B câu 31 (estimation based on ratios); viết rõ tỉ lệ thành phân số trước khi nhân.

### Câu 32 (FL-5.1.5, K3)

**Đáp án: c**

- **Vì sao đúng**: additional coverage prioritization: chạy test phủ nhiều nhất trước, mỗi test tiếp theo là test phủ thêm được nhiều nhất (mục 5.1.5).

| Lượt | Feature còn thiếu | Phủ thêm của từng test | Chọn |
|---|---|---|---|
| 1 | F1–F8 | TC1: 4, TC2: 2, TC3: 3, TC4: 2, TC5: 2 | TC1 |
| 2 | F5, F6, F7, F8 | TC2: 1, TC3: 3, TC4: 1, TC5: 2 | TC3 |
| 3 | F8 | TC2: 0, TC4: 1, TC5: 0 | **TC4** |

- **a) sai**: TC2 chỉ thêm được F5, mà TC3 đã phủ F5 ở lượt 2.
- **b) sai**: TC3 chạy thứ hai.
- **d) sai**: TC5 phủ 2 feature, nhưng sau TC3 thì không thêm được gì; nếu dùng coverage-based thường (không "additional") mới có thể nghĩ tới TC5.
- **Mẹo**: mỗi lượt gạch các feature đã phủ rồi đếm lại; đừng dùng số feature ban đầu của từng test.

### Câu 33 (FL-5.1.7, K2)

**Đáp án: d**

- **Vì sao đúng**: Q4 (technology facing, critique the product) chứa smoke test và non-functional test trừ usability; load testing là non-functional (performance) (mục 5.1.7).
- **a) sai**: usability testing thuộc Q3.
- **b) sai**: component integration testing thuộc Q1.
- **c) sai**: user story tests thuộc Q2.
- **Mẹo**: cùng dạng với đề mẫu B câu 33 (đề mẫu hỏi Q1); nhớ Q1 component, Q2 functional / story / API, Q3 exploratory / usability / UAT, Q4 smoke / non-functional.

### Câu 34 (FL-5.2.1, K1)

**Đáp án: a**

- **Vì sao đúng**: risk được đặc trưng bởi risk likelihood và risk impact; hai yếu tố này biểu thị risk level (mục 5.2.1).
- **b) sai**: severity và priority là thuộc tính của defect, không phải của risk.
- **c) sai**: số test case phủ risk là thông tin về coverage, không quyết định mức risk.
- **d) sai**: effort và lịch test là kết quả lập kế hoạch, không phải yếu tố của risk level.
- **Mẹo**: risk level = likelihood × impact (cách định lượng) hoặc tra risk matrix (cách định tính).

### Câu 35 (FL-5.2.2, K2)

**Đáp án: d**

- **Vì sao đúng**: nhà cung cấp giao phần cứng môi trường test trễ là project risk (supplier issue, delay), ảnh hưởng lịch, ngân sách hoặc phạm vi dự án (mục 5.2.2).
- **a) sai**: in sai thứ tự là product risk (missing or wrong functionality).
- **b) sai**: tính sai tồn kho là product risk (incorrect calculation).
- **c) sai**: khó dùng khi đeo găng là product risk (poor user experience, usability).
- **Mẹo**: rủi ro do sản phẩm chạy sai, chậm, khó dùng → product; rủi ro về người, tiền, lịch, nhà cung cấp, tool → project.

### Câu 36 (FL-5.2.3, K2)

**Đáp án: a**

- **Vì sao đúng**: kết quả product risk analysis dùng để xác định phạm vi test, kỹ thuật và mức coverage, ước lượng effort, và ưu tiên test để tìm defect nghiêm trọng sớm nhất (mục 5.2.3).
- **b) sai**: risk-based testing tập trung nỗ lực theo mức risk, không chia đều.
- **c) sai**: ưu tiên theo risk, không theo việc dễ làm.
- **d) sai**: mức risk đã được đánh giá là cao nhất; giảm test ở chỗ đó đi ngược mục tiêu giảm residual risk.
- **Mẹo**: risk cao → test sớm hơn, kỹ hơn, kỹ thuật chặt hơn, coverage cao hơn, tester có kinh nghiệm hơn.

### Câu 37 (FL-5.3.3, K2)

**Đáp án: d**

- **Vì sao đúng**: cách trao đổi trạng thái test tùy bối cảnh; nhóm tự tổ chức có thể tự chọn; các lựa chọn gồm trao đổi bằng lời và dashboard như task board, burn-down chart (mục 5.3.3). Nhóm ngồi cùng chỗ, muốn thấy liên tục, nên board + trao đổi hằng ngày phù hợp nhất.
- **a) sai**: báo cáo hình thức hằng tuần không cho thấy trạng thái liên tục; hình thức nhiều hơn hợp với nhóm phân tán.
- **b) sai**: completion report chỉ có ở cuối, không phục vụ theo dõi trong iteration.
- **c) sai**: thêm bước phê duyệt làm chậm thông tin, không hợp với nhóm tự tổ chức ngồi cùng nhau.
- **Mẹo**: đọc kỹ bối cảnh: cùng chỗ + Agile → trao đổi trực tiếp, dashboard; phân tán, lệch múi giờ → kênh hình thức hơn.

### Câu 38 (FL-5.5.1, K3)

**Đáp án: a**

- **Vì sao đúng**: a có đủ các mục cần để tái hiện và xử lý theo mục 5.5: title tóm tắt rõ, test object + môi trường, các bước, expected result, actual result, severity.
- **b) sai**: thiếu phiên bản và môi trường (v5.2, staging, Firefox 130), khó tái hiện đúng điều kiện.
- **c) sai**: thiếu các bước tái hiện, title quá chung ("bug"), và đoán nguyên nhân thay cho mô tả failure (tìm nguyên nhân là việc của debugging).
- **d) sai**: thiếu expected result, người đọc không biết ngày đúng phải là gì.
- **Mẹo**: với câu chọn báo cáo tốt nhất, tìm lựa chọn thiếu ít mục nhất trong bộ "environment, steps, expected, actual"; loại ngay báo cáo đoán nguyên nhân hoặc đổ lỗi.

### Câu 39 (FL-6.1.1, K2)

**Đáp án: b**

- **Vì sao đúng**: test design and test implementation tools hỗ trợ sinh test case, test data và test procedure (mục 6.1).
- **a) sai**: static testing tools hỗ trợ review và static analysis.
- **c) sai**: test management tools quản lý SDLC, requirement, test, defect, configuration.
- **d) sai**: collaboration tools hỗ trợ giao tiếp.
- **Mẹo**: "generate test cases / test data / test procedures" → test design and implementation tools.

### Câu 40 (FL-6.2.1, K1)

**Đáp án: c, e**

- **Vì sao đúng**: lợi ích tiềm năng của test automation (mục 6.2):
  - c) ngăn lỗi đơn giản của con người nhờ nhất quán và lặp lại được;
  - e) tester có thêm thời gian thiết kế test mới, sâu và hiệu quả hơn.
- **a) sai**: script vẫn phải bảo trì; ước lượng sai công bảo trì script là một risk.
- **b) sai**: quá phụ thuộc tool, bỏ qua tư duy phản biện của con người là một risk.
- **d) sai**: tool không tương thích với nền tảng phát triển là một risk; không có gì "guaranteed".
- **Mẹo**: các lựa chọn hứa "no longer needed", "guaranteed" ở chương 6 thường là risk bị đảo thành benefit.

## Bảng chấm điểm theo chương

Điền số câu đúng của từng chương; mốc 70 % là số câu đúng tối thiểu để không phải ôn lại chương đó.

| Chương | Câu | Số câu | K1 · K2 · K3 | Mốc 70 % | Số câu đúng | Cần ôn lại |
|---|---|---|---|---|---|---|
| 1. Fundamentals of Testing | 1–8 | 8 | 2 · 6 · 0 | 6 | | |
| 2. Testing Throughout the SDLC | 9–14 | 6 | 2 · 4 · 0 | 5 | | |
| 3. Static Testing | 15–18 | 4 | 2 · 2 · 0 | 3 | | |
| 4. Test Analysis and Design | 19–29 | 11 | 0 · 6 · 5 | 8 | | |
| 5. Managing the Test Activities | 30–38 | 9 | 1 · 5 · 3 | 7 | | |
| 6. Test Tools | 39–40 | 2 | 1 · 1 · 0 | 2 | | |
| **Tổng** | 1–40 | 40 | 8 · 24 · 8 | đỗ khi ≥ 26 | | |

- **Câu K3 của đề**: 20, 21, 22, 23, 29 (chương 4) và 31, 32, 38 (chương 5); sai từ 3 câu K3 trở lên thì luyện lại bài tính trước khi làm đề tiếp theo.
- **Câu chọn 2**: 12 và 40.
