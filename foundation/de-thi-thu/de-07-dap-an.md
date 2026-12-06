# Đáp án đề thi thử CTFL số 07

Bảng đáp án, bảng chấm theo chương và lời giải từng câu của [đề 07](de-07.md), giải thích dẫn mục syllabus CTFL v4.0.1.

- **Cách chấm**: mỗi câu 1 điểm; câu chọn hai (17, 30) phải đúng cả hai lựa chọn
- **Điểm đỗ**: 26/40; mục tiêu trước khi đăng ký thi là ≥ 32/40
- **Chương dưới 70 %**: đưa vào buổi ôn tiếp theo, ghi câu sai vào [sổ tay lỗi sai](../so-tay-loi-sai.md)
- **Ghi điểm**: bảng "Thi thử" trong [tiến độ](../tien-do.md)

## Bảng đáp án

| Câu | Đáp án | LO | K |
|---|---|---|---|
| 1 | b | FL-1.2.2 | K1 |
| 2 | c | FL-1.5.2 | K1 |
| 3 | d | FL-1.1.2 | K2 |
| 4 | a | FL-1.2.1 | K2 |
| 5 | d | FL-1.3.1 | K2 |
| 6 | b | FL-1.4.2 | K2 |
| 7 | a | FL-1.4.3 | K2 |
| 8 | a | FL-1.5.1 | K2 |
| 9 | a | FL-2.1.2 | K1 |
| 10 | c | FL-2.1.3 | K1 |
| 11 | d | FL-2.1.1 | K2 |
| 12 | b | FL-2.1.6 | K2 |
| 13 | c | FL-2.2.2 | K2 |
| 14 | c | FL-2.3.1 | K2 |
| 15 | d | FL-3.2.1 | K1 |
| 16 | b | FL-3.2.5 | K1 |
| 17 | a, c | FL-3.1.2 | K2 |
| 18 | a | FL-3.2.2 | K2 |
| 19 | a | FL-4.1.1 | K2 |
| 20 | b | FL-4.2.1 | K3 |
| 21 | b | FL-4.2.2 | K3 |
| 22 | c | FL-4.2.3 | K3 |
| 23 | c | FL-4.2.4 | K3 |
| 24 | d | FL-4.3.1 | K2 |
| 25 | a | FL-4.3.3 | K2 |
| 26 | c | FL-4.4.1 | K2 |
| 27 | b | FL-4.4.3 | K2 |
| 28 | d | FL-4.5.1 | K2 |
| 29 | d | FL-4.5.3 | K3 |
| 30 | b, d | FL-5.1.2 | K1 |
| 31 | a | FL-5.1.1 | K2 |
| 32 | c | FL-5.1.4 | K3 |
| 33 | a | FL-5.1.5 | K3 |
| 34 | b | FL-5.1.7 | K2 |
| 35 | c | FL-5.2.3 | K2 |
| 36 | d | FL-5.3.3 | K2 |
| 37 | a | FL-5.4.1 | K2 |
| 38 | b | FL-5.5.1 | K3 |
| 39 | c | FL-6.1.1 | K2 |
| 40 | d | FL-6.2.1 | K1 |

## Bảng chấm theo chương

| Chương | Câu | Số câu | K1 / K2 / K3 | Điểm của bạn | Ngưỡng 70 % |
|---|---|---|---|---|---|
| 1 Fundamentals of Testing | 1–8 | 8 | 2 / 6 / 0 | | 6 |
| 2 Testing Throughout the SDLC | 9–14 | 6 | 2 / 4 / 0 | | 5 |
| 3 Static Testing | 15–18 | 4 | 2 / 2 / 0 | | 3 |
| 4 Test Analysis and Design | 19–29 | 11 | 0 / 6 / 5 | | 8 |
| 5 Managing the Test Activities | 30–38 | 9 | 1 / 5 / 3 | | 7 |
| 6 Test Tools | 39–40 | 2 | 1 / 1 / 0 | | 2 |
| **Tổng** | 1–40 | **40** | 8 / 24 / 8 | | đỗ: 26 |

