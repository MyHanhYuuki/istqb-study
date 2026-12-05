# Đáp án đề thi thử CTFL v4.0: đề 01

Bảng đáp án, giải thích từng câu theo syllabus CTFL v4.0.1 và bảng chấm điểm theo chương cho [đề 01](de-01.md).

- **Cách chấm**: 1 điểm mỗi câu; câu "Select TWO options" phải chọn đúng cả 2 lựa chọn mới được điểm
- **Điểm đỗ**: 26/40 (65 %); mục tiêu trước khi đăng ký thi là ≥ 32/40
- **Nguồn**: syllabus CTFL v4.0.1 (mục ghi trong từng câu); Exam Structure & Rules Tables v1.21
- **Ghi chú**: câu hỏi tự soạn; chỗ ghi "cùng dạng với đề mẫu B câu N" chỉ nói về dạng câu, không chép nội dung

## Bảng đáp án

| Câu | Đáp án | LO | K |
|---|---|---|---|
| 1 | c | FL-1.1.1 | K1 |
| 2 | b | FL-1.1.2 | K2 |
| 3 | b | FL-1.2.3 | K2 |
| 4 | d | FL-1.3.1 | K2 |
| 5 | a | FL-1.4.1 | K2 |
| 6 | c | FL-1.4.3 | K2 |
| 7 | c | FL-1.4.5 | K2 |
| 8 | b | FL-1.5.2 | K1 |
| 9 | d | FL-2.1.1 | K2 |
| 10 | a | FL-2.1.2 | K1 |
| 11 | c | FL-2.1.3 | K1 |
| 12 | a | FL-2.1.5 | K2 |
| 13 | d | FL-2.2.2 | K2 |
| 14 | b | FL-2.3.1 | K2 |
| 15 | c | FL-3.1.1 | K1 |
| 16 | a | FL-3.1.3 | K2 |
| 17 | d | FL-3.2.3 | K1 |
| 18 | b | FL-3.2.4 | K2 |
| 19 | a | FL-4.1.1 | K2 |
| 20 | d | FL-4.2.1 | K3 |
| 21 | a | FL-4.2.2 | K3 |
| 22 | c | FL-4.2.3 | K3 |
| 23 | b | FL-4.2.4 | K3 |
| 24 | b | FL-4.3.1 | K2 |
| 25 | d | FL-4.3.3 | K2 |
| 26 | d | FL-4.4.1 | K2 |
| 27 | b, e | FL-4.4.2 | K2 |
| 28 | a | FL-4.5.2 | K2 |
| 29 | b | FL-4.5.3 | K3 |
| 30 | b | FL-5.1.1 | K2 |
| 31 | d | FL-5.1.4 | K3 |
| 32 | a | FL-5.1.5 | K3 |
| 33 | c | FL-5.1.6 | K1 |
| 34 | a, d | FL-5.2.2 | K2 |
| 35 | c | FL-5.2.4 | K2 |
| 36 | c | FL-5.3.2 | K2 |
| 37 | a | FL-5.4.1 | K2 |
| 38 | b | FL-5.5.1 | K3 |
| 39 | c | FL-6.1.1 | K2 |
| 40 | d | FL-6.2.1 | K1 |

## Giải thích từng câu

### Câu 1 (FL-1.1.1, K1)

**Đáp án: c**

- **Vì sao đúng**: testing không chứng minh được là không còn defect (nguyên tắc 1, mục 1.3); "chứng minh không còn defect" không nằm trong danh sách test objective ở mục 1.1.1.
- **a) sai**: "evaluating work products such as requirements, user stories, designs, and code" là objective đầu tiên của danh sách.
- **b) sai**: "reducing the risk level of inadequate software quality" là objective có trong danh sách.
- **d) sai**: "building confidence in the quality of the test object" là objective có trong danh sách.
- **Mẹo**: gặp chữ "prove", "guarantee", "no defects" thì gần như chắc chắn là lựa chọn sai (hoặc là đáp án của câu NOT).

### Câu 2 (FL-1.1.2, K2)

**Đáp án: b**

- **Vì sao đúng**: debugging gồm tái hiện failure, chẩn đoán (tìm defect) và sửa defect (mục 1.1.2); đọc code tìm câu lệnh làm tròn sai rồi sửa là chẩn đoán + sửa.
- **a) sai**: chạy lại test đã fail để xem đã hết lỗi là confirmation testing, một hoạt động test.
- **c) sai**: chạy lại các test khác sau khi sửa là regression testing, cũng là test.
- **d) sai**: ghi defect report là phần của test execution (báo cáo anomaly, mục 1.4.1 và 5.5), không phải debugging.
- **Mẹo**: hỏi "ai làm và làm gì với code": tìm và sửa nguyên nhân trong code là debugging; mọi việc kiểm tra kết quả, kể cả trước và sau khi sửa, là testing.

