# Chương 5: phòng ngừa defect

Bài lý thuyết chương 5 CTAL-TA v4.0: TA góp gì vào defect prevention, cách dùng model và review technique để giữ defect trong đúng phase (phase containment), cách phân tích kết quả test và phân loại defect để chặn defect lặp lại.

- **Chứng chỉ**: CTAL-TA v4.0
- **Chương**: 5
- **LO**: TA-5.1.1, TA-5.2.1, TA-5.2.2, TA-5.3.1, TA-5.3.2
- **Loại**: lý thuyết
- **Thời gian**: 120 phút (syllabus dành 225 phút cho chương 5)

## Mục tiêu

Học xong bạn làm được:

- Giải thích TA góp vào defect prevention thế nào, và các thước đo DRE, PCE, cost of quality (TA-5.1.1, K2).
- Dùng model của test object để tìm defect trong đặc tả (TA-5.2.1, K3).
- Áp dụng một review technique lên test basis để tìm defect (TA-5.2.2, K3).
- Phân tích kết quả test để tìm cách cải thiện việc phát hiện defect (TA-5.3.1, K4).
- Giải thích phân loại defect hỗ trợ root cause analysis thế nào (TA-5.3.2, K2).

## Phân bổ trong đề thi

| LO | K-level | Số câu | Điểm mỗi câu |
|---|---|---|---|
| TA-5.1.1 | K2 | 1 | 1 |
| TA-5.2.1 | K3 | 2 | 2 |
| TA-5.2.2 | K3 | 2 | 2 |
| TA-5.3.1 | K4 | 2 | 3 |
| TA-5.3.2 | K2 | 1 | 1 |
| **Tổng chương 5** | | **8** | **16 điểm** |

Nguồn: Exam Structures & Rules Tables v1.21, bảng CTAL-TA v4.0.

## Điểm phải nhớ

| Ý | Nội dung | Mục |
|---|---|---|
| Mục tiêu defect prevention | Giảm khả năng defect xuất hiện (lại) và ngăn defect lan sang phase sau; trách nhiệm của cả team | Giới thiệu chương 5 |
| Ba nhóm thực hành | Ngăn đưa defect vào (một phần của QA) · ngăn defect thoát sang phase sau (5.2) · ngăn defect lặp lại (5.3) | Giới thiệu chương 5 |
| TA góp vào prevention | Tham gia risk analysis; review requirement, model, đặc tả; tham gia retrospective; thu thập và đánh giá dữ liệu defect; tham gia root cause analysis | 5.1 |
| DRE | Tỷ lệ defect loại bỏ trước release trên tổng defect; mẫu số chưa biết, ước lượng hoặc thay bằng tổng defect tìm được tới một thời điểm (vd 6 tháng sau release); không phân biệt defect nhờ phòng ngừa hay nhờ phát hiện | 5.1 |
| PCE | Số defect đưa vào và loại bỏ **trong cùng phase** trên tổng defect đưa vào phase đó; cao nghĩa là ít defect thoát sang phase sau | 5.1 |
| Cost of quality | Quan hệ giữa chi phí phòng ngừa, phát hiện và loại bỏ defect (CTAL-TM v3.0 mục 3.2.1) | 5.1 |
| Phase containment | Phát hiện và loại bỏ defect trong đúng phase đưa nó vào; Agile dùng shift left tương tự; giảm cost of quality | 5.2 |
| Ba cách modeling hỗ trợ | Tìm defect trong đặc tả · tìm defect trong model · tìm defect trong test object bằng model-based testing | 5.2.1 |
| Điểm mạnh của modeling | Đặc tả được **biến đổi** sang dạng khác, còn review kiểm nó ở **dạng gốc** | 5.2.1 |
| Năm review technique | Ad hoc · checklist-based · scenario-based · role-based · perspective-based reading | 5.2.2 |
| Năm kỹ thuật phân tích kết quả | Predicted vs actual defect cluster · DDP · structural coverage · test gap analysis · defect arrival pattern | 5.3.1 |
| Kết quả test ≠ số defect | Quan hệ test và defect có thể nhiều-nhiều; severity của defect có thể khác criticality của test | 5.3.1 |
| RCA | Tìm và xử lý nguyên nhân gốc thay vì triệu chứng; mục tiêu chính là ngăn defect lặp lại | 5.3.2 |
| Phân loại defect | ODC, IEEE 1044, theo severity, defect taxonomy (Beizer, Catolino); có thể ánh xạ sang ISO/IEC 25010 hoặc FURPS | 5.3.2 |

## Giải thích chi tiết

### DRE và PCE khác nhau thế nào (TA-5.1.1)

Theo syllabus CTAL-TA v4.0 mục 5.1, sau khi đề xuất biện pháp phòng ngừa, TA (thường cùng test manager) đánh giá biện pháp có hiệu quả không. Hai thước đo trả lời hai câu hỏi khác nhau:
- **DRE** trả lời "**bao nhiêu phần defect bị loại trước khi phát hành**".
- **PCE** trả lời "**mỗi phase giữ lại được bao nhiêu phần defect do chính nó đưa vào**".

