# Ngày 4: static testing và công cụ test (Ch3 + Ch6)

Giáo án buổi 4: học static testing (work product nào xét được, giá trị, so với dynamic testing), phản hồi sớm, quy trình review, vai trò, loại review, yếu tố thành công, rồi loại test tool và lợi ích, risk của test automation.

- **Learning objective**: FL-3.1.1 → FL-3.2.5, FL-6.1.1, FL-6.2.1 (10 LO: K1 5 · K2 5)
- **Thời lượng**: ≈ 115 phút
- **Số câu trong đề**: chương 3 có 4 câu (K1 2 · K2 2), chương 6 có 2 câu (K1 1 · K2 1); trong đề mẫu A–D là câu 15–18 và 39–40; FL-6.1.1 và FL-6.2.1 có ở cả 4 đề, FL-3.2.1 ở 3 đề (A, B, C)
- **Chuẩn bị**: [lý thuyết chương 3](../ly-thuyet/ch03-static-testing.md) · [lý thuyết chương 6](../ly-thuyet/ch06-cong-cu-test.md) · [sổ tay lỗi sai](../so-tay-loi-sai.md) · [lỗi hay sai mục 6–7](../kinh-nghiem/loi-hay-sai.md#6-static-testing-và-dynamic-testing)

## Mục tiêu buổi học

Học xong bạn làm được:

1. Nhận ra work product nào static test được, nào không; giải thích giá trị của static testing và so sánh với dynamic testing (FL-3.1.1 K1, FL-3.1.2 K2, FL-3.1.3 K2).
2. Nhớ lợi ích của phản hồi sớm và thường xuyên từ stakeholder (FL-3.2.1, K1).
3. Tóm tắt 5 activity của quy trình review, nhớ trách nhiệm của 6 vai trò, so sánh 4 loại review, nhớ các yếu tố giúp review thành công (FL-3.2.2 K2, FL-3.2.3 K1, FL-3.2.4 K2, FL-3.2.5 K1).
4. Giải thích các loại test tool hỗ trợ việc test thế nào (FL-6.1.1, K2).
5. Nhớ lợi ích và risk của test automation (FL-6.2.1, K1).

## Lộ trình buổi học

| Bước | Việc làm | Thời gian | Link |
|---|---|---|---|
| 1 | Đọc lại sổ tay lỗi sai (buổi 1–3), tự nói lại 5 test level và 4 test type | 10 phút | [sổ tay lỗi sai](../so-tay-loi-sai.md) · [điểm phải nhớ ngày 03](ngay-03-kiem-thu-trong-sdlc.md#điểm-phải-nhớ) |
| 2 | Lướt thuật ngữ chương 3 và 6 | 5 phút | [thuật ngữ chương 3](../ly-thuyet/ch03-static-testing.md#thuật-ngữ-cần-thuộc) · [thuật ngữ chương 6](../ly-thuyet/ch06-cong-cu-test.md#thuật-ngữ-cần-thuộc) |
| 3 | Nhóm 1: static testing cơ bản | 15 phút | [FL-3.1.1](../ly-thuyet/ch03-static-testing.md#fl-311-k1-recognize-types-of-work-products-that-can-be-examined-by-static-testing--sản-phẩm-nào-static-test-được) · [FL-3.1.2](../ly-thuyet/ch03-static-testing.md#fl-312-k2-explain-the-value-of-static-testing--giá-trị-của-static-testing) · [FL-3.1.3](../ly-thuyet/ch03-static-testing.md#fl-313-k2-compare-and-contrast-static-testing-and-dynamic-testing--static-và-dynamic-testing-khác-nhau-thế-nào) |
| 4 | Nhóm 2: phản hồi, quy trình review, vai trò, loại review, yếu tố thành công | 30 phút | [FL-3.2.1](../ly-thuyet/ch03-static-testing.md#fl-321-k1-identify-the-benefits-of-early-and-frequent-stakeholder-feedback--lợi-ích-của-phản-hồi-sớm-và-thường-xuyên) · [FL-3.2.2](../ly-thuyet/ch03-static-testing.md#fl-322-k2-summarize-the-activities-of-the-review-process--các-activity-của-quy-trình-review) · [FL-3.2.3](../ly-thuyet/ch03-static-testing.md#fl-323-k1-recall-which-responsibilities-are-assigned-to-the-principal-roles-when-performing-reviews--vai-trò-trong-review) · [FL-3.2.4](../ly-thuyet/ch03-static-testing.md#fl-324-k2-compare-and-contrast-the-different-review-types--so-sánh-các-loại-review) · [FL-3.2.5](../ly-thuyet/ch03-static-testing.md#fl-325-k1-recall-the-factors-that-contribute-to-a-successful-review--yếu-tố-giúp-review-thành-công) |
| 5 | Nhóm 3: test tool và test automation | 10 phút | [FL-6.1.1](../ly-thuyet/ch06-cong-cu-test.md#fl-611-k2-explain-how-different-types-of-test-tools-support-testing--các-loại-test-tool-hỗ-trợ-việc-test) · [FL-6.2.1](../ly-thuyet/ch06-cong-cu-test.md#fl-621-k1-recall-the-benefits-and-risks-of-test-automation--lợi-ích-và-risk-của-test-automation) |
| 6 | Làm các câu "Câu hỏi luyện kiểu đề thật" của FL-3.2.2, FL-3.2.4 và hai LO chương 6 | 20 phút | link ở bước 4–5 |
| 7 | Kiểm tra cuối buổi: 10 câu, bấm 12 phút | 15 phút | [kiểm tra cuối buổi](#kiểm-tra-cuối-buổi) |
| 8 | Chấm, chữa, cập nhật tiến độ | 10 phút | [tự đánh giá](#tự-đánh-giá) |

## Điểm phải nhớ

| Ý | Nội dung cần nhớ | LO |
|---|---|---|
| Static testing | Không chạy phần mềm; review (thủ công) hoặc static analysis (tool); dùng cho cả verification lẫn validation | FL-3.1.1 |
| Work product xét được | Gần như mọi thứ: đặc tả requirement, source code, test plan, test case, product backlog item, test charter, tài liệu dự án, hợp đồng, model | FL-3.1.1 |
| Điều kiện | Review: đọc và hiểu được. Static analysis: cần cấu trúc để kiểm (model, code, văn bản có cú pháp hình thức) | FL-3.1.1 |
| Không hợp | Thứ con người khó hiểu và không nên phân tích bằng tool, vd mã thực thi của bên thứ ba vì lý do pháp lý | FL-3.1.1 |
| Giá trị | Tìm defect từ pha sớm nhất (early testing) · tìm defect dynamic testing không tìm được (unreachable code, design pattern không đúng, defect trong work product không chạy được) · tạo niềm tin, giúp stakeholder hiểu chung, giao tiếp tốt hơn · review tốn kém nhưng tổng chi phí dự án thường thấp hơn · static analysis tìm một số defect code hiệu quả hơn | FL-3.1.2 |
| Static và dynamic | Bổ sung cho nhau · static tìm thẳng defect, dynamic gây failure rồi phân tích · static dễ tìm defect trên đường code hiếm chạy · static áp dụng cho work product không chạy được · static đo đặc tính không cần chạy (maintainability), dynamic đo đặc tính cần chạy (performance efficiency) | FL-3.1.3 |
| Defect static tìm dễ / rẻ hơn | Defect requirement · defect design · một số defect code (biến chưa gán giá trị, code không tới được, quá phức tạp) · lệch coding standard · sai interface spec · một số lỗ hổng bảo mật (buffer overflow) · thiếu coverage của test basis | FL-3.1.3 |
| Phản hồi sớm, thường xuyên | Báo sớm vấn đề chất lượng · tránh hiểu sai requirement · thay đổi requirement được hiểu và làm sớm · đội hiểu rõ cái đang làm · tập trung vào tính năng giá trị nhất, tác động tốt nhất tới risk. Thiếu phản hồi: làm lại tốn kém, trễ hạn, đổ lỗi, có thể thất bại cả dự án | FL-3.2.1 |

Quy trình review theo ISO/IEC 20246 (FL-3.2.2, syllabus 3.2.2):

```mermaid
flowchart LR
    P["Planning: phạm vi, mục đích, work product, đặc tính chất lượng, exit criteria, effort, thời gian"] --> I["Review initiation: mọi người có tài liệu, hiểu vai trò"]
    I --> R["Individual review: từng reviewer tìm anomaly, đề xuất, câu hỏi bằng review technique"]
    R --> C["Communication and analysis: quyết định trạng thái, người phụ trách, hành động cho từng anomaly"]
    C --> F["Fixing and reporting: defect report, đạt exit criteria thì chấp nhận, báo cáo kết quả"]
```

- Review càng formal thì càng cần nhiều task trong từng activity.
- Work product lớn có thể review qua nhiều lần chạy quy trình.
- Anomaly chưa chắc là defect, phải phân tích ở bước communication and analysis.

| Vai trò (FL-3.2.3) | Trách nhiệm |
|---|---|
| Manager | Quyết định review cái gì, cấp nguồn lực (người, thời gian) |
| Author | Tạo và sửa work product |
| Moderator (facilitator) | Điều hành buổi họp: hòa giải, quản lý thời gian, môi trường an toàn để nói |
| Scribe (recorder) | Gom anomaly từ reviewer, ghi quyết định và anomaly mới trong buổi họp |
| Reviewer | Thực hiện review; có thể là người trong dự án, chuyên gia, stakeholder bất kỳ |
| Review leader | Chịu trách nhiệm chung: chọn người tham gia, tổ chức khi nào, ở đâu |

| Loại review (FL-3.2.4) | Ai dẫn | Mục tiêu chính | Điểm riêng |
|---|---|---|---|
| Informal review | Không quy định | Phát hiện anomaly | Không theo quy trình định nghĩa, không cần output chính thức |
| Walkthrough | Author | Nhiều mục tiêu: đánh giá chất lượng, đào tạo reviewer, đồng thuận, ý tưởng mới, giúp author tiến bộ, tìm anomaly | Individual review trước buổi họp có thể có, không bắt buộc |
| Technical review | Moderator | Đồng thuận và ra quyết định về vấn đề kỹ thuật | Reviewer có chuyên môn kỹ thuật |
| Inspection | (author không được làm review leader) | Tìm tối đa anomaly | Formal nhất, theo đủ quy trình; thu metrics để cải tiến SDLC; author không làm review leader hay scribe |

| Ý | Nội dung cần nhớ | LO |
|---|---|---|
| Chọn mức formal theo | SDLC, độ trưởng thành quy trình, mức trọng yếu và độ phức tạp của work product, yêu cầu pháp lý, nhu cầu audit trail; cùng một work product có thể review nhiều loại | FL-3.2.4 |
| 9 yếu tố thành công | Objective rõ, exit criteria đo được (không bao giờ đánh giá người tham gia) · chọn loại review phù hợp · review từng phần nhỏ · phản hồi cho stakeholder và author · đủ thời gian chuẩn bị · lãnh đạo ủng hộ · review là văn hóa tổ chức · đào tạo người tham gia · điều phối buổi họp | FL-3.2.5 |
| Loại test tool | Test management · static testing · test design và test implementation · test execution và test coverage · non-functional testing · DevOps · collaboration · scalability và chuẩn hóa triển khai (VM, container) · tool khác hỗ trợ test (spreadsheet cũng là test tool) | FL-6.1.1 |
| Lợi ích automation | Bớt việc thủ công lặp lại · tránh lỗi người nhờ nhất quán · đánh giá khách quan, đo được thứ người khó tính (coverage) · dễ có thông tin cho quản lý, báo cáo · chạy nhanh hơn, phát hiện sớm, ra thị trường nhanh · tester có thêm thời gian thiết kế test sâu hơn | FL-6.2.1 |
| Risk automation | Kỳ vọng phi thực tế · ước lượng sai thời gian, chi phí, công sức · dùng tool khi test thủ công hợp hơn · dựa vào tool quá mức, bỏ tư duy phản biện · phụ thuộc vendor · open-source bị bỏ rơi · tool không tương thích nền tảng phát triển · tool không đạt yêu cầu quy định, tiêu chuẩn an toàn | FL-6.2.1 |

## Kiểm tra cuối buổi

10 câu (K1 5 · K2 5), bấm 12 phút.

**Câu 1**

The following items exist in the project of a real estate listings platform.

Which TWO of them are work products that can be examined by static testing?

a) The contract with an external photo agency

b) A third-party library delivered only as executable code, whose licence forbids any analysis

c) The test charters for an exploratory testing session

d) The response time of the search page under peak load

e) The memory consumption of the running application

Select TWO options.

**Câu 2**

Why does the syllabus recommend involving a wide variety of stakeholders in static testing?

a) Because a larger number of reviewers guarantees that all defects are found

b) Because the stakeholders can then execute the code themselves

c) Because static testing with many stakeholders can replace acceptance testing

