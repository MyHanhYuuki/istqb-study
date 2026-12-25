# Ngày 4: static testing và công cụ test (Ch3 + Ch6)

Giáo án buổi 4: học static testing (work product nào xét được, giá trị, so với dynamic testing), phản hồi sớm, quy trình review, vai trò, loại review, yếu tố thành công, rồi loại test tool và lợi ích, risk của test automation.

- **Chứng chỉ**: CTFL v4.0.1
- **Chương**: 3, 6
- **LO**: FL-3.1.1 → FL-3.2.5, FL-6.1.1, FL-6.2.1 (10 LO: K1 5 · K2 5)
- **Loại**: lý thuyết
- **Thời gian**: ≈ 115 phút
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

## Giải thích chi tiết

Mỗi chủ đề dưới đây là một khái niệm hoặc cặp khái niệm hay ra đề của buổi hôm nay, đọc sau bảng "Điểm phải nhớ" và trước khi làm kiểm tra cuối buổi.

### Static testing và dynamic testing khác nhau thế nào (FL-3.1.2, FL-3.1.3)

Theo syllabus CTFL v4.0.1 mục 3.1.3, hai cách test bổ sung cho nhau, có mục tiêu tương tự (hỗ trợ tìm defect), nhưng trả lời hai câu hỏi khác nhau:
- **Static testing** nói về việc **xem xét work product mà không chạy phần mềm**: review (thủ công) hoặc static analysis (tool).
- **Dynamic testing** nói về việc **chạy phần mềm** để gây ra failure, rồi phân tích tìm defect.

| | **Static testing** | **Dynamic testing** |
|---|---|---|
| Ý chính | Tìm defect trực tiếp trong work product | Gây failure, sau đó phân tích mới xác định được defect |
| Vấn đề nằm ở | Work product chạy được hoặc không chạy được (requirement, design, code, test plan, hợp đồng…) | Chỉ work product chạy được |
| Cách xử lý / dùng khi nào theo syllabus | Đo đặc tính không phụ thuộc việc chạy code, vd maintainability; dễ tìm defect trên đường code hiếm khi chạy hoặc khó tới | Đo đặc tính phụ thuộc việc chạy code, vd performance efficiency |
| Ngoại lệ / lưu ý syllabus nêu | Có loại defect chỉ static tìm được: unreachable code, design pattern không được hiện thực như mong muốn, defect trong work product không chạy được (3.1.2) | Có loại defect chỉ dynamic tìm được; syllabus không liệt kê, giải thích đề mẫu D câu 16 lấy ví dụ vấn đề performance, memory chỉ lộ khi chạy |
| Nguồn gốc / ví dụ syllabus dẫn | Defect dễ hoặc rẻ hơn khi tìm bằng static: requirement (mơ hồ, mâu thuẫn, thiếu), design (cấu trúc database kém hiệu quả), một số defect code (biến chưa có giá trị, biến chưa khai báo, code trùng hoặc không tới được), lệch coding standard, sai interface spec, buffer overflow, thiếu test cho một acceptance criterion | Syllabus không liệt kê danh sách tương ứng |

**Ví dụ để phân biệt:**
- Reviewer thấy hai mục trong đặc tả app đặt lịch spa ghi giờ mở cửa khác nhau → **static testing** tìm thẳng defect.
- Tool static analysis báo một biến được khai báo nhưng không bao giờ dùng → **static testing**.
- Chạy app với 1.000 người đặt lịch cùng lúc thấy phản hồi mất 9 giây → **dynamic testing** (failure, phân tích sau mới ra defect).
- Lỗi tính sai giá combo: reviewer có thể thấy khi đọc code, tester cũng thấy khi chạy → loại defect **cả hai** đều tìm được.

**Mẹo nhận ra trong đề thi:**
- Đề nói "unreachable code", "declared but never used", "specification inconsistent", "coding standard", "parameter mismatch", "missing test for an acceptance criterion" → **static testing**.
- Đề nói "response time", "memory needed at runtime", "users lose patience", "load" → **dynamic testing**.
- **Bẫy:** đề mẫu C câu 15 trộn 5 defect; đặc tả design mâu thuẫn, đường code không tới được, biến khai báo mà không dùng là static; thời gian phản hồi và bộ nhớ khi tạo báo cáo là dynamic.
- **Bẫy:** đề mẫu B câu 15 hỏi defect chỉ static tìm được; đáp án là code không có đường nào tới; thời gian phản hồi kém chỉ dynamic thấy được, còn usability và tính năng thiếu thì cả hai cách đều có thể phát hiện (theo giải thích đề).
- **Bẫy:** đề mẫu D câu 16: không cách nào "bao trọn" cách kia; đáp án là dynamic testing tìm được một phần, không phải tất cả, loại defect static tìm được.
- **Bẫy:** đề mẫu A câu 15 hỏi NOT là lợi ích; "quản lý defect rẻ hơn vì dễ phát hiện defect muộn" là sai, giá trị của static testing là phát hiện **sớm**.

Nguồn: Syllabus CTFL v4.0.1, mục 3.1.2, 3.1.3; đề mẫu A câu 15, B câu 15, C câu 15, D câu 16.

### Individual review và communication and analysis khác nhau thế nào (FL-3.2.2)

