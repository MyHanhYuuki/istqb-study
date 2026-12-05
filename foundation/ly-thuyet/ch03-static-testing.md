# Chương 3. Static Testing

Lý thuyết chương 3 của syllabus CTFL v4.0.1: static testing là gì, giá trị của nó, phản hồi sớm từ stakeholder và quy trình review.

- **Số câu trong đề**: 4 (K1 2 · K2 2 · K3 0) theo Exam Structure Tables v1.21
- **Thời lượng học theo syllabus**: 80 phút
- **Learning objective**: FL-3.1.1 → FL-3.2.5
- **Nguồn**: syllabus v4.0.1 chương 3; đề mẫu A–D

Ghi chú cách trích đề: ở cả 4 đề mẫu, chương 3 nằm ở câu 15–18. Đề mẫu A có thêm phần "Additional Questions" (A1–A26), trích là "Đề mẫu A câu bổ sung A11".

## Thuật ngữ cần thuộc

| Thuật ngữ | Nghĩa ngắn | Ghi chú phân biệt |
|---|---|---|
| static testing | test không cần chạy phần mềm: xem xét thủ công (review) hoặc bằng tool (static analysis) | áp dụng được cho cả verification và validation (3.1) |
| dynamic testing | test có chạy phần mềm | gây ra failure, sau đó phân tích mới ra defect (3.1.3) |
| static analysis | dùng tool kiểm tra work product có cấu trúc (code, model, văn bản có cú pháp hình thức) | không cần test case; hay được gắn vào CI (3.1) |
| review | con người đọc và đánh giá work product | work product chỉ cần đọc hiểu được là review được (3.1.1) |
| anomaly | điểm bất thường reviewer ghi nhận | chưa chắc là defect, phải phân tích ở bước communication and analysis (3.2.2) |
| informal review | review không theo quy trình định sẵn, không bắt buộc tài liệu đầu ra | mục tiêu chính: phát hiện anomaly (3.2.4) |
| walkthrough | review do chính author dẫn dắt | nhiều mục tiêu, có cả đào tạo reviewer, tạo đồng thuận (3.2.4) |
| technical review | review do reviewer giỏi chuyên môn thực hiện, moderator dẫn dắt | mục tiêu chính: đồng thuận và ra quyết định về vấn đề kỹ thuật (3.2.4) |
| inspection | loại review hình thức nhất, theo đủ quy trình chung | mục tiêu chính: tìm nhiều anomaly nhất; thu metrics; author không được làm review leader hay scribe (3.2.4) |
| formal review | review theo quy trình, có tài liệu đầu ra | càng hình thức thì càng nhiều task trong mỗi activity (3.2.2) |
| moderator (facilitator) | người điều phối buổi họp review | khác review leader: leader chịu trách nhiệm tổng thể, tổ chức review (3.2.3) |
| scribe (recorder) | người tổng hợp anomaly và ghi biên bản | khác reviewer: reviewer là người thực hiện review (3.2.3) |

### FL-3.1.1 (K1) Recognize types of work products that can be examined by static testing — Sản phẩm nào static test được

**Lý thuyết** (theo syllabus mục 3.1 và 3.1.1)

- Hầu như work product nào cũng static test được, ví dụ: requirement specification, source code, test plan, test case, product backlog item, test charter, project documentation, contract, model.
- Để review: work product chỉ cần đọc và hiểu được.
- Để static analysis: work product cần có cấu trúc để tool kiểm tra theo, ví dụ model, code, văn bản có cú pháp hình thức.
- Không phù hợp cho static testing: thứ con người khó diễn giải và không nên đưa vào tool phân tích, ví dụ executable code của bên thứ ba (vì lý do pháp lý).
- Mục tiêu của static testing: nâng chất lượng, phát hiện defect, đánh giá các đặc tính như readability, completeness, correctness, testability, consistency (3.1).
- Tester cùng business representative (Product Owner, business analyst) và developer tham gia example mapping, viết user story chung, backlog refinement để user story đạt tiêu chí như Definition of Ready; review giúp user story đầy đủ, dễ hiểu, có acceptance criteria test được (3.1).

**Giải thích và ví dụ**

