# Đáp án đề thi thử CTFL số 03

Bảng đáp án, bảng chấm theo chương và lời giải từng câu của [đề 03](de-03.md), giải thích dẫn mục syllabus CTFL v4.0.1.

- **Cách chấm**: mỗi câu 1 điểm; câu chọn hai (8, 31) phải đúng cả hai lựa chọn
- **Điểm đỗ**: 26/40; mục tiêu trước khi đăng ký thi là ≥ 32/40
- **Chương dưới 70 %**: đưa vào buổi ôn tiếp theo, ghi câu sai vào [sổ tay lỗi sai](../so-tay-loi-sai.md)
- **Ghi điểm**: bảng "Thi thử" trong [tiến độ](../tien-do.md)

## Bảng đáp án

| Câu | Đáp án | LO | K |
|---|---|---|---|
| 1 | b | FL-1.1.1 | K1 |
| 2 | c | FL-1.2.2 | K1 |
| 3 | a | FL-1.2.3 | K2 |
| 4 | d | FL-1.3.1 | K2 |
| 5 | b | FL-1.4.1 | K2 |
| 6 | c | FL-1.4.4 | K2 |
| 7 | a | FL-1.4.5 | K2 |
| 8 | a, c | FL-1.5.3 | K2 |
| 9 | d | FL-2.1.2 | K1 |
| 10 | c | FL-2.1.3 | K1 |
| 11 | a | FL-2.1.5 | K2 |
| 12 | d | FL-2.2.1 | K2 |
| 13 | b | FL-2.2.3 | K2 |
| 14 | c | FL-2.3.1 | K2 |
| 15 | a | FL-3.1.1 | K1 |
| 16 | c | FL-3.2.3 | K1 |
| 17 | d | FL-3.1.3 | K2 |
| 18 | c | FL-3.2.4 | K2 |
| 19 | a | FL-4.1.1 | K2 |
| 20 | d | FL-4.2.1 | K3 |
| 21 | b | FL-4.2.2 | K3 |
| 22 | c | FL-4.2.3 | K3 |
| 23 | b | FL-4.2.4 | K3 |
| 24 | d | FL-4.3.2 | K2 |
| 25 | b | FL-4.3.1 | K2 |
| 26 | a | FL-4.4.2 | K2 |
| 27 | c | FL-4.4.3 | K2 |
| 28 | d | FL-4.5.2 | K2 |
| 29 | a | FL-4.5.3 | K3 |
| 30 | d | FL-5.3.1 | K1 |
| 31 | b, d | FL-5.1.3 | K2 |
| 32 | b | FL-5.1.4 | K3 |
| 33 | a | FL-5.1.5 | K3 |
| 34 | c | FL-5.2.2 | K2 |
| 35 | d | FL-5.2.4 | K2 |
| 36 | a | FL-5.3.2 | K2 |
| 37 | b | FL-5.4.1 | K2 |
| 38 | d | FL-5.5.1 | K3 |
| 39 | b | FL-6.1.1 | K2 |
| 40 | a | FL-6.2.1 | K1 |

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

- **Đúng (b)**: giảm mức rủi ro chất lượng phần mềm không đạt là một mục tiêu test điển hình (mục 1.1.1).
- **a sai**: tìm nguyên nhân và gỡ lỗi khỏi code là debugging, không phải testing (mục 1.1.2).
- **c sai**: test không chứng minh được không còn defect (nguyên tắc 1, mục 1.3).
- **d sai**: gán priority cho defect là việc quản lý defect, không phải mục tiêu test.
- **Mẹo**: lựa chọn nào có chữ "fix / remove / no defects" gần như luôn sai ở câu mục tiêu test.

**Câu 2: c**