Câu K3 (bài tính, áp dụng): 20, 21, 22, 23, 29, 32, 33, 38. Sai từ 2 câu K3 trở lên thì làm lại dạng bài đó trước khi thi đề tiếp.

## Lời giải chương 1

**Câu 1: b**

- **Đúng (b)**: QA hướng quy trình, phòng ngừa, áp dụng cho cả quy trình phát triển lẫn quy trình test, và là trách nhiệm của mọi người trong dự án (mục 1.2.2).
- **a sai**: hướng sản phẩm và dựa vào chạy test object là đặc điểm của testing (quality control), không phải QA.
- **c sai**: QA không phải bước duyệt sau khi test xong; QA làm xuyên suốt để cải tiến quy trình.
- **d sai**: QA và testing bổ sung cho nhau; quy trình được chứng nhận không thay thế việc test sản phẩm.
- **Mẹo**: QA → process, preventive, everyone; testing → product, corrective, một dạng quality control.

**Câu 2: c**

- **Đúng (c)**: trong whole team approach, tester làm việc sát với developer, nhờ đó chuyển giao kiến thức test cho thành viên khác và ảnh hưởng tới việc phát triển sản phẩm (mục 1.5.2); test của developer bắt đầu tìm được defect ở mép dải giá trị cảm biến.
- **a sai**: whole team approach đề cao làm việc sát nhau; mức độc lập cao không phải lợi ích của cách này.
- **b sai**: developer vẫn viết component test; tester ngồi cùng giúp họ làm tốt hơn, không làm thay.
- **d sai**: mọi người cùng chịu trách nhiệm về chất lượng; product owner không nhận thay việc test của tester.

**Câu 3: d**

- **Đúng (d)**: sau khi sửa, confirmation testing kiểm tra bản sửa có giải quyết được vấn đề không; tốt nhất do chính người chạy test ban đầu thực hiện (mục 1.1.2).
- **a sai**: confirmation testing là hoạt động test, diễn ra sau debugging, không nằm trong debugging.
- **b sai**: khi static testing (review) tìm ra defect thì debugging chỉ cần gỡ defect, không cần tái hiện hay chẩn đoán, vì static testing không gây ra failure.
- **c sai**: testing và debugging là hai hoạt động tách biệt; debugging không phải hoạt động test.
- **Mẹo**: testing = gây failure (dynamic) hoặc tìm defect trực tiếp (static); debugging = tìm nguyên nhân, phân tích, gỡ bỏ.

**Câu 4: a**

- **Đúng (a)**: testing cho người dùng một sự đại diện gián tiếp trong dự án; tester bảo đảm hiểu biết của họ về nhu cầu người dùng được tính tới suốt vòng đời phát triển, vì đưa đủ người dùng thật vào dự án thường quá tốn kém hoặc không khả thi (mục 1.2.1).
- **b sai**: testing không trực tiếp gỡ defect (debugging mới gỡ) và không thể bảo đảm sản phẩm hết defect.
- **c sai**: đánh giá trực tiếp chất lượng để hỗ trợ quyết định release là đóng góp có thật, nhưng tình huống nói về việc mang nhu cầu giáo viên vào thiết kế test.
- **d sai**: tình huống không nhắc tới hợp đồng.

**Câu 5: d**

- **Đúng (d)**: không có cách test nào dùng chung được cho mọi bối cảnh; phần mềm an toàn (xe nâng tự lái) cần test chặt, độc lập, còn trang thực đơn nội bộ chỉ cần kiểm nhanh (mục 1.3, nguyên tắc 6).
- **a sai**: defects cluster together nói phần lớn defect tập trung ở một số ít component; tình huống không nói về phân bố defect.
- **b sai**: exhaustive testing is impossible nói không thể test mọi tổ hợp input; tình huống so sánh hai bối cảnh, không nói về giới hạn tổ hợp.
- **c sai**: absence-of-defects fallacy nói hệ thống hết defect vẫn có thể không đáp ứng nhu cầu người dùng.