| | **DRE** (defect removal efficiency) | **PCE** (phase containment effectiveness) |
|---|---|---|
| Ý chính | Defect loại bỏ trước release / tổng defect | Defect đưa vào và loại bỏ trong cùng phase / tổng defect đưa vào phase đó |
| Vấn đề nằm ở | Mẫu số chưa biết, phải ước lượng hoặc thay bằng tổng defect tìm tới một mốc (vd 6 tháng sau release) | Phải biết defect được đưa vào ở phase nào |
| Đọc kết quả | Cao → ít defect thoát ra production, có thể do phòng ngừa tốt | Cao → ít defect thoát sang phase sau |
| Ngoại lệ / lưu ý | Không phân biệt defect bị bắt nhờ phòng ngừa hay nhờ phát hiện | |
| Nguồn gốc | Syllabus 5.1 | Syllabus 5.1 |

**Ví dụ tính (tự đặt):**
- Trước release loại 180 defect; 6 tháng sau release tìm thêm 20 → DRE ≈ 180 / (180 + 20) = **90 %**.
- Phase requirement đưa vào 50 defect, 30 bị tìm thấy ngay trong review requirement → PCE của phase requirement = 30 / 50 = **60 %**.

**Mẹo đề thi:**
- Mẫu số của PCE là defect **đưa vào** phase đó, không phải defect **tìm thấy** ở phase đó.
- **Bẫy:** "DRE cao chứng minh phòng ngừa tốt". Syllabus chỉ nói "might imply", và DRE không phân biệt phòng ngừa với phát hiện.

Nguồn: CTAL-TA v4.0, mục 5.1.

### Dùng model để tìm defect: data-based, behavior-based, rule-based (TA-5.2.1)

Theo syllabus mục 5.2.1, khi tạo model, test condition (vd requirement) được ánh xạ và liên kết với phần tử model; hình thức hóa và trực quan hóa làm lộ sự thiếu, mâu thuẫn, mơ hồ.

| Loại model | Ví dụ | Defect lộ ra |
|---|---|---|
| Data-based | Domain model, combinatorial model | Partition chồng lấn, khoảng trống trong domain, partition rỗng, thiếu hoặc sai tổ hợp tham số |
| Behavior-based | CRUD matrix, state-based model, scenario model | Vòng đời entity thiếu hoặc không nhất quán, thiếu hoặc sai transition, deadlock, vòng lặp vô tận, hành vi mơ hồ, thiếu xử lý exception |
| Rule-based | Decision table, metamorphic relation | Quy tắc nghiệp vụ bị bỏ sót, mâu thuẫn, mơ hồ, dư thừa, tình huống dễ lỗi, logic phức tạp |

- Modeling còn lộ: tên gọi không nhất quán, giá trị dữ liệu (vd biên), input / output; thông tin thiếu, chưa đủ, mơ hồ, thừa.

**Defect trong chính model** (khi test basis đã có model):

| Model | Defect điển hình syllabus nêu |
|---|---|
| State transition diagram | Thiếu hoặc sai state, transition không đúng, guard condition hoặc action sai, state thừa hoặc không tới được, hành vi nondeterministic |
| Activity diagram | Action thiếu, không tới được hoặc cụt; thứ tự sai; guard ở decision node sai, không loại trừ nhau hoặc không đủ; thiếu điểm đồng bộ, luồng song song đồng bộ sai |
| Decision table | Rule chồng lấn, mâu thuẫn, infeasible; không đầy đủ (thiếu tổ hợp hoặc thiếu action) |

- Mọi model còn có thể có lỗi cú pháp, lỗi gõ, trùng lặp, tên phần tử không nhất quán.
- **Model-based testing (MBT):** tool MBT sinh test case từ MBT model và tiêu chí chọn test do TA đặt; hiệu quả tìm anomaly trong đặc tả vì phủ toàn diện; model đồ họa giúp giao tiếp với stakeholder (chi tiết ở ISTQB-MBT v1.1).

**Ví dụ để phân biệt (tự đặt):**
- Đặc tả: "dưới 12 tuổi vé trẻ em; từ 12 đến 60 vé người lớn; từ 60 trở lên vé người cao tuổi". Vẽ trục số thấy 60 nằm trong cả hai partition → **partition chồng lấn** (data-based model).
- Đặc tả máy bán vé: "khi đã nhận tiền, bấm Hủy thì trả tiền". Vẽ state model thấy state "Đang in vé" không có transition nào cho Hủy và cũng không ghi là Hủy bị bỏ qua → **thiếu transition, hành vi mơ hồ** (behavior-based model).

**Bẫy:** "modeling và review giống nhau vì đều là static testing". Syllabus nhấn mạnh khác biệt: modeling **biến đổi** đặc tả, review kiểm ở **dạng gốc**; nhờ vậy TA còn góp phần tìm giải pháp cho defect.

