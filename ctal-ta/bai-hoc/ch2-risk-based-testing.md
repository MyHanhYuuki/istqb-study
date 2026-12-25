# Chương 2: nhiệm vụ của Test Analyst trong risk-based testing

Bài lý thuyết chương 2 CTAL-TA v4.0: TA góp gì vào product risk analysis, và cách phân tích tác động của thay đổi để chốt phạm vi regression testing (câu K4, 3 điểm mỗi câu).

- **Chứng chỉ**: CTAL-TA v4.0
- **Chương**: 2
- **LO**: TA-2.1.1, TA-2.2.1
- **Loại**: lý thuyết
- **Thời gian**: 75 phút (syllabus dành 90 phút cho chương 2)

## Mục tiêu

Học xong bạn làm được:

- Tóm tắt TA đóng góp gì vào risk identification và risk assessment (TA-2.1.1, K2).
- Phân tích thông tin thay đổi, traceability, lịch sử chạy test để chọn tập regression test phù hợp (TA-2.2.1, K4).

## Phân bổ trong đề thi

| LO | K-level | Số câu | Điểm mỗi câu |
|---|---|---|---|
| TA-2.1.1 | K2 | 1 | 1 |
| TA-2.2.1 | K4 | 2 | 3 |
| **Tổng chương 2** | | **3** | **7 điểm** |

- Chương chỉ có 3 câu nhưng 7 điểm, vì hai câu K4 mỗi câu 3 điểm.

Nguồn: Exam Structures & Rules Tables v1.21, bảng CTAL-TA v4.0.

## Điểm phải nhớ

| Ý | Nội dung | Mục |
|---|---|---|
| Ai quyết định risk-based testing | Test manager quyết định cách tiếp cận; TA chủ động thực hiện | Giới thiệu chương 2 |
| Thành phần | Risk analysis (identification + assessment) và risk control (mitigation + monitoring) | 2.1, 2.2 |
| Risk monitoring | Định kỳ; iterative thì team quyết, thường mỗi iteration; mô hình khác do người phụ trách product risk (thường TM) quyết; TA cập nhật risk register và điều chỉnh mitigation | Giới thiệu chương 2 |
| TA trong risk identification | Kinh nghiệm và kiến thức góp vào retrospective, risk workshop, brainstorming, tạo checklist; trao đổi riêng với stakeholder (interview) | 2.1 |
| Yếu tố TA ước lượng khi assessment | Tần suất dùng và độ quan trọng của tính năng; độ quan trọng của mục tiêu kinh doanh; thiệt hại tài chính, môi trường, uy tín; chất lượng test basis; yêu cầu pháp lý, an toàn | 2.1 |
| Phân loại risk | Theo quality characteristic bị ảnh hưởng, vd mô hình ISO/IEC 25010:2023 | 2.1 |
| Risk không đều | Chia test object thành test item (component, interface, feature) và đánh giá riêng từng item | 2.1 |
| Đề xuất mitigation | Static và dynamic testing; chỉ ra test level, test type, test technique, mức độc lập, độ kỹ; theo shift left chọn hoạt động giảm risk sớm nhất | 2.1 |
| Kỹ thuật tin cậy nhất cho test **tự động** | Impact analysis có công cụ hỗ trợ (dựa trên configuration management, ghi configuration item mỗi test chạm) | 2.2 |
| Test **thủ công** | Không có kỹ thuật vượt trội rõ ràng; TA chọn theo tình huống | 2.2 |
| 6 kỹ thuật chọn regression | Risk-based, history-based, coverage-based, requirement traceability matrix, operational profile, impact analysis | 2.2 |
| Sau mỗi chu kỳ | Phân tích hiệu quả kỹ thuật đã dùng, giữ cái hiệu quả, thay cái kém | 2.2 |

## Giải thích chi tiết

### Risk identification và risk assessment khác nhau thế nào với TA (TA-2.1.1)

