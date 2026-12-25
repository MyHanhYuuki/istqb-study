# Chương 4: Test Analysis and Design

Các kỹ thuật thiết kế test (black-box, white-box, experience-based, collaboration-based) và cách tính coverage của từng kỹ thuật, chương nặng nhất của đề CTFL.

- **Chứng chỉ**: CTFL v4.0.1
- **Chương**: 4
- **LO**: FL-4.1.1 → FL-4.5.3 (14 LO, trong đó 5 LO K3)
- **Loại**: lý thuyết
- **Thời gian**: 390 phút (thời lượng học tối thiểu theo syllabus)
- **Số câu trong đề**: 11 (K1 0 · K2 6 · K3 5) theo Exam Structure Tables v1.21
- **Nguồn**: syllabus v4.0.1 chương 4 (mục 4.1–4.5); đề mẫu A–D
- **Trọng tâm**: 5 câu K3 là bài tính (EP, BVA, decision table, state transition, ATDD); trong 40 câu chính của mỗi đề mẫu A–D, mỗi LO K3 có đúng 1 câu
- **Câu luyện**: 33 câu tự soạn theo kiểu đề thật (3 câu cho mỗi LO K3, 2 câu cho mỗi LO K2), đáp án và giải thích ẩn trong khối "Đáp án và giải thích"

## Thuật ngữ cần thuộc

| Thuật ngữ | Nghĩa ngắn tiếng Việt | Ghi chú phân biệt |
|---|---|---|
| test technique | kỹ thuật test: cách có hệ thống để chọn ra bộ test nhỏ mà đủ | Hỗ trợ cả test analysis (test cái gì) và test design (test thế nào), mục 4.1 |
| black-box test technique | kỹ thuật hộp đen, dựa trên hành vi được đặc tả | Còn gọi specification-based; test vẫn dùng được khi code đổi mà hành vi không đổi |
| white-box test technique | kỹ thuật hộp trắng, dựa trên cấu trúc bên trong | Còn gọi structure-based; chỉ tạo được sau khi có design / code |
| experience-based test technique | kỹ thuật dựa trên kinh nghiệm của tester | Bổ sung cho black-box và white-box; hiệu quả phụ thuộc kỹ năng tester |
| coverage item | đơn vị được đếm để tính coverage | Mỗi kỹ thuật có coverage item riêng (partition, boundary value, cột, transition, statement, branch) |
| coverage | mức độ phủ, tính bằng % coverage item đã được test | Công thức chung: số item đã chạy / tổng số item × 100 % |
| equivalence partition | phân vùng tương đương: tập giá trị được xử lý giống nhau | Không chồng lấn, không rỗng; có thể liên tục hoặc rời rạc |
| valid / invalid partition | phân vùng hợp lệ / không hợp lệ | Invalid partition cũng là coverage item, phải được test |
| Each Choice coverage | mỗi partition của mỗi tập partition được test ít nhất 1 lần | Không xét tổ hợp giữa các tập partition |
| boundary value | giá trị biên: giá trị nhỏ nhất, lớn nhất của một partition | Chỉ có với partition có thứ tự (ordered) |
| 2-value BVA | mỗi biên có 2 coverage item: biên và hàng xóm gần nhất ở partition kề | Coverage item đều là boundary value |
| 3-value BVA | mỗi biên có 3 coverage item: biên và hai hàng xóm | Có coverage item không phải boundary value; chặt hơn 2-value |
| decision table | bảng quyết định: điều kiện × hành động, mỗi cột một rule | Hợp với business rule nhiều tổ hợp điều kiện |
| limited-entry / extended-entry | điều kiện chỉ T/F / điều kiện nhận nhiều giá trị (khoảng, partition) | Cả hai đều có trong đề (đề mẫu D câu 22 là extended-entry) |
| state transition diagram / state table | sơ đồ trạng thái / bảng trạng thái | Bảng trạng thái thể hiện rõ invalid transition (ô trống), sơ đồ thì không |
| guard condition | điều kiện chặn đi kèm event | Cú pháp nhãn: `event [guard condition] / action` |
| all states coverage | phủ mọi trạng thái | Yếu nhất trong 3 tiêu chí |
| valid transitions coverage | phủ mọi transition hợp lệ | Còn gọi 0-switch coverage; dùng phổ biến nhất |
| all transitions coverage | phủ transition hợp lệ và thử transition không hợp lệ | Tối thiểu cho phần mềm mission-critical, safety-critical |
| defect masking | lỗi che lỗi: một defect làm không phát hiện được defect khác | Lý do mỗi test case chỉ thử 1 invalid transition |
| statement coverage | phủ câu lệnh thực thi được | Coverage item là executable statement |
| branch | nhánh: chuyển điều khiển giữa 2 node trong control flow graph | Gồm cả nhánh không điều kiện (unconditional) và có điều kiện (conditional) |
| subsume | bao hàm | 100 % branch coverage ⇒ 100 % statement coverage, không có chiều ngược lại |
| error guessing | đoán lỗi dựa trên kiến thức, kinh nghiệm | Fault attack là cách triển khai có hệ thống của error guessing |
| exploratory testing | test khám phá: thiết kế, chạy, đánh giá test cùng lúc khi đang học về đối tượng test | Hay dùng dạng session-based với test charter, time box, debriefing |
| checklist-based testing | test theo checklist các test condition | Item thường viết dạng câu hỏi, kiểm được riêng lẻ và trực tiếp |
| collaboration-based test approach | cách tiếp cận dựa trên cộng tác | Tập trung cả vào tránh defect (defect avoidance), không chỉ phát hiện |
| user story, 3 C | Card, Conversation, Confirmation | Confirmation chính là acceptance criteria |
| INVEST | Independent, Negotiable, Valuable, Estimable, Small, Testable | Tiêu chí user story tốt |
| acceptance criteria | điều kiện để user story được stakeholder chấp nhận | Hai dạng phổ biến: scenario-oriented, rule-oriented |
| ATDD | acceptance test-driven development: viết acceptance test trước khi làm story | Bắt đầu bằng specification workshop |

### FL-4.1.1 (K2) Distinguish black-box, white-box and experience-based test techniques — Phân biệt ba nhóm kỹ thuật test

**Tóm tắt 30 giây**

- Ba nhóm: black-box (dựa trên đặc tả), white-box (dựa trên cấu trúc), experience-based (dựa trên kinh nghiệm tester).
- Khác biệt chính giữa các nhóm là **test basis**, không phải test level hay mô hình SDLC.
- Experience-based **bổ sung** cho hai nhóm kia, không thay thế.

**Sơ đồ chọn kỹ thuật** (diễn giải: syllabus không có sơ đồ này, đây là cách gom các mục 4.1–4.4 thành câu hỏi chọn nhanh)

```mermaid
flowchart TD
    S["Cần thiết kế test"] --> Q1{"Test basis chính là gì?"}
    Q1 -->|"Đặc tả hành vi"| BB["Black-box"]
    Q1 -->|"Code, thiết kế chi tiết"| WB["White-box"]
    Q1 -->|"Kinh nghiệm, đặc tả ít hoặc kém"| EB["Experience-based"]
    BB --> B1{"Đặc tả có dạng gì?"}
    B1 -->|"Nhóm giá trị được xử lý giống nhau"| EP["Equivalence partitioning"]
    B1 -->|"Nhóm có thứ tự, có biên"| BVA["Boundary value analysis"]
    B1 -->|"Tổ hợp điều kiện dẫn tới hành động"| DT["Decision table testing"]
    B1 -->|"Hành vi phụ thuộc trạng thái, chuỗi event"| ST["State transition testing"]
    WB --> W1{"Coverage item là gì?"}
    W1 -->|"Câu lệnh"| STM["Statement testing"]
    W1 -->|"Nhánh"| BR["Branch testing"]
    EB --> E1{"Tester dựa vào gì?"}
    E1 -->|"Danh sách error, defect, failure"| EG["Error guessing, fault attack"]
    E1 -->|"Test charter, time box"| EX["Exploratory testing"]
    E1 -->|"Danh sách test condition"| CL["Checklist-based testing"]
```

**Lý thuyết** (theo syllabus mục 4.1)

- Test technique giúp tester trong test analysis (test cái gì) và test design (test thế nào): xác định test condition, coverage item, test data.
- Mục đích: có được một bộ test case tương đối nhỏ nhưng đủ, một cách có hệ thống.
- Syllabus chia 3 nhóm:
  - **Black-box** (specification-based): phân tích hành vi được đặc tả, không nhìn cấu trúc bên trong; test case độc lập với cách cài đặt, nên khi code đổi mà hành vi yêu cầu không đổi thì test vẫn dùng được.
  - **White-box** (structure-based): phân tích cấu trúc và xử lý bên trong; test case phụ thuộc thiết kế, chỉ tạo được sau khi có design hoặc code.
  - **Experience-based**: dùng kiến thức, kinh nghiệm của tester; hiệu quả phụ thuộc nhiều vào kỹ năng tester; tìm được defect mà black-box và white-box bỏ sót, nên là **bổ sung** (complementary) cho hai nhóm kia.
- Danh sách kỹ thuật cụ thể (mục 4.2–4.4):
  - Black-box: equivalence partitioning, boundary value analysis, decision table testing, state transition testing.
  - White-box: statement testing, branch testing.
  - Experience-based: error guessing, exploratory testing, checklist-based testing.

**Giải thích và ví dụ**

| Tiêu chí | Black-box | White-box | Experience-based |
|---|---|---|---|
| Test basis | Đặc tả, requirement, user story | Code, thiết kế chi tiết, control flow | Kinh nghiệm, kiến thức về lỗi hay gặp |
| Khi nào tạo test được | Ngay khi có đặc tả | Sau khi có design / code | Bất cứ lúc nào, kể cả khi đặc tả kém |
| Khi code đổi, hành vi không đổi | Test vẫn dùng được | Test có thể phải sửa | Không phụ thuộc |
| Ví dụ | Chia partition cho ô "số lượng" | Đo branch coverage của hàm tính phí | Thử dán emoji vào ô tên vì từng thấy lỗi encoding |

- Ví dụ phân loại: requirement "đơn trên 100 USD được giảm 5 %" → có quy tắc rõ và có biên → black-box (BVA, decision table).
- Ví dụ phân loại: "đo xem bộ test hồi quy chạy qua bao nhiêu % nhánh của module thanh toán" → white-box.
- Ví dụ phân loại: "tester lâu năm liệt kê các lỗi hay gặp ở form thanh toán rồi thử từng cái" → experience-based (error guessing / fault attack).

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Dự án thường trộn cả ba: black-box để có bộ test chính từ requirement, white-box (coverage tool như Istanbul, JaCoCo) để xem test còn bỏ sót nhánh nào, experience-based để bổ sung bằng một vài phiên exploratory trước release.
> - Tester manual chủ yếu dùng black-box và experience-based; white-box thường do dev hoặc SDET làm qua unit test.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Nhầm "test UI" là black-box và "test API" là white-box: thật ra test API theo đặc tả (OpenAPI) vẫn là black-box.
> - Chỉ dựa vào kinh nghiệm, không có kỹ thuật nào có hệ thống, nên không trả lời được câu "đã test đủ chưa".

**Lưu ý khi thi**

- Nhóm thứ tư "risk-based test technique" không có trong phân loại của syllabus; gặp lựa chọn này thì loại (đề mẫu D câu 19 dùng làm phương án nhiễu).
- Black-box và experience-based dùng được ở mọi test level và mọi SDLC; khác biệt chính là **test basis**.
- "Test case chỉ tạo được sau khi có design / code" là đặc điểm white-box; "test vẫn dùng được khi cài đặt đổi" là đặc điểm black-box.
- "Anticipation of defects" (đoán trước defect) là error guessing, không phải branch testing.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 19, B câu 19, C câu 19, D câu 19; dạng hay gặp: chọn phát biểu đúng về một nhóm kỹ thuật, so sánh hai nhóm qua test basis và thời điểm tạo được test, hoặc cho một requirement rồi hỏi nhóm kỹ thuật phù hợp nhất; từ khóa: "specification-based", "structure-based", "internal structure", "knowledge and experience", "complementary".

**Câu 1** · K2 · FL-4.1.1

Which of the following statements about test techniques is TRUE?<br>
*Phát biểu nào sau đây về các kỹ thuật test (test technique) là ĐÚNG?*

a) Black-box test techniques can only be applied at the system test level and the acceptance test level.<br>
*Kỹ thuật test black-box chỉ áp dụng được ở test level system và acceptance.*

b) White-box test techniques analyze the internal structure of the test object, so the test cases can be created only after the design or the code is available.<br>
*Kỹ thuật test white-box phân tích cấu trúc bên trong của test object, nên test case chỉ tạo được sau khi đã có design hoặc code.*

c) Experience-based test techniques are intended to replace black-box and white-box test techniques when the testers are highly experienced.<br>
*Kỹ thuật test dựa trên kinh nghiệm (experience-based) nhằm thay thế kỹ thuật black-box và white-box khi tester có nhiều kinh nghiệm.*

d) Black-box test cases have to be redesigned whenever the implementation changes, even if the required behavior stays the same.<br>
*Test case black-box phải được thiết kế lại mỗi khi phần cài đặt thay đổi, kể cả khi hành vi yêu cầu vẫn giữ nguyên.*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-4.1.1

b) is correct: white-box testing is based on internal structure and processing, so the test cases depend on how the software is designed and can be created only once the design or code exists (syllabus 4.1).<br>
*b) đúng: white-box dựa trên cấu trúc, xử lý bên trong, nên test case phụ thuộc cách thiết kế phần mềm và chỉ tạo được khi đã có design hoặc code (syllabus 4.1).*

a) is wrong: black-box techniques can be used at all test levels, including component testing.<br>
*a) sai: black-box dùng được ở mọi test level, kể cả component testing.*

c) is wrong: experience-based techniques are **complementary** to black-box and white-box techniques, not a replacement.<br>
*c) sai: experience-based là **bổ sung** (complementary) cho black-box và white-box, không thay thế.*

d) is wrong: it is the opposite; black-box test cases are independent of the implementation, so they remain usable when the code changes but the required behavior does not.<br>
*d) sai: đây là điều ngược lại; test case black-box độc lập với cách cài đặt, nên vẫn dùng được khi code đổi mà hành vi yêu cầu không đổi.*

Tip: "only after design / code" always goes with white-box; "independent of implementation" always goes with black-box.<br>
*Mẹo: "only after design / code" luôn gắn với white-box; "independent of implementation" luôn gắn với black-box.*

Nguồn: CTFL v4.0.1, mục 4.1
</details>

**Câu 2** · K2 · FL-4.1.1

A team is testing a payroll system. Consider the following activities:<br>
*Một nhóm đang test một hệ thống tính lương. Xét các hoạt động sau:*

1. Deriving test cases from the tax rules written in the requirements specification<br>
   *Lấy test case từ các quy tắc thuế được ghi trong requirements specification*

2. Designing test cases so that every decision outcome in the salary calculation function is exercised<br>
   *Thiết kế test case sao cho mọi kết quả quyết định (decision outcome) trong hàm tính lương đều được thực thi*

3. Designing test cases based on failures that occurred in a similar payroll system used by another company<br>
   *Thiết kế test case dựa trên các failure đã xảy ra trong một hệ thống tính lương tương tự mà một công ty khác dùng*

4. Designing test cases so that each status of an employee record (Draft, Active, Suspended, Closed) defined in the specification is reached<br>
   *Thiết kế test case sao cho đạt tới từng trạng thái của hồ sơ nhân viên (Draft, Active, Suspended, Closed) được định nghĩa trong đặc tả*

Which of the following correctly classifies these activities?<br>
*Phương án nào sau đây phân loại đúng các hoạt động này?*

a) Black-box: 1, 4; White-box: 2; Experience-based: 3<br>
*Black-box: 1, 4; White-box: 2; Experience-based: 3*

b) Black-box: 1; White-box: 2, 4; Experience-based: 3<br>
*Black-box: 1; White-box: 2, 4; Experience-based: 3*

c) Black-box: 1, 3; White-box: 2; Experience-based: 4<br>
*Black-box: 1, 3; White-box: 2; Experience-based: 4*

d) Black-box: 4; White-box: 1, 2; Experience-based: 3<br>
*Black-box: 4; White-box: 1, 2; Experience-based: 3*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-4.1.1

a) is correct (syllabus 4.1):<br>
*a) đúng (syllabus 4.1):*

1 is based on the business specification → black-box (decision table, EP, BVA).<br>
*1 dựa trên đặc tả nghiệp vụ → black-box (decision table, EP, BVA).*

2 is based on decision outcomes in the code → white-box (branch testing).<br>
*2 dựa trên kết quả quyết định trong code → white-box (branch testing).*

3 is based on failures seen in a similar application → experience-based (error guessing).<br>
*3 dựa trên failure đã gặp ở ứng dụng tương tự → experience-based (error guessing).*

4 is based on states **in the specification** → black-box (state transition testing).<br>
*4 dựa trên trạng thái **trong đặc tả** → black-box (state transition testing).*

b) is wrong: state transition testing is black-box; "states" does not mean the internal structure of the code.<br>
*b) sai: state transition testing là black-box; "trạng thái" không có nghĩa là cấu trúc bên trong code.*

c) is wrong: activity 3 is based on experience of failures, not on a specification; activity 4 has a clear specification.<br>
*c) sai: hoạt động 3 dựa trên kinh nghiệm về failure, không dựa trên đặc tả; hoạt động 4 có đặc tả rõ ràng.*

d) is wrong: activity 1 is based on requirements, not on code.<br>
*d) sai: hoạt động 1 dựa trên requirement, không phải code.*

Tip: ask "where are the tests derived from?": specification → black-box; code → white-box; experience, past defects → experience-based.<br>
*Mẹo: hỏi "test được sinh ra từ đâu?": đặc tả → black-box; code → white-box; kinh nghiệm, lỗi đã gặp → experience-based.*

Nguồn: CTFL v4.0.1, mục 4.1
</details>

### FL-4.2.1 (K3) Use equivalence partitioning to derive test cases — Áp dụng phân vùng tương đương

**Tóm tắt 30 giây**

- Mọi giá trị trong một partition được xử lý như nhau, nên **một test cho mỗi partition** là đủ.
- Coverage EP = partition đã chạm / tổng partition; invalid partition cũng là coverage item.
- Nhiều tham số: Each Choice, số test tối thiểu ít nhất bằng số partition của tập lớn nhất; ràng buộc giữa tham số có thể làm số này tăng.

**Lý thuyết** (theo syllabus mục 4.2.1)

- EP chia dữ liệu thành các equivalence partition, với giả định mọi phần tử trong một partition được đối tượng test xử lý như nhau.
- Hệ quả: nếu một giá trị trong partition phát hiện defect thì giá trị khác cùng partition cũng phát hiện, nên **một test cho mỗi partition là đủ**.
- Partition xác định được cho mọi data element: input, output, configuration item, giá trị nội bộ, giá trị thời gian, tham số giao diện.
- Partition có thể liên tục hoặc rời rạc, có thứ tự hoặc không, hữu hạn hoặc vô hạn; **không được chồng lấn và không được rỗng**.
- Valid partition chứa giá trị hợp lệ, invalid partition chứa giá trị không hợp lệ; định nghĩa "hợp lệ" có thể khác nhau giữa các tổ chức.
- **Coverage item** = các partition (kể cả invalid partition).
- **Coverage EP** = số partition được ít nhất 1 test case chạm / tổng số partition đã xác định × 100 %.
- Khi có nhiều tập partition (nhiều tham số), một test case chạm nhiều partition thuộc các tập khác nhau; tiêu chí đơn giản nhất là **Each Choice coverage**: mỗi partition của mỗi tập được test ít nhất 1 lần, không xét tổ hợp.

**Giải thích và ví dụ**

Bài mẫu 1 (một tham số). Đặc tả tự đặt: ứng dụng đặt vé xem phim cho phép đặt từ 1 đến 8 vé mỗi lần (số nguyên); nhập 0 hoặc nhỏ hơn thì báo "Số vé tối thiểu là 1"; nhập từ 9 trở lên thì báo "Tối đa 8 vé".

- Bước 1, xác định data element: "số vé" (số nguyên).
- Bước 2, chia partition theo cách hệ thống xử lý:
  - P1 (invalid): số vé ≤ 0, xử lý: báo lỗi tối thiểu.
  - P2 (valid): 1 ≤ số vé ≤ 8, xử lý: cho đặt.
  - P3 (invalid): số vé ≥ 9, xử lý: báo lỗi tối đa.
- Bước 3, kiểm tra điều kiện partition: 3 partition không chồng lấn, không rỗng, phủ hết miền số nguyên.
- Bước 4, coverage item = 3 partition.
- Bước 5, chọn một giá trị bất kỳ trong mỗi partition:

| Test case | Số vé | Partition | Kết quả mong đợi |
|---|---|---|---|
| TC1 | -3 | P1 | Báo "Số vé tối thiểu là 1" |
| TC2 | 5 | P2 | Đặt thành công 5 vé |
| TC3 | 20 | P3 | Báo "Tối đa 8 vé" |

- Bước 6, tính coverage:
  - Chỉ có TC2 và TC3: 2 / 3 = 66,7 %.
  - Có TC2, thêm một test số vé = 7 (vẫn P2): vẫn 2 / 3, vì 7 và 5 cùng partition, không tăng coverage.
  - Đủ TC1, TC2, TC3: 3 / 3 = 100 %.

Bài mẫu 2 (nhiều tham số, Each Choice). Thêm tham số "loại ghế" có 3 partition: Thường, VIP, Đôi; và "suất chiếu" có 2 partition: Sáng, Tối (đều valid, không ràng buộc nhau).

- Bước 1, liệt kê tập partition: loại ghế {Thường, VIP, Đôi}, suất chiếu {Sáng, Tối}.
- Bước 2, Each Choice chỉ cần mỗi partition xuất hiện ít nhất 1 lần, nên ghép song song:

| Test case | Loại ghế | Suất chiếu |
|---|---|---|
| TC1 | Thường | Sáng |
| TC2 | VIP | Tối |
| TC3 | Đôi | Sáng (hoặc Tối, tùy chọn) |