Theo syllabus CTFL v4.0.1 mục 3.2.2, đây là hai hoạt động liền nhau ở giữa quy trình review, hay bị tráo vì cùng nói về anomaly:
- **Individual review** nói về việc **từng reviewer tự tìm** anomaly, đề xuất, câu hỏi.
- **Communication and analysis** nói về việc **cả nhóm phân tích, thảo luận** từng anomaly và ra quyết định.

| | **Individual review** | **Communication and analysis** |
|---|---|---|
| Ý chính | Mỗi reviewer đánh giá chất lượng work product, ghi lại mọi anomaly, đề xuất, câu hỏi | Phân tích và thảo luận mọi anomaly; quyết định trạng thái, người phụ trách, hành động cần làm cho từng anomaly |
| Vấn đề nằm ở | Phát hiện | Đánh giá: anomaly chưa chắc là defect |
| Cách xử lý / dùng khi nào theo syllabus | Áp dụng một hoặc nhiều review technique, vd checklist-based reviewing, scenario-based reviewing | Thường diễn ra trong review meeting; nhóm cũng quyết định mức chất lượng của work product và hành động tiếp theo |
| Ngoại lệ / lưu ý syllabus nêu | Review càng formal thì càng nhiều task trong mỗi hoạt động | Có thể cần một follow-up review để hoàn tất các hành động |
| Nguồn gốc / ví dụ syllabus dẫn | Quy trình chung theo ISO/IEC 20246 | Như cột trái |

Vị trí trong chuỗi: planning (phạm vi, mục đích, đặc tính chất lượng, exit criteria, effort, thời gian) → review initiation (mọi người có quyền truy cập work product, hiểu vai trò) → **individual review** → **communication and analysis** → fixing and reporting (defect report cho từng defect, đạt exit criteria thì chấp nhận work product, báo cáo kết quả).

**Ví dụ để phân biệt:**
- Ba reviewer, mỗi người tự đọc đặc tả màn hình đăng ký thẻ thư viện theo checklist và ghi 15 mục nghi vấn → đó là **individual review**.
- Cả nhóm họp, xác định 9 mục là defect, 4 mục là câu hỏi đã có lời đáp, 2 mục giao BA làm rõ → đó là **communication and analysis**.
- Author sửa 9 defect, mở defect report để theo dõi, work product đạt exit criteria → đó là **fixing and reporting** (bước sau).

**Mẹo nhận ra trong đề thi:**
- Đề nói "each reviewer", "identify anomalies", "checklist", "suggestions and questions" → **individual review**.
- Đề nói "anomalies are discussed", "status, ownership, actions", "review meeting decides" → **communication and analysis**.
- **Bẫy:** đề mẫu B câu 17: chọn đặc tính chất lượng và exit criteria thuộc **planning**, không phải bước cuối; cho mọi người quyền truy cập work product thuộc **review initiation**.
- **Bẫy:** đề mẫu D câu 17 viết mô tả bằng từ đồng nghĩa ("deliberated upon", "determinations are reached") thay cho tên hoạt động; dịch từng mô tả về 5 hoạt động rồi mới xếp thứ tự.

Nguồn: Syllabus CTFL v4.0.1, mục 3.2.2; đề mẫu B câu 17, D câu 17.

### Moderator và review leader khác nhau thế nào (FL-3.2.3)

Theo syllabus CTFL v4.0.1 mục 3.2.3, hai vai trò đều "lo cho buổi review" nhưng trả lời hai câu hỏi khác nhau:
- **Moderator (facilitator)** nói về việc **buổi họp review diễn ra hiệu quả**.
- **Review leader** nói về **trách nhiệm chung cho cả cuộc review**: ai tham gia, khi nào, ở đâu.

| | **Moderator (facilitator)** | **Review leader** |
|---|---|---|
| Ý chính | Bảo đảm review meeting chạy hiệu quả | Chịu trách nhiệm tổng thể cho review |
| Vấn đề nằm ở | Bên trong buổi họp: hòa giải, quản lý thời gian, môi trường an toàn để mọi người nói thoải mái | Tổ chức: quyết định ai tham gia, tổ chức khi nào và ở đâu |
| Cách xử lý / dùng khi nào theo syllabus | Dẫn technical review (3.2.4) | Trong inspection, author không được làm review leader (3.2.4) |
| Ngoại lệ / lưu ý syllabus nêu | Syllabus không nêu ngoại lệ | Khác **manager**: manager quyết định review cái gì và cấp nguồn lực (người, thời gian) |
| Nguồn gốc / ví dụ syllabus dẫn | Các vai trò chi tiết hơn có trong ISO/IEC 20246 | Như cột trái |

**Ví dụ để phân biệt:**
- Trong buổi họp, hai developer tranh cãi, một người nhắc giữ đúng 60 phút và mời người ít nói phát biểu → đó là **moderator**.
- Người chọn 4 reviewer, đặt phòng họp thứ Năm và gửi lịch → đó là **review leader**.
- Trưởng phòng quyết định đặc tả module thanh toán phải được review và cho mỗi reviewer 4 giờ → đó là **manager**.
- Người ghi lại quyết định và anomaly mới phát hiện trong buổi họp → đó là **scribe**.

**Mẹo nhận ra trong đề thi:**
- Đề nói "effective running of meetings", "mediation", "time management", "safe environment", "speak freely" → **moderator**.
- Đề nói "overall responsibility", "decides who will be involved", "when and where" → **review leader**.
- **Bẫy:** đề mẫu D câu 18 đưa vai trò "chairperson" nghe rất hợp với việc điều hành họp, nhưng syllabus không có vai trò này; đáp án là moderator.
- **Bẫy:** đề mẫu B câu 18 dùng tên "facilitator" thay cho moderator và ghép 4 vai trò với 4 trách nhiệm; "tổ chức khi nào, ở đâu" là review leader, "quyết định review cái gì, cấp người và thời gian" là manager.