Nguồn: CTAL-TA v4.0, mục 5.2, 5.2.1.

### Năm review technique: mỗi kỹ thuật trả lời một câu hỏi (TA-5.2.2)

Theo syllabus mục 5.2.2, trong individual review TA có thể dùng nhiều technique. Chọn theo: mục tiêu review, mục tiêu dự án, nguồn lực, loại test basis, risk, lĩnh vực, văn hóa công ty.

| Technique | Trả lời câu hỏi | Đặc điểm syllabus nêu | Lưu ý |
|---|---|---|---|
| Ad hoc reviewing | "Đọc thấy gì thì ghi" | Không có quy trình, ít hướng dẫn, ít chuẩn bị, phụ thuộc kỹ năng reviewer | Không quản lý thì nhiều báo cáo anomaly trùng giữa các reviewer |
| Checklist-based reviewing | "Các điểm cần kiểm đã đạt chưa" | Checklist nhắc điểm cần kiểm, khách quan hóa review; chung hoặc riêng theo quality characteristic, test objective, loại test basis; TA tùy chỉnh theo loại test basis, risk, test condition | Cập nhật thường xuyên với defect từng bỏ sót; không bao quát hết nên TA không bị giới hạn trong checklist |
| Scenario-based reviewing | "Chạy thử quy trình trên giấy có trôi không" | Mô phỏng quy trình, "dry run" theo cách dùng dự kiến; hiệu quả nhất khi test basis dạng scenario (use case, activity diagram) | Không bó buộc trong scenario có sẵn, nghĩ ra ngoài scenario |
| Role-based reviewing | "Với vai trò này, tài liệu có đáp ứng không" | Giao vai trò cho reviewer: loại end user (có kinh nghiệm, mới, cao tuổi, trẻ em) hoặc vai trò tổ chức (admin, user thường); mô tả bằng persona | Mỗi người tập trung một khía cạnh, phủ toàn diện, tránh trùng anomaly |
| Perspective-based reading | "Từ góc nhìn này, tôi có tạo được work product của mình từ tài liệu không" | Đọc theo góc nhìn (designer, tester, marketer, admin, end user); reviewer **thử dùng** test basis để tạo work product họ sẽ làm từ nó | Review sâu hơn, ít trùng; vd tester thử viết nháp acceptance test từ requirement để xem đủ thông tin chưa |

**Phân biệt role-based và perspective-based (dễ nhầm):**
- **Role-based**: reviewer đóng vai **người dùng hoặc vai trò tổ chức** (persona) để xem tài liệu có đáp ứng họ không.
- **Perspective-based**: reviewer đứng ở **góc nhìn stakeholder** và phải **tạo thử work product** từ tài liệu (vd tester viết acceptance test, designer phác thiết kế).

**Mẹo đề thi:**
- "Dry run", "use case", "activity diagram" → scenario-based.
- "Persona", "child user", "administrator" → role-based.
- "Attempt to generate the work product", "draft acceptance tests" → perspective-based.
- "De-personalize", "update with previously missed defects" → checklist-based.
- "Little preparation", "duplicate anomaly reports" → ad hoc.

Nguồn: CTAL-TA v4.0, mục 5.2.2.

### Năm kỹ thuật phân tích kết quả test (TA-5.3.1, K4)

Theo syllabus mục 5.3.1, kết quả test không chỉ cho biết failure mà còn phản hồi để cải thiện hiệu quả phát hiện defect.

| Kỹ thuật | Trả lời câu hỏi | Syllabus nói | Hành động |
|---|---|---|---|
| Predicted vs actual defect cluster | Defect tụ ở đâu so với dự đoán | Dùng tiêu chí đo được (defect density, severity); severity nặng ký; cụm nhỏ defect critical / major thường quan trọng hơn cụm lớn defect minor / cosmetic | Test kỹ hơn vùng có nhiều defect hơn dự đoán |
| DDP analysis | Test level bắt được bao nhiêu phần defect nó lẽ ra bắt được | Một trong các thước đo hiệu quả quan trọng nhất của một test level; chỉ tính escaped defect mà level đó **có thể** phát hiện; đặt ranh giới đếm (mốc thời gian sau release, loại trừ defect của thành phần bên thứ ba hoặc môi trường khách hàng riêng); nên chia theo severity | DDP thấp → phân tích lý do, làm level đó tập trung và chặt hơn |
| Structural coverage analysis | Vùng nào test chưa chạy tới | Statement, branch, neuron coverage, đo bằng tool; chọn vùng thêm theo risk level | Tăng coverage vùng thấp để tìm defect từng thoát |
| Test gap analysis | Thay đổi code **gần đây** nào chưa được test | Tập trung vùng dễ lỗi (thay đổi mới chưa test) thay vì mọi vùng coverage thấp (vd code lâu không đổi, đã test ở bản trước) | Dồn công test vào thay đổi mới chưa test |
| Defect arrival pattern | Số defect theo thời gian có khớp mẫu lý thuyết không | Ví dụ Rayleigh: một đỉnh, lệch phải, tăng rồi giảm chậm về 0 | Phát hiện thấp đều khi mẫu báo phải tăng → test hiện có có thể quá yếu |