- Bước 3, số test tối thiểu khi không có ràng buộc = số partition của tập lớn nhất = 3.
- Bước 4, coverage Each Choice: 5 / 5 partition = 100 % với 3 test.
- Nếu có ràng buộc (ví dụ ghế Đôi chỉ bán suất Tối), phải xếp lại cặp và số test tối thiểu có thể tăng; đề mẫu A câu 20 là dạng có ràng buộc giữa hai tham số.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Viết partition thành bảng ngay trong test design (cột: tham số · partition · valid/invalid · giá trị đại diện), dễ review và dễ trace về requirement.
> - Với nhiều tham số, bắt đầu bằng Each Choice cho bộ smoke, sau đó dùng pairwise (tool như PICT) cho bộ hồi quy; pairwise nằm ngoài syllabus CTFL.
> - Tham số hóa test automation (data-driven) theo bảng partition, mỗi dòng là một partition.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Bỏ quên invalid partition "không phải số", "rỗng", "có khoảng trắng" vì đặc tả không nói tới.
> - Gộp hai invalid partition khác cách xử lý (quá nhỏ và quá lớn) thành một "invalid", nên thiếu test.
> - Đưa nhiều giá trị invalid vào cùng một test: lỗi đầu tiên chặn luôn, không biết giá trị invalid thứ hai có được xử lý đúng không.

**Lưu ý khi thi**

- Invalid partition **có tính** vào coverage EP (syllabus mục 4.2.1); câu hỏi chỉ hỏi "valid partitions" thì mới bỏ invalid ra.
- Hai giá trị cùng partition chỉ tính 1 coverage item; bẫy hay gặp là đếm số test thay vì đếm partition.
- "Quá ngắn" và "quá dài" là hai invalid partition riêng (đề mẫu C câu 20).
- Each Choice không yêu cầu tổ hợp: số test tối thiểu thường bằng số partition của tập lớn nhất, trừ khi có ràng buộc.
- Partition có thể là tập rời rạc, không có thứ tự (ví dụ loại ghế), lúc đó dùng được EP nhưng không dùng được BVA.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 20, B câu 20, C câu 20, D câu 20 (chọn 2); dạng hay gặp: tính số test tối thiểu cho Each Choice khi hai tham số ràng buộc nhau, chọn bộ input đạt EP coverage cao nhất, hoặc chọn dữ liệu cần thêm để phủ partition còn thiếu; từ khóa: "equivalence partition coverage", "minimal number of test cases", "valid partitions", "each choice".

**Câu 3** · K3 · FL-4.2.1

An online shop calculates the shipping fee from the order value, given in whole euros:<br>
*Một cửa hàng trực tuyến tính phí giao hàng theo giá trị đơn hàng, tính bằng euro chẵn:*

- Order value of 0 or less: the order is rejected<br>
  *Giá trị đơn hàng từ 0 trở xuống: đơn hàng bị từ chối*

- Order value from 1 to 49: shipping fee is 5 EUR<br>
  *Giá trị đơn hàng từ 1 đến 49: phí giao hàng 5 EUR*

- Order value from 50 to 99: shipping fee is 2 EUR<br>
  *Giá trị đơn hàng từ 50 đến 99: phí giao hàng 2 EUR*

- Order value of 100 or more: free shipping<br>
  *Giá trị đơn hàng từ 100 trở lên: miễn phí giao hàng*

Which of the following sets of order values achieves the HIGHEST equivalence partition coverage?<br>
*Bộ giá trị đơn hàng nào sau đây đạt equivalence partition coverage CAO NHẤT?*

a) 1, 49, 50, 99<br>
*1, 49, 50, 99*

b) 0, 25, 100, 150<br>
*0, 25, 100, 150*

c) -5, 30, 75, 120<br>
*-5, 30, 75, 120*

d) 49, 50, 99, 100, 101<br>
*49, 50, 99, 100, 101*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · FL-4.2.1

Partitions: P1 ≤ 0 (invalid) · P2 1–49 · P3 50–99 · P4 ≥ 100 → 4 coverage items (syllabus 4.2.1; invalid partitions count too).<br>
*Partition: P1 ≤ 0 (invalid) · P2 1–49 · P3 50–99 · P4 ≥ 100 → 4 coverage item (syllabus 4.2.1, invalid partition cũng tính).*

c) -5 → P1, 30 → P2, 75 → P3, 120 → P4 → 4 / 4 = **100 %**.<br>
*c) -5 → P1, 30 → P2, 75 → P3, 120 → P4 → 4 / 4 = **100 %**.*

a) is wrong: 1 and 49 are both in P2; 50 and 99 are both in P3 → 2 / 4 = 50 %. This is a set of boundary values, not a set covering the partitions.<br>
*a) sai: 1, 49 cùng P2; 50, 99 cùng P3 → 2 / 4 = 50 %. Đây là bộ giá trị biên, không phải bộ phủ partition.*

b) is wrong: 0 → P1, 25 → P2, 100 and 150 are both in P4 → 3 / 4 = 75 %, P3 is missing.<br>
*b) sai: 0 → P1, 25 → P2, 100 và 150 cùng P4 → 3 / 4 = 75 %, thiếu P3.*

d) is wrong: 5 values but they touch only P2, P3, P4 → 3 / 4 = 75 %, P1 is missing.<br>
*d) sai: 5 giá trị nhưng chỉ chạm P2, P3, P4 → 3 / 4 = 75 %, thiếu P1.*

Tip: write each value next to its partition and count the **distinct** partitions; more values do not mean higher coverage.<br>
*Mẹo: viết từng giá trị ra partition của nó, đếm số partition **khác nhau**; nhiều giá trị hơn không có nghĩa là coverage cao hơn.*

Nguồn: CTFL v4.0.1, mục 4.2.1
</details>

**Câu 4** · K3 · FL-4.2.1

A hotel booking form has two input fields:<br>
*Một form đặt phòng khách sạn có hai trường input:*

- Room type: Single, Double, Suite<br>
  *Loại phòng: Single, Double, Suite*

- Payment method: Card, Bank transfer, Voucher, Cash at hotel<br>
  *Phương thức thanh toán: Card, Bank transfer, Voucher, Cash at hotel*

All of these values are valid, but Double rooms and Suites require a card guarantee, so they can be paid only by Card.<br>
*Mọi giá trị này đều hợp lệ, nhưng phòng Double và Suite yêu cầu đảm bảo bằng thẻ, nên chỉ thanh toán được bằng Card.*

What is the MINIMUM number of test cases needed to achieve 100% Each Choice coverage of these valid partitions?<br>
*Số test case TỐI THIỂU cần để đạt 100% Each Choice coverage cho các partition hợp lệ này là bao nhiêu?*

a) 3<br>
*3*

b) 4<br>
*4*

c) 5<br>
*5*

d) 12<br>
*12*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · FL-4.2.1

There are 3 + 4 = 7 valid partitions; each must appear at least once (Each Choice, syllabus 4.2.1).<br>
*Có 3 + 4 = 7 partition hợp lệ, mỗi cái phải xuất hiện ít nhất 1 lần (Each Choice, syllabus 4.2.1).*

Bank transfer, Voucher and Cash at hotel can go only with Single → 3 tests with Single are needed.<br>
*Bank transfer, Voucher, Cash at hotel chỉ đi được với Single → cần 3 test có Single.*

Double and Suite can go only with Card, and each test has only one room type → 2 more tests are needed.<br>
*Double và Suite chỉ đi được với Card, và mỗi test chỉ có một loại phòng → cần thêm 2 test.*

Minimal set: (Single, Bank transfer), (Single, Voucher), (Single, Cash at hotel), (Double, Card), (Suite, Card) → **5 tests**.<br>
*Bộ tối thiểu: (Single, Bank transfer), (Single, Voucher), (Single, Cash at hotel), (Double, Card), (Suite, Card) → **5 test**.*

a) is wrong: 3 is the number of room types; it forgets that every payment method must also appear.<br>
*a) sai: 3 là số loại phòng, quên rằng mỗi phương thức thanh toán cũng phải có mặt.*

b) is wrong: 4 is the number of partitions of the largest set, which is right only when **there are no constraints**.<br>
*b) sai: 4 là số partition của tập lớn nhất, chỉ đúng khi **không có ràng buộc**.*

d) is wrong: 12 = 3 × 4 is all combinations; Each Choice does not require combinations (and some combinations are not even valid).<br>
*d) sai: 12 = 3 × 4 là mọi tổ hợp; Each Choice không yêu cầu tổ hợp (và một số tổ hợp còn không hợp lệ).*

Tip: with constraints, place the "picky" values first (those that go with only one value of the other parameter), then place the rest.<br>
*Mẹo: khi có ràng buộc, xếp trước các giá trị "kén" (chỉ đi được với một giá trị của tham số kia), rồi mới xếp phần còn lại.*

Nguồn: CTFL v4.0.1, mục 4.2.1
</details>

**Câu 5** · K3 · FL-4.2.1

A membership form has two input fields:<br>
*Một form đăng ký hội viên có hai trường input:*

- Age (integer): under 18 is rejected; 18 to 64 is a standard member; 65 or more is a senior member<br>
  *Tuổi (số nguyên): dưới 18 bị từ chối; từ 18 đến 64 là hội viên thường; từ 65 trở lên là hội viên cao tuổi*

- Membership level: Basic, Silver, Gold<br>
  *Hạng hội viên: Basic, Silver, Gold*

The following test cases were executed:<br>
*Các test case sau đã được thực thi:*

| Test case | Age | Membership level |
|---|---|---|
| TC1 | 25 | Basic |
| TC2 | 40 | Silver |
| TC3 | 70 | Silver |
| TC4 | 64 | Basic |
| TC5 | 30 | Basic |

What Each Choice coverage do these test cases achieve, considering all identified partitions (valid and invalid)?<br>
*Các test case này đạt Each Choice coverage bao nhiêu, xét mọi partition đã xác định (hợp lệ và không hợp lệ)?*

a) 33%<br>
*33%*

b) 67%<br>
*67%*

c) 80%<br>
*80%*

d) 83%<br>
*83%*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · FL-4.2.1

Partitions: Age {< 18 (invalid), 18–64, ≥ 65} and Membership {Basic, Silver, Gold} → 6 coverage items in total.<br>
*Partition: Age {< 18 (invalid), 18–64, ≥ 65} và Membership {Basic, Silver, Gold} → tổng 6 coverage item.*

Covered: 18–64 (25, 40, 64, 30), ≥ 65 (70), Basic, Silver → 4 / 6 = **66.7 %**.<br>
*Đã chạm: 18–64 (25, 40, 64, 30), ≥ 65 (70), Basic, Silver → 4 / 6 = **66,7 %**.*

Missing: Age < 18 and Gold.<br>
*Còn thiếu: Age < 18 và Gold.*

a) is wrong: 3 / 9 confuses Each Choice with **combination** coverage (3 distinct combinations out of 3 × 3 = 9); Each Choice does not consider combinations.<br>
*a) sai: 3 / 9 là nhầm Each Choice với phủ **tổ hợp** (3 tổ hợp khác nhau trên 3 × 3 = 9 tổ hợp); Each Choice không xét tổ hợp.*

c) is wrong: 4 / 5 is the result of dropping the invalid partition from the denominator, while the question asks for both valid and invalid.<br>
*c) sai: 4 / 5 là kết quả khi bỏ invalid partition ra khỏi mẫu số, trong khi đề hỏi cả valid và invalid.*

d) is wrong: 5 / 6 counts test cases instead of partitions; TC1, TC4 and TC5 fall in the same partition and do not add coverage.<br>
*d) sai: 5 / 6 là đếm số test case thay vì đếm partition; TC1, TC4, TC5 rơi cùng partition, không tăng coverage.*

Tip: make a table "partition → tests that touch it", count the marked rows, not the tests.<br>
*Mẹo: lập bảng "partition → test chạm", đếm dòng có dấu, không đếm test.*

Nguồn: CTFL v4.0.1, mục 4.2.1
</details>

### FL-4.2.2 (K3) Use boundary value analysis to derive test cases — Áp dụng phân tích giá trị biên

**Tóm tắt 30 giây**

- BVA chỉ dùng cho partition **có thứ tự**; boundary value là min và max của mỗi partition.
- 2-value: biên + hàng xóm gần nhất ở **partition kề**; 3-value: biên + **hai** hàng xóm, liệt kê xong thì bỏ trùng.
- Đếm cả biên của invalid partition; partition vô hạn chỉ có một biên; partition một phần tử có min = max.

**Lý thuyết** (theo syllabus mục 4.2.2)

- BVA test các biên của equivalence partition, nên **chỉ dùng được cho partition có thứ tự** (ordered).
- Boundary value = giá trị nhỏ nhất và lớn nhất của một partition.
- Lý do: dev hay sai ở biên; defect điển hình là biên cài đặt bị lệch lên / xuống so với vị trí đúng, hoặc bị bỏ sót.
- **2-value BVA**: mỗi boundary value có 2 coverage item: chính nó và hàng xóm gần nhất thuộc **partition kề**.
- **Coverage 2-value** = số boundary value đã test / tổng số boundary value đã xác định × 100 %.
- **3-value BVA**: mỗi boundary value có 3 coverage item: chính nó và **cả hai** hàng xóm; vì vậy có coverage item không phải boundary value.
- **Coverage 3-value** = số (boundary value + hàng xóm) đã test / tổng số (boundary value + hàng xóm) × 100 %.
- 3-value chặt hơn 2-value: ví dụ syllabus, điều kiện đúng là `x ≤ 10` nhưng cài sai thành `x = 10`; test 2-value (10, 11) không phát hiện, còn giá trị 9 của 3-value thì có khả năng phát hiện.

**Giải thích và ví dụ**

Bài mẫu 1 (dùng lại đặc tả đặt vé 1–8 ở FL-4.2.1).

Trục số (dấu `|` là ranh giới giữa hai partition kề nhau):

```text
Partition P1 (invalid)   |    P2 (valid)               |    P3 (invalid)
Trục số   ...  -1   0    |    1    2    ...  7    8    |    9    10   ...
Biên                0    |    1                   8    |    9
2-value             0    |    1                   8    |    9
3-value        -1   0    |    1    2         7    8    |    9    10
```

- Đọc sơ đồ: mỗi ranh giới `|` sinh ra 2 boundary value nằm sát hai bên; 2-value lấy đúng hai giá trị đó, 3-value lấy thêm một bước ra mỗi phía.

- Bước 1, partition (có thứ tự): P1 ≤ 0 · P2 1–8 · P3 ≥ 9.
- Bước 2, boundary value của từng partition:
  - P1: không có min (vô hạn về phía âm), max = 0.
  - P2: min = 1, max = 8.
  - P3: min = 9, không có max.
  - Tổng: 4 boundary value {0, 1, 8, 9}.
- Bước 3, coverage item 2-value: mỗi biên + hàng xóm gần nhất ở partition kề:
  - Biên 0 ↔ hàng xóm 1; biên 1 ↔ hàng xóm 0; biên 8 ↔ hàng xóm 9; biên 9 ↔ hàng xóm 8.
  - Hàng xóm cũng chính là boundary value của partition kề, nên tập coverage item = {0, 1, 8, 9}, tổng **4**.
- Bước 4, coverage item 3-value: mỗi biên + hai hàng xóm:
  - Biên 0: {-1, 0, 1} · biên 1: {0, 1, 2} · biên 8: {7, 8, 9} · biên 9: {8, 9, 10}.
  - Gộp, bỏ trùng: {-1, 0, 1, 2, 7, 8, 9, 10}, tổng **8**.
- Bước 5, tính coverage của bộ test có sẵn {1, 8, 10}:
  - 2-value: chạm 1 và 8 → 2 / 4 = **50 %**.
  - 3-value: chạm 1, 8, 10 → 3 / 8 = **37,5 %**.
- Bước 6, test cần thêm để đạt 100 %:
  - 2-value: thêm 0 và 9.
  - 3-value: thêm -1, 0, 2, 7, 9.

Bài mẫu 2 (biên của miền giá trị, nhiều partition). Đặc tả tự đặt: phí ship theo khối lượng làm tròn kg (số nguyên, không âm): 0–2 kg phí 20 nghìn; 3–5 kg phí 35 nghìn; từ 6 kg phí 50 nghìn.

- Bước 1, partition: {0..2} · {3..5} · {6..}; không có partition âm vì miền giá trị bắt đầu từ 0.
- Bước 2, boundary value: 0, 2 (partition 1); 3, 5 (partition 2); 6 (partition 3, không có max) → 5 boundary value.
- Bước 3, coverage item 2-value = {0, 2, 3, 5, 6}, tổng 5 (0 không có hàng xóm phía dưới vì -1 không thuộc miền).
- Bước 4, coverage item 3-value:
  - 0: {0, 1} · 2: {1, 2, 3} · 3: {2, 3, 4} · 5: {4, 5, 6} · 6: {5, 6, 7}.
  - Gộp: {0, 1, 2, 3, 4, 5, 6, 7}, tổng 8.
- Bước 5, bộ test {1, 2, 6} cho: 2-value 2 / 5 = 40 %; 3-value 3 / 8 = 37,5 %.
- Cách đếm biên ở mép miền giá trị khớp với giải thích của đề mẫu B câu 21 (độ dài mật khẩu bắt đầu từ 0).

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Gộp EP và BVA trong cùng một bảng: mỗi partition một dòng, thêm cột min, max, hàng xóm.
> - Hỏi lại BA/PO mọi chữ "từ", "đến", "trên", "dưới", "vượt quá" trong requirement, vì đây là chỗ hay hiểu khác nhau (có bao gồm biên hay không).
> - Với số thực (tiền, cân nặng), thống nhất bước nhảy nhỏ nhất (ví dụ 0,01) trước khi chọn hàng xóm.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Lỗi off-by-one: code viết `>` thay cho `>=`, chỉ lộ ra đúng tại biên.
> - Requirement "trên 100 USD" bị dev hiểu là ≥ 100, tester hiểu là > 100; BVA buộc phải làm rõ.
> - Biên ẩn không ghi trong đặc tả (giới hạn độ dài cột database, giới hạn kiểu int) gây lỗi ở giá trị rất lớn.

**Lưu ý khi thi**

- Đếm boundary value của **mọi** partition, cả invalid partition; partition vô hạn chỉ có một biên.
- Ở 2-value, hàng xóm phải thuộc **partition kề**; ở 3-value, hai hàng xóm có thể cùng partition với biên.
- 3-value: liệt kê theo từng biên rồi **bỏ trùng** trước khi đếm; tổng số coverage item là số giá trị khác nhau.
- Partition một phần tử (ví dụ chỉ {12}): biên min và max trùng nhau, chỉ là một giá trị.
- Giá trị nằm giữa partition (ví dụ 150 trong 101–199) không phải coverage item của BVA, không làm tăng coverage BVA.
- Đọc kỹ dấu so sánh trong đề (`<`, `≤`, "inclusive", "exceeds") trước khi chia partition; sai bước này là sai cả bài.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 21, A câu A15 (câu bổ sung), B câu 21, C câu 21, D câu 21; dạng hay gặp: tính % 2-value coverage của bộ test cho sẵn, chọn bộ input đạt coverage cao nhất, hoặc tìm tập giá trị tối thiểu / cần thêm cho 3-value; từ khóa: "2-value", "3-value", "boundary value coverage", "highest level of coverage", "MINIMAL set".

**Câu 6** · K3 · FL-4.2.2

A road information system reads the air temperature as an integer in °C and displays a message:<br>
*Một hệ thống thông tin đường bộ đọc nhiệt độ không khí dạng số nguyên theo °C và hiển thị thông báo:*

- Temperature of -1 or lower: "Ice warning"<br>
  *Nhiệt độ từ -1 trở xuống: "Ice warning"*

- Temperature from 0 to 3: "Frost risk"<br>
  *Nhiệt độ từ 0 đến 3: "Frost risk"*

- Temperature from 4 to 30: no message<br>
  *Nhiệt độ từ 4 đến 30: không có thông báo*

- Temperature of 31 or higher: "Heat warning"<br>
  *Nhiệt độ từ 31 trở lên: "Heat warning"*

Which of the following sets of input temperatures achieves the HIGHEST 2-value boundary value coverage?<br>
*Bộ nhiệt độ input nào sau đây đạt 2-value boundary value coverage CAO NHẤT?*

a) -1, 0, 15, 31<br>
*-1, 0, 15, 31*

b) -2, 3, 4, 29, 32<br>
*-2, 3, 4, 29, 32*

c) -1, 3, 4, 30<br>
*-1, 3, 4, 30*

d) 0, 1, 2, 30, 31<br>
*0, 1, 2, 30, 31*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · FL-4.2.2

Ordered partitions: {..., -1} · {0..3} · {4..30} · {31, ...}.<br>
*Partition có thứ tự: {..., -1} · {0..3} · {4..30} · {31, ...}.*

Boundary values: -1 (max of the first partition), 0, 3, 4, 30, 31 (the first and last partitions are open-ended, so each has only one boundary) → 6 coverage items (syllabus 4.2.2).<br>
*Boundary value: -1 (max của partition đầu), 0, 3, 4, 30, 31 (partition đầu và cuối vô hạn nên chỉ có một biên) → 6 coverage item (syllabus 4.2.2).*

c) -1, 3, 4, 30 are all boundary values → 4 / 6 = **66.7 %**.<br>
*c) -1, 3, 4, 30 đều là boundary value → 4 / 6 = **66,7 %**.*

a) is wrong: -1, 0, 31 are boundaries, 15 is not → 3 / 6 = 50 %.<br>
*a) sai: -1, 0, 31 là biên, 15 không → 3 / 6 = 50 %.*

b) is wrong: only 3 and 4 are boundaries; -2, 29, 32 are values inside partitions → 2 / 6 = 33.3 %.<br>
*b) sai: chỉ 3, 4 là biên; -2, 29, 32 là giá trị trong partition → 2 / 6 = 33,3 %.*