Theo syllabus CTAL-TA v4.0 mục 2.1, hai bước của risk analysis trả lời hai câu hỏi khác nhau:
- **Risk identification** trả lời "**có những risk nào**".
- **Risk assessment** trả lời "**mỗi risk nặng đến đâu và làm gì để giảm**".

| | **Risk identification** | **Risk assessment** |
|---|---|---|
| Ý chính | Liệt kê product risk | Xác định risk level, phân loại, đề xuất mitigation |
| Vấn đề nằm ở | Bỏ sót risk vì thiếu góc nhìn | Risk level không đều trên toàn test object |
| Cách TA tham gia theo syllabus | Góp kinh nghiệm vào retrospective, risk workshop, brainstorming, tạo checklist; trao đổi riêng (interview) với stakeholder xem họ coi risk nào lớn nhất | Cùng stakeholder ước lượng các yếu tố (tần suất dùng, độ quan trọng tính năng và mục tiêu kinh doanh, thiệt hại, chất lượng test basis, pháp lý, an toàn); phân loại theo quality characteristic (ISO/IEC 25010); chia test item; đề xuất hoạt động test giảm risk |
| Ngoại lệ / lưu ý | TA có kiến thức riêng về hệ thống và trực giác "cái gì hay hỏng", nên là stakeholder giá trị | Theo shift left, chỉ ra hoạt động có thể giảm risk **sớm nhất** để giảm công test |
| Nguồn gốc | CTFL v4.0.1 mục 5.2; chi tiết hơn ở CTAL-TM v3.0 | ISO/IEC 25010:2023 |

**Ví dụ để phân biệt:**
- Trong risk workshop của app ví điện tử, TA nêu "nạp tiền qua thẻ nội địa hay timeout khi ngân hàng bảo trì" → **identification**.
- TA đánh giá risk đó: tính năng dùng hằng ngày, thiệt hại tài chính và uy tín cao, đặc tả xử lý timeout còn mơ hồ → risk level cao; phân loại vào reliability; đề xuất review đặc tả timeout (static, sớm nhất) và test tích hợp với simulator ngân hàng → **assessment**.

**Mẹo đề thi:**
- Câu hỏi "yếu tố nào TA đóng góp để xác định risk level" → chọn phương án trong danh sách 5 yếu tố của 2.1.
- "Quality of the test basis" là một yếu tố của risk level; phương án này dễ bị bỏ qua vì nghe giống việc review.
- **Bẫy:** "TA quyết định áp dụng risk-based testing". Sai: test manager quyết định, TA thực hiện.
- **Bẫy:** "đánh giá một risk level cho cả hệ thống". Syllabus nói khi risk không đều, chia thành test item và đánh giá từng item.

Nguồn: CTAL-TA v4.0, giới thiệu chương 2 và mục 2.1.

### Sáu kỹ thuật chọn regression test: mỗi kỹ thuật trả lời một câu hỏi (TA-2.2.1)

Theo syllabus mục 2.2, mục tiêu chính của regression testing là bảo đảm tin tưởng vào chất lượng test object sau thay đổi. Không chạy hết được (thời gian, ngân sách, môi trường, test data) nên phải chọn. Đề K4 cho một tình huống và hỏi chọn kỹ thuật hoặc chọn tập test.

