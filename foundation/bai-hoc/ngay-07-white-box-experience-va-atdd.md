# Ngày 7: white-box, experience-based, collaboration (ATDD) và ôn tổng chương 4

Giáo án buổi 7: học phần còn lại của chương 4 (statement / branch coverage, ba kỹ thuật dựa trên kinh nghiệm, user story, acceptance criteria, ATDD), rồi ôn tổng cả chương trước khi làm đề tự soạn đầu tiên.

- **Learning objective**: FL-4.3.1 → FL-4.5.3 (8 K2, 1 K3); ôn tổng FL-4.1.1 → FL-4.5.3
- **Thời lượng**: ≈ 120 phút
- **Số câu trong đề liên quan**: 6 / 40 cho các LO mới của ngày (5 K2 + 1 K3, câu 24–29 ở đề mẫu A–D); cả chương 4 là 11 câu (6 K2 + 5 K3)
- **Chuẩn bị**: [lý thuyết chương 4](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md), [công thức statement / branch](../on-tap-nhanh/cong-thuc.md#5-statement-coverage-và-branch-coverage), [statement và branch hay nhầm](../kinh-nghiem/loi-hay-sai.md#12-statement-coverage-và-branch-coverage), điểm phải nhớ của [ngày 5](ngay-05-ep-va-bva.md#điểm-phải-nhớ) và [ngày 6](ngay-06-decision-table-va-state-transition.md#điểm-phải-nhớ)

## Mục tiêu buổi học

Học xong bạn làm được:

- Tính statement coverage và branch coverage trên pseudocode hoặc control flow graph, giải thích vì sao branch coverage bao hàm statement coverage (FL-4.3.1, FL-4.3.2, K2).
- Giải thích điểm mạnh, điểm yếu của white-box testing và cách nó bổ sung cho black-box (FL-4.3.3, K2).
- Phân biệt error guessing (fault attack), exploratory testing (session-based) và checklist-based testing qua tình huống (FL-4.4.1 → FL-4.4.3, K2).
- Giải thích 3 C, INVEST, cách viết user story cộng tác, và phân loại acceptance criteria scenario-oriented / rule-oriented (FL-4.5.1, FL-4.5.2, K2).
- Dùng ATDD để tạo test case từ acceptance criteria, đúng thứ tự và đúng phạm vi story (FL-4.5.3, K3).

## Lộ trình buổi học

| Bước | Việc làm | Thời gian | Link |
|---|---|---|---|
| 1 | Đọc lại sổ tay lỗi sai, nhất là câu sai của ngày 5 và 6 | 10 phút | [sổ tay lỗi sai](../so-tay-loi-sai.md) |
| 2 | White-box: statement testing, branch testing, giá trị của white-box | 20 phút | [FL-4.3.1](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#fl-431-k2-explain-statement-testing--giải-thích-kiểm-thử-câu-lệnh) · [FL-4.3.2](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#fl-432-k2-explain-branch-testing--giải-thích-kiểm-thử-nhánh) · [FL-4.3.3](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#fl-433-k2-explain-the-value-of-white-box-testing--giải-thích-giá-trị-của-white-box-testing) |
| 3 | Experience-based: error guessing, exploratory, checklist-based | 15 phút | [FL-4.4.1](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#fl-441-k2-explain-error-guessing--giải-thích-đoán-lỗi) · [FL-4.4.2](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#fl-442-k2-explain-exploratory-testing--giải-thích-kiểm-thử-khám-phá) · [FL-4.4.3](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#fl-443-k2-explain-checklist-based-testing--giải-thích-kiểm-thử-theo-checklist) |
| 4 | Collaboration: user story, acceptance criteria, ATDD | 25 phút | [FL-4.5.1](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#fl-451-k2-explain-how-to-write-user-stories-in-collaboration--giải-thích-cách-viết-user-story-cộng-tác) · [FL-4.5.2](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#fl-452-k2-classify-the-different-options-for-writing-acceptance-criteria--phân-loại-cách-viết-acceptance-criteria) · [FL-4.5.3](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#fl-453-k3-use-acceptance-test-driven-development-atdd-to-derive-test-cases--áp-dụng-atdd-để-tạo-test-case) |
| 5 | Che lời giải, tự làm lại hai bài mẫu rồi so | 15 phút | [Làm mẫu](#làm-mẫu) |
| 6 | Ôn tổng chương 4: đọc lại điểm phải nhớ ngày 5, 6 và bảng tổng hợp coverage | 10 phút | [bảng tổng hợp coverage](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#bảng-tổng-hợp-coverage) |
| 7 | Kiểm tra cuối buổi: 10 câu, bấm giờ 20 phút, chấm, đọc giải thích | 20 phút | [Kiểm tra cuối buổi](#kiểm-tra-cuối-buổi) |
| 8 | Cập nhật tiến độ, sổ tay lỗi sai, checklist LO | 5 phút | [Tự đánh giá](#tự-đánh-giá) |

- Còn thời gian: làm câu luyện 15–33 trong file lý thuyết chương 4; ưu tiên câu 27–28 (FL-4.5.1), vì bài kiểm tra cuối buổi không có câu riêng cho LO này.

## Điểm phải nhớ

| Ý | Nội dung | LO |
|---|---|---|
| Statement coverage | Coverage item là **executable statement**; coverage = câu lệnh đã chạy / tổng câu lệnh thực thi được | FL-4.3.1 |
| 100 % statement | Mọi câu lệnh, kể cả câu chứa defect, đã chạy; nhưng chưa chắc gây failure (defect phụ thuộc dữ liệu, vd chia cho 0) và chưa chắc phủ mọi branch | FL-4.3.1 |
| Branch | Chuyển điều khiển giữa hai node của control flow graph: **unconditional** (chạy thẳng) hoặc **conditional** (kết quả quyết định) | FL-4.3.2 |
| Branch coverage | Branch đã chạy / **tổng số branch** (cả hai loại) | FL-4.3.2 |
| Subsume | 100 % branch ⇒ 100 % statement, không có chiều ngược lại; 100 % branch không ⇒ mọi path | FL-4.3.2 |
| Điểm mạnh white-box | Xét toàn bộ phần cài đặt, nên tìm được defect khi đặc tả mơ hồ, lỗi thời, thiếu | FL-4.3.3 |
| Điểm yếu white-box | Requirement không được cài thì có thể không phát hiện (defect of omission) | FL-4.3.3 |
| White-box tĩnh | Dùng được trong static testing: dry run, review code chưa chạy được, pseudocode | FL-4.3.3 |
| Đo coverage | Chỉ làm black-box thì không đo được code coverage thực tế; white-box cho số đo khách quan để thêm test | FL-4.3.3 |
| Error guessing | Dựa trên: ứng dụng đã chạy thế nào, loại error dev hay mắc, failure ở ứng dụng tương tự; nhóm lỗi: input, output, logic, computation, interfaces, data | FL-4.4.1 |
| Fault attack | Lập / lấy danh sách error, defect, failure có thể có, rồi thiết kế test để lộ chúng | FL-4.4.1 |
| Exploratory | Thiết kế, chạy, đánh giá **cùng lúc** khi đang học về đối tượng test; dùng được kỹ thuật khác bên trong (vd EP) | FL-4.4.2 |
| Session-based | Time box · test charter chứa test objective · debriefing · test session sheet | FL-4.4.2 |
| Khi nào exploratory | Đặc tả ít hoặc kém, áp lực thời gian lớn, bổ sung cho kỹ thuật chính thức; hiệu quả hơn khi tester có kinh nghiệm, nghiệp vụ, kỹ năng phân tích, tò mò, sáng tạo | FL-4.4.2 |
| Checklist | Chứa **test condition**, thường dạng câu hỏi, kiểm được riêng rẽ và trực tiếp; không chứa mục tự động được, mục hợp làm entry / exit criteria, mục quá chung | FL-4.4.3 |
| Checklist mức cao | Không có test case chi tiết thì checklist cho hướng dẫn và mức nhất quán; checklist mức cao: coverage có thể cao hơn, khả năng lặp lại thấp hơn | FL-4.4.3 |
| Collaboration-based | Tập trung cả vào **tránh defect** (defect avoidance) nhờ cộng tác, giao tiếp | FL-4.5 |
| User story | 3 C: Card (phương tiện ghi) · Conversation (cách phần mềm được dùng) · Confirmation (acceptance criteria); story tốt theo INVEST; viết chung từ ba góc nhìn business, development, testing | FL-4.5.1 |
| Acceptance criteria | Scenario-oriented (Given/When/Then) · rule-oriented (danh sách gạch đầu dòng, bảng input-output); dạng riêng được nếu rõ ràng, không mơ hồ | FL-4.5.2 |
| Mục đích của AC | Xác định phạm vi story · đạt đồng thuận · mô tả kịch bản positive và negative · cơ sở cho acceptance testing · lập kế hoạch, ước lượng chính xác | FL-4.5.2 |
| ATDD | Test-first: specification workshop → test case (trước khi cài) → positive → negative → non-functional; phủ mọi đặc điểm của story, không vượt ra ngoài story, không có hai test cùng một đặc điểm | FL-4.5.3 |

Nhận diện kỹ thuật qua từ khóa của đề (diễn giải, gom từ mục 4.3–4.4):

| Đề mô tả | Kỹ thuật |
|---|---|
| Danh sách lỗi / failure có thể có, thiết kế test để gây ra chúng | Error guessing, dạng fault attack |
| Charter, time box, debriefing, thiết kế và chạy cùng lúc | Exploratory testing (session-based) |
| Danh sách câu hỏi kiểm tra, heuristic usability | Checklist-based testing |
| Mọi kết quả của mọi quyết định trong code | Branch testing |
| Mọi câu lệnh thực thi được | Statement testing |

## Làm mẫu

Hai bài với số liệu tự đặt, khác ví dụ trong file lý thuyết.

### Bài 1: statement coverage và branch coverage (FL-4.3.1, FL-4.3.2)

Đoạn mã tính giảm giá cho khách hàng thân thiết:

```text
1  read points, isVip
2  discount = 0
3  if points >= 1000 then
4      discount = 10
5      if isVip then
6          discount = discount + 5
7      endif
8  endif
9  if discount = 0 then
10     print "No discount"
11 endif
12 print discount
```

Bước 1, đếm câu lệnh thực thi được: dòng 1, 2, 3, 4, 5, 6, 9, 10, 12 → **9** (diễn giải, giống cách đếm của file lý thuyết: `endif` chỉ là cú pháp đóng khối, không đếm).

Bước 2, vẽ control flow graph và đếm branch:

```mermaid
flowchart TD
    A{"A: dòng 1-3, points >= 1000 ?"}
    B{"B: dòng 4-5, isVip ?"}
    C["C: dòng 6, cộng 5"]
    D{"D: dòng 9, discount = 0 ?"}
    E["E: dòng 10, in No discount"]
    F(["F: dòng 12, in discount"])
    A -->|"b1: T"| B
    A -->|"b2: F"| D
    B -->|"b3: T"| C
    B -->|"b4: F"| D
    C -->|"b5"| D
    D -->|"b6: T"| E
    D -->|"b7: F"| F
    E -->|"b8"| F
```

- 8 branch: 6 conditional (b1, b2, b3, b4, b6, b7) và 2 unconditional (b5, b8).

Bước 3, test từng bước và tính cộng dồn:

| Test | Input | Câu lệnh chạy | Branch chạy | Statement cộng dồn | Branch cộng dồn |
|---|---|---|---|---|---|
| T1 | points = 1200, isVip = true | 1, 2, 3, 4, 5, 6, 9, 12 | b1, b3, b5, b7 | 8 / 9 = **88,9 %** | 4 / 8 = **50 %** |
| T2 | points = 500, isVip = false | 1, 2, 3, 9, 10, 12 | b2, b6, b8 | 9 / 9 = **100 %** | 7 / 8 = **87,5 %** |
| T3 | points = 1000, isVip = false | 1, 2, 3, 4, 5, 9, 12 | b1, b4, b7 | 9 / 9 = 100 % | 8 / 8 = **100 %** |

Bước 4, nhận xét:

- Sau T1 + T2: statement đã 100 % nhưng branch mới 87,5 %; nhánh còn thiếu là b4 (đủ điểm nhưng không VIP), vì `if isVip` không có `else` nên nhánh false không có câu lệnh nào.
- T3 chọn đúng biên points = 1000 để vừa phủ b4 vừa kiểm điều kiện `>=` (kết hợp ý tưởng BVA, kinh nghiệm).
- Bộ T1–T3 đạt 100 % branch, kéo theo 100 % statement; nhưng không phủ mọi path (vd path b1 → b4 → b6 không thể xảy ra vì discount = 10).

### Bài 2: ATDD cho một user story (FL-4.5.3)

**User story**: "Là chủ shop trên sàn thương mại điện tử, tôi muốn tạo mã giảm giá theo phần trăm, để kích cầu vào dịp khuyến mãi."

Bước 1, specification workshop (PO, dev, tester) chốt acceptance criteria dạng rule-oriented:

- AC1: Mức giảm là số nguyên từ 5 % đến 50 %.
- AC2: Mã dài 6–10 ký tự, chỉ gồm chữ in hoa và chữ số.
- AC3: Mã không trùng với mã đang hoạt động khác của shop.
- AC4: Ngày hết hạn phải sau ngày hiện tại.
- AC5: Mã mới tạo dùng được ở trang thanh toán trong tối đa 60 giây.
- Chỗ mơ hồ đã giải quyết trong workshop: "nhập chữ thường thì sao?" → từ chối, ghi vào AC2; "50 % có được không?" → được, ghi "từ 5 % đến 50 %".

Bước 2, test positive trước:

- TC1 (AC1, AC2, AC4): Given shop chưa có mã nào, When tạo mã "TET2027" giảm 20 %, hết hạn ngày mai, Then mã được lưu với trạng thái "Hoạt động".

Bước 3, test negative, dùng BVA cho các giới hạn (kỹ thuật mục 4.2.2 dùng được trong ATDD):

- TC2 (AC1, ngay dưới biên 5): mức giảm 4 % → báo "Mức giảm phải từ 5 % đến 50 %", không lưu mã.
- TC3 (AC1, ngay trên biên 50): mức giảm 51 % → cùng thông báo, không lưu mã.
- TC4 (AC2, độ dài): mã "SALE5" (5 ký tự) → báo lỗi độ dài.
- TC5 (AC2, ký tự): mã "sale2027" (chữ thường) → báo chỉ dùng chữ in hoa và chữ số.
- TC6 (AC3): Given shop đang có mã hoạt động "TET2027", When tạo lại "TET2027" → báo "Mã đã tồn tại".
- TC7 (AC4, biên): ngày hết hạn là hôm nay → báo ngày hết hạn phải sau hôm nay.

Bước 4, test non-functional cuối cùng:

- TC8 (AC5): Given vừa tạo mã "HE2027" giảm 10 %, When khách áp mã ở trang thanh toán sau 60 giây, Then đơn được giảm 10 %.

Bước 5, rà lại theo quy tắc của syllabus 4.5.3:

| Test case | AC1 | AC2 | AC3 | AC4 | AC5 |
|---|---|---|---|---|---|
| TC1 | X | X | | X | |
| TC2, TC3 | X | | | | |
| TC4, TC5 | | X | | | |
| TC6 | | | X | | |
| TC7 | | | | X | |
| TC8 | | | | | X |

- Mọi AC có ít nhất một test; thứ tự positive → negative → non-functional.
- TC2 và TC3 cùng AC1 nhưng kiểm hai phía khác nhau, không phải hai test mô tả cùng một đặc điểm.
- Loại test vượt phạm vi: "gửi thông báo mã mới cho người theo dõi shop" hay "báo cáo doanh thu theo mã" không có trong story nên không viết.
- Nếu team dùng 2-value BVA đầy đủ, thêm test positive tại biên 5 %, 50 %, mã 6 và 10 ký tự (biên 11 ký tự làm tương tự TC4).

## Kiểm tra cuối buổi

Làm trong 20 phút, không xem lời giải. Tỉ lệ: 7 câu K2 (FL-4.3.1 → FL-4.5.2) và 3 câu K3 (ATDD và hai câu ôn tổng chương 4).

**Câu 1**

Consider the following pseudocode:

```text
1  read age, isMember
2  price = 12
3  if age < 12 then
4      price = 6
5  endif
6  if isMember then
7      price = price - 2
8  endif
9  print price
```

Test case T1 uses age = 30 and isMember = false. What statement coverage does T1 achieve?

a) 56%

b) 71%

c) 78%

d) 100%

Select ONE option.

**Câu 2**

Consider the following control flow graph. Nodes 2 and 4 are decisions.

```mermaid
flowchart TD
    N1["1"] --> N2{"2"}
    N2 -->|"T"| N3["3"]
    N3 --> N4{"4"}
    N4 -->|"T"| N5["5"]
    N4 -->|"F"| N2
    N5 --> N2
    N2 -->|"F"| N6["6"]
```

A test case executes the path 1 → 2 → 3 → 4 → 5 → 2 → 6.

What branch coverage does this test case achieve?

a) 43%

b) 75%

c) 86%

d) 100%

