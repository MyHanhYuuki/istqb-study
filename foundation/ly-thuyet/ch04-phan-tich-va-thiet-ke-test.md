# Chương 4: Test Analysis and Design

Các kỹ thuật thiết kế test (black-box, white-box, experience-based, collaboration-based) và cách tính coverage của từng kỹ thuật, chương nặng nhất của đề CTFL.

- **Số câu trong đề**: 11 (K1 0 · K2 6 · K3 5) theo Exam Structure Tables v1.21
- **Thời lượng học theo syllabus**: 390 phút
- **Learning objective**: FL-4.1.1 → FL-4.5.3 (14 LO, trong đó 5 LO K3)
- **Nguồn**: syllabus v4.0.1 chương 4 (mục 4.1–4.5); đề mẫu A–D
- **Trọng tâm**: 5 câu K3 là bài tính (EP, BVA, decision table, state transition, ATDD); trong 40 câu chính của mỗi đề mẫu A–D, mỗi LO K3 có đúng 1 câu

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

**Đề hay cho**

- Đề mẫu A câu 19: chọn đặc điểm đúng của nhóm experience-based giữa các đặc điểm của các nhóm khác.
- Đề mẫu B câu 19: so sánh decision table testing (black-box) với branch testing (white-box) qua nguồn sinh test và thời điểm tạo được test.
- Đề mẫu C câu 19: khác biệt chính giữa black-box và experience-based (đáp án xoay quanh test basis, không phải test level hay SDLC).
- Đề mẫu D câu 19: cho một requirement có quy tắc nghiệp vụ và ngưỡng tiền, hỏi nhóm kỹ thuật phù hợp nhất.
- Từ khóa: "specification-based", "structure-based", "internal structure", "knowledge and experience", "complementary".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Dự án thường trộn cả ba: black-box để có bộ test chính từ requirement, white-box (coverage tool như Istanbul, JaCoCo) để xem test còn bỏ sót nhánh nào, experience-based để bổ sung bằng một vài phiên exploratory trước release.
- Tester manual chủ yếu dùng black-box và experience-based; white-box thường do dev hoặc SDET làm qua unit test.

**Thực tế hay gặp**

- Nhầm "test UI" là black-box và "test API" là white-box: thật ra test API theo đặc tả (OpenAPI) vẫn là black-box.
- Chỉ dựa vào kinh nghiệm, không có kỹ thuật nào có hệ thống, nên không trả lời được câu "đã test đủ chưa".

**Lưu ý khi thi**

- Nhóm thứ tư "risk-based test technique" không có trong phân loại của syllabus; gặp lựa chọn này thì loại (đề mẫu D câu 19 dùng làm phương án nhiễu).
- Black-box và experience-based dùng được ở mọi test level và mọi SDLC; khác biệt chính là **test basis**.
- "Test case chỉ tạo được sau khi có design / code" là đặc điểm white-box; "test vẫn dùng được khi cài đặt đổi" là đặc điểm black-box.
- "Anticipation of defects" (đoán trước defect) là error guessing, không phải branch testing.

### FL-4.2.1 (K3) Use equivalence partitioning to derive test cases — Áp dụng phân vùng tương đương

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

**Đề hay cho**

- Đề mẫu A câu 20: hai tham số có ràng buộc lẫn nhau, hỏi số test tối thiểu để phủ mọi valid partition (Each Choice có ràng buộc).
- Đề mẫu B câu 20: partition không phải khoảng liền (chia theo "mỗi lần thứ 10", "mỗi lần thứ 20"), chọn bộ input đạt EP coverage cao nhất.
- Đề mẫu C câu 20: PIN có hai biến (độ dài, số chữ số khác nhau), chọn bộ dữ liệu phủ đủ partition, kể cả "quá ngắn" và "quá dài".
- Đề mẫu D câu 20: đã có vài test, chọn 2 bộ dữ liệu cần thêm để phủ hết valid partition còn thiếu (chọn 2 đáp án).
- Từ khóa: "equivalence partition coverage", "minimal number of test cases", "valid partitions", "each choice".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Viết partition thành bảng ngay trong test design (cột: tham số · partition · valid/invalid · giá trị đại diện), dễ review và dễ trace về requirement.
- Với nhiều tham số, bắt đầu bằng Each Choice cho bộ smoke, sau đó dùng pairwise (tool như PICT) cho bộ hồi quy; pairwise nằm ngoài syllabus CTFL.
- Tham số hóa test automation (data-driven) theo bảng partition, mỗi dòng là một partition.