- Review user story "Khách hàng đặt lại mật khẩu qua email": tester hỏi link hết hạn sau bao lâu, sai email thì báo gì; câu hỏi này lộ ra acceptance criteria còn thiếu, trước khi dòng code nào được viết.
- Static analysis: linter chạy trên code TypeScript báo biến khai báo mà không dùng; spelling checker, readability tool cho tài liệu cũng là static analysis tool (3.1).
- Không static test được: thư viện `.dll` mua của bên thứ ba, hợp đồng cấm dịch ngược; người không đọc được, tool cũng không được phép phân tích.

**Đề hay cho**

- Đề mẫu D câu 15: chọn thứ KHÔNG thể static test trong một danh sách gồm tài liệu dự án và một dạng code con người không đọc được.
- Đề mẫu A câu bổ sung A11: cho danh sách work product (yêu cầu nghiệp vụ, lịch, ngân sách test, code thực thi của bên thứ ba, user story) và hỏi nhóm nào review được.
- Từ khóa hay gặp: "can be examined", "CANNOT be examined", "can be reviewed".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Review user story trong buổi backlog refinement hoặc three amigos, ghi câu hỏi ngay vào ticket.
- Linter và static analysis (ví dụ ESLint, SonarQube) chạy tự động trong pipeline CI ở mỗi pull request.
- Test case và test script của đồng nghiệp cũng được review qua pull request như code.

**Thực tế hay gặp**

- Team chỉ review code, bỏ qua review requirement và test case, nên defect trong requirement lọt tới tận lúc test chạy.
- Hợp đồng, tài liệu vận hành, test plan không ai review vì "không phải code".

**Lưu ý khi thi**

- Syllabus nói "almost any work product": đáp án kiểu "chỉ code mới static test được" là sai.
- Phân biệt điều kiện: review cần đọc hiểu được; static analysis cần cấu trúc, cú pháp hình thức.
- Câu hỏi dạng CANNOT: tìm thứ con người không đọc được và không được phép phân tích bằng tool (code thực thi của bên thứ ba, code đã mã hóa).
- Lịch, ngân sách, hợp đồng, test charter đều review được, đừng loại chỉ vì "không phải tài liệu kỹ thuật".

### FL-3.1.2 (K2) Explain the value of static testing — Giá trị của static testing

**Lý thuyết** (theo syllabus mục 3.1 và 3.1.2)

- Phát hiện defect ở giai đoạn sớm nhất của SDLC, đúng nguyên tắc early testing (mục 1.3).
- Tìm được defect mà dynamic testing không tìm được: unreachable code, design pattern không được implement như mong muốn, defect trong work product không chạy được.
- Đánh giá chất lượng và tạo sự tin cậy (confidence) vào work product; review requirement giúp stakeholder chắc requirement mô tả đúng nhu cầu thật.
- Làm sớm nên tạo hiểu biết chung (shared understanding) và cải thiện giao tiếp giữa stakeholder; vì vậy nên mời nhiều loại stakeholder tham gia.
- Review có thể tốn kém, nhưng tổng chi phí dự án thường thấp hơn nhiều so với không review, vì bớt công sửa defect muộn.
- Static analysis tìm một số loại code defect hiệu quả hơn dynamic testing, thường dẫn tới ít code defect hơn và tổng effort phát triển thấp hơn.
- Static analysis tìm vấn đề trước dynamic testing, thường ít effort hơn vì không cần test case; ngoài code defect còn dùng đánh giá maintainability và security (3.1).

**Giải thích và ví dụ**

- Requirement ghi "giảm 10 % cho khách VIP" mà không định nghĩa VIP: review mất 10 phút để hỏi lại. Nếu lọt tới acceptance test thì phải sửa code, sửa test, chạy lại regression (số liệu ví dụ tự đặt).
- Một nhánh `else` không bao giờ chạy tới được: dynamic testing không có input nào đi vào nhánh đó, còn static analysis báo ngay là unreachable code.

**Đề hay cho**

- Đề mẫu A câu 15: chọn ý KHÔNG phải lợi ích của static testing; ý sai đảo ngược early testing (cho rằng tìm defect muộn thì quản lý defect rẻ hơn).
- Đề mẫu D câu 16: so sánh tập defect mà static testing và dynamic testing tìm được, chọn phát biểu đúng về quan hệ giữa hai tập.
- Từ khóa hay gặp: "benefit", "value", "NOT a benefit", "early".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Đặt quality gate trong CI: static analysis báo lỗi mức cao thì không cho merge.
- Đếm số câu hỏi / defect tìm được khi review requirement để cho thấy giá trị của review với quản lý.