d) Because static testing early in the SDLC creates a shared understanding and improves communication among the stakeholders

Select ONE option.

**Câu 3**

In a dental clinic app, an error-handling branch is executed only when the insurer's server returns a very rare error code that is hard to provoke in a test environment.

Which of the following statements is MOST correct?

a) Only dynamic testing can find defects in error-handling code

b) Static testing may detect a defect in this branch more easily than dynamic testing

c) Static testing will cause a failure in this branch, which is then analyzed to find the defect

d) Neither static testing nor dynamic testing can find defects in this branch

Select ONE option.

**Câu 4**

The product owner of a crop irrigation app asks a group of farmers for feedback on every increment.

Which benefit for the development team does the syllabus associate with this practice?

a) The team no longer needs to document the requirements

b) The productivity of the farmers can be measured

c) The team can concentrate on the features that are most valuable to the stakeholders

d) The requirements can be frozen at the start of the project

Select ONE option.

**Câu 5**

The 400-page specification of an air traffic information display is too large to be reviewed in one go.

What does the syllabus suggest?

a) Invoke the review process several times to cover the entire work product

b) Skip the individual review and discuss the whole document in one long meeting

c) Review only the first chapter and assume that the other chapters have a similar quality

d) Replace the review by a walkthrough led by the author

Select ONE option.