d) is wrong: 0, 30, 31 are boundaries; 1 and 2 are not → 3 / 6 = 50 %, even though it has 5 values.<br>
*d) sai: 0, 30, 31 là biên; 1, 2 không → 3 / 6 = 50 %, dù có 5 giá trị.*

Tip: mark the boundary values on a number line first, then count which option touches the most; values "next to a boundary but not a boundary" (29, 32, -2) are typical distractors.<br>
*Mẹo: gạch chân các boundary value trên trục số trước, rồi đếm phương án chạm nhiều nhất; giá trị "sát biên nhưng không phải biên" (29, 32, -2) là nhiễu điển hình.*

Nguồn: CTFL v4.0.1, mục 4.2.2
</details>

**Câu 7** · K3 · FL-4.2.2

A lift controller measures the load in whole kilograms; the load cannot be negative.<br>
*Một bộ điều khiển thang máy đo tải trọng theo kilogam chẵn; tải trọng không thể âm.*

- Load from 0 to 630 kg: the lift operates normally<br>
  *Tải trọng từ 0 đến 630 kg: thang máy hoạt động bình thường*

- Load of 631 kg or more: the overload alarm sounds and the lift does not move<br>
  *Tải trọng từ 631 kg trở lên: chuông báo quá tải kêu và thang máy không di chuyển*

Which of the following is the MINIMAL set of loads that achieves 100% 3-value boundary value coverage?<br>
*Bộ tải trọng TỐI THIỂU nào sau đây đạt 100% 3-value boundary value coverage?*

a) 0, 630, 631<br>
*0, 630, 631*

b) 0, 1, 629, 630, 631, 632<br>
*0, 1, 629, 630, 631, 632*

c) -1, 0, 1, 629, 630, 631, 632<br>
*-1, 0, 1, 629, 630, 631, 632*

d) 1, 629, 630, 631, 632<br>
*1, 629, 630, 631, 632*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · FL-4.2.2

Partitions: {0..630} · {631, ...}; there is no negative partition because the domain starts at 0.<br>
*Partition: {0..630} · {631, ...}; không có partition âm vì miền giá trị bắt đầu từ 0.*

Boundary values: 0, 630, 631.<br>
*Boundary value: 0, 630, 631.*

3-value for each boundary (syllabus 4.2.2):<br>
*3-value theo từng biên (syllabus 4.2.2):*

0: {0, 1} (-1 is not in the domain);<br>
*0: {0, 1} (không có -1 trong miền giá trị);*

630: {629, 630, 631};<br>
*630: {629, 630, 631};*

631: {630, 631, 632}.<br>
*631: {630, 631, 632}.*

Merged, without duplicates: {0, 1, 629, 630, 631, 632} → 6 values.<br>
*Gộp, bỏ trùng: {0, 1, 629, 630, 631, 632} → 6 giá trị.*

a) is wrong: this is the set for 2-value BVA; 1, 629 and 632 are missing.<br>
*a) sai: đây là bộ cho 2-value, thiếu 1, 629, 632.*

c) is wrong: -1 cannot be entered (the load is not negative), and this set is not minimal.<br>
*c) sai: -1 không nhập được (tải không âm) và bộ này không tối thiểu.*

d) is wrong: the boundary 0 of the first partition is missing.<br>
*d) sai: thiếu biên 0 của partition đầu.*

Tip: at the edge of the domain there is no neighbour outside the domain; only the values that can actually be entered count (here the load starts at 0).<br>
*Mẹo: ở mép miền giá trị không có hàng xóm nằm ngoài miền; chỉ tính các giá trị nhập được thật (ở đây tải trọng bắt đầu từ 0).*

Nguồn: CTFL v4.0.1, mục 4.2.2
</details>

**Câu 8** · K3 · FL-4.2.2

A thermostat accepts a temperature setting typed as an integer in °C (any integer can be typed):<br>
*Một bộ điều nhiệt nhận giá trị cài đặt nhiệt độ được gõ vào dạng số nguyên theo °C (gõ được mọi số nguyên):*

- Settings from 10 to 30 are accepted; all other values are rejected<br>
  *Giá trị cài đặt từ 10 đến 30 được chấp nhận; mọi giá trị khác bị từ chối*

- When exactly 21 is set, an "Eco" label is displayed; other accepted values show no label<br>
  *Khi cài đúng 21, nhãn "Eco" được hiển thị; các giá trị được chấp nhận khác không có nhãn*

How many coverage items are there for 2-value boundary value analysis and for 3-value boundary value analysis, respectively?<br>
*Số coverage item cho 2-value boundary value analysis và cho 3-value boundary value analysis lần lượt là bao nhiêu?*

a) 7 and 13<br>
*7 and 13*

b) 4 and 8<br>
*4 and 8*

c) 7 and 21<br>
*7 and 21*

d) 5 and 11<br>
*5 and 11*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K3 · FL-4.2.2

Partitions: {..., 9} invalid · {10..20} · {21} · {22..30} · {31, ...} invalid.<br>
*Partition: {..., 9} invalid · {10..20} · {21} · {22..30} · {31, ...} invalid.*

Boundary values: 9, 10, 20, 21, 22, 30, 31 → **7** (partition {21} has min = max = 21, counted once).<br>
*Boundary value: 9, 10, 20, 21, 22, 30, 31 → **7** (partition {21} có min = max = 21, chỉ tính một lần).*

3-value for each boundary: 9: {8, 9, 10} · 10: {9, 10, 11} · 20: {19, 20, 21} · 21: {20, 21, 22} · 22: {21, 22, 23} · 30: {29, 30, 31} · 31: {30, 31, 32}.<br>
*3-value theo từng biên: 9: {8, 9, 10} · 10: {9, 10, 11} · 20: {19, 20, 21} · 21: {20, 21, 22} · 22: {21, 22, 23} · 30: {29, 30, 31} · 31: {30, 31, 32}.*

Merged, without duplicates: {8, 9, 10, 11, 19, 20, 21, 22, 23, 29, 30, 31, 32} → **13**.<br>
*Gộp, bỏ trùng: {8, 9, 10, 11, 19, 20, 21, 22, 23, 29, 30, 31, 32} → **13**.*

b) is wrong: it ignores partition {21} and treats 10–30 as one partition (boundaries 9, 10, 30, 31; 3-value {8, 9, 10, 11, 29, 30, 31, 32}); 21 is handled differently (shows "Eco"), so it is a separate partition.<br>
*b) sai: bỏ qua partition {21}, coi 10–30 là một partition (biên 9, 10, 30, 31; 3-value {8, 9, 10, 11, 29, 30, 31, 32}); 21 được xử lý khác (hiện "Eco") nên là partition riêng.*

c) is wrong: 21 = 7 × 3 forgets to remove duplicates between adjacent boundaries.<br>
*c) sai: 21 = 7 × 3 là quên bỏ trùng giữa các biên kề nhau.*

d) is wrong: it drops the two invalid partitions and so loses the boundaries 9 and 31 (5 boundaries, 11 values for 3-value); the syllabus counts the boundaries of all partitions.<br>
*d) sai: bỏ hai invalid partition, nên mất biên 9 và 31 (5 biên, 11 giá trị 3-value); syllabus đếm biên của mọi partition.*

Tip: watch for one-element partitions; draw a number line, mark each value, then count the marks.<br>
*Mẹo: chú ý partition chỉ có một phần tử; vẽ trục số rồi đánh dấu từng giá trị, đếm số dấu.*

Nguồn: CTFL v4.0.1, mục 4.2.2
</details>

### FL-4.2.3 (K3) Use decision table testing to derive test cases — Áp dụng bảng quyết định

**Tóm tắt 30 giây**

- Mỗi **cột** là một rule (tổ hợp điều kiện + hành động); coverage item là cột **khả thi**.
- n điều kiện Boolean → bảng đầy đủ 2ⁿ cột; bỏ cột không khả thi, thu gọn bằng "–".
- Bảng giúp tìm **gap** (tổ hợp không khớp cột nào) và **contradiction** (khớp nhiều cột khác hành động).

**Bố cục bảng quyết định** (theo mô tả của syllabus 4.2.3; tên ô là minh họa)

| | Rule 1 | Rule 2 | … | Rule n |
|---|---|---|---|---|
| Điều kiện C1 | T | F | … | – |
| Điều kiện C2 | T | T | … | F |
| Hành động A1 | X | | … | |
| Hành động A2 | | X | … | X |

- Nửa trên: điều kiện (T, F, "–" không ảnh hưởng, N/A không khả thi); nửa dưới: hành động (X là xảy ra, trống là không).
- Đọc theo **cột dọc**: một cột = một tổ hợp điều kiện = một coverage item = ít nhất một test case.

```mermaid
flowchart LR
    A["Liệt kê điều kiện và hành động"] --> B["Bảng đầy đủ: mọi tổ hợp điều kiện"]
    B --> C["Bỏ cột không khả thi"]
    C --> D["Thu gọn: gộp cột, điều kiện không ảnh hưởng ghi –"]
    D --> E["Mỗi cột khả thi là một coverage item"]
    E --> F["Một test case cho mỗi cột"]
```

**Lý thuyết** (theo syllabus mục 4.2.3)

- Dùng để test requirement mô tả **tổ hợp điều kiện** dẫn tới các kết quả khác nhau (business rule phức tạp).
- Hàng của bảng: các điều kiện (conditions) và hành động (actions) của hệ thống; mỗi **cột** là một decision rule: một tổ hợp điều kiện duy nhất cùng hành động tương ứng.
- Limited-entry: mọi điều kiện, hành động là Boolean; extended-entry: điều kiện / hành động nhận nhiều giá trị (khoảng số, partition, giá trị rời rạc).
- Ký hiệu điều kiện: "T" thỏa · "F" không thỏa · "–" không ảnh hưởng kết quả · "N/A" không khả thi cho rule đó.
- Ký hiệu hành động: "X" xảy ra · để trống là không xảy ra.
- Bảng đầy đủ có đủ cột cho mọi tổ hợp; có thể **đơn giản hóa** bằng cách xóa cột không khả thi, và **thu gọn** bằng cách gộp các cột mà một số điều kiện không ảnh hưởng kết quả (thuật toán thu gọn nằm ngoài syllabus).
- **Coverage item** = các cột chứa tổ hợp điều kiện **khả thi**.
- **Coverage decision table** = số cột đã chạy / tổng số cột khả thi × 100 %.
- Điểm mạnh: tìm được mọi tổ hợp, kể cả tổ hợp dễ bị bỏ sót; giúp phát hiện **lỗ hổng (gap) hoặc mâu thuẫn (contradiction)** trong requirement.
- Điểm yếu: số rule tăng theo hàm mũ khi thêm điều kiện; giảm bằng bảng thu gọn hoặc cách tiếp cận dựa trên rủi ro.

**Giải thích và ví dụ**

Bài mẫu. Đặc tả tự đặt, vé tàu:

- Trẻ dưới 6 tuổi miễn vé.
- Người từ 60 tuổi giảm 50 %.
- Người từ 6 đến 59 tuổi có thẻ sinh viên giảm 25 %.
- Còn lại trả giá thường.

Bước 1, xác định điều kiện và hành động:

- C1: Tuổi < 6? · C2: Tuổi ≥ 60? · C3: Có thẻ sinh viên?
- A1: Miễn vé · A2: Giảm 50 % · A3: Giảm 25 % · A4: Giá thường.

Bước 2, bảng đầy đủ: 3 điều kiện Boolean → 2³ = 8 cột.

| | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
|---|---|---|---|---|---|---|---|---|
| C1: Tuổi < 6 | T | T | T | T | F | F | F | F |
| C2: Tuổi ≥ 60 | T | T | F | F | T | T | F | F |
| C3: Thẻ sinh viên | T | F | T | F | T | F | T | F |
| A1: Miễn vé | N/A | N/A | X | X | | | | |
| A2: Giảm 50 % | N/A | N/A | | | X | X | | |
| A3: Giảm 25 % | N/A | N/A | | | | | X | |
| A4: Giá thường | N/A | N/A | | | | | | X |

Bước 3, loại cột không khả thi: R1, R2 cần tuổi vừa < 6 vừa ≥ 60, không thể xảy ra → còn 6 cột khả thi (R3–R8).

Bước 4, thu gọn: R3 và R4 cùng hành động, C3 không ảnh hưởng → gộp thành một cột với C3 = "–"; tương tự R5 và R6.

| | M1 | M2 | M3 | M4 |
|---|---|---|---|---|
| C1: Tuổi < 6 | T | F | F | F |
| C2: Tuổi ≥ 60 | – | T | F | F |
| C3: Thẻ sinh viên | – | – | T | F |
| Hành động | Miễn vé | Giảm 50 % | Giảm 25 % | Giá thường |

- Ở M1, C2 ghi "–" vì khi tuổi < 6 thì C2 luôn F; có tài liệu ghi N/A cho trường hợp này, cả hai đều không tạo cột mới.

Bước 5, mỗi cột một test case (bảng thu gọn có 4 coverage item):

| Test case | Dữ liệu | Cột | Kết quả mong đợi |
|---|---|---|---|
| TC1 | 4 tuổi, không thẻ | M1 | Miễn vé |
| TC2 | 65 tuổi, không thẻ | M2 | Giảm 50 % |
| TC3 | 20 tuổi, có thẻ | M3 | Giảm 25 % |
| TC4 | 30 tuổi, không thẻ | M4 | Giá thường |

Bước 6, tính coverage:

- Bộ test chỉ gồm TC1, TC3, TC4 và thêm một test "35 tuổi, không thẻ" (cũng rơi vào M4): chạm M1, M3, M4 → 3 / 4 = **75 %**; test thứ tư trùng cột nên không tăng coverage.
- Nếu đề tính trên bảng đầy đủ đã bỏ cột không khả thi (6 cột R3–R8): TC1 → R4, TC3 → R7, TC4 → R8 → 3 / 6 = **50 %**.
- Luôn tính trên đúng bảng đề cho; mẫu số là số cột khả thi của bảng đó.

Bước 7, dùng bảng để tìm lỗi requirement:

- **Mâu thuẫn**: một tổ hợp điều kiện khớp với hai cột có hành động khác nhau. Ví dụ nếu bảng có thêm cột "C3 = T → Giảm 25 %" mà không ràng buộc tuổi, thì 65 tuổi có thẻ khớp cả cột này và M2 với hai hành động khác nhau.
- **Thiếu (omission)**: một tổ hợp khả thi không khớp cột nào, nghĩa là requirement không nói hệ thống làm gì.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Dựng decision table bằng spreadsheet khi requirement có từ 3 điều kiện trở lên, rồi gửi BA xác nhận; thường lộ ra vài tổ hợp BA chưa nghĩ tới.
> - Khi số điều kiện lớn, dùng bảng thu gọn cho bộ test chính và chọn thêm các cột rủi ro cao từ bảng đầy đủ.
> - Trong automation, mỗi cột thành một dòng dữ liệu của test tham số hóa.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Requirement viết dạng đoạn văn nhiều "nếu… thì…", dev cài theo thứ tự if-else nên một tổ hợp rơi vào nhánh sai.
> - Quên tổ hợp "không thỏa điều kiện nào" (cột toàn F), hệ thống không có hành động mặc định.

**Lưu ý khi thi**

- Coverage item là **cột khả thi**, không phải số test case; hai test rơi vào cùng cột chỉ tính một.
- Cột không khả thi (N/A) không nằm trong mẫu số.
- Bảng có n điều kiện Boolean thì bảng đầy đủ có 2ⁿ cột; đây là lý do số rule tăng theo hàm mũ.
- Extended-entry: trước khi xếp test vào cột, xác định giá trị thuộc khoảng nào (ví dụ 66 tuổi thuộc "> 65").
- Mâu thuẫn = một tổ hợp khớp nhiều cột với hành động khác nhau; tổ hợp không khớp cột nào là thiếu, không phải mâu thuẫn.
- "–" là điều kiện không ảnh hưởng kết quả; "N/A" là không khả thi; không đổi nghĩa hai ký hiệu này.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 22, B câu 22, C câu 22, D câu 22; dạng hay gặp: tính % coverage của các test cho sẵn trên bảng (thường extended-entry, có test trùng cột), tìm rule mâu thuẫn hoặc mô tả tình huống không thể xảy ra, chọn test làm tăng coverage; từ khóa: "decision table coverage", "contradiction", "impossible situation", "increase the coverage", "feasible".

**Câu 9** · K3 · FL-4.2.3

An online shop uses the following decision table to grant benefits:<br>
*Một cửa hàng trực tuyến dùng decision table sau để cấp ưu đãi:*

| | R1 | R2 | R3 | R4 | R5 |
|---|---|---|---|---|---|
| C1: Loyalty member? | T | T | T | F | F |
| C2: Order value ≥ 100 EUR? | T | T | F | T | F |
| C3: Valid coupon code? | T | F | – | – | – |
| A1: 15% discount | X | | | | |
| A2: 10% discount | | X | | | |
| A3: 5% discount | | | X | | |
| A4: Free shipping | | | | X | |
| A5: No benefit | | | | | X |

The following test cases were executed:<br>
*Các test case sau đã được thực thi:*

| Test case | Loyalty member | Order value | Coupon code |
|---|---|---|---|
| TC1 | Yes | 150 EUR | Valid |
| TC2 | Yes | 80 EUR | Valid |
| TC3 | No | 120 EUR | None |
| TC4 | Yes | 99 EUR | None |
| TC5 | No | 100 EUR | Valid |

What decision table coverage do these test cases achieve?<br>
*Các test case này đạt decision table coverage bao nhiêu?*

a) 20%<br>
*20%*

b) 60%<br>
*60%*

c) 80%<br>
*80%*

d) 100%<br>
*100%*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · FL-4.2.3

Place each test in a column (syllabus 4.2.3):<br>
*Xếp từng test vào cột (syllabus 4.2.3):*

TC1: T, T, T → R1.<br>
*TC1: T, T, T → R1.*

TC2: T, F (80 < 100), the coupon has no effect → R3.<br>
*TC2: T, F (80 < 100), coupon không ảnh hưởng → R3.*

TC3: F, T → R4.<br>
*TC3: F, T → R4.*

TC4: T, F (99 < 100) → R3 (same as TC2).<br>
*TC4: T, F (99 < 100) → R3 (trùng TC2).*

TC5: F, T (100 ≥ 100), the coupon has no effect → R4 (same as TC3).<br>
*TC5: F, T (100 ≥ 100), coupon không ảnh hưởng → R4 (trùng TC3).*

Columns covered: R1, R3, R4 → 3 / 5 = **60 %**; R2 and R5 are missing.<br>
*Cột đã chạm: R1, R3, R4 → 3 / 5 = **60 %**; thiếu R2 và R5.*

a) is wrong: 1 / 5 treats "–" as "cannot match", so only TC1 goes to R1; in fact "–" means the condition is irrelevant, so any value matches.<br>
*a) sai: 1 / 5 là coi "–" như "không khớp được", nên chỉ TC1 vào R1; thật ra "–" nghĩa là điều kiện đó không ảnh hưởng, giá trị nào cũng khớp.*

c) is wrong: 4 / 5 is the result of reading 100 EUR as "< 100" and placing TC5 in R5; the condition is "≥ 100".<br>
*c) sai: 4 / 5 là kết quả khi đọc 100 EUR thành "< 100" và xếp TC5 vào R5; điều kiện là "≥ 100".*

d) is wrong: 5 tests over 5 columns; it counts tests instead of columns.<br>
*d) sai: 5 test trên 5 cột; đếm test thay vì đếm cột.*

Tip: write the T/F values of each test next to the table first, paying attention to values exactly on the boundary (99, 100) and to the "–" cells.<br>
*Mẹo: viết T/F của từng test cạnh bảng trước, chú ý giá trị nằm đúng biên (99, 100) và các ô "–".*

Nguồn: CTFL v4.0.1, mục 4.2.3
</details>

**Câu 10** · K3 · FL-4.2.3

An insurance company specifies the car insurance premium with the following decision table:<br>
*Một công ty bảo hiểm đặc tả phí bảo hiểm xe ô tô bằng decision table sau:*

| | R1 | R2 | R3 | R4 |
|---|---|---|---|---|
| C1: Driver younger than 25? | T | T | F | F |
| C2: Accident in the last 3 years? | T | F | – | T |
| A1: Premium | +50% | +20% | Standard | +30% |

Which of the following test cases shows that this decision table contains a contradiction?<br>
*Test case nào sau đây cho thấy decision table này có mâu thuẫn (contradiction)?*

a) A 22-year-old driver who had an accident 2 years ago<br>
*Một tài xế 22 tuổi từng gặp tai nạn 2 năm trước*

b) A 40-year-old driver who never had an accident<br>
*Một tài xế 40 tuổi chưa từng gặp tai nạn*

c) A 35-year-old driver who had an accident 1 year ago<br>
*Một tài xế 35 tuổi từng gặp tai nạn 1 năm trước*

d) A 25-year-old driver who had no accident in the last 5 years<br>
*Một tài xế 25 tuổi không gặp tai nạn nào trong 5 năm qua*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · FL-4.2.3

A contradiction = one combination of conditions matches several columns with different actions (syllabus 4.2.3: decision tables help find contradictions).<br>
*Mâu thuẫn = một tổ hợp điều kiện khớp nhiều cột với hành động khác nhau (syllabus 4.2.3: bảng giúp tìm contradiction).*

c) 35 years old → C1 = F; an accident 1 year ago → C2 = T. The combination (F, T) matches R3 (C2 = "–") with the Standard premium **and** R4 with +30 % → a contradiction.<br>
*c) 35 tuổi → C1 = F; có tai nạn 1 năm trước → C2 = T. Tổ hợp (F, T) khớp R3 (C2 = "–") với phí Standard **và** R4 với phí +30 % → mâu thuẫn.*

a) is wrong: (T, T) matches only R1.<br>
*a) sai: (T, T) chỉ khớp R1.*

b) is wrong: (F, F) matches only R3.<br>
*b) sai: (F, F) chỉ khớp R3.*