### Câu 3 (FL-1.2.3, K2)

**Đáp án: b**

- **Vì sao đúng**: chuỗi đúng theo mục 1.2.3:
  - root cause: không được đào tạo (tình huống dẫn tới sai lầm; syllabus nêu "lack adequate training" là lý do con người mắc error);
  - error: giả định sai "ngày hôm sau = cộng 24 giờ";
  - defect: đoạn code cộng 24 giờ;
  - failure: nhắc việc lệch 1 giờ vào ngày đổi giờ.
- **a) sai**: thiếu đào tạo là root cause, không phải error; nhắc lệch giờ là failure, không phải defect.
- **c) sai**: đoạn code là defect, không phải failure; thiếu đào tạo không phải defect.
- **d) sai**: giả định sai là error, đoạn code là defect; lựa chọn này lùi mỗi khái niệm một bậc.
- **Mẹo**: xếp theo thời gian: lý do gốc → con người làm sai → thứ sai nằm trong sản phẩm → hệ thống chạy sai mà người dùng thấy.

### Câu 4 (FL-1.3.1, K2)

**Đáp án: d**

- **Vì sao đúng**: "tests wear out": chạy lặp lại cùng bộ test thì càng ngày càng ít phát hiện defect mới; cách khắc phục là sửa test, sửa test data và viết test mới (mục 1.3, nguyên tắc 5). Tình huống: bộ test cũ không bắt lỗi, còn lỗi lại nằm ở phần mới đổi.
- **a) sai**: defect clustering có thật nhưng không giải thích việc bộ test cũ hết hiệu quả; chỉ chạy test cũ ở chỗ tập trung defect vẫn không phủ phần mới thay đổi.
- **b) sai**: absence-of-defects fallacy nói về việc hệ thống đúng spec nhưng không đáp ứng nhu cầu người dùng; ở đây khách hàng báo failure, tức là có defect thật.
- **c) sai**: exhaustive testing là không thể, nhưng thu nhỏ bộ test không giải quyết việc test không còn bắt được lỗi ở phần thay đổi.
- **Mẹo**: "cùng một bộ test, lâu rồi không bắt được gì" là dấu hiệu chuẩn của tests wear out (tên cũ ở syllabus 2018 là "pesticide paradox").

### Câu 5 (FL-1.4.1, K2)

**Đáp án: a**

- **Vì sao đúng**: test analysis gồm phân tích test basis để xác định feature test được, định nghĩa và ưu tiên test condition, đánh giá test basis và test object để tìm defect và đánh giá testability (mục 1.4.1).
- **b) sai**: xác định coverage item và test data requirement thuộc test design.
- **c) sai**: sắp test procedure vào test execution schedule thuộc test implementation.
- **d) sai**: phân tích anomaly để tìm nguyên nhân khả dĩ thuộc test execution.
- **Mẹo**: analysis = "test cái gì" (test condition, đánh giá test basis); design = "test thế nào" (test case, coverage item, test data requirement); implementation = chuẩn bị để chạy (procedure, suite, schedule, môi trường).

### Câu 6 (FL-1.4.3, K2)

**Đáp án: c**

- **Vì sao đúng**: work product của test completion gồm test completion report, action item cải tiến, lessons learned và change request (ví dụ product backlog item) cho các defect chưa giải quyết (mục 1.4.3, mục 1.4.1).
- **a) sai**: test charter là work product của test design.
- **b) sai**: test condition (có ưu tiên) là work product của test analysis.
- **d) sai**: test log là work product của test execution, kể cả lần chạy regression cuối.
- **Mẹo**: "unresolved defects → change requests / backlog items" luôn gắn với test completion.

### Câu 7 (FL-1.4.5, K2)

**Đáp án: c**

- **Vì sao đúng**: test management role tập trung vào test planning, test monitoring, test control, test completion; testing role tập trung vào test analysis, design, implementation, execution (mục 1.4.5). Trưởng nhóm dev định nghĩa test approach (planning), theo dõi tiến độ (monitoring) và dời việc (control), nên đang giữ test management role.
- **a) sai**: syllabus nói rõ test management role có thể do team leader, development manager… đảm nhận; vai trò không gắn với chức danh.
- **b) sai**: tester trong tình huống làm analysis, design, execution, tức là testing role.
- **d) sai**: định nghĩa test approach là việc của test planning, thuộc test management role.
- **Mẹo**: trong đề v4.0, "role" khác "job title"; nhìn hoạt động người đó làm để xác định role.

### Câu 8 (FL-1.5.2, K1)

**Đáp án: b**