Select ONE option.

**Câu 3**

A team has tested a new invoicing component only with black-box test techniques. Which of the following can white-box testing provide that black-box testing alone cannot?

a) The detection of requirements that were never implemented in the component

b) An objective measurement of the code coverage achieved by the tests

c) Test cases that remain valid when the implementation changes but the required behavior stays the same

d) Test cases that can be designed before any design or code of the component exists

Select ONE option.

**Câu 4**

A tester applies error guessing to an online shop. Which of the following anticipated problems is an example of a DATA problem?

a) The order total is displayed with the wrong currency symbol

b) The calculation of the delivery date does not handle leap years

c) A counter of items in the basket is not reset to zero after an order has been placed

d) The payment module and the order module exchange the amount in different units (cents and euros)

Select ONE option.

**Câu 5**

A test manager plans session-based exploratory testing for a new insurance claims portal.

Which TWO of the following factors are MOST likely to make the exploratory testing more effective?

a) Detailed test procedures are written and reviewed before each session

b) The tester has good knowledge of the insurance domain

c) The tester has never used similar applications, so the tester is not biased

d) The tester is curious and creative

e) The sessions are run without test objectives, so that the tester is not restricted in any way

Select TWO options.

**Câu 6**

A team must test a new mobile app, but there are no detailed test cases and there is no time to write them. The team decides to use checklist-based testing.