**Câu 6: b**

- **Đúng (b)**: stakeholder (nhu cầu, kỳ vọng, mức sẵn lòng hợp tác…) là một yếu tố bối cảnh; thời gian giáo viên có mặt ảnh hưởng trực tiếp tới lịch và cách tổ chức acceptance testing (mục 1.4.2).
- **a sai**: technical factors là loại phần mềm, kiến trúc, công nghệ; tình huống không nói về thiết bị.
- **c sai**: tình huống không nói về công cụ; tăng tự động hóa không giải quyết việc người dùng chỉ rảnh hai tuần.
- **d sai**: hai tuần nghỉ hè không phải độ dài iteration của SDLC.

**Câu 7: a**

- **Đúng (a)**: work product của test completion gồm test completion report, action item cải tiến, lessons learned được ghi lại, và change request (ví dụ product backlog item) cho defect chưa xử lý (mục 1.4.3).
- **3 (test logs)**: work product của test execution.
- **4 (test execution schedule)**: work product của test implementation.
- **b, c, d sai**: đều lẫn mục 3 hoặc 4.

**Câu 8: a**

- **Đúng (a)**: cẩn thận, tò mò, chú ý chi tiết, làm có phương pháp giúp tìm defect, nhất là defect khó tìm (mục 1.5.1); tester không bỏ qua dấu hiệu hiếm gặp và lần ra quy luật hàng ghế ≥ 100.
- **b sai**: làm việc nhóm quan trọng, nhưng tình huống mô tả hành động điều tra tỉ mỉ của cá nhân.
- **c sai**: tình huống không nhắc tới công cụ tự động hóa.
- **d sai**: kiến thức miền giúp hiểu nhu cầu người dùng; ở đây điểm mấu chốt là sự chú ý tới chi tiết bất thường.

## Lời giải chương 2

**Câu 9: a**

- **Đúng (a)**: tester tham gia review work product ngay khi có bản nháp, để việc test và phát hiện defect sớm hơn hỗ trợ chiến lược shift left (mục 2.1.2).
- **b sai**: đó là mục đích của một thực hành tốt khác (mỗi test level có mục tiêu riêng).
- **c sai**: review bản nháp nhằm tìm defect sớm, không phải để tester phê duyệt đặc tả.
- **d sai**: review là static testing, không chạy test case; dynamic testing vẫn cần code chạy được.

**Câu 10: c**

- **Đúng (c)**: TDD là cách tiếp cận test-first: viết test trước, viết code để test pass, rồi refactor cả test và code; test dẫn dắt việc viết code (mục 2.1.3). Viết code trước rồi mới viết test thì không còn là TDD.
- **a sai**: refactor test và code là bước cuối của TDD.
- **b sai**: Given/When/Then do stakeholder đọc được là đặc trưng của BDD; trong TDD developer viết unit test.
- **d sai**: TDD không yêu cầu tester độc lập chạy test; developer viết và chạy test của mình.

**Câu 11: d**

- **Đúng (d)**: trong Agile, phần lớn manual testing thường dùng experience-based technique, không cần nhiều test analysis và design trước (mục 2.1.1).
- **a sai**: mỗi iteration có increment chạy được, nên static và dynamic testing làm trong từng iteration.
- **b sai**: Agile ưu tiên tài liệu nhẹ, vì thay đổi có thể xảy ra suốt dự án.
- **c sai**: Agile ưu tiên tự động hóa nhiều để regression dễ hơn; manual không thay regression tự động.

**Câu 12: b**

