# Chương 1. Fundamentals of Testing (Nền tảng kiểm thử)

Lý thuyết chương 1 theo syllabus CTFL v4.0.1: testing là gì, vì sao cần test, 7 nguyên tắc, hoạt động và testware, vai trò, kỹ năng và tính độc lập.

- **Số câu trong đề**: 8 (K1 2 · K2 6 · K3 0) theo Exam Structure Tables v1.21
- **Thời lượng học theo syllabus**: 180 phút
- **Learning objective**: FL-1.1.1 → FL-1.5.3 (14 LO)
- **Câu luyện**: 28 câu tự soạn kiểu đề thật (2 câu mỗi LO), đáp án trong khối thu gọn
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

**Tóm tắt 30 giây**

- Testing = phát hiện defect + đánh giá chất lượng; gồm cả static và dynamic, cả verification và validation.
- Thuộc 9 test objective điển hình; objective thay đổi theo context (work product, test level, rủi ro, SDLC, kinh doanh).
- Loại ngay phương án "prove / ensure no defects", "test all combinations", "fix defects", "cause errors".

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
- Bẫy đổi chữ: đối chiếu yêu cầu pháp lý mà dùng chữ "validating" là sai, phải là "verifying" (giải thích đề mẫu D câu 1).
- "Giữ quan hệ tốt với developer" là việc nên làm nhưng không phải test objective (đề mẫu D câu 1).

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 1, C câu 1, D câu 1; dạng hay gặp: "Which ... is a typical / valid test objective?", ba phương án nhiễu dùng "prove / ensure no defects", đổi verify ↔ validate, "cause errors", "find and fix defects".

**Câu 1** (FL-1.1.1, K1)

Which of the following is a typical test objective?

a) To ensure that no defects remain in the test object after it is released

b) To provide information to stakeholders so that they can make informed decisions

c) To diagnose and remove the defects that caused the observed failures

d) To demonstrate that every combination of inputs has been tested

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: b**

- Vì sao đúng: "providing information to stakeholders to allow them to make informed decisions" nằm trong danh sách 9 test objective điển hình (syllabus 1.1.1).
- a) sai: testing không chứng minh được không còn defect (nguyên tắc 1, mục 1.3).
- c) sai: diagnose và remove defect là debugging, một hoạt động không phải test (mục 1.1.2, 1.2.1).
- d) sai: exhaustive testing là không thể (nguyên tắc 2, mục 1.3).
- Mẹo: phương án có "ensure no …", "every combination", "remove / fix" gần như luôn sai ở câu test objective.

</details>

**Câu 2** (FL-1.1.1, K1)

A tester checks that a payroll module calculates tax deductions as required by the national tax regulation, which is documented in the requirements specification.

Which typical test objective does this activity MOST directly address?

a) Validating that the test object works as expected by the stakeholders

b) Diagnosing the causes of failures in the tax calculation

c) Proving that the tax calculation contains no defects

d) Verifying that the test object complies with legal and regulatory requirements

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: d**

- Vì sao đúng: đối chiếu với quy định pháp lý đã viết thành yêu cầu là verification; "verifying that a test object complies with contractual, legal, and regulatory requirements" là một test objective điển hình (syllabus 1.1.1).
- a) sai: validation là đối chiếu với nhu cầu, mong đợi của stakeholder trong môi trường vận hành, không phải với yêu cầu đã đặc tả (mục 1.1); đây là bẫy đổi verify ↔ validate.
- b) sai: tìm nguyên nhân failure là debugging (mục 1.1.2).
- c) sai: testing không chứng minh được không còn defect (nguyên tắc 1).
- Mẹo: "documented / specified / regulation" → verify; "users' needs / expectations" → validate.

</details>

### FL-1.1.2 (K2) Differentiate testing from debugging — Phân biệt testing và debugging

**Tóm tắt 30 giây**

- Testing (dynamic) gây ra failure; testing (static) tìm thẳng defect; debugging tìm, phân tích và loại bỏ defect.
- Debugging sau dynamic testing: reproduction → diagnosis → fixing; sau static testing: chỉ cần loại bỏ defect.
- Sau khi sửa: confirmation testing (tốt nhất do người test ban đầu làm), có thể thêm regression testing.

```mermaid
flowchart LR
    DT["Dynamic testing"] -->|"gây ra"| F["Failure"]
    ST["Static testing"] -->|"tìm thẳng"| DF["Defect"]
    subgraph DBG["Debugging - không phải hoạt động test"]
        R["Reproduction: tái hiện failure"] --> D["Diagnosis: tìm defect"]
        D --> X["Fixing: sửa defect"]
    end
    F --> R
    DF -->|"bỏ qua tái hiện, chẩn đoán"| X
    X --> CT["Confirmation testing"]
    CT --> RT["Regression testing - nếu cần"]
```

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

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Tester thường hỗ trợ bước reproduction bằng log, video, dữ liệu test, nhưng diagnosis và fix là việc của developer.
- Trên Jira hay dùng trạng thái "Ready for retest" để báo tester làm confirmation testing.

**Thực tế hay gặp**

- Tester tự sửa code hoặc sửa dữ liệu để "qua test" rồi đóng bug: lẫn vai test và debug, mất dấu vết.
- Developer đóng bug ngay sau khi sửa mà không ai chạy lại test (bỏ qua confirmation testing).

**Lưu ý khi thi**

- Debugging sửa defect, không "sửa failure" (giải thích đề mẫu C câu 2).
- Debugging không phải hoạt động test (mục 1.2.1); câu hỏi về "phân tích và sửa nguyên nhân" → debugging (đề mẫu A câu bổ sung A1).
- Static testing không gây failure nên debugging sau static testing không có bước reproduction và diagnosis (mục 1.1.2).
- Confirmation testing nên do người đã chạy test ban đầu thực hiện (mục 1.1.2).
- Phương án gán tính chất cảm tính ("testing tiêu cực, debugging tích cực") là nhiễu, syllabus không phân biệt như vậy (đề mẫu C câu 2).

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: C câu 2, A câu bổ sung A1; dạng hay gặp: chọn phát biểu đúng nhất về khác biệt testing / debugging, hoặc cho một nhiệm vụ "analyze and fix" rồi hỏi đó là hoạt động gì.

**Câu 3** (FL-1.1.2, K2)

Which of the following statements correctly distinguishes testing from debugging?

a) Testing removes failures from the software, while debugging finds the defects that caused them

b) Debugging is a test activity that is performed as part of test execution

c) Dynamic testing can trigger failures caused by defects, while debugging finds, analyzes and removes the causes of these failures

d) Testing and debugging are the same activity, performed by different roles

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: c**

- Vì sao đúng: dynamic testing gây ra failure do defect; debugging tìm nguyên nhân (defect), phân tích và loại bỏ (syllabus 1.1.2).
- a) sai: đảo vai; testing không "removes failures", debugging mới loại bỏ defect; failure không phải thứ bị "sửa".
- b) sai: debugging là "non-testing activity" (mục 1.2.1), không thuộc test execution.
- d) sai: syllabus nói testing và debugging là hai hoạt động tách biệt (mục 1.1.2).
- Mẹo: chữ "removes / fixes" đi với debugging và đi với "defect", không bao giờ đi với "failure".

</details>

**Câu 4** (FL-1.1.2, K2)

During a code review, a reviewer notices that a loop counter is never initialized. The issue is reported to the developer.

Which of the following statements is TRUE?

a) Debugging consists only of removing the defect, because static testing finds defects directly and does not cause failures

b) The developer must first reproduce the failure, then diagnose the defect, and only then fix it

c) No debugging is needed, because a defect found in a review is not a real defect until it causes a failure

d) The reviewer should perform the debugging, because the reviewer found the defect

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: a**