**Thực tế hay gặp**

- Review bị cắt đầu tiên khi trễ tiến độ vì "tốn thời gian", rồi defect requirement quay lại ở giai đoạn test với chi phí cao hơn.
- Static analysis bật lên nhưng có hàng nghìn cảnh báo cũ, team quen bỏ qua nên cảnh báo mới cũng bị lờ đi.

**Lưu ý khi thi**

- Đáp án nói "tìm defect muộn thì rẻ hơn / quản lý defect dễ hơn" luôn sai.
- Syllabus không nói review rẻ: review "can be costly", nhưng tổng chi phí dự án thấp hơn (3.1.2).
- Không loại nào tìm được mọi thứ loại kia tìm được: static và dynamic bổ sung cho nhau, có loại defect chỉ một bên tìm được (3.1.3). Đáp án kiểu "static tìm được tất cả defect của dynamic và thêm nữa" là sai.
- Giá trị của static testing còn gồm shared understanding, giao tiếp tốt hơn, không chỉ "tìm defect".

### FL-3.1.3 (K2) Compare and contrast static testing and dynamic testing — Static và dynamic testing khác nhau thế nào

**Lý thuyết** (theo syllabus mục 3.1.3)

- Hai loại bổ sung cho nhau, cùng mục tiêu hỗ trợ phát hiện defect, nhưng có loại defect chỉ static hoặc chỉ dynamic tìm được.
- Static tìm defect trực tiếp; dynamic gây ra failure, sau đó phân tích mới tìm ra defect liên quan.
- Static dễ tìm defect nằm trên đường code hiếm khi chạy hoặc khó chạy tới bằng dynamic testing.
- Static áp dụng được cho work product không chạy được; dynamic chỉ áp dụng cho work product chạy được.
- Static đo được đặc tính chất lượng không phụ thuộc việc chạy code (ví dụ maintainability); dynamic đo đặc tính phụ thuộc việc chạy code (ví dụ performance efficiency).
- Loại defect dễ và / hoặc rẻ hơn khi tìm bằng static testing:
  - defect trong requirement: inconsistency, ambiguity, contradiction, omission, inaccuracy, duplication;
  - design defect: cấu trúc database kém hiệu quả, chia module kém;
  - một số coding defect: biến chưa có giá trị, biến chưa khai báo, code không chạy tới được hoặc trùng lặp, code quá phức tạp;
  - lệch chuẩn (ví dụ không theo naming convention);
  - interface specification sai (số lượng, kiểu, thứ tự tham số không khớp);
  - một số security vulnerability (ví dụ buffer overflow);
  - thiếu hoặc sai coverage của test basis (ví dụ thiếu test cho một acceptance criterion).

**Giải thích và ví dụ**

| Tiêu chí | Static testing | Dynamic testing |
|---|---|---|
| Có chạy phần mềm không | không | có |
| Tìm ra gì | defect, trực tiếp | failure, phân tích ra defect |
| Áp dụng cho | mọi work product đọc được / có cấu trúc | chỉ work product chạy được |
| Đặc tính chất lượng đo được | không phụ thuộc chạy code, ví dụ maintainability | phụ thuộc chạy code, ví dụ performance efficiency |
| Ví dụ defect | biến khai báo mà không dùng, requirement mâu thuẫn | response time quá lâu, tốn quá nhiều memory khi chạy |

- Đọc thiết kế thấy hai mục đặt giới hạn đăng nhập sai là 3 lần và 5 lần: static.
- Trang báo cáo tải mất 12 giây khi có 200 user: phải chạy mới thấy, dynamic.

**Đề hay cho**

- Đề mẫu B câu 15: chọn defect static tìm được mà dynamic thì không (đáp án gắn với code không có đường nào chạy tới).
- Đề mẫu C câu 15: cho 5 defect mẫu (mâu thuẫn trong design specification, response time, đường code không tới được, biến khai báo không dùng, memory khi chạy) và chọn nhóm phù hợp với static testing.
- Đề mẫu A câu bổ sung A12: chọn các phát biểu đúng về static testing, xen lẫn các phát biểu thật ra thuộc dynamic testing (hành vi bên ngoài bất thường, failure khi chạy).
- Từ khóa hay gặp: "rather than dynamic testing", "but NOT by dynamic testing".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Kết hợp cả hai: static analysis và review ở pull request, unit / API / E2E test chạy sau đó trong pipeline.
- Review test case đối chiếu với acceptance criteria để tìm acceptance criterion chưa có test (gap về coverage).