**Câu 6**

In the review of an elevator control specification, who creates the work product and fixes it after the review?

a) The scribe

b) The moderator

c) The review leader

d) The author

Select ONE option.

**Câu 7**

A team plans an inspection of the safety requirements of a railway level crossing controller. The author of the requirements offers to act as the scribe.

Which of the following statements is correct?

a) This is allowed, because the scribe only records information

b) This is not allowed, because in an inspection the author cannot act as the review leader or the scribe

c) This is allowed, if the moderator agrees

d) This is not allowed, because in an inspection the author must act as the review leader

Select ONE option.

**Câu 8**

In a company, reviews are held only when an external auditor asks for them, and nobody sees them as a chance to learn or to improve the way of working.

Which change would BEST address this situation?

a) Promoting reviews as part of the organization's culture, as a way to learn and to improve processes

b) Using the number of anomalies found in each review to evaluate the performance of the authors

c) Replacing all reviews by static analysis, so that no review meetings are needed

d) Asking the external auditor to act as the review leader of every review

Select ONE option.

**Câu 9**

A test team distributed over three countries uses a chat and video conferencing tool to discuss failures with the developers and the business analysts.

Which category of tools does this tool belong to?

a) Test management tools

b) DevOps tools

c) Collaboration tools

d) Non-functional testing tools