Nguồn: Syllabus CTFL v4.0.1, mục 3.2.3, 3.2.4; đề mẫu B câu 18, D câu 18.

### Walkthrough, technical review và inspection khác nhau thế nào (FL-3.2.4)

Theo syllabus CTFL v4.0.1 mục 3.2.4, ba loại review formal hơn informal review và mỗi loại có một thuộc tính riêng dùng để nhận ra:
- **Walkthrough** nói về review **do author dẫn**, phục vụ nhiều mục tiêu, kể cả đào tạo reviewer.
- **Technical review** nói về review **do moderator dẫn**, reviewer có chuyên môn kỹ thuật, nhắm tới đồng thuận và quyết định về vấn đề kỹ thuật.
- **Inspection** nói về review **formal nhất**, theo đủ quy trình, nhắm tới tìm tối đa anomaly.

| | **Walkthrough** | **Technical review** | **Inspection** |
|---|---|---|---|
| Ý chính | Do author dẫn; nhiều mục tiêu: đánh giá chất lượng, tạo niềm tin, đào tạo reviewer, đồng thuận, ý tưởng mới, giúp author tiến bộ, phát hiện anomaly | Reviewer có chuyên môn kỹ thuật, moderator dẫn; mục tiêu: đồng thuận và ra quyết định về vấn đề kỹ thuật, cùng các mục tiêu khác | Theo đầy đủ quy trình review chung; mục tiêu chính: tìm số anomaly tối đa |
| Vấn đề nằm ở | Truyền đạt, hiểu chung về work product | Vấn đề kỹ thuật cần quyết định | Tìm hết anomaly và cải tiến quy trình |
| Cách xử lý / dùng khi nào theo syllabus | Individual review trước buổi walkthrough có thể có, không bắt buộc | Khi cần quyết định kỹ thuật có đồng thuận | Thu metrics để cải tiến SDLC, kể cả quy trình inspection |
| Ngoại lệ / lưu ý syllabus nêu | Mục tiêu "đào tạo reviewer" chỉ walkthrough có | Syllabus không nêu ngoại lệ | Author không được làm review leader hay scribe |
| Nguồn gốc / ví dụ syllabus dẫn | Mức formal chọn theo SDLC, độ trưởng thành quy trình, mức trọng yếu và độ phức tạp work product, yêu cầu pháp lý, nhu cầu audit trail | Cùng một work product có thể review bằng nhiều loại, vd informal trước rồi formal sau | Informal review (để so): không theo quy trình định nghĩa, không cần output tài liệu chính thức |

**Ví dụ để phân biệt:**
- BA dẫn cả nhóm đi qua user story mới, giải thích cho tester mới vào dự án → đó là **walkthrough**.
- Kiến trúc sư và hai senior dev họp, có moderator, để chốt chọn cơ chế cache cho API → đó là **technical review**.
- Đặc tả hệ thống điều khiển thiết bị y tế được review theo quy trình đầy đủ, có thu số anomaly mỗi trang, author không làm review leader hay scribe → đó là **inspection**.

**Mẹo nhận ra trong đề thi:**
- Đề nói "led by the author", "educating reviewers" → **walkthrough**.
- Đề nói "technically qualified reviewers", "led by a moderator", "consensus on a technical problem" → **technical review**.
- Đề nói "most formal", "maximum number of anomalies", "metrics", "author cannot be scribe / review leader" → **inspection**.
- Đề nói "no defined process", "no formal documented output" → **informal review**.
- **Bẫy:** đề mẫu A câu 17 liệt kê 5 thuộc tính; theo giải thích đề, chuẩn bị cá nhân và review report có thể có ở mọi loại nên không giúp phân biệt; "author dẫn buổi họp" và "mục đích đánh giá chất lượng" chỉ ra walkthrough.
- **Bẫy:** đề mẫu C câu 17 có hai mô tả cùng chứa "đồng thuận, ý tưởng mới"; mô tả có thêm "đào tạo reviewer" là walkthrough, còn lại là technical review; mô tả có "thu metrics" là inspection, "không có output chính thức" là informal review.

Nguồn: Syllabus CTFL v4.0.1, mục 3.2.4; đề mẫu A câu 17, C câu 17.

### Lợi ích và risk của test automation khác nhau thế nào (FL-6.2.1)

Theo syllabus CTFL v4.0.1 mục 6.2, mua tool không bảo đảm thành công: mỗi tool mới cần effort để đưa vào, bảo trì, đào tạo, và có risk cần phân tích, giảm thiểu. Hai danh sách trả lời hai câu hỏi khác nhau:
- **Lợi ích** nói về **cái được** khi automation chạy đúng.
- **Risk** nói về **cái có thể hỏng** khi chọn, đưa vào, dùng tool.