**Công thức DDP (diễn giải từ mô tả ở 5.3.1; syllabus CTAL-TA không ghi công thức):**
- DDP của một test level = defect level đó tìm được / (defect level đó tìm được + escaped defect mà level đó có thể đã phát hiện).

**Cẩn thận khi đọc số liệu (syllabus nhấn mạnh):**
- Số test fail không nhất thiết bằng số defect: nhiều test có thể cùng lộ một defect, một test có thể lộ nhiều defect; phải xem kết quả debugging.
- Severity của defect có thể khác criticality của test: test critical có thể fail vì defect cosmetic.

Nguồn: CTAL-TA v4.0, mục 5.3.1 (Elsayed, 2021 cho mô hình Rayleigh).

### Root cause analysis và phân loại defect (TA-5.3.2)

Theo syllabus mục 5.3.2:
- **RCA** trả lời "**vì sao defect xảy ra**": tìm và xử lý nguyên nhân gốc, không chỉ triệu chứng; mục tiêu chính là ngăn lặp lại. Kỹ thuật: defect taxonomy, five whys, cause-effect diagram, Pareto analysis.
- **Phân loại defect** trả lời "**loại defect nào hay xảy ra**": biến thông tin từng defect thành số đo quy trình, cho thấy loại error hay mắc trong phát triển.

| | **RCA cổ điển** | **RCA dựa trên phân loại defect** |
|---|---|---|
| Ý chính | Chuyên gia nghiên cứu kỹ một defect sau khi xử lý | Phân loại defect trước, rồi làm RCA cho các **loại** defect xuất hiện |
| Vấn đề nằm ở | Nhiều defect, lập kế hoạch phòng ngừa cho từng defect thì kém hiệu quả, tốn thời gian | Phân loại phải đồng nhất suốt SDLC, từ test sớm tới production |
| Vai trò | | Phân loại là cầu nối giữa thống kê định lượng và RCA định tính; TA hỗ trợ tổ chức chuẩn hóa phân loại để giao tiếp tốt hơn giữa developer và tổ chức |

| Phương pháp phân loại | Đặc điểm |
|---|---|
| ODC (Chillarege, 1992) | Thuộc tính trực giao (loại trừ nhau), thu thập cả khi báo và khi sửa defect |
| IEEE 1044 (2009) | Chuẩn phân loại anomaly, bộ thuộc tính lõi cho failure và defect |
| Theo severity | Critical, major, minor, trivial |
| Defect taxonomy | Beizer 1990, Catolino et al. 2019 |

- Defect cũng có thể ánh xạ sang quality attribute theo ISO/IEC 25010:2023 hoặc FURPS.

**Bẫy:** "RCA hiệu quả nhất khi làm chi tiết cho từng defect riêng lẻ". Syllabus nói với nhiều defect thì cách đó kém hiệu quả; nên phân loại rồi làm RCA theo loại.

Nguồn: CTAL-TA v4.0, mục 5.3.2.

## Làm mẫu: phân tích DDP và defect cluster (TA-5.3.1, K4)

Số liệu (tự đặt): system test của một app bảo hiểm tìm được **80** defect. Trong 6 tháng sau release (ranh giới đếm đã thống nhất), production báo **20** defect:
- 5 defect nằm trong thư viện thanh toán của bên thứ ba (loại trừ theo quy ước).
- 3 defect chỉ xảy ra ở cấu hình riêng của một khách hàng (loại trừ theo quy ước).
- 12 defect còn lại system test có thể đã phát hiện.

**Bước 1: DDP của system test.** 80 / (80 + 12) = 80 / 92 ≈ **87 %**. Nếu quên loại trừ: 80 / 100 = 80 %, tức đánh giá thấp system test.

**Bước 2: chia theo severity.**

| Severity | System test tìm | Escaped (có thể phát hiện) | DDP |
|---|---|---|---|
| Critical | 6 | 4 | 6 / 10 = 60 % |
| Major | 24 | 5 | 24 / 29 ≈ 83 % |
| Minor | 50 | 3 | 50 / 53 ≈ 94 % |
| **Tổng** | **80** | **12** | **≈ 87 %** |

- DDP tổng 87 % trông ổn, nhưng DDP critical chỉ 60 %: system test bỏ lọt tỷ lệ cao defect nặng nhất. Syllabus khuyên chia DDP theo severity vì ưu tiên giảm escaped defect phụ thuộc severity.

**Bước 3: so cluster dự đoán và thực tế.**

| Component | Dự đoán trước test | Defect tìm được (critical / major / minor) |
|---|---|---|
| Tính phí | Nhiều defect | 2 / 6 / 30 |
| Bồi thường | Ít defect | 4 / 10 / 4 |
| Báo cáo | Ít defect | 0 / 8 / 16 |