Which of the following BEST describes what checklist-based testing can provide in this situation?

a) Identical test steps in every test run, so that the results are fully repeatable

b) An objective measurement of the code coverage achieved by the tests

c) A guarantee that all high-severity defects will be found, because the checklist reflects past defects

d) Guidelines and some degree of consistency for the testing

Select ONE option.

**Câu 7**

The following acceptance criteria were written for user stories of an online shop:

Criterion 1: Given the cart contains items worth 80 EUR, when the customer applies the code SAVE10, then the total is 72 EUR.

Criterion 2:

| Cart value | Shipping fee |
|---|---|
| Below 50 EUR | 4.90 EUR |
| 50 EUR or more | Free |

Criterion 3:

- A discount code can be used only once per customer
- A discount code cannot be combined with another discount code

Which of the following correctly classifies these acceptance criteria?

a) 1: scenario-oriented; 2: rule-oriented; 3: rule-oriented

b) 1: scenario-oriented; 2: scenario-oriented; 3: rule-oriented

c) 1: rule-oriented; 2: rule-oriented; 3: scenario-oriented

d) 1: scenario-oriented; 2: process-oriented; 3: rule-oriented

Select ONE option.

**Câu 8**

A team uses ATDD for the following user story:

> As a gym member, I want to book a group fitness class online, so that I am sure to get a place.