- **Đúng (b)**: rà soát và tối ưu cách developer và tester phối hợp (cùng phân tích failure mỗi sáng) là lợi ích "better cooperation between development and testing" (mục 2.1.6).
- **a sai**: test basis là requirement, user story…; tình huống không nói về chất lượng requirement.
- **c sai**: testware là test case, script, test data…; tình huống nói về cách làm việc chung.
- **d sai**: tăng độc lập không phải lợi ích của retrospective; ở đây hai bên còn làm việc sát nhau hơn.

**Câu 13: c**

- **Đúng (c)**: 2 kiểm khả năng làm việc cùng máy in nhãn hiện có (compatibility), 4 kiểm thời gian mở báo cáo khi tải cao (performance efficiency); cả hai là non-functional testing, tức "how well" (mục 2.2.2).
- **1 là functional testing**: kiểm "what" hệ thống làm (danh sách lấy hàng đúng).
- **3 là white-box testing**: thiết kế test từ cấu trúc bên trong (data flow trong kiến trúc).
- **a, b, d sai**: lẫn 1 hoặc 3.

**Câu 14: c**

- **Đúng (c)**: impact analysis có thể làm trước khi thay đổi để giúp quyết định có nên thay đổi hay không, dựa trên hậu quả tiềm ẩn ở các vùng khác của hệ thống (mục 2.3).
- **a sai**: regression testing chạy sau khi đã thay đổi; ở đây thay đổi chưa được làm.
- **b sai**: confirmation testing kiểm một bản sửa defect đã được làm.
- **d sai**: root cause analysis tìm lý do gốc của failure hay defect (mục 1.2.3), không phải phân tích phạm vi ảnh hưởng.
- **Mẹo**: impact analysis vừa giúp quyết định có thay đổi không, vừa giúp xác định phạm vi regression (mục 2.2.3).

## Lời giải chương 3

**Câu 15: d**

- **Đúng (d)**: nếu stakeholder ít tham gia, sản phẩm có thể không đáp ứng tầm nhìn ban đầu hoặc hiện tại của họ, dẫn tới làm lại tốn kém, trễ hạn, đổ lỗi, thậm chí thất bại dự án (mục 3.2.1).
- **a sai**: ít tham gia không làm requirement ít thay đổi; thay đổi chỉ bị phát hiện muộn hơn.
- **b sai**: syllabus khuyên mời nhiều loại stakeholder tham gia static testing.
- **c sai**: không có cơ sở nào để giảm acceptance testing.

**Câu 16: b**

- **Đúng (b)**: người tham gia không biết cách làm vai trò của mình là thiếu "providing adequate training for all participants" (mục 3.2.5).
- **a sai**: tình huống không nói tài liệu quá dài.
- **c sai**: không nhắc tới objective hay exit criteria.
- **d sai**: không nhắc tới việc chọn sai loại review.
- **Mẹo**: tìm chi tiết cụ thể trong tình huống ("did not know what was expected of them") rồi ghép với success factor tương ứng.

**Câu 17: a, c**

- **Đúng (a)**: syllabus thừa nhận review có thể tốn kém khi triển khai (mục 3.1.2).
- **Đúng (c)**: tuy vậy tổng chi phí dự án thường thấp hơn nhiều so với không review, vì tốn ít thời gian, effort hơn để sửa defect về sau.
- **b sai**: static analysis không cần test case, thường tốn ít effort hơn (mục 3.1); nhiều defect code được tìm hiệu quả hơn bằng static analysis.
- **d sai**: khoản tiết kiệm đến từ việc giảm sửa defect ở giai đoạn sau.
- **e sai**: ngược lại, một số defect code được static analysis phát hiện hiệu quả hơn dynamic testing, dẫn tới ít defect và tổng effort phát triển thấp hơn.

**Câu 18: a**