| | **Lợi ích** | **Risk** |
|---|---|---|
| Ý chính | Tiết kiệm thời gian, nhất quán, khách quan, nhanh hơn | Kỳ vọng và ước lượng sai, dùng sai chỗ, phụ thuộc bên ngoài |
| Vấn đề nằm ở | Việc lặp lại, việc người dễ sai hoặc khó tính | Con người kỳ vọng, nhà cung cấp, tính tương thích, quy định |
| Cách xử lý / dùng khi nào theo syllabus | Bớt việc thủ công lặp lại (chạy regression, nhập lại test data, so expected và actual, kiểm coding standard) · tránh lỗi người nhờ nhất quán, lặp lại được · đánh giá khách quan hơn (vd coverage), cho số đo quá phức tạp với người · dễ có thông tin cho quản lý, báo cáo · chạy nhanh hơn, phát hiện defect sớm, phản hồi nhanh, ra thị trường nhanh · tester có thêm thời gian thiết kế test mới, sâu hơn | Kỳ vọng phi thực tế về tool · ước lượng sai thời gian, chi phí, effort đưa tool vào, bảo trì test script, đổi quy trình thủ công · dùng tool khi test thủ công hợp hơn · dựa vào tool quá mức, bỏ tư duy phản biện · phụ thuộc vendor (phá sản, ngừng tool, bán tool, hỗ trợ kém) · open-source bị bỏ rơi hoặc phải cập nhật liên tục · tool không tương thích nền tảng phát triển · tool không đạt yêu cầu quy định, tiêu chuẩn an toàn |
| Ngoại lệ / lưu ý syllabus nêu | Lợi ích chỉ đến khi bỏ effort để đạt được lợi ích thật và lâu dài | Risk cần được phân tích và giảm thiểu |
| Nguồn gốc / ví dụ syllabus dẫn | Thông tin như thống kê, biểu đồ về tiến độ, tỉ lệ failure, thời gian chạy | Syllabus không nêu ví dụ cụ thể ngoài danh sách |

**Ví dụ để phân biệt:**
- Bộ 800 regression test của app bảo hiểm chạy mỗi đêm thay cho 3 người chạy tay → đó là **lợi ích** (bớt việc lặp lại, phản hồi nhanh).
- Tool đo branch coverage mà người khó tự tính → đó là **lợi ích** (số đo quá phức tạp với người).
- Quản lý tin rằng tool sẽ tự tìm hết defect nên cắt hết test thủ công → đó là **risk** (kỳ vọng phi thực tế, dựa vào tool quá mức).
- Không có ai được giao sửa script khi giao diện đổi → đó là **risk** (ước lượng sai effort bảo trì).

**Mẹo nhận ra trong đề thi:**
- Đề nói "repetitive", "consistency", "repeatability", "objective assessment", "measures too complicated for humans", "faster feedback" → **lợi ích**.
- Đề nói "unrealistic expectations", "underestimate maintenance", "rely too much", "vendor", "abandoned", "not compatible", "not compliant" → **risk**.
- **Bẫy:** đề mẫu C câu 40: "tăng coverage nhờ đánh giá khách quan hơn" là sai vì tool chỉ **đánh giá** coverage khách quan hơn, không tự làm coverage tăng; đáp án là tránh lỗi người nhờ nhất quán, lặp lại được.
- **Bẫy:** đề mẫu B câu 40: "chia trách nhiệm test với vendor" và "không cần tư duy phản biện khi phân tích kết quả" đều sai; cái thứ hai thực chất là một risk.
- **Bẫy:** đề mẫu A câu 40 và D câu 40 đặt lợi ích vào câu hỏi về risk: "giảm thời gian cho test thủ công", "số đo quá phức tạp với người", "giảm mạnh thời gian chạy" là lợi ích; risk là không bố trí đủ effort bảo trì testware (A) và tool không tương thích nền tảng phát triển (D).

Nguồn: Syllabus CTFL v4.0.1, mục 6.2; đề mẫu A câu 40, B câu 40, C câu 40, D câu 40.

### Các loại test tool hiểu thế nào (FL-6.1.1)

Theo syllabus CTFL v4.0.1 mục 6.1, test tool hỗ trợ nhiều hoạt động test; danh sách trong syllabus là ví dụ, không đóng.

| Loại tool | Hỗ trợ gì theo syllabus | Từ khóa nhận ra trong đề |
|---|---|---|
| Test management tools | Tăng hiệu suất test process nhờ quản lý SDLC, requirement, test, defect, configuration | "organize test cases, defects, configuration" |
| Static testing tools | Hỗ trợ review và static analysis | "support reviews", "static analysis" |
| Test design và test implementation tools | Hỗ trợ tạo test case, test data, test procedure | "generate test data", "data preparation" |
| Test execution và test coverage tools | Hỗ trợ chạy test tự động và đo coverage | "automated execution", "measure coverage" |
| Non-functional testing tools | Làm non-functional testing khó hoặc không thể làm thủ công | "load", "performance" |
| DevOps tools | Hỗ trợ delivery pipeline, theo dõi workflow, build tự động, CI/CD | "pipeline", "workflow tracking", "CI/CD" |
| Collaboration tools | Hỗ trợ giao tiếp | "communication" |
| Tool hỗ trợ scalability và chuẩn hóa triển khai | Vd virtual machine, containerization tool | "virtual machines", "containers" |
| Tool khác hỗ trợ testing | Vd spreadsheet cũng là test tool trong bối cảnh testing | "spreadsheet" |

**Ví dụ từng bước (dự án app đặt vé xem phim):**
- Nhóm dùng một tool để lưu test case, gắn defect và requirement → test management tool.
- Mỗi commit, pipeline tự build, chạy static analysis rồi chạy component test → DevOps tool (pipeline), static testing tool (static analysis), test execution tool (chạy test).
- Trước đợt bán vé phim bom tấn, giả lập 20.000 người mua cùng lúc → non-functional testing tool.
- Dựng môi trường test giống nhau cho cả đội bằng container → tool hỗ trợ scalability và chuẩn hóa triển khai.
- Sinh 5.000 tài khoản khách hàng giả để test → test design và test implementation tool.