| Kỹ thuật | Trả lời câu hỏi | Dữ liệu cần có | Hợp nhất khi |
|---|---|---|---|
| Impact analysis (có công cụ) | Test nào chạm configuration item vừa đổi | Hệ thống configuration management ghi item mỗi test kích hoạt | Test **tự động**; syllabus gọi là kỹ thuật tin cậy nhất cho chọn test tự động |
| Impact analysis (thủ công) | Như trên | TA biết test thủ công nào tương tác với item đổi | Có thông tin đó cho test thủ công |
| Risk-based test selection | Test nào phủ risk cao nhất sau khi risk register cập nhật | Traceability từ regression suite tới risk register | Thay đổi làm risk level đổi |
| History-based testing | Test nào từng lộ defect hoặc nhạy với thay đổi tương tự | Lịch sử chạy test | Thay đổi giống những lần trước từng gây lỗi; thêm vài test lâu chưa chạy |
| Coverage-based testing | Ít test nhất mà coverage cao nhất | Coverage theo kỹ thuật đã chọn | Cân giữa số test và coverage tăng thêm mỗi test |
| Requirement traceability matrix | Requirement đổi thì test nào bị ảnh hưởng, kể cả tính năng liên quan | RTM; Agile: acceptance criteria bị ảnh hưởng | Requirement mới hoặc đổi tác động **gián tiếp** lên tính năng cũ |
| Operational profile | Luồng sử dụng nào hay dùng và quan trọng nhất | Mẫu sử dụng thật | Ứng dụng đổi **lớn**, cần cái nhìn nhanh toàn hệ thống; quá nhiều thì ưu tiên luồng hay dùng và quan trọng |

- Thường phải **kết hợp** nhiều kỹ thuật; cân giữa coverage và kích thước suite.
- Phạm vi regression nên được xem lại **mỗi chu kỳ test**; có thể kết luận phải chỉnh suite.

**Ví dụ để phân biệt:**
- Pipeline CI có công cụ ghi lại mỗi test tự động chạy qua file nào; commit sửa `tax_rules.py` → chọn test chạm file đó → **impact analysis**.
- Đợt trước, mỗi lần sửa module in hóa đơn thì test "in hóa đơn nhiều trang" fail → lần này sửa module in, chạy lại test đó → **history-based**.
- Đổi toàn bộ khung giao diện web bán hàng, còn 1 ngày → chạy luồng đăng nhập, tìm, thêm giỏ, đặt hàng → **operational profile**.
- Thêm requirement "khách doanh nghiệp được xuất hóa đơn VAT gộp", ảnh hưởng gián tiếp tới báo cáo doanh thu → dùng **RTM** chọn test cho cả tính năng trực tiếp và tính năng liên quan.

**Mẹo đề thi (K4):**
- Đọc tình huống để tìm **dữ liệu sẵn có**: có công cụ ghi configuration item → impact analysis; có lịch sử lỗi → history-based; có RTM → traceability; có dữ liệu sử dụng → operational profile.
- Phân biệt test **tự động** và **thủ công**: chỉ với tự động syllabus khẳng định kỹ thuật tin cậy nhất là impact analysis.
- **Bẫy:** "đối với test thủ công, risk-based selection luôn tốt nhất". Sai: syllabus nói chưa có bằng chứng kỹ thuật nào vượt trội cho test thủ công.
- **Bẫy:** RTM dùng cho thay đổi **requirement**; nếu thay đổi chỉ là refactor code không đổi requirement thì RTM ít giúp.

Nguồn: CTAL-TA v4.0, mục 2.2 (Juergens et al., 2018; Engström et al., 2010).

## Làm mẫu: chọn phạm vi regression (TA-2.2.1, K4)

Tình huống (tự đặt): hệ thống đặt vé xe khách. Bản sửa lỗi mới đổi hai configuration item: `SeatAllocator` (thuật toán xếp ghế) và `PriceRounding` (làm tròn giá). Chỉ có thời gian chạy **4 test thủ công**. Bảng regression suite:

| Test | Phủ requirement | Configuration item test chạm (theo lần chạy trước) | Risk level của requirement | Lịch sử |
|---|---|---|---|---|
| RT-1 | Đặt 1 ghế | SeatAllocator, Payment | Cao | Pass 10 lần liền |
| RT-2 | Đặt ghế đôi liền nhau | SeatAllocator | Cao | Fail 3 lần trong 5 lần sửa SeatAllocator trước |
| RT-3 | Hoàn vé | Refund | Trung bình | Pass |
| RT-4 | Giá vé ngày lễ | PriceRounding, Pricing | Cao | Fail 1 lần khi sửa làm tròn |
| RT-5 | In vé PDF | Ticketing | Thấp | Chưa chạy 8 tháng |
| RT-6 | Giảm giá sinh viên | Pricing | Trung bình | Pass |
| RT-7 | Đổi ghế sau khi đặt | SeatAllocator, Refund | Trung bình | Pass |