d) is wrong: 25 is not "younger than 25", so C1 = F; no accident in 3 years, so C2 = F → it matches only R3. This option tests the age boundary but does not reveal the contradiction.<br>
*d) sai: 25 tuổi không "younger than 25" nên C1 = F; không có tai nạn trong 3 năm nên C2 = F → chỉ khớp R3. Phương án này thử biên tuổi, nhưng không lộ mâu thuẫn.*

Tip: find a column with "–", replace "–" with each T/F value, and check whether that combination duplicates another column with a different action.<br>
*Mẹo: tìm cột có "–", thay "–" bằng từng giá trị T/F rồi xem tổ hợp đó có trùng với cột nào khác có hành động khác không.*

Nguồn: CTFL v4.0.1, mục 4.2.3
</details>

**Câu 11** · K3 · FL-4.2.3

A car park system determines the parking fee using three conditions:<br>
*Một hệ thống bãi đỗ xe xác định phí đỗ xe dựa trên ba điều kiện:*

- Vehicle type: Car, Motorbike or Truck<br>
  *Loại xe: Car, Motorbike hoặc Truck*

- Parked for 2 hours or less? (T/F)<br>
  *Đỗ từ 2 giờ trở xuống? (T/F)*

- Holds a resident card? (T/F)<br>
  *Có thẻ cư dân? (T/F)*

Resident cards are never issued for trucks. A full decision table is created and then the columns containing infeasible combinations of conditions are removed.<br>
*Thẻ cư dân không bao giờ được cấp cho xe tải (Truck). Một decision table đầy đủ được lập, sau đó các cột chứa tổ hợp điều kiện không khả thi (infeasible) bị loại bỏ.*

How many coverage items does the resulting decision table have?<br>
*Decision table thu được có bao nhiêu coverage item?*

a) 6<br>
*6*

b) 8<br>
*8*

c) 10<br>
*10*

d) 12<br>
*12*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · FL-4.2.3

This is an extended-entry table: the condition "vehicle type" has 3 values, the other two conditions are Boolean.<br>
*Đây là bảng extended-entry: điều kiện "loại xe" có 3 giá trị, hai điều kiện còn lại Boolean.*

Full table: 3 × 2 × 2 = 12 columns.<br>
*Bảng đầy đủ: 3 × 2 × 2 = 12 cột.*

Infeasible columns: Truck + resident card, with the 2 values of the time condition → 2 columns.<br>
*Cột không khả thi: Truck + có thẻ cư dân, với 2 giá trị của điều kiện thời gian → 2 cột.*

Coverage items = feasible columns = 12 − 2 = **10** (syllabus 4.2.3).<br>
*Coverage item = cột khả thi = 12 − 2 = **10** (syllabus 4.2.3).*

a) is wrong: 6 removes all 6 columns with a resident card; only the Truck + card combination is infeasible.<br>
*a) sai: 6 là bỏ toàn bộ 6 cột có thẻ cư dân; chỉ tổ hợp Truck + có thẻ mới không khả thi.*

b) is wrong: 8 = 2³ treats "vehicle type" as a Boolean condition; or it removes all 4 Truck columns, while Truck without a card is still feasible.<br>
*b) sai: 8 = 2³ là coi "loại xe" như điều kiện Boolean; hoặc là bỏ cả 4 cột Truck, trong khi Truck không có thẻ vẫn khả thi.*

d) is wrong: 12 is the full table before removing infeasible columns; N/A columns are not in the denominator.<br>
*d) sai: 12 là bảng đầy đủ, chưa bỏ cột không khả thi; cột N/A không nằm trong mẫu số.*

Tip: for extended entry, the number of columns of the full table = the product of the number of values of each condition, not 2ⁿ.<br>
*Mẹo: với extended-entry, số cột bảng đầy đủ = tích số giá trị của từng điều kiện, không phải 2ⁿ.*

Nguồn: CTFL v4.0.1, mục 4.2.3
</details>

### FL-4.2.4 (K3) Use state transition testing to derive test cases — Áp dụng kiểm thử chuyển trạng thái

**Tóm tắt 30 giây**

- Nhãn transition: `event [guard condition] / action`; ô trống trong state table là **invalid transition**.
- Ba tiêu chí, từ yếu tới mạnh: all states → valid transitions (0-switch) → all transitions.
- Số test tối thiểu: đếm các transition **không thể nằm chung một test** (thường là transition đi vào trạng thái kết thúc).

**Lý thuyết** (theo syllabus mục 4.2.4)

- State diagram mô hình hóa hành vi bằng các trạng thái và các transition hợp lệ; transition được kích hoạt bởi **event**, có thể kèm **guard condition**, có thể sinh **action**; transition coi như tức thời.
- Cú pháp nhãn transition: `event [guard condition] / action`; guard và action có thể bỏ khi không có hoặc không liên quan.
- State table tương đương state diagram: hàng là trạng thái, cột là event (kèm guard nếu có), ô chứa trạng thái đích và action; **ô trống là invalid transition**, điều mà sơ đồ không thể hiện rõ.
- Một test case thường là **chuỗi event**, tạo ra chuỗi thay đổi trạng thái; một test case thường phủ nhiều transition.
- Ba tiêu chí coverage trong syllabus:
  - **All states coverage**: coverage item là trạng thái; coverage = số trạng thái đã đi qua / tổng số trạng thái × 100 %.
  - **Valid transitions coverage** (0-switch coverage): coverage item là từng transition hợp lệ; coverage = số transition hợp lệ đã chạy / tổng số transition hợp lệ × 100 %.
  - **All transitions coverage**: coverage item là mọi transition trong state table (hợp lệ và không hợp lệ); coverage = số transition hợp lệ đã chạy và không hợp lệ đã thử / tổng số transition hợp lệ và không hợp lệ × 100 %.
- Mỗi test case chỉ nên thử **một** invalid transition để tránh **defect masking**.
- Quan hệ mạnh yếu:
  - All states yếu hơn valid transitions vì thường đạt được mà không cần chạy hết transition.
  - Đạt 100 % valid transitions ⇒ đạt 100 % all states.
  - Đạt 100 % all transitions ⇒ đạt 100 % cả hai tiêu chí kia; nên là yêu cầu tối thiểu cho phần mềm mission-critical, safety-critical.
- Valid transitions coverage là tiêu chí dùng phổ biến nhất.

**Giải thích và ví dụ**

Bài mẫu. Đặc tả tự đặt, vòng đời đơn hàng, mọi test bắt đầu ở trạng thái Mới:

| # | Từ trạng thái | Nhãn transition | Tới trạng thái |
|---|---|---|---|
| T1 | Mới | thanhToan / gửi email xác nhận | Đã thanh toán |
| T2 | Mới | huy | Đã hủy |
| T3 | Đã thanh toán | huy / hoàn tiền | Đã hủy |
| T4 | Đã thanh toán | giaoHang | Đang giao |
| T5 | Đang giao | nhanHang | Hoàn tất |
| T6 | Đang giao | giaoThatBai [lần giao thứ 3] / hoàn tiền | Đã hủy |

State diagram của bảng trên:

```mermaid
stateDiagram-v2
    state "Mới" as Moi
    state "Đã thanh toán" as DaThanhToan
    state "Đang giao" as DangGiao
    state "Hoàn tất" as HoanTat
    state "Đã hủy" as DaHuy
    [*] --> Moi
    Moi --> DaThanhToan : T1 thanhToan / gửi email xác nhận
    Moi --> DaHuy : T2 huy
    DaThanhToan --> DaHuy : T3 huy / hoàn tiền
    DaThanhToan --> DangGiao : T4 giaoHang
    DangGiao --> HoanTat : T5 nhanHang
    DangGiao --> DaHuy : T6 giaoThatBai [lần giao thứ 3] / hoàn tiền
    HoanTat --> [*]
    DaHuy --> [*]
```

- Hoàn tất và Đã hủy là hai trạng thái kết thúc (không có transition đi ra); đây là chìa khóa để tìm số test tối thiểu ở bước 3 và bước 4.

Bước 1, đếm coverage item:

- Trạng thái: Mới, Đã thanh toán, Đang giao, Hoàn tất, Đã hủy → **5**.
- Transition hợp lệ: T1–T6 → **6**.
- State table: 5 trạng thái × 5 event (thanhToan, huy, giaoHang, nhanHang, giaoThatBai) = 25 ô; 6 ô hợp lệ, **19 ô trống** là invalid transition → all transitions có **25** coverage item.

Bước 2, state table (ô trống = invalid):

| Trạng thái | thanhToan | huy | giaoHang | nhanHang | giaoThatBai |
|---|---|---|---|---|---|
| Mới | Đã thanh toán | Đã hủy | | | |
| Đã thanh toán | | Đã hủy | Đang giao | | |
| Đang giao | | | | Hoàn tất | Đã hủy [lần 3] |
| Hoàn tất | | | | | |
| Đã hủy | | | | | |

Bước 3, all states coverage, số test tối thiểu:

- Có hai trạng thái kết thúc (Hoàn tất, Đã hủy) không có transition đi ra, nên một test không thể qua cả hai → cần ít nhất 2 test.
- TC-A: thanhToan, giaoHang, nhanHang (Mới → Đã thanh toán → Đang giao → Hoàn tất).
- TC-B: huy (Mới → Đã hủy).
- All states: 5 / 5 = **100 %**; valid transitions của cùng bộ test: T1, T4, T5, T2 = 4 / 6 = **66,7 %**. Đây là minh họa "all states yếu hơn valid transitions".

Bước 4, valid transitions coverage, số test tối thiểu:

- Các transition đi vào trạng thái kết thúc: T2, T3, T5, T6 (4 transition); mỗi test chỉ kết thúc ở một trạng thái cuối nên chỉ chứa được một trong bốn transition này → cần ít nhất **4 test**.
- TC1: thanhToan, giaoHang, nhanHang → T1, T4, T5.
- TC2: huy → T2.
- TC3: thanhToan, huy → T1, T3.
- TC4: thanhToan, giaoHang, giaoThatBai (lần 3) → T1, T4, T6.
- Valid transitions: 6 / 6 = **100 %**, kéo theo all states 100 %.

Bước 5, all transitions coverage:

- Ngoài TC1–TC4, cần thử 19 invalid transition, mỗi test thử **một** cái, ví dụ: TC5 ở trạng thái Mới gửi event nhanHang, mong đợi hệ thống từ chối và vẫn ở Mới.
- Nếu chỉ chạy TC1–TC5: (6 hợp lệ + 1 không hợp lệ) / 25 = 7 / 25 = **28 %**.

Bước 6, kiểm tra một chuỗi event có khả thi không (dạng đề mẫu B, D câu 23):

- Chuỗi "huy, thanhToan": sau huy đã ở Đã hủy, không có transition thanhToan đi ra → chuỗi không khả thi như một test case hợp lệ.
- Chuỗi "thanhToan, giaoHang, giaoThatBai" khi chưa đến lần giao thứ 3: guard sai, transition T6 không xảy ra.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Vẽ state diagram cho mọi đối tượng có "trạng thái" trong nghiệp vụ (đơn hàng, ticket, tài khoản, thanh toán) và review cùng dev; thường phát hiện transition dev cho phép nhưng nghiệp vụ không cho.
> - Test invalid transition ở tầng API dễ hơn UI, vì UI thường ẩn nút; gọi API trực tiếp mới lộ lỗi cho phép chuyển trạng thái sai.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Đơn hàng đã hủy vẫn bấm "thanh toán" được qua API vì backend không kiểm tra trạng thái hiện tại.
> - Bấm nút hai lần liên tiếp (double submit) tạo hai transition, ví dụ trừ tiền hai lần.

**Lưu ý khi thi**

- Đếm transition theo **cạnh**, không theo tên event: cùng event từ hai trạng thái khác nhau là hai transition khác nhau (giải thích đề mẫu D câu 23).
- Đi lại cùng một transition không tăng coverage.
- Tìm số test tối thiểu: đếm các transition **không thể nằm chung một test** (thường là các transition vào trạng thái kết thúc, hoặc các nhánh loại trừ nhau); đó là cận dưới.
- Chuỗi có event sau trạng thái kết thúc, hoặc vi phạm guard, là chuỗi không khả thi.
- Valid transitions còn gọi 0-switch coverage.
- All transitions dựa trên **state table** (có ô trống), valid transitions dựa trên sơ đồ hoặc các ô có giá trị.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 23, B câu 23, C câu 23, D câu 23; dạng hay gặp: cho sơ đồ hoặc state table, hỏi số test tối thiểu để đạt 100 % valid transitions coverage, hoặc chọn chuỗi event đạt valid transitions coverage cao nhất (có phương án vi phạm guard, gửi event sau trạng thái kết thúc); từ khóa: "valid transitions coverage", "0-switch", "MINIMUM number of test cases", "highest coverage", "sequence of events".

**Câu 12** · K3 · FL-4.2.4

A document management system is modeled by the following state transition diagram. Every test case starts in the Draft state, and a test case ends when a final state is reached.<br>
*Một hệ thống quản lý tài liệu được mô hình hóa bằng state transition diagram sau. Mọi test case bắt đầu ở trạng thái Draft, và một test case kết thúc khi tới một trạng thái kết thúc.*

```mermaid
stateDiagram-v2
    state "In review" as InReview
    [*] --> Draft
    Draft --> InReview : submit
    InReview --> Draft : requestChanges
    InReview --> Approved : approve
    InReview --> Rejected : reject
    Approved --> Draft : withdraw
    Approved --> Published : publish
    Rejected --> [*]
    Published --> [*]
```

What is the MINIMUM number of test cases needed to achieve 100% valid transitions coverage?<br>
*Số test case TỐI THIỂU cần để đạt 100% valid transitions coverage là bao nhiêu?*

a) 1<br>
*1*

b) 2<br>
*2*

c) 3<br>
*3*

d) 6<br>
*6*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · FL-4.2.4

There are 6 valid transitions: submit, requestChanges, approve, reject, withdraw, publish (syllabus 4.2.4; the coverage items are valid transitions).<br>
*Có 6 transition hợp lệ: submit, requestChanges, approve, reject, withdraw, publish (syllabus 4.2.4, coverage item là transition hợp lệ).*

Rejected and Published are final states; each test ends in only one of them → reject and publish cannot be in the same test → at least 2 tests are needed.<br>
*Rejected và Published là trạng thái kết thúc; mỗi test chỉ kết thúc ở một trong hai → reject và publish không thể nằm chung một test → cần ít nhất 2 test.*

Two tests are enough, because requestChanges and withdraw return to Draft, so many transitions can be grouped into one test:<br>
*Hai test là đủ, vì requestChanges và withdraw quay về Draft nên gom được nhiều transition vào một test:*

TC1: submit, requestChanges, submit, approve, withdraw, submit, approve, publish → submit, requestChanges, approve, withdraw, publish.<br>
*TC1: submit, requestChanges, submit, approve, withdraw, submit, approve, publish → submit, requestChanges, approve, withdraw, publish.*

TC2: submit, reject → reject.<br>
*TC2: submit, reject → reject.*

a) is wrong: one test cannot enter both Rejected and Published.<br>
*a) sai: một test không thể đi vào cả Rejected và Published.*

c) is wrong: the loops back to Draft do not need separate tests; they fit into TC1.<br>
*c) sai: các vòng lặp về Draft không cần test riêng; chúng nằm được trong TC1.*

d) is wrong: 6 is the number of valid transitions, not the number of tests; one test can cover several transitions.<br>
*d) sai: 6 là số transition hợp lệ, không phải số test; một test phủ được nhiều transition.*

Tip: count the final states first (lower bound), then check whether the loops let you group the rest into few tests.<br>
*Mẹo: đếm trạng thái kết thúc trước (cận dưới), rồi kiểm tra các vòng lặp có cho phép gom phần còn lại vào ít test không.*

Nguồn: CTFL v4.0.1, mục 4.2.4
</details>

**Câu 13** · K3 · FL-4.2.4

A smart door lock is modeled by the following state transition diagram. N is the number of consecutive wrong codes; initially the lock is Locked and N = 0.<br>
*Một khóa cửa thông minh được mô hình hóa bằng state transition diagram sau. N là số lần nhập sai mã liên tiếp; ban đầu khóa ở trạng thái Locked và N = 0.*

```mermaid
stateDiagram-v2
    [*] --> Locked
    Locked --> Unlocked : correctCode / N = 0
    Locked --> Locked : wrongCode [N ≤ 1] / N = N + 1
    Locked --> Blocked : wrongCode [N = 2] / siren
    Unlocked --> Locked : lock
    Blocked --> Locked : adminReset / N = 0
```

Which of the following test cases, given as sequences of events, achieves the HIGHEST valid transitions coverage?<br>
*Test case nào sau đây, cho dưới dạng chuỗi event, đạt valid transitions coverage CAO NHẤT?*

a) wrongCode, wrongCode, wrongCode, adminReset, correctCode<br>
*wrongCode, wrongCode, wrongCode, adminReset, correctCode*

b) wrongCode, correctCode, lock, wrongCode, wrongCode, adminReset<br>
*wrongCode, correctCode, lock, wrongCode, wrongCode, adminReset*

c) correctCode, lock, wrongCode, wrongCode, wrongCode, adminReset<br>
*correctCode, lock, wrongCode, wrongCode, wrongCode, adminReset*

d) wrongCode, wrongCode, correctCode, lock, wrongCode, adminReset<br>
*wrongCode, wrongCode, correctCode, lock, wrongCode, adminReset*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · FL-4.2.4

5 valid transitions: T1 correctCode (Locked → Unlocked), T2 wrongCode [N ≤ 1] (Locked → Locked), T3 wrongCode [N = 2] (Locked → Blocked), T4 lock, T5 adminReset.<br>
*5 transition hợp lệ: T1 correctCode (Locked → Unlocked), T2 wrongCode [N ≤ 1] (Locked → Locked), T3 wrongCode [N = 2] (Locked → Blocked), T4 lock, T5 adminReset.*

c) correctCode (T1, N = 0) → lock (T4) → wrongCode (T2, N = 1) → wrongCode (T2, N = 2) → wrongCode (T3, Blocked) → adminReset (T5) → 5 / 5 = **100 %**.<br>
*c) correctCode (T1, N = 0) → lock (T4) → wrongCode (T2, N = 1) → wrongCode (T2, N = 2) → wrongCode (T3, Blocked) → adminReset (T5) → 5 / 5 = **100 %**.*

a) is wrong: T2, T2, T3, T5, T1 → 4 / 5 = 80 %, lock is missing.<br>
*a) sai: T2, T2, T3, T5, T1 → 4 / 5 = 80 %, thiếu lock.*

b) is wrong: correctCode resets N = 0, so after lock there are only 2 consecutive wrong codes (N = 2) and the lock stays Locked; adminReset from Locked is not a valid transition → the sequence is infeasible, and the part that can run covers only T2, T1, T4.<br>
*b) sai: correctCode đặt lại N = 0, nên sau lock chỉ có 2 lần sai liên tiếp (N = 2), khóa vẫn ở Locked; adminReset từ Locked không phải transition hợp lệ → chuỗi không khả thi, phần chạy được chỉ phủ T2, T1, T4.*

d) is wrong: correctCode also resets N; the last wrongCode only makes N = 1, and adminReset from Locked is not valid → the sequence is infeasible.<br>
*d) sai: correctCode cũng đặt lại N; lần wrongCode cuối chỉ làm N = 1, adminReset từ Locked không hợp lệ → chuỗi không khả thi.*

Tip: track the guard variable (N) after **every** event; the trap in this type is counting the total number of wrong codes instead of the consecutive ones.<br>
*Mẹo: theo dõi biến guard (N) sau **từng** event; bẫy của dạng này là đếm tổng số lần sai thay vì số lần sai liên tiếp.*

Nguồn: CTFL v4.0.1, mục 4.2.4
</details>

**Câu 14** · K3 · FL-4.2.4

A media player is described by the following state table (an empty cell means an invalid transition). Every test case starts in the Stopped state.<br>
*Một trình phát media được mô tả bằng state table sau (ô trống nghĩa là invalid transition). Mọi test case bắt đầu ở trạng thái Stopped.*

| State | play | pause | stop |
|---|---|---|---|
| Stopped | Playing | | |
| Playing | | Paused | Stopped |
| Paused | Playing | | Stopped |

The following test cases were executed:<br>
*Các test case sau đã được thực thi:*

- TC1: play, pause, play, stop<br>
  *TC1: play, pause, play, stop*

- TC2: play, play (the second event is expected to be rejected)<br>
  *TC2: play, play (event thứ hai được mong đợi là bị từ chối)*

- TC3: pause (expected to be rejected)<br>
  *TC3: pause (được mong đợi là bị từ chối)*

What all transitions coverage do these test cases achieve?<br>
*Các test case này đạt all transitions coverage bao nhiêu?*

a) 44%<br>
*44%*

b) 67%<br>
*67%*

c) 80%<br>
*80%*

d) 100%<br>
*100%*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · FL-4.2.4

The state table has 3 × 3 = 9 cells: 5 valid transitions, 4 invalid transitions (Stopped–pause, Stopped–stop, Playing–play, Paused–pause).<br>
*State table có 3 × 3 = 9 ô: 5 transition hợp lệ, 4 invalid transition (Stopped–pause, Stopped–stop, Playing–play, Paused–pause).*

TC1: Stopped → Playing → Paused → Playing → Stopped → covers 4 valid transitions (Stopped–play, Playing–pause, Paused–play, Playing–stop); Paused–stop is missing.<br>
*TC1: Stopped → Playing → Paused → Playing → Stopped → phủ 4 transition hợp lệ (Stopped–play, Playing–pause, Paused–play, Playing–stop); thiếu Paused–stop.*

TC2: Stopped–play (already covered) and tries the invalid Playing–play.<br>
*TC2: Stopped–play (đã có) và thử invalid Playing–play.*

TC3: tries the invalid Stopped–pause.<br>
*TC3: thử invalid Stopped–pause.*

All transitions = (4 valid + 2 invalid) / 9 = 6 / 9 = **66.7 %** (syllabus 4.2.4).<br>
*All transitions = (4 hợp lệ + 2 không hợp lệ) / 9 = 6 / 9 = **66,7 %** (syllabus 4.2.4).*