Select ONE option.

**Câu 10**

A team spends three weeks automating the checks of a prototype screen of a medical laboratory analyzer. The prototype will be discarded after the next demo, and whether the screen is easy to read can only be judged by people.

Which risk of test automation does this illustrate?

a) Dependency on the tool vendor

b) Using a tool that is not compatible with the development platform

c) Using open-source software that may be abandoned

d) Automating tests in a situation where manual testing would be more appropriate

Select ONE option.

<details>
<summary>Đáp án và giải thích</summary>

| Câu | Đáp án | LO |
|---|---|---|
| 1 | a, c | FL-3.1.1 (K1) |
| 2 | d | FL-3.1.2 (K2) |
| 3 | b | FL-3.1.3 (K2) |
| 4 | c | FL-3.2.1 (K1) |
| 5 | a | FL-3.2.2 (K2) |
| 6 | d | FL-3.2.3 (K1) |
| 7 | b | FL-3.2.4 (K2) |
| 8 | a | FL-3.2.5 (K1) |
| 9 | c | FL-6.1.1 (K2) |
| 10 | d | FL-6.2.1 (K1) |

**Câu 1: a, c**

- Vì sao đúng: syllabus 3.1.1 liệt kê hợp đồng và test charter trong các work product static test được; thứ gì đọc và hiểu được đều review được.
- b) sai: syllabus 3.1.1 loại trừ thứ khó hiểu với con người và không nên phân tích bằng tool, vd mã thực thi của bên thứ ba vì lý do pháp lý.
- d) sai: thời gian phản hồi khi tải cao là đặc tính phụ thuộc việc chạy code, đo bằng dynamic testing (3.1.3); nó không phải work product.
- e) sai: cùng lý do với d), mức dùng bộ nhớ chỉ thấy khi chạy.

