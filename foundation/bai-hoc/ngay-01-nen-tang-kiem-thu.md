# Ngày 1: cách đọc câu hỏi và nền tảng kiểm thử (Ch1 phần 1)

Giáo án buổi 1: làm quen cách ra đề ISTQB, rồi học testing là gì, vì sao cần test, error / defect / failure và 7 nguyên tắc kiểm thử.

- **Chứng chỉ**: CTFL v4.0.1
- **Chương**: 1
- **LO**: FL-1.1.1 → FL-1.3.1 (6 LO: K1 2 · K2 4)
- **Loại**: lý thuyết
- **Thời gian**: ≈ 115 phút
- **Số câu trong đề**: chương 1 có 8 câu (K1 2 · K2 6); trong đề mẫu A–D, nhóm LO hôm nay chiếm 3 câu mỗi đề (câu 1–3), riêng FL-1.3.1 có ở cả 4 đề
- **Chuẩn bị**: [lý thuyết chương 1](../ly-thuyet/ch01-nen-tang-kiem-thu.md) · [mẹo làm bài](../kinh-nghiem/meo-lam-bai.md) · [lỗi hay sai](../kinh-nghiem/loi-hay-sai.md) · giấy nháp, đồng hồ bấm giờ

## Cách đọc câu hỏi ISTQB

Đọc một lần trước khi học, dùng cho mọi buổi sau. Chi tiết ở [mẹo làm bài](../kinh-nghiem/meo-lam-bai.md).