- **Vì sao đúng**: whole team approach cải thiện team dynamics, tăng giao tiếp và cộng tác, tạo synergy nhờ tận dụng các bộ kỹ năng khác nhau (mục 1.5.2).
- **a) sai**: syllabus nói ngược lại: tester cộng tác với business representative để giúp họ tạo acceptance test phù hợp.
- **c) sai**: syllabus nêu whole team approach có thể không phù hợp trong một số bối cảnh, ví dụ safety-critical cần mức độc lập cao.
- **d) sai**: trong whole team approach mọi người cùng chịu trách nhiệm về chất lượng.
- **Mẹo**: từ khóa của whole team approach: "everyone is responsible for quality", "synergy", "communication and collaboration".

### Câu 9 (FL-2.1.1, K2)

**Đáp án: d**

- **Vì sao đúng**: Agile giả định thay đổi xảy ra suốt dự án, nên ưu tiên tài liệu nhẹ và test automation rộng để regression testing dễ hơn (mục 2.1.1).
- **a) sai**: ngược lại, Agile ưu tiên tài liệu nhẹ (lightweight work product documentation).
- **b) sai**: hoãn dynamic testing tới cuối là đặc điểm của mô hình tuần tự; trong mô hình lặp, mỗi iteration có thể có static và dynamic testing ở mọi test level.
- **c) sai**: trong Agile, phần lớn manual testing dùng experience-based technique, không bị thay bằng black-box hình thức.
- **Mẹo**: Agile ↔ lightweight documentation + extensive automation + experience-based manual testing.

### Câu 10 (FL-2.1.2, K1)

**Đáp án: a**

- **Vì sao đúng**: "mỗi hoạt động phát triển có một hoạt động test tương ứng" là thực hành tốt đầu tiên trong danh sách ở mục 2.1.2.
- **b) sai**: syllabus nói các test level có objective **riêng và khác nhau**, để test đủ rộng mà không trùng lặp.
- **c) sai**: test analysis và design của một test level bắt đầu **trong** giai đoạn phát triển tương ứng (theo nguyên tắc early testing), không phải sau.
- **d) sai**: tester tham gia review ngay khi có bản nháp (as soon as drafts are available).
- **Mẹo**: 4 thực hành tốt đều hướng về "sớm" và "tương ứng"; lựa chọn nào bảo chờ, bảo sau, bảo giống nhau là sai.

### Câu 11 (FL-2.1.3, K1)

**Đáp án: c**

- **Vì sao đúng**: TDD: viết test trước, viết code cho test pass, rồi refactor cả test và code (mục 2.1.3).
- **a) sai**: đó là ATDD (test lấy từ acceptance criteria trong quá trình thiết kế hệ thống).
- **b) sai**: đó là BDD (Given/When/Then bằng ngôn ngữ tự nhiên, sau đó chuyển thành test chạy được).
- **d) sai**: viết test sau khi code xong không phải cách tiếp cận test-first.
- **Mẹo**: TDD gắn với "refactor", ATDD gắn với "acceptance criteria", BDD gắn với "Given/When/Then".

### Câu 12 (FL-2.1.5, K2)

**Đáp án: a**

- **Vì sao đúng**: thực hiện non-functional testing từ component test level là một thực hành shift left được syllabus nêu (mục 2.1.5).
- **b) sai**: hoãn test là ngược với shift left.
- **c) sai**: shift left không có nghĩa là bỏ bớt test ở giai đoạn sau.
- **d) sai**: static analysis nên làm trước dynamic testing hoặc trong quy trình tự động; để sau system testing là "shift right".
- **Mẹo**: shift left = làm sớm hơn, nhưng "does not mean that testing later in the SDLC should be neglected".

### Câu 13 (FL-2.2.2, K2)

**Đáp án: d**

- **Vì sao đúng**: white-box testing lấy test từ cấu trúc bên trong hoặc cách cài đặt, ví dụ code, architecture, work flow, data flow (mục 2.2.2); phủ mọi đường gọi giữa hai service theo kiến trúc là dựa vào cấu trúc.
- **a) sai**: lấy test từ tài liệu người dùng, không dựa vào cấu trúc bên trong, là black-box (functional) testing.
- **b) sai**: chạy trên nhiều phiên bản hệ điều hành là non-functional testing (compatibility, portability).
- **c) sai**: đo thời gian người dùng mới hoàn thành tác vụ là non-functional testing (usability).
- **Mẹo**: white-box không chỉ là code; "architecture", "work flows", "data flows" cũng là cấu trúc. Bẫy thường gặp là nghĩ mọi thứ không phải code đều là black-box.

### Câu 14 (FL-2.3.1, K2)

**Đáp án: b**