**Thực tế hay gặp**

- Bỏ quên invalid partition "không phải số", "rỗng", "có khoảng trắng" vì đặc tả không nói tới.
- Gộp hai invalid partition khác cách xử lý (quá nhỏ và quá lớn) thành một "invalid", nên thiếu test.
- Đưa nhiều giá trị invalid vào cùng một test: lỗi đầu tiên chặn luôn, không biết giá trị invalid thứ hai có được xử lý đúng không.

**Lưu ý khi thi**

- Invalid partition **có tính** vào coverage EP (syllabus mục 4.2.1); câu hỏi chỉ hỏi "valid partitions" thì mới bỏ invalid ra.
- Hai giá trị cùng partition chỉ tính 1 coverage item; bẫy hay gặp là đếm số test thay vì đếm partition.
- "Quá ngắn" và "quá dài" là hai invalid partition riêng (đề mẫu C câu 20).
- Each Choice không yêu cầu tổ hợp: số test tối thiểu thường bằng số partition của tập lớn nhất, trừ khi có ràng buộc.
- Partition có thể là tập rời rạc, không có thứ tự (ví dụ loại ghế), lúc đó dùng được EP nhưng không dùng được BVA.

### FL-4.2.2 (K3) Use boundary value analysis to derive test cases — Áp dụng phân tích giá trị biên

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

**Đề hay cho**

- Đề mẫu A câu 21: thang điểm chia nhiều partition liền nhau, cho sẵn bộ test, tính % coverage 2-value.
- Đề mẫu A câu A15 (câu bổ sung): partition chỉ gồm một giá trị ở giữa, tìm tập input tối thiểu cho 3-value.
- Đề mẫu B câu 21: đã đạt 100 % 2-value, hỏi cần thêm giá trị nào để đạt 100 % 3-value.
- Đề mẫu C câu 21: quy tắc viết dạng IF với OR, chọn bộ input đạt coverage 2-value cao nhất.
- Đề mẫu D câu 21: khoảng nhiệt độ hợp lệ có 2 đầu, chọn bộ input đạt coverage 2-value cao nhất.
- Từ khóa: "2-value", "3-value", "boundary value coverage", "highest level of coverage", "MINIMAL set".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Gộp EP và BVA trong cùng một bảng: mỗi partition một dòng, thêm cột min, max, hàng xóm.
- Hỏi lại BA/PO mọi chữ "từ", "đến", "trên", "dưới", "vượt quá" trong requirement, vì đây là chỗ hay hiểu khác nhau (có bao gồm biên hay không).
- Với số thực (tiền, cân nặng), thống nhất bước nhảy nhỏ nhất (ví dụ 0,01) trước khi chọn hàng xóm.

**Thực tế hay gặp**

- Lỗi off-by-one: code viết `>` thay cho `>=`, chỉ lộ ra đúng tại biên.
- Requirement "trên 100 USD" bị dev hiểu là ≥ 100, tester hiểu là > 100; BVA buộc phải làm rõ.
- Biên ẩn không ghi trong đặc tả (giới hạn độ dài cột database, giới hạn kiểu int) gây lỗi ở giá trị rất lớn.

**Lưu ý khi thi**

