# Đáp án đề thi thử CTFL số 04

Bảng đáp án, bảng chấm theo chương và lời giải từng câu của [đề 04](de-04.md), giải thích dẫn mục syllabus CTFL v4.0.1 và chỉ rõ bẫy của từng câu khó.

- **Cách chấm**: mỗi câu 1 điểm; câu chọn hai (12, 16, 39) phải đúng cả hai lựa chọn
- **Điểm đỗ**: 26/40; đề này khó hơn đề 03, đạt ≥ 30/40 là dấu hiệu tốt
- **Chương dưới 70 %**: đưa vào buổi ôn tiếp theo, ghi câu sai vào [sổ tay lỗi sai](../so-tay-loi-sai.md)
- **Ghi điểm**: bảng "Thi thử" trong [tiến độ](../tien-do.md)

## Bảng đáp án

| Câu | Đáp án | LO | K |
|---|---|---|---|
| 1 | c | FL-1.1.1 | K1 |
| 2 | d | FL-1.5.2 | K1 |
| 3 | b | FL-1.1.2 | K2 |
| 4 | a | FL-1.3.1 | K2 |
| 5 | a | FL-1.4.2 | K2 |
| 6 | c | FL-1.4.3 | K2 |
| 7 | d | FL-1.4.4 | K2 |
| 8 | b | FL-1.5.1 | K2 |
| 9 | a | FL-2.1.2 | K1 |
| 10 | c | FL-2.1.3 | K1 |
| 11 | d | FL-2.1.4 | K2 |
| 12 | b, c | FL-2.2.2 | K2 |
| 13 | b | FL-2.1.1 | K2 |
| 14 | c | FL-2.3.1 | K2 |
| 15 | d | FL-3.2.1 | K1 |
| 16 | b, e | FL-3.2.5 | K1 |
| 17 | a | FL-3.1.3 | K2 |
| 18 | b | FL-3.2.2 | K2 |
| 19 | c | FL-4.1.1 | K2 |
| 20 | b | FL-4.2.1 | K3 |
| 21 | c | FL-4.2.2 | K3 |
| 22 | a | FL-4.2.3 | K3 |
| 23 | d | FL-4.2.4 | K3 |
| 24 | a | FL-4.3.3 | K2 |
| 25 | a | FL-4.3.2 | K2 |
| 26 | d | FL-4.4.1 | K2 |
| 27 | b | FL-4.4.2 | K2 |
| 28 | c | FL-4.5.1 | K2 |
| 29 | d | FL-4.5.3 | K3 |
| 30 | c | FL-5.2.1 | K1 |
| 31 | a | FL-5.1.1 | K2 |
| 32 | b | FL-5.1.7 | K2 |
| 33 | d | FL-5.2.3 | K2 |
| 34 | c | FL-5.3.3 | K2 |
| 35 | b | FL-5.4.1 | K2 |
| 36 | b | FL-5.1.4 | K3 |
| 37 | c | FL-5.1.5 | K3 |
| 38 | a | FL-5.5.1 | K3 |
| 39 | a, c | FL-6.1.1 | K2 |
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

Câu K3 (bài tính, áp dụng): 20, 21, 22, 23, 29, 36, 37, 38. Câu có bẫy nặng nhất: 3, 6, 20, 21, 23, 25, 32, 37.

## Lời giải chương 1

**Câu 1: c**

- **Đúng (c)**: tìm và sửa defect là debugging, không phải mục tiêu test (mục 1.1.1, 1.1.2).
- **a, b, d sai** (vì chúng đều là mục tiêu test): cung cấp thông tin cho stakeholder ra quyết định, validate tính đầy đủ và đúng mong đợi, verify requirement đã được đáp ứng.
- **Bẫy**: câu hỏi NOT; "validating" nghe giống acceptance nhưng vẫn là mục tiêu test hợp lệ.

**Câu 2: d**

- **Đúng (d)**: trong whole team approach, tester làm việc chặt với business representative để đạt mức chất lượng mong muốn, gồm hỗ trợ họ tạo acceptance test phù hợp (mục 1.5.2).
- **a sai**: bất kỳ thành viên nào có kiến thức, kỹ năng cần thiết đều làm được mọi việc; vai trò không gắn với chức danh.
- **b sai**: syllabus nói whole team không phải lúc nào cũng phù hợp; ví dụ hệ thống safety-critical có thể cần mức độc lập cao.
- **c sai**: tester còn làm việc với developer để thống nhất test strategy và cách tiếp cận test automation; mọi người cùng chịu trách nhiệm về chất lượng.
- **Mẹo**: từ khóa whole team: "everyone is responsible for quality", "any team member with the necessary skills", tester cộng tác với business và developer.