- **Vì sao đúng**: upgrade hoặc migration môi trường vận hành là trigger của maintenance testing, cần test môi trường mới và, khi chuyển dữ liệu từ ứng dụng khác vào, test data conversion (mục 2.3).
- **a) sai**: đổi môi trường vận hành vẫn cần test liên quan tới môi trường mới, không chỉ regression.
- **c) sai**: test data archiving, restore và retrieval gắn với trigger retirement (ngừng hệ thống).
- **d) sai**: confirmation testing chỉ xác nhận defect đã sửa; không thay được việc test môi trường mới và chuyển đổi dữ liệu.
- **Mẹo**: 3 nhóm trigger: modification (sửa, nâng cấp, hot fix), upgrade / migration (môi trường, data conversion), retirement (archiving, restore).

### Câu 15 (FL-3.1.1, K1)

**Đáp án: c**

- **Vì sao đúng**: test charter, contract, model, project documentation đều nằm trong ví dụ work product kiểm tra được bằng static testing (mục 3.1.1).
- **a) sai**: có third-party executable code không được phân tích vì lý do pháp lý, loại work product syllabus nêu là không phù hợp cho static testing.
- **b) sai**: ứng dụng đang chạy trên production không phải work product đem review hay static analysis; muốn kiểm tra khi chạy là dynamic testing.
- **d) sai**: cũng chứa third-party executable code không được phân tích.
- **Mẹo**: hầu như mọi work product đọc hiểu được đều review được; ngoại lệ syllabus nêu là thứ khó cho người đọc và không được đem tool phân tích (third-party executable vì lý do pháp lý).

### Câu 16 (FL-3.1.3, K2)

**Đáp án: a**

- **Vì sao đúng**: dynamic testing đo được các đặc tính phụ thuộc việc chạy code, ví dụ performance efficiency (mục 3.1.3).
- **b) sai**: maintainability không phụ thuộc việc chạy code, static testing đo được (syllabus dùng đúng ví dụ này).
- **c) sai**: lệch chuẩn đặt tên (deviation from standards) là loại defect dễ và rẻ hơn khi tìm bằng static testing.
- **d) sai**: mâu thuẫn giữa requirement và design là defect trong work product không chạy được, chỉ static testing áp dụng được.
- **Mẹo**: "cần chạy mới biết" (thời gian phản hồi, tải, độ tin cậy) → dynamic; "đọc là biết" (độ phức tạp, chuẩn code, tính nhất quán tài liệu) → static.

### Câu 17 (FL-3.2.3, K1)

**Đáp án: d**

- **Vì sao đúng**: manager quyết định review cái gì và cấp nguồn lực (người, thời gian) (mục 3.2.3).
- **a) sai**: review leader chịu trách nhiệm chung cho buổi review: chọn người tham gia, tổ chức thời gian và địa điểm.
- **b) sai**: moderator (facilitator) điều hành buổi họp: hòa giải, quản lý thời gian, giữ môi trường an toàn.
- **c) sai**: author tạo và sửa work product.
- **Mẹo**: cặp dễ nhầm là manager (cái gì + nguồn lực) và review leader (ai + khi nào + ở đâu).

### Câu 18 (FL-3.2.4, K2)

**Đáp án: b**

- **Vì sao đúng**: walkthrough do author dẫn, phục vụ nhiều mục tiêu như giáo dục người review, tạo ý tưởng mới, đạt đồng thuận; chuẩn bị cá nhân trước buổi họp không bắt buộc (mục 3.2.4).
- **a) sai**: informal review không theo quy trình xác định, mục tiêu chính là phát hiện anomaly; không nhấn mạnh việc author dẫn để chia sẻ kiến thức.
- **c) sai**: technical review do moderator dẫn, người review có chuyên môn kỹ thuật, mục tiêu chính là đồng thuận và ra quyết định về vấn đề kỹ thuật.
- **d) sai**: inspection là loại hình thức nhất, theo đủ quy trình, có chuẩn bị cá nhân, author không được làm review leader hay scribe.
- **Mẹo**: "led by the author" + "educating reviewers" → walkthrough.

### Câu 19 (FL-4.1.1, K2)

**Đáp án: a**

- **Vì sao đúng**: test case black-box dựa trên hành vi đặc tả, độc lập với cách cài đặt, nên khi code đổi mà hành vi yêu cầu không đổi thì test case vẫn dùng được (mục 4.1).
- **b) sai**: chỉ test case white-box phụ thuộc cấu trúc bên trong; test case ở đây lấy từ quy tắc thuế đã công bố.
- **c) sai**: test case lấy từ đặc tả (quy tắc thuế) là black-box, không phải experience-based.
- **d) sai**: white-box chỉ tạo được **sau** khi có design hoặc code.
- **Mẹo**: "refactor code, behavior unchanged" là câu hỏi kinh điển cho tính độc lập với implementation của black-box.

### Câu 20 (FL-4.2.1, K3)

**Đáp án: d**