- Đếm boundary value của **mọi** partition, cả invalid partition; partition vô hạn chỉ có một biên.
- Ở 2-value, hàng xóm phải thuộc **partition kề**; ở 3-value, hai hàng xóm có thể cùng partition với biên.
- 3-value: liệt kê theo từng biên rồi **bỏ trùng** trước khi đếm; tổng số coverage item là số giá trị khác nhau.
- Partition một phần tử (ví dụ chỉ {12}): biên min và max trùng nhau, chỉ là một giá trị.
- Giá trị nằm giữa partition (ví dụ 150 trong 101–199) không phải coverage item của BVA, không làm tăng coverage BVA.
- Đọc kỹ dấu so sánh trong đề (`<`, `≤`, "inclusive", "exceeds") trước khi chia partition; sai bước này là sai cả bài.

### FL-4.2.3 (K3) Use decision table testing to derive test cases — Áp dụng bảng quyết định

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

**Đề hay cho**

- Đề mẫu A câu 22: so bảng với mô tả tính năng, tìm rule mô tả tình huống không thể xảy ra (hành động không khớp đặc tả).
- Đề mẫu B câu 22: bảng extended-entry theo khoảng số, cho sẵn 5 test case, tính % coverage (có test trùng cột).
- Đề mẫu C câu 22: chọn dữ liệu test chứng minh bảng có rule mâu thuẫn (phân biệt mâu thuẫn với thiếu).
- Đề mẫu D câu 22: bảng extended-entry theo tuổi, kinh nghiệm, đăng ký; hỏi test case nào khi thêm vào sẽ tăng coverage.
- Từ khóa: "decision table coverage", "contradiction", "impossible situation", "increase the coverage", "feasible".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Dựng decision table bằng spreadsheet khi requirement có từ 3 điều kiện trở lên, rồi gửi BA xác nhận; thường lộ ra vài tổ hợp BA chưa nghĩ tới.
- Khi số điều kiện lớn, dùng bảng thu gọn cho bộ test chính và chọn thêm các cột rủi ro cao từ bảng đầy đủ.
- Trong automation, mỗi cột thành một dòng dữ liệu của test tham số hóa.

**Thực tế hay gặp**

- Requirement viết dạng đoạn văn nhiều "nếu… thì…", dev cài theo thứ tự if-else nên một tổ hợp rơi vào nhánh sai.
- Quên tổ hợp "không thỏa điều kiện nào" (cột toàn F), hệ thống không có hành động mặc định.

**Lưu ý khi thi**

- Coverage item là **cột khả thi**, không phải số test case; hai test rơi vào cùng cột chỉ tính một.
- Cột không khả thi (N/A) không nằm trong mẫu số.
- Bảng có n điều kiện Boolean thì bảng đầy đủ có 2ⁿ cột; đây là lý do số rule tăng theo hàm mũ.
- Extended-entry: trước khi xếp test vào cột, xác định giá trị thuộc khoảng nào (ví dụ 66 tuổi thuộc "> 65").
- Mâu thuẫn = một tổ hợp khớp nhiều cột với hành động khác nhau; tổ hợp không khớp cột nào là thiếu, không phải mâu thuẫn.
- "–" là điều kiện không ảnh hưởng kết quả; "N/A" là không khả thi; không đổi nghĩa hai ký hiệu này.

### FL-4.2.4 (K3) Use state transition testing to derive test cases — Áp dụng kiểm thử chuyển trạng thái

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

**Đề hay cho**

- Đề mẫu A câu 23: cho sơ đồ, hỏi số test tối thiểu đạt valid transitions coverage (nhiều transition không thể cùng một test).
- Đề mẫu B câu 23: sơ đồ có guard theo biến đếm, chọn chuỗi event đạt valid transitions coverage cao nhất; có phương án chuỗi không khả thi.
- Đề mẫu C câu 23: hỏi số test tối thiểu để đạt 100 % valid transitions coverage.
- Đề mẫu D câu 23: cho state table, chọn chuỗi event đạt valid transitions coverage cao nhất; có phương án gửi event sau trạng thái kết thúc.
- Từ khóa: "valid transitions coverage", "0-switch", "MINIMUM number of test cases", "highest coverage", "sequence of events".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Vẽ state diagram cho mọi đối tượng có "trạng thái" trong nghiệp vụ (đơn hàng, ticket, tài khoản, thanh toán) và review cùng dev; thường phát hiện transition dev cho phép nhưng nghiệp vụ không cho.
- Test invalid transition ở tầng API dễ hơn UI, vì UI thường ẩn nút; gọi API trực tiếp mới lộ lỗi cho phép chuyển trạng thái sai.

