# Chương 1. Fundamentals of Testing (Nền tảng kiểm thử)

Lý thuyết chương 1 theo syllabus CTFL v4.0.1: testing là gì, vì sao cần test, 7 nguyên tắc, hoạt động và testware, vai trò, kỹ năng và tính độc lập.

- **Số câu trong đề**: 8 (K1 2 · K2 6 · K3 0) theo Exam Structure Tables v1.21
- **Thời lượng học theo syllabus**: 180 phút
- **Learning objective**: FL-1.1.1 → FL-1.5.3 (14 LO)
- **Nguồn**: syllabus v4.0.1 chương 1; đề mẫu A–D (bản 40 câu và câu bổ sung A1–A6 của bộ A)

## Thuật ngữ cần thuộc

Nghĩa ngắn là diễn giải theo syllabus mục 1.1–1.5, không phải định nghĩa nguyên văn của glossary.

| Thuật ngữ | Nghĩa ngắn | Ghi chú phân biệt |
|---|---|---|
| testing | Tập hoạt động để phát hiện defect và đánh giá chất lượng work product | Không chỉ là chạy test; gồm cả static testing (1.1) |
| test object | Work product đang được test | Có thể là code, tài liệu, hệ thống |
| test objective | Lý do / mục tiêu của việc test | Thay đổi theo context (1.1.1) |
| verification | Kiểm tra hệ thống có đúng yêu cầu đã đặc tả | Gắn với "specified requirements" |
| validation | Kiểm tra hệ thống có đáp ứng nhu cầu người dùng, stakeholder trong môi trường vận hành | Gắn với "users' needs" |
| debugging | Tìm nguyên nhân failure, phân tích và loại bỏ defect | Không phải hoạt động test (1.2.1) |
| quality assurance (QA) | Cách tiếp cận hướng quy trình, phòng ngừa | Trách nhiệm của mọi người (1.2.2) |
| quality control (QC) | Cách tiếp cận hướng sản phẩm, khắc phục | Testing là một dạng QC chính (1.2.2) |
| error (mistake) | Hành động sai của con người | Người làm sai |
| defect (fault, bug) | Khiếm khuyết nằm trong work product (tài liệu, code, build file) | Nằm trong sản phẩm |
| failure | Hệ thống không làm điều nên làm hoặc làm điều không nên làm khi chạy | Quan sát được khi chạy |
| root cause | Lý do gốc dẫn tới vấn đề, vd tình huống khiến người ta mắc error | Tìm bằng root cause analysis |
| test process | Tập các nhóm hoạt động test, được tailor theo tình huống | 7 nhóm hoạt động (1.4.1) |
| test basis | Nguồn để phân tích và thiết kế test (yêu cầu, user story…) | Phân tích trong test analysis |
| test condition | Khía cạnh có thể test được, trả lời "test cái gì" | Đầu ra của test analysis |
| test case | Đầu vào, điều kiện, kết quả mong đợi để kiểm một test condition | Đầu ra của test design |
| test procedure | Chuỗi test case theo thứ tự thực hiện | Đầu ra của test implementation |
| test data | Dữ liệu dùng để chạy test | "test data requirements" thuộc design, "test data" thuộc implementation |
| testware | Mọi work product sinh ra từ hoạt động test | Xem bảng ở FL-1.4.3 |
| traceability | Liên kết hai chiều giữa test basis, testware, kết quả và defect | Phục vụ coverage, impact analysis (1.4.4) |
| coverage | Mức độ một tập coverage item được test bao phủ | Dùng làm KPI (1.4.4) |
| test result | Kết quả chạy test, so với expected result | Dùng cho cả testing và QA (1.2.2) |

### FL-1.1.1 (K1) Identify typical test objectives — Mục tiêu test điển hình

**Lý thuyết** (theo syllabus mục 1.1 và 1.1.1)

- Testing đánh giá chất lượng phần mềm và giúp giảm rủi ro failure khi vận hành; work product được test gọi là test object.
- Hai hiểu lầm phổ biến:
  - testing chỉ là chạy test: thực ra gồm nhiều hoạt động khác và phải khớp với SDLC;
  - testing chỉ là verification: thực ra gồm cả validation.
- Testing có hai dạng: dynamic (chạy phần mềm) và static (không chạy: review, static analysis).
- Testing là hoạt động trí tuệ, cần tư duy phân tích, critical thinking và systems thinking; cũng cần lập kế hoạch, quản lý, ước lượng, giám sát.
- 9 test objective điển hình (diễn giải):
  - đánh giá work product như requirements, user story, design, code;
  - gây failure và tìm defect;
  - bảo đảm coverage cần thiết của test object;
  - giảm mức rủi ro do chất lượng phần mềm không đủ;
  - verify các yêu cầu đã đặc tả được đáp ứng;
  - verify test object tuân thủ yêu cầu hợp đồng, pháp lý, quy định;
  - cung cấp thông tin để stakeholder ra quyết định;
  - xây dựng sự tin tưởng vào chất lượng test object;
  - validate test object hoàn chỉnh và chạy đúng như stakeholder mong đợi.
- Test objective thay đổi theo context: work product được test, test level, rủi ro, SDLC, yếu tố kinh doanh (cơ cấu công ty, cạnh tranh, time to market).

**Giải thích và ví dụ**

- App ngân hàng, ở component testing: mục tiêu chính là gây failure, tìm defect trong logic tính lãi.
- Cùng app đó, ở acceptance testing: mục tiêu là validate, xây dựng niềm tin, cung cấp thông tin để quyết định go-live.
- Khi có thông tư mới của ngân hàng nhà nước: mục tiêu là verify tuân thủ quy định (đây là verification vì đối chiếu với yêu cầu đã viết ra).

**Đề hay cho**

- Đề mẫu A câu 1: chọn câu mô tả một test objective hợp lệ; các phương án sai dùng chữ "chứng minh không còn defect / không còn failure" hoặc "không còn tổ hợp input chưa test".
- Đề mẫu C câu 1: chọn test objective điển hình; bẫy ở chỗ đổi chỗ verify và validate (đối chiếu yêu cầu đã viết mà dùng chữ "validating", đối chiếu mong đợi người dùng mà dùng chữ "verifying"), và phương án "gây ra error".
- Đề mẫu D câu 1: chọn test objective điển hình; phương án sai gồm "tìm và sửa defect" (sửa là debugging), "giữ liên lạc tốt với developer", "validate yêu cầu pháp lý" (giải thích đề mẫu D: đối chiếu yêu cầu pháp lý là verification).
- Từ khóa: "typical test objective", "valid test objective", "prove", "ensure".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Test plan hoặc test strategy của dự án thường ghi mục tiêu riêng cho từng test level, vd regression suite nhằm "giữ niềm tin khi release", performance test nhằm "giảm rủi ro sập khi khuyến mãi".
- Khi báo cáo cho quản lý, mục tiêu "cung cấp thông tin để ra quyết định" thể hiện qua dashboard pass/fail, defect mở theo severity, rủi ro còn lại.

