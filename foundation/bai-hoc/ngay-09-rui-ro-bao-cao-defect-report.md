# Ngày 9: risk, giám sát và báo cáo test, configuration management, defect report

Giáo án buổi 9: nửa sau chương 5 (risk level, project và product risk, ảnh hưởng của risk analysis, cách ứng phó risk, metrics, test report, truyền đạt tình trạng test, configuration management, defect report) và ôn tổng chương 5.

- **Learning objective**: FL-5.2.1 → FL-5.5.1 (K1 2 · K2 6 · K3 1)
- **Thời lượng**: ≈ 120 phút
- **Số câu trong đề liên quan**: 4–5 câu ở mỗi đề mẫu A–D (nằm trong câu 34–38), luôn có câu 37 về configuration management và câu 38 (K3) về defect report
- **Chuẩn bị**: [lý thuyết chương 5](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md) · [tóm tắt 1 trang chương 5](../on-tap-nhanh/tom-tat-1-trang.md#chương-5-managing-the-test-activities-9-câu-k1-1--k2-5--k3-3) · [công thức mục 8](../on-tap-nhanh/cong-thuc.md#8-risk-level) · [sổ tay lỗi sai](../so-tay-loi-sai.md)

## Mục tiêu buổi học

Học xong bạn làm được:

- Tính risk level từ likelihood và impact, tính ngược một trong hai yếu tố, xếp hạng risk (FL-5.2.1, K1).
- Phân biệt project risk và product risk; giải thích kết quả product risk analysis ảnh hưởng scope và độ kỹ của test ra sao; chọn đúng loại ứng phó: mitigation, acceptance, transfer, contingency plan (FL-5.2.2 → FL-5.2.4, K2).
- Nhận ra nhóm của một metric; tóm tắt mục đích, nội dung, người nhận của test progress report và test completion report; chọn cách truyền đạt tình trạng test hợp bối cảnh (FL-5.3.1 K1, FL-5.3.2 và FL-5.3.3 K2).
- Tóm tắt configuration management hỗ trợ test thế nào (FL-5.4.1, K2).
- Viết defect report đủ trường, chọn thông tin còn thiếu quan trọng nhất và mô tả failure đúng pattern (FL-5.5.1, K3).

## Lộ trình buổi học

| Bước | Việc làm | Thời gian | Link |
|---|---|---|---|
| 1 | Đọc lại sổ tay lỗi sai của ngày 8 (ước lượng, prioritization) | 10 phút | [sổ tay lỗi sai](../so-tay-loi-sai.md) |
| 2 | Risk level, project và product risk; đọc thêm bảng so sánh ở sổ lỗi hay sai | 15 phút | [FL-5.2.1](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-521-k1-identify-risk-level-by-using-risk-likelihood-and-risk-impact--risk-level-từ-likelihood-và-impact) · [FL-5.2.2](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-522-k2-distinguish-between-project-risks-and-product-risks--project-risk-và-product-risk) · [lỗi hay sai mục 9](../kinh-nghiem/loi-hay-sai.md#9-project-risk-và-product-risk) |
| 3 | Risk analysis và risk control: scope, độ kỹ, bốn cách ứng phó | 10 phút | [FL-5.2.3](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-523-k2-explain-how-product-risk-analysis-may-influence-thoroughness-and-test-scope--phân-tích-product-risk-ảnh-hưởng-độ-kỹ-và-phạm-vi-test) · [FL-5.2.4](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-524-k2-explain-what-measures-can-be-taken-in-response-to-analyzed-product-risks--biện-pháp-xử-lý-product-risk) |
| 4 | Metrics, test report, truyền đạt tình trạng test | 15 phút | [FL-5.3.1](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-531-k1-recall-metrics-used-for-testing--metrics-dùng-trong-test) · [FL-5.3.2](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-532-k2-summarize-the-purposes-content-and-audiences-for-test-reports--mục-đích-nội-dung-người-nhận-của-test-report) · [FL-5.3.3](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-533-k2-exemplify-how-to-communicate-the-status-of-testing--truyền-đạt-tình-trạng-test) |
| 5 | Configuration management | 5 phút | [FL-5.4.1](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-541-k2-summarize-how-configuration-management-supports-testing--configuration-management-hỗ-trợ-test-thế-nào) |
| 6 | Defect report: thuộc checklist 11 trường, đọc bài mẫu trong lý thuyết | 15 phút | [FL-5.5.1](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-551-k3-prepare-a-defect-report--viết-defect-report) |
| 7 | Làm mẫu của buổi này: che lời giải, tự làm trước | 15 phút | [Làm mẫu](#làm-mẫu) |
| 8 | Ôn tổng chương 5: đọc tóm tắt 1 trang, che bảng tự nói lại | 10 phút | [tóm tắt chương 5](../on-tap-nhanh/tom-tat-1-trang.md#chương-5-managing-the-test-activities-9-câu-k1-1--k2-5--k3-3) |
| 9 | Kiểm tra cuối buổi: 10 câu, bấm 15 phút, chấm và chữa | 20 phút | [Kiểm tra cuối buổi](#kiểm-tra-cuối-buổi) |
| 10 | Cập nhật tiến độ, checklist LO, sổ tay lỗi sai | 5 phút | [Tự đánh giá](#tự-đánh-giá) |

Sau buổi (theo [kế hoạch](../ke-hoach-on-thi.md)): làm [de-02](../de-thi-thu/de-02.md) để đo trước khi vào đề mẫu chính thức; còn thời gian thì làm [de-10](../de-thi-thu/de-10.md) trước ngày 10.

## Điểm phải nhớ

| Ý | Nội dung cần nhớ | LO |
|---|---|---|
| Risk level | định lượng: likelihood × impact; định tính: risk matrix; likelihood nằm giữa 0 và 1; hai yếu tố độc lập | FL-5.2.1 |
| Tính ngược | impact = level / likelihood; likelihood = level / impact | FL-5.2.1 |
| Project risk | tổ chức (giao trễ, ước lượng sai, cắt chi phí), con người, kỹ thuật (scope creep, tool kém), nhà cung cấp; ảnh hưởng lịch, ngân sách, phạm vi | FL-5.2.2 |
| Product risk | đặc tính chất lượng: thiếu / sai chức năng, tính sai, lỗi runtime, kiến trúc kém, thuật toán kém hiệu quả, response time, UX kém, lỗ hổng bảo mật | FL-5.2.2 |
| Risk analysis | identification (brainstorming, workshop, interview, cause-effect diagram) + assessment; kết quả quyết định scope, test level, test type, technique, coverage, effort, ưu tiên, hoạt động ngoài test | FL-5.2.3 |
| Risk control | mitigation + monitoring; ứng phó: mitigation bằng test, acceptance, transfer, contingency plan | FL-5.2.4 |
| Metrics | project progress · test progress · product quality · defect · risk · coverage · cost | FL-5.3.1 |
| Progress vs completion report | progress: định kỳ, hỗ trợ test control, có kế hoạch giai đoạn tới · completion: một lần, theo mẫu, có bài học kinh nghiệm, risk chưa giảm, defect chưa sửa | FL-5.3.2 |
| Truyền đạt | nói trực tiếp, dashboard (CI/CD, task board, burn-down), email / chat, tài liệu online, báo cáo chính thức; team phân tán hợp cách hình thức hơn | FL-5.3.3 |
| Configuration management | định danh duy nhất, quản lý phiên bản, theo dõi thay đổi, liên kết để giữ traceability; baseline chỉ đổi qua change control; quay lại baseline cũ để tái hiện kết quả | FL-5.4.1 |
| Defect report | ID, title, ngày / tổ chức / tác giả, test object và environment, context, mô tả failure để tái hiện, expected và actual, severity, priority, status, references | FL-5.5.1 |
| Severity vs priority | severity: mức ảnh hưởng; priority: độ gấp phải sửa; hai trường độc lập | FL-5.5.1 |

Từ khóa đề → chủ đề (diễn giải):

```mermaid
flowchart LR
    K1["lịch, ngân sách, người, nhà cung cấp, scope creep"] --> P1["project risk"]
    K2["tính sai, chậm, bảo mật, kiến trúc kém"] --> P2["product risk"]
    K3["bảo hiểm, hợp đồng chuyển trách nhiệm"] --> P3["risk transfer"]
    K4["phương án dự phòng khi risk xảy ra"] --> P4["contingency plan"]
    K5["kế hoạch giai đoạn tới"] --> P5["test progress report"]
    K6["bài học kinh nghiệm, risk chưa giảm"] --> P6["test completion report"]
    K7["version, baseline, tái hiện bản cũ"] --> P7["configuration management"]
    K8["cannot reproduce, thiếu thông tin"] --> P8["defect report: môi trường, phiên bản, dữ liệu, bước"]
```

## Làm mẫu

Số liệu và tình huống tự đặt, khác các ví dụ trong lý thuyết.

### Bài mẫu 1: tính và dùng risk level

Đề: nền tảng học trực tuyến, workshop risk đầu release ghi được các mục sau (impact tính bằng triệu đồng).

| Mục | Mô tả | Likelihood | Impact |
|---|---|---|---|
| R1 | Điểm tổng kết khóa học làm tròn sai | 0,25 | 80 |
| R2 | Video bài giảng giật khi hơn 500 học viên xem cùng lúc | 0,5 | 30 |
| R3 | Lộ email học viên qua API công khai | 0,05 | 600 |
| R4 | Nhà cung cấp dịch vụ video có thể ngừng hợp đồng giữa dự án | 0,1 | 200 |

- Bước 1, phân loại trước khi tính (FL-5.2.2): R1, R2, R3 là product risk (tính sai, response time, bảo mật); R4 là project risk (nhà cung cấp), đưa vào risk register cho quản lý dự án, không dùng để xếp thứ tự test.
- Bước 2, tính risk level (FL-5.2.1): R1 = 0,25 × 80 = 20; R2 = 0,5 × 30 = 15; R3 = 0,05 × 600 = 30.
- Bước 3, xếp hạng product risk: R3 (30) → R1 (20) → R2 (15). R3 có likelihood thấp nhất nhưng risk level cao nhất vì impact rất lớn.
- Bước 4, ảnh hưởng tới scope và độ kỹ (FL-5.2.3): R3 → security testing API, chạy sớm nhất, effort nhiều nhất; R1 → BVA quanh các ngưỡng làm tròn điểm, coverage cao; R2 → performance efficiency testing với tải trên 500 người xem.
- Bước 5, chọn cách ứng phó (FL-5.2.4): R1, R2, R3 → mitigation bằng test; nếu sau test R2 vẫn còn, có thể thêm contingency plan (giảm chất lượng video tự động khi tải cao).
- Tính ngược: risk "chứng chỉ in sai tên học viên" có risk level 9, likelihood 15 % thì impact = 9 / 0,15 = 60 triệu đồng.

### Bài mẫu 2: viết defect report

Đề: app giao đồ ăn, requirement REQ-PROMO-07: mã GIAM20 giảm 20 % giá trị món, tối đa 50 000 đ. Tester chạy các test BVA quanh trần giảm giá (20 % của 250 000 đ là đúng 50 000 đ):

| Test case | Giá trị món | Expected giảm | Actual giảm | Kết quả |
|---|---|---|---|---|
| TC-PROMO-12 | 200 000 | 40 000 | 40 000 | pass |
| TC-PROMO-13 | 250 000 | 50 000 | 50 000 | pass |
| TC-PROMO-14 | 255 000 | 50 000 | 51 000 | fail |
| TC-PROMO-15 | 400 000 | 50 000 | 80 000 | fail |

Bước 1, tìm pattern trước khi viết: chỉ fail khi 20 % vượt 50 000 đ, tức trần giảm giá không được áp; đơn dưới hoặc đúng ngưỡng vẫn đúng.

Bước 2, điền theo checklist trường của syllabus (5.5):

| Trường | Nội dung |
|---|---|
| ID | FD-1093 (tool tự sinh) |
| Title | Mã GIAM20 không áp trần 50 000 đ: đơn trên 250 000 đ được giảm đủ 20 % |
| Ngày, tác giả, vai trò | 2026-12-08, tester B, system tester |
| Test object, environment | FoodNow Android 5.2.0 build 877; môi trường staging-3; Android 14 trên emulator |
| Context | system test, BVA quanh trần giảm giá; test data: tài khoản `buyer21`, nhà hàng R-55 |
| Mô tả failure, bước tái hiện | 1) đăng nhập `buyer21`; 2) thêm món tổng 400 000 đ; 3) nhập mã GIAM20; 4) xem dòng "Giảm giá" ở màn hình thanh toán. Đính kèm screenshot, log request áp mã |
| Expected result | giảm 50 000 đ (trần theo REQ-PROMO-07) |
| Actual result | giảm 80 000 đ; với đơn 255 000 đ giảm 51 000 đ; đơn 200 000 và 250 000 đ đúng |
| Severity | high: mất tiền trên mọi đơn lớn hơn 250 000 đ dùng mã |
| Priority | high: chương trình khuyến mãi đang chạy (PO xác nhận) |
| Status | open |
| References | REQ-PROMO-07, TC-PROMO-14, TC-PROMO-15 |

Bước 3, tự kiểm trước khi gửi:

- Người khác tái hiện được không: có build, môi trường, tài khoản, món, mã.
- Title nêu triệu chứng và điều kiện ("trên 250 000 đ"), không viết chung chung "lỗi mã giảm giá".
- Expected và actual tách riêng, expected dẫn requirement.
- Có dữ liệu thu hẹp (255 000 fail, 250 000 pass) để dev đi thẳng vào chỗ so sánh với trần.
- Không đổ lỗi cho ai, chỉ mô tả sự kiện.

Bước 4, cách đề hỏi: nếu bản nháp thiếu dòng "Test object, environment" và dev trả lời "cannot reproduce", thông tin cần bổ sung quan trọng nhất là phiên bản build và môi trường; điền priority hay thêm dump bộ nhớ mỗi bước không giúp tái hiện.

## Kiểm tra cuối buổi

Bấm 15 phút, làm hết rồi mới mở đáp án.

**Câu 1**

Two product risks of a car rental website have been assessed:

- Risk X: likelihood 40 %, impact $25,000
- Risk Y: likelihood 10 %, impact $90,000

Which of the following statements is correct?

a) Risk Y, because a larger impact always gives a larger risk level

b) Risk X has the higher risk level