a) is wrong: 4 / 9 counts only valid transitions in the numerator and forgets the invalid transitions that were tried.<br>
*a) sai: 4 / 9 chỉ tính transition hợp lệ trên tử số, bỏ quên các invalid transition đã thử.*

c) is wrong: 4 / 5 = 80 % is **valid transitions** coverage, not all transitions.<br>
*c) sai: 4 / 5 = 80 % là **valid transitions** coverage, không phải all transitions.*

d) is wrong: 100 % is all states coverage (all 3 states were visited).<br>
*d) sai: 100 % là all states coverage (đã qua cả 3 trạng thái).*

Tip: read the name of the criterion in the question carefully; one test set gives three different numbers for three criteria.<br>
*Mẹo: đọc kỹ tên tiêu chí trong câu hỏi; một bộ test cho ra ba con số khác nhau theo ba tiêu chí.*

Nguồn: CTFL v4.0.1, mục 4.2.4
</details>

### FL-4.3.1 (K2) Explain statement testing — Giải thích kiểm thử câu lệnh

**Tóm tắt 30 giây**

- Coverage item là **executable statement**; coverage = câu lệnh đã chạy / tổng câu lệnh thực thi được.
- 100 % statement: câu lệnh chứa defect chắc chắn đã chạy, nhưng chưa chắc gây failure.
- 100 % statement **không** suy ra 100 % branch, mọi path hay mọi input.

**Lý thuyết** (theo syllabus mục 4.3.1)

- Coverage item là **executable statement** (câu lệnh thực thi được).
- **Statement coverage** = số câu lệnh đã chạy / tổng số câu lệnh thực thi được × 100 %.
- 100 % statement coverage bảo đảm mọi câu lệnh thực thi được đã chạy ít nhất một lần; nghĩa là câu lệnh chứa defect chắc chắn được chạy, có thể gây failure.
- Nhưng chạy qua câu lệnh không phải lúc nào cũng phát hiện defect: defect phụ thuộc dữ liệu (ví dụ chia cho 0 chỉ lỗi khi mẫu số bằng 0) có thể không lộ ra.
- 100 % statement coverage không bảo đảm đã test hết logic quyết định, ví dụ có thể chưa chạy hết các branch.

**Giải thích và ví dụ**

Đoạn mã tự đặt:

```text
1  input a
2  if (a > 10) then
3      a = a - 10
4  endif
5  if (a mod 2 == 0) then
6      print "chẵn"
7  else
8      print "lẻ"
9  endif
```

- Câu lệnh thực thi được: dòng 1, 2, 3, 5, 6, 8 → **6** (diễn giải: `endif`, `else` chỉ là cú pháp đóng / rẽ khối, không đếm).
- Test a = 12: chạy 1, 2, 3, 5, 6 (12 − 10 = 2, chẵn) → 5 / 6 = **83,3 %**.
- Thêm test a = 13: chạy 1, 2, 3, 5, 8 (13 − 10 = 3, lẻ) → cộng dồn chạm cả dòng 8 → 6 / 6 = **100 %**.
- Bộ {12, 13} đạt 100 % statement coverage nhưng chưa bao giờ đi nhánh "a ≤ 10" ở dòng 2; xem tiếp FL-4.3.2.
- Ví dụ defect phụ thuộc dữ liệu: dòng `x = y / z` chạy với z = 5 thì không lỗi; chỉ z = 0 mới gây failure, dù statement coverage đã 100 %.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Coverage tool (JaCoCo, Istanbul/nyc, coverage.py) báo statement hoặc line coverage tự động sau khi chạy unit test; nhiều team đặt ngưỡng trong CI (ví dụ 80 %).
> - Xem báo cáo theo file để tìm dòng đỏ chưa chạy, thay vì chỉ nhìn con số tổng.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Coverage cao nhưng test không có assertion: dòng có chạy mà không kiểm kết quả, defect vẫn lọt.
> - Đuổi theo con số 100 % bằng test vô nghĩa cho getter/setter, trong khi logic khó lại thiếu test.

**Lưu ý khi thi**

- Coverage tính theo câu lệnh được chạy, không theo số test case; thêm test chưa chắc tăng coverage.
- Coverage không bao giờ vượt 100 %; cộng % của từng test là sai, phải tính hợp các câu lệnh.
- 100 % statement coverage **không** suy ra: mọi path đã chạy, mọi input đã thử, mọi failure đã lộ, hay 100 % branch coverage.
- Câu lệnh chứa defect được chạy chưa chắc gây failure (defect phụ thuộc dữ liệu).

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 24, B câu 24, D câu 24; dạng hay gặp: chọn hệ quả đúng của 100 % statement coverage, hoặc suy luận điều chắc chắn đúng từ % statement coverage của từng test; từ khóa: "100% statement coverage", "executable statement", "must necessarily be true".

**Câu 15** · K2 · FL-4.3.1

A test suite achieves 100% statement coverage of a component. Which of the following statements is TRUE?<br>
*Một bộ test đạt 100% statement coverage của một component. Phát biểu nào sau đây là ĐÚNG?*

a) Every executable statement of the component, including any statement that contains a defect, has been executed at least once.<br>
*Mọi câu lệnh thực thi được của component, kể cả câu lệnh chứa defect, đều đã được thực thi ít nhất một lần.*

b) Every outcome of every decision in the component has been exercised at least once.<br>
*Mọi kết quả của mọi quyết định trong component đều đã được thực thi ít nhất một lần.*

c) Every defect located in the executed statements has caused at least one failure during the test.<br>
*Mọi defect nằm trong các câu lệnh đã thực thi đều đã gây ra ít nhất một failure trong lúc test.*

d) Every requirement implemented by the component has been covered by at least one test case.<br>
*Mọi requirement mà component hiện thực đều đã được ít nhất một test case bao phủ.*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-4.3.1

a) is correct: 100 % statement coverage ensures that every executable statement has been executed at least once, so a statement containing a defect has also been executed (syllabus 4.3.1).<br>
*a) đúng: 100 % statement coverage bảo đảm mọi câu lệnh thực thi được đã chạy ít nhất một lần, nên câu lệnh chứa defect cũng đã chạy (syllabus 4.3.1).*

b) is wrong: that is 100 % branch coverage; statement coverage can miss the false branch of an `if` without `else`.<br>
*b) sai: đây là 100 % branch coverage; statement coverage có thể bỏ sót nhánh false của một `if` không có `else`.*

c) is wrong: executing a statement with a defect does not necessarily cause a failure, for example a data-dependent defect such as division by zero only shows when the denominator is zero.<br>
*c) sai: chạy qua câu lệnh có defect chưa chắc gây failure, ví dụ defect phụ thuộc dữ liệu như chia cho 0 chỉ lộ khi mẫu số bằng 0.*

d) is wrong: statement coverage is measured on code, not on requirements; a requirement that is not implemented has no statement to cover.<br>
*d) sai: statement coverage đo trên code, không đo trên requirement; requirement không được cài thì không có câu lệnh nào để phủ.*

Tip: for "100 % X coverage means…", choose only the statement that is correct about the **coverage items** of X; do not extend it to another criterion.<br>
*Mẹo: với câu "100 % X coverage thì…", chỉ chọn phát biểu nói đúng về **coverage item** của X, không suy rộng sang tiêu chí khác.*

Nguồn: CTFL v4.0.1, mục 4.3.1
</details>

**Câu 16** · K2 · FL-4.3.1

Consider the following pseudocode:<br>
*Xét đoạn pseudocode sau:*

```text
1  read x, y
2  if x > y then
3      z = x - y
4  else
5      z = y - x
6  endif
7  if z > 10 then
8      print "large difference"
9  endif
10 print z
```

Test case T1 uses x = 8, y = 5. Which additional test case, together with T1, achieves 100% statement coverage?<br>
*Test case T1 dùng x = 8, y = 5. Test case bổ sung nào, cùng với T1, đạt 100% statement coverage?*

a) x = 2, y = 9<br>
*x = 2, y = 9*

b) x = 20, y = 4<br>
*x = 20, y = 4*

c) x = 1, y = 15<br>
*x = 1, y = 15*

d) x = 10, y = 10<br>
*x = 10, y = 10*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-4.3.1

Executable statements: 1, 2, 3, 5, 7, 8, 10 → 7 (interpretation: `else` and `endif` are not counted).<br>
*Câu lệnh thực thi được: 1, 2, 3, 5, 7, 8, 10 → 7 (diễn giải: `else`, `endif` không đếm).*

T1 (8, 5): z = 3 → executes 1, 2, 3, 7, 10 → 5 / 7 = 71.4 %; lines 5 and 8 are still missing.<br>
*T1 (8, 5): z = 3 → chạy 1, 2, 3, 7, 10 → 5 / 7 = 71,4 %; còn thiếu dòng 5 và dòng 8.*

The additional test must take the else branch (x ≤ y) and have z > 10, that is, y − x > 10.<br>
*Test thêm phải vừa đi nhánh else (x ≤ y) vừa có z > 10, tức y − x > 10.*

c) (1, 15): else, z = 14 → executes lines 5 and 8 → together with T1 reaches 7 / 7 = **100 %**.<br>
*c) (1, 15): else, z = 14 → chạy dòng 5 và 8 → hợp với T1 đạt 7 / 7 = **100 %**.*

a) is wrong: (2, 9) takes else, z = 7 → it has line 5 but not line 8.<br>
*a) sai: (2, 9) đi else, z = 7 → có dòng 5 nhưng không có dòng 8.*

b) is wrong: (20, 4) takes the then branch, z = 16 → it has line 8 but not line 5.<br>
*b) sai: (20, 4) đi nhánh then, z = 16 → có dòng 8 nhưng không có dòng 5.*

d) is wrong: (10, 10) takes else because 10 > 10 is false, z = 0 → it has line 5, not line 8.<br>
*d) sai: (10, 10) đi else vì 10 > 10 sai, z = 0 → có dòng 5, không có dòng 8.*

Tip: find the missing statements first, then derive the input condition needed; do not try each option in turn.<br>
*Mẹo: tìm câu lệnh còn thiếu trước, rồi suy ra điều kiện input cần có; đừng thử lần lượt từng phương án.*

Nguồn: CTFL v4.0.1, mục 4.3.1
</details>

### FL-4.3.2 (K2) Explain branch testing — Giải thích kiểm thử nhánh

**Tóm tắt 30 giây**

- Branch = **cạnh** của control flow graph, gồm cả unconditional và conditional.
- Branch coverage = branch đã chạy / **tổng** số branch.
- 100 % branch ⇒ 100 % statement; chiều ngược lại không đúng.

**Lý thuyết** (theo syllabus mục 4.3.2)

- Branch là sự chuyển điều khiển giữa hai node trong **control flow graph** (đồ thị luồng điều khiển: các thứ tự chạy có thể có của câu lệnh).
- Branch có hai loại: **unconditional** (đoạn mã chạy thẳng) và **conditional** (một kết quả của quyết định).
- Conditional branch thường ứng với kết quả true/false của `if…then`, một nhánh của `switch/case`, hoặc quyết định thoát / tiếp tục vòng lặp.
- Coverage item là **branch**.
- **Branch coverage** = số branch đã chạy / **tổng số branch** × 100 % (tổng gồm cả unconditional và conditional).
- 100 % branch coverage: mọi branch, cả hai loại, đã được chạy.
- Chạy qua branch không phát hiện mọi defect, ví dụ defect chỉ lộ ra khi đi một path cụ thể.
- Branch coverage **subsumes** statement coverage: bộ test đạt 100 % branch thì đạt 100 % statement, chiều ngược lại không đúng.

**Giải thích và ví dụ**

Dùng lại đoạn mã ở FL-4.3.1, vẽ control flow graph:

```mermaid
flowchart TD
    A{"A: dòng 1-2, a > 10 ?"}
    B["B: dòng 3, a = a - 10"]
    C{"C: dòng 5, a chẵn ?"}
    D["D: dòng 6, in chẵn"]
    E["E: dòng 8, in lẻ"]
    F(["F: kết thúc"])
    A -->|"b1: T"| B
    A -->|"b2: F"| C
    B -->|"b3"| C
    C -->|"b4: T"| D
    C -->|"b5: F"| E
    D -->|"b6"| F
    E -->|"b7"| F
```

- Hình thoi là node quyết định (sinh conditional branch), hình chữ nhật là khối lệnh chạy thẳng (sinh unconditional branch); mỗi mũi tên là một branch.

Bước 1, liệt kê branch (cạnh của đồ thị):

| Branch | Cạnh | Loại |
|---|---|---|
| b1 | A → B | conditional (a > 10 đúng) |
| b2 | A → C | conditional (a > 10 sai) |
| b3 | B → C | unconditional |
| b4 | C → D | conditional (chẵn) |
| b5 | C → E | conditional (lẻ) |
| b6 | D → F | unconditional |
| b7 | E → F | unconditional |

- Tổng: **7 branch** (4 conditional, 3 unconditional).

Bước 2, tính coverage:

- a = 12 đi b1, b3, b4, b6 → 4 / 7 = **57,1 %**.
- Bộ {12, 13}: thêm b1, b3, b5, b7 → hợp là b1, b3, b4, b5, b6, b7 = 6 / 7 = **85,7 %**, trong khi statement coverage đã 100 %. Thiếu b2 (a ≤ 10).
- Bộ {12, 5}: a = 5 đi b2, b5, b7 → hợp đủ 7 / 7 = **100 %** branch, kéo theo 100 % statement.

Bước 3, nhận xét:

- Một `if` không có `else` là chỗ statement coverage hay "bỏ sót" nhánh false: nhánh false không có câu lệnh nào nên statement coverage không đòi đi qua.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Bật branch coverage trong tool (JaCoCo hiển thị nhánh vàng khi mới đi một phía, Istanbul báo "Branches") và ưu tiên đọc chỉ số này hơn line coverage.
> - Khi review unit test, hỏi "nhánh else / nhánh lỗi đã có test chưa" trước khi hỏi về con số.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Nhánh xử lý lỗi (catch, early return) hầu như không ai test, nên branch coverage thấp hơn line coverage khá nhiều.
> - Tool đếm branch khác cách đếm của syllabus (thường chỉ đếm nhánh có điều kiện); đi thi đếm theo syllabus, gồm cả nhánh không điều kiện.

**Lưu ý khi thi**

- Theo syllabus, mẫu số là **tổng số branch** (cả conditional và unconditional), không chỉ "decision outcomes" (đề mẫu B câu 25).
- Đếm branch = đếm **cạnh** của control flow graph, không đếm node.
- 100 % branch ⇒ 100 % statement; 100 % statement **không** ⇒ 100 % branch.
- Chỉ có nhánh không điều kiện vẫn cần chạy ít nhất 1 test mới có coverage; không có test thì coverage là 0 %.
- 100 % branch coverage ⇒ mọi kết quả của mọi quyết định đã chạy, nhưng không ⇒ mọi path đã chạy.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu A16 (câu bổ sung), B câu 25, C câu 24; dạng hay gặp: chọn phát biểu đúng về branch testing, điền ý nghĩa tử số / mẫu số của công thức branch coverage, đếm coverage item trên control flow graph; từ khóa: "control flow graph", "unconditional branch", "decision outcome", "subsumes".

**Câu 17** · K2 · FL-4.3.2

Consider the following control flow graph of a program. Nodes 2 and 5 are decisions.<br>
*Xét control flow graph sau của một chương trình. Node 2 và node 5 là các quyết định (decision).*

```mermaid
flowchart TD
    N1["1"] --> N2{"2"}
    N2 -->|"T"| N3["3"]
    N2 -->|"F"| N4["4"]
    N3 --> N5{"5"}
    N4 --> N5
    N5 -->|"T"| N6["6"]
    N5 -->|"F"| N7["7"]
    N6 --> N7
```

How many coverage items are there for branch testing?<br>
*Branch testing có bao nhiêu coverage item?*

a) 2<br>
*2*

b) 4<br>
*4*

c) 7<br>
*7*

d) 8<br>
*8*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-4.3.2

The coverage items of branch testing are branches = edges of the control flow graph, both conditional and unconditional (syllabus 4.3.2).<br>
*Coverage item của branch testing là branch = cạnh của control flow graph, gồm cả conditional và unconditional (syllabus 4.3.2).*

Count the edges: 1→2, 2→3, 2→4, 3→5, 4→5, 5→6, 5→7, 6→7 → **8** (4 conditional, 4 unconditional).<br>
*Đếm cạnh: 1→2, 2→3, 2→4, 3→5, 4→5, 5→6, 5→7, 6→7 → **8** (4 conditional, 4 unconditional).*

a) is wrong: 2 is the minimum number of tests to reach 100 % branch coverage (for example 1-2-3-5-6-7 and 1-2-4-5-7), not the number of coverage items.<br>
*a) sai: 2 là số test tối thiểu để đạt 100 % branch coverage (ví dụ 1-2-3-5-6-7 và 1-2-4-5-7), không phải số coverage item.*

b) is wrong: 4 is only the number of conditional branches (decision outcomes); the syllabus also counts unconditional branches.<br>
*b) sai: 4 chỉ là số conditional branch (kết quả quyết định); syllabus tính cả nhánh không điều kiện.*

c) is wrong: 7 is the number of nodes, not the number of edges.<br>
*c) sai: 7 là số node, không phải số cạnh.*

Tip: count arrows, not boxes.<br>
*Mẹo: đếm mũi tên, không đếm ô.*

Nguồn: CTFL v4.0.1, mục 4.3.2
</details>

**Câu 18** · K2 · FL-4.3.2

Which of the following statements about branch testing is TRUE?<br>
*Phát biểu nào sau đây về branch testing là ĐÚNG?*

a) A test suite that achieves 100% statement coverage also achieves 100% branch coverage.<br>
*Một bộ test đạt 100% statement coverage thì cũng đạt 100% branch coverage.*

b) Achieving 100% branch coverage guarantees that every path through the code has been executed.<br>
*Đạt 100% branch coverage bảo đảm mọi path qua code đều đã được thực thi.*

c) A test suite that achieves 100% branch coverage also achieves 100% statement coverage.<br>
*Một bộ test đạt 100% branch coverage thì cũng đạt 100% statement coverage.*

d) Branch coverage is calculated using only conditional branches, because unconditional branches are always executed.<br>
*Branch coverage chỉ được tính bằng các conditional branch, vì unconditional branch luôn được thực thi.*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-4.3.2

c) is correct: branch coverage subsumes statement coverage; every statement lies on at least one branch, so covering all branches covers all statements (syllabus 4.3.2).<br>
*c) đúng: branch coverage subsumes statement coverage; mọi câu lệnh nằm trên ít nhất một branch, nên phủ hết branch thì phủ hết câu lệnh (syllabus 4.3.2).*

a) is wrong: the reverse does not hold; for example an `if` without `else`: one test taking the true branch executes all statements but misses the false branch.<br>
*a) sai: chiều ngược lại không đúng; ví dụ `if` không có `else`: một test đi nhánh true chạy hết câu lệnh nhưng bỏ sót nhánh false.*

b) is wrong: 100 % branch coverage does not ensure every path; the syllabus says some defects show only when a specific path is executed.<br>
*b) sai: 100 % branch không bảo đảm mọi path; syllabus nói có defect chỉ lộ ra khi đi một path cụ thể.*

d) is wrong: the denominator is the total number of branches, including unconditional ones; and without any test, unconditional branches are not executed either.<br>
*d) sai: mẫu số là tổng số branch, gồm cả unconditional; và không có test nào thì unconditional branch cũng không được chạy.*

Tip: remember the one direction "branch ⇒ statement"; any option that reverses it or raises it to "every path" is wrong.<br>
*Mẹo: nhớ một chiều "branch ⇒ statement"; mọi phương án đảo chiều hoặc nâng lên "mọi path" đều sai.*

Nguồn: CTFL v4.0.1, mục 4.3.2
</details>

### FL-4.3.3 (K2) Explain the value of white-box testing — Giải thích giá trị của white-box testing

**Tóm tắt 30 giây**

- Xét **toàn bộ phần cài đặt**, nên tìm được defect khi đặc tả mơ hồ, lỗi thời hoặc thiếu.
- Yếu với requirement không được cài (defect of omission).
- Dùng được trong static testing; cho số đo coverage khách quan, kể cả cho bộ test black-box.

**Lý thuyết** (theo syllabus mục 4.3.3)

- Điểm mạnh chung: xét **toàn bộ phần cài đặt** khi test, nên tìm được defect ngay cả khi đặc tả mơ hồ, lỗi thời hoặc thiếu.
- Điểm yếu tương ứng: nếu phần mềm **không cài** một requirement thì white-box có thể không phát hiện defect thiếu sót (defect of omission).
- Dùng được trong static testing: dry run code, review code chưa chạy được, pseudocode, logic cấp cao mô hình hóa được bằng control flow graph.
- Chỉ làm black-box thì không đo được code coverage thực tế; white-box coverage cho số đo khách quan và thông tin để thêm test tăng coverage, từ đó tăng độ tin cậy vào code.

**Giải thích và ví dụ**

- Ví dụ điểm mạnh: dev cài thêm một "cửa sau" bỏ qua kiểm tra mật khẩu khi username là "admin_test"; đặc tả không nhắc tới nên black-box không nghĩ ra, còn white-box thấy nhánh lạ trong code.
- Ví dụ điểm yếu: requirement yêu cầu khóa tài khoản sau 5 lần sai mật khẩu nhưng dev quên cài; code không có dòng nào cho chức năng này, nên white-box coverage vẫn 100 % mà không lộ thiếu sót.
- Ví dụ hỗ trợ black-box: chạy bộ test EP/BVA kèm coverage tool, thấy module tính thuế mới đạt 60 % branch → biết phần nào chưa có test để bổ sung.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Dùng coverage report của bộ test hệ thống / E2E (chạy với agent đo coverage) để tìm chức năng chưa được test.
> - Code review chính là một dạng white-box tĩnh: đọc luồng điều khiển để tìm nhánh chưa xử lý.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Coverage cao làm team tưởng đã đủ, trong khi requirement bị bỏ sót hoàn toàn; cần kết hợp traceability từ requirement sang test.

**Lưu ý khi thi**