**Thực tế hay gặp**

- Quản lý kỳ vọng tester "bảo đảm không còn bug": kỳ vọng sai, mâu thuẫn nguyên tắc 1.
- Tester chỉ đo bằng số bug tìm được, bỏ quên mục tiêu coverage và giảm rủi ro.

**Lưu ý khi thi**

- Loại ngay phương án có "prove no defects", "ensure no failures", "test all combinations" (mâu thuẫn nguyên tắc 1 và 2, mục 1.3).
- "Fixing defects" không phải test objective; sửa là việc của debugging (mục 1.1.2).
- Tester gây failure, không "gây error": error là hành động của con người (mục 1.2.3, giải thích đề mẫu C câu 1).
- Verification ↔ specified requirements (kể cả hợp đồng, pháp lý); validation ↔ nhu cầu người dùng, stakeholder (mục 1.1).

### FL-1.1.2 (K2) Differentiate testing from debugging — Phân biệt testing và debugging

**Lý thuyết** (theo syllabus mục 1.1.2)

- Testing và debugging là hai hoạt động tách biệt.
- Dynamic testing gây ra failure (do defect gây ra); static testing tìm thẳng defect trong test object.
- Khi dynamic testing gây ra failure, debugging gồm:
  - reproduction: tái hiện failure;
  - diagnosis: tìm defect gây ra failure;
  - fixing: sửa defect.
- Sau khi sửa: confirmation testing kiểm tra bản sửa đã giải quyết vấn đề, nên do chính người đã chạy test ban đầu làm; có thể chạy thêm regression testing để xem bản sửa có gây failure ở chỗ khác.
- Khi static testing tìm ra defect: debugging chỉ cần loại bỏ defect, không cần tái hiện hay chẩn đoán vì static testing không gây failure.
- Syllabus mục 1.2.1 ghi rõ debugging là "a non-testing activity".

**Giải thích và ví dụ**

- Tester chạy test đăng nhập, mật khẩu có ký tự "&" thì bị báo sai (failure), ghi defect report.
- Developer tái hiện lỗi, debug thấy hàm encode bỏ sót ký tự đặc biệt (defect), sửa code: đó là debugging.
- Tester chạy lại đúng test đó trên bản mới (confirmation testing), rồi chạy bộ test đăng nhập, đổi mật khẩu (regression testing).
- Nếu lỗi được phát hiện khi review code (static testing), developer sửa thẳng, không cần bước tái hiện.

**Đề hay cho**

- Đề mẫu C câu 2: chọn câu mô tả đúng nhất khác biệt giữa testing và debugging; phương án đúng nói testing xác định có defect, debugging loại bỏ defect; bẫy "debugging sửa failure", "testing tìm nguyên nhân defect", "testing tiêu cực, debugging tích cực".
- Đề mẫu A câu bổ sung A1: cho một nhiệm vụ "phân tích và sửa nguyên nhân failure", hỏi đang làm hoạt động gì.
- Từ khóa: "difference between testing and debugging", "analyze and fix".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Tester thường hỗ trợ bước reproduction bằng log, video, dữ liệu test, nhưng diagnosis và fix là việc của developer.
- Trên Jira hay dùng trạng thái "Ready for retest" để báo tester làm confirmation testing.

**Thực tế hay gặp**

- Tester tự sửa code hoặc sửa dữ liệu để "qua test" rồi đóng bug: lẫn vai test và debug, mất dấu vết.
- Developer đóng bug ngay sau khi sửa mà không ai chạy lại test (bỏ qua confirmation testing).

**Lưu ý khi thi**

- Debugging sửa defect, không "sửa failure" (giải thích đề mẫu C câu 2).
- Debugging không phải hoạt động test (mục 1.2.1); câu hỏi về "phân tích và sửa nguyên nhân" → debugging.
- Static testing không gây failure nên debugging sau static testing không có bước reproduction và diagnosis (mục 1.1.2).
- Confirmation testing nên do người đã chạy test ban đầu thực hiện (mục 1.1.2).

### FL-1.2.1 (K2) Exemplify why testing is necessary — Vì sao cần test

**Lý thuyết** (theo syllabus mục 1.2 và 1.2.1)

- Testing là một dạng quality control, giúp đạt test objective đã thống nhất trong giới hạn scope, thời gian, chất lượng, ngân sách.
- Đóng góp của testing không chỉ đến từ đội test; bất kỳ stakeholder nào cũng có thể dùng kỹ năng test để giúp dự án thành công.
- Đóng góp vào thành công (diễn giải mục 1.2.1):
  - phát hiện defect hiệu quả về chi phí; defect sau đó được debugging loại bỏ, nên testing gián tiếp nâng chất lượng test object;
  - đánh giá trực tiếp chất lượng test object ở nhiều giai đoạn SDLC, làm đầu vào cho quyết định chuyển giai đoạn, vd quyết định release;
  - đại diện gián tiếp cho người dùng trong dự án (đưa người dùng thật vào dự án thường quá tốn và khó tìm người phù hợp);
  - đáp ứng yêu cầu hợp đồng, pháp lý hoặc tiêu chuẩn quy định.

**Giải thích và ví dụ**

- Tester review user story "chuyển tiền" từ lúc còn bản nháp, phát hiện thiếu quy định hạn mức: sửa ngay trên tài liệu, design và code sau đó không phải làm lại.
- Báo cáo test cuối sprint (pass rate, defect nghiêm trọng còn mở) giúp PO quyết định có release hay không.
- Phần mềm thiết bị y tế phải có bằng chứng test để đạt chứng nhận của cơ quan quản lý.

**Đề hay cho**

- Đề mẫu A câu 2: chọn ví dụ hoạt động test góp phần vào thành công; phương án đúng nói về tester tham gia các hoạt động SDLC để tìm defect trong work product; bẫy "tester có chứng chỉ thiết kế test tốt hơn", "tránh làm phiền developer".
- Đề mẫu B câu 1: chọn ví dụ vì sao cần test; phương án đúng nói review giúp requirements tốt hơn, bớt thay đổi ở work product phái sinh; bẫy dùng chữ "static testing tìm failure".
- Từ khóa: "why testing is necessary", "contribute to success".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Đưa tester vào buổi refinement, review acceptance criteria trước khi dev code là cách rẻ nhất để chứng minh giá trị của test.
- Dùng số liệu (defect tìm ở review so với ở production) để thuyết phục quản lý giữ ngân sách test.