**Mẹo nhận ra trong đề thi:**
- Ghép theo động từ trong mô tả: "manage / organize" → management; "review / analyze code" → static testing; "generate / prepare data" → design và implementation; "execute / measure coverage" → execution và coverage; "communicate" → collaboration; "pipeline / workflow" → DevOps; "VM / container" → scalability và chuẩn hóa triển khai.
- **Bẫy:** đề mẫu A câu 39: data preparation tool thuộc test design và test implementation, không phải test analysis.
- **Bẫy:** đề mẫu B câu 39: "theo dõi workflow" là DevOps tool, không phải collaboration; "virtual machine" thuộc nhóm scalability và chuẩn hóa triển khai; "hỗ trợ review" là static testing tool.
- **Bẫy:** đề mẫu C câu 39 có lựa chọn "defect management tools" nghe rất đúng nhưng không phải nhóm syllabus nêu; quản lý test case, defect và configuration là test management tools.
- **Bẫy:** đề mẫu D câu 39 hỏi nhóm nào hỗ trợ **chạy** test; theo giải thích đề, DevOps tool (CI/CD có chạy test) và non-functional testing tool; collaboration, management, test design và implementation tool không chạy test.

Nguồn: Syllabus CTFL v4.0.1, mục 6.1; đề mẫu A câu 39, B câu 39, C câu 39, D câu 39.

## Kiểm tra cuối buổi

10 câu (K1 5 · K2 5), bấm 12 phút.

**Câu 1** · K1 · FL-3.1.1

The following items exist in the project of a real estate listings platform.<br>
*Các mục sau tồn tại trong dự án của một nền tảng đăng tin bất động sản.*

Which TWO of them are work products that can be examined by static testing?<br>
*HAI mục nào trong số đó là work product có thể được static testing xem xét?*

a) The contract with an external photo agency<br>
*Hợp đồng với một hãng ảnh bên ngoài*

b) A third-party library delivered only as executable code, whose licence forbids any analysis<br>
*Một thư viện của bên thứ ba chỉ được giao dưới dạng code thực thi, mà license cấm mọi hình thức phân tích*

c) The test charters for an exploratory testing session<br>
*Các test charter cho một phiên exploratory testing*

d) The response time of the search page under peak load<br>
*Thời gian phản hồi của trang tìm kiếm khi tải cao điểm*

e) The memory consumption of the running application<br>
*Mức tiêu thụ bộ nhớ của ứng dụng đang chạy*

Select TWO options.<br>
*Chọn HAI đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a, c** · K1 · FL-3.1.1

a) and c) are correct: syllabus 3.1.1 lists contracts and test charters among the work products that can be statically tested; anything that can be read and understood can be reviewed.<br>
*a) và c) đúng: syllabus 3.1.1 liệt kê hợp đồng và test charter trong các work product static test được; thứ gì đọc và hiểu được đều review được.*

b) is wrong: syllabus 3.1.1 excludes work products that are hard for people to interpret and should not be analysed by tools, for example third-party executable code for legal reasons.<br>
*b) sai: syllabus 3.1.1 loại trừ thứ khó hiểu với con người và không nên phân tích bằng tool, vd mã thực thi của bên thứ ba vì lý do pháp lý.*

d) is wrong: response time under peak load is a characteristic that depends on executing the code and is measured by dynamic testing (3.1.3); it is not a work product.<br>
*d) sai: thời gian phản hồi khi tải cao là đặc tính phụ thuộc việc chạy code, đo bằng dynamic testing (3.1.3); nó không phải work product.*

e) is wrong: for the same reason as d), memory consumption is visible only when running.<br>
*e) sai: cùng lý do với d), mức dùng bộ nhớ chỉ thấy khi chạy.*

Nguồn: CTFL v4.0.1, mục 3.1.1
</details>

**Câu 2** · K2 · FL-3.1.2

Why does the syllabus recommend involving a wide variety of stakeholders in static testing?<br>
*Vì sao syllabus khuyến nghị đưa nhiều loại stakeholder khác nhau tham gia static testing?*

a) Because a larger number of reviewers guarantees that all defects are found<br>
*Vì số reviewer càng nhiều càng bảo đảm tìm ra mọi defect*

b) Because the stakeholders can then execute the code themselves<br>
*Vì khi đó các stakeholder có thể tự chạy code*

c) Because static testing with many stakeholders can replace acceptance testing<br>
*Vì static testing với nhiều stakeholder có thể thay thế acceptance testing*

d) Because static testing early in the SDLC creates a shared understanding and improves communication among the stakeholders<br>
*Vì static testing sớm trong SDLC tạo ra hiểu biết chung (shared understanding) và cải thiện giao tiếp giữa các stakeholder*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-3.1.2

d) is correct: syllabus 3.1.2 says static testing done early creates a shared understanding among stakeholders and improves communication, which is why a wide variety of stakeholders should be involved.<br>
*d) đúng: syllabus 3.1.2 nói static testing làm sớm tạo hiểu biết chung giữa các stakeholder và cải thiện giao tiếp, vì vậy nên mời nhiều loại stakeholder.*