**Câu 2: d**

- Vì sao đúng: syllabus 3.1.2 nói static testing làm sớm tạo hiểu biết chung giữa các stakeholder và cải thiện giao tiếp, vì vậy nên mời nhiều loại stakeholder.
- a) sai: không có hoạt động test nào bảo đảm tìm hết defect (nguyên tắc 1).
- b) sai: static testing không chạy code.
- c) sai: static testing và dynamic testing bổ sung cho nhau, không thay thế acceptance testing.

**Câu 3: b**

- Vì sao đúng: syllabus 3.1.3 nói static testing có thể dễ phát hiện hơn những defect nằm trên đường code hiếm khi chạy hoặc khó chạm tới bằng dynamic testing.
- a) sai: code review và static analysis tìm được defect trong code xử lý lỗi.
- c) sai: static testing không chạy code nên không gây failure; nó tìm thẳng defect.
- d) sai: cả hai đều có thể tìm, static dễ hơn trong trường hợp này.

**Câu 4: c**

- Vì sao đúng: syllabus 3.2.1 nói phản hồi thường xuyên giúp đội tập trung vào tính năng mang lại nhiều giá trị nhất cho stakeholder và tác động tốt nhất tới các risk đã xác định.
- a) sai: syllabus không nói phản hồi thay cho việc ghi requirement.
- b) sai: phản hồi nhằm hiểu đúng nhu cầu, không để đo năng suất của ai.
- d) sai: phản hồi giúp thay đổi requirement được hiểu và làm sớm, không phải đóng băng requirement.

**Câu 5: a**

- Vì sao đúng: syllabus 3.2.2 nói nhiều work product quá lớn cho một lần review, và quy trình review có thể chạy nhiều lần để phủ toàn bộ work product. Yếu tố thành công "review từng phần nhỏ" (3.2.5) cũng cùng hướng.
- b) sai: bỏ individual review và họp một buổi dài làm reviewer mất tập trung, trái 3.2.5.
- c) sai: không có cơ sở để suy chất lượng các chương còn lại.
- d) sai: đổi loại review không giải quyết vấn đề kích thước tài liệu.

**Câu 6: d**

- Vì sao đúng: syllabus 3.2.3: author tạo và sửa work product được review.
- a) sai: scribe gom anomaly và ghi thông tin review.
- b) sai: moderator điều hành buổi họp.
- c) sai: review leader chịu trách nhiệm chung, chọn người, tổ chức thời gian, địa điểm.

**Câu 7: b**

- Vì sao đúng: syllabus 3.2.4 nói trong inspection, author không được làm review leader hay scribe.
- a) sai: quy tắc áp dụng cho vai trò scribe bất kể việc chỉ ghi chép.
- c) sai: không có ngoại lệ do moderator quyết định.
- d) sai: ngược hẳn quy tắc; author dẫn buổi họp là đặc điểm của walkthrough.

**Câu 8: a**

- Vì sao đúng: review chỉ làm khi bị yêu cầu và không ai coi là cơ hội học hỏi cho thấy thiếu yếu tố "đưa review thành văn hóa của tổ chức để thúc đẩy học hỏi và cải tiến quy trình" (3.2.5); sửa đúng yếu tố đó là cách xử lý tốt nhất.
- b) sai: 3.2.5 nói đánh giá người tham gia không bao giờ được là mục tiêu của review; làm vậy còn khiến người ta ngại review hơn.
- c) sai: static analysis và review bổ sung cho nhau; bỏ review không tạo ra văn hóa học hỏi.
- d) sai: review leader là vai trò trong review (3.2.3), giao cho auditor bên ngoài vẫn giữ review là việc làm vì bị yêu cầu.

**Câu 9: c**