Acceptance criteria:

- AC1: Bookings open 7 days before the class and close 2 hours before the class starts.
- AC2: A class has at most 20 participants; when it is full, the member can join a waiting list.
- AC3: A member can hold at most 3 future bookings at the same time.

Which of the following is the BEST example of an ATDD test case for this user story?

a) Given a class has 20 booked participants, when a member books it, then the booking is confirmed and the class has 21 participants

b) Given a member holds 3 future bookings, when the member books another class starting in 2 days, then the booking is confirmed

c) Given a member is logged in, when the member pays the monthly membership fee by card, then a receipt is sent by e-mail

d) Given a class starting in 3 days has 19 booked participants and the member holds 2 future bookings, when the member books the class, then the booking is confirmed, the class has 20 participants and the member holds 3 future bookings

Select ONE option.

**Câu 9**

A rental e-scooter lets the user set the maximum speed as a whole number of km/h, and any integer can be typed. Values from 6 to 25 are accepted; all other values are rejected.

Tests with the values 6, 7, 15, 25 and 30 have been executed.

What 3-value boundary value coverage do these tests achieve?

a) 38%

b) 50%

c) 60%

d) 75%

Select ONE option.

**Câu 10**

A company processes expense claims with the following decision table:

| | R1 | R2 | R3 | R4 |
|---|---|---|---|---|
| C1: Receipt attached? | F | T | T | T |
| C2: Amount ≤ 200 EUR? | – | T | F | F |
| C3: Approved by the manager? | – | – | T | F |
| A1: Action | Return to employee | Pay automatically | Pay | Send to manager for approval |