- White-box **không** giỏi tìm thiếu sót requirement (omission); câu nào nói ngược lại là sai.
- White-box dùng được cả static testing lẫn dynamic testing.
- Lý do white-box tìm được defect khi đặc tả kém là vì test dựa trên cấu trúc, không phải vì coverage đo được dễ.
- White-box và black-box không có quan hệ subsume: 100 % branch không bảo đảm 100 % coverage của kỹ thuật black-box nào.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 25, C câu 25, D câu 25; dạng hay gặp: chọn phát biểu đúng / **sai** về lợi ích của white-box (đặc tả kém, defect of omission, đo coverage, static testing); từ khóa: "vague, outdated or incomplete", "defects of omission", "objective measurement", "static testing".

**Câu 19** · K2 · FL-4.3.3

Which of the following is a benefit of white-box testing?<br>
*Điều nào sau đây là một lợi ích của white-box testing?*

a) It can detect defects even when the specification is vague, outdated or incomplete, because the tests are based on the implementation.<br>
*Nó có thể phát hiện defect ngay cả khi đặc tả mơ hồ, lỗi thời hoặc không đầy đủ, vì test dựa trên phần cài đặt.*

b) It is particularly effective in detecting requirements that were never implemented in the code.<br>
*Nó đặc biệt hiệu quả trong việc phát hiện các requirement chưa bao giờ được cài đặt trong code.*

c) It can be performed only by executing the code, so it gives realistic results.<br>
*Nó chỉ có thể được thực hiện bằng cách thực thi code, nên cho kết quả thực tế.*

d) It makes black-box testing unnecessary once 100% branch coverage has been achieved.<br>
*Nó làm black-box testing trở nên không cần thiết khi đã đạt 100% branch coverage.*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-4.3.3

a) is correct: white-box testing considers the entire implementation, so it can find defects even when the specification is vague, outdated or incomplete (syllabus 4.3.3).<br>
*a) đúng: white-box xét toàn bộ phần cài đặt, nên tìm được defect dù đặc tả mơ hồ, lỗi thời hoặc thiếu (syllabus 4.3.3).*

b) is wrong: this is a **weakness**: if a requirement is not implemented there is no code to cover, so white-box testing may not detect defects of omission.<br>
*b) sai: đây là điểm **yếu**: requirement không được cài thì không có code để phủ, white-box có thể không phát hiện defect of omission.*

c) is wrong: white-box techniques can also be used in static testing (dry runs, code reviews, pseudocode).<br>
*c) sai: white-box dùng được cả trong static testing (dry run, review code, pseudocode).*

d) is wrong: white-box testing complements black-box testing; 100 % branch coverage cannot replace testing against requirements, especially for omissions.<br>
*d) sai: white-box bổ sung cho black-box; 100 % branch không thay được test theo requirement, nhất là với thiếu sót.*

Tip: an option saying white-box testing is good at finding "missing requirements / omissions" is wrong.<br>
*Mẹo: phương án nói white-box giỏi tìm "missing requirement / omission" là sai.*

Nguồn: CTFL v4.0.1, mục 4.3.3
</details>

**Câu 20** · K2 · FL-4.3.3

A team performs only black-box system testing on a new release. The test manager wants to know how thoroughly the test suite exercises the code. Which of the following BEST describes how white-box testing can help in this situation?<br>
*Một nhóm chỉ làm black-box system testing cho một bản phát hành mới. Test manager muốn biết bộ test thực thi code kỹ tới mức nào. Điều nào sau đây mô tả ĐÚNG NHẤT cách white-box testing có thể giúp trong tình huống này?*

a) It can replace the black-box test suite with branch tests, which reduces the number of test cases.<br>
*Nó có thể thay bộ test black-box bằng các branch test, giúp giảm số test case.*

b) It can predict the number of defects remaining in the code from the statement coverage achieved.<br>
*Nó có thể dự đoán số defect còn lại trong code từ mức statement coverage đạt được.*

c) It can identify the requirements that are missing from the specification by analyzing the control flow.<br>
*Nó có thể xác định các requirement bị thiếu trong đặc tả bằng cách phân tích control flow.*

d) It can measure the code coverage achieved by the black-box tests, giving an objective measurement and information for creating additional tests.<br>
*Nó có thể đo code coverage mà các black-box test đạt được, cho một số đo khách quan và thông tin để tạo thêm test.*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-4.3.3

d) is correct: with black-box testing alone, the actual code coverage cannot be measured; white-box coverage gives an objective measurement and information for creating additional tests, increasing confidence in the code (syllabus 4.3.3).<br>
*d) đúng: chỉ làm black-box thì không đo được code coverage thực tế; white-box coverage cho số đo khách quan và thông tin để thêm test, tăng độ tin cậy vào code (syllabus 4.3.3).*

a) is wrong: white-box testing does not replace black-box testing; the two complement each other.<br>
*a) sai: white-box không thay thế black-box; hai nhóm bổ sung cho nhau.*

b) is wrong: coverage cannot predict the number of remaining defects.<br>
*b) sai: coverage không dự đoán được số defect còn lại.*

c) is wrong: the control flow shows only what has been implemented; missing requirements do not appear in it.<br>
*c) sai: control flow chỉ thể hiện cái đã cài; requirement thiếu không xuất hiện trong control flow.*

Tip: "objective measurement of coverage" is the key phrase of this LO.<br>
*Mẹo: "objective measurement of coverage" là cụm từ khóa của LO này.*

Nguồn: CTFL v4.0.1, mục 4.3.3
</details>

### FL-4.4.1 (K2) Explain error guessing — Giải thích đoán lỗi

**Tóm tắt 30 giây**

- Đoán error, defect, failure dựa trên: ứng dụng đã chạy thế nào trước đây, loại lỗi dev hay mắc, failure ở ứng dụng tương tự.
- **Fault attack**: lập danh sách error, defect, failure có thể có rồi thiết kế test để lộ chúng.
- Danh sách lỗi → error guessing; danh sách test condition → checklist-based.

**Lý thuyết** (theo syllabus mục 4.4.1)

- Error guessing dự đoán error, defect, failure dựa trên kiến thức của tester:
  - ứng dụng đã chạy thế nào trong quá khứ;
  - loại error dev hay mắc và defect sinh ra từ đó;
  - loại failure đã gặp ở ứng dụng tương tự.
- Error, defect, failure thường liên quan tới: input, output, logic, tính toán (computation), giao diện (interfaces), dữ liệu (data).
- **Fault attack** là cách triển khai error guessing: lập hoặc lấy danh sách error, defect, failure có thể có, rồi thiết kế test để lộ defect hoặc gây failure.
- Danh sách lập từ kinh nghiệm, dữ liệu defect và failure, hoặc hiểu biết chung về lý do phần mềm hỏng.

**Giải thích và ví dụ**

| Nhóm | Ví dụ dự đoán (tự đặt) |
|---|---|
| Input | Ô tên không chấp nhận dấu tiếng Việt; dán chuỗi có khoảng trắng đầu cuối |
| Output | Ngày hiển thị sai định dạng dd/MM/yyyy |
| Logic | Thiếu trường hợp năm nhuận; dùng `>` thay `>=` |
| Computation | Làm tròn tiền sai khi chia 3 |
| Interfaces | API trả số dạng chuỗi, client cộng chuỗi thay vì cộng số |
| Data | Biến tổng chưa khởi tạo lại giữa hai lần tính |

- Fault attack: tester có danh sách "các failure hay gặp của form thanh toán" (bấm thanh toán hai lần, mất mạng giữa chừng, hết phiên đăng nhập) và thiết kế một test cho mỗi mục.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Giữ một file "lỗi hay gặp" của dự án, cập nhật sau mỗi đợt release từ defect log; dùng làm đầu vào cho fault attack trước mỗi release.
> - Tham khảo danh sách tấn công phổ biến (ví dụ OWASP cho bảo mật) như một dạng fault attack.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Error guessing chỉ trong đầu, không ghi lại, nên khi tester nghỉ thì mất kinh nghiệm của team.

**Lưu ý khi thi**

- Error guessing dựa trên kinh nghiệm về lỗi của **dev** và failure đã gặp, không phải kinh nghiệm làm dev của chính tester, cũng không phải đoán lỗi thao tác của người dùng.
- Danh sách **failure / defect / error** → fault attack (error guessing); danh sách **test condition** → checklist-based testing.
- Nguyên nhân gốc xa (con người, tổ chức) không phải thứ tester dự đoán trong error guessing.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 26, C câu 26, D câu 26; dạng hay gặp: chọn mô tả đúng nhất ý tưởng của error guessing, nhận ra fault attack từ một danh sách failure, chọn điều **không** thuộc phạm vi dự đoán; từ khóa: "anticipate", "fault attack", "list of possible errors, defects and failures".

**Câu 21** · K2 · FL-4.4.1

Before testing a new invoicing module, a tester writes down the following list based on problems seen in earlier releases and in similar products:<br>
*Trước khi test một module lập hóa đơn mới, một tester ghi ra danh sách sau dựa trên các vấn đề đã gặp ở các bản phát hành trước và ở các sản phẩm tương tự:*

- Division by zero when an invoice has no line items<br>
  *Chia cho 0 khi hóa đơn không có dòng hàng nào*

- A date field that accepts 30 February<br>
  *Trường ngày chấp nhận ngày 30 tháng 2*

- Upload fails when the file name contains spaces<br>
  *Tải lên thất bại khi tên file có khoảng trắng*

- The shopping cart is lost after a session timeout<br>
  *Giỏ hàng bị mất sau khi session hết hạn*

The tester then designs tests intended to make each of these problems happen. Which test technique is the tester using?<br>
*Sau đó tester thiết kế các test nhằm làm từng vấn đề này xảy ra. Tester đang dùng kỹ thuật test nào?*

a) Checklist-based testing<br>
*Checklist-based testing*

b) Exploratory testing<br>
*Exploratory testing*

c) Error guessing, in the form of a fault attack<br>
*Error guessing, dưới dạng fault attack*

d) State transition testing<br>
*State transition testing*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-4.4.1

c) is correct: a fault attack is a way to implement error guessing: create a list of possible errors, defects and failures (from experience, defect data), then design tests to expose the defects or cause the failures (syllabus 4.4.1).<br>
*c) đúng: fault attack là cách triển khai error guessing: lập danh sách error, defect, failure có thể có (từ kinh nghiệm, dữ liệu defect) rồi thiết kế test để lộ defect hoặc gây failure (syllabus 4.4.1).*

a) is wrong: a checklist contains **test conditions** to check, not a list of failures to provoke.<br>
*a) sai: checklist chứa **test condition** cần kiểm, không phải danh sách failure muốn gây ra.*

b) is wrong: exploratory testing designs and executes tests at the same time, guided by a charter; here the tests are designed in advance from the list of problems.<br>
*b) sai: exploratory thiết kế và chạy test đồng thời theo charter; ở đây test được thiết kế trước từ danh sách lỗi.*

d) is wrong: only one item (session timeout) is related to states, and no state model is used.<br>
*d) sai: chỉ có một mục (session timeout) liên quan trạng thái, và không có mô hình trạng thái nào được dùng.*

Tip: "list of possible defects / failures" + "design tests to expose them" → fault attack.<br>
*Mẹo: thấy "list of possible defects / failures" + "design tests to expose them" → fault attack.*

Nguồn: CTFL v4.0.1, mục 4.4.1
</details>

**Câu 22** · K2 · FL-4.4.1

Which of the following is NOT a source of knowledge that a tester relies on when applying error guessing?<br>
*Điều nào sau đây KHÔNG phải là nguồn kiến thức mà tester dựa vào khi áp dụng error guessing?*

a) How the application has worked in the past<br>
*Ứng dụng đã hoạt động như thế nào trong quá khứ*

b) The types of errors that developers tend to make and the defects that result from them<br>
*Các loại error mà developer hay mắc và các defect sinh ra từ chúng*

c) The types of failures that have occurred in other, similar applications<br>
*Các loại failure đã xảy ra ở những ứng dụng tương tự khác*

d) The decisions in the source code that are not yet exercised by the existing tests<br>
*Các quyết định trong source code chưa được các test hiện có thực thi*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-4.4.1

d) is correct: syllabus 4.4.1 names three sources of knowledge for error guessing: how the application has worked in the past, the types of errors developers tend to make and the resulting defects, and the types of failures in similar applications; analysing decisions in the code that are not yet covered is white-box testing (branch testing).<br>
*d) đúng: syllabus 4.4.1 nêu ba nguồn kiến thức của error guessing: ứng dụng đã chạy thế nào trước đây, loại error dev hay mắc và defect sinh ra, loại failure ở ứng dụng tương tự; phân tích quyết định chưa được phủ trong code là white-box (branch testing).*

a), b), c) are wrong because they are all sources listed in the syllabus.<br>
*a), b), c) sai vì đều là nguồn được syllabus liệt kê.*

Tip: a "NOT" question on this LO often includes an option from another group of techniques (white-box, black-box) or a remote root cause.<br>
*Mẹo: câu "NOT" của LO này thường đặt một phương án thuộc nhóm kỹ thuật khác (white-box, black-box) hoặc một nguyên nhân gốc xa.*

Nguồn: CTFL v4.0.1, mục 4.4.1
</details>

### FL-4.4.2 (K2) Explain exploratory testing — Giải thích kiểm thử khám phá

**Tóm tắt 30 giây**

- Test được **thiết kế, chạy và đánh giá cùng lúc** trong khi tester học về đối tượng test.
- Session-based: test charter, time box, debriefing, test session sheet.
- Hợp khi đặc tả ít hoặc kém, áp lực thời gian lớn; dùng được kỹ thuật khác (ví dụ EP) bên trong session.

**Lý thuyết** (theo syllabus mục 4.4.2)

- Test được **thiết kế, chạy và đánh giá cùng lúc** trong khi tester tìm hiểu đối tượng test.
- Mục đích: học thêm về đối tượng test, khám phá sâu bằng test tập trung, tạo test cho vùng chưa được test.
- Session-based testing là cách tổ chức exploratory:
  - làm trong một **time box** xác định;
  - dùng **test charter** chứa test objective để định hướng;
  - sau session có **debriefing** giữa tester và stakeholder;
  - test objective được coi như test condition mức cao; coverage item xác định và chạy ngay trong session;
  - có thể ghi lại bước làm và phát hiện bằng **test session sheet**.
- Hữu ích khi: đặc tả ít hoặc kém, áp lực thời gian lớn, hoặc để bổ sung cho kỹ thuật chính thức hơn.
- Hiệu quả hơn khi tester có kinh nghiệm, kiến thức nghiệp vụ, kỹ năng phân tích, tò mò, sáng tạo.
- Exploratory có thể kết hợp kỹ thuật khác (ví dụ EP).

**Giải thích và ví dụ**

- Ví dụ test charter tự đặt: "Khám phá chức năng áp mã giảm giá ở giỏ hàng, với các loại mã hết hạn, dùng chung, dùng nhiều lần, để tìm lỗi tính tiền; time box 60 phút".
- Trong session, tester thử một mã hết hạn, thấy thông báo lỗi chung chung, nảy ra ý thử mã hết hạn đúng nửa đêm (một dạng BVA theo thời gian), ghi vào session sheet.
- Sau session, debriefing với PO: 2 defect, 1 câu hỏi về nghiệp vụ, đề xuất session tiếp theo cho mã dùng chung.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Lên lịch 1–2 session exploratory cho mỗi tính năng lớn trước release, mỗi session 60–90 phút, có charter rõ ràng.
> - Ghi màn hình hoặc ghi chú nhanh trong lúc làm để tái hiện defect.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - "Exploratory" bị hiểu thành bấm lung tung không mục tiêu, không ghi chép; kết quả không báo cáo được.

**Lưu ý khi thi**

- Test case **không** được thiết kế trước session; thiết kế và chạy diễn ra đồng thời.
- Exploratory **không** phải black-box technique theo phân loại syllabus (nó thuộc experience-based), nhưng **được dùng** kỹ thuật black-box bên trong.
- Hợp khi đặc tả **kém hoặc ít**, không phải khi đặc tả viết bằng ngôn ngữ hình thức chạy được bằng tool.
- Kỹ năng lập trình không phải điều kiện của exploratory; kỹ năng cần là kinh nghiệm, nghiệp vụ, phân tích, tò mò, sáng tạo.
- Kết quả exploratory phụ thuộc người làm nên không phải công cụ dự đoán tốt số defect còn lại.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 27, B câu 26 (chọn 2), D câu 27; dạng hay gặp: cho tình huống dự án rồi chọn kỹ thuật phù hợp nhất, chọn 2 lý do tốt nhất để dùng exploratory, chọn phát biểu đúng về exploratory; từ khóa: "simultaneously designed, executed, and evaluated", "test charter", "time box", "session-based", "few or inadequate specifications", "time pressure".

**Câu 23** · K2 · FL-4.4.2

Which TWO of the following statements about session-based exploratory testing are TRUE?<br>
*HAI phát biểu nào sau đây về session-based exploratory testing là ĐÚNG?*

a) The test cases are fully designed and reviewed before the session starts.<br>
*Các test case được thiết kế và review đầy đủ trước khi session bắt đầu.*

b) A test charter containing test objectives is used to guide the session.<br>
*Một test charter chứa các test objective được dùng để định hướng session.*

c) A debriefing between the tester and the stakeholders takes place after the session.<br>
*Sau session có một buổi debriefing giữa tester và các stakeholder.*

d) A session has no time limit, so that the tester can explore until no more defects are found.<br>
*Một session không giới hạn thời gian, để tester có thể khám phá tới khi không tìm thêm được defect nào.*

e) Black-box test techniques, such as boundary value analysis, must not be used during the session.<br>
*Không được dùng các kỹ thuật test black-box, như boundary value analysis, trong session.*

Select TWO options.<br>
*Chọn HAI đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b, c** · K2 · FL-4.4.2

b) is correct: session-based testing uses a test charter containing test objectives to guide the session (syllabus 4.4.2).<br>
*b) đúng: session-based dùng test charter chứa test objective để định hướng (syllabus 4.4.2).*

c) is correct: after the session there is a debriefing between the tester and the stakeholders interested in the results.<br>
*c) đúng: sau session có debriefing giữa tester và stakeholder quan tâm tới kết quả.*

a) is wrong: in exploratory testing, tests are designed, executed and evaluated **at the same time**, not designed in advance.<br>
*a) sai: trong exploratory, test được thiết kế, chạy và đánh giá **cùng lúc**, không thiết kế trước.*

d) is wrong: a session is conducted within a defined **time box**.<br>
*d) sai: session được làm trong một **time box** xác định.*

e) is wrong: exploratory testing can be combined with other techniques, for example equivalence partitioning (syllabus 4.4.2).<br>
*e) sai: exploratory có thể kết hợp kỹ thuật khác, ví dụ equivalence partitioning (syllabus 4.4.2).*

Tip: the three keywords of session-based testing are charter, time box, debriefing; an option that denies one of them is wrong.<br>
*Mẹo: ba từ khóa của session-based là charter, time box, debriefing; phương án nào phủ nhận một trong ba là sai.*

Nguồn: CTFL v4.0.1, mục 4.4.2
</details>

**Câu 24** · K2 · FL-4.4.2

A start-up must release a mobile banking feature in one week. The requirements exist only as a few slides from a workshop, and there is no time to write detailed test scripts. The testers have several years of experience in the banking domain and good analytical skills.<br>
*Một start-up phải phát hành một tính năng mobile banking trong một tuần. Requirement chỉ có dưới dạng vài slide từ một buổi workshop, và không có thời gian viết test script chi tiết. Các tester có vài năm kinh nghiệm trong lĩnh vực ngân hàng và kỹ năng phân tích tốt.*

Which test approach is MOST appropriate in this situation?<br>
*Cách tiếp cận test nào là PHÙ HỢP NHẤT trong tình huống này?*

a) Exploratory testing organized in time-boxed sessions with test charters<br>
*Exploratory testing tổ chức thành các session có time box và test charter*

b) Decision table testing derived from the detailed business rules in the requirements<br>
*Decision table testing lấy từ các business rule chi tiết trong requirement*

c) Branch testing until 100% branch coverage of the new code is achieved<br>
*Branch testing tới khi đạt 100% branch coverage của code mới*

d) Writing detailed test procedures for every requirement before starting test execution<br>
*Viết test procedure chi tiết cho mọi requirement trước khi bắt đầu test execution*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-4.4.2

a) is correct: exploratory testing is useful when specifications are few or inadequate and time pressure is high, and it is more effective when testers are experienced, with domain knowledge and analytical skills (syllabus 4.4.2); all three factors are present in the scenario.<br>
*a) đúng: exploratory hữu ích khi đặc tả ít hoặc kém, áp lực thời gian lớn, và hiệu quả hơn khi tester có kinh nghiệm, kiến thức nghiệp vụ, kỹ năng phân tích (syllabus 4.4.2); cả ba yếu tố đều có trong tình huống.*

b) is wrong: there are no detailed business rules to build a decision table from.<br>
*b) sai: không có business rule chi tiết để dựng bảng quyết định.*

c) is wrong: branch testing is code-level work; it does not solve the lack of specifications and time at system level; the scenario also does not say the testers work with the code.<br>
*c) sai: branch testing là việc ở mức code, không giải quyết thiếu đặc tả và thiếu thời gian ở mức hệ thống; tình huống cũng không nói tester làm việc với code.*

d) is wrong: the question clearly says there is no time to write detailed test scripts.<br>
*d) sai: đề nói rõ không có thời gian viết test script chi tiết.*

Tip: the trio "poor specification + time pressure + testers with domain knowledge" → exploratory testing.<br>
*Mẹo: thấy bộ ba "đặc tả kém + gấp + tester giỏi nghiệp vụ" là chọn exploratory.*

Nguồn: CTFL v4.0.1, mục 4.4.2
</details>

### FL-4.4.3 (K2) Explain checklist-based testing — Giải thích kiểm thử theo checklist

**Tóm tắt 30 giây**