**Câu 3: b**

- **Đúng (b)**: quy trình debugging khi dynamic testing gây ra failure: tái hiện failure, chẩn đoán (tìm defect), sửa defect (mục 1.1.2).
- **a sai**: chạy test và chạy lại test (confirmation testing) là testing.
- **c sai**: viết defect report là việc của testing (test execution), không thuộc debugging.
- **d sai**: hai bước đầu đúng nhưng chạy lại test để xác nhận là confirmation testing.
- **Bẫy**: chữ ONLY; một lựa chọn chỉ cần lẫn một hoạt động testing là sai.

**Câu 4: a**

- **Đúng (a)**: hệ thống đúng spec, không defect đã biết nhưng không đáp ứng nhu cầu người dùng, đó là absence-of-defects fallacy (mục 1.3.1, nguyên tắc 7).
- **b sai**: nguyên tắc này nói test không chứng minh được không còn defect; tình huống không phải về defect sót lại mà về hệ thống không hợp nhu cầu.
- **c sai**: không liên quan việc không thể test mọi tổ hợp.
- **d sai**: không nói về sự khác biệt giữa các bối cảnh.
- **Mẹo**: "đúng yêu cầu nhưng người dùng không dùng / không hài lòng" là dấu hiệu absence-of-defects fallacy.

**Câu 5: a**

- **Đúng (a)**: yếu tố bối cảnh (lĩnh vực, mức độ quan trọng, quy định pháp lý) ảnh hưởng đến mức coverage cần đạt và mức chi tiết của tài liệu test (mục 1.4.2).
- **b sai**: dự án nào cũng cần test objective; bối cảnh chỉ quyết định cách đạt.
- **c sai**: test completion vẫn cần, kiểm toán còn đòi hỏi bằng chứng đầy đủ hơn.
- **d sai**: nguyên tắc "testing is context dependent" nói điều ngược lại.

**Câu 6: c**

- **Đúng (c)**: test design tạo ra test case, test charter, coverage item, test data requirements, test environment requirements, nên chọn 1 và 4 (mục 1.4.3).
- **Test data (2) và test execution schedule (3)**: sản phẩm của test implementation.
- **Test logs (5)**: sản phẩm của test execution.
- **a, b, d sai**: đều chứa ít nhất một work product của implementation hoặc execution.
- **Bẫy**: "test data requirements" (design) và "test data" (implementation) chỉ khác một chữ.

**Câu 7: d**

- **Đúng (d)**: traceability test case ↔ requirement giúp kiểm tra requirement đã được phủ; traceability kết quả test ↔ rủi ro giúp đánh giá residual risk (mục 1.4.4).
- **a sai**: traceability không bảo đảm tìm hết defect.
- **b sai**: traceability cần trong mọi SDLC; user story cũng là test basis.
- **c sai**: requirements coverage tính từ traceability với requirement, không phải với dòng code.

**Câu 8: b**

- **Đúng (b)**: tester thường là người mang tin xấu; kỹ năng giao tiếp tốt giúp truyền đạt kết quả một cách xây dựng, tránh phản ứng phòng thủ (mục 1.5.1).
- **a, c, d sai**: đều là kỹ năng cần cho tester nhưng không giải quyết vấn đề trong tình huống (phản ứng phòng thủ khi nhận tin xấu).
- **Mẹo**: câu K2 về kỹ năng thường mô tả tình huống; chọn kỹ năng khớp trực tiếp với vấn đề đang xảy ra.

## Lời giải chương 2

**Câu 9: a**

- **Đúng (a)**: tester tham gia review work product ngay khi có bản nháp, để test sớm và phát hiện defect sớm, hỗ trợ shift left (mục 2.1.2).
- **b sai**: mỗi test level có mục tiêu và test basis riêng.
- **c sai**: không có quy định thứ tự này; static testing thường làm sớm hơn.
- **d sai**: test design nên bắt đầu sớm, trong giai đoạn phát triển tương ứng.