Which of the following test cases has an INCORRECT expected result?

a) Receipt attached, amount 200 EUR, not approved by the manager; expected: pay automatically

b) No receipt, amount 50 EUR, approved by the manager; expected: pay automatically

c) Receipt attached, amount 350 EUR, approved by the manager; expected: pay

d) Receipt attached, amount 201 EUR, not approved by the manager; expected: send to manager for approval

Select ONE option.

<details>
<summary>Đáp án và giải thích</summary>

| Câu | Đáp án | LO |
|---|---|---|
| 1 | b | FL-4.3.1 |
| 2 | c | FL-4.3.2 |
| 3 | b | FL-4.3.3 |
| 4 | c | FL-4.4.1 |
| 5 | b, d | FL-4.4.2 |
| 6 | d | FL-4.4.3 |
| 7 | a | FL-4.5.2 |
| 8 | d | FL-4.5.3 |
| 9 | a | FL-4.2.2 |
| 10 | b | FL-4.2.3 |

**Câu 1: b** (syllabus 4.3.1)

- Câu lệnh thực thi được: 1, 2, 3, 4, 6, 7, 9 → 7 (diễn giải: `endif` không đếm).
- T1 (30, false): 30 < 12 sai nên bỏ dòng 4; isMember sai nên bỏ dòng 7 → chạy 1, 2, 3, 6, 9 → 5 / 7 = **71 %**.
- a) sai: 5 / 9 = 56 % là đếm hai dòng `endif` vào mẫu số như câu lệnh thực thi được.
- c) sai: 7 / 9 = 78 % là đếm `endif` vào cả tử số lẫn mẫu số.
- d) sai: chạy qua dòng `if` không có nghĩa là đã chạy câu lệnh bên trong khối `then`.
- Thêm: một test duy nhất age = 8, isMember = true đã đủ 100 % statement coverage; muốn 100 % branch thì cần cả nhánh false, ví dụ thêm chính T1.