- **Đề thật**: 40 câu, mỗi câu 1 điểm, đỗ từ 26/40; 60 phút, thêm 25 % (75 phút) nếu thi bằng ngôn ngữ không phải tiếng mẹ đẻ ([thông tin kỳ thi](../00-thong-tin-ky-thi.md)).
- **K-level** cho biết câu hỏi đòi mức nào ([mức nhận thức](../00-thong-tin-ky-thi.md#mức-nhận-thức-k-level)):

| K-level | Đề đòi gì | Động từ trong LO | Thời gian gợi ý |
|---|---|---|---|
| K1 nhớ | Nhận ra đúng định nghĩa, danh sách | recall, identify, recognize | 1 phút |
| K2 hiểu | Giải thích, phân biệt, so sánh, cho ví dụ trên tình huống | explain, distinguish, compare, summarize, exemplify, classify, differentiate | 1 phút |
| K3 áp dụng | Làm bài trên tình huống cụ thể (tính, chọn test case) | use, apply, prepare | 3 phút |

- **Từ khóa phải gạch chân** ([bảng từ khóa](../kinh-nghiem/meo-lam-bai.md#từ-khóa-trong-thân-câu)):
  - **NOT**: tìm lựa chọn sai theo syllabus; đánh Đ/S từng lựa chọn rồi chọn cái duy nhất bị S;
  - **BEST / MOST appropriate / MOST likely**: nhiều lựa chọn đúng một phần, chọn cái khớp chữ của syllabus và chi tiết tình huống nhất;
  - **TRUE / correct**: một vế sai là cả lựa chọn sai.
- **Select TWO options**: 5 lựa chọn a–e, chọn đúng 2, vẫn chỉ 1 điểm; đánh Đ/S đủ 5 lựa chọn, ra 3 cái Đ thì đọc lại từ khóa ([câu Select TWO](../kinh-nghiem/meo-lam-bai.md#câu-select-two-options)).
- **Quy trình 5 bước**: đọc dòng hỏi trước, gạch từ khóa, đọc tình huống, tự trả lời trong đầu, rồi mới loại trừ lựa chọn ([quy trình đọc một câu](../kinh-nghiem/meo-lam-bai.md#quy-trình-đọc-một-câu-5-bước)).
- **Kiểu nhiễu**: đúng nhưng không trả lời câu hỏi, đảo chiều quan hệ, tráo vai trò, chữ tuyệt đối "always / proves / guarantees" ([các kiểu nhiễu](../kinh-nghiem/meo-lam-bai.md#các-kiểu-nhiễu-hay-gặp)).

## Mục tiêu buổi học

Học xong bạn làm được:

1. Nhận ra các test objective điển hình và yếu tố khiến chúng thay đổi (FL-1.1.1, K1).
2. Phân biệt testing với debugging, kể đúng các bước debugging sau dynamic và static testing (FL-1.1.2, K2).
3. Cho ví dụ testing đóng góp vào thành công của dự án; nhớ testing khác QA ở đâu (FL-1.2.1 K2, FL-1.2.2 K1).
4. Phân biệt root cause, error, defect, failure trên một tình huống (FL-1.2.3, K2).
5. Giải thích 7 nguyên tắc kiểm thử và chọn đúng nguyên tắc cho một tình huống (FL-1.3.1, K2).

## Lộ trình buổi học

| Bước | Việc làm | Thời gian | Link |
|---|---|---|---|
| 1 | Đọc mục "Cách đọc câu hỏi ISTQB" bên trên; buổi đầu sổ tay lỗi sai còn trống, từ buổi 2 bước này là đọc lại sổ tay | 10 phút | [mẹo làm bài](../kinh-nghiem/meo-lam-bai.md) · [sổ tay lỗi sai](../so-tay-loi-sai.md) |
| 2 | Lướt thuật ngữ chương 1 (test object, test objective, debugging, error, defect, failure, root cause, QA) | 5 phút | [thuật ngữ cần thuộc](../ly-thuyet/ch01-nen-tang-kiem-thu.md#thuật-ngữ-cần-thuộc) |
| 3 | Nhóm 1: testing là gì, test objective, testing và debugging | 15 phút | [FL-1.1.1](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-111-k1-identify-typical-test-objectives--mục-tiêu-test-điển-hình) · [FL-1.1.2](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-112-k2-differentiate-testing-from-debugging--phân-biệt-testing-và-debugging) |
| 4 | Nhóm 2: vì sao cần test, testing và QA, chuỗi root cause → error → defect → failure | 20 phút | [FL-1.2.1](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-121-k2-exemplify-why-testing-is-necessary--vì-sao-cần-test) · [FL-1.2.2](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-122-k1-recall-the-relation-between-testing-and-quality-assurance--testing-và-qa) · [FL-1.2.3](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-123-k2-distinguish-between-root-cause-error-defect-and-failure--root-cause-error-defect-failure) |
| 5 | Nhóm 3: 7 nguyên tắc, học kèm từ khóa nhận diện của từng nguyên tắc | 20 phút | [FL-1.3.1](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-131-k2-explain-the-seven-testing-principles--7-nguyên-tắc-kiểm-thử) |
| 6 | Làm các câu "Câu hỏi luyện kiểu đề thật" cuối 6 mục LO trên, che đáp án trước khi chọn | 20 phút | 6 link ở bước 3–5 |
| 7 | Kiểm tra cuối buổi: 10 câu, bấm 12 phút, không mở tài liệu | 15 phút | [kiểm tra cuối buổi](#kiểm-tra-cuối-buổi) |
| 8 | Chấm, chữa, ghi điểm và câu sai, tick checklist | 10 phút | [tự đánh giá](#tự-đánh-giá) |

## Điểm phải nhớ

| Ý | Nội dung cần nhớ | LO |
|---|---|---|
| Testing là gì | Tập hoạt động để tìm defect và đánh giá chất lượng work product; không chỉ là chạy test; gồm cả verification lẫn validation; có static và dynamic | FL-1.1.1 |
| 9 test objective | Đánh giá work product · gây failure, tìm defect · đạt coverage yêu cầu · giảm risk chất lượng kém · verify requirement · verify tuân thủ hợp đồng, luật, quy định · cung cấp thông tin cho stakeholder ra quyết định · tạo niềm tin vào chất lượng · validate test object đầy đủ, chạy đúng mong đợi | FL-1.1.1 |
| Objective thay đổi theo | Work product được test, test level, risk, SDLC, bối cảnh kinh doanh (cơ cấu công ty, cạnh tranh, time to market) | FL-1.1.1 |
| Testing và debugging | Testing gây failure (dynamic) hoặc tìm thẳng defect (static); debugging tìm, phân tích, loại bỏ nguyên nhân | FL-1.1.2 |
| Debugging sau dynamic testing | Tái hiện failure → chẩn đoán (tìm defect) → sửa defect; sau đó confirmation testing, tốt nhất do người đã chạy test ban đầu làm; có thể thêm regression testing | FL-1.1.2 |
| Debugging sau static testing | Chỉ cần loại bỏ defect, không cần tái hiện hay chẩn đoán | FL-1.1.2 |
| Testing đóng góp vào thành công | Phát hiện defect hiệu quả về chi phí (debugging loại bỏ, chất lượng tăng gián tiếp) · đánh giá trực tiếp chất lượng ở từng giai đoạn để ra quyết định, vd release · đại diện gián tiếp cho người dùng · đáp ứng yêu cầu hợp đồng, pháp lý, quy định | FL-1.2.1 |
| Testing và QA | Testing: product-oriented, corrective, là một dạng chính của QC (QC còn có formal methods, simulation, prototyping). QA: process-oriented, preventive, trách nhiệm của mọi người | FL-1.2.2 |
| Test result dùng thế nào | Testing dùng để sửa defect; QA dùng làm phản hồi về quy trình dev và test | FL-1.2.2 |
| Defect và failure | Defect có thể nằm trong tài liệu, code, build file; không phải defect nào cũng gây failure; failure cũng có thể do môi trường (bức xạ, trường điện từ) | FL-1.2.3 |

Chuỗi nguyên nhân (FL-1.2.3, syllabus 1.2.3):

```mermaid
flowchart LR
    RC["Root cause: lý do gốc, vd áp lực thời gian, thiếu đào tạo"] --> E["Error: người làm sai"]
    E --> D["Defect: chỗ sai trong work product"]
    D -- "khi được thực thi" --> F["Failure: hệ thống chạy sai"]
    ENV["Điều kiện môi trường"] -.-> F
```

7 nguyên tắc và từ khóa nhận diện (FL-1.3.1, syllabus 1.3):

| # | Nguyên tắc | Ý chính | Từ khóa trong đề |
|---|---|---|---|
| 1 | Testing shows the presence, not the absence of defects | Không chứng minh được hết defect, chỉ giảm xác suất còn sót | "prove", "no defects remain", "correctness" |
| 2 | Exhaustive testing is impossible | Không test hết được; dùng test technique, test case prioritization, risk-based testing để tập trung | "all combinations", "every input" |
| 3 | Early testing saves time and money | Defect loại sớm không sinh defect ở work product phái sinh; bắt đầu cả static và dynamic testing sớm | "early", "derived work products" |
| 4 | Defects cluster together | Ít component chứa phần lớn defect (Pareto); cụm defect là đầu vào của risk-based testing | "small number of components", "most failures" |
| 5 | Tests wear out | Lặp lại cùng test thì ít tìm được defect mới; sửa test, đổi test data, viết test mới; automated regression lặp lại vẫn có lợi | "same tests repeated", "no new defects" |
| 6 | Testing is context dependent | Không có cách test chung cho mọi nơi | "different contexts" |
| 7 | Absence-of-defects fallacy | Verify kỹ, sửa hết defect vẫn có thể không đáp ứng nhu cầu người dùng; cần validation | "all requirements met but users…" |

Cặp dễ nhầm: nguyên tắc 1 và 7; nguyên tắc 2 và 5; testing và QA; error và defect ([lỗi hay sai mục 1–3](../kinh-nghiem/loi-hay-sai.md#1-error-defect-failure-root-cause)).

## Giải thích chi tiết

Mỗi chủ đề dưới đây là một cặp (hoặc nhóm) khái niệm hay ra đề của buổi hôm nay, đọc sau bảng "Điểm phải nhớ" và trước khi làm kiểm tra cuối buổi.

### Nguyên tắc 2 và nguyên tắc 5 khác nhau thế nào (FL-1.3.1)

Theo syllabus CTFL v4.0.1 mục 1.3, hai nguyên tắc này trả lời hai câu hỏi khác nhau:
- **Nguyên tắc 2 (Exhaustive testing is impossible)** nói về việc không thể test hết mọi khả năng, nên phải **chọn** phần nào để test.
- **Nguyên tắc 5 (Tests wear out)** nói về việc bộ test đã chọn, nếu cứ **lặp lại y nguyên**, sẽ ngày càng ít tìm được defect mới.

| | **Nguyên tắc 2: Exhaustive testing is impossible** | **Nguyên tắc 5: Tests wear out** |
|---|---|---|
| Ý chính | Test mọi thứ là không khả thi, trừ trường hợp tầm thường | Cùng một bộ test chạy lại nhiều lần thì càng kém hiệu quả trong việc tìm defect mới |
| Vấn đề nằm ở | Số khả năng (tổ hợp input, điều kiện) quá lớn so với nguồn lực | Bộ test không đổi qua nhiều lần chạy, chỉ đi lại những đường đã đi |
| Cách xử lý / dùng khi nào theo syllabus | Dùng test technique (chương 4), test case prioritization (5.1.5), risk-based testing (5.2) để tập trung công sức test | Sửa test và test data hiện có, viết thêm test mới (1.3) |
| Ngoại lệ / lưu ý syllabus nêu | "except in trivial cases": hệ thống tầm thường thì có thể test hết | Lặp lại cùng test vẫn có lợi trong một số trường hợp, vd automated regression testing (2.2.3) |
| Nguồn gốc / ví dụ syllabus dẫn | Manna 1978 | Beizer 1990 |

**Ví dụ để phân biệt:**
- Form đặt phòng khách sạn có ngày đến, số đêm, loại phòng, số khách, mã giảm giá; nhóm không thể thử mọi tổ hợp nên dùng EP và BVA để chọn một tập nhỏ → đó là **nguyên tắc 2**.
- Bộ regression test của form đó không được sửa suốt 6 sprint, sprint nào cũng pass hết, không còn phát hiện defect mới; tester đề xuất đổi test data và thêm test mới → đó là **nguyên tắc 5**.
- Cách nhớ (diễn giải): nguyên tắc 2 là chuyện **chọn mẫu một lần** trong không gian quá lớn; nguyên tắc 5 là chuyện **mẫu đã chọn bị cũ dần theo thời gian**.

**Mẹo nhận ra trong đề thi:**
- Đề nói "every combination", "all possible inputs", "test everything", "focus test effort" → **nguyên tắc 2**.
- Đề nói "same tests repeated", "no changes to the test cases for several iterations", "no new defects", "test cases are varied each time" → **nguyên tắc 5**.
- **Bẫy:** đề mẫu B câu 3 hỏi cách áp dụng nguyên tắc 2; lựa chọn "ghi lại mọi biến thể input rồi ưu tiên" nghe hợp lý nhưng vẫn là cố liệt kê hết nên sai, đáp án là dùng EP và BVA để lấy một tập con hữu hạn.
- **Bẫy:** đề mẫu D câu 3 tả test condition giữ nguyên nhưng test case thay đổi mỗi lần chạy; chữ "thay đổi test" dễ kéo về nguyên tắc 2, nhưng mục đích là tránh lặp y nguyên nên đáp án là tests wear out.
- **Bẫy:** đề mẫu A câu 3 tả regression test không đổi qua nhiều iteration và không còn regression defect mới, quản lý thì vui; sự nghi ngờ của tester là nguyên tắc 5, không phải absence-of-defects fallacy hay exhaustive testing.
- **Bẫy:** nguyên tắc 5 không nói test "mòn" vì requirement thay đổi, và cách khắc phục không phải là chạy cùng test thường xuyên hơn (xem câu 10 cuối bài).

Nguồn: Syllabus CTFL v4.0.1, mục 1.3; đề mẫu A câu 3, B câu 3, D câu 3.

### Nguyên tắc 1 và nguyên tắc 7 khác nhau thế nào (FL-1.3.1)

Theo syllabus CTFL v4.0.1 mục 1.3, hai nguyên tắc cùng có chữ "absence of defects" trong tên nhưng trả lời hai câu hỏi khác nhau:
- **Nguyên tắc 1 (Testing shows the presence, not the absence of defects)** nói về giới hạn của testing: test tìm thấy defect thì chứng minh có defect, không tìm thấy thì **không** chứng minh được là hết defect.
- **Nguyên tắc 7 (Absence-of-defects fallacy)** nói về một ngộ nhận: kể cả khi đã verify kỹ và sửa hết defect tìm được, hệ thống vẫn có thể **không đáp ứng nhu cầu** người dùng.

| | **Nguyên tắc 1: Testing shows the presence, not the absence of defects** | **Nguyên tắc 7: Absence-of-defects fallacy** |
|---|---|---|
| Ý chính | Testing giảm xác suất defect còn sót mà không ai thấy, nhưng không chứng minh được test object đúng | Kỳ vọng rằng verification sẽ bảo đảm hệ thống thành công là sai lầm |
| Vấn đề nằm ở | Bản thân testing: chỉ thấy được defect có thật, không thấy được "sự vắng mặt" của defect | Khoảng cách giữa đặc tả và nhu cầu thật: đúng đặc tả vẫn có thể sai nhu cầu, không giúp mục tiêu kinh doanh, kém đối thủ |
| Cách xử lý / dùng khi nào theo syllabus | Syllabus không nêu biện pháp riêng; hệ quả (diễn giải): "chứng minh không còn defect" không có trong danh sách test objective (1.1.1) | Làm validation bên cạnh verification (1.3); vd hỗ trợ end user làm acceptance testing (đề mẫu C câu 3) |
| Ngoại lệ / lưu ý syllabus nêu | "even if no defects are found": không tìm thấy defect vẫn không chứng minh được tính đúng | Áp dụng cả khi đã test hết requirement đặc tả và sửa hết defect tìm được |
| Nguồn gốc / ví dụ syllabus dẫn | Buxton 1970 | Boehm 1981 |

**Ví dụ để phân biệt:**
- Bước thanh toán của app bán vé xe chạy 300 test không ra defect nào, nhưng nhóm không dám kết luận bước này không còn defect → đó là **nguyên tắc 1**.
- App bán vé xe pass toàn bộ test theo đặc tả, không còn defect mở, nhưng khách cần mua vé khứ hồi trong một lần thanh toán mà đặc tả không có → đó là **nguyên tắc 7**.
- Cách nhớ (diễn giải): nguyên tắc 1 hỏi "**còn defect không**?"; nguyên tắc 7 hỏi "**hết defect rồi thì đã đúng cái người dùng cần chưa**?".

**Mẹo nhận ra trong đề thi:**
- Đề nói "prove", "no defects remain", "guarantee correctness", "no failures after release" → **nguyên tắc 1**.
- Đề nói "all specified requirements tested", "all defects fixed but users…", "business goals", "competing systems", "validation" → **nguyên tắc 7**.
- **Bẫy:** đề mẫu C câu 3 hỏi cách áp dụng absence-of-defects fallacy; lựa chọn "giải thích rằng testing không chỉ ra được sự vắng mặt của defect" là nguyên tắc 1, còn "bảo đảm không còn defect triển khai" sai vì trái nguyên tắc 1; đáp án là hỗ trợ end user làm acceptance testing.
- **Bẫy:** đề mẫu A câu 1 có lựa chọn "chứng minh không còn defect chưa sửa" và "chứng minh không có failure sau khi triển khai"; cả hai trái nguyên tắc 1 nên không phải test objective hợp lệ.
- **Bẫy:** câu ghép tình huống (vd câu 8 cuối bài) hay đổi chỗ 1 và 7; tình huống có chữ "nhu cầu người dùng" là 7, có chữ "không thể kết luận hết defect" là 1.

Nguồn: Syllabus CTFL v4.0.1, mục 1.1.1, 1.3; đề mẫu A câu 1, C câu 3.

### Root cause, error, defect và failure khác nhau thế nào (FL-1.2.3)

Theo syllabus CTFL v4.0.1 mục 1.2.3, bốn khái niệm là bốn mắt xích của một chuỗi, mỗi mắt trả lời một câu hỏi khác nhau:
- **Root cause** nói về **vì sao** vấn đề xảy ra (lý do nền tảng, vd hoàn cảnh dẫn tới error).
- **Error (mistake)** nói về **con người đã làm sai** điều gì.
- **Defect (fault, bug)** nói về **chỗ sai nằm trong work product**.
- **Failure** nói về **hệ thống chạy sai** khi defect được thực thi.

| | **Root cause** | **Error** | **Defect** | **Failure** |
|---|---|---|---|---|
| Ý chính | Lý do nền tảng khiến vấn đề xảy ra | Hành động sai của con người | Chỗ sai trong sản phẩm làm ra | Hệ thống không làm điều phải làm, hoặc làm điều không được làm |
| Vấn đề nằm ở | Hoàn cảnh, quy trình, tổ chức | Con người (suy nghĩ, thao tác) | Tài liệu (requirement, test script), source code, work product hỗ trợ như build file | Hành vi lúc chạy |
| Cách xử lý / dùng khi nào theo syllabus | Root cause analysis, thường làm khi failure xảy ra hoặc defect được phát hiện; xử lý root cause để ngăn hoặc giảm defect tương tự | Syllabus không nêu cách xử lý riêng | Static testing tìm thẳng; debugging loại bỏ (1.1.2) | Dynamic testing gây ra; debugging tái hiện, chẩn đoán ra defect rồi sửa (1.1.2) |
| Ngoại lệ / lưu ý syllabus nêu | Syllabus dùng chữ "It is believed": xử lý root cause được tin là ngăn hoặc giảm tần suất, không phải bảo đảm | Error không phải nguồn duy nhất gây failure | Có defect luôn gây failure khi chạy, có defect chỉ gây failure trong điều kiện cụ thể, có defect không bao giờ gây failure; defect sớm không phát hiện thường kéo theo work product sai về sau | Failure còn có thể do điều kiện môi trường, vd bức xạ, trường điện từ làm hỏng firmware |
| Nguồn gốc / ví dụ syllabus dẫn | Áp lực thời gian, độ phức tạp, mệt mỏi, thiếu đào tạo (lý do con người mắc error) | "Human beings make errors" | Defect trong requirement, test script, code, build file | Hệ thống không làm điều nên làm |

**Ví dụ để phân biệt:**
- Nhóm phải giao app đặt lịch khám trong 3 ngày thay vì 2 tuần → đó là **root cause**.
- Dev vội nên hiểu "giờ khám kết thúc lúc 17:00" là "nhận lịch tới 17:00" → đó là **error**.
- Code kiểm tra giờ viết `<= 17:00` thay cho `< 17:00` → đó là **defect**.
- Bệnh nhân đặt được lịch lúc 17:00 khi phòng khám đã đóng cửa → đó là **failure**.
- Phòng khám bị khách phàn nàn, mất uy tín → đó là **hậu quả**, không phải failure (theo cách giải thích của đề mẫu D câu 2).

**Mẹo nhận ra trong đề thi:**
- Đề tả hoàn cảnh: "time pressure", "tired", "distracted", "lack of training", "template has no field" → **root cause**.
- Đề tả người nghĩ sai, hiểu nhầm: "misunderstood", "made a mistake" → **error**.
- Đề tả thứ nằm trong tài liệu hay code: "incorrectly coded", "wrong value in the specification", "design does not address…" → **defect**.
- Đề tả hệ thống khi chạy: "accepts invalid input", "displays wrong", "calculates incorrectly" → **failure**.
- **Bẫy:** đề mẫu A câu A3 (câu bổ sung) tả tiếng chuông điện thoại làm lập trình viên mất tập trung; tiếng chuông là root cause, cận trên viết sai trong code là defect, field nhận giá trị không hợp lệ là failure.
- **Bẫy:** đề mẫu D câu 2 có ba lựa chọn sai tinh: thiết kế không phục vụ người khuyết tật là **defect** trong thiết kế chứ không phải "designer error"; tiền phạt là hậu quả chứ không phải failure; tính thưởng sai khi hệ thống chạy là failure dù chưa ai để ý. Đáp án: lập trình viên chịu áp lực thời gian là root cause.
- **Bẫy:** "defect không gây failure" vẫn là defect (vd code sai ở nhánh chưa ai dùng tới, câu 7 cuối bài).

Nguồn: Syllabus CTFL v4.0.1, mục 1.2.3; đề mẫu A câu A3, D câu 2.

### Testing và debugging khác nhau thế nào (FL-1.1.2)

Theo syllabus CTFL v4.0.1 mục 1.1.2, testing và debugging là hai hoạt động tách biệt, trả lời hai câu hỏi khác nhau:
- **Testing** nói về việc **phát hiện**: gây ra failure (dynamic testing) hoặc tìm thẳng defect (static testing).
- **Debugging** nói về việc **sửa**: tìm nguyên nhân của failure (defect), phân tích, rồi loại bỏ.

| | **Testing** | **Debugging** |
|---|---|---|
| Ý chính | Cho thấy có defect: gián tiếp qua failure hoặc trực tiếp khi đọc work product | Định vị và loại bỏ defect |
| Vấn đề nằm ở | Chưa biết sản phẩm sai ở đâu, sai thế nào | Đã biết có failure hoặc defect, cần sửa |
| Cách xử lý / dùng khi nào theo syllabus | Sau khi debugging sửa xong: confirmation testing, tốt nhất do người chạy test ban đầu làm; có thể thêm regression testing (1.1.2, 2.2.3) | Sau dynamic testing: tái hiện failure → chẩn đoán (tìm defect) → sửa defect. Sau static testing: chỉ cần loại bỏ defect |
| Ngoại lệ / lưu ý syllabus nêu | Static testing không gây failure được | Sau static testing không cần tái hiện hay chẩn đoán vì defect đã được tìm thẳng |
| Nguồn gốc / ví dụ syllabus dẫn | Syllabus không nêu ví dụ cụ thể | Syllabus không nêu người làm; giải thích đề mẫu C câu 2 nói debugging thường do developer làm |

**Ví dụ để phân biệt:**
- Tester chạy test thấy app giao đồ ăn tính phí ship sai cho đơn trên 10 km → đó là **testing** (dynamic, gây failure).
- Reviewer đọc user story thấy thiếu quy định phí ship cho đơn đúng 10 km → đó là **testing** (static, tìm thẳng defect).
- Developer tái hiện lỗi phí ship, tìm ra công thức sai trong code và sửa → đó là **debugging**.
- Tester chạy lại test phí ship sau bản sửa → đó lại là **testing** (confirmation testing), không phải bước cuối của debugging.

**Mẹo nhận ra trong đề thi:**
- Đề nói "trigger failures", "find defects", "execute tests", "review" → **testing**.
- Đề nói "find, analyze and remove the causes of failures", "reproduce", "diagnose", "fix" → **debugging**.
- **Bẫy:** đề mẫu C câu 2 có lựa chọn "debugging sửa failure" (sai, debugging sửa defect), "testing tiêu cực, debugging tích cực" (sai, cả hai đều góp phần nâng chất lượng), "testing tìm nguyên nhân của defect" (sai, nguyên nhân của defect là error của con người).
- **Bẫy:** đề mẫu A câu A1 (câu bổ sung) giao việc "phân tích và sửa nguyên nhân failure"; đó là debugging, không phải software testing hay defect management.
- **Bẫy:** "fixing defects" không bao giờ là test objective (giải thích đề mẫu D câu 1); tìm defect thì có, sửa thì không.

Nguồn: Syllabus CTFL v4.0.1, mục 1.1.2; đề mẫu A câu A1, C câu 2, D câu 1.

### Testing và QA khác nhau thế nào (FL-1.2.2)

Theo syllabus CTFL v4.0.1 mục 1.2.2, hai thuật ngữ hay bị dùng lẫn nhưng trả lời hai câu hỏi khác nhau:
- **Testing** nói về **sản phẩm**: tìm defect để sửa, là một dạng chính của quality control (QC).
- **Quality assurance (QA)** nói về **quy trình**: xây dựng và cải tiến quy trình để làm ra sản phẩm tốt ngay từ đầu.

| | **Testing** | **QA** |
|---|---|---|
| Ý chính | Product-oriented, corrective: hỗ trợ đạt mức chất lượng phù hợp cho sản phẩm | Process-oriented, preventive: triển khai và cải tiến quy trình |
| Vấn đề nằm ở | Defect trong sản phẩm | Quy trình phát triển và quy trình test |
| Cách xử lý / dùng khi nào theo syllabus | Dùng test result để sửa defect | Dùng test result làm phản hồi xem quy trình dev và test chạy tốt tới đâu |
| Ngoại lệ / lưu ý syllabus nêu | Testing là **một** dạng QC; QC còn có formal methods (model checking, proof of correctness), simulation, prototyping | Áp dụng cho cả quy trình dev lẫn quy trình test; là trách nhiệm của **mọi người** trong dự án |
| Nguồn gốc / ví dụ syllabus dẫn | Syllabus không nêu ví dụ cụ thể | Giả định nền: quy trình tốt được làm đúng sẽ cho sản phẩm tốt |

**Ví dụ để phân biệt:**
- Nhóm chạy test, tìm 12 defect ở module hóa đơn của phần mềm kế toán để developer sửa → đó là **testing**.
- Thấy 8 trong 12 defect bắt nguồn từ requirement mơ hồ, nhóm bổ sung bước review requirement vào quy trình cho các release sau → đó là **QA**.
- Cùng một số liệu 12 defect: dùng để sửa là testing, dùng để đánh giá quy trình là QA.

**Mẹo nhận ra trong đề thi:**
- Đề nói "product", "corrective", "detect defects", "quality control" → **testing**.
- Đề nói "process", "preventive", "improvement", "everyone's responsibility" → **QA**.
- **Bẫy:** đề mẫu B câu 2 có các lựa chọn "QA làm trong testing", "testing là một phần của QA", "testing là tên khác của QC"; chỉ "testing là một phần của QC" đúng.
- **Bẫy:** đề mẫu A câu A2 (câu bổ sung) hỏi gọi phòng test là "phòng QA" có đúng không; đáp án là không đúng, vì QA hướng quy trình còn testing hướng sản phẩm và tìm defect.
- **Bẫy:** QA không phải việc riêng của đội test hay một phòng ban (câu 5 cuối bài).

Nguồn: Syllabus CTFL v4.0.1, mục 1.2.2; đề mẫu A câu A2, B câu 2.

### Verification và validation trong test objective khác nhau thế nào (FL-1.1.1)

Theo syllabus CTFL v4.0.1 mục 1.1, testing gồm cả hai, nhưng mỗi cái trả lời một câu hỏi khác nhau:
- **Verification** nói về việc hệ thống có đáp ứng **requirement đã đặc tả** không.
- **Validation** nói về việc hệ thống có đáp ứng **nhu cầu của user và stakeholder trong môi trường vận hành** không.

| | **Verification** | **Validation** |
|---|---|---|
| Ý chính | So sản phẩm với đặc tả | So sản phẩm với nhu cầu thật |
| Vấn đề nằm ở | Sản phẩm lệch khỏi requirement đã viết | Requirement đã viết (và sản phẩm theo nó) chưa đúng với cái người dùng cần |
| Cách xử lý / dùng khi nào theo syllabus | Hai test objective: verify requirement đã đặc tả được đáp ứng; verify test object tuân thủ yêu cầu hợp đồng, pháp lý, quy định (1.1.1) | Test objective: validate test object hoàn chỉnh và chạy đúng như stakeholder mong đợi (1.1.1); cần làm thêm bên cạnh verification theo nguyên tắc 7 (1.3) |
| Ngoại lệ / lưu ý syllabus nêu | Quan niệm sai phổ biến: testing chỉ là verification (1.1) | Acceptance testing tập trung vào validation (2.2.1, học ở ngày 3) |
| Nguồn gốc / ví dụ syllabus dẫn | Syllabus không nêu ví dụ cụ thể | Syllabus không nêu ví dụ cụ thể |

**Ví dụ để phân biệt:**
- Kiểm app thuế có tính đúng mức giảm trừ gia cảnh như đặc tả và như luật quy định → đó là **verification**.
- Cho kế toán thật dùng thử app thuế để xem họ có hoàn thành tờ khai trong giờ làm như mong muốn không → đó là **validation**.

**Mẹo nhận ra trong đề thi:**
- Đề nói "specified", "documented requirements", "legal requirements", "compliance" → **verification**.
- Đề nói "user needs", "user expectations", "stakeholders", "operational environment" → **validation**.
- **Bẫy:** đề mẫu C câu 1 cố ý tráo động từ: "validating documented requirements" và "verifying user expectations" đều sai, chỉ đúng nếu đổi chỗ hai động từ.
- **Bẫy:** đề mẫu D câu 1 có lựa chọn "validating legal requirements"; theo giải thích của đề, kiểm yêu cầu pháp lý là verification nên lựa chọn này sai.

Nguồn: Syllabus CTFL v4.0.1, mục 1.1, 1.1.1, 1.3; đề mẫu C câu 1, D câu 1.

## Kiểm tra cuối buổi

10 câu (K1 3 · K2 7), bấm 12 phút. Ghi đáp án ra nháp rồi mới mở phần đáp án.

**Câu 1** · K1 · FL-1.1.1

Which of the following statements about software testing is correct?<br>
*Phát biểu nào sau đây về kiểm thử phần mềm là đúng?*

a) Testing consists of running the software and checking the test results, while all other activities belong to development<br>
*Testing gồm việc chạy phần mềm và kiểm tra kết quả test, còn mọi hoạt động khác thuộc về phát triển*

b) Testing focuses entirely on verification, i.e., checking whether the system meets the specified requirements<br>
*Testing tập trung hoàn toàn vào verification, tức kiểm tra hệ thống có đáp ứng các requirement đã đặc tả hay không*

c) Testing also involves validation, i.e., checking whether the system meets the needs of users and other stakeholders in its operational environment<br>
*Testing còn bao gồm validation, tức kiểm tra hệ thống có đáp ứng nhu cầu của người dùng và các stakeholder khác trong môi trường vận hành hay không*

d) Testing is a purely technical activity that does not need to be planned, estimated or monitored<br>
*Testing là một hoạt động thuần kỹ thuật, không cần lập kế hoạch, ước lượng hay giám sát*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K1 · FL-1.1.1

c) is correct: syllabus 1.1 says testing involves verification but also validation, that is, checking whether the system meets the needs of users and stakeholders in its operational environment.<br>
*c) đúng: syllabus 1.1 nói testing có verification nhưng cũng có validation, tức kiểm hệ thống có đáp ứng nhu cầu của user và stakeholder trong môi trường vận hành.*

a) is wrong: syllabus 1.1 calls "testing is only running tests" a misconception; testing includes many other activities and must be aligned with the SDLC.<br>
*a) sai: syllabus 1.1 gọi "testing chỉ là chạy test" là quan niệm sai; testing còn nhiều hoạt động khác và phải khớp với SDLC.*

b) is wrong: "testing focuses entirely on verification" is another misconception named in syllabus 1.1.<br>
*b) sai: "testing chỉ tập trung vào verification" cũng là quan niệm sai được syllabus 1.1 nêu.*

d) is wrong: testing must be planned, managed, estimated, monitored and controlled (syllabus 1.1, chapter 5).<br>
*d) sai: testing phải được lập kế hoạch, quản lý, ước lượng, giám sát và kiểm soát (syllabus 1.1, chương 5).*

Nguồn: CTFL v4.0.1, mục 1.1.1
</details>

**Câu 2** · K1 · FL-1.1.1

The test objectives for a new library lending system will depend on its context.<br>
*Các test objective của một hệ thống cho mượn sách thư viện mới sẽ phụ thuộc vào bối cảnh (context) của nó.*

Which TWO of the following are part of the context that can make the test objectives vary?<br>
*HAI điều nào sau đây thuộc bối cảnh có thể làm test objective thay đổi?*

a) The test level<br>
*Test level*

b) The naming convention used for test case identifiers<br>
*Quy ước đặt tên dùng cho mã định danh test case*

c) The order in which the test cases were written<br>
*Thứ tự các test case được viết ra*