a) is wrong: no test activity guarantees finding all defects (principle 1).<br>
*a) sai: không có hoạt động test nào bảo đảm tìm hết defect (nguyên tắc 1).*

b) is wrong: static testing does not execute code.<br>
*b) sai: static testing không chạy code.*

c) is wrong: static testing and dynamic testing complement each other; static testing does not replace acceptance testing.<br>
*c) sai: static testing và dynamic testing bổ sung cho nhau, không thay thế acceptance testing.*

Nguồn: CTFL v4.0.1, mục 3.1.2
</details>

**Câu 3** · K2 · FL-3.1.3

In a dental clinic app, an error-handling branch is executed only when the insurer's server returns a very rare error code that is hard to provoke in a test environment.<br>
*Trong một app phòng khám nha khoa, một nhánh xử lý lỗi chỉ được thực thi khi server của hãng bảo hiểm trả về một mã lỗi rất hiếm, khó gây ra trong môi trường test.*

Which of the following statements is MOST correct?<br>
*Phát biểu nào sau đây ĐÚNG NHẤT?*

a) Only dynamic testing can find defects in error-handling code<br>
*Chỉ dynamic testing mới tìm được defect trong code xử lý lỗi*

b) Static testing may detect a defect in this branch more easily than dynamic testing<br>
*Static testing có thể phát hiện defect trong nhánh này dễ hơn dynamic testing*

c) Static testing will cause a failure in this branch, which is then analyzed to find the defect<br>
*Static testing sẽ gây ra failure trong nhánh này, sau đó failure được phân tích để tìm defect*

d) Neither static testing nor dynamic testing can find defects in this branch<br>
*Cả static testing lẫn dynamic testing đều không tìm được defect trong nhánh này*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-3.1.3

b) is correct: syllabus 3.1.3 says static testing may detect more easily the defects that lie on code paths that are rarely executed or hard to reach with dynamic testing.<br>
*b) đúng: syllabus 3.1.3 nói static testing có thể dễ phát hiện hơn những defect nằm trên đường code hiếm khi chạy hoặc khó chạm tới bằng dynamic testing.*

a) is wrong: code reviews and static analysis can find defects in error-handling code.<br>
*a) sai: code review và static analysis tìm được defect trong code xử lý lỗi.*

c) is wrong: static testing does not execute code, so it does not cause failures; it finds the defects directly.<br>
*c) sai: static testing không chạy code nên không gây failure; nó tìm thẳng defect.*

d) is wrong: both can find them; static testing more easily in this case.<br>
*d) sai: cả hai đều có thể tìm, static dễ hơn trong trường hợp này.*

Nguồn: CTFL v4.0.1, mục 3.1.3
</details>

**Câu 4** · K1 · FL-3.2.1

The product owner of a crop irrigation app asks a group of farmers for feedback on every increment.<br>
*Product owner của một app tưới tiêu cây trồng xin phản hồi từ một nhóm nông dân cho mỗi increment.*

Which benefit for the development team does the syllabus associate with this practice?<br>
*Syllabus gắn lợi ích nào cho nhóm phát triển với cách làm này?*

a) The team no longer needs to document the requirements<br>
*Nhóm không còn cần ghi lại requirement*

b) The productivity of the farmers can be measured<br>
*Có thể đo năng suất của các nông dân*

c) The team can concentrate on the features that are most valuable to the stakeholders<br>
*Nhóm có thể tập trung vào những tính năng có giá trị nhất đối với các stakeholder*

d) The requirements can be frozen at the start of the project<br>
*Requirement có thể được đóng băng từ đầu dự án*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K1 · FL-3.2.1

c) is correct: syllabus 3.2.1 says frequent feedback helps the team focus on the features that deliver the most value to stakeholders and have the most positive impact on the identified risks.<br>
*c) đúng: syllabus 3.2.1 nói phản hồi thường xuyên giúp đội tập trung vào tính năng mang lại nhiều giá trị nhất cho stakeholder và tác động tốt nhất tới các risk đã xác định.*

a) is wrong: the syllabus does not say feedback replaces documenting requirements.<br>
*a) sai: syllabus không nói phản hồi thay cho việc ghi requirement.*

b) is wrong: feedback is for understanding needs correctly, not for measuring anyone's productivity.<br>
*b) sai: phản hồi nhằm hiểu đúng nhu cầu, không để đo năng suất của ai.*

d) is wrong: feedback helps changes to requirements be understood and implemented early; it does not freeze the requirements.<br>
*d) sai: phản hồi giúp thay đổi requirement được hiểu và làm sớm, không phải đóng băng requirement.*

Nguồn: CTFL v4.0.1, mục 3.2.1
</details>

**Câu 5** · K2 · FL-3.2.2

The 400-page specification of an air traffic information display is too large to be reviewed in one go.<br>
*Bản đặc tả 400 trang của một màn hình hiển thị thông tin không lưu quá lớn để review một lần.*

What does the syllabus suggest?<br>
*Syllabus gợi ý làm gì?*

a) Invoke the review process several times to cover the entire work product<br>
*Chạy quy trình review nhiều lần để bao phủ toàn bộ work product*

b) Skip the individual review and discuss the whole document in one long meeting<br>
*Bỏ individual review và thảo luận toàn bộ tài liệu trong một buổi họp dài*

c) Review only the first chapter and assume that the other chapters have a similar quality<br>
*Chỉ review chương đầu tiên và giả định các chương khác có chất lượng tương tự*