**Câu 2: c** (syllabus 4.3.2)

- Branch = cạnh của control flow graph: 1→2, 2→3, 3→4, 4→5, 4→2, 5→2, 2→6 → 7 branch.
- Path đã chạy phủ 1→2, 2→3, 3→4, 4→5, 5→2, 2→6 → 6 / 7 = **86 %**; thiếu 4→2.
- a) sai: 3 / 7 = 43 % là chỉ đếm conditional branch đã chạy (2→3, 4→5, 2→6) ở tử số nhưng chia cho tổng branch.
- b) sai: 3 / 4 = 75 % là chỉ xét kết quả quyết định (2T, 2F, 4T trên 4 kết quả); syllabus tính cả unconditional branch.
- d) sai: 100 % là phủ node (mọi node đã đi qua), không phải phủ branch.

**Câu 3: b** (syllabus 4.3.3)

- Vì sao đúng: chỉ làm black-box thì không đo được code coverage thực tế; white-box coverage cho số đo khách quan và thông tin để thêm test.
- a) sai: đây là điểm **yếu** của white-box: requirement không được cài thì không có code để phủ (defect of omission).
- c) sai: test độc lập với cách cài đặt là đặc điểm của black-box (4.1); test white-box phụ thuộc thiết kế.
- d) sai: white-box chỉ tạo được sau khi có design hoặc code (4.1).