c) Both risks have the same risk level

d) The risk levels cannot be compared without a qualitative risk matrix

Select ONE option.

**Câu 2**

A test manager prepares a daily dashboard for a release. Which of the following figures on the dashboard is a test progress metric?

a) The mean time to failure measured during a 72-hour endurance run

b) The percentage of all known defects that were found by testing before release

c) The remaining risk level of the ten highest product risks

d) 184 of the 230 planned test cases executed, 46 not yet run

Select ONE option.

**Câu 3**

The following risks were identified in a risk workshop for a ride-hailing app. Which TWO of them should be recorded as PROJECT risks?

a) The fare may be rounded incorrectly for trips that start before and end after midnight

b) The supplier of the map data may go out of business before the contract ends

c) The app may need more than 5 seconds to show nearby drivers at peak hours

d) New requirements keep being added while the delivery date stays unchanged

e) The location of drivers may be visible to unauthorized users

Select TWO options.

**Câu 4**

Product risk analysis for a banking app rated the currency conversion of international transfers as the highest risk. Which of the following decisions is a DIRECT result of this analysis on the thoroughness and the scope of testing?

a) Testing the currency conversion early with decision table testing and boundary value analysis, with a higher coverage target than for other features

b) Checking at each iteration review whether the mitigation actions for this risk have been effective