- Vì sao đúng: khi static testing tìm ra defect, debugging chỉ là loại bỏ nó; không cần reproduction hay diagnosis vì static testing không gây failure (syllabus 1.1.2).
- b) sai: ba bước reproduction, diagnosis, fixing áp dụng khi dynamic testing gây ra failure.
- c) sai: defect là khiếm khuyết trong work product, tồn tại dù chưa gây failure; nhiều defect không bao giờ gây failure (mục 1.2.3) nhưng vẫn là defect.
- d) sai: syllabus không giao debugging cho người review; tìm defect (testing) và sửa defect (debugging) là hai hoạt động tách biệt.
- Mẹo: thấy "review / static analysis" trong câu hỏi → nghĩ ngay "không có failure, không cần reproduce".

</details>

### FL-1.2.1 (K2) Exemplify why testing is necessary — Vì sao cần test

**Tóm tắt 30 giây**

- Testing là một dạng quality control, giúp đạt test objective trong ràng buộc scope, thời gian, chất lượng, ngân sách.
- 4 đóng góp: phát hiện defect hiệu quả về chi phí; đánh giá trực tiếp chất lượng cho quyết định (vd release); đại diện gián tiếp cho người dùng; đáp ứng hợp đồng, pháp lý, quy định.
- Testing nâng chất lượng gián tiếp; người loại bỏ defect là debugging.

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
- Phương án nhiễu hay gặp: "tester có chứng chỉ thiết kế test tốt hơn", "tester tránh làm phiền developer" (đề mẫu A câu 2).

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 2, B câu 1; dạng hay gặp: "Which ... is an example of why testing is necessary / of test activities that contribute to success?", phương án đúng gắn với phát hiện defect sớm trong work product.

**Câu 5** (FL-1.2.1, K2)

Which of the following is the BEST example of how testing contributes to the success of a project?

a) Testers fix the defects they find, so that developers can focus on new features

b) Testers prove to the customer that no defects remain, so that acceptance testing can be skipped

c) Reviews of the requirements cause failures early, when they are cheaper to fix

d) Test results at the end of each iteration are used by the product owner when deciding whether to release

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: d**

- Vì sao đúng: testing đánh giá trực tiếp chất lượng test object, kết quả là đầu vào cho quyết định chuyển giai đoạn như quyết định release (syllabus 1.2.1).
- a) sai: sửa defect là debugging, không phải testing; testing chỉ góp phần gián tiếp vào chất lượng (mục 1.2.1).
- b) sai: không chứng minh được không còn defect (nguyên tắc 1); bỏ acceptance testing còn đi ngược nguyên tắc 7 (cần validation).
- c) sai: review là static testing, tìm defect chứ không gây failure (mục 1.1.2); đây là bẫy kinh điển "static + failure".
- Mẹo: câu nào ghép "review / static" với "failure" thì loại ngay.

</details>

**Câu 6** (FL-1.2.1, K2)

A team develops a hospital appointment application. Real patients and doctors cannot be involved in the project because of the high costs and their limited availability.

Which contribution of testing does this situation highlight MOST?

a) Testing provides a cost-effective means of removing defects from the code

b) Testers provide indirect representation of the users, ensuring that their understanding of users' needs is considered throughout the lifecycle

c) Testing replaces acceptance by real users, because testers know the users' needs better than the users themselves

d) Testing is required to meet contractual requirements with the hospital

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: b**

- Vì sao đúng: syllabus 1.2.1 nêu testing đại diện gián tiếp cho người dùng; lựa chọn thay thế là đưa nhóm người dùng đại diện vào dự án, thường không làm được vì chi phí cao và khó tìm người phù hợp, đúng tình huống đề cho.
- a) sai: testing phát hiện defect hiệu quả về chi phí, còn loại bỏ defect là debugging.
- c) sai: đại diện gián tiếp không thay thế acceptance testing; syllabus 2.2.1 nói acceptance testing lý tưởng do người dùng dự kiến thực hiện.
- d) sai: là một đóng góp có thật của testing, nhưng tình huống không nói gì về hợp đồng; câu hỏi "MOST" yêu cầu chọn ý khớp tình huống nhất.
- Mẹo: với câu "MOST", gạch chân dữ kiện trong tình huống (ở đây "users cannot be involved") rồi tìm phương án khớp đúng dữ kiện đó.

</details>

### FL-1.2.2 (K1) Recall the relation between testing and quality assurance — Testing và QA

**Tóm tắt 30 giây**

- Testing là một dạng chính của QC: hướng sản phẩm, khắc phục.
- QA: hướng quy trình, phòng ngừa, áp dụng cho cả quy trình dev và test, là trách nhiệm của mọi người.
- Test result: testing dùng để sửa defect; QA dùng để phản hồi quy trình chạy tốt đến đâu.

```mermaid
flowchart TB
    QA["QA: hướng quy trình, phòng ngừa, trách nhiệm của mọi người"]
    QC["QC: hướng sản phẩm, khắc phục"]
    QC --> T["Testing - dạng QC chính"]
    QC --> FM["Formal methods: model checking, proof of correctness"]
    QC --> SIM["Simulation"]
    QC --> PRO["Prototyping"]
    TR["Test results"] -->|"testing dùng để"| FIX["Sửa defect"]
    TR -->|"QA dùng để"| FB["Phản hồi quy trình dev và test chạy tốt đến đâu"]
```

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

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Nhiều công ty gọi tester là "QA" theo thói quen; công việc thực tế phần lớn là QC.
- QA đúng nghĩa thể hiện qua: quy trình review, definition of done, retrospective, audit quy trình.

**Thực tế hay gặp**

- Chức danh "QA Engineer" nhưng không ai lo cải tiến quy trình; lỗi lặp lại qua nhiều sprint vì chỉ sửa sản phẩm mà không sửa nguyên nhân.

**Lưu ý khi thi**

- Đi thi chọn theo syllabus: testing ≠ QA; testing là một dạng QC (mục 1.2.2), dù thực tế hay gọi tester là QA (đề mẫu A câu bổ sung A2 hỏi đúng tình huống "phòng test được gọi là phòng QA").
- "Testing = QC" cũng sai vì QC còn có formal methods, simulation, prototyping (giải thích đề mẫu B câu 2).
- "Testing là một phần của QA" và "QA là một phần của testing" đều sai (đề mẫu B câu 2).
- Cặp từ khóa: QA ↔ process, preventive, everyone; testing / QC ↔ product, corrective.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: B câu 2, A câu bổ sung A2; dạng hay gặp: chọn phát biểu đúng về quan hệ testing / QA / QC; nhiễu là các quan hệ bao hàm sai ("testing is part of QA", "testing is another name for QC").

**Câu 7** (FL-1.2.2, K1)

Which of the following statements about testing and quality assurance (QA) is TRUE?

a) Testing is process-oriented and preventive, while QA is product-oriented and corrective

b) Testing and quality control are two names for the same thing

c) QA is a process-oriented, preventive approach, and it is the responsibility of everyone on a project

d) QA applies to the development process, but not to the test process

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: c**

- Vì sao đúng: syllabus 1.2.2 mô tả QA là cách tiếp cận hướng quy trình, phòng ngừa, và là trách nhiệm của mọi người trong dự án.
- a) sai: đảo ngược hai cặp tính chất; testing mới là product-oriented, corrective.
- b) sai: testing là một dạng chính của QC; QC còn gồm formal methods, simulation, prototyping.
- d) sai: QA áp dụng cho cả quy trình phát triển và quy trình test.
- Mẹo: nhớ hai bộ ba "QA: process, preventive, everyone" và "testing: product, corrective, a form of QC".

</details>

**Câu 8** (FL-1.2.2, K1)

How are test results used in quality assurance (QA)?

a) To give feedback on the effectiveness of the development process and the test process

b) To fix the defects found in the test object

c) To decide which test cases should be removed from the regression test suite

d) To prove that the product meets all of its specified requirements

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: a**