**Thực tế hay gặp**

- Đơn hàng đã hủy vẫn bấm "thanh toán" được qua API vì backend không kiểm tra trạng thái hiện tại.
- Bấm nút hai lần liên tiếp (double submit) tạo hai transition, ví dụ trừ tiền hai lần.

**Lưu ý khi thi**

- Đếm transition theo **cạnh**, không theo tên event: cùng event từ hai trạng thái khác nhau là hai transition khác nhau (giải thích đề mẫu D câu 23).
- Đi lại cùng một transition không tăng coverage.
- Tìm số test tối thiểu: đếm các transition **không thể nằm chung một test** (thường là các transition vào trạng thái kết thúc, hoặc các nhánh loại trừ nhau); đó là cận dưới.
- Chuỗi có event sau trạng thái kết thúc, hoặc vi phạm guard, là chuỗi không khả thi.
- Valid transitions còn gọi 0-switch coverage.
- All transitions dựa trên **state table** (có ô trống), valid transitions dựa trên sơ đồ hoặc các ô có giá trị.

### FL-4.3.1 (K2) Explain statement testing — Giải thích kiểm thử câu lệnh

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

**Đề hay cho**

- Đề mẫu A câu 24: đạt 100 % statement coverage thì hệ quả nào đúng (câu lệnh chứa defect đã được chạy; không phải mọi path, mọi tổ hợp input).
- Đề mẫu B câu 24: hai test có statement coverage riêng lẻ cộng lại vượt 100 %, suy ra điều chắc chắn đúng (phải có câu lệnh chạy chung).
- Đề mẫu D câu 24: bộ 3 test đạt 100 % statement coverage, chọn phát biểu đúng (không suy ra branch coverage, không suy ra bỏ được một test).
- Từ khóa: "100% statement coverage", "executable statement", "must necessarily be true".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Coverage tool (JaCoCo, Istanbul/nyc, coverage.py) báo statement hoặc line coverage tự động sau khi chạy unit test; nhiều team đặt ngưỡng trong CI (ví dụ 80 %).
- Xem báo cáo theo file để tìm dòng đỏ chưa chạy, thay vì chỉ nhìn con số tổng.

**Thực tế hay gặp**

- Coverage cao nhưng test không có assertion: dòng có chạy mà không kiểm kết quả, defect vẫn lọt.
- Đuổi theo con số 100 % bằng test vô nghĩa cho getter/setter, trong khi logic khó lại thiếu test.

**Lưu ý khi thi**

- Coverage tính theo câu lệnh được chạy, không theo số test case; thêm test chưa chắc tăng coverage.
- Coverage không bao giờ vượt 100 %; cộng % của từng test là sai, phải tính hợp các câu lệnh.
- 100 % statement coverage **không** suy ra: mọi path đã chạy, mọi input đã thử, mọi failure đã lộ, hay 100 % branch coverage.
- Câu lệnh chứa defect được chạy chưa chắc gây failure (defect phụ thuộc dữ liệu).

### FL-4.3.2 (K2) Explain branch testing — Giải thích kiểm thử nhánh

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

```text
       [A: dòng 1-2, a > 10 ?]
         | T            \ F
         v               \
      [B: dòng 3]         \
         |                 v
         +-------> [C: dòng 5, a chẵn ?]
                     | T          | F
                     v            v
               [D: dòng 6]   [E: dòng 8]
                     \            /
                      v          v
                       [F: kết thúc]
```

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