**Câu 4: c** (syllabus 4.4.1)

- Vì sao đúng: biến đếm không được khởi tạo lại là lỗi về **data** (incorrect initialization).
- a) sai: sai ký hiệu tiền là lỗi **output** (wrong format).
- b) sai: thiếu trường hợp năm nhuận là lỗi **logic** (missing cases).
- d) sai: hai module trao đổi tham số khác đơn vị là lỗi **interfaces** (parameter mismatch).

**Câu 5: b, d** (syllabus 4.4.2)

- b), d) đúng: exploratory hiệu quả hơn khi tester có kinh nghiệm, kiến thức nghiệp vụ và kỹ năng như phân tích, tò mò, sáng tạo.
- a) sai: trong exploratory, test được thiết kế, chạy và đánh giá cùng lúc, không viết trước test procedure chi tiết.
- c) sai: syllabus đề cao kinh nghiệm; không biết ứng dụng tương tự không phải lợi thế.
- e) sai: session-based dùng test charter chứa test objective để dẫn hướng session; bỏ objective làm session mất định hướng.

**Câu 6: d** (syllabus 4.4.3)

- Vì sao đúng: khi không có test case chi tiết, checklist-based testing cho hướng dẫn và một mức nhất quán cho việc test.
- a) sai: checklist (nhất là mức cao) dẫn tới khác biệt giữa các lần test, nên khả năng lặp lại **thấp hơn**.
- b) sai: đo code coverage khách quan là giá trị của white-box (4.3.3).
- c) sai: mục checklist giảm hiệu quả dần theo thời gian vì dev học được cách tránh lỗi; không có kỹ thuật nào bảo đảm tìm hết defect.

**Câu 7: a** (syllabus 4.5.2)

- Tiêu chí 1 có dạng Given/When/Then → scenario-oriented.
- Tiêu chí 2 là bảng ánh xạ input-output → rule-oriented.
- Tiêu chí 3 là danh sách gạch đầu dòng các quy tắc → rule-oriented.
- b) sai: bảng input-output không mô tả kịch bản, nó là rule-oriented.
- c) sai: đảo ngược tiêu chí 1 và 3.
- d) sai: "process-oriented" không phải dạng acceptance criteria trong syllabus.

**Câu 8: d** (syllabus 4.5.3)

- Vì sao đúng: test gắn trực tiếp với cả ba AC, có precondition, input, postcondition rõ ràng: lớp còn 3 ngày (trong cửa sổ đặt chỗ của AC1), từ 19 lên đúng 20 người (giới hạn của AC2), thành viên từ 2 lên đúng 3 lượt đặt (giới hạn của AC3).
- a) sai: theo AC2, lớp đủ 20 người thì không xác nhận thêm, thành viên được vào danh sách chờ; kết quả mong đợi mâu thuẫn với AC.
- b) sai: theo AC3, thành viên đang giữ 3 lượt đặt thì không được đặt thêm; kết quả mong đợi mâu thuẫn với AC.
- c) sai: thanh toán phí hội viên nằm ngoài story; test ATDD không vượt ra ngoài story.
- Mẹo: kiểm từng phương án bằng hai câu hỏi "gắn với AC nào?" và "kết quả mong đợi có đúng với AC đó không?".