- Vì sao đúng: syllabus 1.2.2 nói test results được cả QA và testing dùng; trong QA, chúng cung cấp phản hồi về mức độ quy trình dev và test đang chạy tốt.
- b) sai: đó là cách **testing** dùng test results (để sửa defect); bẫy đổi vai giữa QA và testing.
- c) sai: bảo trì regression suite là việc của testing, syllabus không gắn với QA.
- d) sai: testing không chứng minh được sản phẩm đúng hoàn toàn (nguyên tắc 1).
- Mẹo: QA luôn quay về "process"; phương án nào nói về sản phẩm, defect cụ thể thì không phải QA.

</details>

### FL-1.2.3 (K2) Distinguish between root cause, error, defect, and failure — Root cause, error, defect, failure

**Tóm tắt 30 giây**

- Root cause (vì sao người làm sai) → error (người làm sai) → defect (nằm trong work product) → có thể gây failure (hệ thống chạy sai).
- Không phải defect nào cũng gây failure; failure cũng có thể do môi trường (bức xạ, từ trường).
- Hậu quả kinh doanh (bị phạt, mất khách) không phải failure.

```mermaid
flowchart LR
    RC["Root cause: áp lực thời gian, mệt, thiếu đào tạo"] --> E["Error / mistake: con người làm sai"]
    E --> D["Defect / fault / bug: nằm trong tài liệu, code, build file"]
    D -->|"khi được thực thi, có thể"| F["Failure: hệ thống làm sai khi chạy"]
    ENV["Điều kiện môi trường: bức xạ, từ trường"] -->|"có thể gây"| F
    D -->|"defect ở work product sớm"| D2["Defect ở work product sau"]
```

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

| Khâu | Ví dụ | Câu hỏi nhận diện |
|---|---|---|
| Root cause | Developer bị giao 3 task gấp cùng lúc | Vì sao người đó làm sai? |
| Error | Developer nhớ nhầm giới hạn tuổi là 16 | Ai làm sai, làm sai gì? |
| Defect | Code ghi điều kiện tuổi lớn hơn hoặc bằng 16 | Cái sai nằm ở đâu trong sản phẩm? |
| Failure | Người dùng 17 tuổi đăng ký thành công | Khi chạy, hệ thống làm sai gì? |

- Mẹo phân biệt: error ở người, defect ở sản phẩm, failure ở lúc chạy, root cause ở "vì sao người đó làm sai".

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
- Thiết kế giao diện sai là defect (nằm trong work product), không phải error (giải thích đề mẫu D câu 2).

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: D câu 2, A câu bổ sung A3; dạng hay gặp: tình huống dài có người mệt / bị ép thời gian, sản phẩm sai, hậu quả kinh doanh; hỏi một chi tiết là root cause, error, defect hay failure.

**Câu 9** (FL-1.2.3, K2)

A business analyst who was assigned to three projects at the same time misread the pricing policy. She wrote in the requirements specification that free shipping applies to orders "over 500,000 VND" instead of "from 500,000 VND". The developer implemented the requirement exactly as written. During acceptance testing, an order of exactly 500,000 VND was charged a shipping fee.

Which of the following is a defect?

a) The assignment of the business analyst to three projects at the same time

b) The shipping fee being charged for the order of exactly 500,000 VND

c) The business analyst misreading the pricing policy

d) The statement "over 500,000 VND" in the requirements specification

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: d**

- Vì sao đúng: defect là khiếm khuyết nằm trong work product; câu chữ sai trong requirements specification là defect trong tài liệu (syllabus 1.2.3). Code làm đúng theo tài liệu sai nên cũng chứa defect (defect ở work product sớm kéo theo defect ở work product sau), nhưng phương án này không có trong lựa chọn.
- a) sai: làm cùng lúc ba dự án là tình huống dẫn tới error, tức root cause.
- b) sai: thu phí ship khi chạy hệ thống là hiện tượng quan sát được, tức failure.
- c) sai: đọc nhầm chính sách là hành động sai của con người, tức error.
- Mẹo: hỏi "cái sai này có thể mở file ra chỉ vào được không?"; chỉ vào được → defect.

</details>

**Câu 10** (FL-1.2.3, K2)

Which of the following statements about errors, defects, failures and root causes is TRUE?

a) Every defect in the code will result in a failure when the code is executed

b) A defect in a requirements specification, if undetected, can lead to defects in work products created later, such as the code

c) Failures can only be caused by defects that were introduced by human errors

d) Root cause analysis is performed to identify the person who made the error

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: b**

- Vì sao đúng: syllabus 1.2.3 nói defect trong work product sinh ra sớm trong SDLC, nếu không được phát hiện, thường dẫn tới work product sai ở giai đoạn sau.
- a) sai: có defect luôn gây failure, có defect chỉ gây failure trong điều kiện riêng, có defect không bao giờ gây failure.
- c) sai: failure còn có thể do điều kiện môi trường như bức xạ, từ trường.
- d) sai: root cause là lý do gốc (vd tình huống dẫn tới error); RCA nhằm ngăn hoặc giảm failure, defect tương tự, không nhằm tìm người để quy lỗi.
- Mẹo: phương án có "every", "only", "always" ở chủ đề này thường sai.

</details>

### FL-1.3.1 (K2) Explain the seven testing principles — 7 nguyên tắc kiểm thử

**Tóm tắt 30 giây**

- Bảy nguyên tắc: presence not absence · exhaustive impossible · early testing · defects cluster · tests wear out · context dependent · absence-of-defects fallacy.
- Đề cho tình huống → chọn nguyên tắc, hoặc cho nguyên tắc → chọn cách áp dụng.
- Cặp dễ nhầm: 1 với 7, 2 với 5.

**Lý thuyết** (theo syllabus mục 1.3)