**Thực tế hay gặp**

- Coi linter "pass" là code đúng, trong khi static analysis không kiểm tra được logic nghiệp vụ khi chạy.
- Bug hiệu năng, memory leak bị kỳ vọng sẽ tìm ra khi review code; thường chỉ lộ ra khi chạy với dữ liệu thật.

**Lưu ý khi thi**

- Từ "failure", "khi chạy", "response time", "memory", "performance" trong đáp án → nghiêng về dynamic.
- Từ "unreachable", "undeclared / unused variable", "coding standard", "requirement mâu thuẫn / mơ hồ" → nghiêng về static.
- Maintainability đo bằng static; performance efficiency đo bằng dynamic (3.1.3).
- Review tìm defect, không tìm failure.

### FL-3.2.1 (K1) Identify the benefits of early and frequent stakeholder feedback — Lợi ích của phản hồi sớm và thường xuyên

**Lý thuyết** (theo syllabus mục 3.2.1)

- Phản hồi sớm và thường xuyên giúp báo sớm các vấn đề chất lượng tiềm ẩn.
- Stakeholder ít tham gia thì sản phẩm có thể không khớp tầm nhìn ban đầu hoặc hiện tại của họ; hậu quả: rework tốn kém, trễ deadline, đổ lỗi, thậm chí dự án thất bại.
- Phản hồi thường xuyên ngăn hiểu sai requirement và giúp thay đổi requirement được hiểu, được implement sớm hơn.
- Team hiểu rõ hơn thứ mình đang xây, tập trung vào feature mang lại nhiều giá trị nhất và tác động tích cực nhất tới các risk đã xác định.

**Giải thích và ví dụ**

- Demo cuối sprint, Product Owner thấy màn hình checkout thiếu chọn phương thức giao hàng: sửa ở sprint sau, thay vì phát hiện lúc UAT trước ngày release.
- Không có phản hồi: team làm đúng tài liệu đã ký 3 tháng trước, nhưng nhu cầu kinh doanh đã đổi, sản phẩm giao ra không ai dùng.

**Đề hay cho**

- Đề mẫu A câu 16, đề mẫu B câu 16, đề mẫu C câu 16: cùng dạng "chọn MỘT lợi ích của early and frequent (stakeholder) feedback"; đáp án đúng bám sát một ý trong 3.2.1 (tránh hiểu sai requirement; báo sớm vấn đề chất lượng; thay đổi requirement được hiểu và implement sớm).
- Phương án nhiễu hay gặp: đo năng suất từng developer, Product Owner được đổi requirement tùy ý, ép khách hàng xếp ưu tiên requirement, cải tiến test process cho dự án sau.
- Từ khóa hay gặp: "early and frequent feedback", "benefit".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Sprint review / demo định kỳ, cho stakeholder dùng thử bản build trên môi trường staging.
- Tester mang câu hỏi mở về requirement tới buổi refinement thay vì tự đoán.

**Thực tế hay gặp**

- Stakeholder bận, không tới demo; phản hồi dồn lại tới cuối dự án.
- Phản hồi đến qua chat riêng, không ghi vào backlog, nên thay đổi requirement bị thất lạc.

**Lưu ý khi thi**

- LO K1: chọn đáp án gần chữ syllabus nhất.
- Loại đáp án dùng phản hồi để đánh giá con người (ai làm chậm, ai kém).
- Loại đáp án kiểu "stakeholder được đổi requirement bao nhiêu lần cũng được": lợi ích là thay đổi được hiểu và implement sớm, không phải đổi tùy ý.
- Lợi ích cho dự án đang làm, không phải chỉ "bài học cho dự án sau".

### FL-3.2.2 (K2) Summarize the activities of the review process — Các activity của quy trình review

**Lý thuyết** (theo syllabus mục 3.2.2)