d) The time to market of the product<br>
*Time to market của sản phẩm*

e) The number of pages of the user manual<br>
*Số trang của tài liệu hướng dẫn sử dụng*

Select TWO options.<br>
*Chọn HAI đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a, d** · K1 · FL-1.1.1

a) and d) are correct: syllabus 1.1.1 names the context that makes test objectives vary: the work product being tested, the test level, risks, the SDLC, and business factors such as corporate structure, competitive considerations and time to market.<br>
*a) và d) đúng: syllabus 1.1.1 nêu bối cảnh làm test objective thay đổi gồm work product được test, test level, risk, SDLC và yếu tố kinh doanh như cơ cấu công ty, cạnh tranh, time to market.*

b) is wrong: the naming convention for test cases is not a context factor named in 1.1.1.<br>
*b) sai: quy ước đặt tên test case không phải yếu tố bối cảnh nêu trong 1.1.1.*

c) is wrong: the order in which test cases were written does not affect the test objectives.<br>
*c) sai: thứ tự viết test case không ảnh hưởng tới mục tiêu test.*

e) is wrong: the number of pages of the user manual is not in the list of context factors.<br>
*e) sai: số trang tài liệu hướng dẫn không thuộc danh sách bối cảnh.*

Nguồn: CTFL v4.0.1, mục 1.1.1
</details>