**Bước 1: dùng impact analysis.** Test chạm item đổi: SeatAllocator → RT-1, RT-2, RT-7; PriceRounding → RT-4. Tổng 4 test.

**Bước 2: kiểm bằng risk và lịch sử.**
- RT-2 và RT-4 vừa chạm item đổi vừa có lịch sử fail khi sửa đúng item đó (history-based) → giữ chắc chắn.
- RT-1 risk cao, chạm SeatAllocator → giữ.
- RT-7 risk trung bình, chạm SeatAllocator → giữ để đủ 4.

**Bước 3: loại trừ có lý do.**
- RT-6 chạm Pricing nhưng không chạm PriceRounding; không có dữ liệu cho thấy bị ảnh hưởng.
- RT-5 lâu chưa chạy: syllabus nói history-based có thể thêm test lâu chưa chạy, nhưng chỉ khi còn ngân sách; ở đây hết suất.

**Kết luận:** RT-1, RT-2, RT-4, RT-7. Phương án nhiễu điển hình trong đề:
- {RT-1, RT-2, RT-4, RT-6}: dùng risk-based nhưng bỏ quên RT-7 chạm item đổi, chọn RT-6 không chạm.
- {RT-2, RT-4, RT-5, RT-7}: thêm test lâu chưa chạy thay cho RT-1 risk cao đang chạm item đổi.
- Sau chu kỳ, TA xem kỹ thuật nào thực sự tìm ra lỗi để lần sau giữ hoặc thay (mục 2.2, 5.3.1).

## Câu luyện tập

**Câu 1** · K2 · TA-2.1.1

Which of the following is a factor that the test analyst helps to estimate when determining the risk level of a product risk?<br>
*Điều nào sau đây là yếu tố mà test analyst giúp ước lượng khi xác định risk level của một product risk?*

a) The quality of the test basis for the affected feature<br>
*Chất lượng test basis của tính năng bị ảnh hưởng*

b) The number of test cases already written for the feature<br>
*Số test case đã viết cho tính năng*

c) The experience level of the developers assigned to the next sprint<br>
*Mức kinh nghiệm của các developer được giao cho sprint tới*

d) The test tool licences available in the organization<br>
*Số giấy phép công cụ test hiện có trong tổ chức*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · TA-2.1.1

a) is correct: the quality of the test basis is one of the factors listed in 2.1, together with frequency of use and criticality, business criticality, damage, and legal or safety needs.<br>
*a) đúng: chất lượng test basis là một yếu tố nêu ở 2.1, cùng tần suất dùng và độ quan trọng, mục tiêu kinh doanh, thiệt hại, yêu cầu pháp lý hay an toàn.*

b) the number of test cases written says nothing about likelihood or impact.<br>
*b) số test case đã viết không nói gì về khả năng xảy ra hay tác động.*

c) developer experience is not among the factors the syllabus lists for the TA's contribution to product risk assessment.<br>
*c) kinh nghiệm developer không nằm trong các yếu tố syllabus liệt kê cho phần TA đóng góp vào product risk assessment.*

d) tool licences are not among the factors listed in 2.1.<br>
*d) giấy phép công cụ không nằm trong các yếu tố nêu ở 2.1.*

Nguồn: CTAL-TA v4.0, mục 2.1
</details>

**Câu 2** · K2 · TA-2.1.1

The risk of incorrect calculations in a payroll system is high for the tax module but low for the report layout module. What does the syllabus recommend that the test analyst do?<br>
*Risk tính sai trong hệ thống tính lương cao ở module thuế nhưng thấp ở module bố cục báo cáo. Syllabus khuyên test analyst làm gì?*

a) Use the highest risk level for the whole payroll system to be safe, and test all modules equally<br>
*Dùng risk level cao nhất cho toàn hệ thống tính lương cho an toàn, và test mọi module như nhau*