- Chuẩn ISO/IEC 20246 định nghĩa một quy trình review chung, có cấu trúc nhưng linh hoạt, điều chỉnh được theo tình huống.
- Review càng hình thức thì càng cần nhiều task trong mỗi activity.
- Work product lớn có thể cần chạy quy trình review nhiều lần mới phủ hết.
- 5 activity:
  - **Planning**: xác định phạm vi review: mục đích, work product, quality characteristic cần đánh giá, vùng cần tập trung, exit criteria, thông tin hỗ trợ (ví dụ standard), effort và khung thời gian.
  - **Review initiation**: đảm bảo mọi người, mọi thứ sẵn sàng: ai cũng truy cập được work product, hiểu vai trò, trách nhiệm và có đủ thứ cần để review.
  - **Individual review**: từng reviewer tự review, dùng một hoặc nhiều review technique (ví dụ checklist-based, scenario-based), ghi lại mọi anomaly, đề xuất và câu hỏi.
  - **Communication and analysis**: anomaly chưa chắc là defect nên phải phân tích, thảo luận; với mỗi anomaly quyết định status, ownership, hành động cần làm; thường làm trong review meeting, đồng thời quyết định mức chất lượng của work product và follow-up; có thể cần follow-up review.
  - **Fixing and reporting**: mỗi defect có một defect report để theo dõi việc sửa; đạt exit criteria thì work product được chấp nhận; báo cáo kết quả review.

**Giải thích và ví dụ**

Review tài liệu đặc tả 40 trang của module thanh toán:

| Activity | Việc cụ thể |
|---|---|
| Planning | chọn 12 trang về hoàn tiền, tập trung completeness và testability, exit criteria "không còn anomaly mức nghiêm trọng", hẹn 3 ngày |
| Review initiation | gửi link tài liệu và checklist, giải thích ai là scribe, ai là reviewer |
| Individual review | mỗi người tự đọc theo checklist, ghi anomaly vào bảng chung |
| Communication and analysis | họp 1 giờ: anomaly nào là defect, ai sửa, có cần review lại không |
| Fixing and reporting | author sửa, defect được theo dõi tới khi đóng, báo cáo kết quả review |

**Đề hay cho**

- Đề mẫu B câu 17: ghép 4 mô tả task (chọn quality characteristic và exit criteria; mọi người truy cập được work product; tìm anomaly; thảo luận anomaly) với 4 activity.
- Đề mẫu D câu 17: cho 5 mô tả activity viết bằng lời khác syllabus, xếp đúng thứ tự trong quy trình.
- Đề mẫu A câu bổ sung A13: chọn phát biểu đúng về formal review (phương án nhiễu: defect tìm trong review không cần report).
- Từ khóa hay gặp: "BEST matches", "CORRECT sequence", "review activities".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Review qua pull request gộp nhiều activity: mở PR (initiation), mỗi người comment (individual review), trao đổi trong thread (communication and analysis), sửa và approve (fixing and reporting).
- Review tài liệu quan trọng thì vẫn hẹn họp và có checklist.

**Thực tế hay gặp**

- Bỏ planning: không có exit criteria nên không biết khi nào review xong.
- Comment trong review không được theo dõi tới cùng, defect "đã thống nhất sửa" nhưng không ai sửa.

**Lưu ý khi thi**

- Thuộc thứ tự: Planning → Review initiation → Individual review → Communication and analysis → Fixing and reporting.
- Exit criteria và quality characteristic được xác định ở Planning, không phải Review initiation.
- "Đảm bảo mọi người truy cập được work product, hiểu vai trò" là Review initiation.
- Quyết định status, ownership của anomaly là Communication and analysis; tạo defect report là Fixing and reporting.
- Defect tìm trong review vẫn phải report; anomaly chưa chắc là defect.

### FL-3.2.3 (K1) Recall which responsibilities are assigned to the principal roles when performing reviews — Vai trò trong review

**Lý thuyết** (theo syllabus mục 3.2.3)

- Một người có thể đảm nhận nhiều vai trò.
- Các vai trò chính:

| Vai trò | Trách nhiệm |
|---|---|
| Manager | quyết định review cái gì; cấp nguồn lực (người, thời gian) |
| Author | tạo và sửa work product được review |
| Moderator (facilitator) | đảm bảo buổi họp review hiệu quả: hòa giải, quản lý thời gian, giữ môi trường an toàn để ai cũng nói thẳng |
| Scribe (recorder) | tổng hợp anomaly từ reviewer, ghi thông tin review như quyết định và anomaly mới phát hiện trong buổi họp |
| Reviewer | thực hiện review; có thể là người trong dự án, chuyên gia nghiệp vụ hoặc stakeholder bất kỳ |
| Review leader | chịu trách nhiệm tổng thể: quyết định ai tham gia, tổ chức review ở đâu, khi nào |