- **Bước 1, chia partition** (mục 4.2.1): 6 partition.

| Partition | Giá trị | Loại |
|---|---|---|
| P1 | nhỏ hơn 0 | invalid |
| P2 | 0–5 | valid (free) |
| P3 | 6–17 | valid (child) |
| P4 | 18–64 | valid (adult) |
| P5 | 65–120 | valid (senior) |
| P6 | lớn hơn 120 | invalid |

- **Bước 2, kiểm từng lựa chọn**:
  - a) 0 → P2, 6 → P3, 18 → P4, 65 → P5, 120 → P5: thiếu P1 và P6, sai.
  - b) -3 → P1, 4 → P2, 15 → P3, 30 → P4, 64 → P4, 130 → P6: thiếu P5, sai.
  - c) phủ đủ 6 partition nhưng dùng 7 giá trị (2 và 5 cùng P2), không tối thiểu, sai.
  - d) -1 → P1, 3 → P2, 10 → P3, 40 → P4, 70 → P5, 121 → P6: đủ 6 partition với 6 giá trị, đúng.
- **Mẹo**: số test tối thiểu cho EP 1 biến = số partition (tính cả invalid); bẫy hay gặp là lựa chọn dùng giá trị biên nhưng dồn 2 giá trị vào cùng một partition.

### Câu 21 (FL-4.2.2, K3)

**Đáp án: a**

- **Bước 1, partition và giá trị biên** (mục 4.2.2):

| Partition | Giá trị | Boundary value |
|---|---|---|
| invalid thấp | ≤ 5 | 5 |
| standard | 6–60 | 6, 60 |
| long-term | 61–120 | 61, 120 |
| invalid cao | ≥ 121 | 121 |

- **Bước 2, coverage item của 2-value BVA**: mỗi biên gồm chính nó và hàng xóm gần nhất ở partition kề, tổng cộng 6 item: 5, 6, 60, 61, 120, 121.
- **Bước 3, đối chiếu test đã chạy**: 6 ✓, 30 (không phải item), 60 ✓, 62 (không phải item), 120 ✓. Phủ 3/6 = **50 %**.
- **b) sai**: 60 % là 3/5, đếm thiếu một item.
- **c) sai**: 67 % = 4/6, nhầm 62 là giá trị biên (biên là 61).
- **d) sai**: 75 % = 3/4, quên biên của hai partition invalid (5 và 121).
- **Mẹo**: luôn vẽ trục số và liệt kê đủ item trước khi đếm; partition invalid cũng có giá trị biên.

### Câu 22 (FL-4.2.3, K3)

**Đáp án: c**

- **Bước 1, ánh xạ test case vào rule** (coverage item là các cột khả thi, mục 4.2.3):

| Test | Flexible | ≥ 24 h | Loyalty | Rule |
|---|---|---|---|---|
| TC1 | T | F | F | R1 (flexible thì 2 điều kiện sau không quan trọng) |
| TC2 | F | T | T | R2 |
| TC3 | F | F | F | R5 |
| TC4 | T | T | T | R1 (trùng) |
| TC5 | F | T (đúng 24 h là "at least 24 hours") | F | R3 |

- **Bước 2, đếm**: phủ R1, R2, R3, R5; chưa phủ R4. Coverage = 4/5 = **80 %**.
- **a) sai**: 60 % = 3/5, xảy ra khi coi "đúng 24 giờ" là F, TC5 rơi vào R5 (trùng TC3).
- **b) sai**: 62,5 % = 5/8, đếm theo 8 tổ hợp của bảng đầy đủ; coverage item là các cột của bảng đã cho, không phải mọi tổ hợp.
- **d) sai**: 100 % là đếm 5 test case cho 5 rule; TC4 trùng rule với TC1.
- **Mẹo**: cùng dạng với đề mẫu B câu 22; đọc kỹ từ "at least", "more than" ở điều kiện có giá trị biên.

### Câu 23 (FL-4.2.4, K3)

**Đáp án: b**

- **Bước 1, đếm valid transition**: 6 (Created→Paid, Created→Cancelled, Paid→Shipped, Paid→Cancelled, Shipped→Delivered, Delivered→Returned) (mục 4.2.4).
- **Bước 2, tìm trạng thái cuối**: Cancelled và Returned không có transition đi ra, nên một test case đã vào đó thì dừng.
- **Bước 3, lập luận số test tối thiểu**:
  - có 2 transition đi vào Cancelled (từ Created và từ Paid), mỗi test case chỉ vào Cancelled được 1 lần, nên cần ít nhất 2 test case kết thúc ở Cancelled;
  - transition Delivered→Returned kết thúc ở Returned, nên cần thêm 1 test case không đi vào Cancelled;
  - tối thiểu 3 test case.