| # | Nguyên tắc | Ý nghĩa (diễn giải) | Ví dụ tự đặt | Từ khóa đề |
|---|---|---|---|---|
| 1 | Testing shows the presence, not the absence of defects | Test chứng minh có defect, không chứng minh được không còn defect; test giảm xác suất defect còn sót | 500 test pass vẫn không cho phép khẳng định app không còn bug | "prove no defects", "correctness" |
| 2 | Exhaustive testing is impossible | Không test hết mọi thứ được (trừ trường hợp tầm thường); dùng test technique, test case prioritization, risk-based testing để tập trung | Ô số tiền từ 1 đến 1.000.000.000 có hàng tỷ giá trị; dùng EP, BVA chọn vài giá trị đại diện | "all combinations", "every input" |
| 3 | Early testing saves time and money | Loại defect sớm thì không sinh defect ở work product phái sinh; giảm cost of quality; bắt đầu cả static lẫn dynamic testing càng sớm càng tốt | Review user story phát hiện thiếu hạn mức chuyển tiền trước khi code | "early", "derived work products", "cost of quality" |
| 4 | Defects cluster together | Một số ít component chứa phần lớn defect hoặc gây phần lớn failure (minh họa nguyên lý Pareto); cụm defect dự đoán và thực tế là đầu vào cho risk-based testing | 80 % bug sprint trước nằm ở module thanh toán, sprint này dồn thêm test vào đó | "small number of components", "Pareto" |
| 5 | Tests wear out | Lặp lại cùng bộ test nhiều lần thì càng khó tìm defect mới; cần sửa test, đổi test data, viết test mới; riêng automated regression testing thì lặp lại có lợi | Bộ regression 200 case chạy 10 sprint không tìm thêm bug, cần thêm case và đổi dữ liệu | "same tests repeated", "no new defects" |
| 6 | Testing is context dependent | Không có cách test duy nhất áp dụng cho mọi nơi | App game và phần mềm máy thở không thể test cùng một cách | "different contexts", "no single approach" |
| 7 | Absence-of-defects fallacy | Ngộ nhận khi nghĩ verification bảo đảm hệ thống thành công; test hết yêu cầu, sửa hết defect vẫn có thể làm ra hệ thống không đáp ứng nhu cầu người dùng; cần cả validation | App đặt xe đúng 100 % spec nhưng quy trình rườm rà, người dùng bỏ sang app khác | "users' needs", "all defects fixed but" |

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Định kỳ dọn bộ regression: bỏ case trùng, thêm case cho bug vừa lọt, đổi test data (chống tests wear out).
- Dùng thống kê defect theo module trong bug tracker để chọn chỗ test kỹ (defects cluster together).
- Tên cũ của nguyên tắc 5: tài liệu cũ hay gọi là "pesticide paradox". Đã kiểm: syllabus v4.0.1 không dùng chữ này mà gọi "Tests wear out", vẫn dẫn nguồn Beizer 1990. Tên "pesticide paradox" còn gặp nhiều trong tài liệu và bộ câu hỏi luyện cũ, vd bài của ASTQB (https://astqb.org/istqb-foundation-level-seven-testing-principles/). Kết luận: hai tên chỉ cùng một nguyên tắc; đi thi chọn "Tests wear out".

**Thực tế hay gặp**

- Báo cáo "đã test 100 %, không còn bug" gửi khách hàng: vi phạm nguyên tắc 1.
- Đội chỉ test theo spec, không ai thử như người dùng thật: rơi vào absence-of-defects fallacy.

**Lưu ý khi thi**

- Cặp dễ nhầm:
  - nguyên tắc 1 (không chứng minh được hết defect) và nguyên tắc 7 (hết defect vẫn có thể thất bại vì không đúng nhu cầu);
  - nguyên tắc 2 (không test hết input) và nguyên tắc 5 (test cũ lặp lại mất tác dụng).
- Từ khóa → nguyên tắc: "repeated / same tests / no new defects" → 5; "small number of components / Pareto" → 4; "all combinations" → 2; "users' needs dù không còn defect" → 7 (mục 1.3).
- Cách áp dụng nguyên tắc 7 là validation (acceptance testing với người dùng), không phải "bảo đảm không còn defect" (giải thích đề mẫu C câu 3).
- Cách áp dụng nguyên tắc 2 là dùng test technique như EP, BVA để chọn mẫu (đề mẫu B câu 3).
- Test condition giữ nguyên nhưng test case, test data thay đổi mỗi lần là cách xử lý nguyên tắc 5 (đề mẫu D câu 3).

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 3, B câu 3, C câu 3, D câu 3 (có ở cả 4 đề); dạng hay gặp: cho tình huống rồi hỏi nguyên tắc nào giải thích, hoặc cho nguyên tắc rồi hỏi cách áp dụng đúng.

**Câu 11** (FL-1.3.1, K2)

Which of the following statements about the testing principles is TRUE?

a) Because exhaustive testing is impossible, testing can prove the absence of defects only for the most critical components

b) Because tests wear out, automated regression tests should never be repeated without being modified

c) Because defects cluster together, predicted and observed defect clusters are an important input for risk-based testing

d) Because early testing saves time and money, dynamic testing should always start before static testing

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: c**

- Vì sao đúng: syllabus 1.3 (nguyên tắc 4) nói cụm defect dự đoán và cụm defect quan sát được khi test hoặc vận hành là đầu vào quan trọng cho risk-based testing.
- a) sai: testing không chứng minh được không còn defect ở bất kỳ component nào (nguyên tắc 1); nguyên tắc 2 dẫn tới việc tập trung nỗ lực bằng technique, prioritization, risk-based testing.
- b) sai: syllabus nói lặp lại cùng test có thể có lợi, vd automated regression testing.
- d) sai: nguyên tắc 3 yêu cầu bắt đầu **cả** static và dynamic testing càng sớm càng tốt; không có thứ tự "dynamic trước static".
- Mẹo: mỗi phương án ghép "nguyên tắc + hệ quả"; kiểm hệ quả có đúng syllabus không, đừng chỉ nhìn tên nguyên tắc.

</details>

**Câu 12** (FL-1.3.1, K2)

A ticket booking system passed all system tests. All defects found were fixed, and the system conforms fully to its specified requirements. After go-live, most customers abandon the booking process because it requires many more steps than competitors' applications.

Which testing principle does this situation illustrate BEST?

a) Absence-of-defects fallacy

b) Testing shows the presence, not the absence of defects

c) Testing is context dependent

d) Exhaustive testing is impossible

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: a**

- Vì sao đúng: hệ thống được verify đầy đủ, sửa hết defect, nhưng vẫn không đáp ứng nhu cầu người dùng và kém hơn đối thủ; đó đúng là absence-of-defects fallacy, cần thêm validation (syllabus 1.3, nguyên tắc 7).
- b) sai: nguyên tắc 1 nói về defect có thể còn sót mà chưa tìm ra; tình huống không nói có defect sót, vấn đề nằm ở chỗ yêu cầu không khớp nhu cầu.
- c) sai: tình huống không so sánh cách test giữa các context khác nhau.
- d) sai: tình huống không nói về số lượng input hay tổ hợp không test hết.
- Mẹo: "conforms to requirements / all defects fixed" + "users unhappy / competitors" → nguyên tắc 7.

</details>

### FL-1.4.1 (K2) Explain the different test activities and related tasks — Hoạt động test và nhiệm vụ

**Tóm tắt 30 giây**

- 7 nhóm hoạt động: planning, monitoring và control, analysis, design, implementation, execution, completion.
- Analysis = "test cái gì" (test condition); design = "test thế nào" (test case, coverage item).
- "Requirements" (test data / environment requirements) thuộc design; dữ liệu, môi trường thật thuộc implementation.

```mermaid
flowchart LR
    P["Test planning"] --> A["Test analysis: test cái gì"]
    A --> D["Test design: test thế nào"]
    D --> I["Test implementation: chuẩn bị để chạy"]
    I --> E["Test execution: chạy và so kết quả"]
    E --> C["Test completion: tổng kết ở mốc dự án"]
    MC["Test monitoring và test control: theo dõi suốt quá trình"] -.-> A
    MC -.-> D
    MC -.-> I
    MC -.-> E
```

Các hoạt động nhìn như tuần tự nhưng thường lặp hoặc song song (mục 1.4.1).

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
- BVA và EP hay dùng nhất ở test analysis và test design (đề mẫu C câu 4).

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 4, B câu 4, C câu 4, D câu 4 (có ở cả 4 đề); dạng hay gặp: cho một nhiệm vụ hỏi thuộc hoạt động nào, hoặc ghép 4 nhiệm vụ với 4 hoạt động.

**Câu 13** (FL-1.4.1, K2)

A team is testing a new loan calculation feature.

Which of the following tasks is part of test implementation?

a) Defining the test data requirements for the boundary values of the loan amount

b) Building the test environment and verifying that it is set up correctly

c) Evaluating the user stories to assess their testability

d) Comparing the actual results with the expected results and logging the test results

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: b**

- Vì sao đúng: syllabus 1.4.1 xếp việc dựng test environment và kiểm nó được thiết lập đúng vào test implementation.
- a) sai: định nghĩa test data **requirements** thuộc test design; tạo test data thật mới thuộc implementation.
- c) sai: đánh giá test basis để tìm defect và đánh giá testability thuộc test analysis.
- d) sai: so actual với expected và ghi log thuộc test execution.
- Mẹo: design "thiết kế môi trường", implementation "dựng và kiểm môi trường"; chữ "requirements" kéo về design.

</details>

**Câu 14** (FL-1.4.1, K2)

Which tasks (1-4) belong to which test activities (A-D)?

1. Identifying coverage items that guide the specification of test case inputs
2. Archiving testware that may be useful in future iterations
3. Defining and prioritizing test conditions, taking the related risks into account
4. Checking actual test progress against the test plan

A. Test analysis
B. Test design
C. Test monitoring
D. Test completion

a) 1A, 2D, 3B, 4C