- **Đúng (a)**: individual review: từng reviewer tự đánh giá work product, áp dụng một hoặc nhiều review technique (ở đây là scenario-based reviewing), ghi lại anomaly, recommendation, question (mục 3.2.2).
- **b sai**: review initiation bảo đảm mọi người có tài liệu, hiểu vai trò và nhận đủ thứ cần thiết.
- **c sai**: planning xác định phạm vi, mục đích, quality characteristic, exit criteria, effort, thời gian.
- **d sai**: communication and analysis là lúc thảo luận anomaly, quyết định trạng thái và hành động, thường trong buổi họp.

## Lời giải chương 4

**Câu 19: a**

- **Đúng (a)**: test technique giúp xây dựng một bộ test case tương đối nhỏ nhưng đủ, một cách có hệ thống; hỗ trợ test analysis (test gì) và test design (test thế nào) (mục 4.1).
- **b sai**: test toàn bộ là không khả thi (nguyên tắc 2); technique giúp chọn tập con.
- **c sai**: technique dùng ở analysis và design, không phải để quyết định pass / fail khi chạy.
- **d sai**: technique áp dụng lên test basis, không thay test basis.

**Câu 20: b**

- **Phân vùng** (mục 4.2.1): P1 < 10, P2 10–500, P3 501–2000, P4 2001–5000, P5 > 5000.
- **Đã chạy**: 10 → P2, 250 → P2, 2000 → P3, 5001 → P5. Đang phủ 3/5.
- **Đúng (b)**: 501 thuộc P3, đã phủ, nên không tăng coverage.
- **a sai**: 5 thuộc P1, chưa phủ.
- **c, d sai**: 2500 và 5000 thuộc P4, chưa phủ.
- **Bẫy**: 501 là giá trị biên nên dễ tưởng là "mới"; với EP, chỉ cần biết giá trị rơi vào phân vùng nào.

**Câu 21: b**

```mermaid
flowchart LR
    A["Invalid: ... -1, 0"] --- B["Standard: 1 ... 23"] --- C["Heavy fee: 24 ... 32"] --- D["Cargo: 33 ..."]
```

- **Coverage item 2-value BVA** (mục 4.2.2): biên của mọi phân vùng: 0 (max của phân vùng ≤ 0), 1 và 23, 24 và 32, 33 (min của phân vùng ≥ 33). Tổng 6.
- **Đã phủ**: 0, 23, 33 (20 và 30 không phải coverage item).
- **Đúng (b)**: 3/6 = 50 %.
- **a sai**: 2/5 khi quên biên 0 của phân vùng không hợp lệ phía dưới.
- **c sai**: 5/6 khi tính nhầm 20 và 30 là coverage item.
- **d sai**: 5 test input không có nghĩa là phủ đủ 6 coverage item.

**Câu 22: c**

- **Ánh xạ test vào cột** (mục 4.2.3): TC1 → R1; TC2 (8 giờ, không "more than 8") → R3; TC3 → R4; TC4 → R5.
- **Coverage**: R1, R3, R4, R5 = 4/5 = 80 %; thiếu R2 (toàn thời gian, ngày thường, trên 8 giờ).
- **Expected result sai**: TC2 rơi vào R3 nên phải là 125 %, không phải 150 %.
- **Đúng (c)**: 80 %; TC2.
- **b sai**: đúng coverage nhưng bỏ sót lỗi expected result của TC2.
- **d sai**: tin vào expected result 150 % rồi gán TC2 vào R2; cột được quyết định bởi điều kiện, không bởi kết quả ghi trong test.
- **a sai**: TC4 đúng (bán thời gian, ngày thường → R5, 100 %).
- **Bẫy**: "8 hours" không thỏa "more than 8 hours".

**Câu 23: c**