**Câu 10: c**

- **Đúng (c)**: ATDD: test lấy từ acceptance criteria như một phần của quá trình thiết kế hệ thống, viết trước khi phần ứng dụng tương ứng được phát triển (mục 2.1.3).
- **a sai**: đó là BDD.
- **b sai**: đó là TDD.
- **d sai**: viết test sau code không phải test-first, dù người viết là business representative.

**Câu 11: d**

- **Đúng (d)**: một lợi ích của DevOps với testing là tăng khả năng quan sát các đặc tính phi chức năng như performance efficiency, reliability (mục 2.1.4).
- **a sai**: syllabus nói rõ vẫn cần manual testing, nhất là từ góc nhìn người dùng.
- **b sai**: CI/CD giúp dựng môi trường test ổn định, không loại bỏ môi trường test.
- **c sai**: ngược lại, rủi ro regression giảm nhờ quy mô regression test tự động.

**Câu 12: b, c**

- **Đúng (b)**: thời gian pha đồ uống là performance efficiency (mục 2.2.2).
- **Đúng (c)**: cài được trên phần cứng mới không cần sửa là portability (còn gọi flexibility).
- **a, d sai**: giá tiền và điểm thưởng là chức năng (hệ thống làm gì).
- **e sai**: đo branch coverage là white-box testing, không phải non-functional testing.
- **Bẫy**: lựa chọn e không phải functional nên dễ bị chọn nhầm là non-functional; bốn test type là functional, non-functional, black-box, white-box.

**Câu 13: b**

- **Đúng (b)**: mô hình lặp và tăng dần: mỗi iteration có thể có static và dynamic testing ở nhiều test level, cần phản hồi nhanh, thường xuyên và regression testing rộng (mục 2.1.1).
- **a sai**: tester vẫn tham gia review requirement.
- **c sai**: dynamic testing diễn ra trong từng iteration.
- **d sai**: thay đổi thường xuyên làm nhu cầu regression tăng, không giảm.

**Câu 14: c**

- **Đúng (c)**: phạm vi maintenance testing phụ thuộc mức rủi ro của thay đổi, kích thước hệ thống hiện có và kích thước thay đổi (mục 2.3.1).
- **a sai**: trigger còn gồm sửa lỗi, hot fix, nâng cấp hoặc di chuyển môi trường, ngừng sử dụng.
- **b sai**: retirement cần test lưu trữ dữ liệu và thủ tục khôi phục.
- **d sai**: gồm cả kiểm tra phần thay đổi và regression testing phần không thay đổi.

## Lời giải chương 3

**Câu 15: d**

- **Đúng (d)**: phản hồi sớm và thường xuyên giúp báo sớm vấn đề chất lượng tiềm ẩn, tránh hiểu sai requirement (mục 3.2.1).
- **a sai**: ngược hẳn mục đích của phản hồi sớm.
- **b sai**: không thay thế acceptance testing.
- **c sai**: phản hồi không phải để đổ trách nhiệm.

**Câu 16: b, e**

- **Đúng (b)**: review theo từng phần nhỏ để reviewer không mất tập trung (mục 3.2.5).
- **Đúng (e)**: mục tiêu rõ ràng và exit criteria đo được.
- **a sai**: đánh giá người tham gia không bao giờ được là mục tiêu của review.
- **c sai**: cần cho đủ thời gian chuẩn bị.
- **d sai**: sự ủng hộ của quản lý là yếu tố thành công.

**Câu 17: a**

- **Đúng (a)**: biến chưa gán giá trị đã dùng là loại defect code mà static testing (static analysis) phát hiện dễ hơn (mục 3.1.3).
- **b sai**: memory leak sau 48 giờ chạy là vấn đề phụ thuộc thực thi, dynamic testing (reliability) phát hiện.
- **c sai**: thời gian phản hồi dưới tải là performance efficiency, cần chạy code.
- **d sai**: tính sai giá là lỗi chức năng; dynamic testing phát hiện tự nhiên qua failure.

**Câu 18: b**