b) Use the average risk level of the two modules for the whole system<br>
*Dùng risk level trung bình của hai module cho toàn hệ thống*

c) Break the test object down into test items and assess the risk for each one<br>
*Chia test object thành các test item và đánh giá risk cho từng item*

d) Ask the test manager to remove the low-risk module from the test scope<br>
*Đề nghị test manager bỏ module risk thấp khỏi phạm vi test*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · TA-2.1.1

c) is correct: when the risk level is not uniformly distributed, the TA breaks the test object down into test items (components, interfaces, features) and assesses each separately.<br>
*c) đúng: khi risk level không đều, TA chia test object thành test item (component, interface, feature) và đánh giá riêng từng item.*

a) and b) apply one level to the whole system, which is exactly what the syllabus advises against when risk is not uniform.<br>
*a) và b) áp một mức cho cả hệ thống, đúng điều syllabus khuyên tránh khi risk không đều.*

d) risk-based testing prioritizes test efforts based on risk levels; the syllabus does not say low-risk items are removed from the scope.<br>
*d) risk-based testing ưu tiên công sức test theo risk level; syllabus không nói test item risk thấp bị bỏ khỏi phạm vi.*

Nguồn: CTAL-TA v4.0, mục 2.1
</details>

**Câu 3** · K2 · TA-2.1.1

As part of product risk assessment, the test analyst proposes test activities for a high risk caused by an ambiguous interest calculation rule. In the spirit of shift left, which proposal fits BEST?<br>
*Trong product risk assessment, test analyst đề xuất hoạt động test cho một risk cao do quy tắc tính lãi mơ hồ. Theo tinh thần shift left, đề xuất nào phù hợp NHẤT?*

a) Plan extensive acceptance testing of the interest calculation before release<br>
*Lên kế hoạch acceptance testing kỹ cho phần tính lãi trước khi phát hành*

b) Increase the number of exploratory test sessions during system testing of the interest module<br>
*Tăng số phiên exploratory testing trong system testing của module tính lãi*

c) Monitor production logs for incorrect interest values after release<br>
*Theo dõi log production để tìm giá trị lãi sai sau khi phát hành*

d) Review the interest calculation rule with stakeholders before the code is written<br>
*Review quy tắc tính lãi với stakeholder trước khi viết code*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · TA-2.1.1

d) is correct: the TA indicates which test activities can mitigate the risk earliest; a review (static testing) of the ambiguous rule mitigates it before coding.<br>
*d) đúng: TA chỉ ra hoạt động test giảm risk sớm nhất; review (static testing) quy tắc mơ hồ giảm risk trước khi code.*

a) and b) are dynamic activities that come much later.<br>
*a) và b) là hoạt động dynamic, đến muộn hơn nhiều.*

c) acts after release, the opposite of shift left.<br>
*c) hành động sau phát hành, ngược với shift left.*

Nguồn: CTAL-TA v4.0, mục 2.1
</details>

**Câu 4** · K4 · TA-2.2.1

An online banking application has a large automated regression suite that takes 9 hours to run. The CI pipeline allows 40 minutes per change. The configuration management system records which source files each automated test executes. A developer changes two source files in the transfer module.<br>
*Một ứng dụng ngân hàng trực tuyến có bộ regression tự động lớn, chạy mất 9 giờ. Pipeline CI cho phép 40 phút cho mỗi thay đổi. Hệ thống configuration management ghi lại mỗi test tự động chạy qua những file mã nguồn nào. Một developer sửa hai file mã nguồn trong module chuyển khoản.*

Which approach to selecting the regression tests is MOST appropriate?<br>
*Cách chọn regression test nào PHÙ HỢP NHẤT?*

a) Select the tests that interact with the two changed files, using tool-supported impact analysis<br>
*Chọn các test tương tác với hai file đã sửa, bằng impact analysis có công cụ hỗ trợ*

b) Select the tests that cover the most frequent patterns of use of the whole online banking application<br>
*Chọn các test phủ những mẫu sử dụng thường gặp nhất của toàn bộ ứng dụng ngân hàng trực tuyến*