**Câu 9: a** (ôn tổng, syllabus 4.2.2)

- Partition: ≤ 5 · 6–25 · ≥ 26; boundary value: 5, 6, 25, 26.
- 3-value: 5 {4, 5, 6} · 6 {5, 6, 7} · 25 {24, 25, 26} · 26 {25, 26, 27} → bỏ trùng {4, 5, 6, 7, 24, 25, 26, 27} = 8 coverage item.
- Đã chạm: 6, 7, 25 (15 và 30 không phải coverage item) → 3 / 8 = **38 %**.
- b) sai: 2 / 4 = 50 % là 2-value coverage (6 và 25 trên 4 biên).
- c) sai: 3 / 5 = 60 % là chia cho số test đã chạy thay vì số coverage item.
- d) sai: 3 / 4 = 75 % là coi 7 là biên và dùng mẫu số của 2-value.

**Câu 10: b** (ôn tổng, syllabus 4.2.3)

- b) không có hóa đơn → C1 = F → R1, hành động đúng là "Return to employee"; kết quả mong đợi "pay automatically" là **sai**.
- a) sai (kết quả đúng): 200 EUR thỏa "≤ 200" → R2, C3 không ảnh hưởng → pay automatically.
- c) sai (kết quả đúng): 350 EUR, đã duyệt → R3 → pay.
- d) sai (kết quả đúng): 201 EUR, chưa duyệt → R4 → send to manager for approval.
- Mẹo: xếp từng test vào cột trước, rồi so hành động của cột với kết quả mong đợi; giá trị đúng biên (200, 201) là chỗ đề hay gài.

</details>

## Tự đánh giá

- **8–10 câu đúng**: qua; sau buổi này làm [đề tự soạn de-01](../de-thi-thu/de-01.md) theo kế hoạch để đo cả 4 chương đầu.
- **6–7 câu đúng**: đọc lại mục lý thuyết của LO có câu sai (xem cột LO trong bảng đáp án); câu 9–10 sai thì đọc lại điểm phải nhớ ngày 5, 6.
- **Dưới 6 câu đúng**: học lại bước 2–5 của lộ trình trước khi làm de-01.
- Tick FL-4.3.1 → FL-4.5.3 trong [checklist 64 LO](../lo-trinh/checklist-64-lo.md) khi đạt từ 8/10; FL-4.5.1 chỉ tick sau khi làm đúng câu luyện 27–28 của file lý thuyết.
- Ghi điểm và thời gian vào dòng ngày 7 của [tiến độ](../tien-do.md).
- Chép từng câu sai vào [sổ tay lỗi sai](../so-tay-loi-sai.md) (câu, mình chọn, đáp án đúng, vì sao sai, LO).

## Bẫy của chủ đề này

- **Không cộng % statement coverage của từng test**: đề mẫu B câu 24 cho hai test có tổng % vượt 100, suy ra hai test phải chạy chung một số câu lệnh.
- **Mẫu số branch gồm cả unconditional**: đề mẫu B câu 25 hỏi đúng công thức; đề mẫu C câu 24 đếm branch là đếm cạnh của control flow graph.
- **White-box và omission**: đề mẫu A câu 25 đặt điểm yếu (không tìm được phần chưa cài) cạnh các điểm mạnh; đề mẫu C câu 25 hỏi giá trị đo coverage khách quan.
- **Fault attack hay checklist**: đề mẫu C câu 26 là danh sách failure để tấn công (error guessing); đề mẫu B câu 27 loại các mục checklist là error hoặc exit criterion.
- **Exploratory không phải black-box**: đề mẫu B câu 26 (chọn hai) dùng phương án "black-box technique" làm nhiễu; đề mẫu D câu 27 nhắc exploratory vẫn dùng được kỹ thuật khác.
- **ATDD và acceptance criteria**: đề mẫu B câu 29 chọn test không thuộc story; đề mẫu B câu 28 dùng tên dạng không có trong syllabus ("product-oriented", "process-oriented").