- **Đúng (b)**: review initiation bảo đảm mọi người, mọi thứ sẵn sàng: có quyền truy cập work product, hiểu vai trò, nhận đủ tài liệu cần thiết (mục 3.2.2).
- **a sai**: planning xác định phạm vi review (mục đích, work product, đặc tính chất lượng, exit criteria, effort, thời gian).
- **c sai**: individual review là lúc reviewer đọc và ghi anomaly.
- **d sai**: communication and analysis là phân tích, thảo luận anomaly, quyết định trạng thái và hành động.
- **Bẫy**: planning và initiation hay bị nhầm; "mọi người đã có tài liệu, hiểu vai trò chưa" là initiation.

## Lời giải chương 4

**Câu 19: c**

- **Black-box** (dựa trên đặc tả, mục 4.1): 1 (acceptance criteria) và 4 (state diagram trong spec).
- **White-box** (dựa trên cấu trúc): 3 (branch của code).
- **Experience-based**: 2 (error guessing từ failure đã biết) và 5 (exploratory testing theo test charter).
- **Đúng (c)**.
- **a sai**: 3 là white-box, 4 là black-box (state transition testing).
- **b sai**: 5 là exploratory testing, thuộc experience-based dù có time-box và charter.
- **d sai**: acceptance criteria (1) là đặc tả, không phải cấu trúc bên trong.
- **Bẫy**: "có tài liệu" (charter, time-box) không biến exploratory testing thành black-box.

**Câu 20: b**

- **Phân vùng weight**: ≤ 0.0 (invalid), 0.1–2.0, 2.1–10.0, 10.1–30.0, > 30.0 (invalid), tổng 5.
- **Phân vùng zone**: Domestic, EU, World, tổng 3 (danh sách thả xuống không cho chọn giá trị khác).
- **Each Choice** (mục 4.2.1): mỗi phân vùng của mỗi tham số được phủ ít nhất một lần, không cần tổ hợp. Số test tối thiểu = số phân vùng của tham số có nhiều phân vùng nhất = 5.
- **Ví dụ 5 test**: (1.0, Domestic), (5.0, EU), (20.0, World), (−1.0, Domestic), (35.0, EU).
- **a sai**: 3 chỉ đủ cho zone hoặc 3 phân vùng valid của weight.
- **c sai**: 8 = 5 + 3, cộng thay vì ghép phân vùng của hai tham số vào cùng test.
- **d sai**: 15 = 5 × 3, là tổ hợp đầy đủ, vượt yêu cầu của Each Choice.

**Câu 21: c** (cùng dạng với đề mẫu B, câu BVA 3-value về độ dài mật khẩu)

```mermaid
flowchart LR
    A["Too low: 0 .. 2"] --- B["Accepted: 3 .. 22"] --- C["Exceeds limit: 23 .. 99"]
```

- **Giá trị biên** (min và max của mọi phân vùng, mục 4.2.2): 0, 2, 3, 22, 23, 99.
- **3-value BVA**: mỗi giá trị biên cùng hai hàng xóm, bỏ giá trị không nhập được (−1, 100):
  - 0 → 0, 1;
  - 2 → 1, 2, 3;
  - 3 → 2, 3, 4;
  - 22 → 21, 22, 23;
  - 23 → 22, 23, 24;
  - 99 → 98, 99.
- **Gộp, bỏ trùng**: 0, 1, 2, 3, 4, 21, 22, 23, 24, 98, 99 = 11.
- **a sai**: 6 là số coverage item của 2-value BVA (0, 2, 3, 22, 23, 99), hoặc chỉ lấy 3-value quanh hai biên của phân vùng hợp lệ (2, 3, 4, 21, 22, 23).
- **b sai**: 8 là 2-value BVA có tính thêm −1 và 100, hoặc 3-value quanh 3 và 22 cộng thêm 0, 99 mà quên hàng xóm 1 và 98.
- **d sai**: 13 tính cả −1 và 100, nhưng ô nhập không nhận các giá trị này nên chúng không thuộc phân vùng nào.
- **Bẫy**: phân vùng invalid có biên trên / dưới cụ thể (0, 99) thì các biên đó cũng là coverage item.

**Câu 22: a**