**Câu 3** · K2 · FL-1.1.2

A tester of a ferry reservation system reported a failure: return trips were booked one day too late. A developer reproduced the failure, found the defect and fixed it.<br>
*Một tester của hệ thống đặt vé phà đã báo một failure: chuyến về bị đặt trễ một ngày. Một developer đã tái hiện failure, tìm ra defect và sửa nó.*

Which of the following is the BEST next step?<br>
*Bước tiếp theo nào sau đây là TỐT NHẤT?*

a) The developer closes the defect report, because checking the fix is part of debugging<br>
*Developer đóng defect report, vì kiểm tra bản sửa là một phần của debugging*

b) The tester who reported the failure performs confirmation testing of the fix<br>
*Tester đã báo failure thực hiện confirmation testing cho bản sửa*

c) Regression testing is skipped, because the developer has already confirmed that the fix works<br>
*Bỏ qua regression testing, vì developer đã xác nhận bản sửa hoạt động*

d) No further testing is needed, because the defect has been diagnosed and removed<br>
*Không cần test thêm, vì defect đã được chẩn đoán và loại bỏ*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-1.1.2

b) is correct: after debugging fixes the defect, confirmation testing checks whether the fix resolved the problem; syllabus 1.1.2 says it is preferably done by the same person who performed the initial test.<br>
*b) đúng: sau khi debugging sửa defect, confirmation testing kiểm tra bản sửa đã giải quyết vấn đề; syllabus 1.1.2 nói tốt nhất do chính người đã chạy test ban đầu làm.*