- "Bồi thường" được dự đoán ít defect nhưng có 4 critical và 10 major: lệch dự đoán, và cụm nhỏ defect nặng quan trọng hơn cụm lớn defect minor → đề xuất test kỹ hơn "Bồi thường".
- "Tính phí" có tổng nhiều nhất (38) nhưng chủ yếu minor; không phải ưu tiên số một.

## Câu luyện tập

**Câu 1** · K2 · TA-5.1.1

In the requirements phase, 40 defects were introduced. Reviews in the same phase found 28 of them; the others were found during system testing. Which statement is correct?<br>
*Trong phase requirement có 40 defect được đưa vào. Review trong cùng phase tìm được 28 defect trong số đó; phần còn lại được tìm thấy ở system testing. Phát biểu nào đúng?*

a) The defect removal efficiency of the requirements phase is 70%<br>
*Defect removal efficiency của phase requirement là 70%*

b) The phase containment effectiveness of the requirements phase is 30%<br>
*Phase containment effectiveness của phase requirement là 30%*

c) The phase containment effectiveness of the requirements phase is 70%<br>
*Phase containment effectiveness của phase requirement là 70%*

d) The defect detection percentage of system testing is 30%<br>
*Defect detection percentage của system testing là 30%*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · TA-5.1.1

c) is correct: PCE = defects introduced and removed in the same phase / total defects introduced in that phase = 28 / 40 = 70%.<br>
*c) đúng: PCE = defect đưa vào và loại bỏ trong cùng phase / tổng defect đưa vào phase đó = 28 / 40 = 70%.*

a) DRE relates defects removed before release to the total number of defects; it is not a per-phase measure.<br>
*a) DRE so defect loại bỏ trước release với tổng defect; không phải thước đo theo phase.*

b) 30% is the share of defects that escaped the phase.<br>
*b) 30% là phần defect thoát khỏi phase.*

d) the data does not include defects escaping system testing, so its DDP cannot be calculated.<br>
*d) số liệu không có defect thoát khỏi system testing, nên không tính được DDP của nó.*

Nguồn: CTAL-TA v4.0, mục 5.1, 5.3.1
</details>

**Câu 2** · K3 · TA-5.2.1

A specification states: "Orders from 20 EUR to under 50 EUR pay 5 EUR shipping. Orders from 50 EUR to 100 EUR pay 2 EUR shipping. Orders over 100 EUR ship free. Members ship free for all orders of 20 EUR or more." The test analyst models the rules as a decision table with the conditions Member (Y/N) and Order value (< 20, 20 to < 50, 50 to 100, > 100). Which defect does the model reveal?<br>
*Một đặc tả ghi: "Đơn từ 20 EUR đến dưới 50 EUR trả 5 EUR phí ship. Đơn từ 50 EUR đến 100 EUR trả 2 EUR. Đơn trên 100 EUR miễn phí. Hội viên được miễn phí với mọi đơn từ 20 EUR trở lên." Test analyst mô hình hóa quy tắc bằng decision table với condition Hội viên (Y/N) và Giá trị đơn (< 20, 20 đến < 50, 50 đến 100, > 100). Model lộ ra defect nào?*

a) The rule for non-members with orders over 100 EUR is missing from the specification of the shipping costs<br>
*Đặc tả phí ship thiếu rule cho người không phải hội viên với đơn trên 100 EUR*

b) The partitions for the order value overlap at 50 EUR<br>
*Các partition của giá trị đơn chồng lấn ở 50 EUR*

c) The shipping cost for orders under 20 EUR is not specified, for members or for non-members<br>
*Phí ship của đơn dưới 20 EUR không được đặc tả, cả cho hội viên lẫn người không phải hội viên*

d) The table contains infeasible rules for members with orders over 100 EUR<br>
*Bảng có rule infeasible cho hội viên với đơn trên 100 EUR*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · TA-5.2.1

c) is correct: the columns (Member = Y, value < 20) and (Member = N, value < 20) have no defined action, because every rule starts at 20 EUR. This is incompleteness of the decision table (missing actions for combinations of conditions), and modeling reveals it as a gap in the domain.<br>
*c) đúng: hai cột (Hội viên = Y, giá trị < 20) và (Hội viên = N, giá trị < 20) không có action xác định, vì mọi quy tắc đều bắt đầu từ 20 EUR. Đây là decision table không đầy đủ (thiếu action cho tổ hợp condition), và modeling làm lộ nó như một khoảng trống trong domain.*

a) non-members over 100 EUR ship free; the rule exists.<br>
*a) người không phải hội viên với đơn trên 100 EUR được miễn phí; rule có tồn tại.*

b) "under 50" and "from 50" do not overlap; 50 belongs only to the second partition.<br>
*b) "dưới 50" và "từ 50" không chồng lấn; 50 chỉ thuộc partition thứ hai.*

d) a member with an order over 100 EUR is a possible combination, so the rule is feasible.<br>
*d) hội viên có đơn trên 100 EUR là tổ hợp có thể xảy ra, nên rule là feasible.*