d) Replace the review by a walkthrough led by the author<br>
*Thay review bằng một walkthrough do author dẫn dắt*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-3.2.2

a) is correct: syllabus 3.2.2 says many work products are too large for one review, and the review process may be invoked several times to cover the entire work product. The success factor "review small chunks" (3.2.5) points the same way.<br>
*a) đúng: syllabus 3.2.2 nói nhiều work product quá lớn cho một lần review, và quy trình review có thể chạy nhiều lần để phủ toàn bộ work product. Yếu tố thành công "review từng phần nhỏ" (3.2.5) cũng cùng hướng.*

b) is wrong: skipping individual review and holding one long meeting makes reviewers lose concentration, contrary to 3.2.5.<br>
*b) sai: bỏ individual review và họp một buổi dài làm reviewer mất tập trung, trái 3.2.5.*

c) is wrong: there is no basis for inferring the quality of the other chapters.<br>
*c) sai: không có cơ sở để suy chất lượng các chương còn lại.*

d) is wrong: changing the review type does not solve the size of the document.<br>
*d) sai: đổi loại review không giải quyết vấn đề kích thước tài liệu.*

Nguồn: CTFL v4.0.1, mục 3.2.2
</details>

**Câu 6** · K1 · FL-3.2.3

In the review of an elevator control specification, who creates the work product and fixes it after the review?<br>
*Trong buổi review bản đặc tả điều khiển thang máy, ai tạo ra work product và sửa nó sau buổi review?*

a) The scribe<br>
*The scribe*

b) The moderator<br>
*The moderator*

c) The review leader<br>
*The review leader*

d) The author<br>
*The author*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K1 · FL-3.2.3

d) is correct: syllabus 3.2.3: the author creates and fixes the work product under review.<br>
*d) đúng: syllabus 3.2.3: author tạo và sửa work product được review.*

a) is wrong: the scribe collates anomalies and records review information.<br>
*a) sai: scribe gom anomaly và ghi thông tin review.*

b) is wrong: the moderator runs the meeting.<br>
*b) sai: moderator điều hành buổi họp.*

c) is wrong: the review leader takes overall responsibility, decides who is involved and organizes when and where.<br>
*c) sai: review leader chịu trách nhiệm chung, chọn người, tổ chức thời gian, địa điểm.*

Nguồn: CTFL v4.0.1, mục 3.2.3
</details>

**Câu 7** · K2 · FL-3.2.4

A team plans an inspection of the safety requirements of a railway level crossing controller. The author of the requirements offers to act as the scribe.<br>
*Một nhóm lên kế hoạch inspection cho các requirement an toàn của bộ điều khiển chắn đường ngang đường sắt. Author của các requirement đề nghị làm scribe.*

Which of the following statements is correct?<br>
*Phát biểu nào sau đây là đúng?*

a) This is allowed, because the scribe only records information<br>
*Được phép, vì scribe chỉ ghi lại thông tin*

b) This is not allowed, because in an inspection the author cannot act as the review leader or the scribe<br>
*Không được phép, vì trong inspection author không được làm review leader hay scribe*

c) This is allowed, if the moderator agrees<br>
*Được phép, nếu moderator đồng ý*

d) This is not allowed, because in an inspection the author must act as the review leader<br>
*Không được phép, vì trong inspection author phải làm review leader*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-3.2.4

b) is correct: syllabus 3.2.4 says that in an inspection the author cannot act as the review leader or the scribe.<br>
*b) đúng: syllabus 3.2.4 nói trong inspection, author không được làm review leader hay scribe.*

a) is wrong: the rule applies to the scribe role regardless of it only recording.<br>
*a) sai: quy tắc áp dụng cho vai trò scribe bất kể việc chỉ ghi chép.*

c) is wrong: there is no exception decided by the moderator.<br>
*c) sai: không có ngoại lệ do moderator quyết định.*

d) is wrong: it is the exact opposite of the rule; an author leading the meeting is a characteristic of a walkthrough.<br>
*d) sai: ngược hẳn quy tắc; author dẫn buổi họp là đặc điểm của walkthrough.*

Nguồn: CTFL v4.0.1, mục 3.2.4
</details>

**Câu 8** · K1 · FL-3.2.5

In a company, reviews are held only when an external auditor asks for them, and nobody sees them as a chance to learn or to improve the way of working.<br>
*Ở một công ty, review chỉ được tổ chức khi kiểm toán viên bên ngoài yêu cầu, và không ai coi đó là cơ hội học hỏi hay cải tiến cách làm việc.*

Which change would BEST address this situation?<br>
*Thay đổi nào sẽ xử lý tình huống này TỐT NHẤT?*

a) Promoting reviews as part of the organization's culture, as a way to learn and to improve processes<br>
*Thúc đẩy review thành một phần văn hóa của tổ chức, như một cách để học hỏi và cải tiến quy trình*

b) Using the number of anomalies found in each review to evaluate the performance of the authors<br>
*Dùng số anomaly tìm thấy trong mỗi buổi review để đánh giá hiệu suất của author*

c) Replacing all reviews by static analysis, so that no review meetings are needed<br>
*Thay mọi buổi review bằng static analysis, để không cần họp review nữa*

d) Asking the external auditor to act as the review leader of every review<br>
*Đề nghị kiểm toán viên bên ngoài làm review leader cho mọi buổi review*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K1 · FL-3.2.5