c) Select the tests linked to the highest risks in the risk register, regardless of the change<br>
*Chọn các test gắn với risk cao nhất trong risk register, bất kể thay đổi là gì*

d) Select the tests that have not been executed for the longest time<br>
*Chọn các test lâu nhất chưa được chạy*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K4 · TA-2.2.1

a) is correct: for automated tests, impact analysis based on an automated configuration management system is the most reliable selection technique; the data about which files each test executes is available.<br>
*a) đúng: với test tự động, impact analysis dựa trên hệ thống configuration management tự động là kỹ thuật chọn tin cậy nhất; dữ liệu test nào chạy qua file nào đã có sẵn.*

b) operational profiles give an overview after significant changes; this is a small, localized change.<br>
*b) operational profile cho cái nhìn tổng quan khi thay đổi lớn; đây là thay đổi nhỏ, khoanh vùng được.*

c) ignoring the change means the selected tests may not touch the modified area.<br>
*c) bỏ qua thay đổi nghĩa là các test được chọn có thể không chạm vùng đã sửa.*

d) tests not executed for a long time are only an addition in history-based testing, not the main criterion.<br>
*d) test lâu chưa chạy chỉ là phần bổ sung trong history-based testing, không phải tiêu chí chính.*

Nguồn: CTAL-TA v4.0, mục 2.2
</details>

**Câu 5** · K4 · TA-2.2.1

A test analyst maintains a manual regression suite for an insurance claims system. The following information is available:<br>
*Test analyst duy trì một bộ regression thủ công cho hệ thống bồi thường bảo hiểm. Có các thông tin sau:*

- A new requirement adds a deductible to vehicle claims. The requirement traceability matrix shows it also affects the monthly payout report.<br>
*Một requirement mới thêm mức khấu trừ cho bồi thường xe. Requirement traceability matrix cho thấy nó còn ảnh hưởng báo cáo chi trả hằng tháng.*
- Time allows 4 tests.<br>
*Thời gian cho phép 4 test.*

| Test | Covers / Phủ | Notes / Ghi chú |
|---|---|---|
| T1 | Vehicle claim calculation / Tính bồi thường xe | Failed twice after earlier changes to claim rules / Đã fail hai lần sau các lần sửa quy tắc bồi thường trước |
| T2 | Vehicle claim approval workflow / Luồng duyệt bồi thường xe | Directly affected by the new requirement / Bị requirement mới ảnh hưởng trực tiếp |
| T3 | Monthly payout report / Báo cáo chi trả hằng tháng | Linked to the new requirement in the RTM / Gắn với requirement mới trong RTM |
| T4 | Home claim calculation / Tính bồi thường nhà | Not linked to the change / Không gắn với thay đổi |
| T5 | User login / Đăng nhập | Not executed for 10 months / 10 tháng chưa chạy |
| T6 | Vehicle claim with deductible = 0 / Bồi thường xe với khấu trừ = 0 | Directly affected by the new requirement / Bị requirement mới ảnh hưởng trực tiếp |

Which set of regression tests is the BEST choice?<br>
*Tập regression test nào là lựa chọn TỐT NHẤT?*

a) T1, T2, T3, T4<br>
*T1, T2, T3, T4*

b) T1, T2, T3, T6<br>
*T1, T2, T3, T6*

c) T1, T2, T5, T6<br>
*T1, T2, T5, T6*

d) T2, T3, T4, T6<br>
*T2, T3, T4, T6*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K4 · TA-2.2.1

b) is correct: the RTM points to the directly affected tests (T2, T6) and to the related feature (T3) to cover side effects; history-based testing adds T1, which failed after similar changes.<br>
*b) đúng: RTM chỉ ra test bị ảnh hưởng trực tiếp (T2, T6) và tính năng liên quan (T3) để phủ tác dụng phụ; history-based testing thêm T1, từng fail sau các thay đổi tương tự.*