b) 1B, 2C, 3A, 4D

c) 1A, 2C, 3B, 4D

d) 1B, 2D, 3A, 4C

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: d**

- Vì sao đúng (syllabus 1.4.1):
  - 1 → test design: xác định coverage item để dẫn hướng input của test case.
  - 2 → test completion: nhận diện và lưu trữ, bàn giao testware có ích về sau.
  - 3 → test analysis: định nghĩa và ưu tiên test condition theo rủi ro.
  - 4 → test monitoring: so tiến độ thực tế với kế hoạch.
- a) sai: đảo 1 và 3; coverage item thuộc design, test condition thuộc analysis.
- b) sai: lưu trữ testware không phải monitoring; so tiến độ không phải completion.
- c) sai: sai cả bốn cặp.
- Mẹo: với câu ghép, chốt trước 1–2 cặp chắc chắn nhất (ở đây 3A và 4C) rồi loại phương án; thường chỉ còn một.

</details>

### FL-1.4.2 (K2) Explain the impact of context on the test process — Ảnh hưởng của context

**Tóm tắt 30 giây**

- Testing không làm tách biệt; do stakeholder tài trợ để đáp ứng nhu cầu kinh doanh của họ.
- 8 nhóm yếu tố context: stakeholders, team members, business domain, technical factors, project constraints, organizational factors, SDLC, tools.
- Context tác động tới test strategy, technique, mức automation, coverage yêu cầu, độ chi tiết testware, cách báo cáo.

```mermaid
flowchart LR
    subgraph CTX["Yếu tố context"]
        S["Stakeholders"]
        TM["Team members"]
        BD["Business domain"]
        TF["Technical factors"]
        PC["Project constraints"]
        OF["Organizational factors"]
        SD["SDLC"]
        TL["Tools"]
    end
    CTX --> OUT["Test strategy · test technique · mức automation · coverage yêu cầu · độ chi tiết testware · test reporting"]
```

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

| | Startup app mạng xã hội | Ngân hàng làm core banking |
|---|---|---|
| Business domain | Rủi ro thấp, time to market gấp | Quy định chặt, rủi ro cao |
| Testware | Nhẹ, checklist, exploratory nhiều | Test plan chi tiết, traceability đầy đủ cho audit |
| Coverage yêu cầu | Vừa phải, tập trung luồng chính | Cao, có tiêu chí đo được |
| Automation | Chủ yếu ở API | Regression lớn, chạy định kỳ |

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Khi vào dự án mới, hỏi trước: ngành gì, có quy định gì, đội có ai, công cụ gì, deadline thế nào; rồi mới chọn cách test.
- Mang nguyên quy trình của dự án cũ sang dự án mới thường thất bại vì context khác.

**Thực tế hay gặp**

- Áp test plan dày 50 trang của dự án waterfall vào đội Scrum 5 người: không ai đọc, không cập nhật.

**Lưu ý khi thi**

- Đối chiếu từng phương án với 8 nhóm yếu tố của mục 1.4.2; yếu tố không thuộc dự án, không liên quan người làm test (marketing, người dùng cuối nói chung) thường là bẫy (đề mẫu B câu 5).
- Theo giải thích đề mẫu A câu 5: SDLC, product risk, yêu cầu quy định là yếu tố đáng kể; số defect dự án trước và cách dựng test environment thì không.
- Liên hệ nguyên tắc 6 "testing is context dependent" (mục 1.3).

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 5, B câu 5; dạng hay gặp: cho danh sách yếu tố, chọn yếu tố có ảnh hưởng ĐÁNG KỂ / MOST likely tới cách test; từ khóa "SIGNIFICANT influence", "MOST likely to impact".

**Câu 15** (FL-1.4.2, K2)

Which of the following factors is MOST likely to influence the required level of test coverage for a test object?

a) The previous experience of the marketing team with similar products

b) The ongoing renovation of the office where the testers work

c) The test object is part of a medical device that is subject to specific legal regulations

d) The number of test cases executed in a previous, unrelated project

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: c**

- Vì sao đúng: business domain (độ quan trọng của test object, quy định pháp lý riêng) là yếu tố context trong syllabus 1.4.2, và mức coverage yêu cầu là một trong những thứ chịu tác động.
- a) sai: kinh nghiệm của đội marketing không thuộc team members làm test hay stakeholder có yêu cầu với testing.
- b) sai: không thuộc nhóm yếu tố nào của 1.4.2 và không liên quan tới mức coverage.
- d) sai: số liệu của dự án không liên quan không phản ánh rủi ro hay yêu cầu của test object hiện tại.
- Mẹo: hỏi "yếu tố này có nằm trong 8 nhóm của 1.4.2 và gắn với dự án đang test không?"; không thì loại.

</details>

**Câu 16** (FL-1.4.2, K2)

A test team moves from developing a social media application with a short time to market to developing a core banking system that is subject to strict regulation.

Which change in the test process is MOST likely?

a) Less detailed testware, because regulators prefer brief documentation

b) A higher required level of coverage and more detailed, traceable testware

c) Elimination of test automation, because regulated systems must be tested manually

d) No change, because the test process does not depend on the business domain

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: b**

- Vì sao đúng: business domain đổi (độ quan trọng cao, quy định pháp lý) tác động tới mức coverage yêu cầu và độ chi tiết testware (syllabus 1.4.2); traceability tốt còn hỗ trợ audit (mục 1.4.4).
- a) sai: hướng ngược lại; context có quy định chặt thường cần testware chi tiết hơn.
- c) sai: syllabus không nói hệ thống có quy định phải test thủ công; context ảnh hưởng **mức độ** automation, không loại bỏ nó.
- d) sai: mâu thuẫn trực tiếp với 1.4.2 và nguyên tắc 6 "testing is context dependent".
- Mẹo: phương án "no change" hoặc "eliminate" ở câu context gần như luôn sai.

</details>

### FL-1.4.3 (K2) Differentiate the testware that supports the test activities — Testware theo hoạt động

**Tóm tắt 30 giây**

- Mỗi hoạt động test sinh testware riêng; configuration management giữ chúng nhất quán.
- Analysis → test condition; design → test case, test charter, coverage item, data / environment requirements; implementation → procedure, script, suite, test data, schedule, environment item.
- Execution → test log, defect report; completion → completion report, lessons learned, change request.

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

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Test case, test suite lưu trong công cụ quản lý test (TestRail, Xray, Zephyr) hoặc ngay trong repo code nếu là automation.
- Test plan trong Agile thường là một trang Confluence ngắn; risk register có khi chỉ là một bảng.

**Thực tế hay gặp**

- Testware không được quản lý phiên bản: test case cũ không khớp tính năng mới, script tự động hỏng không ai biết.

**Lưu ý khi thi**

- Bẫy cặp "requirements ↔ thực thể": test data requirements, test environment requirements thuộc design; test data, test environment item thuộc implementation (mục 1.4.3).
- Test charter thuộc design (đề mẫu A câu bổ sung A4); test condition thuộc analysis; test execution schedule thuộc implementation.
- Defect report xuất hiện ở hai nơi: analysis (defect trong test basis) và execution (mục 1.4.3).
- Change request thuộc completion.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: C câu 5, D câu 5, A câu bổ sung A4; dạng hay gặp: ghép 4 testware với 4 hoạt động, chọn testware sinh ra từ một hoạt động (có thể "Select TWO"), hoặc cho một test charter hỏi hoạt động nào tạo ra.

**Câu 17** (FL-1.4.3, K2)

Which of the following work products is produced during test design?

a) Test environment requirements

b) Test execution schedule

c) Prioritized test conditions

d) Test logs

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: a**

- Vì sao đúng: syllabus 1.4.3 liệt kê test environment requirements là work product của test design (cùng test case, test charter, coverage item, test data requirements).
- b) sai: test execution schedule thuộc test implementation.
- c) sai: test condition (có ưu tiên) thuộc test analysis.
- d) sai: test log thuộc test execution.
- Mẹo: chữ "requirements" trong tên testware (data / environment requirements) → design.