a) is correct: reviews held only on request and not seen as a chance to learn show that the factor "making reviews part of the organization's culture, to promote learning and process improvement" (3.2.5) is missing; fixing exactly that factor is the best response.<br>
*a) đúng: review chỉ làm khi bị yêu cầu và không ai coi là cơ hội học hỏi cho thấy thiếu yếu tố "đưa review thành văn hóa của tổ chức để thúc đẩy học hỏi và cải tiến quy trình" (3.2.5); sửa đúng yếu tố đó là cách xử lý tốt nhất.*

b) is wrong: 3.2.5 says evaluating the participants must never be an objective of a review; doing so also makes people more reluctant to review.<br>
*b) sai: 3.2.5 nói đánh giá người tham gia không bao giờ được là mục tiêu của review; làm vậy còn khiến người ta ngại review hơn.*

c) is wrong: static analysis and reviews complement each other; dropping reviews does not create a learning culture.<br>
*c) sai: static analysis và review bổ sung cho nhau; bỏ review không tạo ra văn hóa học hỏi.*

d) is wrong: the review leader is a role within the review (3.2.3); giving it to an external auditor keeps reviews as something done because it is required.<br>
*d) sai: review leader là vai trò trong review (3.2.3), giao cho auditor bên ngoài vẫn giữ review là việc làm vì bị yêu cầu.*

Nguồn: CTFL v4.0.1, mục 3.2.5
</details>

**Câu 9** · K2 · FL-6.1.1

A test team distributed over three countries uses a chat and video conferencing tool to discuss failures with the developers and the business analysts.<br>
*Một nhóm test phân tán ở ba quốc gia dùng một công cụ chat và họp video để thảo luận các failure với developer và business analyst.*

Which category of tools does this tool belong to?<br>
*Công cụ này thuộc nhóm công cụ nào?*

a) Test management tools<br>
*Công cụ quản lý test (test management tools)*

b) DevOps tools<br>
*Công cụ DevOps (DevOps tools)*

c) Collaboration tools<br>
*Công cụ cộng tác (collaboration tools)*

d) Non-functional testing tools<br>
*Công cụ kiểm thử phi chức năng (non-functional testing tools)*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-6.1.1

c) is correct: syllabus 6.1 names collaboration tools as tools that facilitate communication.<br>
*c) đúng: syllabus 6.1 nêu collaboration tools là tool giúp giao tiếp.*

a) is wrong: test management tools manage the SDLC, requirements, tests, defects and configuration.<br>
*a) sai: test management tool quản lý SDLC, requirement, test, defect, configuration.*

b) is wrong: DevOps tools support the delivery pipeline, workflow tracking, automated builds and CI/CD.<br>
*b) sai: DevOps tool hỗ trợ delivery pipeline, theo dõi workflow, build tự động, CI/CD.*

d) is wrong: non-functional testing tools allow non-functional testing that is difficult or impossible to do manually.<br>
*d) sai: non-functional testing tool giúp làm test non-functional khó hoặc không thể làm thủ công.*

Nguồn: CTFL v4.0.1, mục 6.1
</details>

**Câu 10** · K1 · FL-6.2.1

A team spends three weeks automating the checks of a prototype screen of a medical laboratory analyzer. The prototype will be discarded after the next demo, and whether the screen is easy to read can only be judged by people.<br>
*Một nhóm mất ba tuần tự động hóa việc kiểm tra một màn hình nguyên mẫu (prototype) của máy phân tích xét nghiệm y tế. Nguyên mẫu sẽ bị bỏ sau buổi demo tới, và màn hình có dễ đọc hay không thì chỉ con người mới đánh giá được.*

Which risk of test automation does this illustrate?<br>
*Tình huống này minh họa rủi ro nào của test automation?*

a) Dependency on the tool vendor<br>
*Phụ thuộc vào nhà cung cấp công cụ (tool vendor)*

b) Using a tool that is not compatible with the development platform<br>
*Dùng một công cụ không tương thích với nền tảng phát triển*

c) Using open-source software that may be abandoned<br>
*Dùng phần mềm open-source có thể bị bỏ rơi*

d) Automating tests in a situation where manual testing would be more appropriate<br>
*Tự động hóa test trong tình huống mà test thủ công phù hợp hơn*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K1 · FL-6.2.1

d) is correct: syllabus 6.2 lists the risk "using a test tool when manual testing is more appropriate"; the prototype screen will be discarded, is checked only once and needs people to judge readability, so three weeks of automation are not worth it.<br>
*d) đúng: syllabus 6.2 liệt kê risk "dùng test tool khi test thủ công hợp hơn"; màn hình nguyên mẫu sắp bỏ đi, chỉ kiểm một lần và cần con người đánh giá độ dễ đọc, nên ba tuần automate là không đáng.*

a) is wrong: vendor dependency is when the vendor goes out of business, retires or sells the tool, or gives poor support; the scenario says nothing of that.<br>
*a) sai: phụ thuộc vendor là khi vendor phá sản, ngừng tool, bán tool hoặc hỗ trợ kém; tình huống không nói vậy.*

b) is wrong: the scenario does not say the tool cannot run on the development platform.<br>
*b) sai: tình huống không nói tool không chạy được trên nền tảng phát triển.*

c) is wrong: the scenario does not say the tool is open-source.<br>
*c) sai: tình huống không nói tool là open-source.*

Nguồn: CTFL v4.0.1, mục 6.2
</details>

<details><summary>Bảng đáp án / Answer key</summary>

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