Nguồn: CTAL-TA v4.0, mục 3.3.1, 5.2.1
</details>

**Câu 3** · K3 · TA-5.2.1

A state transition diagram for a parking barrier contains the states Closed, Opening, Open and Closing. The transitions are: Closed → Opening (valid ticket), Opening → Open (fully open), Open → Closing (car passed), Closing → Closed (fully closed), Closing → Opening (obstacle detected), and Open → Closing (timeout). There is also a state Maintenance with one transition Maintenance → Closed (maintenance done). Which defect in the model should the test analyst report?<br>
*Một state transition diagram của barie bãi xe có các state Closed, Opening, Open, Closing. Các transition: Closed → Opening (vé hợp lệ), Opening → Open (mở hết), Open → Closing (xe đã qua), Closing → Closed (đóng hết), Closing → Opening (phát hiện vật cản), và Open → Closing (hết giờ chờ). Ngoài ra có state Maintenance với một transition Maintenance → Closed (bảo trì xong). Test analyst nên báo defect nào của model?*

a) The state Maintenance is unreachable, because no transition leads into it<br>
*State Maintenance không tới được, vì không có transition nào đi vào nó*

b) The transition Closing → Opening creates a nondeterministic behavior<br>
*Transition Closing → Opening tạo hành vi nondeterministic*

c) The state Open has two outgoing transitions to the same state, which is a syntax error<br>
*State Open có hai transition ra cùng tới một state, đó là lỗi cú pháp*

d) The state Closed has no outgoing transition, so the model contains a deadlock<br>
*State Closed không có transition ra, nên model có deadlock*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K3 · TA-5.2.1

a) is correct: no transition enters Maintenance, so it is an unreachable state, one of the typical defects in state transition diagrams.<br>
*a) đúng: không transition nào đi vào Maintenance, nên đó là state không tới được, một defect điển hình của state transition diagram.*

b) Closing → Opening is triggered by a different event (obstacle) than Closing → Closed (fully closed), so the behavior is deterministic.<br>
*b) Closing → Opening do sự kiện khác (vật cản) kích hoạt, khác Closing → Closed (đóng hết), nên hành vi vẫn xác định.*

c) two transitions with different events (car passed, timeout) to the same state are allowed.<br>
*c) hai transition với sự kiện khác nhau (xe qua, hết giờ) tới cùng một state là hợp lệ.*

d) Closed has the outgoing transition Closed → Opening.<br>
*d) Closed có transition ra Closed → Opening.*

Nguồn: CTAL-TA v4.0, mục 5.2.1
</details>

**Câu 4** · K3 · TA-5.2.2

A test analyst applies perspective-based reading from the tester's perspective to this user story: "As a customer, I want to reset my password, so that I can log in again. Acceptance criterion: the reset link expires after some time." Which anomaly is the test analyst MOST likely to report?<br>
*Test analyst áp dụng perspective-based reading từ góc nhìn tester cho user story: "Là khách hàng, tôi muốn đặt lại mật khẩu để đăng nhập lại được. Acceptance criterion: link đặt lại hết hạn sau một thời gian." Test analyst nhiều khả năng sẽ báo anomaly nào NHẤT?*

a) The user story does not describe the colour of the reset button<br>
*User story không mô tả màu của nút đặt lại*

b) The expected result cannot be derived because the expiry time is not specified<br>
*Không suy ra được expected result vì thời gian hết hạn không được đặc tả*

c) The user story should be split into two stories for the developers<br>
*User story nên tách thành hai story cho developer*

d) The marketing team may not like the wording and the tone of the reset e-mail sent to customers<br>
*Nhóm marketing có thể không thích câu chữ và giọng văn của email đặt lại gửi cho khách hàng*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · TA-5.2.2

b) is correct: in perspective-based reading the reviewer attempts to generate the work product derived from the test basis; a tester trying to draft an acceptance test finds that "some time" gives no expected result.<br>
*b) đúng: trong perspective-based reading, reviewer thử tạo work product suy ra từ test basis; tester thử viết nháp acceptance test sẽ thấy "một thời gian" không cho expected result.*

a) the colour of a button is not information the tester needs to derive the acceptance test.<br>
*a) màu nút không phải thông tin tester cần để viết acceptance test.*

c) is not an anomaly found by attempting to create the tester's work product.<br>
*c) không phải anomaly tìm được khi thử tạo work product của tester.*

d) belongs to a marketer's perspective, not the tester's.<br>
*d) thuộc góc nhìn marketer, không phải tester.*

Nguồn: CTAL-TA v4.0, mục 5.2.2
</details>

**Câu 5** · K3 · TA-5.2.2

A team reviews an activity diagram of a loan application process. The reviewers walk through the process step by step for a typical applicant and for an applicant whose documents are incomplete, and they also think of situations not shown in the diagram. Which review technique are they applying?<br>
*Một nhóm review activity diagram của quy trình xin vay. Reviewer đi qua quy trình từng bước cho một người xin vay điển hình và cho người nộp thiếu giấy tờ, đồng thời nghĩ thêm tình huống không có trong sơ đồ. Họ đang áp dụng review technique nào?*