- **Bước 4, bộ test mẫu**:
  - TC1: cancel;
  - TC2: pay, cancel;
  - TC3: pay, ship, deliver, return.
- **a) sai**: 2 test case không đủ, vì 3 transition (2 cancel và return) cùng dẫn vào trạng thái không có đường ra.
- **c) sai**: 4 test case phủ được nhưng không tối thiểu.
- **d) sai**: 6 là số transition, mỗi test case thường phủ nhiều transition.
- **Mẹo**: với câu "minimum number of test cases", đếm số transition dẫn vào trạng thái cụt (không có đường ra); đó thường là cận dưới.

### Câu 24 (FL-4.3.1, K2)

**Đáp án: b**

- **Vì sao đúng**: statement coverage = số statement thực thi được đã chạy / tổng số statement thực thi được (mục 4.3.1). T1 ∪ T2 = {1–12} ∪ {1–5, 13–17} = {1–17}, tức 17 statement; 17/20 = **85 %**.
- **a) sai**: 60 % = 12/20, chỉ tính T1.
- **c) sai**: 100 % đòi hỏi chạy cả statement 18–20, chưa test nào chạy.
- **d) sai**: 110 % = (12 + 10)/20, cộng trùng statement 1–5; coverage không bao giờ vượt 100 %.
- **Mẹo**: cùng dạng với đề mẫu B câu 24; coverage của bộ test là phép **hợp**, không phải phép cộng.

### Câu 25 (FL-4.3.3, K2)

**Đáp án: d**

- **Vì sao đúng**: điểm mạnh chung của white-box là xét toàn bộ phần cài đặt, nên phát hiện được defect kể cả khi đặc tả mơ hồ, lỗi thời hoặc thiếu (mục 4.3.3).
- **a) sai**: đây là điểm yếu: nếu phần mềm không cài đặt một requirement, white-box có thể không phát hiện defect thiếu sót (defect of omission).
- **b) sai**: white-box dựa vào code, không cần đặc tả cập nhật.
- **c) sai**: white-box dùng được cả trong static testing, ví dụ dry run code chưa sẵn sàng chạy, pseudocode.
- **Mẹo**: white-box mạnh khi spec kém, yếu khi code thiếu tính năng.

### Câu 26 (FL-4.4.1, K2)

**Đáp án: d**

- **Vì sao đúng**: fault attack là cách triển khai error guessing: lập hoặc thu thập danh sách error, defect, failure có thể xảy ra rồi thiết kế test để lộ defect hoặc gây failure tương ứng (mục 4.4.1).
- **a) sai**: đó là session-based exploratory testing (time box, test charter, debriefing).
- **b) sai**: đó là checklist-based testing (ví dụ heuristics usability).
- **c) sai**: đó là boundary value analysis, một kỹ thuật black-box.
- **Mẹo**: "list of possible errors, defects and failures" → fault attack / error guessing; "list of test conditions to check" → checklist-based.

### Câu 27 (FL-4.4.2, K2)

**Đáp án: b, e**

- **Vì sao đúng**:
  - b) exploratory testing có thể kết hợp kỹ thuật khác, ví dụ equivalence partitioning (mục 4.4.2);
  - e) exploratory testing hữu ích để bổ sung cho các kỹ thuật hình thức hơn (mục 4.4.2).
- **a) sai**: exploratory testing hữu ích chính khi đặc tả ít hoặc không đầy đủ; test được thiết kế cùng lúc khi chạy.
- **c) sai**: exploratory testing hiệu quả hơn khi tester có kinh nghiệm, kiến thức domain, kỹ năng phân tích, tò mò, sáng tạo.
- **d) sai**: trong session-based testing, test charter chứa test objective để dẫn hướng; test objective vẫn cần.
- **Mẹo**: cùng dạng với đề mẫu B câu 26 (chọn 2 về exploratory testing); nhớ 2 tình huống dùng: spec kém, áp lực thời gian.

### Câu 28 (FL-4.5.2, K2)

**Đáp án: a**

- **Vì sao đúng**: acceptance criteria dùng để xác định phạm vi user story, đạt đồng thuận, mô tả kịch bản tích cực và tiêu cực, làm cơ sở cho acceptance testing của user story, giúp lập kế hoạch và ước lượng (mục 4.5.2).
- **b) sai**: acceptance criteria mô tả cả kịch bản tích cực và tiêu cực.
- **c) sai**: danh sách gạch đầu dòng là rule-oriented; scenario-oriented dùng Given/When/Then.
- **d) sai**: nhóm có thể dùng định dạng riêng, miễn là acceptance criteria rõ ràng, không mơ hồ.
- **Mẹo**: Given/When/Then → scenario-oriented; bullet list, bảng input-output → rule-oriented.

### Câu 29 (FL-4.5.3, K3)