- Checklist chứa **test condition**, thường viết dạng câu hỏi, mỗi mục kiểm được riêng rẽ và trực tiếp.
- Không đưa vào: mục kiểm tự động được, mục hợp làm entry / exit criteria, mục quá chung chung.
- Checklist mức cao: coverage có thể cao hơn nhưng khả năng lặp lại thấp hơn.

**Lý thuyết** (theo syllabus mục 4.4.3)

- Tester thiết kế, cài đặt và chạy test để phủ các test condition trong một checklist.
- Checklist xây từ kinh nghiệm, hiểu biết về điều quan trọng với người dùng, hoặc hiểu biết vì sao và thế nào phần mềm hỏng.
- Checklist **không nên** chứa:
  - mục kiểm được tự động;
  - mục hợp làm entry criteria hoặc exit criteria hơn;
  - mục quá chung chung.
- Mục checklist thường viết dạng **câu hỏi**; mỗi mục phải kiểm được **riêng rẽ và trực tiếp**; có thể là requirement, thuộc tính giao diện, đặc tính chất lượng hoặc test condition khác.
- Dùng cho cả functional và non-functional (ví dụ 10 heuristic usability của Nielsen).
- Mục checklist giảm hiệu quả dần vì dev học được cách tránh lỗi; cần thêm mục cho defect nghiêm trọng mới; cập nhật định kỳ theo phân tích defect nhưng **không để quá dài**.
- Khi không có test case chi tiết, checklist cho hướng dẫn và một mức nhất quán; checklist mức cao dẫn tới khác biệt giữa các lần test → **coverage có thể cao hơn nhưng khó lặp lại** hơn.

**Giải thích và ví dụ**

| Mục checklist | Tốt hay không | Lý do |
|---|---|---|
| Thông báo lỗi có nói người dùng cần làm gì tiếp không? | Tốt | Câu hỏi, kiểm trực tiếp, người kiểm được |
| Statement coverage có trên 80 % không? | Không | Hợp làm exit criteria, đo tự động |
| Ứng dụng có chạy đúng không? | Không | Quá chung chung |
| Dev có viết sai code không? | Không | Mô tả error, không phải test condition |

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Duy trì checklist ngắn theo loại màn hình (form, danh sách, thanh toán) và checklist non-functional (accessibility, responsive), dùng khi test nhanh tính năng nhỏ.
> - Sau mỗi defect nghiêm trọng lọt ra production, xem có cần thêm một mục checklist không.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Checklist phình to hàng trăm mục, không ai đọc hết; mục cũ không còn tìm ra lỗi nhưng không ai xóa.

**Lưu ý khi thi**

- Checklist chứa **test condition**; danh sách failure / defect là của error guessing (fault attack).
- Mục kiểm tự động được, mục là entry/exit criteria, mục quá chung đều không nên có.
- Checklist mức cao: coverage có thể **cao hơn**, khả năng lặp lại **thấp hơn**.
- Danh sách "best practice usability" dùng để kiểm từng màn hình là checklist-based testing.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu A17 (câu bổ sung), B câu 27, C câu 27; dạng hay gặp: nhận ra checklist-based testing từ tình huống, chọn mục phù hợp nhất để đưa vào checklist, giải thích quan hệ checklist mức cao với coverage và khả năng lặp lại; từ khóa: "checklist", "high-level", "variability", "repeatability", "test conditions".

**Câu 25** · K2 · FL-4.4.3

Which of the following is the BEST item to include in a checklist used for checklist-based testing of a registration form?<br>
*Mục nào sau đây là TỐT NHẤT để đưa vào checklist dùng cho checklist-based testing một form đăng ký?*

a) "Are there zero open critical defects before the release?"<br>
*"Có đúng 0 critical defect còn mở trước khi release không?"*

b) "Is every mandatory field marked so that the user can see that it must be filled in?"<br>
*"Mọi trường bắt buộc có được đánh dấu để người dùng thấy là phải điền không?"*

c) "Does the registration form meet all the needs of its users?"<br>
*"Form đăng ký có đáp ứng mọi nhu cầu của người dùng không?"*

d) "Do all automated unit tests of the form pass in the CI pipeline?"<br>
*"Mọi automated unit test của form có pass trong CI pipeline không?"*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-4.4.3

b) is correct: it is a test condition written as a question that can be checked separately and directly on the form (syllabus 4.4.3).<br>
*b) đúng: đây là một test condition viết dạng câu hỏi, kiểm được riêng rẽ và trực tiếp trên form (syllabus 4.4.3).*

a) is wrong: it is an exit criterion; the syllabus says a checklist should not contain items that are better suited as entry / exit criteria.<br>
*a) sai: đây là exit criterion; syllabus nói checklist không nên chứa mục hợp làm entry / exit criteria hơn.*

c) is wrong: it is too general and cannot be checked directly.<br>
*c) sai: quá chung chung, không kiểm trực tiếp được.*

d) is wrong: it can be checked automatically, so it should not be in the checklist.<br>
*d) sai: mục kiểm tự động được, không nên đưa vào checklist.*

Tip: eliminate by three groups "can be automated · entry/exit criteria · too general"; the remaining option is usually the answer.<br>
*Mẹo: loại theo ba nhóm "tự động được · entry/exit criteria · quá chung"; phương án còn lại thường là đáp án.*

Nguồn: CTFL v4.0.1, mục 4.4.3
</details>

**Câu 26** · K2 · FL-4.4.3

Which of the following statements about checklist-based testing is TRUE?<br>
*Phát biểu nào sau đây về checklist-based testing là ĐÚNG?*

a) The checklist should keep growing so that every defect ever found in the product has its own item.<br>
*Checklist nên tiếp tục dài thêm để mọi defect từng tìm thấy trong sản phẩm đều có một mục riêng.*

b) Checklist items should be formulated as general goals, such as "The system is reliable".<br>
*Các mục checklist nên được viết dưới dạng mục tiêu chung, như "Hệ thống tin cậy".*

c) Checklist items stay equally effective over time, because the same types of defects keep appearing.<br>
*Các mục checklist giữ nguyên hiệu quả theo thời gian, vì cùng các loại defect cứ xuất hiện lại.*

d) High-level checklists may lead to greater coverage but less repeatability.<br>
*Checklist mức cao có thể mang lại coverage lớn hơn nhưng khả năng lặp lại (repeatability) thấp hơn.*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-4.4.3

d) is correct: high-level checklists leave room for the tester's interpretation, so each test run differs slightly: coverage may be greater, repeatability lower (syllabus 4.4.3).<br>
*d) đúng: checklist mức cao để lại chỗ cho tester tự diễn giải, nên mỗi lần test hơi khác nhau: coverage có thể cao hơn, khả năng lặp lại thấp hơn (syllabus 4.4.3).*

a) is wrong: a checklist should be updated based on defect analysis but **should not become too long**.<br>
*a) sai: checklist cần cập nhật theo phân tích defect nhưng **không để quá dài**.*

b) is wrong: items that are too general should not be included; items must be checkable separately and directly.<br>
*b) sai: mục quá chung chung không nên có; mục phải kiểm được riêng rẽ và trực tiếp.*

c) is wrong: checklist items gradually become less effective because developers learn to avoid those errors.<br>
*c) sai: mục checklist giảm hiệu quả dần vì dev học được cách tránh các lỗi đó.*

Tip: remember the pair "greater coverage · less repeatability" for high-level checklists.<br>
*Mẹo: nhớ cặp "greater coverage · less repeatability" của checklist mức cao.*

Nguồn: CTFL v4.0.1, mục 4.4.3
</details>

### FL-4.5.1 (K2) Explain how to write user stories in collaboration — Giải thích cách viết user story cộng tác

**Tóm tắt 30 giây**

- 3 C: **Card** (phương tiện ghi story), **Conversation** (cách phần mềm được dùng), **Confirmation** (acceptance criteria).
- Viết cộng tác từ 3 góc nhìn business, development, testing để có tầm nhìn chung (shared vision).
- Story tốt theo INVEST: Independent, Negotiable, Valuable, Estimable, Small, Testable.

**Lý thuyết** (theo syllabus mục 4.5 và 4.5.1)

- Collaboration-based approach không chỉ phát hiện defect mà còn **tránh defect** (defect avoidance) nhờ cộng tác và giao tiếp.
- User story mô tả một tính năng có giá trị với người dùng hoặc người mua hệ thống.
- **3 C**:
  - **Card**: phương tiện ghi story (thẻ giấy, mục trên board điện tử).
  - **Conversation**: giải thích phần mềm sẽ được dùng thế nào (nói hoặc ghi lại).
  - **Confirmation**: acceptance criteria.
- Mẫu phổ biến: "As a [vai trò], I want [mục tiêu], so that I can [giá trị nghiệp vụ]", kèm acceptance criteria.
- Viết cộng tác có thể dùng brainstorming, mind mapping; kết hợp 3 góc nhìn **business, development, testing** để có tầm nhìn chung về thứ cần giao.
- Story tốt theo **INVEST**: Independent, Negotiable, Valuable, Estimable, Small, Testable.
- Nếu stakeholder không biết test story thế nào: story chưa rõ, chưa phản ánh giá trị với họ, hoặc họ cần hỗ trợ để test.

**Giải thích và ví dụ**

- Story tự đặt: "Là khách hàng đã đăng nhập, tôi muốn lưu sản phẩm vào danh sách yêu thích, để sau này mua lại nhanh".
- Buổi viết story: PO nói giá trị nghiệp vụ, dev hỏi giới hạn số sản phẩm, tester hỏi "khách chưa đăng nhập bấm nút thì sao"; câu trả lời thành acceptance criteria.
- Kiểm INVEST nhanh: story nhỏ đủ làm trong một sprint (Small), có thể ước lượng (Estimable), viết được acceptance test (Testable).

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Tổ chức buổi "Three Amigos" (PO, dev, tester) 30 phút cho mỗi story trước sprint planning.
> - Tester mang sẵn câu hỏi về trường hợp lỗi, giới hạn, quyền truy cập vào buổi trao đổi.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - PO viết story một mình rồi giao xuống, tester chỉ đọc khi bắt đầu test; câu hỏi phát sinh muộn, phải sửa code.
> - Story quá lớn (epic) đội lốt story, không ước lượng được.

**Lưu ý khi thi**

- "Collaborative" là **cùng viết** (business, dev, tester), không phải một bên viết rồi bên kia duyệt.
- Confirmation = acceptance criteria; Conversation = trao đổi cách dùng phần mềm.
- INVEST là thuộc tính của story tốt, không phải định nghĩa của cách viết cộng tác (đề mẫu A câu A18 dùng làm phương án nhiễu).
- Planning poker dùng ước lượng story đã có, không phải để hiểu chung thứ cần giao.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu A18 (câu bổ sung), D câu 28; dạng hay gặp: chọn mô tả đúng nhất về viết user story cộng tác, chọn thực hành giúp cả team có hiểu biết chung về thứ cần giao (phân biệt với planning poker, review, iteration planning); từ khóa: "3 C's", "Card, Conversation, Confirmation", "INVEST", "shared vision".

**Câu 27** · K2 · FL-4.5.1

Which of the following correctly matches the "3 C's" of a user story?<br>
*Phương án nào sau đây ghép đúng "3 C" của một user story?*

a) Card: the acceptance criteria; Conversation: the estimate agreed in planning poker; Confirmation: the approval of the product owner<br>
*Card: acceptance criteria; Conversation: ước lượng thống nhất trong planning poker; Confirmation: sự phê duyệt của product owner*

b) Card: the medium on which the story is described; Conversation: the daily stand-up meeting; Confirmation: the sign-off of the test report<br>
*Card: phương tiện ghi story; Conversation: buổi daily stand-up; Confirmation: việc ký duyệt test report*

c) Card: the medium on which the story is described; Conversation: the explanation of how the software will be used; Confirmation: the acceptance criteria<br>
*Card: phương tiện ghi story; Conversation: phần giải thích phần mềm sẽ được dùng như thế nào; Confirmation: acceptance criteria*

d) Card: the user role in the story; Conversation: the goal of the user; Confirmation: the business value for the user<br>
*Card: vai trò người dùng trong story; Conversation: mục tiêu của người dùng; Confirmation: giá trị nghiệp vụ cho người dùng*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-4.5.1

c) is correct: Card is the medium describing the story (paper card, entry on an electronic board); Conversation explains how the software will be used (spoken or documented); Confirmation is the acceptance criteria (syllabus 4.5.1).<br>
*c) đúng: Card là phương tiện ghi story (thẻ giấy, mục trên board điện tử); Conversation giải thích phần mềm sẽ được dùng thế nào (nói hoặc ghi lại); Confirmation là acceptance criteria (syllabus 4.5.1).*

a) is wrong: Card is not the acceptance criteria; Conversation is not the estimate.<br>
*a) sai: Card không phải acceptance criteria; Conversation không phải ước lượng.*

b) is wrong: Conversation is the discussion of how the software will be used, not the daily stand-up; Confirmation is the acceptance criteria, not the sign-off of a test report.<br>
*b) sai: Conversation là trao đổi về cách dùng phần mềm, không phải daily stand-up; Confirmation là acceptance criteria, không phải ký duyệt báo cáo test.*

d) is wrong: role, goal and business value are the three parts of the **sentence template** "As a…, I want…, so that…", not the 3 C's.<br>
*d) sai: role, goal, business value là ba phần của **mẫu câu** "As a…, I want…, so that…", không phải 3 C.*

Tip: remember "Confirmation = acceptance criteria"; checking only this point eliminates three options.<br>
*Mẹo: nhớ "Confirmation = acceptance criteria"; chỉ cần kiểm điểm này là loại được ba phương án.*

Nguồn: CTFL v4.0.1, mục 4.5.1
</details>

**Câu 28** · K2 · FL-4.5.1

Which of the following BEST describes the collaborative writing of user stories?<br>
*Điều nào sau đây mô tả ĐÚNG NHẤT việc viết user story theo cách cộng tác (collaborative user story writing)?*

a) The product owner writes the user stories and their acceptance criteria, and the testers review them before the iteration starts.<br>
*Product owner viết user story và acceptance criteria, rồi tester review chúng trước khi iteration bắt đầu.*

b) The developers write the user stories so that they satisfy the INVEST criteria, and the testers derive test cases from them after implementation.<br>
*Developer viết user story sao cho thỏa tiêu chí INVEST, và tester lấy test case từ chúng sau khi cài đặt.*

c) The whole team estimates each user story with planning poker, so that everyone agrees on the size of the work.<br>
*Cả nhóm ước lượng từng user story bằng planning poker, để mọi người thống nhất về độ lớn của công việc.*

d) Representatives of business, development and testing write the user stories together, for example using brainstorming and mind mapping, to obtain a shared vision of what should be delivered.<br>
*Đại diện nghiệp vụ, phát triển và kiểm thử cùng viết user story, ví dụ dùng brainstorming và mind mapping, để có tầm nhìn chung về thứ cần bàn giao.*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-4.5.1

d) is correct: collaborative writing uses brainstorming and mind mapping and combines the three perspectives of business, development and testing to obtain a shared vision of what should be delivered (syllabus 4.5.1).<br>
*d) đúng: viết cộng tác dùng brainstorming, mind mapping và kết hợp ba góc nhìn business, development, testing để có tầm nhìn chung về thứ cần giao (syllabus 4.5.1).*

a) is wrong: one side writing and the other reviewing afterwards is a review, not writing together.<br>
*a) sai: một bên viết, bên kia duyệt sau là review, không phải cùng viết.*

b) is wrong: INVEST is the set of criteria for a good story, not a way of writing collaboratively; testers creating tests after implementation also goes against preventing defects early.<br>
*b) sai: INVEST là tiêu chí của story tốt, không phải cách viết cộng tác; tester tạo test sau khi cài đặt cũng trái với tinh thần tránh defect sớm.*

c) is wrong: planning poker is an estimation technique used with stories that already exist.<br>
*c) sai: planning poker là kỹ thuật ước lượng, dùng với story đã có.*

Tip: "collaborative" = **writing together**, with all three perspectives; an option with only one role writing is wrong.<br>
*Mẹo: "collaborative" = **cùng viết**, đủ ba góc nhìn; phương án nào chỉ có một vai trò viết là sai.*

Nguồn: CTFL v4.0.1, mục 4.5.1
</details>

### FL-4.5.2 (K2) Classify the different options for writing acceptance criteria — Phân loại cách viết acceptance criteria

**Tóm tắt 30 giây**

- Acceptance criteria là điều kiện để story được stakeholder chấp nhận, coi như test condition.
- Hai dạng phổ biến: **scenario-oriented** (Given/When/Then) và **rule-oriented** (danh sách gạch đầu dòng, bảng input-output).
- Team được dùng dạng riêng miễn là rõ ràng, không mơ hồ.

**Lý thuyết** (theo syllabus mục 4.5.2)

- Acceptance criteria là các điều kiện mà phần cài đặt user story phải thỏa để stakeholder chấp nhận; có thể coi là **test condition** mà test phải chạy.
- Acceptance criteria thường là kết quả của Conversation.
- Dùng để:
  - xác định phạm vi user story;
  - đạt đồng thuận giữa các stakeholder;
  - mô tả cả kịch bản positive và negative;
  - làm cơ sở cho acceptance testing của user story;
  - lập kế hoạch và ước lượng chính xác.
- Hai dạng phổ biến:
  - **Scenario-oriented**: ví dụ Given/When/Then của BDD (mục 2.1.3).
  - **Rule-oriented**: danh sách gạch đầu dòng để kiểm, hoặc bảng ánh xạ input-output.
- Team có thể dùng dạng tự định nghĩa miễn là rõ ràng, không mơ hồ.

**Giải thích và ví dụ**

| Dạng | Ví dụ cho story "danh sách yêu thích" |
|---|---|
| Scenario-oriented | Given khách đã đăng nhập và đang xem sản phẩm A, When bấm "Yêu thích", Then sản phẩm A xuất hiện trong danh sách yêu thích |
| Rule-oriented (gạch đầu dòng) | Danh sách tối đa 50 sản phẩm · Không có sản phẩm trùng · Khách chưa đăng nhập bấm nút thì chuyển tới trang đăng nhập |
| Rule-oriented (bảng input-output) | Số sản phẩm hiện có 49 → thêm được; 50 → báo "Danh sách đã đầy" |

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Dùng Given/When/Then cho luồng nghiệp vụ (dễ chuyển thành test Gherkin/Cucumber hoặc Playwright BDD), dùng bảng cho quy tắc tính toán nhiều trường hợp.
> - Ghi acceptance criteria ngay trong ticket Jira của story để mọi người cùng nhìn.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Acceptance criteria mơ hồ như "trang tải nhanh", "giao diện thân thiện", không kiểm được.
> - Chỉ có kịch bản positive, thiếu negative.

**Lưu ý khi thi**

- Given/When/Then = **scenario-oriented**; "hệ thống phải…" hoặc danh sách quy tắc = **rule-oriented**.
- "Product-oriented", "process-oriented" không phải dạng có trong syllabus.
- Một câu viết như mã lệnh (IF … THEN …) không phải acceptance criteria tốt vì business không hiểu được.
- Acceptance criteria thuộc về user story (Confirmation), không nằm trong test plan, không phải kết quả retrospective.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 28, B câu 28, C câu 28; dạng hay gặp: cho một đoạn acceptance criteria hỏi thuộc dạng nào, chọn ví dụ đúng dạng, hoặc chọn cách ghi lại acceptance criteria phù hợp; từ khóa: "scenario-oriented", "rule-oriented", "Given/When/Then", "bullet point verification list".

**Câu 29** · K2 · FL-4.5.2

The following acceptance criteria were written for a user story about transferring money between a customer's own accounts:<br>
*Các acceptance criteria sau được viết cho một user story về chuyển tiền giữa các tài khoản của chính khách hàng:*

- The transfer amount must be greater than 0<br>
  *Số tiền chuyển phải lớn hơn 0*

- The transfer amount cannot exceed the available balance of the source account<br>
  *Số tiền chuyển không được vượt quá số dư khả dụng của tài khoản nguồn*

- A transfer to the same account is not allowed<br>
  *Không cho phép chuyển tới chính tài khoản đó*

- A confirmation number is shown after every successful transfer<br>
  *Một mã xác nhận được hiển thị sau mỗi lần chuyển thành công*

In which format are these acceptance criteria written?<br>
*Các acceptance criteria này được viết theo dạng nào?*

a) Scenario-oriented<br>
*Scenario-oriented*

b) Rule-oriented<br>
*Rule-oriented*

c) Process-oriented<br>
*Process-oriented*

d) Risk-oriented<br>
*Risk-oriented*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-4.5.2

b) is correct: a bullet-point verification list of rules is the rule-oriented format (syllabus 4.5.2).<br>
*b) đúng: danh sách gạch đầu dòng các quy tắc cần kiểm (bullet point verification list) là dạng rule-oriented (syllabus 4.5.2).*

a) is wrong: scenario-oriented describes scenarios in Given/When/Then form; there is no scenario here.<br>
*a) sai: scenario-oriented mô tả kịch bản dạng Given/When/Then; ở đây không có kịch bản nào.*

c) is wrong: "process-oriented" is not an acceptance criteria format in the syllabus.<br>
*c) sai: "process-oriented" không phải dạng acceptance criteria trong syllabus.*

d) is wrong: "risk-oriented" is not in the syllabus either; risk is a chapter 5 topic.<br>
*d) sai: "risk-oriented" cũng không có trong syllabus; rủi ro là chủ đề của chương 5.*

Tip: the syllabus has only two formats; an option naming another format is a distractor.<br>
*Mẹo: syllabus chỉ có hai dạng; phương án có tên dạng khác là nhiễu.*

Nguồn: CTFL v4.0.1, mục 4.5.2
</details>

**Câu 30** · K2 · FL-4.5.2

Which of the following is NOT a purpose of acceptance criteria?<br>
*Điều nào sau đây KHÔNG phải là mục đích của acceptance criteria?*

a) To define the scope of the user story<br>
*Xác định phạm vi của user story*

b) To reach consensus among the stakeholders<br>
*Đạt đồng thuận giữa các stakeholder*

c) To describe both positive and negative scenarios<br>
*Mô tả cả kịch bản positive và negative*