- **Đúng (c)**: testing là một dạng quality control (hướng sản phẩm, khắc phục); QA hướng quy trình, phòng ngừa, tập trung triển khai và cải tiến quy trình (mục 1.2.2).
- **a sai**: đảo ngược hai khái niệm, đây là bẫy kinh điển.
- **b sai**: syllabus nói rõ testing và QA không giống nhau.
- **d sai**: kết quả test được dùng cho cả hai: testing dùng để sửa defect, QA dùng làm phản hồi về chất lượng quy trình.

**Câu 3: a** (cùng dạng với đề mẫu D câu 2)

- **Đúng (a)**: thiếu kiến thức miền là hoàn cảnh dẫn tới error của product owner, tức root cause; error đó tạo ra defect trong requirement (mục 1.2.3).
- **b sai**: phòng lạnh là failure (hành vi quan sát được khi chạy), không phải defect.
- **c sai**: developer làm đúng requirement, không có error ở bước này; defect đã nằm sẵn trong requirement.
- **d sai**: requirement sai là defect trong work product; failure chỉ xảy ra khi hệ thống chạy.
- **Mẹo**: chuỗi root cause → error (con người) → defect (trong work product) → failure (khi chạy). Gán từng chi tiết của tình huống vào đúng ô.

**Câu 4: d**

- **Đúng (d)**: phần lớn failure tập trung ở một module, dồn effort vào đó là áp dụng "defects cluster together" (mục 1.3.1, nguyên tắc 4).
- **a sai**: "tests wear out" nói về việc lặp lại cùng bộ test thì ít tìm được defect mới, cần đổi test.
- **b sai**: "context dependent" nói về cách test khác nhau theo bối cảnh dự án, không về phân bố defect.
- **c sai**: absence-of-defects fallacy nói hệ thống ít defect vẫn có thể không đáp ứng nhu cầu người dùng.

**Câu 5: b** (cùng dạng với đề mẫu D câu 4)

- **Đúng (b)**: 1B, 2C, 3A, 4D (mục 1.4.1).
- **1 → B**: định nghĩa test data requirements thuộc test design (design trả lời "how to test").
- **2 → C**: dựng và kiểm tra môi trường test thuộc test implementation.
- **3 → A**: đánh giá test basis để tìm defect và đánh giá testability thuộc test analysis.
- **4 → D**: tắt môi trường test về trạng thái đã thỏa thuận thuộc test completion.
- **Bẫy**: "test data requirements" (design) khác "test data" (implementation).

**Câu 6: c**

- **Đúng (c)**: traceability giúp xác định tác động của thay đổi, tức là test nào cần sửa và chạy lại (mục 1.4.4).
- **a sai**: traceability không bảo đảm test pass.
- **b sai**: đánh giá năng suất cá nhân không phải lợi ích của traceability.
- **d sai**: traceability không thay thế debugging.

**Câu 7: a**

- **Đúng (a)**: testing role tập trung vào test analysis, design, implementation, execution (mục 1.4.5).
- **b, c, d sai**: điều phối kế hoạch, viết test completion report, test control đều thuộc test management role (planning, monitoring & control, completion).

**Câu 8: a, c**

- **Đúng (a)**: lợi ích chính của độc lập là tester nhận ra loại failure khác nhờ khác nền tảng, góc nhìn và bias (mục 1.5.3).
- **Đúng (c)**: nhược điểm: tester bị cô lập, thiếu hợp tác, giao tiếp kém, bị xem là "nút cổ chai".
- **b sai**: ngược lại, developer có thể mất ý thức trách nhiệm về chất lượng.
- **d sai**: độc lập không trực tiếp làm giảm số defect developer tạo ra.
- **e sai**: tester độc lập vẫn cần kiến thức miền (mục 1.5.1); độc lập không thay thế sự am hiểu.

## Lời giải chương 2

**Câu 9: d**