</details>

**Câu 18** (FL-1.4.3, K2)

Which TWO of the following work products are typically produced during test implementation?

a) Coverage items derived using equivalence partitioning

b) Stubs and drivers needed to run the component integration tests

c) A risk register with the likelihood and impact of each risk

d) Manual and automated test scripts

e) Documented lessons learned from the release

Select TWO options.

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: b, d**

- Vì sao đúng: syllabus 1.4.3 xếp test environment item (vd stub, driver, simulator, service virtualization) và test script thủ công, tự động vào work product của test implementation.
- a) sai: coverage item thuộc test design.
- c) sai: risk register thuộc test planning.
- e) sai: lessons learned thuộc test completion.
- Mẹo: implementation = "mọi thứ cần có trong tay để bấm chạy": script, data, suite, schedule, môi trường.

</details>

### FL-1.4.4 (K2) Explain the value of maintaining traceability — Giá trị của traceability

**Tóm tắt 30 giây**

- Traceability nối test basis ↔ testware (test condition, risk, test case) ↔ test result ↔ defect.
- Giá trị chính: đánh giá coverage (KPI), residual risk, impact của thay đổi, audit và IT governance, báo cáo dễ hiểu.
- Không dùng để đánh giá cá nhân tester.

```mermaid
flowchart LR
    TB["Test basis: requirement, user story"] <--> TC["Test condition, risk"]
    TC <--> CASE["Test case"]
    CASE <--> RES["Test result"]
    RES <--> DEF["Defect"]
```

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

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Gắn test case với user story bằng link trong Jira / Xray, hoặc tag ID requirement vào tên test automation (vd `@REQ-02`).
- Trước khi release, lọc requirement chưa có test hoặc test còn fail để báo rủi ro.

**Thực tế hay gặp**

- RTM chỉ làm một lần lúc đầu dự án rồi bỏ, requirement thay đổi nhưng ma trận không cập nhật.

**Lưu ý khi thi**

- Phương án đúng thường nói về: coverage, residual risk, impact analysis của thay đổi, audit, báo cáo dễ hiểu (mục 1.4.4).
- Traceability không dùng để đánh giá cá nhân tester (đề mẫu B câu 6 dùng làm nhiễu).
- Residual risk cần trace tất cả risk với test result, không chỉ những risk đã giảm (giải thích đề mẫu B câu 6).
- Impact analysis giúp chọn test case cho regression là ví dụ tốt về giá trị traceability (đề mẫu A câu bổ sung A5).

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: B câu 6, A câu bổ sung A5; dạng hay gặp: chọn ví dụ đúng / tốt nhất về giá trị của traceability; nhiễu là trace để đánh giá người, hoặc trace thiếu (chỉ một phần risk).

**Câu 19** (FL-1.4.4, K2)

Late in a release, the product owner changes the rule for calculating loyalty points. The team maintains traceability between user stories, test cases, test results and defects.

Which of the following BEST describes how traceability helps the team in this situation?

a) It guarantees that the change will not introduce new defects

b) It shows which tester designed each test case, so that this tester can update the tests

c) It allows the team to determine the impact of the change, e.g., which test cases are linked to the changed user story and need to be updated and re-run

d) It removes the need for regression testing, because only the test cases linked to the changed user story can be affected

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: c**

- Vì sao đúng: syllabus 1.4.4 nói traceability tốt giúp xác định impact của thay đổi.
- a) sai: không công cụ, kỹ thuật nào bảo đảm không có defect mới (nguyên tắc 1).
- b) sai: syllabus không nêu mục đích trace tới người làm; giá trị của traceability nằm ở coverage, risk, impact, audit, báo cáo.
- d) sai: thay đổi có thể gây hậu quả ở component khác, hệ thống khác (mục 2.2.3); traceability hỗ trợ chọn phạm vi regression chứ không thay thế regression.
- Mẹo: "guarantee", "removes the need" là từ tuyệt đối, thường là nhiễu.

</details>

**Câu 20** (FL-1.4.4, K2)

Which of the following is NOT a benefit of good traceability according to the syllabus?

a) It supports the evaluation of coverage, so coverage criteria can be used as key performance indicators

b) It enables the test manager to evaluate the individual performance of each tester

c) It facilitates audits and helps meet IT governance criteria

d) It makes test progress reports more understandable by including the status of test basis elements

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: b**

- Vì sao đúng (là phương án KHÔNG phải lợi ích): syllabus 1.4.4 không nêu việc đánh giá cá nhân tester; đây là cách dùng sai của traceability.
- a) là lợi ích: traceability chính xác hỗ trợ đánh giá coverage; coverage criteria có thể làm KPI.
- c) là lợi ích: hỗ trợ audit, đáp ứng tiêu chí IT governance.
- d) là lợi ích: báo cáo dễ hiểu hơn nhờ trạng thái từng phần tử test basis.
- Mẹo: câu "NOT" thì đánh dấu đúng / sai cho từng phương án theo syllabus; phương án duy nhất không có trong syllabus là đáp án.

</details>

### FL-1.4.5 (K2) Compare the different roles in testing — Các vai trò trong testing

**Tóm tắt 30 giây**

- Hai vai trò chính: test management role và testing role.
- Management ↔ planning, monitoring, control, completion; testing ↔ analysis, design, implementation, execution.
- Vai trò không phải chức danh; một người có thể giữ cả hai; trong Agile, đội tự làm một phần việc test management.

```mermaid
flowchart LR
    subgraph TMR["Test management role: chịu trách nhiệm toàn bộ test process, đội test, dẫn dắt"]
        P["Test planning"]
        MC["Test monitoring và control"]
        C["Test completion"]
    end
    subgraph TR["Testing role: chịu trách nhiệm khía cạnh kỹ thuật"]
        A["Test analysis"]
        D["Test design"]
        I["Test implementation"]
        E["Test execution"]
    end
```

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

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Ở đội nhỏ, senior tester thường kiêm luôn test lead: vừa viết test, vừa lập kế hoạch, báo cáo.
- Nhiều công ty không có chức danh test manager; Scrum Master hoặc dev lead lo phần theo dõi tiến độ test.

**Thực tế hay gặp**

- Không ai nhận vai trò test management: không có exit criteria, không ai viết báo cáo cuối, release theo cảm tính.

**Lưu ý khi thi**

- Thuộc lòng cặp 4–4: management ↔ planning, monitoring, control, completion; testing ↔ analysis, design, implementation, execution (mục 1.4.5).
- Test completion report là đầu ra của completion → management role (giải thích đề mẫu D câu 6).
- "Role" khác "job title": phương án nói chỉ test manager mới được làm test management là sai.
- Việc của vai trò khác ngoài testing (quản lý product backlog, thiết kế giải pháp) là nhiễu (đề mẫu A câu 6).

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 6, C câu 6, D câu 6; dạng hay gặp: chọn nhiệm vụ thuộc một vai trò (có thể "Select TWO"), hoặc chọn phát biểu đúng về vai trò, nhất là trong Agile.

**Câu 21** (FL-1.4.5, K2)

Which of the following tasks is MOST likely performed by someone in the test management role?

a) Creating the test data needed for the test cases

b) Deriving test cases from the prioritized test conditions

c) Running the automated test scripts and logging the results

d) Deciding on corrective actions when test progress deviates from the plan

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: d**

- Vì sao đúng: quyết định hành động khi tiến độ lệch kế hoạch là test control; test management role tập trung vào planning, monitoring, control, completion (syllabus 1.4.5, 1.4.1).
- a) sai: tạo test data là test implementation → testing role.
- b) sai: ra test case từ test condition là test design → testing role.
- c) sai: chạy script và ghi log là test execution → testing role.
- Mẹo: xác định nhiệm vụ thuộc hoạt động nào trước, rồi tra cặp 4–4.