**Thực tế hay gặp**

- Dự án cắt test vì "dev tự test được", sau đó lỗi nghiêm trọng lọt ra production, chi phí sửa lớn hơn nhiều.
- Test chỉ được mời vào cuối dự án nên không kịp đóng góp cho quyết định release.

**Lưu ý khi thi**

- Static testing tìm defect, dynamic testing gây failure; phương án ghép "static testing" với "failure" là sai (giải thích đề mẫu B câu 1).
- Testing góp phần gián tiếp vào chất lượng; người loại bỏ defect là debugging (mục 1.2.1).
- Phương án đúng thường gắn với: phát hiện sớm, đánh giá chất lượng cho quyết định, đại diện người dùng, tuân thủ quy định.

### FL-1.2.2 (K1) Recall the relation between testing and quality assurance — Testing và QA

**Lý thuyết** (theo syllabus mục 1.2.2)

- Testing và QA hay bị dùng lẫn nhưng không giống nhau.
- So sánh:

| | Testing (QC) | QA |
|---|---|---|
| Hướng vào | Sản phẩm (product-oriented) | Quy trình (process-oriented) |
| Tính chất | Khắc phục (corrective) | Phòng ngừa (preventive) |
| Ý tưởng | Tìm defect để đạt mức chất lượng phù hợp | Quy trình tốt, làm đúng thì sinh sản phẩm tốt |
| Phạm vi | Một dạng chính của quality control | Áp dụng cho cả quy trình phát triển và quy trình test |
| Trách nhiệm | Chủ yếu người làm test | Mọi người trong dự án |
| Dùng test result để | Sửa defect | Phản hồi quy trình dev và test chạy tốt đến đâu |

- Các dạng QC khác ngoài testing: formal methods (model checking, proof of correctness), simulation, prototyping.

**Giải thích và ví dụ**

- QC: tester chạy test màn hình thanh toán, tìm 5 defect, dev sửa.
- QA: nhóm thấy 3/5 defect do requirement mơ hồ, nên đưa bước review requirement có checklist vào quy trình cho các sprint sau.

**Đề hay cho**

- Đề mẫu B câu 2: chọn phát biểu đúng về QA / QC; phương án đúng: testing là một phần của QC; bẫy "testing là một phần của QA", "testing là tên khác của QC", "QA là một phần của testing".
- Đề mẫu A câu bổ sung A2: tình huống phòng test được gọi là "phòng QA", hỏi gọi vậy đúng không và vì sao.
- Từ khóa: "quality assurance", "quality control", "preventive", "corrective", "process-oriented", "product-oriented".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Nhiều công ty gọi tester là "QA" theo thói quen; công việc thực tế phần lớn là QC.
- QA đúng nghĩa thể hiện qua: quy trình review, definition of done, retrospective, audit quy trình.

**Thực tế hay gặp**

- Chức danh "QA Engineer" nhưng không ai lo cải tiến quy trình; lỗi lặp lại qua nhiều sprint vì chỉ sửa sản phẩm mà không sửa nguyên nhân.

**Lưu ý khi thi**

- Đi thi chọn theo syllabus: testing ≠ QA; testing là một dạng QC (mục 1.2.2), dù thực tế hay gọi tester là QA.
- "Testing = QC" cũng sai vì QC còn có formal methods, simulation, prototyping (giải thích đề mẫu B câu 2).
- Cặp từ khóa: QA ↔ process, preventive, everyone; testing / QC ↔ product, corrective.

### FL-1.2.3 (K2) Distinguish between root cause, error, defect, and failure — Root cause, error, defect, failure

**Lý thuyết** (theo syllabus mục 1.2.3)

- Chuỗi nhân quả: con người mắc error (mistake) → sinh ra defect (fault, bug) → có thể dẫn tới failure.
- Lý do mắc error: áp lực thời gian, độ phức tạp của work product, quy trình, hạ tầng, tương tác, mệt mỏi hoặc thiếu đào tạo.
- Defect có thể nằm trong tài liệu (requirements, test script), trong source code, hoặc work product hỗ trợ (build file).
- Defect ở work product sớm nếu không bị phát hiện thường kéo theo defect ở work product sau.
- Defect trong code khi được thực thi có thể gây failure; có defect luôn gây failure, có defect chỉ gây failure trong điều kiện riêng, có defect không bao giờ gây failure.
- Failure không chỉ do error và defect: điều kiện môi trường (bức xạ, từ trường gây defect trong firmware) cũng có thể gây failure.
- Root cause là lý do gốc của vấn đề, vd tình huống dẫn tới error; tìm bằng root cause analysis khi có failure hoặc defect; xử lý root cause giúp ngăn hoặc giảm các failure, defect tương tự.

**Giải thích và ví dụ**

- Chuỗi tự đặt cho chức năng đăng ký tài khoản (yêu cầu: từ 18 tuổi):
  - root cause: developer bị giao 3 task gấp cùng lúc (áp lực thời gian);
  - error: developer nhớ nhầm giới hạn tuổi là 16;
  - defect: code ghi điều kiện tuổi lớn hơn hoặc bằng 16;
  - failure: người dùng 17 tuổi đăng ký thành công.
- Mẹo phân biệt: error ở người, defect ở sản phẩm, failure ở lúc chạy, root cause ở "vì sao người đó làm sai".

**Đề hay cho**

- Đề mẫu D câu 2: tình huống dài có designer mệt, programmer bị áp lực thời gian, công ty bị phạt; chọn phát biểu đúng; theo giải thích đề, áp lực thời gian là root cause, tính sai thưởng là failure (không phải defect), khoản phạt không phải failure, thiết kế giao diện chứa defect (không phải error).
- Đề mẫu A câu bổ sung A3: programmer bị phân tâm nên code sai cận trên của input, sau đó tester thấy hệ thống nhận giá trị không hợp lệ; hỏi "cận trên code sai" là gì (là defect).
- Từ khóa: "root cause", "error", "defect", "failure", "mistake", "fault".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Bug report mô tả failure (hiện tượng); developer ghi defect (dòng code sai) khi sửa; root cause ghi trong post-mortem hoặc RCA.
- Root cause analysis hay dùng kỹ thuật "5 Whys" hoặc biểu đồ xương cá (kinh nghiệm, không có trong syllabus mục 1.2.3).