c) Buying insurance against financial losses caused by conversion errors

d) Listing the risk as unmitigated in the test completion report

Select ONE option.

**Câu 5**

A new tax calculation module will go live on 1 January. The team prepares a switch that allows reverting to the previous module, and a manual correction procedure, to be used if failures occur in production. Which type of response to the product risk is this?

a) Risk mitigation by testing

b) Risk acceptance

c) Contingency plan

d) Risk transfer

Select ONE option.

**Câu 6**

Which of the following is MOST appropriate content for the test completion report of release 4.0 of a booking system?

a) The test activities scheduled for the coming week

b) The step-by-step reproduction of each defect found during the release

c) The detailed test procedures used for regression testing

d) Lessons learned, together with the risks not mitigated and the defects not fixed

Select ONE option.

**Câu 7**

A company develops software for medical devices. Regulatory standards require evidence of the status of testing to be provided to an external auditor. Which way of communicating the status of testing is MOST appropriate for this purpose?

a) Verbal updates in the daily stand-up meeting

b) Formal test reports that follow a defined template

c) Chat messages in the team channel

d) A burn-down chart on the team board

Select ONE option.

**Câu 8**

A payroll team stores its test scripts, test data and the application builds in a version control system and baselines them for each release. A tester reviews the test log of last night's run. Which benefit of configuration management does the tester rely on?