a) Ad hoc reviewing<br>
*Ad hoc reviewing*

b) Checklist-based reviewing<br>
*Checklist-based reviewing*

c) Role-based reviewing<br>
*Role-based reviewing*

d) Scenario-based reviewing<br>
*Scenario-based reviewing*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K3 · TA-5.2.2

d) is correct: scenario-based reviewing simulates a process with dry runs; it is most effective for scenario-based test bases such as activity diagrams, and reviewers should think beyond the documented scenarios.<br>
*d) đúng: scenario-based reviewing mô phỏng quy trình bằng dry run; hiệu quả nhất với test basis dạng scenario như activity diagram, và reviewer nên nghĩ ra ngoài scenario có sẵn.*

a) ad hoc reviewing has no structure; here the reviewers follow defined scenarios.<br>
*a) ad hoc reviewing không có cấu trúc; ở đây reviewer theo các scenario xác định.*

b) no checklist is used.<br>
*b) không dùng checklist.*

c) no roles or personas are assigned to the reviewers.<br>
*c) không giao vai trò hay persona cho reviewer.*

Nguồn: CTAL-TA v4.0, mục 5.2.2
</details>

**Câu 6** · K4 · TA-5.3.1

System testing of a release found 90 defects. In the agreed period of 6 months after the release, 30 more defects were reported: 6 in a third-party component and 4 only in one customer's special environment, both excluded by the agreed counting rules. By severity, system testing found 10 critical and 80 other defects; the 20 counted escaped defects were 10 critical and 10 other. What is the BEST conclusion?<br>
*System testing của một bản phát hành tìm được 90 defect. Trong 6 tháng sau phát hành (khoảng đã thống nhất), có thêm 30 defect: 6 ở thành phần của bên thứ ba và 4 chỉ ở môi trường đặc biệt của một khách hàng, cả hai đều bị loại theo quy tắc đếm đã thống nhất. Theo severity, system testing tìm 10 defect critical và 80 defect khác; 20 escaped defect được tính gồm 10 critical và 10 khác. Kết luận nào TỐT NHẤT?*

a) The DDP is 75%, which is acceptable, so no change to system testing is needed<br>
*DDP là 75%, chấp nhận được, nên không cần thay đổi system testing*

b) The DDP is 82%, but only 50% for critical defects, so system testing should become more rigorous for critical areas<br>
*DDP là 82%, nhưng chỉ 50% với defect critical, nên system testing cần chặt hơn ở các vùng critical*

c) The DDP is 82%, and 89% for the other defects, so the regression suite should be reduced to save time in the next cycle<br>
*DDP là 82%, và 89% với các defect khác, nên thu gọn bộ regression để tiết kiệm thời gian ở chu kỳ sau*

d) The DDP is 90%, so system testing is effective for all severities<br>
*DDP là 90%, nên system testing hiệu quả với mọi severity*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K4 · TA-5.3.1

b) is correct: counted escaped defects = 30 − 6 − 4 = 20, DDP = 90 / (90 + 20) ≈ 82%. For critical defects DDP = 10 / (10 + 10) = 50%. The syllabus recommends dividing DDP by severity; a low DDP calls for analysis and a more focused, rigorous test level.<br>
*b) đúng: escaped defect được tính = 30 − 6 − 4 = 20, DDP = 90 / (90 + 20) ≈ 82%. Với defect critical DDP = 10 / (10 + 10) = 50%. Syllabus khuyên chia DDP theo severity; DDP thấp đòi phân tích và làm test level tập trung, chặt hơn.*

a) 75% = 90 / 120 ignores the agreed exclusions, and the conclusion ignores the critical defects.<br>
*a) 75% = 90 / 120 bỏ qua các loại trừ đã thống nhất, và kết luận bỏ qua defect critical.*

c) the other defects have DDP = 80 / 90 ≈ 89%, but this does not justify reducing the regression suite while critical DDP is low.<br>
*c) defect khác có DDP = 80 / 90 ≈ 89%, nhưng điều đó không biện minh cho việc thu gọn regression khi DDP critical thấp.*

d) 90% is not the result of the DDP calculation, and the severity breakdown shows a weakness.<br>
*d) 90% không phải kết quả tính DDP, và bảng theo severity cho thấy điểm yếu.*

Nguồn: CTAL-TA v4.0, mục 5.3.1
</details>

**Câu 7** · K4 · TA-5.3.1

A product has 85% statement coverage overall. In the current release, 12 modules were changed; the test reports show that 3 of these changed modules were not executed by any test. Several old, unchanged modules that were tested in earlier releases have only 40% coverage. Time for additional testing is limited. Which analysis and action fits BEST?<br>
*Một sản phẩm có statement coverage tổng 85%. Trong bản này có 12 module bị sửa; báo cáo test cho thấy 3 module đã sửa chưa được test nào chạy tới. Vài module cũ không đổi, đã test ở các bản trước, chỉ có coverage 40%. Thời gian test thêm có hạn. Phân tích và hành động nào phù hợp NHẤT?*