**Thực tế hay gặp**

- Mọi thứ đều gọi chung là "bug", dẫn tới RCA chỉ dừng ở "code sai" mà không tìm ra nguyên nhân gốc như thiếu review, deadline ép.
- Failure do môi trường (hết dung lượng đĩa, chứng chỉ SSL hết hạn) bị đổ cho code.

**Lưu ý khi thi**

- Hỏi về thứ nằm trong code / tài liệu → defect; hỏi về hiện tượng khi chạy → failure; hỏi về hành động sai của người → error; hỏi về lý do khiến người làm sai → root cause (mục 1.2.3, giải thích đề mẫu D câu 2).
- Hậu quả kinh doanh (bị phạt, khách phàn nàn) không phải failure, failure là hành vi sai của hệ thống (giải thích đề mẫu D câu 2).
- Failure có thể do môi trường, không phải luôn từ defect do con người (mục 1.2.3).
- Không phải defect nào cũng gây failure.

### FL-1.3.1 (K2) Explain the seven testing principles — 7 nguyên tắc kiểm thử

**Lý thuyết** (theo syllabus mục 1.3)

| # | Nguyên tắc | Ý chính (diễn giải) |
|---|---|---|
| 1 | Testing shows the presence, not the absence of defects | Test chứng minh có defect, không chứng minh được không còn defect; test giảm xác suất defect còn sót |
| 2 | Exhaustive testing is impossible | Không test hết mọi thứ được (trừ trường hợp tầm thường); dùng test technique, test case prioritization, risk-based testing để tập trung |
| 3 | Early testing saves time and money | Loại defect sớm thì không sinh defect ở work product phái sinh; giảm cost of quality; bắt đầu cả static lẫn dynamic testing càng sớm càng tốt |
| 4 | Defects cluster together | Một số ít component chứa phần lớn defect hoặc gây phần lớn failure (minh họa nguyên lý Pareto); cụm defect dự đoán và thực tế là đầu vào cho risk-based testing |
| 5 | Tests wear out | Lặp lại cùng bộ test nhiều lần thì càng khó tìm defect mới; cần sửa test, đổi test data, viết test mới; riêng automated regression testing thì lặp lại có lợi |
| 6 | Testing is context dependent | Không có cách test duy nhất áp dụng cho mọi nơi |
| 7 | Absence-of-defects fallacy | Ngộ nhận khi nghĩ verification bảo đảm hệ thống thành công; test hết yêu cầu, sửa hết defect vẫn có thể làm ra hệ thống không đáp ứng nhu cầu người dùng; cần cả validation |

**Giải thích và ví dụ**

- Nguyên tắc 2: ô nhập số tiền từ 1 đến 1.000.000.000 có hàng tỷ giá trị, dùng equivalence partitioning và boundary value analysis để chọn vài giá trị đại diện.
- Nguyên tắc 4: 80 % bug của sprint trước nằm ở module thanh toán, sprint này dồn thêm test cho module đó.
- Nguyên tắc 5: bộ regression 200 case chạy 10 sprint liền không tìm được bug mới, cần bổ sung case cho tính năng mới và đổi dữ liệu.
- Nguyên tắc 6: app game và phần mềm máy thở không thể test cùng một cách.
- Nguyên tắc 7: app đặt xe đúng 100 % spec nhưng quy trình đặt quá rườm rà, người dùng bỏ sang app khác.

**Đề hay cho**

- Đề mẫu A câu 3: tình huống bộ regression không đổi qua nhiều iteration và không tìm thêm defect, hỏi nguyên tắc nào giải thích sự nghi ngờ của tester (tests wear out).
- Đề mẫu B câu 3: hỏi cách áp dụng nguyên tắc "exhaustive testing is impossible" vào thực tế (dùng test technique như EP, BVA để chọn mẫu).
- Đề mẫu C câu 3: hỏi cách áp dụng "absence-of-defects fallacy" (hỗ trợ người dùng làm acceptance testing để validate).
- Đề mẫu D câu 3: test condition giữ nguyên nhưng test case thay đổi mỗi lần, hỏi đang xử lý nguyên tắc nào (tests wear out).
- Nguyên tắc này có mặt ở cả 4 đề mẫu; dạng hay gặp: cho tình huống, chọn nguyên tắc; hoặc cho nguyên tắc, chọn cách áp dụng.

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Định kỳ dọn bộ regression: bỏ case trùng, thêm case cho bug vừa lọt, đổi test data (chống tests wear out).
- Dùng thống kê defect theo module trong bug tracker để chọn chỗ test kỹ (defects cluster together).
- Tài liệu cũ hay gọi nguyên tắc 5 là "pesticide paradox" (chưa kiểm được trong nguồn v4.0.1; đi thi dùng tên của syllabus v4.0.1).

**Thực tế hay gặp**

- Báo cáo "đã test 100 %, không còn bug" gửi khách hàng: vi phạm nguyên tắc 1.
- Đội chỉ test theo spec, không ai thử như người dùng thật: rơi vào absence-of-defects fallacy.

**Lưu ý khi thi**

- Cặp dễ nhầm:
  - nguyên tắc 1 (không chứng minh được hết defect) và nguyên tắc 7 (hết defect vẫn có thể thất bại vì không đúng nhu cầu);
  - nguyên tắc 2 (không test hết input) và nguyên tắc 5 (test cũ lặp lại mất tác dụng).
- Từ khóa → nguyên tắc: "repeated / same tests / no new defects" → 5; "small number of components / Pareto" → 4; "all combinations" → 2; "users' needs dù không còn defect" → 7 (mục 1.3).
- Cách áp dụng nguyên tắc 7 là validation (acceptance testing với người dùng), không phải "bảo đảm không còn defect" (giải thích đề mẫu C câu 3).

### FL-1.4.1 (K2) Explain the different test activities and related tasks — Hoạt động test và nhiệm vụ

**Lý thuyết** (theo syllabus mục 1.4 và 1.4.1)

- Test process gồm các nhóm hoạt động; nhìn như tuần tự nhưng thường lặp hoặc song song; cần tailor theo hệ thống và dự án; quyết định trong test planning.
- 7 nhóm hoạt động và nhiệm vụ chính (diễn giải):