- **Valid transition** (mục 4.2.4): T1 Disarmed → Armed (arm), T2 Armed → Disarmed (disarm), T3 Armed → EntryDelay (doorOpened), T4 EntryDelay → Disarmed (disarm), T5 EntryDelay → Alarm (timeout), T6 Alarm → Disarmed (disarm). Tổng 6; 4 state.
- **c đúng**: đi qua đủ 4 state, nhưng chỉ phủ T1, T3, T5, T6 (4/6 transition).
- **a sai**: không vào state Alarm.
- **b sai**: chỉ qua Disarmed và Armed.
- **d sai**: phủ cả 6 transition (T1, T3, T4, T1, T3, T5, T6, T1, T2), tức đạt 100 % valid transitions coverage.
- **Mẹo**: valid transitions coverage 100 % luôn kéo theo all states 100 %, ngược lại thì không.

**Câu 24: d**

- **T1 (1000)**: chạy dòng 1, 2, 3, 4, 6, tức mọi statement chạy được: 100 % statement coverage (mục 4.3.1).
- **Đúng (d)**: nhánh false của "amount > 500" (nạp không mất phí) chưa được chạy; 100 % statement coverage không bảo đảm đã test hết logic quyết định.
- **a sai**: branch coverage chưa đạt 100 %, vì thiếu nhánh false.
- **b sai**: statement coverage tính theo statement, không theo decision outcome.
- **c sai**: một test là đủ cho 100 % statement coverage; cần hai test cho 100 % branch coverage.
- **Bẫy**: `if` không có `else` là ví dụ kinh điển: đủ statement nhưng thiếu branch.

**Câu 25: a**

- **Đúng (a)**: điểm mạnh: white-box xét toàn bộ implementation nên tìm được defect kể cả khi spec mơ hồ, lỗi thời, không đầy đủ; điểm yếu: nếu requirement không được cài đặt thì có thể không phát hiện defect bỏ sót đó (mục 4.3.3).
- **b sai**: đảo ngược: white-box yếu với requirement chưa cài đặt; và white-box dùng được trong static testing (dry run, pseudocode).
- **c sai**: đó là điểm mạnh của black-box (mục 4.1) và điểm yếu của experience-based.
- **d sai**: coverage cao không thay black-box; white-box áp dụng được ở mọi test level.

**Câu 26: c**

- **Đúng (c)**: error guessing dự đoán lỗi theo nhóm input, output, logic, computation, interface, data; dùng sai toán tử so sánh thuộc nhóm logic (wrong operator) (mục 4.4.1).
- **a sai**: nhóm input là input đúng không được chấp nhận, tham số sai hoặc thiếu.
- **b sai**: nhóm computation là sai toán hạng, sai phép tính.
- **d sai**: nhóm interface là lệch tham số, kiểu dữ liệu giữa các thành phần.

**Câu 27: b**

- **Đúng (b)**: checklist được xây dựng từ kinh nghiệm, hiểu biết về điều quan trọng với người dùng, hoặc hiểu biết vì sao và như thế nào phần mềm fail (mục 4.4.3).
- **a sai**: nhánh code chưa phủ là cơ sở của white-box testing.
- **c sai**: lịch chạy test không chứa test condition.
- **d sai**: checklist không nên chứa mục kiểm tự động được.

**Câu 28: d**

- **Đúng (d)**: viết user story cộng tác giúp cả đội có tầm nhìn chung về thứ cần giao, kết hợp ba góc nhìn business, development và testing (mục 4.5.1).
- **a sai**: Given/When/Then là một định dạng acceptance criteria (scenario-oriented), không phải mục đích của việc viết chung.
- **b sai**: viết chung không chuyển trách nhiệm sang tester.
- **c sai**: user story có 3C; Conversation giải thích cách dùng phần mềm, card không chứa toàn bộ đặc tả.

**Câu 29: d**

- **Kiểm từng lựa chọn** (mục 4.5.3):
  - **a đúng**: 2 giờ trước giờ bay nằm trong cửa sổ (AC1); phổ thông 2 kiện = 30 + 45 = 75 EUR (AC3); gửi boarding pass (AC4).
  - **b đúng**: 23 giờ nằm trong cửa sổ; thương gia, kiện miễn phí.
  - **c đúng**: 25 giờ là trước khi mở check-in, phải bị từ chối.
  - **d sai**: 50 phút là sau khi đóng check-in (1 giờ trước giờ bay), kết quả đúng phải là từ chối.