a) Each entry in the log refers to a uniquely identified version of the test script and of the build it was run against

b) After the baseline, any tester may change the test scripts directly without going through change control

c) Each failure in the log has already been given a priority to fix

d) The test scripts no longer need maintenance when the payroll rules change

Select ONE option.

**Câu 9**

Requirement REQ-LP-3 of an online shop states: "Members receive 2 loyalty points for every full 100.00 spent." A tester writes the following defect report draft.

| Field | Content |
|---|---|
| ID | LP-311 |
| Title | Wrong number of loyalty points credited for orders over 1,000.00 |
| Date, author | 2026-11-30, system tester |
| Test object, environment | Shop web app 2.4.0 build 118, staging-1, Firefox 133 |
| Steps | 1. Log in as test user member05 2. Add products for a total of 1,250.00 3. Complete checkout with a test card 4. Open "My points" |
| Actual result | 12 points credited |
| Severity | Medium |
| Status | Open |

Which information is MOST important to add so that the developer can resolve the defect?

a) The name of the developer who should fix the defect

b) A database dump taken after each step of the test

c) The expected result: 24 points, according to REQ-LP-3

d) The priority of the defect

Select ONE option.

**Câu 10**

A museum charges by age: children (0 to 11) pay 5.00, adults (12 to 64) pay 10.00 and seniors (65 and older) pay 6.00. The log of a test run shows:

| Test | Age | Expected | Actual | Result |
|---|---|---|---|---|
| 1 | 11 | 5.00 | 5.00 | Pass |
| 2 | 12 | 10.00 | 10.00 | Pass |
| 3 | 63 | 10.00 | 10.00 | Pass |
| 4 | 64 | 10.00 | 6.00 | Fail |
| 5 | 65 | 6.00 | 6.00 | Pass |
| 6 | 70 | 6.00 | 6.00 | Pass |

Which of the following is the BEST description of the failure in the defect report?

a) Visitors aged exactly 64 are charged the senior price of 6.00 instead of the adult price of 10.00

b) Ticket prices are calculated incorrectly for some ages

c) All visitors aged 63 or older are charged the wrong price

d) Test 4 has an incorrect expected result and must be corrected

Select ONE option.

<details>
<summary>Đáp án và giải thích</summary>

| Câu | Đáp án | LO |
|---|---|---|
| 1 | b | FL-5.2.1 (K1) |
| 2 | d | FL-5.3.1 (K1) |
| 3 | b, d | FL-5.2.2 (K2) |
| 4 | a | FL-5.2.3 (K2) |
| 5 | c | FL-5.2.4 (K2) |
| 6 | d | FL-5.3.2 (K2) |
| 7 | b | FL-5.3.3 (K2) |
| 8 | a | FL-5.4.1 (K2) |
| 9 | c | FL-5.5.1 (K3) |
| 10 | a | FL-5.5.1 (K3) |