- **Đúng (d)**: test analysis và design cho một test level bắt đầu trong giai đoạn phát triển tương ứng; đây là thực hành tốt cho mọi SDLC, nên cả hai nhóm đều áp dụng (mục 2.1.2).
- **a sai**: dynamic testing cần có phần mềm chạy được; requirement được duyệt chưa đủ.
- **b sai**: mỗi test level có mục tiêu riêng, khác nhau.
- **c sai**: tester nên tham gia review ngay khi có bản nháp, không đợi baseline.

**Câu 10: c**

- **Đúng (c)**: BDD diễn đạt hành vi bằng ngôn ngữ tự nhiên dạng Given/When/Then, có thể chuyển tự động thành test chạy được (mục 2.1.3).
- **a sai**: TDD viết test (thường là component test) trước rồi code, không dùng Given/When/Then.
- **b sai**: ATDD lấy test từ acceptance criteria; có thể dùng Given/When/Then nhưng đặc trưng nêu trong câu là của BDD.
- **d sai**: exploratory testing không phải cách tiếp cận test-first.

**Câu 11: a**

- **Đúng (a)**: chạy static analysis trên source code trước dynamic testing (hoặc trong pipeline tự động) là ví dụ shift left trong syllabus (mục 2.1.5).
- **b sai**: test trên production sau deploy là đẩy test về phía sau (thường gọi shift right), không phải shift left.
- **c sai**: chờ UI ổn định mới viết test là làm muộn hơn.
- **d sai**: kéo dài acceptance testing là bù hậu quả, không đưa test sớm lên.

**Câu 12: d**

- **Đúng (d)**: system integration testing tập trung vào giao diện giữa hệ thống đang test với hệ thống, dịch vụ bên ngoài (mục 2.2.1); bộ xử lý thẻ của công ty khác là hệ thống ngoài.
- **a sai**: giao tiếp giữa hai component trong cùng hệ thống là component integration testing.
- **b sai**: tính phí là component testing hoặc system testing.
- **c sai**: kiểm tra theo điều khoản hợp đồng là contractual acceptance testing.

**Câu 13: b**

- **Đúng (b)**: confirmation testing chạy lại test đã fail trên bản đã sửa; regression testing kiểm tra thay đổi không làm hỏng phần khác (mục 2.2.3).
- **a sai**: đảo ngược hai khái niệm.
- **c sai**: confirmation testing luôn cần sau khi sửa defect, không phụ thuộc regression.
- **d sai**: syllabus khuyên confirmation testing do chính người chạy test ban đầu thực hiện (mục 1.1.2), không phải developer.

**Câu 14: c**

- **Đúng (c)**: ngừng sử dụng hệ thống (retirement) là trigger của maintenance testing, cần test việc lưu trữ dữ liệu và khôi phục khi cần (mục 2.3.1).
- **a sai**: phát triển mới từ đầu không phải maintenance.
- **b sai**: hệ thống chưa vận hành, đây là test trong phát triển.
- **d sai**: ước lượng effort không phải trigger.
- **Mẹo**: ba nhóm trigger: modification (sửa, nâng cấp, hot fix), upgrade / migration môi trường vận hành, retirement.

## Lời giải chương 3

**Câu 15: a**

- **Đúng (a)**: mọi work product đọc và hiểu được đều có thể static test: requirement, code, test plan, test case, backlog item, test charter, hợp đồng, model… (mục 3.1.1).
- **b sai**: không giới hạn ở ký hiệu hình thức.
- **c sai**: không cần baseline, review bản nháp càng sớm càng tốt.
- **d sai**: work product của tester (test plan, test case) cũng review được.

**Câu 16: c**

- **Đúng (c)**: scribe (recorder) thu thập anomaly và ghi thông tin review như quyết định, anomaly mới phát hiện trong buổi họp (mục 3.2.3).
- **a sai**: moderator bảo đảm buổi họp hiệu quả (điều phối, quản lý thời gian, môi trường an toàn).
- **b sai**: review leader chịu trách nhiệm chung, quyết định ai tham gia, tổ chức khi nào, ở đâu.
- **d sai**: manager quyết định review cái gì và cấp nguồn lực.