**Đáp án: b**

- **Vì sao đúng**: kiểm từng điều kiện của b: gia hạn lần 2 (AC1 cho tối đa 2 lần), không ai đặt trước (AC2), tiền phạt €8 không vượt €10 (AC4), hạn mới = 10/3 + 14 ngày = 24/3 (AC3, tính từ hạn hiện tại). Kết quả mong đợi khớp mọi AC.
- **a) sai**: sách đã gia hạn 2 lần, lần này là lần 3, theo AC1 phải bị từ chối.
- **c) sai**: tính 14 ngày từ ngày gia hạn (5/3 + 14 = 19/3); AC3 yêu cầu tính từ hạn hiện tại.
- **d) sai**: sách đã có người đặt trước, theo AC2 phải bị từ chối.
- **Mẹo**: với câu ATDD, kiểm **từng** acceptance criterion cho từng lựa chọn; đề hay giấu một điều kiện vi phạm trong phần precondition.

### Câu 30 (FL-5.1.1, K2)

**Đáp án: b**

- **Vì sao đúng**: test log là work product của test execution (mục 1.4.3), không phải nội dung của test plan.
- **a) sai**: risk register (product risk, project risk) là nội dung điển hình của test plan (mục 5.1.1).
- **c) sai**: communication (hình thức, tần suất, mẫu tài liệu) là nội dung của test plan.
- **d) sai**: budget and schedule là nội dung của test plan.
- **Mẹo**: test plan nói về dự định (context, giả định, stakeholder, communication, risk register, test approach, budget, schedule); kết quả thực tế nằm ở log và report.

### Câu 31 (FL-5.1.4, K3)

**Đáp án: d**

- **Vì sao đúng**: theo mục 5.1.4, E = (a + 4m + b) / 6 và SD = (b − a) / 6:
  - E = (12 + 4 × 18 + 36) / 6 = 120 / 6 = 20;
  - SD = (36 − 12) / 6 = 4;
  - ước lượng: 20 ± 4 person-day (16 đến 24).
- **a) sai**: lấy most likely (18) thay cho E.
- **b) sai**: SD tính sai là (36 − 12) / 4 = 6.
- **c) sai**: 22 là trung bình cộng thường (12 + 18 + 36) / 3, không có trọng số 4 cho m.
- **Mẹo**: nhớ "1-4-1 chia 6" cho E và "khoảng (b − a) chia 6" cho SD.

### Câu 32 (FL-5.1.5, K3)

**Đáp án: a**

- **Vì sao đúng**: chạy theo priority, nhưng test có priority cao mà phụ thuộc test priority thấp hơn thì test kia phải chạy trước (mục 5.1.5). Lần lượt chọn test có priority cao nhất trong các test đã đủ điều kiện:

| Lượt | Test đủ điều kiện | Chọn |
|---|---|---|
| 1 | TC5 | TC5 |
| 2 | TC3 | TC3 |
| 3 | TC4 (2), TC6 (3) | TC4 |
| 4 | TC1 (1), TC6 (3) | **TC1** |
| 5 | TC6 | TC6 |
| 6 | TC2 | TC2 |

- **b) sai**: TC3 chạy thứ hai.
- **c) sai**: TC4 chạy thứ ba.
- **d) sai**: TC6 chạy thứ năm, vì sau khi TC4 xong thì TC1 (priority 1) đã đủ điều kiện.
- **Mẹo**: cùng dạng với đề mẫu B câu 32; lập bảng "lượt / test đủ điều kiện / chọn" để không sót phụ thuộc.

### Câu 33 (FL-5.1.6, K1)

**Đáp án: c**

- **Vì sao đúng**: càng lên cao, test granularity càng thấp, isolation càng thấp, thời gian chạy càng dài (mục 5.1.6).
- **a) sai**: đáy pyramid là test nhỏ, độc lập, nhanh, số lượng nhiều; test end-to-end chậm nằm ở đỉnh.
- **b) sai**: số tầng và tên tầng có thể khác nhau; mô hình gốc của Cohn có 3 tầng, nhưng còn nhiều biến thể.
- **d) sai**: tầng đỉnh thường chỉ cần ít test.
- **Mẹo**: đáy: nhiều, nhỏ, nhanh, cô lập; đỉnh: ít, lớn, chậm, ít cô lập.

### Câu 34 (FL-5.2.2, K2)

**Đáp án: a, d**

- **Vì sao đúng**: product risk gắn với đặc tính chất lượng của sản phẩm (mục 5.2.2):
  - a) tính điểm sai là incorrect calculation, product risk;
  - d) video bị khựng khi tải lớn là inadequate response time (performance efficiency), product risk.