- **Ánh xạ**: TC1 (hết hạn) → R1; TC2 (còn hạn, hết lượt) → R2; TC3 (còn hạn, còn lượt, không kiểm soát) → R4. R3 chưa được phủ.
- **Coverage** (mục 4.2.3): coverage item là các cột khả thi của bảng đã cho; 3/4 = 75 %.
- **Đúng (a)**: thêm test còn hạn, còn lượt, thuốc kiểm soát → R3, đạt 100 %.
- **b sai**: coverage tính trên bảng đang dùng (đã rút gọn, 4 cột), không phải bảng đầy đủ 8 cột.
- **c sai**: test đó rơi vào R1 (đã phủ).
- **d sai**: A2 (pharmacist approval) chưa từng được chạy; và coverage tính theo cột, không theo action.

**Câu 23: d**

```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> Authorized : SwipeCard
    Available --> Faulted : Error
    Authorized --> Available : SwipeCard
    Authorized --> Charging : PlugIn
    Authorized --> Faulted : Error
    Charging --> Available : Unplug
    Charging --> Faulted : Error
    Faulted --> Available : Repair
```

- **Đếm**: bảng có 4 × 5 = 20 ô; 8 ô có trạng thái đích (valid transition), 12 ô trống (invalid transition).
- **All transitions coverage** (mục 4.2.4): phải chạy mọi valid transition và thử mọi invalid transition.
- **Ràng buộc đề**: mỗi test thử tối đa 1 invalid transition rồi kết thúc, nên cần ít nhất 12 test cho 12 invalid transition.
- **8 valid transition** chạy được ở phần đầu của 12 test này (ví dụ: SwipeCard, PlugIn, Unplug rồi thử PlugIn ở Available), nên không cần test riêng.
- **Đúng (d)**: 12.
- **a sai**: 8 chỉ là số valid transition (đủ cho valid transitions coverage, không đủ cho all transitions).
- **b sai**: 13 là thêm một test riêng cho valid transition, không cần thiết.
- **c sai**: 20 là số ô, coi mỗi transition một test.

**Câu 24: a**

- **Đúng (a)**: coverage measure cho thước đo khách quan về phần code đã được chạy, và cung cấp thông tin để sinh thêm test nhằm tăng coverage; chỉ làm black-box testing thì không đo được code coverage thực tế (mục 4.3.3).
- **b sai**: test black-box pass không có nghĩa đã chạy hết code; chính vì vậy cần đo coverage.
- **c sai**: branch coverage chỉ nói về code đã có; nếu một requirement không được hiện thực, white-box có thể không phát hiện thiếu sót đó.
- **d sai**: white-box dùng được trong static testing, ví dụ dry run code chưa chạy được, pseudocode, logic mức cao.
- **Mẹo**: giá trị của white-box: thấy toàn bộ phần hiện thực, đo coverage khách quan, dùng được cả khi spec kém; điểm yếu: không thấy requirement bị bỏ sót.

**Câu 25: a**

- **Statement coverage**: 1 test với usage > 100 và isSenior = true chạy mọi dòng (5 và 9 đều được chạy) (mục 4.3.1).
- **Branch coverage**: mỗi `if` có nhánh true và false; cần thêm 1 test usage ≤ 100, isSenior = false. Tổng 2 test (mục 4.3.2).
- **Đúng (a)**: 1 và 2.
- **b sai**: statement coverage chỉ cần 1 vì `if` không có `else`.
- **c, d sai**: 4 là số tổ hợp true / false của hai quyết định; branch coverage không đòi hỏi tổ hợp.
- **Bẫy**: `if` không có `else` là dấu hiệu statement coverage cần ít test hơn branch coverage.

**Câu 26: d**

- **Đúng (d)**: error guessing dự đoán error, defect, failure dựa trên kiến thức của tester, ví dụ loại error developer hay mắc và failure đã gặp ở ứng dụng tương tự (mục 4.4.1); ở đây là lỗi tính giá khi phiên sạc vắt qua hai khung giá.
- **a sai**: tình huống không dùng danh sách mục cần kiểm (checklist).
- **b sai**: exploratory testing thiết kế, chạy và đánh giá test đồng thời trong lúc tìm hiểu test object; ở đây tester thiết kế test có chủ đích từ một lỗi dự đoán trước.
- **c sai**: không dùng mô hình trạng thái nào.
- **Bẫy**: "biết từ dự án trước developer hay sai ở chỗ X, nên thiết kế test nhắm vào X" là dấu hiệu chuẩn của error guessing.

**Câu 27: b**