**Đề hay cho**

- Đề mẫu A câu A16 (câu bổ sung): chọn phát biểu đúng về branch testing (chỉ có nhánh không điều kiện vẫn cần ít nhất 1 test; 100 % branch ⇒ mọi kết quả quyết định đã được chạy).
- Đề mẫu B câu 25: điền ý nghĩa tử số, mẫu số trong công thức branch coverage.
- Đề mẫu C câu 24: cho control flow graph, đếm số coverage item cho branch testing (đếm cạnh).
- Từ khóa: "control flow graph", "unconditional branch", "decision outcome", "subsumes".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Bật branch coverage trong tool (JaCoCo hiển thị nhánh vàng khi mới đi một phía, Istanbul báo "Branches") và ưu tiên đọc chỉ số này hơn line coverage.
- Khi review unit test, hỏi "nhánh else / nhánh lỗi đã có test chưa" trước khi hỏi về con số.

**Thực tế hay gặp**

- Nhánh xử lý lỗi (catch, early return) hầu như không ai test, nên branch coverage thấp hơn line coverage khá nhiều.
- Tool đếm branch khác cách đếm của syllabus (thường chỉ đếm nhánh có điều kiện); đi thi đếm theo syllabus, gồm cả nhánh không điều kiện.

**Lưu ý khi thi**

- Theo syllabus, mẫu số là **tổng số branch** (cả conditional và unconditional), không chỉ "decision outcomes" (đề mẫu B câu 25).
- Đếm branch = đếm **cạnh** của control flow graph, không đếm node.
- 100 % branch ⇒ 100 % statement; 100 % statement **không** ⇒ 100 % branch.
- Chỉ có nhánh không điều kiện vẫn cần chạy ít nhất 1 test mới có coverage; không có test thì coverage là 0 %.
- 100 % branch coverage ⇒ mọi kết quả của mọi quyết định đã chạy, nhưng không ⇒ mọi path đã chạy.

### FL-4.3.3 (K2) Explain the value of white-box testing — Giải thích giá trị của white-box testing

**Lý thuyết** (theo syllabus mục 4.3.3)

- Điểm mạnh chung: xét **toàn bộ phần cài đặt** khi test, nên tìm được defect ngay cả khi đặc tả mơ hồ, lỗi thời hoặc thiếu.
- Điểm yếu tương ứng: nếu phần mềm **không cài** một requirement thì white-box có thể không phát hiện defect thiếu sót (defect of omission).
- Dùng được trong static testing: dry run code, review code chưa chạy được, pseudocode, logic cấp cao mô hình hóa được bằng control flow graph.
- Chỉ làm black-box thì không đo được code coverage thực tế; white-box coverage cho số đo khách quan và thông tin để thêm test tăng coverage, từ đó tăng độ tin cậy vào code.

**Giải thích và ví dụ**

- Ví dụ điểm mạnh: dev cài thêm một "cửa sau" bỏ qua kiểm tra mật khẩu khi username là "admin_test"; đặc tả không nhắc tới nên black-box không nghĩ ra, còn white-box thấy nhánh lạ trong code.
- Ví dụ điểm yếu: requirement yêu cầu khóa tài khoản sau 5 lần sai mật khẩu nhưng dev quên cài; code không có dòng nào cho chức năng này, nên white-box coverage vẫn 100 % mà không lộ thiếu sót.
- Ví dụ hỗ trợ black-box: chạy bộ test EP/BVA kèm coverage tool, thấy module tính thuế mới đạt 60 % branch → biết phần nào chưa có test để bổ sung.

**Đề hay cho**