| Hoạt động | Nhiệm vụ chính |
|---|---|
| Test planning | Xác định test objective, chọn cách tiếp cận phù hợp trong ràng buộc của context |
| Test monitoring | Kiểm tra liên tục mọi hoạt động test, so tiến độ thực tế với kế hoạch |
| Test control | Thực hiện hành động cần thiết để đạt test objective |
| Test analysis | Phân tích test basis tìm feature test được; định nghĩa và ưu tiên test condition theo rủi ro; đánh giá test basis và test object để tìm defect và đánh giá testability; trả lời "test cái gì" |
| Test design | Biến test condition thành test case và testware khác (vd test charter); xác định coverage item; định nghĩa test data requirements; thiết kế test environment, xác định hạ tầng, công cụ; trả lời "test như thế nào" |
| Test implementation | Tạo hoặc lấy testware cần cho execution (vd test data); gom test case thành test procedure, test suite; viết test script thủ công, tự động; sắp xếp test execution schedule; dựng và kiểm tra test environment |
| Test execution | Chạy test theo schedule; so actual result với expected result; ghi log; phân tích anomaly; báo cáo theo failure quan sát được |
| Test completion | Thường ở mốc dự án; tạo change request / product backlog item cho defect chưa xử lý; lưu trữ, bàn giao testware; đưa môi trường về trạng thái thỏa thuận; rút bài học; viết test completion report |

- Test technique hỗ trợ cả test analysis và test design (mục 1.4.1).

**Giải thích và ví dụ**

- Tính năng "thanh toán trong app đặt đồ ăn":
  - planning: chọn test ở mức system, ước lượng 8 ngày công;
  - analysis: quyết định cần test "chia tiền cho nhiều người", "thanh toán thẻ", phát hiện spec thiếu số tiền tối thiểu;
  - design: dùng BVA ra test case cho số tiền tối thiểu, xác định cần thẻ test của sandbox ngân hàng;
  - implementation: tạo dữ liệu thẻ test, viết script Playwright, xếp lịch chạy;
  - execution: chạy, thấy trả tiền bằng thẻ Visa bị trừ hai lần, ghi defect report;
  - completion: báo cáo cuối sprint, chuyển defect chưa sửa thành backlog item, ghi bài học.

**Đề hay cho**

- Đề mẫu A câu 4: tình huống app đặt đồ ăn, chọn hoạt động thuộc test analysis; phương án sai là ước lượng công (planning), dùng BVA ra test data (design), so sánh kết quả và báo defect (execution).
- Đề mẫu B câu 4: hỏi hoạt động nào làm việc với test data requirements, test environment requirements và test case (test design).
- Đề mẫu C câu 4: chọn hai hoạt động hay áp dụng BVA và EP nhất (test analysis và test design).
- Đề mẫu D câu 4: ghép 4 nhiệm vụ với 4 hoạt động (analysis, design, implementation, completion).
- Có mặt ở cả 4 đề mẫu; dạng ghép nhiệm vụ ↔ hoạt động rất hay gặp.

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Trong Scrum, analysis và design diễn ra ở refinement; implementation và execution trong sprint; completion gắn với sprint review, retrospective.
- Với automation, implementation chính là viết script, chuẩn bị fixture, dựng môi trường CI.

**Thực tế hay gặp**

- Bỏ qua analysis, nhảy thẳng viết test case từ màn hình, dẫn tới thiếu coverage cho rule nghiệp vụ.
- Bỏ test completion: không ai lưu testware, môi trường test để mặc, sprint sau làm lại từ đầu.

**Lưu ý khi thi**

- Analysis = "what to test" (test condition); design = "how to test" (test case, coverage item) (mục 1.4.1).
- "Requirements" (test data requirements, test environment requirements) thuộc design; dữ liệu và môi trường thật thuộc implementation.
- Ước lượng công là planning; so sánh actual với expected và báo anomaly là execution; nhận diện testware tái sử dụng là completion.
- Evaluate test basis tìm defect và đánh giá testability thuộc analysis (mục 1.4.1).

### FL-1.4.2 (K2) Explain the impact of context on the test process — Ảnh hưởng của context

**Lý thuyết** (theo syllabus mục 1.4.2)

- Testing không làm tách biệt; là một phần của quy trình phát triển, do stakeholder tài trợ, mục tiêu cuối là giúp đáp ứng nhu cầu kinh doanh của stakeholder.
- Các yếu tố context ảnh hưởng cách test:
  - stakeholders (nhu cầu, kỳ vọng, yêu cầu, mức độ hợp tác);
  - team members (kỹ năng, kiến thức, kinh nghiệm, thời gian, nhu cầu đào tạo);
  - business domain (độ quan trọng của test object, rủi ro đã xác định, nhu cầu thị trường, quy định pháp lý);
  - technical factors (loại phần mềm, kiến trúc, công nghệ);
  - project constraints (scope, thời gian, ngân sách, nguồn lực);
  - organizational factors (cơ cấu tổ chức, chính sách, thực hành đang dùng);
  - SDLC (thực hành kỹ thuật, phương pháp phát triển);
  - tools (có sẵn, dễ dùng, tuân thủ).
- Các yếu tố này tác động tới: test strategy, test technique, mức độ automation, mức coverage yêu cầu, độ chi tiết testware, cách báo cáo.

**Giải thích và ví dụ**

- Startup làm app mạng xã hội (time to market gấp, rủi ro thấp): test nhẹ tài liệu, exploratory nhiều, automation ở API.
- Ngân hàng làm core banking (quy định chặt, rủi ro cao): test plan chi tiết, coverage yêu cầu cao, traceability đầy đủ cho audit.

**Đề hay cho**

- Đề mẫu A câu 5: cho danh sách 5 yếu tố, chọn những yếu tố ảnh hưởng ĐÁNG KỂ tới test approach; theo giải thích đề mẫu A, SDLC, product risk và yêu cầu quy định là đáng kể, còn số defect dự án trước và cách dựng test environment thì không.
- Đề mẫu B câu 5: chọn yếu tố có khả năng ảnh hưởng nhất tới cách test một test object; phương án đúng thuộc nhóm team members (kinh nghiệm của đội test); phương án sai là yếu tố ngoài dự án (kinh nghiệm đội marketing, cơ cấu tổ chức của người dùng cuối).
- Từ khóa: "SIGNIFICANT influence", "MOST likely to impact how testing is performed".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Khi vào dự án mới, hỏi trước: ngành gì, có quy định gì, đội có ai, công cụ gì, deadline thế nào; rồi mới chọn cách test.
- Mang nguyên quy trình của dự án cũ sang dự án mới thường thất bại vì context khác.

**Thực tế hay gặp**

- Áp test plan dày 50 trang của dự án waterfall vào đội Scrum 5 người: không ai đọc, không cập nhật.

**Lưu ý khi thi**