**Câu 17: d**

- **Đúng (d)**: static testing đo được đặc tính không phụ thuộc thực thi code như maintainability; dynamic testing đo đặc tính phụ thuộc thực thi như performance efficiency (mục 3.1.3).
- **a sai**: đảo ngược: static testing tìm defect trực tiếp, dynamic testing gây ra failure rồi mới phân tích tìm defect.
- **b sai**: static testing mới là cách tốt để tìm defect trên đường chạy hiếm khi được thực thi.
- **c sai**: static testing áp dụng được cả cho work product không chạy được.

**Câu 18: c**

- **Đúng (c)**: technical review do reviewer có chuyên môn kỹ thuật thực hiện, moderator dẫn dắt, mục tiêu đạt đồng thuận và ra quyết định về vấn đề kỹ thuật (mục 3.2.4).
- **a sai**: informal review không có quy trình định nghĩa, không có moderator được đào tạo.
- **b sai**: walkthrough do tác giả dẫn dắt.
- **d sai**: inspection mục tiêu chính là tìm tối đa anomaly, theo quy trình đầy đủ và thu thập metric.

## Lời giải chương 4

**Câu 19: a**

- **Đúng (a)**: kỹ thuật dựa trên kinh nghiệm có thể tìm defect mà black-box và white-box bỏ sót; hiệu quả phụ thuộc nhiều vào kỹ năng tester (mục 4.1).
- **b sai**: đó là white-box.
- **c sai**: đó là black-box.
- **d sai**: không chỉ dùng khi thiếu spec; chúng bổ trợ cho các kỹ thuật khác.

**Câu 20: d** (cùng dạng với đề mẫu D câu 20)

- **Phân vùng**: P1 0, P2 1–4, P3 5–9, P4 10–40, P5 41–99 (báo lỗi). Có 5 phân vùng (mục 4.2.1).
- **Đã có**: 7 → P3, 0 → P1. Còn thiếu P2, P4, P5.
- **Đúng (d)**: 3 → P2, 10 → P4, 41 → P5, đủ 5/5.
- **a sai**: 4 → P2, 9 → P3, 41 → P5; thiếu P4.
- **b sai**: 2 → P2, 15 → P4; thiếu P5.
- **c sai**: 1 → P2, 12 → P4, 40 → P4; thiếu P5.
- **Bẫy**: phân vùng P1 chỉ có một giá trị (0) vẫn là một phân vùng đầy đủ.
- **Mẹo**: ghi phân vùng lên trục số, đánh dấu phân vùng đã phủ, chỉ cần một giá trị bất kỳ trong mỗi phân vùng còn thiếu. Đáp án nhiễu hay dùng giá trị biên nhưng rơi nhầm phân vùng.

**Câu 21: b**

```mermaid
flowchart LR
    A["Too low: ... 15.0, 15.5"] --- B["Accepted: 16.0 ... 28.0"] --- C["Too high: 28.5, 29.0 ..."]
```

- **Giá trị biên**: max của phân vùng thấp 15.5; min và max của phân vùng hợp lệ 16.0, 28.0; min của phân vùng cao 28.5. Bước nhập 0.5 nên "hàng xóm" cách 0.5.
- **2-value BVA**: mỗi biên + hàng xóm gần nhất ở phân vùng kề, gộp lại là 15.5, 16.0, 28.0, 28.5 (mục 4.2.2).
- **Đúng (b)**: đủ 4 coverage item, ít nhất.
- **a sai**: thiếu 15.5 và 28.5, chỉ đạt 50 %.
- **c sai**: dùng bước 1.0; 15.0 và 29.0 không phải biên, thiếu 15.5 và 28.5.
- **d sai**: đạt 100 % nhưng có 6 giá trị (thêm 16.5, 27.5 của 3-value), không phải tối thiểu.