a) is wrong: debugging consists of reproduction, diagnosis and fixing; checking the fix is confirmation testing, a test activity.<br>
*a) sai: debugging gồm tái hiện, chẩn đoán, sửa; kiểm tra bản sửa là confirmation testing, một hoạt động test.*

c) is wrong: regression testing may still be needed to check whether the fix causes failures elsewhere (1.1.2, 2.2.3); the developer's own check does not replace confirmation testing.<br>
*c) sai: regression testing có thể vẫn cần để kiểm bản sửa có gây failure ở phần khác không (1.1.2, 2.2.3); developer tự thấy sửa xong không thay được confirmation testing.*

d) is wrong: for the same reasons as a) and c).<br>
*d) sai: cùng lý do với a) và c).*

Nguồn: CTFL v4.0.1, mục 1.1.2
</details>

**Câu 4** · K2 · FL-1.2.1

The test manager of a solar panel monitoring platform states: "Testing makes our product better."<br>
*Test manager của một nền tảng giám sát pin mặt trời nói: "Testing làm sản phẩm của chúng ta tốt hơn."*

Which of the following BEST explains how testing contributes to a higher quality of the test object?<br>
*Điều nào sau đây giải thích ĐÚNG NHẤT cách testing góp phần nâng cao chất lượng của test object?*