</details>

**Câu 22** (FL-1.4.5, K2)

Which of the following statements about roles in testing is TRUE?

a) In Agile software development, some test management tasks may be handled by the Agile team itself

b) The test management role can only be performed by a person with the job title "test manager"

c) One person cannot take on both the testing role and the test management role at the same time

d) The testing role is mainly focused on test planning and test completion

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: a**

- Vì sao đúng: syllabus 1.4.5 nêu trong Agile, một số việc test management có thể do Agile team đảm nhận; việc xuyên nhiều đội do test manager ngoài đội làm.
- b) sai: test management role có thể do team leader, test manager, development manager… đảm nhận.
- c) sai: syllabus nói một người có thể giữ cả hai vai trò cùng lúc.
- d) sai: planning và completion thuộc test management role; testing role tập trung analysis, design, implementation, execution.
- Mẹo: "only", "cannot" về vai trò là dấu hiệu nhầm vai trò với chức danh.

</details>

### FL-1.5.1 (K2) Give examples of the generic skills required for testing — Kỹ năng chung của tester

**Tóm tắt 30 giây**

- Kỹ năng chung: testing knowledge; tỉ mỉ, tò mò, có phương pháp; giao tiếp, lắng nghe, làm việc nhóm; tư duy phân tích, phản biện, sáng tạo; technical knowledge; domain knowledge.
- Mục đích: testing knowledge, analytical / critical thinking → effectiveness; technical knowledge → efficiency; domain knowledge → hiểu và trao đổi với người dùng, nghiệp vụ.
- Tester hay mang tin xấu nên phải truyền đạt defect, failure một cách xây dựng.

**Lý thuyết** (theo syllabus mục 1.5 và 1.5.1)

- Skill: khả năng làm tốt một việc, đến từ kiến thức, thực hành và năng khiếu.
- Kỹ năng chung đặc biệt quan trọng với tester (kèm mục đích):

| Kỹ năng | Mục đích theo syllabus |
|---|---|
| Testing knowledge | Tăng effectiveness, vd dùng test technique |
| Thoroughness, carefulness, curiosity, attention to details, being methodical | Tìm defect, nhất là defect khó |
| Good communication, active listening, being a team player | Làm việc với mọi stakeholder, truyền đạt, báo cáo và trao đổi về defect |
| Analytical thinking, critical thinking, creativity | Tăng effectiveness |
| Technical knowledge | Tăng efficiency, vd dùng test tool phù hợp |
| Domain knowledge | Hiểu và trao đổi với người dùng cuối, đại diện nghiệp vụ |

- Tester hay là người mang tin xấu; kết quả test dễ bị xem là chê sản phẩm và tác giả; confirmation bias khiến người ta khó chấp nhận thông tin trái niềm tin; vì vậy cần truyền đạt defect, failure một cách xây dựng.

**Giải thích và ví dụ**

- Tester từng làm kế toán test phần mềm kế toán: domain knowledge giúp nhận ra quy tắc hạch toán sai.
- Viết bug report "Màn hình X hiển thị số dư âm khi…" thay vì "Code của anh A lại sai": giao tiếp xây dựng.

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Học nghiệp vụ trước khi test (đọc quy định, hỏi BA) thường giúp tìm bug quan trọng hơn là học thêm công cụ.
- Viết bug report trung lập: bước tái hiện, kết quả thực tế, kết quả mong đợi, bằng chứng; không đổ lỗi.

**Thực tế hay gặp**

- Tester báo lỗi kiểu "lại sai nữa à" trên kênh chung, dev phản ứng, quan hệ đội căng thẳng.

**Lưu ý khi thi**

- Phân biệt mục đích: testing knowledge, analytical / critical thinking → effectiveness; technical knowledge → efficiency (mục 1.5.1).
- Việc của vai trò khác (product vision, lập kế hoạch đội) không phải kỹ năng chung của tester (giải thích đề mẫu A câu 7).
- Kỹ năng phải gắn với công việc test; quan hệ cá nhân (cùng sở thích) không phải generic skill (giải thích đề mẫu B câu 7).

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 7, B câu 7; dạng hay gặp: cho danh sách i–v chọn kỹ năng quan trọng nhất, hoặc chọn ví dụ tester dùng kỹ năng chung; nhiễu là việc của vai trò khác và quan hệ cá nhân.

**Câu 23** (FL-1.5.1, K2)

Which of the following is the BEST example of a tester applying a generic skill required for testing?

a) A tester goes to the same gym as the lead developer, so the developer accepts the tester's defect reports more easily

b) A tester takes over the product owner's responsibility of creating the product vision

c) A tester who previously worked as an insurance claims handler uses this experience to understand claim rules and discuss them with business representatives

d) A tester stops reporting minor defects to avoid being seen as the bearer of bad news

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: c**

- Vì sao đúng: domain knowledge giúp hiểu và trao đổi với người dùng cuối, đại diện nghiệp vụ (syllabus 1.5.1).
- a) sai: quan hệ cá nhân không phải kỹ năng chung của tester; defect report cần được chấp nhận vì nội dung, không vì quen biết.
- b) sai: tạo product vision là việc của vai trò khác (product owner), không phải kỹ năng của tester.
- d) sai: ngược với tinh thần syllabus; tester cần **truyền đạt** defect một cách xây dựng, không giấu defect.
- Mẹo: kỹ năng đúng phải phục vụ việc test; loại phương án mượn việc của vai trò khác hoặc dựa vào quan hệ riêng.

</details>

**Câu 24** (FL-1.5.1, K2)

Which of the following BEST explains why communication skills are crucial for testers?

a) Testers are responsible for writing all of the project documentation

b) Reported test results can be taken as criticism of the product and of the person who built it, and confirmation bias can make such news hard to accept

c) Testers must convince the developers to fix defects in the order preferred by the testers

d) Good verbal communication allows testers to avoid writing defect reports

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: b**

- Vì sao đúng: syllabus 1.5.1 giải thích tester thường mang tin xấu; kết quả test có thể bị xem là chỉ trích sản phẩm và tác giả; confirmation bias làm người ta khó chấp nhận thông tin trái với niềm tin; vì vậy kỹ năng giao tiếp rất quan trọng.
- a) sai: syllabus không giao toàn bộ tài liệu dự án cho tester.
- c) sai: thứ tự sửa defect không do tester quyết theo ý thích; giao tiếp nhằm trao đổi và báo cáo defect hiệu quả.
- d) sai: giao tiếp tốt không thay thế defect report (mục 5.5).
- Mẹo: câu "why communication" → tìm phương án nhắc "bad news", "criticism", "confirmation bias".

</details>

### FL-1.5.2 (K1) Recall the advantages of the whole team approach — Lợi ích của whole team approach

**Tóm tắt 30 giây**

- Whole team approach đến từ Extreme Programming: ai có kỹ năng đều làm được mọi việc, mọi người cùng chịu trách nhiệm chất lượng, ngồi chung không gian (thật hoặc ảo).
- Ba lợi ích: team dynamics tốt hơn, giao tiếp và cộng tác tốt hơn, synergy giữa các bộ kỹ năng.
- Không phải lúc nào cũng phù hợp: safety-critical có thể cần mức độc lập test cao.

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

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Dùng "three amigos" (PO, dev, tester) khi refinement để cùng hiểu story (kinh nghiệm, ngoài mục 1.5.2).
- Definition of done ghi rõ test là trách nhiệm của cả đội.

**Thực tế hay gặp**

- "Cả đội chịu trách nhiệm chất lượng" bị hiểu thành "không ai chịu trách nhiệm"; bug lọt ra không ai nhận.

**Lưu ý khi thi**