**Câu 1: b**

- Vì sao đúng: X = 0,4 × 25 000 = 10 000; Y = 0,1 × 90 000 = 9 000; X cao hơn (syllabus 5.2.1, cách định lượng ở 5.2.3).
- a) sai: risk level phụ thuộc cả likelihood; impact lớn hơn chưa đủ để kết luận.
- c) sai: 10 000 khác 9 000.
- d) sai: risk matrix là cách định tính; đã có số thì tính định lượng được.

**Câu 2: d**

- Vì sao đúng: số test case đã chạy / chưa chạy là test progress metric (syllabus 5.3.1).
- a) sai: mean time to failure là product quality metric.
- b) sai: tỉ lệ defect tìm được trước release là defect detection percentage, một defect metric.
- c) sai: risk level còn lại là residual risk level, một risk metric.

**Câu 3: b, d**

- Vì sao đúng: nhà cung cấp phá sản là vấn đề nhà cung cấp; yêu cầu thêm mãi mà hạn không đổi là scope creep (vấn đề kỹ thuật); cả hai là project risk (syllabus 5.2.2).
- a) sai: tính sai là product risk.
- c) sai: response time chậm là product risk.
- e) sai: lỗ hổng bảo mật là product risk.

**Câu 4: a**

- Vì sao đúng: kết quả risk analysis quyết định technique, coverage cần đạt và thứ tự test, tức độ kỹ và scope (syllabus 5.2.3).
- b) sai: kiểm tra mitigation có hiệu quả là risk monitoring, thuộc risk control (5.2.4).
- c) sai: mua bảo hiểm là risk transfer, một cách ứng phó, không phải ảnh hưởng tới scope test.
- d) sai: ghi vào completion report là báo cáo (5.3.2).

**Câu 5: c**

- Vì sao đúng: chuẩn bị phương án dùng khi risk thật sự xảy ra là contingency plan (syllabus 5.2.4).
- a) sai: không có hoạt động test nào được nêu.
- b) sai: acceptance là không làm gì thêm.
- d) sai: transfer chuyển hậu quả sang bên khác (bảo hiểm, hợp đồng).

**Câu 6: d**

- Vì sao đúng: bài học kinh nghiệm, risk chưa giảm, defect chưa sửa là nội dung của test completion report (syllabus 5.3.2).
- a) sai: việc test dự kiến cho giai đoạn tới thuộc test progress report.
- b) sai: bước tái hiện từng defect thuộc defect report.
- c) sai: test procedure là testware, không phải nội dung báo cáo.

**Câu 7: b**

- Vì sao đúng: cách truyền đạt tùy cả quy định pháp lý (regulatory standards); bằng chứng cho auditor bên ngoài cần báo cáo chính thức theo mẫu (syllabus 5.3.3).
- a) sai: nói miệng không để lại bằng chứng.
- c) sai: chat là kênh không chính thức trong team.
- d) sai: burn-down chart cho team theo dõi việc còn lại, không phải bằng chứng cho auditor.

**Câu 8: a**

- Vì sao đúng: CM định danh duy nhất, quản lý phiên bản mọi configuration item, kể cả test item, và bảo đảm testware tham chiếu rõ ràng tới đúng phiên bản (syllabus 5.4).
- b) sai: item đã baseline chỉ đổi qua change control chính thức.
- c) sai: priority để sửa là trường của defect report, thuộc defect management.
- d) sai: CM không loại bỏ việc bảo trì test script khi requirement đổi.