- **Đúng (b)**: session-based exploratory testing diễn ra trong time-box, theo test charter chứa mục tiêu test, thường có debriefing sau phiên (mục 4.4.2).
- **a sai**: exploratory testing thiết kế, chạy, đánh giá test đồng thời.
- **c sai**: có thể dùng kỹ thuật khác, ví dụ EP, trong phiên exploratory.
- **d sai**: hiệu quả hơn khi tester có kinh nghiệm, kiến thức miền và kỹ năng phân tích, sáng tạo.

**Câu 28: c**

- **Đúng (c)**: viết user story cộng tác có thể dùng brainstorming, mind mapping; nếu stakeholder không biết test story thế nào, có thể story chưa rõ (mục 4.5.1).
- **a sai**: user story nên viết với cả ba góc nhìn business, development, testing.
- **b sai**: định dạng phổ biến là "As a… I want… so that…"; Given/When/Then là một dạng acceptance criteria.
- **d sai**: card chỉ là phương tiện mô tả story; acceptance criteria thuộc confirmation, chi tiết nằm ở conversation.

**Câu 29: d**

- **Đúng (d)**: người lớn, 5 ngày, bắt đầu ngày mai: 5 × 50 = 250, giảm 10 % → 225 EUR; thỏa AC1–AC4 (mục 4.5.3).
- **a sai**: 4 ngày không được giảm giá (AC3 cần từ 5 ngày): đúng phải là 4 × 30 = 120 EUR.
- **b sai**: 1 ngày vi phạm AC1 (2–7 ngày), phải bị từ chối.
- **c sai**: số tiền 7 × 30 × 0.9 = 189 tính đúng, nhưng ngày bắt đầu hôm qua vi phạm AC4, phải bị từ chối.
- **Bẫy**: lựa chọn c tính đúng giá nhưng sai điều kiện; luôn kiểm đủ mọi AC, không chỉ phép tính.

## Lời giải chương 5

**Câu 30: c**

- **Tính** (mục 5.2.1): R1 = 4 × 2 = 8; R2 = 2 × 5 = 10; R3 = 3 × 3 = 9; R4 = 5 × 1 = 5.
- **Đúng (c)**: R2 có risk level cao nhất (10).
- **a, b, d sai**: R4 có likelihood cao nhất nhưng risk level thấp nhất; R3 cân đối nhưng chỉ 9.

**Câu 31: a**

- **Đúng (a)**: test plan có phần stakeholder (vai trò, trách nhiệm, nhu cầu tuyển dụng và đào tạo) và phần communication (hình thức, tần suất) (mục 5.1.1).
- **b sai**: test log là sản phẩm của test execution.
- **c sai**: kết quả thực tế của lần chạy test không thuộc kế hoạch.
- **d sai**: phân tích nguyên nhân defect là việc sau test, có thể nằm trong defect report hay retrospective.

**Câu 32: b**

- **Đúng (b)**: usability testing thuộc Q3 (business facing, critique the product) cùng exploratory testing và user acceptance testing (mục 5.1.7).
- **a sai**: Q4 chứa smoke test và non-functional test **ngoại trừ usability**.
- **c sai**: UX prototype ở Q2 (support the team), không phải usability testing.
- **d sai**: Q1 chứa component test và component integration test.
- **Bẫy**: usability là non-functional nhưng không ở Q4; đây là ngoại lệ hay bị hỏi.

**Câu 33: d**

- **Đúng (d)**: kết quả product risk analysis dùng để xác định test scope, chọn test level và đề xuất test type cần làm (mục 5.2.3); rủi ro thời gian phản hồi dưới tải cần performance testing với tải thực tế, ví dụ ở system test level.
- **a sai**: statement coverage của component test đo phần code đã chạy, không cho biết thời gian phản hồi khi nhiều nhà thuốc dùng cùng lúc.
- **b sai**: đánh giá câu chữ cảnh báo là usability, không nhắm vào rủi ro hiệu năng.
- **c sai**: rủi ro non-functional vẫn là product risk và thuộc phạm vi test; loại bỏ nó đi ngược mục đích risk-based testing.
- **Mẹo**: risk analysis không chỉ quyết định "test bao nhiêu" mà cả "test loại gì, ở level nào".

**Câu 34: c**