**Câu 22: c** (cùng dạng với đề mẫu D câu 22)

- **Đã phủ**: TC1 → R1 (thành viên, ngày thường); TC2 → R3 (không phải thành viên, nhóm ≥ 3). Còn thiếu R2 và R4.
- **Đúng (c)**: TC3 thành viên + cuối tuần → R2 (C3 là "–", nhóm 3 người không ảnh hưởng); TC4 không phải thành viên + đi một mình → R4 (C2 là "–").
- **a sai**: TC3 → R1 (đã có), thiếu R2.
- **b sai**: TC4 → R3 (đã có), thiếu R4.
- **d sai**: cả hai test đều rơi vào R4, thiếu R2.
- **Mẹo**: với ô "–", giá trị nào cũng được; chỉ cần đối chiếu các điều kiện có T / F.

**Câu 23: b** (cùng dạng với đề mẫu D câu 23)

- **Valid transition**: T1 Idle → Parked (CarArrives), T2 Parked → Paid (Pay), T3 Parked → Paid (PayLostTicketFee), T4 Paid → Parked (GraceExpired), T5 Paid → Idle (ExitScan). Tổng 5.
- **TC1 phủ**: T1, T2, T5. Còn thiếu T3, T4.
- **Đúng (b)**: T1, T2, T4, T3, T5, phủ thêm T3 và T4.
- **a sai**: không có GraceExpired, thiếu T4.
- **c sai**: không có PayLostTicketFee, thiếu T3.
- **d sai**: không có GraceExpired, thiếu T4.
- **Mẹo**: hai mũi tên cùng nối Parked → Paid là hai transition khác nhau vì khác event.

**Câu 24: d**

- **Đúng (d)**: 100 % branch coverage bảo đảm 100 % statement coverage, ngược lại thì không (mục 4.3.2).
- **a sai**: chiều ngược lại mới đúng; `if` không có `else` có thể đạt 100 % statement mà chưa chạy nhánh false.
- **b sai**: branch coverage = số branch đã chạy / tổng số branch.
- **c sai**: coverage không bảo đảm tìm hết defect; một số defect chỉ lộ với dữ liệu cụ thể.

**Câu 25: b**

- **Statement cần chạy**: dòng 4 (khi currentTemp < targetTemp − 0.5) và dòng 7 (khi currentTemp > targetTemp + 0.5).
- **Đúng (b)**: hai điều kiện loại trừ nhau, một test không thể chạy cả dòng 4 và dòng 7, nên cần ít nhất 2 test (ví dụ 18/21 và 24/21) (mục 4.3.1).
- **a sai**: 1 test chỉ chạy được một trong hai dòng.
- **c, d sai**: 3 hoặc 4 test là thừa; 4 là số tổ hợp T/F của hai quyết định, không phải yêu cầu của statement coverage.

**Câu 26: a**

- **Đúng (a)**: exploratory testing hữu ích khi spec ít hoặc không đầy đủ, hay khi áp lực thời gian lớn (mục 4.4.2).
- **b sai**: yêu cầu bằng chứng test case định trước phù hợp với test có kịch bản.
- **c sai**: regression tự động hằng đêm cần test có kịch bản, lặp lại được.
- **d sai**: cần lặp lại giống hệt thì exploratory không phù hợp.

**Câu 27: c**

- **Đúng (c)**: mục checklist thường viết dạng câu hỏi; checklist cần cập nhật vì developer học cách tránh lỗi cũ, checklist giảm hiệu quả theo thời gian (mục 4.4.3).
- **a sai**: không nên đưa vào các mục kiểm tra tự động được.
- **b sai**: checklist ở mức cao, kết quả biến thiên hơn: coverage có thể rộng hơn nhưng repeatability thấp hơn.
- **d sai**: không nên đưa vào các mục phù hợp hơn với entry / exit criteria.