a) Testers correct the defects they find, so the quality of the code improves directly<br>
*Tester sửa các defect họ tìm thấy, nên chất lượng code được cải thiện trực tiếp*

b) Testing proves that the test object fulfills all of its requirements<br>
*Testing chứng minh rằng test object đáp ứng mọi requirement của nó*

c) Testing replaces the need for quality assurance activities in the project<br>
*Testing thay thế nhu cầu có các hoạt động quality assurance trong dự án*

d) Testing detects defects cost-effectively, and when these defects are removed by debugging, the quality improves indirectly<br>
*Testing phát hiện defect một cách hiệu quả về chi phí, và khi các defect này được loại bỏ bằng debugging thì chất lượng được cải thiện gián tiếp*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-1.2.1

d) is correct: syllabus 1.2.1 says testing is a cost-effective means of detecting defects; the defects are removed by debugging (a non-testing activity), so testing contributes **indirectly** to a higher quality of the test object.<br>
*d) đúng: syllabus 1.2.1 nói testing là cách phát hiện defect hiệu quả về chi phí; defect được loại bỏ bằng debugging (không phải hoạt động test), nên testing góp phần **gián tiếp** nâng chất lượng test object.*

a) is wrong: fixing defects is debugging, not testing.<br>
*a) sai: sửa defect là debugging, không phải việc của testing.*

b) is wrong: testing cannot prove that the test object is fully correct (principle 1, syllabus 1.3).<br>
*b) sai: testing không chứng minh được test object đúng hoàn toàn (nguyên tắc 1, syllabus 1.3).*

c) is wrong: testing is a form of QC; it does not replace QA (1.2.2).<br>
*c) sai: testing là một dạng QC, không thay thế QA (1.2.2).*

Nguồn: CTFL v4.0.1, mục 1.2.1
</details>

**Câu 5** · K1 · FL-1.2.2

In the project for a public library's lending system, who is responsible for quality assurance (QA)?<br>
*Trong dự án hệ thống cho mượn sách của một thư viện công cộng, ai chịu trách nhiệm về quality assurance (QA)?*

a) Everyone working on the project<br>
*Mọi người làm việc trong dự án*

b) Only the test team, because testing is the main form of QA<br>
*Chỉ nhóm test, vì testing là dạng chính của QA*

c) Only the QA department, because QA focuses on the test process<br>
*Chỉ phòng QA, vì QA tập trung vào quy trình test*

d) Only the product owner, because QA decides whether the product is released<br>
*Chỉ product owner, vì QA quyết định sản phẩm có được phát hành hay không*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K1 · FL-1.2.2

a) is correct: syllabus 1.2.2 says QA applies to both the development process and the test process and is the responsibility of everyone on the project.<br>
*a) đúng: syllabus 1.2.2 nói QA áp dụng cho cả quy trình phát triển lẫn quy trình test và là trách nhiệm của mọi người trong dự án.*

b) is wrong: testing is a major form of quality control, not QA; QA is not only the test team's job either.<br>
*b) sai: testing là một dạng chính của quality control, không phải QA; QA cũng không chỉ là việc của đội test.*

c) is wrong: QA focuses on processes in general (both development and testing) and does not belong to one department.<br>
*c) sai: QA tập trung vào quy trình nói chung (cả dev và test), và không thuộc riêng một phòng ban.*

d) is wrong: the syllabus does not assign QA to the product owner alone; the release decision is not the definition of QA either.<br>
*d) sai: syllabus không giao QA cho riêng product owner; quyết định release cũng không phải định nghĩa của QA.*

Nguồn: CTFL v4.0.1, mục 1.2.2
</details>

**Câu 6** · K2 · FL-1.2.3

Root cause analysis of the defects in a veterinary clinic's billing system shows that many of them come from the same requirements template. The template has no field for the unit (mg or ml) of a medicine dose, and authors often forget to state the unit.<br>
*Root cause analysis các defect trong hệ thống tính tiền của một phòng khám thú y cho thấy nhiều defect bắt nguồn từ cùng một mẫu requirement. Mẫu này không có trường đơn vị (mg hay ml) cho liều thuốc, và người viết thường quên ghi đơn vị.*

Which action addresses the root cause of these defects?<br>
*Hành động nào xử lý root cause của các defect này?*