a) includes T4, which is not linked to the change, and misses T6.<br>
*a) có T4 không gắn với thay đổi, và thiếu T6.*

c) misses T3, the indirectly affected report, and spends a slot on T5.<br>
*c) thiếu T3, báo cáo bị ảnh hưởng gián tiếp, và dùng một suất cho T5.*

d) includes T4 instead of T1, ignoring the failure history.<br>
*d) có T4 thay cho T1, bỏ qua lịch sử fail.*

Nguồn: CTAL-TA v4.0, mục 2.2
</details>

**Câu 6** · K4 · TA-2.2.1

After a major redesign of an online store's user interface, the team has one day for manual regression testing. Usage analytics show which customer journeys are most frequent and which ones generate most revenue. No impact analysis data is available. Which regression test selection technique is the BEST fit?<br>
*Sau một đợt thiết kế lại lớn giao diện cửa hàng trực tuyến, nhóm có một ngày cho regression thủ công. Dữ liệu phân tích sử dụng cho biết hành trình khách hàng nào thường gặp nhất và hành trình nào tạo nhiều doanh thu nhất. Không có dữ liệu impact analysis. Kỹ thuật chọn regression test nào phù hợp NHẤT?*

a) Coverage-based testing on the decision tables of the pricing rules<br>
*Coverage-based testing trên các decision table của quy tắc giá*

b) History-based testing using the defects found in the last release<br>
*History-based testing dùng các defect tìm được ở bản phát hành trước*

c) Testing based on operational profiles, prioritizing frequent and critical journeys<br>
*Testing dựa trên operational profile, ưu tiên hành trình thường gặp và quan trọng*

d) Tool-supported impact analysis of the changed configuration items in the user interface code<br>
*Impact analysis có công cụ hỗ trợ trên các configuration item đã đổi trong code giao diện*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K4 · TA-2.2.1

c) is correct: when an application is changed significantly, operational profiles give a quick overview of the overall functionality; if there are too many tests, the TA prioritizes frequent patterns covering critical business processes. The usage data needed is available.<br>
*c) đúng: khi ứng dụng đổi lớn, operational profile cho cái nhìn nhanh về toàn bộ chức năng; nếu quá nhiều test, TA ưu tiên mẫu sử dụng thường gặp và phủ quy trình quan trọng. Dữ liệu sử dụng cần thiết đã có.*

a) focuses on pricing rules only, while the change affects the whole user interface.<br>
*a) chỉ tập trung quy tắc giá, trong khi thay đổi ảnh hưởng toàn giao diện.*

b) history-based testing reruns tests that exposed defects or were sensitive to similar changes; the scenario gives usage data, and the syllabus names operational profiles for significant changes.<br>
*b) history-based testing chạy lại test từng lộ defect hoặc nhạy với thay đổi tương tự; tình huống cho dữ liệu sử dụng, và syllabus nêu operational profile cho thay đổi lớn.*

d) no impact analysis data is available.<br>
*d) không có dữ liệu impact analysis.*

Nguồn: CTAL-TA v4.0, mục 2.2
</details>

## Bẫy của chương

- "TA quyết định áp dụng risk-based testing": sai, TM quyết định.
- "Một risk level cho cả hệ thống" khi risk không đều: sai, chia test item.
- "Impact analysis là kỹ thuật tốt nhất cho cả test thủ công": syllabus chỉ khẳng định với test tự động; với test thủ công không có kỹ thuật vượt trội.
- "Chạy hết regression suite là bắt buộc": syllabus nói thường không khả thi, phải chọn và xem lại phạm vi mỗi chu kỳ.
- Quên tính năng **liên quan gián tiếp** khi dùng RTM.

## Nguồn

- Syllabus CTAL-TA v4.0 (2025-05-02), chương 2, giới thiệu và mục 2.1, 2.2.
- Exam Structures & Rules Tables v1.21 (2026-11-09), bảng CTAL-TA v4.0.
- Câu luyện tập tự soạn theo LO, không lấy từ đề mẫu chính thức.