- Đề mẫu A câu 25: chọn phát biểu **sai** về white-box (bẫy: white-box giúp tìm thiếu sót cài đặt requirement).
- Đề mẫu C câu 25: white-box hỗ trợ black-box thế nào (đo code coverage của bộ test black-box).
- Đề mẫu D câu 25: vì sao white-box tìm được defect khi đặc tả mơ hồ (test dựa trên cấu trúc đối tượng test chứ không dựa trên đặc tả).
- Từ khóa: "vague, outdated or incomplete", "defects of omission", "objective measurement", "static testing".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Dùng coverage report của bộ test hệ thống / E2E (chạy với agent đo coverage) để tìm chức năng chưa được test.
- Code review chính là một dạng white-box tĩnh: đọc luồng điều khiển để tìm nhánh chưa xử lý.

**Thực tế hay gặp**

- Coverage cao làm team tưởng đã đủ, trong khi requirement bị bỏ sót hoàn toàn; cần kết hợp traceability từ requirement sang test.

**Lưu ý khi thi**

- White-box **không** giỏi tìm thiếu sót requirement (omission); câu nào nói ngược lại là sai.
- White-box dùng được cả static testing lẫn dynamic testing.
- Lý do white-box tìm được defect khi đặc tả kém là vì test dựa trên cấu trúc, không phải vì coverage đo được dễ.
- White-box và black-box không có quan hệ subsume: 100 % branch không bảo đảm 100 % coverage của kỹ thuật black-box nào.

### FL-4.4.1 (K2) Explain error guessing — Giải thích đoán lỗi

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

**Đề hay cho**

- Đề mẫu A câu 26: chọn mô tả đúng nhất ý tưởng của error guessing (dựa vào defect đã gặp và lỗi điển hình của dev).
- Đề mẫu C câu 26: cho một danh sách failure có thể xảy ra, hỏi kỹ thuật đang dùng (fault attack, phân biệt với checklist-based và exploratory).
- Đề mẫu D câu 26: chọn điều tester **không** dự đoán khi error guessing (nguyên nhân gốc xa như dev vắng một buổi đào tạo, không phải error / defect / failure).
- Từ khóa: "anticipate", "fault attack", "list of possible errors, defects and failures".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Giữ một file "lỗi hay gặp" của dự án, cập nhật sau mỗi đợt release từ defect log; dùng làm đầu vào cho fault attack trước mỗi release.
- Tham khảo danh sách tấn công phổ biến (ví dụ OWASP cho bảo mật) như một dạng fault attack.

**Thực tế hay gặp**

- Error guessing chỉ trong đầu, không ghi lại, nên khi tester nghỉ thì mất kinh nghiệm của team.

**Lưu ý khi thi**

- Error guessing dựa trên kinh nghiệm về lỗi của **dev** và failure đã gặp, không phải kinh nghiệm làm dev của chính tester, cũng không phải đoán lỗi thao tác của người dùng.
- Danh sách **failure / defect / error** → fault attack (error guessing); danh sách **test condition** → checklist-based testing.
- Nguyên nhân gốc xa (con người, tổ chức) không phải thứ tester dự đoán trong error guessing.

### FL-4.4.2 (K2) Explain exploratory testing — Giải thích kiểm thử khám phá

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

**Đề hay cho**

- Đề mẫu A câu 27: sản phẩm mới, thiếu requirement, trễ tiến độ, tester giỏi nghiệp vụ, chọn kỹ thuật phù hợp nhất.
- Đề mẫu B câu 26: chọn 2 lý do tốt nhất để dùng exploratory (thiếu thời gian; tester giỏi nghiệp vụ và phân tích).
- Đề mẫu D câu 27: chọn phát biểu đúng về exploratory (tester được dùng kỹ thuật black-box trong session).
- Từ khóa: "simultaneously designed, executed, and evaluated", "test charter", "time box", "session-based", "few or inadequate specifications", "time pressure".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Lên lịch 1–2 session exploratory cho mỗi tính năng lớn trước release, mỗi session 60–90 phút, có charter rõ ràng.
- Ghi màn hình hoặc ghi chú nhanh trong lúc làm để tái hiện defect.

**Thực tế hay gặp**

- "Exploratory" bị hiểu thành bấm lung tung không mục tiêu, không ghi chép; kết quả không báo cáo được.