d) To specify the order in which developers implement the code modules<br>
*Quy định thứ tự developer cài đặt các module code*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-4.5.2

d) is correct: syllabus 4.5.2 lists the purposes: define the scope of the story, reach consensus among stakeholders, describe positive and negative scenarios, serve as a basis for acceptance testing, allow accurate planning and estimation; the order of implementing modules is not in the list.<br>
*d) đúng: syllabus 4.5.2 liệt kê các mục đích: xác định phạm vi story, đạt đồng thuận giữa stakeholder, mô tả kịch bản positive và negative, làm cơ sở cho acceptance testing, giúp lập kế hoạch và ước lượng chính xác; thứ tự cài đặt module không nằm trong danh sách.*

a), b), c) are wrong because they are all purposes in the syllabus.<br>
*a), b), c) sai vì đều là mục đích có trong syllabus.*

Tip: acceptance criteria are about **what** must be achieved from the stakeholders' perspective, not **how** developers organize the code.<br>
*Mẹo: acceptance criteria nói về **cái gì** phải đạt từ góc nhìn stakeholder, không nói **cách** dev tổ chức code.*

Nguồn: CTFL v4.0.1, mục 4.5.2
</details>

### FL-4.5.3 (K3) Use acceptance test-driven development (ATDD) to derive test cases — Áp dụng ATDD để tạo test case

**Tóm tắt 30 giây**

- Test-first: specification workshop → tạo test case từ acceptance criteria → cài đặt story.
- Thứ tự viết test: positive → negative → non-functional.
- Test phủ mọi đặc điểm của story, không vượt ra ngoài story; viết theo định dạng framework hỗ trợ thì thành executable requirement.

**Luồng ATDD** (theo syllabus 4.5.3)

```mermaid
flowchart LR
    US["User story"] --> SW["Specification workshop: business, dev, tester"]
    SW --> AC["Acceptance criteria rõ ràng, hết mơ hồ"]
    AC --> P["Test positive"]
    P --> N["Test negative"]
    N --> NF["Test non-functional"]
    NF --> IMP["Dev cài đặt story và tự động hóa test"]
    IMP --> EXE["Acceptance test chạy được: executable requirement"]
```

- Điểm cần nhớ: toàn bộ test được tạo **trước** bước cài đặt; mũi tên từ "Acceptance criteria" sang test là nơi dùng các kỹ thuật ở mục 4.2–4.4 (ví dụ BVA cho giới hạn số lượng).

**Lý thuyết** (theo syllabus mục 4.5.3, liên hệ 2.1.3)

- ATDD là cách tiếp cận **test-first**: test case tạo **trước** khi cài đặt user story.
- Test case do các thành viên có góc nhìn khác nhau tạo (khách hàng, dev, tester); có thể chạy tay hoặc tự động.
- Bước 1: **specification workshop**: phân tích, thảo luận, viết user story và acceptance criteria (nếu chưa có); giải quyết chỗ thiếu, mơ hồ, defect của story.
- Bước 2: tạo test case (cả team hoặc tester); test dựa trên acceptance criteria, có thể coi là **ví dụ** về cách phần mềm hoạt động (example và test thường dùng thay cho nhau).
- Khi thiết kế có thể dùng kỹ thuật ở mục 4.2, 4.3, 4.4.
- Thứ tự thường gặp: test **positive** trước (luồng đúng, không ngoại lệ), sau đó **negative**, cuối cùng **non-functional** (performance efficiency, usability…).
- Test viết bằng ngôn ngữ stakeholder hiểu được, thường là câu tự nhiên gồm precondition (nếu có), input, postcondition.
- Test phải phủ **mọi đặc điểm** của user story và **không vượt ra ngoài** story; không có hai test mô tả cùng một đặc điểm.
- Nếu viết theo định dạng framework automation hỗ trợ, dev tự động hóa khi cài tính năng; acceptance test trở thành **executable requirement**.

**Giải thích và ví dụ**

Bài mẫu. User story (tự đặt): "Là khách hàng đã đăng nhập, tôi muốn lưu sản phẩm vào danh sách yêu thích, để sau này mua lại nhanh."

Bước 1, specification workshop (PO, dev, tester) chốt acceptance criteria:

- AC1: Trên trang sản phẩm, bấm "Yêu thích" thì sản phẩm được thêm vào danh sách yêu thích.
- AC2: Bấm lại "Yêu thích" với sản phẩm đã có thì bỏ sản phẩm khỏi danh sách (không tạo bản trùng).
- AC3: Danh sách tối đa 50 sản phẩm; thêm sản phẩm thứ 51 thì báo "Danh sách đã đầy".
- AC4: Khách chưa đăng nhập bấm "Yêu thích" thì được chuyển tới trang đăng nhập.
- Chỗ mơ hồ đã giải quyết trong workshop: "thêm sản phẩm đã có thì sao" → thành AC2.

Bước 2, viết test positive trước:

- TC1 (AC1): Given khách đã đăng nhập, danh sách đang có 0 sản phẩm, When mở trang sản phẩm A và bấm "Yêu thích", Then danh sách có 1 sản phẩm là A.
- TC2 (AC2): Given danh sách đang có A, When bấm "Yêu thích" ở trang A, Then A bị bỏ khỏi danh sách và danh sách còn 0 sản phẩm.

Bước 3, viết test negative, dùng BVA cho giới hạn 50 (kỹ thuật mục 4.2.2):

- TC3 (AC3, biên hợp lệ): Given danh sách có 49 sản phẩm, When thêm sản phẩm mới, Then danh sách có 50 sản phẩm.
- TC4 (AC3, biên không hợp lệ): Given danh sách có 50 sản phẩm, When thêm sản phẩm mới, Then thấy "Danh sách đã đầy" và danh sách vẫn 50.
- TC5 (AC4): Given khách chưa đăng nhập, When bấm "Yêu thích" ở trang A, Then được chuyển tới trang đăng nhập và không có gì được lưu.

Bước 4, non-functional (nếu story hoặc AC có nêu; ví dụ này không có AC non-functional nên không thêm).

Bước 5, rà lại theo quy tắc của syllabus:

| Test case | AC1 | AC2 | AC3 | AC4 |
|---|---|---|---|---|
| TC1 | X | | | |
| TC2 | | X | | |
| TC3 | | | X | |
| TC4 | | | X | |
| TC5 | | | | X |

- Mọi AC có ít nhất 1 test: 4 / 4 AC = **100 %** (diễn giải: syllabus không định nghĩa công thức coverage cho ATDD; đếm % acceptance criteria có test là cách đo thực tế).
- TC3 và TC4 cùng thuộc AC3 nhưng kiểm hai đặc điểm khác nhau (còn chỗ và đã đầy), nên không vi phạm quy tắc "không có hai test mô tả cùng một đặc điểm".
- Loại các test vượt phạm vi: "chia sẻ danh sách yêu thích qua mạng xã hội", "đổi giao diện sang tối" không thuộc story nên không viết.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Viết acceptance test dạng Gherkin ngay trong buổi refinement, dev dùng chúng làm định nghĩa "done"; automation bằng Cucumber, SpecFlow hoặc Playwright theo từng scenario.
> - Gắn tag AC vào từng test để báo cáo traceability tự động.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - ATDD bị làm ngược: code xong mới viết acceptance test, mất lợi ích test-first.
> - Tester tự thêm test ngoài phạm vi story (tương thích trình duyệt, đa ngôn ngữ) vào bộ acceptance test của story, làm story không bao giờ "done".

**Lưu ý khi thi**

- Đáp án đúng là test **gắn trực tiếp** với acceptance criteria đã cho; test về chức năng, vai trò, đặc tính không có trong story / AC là sai, dù hợp lý ngoài thực tế.
- Kiểm AC về quyền của vai trò X thì test phải dùng vai trò X, không phải vai trò khác.
- Thứ tự trong ATDD: positive → negative → non-functional.
- Specification workshop là bước đầu tiên; test được tạo trước khi cài đặt.
- Một test có thể phủ nhiều AC; câu hỏi "best example" thường thưởng cho test phủ đúng và đủ AC trong phạm vi story.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 29, B câu 29, C câu 29, D câu 29; dạng hay gặp: cho user story và acceptance criteria, chọn test case tốt nhất (phủ đúng AC, đúng vai trò) hoặc chọn test case **không** liên quan tới story; từ khóa: "acceptance test-driven development", "BEST example of a test case", "NOT relevant", "acceptance criteria".

**Câu 31** · K3 · FL-4.5.3

A team uses ATDD for the following user story:<br>
*Một nhóm dùng ATDD cho user story sau:*

> As a registered library member, I want to renew a borrowed book online, so that I can keep it longer without visiting the library.<br>
> *Là một thành viên thư viện đã đăng ký, tôi muốn gia hạn trực tuyến một cuốn sách đang mượn, để có thể giữ sách lâu hơn mà không phải tới thư viện.*

Acceptance criteria:<br>
*Acceptance criteria:*

- AC1: A book can be renewed at most two times.<br>
  *AC1: Một cuốn sách được gia hạn tối đa hai lần.*

- AC2: A book reserved by another member cannot be renewed; the message "Reserved by another member" is shown.<br>
  *AC2: Sách đã được thành viên khác đặt trước thì không gia hạn được; thông báo "Reserved by another member" được hiển thị.*

- AC3: After a successful renewal, the due date is extended by 14 days from the current due date.<br>
  *AC3: Sau khi gia hạn thành công, ngày hết hạn được lùi thêm 14 ngày tính từ ngày hết hạn hiện tại.*

Which of the following is the BEST example of an ATDD test case for this user story?<br>
*Điều nào sau đây là ví dụ TỐT NHẤT về một test case ATDD cho user story này?*

a) Given a member has a book due on 10 May that has been renewed 0 times and is not reserved, when the member renews it online, then the new due date is 24 May and the renewal count is 1.<br>
*Given một thành viên có cuốn sách hết hạn ngày 10/5, đã gia hạn 0 lần và không bị đặt trước, when thành viên gia hạn trực tuyến, then ngày hết hạn mới là 24/5 và số lần gia hạn là 1.*

b) Given a visitor who is not registered, when the visitor tries to renew a book, then the login page is displayed.<br>
*Given một khách chưa đăng ký, when khách cố gia hạn một cuốn sách, then trang đăng nhập được hiển thị.*

c) Given a member has a book that has already been renewed two times and is not reserved, when the member renews it online, then the due date is extended by 14 days.<br>
*Given một thành viên có cuốn sách đã gia hạn hai lần và không bị đặt trước, when thành viên gia hạn trực tuyến, then ngày hết hạn được lùi thêm 14 ngày.*

d) Given a member is at the library counter, when the member borrows a new book, then the due date is set to 28 days from today.<br>
*Given một thành viên đang ở quầy thư viện, when thành viên mượn một cuốn sách mới, then ngày hết hạn được đặt là 28 ngày kể từ hôm nay.*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K3 · FL-4.5.3

a) is correct: the test is tied directly to AC3 (10 May + 14 days = 24 May) and AC1 (counting renewals), with clear preconditions, inputs and postconditions in language the stakeholders understand (syllabus 4.5.3).<br>
*a) đúng: test gắn trực tiếp với AC3 (10 May + 14 ngày = 24 May) và AC1 (đếm số lần gia hạn), có precondition, input, postcondition rõ ràng bằng ngôn ngữ stakeholder hiểu (syllabus 4.5.3).*

b) is wrong: an unregistered visitor is outside the role of the story, and no AC mentions login; ATDD tests do not go beyond the story.<br>
*b) sai: khách chưa đăng ký nằm ngoài vai trò của story và không có AC nào nói về đăng nhập; ATDD không viết test vượt ra ngoài story.*

c) is wrong: according to AC1 a third renewal must be refused; the expected result of this test contradicts AC1.<br>
*c) sai: theo AC1, lần gia hạn thứ ba phải bị từ chối; kết quả mong đợi của test này mâu thuẫn với AC1.*

d) is wrong: borrowing a book at the counter is a different function, not part of the online renewal story.<br>
*d) sai: mượn sách tại quầy là chức năng khác, không thuộc story gia hạn trực tuyến.*

Tip: check each option with two questions: "is it tied to an AC?" and "is the expected result correct for that AC?".<br>
*Mẹo: kiểm từng phương án theo hai câu hỏi: "có gắn với AC nào không?" và "kết quả mong đợi có đúng với AC đó không?".*

Nguồn: CTFL v4.0.1, mục 4.5.3
</details>

**Câu 32** · K3 · FL-4.5.3

A team uses ATDD for the following user story:<br>
*Một nhóm dùng ATDD cho user story sau:*

> As an online shopper, I want to filter products by customer rating, so that I can quickly find well-reviewed products.<br>
> *Là một người mua hàng trực tuyến, tôi muốn lọc sản phẩm theo đánh giá của khách hàng, để nhanh chóng tìm được sản phẩm được đánh giá tốt.*

Acceptance criteria:<br>
*Acceptance criteria:*

- AC1: The shopper can choose a filter "N stars and up", where N is 1, 2, 3 or 4.<br>
  *AC1: Người mua có thể chọn bộ lọc "N sao trở lên", với N là 1, 2, 3 hoặc 4.*

- AC2: With a filter applied, only products whose average rating is greater than or equal to N are shown.<br>
  *AC2: Khi áp dụng bộ lọc, chỉ hiển thị các sản phẩm có điểm đánh giá trung bình lớn hơn hoặc bằng N.*

- AC3: Products without any rating are not shown when a filter is applied.<br>
  *AC3: Sản phẩm chưa có đánh giá nào không được hiển thị khi áp dụng bộ lọc.*

- AC4: Removing the filter shows all products again.<br>
  *AC4: Bỏ bộ lọc thì mọi sản phẩm lại được hiển thị.*

Which of the following test cases is NOT relevant for this user story?<br>
*Test case nào sau đây KHÔNG liên quan tới user story này?*

a) Choose "4 stars and up"; a product rated 4.0 is shown and a product rated 3.9 is not shown.<br>
*Chọn "4 sao trở lên"; một sản phẩm được đánh giá 4.0 được hiển thị và một sản phẩm được đánh giá 3.9 không được hiển thị.*

b) Choose "2 stars and up"; a product that has no rating yet is not shown.<br>
*Chọn "2 sao trở lên"; một sản phẩm chưa có đánh giá nào không được hiển thị.*

c) Write a 5-star review for a purchased product; the average rating of the product is updated.<br>
*Viết một đánh giá 5 sao cho một sản phẩm đã mua; điểm đánh giá trung bình của sản phẩm được cập nhật.*

d) Apply "3 stars and up" and then remove the filter; all products are shown again.<br>
*Áp dụng "3 sao trở lên" rồi bỏ bộ lọc; mọi sản phẩm lại được hiển thị.*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · FL-4.5.3

c) is correct: writing a review and updating the average rating is a different function, not part of the rating filter story and not tied to any AC; ATDD tests must not go beyond the story (syllabus 4.5.3).<br>
*c) đúng: viết review và cập nhật điểm trung bình là một chức năng khác, không có trong story lọc theo rating và không gắn với AC nào; test ATDD không được vượt ra ngoài story (syllabus 4.5.3).*

a) is wrong (that is, the test is relevant): it checks AC1 and AC2, using BVA around the 4.0 threshold.<br>
*a) sai (tức là test có liên quan): kiểm AC1 và AC2, dùng BVA quanh ngưỡng 4.0.*

b) is wrong (relevant): it checks AC3.<br>
*b) sai (có liên quan): kiểm AC3.*

d) is wrong (relevant): it checks AC4.<br>
*d) sai (có liên quan): kiểm AC4.*

Tip: for a "NOT relevant" question, look for the option that cannot be mapped to any AC.<br>
*Mẹo: với câu "NOT relevant", tìm phương án không ánh xạ được vào AC nào.*

Nguồn: CTFL v4.0.1, mục 4.5.3
</details>

**Câu 33** · K3 · FL-4.5.3

A team uses ATDD for the following user story:<br>
*Một nhóm dùng ATDD cho user story sau:*

> As a frequent flyer, I want to use my miles to upgrade to business class, so that I can travel more comfortably.<br>
> *Là một khách bay thường xuyên, tôi muốn dùng dặm bay để nâng hạng lên business class, để có thể đi lại thoải mái hơn.*

Acceptance criteria:<br>
*Acceptance criteria:*

- AC1: An upgrade costs 20,000 miles.<br>
  *AC1: Một lần nâng hạng tốn 20,000 dặm.*

- AC2: A member with fewer than 20,000 miles sees the message "Not enough miles" and the balance does not change.<br>
  *AC2: Thành viên có ít hơn 20,000 dặm thấy thông báo "Not enough miles" và số dư không đổi.*

- AC3: After a successful upgrade, the miles balance is reduced by 20,000.<br>
  *AC3: Sau khi nâng hạng thành công, số dư dặm giảm 20,000.*

The team applies 2-value boundary value analysis to the miles balance, at the boundary between "not enough miles" and "upgrade possible". Which pair of acceptance tests is the BEST?<br>
*Nhóm áp dụng 2-value boundary value analysis cho số dư dặm, tại ranh giới giữa "không đủ dặm" và "nâng hạng được". Cặp acceptance test nào là TỐT NHẤT?*

a) Balance 19,999: "Not enough miles" is shown and the balance stays 19,999. Balance 20,000: the upgrade is confirmed and the balance becomes 0.<br>
*Số dư 19,999: hiển thị "Not enough miles" và số dư vẫn là 19,999. Số dư 20,000: nâng hạng được xác nhận và số dư thành 0.*

b) Balance 20,000: the upgrade is confirmed and the balance stays 20,000. Balance 20,001: the upgrade is confirmed and the balance becomes 1.<br>
*Số dư 20,000: nâng hạng được xác nhận và số dư vẫn là 20,000. Số dư 20,001: nâng hạng được xác nhận và số dư thành 1.*

c) Balance 10,000: "Not enough miles" is shown and the balance stays 10,000. Balance 30,000: the upgrade is confirmed and the balance becomes 10,000.<br>
*Số dư 10,000: hiển thị "Not enough miles" và số dư vẫn là 10,000. Số dư 30,000: nâng hạng được xác nhận và số dư thành 10,000.*

d) Balance 19,999: "Not enough miles" is shown and the balance stays 19,999. Balance 20,001: the upgrade is confirmed and the balance becomes 1.<br>
*Số dư 19,999: hiển thị "Not enough miles" và số dư vẫn là 19,999. Số dư 20,001: nâng hạng được xác nhận và số dư thành 1.*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K3 · FL-4.5.3

Partitions of the miles balance: {..., 19 999} "not enough" · {20 000, ...} "upgrade possible"; the two boundary values at the border are 19 999 and 20 000 (syllabus 4.2.2, used in ATDD according to 4.5.3).<br>
*Partition của số dặm: {..., 19 999} "không đủ" · {20 000, ...} "nâng hạng được"; hai boundary value ở ranh giới là 19 999 và 20 000 (syllabus 4.2.2, dùng trong ATDD theo 4.5.3).*

a) is correct: it covers exactly the two boundaries, and the expected results match AC2 (balance unchanged) and AC3 (20 000 − 20 000 = 0).<br>
*a) đúng: phủ đúng hai biên, kết quả mong đợi khớp AC2 (số dư không đổi) và AC3 (20 000 − 20 000 = 0).*

b) is wrong: after the upgrade the balance must drop by 20 000 (to 0), not stay 20 000; and 20 001 is not a boundary value.<br>
*b) sai: sau khi nâng hạng số dư phải giảm 20 000 (thành 0), không giữ nguyên 20 000; và 20 001 không phải boundary value.*

c) is wrong: this is EP (one value inside each partition), not BVA; the expected results are correct.<br>
*c) sai: đây là EP (một giá trị giữa mỗi partition), không phải BVA; kết quả mong đợi thì đúng.*

d) is wrong: 20 001 is not a boundary value; the boundary of the "upgrade possible" partition is 20 000.<br>
*d) sai: 20 001 không phải boundary value; biên của partition "nâng hạng được" là 20 000.*

Tip: ATDD allows the techniques of sections 4.2–4.4; check both the **input values** (on the boundary or not) and the **expected results** (matching the AC or not).<br>
*Mẹo: ATDD cho phép dùng kỹ thuật ở mục 4.2–4.4; kiểm cả **giá trị input** (đúng biên chưa) lẫn **kết quả mong đợi** (đúng AC chưa).*

Nguồn: CTFL v4.0.1, mục 4.5.3
</details>

## Bảng tổng hợp coverage

| Kỹ thuật | Coverage item | Công thức (× 100 %) | Mục syllabus |
|---|---|---|---|
| Equivalence partitioning | Partition (kể cả invalid) | partition đã chạm / tổng partition | 4.2.1 |
| Each Choice | Mỗi partition của mỗi tập partition | partition đã chạm / tổng partition của mọi tập | 4.2.1 |
| 2-value BVA | Boundary value (biên + hàng xóm ở partition kề) | boundary value đã test / tổng boundary value | 4.2.2 |
| 3-value BVA | Boundary value và hai hàng xóm | (biên + hàng xóm) đã test / tổng (biên + hàng xóm) | 4.2.2 |
| Decision table | Cột có tổ hợp điều kiện khả thi | cột đã chạy / tổng cột khả thi | 4.2.3 |
| All states | Trạng thái | trạng thái đã qua / tổng trạng thái | 4.2.4 |
| Valid transitions (0-switch) | Transition hợp lệ | transition hợp lệ đã chạy / tổng transition hợp lệ | 4.2.4 |
| All transitions | Mọi ô trong state table | (hợp lệ đã chạy + không hợp lệ đã thử) / tổng hợp lệ và không hợp lệ | 4.2.4 |
| Statement | Executable statement | câu lệnh đã chạy / tổng câu lệnh thực thi được | 4.3.1 |
| Branch | Branch (cả conditional và unconditional) | branch đã chạy / tổng branch | 4.3.2 |

- Quan hệ cần nhớ: 100 % branch ⇒ 100 % statement; 100 % all transitions ⇒ 100 % valid transitions ⇒ 100 % all states; 3-value BVA chặt hơn 2-value BVA.