- **Đúng (d)**: test case có expected result sai.
- **Mẹo**: với câu ATDD, đối chiếu từng test với từng AC; câu hỏi dạng "INCORRECT" thì chỉ một test vi phạm, các test kia phải khớp mọi AC.

## Lời giải chương 5

**Câu 30: b, d**

- **Đúng (b)**: trong release planning, tester tham gia viết user story và acceptance criteria testable (mục 5.1.2).
- **Đúng (d)**: tester ước lượng test effort gắn với các user story của release.
- **a sai**: phân tích rủi ro chi tiết từng user story của iteration thuộc iteration planning.
- **c sai**: xác định và tinh chỉnh các khía cạnh functional, non-functional của test object cho một iteration thuộc iteration planning.
- **e sai**: quyết định độ ưu tiên nghiệp vụ là việc của product owner, không phải đóng góp của tester.
- **Mẹo**: release planning nhìn tới cả release (story testable, acceptance criteria, rủi ro project và quality, ước lượng theo story, test approach, test plan); iteration planning nhìn tới một iteration (rủi ro chi tiết từng story, testability, phân rã task, ước lượng từng task).

**Câu 31: a**

- **Đúng (a)**: lập kế hoạch test định hướng suy nghĩ của tester, buộc họ đối mặt với thách thức về rủi ro, lịch, con người, công cụ, chi phí, effort; quá trình soạn test plan là cách hữu ích để nghĩ kỹ effort cần cho test objective (mục 5.1.1).
- **b sai**: test plan còn là phương tiện giao tiếp với đội và stakeholder, ghi phương tiện và lịch để đạt test objective.
- **c sai**: plan không ngăn được thay đổi; test control điều chỉnh khi có lệch.
- **d sai**: progress report báo cáo tiến độ so với plan, không thay plan.

**Câu 32: c**

- **Extrapolation** (mục 5.1.4): đo sớm dữ liệu của dự án hiện tại rồi ngoại suy bằng một mô hình toán học; ở đây effort tăng đều 4 person-hours mỗi iteration.
- **Tính**: iteration 5 = 34 + 4 = 38; iteration 6 = 38 + 4 = 42.
- **Đúng (c)**: 42 person-hours.
- **a sai**: 28 là trung bình bốn iteration, không theo xu hướng tăng.
- **b sai**: 38 là ước lượng cho iteration 5.
- **d sai**: 46 là ước lượng cho iteration 7.
- **Bẫy**: đề hỏi iteration 6, cách iteration cuối hai bước.

**Câu 33: a**

- **Quy tắc** (mục 5.1.5, đề nêu rõ): luôn chạy test coverage cao nhất chưa chạy; test nó phụ thuộc chạy ngay trước nó.
- **Lập luận**: cao nhất là TC5 (70 %), cần TC4 → TC4, TC5. Tiếp theo TC3 (60 %). Rồi TC1 (55 %, phụ thuộc TC3 đã chạy). Cuối cùng TC2 (45 %).
- **Thứ tự**: TC4, TC5, TC3, TC1, TC2; thứ tư là TC1.
- **b sai**: TC2 là thứ tư nếu bỏ qua phụ thuộc (TC5, TC3, TC1, TC2).
- **c sai**: TC3 chạy thứ ba.
- **d sai**: TC4 chạy đầu tiên.

**Câu 34: b**