- Đối chiếu từng phương án với 8 nhóm yếu tố của mục 1.4.2; yếu tố không thuộc dự án, không liên quan người làm test (marketing, người dùng cuối nói chung) thường là bẫy.
- Liên hệ nguyên tắc 6 "testing is context dependent" (mục 1.3).

### FL-1.4.3 (K2) Differentiate the testware that supports the test activities — Testware theo hoạt động

**Lý thuyết** (theo syllabus mục 1.4.3)

- Testware là work product đầu ra của các hoạt động test; mỗi tổ chức đặt tên, quản lý khác nhau; configuration management giữ tính nhất quán và toàn vẹn.
- Testware theo hoạt động (danh sách không đầy đủ):

| Hoạt động | Testware |
|---|---|
| Test planning | Test plan, test schedule, risk register, entry criteria, exit criteria (schedule, risk register, entry / exit criteria thường nằm trong test plan) |
| Test monitoring và control | Test progress report, tài liệu control directive, thông tin rủi ro |
| Test analysis | Test condition (có ưu tiên), vd acceptance criteria; defect report cho defect trong test basis (nếu không sửa thẳng) |
| Test design | Test case (có ưu tiên), test charter, coverage item, test data requirements, test environment requirements |
| Test implementation | Test procedure, test script thủ công và tự động, test suite, test data, test execution schedule, test environment item (stub, driver, simulator, service virtualization) |
| Test execution | Test log, defect report |
| Test completion | Test completion report, action item cải tiến, lessons learned, change request (vd product backlog item) |

- Risk register: danh sách rủi ro kèm likelihood, impact và thông tin mitigation (mục 1.4.3).

**Giải thích và ví dụ**

- "Ô số tiền phải kiểm giá trị tối thiểu" là test condition (analysis).
- "Nhập 9.999 đ, mong đợi báo lỗi" là test case (design).
- File CSV chứa các số tiền và kết quả mong đợi là test data (implementation).
- Script chạy tuần tự TC1 → TC5 là test procedure / test script (implementation).
- Log chạy CI ngày 10 là test log (execution).

**Đề hay cho**

- Đề mẫu C câu 5: ghép 4 testware (coverage item, change request, test execution schedule, prioritized test condition) với 4 hoạt động.
- Đề mẫu D câu 5: cho 5 testware, chọn những cái sinh ra từ test implementation (dữ liệu test trong database, chuỗi test case theo thứ tự chạy).
- Đề mẫu A câu bổ sung A4: cho một test charter của buổi exploratory, hỏi hoạt động nào tạo ra nó (test design).
- Từ khóa: "testware produced by", "output of".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Test case, test suite lưu trong công cụ quản lý test (TestRail, Xray, Zephyr) hoặc ngay trong repo code nếu là automation.
- Test plan trong Agile thường là một trang Confluence ngắn; risk register có khi chỉ là một bảng.

**Thực tế hay gặp**

- Testware không được quản lý phiên bản: test case cũ không khớp tính năng mới, script tự động hỏng không ai biết.

**Lưu ý khi thi**

- Bẫy cặp "requirements ↔ thực thể": test data requirements, test environment requirements thuộc design; test data, test environment item thuộc implementation (mục 1.4.3).
- Test charter thuộc design; test condition thuộc analysis; test execution schedule thuộc implementation.
- Defect report xuất hiện ở hai nơi: analysis (defect trong test basis) và execution (mục 1.4.3).
- Change request thuộc completion.

### FL-1.4.4 (K2) Explain the value of maintaining traceability — Giá trị của traceability

**Lý thuyết** (theo syllabus mục 1.4.4)

- Cần thiết lập và duy trì traceability giữa: phần tử test basis, testware gắn với chúng (test condition, risk, test case), test result và defect; mục đích là monitoring và control hiệu quả.
- Traceability chính xác hỗ trợ đánh giá coverage; coverage criteria đo được có thể dùng như KPI cho mức đạt test objective.
- Ví dụ theo syllabus (diễn giải):
  - trace test case ↔ requirement: kiểm requirement đã được test case bao phủ;
  - trace test result ↔ risk: đánh giá mức residual risk của test object.
- Lợi ích khác (diễn giải):
  - xác định impact của thay đổi;
  - hỗ trợ audit và tiêu chí IT governance;
  - làm test progress report, test completion report dễ hiểu hơn nhờ trạng thái từng phần tử test basis;
  - truyền đạt khía cạnh kỹ thuật cho stakeholder dễ hiểu;
  - cung cấp thông tin đánh giá chất lượng sản phẩm, năng lực quy trình, tiến độ dự án so với mục tiêu kinh doanh.

**Giải thích và ví dụ**

- Requirement Traceability Matrix (RTM) tự đặt:

| Requirement | Test case | Kết quả | Defect |
|---|---|---|---|
| REQ-01 Đăng nhập | TC-01, TC-02 | Pass, Pass | — |
| REQ-02 Quên mật khẩu | TC-03 | Fail | BUG-17 |
| REQ-03 Khóa tài khoản sau 5 lần sai | (chưa có) | — | — |

- Nhìn bảng biết ngay: REQ-03 chưa được bao phủ; REQ-02 chưa đạt; khi REQ-01 đổi thì cần chạy lại TC-01, TC-02.

**Đề hay cho**

- Đề mẫu B câu 6: chọn ví dụ đúng về giá trị traceability; phương án đúng: trace requirement người dùng ↔ test result để đo tiến độ so với mục tiêu kinh doanh; bẫy: trace risk đã giảm ↔ test pass để tính residual risk (giải thích đề: cần trace tất cả risk với kết quả), trace tester ↔ test fail để đánh giá kỹ năng tester.
- Đề mẫu A câu bổ sung A5: chọn ví dụ tốt nhất về cách traceability hỗ trợ testing (impact analysis giúp chọn test case cho regression).
- Từ khóa: "value of traceability", "residual risk", "impact analysis", "coverage".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Gắn test case với user story bằng link trong Jira / Xray, hoặc tag ID requirement vào tên test automation (vd `@REQ-02`).
- Trước khi release, lọc requirement chưa có test hoặc test còn fail để báo rủi ro.

**Thực tế hay gặp**

- RTM chỉ làm một lần lúc đầu dự án rồi bỏ, requirement thay đổi nhưng ma trận không cập nhật.

**Lưu ý khi thi**

- Phương án đúng thường nói về: coverage, residual risk, impact analysis của thay đổi, audit, báo cáo dễ hiểu (mục 1.4.4).
- Traceability không dùng để đánh giá cá nhân tester.
- Residual risk cần trace tất cả risk với test result, không chỉ những risk đã giảm (giải thích đề mẫu B câu 6).