- Đáp án đúng gần như luôn là một trong ba: team dynamics, communication / collaboration, synergy (mục 1.5.2).
- "Any task" có điều kiện "có kỹ năng cần thiết"; phương án nói "ai cũng làm mọi vai trò bất cứ lúc nào" là sai (giải thích đề mẫu B câu 8).
- Trách nhiệm cá nhân về chất lượng không giảm (giải thích đề mẫu D câu 7).
- Đại diện nghiệp vụ là một phần của whole team; tester giúp họ tạo acceptance test phù hợp (đề mẫu A câu 8).
- Nhiễu "đội không cần tester", "đội đông hơn" không phải lợi ích (đề mẫu C câu 7).

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 8, B câu 8, C câu 7, D câu 7 (có ở cả 4 đề); dạng hay gặp: "Which is an advantage of the whole team approach?" hoặc whole team thể hiện thế nào trong quan hệ tester với nghiệp vụ / developer.

**Câu 25** (FL-1.5.2, K1)

What is an advantage of applying the whole team approach?

a) Testers no longer need specific testing knowledge, because everybody in the team tests

b) It provides the high level of test independence that is needed for safety-critical systems

c) It reduces the need for communication, because any team member can perform any task alone

d) It creates synergy, because the different skills of the team members are combined for the benefit of the project

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: d**

- Vì sao đúng: syllabus 1.5.2 nêu whole team approach tạo synergy nhờ tận dụng các bộ kỹ năng khác nhau trong đội.
- a) sai: tester vẫn cần testing knowledge và còn truyền kiến thức test cho người khác.
- b) sai: ngược lại; syllabus nói với safety-critical, whole team approach có thể không phù hợp vì cần mức độc lập cao.
- c) sai: whole team approach tăng giao tiếp và cộng tác, không giảm.
- Mẹo: ba từ khóa lợi ích là "team dynamics", "communication and collaboration", "synergy".

</details>

**Câu 26** (FL-1.5.2, K1)

Which of the following statements about the whole team approach is TRUE?

a) Only the testers in the team are responsible for quality

b) Business representatives are kept outside the team to keep the team small

c) Any team member who has the required knowledge and skills may carry out any task

d) Team members should work in separate locations to avoid sharing the same biases

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: c**

- Vì sao đúng: syllabus 1.5.2 nói trong whole team approach, bất kỳ thành viên nào có kiến thức, kỹ năng cần thiết đều có thể làm bất kỳ nhiệm vụ nào.
- a) sai: mọi người cùng chịu trách nhiệm về chất lượng.
- b) sai: tester cộng tác với đại diện nghiệp vụ để giúp họ tạo acceptance test; nghiệp vụ là một phần của cách làm này.
- d) sai: các thành viên dùng chung không gian làm việc (thật hoặc ảo) để dễ giao tiếp.
- Mẹo: nhớ điều kiện "có kiến thức, kỹ năng cần thiết"; nếu phương án bỏ điều kiện này ("anyone, any role, any time") thì là bẫy.

</details>

### FL-1.5.3 (K2) Distinguish the benefits and drawbacks of independence of testing — Lợi và hại của tính độc lập

**Tóm tắt 30 giây**

- 4 mức: tác giả (không độc lập) → đồng nghiệp cùng đội (một phần) → tester ngoài đội trong tổ chức (cao) → ngoài tổ chức (rất cao).
- Lợi ích: bias, nền tảng, góc nhìn khác nên thấy loại failure khác; chất vấn giả định của stakeholder.
- Hạn chế: cô lập, đối đầu, developer mất ý thức trách nhiệm chất lượng, tester bị xem là nút thắt hoặc bị đổ lỗi; thường nên kết hợp nhiều mức.

```mermaid
flowchart LR
    L0["Chính tác giả: không độc lập"] --> L1["Đồng nghiệp cùng đội: một phần"]
    L1 --> L2["Tester ngoài đội, trong tổ chức: cao"]
    L2 --> L3["Tester ngoài tổ chức: rất cao"]
```

**Lý thuyết** (theo syllabus mục 1.5.3)

- Độc lập giúp tester tìm defect hiệu quả hơn vì cognitive bias của tác giả và tester khác nhau; nhưng độc lập không thay thế được sự quen thuộc (developer vẫn tìm được nhiều defect trong code của mình).
- Đa số dự án nên kết hợp nhiều mức: developer làm component và component integration testing, đội test làm system và system integration testing, đại diện nghiệp vụ làm acceptance testing.

| Lợi ích | Hạn chế |
|---|---|
| Tester độc lập nhận ra loại failure, defect khác developer nhờ nền tảng, góc nhìn kỹ thuật, bias khác | Tester bị cô lập khỏi đội phát triển: thiếu cộng tác, khó giao tiếp, quan hệ đối đầu |
| Có thể kiểm tra, chất vấn, bác bỏ giả định của stakeholder khi đặc tả và hiện thực hệ thống | Developer mất ý thức trách nhiệm về chất lượng |
| | Tester độc lập bị xem là nút thắt cổ chai hoặc bị đổ lỗi khi release trễ |

**Giải thích và ví dụ**

- Ngân hàng thuê công ty ngoài kiểm thử bảo mật (độc lập rất cao): tìm lỗ hổng mà đội nội bộ quen mắt bỏ qua.
- Nhưng đội ngoài không nắm nghiệp vụ, mọi trao đổi qua email, mất 2 tuần mới chốt được bug: đó là mặt hạn chế.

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

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: C câu 8, D câu 8, A câu bổ sung A6; dạng hay gặp: chọn phát biểu ghép đúng một lợi ích với một hạn chế, phân loại danh sách mục thành lợi ích / hạn chế, hoặc chọn lợi ích tốt nhất.

**Câu 27** (FL-1.5.3, K2)

Which of the following is a benefit of independence of testing?

a) Independent testers can verify, challenge or disprove assumptions made by stakeholders during the specification and implementation of the system

b) Developers can hand over the responsibility for quality to the independent test team

c) Independent testers work in isolation, so they are not distracted by the development team

d) Independent testing removes the need for developers to test their own code

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: a**

- Vì sao đúng: syllabus 1.5.3 nêu tester độc lập có thể kiểm tra, chất vấn hoặc bác bỏ giả định của stakeholder khi đặc tả và hiện thực hệ thống.
- b) sai: developer mất ý thức trách nhiệm chất lượng là **hạn chế**, không phải lợi ích.
- c) sai: cô lập khỏi đội phát triển là hạn chế (thiếu cộng tác, khó giao tiếp); bẫy "đóng gói hạn chế thành ưu điểm".
- d) sai: độc lập không thay thế sự quen thuộc; developer vẫn tìm được nhiều defect trong code của mình, và syllabus khuyên kết hợp nhiều mức độc lập.
- Mẹo: lợi ích luôn xoay quanh "different biases / perspectives" và "challenge assumptions".

</details>

**Câu 28** (FL-1.5.3, K2)

A bank outsources the system testing of its new loan system to an external testing company.

Which of the following is MOST likely a drawback of this decision?

a) The external testers recognize kinds of failures that the developers did not anticipate

b) The external testers question assumptions written in the loan specifications

c) The level of independence is lower than if the developers tested their own code

d) The developers start submitting code with less testing of their own, assuming the external testers will find the defects

<details>
<summary>Đáp án và giải thích</summary>

**Đáp án: d**

- Vì sao đúng: syllabus 1.5.3 nêu một hạn chế của độc lập là developer có thể mất ý thức trách nhiệm về chất lượng.
- a) sai: đây là lợi ích (bias, nền tảng khác nên nhận ra loại failure khác).
- b) sai: đây là lợi ích (chất vấn giả định của stakeholder).
- c) sai: tester ngoài tổ chức có mức độc lập rất cao, cao hơn hẳn tác giả tự test (không độc lập).
- Mẹo: câu hỏi "drawback" thường đặt hai lợi ích làm nhiễu; phân loại từng phương án vào cột lợi ích / hạn chế trước khi chọn.

</details>