- **Đúng (b)**: Q2 (business facing, support the team) gồm functional test, example, user story test, user experience prototype, API testing, simulation; test chức năng của user story chạy trên mô phỏng cùng product owner để định hướng phát triển là Q2 (mục 5.1.7).
- **a sai**: Q1 gồm component test và component integration test.
- **c sai**: Q3 gồm exploratory testing, usability testing, UAT; các test này phê bình sản phẩm, không dẫn dắt việc phát triển.
- **d sai**: Q4 gồm smoke test và non-functional test (trừ usability).
- **Bẫy**: "simulation" nghe kỹ thuật nhưng syllabus xếp simulation vào Q2.

**Câu 35: c**

- **Đúng (c)**: risk assessment có thể định lượng (risk level = likelihood × impact) hoặc định tính (xác định risk level bằng risk matrix), hoặc kết hợp; mức low / medium / high đọc từ ma trận là cách định tính (mục 5.2.3).
- **a sai**: không có phép nhân hai giá trị số; đọc ô của ma trận là qualitative.
- **b sai**: xác định likelihood, impact, risk level là risk assessment; identification chỉ lập danh sách rủi ro.
- **d sai**: risk control (mitigation, monitoring) là các biện pháp sau khi đã phân tích.

**Câu 36: d**

- **Đúng (d)**: cách truyền đạt trạng thái test tùy vào stakeholder và quy định (regulatory standards); cơ quan quản lý cần bằng chứng tài liệu, nên dùng formal test report theo mẫu (mục 5.3.3).
- **a, b, c sai**: trao đổi miệng, task board, chat phù hợp trong nội bộ đội, không phải bằng chứng chính thức cho cơ quan bên ngoài.

**Câu 37: a**

- **Đúng (a)**: configuration management bảo đảm mọi tài liệu và phần mềm được tham chiếu không mơ hồ trong testware; "latest", "current" không định danh được phiên bản (mục 5.4).
- **b sai**: ưu tiên theo rủi ro là test case prioritization (mục 5.1.5).
- **c sai**: severity và priority thuộc defect report (mục 5.5).
- **d sai**: tắt môi trường test thuộc test completion (mục 1.4.1).

**Câu 38: b**

- **Đúng (b)**: tiêu đề tóm tắt ngắn đúng hiện tượng và điều kiện xảy ra; actual result nêu số liệu cụ thể, mức lặp lại, và dữ kiện thẻ 1881 không bị ảnh hưởng, giúp khoanh vùng (mục 5.5).
- **a sai**: tiêu đề và actual result mơ hồ, không giúp tái hiện.
- **c sai**: tiêu đề đoán nguyên nhân và quy lỗi cho người; defect report mô tả failure một cách khách quan.
- **d sai**: tiêu đề khái quát thành mọi lần nạp bằng thẻ, bỏ mất điều kiện thẻ 4242 và dữ kiện thẻ 1881 cho kết quả đúng, nên dễ dẫn developer đi sai hướng.
- **Mẹo**: báo cáo tốt nêu sự kiện quan sát được, đủ điều kiện để tái hiện, không suy diễn quá dữ liệu.

## Lời giải chương 6

**Câu 39: c**

- **Đúng (c)**: management tools tăng hiệu quả quy trình test bằng cách quản lý SDLC, requirement, test, defect, cấu hình; liên kết requirement với test và defect là ví dụ điển hình (mục 6.1).
- **a sai**: test design and implementation tools sinh test case, test data, test procedure.
- **b sai**: collaboration tools hỗ trợ giao tiếp (chat, wiki…).
- **d sai**: test execution and coverage tools chạy test tự động và đo coverage.

**Câu 40: d**

- **Đúng (d)**: dùng tool trong khi test thủ công phù hợp hơn là một rủi ro của test automation (mục 6.2); đánh giá usability cần con người, kiểm vị trí pixel không cho biết màn hình có dễ dùng không.
- **a sai**: tình huống không nhắc tới nhà cung cấp tool.
- **b sai**: tình huống không nói về effort bảo trì script.
- **c sai**: tool vẫn chạy được trên nền tảng; vấn đề là chọn sai cách test.