- Chuẩn ISO/IEC 20246 mô tả thêm các vai trò chi tiết hơn.

**Giải thích và ví dụ**

- Review test plan: trưởng nhóm QA (manager) quyết định cần review và dành 2 giờ cho team; tester viết plan (author) sửa theo góp ý; một senior tester (review leader) mời người và đặt lịch; scrum master (moderator) điều phối buổi họp; một tester khác (scribe) ghi biên bản; BA và developer là reviewer.

**Đề hay cho**

- Đề mẫu B câu 18: ghép 4 vai trò (scribe, review leader, facilitator, manager) với 4 trách nhiệm.
- Đề mẫu D câu 18: hỏi ai đảm bảo buổi họp hiệu quả và mọi người nói tự do; một phương án nhiễu là tên vai trò không có trong syllabus.
- Đề mẫu A câu bổ sung A14: hỏi manager có thể làm gì trong formal review.
- Từ khóa hay gặp: "responsible for", "BEST matches the roles".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Team nhỏ thường gộp vai trò: review leader kiêm moderator, một reviewer kiêm scribe.
- Với tài liệu quan trọng, nên tách moderator khỏi author để góp ý thẳng hơn.

**Thực tế hay gặp**

- Author tự điều phối và tự ghi biên bản, dễ bỏ qua góp ý khó nghe.
- Không ai làm scribe, sau buổi họp mỗi người nhớ quyết định một kiểu.

**Lưu ý khi thi**

- Manager: quyết định review cái gì + cấp nguồn lực. Review leader: trách nhiệm tổng thể, chọn người, tổ chức thời gian địa điểm. Hai vai này hay bị tráo nhau.
- Moderator = facilitator; scribe = recorder: đề có thể dùng tên phụ.
- "Mediation, time management, safe environment" → moderator; "ghi quyết định, anomaly mới trong buổi họp" → scribe.
- Tên vai trò lạ không có trong 3.2.3 (ví dụ "chairperson") thường là phương án nhiễu.

### FL-3.2.4 (K2) Compare and contrast the different review types — So sánh các loại review

**Lý thuyết** (theo syllabus mục 3.2.4)

- Có nhiều loại review, từ informal tới formal; mức hình thức phụ thuộc: SDLC đang theo, độ trưởng thành của quy trình, độ quan trọng và phức tạp của work product, yêu cầu pháp lý, nhu cầu audit trail.
- Cùng một work product có thể review bằng nhiều loại, ví dụ informal trước, formal sau.
- Chọn loại review dựa trên mục tiêu và cả nhu cầu dự án, nguồn lực, loại work product, risk, lĩnh vực kinh doanh, văn hóa công ty.
- Bốn loại hay dùng:

| Loại | Ai dẫn dắt | Mục tiêu chính | Điểm nhận dạng |
|---|---|---|---|
| Informal review | syllabus không quy định | phát hiện anomaly | không theo quy trình định sẵn, không bắt buộc tài liệu đầu ra |
| Walkthrough | author | nhiều mục tiêu: đánh giá chất lượng, tạo confidence, đào tạo reviewer, tạo đồng thuận, ý tưởng mới, giúp author tiến bộ, phát hiện anomaly | individual review trước buổi họp có thể có nhưng không bắt buộc |
| Technical review | moderator | đồng thuận và ra quyết định về vấn đề kỹ thuật; ngoài ra phát hiện anomaly, đánh giá chất lượng, ý tưởng mới, giúp author tiến bộ | reviewer có chuyên môn kỹ thuật |
| Inspection | syllabus chỉ nói author không được làm review leader | tìm được nhiều anomaly nhất; ngoài ra đánh giá chất lượng, tạo confidence, giúp author tiến bộ | hình thức nhất, theo đủ quy trình chung 3.2.2; thu metrics để cải tiến SDLC và chính quy trình inspection; author không được làm review leader hay scribe |

**Giải thích và ví dụ**

- Dev nhờ đồng nghiệp xem nhanh đoạn code qua chat: informal review.
- BA trình bày đặc tả mới cho cả team, vừa giải thích vừa nhận góp ý: walkthrough.
- Kiến trúc sư và các senior dev họp chọn giữa hai phương án lưu cache, có moderator điều phối: technical review.
- Đặc tả phần mềm thiết bị y tế: quy trình đầy đủ, checklist, thu số anomaly trên mỗi trang để cải tiến quy trình: inspection.