- **b) sai**: nhà cung cấp phá sản là project risk (supplier issue).
- **c) sai**: ước lượng sai là project risk (organizational issue: inaccurate estimates).
- **e) sai**: mất người là project risk (people issue: shortage of staff).
- **Mẹo**: hỏi "rủi ro này nằm trong sản phẩm hay trong cách làm dự án?"; sản phẩm chạy sai, chậm, khó dùng → product; người, tiền, lịch, nhà cung cấp → project.

### Câu 35 (FL-5.2.4, K2)

**Đáp án: c**

- **Vì sao đúng**: các hành động giảm product risk bằng testing gồm chọn tester có kinh nghiệm phù hợp loại risk, thực hiện review và static analysis, áp dụng test type phù hợp với đặc tính chất lượng bị ảnh hưởng (mục 5.2.4); c gom đúng các hành động này cho rủi ro security.
- **a) sai**: đó là risk acceptance, không phải mitigation.
- **b) sai**: đó là risk transfer.
- **d) sai**: đó là contingency plan.
- **Mẹo**: 4 phản ứng với risk theo syllabus: mitigation by testing, acceptance, transfer, contingency plan; chỉ mitigation by testing là "làm test".

### Câu 36 (FL-5.3.2, K2)

**Đáp án: c**

- **Vì sao đúng**: lessons learned là nội dung của test completion report, không có trong danh sách nội dung test progress report (mục 5.3.2).
- **a) sai**: impediments và workaround có trong cả hai loại báo cáo.
- **b) sai**: test metrics có trong cả hai (completion report dùng metrics từ các progress report).
- **d) sai**: "testing planned for the next period" chỉ có trong progress report.
- **Mẹo**: progress report nhìn về kỳ tới (next period, new risks); completion report nhìn lại toàn bộ (summary, deviations, unmitigated risks, lessons learned).

### Câu 37 (FL-5.4.1, K2)

**Đáp án: a**

- **Vì sao đúng**: CM bảo đảm mọi configuration item, kể cả test item, được định danh duy nhất, quản lý phiên bản, theo dõi thay đổi và liên kết với nhau để giữ traceability (mục 5.4).
- **b) sai**: gán priority cho defect là việc của defect management, không phải CM.
- **c) sai**: baseline vẫn thay đổi được, nhưng chỉ qua quy trình change control chính thức.
- **d) sai**: sinh test case từ requirement là việc của test design tool, không phải CM.
- **Mẹo**: từ khóa CM: "uniquely identified, version controlled, tracked for changes, baseline, change control, revert".

### Câu 38 (FL-5.5.1, K3)

**Đáp án: b**

- **Vì sao đúng**: defect report cần "identification of the test object and test environment" (mục 5.5); báo cáo không ghi phiên bản build hay môi trường (server, trình duyệt), người sửa khó tái hiện đúng điều kiện.
- **a) sai**: actual result có, ghi dưới nhãn "Observed result" (€120.00).
- **c) sai**: context có (test case TC-PAY-014, system testing).
- **d) sai**: priority có (High).
- **Mẹo**: cùng LO với đề mẫu B câu 38; đối chiếu báo cáo với danh sách nội dung ở mục 5.5 theo thứ tự: ID, title, date/author, test object + environment, context, description + steps, expected/actual, severity, priority, status, references.

### Câu 39 (FL-6.1.1, K2)

**Đáp án: c**

- **Vì sao đúng**: test execution and test coverage tools hỗ trợ chạy test tự động và đo coverage (mục 6.1).
- **a) sai**: test management tools quản lý SDLC, requirement, test, defect, configuration; không đo branch coverage.
- **b) sai**: static testing tools hỗ trợ review và static analysis, không đo coverage khi chạy test.
- **d) sai**: collaboration tools hỗ trợ giao tiếp.
- **Mẹo**: "coverage đo khi chạy" luôn đi cùng nhóm test execution and test coverage tools.

### Câu 40 (FL-6.2.1, K1)

**Đáp án: d**

- **Vì sao đúng**: phụ thuộc vào nhà cung cấp tool, khi họ ngừng kinh doanh, ngừng tool, bán tool hoặc hỗ trợ kém, là một risk của test automation (mục 6.2).
- **a) sai**: kỳ vọng phi thực tế là risk khác, tình huống không nói nhóm kỳ vọng sai về tool.
- **b) sai**: tình huống không nói tới việc lẽ ra nên test thủ công.
- **c) sai**: tình huống không nói về ước lượng công sức đưa tool vào.
- **Mẹo**: "vendor stops support / goes out of business / retires the tool" → dependency on the tool vendor.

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

- **Câu K3 của đề**: 20, 21, 22, 23, 29 (chương 4) và 31, 32, 38 (chương 5); sai từ 3 câu K3 trở lên thì luyện lại bài tính trước khi làm đề 02.
- **Câu chọn 2**: 27 và 34.