**Câu 28: d**

- **Đúng (d)**: rule-oriented là danh sách gạch đầu dòng các quy tắc cần kiểm (hoặc bảng ánh xạ input – output) (mục 4.5.2).
- **a sai**: Given/When/Then là scenario-oriented.
- **b sai**: đây là user story, không phải acceptance criterion.
- **c sai**: đây là test case.

**Câu 29: a**

- **Đúng (a)**: đã gia hạn 1 lần (< 2), khu vực bình thường, giờ kết thúc mới = 14:00 + 60 phút = 15:00; khớp AC1, AC2, AC3 (mục 4.5.3).
- **b sai**: đã gia hạn 2 lần thì lần thứ ba phải bị từ chối theo AC1.
- **c sai**: khu vực "Event day" không cho gia hạn (AC2); "đổi trạng thái khu vực" còn vượt ra ngoài story.
- **d sai**: AC3 cộng 60 phút vào giờ kết thúc hiện tại (14:00), không phải vào thời điểm bấm gia hạn (13:20).
- **Mẹo**: với câu ATDD, kiểm từng lựa chọn với từng AC; kết quả mong đợi tính ra số thì tính lại cẩn thận.

## Lời giải chương 5

**Câu 30: d**

- **Đúng (d)**: mean time to failure là product quality metric, cùng nhóm với availability, response time (mục 5.3.1).
- **a sai**: số test đã chạy / chưa chạy là test progress metric.
- **b sai**: defect detection percentage là defect metric.
- **c sai**: effort dành cho test là project progress metric.
- **Mẹo**: product quality metric đo bản thân sản phẩm khi vận hành; các nhóm còn lại đo hoạt động test hoặc defect.

**Câu 31: b, d**

- **Đúng (b)**: đã chạy hết test theo kế hoạch và đạt mức coverage là completion / thoroughness criteria, tức exit criteria (mục 5.1.3).
- **Đúng (d)**: số defect chưa xử lý là thước đo thoroughness, thuộc exit criteria.
- **a sai**: môi trường sẵn sàng là entry criteria (nguồn lực).
- **c sai**: smoke test pass là entry criteria (chất lượng ban đầu của test object).
- **e sai**: tester được đào tạo là nguồn lực, thuộc entry criteria.

**Câu 32: b** (cùng dạng với đề mẫu D câu 31)

- **Công thức** (mục 5.1.4): E = (a + 4m + b) / 6; SD = (b − a) / 6.
- **Tính**: E = (8 + 4 × 14 + 26) / 6 = 90 / 6 = 15; SD = (26 − 8) / 6 = 3.
- **Đúng (b)**: 15 ± 3 person-days.
- **a sai**: 16 là trung bình cộng thường (8 + 14 + 26) / 3.
- **c sai**: 14 chỉ là giá trị most likely.
- **d sai**: 6 là (b − a) / 3, chia sai mẫu số.

**Câu 33: a**

- **Quy tắc** (mục 5.1.5): chạy theo priority, nhưng test priority cao phụ thuộc test priority thấp thì test bị phụ thuộc phải chạy trước.
- **Lập luận**: TC2 (priority 1) cần TC1 và TC5 chạy trước; giữa hai test này, TC1 (3) cao hơn TC5 (5) nên TC1 trước. Sau TC2 là TC3 (2) rồi TC4 (4).
- **Đúng (a)**: TC1, TC5, TC2, TC3, TC4.
- **b sai**: chạy TC2 trước khi có TC1, TC5, vi phạm phụ thuộc.
- **c sai**: đúng phụ thuộc nhưng TC5 (priority 5) đứng trước TC1 (priority 3).
- **d sai**: TC2 chạy trước TC5, vi phạm phụ thuộc.

**Câu 34: c** (cùng dạng với đề mẫu D câu 35)