a) Fixing each dose calculation defect found in the code<br>
*Sửa từng defect tính liều tìm thấy trong code*

b) Adding test cases for every combination of dose and unit<br>
*Thêm test case cho mọi tổ hợp liều và đơn vị*

c) Changing the template so that the unit of each dose is a mandatory field<br>
*Sửa mẫu để đơn vị của mỗi liều là trường bắt buộc*

d) Raising the severity of all failures related to medicine doses<br>
*Nâng severity của mọi failure liên quan tới liều thuốc*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-1.2.3

c) is correct: a root cause is the fundamental reason for the problem, for example the situation that leads to an error (1.2.3); here the template lacks a unit field, so authors forget the unit (error), which creates defects in the specification. Fixing the template addresses the root cause and helps prevent similar defects.<br>
*c) đúng: root cause là lý do nền tảng dẫn tới vấn đề, vd tình huống dẫn tới error (1.2.3); ở đây mẫu tài liệu thiếu trường đơn vị khiến người viết quên ghi đơn vị (error), sinh defect trong đặc tả. Sửa mẫu là xử lý root cause, giúp ngăn defect tương tự.*

a) is wrong: fixing each defect only removes the existing defects; it does not prevent new ones.<br>
*a) sai: sửa từng defect chỉ loại bỏ defect đã có, không ngăn defect mới.*

b) is wrong: more tests help find defects; they do not address what creates them.<br>
*b) sai: thêm test giúp tìm defect, không xử lý nguyên nhân sinh ra defect.*

d) is wrong: changing the severity has no effect on the cause.<br>
*d) sai: đổi severity không tác động gì tới nguyên nhân.*

Nguồn: CTFL v4.0.1, mục 1.2.3
</details>

**Câu 7** · K2 · FL-1.2.3

Which of the following describes a defect that has NOT resulted in a failure?<br>
*Điều nào sau đây mô tả một defect CHƯA gây ra failure?*

a) A cooking app displays wrong calorie values for all desserts<br>
*Một app nấu ăn hiển thị sai giá trị calo của mọi món tráng miệng*

b) The code of a recipe app contains a wrong conversion factor for a unit that no recipe currently uses<br>
*Code của một app công thức nấu ăn chứa hệ số quy đổi sai cho một đơn vị mà hiện chưa công thức nào dùng*

c) A developer misunderstood how the recipe app should round ingredient quantities<br>
*Một developer hiểu sai cách app công thức nấu ăn phải làm tròn định lượng nguyên liệu*

d) Users stop using the recipe app because they prefer a competitor's app<br>
*Người dùng ngừng dùng app công thức nấu ăn vì họ thích app của đối thủ hơn*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-1.2.3

b) is correct: a wrong conversion factor in the code is a defect; since no recipe uses that unit, the defect has not been executed and has not caused a failure. Syllabus 1.2.3: some defects cause failures only in specific circumstances, and some never cause failures.<br>
*b) đúng: hệ số quy đổi sai nằm trong code là defect; vì chưa công thức nào dùng đơn vị đó nên defect chưa được thực thi, chưa gây failure. Syllabus 1.2.3: có defect chỉ gây failure trong điều kiện cụ thể, có defect không bao giờ gây failure.*

a) is wrong: showing wrong values while running is a failure.<br>
*a) sai: hiển thị sai giá trị khi chạy là failure.*

c) is wrong: a misunderstanding is an error (a human action), not a defect.<br>
*c) sai: hiểu sai là error (hành động của con người), không phải defect.*

d) is wrong: users leaving because they prefer another app is neither a defect nor a failure.<br>
*d) sai: người dùng bỏ đi vì thích app khác không phải defect hay failure.*

Nguồn: CTFL v4.0.1, mục 1.2.3
</details>

**Câu 8** · K2 · FL-1.3.1

Consider the following observations from a marathon registration project:<br>
*Xét các quan sát sau từ một dự án đăng ký chạy marathon:*

1. Two modules caused most of the failures reported last season<br>
   *Hai module gây ra phần lớn failure được báo trong mùa trước*

2. The team cannot test every combination of runner category, distance, age group and discount code<br>
   *Nhóm không thể test mọi tổ hợp của hạng vận động viên, cự ly, nhóm tuổi và mã giảm giá*

3. All specified requirements were tested and all defects found were fixed, but most runners cannot register as a relay team, which is what they need<br>
   *Mọi requirement đã đặc tả đều đã được test và mọi defect tìm thấy đều đã được sửa, nhưng phần lớn vận động viên không đăng ký được theo đội tiếp sức, đúng thứ họ cần*

4. No defects were found in the payment step, but the team cannot conclude that the payment step is free of defects<br>
   *Không tìm thấy defect nào ở bước thanh toán, nhưng nhóm không thể kết luận rằng bước thanh toán không có defect*

And the following testing principles:<br>
*Và các nguyên tắc kiểm thử sau:*

A. Exhaustive testing is impossible<br>
*A. Exhaustive testing is impossible*

B. Testing shows the presence, not the absence of defects<br>
*B. Testing shows the presence, not the absence of defects*

C. Defects cluster together<br>
*C. Defects cluster together*

D. Absence-of-defects fallacy<br>
*D. Absence-of-defects fallacy*

Which of the following BEST matches the observations with the principles?<br>
*Phương án nào sau đây ghép các quan sát với các nguyên tắc ĐÚNG NHẤT?*

a) 1A, 2C, 3B, 4D<br>
*1A, 2C, 3B, 4D*

b) 1C, 2B, 3D, 4A<br>
*1C, 2B, 3D, 4A*

c) 1C, 2A, 3B, 4D<br>
*1C, 2A, 3B, 4D*

d) 1C, 2A, 3D, 4B<br>
*1C, 2A, 3D, 4B*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-1.3.1

1 → C: a few modules causing most failures is "defects cluster together".<br>
*1 → C: một số ít module gây phần lớn failure là defects cluster together.*

2 → A: not being able to test every combination is "exhaustive testing is impossible".<br>
*2 → A: không thể test mọi tổ hợp là exhaustive testing is impossible.*

3 → D: testing all requirements and fixing all defects while still not meeting the real need is the absence-of-defects fallacy.<br>
*3 → D: test hết yêu cầu, sửa hết defect mà vẫn không đáp ứng nhu cầu thật là absence-of-defects fallacy.*

4 → B: finding no defects does not prove there are no defects.<br>
*4 → B: không tìm thấy defect không chứng minh được là không có defect.*

a), b), c) are wrong because they mismatch at least two pairs; the main trap is swapping principles 1 and 7 (c) or 1 and 2 (b). Syllabus 1.3.<br>
*a), b), c) sai vì ghép nhầm ít nhất hai cặp; bẫy chính là đổi chỗ nguyên tắc 1 và 7 (c) hoặc 1 và 2 (b). Syllabus 1.3.*

Nguồn: CTFL v4.0.1, mục 1.3
</details>

**Câu 9** · K2 · FL-1.3.1

During backlog refinement, a tester notices that a user story for a podcast subscription service does not say what happens to downloaded episodes when a subscription is cancelled. The gap is fixed before design and coding start.<br>
*Trong backlog refinement, một tester nhận thấy user story của một dịch vụ đăng ký podcast không nói các tập đã tải về sẽ ra sao khi hủy đăng ký. Thiếu sót này được khắc phục trước khi bắt đầu thiết kế và viết code.*

Which testing principle does this BEST illustrate, and why?<br>
*Tình huống này minh họa ĐÚNG NHẤT nguyên tắc kiểm thử nào, và vì sao?*