**Lưu ý khi thi**

- Test case **không** được thiết kế trước session; thiết kế và chạy diễn ra đồng thời.
- Exploratory **không** phải black-box technique theo phân loại syllabus (nó thuộc experience-based), nhưng **được dùng** kỹ thuật black-box bên trong.
- Hợp khi đặc tả **kém hoặc ít**, không phải khi đặc tả viết bằng ngôn ngữ hình thức chạy được bằng tool.
- Kỹ năng lập trình không phải điều kiện của exploratory; kỹ năng cần là kinh nghiệm, nghiệp vụ, phân tích, tò mò, sáng tạo.
- Kết quả exploratory phụ thuộc người làm nên không phải công cụ dự đoán tốt số defect còn lại.

### FL-4.4.3 (K2) Explain checklist-based testing — Giải thích kiểm thử theo checklist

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

**Đề hay cho**

- Đề mẫu A câu A17 (câu bổ sung): đánh giá từng màn hình theo danh sách best practice UI từ một cuốn sách, hỏi kỹ thuật đang dùng.
- Đề mẫu B câu 27: chọn mục phù hợp nhất để đưa vào checklist (loại mục là error, exit criterion, mục quá chung).
- Đề mẫu C câu 27: vì sao checklist làm tăng coverage (hai tester với cùng checklist mức cao sẽ test hơi khác nhau).
- Từ khóa: "checklist", "high-level", "variability", "repeatability", "test conditions".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Duy trì checklist ngắn theo loại màn hình (form, danh sách, thanh toán) và checklist non-functional (accessibility, responsive), dùng khi test nhanh tính năng nhỏ.
- Sau mỗi defect nghiêm trọng lọt ra production, xem có cần thêm một mục checklist không.

**Thực tế hay gặp**

- Checklist phình to hàng trăm mục, không ai đọc hết; mục cũ không còn tìm ra lỗi nhưng không ai xóa.

**Lưu ý khi thi**

- Checklist chứa **test condition**; danh sách failure / defect là của error guessing (fault attack).
- Mục kiểm tự động được, mục là entry/exit criteria, mục quá chung đều không nên có.
- Checklist mức cao: coverage có thể **cao hơn**, khả năng lặp lại **thấp hơn**.
- Danh sách "best practice usability" dùng để kiểm từng màn hình là checklist-based testing.

### FL-4.5.1 (K2) Explain how to write user stories in collaboration — Giải thích cách viết user story cộng tác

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

**Đề hay cho**

- Đề mẫu A câu A18 (câu bổ sung): mô tả đúng nhất về viết user story cộng tác (business, dev, tester cùng viết).
- Đề mẫu D câu 28: thực hành nào giúp cả team hiểu chung thứ cần giao (Conversation, phân biệt với planning poker, review, iteration planning).
- Từ khóa: "3 C's", "Card, Conversation, Confirmation", "INVEST", "shared vision".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Tổ chức buổi "Three Amigos" (PO, dev, tester) 30 phút cho mỗi story trước sprint planning.
- Tester mang sẵn câu hỏi về trường hợp lỗi, giới hạn, quyền truy cập vào buổi trao đổi.

**Thực tế hay gặp**

- PO viết story một mình rồi giao xuống, tester chỉ đọc khi bắt đầu test; câu hỏi phát sinh muộn, phải sửa code.
- Story quá lớn (epic) đội lốt story, không ước lượng được.

**Lưu ý khi thi**

- "Collaborative" là **cùng viết** (business, dev, tester), không phải một bên viết rồi bên kia duyệt.
- Confirmation = acceptance criteria; Conversation = trao đổi cách dùng phần mềm.
- INVEST là thuộc tính của story tốt, không phải định nghĩa của cách viết cộng tác (đề mẫu A câu A18 dùng làm phương án nhiễu).
- Planning poker dùng ước lượng story đã có, không phải để hiểu chung thứ cần giao.