- Vì sao đúng: syllabus 6.1 nêu collaboration tools là tool giúp giao tiếp.
- a) sai: test management tool quản lý SDLC, requirement, test, defect, configuration.
- b) sai: DevOps tool hỗ trợ delivery pipeline, theo dõi workflow, build tự động, CI/CD.
- d) sai: non-functional testing tool giúp làm test non-functional khó hoặc không thể làm thủ công.

**Câu 10: d**

- Vì sao đúng: syllabus 6.2 liệt kê risk "dùng test tool khi test thủ công hợp hơn"; màn hình nguyên mẫu sắp bỏ đi, chỉ kiểm một lần và cần con người đánh giá độ dễ đọc, nên ba tuần automate là không đáng.
- a) sai: phụ thuộc vendor là khi vendor phá sản, ngừng tool, bán tool hoặc hỗ trợ kém; tình huống không nói vậy.
- b) sai: tình huống không nói tool không chạy được trên nền tảng phát triển.
- c) sai: tình huống không nói tool là open-source.

</details>

## Tự đánh giá

| Điểm | Kết luận | Việc tiếp theo |
|---|---|---|
| ≥ 8/10 | Qua | Tick LO, xong 4 chương lý thuyết K1 / K2; sang ngày 5 (chương 4) |
| 6–7 | Chưa chắc | Sai câu 5–8: chép lại sơ đồ quy trình review, bảng vai trò, bảng loại review không nhìn tài liệu; đọc [lỗi hay sai mục 7](../kinh-nghiem/loi-hay-sai.md#7-các-loại-review-và-vai-trò); sai câu 9–10: đọc lại [chương 6](../ly-thuyet/ch06-cong-cu-test.md) |
| < 6 | Chưa qua | Học lại bước 3–5, làm thêm câu luyện chương 3 trong lý thuyết, làm lại cả 10 câu sau 1 ngày |

- Tick FL-3.1.1 → FL-3.2.5, FL-6.1.1, FL-6.2.1 trong [checklist 64 LO](../lo-trinh/checklist-64-lo.md#chương-3-static-testing) (chương 6 ở cuối cùng file), ghi mức "Tự tin" 1–3.
- Ghi điểm và thời gian vào dòng ngày 4 của [tiến độ](../tien-do.md).
- Câu sai ghi vào [sổ tay lỗi sai](../so-tay-loi-sai.md), nguồn "bài học ngày 04 câu N".

## Bẫy của chủ đề này

1. **"Gần như mọi thứ" static test được**: theo giải thích đề mẫu D câu 15, hợp đồng, test plan, test charter đều review được; thứ không hợp là mã đã mã hóa, vì con người không hiểu được và tool thường không phân tích được.
2. **Review tìm defect, không tìm failure**: đề mẫu A câu 18 hỏi yếu tố NOT giúp review thành công, đáp án là lựa chọn gắn review với việc tìm failure. Theo giải thích đề mẫu C câu 18, "lãnh đạo ủng hộ" không có nghĩa manager phải ngồi làm reviewer.
3. **Phân biệt loại review bằng thuộc tính riêng**: theo giải thích đề mẫu A câu 17, chuẩn bị cá nhân và báo cáo review có thể có ở mọi loại review nên không dùng để phân biệt; hãy tìm thuộc tính chỉ một loại có (ai dẫn, mục tiêu chính, author có được làm leader / scribe không). Đề mẫu C câu 17 là dạng ghép loại review với mô tả.
4. **Thứ tự quy trình review**: đề mẫu B câu 17 và D câu 17 cho mô tả task rồi hỏi activity hoặc thứ tự; nhớ chuỗi planning → review initiation → individual review → communication and analysis → fixing and reporting.
5. **Vai trò tự chế và vai trò bị tráo**: theo giải thích đề mẫu D câu 18, "chairperson" không phải vai trò trong review; điều hành buổi họp là moderator, còn chọn người và tổ chức review là review leader.
6. **Chương 6: lợi ích bị nói quá**: theo giải thích đề mẫu C câu 40, automation đánh giá coverage khách quan hơn nhưng không tự làm tăng coverage; theo giải thích đề mẫu B câu 40, dùng tool không chia trách nhiệm test cho vendor; theo giải thích đề mẫu D câu 40, tool không tương thích nền tảng phát triển là risk.