a) Early testing saves time and money, because the gap would otherwise have led to defects in the design, code and tests derived from the story<br>
*Test sớm tiết kiệm thời gian và tiền bạc, vì nếu không thì thiếu sót này đã dẫn tới defect trong design, code và test lấy từ story*

b) Defects cluster together, because subscription handling is always the most defect-prone area<br>
*Defect tập trung thành cụm, vì phần xử lý đăng ký luôn là vùng nhiều defect nhất*

c) Testing shows the presence of defects, because the refinement proves that the story is now correct<br>
*Testing cho thấy sự hiện diện của defect, vì buổi refinement chứng minh story nay đã đúng*

d) Tests wear out, because the story had already been reviewed several times before<br>
*Test bị mòn, vì story đã được review nhiều lần trước đó*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-1.3.1

a) is correct: finding the gap in the user story itself is early testing; a defect removed early does not cause defects in derived work products (design, code, tests), which saves time and money (syllabus 1.3, principle 3).<br>
*a) đúng: phát hiện thiếu sót ngay ở user story là early testing; defect loại bỏ sớm không sinh defect ở work product phái sinh (design, code, test), nên tiết kiệm thời gian và chi phí (syllabus 1.3, nguyên tắc 3).*

b) is wrong: the scenario says nothing about defects concentrating in a few components, and "always" is an exaggeration.<br>
*b) sai: tình huống không nói về việc defect tập trung ở vài component, và "always" là phóng đại.*

c) is wrong: testing cannot prove that the story is now fully correct (principle 1).<br>
*c) sai: testing không chứng minh được story đã đúng hoàn toàn (nguyên tắc 1).*

d) is wrong: "tests wear out" is about repeating the same tests many times; the scenario has no such detail.<br>
*d) sai: tests wear out nói về việc lặp lại cùng test nhiều lần; tình huống không có chi tiết đó.*

Nguồn: CTFL v4.0.1, mục 1.3
</details>

**Câu 10** · K2 · FL-1.3.1

Which of the following statements about the principle "tests wear out" is correct?<br>
*Phát biểu nào sau đây về nguyên tắc "tests wear out" là đúng?*

a) Test cases wear out when the requirements change, so they must be rewritten after each change request<br>
*Test case bị mòn khi requirement thay đổi, nên phải viết lại sau mỗi yêu cầu thay đổi*

b) The principle applies only to manual tests, because automated tests always find new defects<br>
*Nguyên tắc này chỉ áp dụng cho test thủ công, vì automated test luôn tìm được defect mới*

c) Repeating the same tests can still be beneficial in some cases, for example in automated regression testing<br>
*Lặp lại cùng các test vẫn có thể có lợi trong một số trường hợp, ví dụ trong automated regression testing*

d) To overcome the effect, the same tests should be executed more frequently<br>
*Để khắc phục hiệu ứng này, nên thực thi cùng các test thường xuyên hơn*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-1.3.1

c) is correct: syllabus 1.3 (principle 5) says repeating the same tests becomes less effective at finding new defects, but in some cases repeating them can be beneficial, for example automated regression testing.<br>
*c) đúng: syllabus 1.3 (nguyên tắc 5) nói lặp lại cùng test thì kém hiệu quả dần trong việc tìm defect mới, nhưng trong một số trường hợp lặp lại vẫn có lợi, vd automated regression testing.*

a) is wrong: the principle is about tests repeated many times, not about tests outdated by changed requirements.<br>
*a) sai: nguyên tắc nói về test lặp lại nhiều lần, không phải test lỗi thời vì đổi requirement.*

b) is wrong: the principle applies to all repeated tests; automated tests do not "always" find new defects.<br>
*b) sai: nguyên tắc áp dụng cho mọi test lặp lại; test tự động không "luôn" tìm được defect mới.*

d) is wrong: the remedy is to modify tests and test data and write new tests; running the same tests more often does not help.<br>
*d) sai: cách khắc phục là sửa test, sửa test data và viết test mới; chạy cùng test nhiều hơn không giúp gì.*

Nguồn: CTFL v4.0.1, mục 1.3
</details>

<details><summary>Bảng đáp án / Answer key</summary>

| Câu | Đáp án | LO |
|---|---|---|
| 1 | c | FL-1.1.1 (K1) |
| 2 | a, d | FL-1.1.1 (K1) |
| 3 | b | FL-1.1.2 (K2) |
| 4 | d | FL-1.2.1 (K2) |
| 5 | a | FL-1.2.2 (K1) |
| 6 | c | FL-1.2.3 (K2) |
| 7 | b | FL-1.2.3 (K2) |
| 8 | d | FL-1.3.1 (K2) |
| 9 | a | FL-1.3.1 (K2) |
| 10 | c | FL-1.3.1 (K2) |

</details>

## Tự đánh giá

| Điểm | Kết luận | Việc tiếp theo |
|---|---|---|
| ≥ 8/10 | Qua | Tick LO trong checklist, mức "Tự tin" 2 hoặc 3 |
| 6–7 | Chưa chắc | Đọc lại mục LO của các câu sai (link ở bảng lộ trình) và [lỗi hay sai mục 1–3](../kinh-nghiem/loi-hay-sai.md#3-testing-debugging-và-qa), làm lại câu sai sau 1 ngày |
| < 6 | Chưa qua | Học lại bước 3–5 của buổi này trước khi sang ngày 2, rồi làm lại cả 10 câu |

- Tick FL-1.1.1 → FL-1.3.1 trong [checklist 64 LO](../lo-trinh/checklist-64-lo.md#chương-1-fundamentals-of-testing), ghi mức "Tự tin" 1–3.
- Ghi điểm "đúng / 10" và thời gian làm vào dòng ngày 1 của [tiến độ](../tien-do.md).
- Mỗi câu sai (và câu đúng nhờ đoán) ghi một dòng vào [sổ tay lỗi sai](../so-tay-loi-sai.md), nguồn câu ghi "bài học ngày 01 câu N".

## Bẫy của chủ đề này

1. **"Chứng minh không còn defect" không bao giờ là test objective**: đi ngược nguyên tắc 1. Đề mẫu D câu 1 còn dùng hai bẫy tinh hơn: giữ quan hệ tốt với developer là việc có ích nhưng không phải test objective, và kiểm tra yêu cầu pháp lý là verification chứ không phải validation (theo giải thích của đề).
2. **Debugging sửa defect, không sửa failure**: đề mẫu C câu 2 cài lựa chọn "debugging sửa failure" và lựa chọn gán cảm tính "testing tiêu cực, debugging tích cực"; cả hai đều sai theo giải thích của đề.
3. **Testing không phải QA, cũng không bằng QC**: đề mẫu B câu 2 dùng các lựa chọn "testing là một phần của QA", "testing chính là QC"; đúng là testing là một dạng của QC, bên cạnh formal methods, simulation, prototyping (1.2.2).
4. **Hậu quả kinh doanh không phải failure**: theo giải thích đề mẫu D câu 2, khoản phạt do failure gây ra không phải failure; thiết kế sai nằm trong work product là defect, không phải error.
5. **Hỏi cách áp dụng nguyên tắc, không chỉ tên nguyên tắc**: đề mẫu B câu 3 (exhaustive testing → dùng test technique để chọn mẫu), C câu 3 (absence-of-defects fallacy → cần validation với người dùng), D câu 3 (tests wear out → đổi test case, test data). Thuộc cả "ý chính" ở bảng 7 nguyên tắc, không chỉ thuộc tên.