**Câu 9: c**

- Vì sao đúng: bản nháp thiếu expected result; 1 250,00 có 12 lần "đủ 100,00", nhân 2 = 24 điểm; không có expected result thì dev không biết 12 sai ở đâu (syllabus 5.5).
- a) sai: người sửa do quy trình defect management phân công, không phải trường của defect report.
- b) sai: dump sau mỗi bước làm report nặng mà không chỉ ra kỳ vọng.
- d) sai: priority là thông tin quản lý, không giúp giải quyết defect.

**Câu 10: a**

- Vì sao đúng: chỉ test tuổi 64 fail; mô tả tốt nêu đúng điều kiện (đúng 64 tuổi) và sai lệch (giá 6,00 thay vì 10,00) (syllabus 5.5).
- b) sai: quá chung chung, không giúp tái hiện.
- c) sai: tuổi 63, 65, 70 đều đúng; mô tả sai pattern.
- d) sai: expected 10,00 khớp quy tắc (12 đến 64 là người lớn); đổ lỗi cho test case là sai.

</details>

## Tự đánh giá

| Điểm | Việc tiếp theo |
|---|---|
| ≥ 8/10 | Qua; ghi điểm, làm [de-02](../de-thi-thu/de-02.md) theo kế hoạch |
| 6–7/10 | Sai câu 1, 3, 4, 5 → đọc lại [5.2 Risk Management](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#52-risk-management) và [lỗi hay sai mục 9](../kinh-nghiem/loi-hay-sai.md#9-project-risk-và-product-risk); sai câu 2, 6, 7 → đọc lại [5.3](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#53-test-monitoring-test-control-and-test-completion); sai câu 9, 10 → làm lại [Bài mẫu 2](#bài-mẫu-2-viết-defect-report) không nhìn lời giải |
| < 6/10 | Học lại bước 2–6 của lộ trình hôm nay, rồi mới làm de-02 |

- Tick FL-5.2.1 → FL-5.5.1 trong [checklist 64 LO](../lo-trinh/checklist-64-lo.md); điền dòng tổng kết chương 5.
- Ghi điểm vào dòng ngày 9 của [tiến độ](../tien-do.md).
- Mỗi câu sai ghi một dòng vào [sổ tay lỗi sai](../so-tay-loi-sai.md), nguồn câu ghi "Bài học ngày 9 câu N".

## Bẫy của chủ đề này

- **Risk level tính ngược**: đề cho risk level và likelihood (phần trăm) rồi hỏi impact; impact cao không nói gì về likelihood (đề mẫu D câu 34).
- **Project hay product**: scope creep, tool hỗ trợ kém, cắt chi phí là project risk; response time, bảo mật, accessibility là product risk (đề mẫu D câu 35, chọn hai).
- **Bốn cách ứng phó**: hoạt động test cụ thể (test độc lập, performance testing, BVA) là mitigation; bảo hiểm là transfer; không làm gì là acceptance (đề mẫu A câu 35, B câu 34).
- **Progress hay completion report**: "kế hoạch giai đoạn tới" là progress; "bài học kinh nghiệm" là completion; chi tiết từng defect không thuộc test report (đề mẫu C câu 36, D câu 36).
- **Truyền đạt tình trạng**: burn-down chart cho việc đã xong và còn lại trong iteration; team phân tán thì nói trực tiếp kém khả thi nhất (đề mẫu A câu 36, B câu 36).
- **Defect report**: dạng "cannot reproduce" thì tìm thông tin tái hiện còn thiếu (môi trường, phiên bản, dữ liệu); dạng chọn mô tả thì chọn câu nêu đúng pattern (đề mẫu A, B, C, D câu 38; CM luôn ở câu 37).