### FL-4.5.2 (K2) Classify the different options for writing acceptance criteria — Phân loại cách viết acceptance criteria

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

**Đề hay cho**

- Đề mẫu A câu 28: cách đúng để ghi lại acceptance criteria (Given/When/Then; loại retrospective, trao đổi miệng, ghi rủi ro trong test plan).
- Đề mẫu B câu 28: cho một đoạn Given/When/Then, hỏi thuộc dạng nào.
- Đề mẫu C câu 28: chọn ví dụ scenario-oriented giữa các câu dạng quy tắc, dạng code, dạng tuân thủ tiêu chuẩn.
- Từ khóa: "scenario-oriented", "rule-oriented", "Given/When/Then", "bullet point verification list".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Dùng Given/When/Then cho luồng nghiệp vụ (dễ chuyển thành test Gherkin/Cucumber hoặc Playwright BDD), dùng bảng cho quy tắc tính toán nhiều trường hợp.
- Ghi acceptance criteria ngay trong ticket Jira của story để mọi người cùng nhìn.

**Thực tế hay gặp**

- Acceptance criteria mơ hồ như "trang tải nhanh", "giao diện thân thiện", không kiểm được.
- Chỉ có kịch bản positive, thiếu negative.

**Lưu ý khi thi**

- Given/When/Then = **scenario-oriented**; "hệ thống phải…" hoặc danh sách quy tắc = **rule-oriented**.
- "Product-oriented", "process-oriented" không phải dạng có trong syllabus.
- Một câu viết như mã lệnh (IF … THEN …) không phải acceptance criteria tốt vì business không hiểu được.
- Acceptance criteria thuộc về user story (Confirmation), không nằm trong test plan, không phải kết quả retrospective.

### FL-4.5.3 (K3) Use acceptance test-driven development (ATDD) to derive test cases — Áp dụng ATDD để tạo test case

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

**Đề hay cho**

- Đề mẫu A câu 29: cho story và acceptance criteria, chọn ví dụ ATDD test tốt nhất (test phủ được hai AC; loại test về vai trò khác story).
- Đề mẫu B câu 29: chọn test case **không** liên quan tới story (test chức năng đăng ký trong khi story là xem lịch sử đơn hàng).
- Đề mẫu C câu 29: chọn test hợp lý nhất cho một AC cụ thể về quyền truy cập (loại test cho vai trò khác, loại test vượt phạm vi).
- Đề mẫu D câu 29: chọn test case tốt nhất cho story lọc giá (loại test về đổi tiền tệ, tương thích trình duyệt, giá mặc định vì không thuộc AC).
- Từ khóa: "acceptance test-driven development", "BEST example of a test case", "NOT relevant", "acceptance criteria".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Viết acceptance test dạng Gherkin ngay trong buổi refinement, dev dùng chúng làm định nghĩa "done"; automation bằng Cucumber, SpecFlow hoặc Playwright theo từng scenario.
- Gắn tag AC vào từng test để báo cáo traceability tự động.

**Thực tế hay gặp**

- ATDD bị làm ngược: code xong mới viết acceptance test, mất lợi ích test-first.
- Tester tự thêm test ngoài phạm vi story (tương thích trình duyệt, đa ngôn ngữ) vào bộ acceptance test của story, làm story không bao giờ "done".

**Lưu ý khi thi**

- Đáp án đúng là test **gắn trực tiếp** với acceptance criteria đã cho; test về chức năng, vai trò, đặc tính không có trong story / AC là sai, dù hợp lý ngoài thực tế.
- Kiểm AC về quyền của vai trò X thì test phải dùng vai trò X, không phải vai trò khác.
- Thứ tự trong ATDD: positive → negative → non-functional.
- Specification workshop là bước đầu tiên; test được tạo trước khi cài đặt.
- Một test có thể phủ nhiều AC; câu hỏi "best example" thường thưởng cho test phủ đúng và đủ AC trong phạm vi story.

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