### FL-1.4.5 (K2) Compare the different roles in testing — Các vai trò trong testing

**Lý thuyết** (theo syllabus mục 1.4.5)

- Syllabus nói về 2 vai trò chính: test management role và testing role; việc giao cho mỗi vai trò phụ thuộc context, kỹ năng người đảm nhận, tổ chức.

| | Test management role | Testing role |
|---|---|---|
| Trách nhiệm chung | Toàn bộ test process, đội test, dẫn dắt hoạt động test | Khía cạnh kỹ thuật (engineering) của testing |
| Hoạt động chính | Test planning, test monitoring, test control, test completion | Test analysis, test design, test implementation, test execution |

- Cách thực hiện test management thay đổi theo context; trong Agile, một số việc test management do Agile team làm; việc xuyên nhiều đội hoặc toàn tổ chức có thể do test manager ngoài đội phát triển làm.
- Vai trò không phải chức danh: test management role có thể do team leader, test manager, development manager đảm nhận; một người có thể giữ cả hai vai trò.

**Giải thích và ví dụ**

- Đội Scrum 6 người: tester trong đội viết test case, chạy test (testing role) và tự cập nhật tiến độ test trong sprint (một phần test management do đội làm).
- Test manager cấp phòng ban xây test strategy chung cho 5 đội Scrum (việc xuyên nhiều đội).

**Đề hay cho**

- Đề mẫu A câu 6: chọn HAI nhiệm vụ chủ yếu thuộc testing role (cấu hình test environment, phân tích test basis); phương án sai: quản lý product backlog (PO), thiết kế giải pháp (dev), viết test plan (quản lý).
- Đề mẫu C câu 6: chọn phát biểu đúng về vai trò, đặc biệt trong Agile (việc xuyên nhiều đội do test manager ngoài đội, một số việc do đội tự làm); bẫy đảo hoạt động giữa hai vai trò.
- Đề mẫu D câu 6: chọn nhiệm vụ của test management role (viết test completion report); phương án sai đều thuộc analysis, design.
- Từ khóa: "test management role", "testing role", "MAINLY", "MOST likely".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Ở đội nhỏ, senior tester thường kiêm luôn test lead: vừa viết test, vừa lập kế hoạch, báo cáo.
- Nhiều công ty không có chức danh test manager; Scrum Master hoặc dev lead lo phần theo dõi tiến độ test.

**Thực tế hay gặp**

- Không ai nhận vai trò test management: không có exit criteria, không ai viết báo cáo cuối, release theo cảm tính.

**Lưu ý khi thi**

- Thuộc lòng cặp 4–4: management ↔ planning, monitoring, control, completion; testing ↔ analysis, design, implementation, execution (mục 1.4.5).
- Test completion report là đầu ra của completion → management role (giải thích đề mẫu D câu 6).
- "Role" khác "job title": phương án nói chỉ test manager mới được làm test management là sai.

### FL-1.5.1 (K2) Give examples of the generic skills required for testing — Kỹ năng chung của tester

**Lý thuyết** (theo syllabus mục 1.5 và 1.5.1)

- Skill: khả năng làm tốt một việc, đến từ kiến thức, thực hành và năng khiếu.
- Kỹ năng chung đặc biệt quan trọng với tester (kèm mục đích):
  - testing knowledge: tăng effectiveness, vd dùng test technique;
  - thoroughness, carefulness, curiosity, attention to details, being methodical: tìm defect, nhất là defect khó;
  - good communication, active listening, being a team player: làm việc với mọi stakeholder, báo cáo và trao đổi về defect;
  - analytical thinking, critical thinking, creativity: tăng effectiveness;
  - technical knowledge: tăng efficiency, vd dùng test tool phù hợp;
  - domain knowledge: hiểu và trao đổi với người dùng cuối, đại diện nghiệp vụ.
- Tester hay là người mang tin xấu; kết quả test dễ bị xem là chê sản phẩm và tác giả; confirmation bias khiến người ta khó chấp nhận thông tin trái niềm tin; vì vậy cần truyền đạt defect, failure một cách xây dựng.

**Giải thích và ví dụ**

- Tester từng làm kế toán test phần mềm kế toán: domain knowledge giúp nhận ra quy tắc hạch toán sai.
- Viết bug report "Màn hình X hiển thị số dư âm khi…" thay vì "Code của anh A lại sai": giao tiếp xây dựng.

**Đề hay cho**

- Đề mẫu A câu 7: cho 5 kỹ năng, chọn những kỹ năng quan trọng nhất của tester (domain knowledge, team player, critical thinking); bẫy: tạo product vision (việc của business), lập kế hoạch công việc cho đội (việc quản lý).
- Đề mẫu B câu 7: chọn ví dụ tester dùng kỹ năng chung; phương án đúng: kinh nghiệm cũ làm phi công giúp hiểu acceptance criteria hệ thống điều khiển trực thăng (domain knowledge); bẫy: sở thích game chung với một dev, viết sẵn test case trước buổi exploratory.
- Từ khóa: "generic skill", "MOST important skills".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Học nghiệp vụ trước khi test (đọc quy định, hỏi BA) thường giúp tìm bug quan trọng hơn là học thêm công cụ.
- Viết bug report trung lập: bước tái hiện, kết quả thực tế, kết quả mong đợi, bằng chứng; không đổ lỗi.

**Thực tế hay gặp**

- Tester báo lỗi kiểu "lại sai nữa à" trên kênh chung, dev phản ứng, quan hệ đội căng thẳng.

**Lưu ý khi thi**

- Phân biệt mục đích: testing knowledge, analytical / critical thinking → effectiveness; technical knowledge → efficiency (mục 1.5.1).
- Việc của vai trò khác (product vision, lập kế hoạch đội) không phải kỹ năng chung của tester (giải thích đề mẫu A câu 7).
- Kỹ năng phải gắn với công việc test; quan hệ cá nhân (cùng sở thích) không phải generic skill (giải thích đề mẫu B câu 7).

### FL-1.5.2 (K1) Recall the advantages of the whole team approach — Lợi ích của whole team approach

**Lý thuyết** (theo syllabus mục 1.5.2)

- Whole team approach bắt nguồn từ Extreme Programming, dựa trên kỹ năng làm việc nhóm.
- Ý chính:
  - bất kỳ thành viên nào có kiến thức, kỹ năng cần thiết đều có thể làm bất kỳ nhiệm vụ nào;
  - mọi người cùng chịu trách nhiệm về chất lượng;
  - ngồi chung không gian làm việc (thật hoặc ảo) để dễ giao tiếp.