- **Đúng (c)**: 2 (hiển thị sai đơn vị) và 4 (thời gian phản hồi chậm) là rủi ro về chất lượng sản phẩm, tức product risk (mục 5.2.2).
- **1, 3, 5 là project risk**: nhà cung cấp giao trễ (supplier), thiếu kỹ năng (people), cắt ngân sách (organizational).
- **a sai**: lẫn 5 (project risk).
- **b, d sai**: chỉ gồm project risk.
- **Mẹo**: hỏi "rủi ro này ảnh hưởng đến sản phẩm khi dùng, hay đến việc quản lý và thực hiện dự án?".

**Câu 35: d**

- **Đúng (d)**: chọn kỹ thuật test phù hợp và chọn tester có kinh nghiệm, kỹ năng đúng loại rủi ro là các biện pháp mitigation bằng testing (mục 5.2.4).
- **a sai**: mua bảo hiểm là risk transfer.
- **b sai**: risk acceptance.
- **c sai**: contingency plan.

**Câu 36: a**

- **Đúng (a)**: test progress report gồm giai đoạn test, tiến độ, impediment và workaround, test metric, rủi ro mới hoặc thay đổi trong giai đoạn, việc test dự kiến cho giai đoạn sau (mục 5.3.2).
- **b sai**: lessons learned thuộc test completion report.
- **c sai**: các bước tái hiện từng defect nằm trong defect report, không trong báo cáo test.
- **d sai**: đánh giá cuối cùng chất lượng sản phẩm so với test plan ban đầu thuộc test completion report.

**Câu 37: b**

- **Đúng (b)**: configuration management định danh, quản lý phiên bản các configuration item (test object, testware, môi trường) để kết quả test liên kết được với đúng phiên bản và giữ được traceability (mục 5.4.1).
- **a sai**: ưu tiên theo rủi ro là risk-based prioritization (mục 5.1.5).
- **c sai**: phân công defect là quản lý defect.
- **d sai**: ước lượng theo dữ liệu lịch sử là estimation (mục 5.1.4).

**Câu 38: d** (cùng dạng với đề mẫu D câu 38)

- **Đúng (d)**: báo cáo thiếu log, ảnh / video và điều kiện môi trường quan trọng (kết nối mạng). Syllabus yêu cầu mô tả failure đủ để tái hiện, kèm log, ảnh chụp, bản ghi (mục 5.5).
- **a sai**: tiêu đề cảm tính không giúp tái hiện.
- **b sai**: tham chiếu test case và requirement hữu ích cho truy vết nhưng không giúp tái hiện failure lần này.
- **c sai**: "Re-opened" dùng khi defect đã đóng mà failure xuất hiện lại sau confirmation test; đổi status không cung cấp thông tin.
- **Mẹo**: câu "giúp developer tái hiện" thì chọn lựa chọn bổ sung dữ kiện kỹ thuật (log, môi trường, dữ liệu, bước chính xác).

## Lời giải chương 6

**Câu 39: b**

- **Đúng (b)**: máy ảo và công cụ container thuộc nhóm "tools supporting scalability and deployment standardization" (mục 6.1).
- **a sai**: test execution and coverage tools chạy test tự động và đo coverage.
- **c sai**: management tools quản lý SDLC, requirement, test, defect, cấu hình.
- **d sai**: non-functional testing tools hỗ trợ test phi chức năng khó làm thủ công (ví dụ load test).

**Câu 40: a**

- **Đúng (a)**: ngăn lỗi đơn giản của con người nhờ nhất quán và lặp lại được là lợi ích của automation (mục 6.2).
- **b sai**: dựa vào tool quá mức, bỏ qua tư duy phản biện là một rủi ro.
- **c sai**: phụ thuộc nhà cung cấp tool là rủi ro, không có bảo đảm hỗ trợ lâu dài.
- **d sai**: ước lượng sai thời gian, chi phí đưa tool vào là rủi ro; thực tế thường tốn hơn dự kiến.