**Đề hay cho**

- Đề mẫu A câu 17: cho một bộ thuộc tính (có scribe, mục đích đánh giá chất lượng, author dẫn buổi họp, có chuẩn bị cá nhân, có báo cáo) và hỏi loại review nào khả năng cao nhất; manh mối quyết định là ai dẫn dắt.
- Đề mẫu C câu 17: ghép 4 loại review với 4 mô tả mục tiêu.
- Từ khóa hay gặp: "MOST likely", "review type", "led by".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Đa số team phần mềm thương mại dùng informal review và walkthrough; inspection gặp ở lĩnh vực an toàn, y tế, hàng không, ngân hàng có yêu cầu audit.
- Pull request review thường nằm giữa informal review và technical review, tùy team có quy định hay không.

**Thực tế hay gặp**

- Gọi tên "inspection" cho một buổi đọc lướt không checklist, không metrics.
- Walkthrough biến thành buổi author thuyết trình, reviewer không chuẩn bị nên ít góp ý.

**Lưu ý khi thi**

- "Led by the author" → walkthrough.
- "Moderator dẫn dắt, reviewer giỏi kỹ thuật, ra quyết định kỹ thuật" → technical review.
- "Most formal, full process, metrics, maximum number of anomalies, author không làm leader / scribe" → inspection.
- "Không quy trình, không tài liệu đầu ra bắt buộc" → informal review.
- Theo giải thích của đề mẫu A câu 17: chuẩn bị cá nhân và báo cáo review có thể có ở mọi loại, nên không dùng để phân biệt; hãy tìm thuộc tính "độc quyền" của từng loại.

### FL-3.2.5 (K1) Recall the factors that contribute to a successful review — Yếu tố giúp review thành công

**Lý thuyết** (theo syllabus mục 3.2.5)

- Mục tiêu rõ ràng và exit criteria đo được; đánh giá người tham gia không bao giờ được là mục tiêu.
- Chọn loại review phù hợp với mục tiêu, loại work product, người tham gia, nhu cầu và bối cảnh dự án.
- Review từng phần nhỏ để reviewer không mất tập trung khi review cá nhân và / hoặc khi họp.
- Đưa phản hồi từ review tới stakeholder và author để họ cải thiện sản phẩm và cách làm.
- Cho người tham gia đủ thời gian chuẩn bị.
- Có sự ủng hộ của quản lý cho quy trình review.
- Đưa review thành một phần văn hóa tổ chức để thúc đẩy học hỏi và cải tiến quy trình.
- Đào tạo đủ cho mọi người tham gia để biết làm đúng vai trò.
- Điều phối (facilitate) buổi họp.

**Giải thích và ví dụ**

- Tài liệu 120 trang chia thành 4 buổi, mỗi buổi 30 trang, thay vì một buổi 4 giờ.
- Gửi tài liệu trước 2 ngày làm việc thay vì gửi sáng cùng ngày họp.
- Không dùng số defect tìm được trong code của một người để chấm điểm người đó.

**Đề hay cho**

- Đề mẫu A câu 18: chọn ý KHÔNG phải success factor; theo giải thích đề, ý sai dùng chữ "failure" trong khi review tìm defect chứ không tìm failure.
- Đề mẫu C câu 18: chọn ý là success factor; phương án nhiễu gồm cho manager làm reviewer, lấy đánh giá reviewer làm mục tiêu, gom mỗi buổi đúng một tài liệu.
- Từ khóa hay gặp: "successful review", "contributes to", "NOT a factor".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Giới hạn kích thước pull request (ví dụ vài trăm dòng) để review kỹ được.
- Có checklist review cho requirement và test case, cập nhật theo lỗi hay gặp.

**Thực tế hay gặp**

- Review lấy số lỗi để đánh giá hiệu suất, author bắt đầu giấu lỗi hoặc phản ứng phòng thủ.
- Review tài liệu khổng lồ trong một buổi, phần cuối gần như không ai đọc.

**Lưu ý khi thi**

- "Evaluation of participants" là mục tiêu thì luôn sai.
- Management support (ủng hộ, cấp nguồn lực) khác với manager tham gia làm reviewer; syllabus không nói manager phải làm reviewer.
- "Chia nhỏ work product" luôn là success factor.
- Đáp án dùng "failure" cho kết quả review là dấu hiệu sai: review tìm defect.