a) Structural coverage analysis, raising the coverage of the old modules to 85% first, then the changed modules<br>
*Structural coverage analysis, nâng coverage các module cũ lên 85% trước, sau đó tới các module đã sửa*

b) Defect arrival pattern analysis, comparing the defects found with the Rayleigh model<br>
*Defect arrival pattern analysis, so sánh defect tìm được với mô hình Rayleigh*

c) Test gap analysis, focusing additional tests on the 3 changed modules not yet tested<br>
*Test gap analysis, tập trung test thêm vào 3 module đã sửa chưa được test*

d) DDP analysis, calculating the escaped defects of the previous release<br>
*DDP analysis, tính escaped defect của bản phát hành trước*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K4 · TA-5.3.1

c) is correct: test gap analysis assesses whether recent code changes were exercised and focuses effort on new changes that have not been tested, instead of all low-coverage areas such as old code tested in earlier releases.<br>
*c) đúng: test gap analysis đánh giá thay đổi code gần đây đã được chạy chưa và dồn công vào thay đổi mới chưa test, thay vì mọi vùng coverage thấp như code cũ đã test ở bản trước.*

a) the syllabus explicitly contrasts test gap analysis with targeting all low-coverage areas such as unchanged old code.<br>
*a) syllabus đối chiếu rõ test gap analysis với việc nhắm mọi vùng coverage thấp như code cũ không đổi.*

b) no data on defect counts over time is given.<br>
*b) không có số liệu defect theo thời gian.*

d) escaped defects of the previous release do not show which changes in this release are untested.<br>
*d) escaped defect của bản trước không cho biết thay đổi nào của bản này chưa được test.*

Nguồn: CTAL-TA v4.0, mục 5.3.1
</details>

**Câu 8** · K2 · TA-5.3.2

Why does defect classification support root cause analysis when there are many defects?<br>
*Vì sao phân loại defect hỗ trợ root cause analysis khi có nhiều defect?*

a) Because it replaces root cause analysis with statistics, so no expert analysis is needed<br>
*Vì nó thay root cause analysis bằng thống kê, nên không cần chuyên gia phân tích*

b) Because it allows root cause analysis to be performed per defect type instead of per defect<br>
*Vì nó cho phép làm root cause analysis theo loại defect thay vì theo từng defect*

c) Because it is only needed for defects found in production<br>
*Vì nó chỉ cần cho defect tìm thấy ở production*

d) Because it ranks defects by severity so that only the critical defects need to be analyzed by experts<br>
*Vì nó xếp defect theo severity để chỉ các defect critical cần chuyên gia phân tích*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · TA-5.3.2

b) is correct: planning preventive actions for each defect is inefficient; classifying defects and performing RCA for the defect types occurring addresses this. Classification bridges quantitative defect statistics and qualitative RCA.<br>
*b) đúng: lập kế hoạch phòng ngừa cho từng defect là kém hiệu quả; phân loại defect rồi làm RCA cho các loại defect xuất hiện giải quyết vấn đề này. Phân loại là cầu nối giữa thống kê định lượng và RCA định tính.*

a) classification bridges statistics and RCA; it does not replace RCA.<br>
*a) phân loại là cầu nối giữa thống kê và RCA, không thay thế RCA.*

c) defects should be classified uniformly throughout the entire SDLC, from early testing to production.<br>
*c) defect nên được phân loại đồng nhất suốt SDLC, từ test sớm tới production.*

d) severity-based classification is only one of several methods, and the syllabus does not limit RCA to critical defects.<br>
*d) phân loại theo severity chỉ là một trong nhiều phương pháp, và syllabus không giới hạn RCA ở defect critical.*

Nguồn: CTAL-TA v4.0, mục 5.3.2
</details>

## Bẫy của chương

- Mẫu số PCE là defect **đưa vào** phase, không phải tìm thấy ở phase.
- DRE không phân biệt phòng ngừa với phát hiện.
- Modeling biến đổi đặc tả; review kiểm dạng gốc.
- Role-based (đóng vai, persona) khác perspective-based (thử tạo work product từ tài liệu).
- DDP chỉ tính escaped defect level đó có thể phát hiện; nên chia theo severity.
- Test gap analysis nhắm thay đổi **mới** chưa test, không phải mọi vùng coverage thấp.
- Số test fail ≠ số defect.

## Nguồn

- Syllabus CTAL-TA v4.0 (2025-05-02), chương 5, giới thiệu và mục 5.1 đến 5.3.2.
- Exam Structures & Rules Tables v1.21 (2026-11-09), bảng CTAL-TA v4.0.
- Câu luyện tập và ví dụ tự soạn theo LO, không lấy từ đề mẫu chính thức.