- Lợi ích:
  - cải thiện team dynamics;
  - tăng giao tiếp và cộng tác trong đội;
  - tạo synergy nhờ tận dụng nhiều bộ kỹ năng khác nhau cho dự án.
- Tester cộng tác với đại diện nghiệp vụ để giúp họ tạo acceptance test phù hợp; cộng tác với developer để thống nhất test strategy và cách tiếp cận automation; truyền kiến thức test cho thành viên khác.
- Không phải lúc nào cũng phù hợp: vd hệ thống safety-critical cần mức độc lập test cao.

**Giải thích và ví dụ**

- Trong sprint, dev viết unit test, tester cùng PO viết acceptance criteria theo dạng ví dụ, cả đội cùng xem bug là việc chung.
- Khi tester nghỉ, dev có kỹ năng vẫn chạy được bộ regression.

**Đề hay cho**

- Đề mẫu A câu 8: whole team approach thể hiện thế nào trong quan hệ tester với đại diện nghiệp vụ (giúp họ tạo acceptance test phù hợp).
- Đề mẫu B câu 8: chọn lợi ích (synergy có lợi cho cả dự án); bẫy "ai cũng nhận vai trò nào bất cứ lúc nào".
- Đề mẫu C câu 7: chọn lợi ích (team dynamics tốt hơn); bẫy "đội không có tester", "đội đông hơn".
- Đề mẫu D câu 7: chọn lợi ích (giao tiếp tốt hơn); bẫy "giảm trách nhiệm cá nhân về chất lượng".
- Có mặt ở cả 4 đề mẫu; từ khóa: "advantage of the whole team approach", "synergy", "team dynamics", "communication".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Dùng "three amigos" (PO, dev, tester) khi refinement để cùng hiểu story (kinh nghiệm, ngoài mục 1.5.2).
- Definition of done ghi rõ test là trách nhiệm của cả đội.

**Thực tế hay gặp**

- "Cả đội chịu trách nhiệm chất lượng" bị hiểu thành "không ai chịu trách nhiệm"; bug lọt ra không ai nhận.

**Lưu ý khi thi**

- Đáp án đúng gần như luôn là một trong ba: team dynamics, communication / collaboration, synergy (mục 1.5.2).
- "Any task" có điều kiện "có kỹ năng cần thiết"; phương án nói "ai cũng làm mọi vai trò bất cứ lúc nào" là sai (giải thích đề mẫu B câu 8).
- Trách nhiệm cá nhân về chất lượng không giảm (giải thích đề mẫu D câu 7).
- Đại diện nghiệp vụ là một phần của whole team.

### FL-1.5.3 (K2) Distinguish the benefits and drawbacks of independence of testing — Lợi và hại của tính độc lập

**Lý thuyết** (theo syllabus mục 1.5.3)

- Độc lập giúp tester tìm defect hiệu quả hơn vì cognitive bias của tác giả và tester khác nhau; nhưng độc lập không thay thế được sự quen thuộc (developer vẫn tìm được nhiều defect trong code của mình).
- 4 mức độc lập:

| Ai test | Mức độc lập |
|---|---|
| Chính tác giả | Không độc lập |
| Đồng nghiệp cùng đội | Một phần |
| Tester ngoài đội, trong tổ chức | Cao |
| Tester ngoài tổ chức | Rất cao |

- Đa số dự án nên kết hợp nhiều mức: developer làm component và component integration testing, đội test làm system và system integration testing, đại diện nghiệp vụ làm acceptance testing.
- Lợi ích:
  - tester độc lập nhận ra loại failure, defect khác developer nhờ nền tảng, góc nhìn kỹ thuật, bias khác;
  - có thể kiểm tra, chất vấn, bác bỏ giả định của stakeholder khi đặc tả và hiện thực hệ thống.
- Hạn chế:
  - tester bị cô lập khỏi đội phát triển, dẫn tới thiếu cộng tác, khó giao tiếp, quan hệ đối đầu;
  - developer mất ý thức trách nhiệm về chất lượng;
  - tester độc lập bị xem là nút thắt cổ chai hoặc bị đổ lỗi khi release trễ.

**Giải thích và ví dụ**

- Ngân hàng thuê công ty ngoài kiểm thử bảo mật (độc lập rất cao): tìm lỗ hổng mà đội nội bộ quen mắt bỏ qua.
- Nhưng đội ngoài không nắm nghiệp vụ, mọi trao đổi qua email, mất 2 tuần mới chốt được bug: đó là mặt hạn chế.

**Đề hay cho**

- Đề mẫu C câu 8: chọn phát biểu đúng ghép một lợi ích với một hạn chế (góc nhìn kỹ thuật khác giúp tìm defect, nhưng có thể sinh quan hệ đối đầu).
- Đề mẫu D câu 8: cho 5 mục, phân loại mục nào là lợi ích (chất vấn giả định của lập trình viên, bias khác developer); bẫy: làm việc khác địa điểm, đối đầu, developer nghĩ tester chịu trách nhiệm chất lượng.
- Đề mẫu A câu bổ sung A6: chọn lợi ích tốt nhất của độc lập (tester độc lập chất vấn giả định khi spec mơ hồ); bẫy: giao trách nhiệm chất lượng cho đội test, chỉ giao tiếp với dev qua công cụ quản lý defect.
- Từ khóa: "independence of testing", "benefit", "drawback", "bias", "assumptions".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Tester trong đội Scrum (độc lập một phần) kết hợp UAT do người dùng nghiệp vụ làm và pentest do bên ngoài làm.
- Dù độc lập, vẫn mời tester vào daily, refinement để tránh cô lập.

**Thực tế hay gặp**

- Đội test tách riêng, chỉ nhận build cuối, bị đổ lỗi "test chậm nên release trễ".
- Dev đẩy code chưa tự test vì "đã có QA lo".

**Lưu ý khi thi**

- Lợi ích gắn với: bias khác, góc nhìn khác, chất vấn giả định (mục 1.5.3).
- Hạn chế gắn với: cô lập, đối đầu, dev mất trách nhiệm, bị xem là nút thắt / bị đổ lỗi (mục 1.5.3).
- Phương án biến cô lập thành ưu điểm ("làm việc riêng, không bị phân tâm", "chỉ giao tiếp qua bug tracker") là bẫy (giải thích đề mẫu A câu bổ sung A6).
- Độc lập cao hơn không có nghĩa là tốt hơn trong mọi trường hợp; syllabus khuyên kết hợp nhiều mức.