- **Đúng (c)**: dashboard (CI/CD dashboard, task board, burn-down chart) cung cấp thông tin cập nhật mọi lúc, phù hợp nhóm phân tán khác múi giờ (mục 5.3.3).
- **a sai**: họp trực tiếp hằng tuần khó với nhóm ba múi giờ và không cập nhật liên tục.
- **b sai**: completion report chỉ có ở cuối, không phản ánh trạng thái hiện tại.
- **d sai**: email gửi riêng test manager không đến được cả nhóm.

**Câu 35: b**

- **Đúng (b)**: với configuration item phức tạp như môi trường test, CM ghi lại thành phần, quan hệ và phiên bản (mục 5.4).
- **a sai**: CM áp dụng cho cả testware (test plan, test case, test script, test log, test report…).
- **c sai**: baseline vẫn thay đổi được, nhưng chỉ qua quy trình change control chính thức.
- **d sai**: CI/CD thường bao gồm CM tự động trong pipeline DevOps.

**Câu 36: b**

- **Tính** (mục 5.1.4, estimation based on ratios):
  - back end: dev : test = 4 : 1 → test = 600 / 4 = 150 person-days;
  - front end: dev : test = 3 : 2 → test = 300 × 2 / 3 = 200 person-days;
  - tổng = 350 person-days.
- **Đúng (b)**: 350.
- **a sai**: 225 = 900 / 4, áp tỉ lệ back end cho cả dự án.
- **c sai**: 250 = 150 + 300 / 3, đọc nhầm tỉ lệ 3 : 2 thành test = dev / 3.
- **d sai**: 600 = 900 × 2 / 3, áp tỉ lệ front end cho cả dự án (cũng bằng 150 + 450 khi đảo ngược tỉ lệ front end).
- **Mẹo**: viết tỉ lệ thành phân số test / dev trước khi nhân: 1/4 và 2/3.

**Câu 37: c** (cùng dạng với đề mẫu D câu 32)

- **Additional coverage prioritization** (mục 5.1.5): test có coverage cao nhất chạy trước; mỗi test tiếp theo là test thêm được nhiều requirement chưa phủ nhất.
- **Bước 1**: TC1 phủ 5 requirement, chạy đầu tiên; đã phủ R1–R5.
- **Bước 2**: phần phủ thêm của TC2 = 0, TC3 = 3 (R6, R7, R8), TC4 = 1 (R6), TC5 = 1 (R7). Chọn TC3.
- **Đúng (c)**: TC3.
- **a sai**: TC2 đứng thứ hai nếu xếp theo tổng coverage (coverage-based thường), nhưng phần phủ thêm của nó bằng 0.
- **b, d sai**: mỗi test chỉ phủ thêm 1 requirement.
- **Bẫy**: đọc kỹ "additional coverage", tránh chọn theo tổng coverage.

**Câu 38: a**

- **Đúng (a)**: expected result "The correct shipping cost is displayed" không kiểm chứng được; defect report cần kết quả mong đợi cụ thể và nguồn (bảng giá) để developer xác định đúng sai (mục 5.5.1).
- **b sai**: báo cáo defect không nhằm đổ lỗi cá nhân.
- **c sai**: severity (mức tác động) và priority (mức khẩn cấp sửa) độc lập; severity Medium, priority High là hợp lệ.
- **d sai**: thông tin môi trường là nội dung bắt buộc nên có, giúp tái hiện.
- **Bẫy**: lựa chọn c dựa trên hiểu lầm phổ biến về severity và priority.

## Lời giải chương 6

**Câu 39: a, c**

- **Đúng (a, c)**: static testing tools hỗ trợ tester thực hiện review và static analysis (mục 6.1): kiểm code theo coding standard là static analysis; ghi và trao đổi anomaly trên tài liệu requirement là hỗ trợ review.
- **b sai**: đo coverage khi chạy test là test execution and coverage tools.
- **d sai**: theo dõi defect là management tools.
- **e sai**: sinh test data là test design and implementation tools.

**Câu 40: d**

- **Đúng (d)**: chọn tool không phù hợp, ví dụ không tuân thủ quy định hay tiêu chuẩn an toàn, là rủi ro của automation (mục 6.2).
- **a, b, c sai**: đánh giá khách quan hơn, rút ngắn thời gian chạy test, dễ truy cập thông tin cho báo cáo đều là lợi ích.
