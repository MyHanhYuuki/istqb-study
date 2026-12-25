# Chương 3. Static Testing

Lý thuyết chương 3 của syllabus CTFL v4.0.1: static testing là gì, giá trị của nó, phản hồi sớm từ stakeholder và quy trình review.

- **Chứng chỉ**: CTFL v4.0.1
- **Chương**: 3
- **LO**: FL-3.1.1 → FL-3.2.5 (8 LO: K1 4 · K2 4)
- **Loại**: lý thuyết
- **Thời gian**: 80 phút (thời lượng học tối thiểu theo syllabus)
- **Số câu trong đề**: 4 (K1 2 · K2 2 · K3 0) theo Exam Structure Tables v1.21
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

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Review user story trong buổi backlog refinement hoặc three amigos, ghi câu hỏi ngay vào ticket.
> - Linter và static analysis (ví dụ ESLint, SonarQube) chạy tự động trong pipeline CI ở mỗi pull request.
> - Test case và test script của đồng nghiệp cũng được review qua pull request như code.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Team chỉ review code, bỏ qua review requirement và test case, nên defect trong requirement lọt tới tận lúc test chạy.
> - Hợp đồng, tài liệu vận hành, test plan không ai review vì "không phải code".

**Lưu ý khi thi**

- Syllabus nói "almost any work product": đáp án kiểu "chỉ code mới static test được" là sai.
- Phân biệt điều kiện: review cần đọc hiểu được; static analysis cần cấu trúc, cú pháp hình thức.
- Câu hỏi dạng CANNOT: tìm thứ con người không đọc được và không được phép phân tích bằng tool (code thực thi của bên thứ ba, code đã mã hóa).
- Lịch, ngân sách, hợp đồng, test charter đều review được, đừng loại chỉ vì "không phải tài liệu kỹ thuật".

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: D câu 15, A câu bổ sung A11; dạng hay gặp: cho danh sách work product (tài liệu dự án, lịch, ngân sách, user story, code thực thi của bên thứ ba) rồi hỏi thứ nào KHÔNG static test được hoặc nhóm nào review được; từ khóa: "can be examined", "CANNOT be examined", "can be reviewed".

**Câu 1** · K1 · FL-3.1.1

Which of the following statements about work products and static testing is TRUE?<br>
*Phát biểu nào sau đây về work product và static testing là ĐÚNG?*

a) Only source code and models can be examined by static testing, because a formal syntax is required<br>
*Chỉ source code và model mới được static testing xem xét, vì cần có cú pháp hình thức (formal syntax)*

b) A test charter prepared for an exploratory testing session can be reviewed<br>
*Một test charter soạn cho một phiên exploratory testing có thể được review*

c) A contract cannot be reviewed, because it is not a technical work product<br>
*Một hợp đồng (contract) không thể được review, vì nó không phải work product kỹ thuật*

d) Third-party executable code can always be reviewed, as long as it was compiled from readable source code<br>
*Code thực thi của bên thứ ba luôn có thể được review, miễn là nó được biên dịch từ source code đọc được*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K1 · FL-3.1.1

b) is correct: almost any work product can be statically tested; a test charter is one of the syllabus examples (3.1.1). A review only needs the work product to be readable and understandable.<br>
*b) đúng: hầu như work product nào cũng static test được; test charter nằm ngay trong ví dụ của syllabus (3.1.1). Để review chỉ cần đọc hiểu được.*

a) is wrong: a formal syntax is needed only for static analysis; reviews can be applied to any work product that can be read and understood.<br>
*a) sai: cú pháp hình thức chỉ cần cho static analysis; review dùng được với mọi work product đọc hiểu được.*

c) is wrong: a contract is also a syllabus example; it does not have to be a technical document.<br>
*c) sai: contract cũng là ví dụ syllabus nêu; không cần là tài liệu kỹ thuật.*

d) is wrong: third-party executable code is the syllabus example of a work product not suitable for static testing (hard for people to read, and should not be analysed for legal reasons); what it was compiled from does not matter.<br>
*d) sai: code thực thi của bên thứ ba là ví dụ syllabus nêu là không phù hợp cho static testing (con người khó đọc, không nên phân tích vì lý do pháp lý); nó được biên dịch từ gì không quan trọng.*

Tip: an option with "only" that narrows the scope of static testing is almost always wrong.<br>
*Mẹo: đáp án có "only" thu hẹp phạm vi static testing gần như luôn sai.*

Nguồn: CTFL v4.0.1, mục 3.1.1
</details>

**Câu 2** · K1 · FL-3.1.1

Which of the following work products is LEAST suitable for static testing?<br>
*Work product nào sau đây ÍT phù hợp NHẤT với static testing?*

a) The acceptance criteria of a user story<br>
*Acceptance criteria của một user story*

b) The test plan for the next release<br>
*Test plan cho bản phát hành (release) tiếp theo*

c) A licensed binary library from a third party whose license forbids analysing it<br>
*Một thư viện binary có bản quyền của bên thứ ba, mà license cấm phân tích nó*

d) The project budget and schedule<br>
*Ngân sách và lịch trình (budget and schedule) của dự án*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K1 · FL-3.1.1

c) is correct: people cannot read a binary library, and the license forbids analysing it, so it cannot be fed to a tool either; this is exactly the kind the syllabus calls unsuitable (3.1.1).<br>
*c) đúng: thư viện dạng binary thì con người không đọc được, còn license cấm phân tích nên cũng không được đưa vào tool; đây đúng loại syllabus nói là không phù hợp (3.1.1).*

a) is wrong: user stories and acceptance criteria are the most common review items (backlog refinement, Definition of Ready).<br>
*a) sai: user story và acceptance criteria là đối tượng review hay gặp nhất (backlog refinement, Definition of Ready).*

b) is wrong: a test plan is a syllabus example.<br>
*b) sai: test plan là ví dụ syllabus nêu.*

d) is wrong: budget and schedule are project documents; they can be read and understood, so they can be reviewed.<br>
*d) sai: budget và schedule là tài liệu dự án, đọc hiểu được nên review được.*

Tip: look for the item that meets both conditions: "people cannot read it" and "tools are not allowed to analyse it".<br>
*Mẹo: tìm thứ thỏa cả hai điều kiện "con người không đọc được" và "tool không được phép phân tích".*

Nguồn: CTFL v4.0.1, mục 3.1.1
</details>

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

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Đặt quality gate trong CI: static analysis báo lỗi mức cao thì không cho merge.
> - Đếm số câu hỏi / defect tìm được khi review requirement để cho thấy giá trị của review với quản lý.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Review bị cắt đầu tiên khi trễ tiến độ vì "tốn thời gian", rồi defect requirement quay lại ở giai đoạn test với chi phí cao hơn.
> - Static analysis bật lên nhưng có hàng nghìn cảnh báo cũ, team quen bỏ qua nên cảnh báo mới cũng bị lờ đi.

**Lưu ý khi thi**

- Đáp án nói "tìm defect muộn thì rẻ hơn / quản lý defect dễ hơn" luôn sai.
- Syllabus không nói review rẻ: review "can be costly", nhưng tổng chi phí dự án thấp hơn (3.1.2).
- Không loại nào tìm được mọi thứ loại kia tìm được: static và dynamic bổ sung cho nhau, có loại defect chỉ một bên tìm được (3.1.3). Đáp án kiểu "static tìm được tất cả defect của dynamic và thêm nữa" là sai.
- Giá trị của static testing còn gồm shared understanding, giao tiếp tốt hơn, không chỉ "tìm defect".

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 15, D câu 16; dạng hay gặp: chọn ý KHÔNG phải lợi ích (ý sai đảo ngược early testing, cho rằng tìm defect muộn thì quản lý rẻ hơn) hoặc chọn phát biểu đúng về quan hệ giữa tập defect static và dynamic tìm được; từ khóa: "benefit", "value", "NOT a benefit", "early".

**Câu 3** · K2 · FL-3.1.2

Which of the following is NOT a value of static testing?<br>
*Điều nào sau đây KHÔNG phải là giá trị của static testing?*

a) It allows most dynamic testing to be dropped, because reviews are always cheaper than test execution<br>
*Nó cho phép bỏ phần lớn dynamic testing, vì review luôn rẻ hơn thực thi test*

b) Defects in requirements can be found before they are implemented in code<br>
*Defect trong requirement có thể được tìm ra trước khi chúng được hiện thực trong code*

c) Stakeholders gain a shared understanding of the work product being reviewed<br>
*Các stakeholder có được hiểu biết chung (shared understanding) về work product đang được review*

d) Defects such as unreachable code can be found, which dynamic testing would hardly reveal<br>
*Có thể tìm được các defect như unreachable code, loại mà dynamic testing khó phát hiện*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-3.1.2

a) is correct (that is, it is the false statement): the syllabus says reviews "can be costly", only that the overall project cost is usually lower; static and dynamic testing complement each other, they do not replace each other (3.1.2, 3.1.3).<br>
*a) đúng (tức là phát biểu sai): syllabus nói review "can be costly", chỉ là tổng chi phí dự án thường thấp hơn; static và dynamic bổ sung cho nhau, không thay thế nhau (3.1.2, 3.1.3).*

b) is a value: defects are detected at the earliest point in the SDLC, in line with the early testing principle.<br>
*b) là giá trị: phát hiện defect sớm nhất trong SDLC, đúng nguyên tắc early testing.*

c) is a value: it creates shared understanding and improves communication among stakeholders.<br>
*c) là giá trị: tạo shared understanding, cải thiện giao tiếp giữa stakeholder.*

d) is a value: static testing finds defects that dynamic testing finds hard or impossible to find, for example unreachable code.<br>
*d) là giá trị: static tìm được defect mà dynamic khó hoặc không tìm được, ví dụ unreachable code.*

Tip: the words "always", "dropped", "replace" in an option about static testing signal a wrong option.<br>
*Mẹo: chữ "always", "dropped", "replace" trong phương án về static testing là dấu hiệu sai.*

Nguồn: CTFL v4.0.1, mục 3.1.2
</details>

**Câu 4** · K2 · FL-3.1.2

For one year, a team has reviewed all specifications and run static analysis on every code change.<br>
*Trong một năm, một nhóm đã review mọi bản đặc tả và chạy static analysis trên mọi thay đổi code.*

Which of the following outcomes is MOST likely to be attributed to this practice?<br>
*Kết quả nào sau đây có NHIỀU KHẢ NĂNG NHẤT là nhờ cách làm này?*

a) Performance testing is no longer needed, because static analysis measures the response time<br>
*Không còn cần performance testing, vì static analysis đo được thời gian phản hồi (response time)*

b) Fewer reviews are needed over time, because the cost of reviews is negligible<br>
*Theo thời gian cần ít review hơn, vì chi phí review không đáng kể*

c) All defects that dynamic testing would have found were found earlier<br>
*Mọi defect mà dynamic testing lẽ ra tìm thấy đều đã được tìm ra sớm hơn*

d) The overall project cost is lower, because fewer defects have to be fixed late in the SDLC<br>
*Tổng chi phí dự án thấp hơn, vì ít defect phải sửa muộn trong SDLC hơn*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-3.1.2

d) is correct: reviews can be costly, but the overall project cost is usually much lower because less effort is spent fixing defects late; static analysis usually leads to fewer code defects and lower overall development effort (3.1.2).<br>
*d) đúng: review có thể tốn kém nhưng tổng chi phí dự án thường thấp hơn nhiều vì bớt công sửa defect muộn; static analysis thường dẫn tới ít code defect hơn và tổng effort phát triển thấp hơn (3.1.2).*

a) is wrong: response time depends on executing the code; it is a characteristic measured by dynamic testing (3.1.3).<br>
*a) sai: response time phụ thuộc việc chạy code, là đặc tính đo bằng dynamic testing (3.1.3).*

b) is wrong: the syllabus says reviews can be costly, not "negligible"; and that is not a reason to reduce the number of reviews.<br>
*b) sai: syllabus nói review có thể tốn kém, không "negligible"; và đó không phải lý do giảm số review.*

c) is wrong: some defect types can only be found by dynamic testing (for example performance failures); there is no "all".<br>
*c) sai: có loại defect chỉ dynamic tìm được (ví dụ failure về hiệu năng); không có "tất cả".*

Tip: a correct answer about the value of static testing usually mentions "early", "cheaper overall", "shared understanding".<br>
*Mẹo: đáp án đúng về giá trị static testing thường nhắc tới "sớm", "rẻ hơn về tổng thể", "shared understanding".*

Nguồn: CTFL v4.0.1, mục 3.1.2
</details>

### FL-3.1.3 (K2) Compare and contrast static testing and dynamic testing — Static và dynamic testing khác nhau thế nào

Sơ đồ khác biệt cốt lõi (theo 3.1.3): static ra defect trực tiếp, dynamic phải qua failure rồi phân tích.

```mermaid
flowchart LR
    subgraph SG1["Static testing"]
        W1["Work product: requirement, code, test plan, model"] --> R1["Review hoặc static analysis"]
        R1 --> D1["Defect, tìm trực tiếp"]
    end
    subgraph SG2["Dynamic testing"]
        W2["Phần mềm chạy được"] --> E2["Chạy test"]
        E2 --> F2["Failure"]
        F2 --> A2["Phân tích"]
        A2 --> D2["Defect"]
    end
```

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

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Kết hợp cả hai: static analysis và review ở pull request, unit / API / E2E test chạy sau đó trong pipeline.
> - Review test case đối chiếu với acceptance criteria để tìm acceptance criterion chưa có test (gap về coverage).

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Coi linter "pass" là code đúng, trong khi static analysis không kiểm tra được logic nghiệp vụ khi chạy.
> - Bug hiệu năng, memory leak bị kỳ vọng sẽ tìm ra khi review code; thường chỉ lộ ra khi chạy với dữ liệu thật.

**Lưu ý khi thi**

- Từ "failure", "khi chạy", "response time", "memory", "performance" trong đáp án → nghiêng về dynamic.
- Từ "unreachable", "undeclared / unused variable", "coding standard", "requirement mâu thuẫn / mơ hồ" → nghiêng về static.
- Maintainability đo bằng static; performance efficiency đo bằng dynamic (3.1.3).
- Review tìm defect, không tìm failure.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: B câu 15, C câu 15, A câu bổ sung A12; dạng hay gặp: chọn defect static tìm được mà dynamic thì không (đáp án gắn với code không có đường nào chạy tới), chọn nhóm defect hợp với static trong 5 defect mẫu, hoặc chọn phát biểu đúng về static xen lẫn phát biểu thật ra thuộc dynamic; từ khóa: "rather than dynamic testing", "but NOT by dynamic testing".

**Câu 5** · K2 · FL-3.1.3

Which of the following defects is MOST likely to be found by static testing rather than by dynamic testing?<br>
*Defect nào sau đây có NHIỀU KHẢ NĂNG NHẤT được tìm thấy bằng static testing thay vì bằng dynamic testing?*

a) The checkout page takes 9 seconds to load when 500 users are logged in<br>
*Trang thanh toán mất 9 giây để tải khi có 500 user đang đăng nhập*

b) A function call passes its parameters in a different order than the interface specification defines<br>
*Một lời gọi hàm truyền tham số theo thứ tự khác với thứ tự interface specification quy định*

c) The memory used by the application keeps growing during a 24-hour run<br>
*Bộ nhớ ứng dụng sử dụng cứ tăng dần trong một lần chạy 24 giờ*

d) The mobile app crashes when the network connection is lost during an upload<br>
*Ứng dụng mobile bị crash khi mất kết nối mạng trong lúc đang tải lên*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-3.1.3

b) is correct: a faulty interface specification (mismatched number, type or order of parameters) is a defect type the syllabus says is easier and cheaper to find with static testing (3.1.3).<br>
*b) đúng: interface specification sai (số lượng, kiểu, thứ tự tham số không khớp) là một loại defect syllabus nêu là dễ và rẻ hơn khi tìm bằng static testing (3.1.3).*

a) is wrong: load time under 500 users is performance efficiency and depends on executing the code → dynamic.<br>
*a) sai: thời gian tải dưới tải 500 user là performance efficiency, phụ thuộc việc chạy code → dynamic.*

c) is wrong: memory growing during a long run is visible only when running → dynamic.<br>
*c) sai: memory tăng dần khi chạy lâu chỉ thấy khi chạy → dynamic.*

d) is wrong: a crash when the network is lost is a failure observed when running → dynamic.<br>
*d) sai: crash khi mất mạng là failure quan sát khi chạy → dynamic.*

Tip: the words "takes … seconds", "during a run", "crashes when" describe failures, that is, dynamic testing.<br>
*Mẹo: các từ "takes … seconds", "during a run", "crashes when" mô tả failure, tức dynamic.*

Nguồn: CTFL v4.0.1, mục 3.1.3
</details>

**Câu 6** · K2 · FL-3.1.3

Which of the following statements comparing static testing and dynamic testing is TRUE?<br>
*Phát biểu nào sau đây so sánh static testing và dynamic testing là ĐÚNG?*

a) Static testing finds failures, while dynamic testing finds defects directly<br>
*Static testing tìm failure, còn dynamic testing tìm defect trực tiếp*

b) Dynamic testing can be applied to non-executable work products such as requirements<br>
*Dynamic testing có thể áp dụng cho work product không thực thi được, như requirement*

c) Static testing can measure quality characteristics that do not depend on executing code, such as maintainability<br>
*Static testing có thể đo các đặc tính chất lượng không phụ thuộc vào việc thực thi code, như maintainability*

d) Static testing can find every defect that dynamic testing can find, only earlier<br>
*Static testing có thể tìm mọi defect mà dynamic testing tìm được, chỉ là sớm hơn*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-3.1.3

c) is correct: syllabus 3.1.3 says static testing can measure characteristics that do not depend on executing code (for example maintainability), while dynamic testing measures characteristics that depend on execution (for example performance efficiency).<br>
*c) đúng: syllabus 3.1.3 nói static đo được đặc tính không phụ thuộc việc chạy code (ví dụ maintainability), còn dynamic đo đặc tính phụ thuộc việc chạy (ví dụ performance efficiency).*

a) is wrong: it is reversed; static testing finds defects directly, dynamic testing causes failures, and analysis then leads to the defects.<br>
*a) sai: đảo ngược; static tìm defect trực tiếp, dynamic gây ra failure rồi phân tích mới ra defect.*

b) is wrong: dynamic testing applies only to executable work products; requirements must be tested statically.<br>
*b) sai: dynamic chỉ áp dụng cho work product chạy được; requirement thì phải static.*

d) is wrong: the two complement each other; some defects can be found by only one of them.<br>
*d) sai: hai loại bổ sung cho nhau, có defect chỉ một bên tìm được.*

Tip: when an option "swaps roles" (static ↔ dynamic, defect ↔ failure), read each half slowly.<br>
*Mẹo: gặp phương án "đảo vai" (static ↔ dynamic, defect ↔ failure) hãy đọc chậm từng vế.*

Nguồn: CTFL v4.0.1, mục 3.1.3
</details>

### FL-3.2.1 (K1) Identify the benefits of early and frequent stakeholder feedback — Lợi ích của phản hồi sớm và thường xuyên

**Lý thuyết** (theo syllabus mục 3.2.1)

- Phản hồi sớm và thường xuyên giúp báo sớm các vấn đề chất lượng tiềm ẩn.
- Stakeholder ít tham gia thì sản phẩm có thể không khớp tầm nhìn ban đầu hoặc hiện tại của họ; hậu quả: rework tốn kém, trễ deadline, đổ lỗi, thậm chí dự án thất bại.
- Phản hồi thường xuyên ngăn hiểu sai requirement và giúp thay đổi requirement được hiểu, được implement sớm hơn.
- Team hiểu rõ hơn thứ mình đang xây, tập trung vào feature mang lại nhiều giá trị nhất và tác động tích cực nhất tới các risk đã xác định.

**Giải thích và ví dụ**

- Demo cuối sprint, Product Owner thấy màn hình checkout thiếu chọn phương thức giao hàng: sửa ở sprint sau, thay vì phát hiện lúc UAT trước ngày release.
- Không có phản hồi: team làm đúng tài liệu đã ký 3 tháng trước, nhưng nhu cầu kinh doanh đã đổi, sản phẩm giao ra không ai dùng.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Sprint review / demo định kỳ, cho stakeholder dùng thử bản build trên môi trường staging.
> - Tester mang câu hỏi mở về requirement tới buổi refinement thay vì tự đoán.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Stakeholder bận, không tới demo; phản hồi dồn lại tới cuối dự án.
> - Phản hồi đến qua chat riêng, không ghi vào backlog, nên thay đổi requirement bị thất lạc.

**Lưu ý khi thi**

- LO K1: chọn đáp án gần chữ syllabus nhất.
- Loại đáp án dùng phản hồi để đánh giá con người (ai làm chậm, ai kém).
- Loại đáp án kiểu "stakeholder được đổi requirement bao nhiêu lần cũng được": lợi ích là thay đổi được hiểu và implement sớm, không phải đổi tùy ý.
- Lợi ích cho dự án đang làm, không phải chỉ "bài học cho dự án sau".

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 16, B câu 16, C câu 16; dạng hay gặp: "chọn MỘT lợi ích của early and frequent (stakeholder) feedback", đáp án đúng bám sát một ý của 3.2.1; phương án nhiễu: đo năng suất từng developer, Product Owner đổi requirement tùy ý, ép khách hàng xếp ưu tiên, cải tiến quy trình cho dự án sau; từ khóa: "early and frequent feedback", "benefit".

**Câu 7** · K1 · FL-3.2.1

Which of the following is a benefit of early and frequent stakeholder feedback?<br>
*Điều nào sau đây là lợi ích của phản hồi sớm và thường xuyên từ stakeholder (early and frequent stakeholder feedback)?*

a) The productivity of each team member can be measured more precisely<br>
*Năng suất của từng thành viên nhóm có thể được đo chính xác hơn*

b) Stakeholders can change their priorities at any moment without any impact on the schedule<br>
*Stakeholder có thể đổi thứ tự ưu tiên bất cứ lúc nào mà không ảnh hưởng gì tới lịch trình*

c) Lessons learned can be collected and used to improve the test process of the next project<br>
*Bài học kinh nghiệm (lessons learned) có thể được thu thập và dùng để cải tiến test process của dự án sau*

d) Changes to requirements can be understood and implemented earlier<br>
*Thay đổi requirement có thể được hiểu và hiện thực sớm hơn*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K1 · FL-3.2.1

d) is correct: frequent feedback helps changes to requirements be understood and implemented earlier (3.2.1).<br>
*d) đúng: phản hồi thường xuyên giúp thay đổi requirement được hiểu và implement sớm hơn (3.2.1).*

a) is wrong: feedback is not used to evaluate individual productivity; this is a classic distractor.<br>
*a) sai: phản hồi không dùng để đánh giá năng suất cá nhân; đây là phương án nhiễu kinh điển.*

b) is wrong: the benefit is that changes are understood early, not that anything can be changed without any impact.<br>
*b) sai: lợi ích là thay đổi được hiểu sớm, không phải đổi tùy ý mà không ảnh hưởng gì.*

c) is wrong: it sounds reasonable, but it belongs to test completion / retrospectives, not to the benefits the syllabus lists for early feedback.<br>
*c) sai: nghe hợp lý nhưng là việc của test completion / retrospective, không phải lợi ích syllabus nêu cho phản hồi sớm.*

Tip: for K1, pick the option closest to the syllabus wording; three points to remember: quality problems are communicated early, misunderstandings about requirements are avoided, changes to requirements are understood and implemented earlier.<br>
*Mẹo: K1 thì chọn phương án gần chữ syllabus nhất; ba ý cần thuộc: báo sớm vấn đề chất lượng, tránh hiểu sai requirement, thay đổi requirement được hiểu và implement sớm.*

Nguồn: CTFL v4.0.1, mục 3.2.1
</details>

**Câu 8** · K1 · FL-3.2.1

A team delivered a product that exactly matched the specification signed off at the start of the project. However, the users rejected it, because the business needs had changed during the eight months of development.<br>
*Một nhóm đã bàn giao sản phẩm khớp chính xác với bản đặc tả được ký duyệt lúc đầu dự án. Tuy vậy, người dùng từ chối nhận vì nhu cầu kinh doanh đã thay đổi trong tám tháng phát triển.*

Which of the following practices would MOST likely have prevented this situation?<br>
*Cách làm nào sau đây có NHIỀU KHẢ NĂNG NHẤT đã ngăn được tình huống này?*

a) Defining more detailed exit criteria for system testing<br>
*Định nghĩa exit criteria chi tiết hơn cho system testing*

b) Obtaining early and frequent feedback from stakeholders, for example by reviewing each increment with business representatives<br>
*Lấy phản hồi sớm và thường xuyên từ stakeholder, ví dụ review mỗi increment cùng đại diện nghiệp vụ*

c) Achieving higher statement coverage in component testing<br>
*Đạt statement coverage cao hơn trong component testing*

d) Performing a formal inspection of the specification at the start of the project<br>
*Thực hiện một buổi inspection chính thức cho bản đặc tả lúc đầu dự án*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K1 · FL-3.2.1

b) is correct: when stakeholders are rarely involved, the product may not match their original or **current** vision; early and frequent feedback helps the team follow changing needs (3.2.1).<br>
*b) đúng: stakeholder ít tham gia thì sản phẩm có thể không khớp tầm nhìn ban đầu hoặc **hiện tại** của họ; phản hồi sớm và thường xuyên giúp team bám nhu cầu đang thay đổi (3.2.1).*

a) is wrong: stricter exit criteria still measure against the old specification and do not catch the changed needs.<br>
*a) sai: exit criteria chặt hơn vẫn đo theo đặc tả cũ, không bắt được nhu cầu đã đổi.*

c) is wrong: statement coverage measures how much code is tested; it has nothing to do with understanding the needs correctly.<br>
*c) sai: statement coverage đo mức test code, không liên quan việc hiểu đúng nhu cầu.*

d) is wrong: a one-time inspection at the start only checks the specification at that moment; needs that change later are still missed. The keyword is "frequent".<br>
*d) sai: inspection một lần ở đầu dự án chỉ kiểm đặc tả lúc đó; nhu cầu thay đổi sau đó vẫn bị bỏ lỡ. Từ khóa là "frequent".*

Tip: a scenario of "built to the document but wrong for the need" always points to early and frequent feedback.<br>
*Mẹo: tình huống "làm đúng tài liệu nhưng sai nhu cầu" luôn trỏ tới early and frequent feedback.*

Nguồn: CTFL v4.0.1, mục 3.2.1
</details>

### FL-3.2.2 (K2) Summarize the activities of the review process — Các activity của quy trình review

Quy trình review chung theo 3.2.2 (vòng follow-up review vẽ theo ý "có thể cần follow-up review" của syllabus):

```mermaid
flowchart LR
    P["1. Planning: phạm vi, mục đích, quality characteristic, exit criteria, effort"] --> I["2. Review initiation: mọi người truy cập được, hiểu vai trò"]
    I --> IR["3. Individual review: từng reviewer ghi anomaly, đề xuất, câu hỏi"]
    IR --> CA["4. Communication and analysis: anomaly có phải defect? status, owner, hành động"]
    CA --> FR["5. Fixing and reporting: defect report, đạt exit criteria, báo cáo kết quả"]
    CA -.->|"cần follow-up review"| P
```

Ai làm chính ở activity nào (diễn giải: syllabus mô tả activity ở 3.2.2 và vai trò ở 3.2.3, không có bảng ghép; bảng này giúp nhớ hai mục cùng lúc):

| Activity | Vai trò làm chính | Đầu ra |
|---|---|---|
| Planning | manager (quyết định review gì, cấp nguồn lực), review leader | phạm vi review, exit criteria, khung thời gian |
| Review initiation | review leader | mọi người có work product, hiểu vai trò |
| Individual review | reviewer | danh sách anomaly, đề xuất, câu hỏi |
| Communication and analysis | moderator điều phối, scribe ghi, author và reviewer thảo luận | status, ownership của từng anomaly, quyết định follow-up |
| Fixing and reporting | author sửa | defect report, work product được chấp nhận, báo cáo kết quả review |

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

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Review qua pull request gộp nhiều activity: mở PR (initiation), mỗi người comment (individual review), trao đổi trong thread (communication and analysis), sửa và approve (fixing and reporting).
> - Review tài liệu quan trọng thì vẫn hẹn họp và có checklist.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Bỏ planning: không có exit criteria nên không biết khi nào review xong.
> - Comment trong review không được theo dõi tới cùng, defect "đã thống nhất sửa" nhưng không ai sửa.

**Lưu ý khi thi**

- Thuộc thứ tự: Planning → Review initiation → Individual review → Communication and analysis → Fixing and reporting.
- Exit criteria và quality characteristic được xác định ở Planning, không phải Review initiation.
- "Đảm bảo mọi người truy cập được work product, hiểu vai trò" là Review initiation.
- Quyết định status, ownership của anomaly là Communication and analysis; tạo defect report là Fixing and reporting.
- Defect tìm trong review vẫn phải report; anomaly chưa chắc là defect.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: B câu 17, D câu 17, A câu bổ sung A13; dạng hay gặp: ghép 4 mô tả task với 4 activity, xếp 5 mô tả activity (viết bằng lời khác syllabus) đúng thứ tự, hoặc chọn phát biểu đúng về formal review (nhiễu: defect tìm trong review không cần report); từ khóa: "BEST matches", "CORRECT sequence", "review activities".

**Câu 9** · K2 · FL-3.2.2

Consider the following tasks performed during a review:<br>
*Xét các việc sau được làm trong một buổi review:*

1. Defect reports are created so that the corrections can be followed up<br>
   *Tạo defect report để có thể theo dõi việc sửa*

2. The effort and the time frame for the review are agreed<br>
   *Thống nhất effort và khung thời gian cho review*

3. The participants decide whether a follow-up review is needed<br>
   *Những người tham gia quyết định có cần một buổi review tiếp theo (follow-up review) hay không*

4. Each reviewer notes suggestions and questions while reading the work product alone<br>
   *Mỗi reviewer ghi lại đề xuất và câu hỏi trong lúc tự đọc work product một mình*

and the following review activities:<br>
*và các hoạt động review sau:*

A. Planning<br>
*A. Planning*

B. Individual review<br>
*B. Individual review*

C. Communication and analysis<br>
*C. Communication and analysis*

D. Fixing and reporting<br>
*D. Fixing and reporting*

Which of the following BEST matches the tasks with the activities?<br>
*Phương án nào sau đây ghép các việc với hoạt động ĐÚNG NHẤT?*

a) 1C, 2A, 3D, 4B<br>
*1C, 2A, 3D, 4B*

b) 1D, 2A, 3C, 4B<br>
*1D, 2A, 3C, 4B*

c) 1D, 2B, 3C, 4A<br>
*1D, 2B, 3C, 4A*

d) 1D, 2A, 3B, 4C<br>
*1D, 2A, 3B, 4C*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-3.2.2

b) is correct (3.2.2):<br>
*b) đúng (3.2.2):*

1 creating defect reports to follow up corrections → Fixing and reporting (D).<br>
*1 tạo defect report để theo dõi việc sửa → Fixing and reporting (D).*

2 agreeing effort and time frame → Planning (A).<br>
*2 thống nhất effort và khung thời gian → Planning (A).*

3 deciding on follow-up, including a follow-up review → Communication and analysis (C).<br>
*3 quyết định follow-up, kể cả follow-up review → Communication and analysis (C).*

4 reading alone, noting suggestions and questions → Individual review (B).<br>
*4 tự đọc, ghi đề xuất và câu hỏi → Individual review (B).*

a) is wrong: creating defect reports belongs to Fixing and reporting; deciding on follow-up belongs to Communication and analysis; they cannot be swapped.<br>
*a) sai: tạo defect report thuộc Fixing and reporting; quyết định follow-up thuộc Communication and analysis, không đảo được.*

c) is wrong: effort and time frame are agreed in Planning; reading alone is Individual review.<br>
*c) sai: effort và khung thời gian chốt ở Planning; đọc một mình là Individual review.*

d) is wrong: deciding on follow-up needs a team discussion, it is not Individual review.<br>
*d) sai: quyết định follow-up cần cả nhóm thảo luận, không phải Individual review.*

Tip: "alone / individually" → Individual review; "decide, discuss, status, owner" → Communication and analysis; "defect report, follow up corrections" → Fixing and reporting.<br>
*Mẹo: "alone / individually" → Individual review; "decide, discuss, status, owner" → Communication and analysis; "defect report, follow up corrections" → Fixing and reporting.*

Nguồn: CTFL v4.0.1, mục 3.2.2
</details>

**Câu 10** · K2 · FL-3.2.2

Which of the following statements about the review process is TRUE?<br>
*Phát biểu nào sau đây về quy trình review là ĐÚNG?*

a) Anomalies recorded during individual review are always defects and must be fixed by the author<br>
*Anomaly ghi nhận trong individual review luôn là defect và phải được author sửa*

b) The exit criteria of the review are first defined during review initiation<br>
*Exit criteria của review được xác định lần đầu trong review initiation*

c) The more formal a review is, the more tasks are performed in each review activity<br>
*Review càng hình thức (formal) thì càng có nhiều việc được thực hiện trong mỗi hoạt động review*

d) Defects found in a review do not need defect reports, because they are not failures<br>
*Defect tìm thấy trong review không cần defect report, vì chúng không phải failure*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-3.2.2

c) is correct: syllabus 3.2.2 says that the more formal a review is, the more tasks there are in each activity.<br>
*c) đúng: syllabus 3.2.2 nói review càng hình thức thì càng nhiều task trong mỗi activity.*

a) is wrong: an anomaly is not necessarily a defect; it must be analysed in Communication and analysis.<br>
*a) sai: anomaly chưa chắc là defect, phải phân tích ở Communication and analysis.*

b) is wrong: exit criteria are defined in Planning; Review initiation is about making sure everyone and everything is ready.<br>
*b) sai: exit criteria xác định ở Planning; Review initiation là đảm bảo mọi người, mọi thứ sẵn sàng.*

d) is wrong: each defect should have a defect report so that corrections can be followed up (Fixing and reporting); defects from static testing also follow the defect management process (5.5).<br>
*d) sai: mỗi defect nên có defect report để theo dõi việc sửa (Fixing and reporting); defect từ static testing cũng xử lý theo quy trình defect management (5.5).*

Tip: "exit criteria", "quality characteristics", "scope" always belong to Planning.<br>
*Mẹo: "exit criteria", "quality characteristics", "scope" luôn ở Planning.*

Nguồn: CTFL v4.0.1, mục 3.2.2
</details>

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

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Team nhỏ thường gộp vai trò: review leader kiêm moderator, một reviewer kiêm scribe.
> - Với tài liệu quan trọng, nên tách moderator khỏi author để góp ý thẳng hơn.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Author tự điều phối và tự ghi biên bản, dễ bỏ qua góp ý khó nghe.
> - Không ai làm scribe, sau buổi họp mỗi người nhớ quyết định một kiểu.

**Lưu ý khi thi**

- Manager: quyết định review cái gì + cấp nguồn lực. Review leader: trách nhiệm tổng thể, chọn người, tổ chức thời gian địa điểm. Hai vai này hay bị tráo nhau.
- Moderator = facilitator; scribe = recorder: đề có thể dùng tên phụ.
- "Mediation, time management, safe environment" → moderator; "ghi quyết định, anomaly mới trong buổi họp" → scribe.
- Tên vai trò lạ không có trong 3.2.3 (ví dụ "chairperson") thường là phương án nhiễu.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: B câu 18, D câu 18, A câu bổ sung A14; dạng hay gặp: ghép 4 vai trò (scribe, review leader, facilitator, manager) với 4 trách nhiệm, hỏi ai đảm bảo buổi họp hiệu quả và mọi người nói tự do (có phương án là tên vai trò không có trong syllabus), hỏi manager làm được gì; từ khóa: "responsible for", "BEST matches the roles".

**Câu 11** · K1 · FL-3.2.3

In a formal review, who is responsible for deciding who will be involved, and for organizing when and where the review will take place?<br>
*Trong một formal review, ai chịu trách nhiệm quyết định những ai sẽ tham gia, và tổ chức review diễn ra khi nào, ở đâu?*

a) Manager<br>
*Manager*

b) Moderator<br>
*Moderator*

c) Review leader<br>
*Review leader*

d) Author<br>
*Author*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K1 · FL-3.2.3

c) is correct: the review leader takes overall responsibility for the review: deciding who will be involved and organizing when and where it takes place (3.2.3).<br>
*c) đúng: review leader chịu trách nhiệm tổng thể cho review: quyết định ai tham gia, tổ chức khi nào và ở đâu (3.2.3).*

a) is wrong: the manager decides **what** is to be reviewed and provides resources (staff, time); the manager does not pick the individual people or the meeting schedule.<br>
*a) sai: manager quyết định review **cái gì** và cấp nguồn lực (người, thời gian), không chọn người cụ thể và lịch họp.*

b) is wrong: the moderator facilitates the meeting so that it runs effectively (mediation, time management, a safe environment).<br>
*b) sai: moderator điều phối buổi họp cho hiệu quả (hòa giải, quản lý thời gian, môi trường an toàn).*

d) is wrong: the author creates and fixes the work product.<br>
*d) sai: author tạo và sửa work product.*

Tip: manager and review leader are a commonly swapped pair; "what" and "resources" → manager, "who, when, where" → review leader.<br>
*Mẹo: manager và review leader là cặp hay bị tráo; "what" và "resources" → manager, "who, when, where" → review leader.*

Nguồn: CTFL v4.0.1, mục 3.2.3
</details>

**Câu 12** · K1 · FL-3.2.3

Which of the following BEST describes a responsibility of the scribe in a review?<br>
*Điều nào sau đây mô tả ĐÚNG NHẤT một trách nhiệm của scribe trong review?*

a) Mediating the review meeting and ensuring a safe review environment<br>
*Điều phối buổi họp review và đảm bảo môi trường review an toàn*

b) Deciding what is to be reviewed and providing resources such as staff and time<br>
*Quyết định cái gì được review và cấp nguồn lực như nhân sự và thời gian*

c) Fixing the work product after the review<br>
*Sửa work product sau buổi review*

d) Collating anomalies from reviewers and recording review information such as decisions<br>
*Tổng hợp anomaly từ các reviewer và ghi lại thông tin review như các quyết định*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K1 · FL-3.2.3

d) is correct: the scribe (recorder) collates anomalies from reviewers and records review information such as decisions and new anomalies found during the meeting (3.2.3).<br>
*d) đúng: scribe (recorder) tổng hợp anomaly từ reviewer và ghi thông tin review như quyết định, anomaly mới phát hiện trong buổi họp (3.2.3).*

a) is wrong: that is the moderator (facilitator).<br>
*a) sai: đó là moderator (facilitator).*

b) is wrong: that is the manager.<br>
*b) sai: đó là manager.*

c) is wrong: that is the author.<br>
*c) sai: đó là author.*

Tip: "collate, record" → scribe; "mediate, time management, safe environment" → moderator.<br>
*Mẹo: "collate, record" → scribe; "mediate, time management, safe environment" → moderator.*

Nguồn: CTFL v4.0.1, mục 3.2.3
</details>

### FL-3.2.4 (K2) Compare and contrast the different review types — So sánh các loại review

Trục hình thức của 4 loại review. Syllabus chỉ khẳng định informal review không theo quy trình định sẵn và inspection hình thức nhất; vị trí walkthrough trước technical review là diễn giải theo thứ tự syllabus liệt kê.

```mermaid
flowchart LR
    IR["Informal review: không quy trình, không bắt buộc đầu ra"] --> WT["Walkthrough: author dẫn dắt"]
    WT --> TR["Technical review: moderator dẫn dắt, reviewer giỏi kỹ thuật"]
    TR --> INS["Inspection: hình thức nhất, đủ quy trình, metrics"]
```

Manh mối "độc quyền" để nhận ra loại review trong đề:

| Manh mối trong đề | Loại review |
|---|---|
| không có quy trình, không cần tài liệu đầu ra, hỏi nhanh đồng nghiệp | Informal review |
| author dẫn dắt; đào tạo reviewer, tạo đồng thuận | Walkthrough |
| moderator dẫn dắt; chuyên gia kỹ thuật; ra quyết định về vấn đề kỹ thuật | Technical review |
| nhiều anomaly nhất; thu metrics; author không làm review leader hay scribe | Inspection |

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

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Đa số team phần mềm thương mại dùng informal review và walkthrough; inspection gặp ở lĩnh vực an toàn, y tế, hàng không, ngân hàng có yêu cầu audit.
> - Pull request review thường nằm giữa informal review và technical review, tùy team có quy định hay không.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Gọi tên "inspection" cho một buổi đọc lướt không checklist, không metrics.
> - Walkthrough biến thành buổi author thuyết trình, reviewer không chuẩn bị nên ít góp ý.

**Lưu ý khi thi**

- "Led by the author" → walkthrough.
- "Moderator dẫn dắt, reviewer giỏi kỹ thuật, ra quyết định kỹ thuật" → technical review.
- "Most formal, full process, metrics, maximum number of anomalies, author không làm leader / scribe" → inspection.
- "Không quy trình, không tài liệu đầu ra bắt buộc" → informal review.
- Theo giải thích của đề mẫu A câu 17: chuẩn bị cá nhân và báo cáo review có thể có ở mọi loại, nên không dùng để phân biệt; hãy tìm thuộc tính "độc quyền" của từng loại.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 17, C câu 17; dạng hay gặp: cho một bộ thuộc tính (có scribe, đánh giá chất lượng, author dẫn buổi họp, có chuẩn bị cá nhân, có báo cáo) rồi hỏi loại review nào khả năng cao nhất, manh mối quyết định là ai dẫn dắt; hoặc ghép 4 loại review với 4 mô tả mục tiêu; từ khóa: "MOST likely", "review type", "led by".

**Câu 13** · K2 · FL-3.2.4

A review has the following characteristics:<br>
*Một buổi review có các đặc điểm sau:*

- It is led by a moderator<br>
  *Do một moderator dẫn dắt*

- The reviewers are technical experts<br>
  *Các reviewer là chuyên gia kỹ thuật*

- Its main purpose is to reach consensus and make a decision on how caching will be designed<br>
  *Mục đích chính là đạt đồng thuận và ra quyết định về cách thiết kế caching*

- Anomalies are also logged and the quality of the design is evaluated<br>
  *Anomaly cũng được ghi lại và chất lượng của bản thiết kế được đánh giá*

Which type of review is MOST likely being described?<br>
*Đây có NHIỀU KHẢ NĂNG NHẤT là loại review nào?*

a) Informal review<br>
*Informal review*

b) Walkthrough<br>
*Walkthrough*

c) Technical review<br>
*Technical review*

d) Inspection<br>
*Inspection*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-3.2.4

c) is correct: a technical review is led by a moderator, the reviewers are technically qualified, and the main objective is to reach consensus and make decisions on a technical problem (3.2.4).<br>
*c) đúng: technical review do moderator dẫn dắt, reviewer có chuyên môn kỹ thuật, mục tiêu chính là đạt đồng thuận và ra quyết định về vấn đề kỹ thuật (3.2.4).*

a) is wrong: an informal review has no defined process and does not specify who leads it.<br>
*a) sai: informal review không có quy trình định sẵn và không quy định ai dẫn dắt.*

b) is wrong: a walkthrough is led by the author.<br>
*b) sai: walkthrough do author dẫn dắt.*

d) is wrong: the main objective of an inspection is to find the maximum number of anomalies and collect metrics; the question mentions neither metrics nor a full process.<br>
*d) sai: inspection có mục tiêu chính là tìm nhiều anomaly nhất và thu metrics; đề không nhắc tới metrics hay quy trình đầy đủ.*

Tip: logging anomalies and evaluating quality occur in several review types and do not tell them apart; look at "who leads" and "main objective".<br>
*Mẹo: ghi log anomaly và đánh giá chất lượng có ở nhiều loại review, không phân biệt được; nhìn "ai dẫn dắt" và "mục tiêu chính".*

Nguồn: CTFL v4.0.1, mục 3.2.4
</details>

**Câu 14** · K2 · FL-3.2.4

Which of the following statements about inspections is TRUE?<br>
*Phát biểu nào sau đây về inspection là ĐÚNG?*

a) Metrics are collected and used to improve the SDLC, including the inspection process itself<br>
*Metrics được thu thập và dùng để cải tiến SDLC, kể cả chính quy trình inspection*

b) The author usually leads the inspection meeting to explain the work product<br>
*Author thường dẫn dắt buổi họp inspection để giải thích work product*

c) There is no defined process and no documented output is required<br>
*Không có quy trình xác định và không yêu cầu kết quả bằng văn bản*

d) The main objective is to train reviewers and to build consensus<br>
*Mục tiêu chính là đào tạo reviewer và tạo đồng thuận*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-3.2.4

a) is correct: inspection is the most formal type; it follows the complete generic process and collects metrics to improve the SDLC and the inspection process itself (3.2.4).<br>
*a) đúng: inspection là loại hình thức nhất, theo đủ quy trình chung, thu metrics để cải tiến SDLC và chính quy trình inspection (3.2.4).*

b) is wrong: an author-led meeting is a walkthrough; in an inspection the author cannot act as review leader or scribe.<br>
*b) sai: author dẫn dắt là walkthrough; trong inspection author không được làm review leader hay scribe.*

c) is wrong: that is an informal review.<br>
*c) sai: đó là informal review.*

d) is wrong: training reviewers and building consensus are objectives of a walkthrough; the main objective of an inspection is to find the maximum number of anomalies.<br>
*d) sai: đào tạo reviewer, tạo đồng thuận là mục tiêu của walkthrough; mục tiêu chính của inspection là tìm nhiều anomaly nhất.*

Tip: "metrics" and "maximum number of anomalies" are the two words that only inspection has.<br>
*Mẹo: "metrics" và "maximum number of anomalies" là hai từ chỉ inspection có.*

Nguồn: CTFL v4.0.1, mục 3.2.4
</details>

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

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Giới hạn kích thước pull request (ví dụ vài trăm dòng) để review kỹ được.
> - Có checklist review cho requirement và test case, cập nhật theo lỗi hay gặp.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Review lấy số lỗi để đánh giá hiệu suất, author bắt đầu giấu lỗi hoặc phản ứng phòng thủ.
> - Review tài liệu khổng lồ trong một buổi, phần cuối gần như không ai đọc.

**Lưu ý khi thi**

- "Evaluation of participants" là mục tiêu thì luôn sai.
- Management support (ủng hộ, cấp nguồn lực) khác với manager tham gia làm reviewer; syllabus không nói manager phải làm reviewer.
- "Chia nhỏ work product" luôn là success factor.
- Đáp án dùng "failure" cho kết quả review là dấu hiệu sai: review tìm defect.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 18, C câu 18; dạng hay gặp: chọn ý KHÔNG phải success factor (theo giải thích đề A, ý sai dùng chữ "failure") hoặc chọn ý là success factor (nhiễu: cho manager làm reviewer, lấy đánh giá reviewer làm mục tiêu, gom mỗi buổi đúng một tài liệu); từ khóa: "successful review", "contributes to", "NOT a factor".

**Câu 15** · K1 · FL-3.2.5

Which of the following is a factor that contributes to a successful review?<br>
*Điều nào sau đây là một yếu tố góp phần làm review thành công?*

a) Using the number of defects found in the work product to evaluate the author's performance<br>
*Dùng số defect tìm thấy trong work product để đánh giá hiệu suất của author*

b) Reviewing the whole 200-page specification in a single meeting so that the context is not lost<br>
*Review toàn bộ bản đặc tả 200 trang trong một buổi họp để không mất ngữ cảnh*

c) Sending the work product to the reviewers on the morning of the review meeting<br>
*Gửi work product cho reviewer vào buổi sáng của ngày họp review*

d) Splitting large work products into small parts<br>
*Chia work product lớn thành các phần nhỏ*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K1 · FL-3.2.5

d) is correct: reviewing small chunks so that reviewers do not lose concentration is a success factor stated in the syllabus (3.2.5).<br>
*d) đúng: review từng phần nhỏ để reviewer không mất tập trung là success factor syllabus nêu (3.2.5).*

a) is wrong: evaluating the participants must never be an objective of a review.<br>
*a) sai: đánh giá người tham gia không bao giờ được là mục tiêu của review.*

b) is wrong: it is the opposite of the success factor "split work products into small parts"; a long document in one meeting makes reviewers lose concentration.<br>
*b) sai: ngược với success factor "chia nhỏ work product"; tài liệu dài trong một buổi làm reviewer mất tập trung.*

c) is wrong: participants must have enough time to prepare.<br>
*c) sai: người tham gia phải có đủ thời gian chuẩn bị.*

Tip: success factors are all things that help people review better (time, training, small parts, facilitation, management support); anything that adds pressure or evaluates individuals is wrong.<br>
*Mẹo: success factor đều là thứ giúp con người review tốt hơn (thời gian, đào tạo, chia nhỏ, điều phối, ủng hộ của quản lý); thứ gây áp lực hoặc đánh giá cá nhân thì sai.*

Nguồn: CTFL v4.0.1, mục 3.2.5
</details>

**Câu 16** · K1 · FL-3.2.5

Which of the following is NOT a success factor for reviews?<br>
*Điều nào sau đây KHÔNG phải là yếu tố thành công (success factor) của review?*

a) The objectives of the review include evaluating the reviewers' performance<br>
*Mục tiêu của review bao gồm đánh giá hiệu suất của các reviewer*

b) Management supports the review process<br>
*Ban quản lý ủng hộ quy trình review*

c) Participants receive adequate training for their roles<br>
*Người tham gia được đào tạo đầy đủ cho vai trò của mình*

d) Review meetings are facilitated<br>
*Các buổi họp review được điều phối (facilitated)*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K1 · FL-3.2.5

a) is correct (that is, it is not a success factor): the syllabus says objectives must be clear, exit criteria measurable, and evaluating the participants must never be an objective (3.2.5).<br>
*a) đúng (tức là không phải success factor): syllabus nói mục tiêu phải rõ ràng, exit criteria đo được, và đánh giá người tham gia không bao giờ được là mục tiêu (3.2.5).*

b) is a success factor: management supports the review process.<br>
*b) là success factor: có sự ủng hộ của quản lý cho quy trình review.*

c) is a success factor: enough training so that people perform their roles correctly.<br>
*c) là success factor: đào tạo đủ để mọi người làm đúng vai trò.*

d) is a success factor: the meetings are facilitated.<br>
*d) là success factor: điều phối (facilitate) buổi họp.*

Tip: a NOT question on 3.2.5 almost always has its answer around "evaluation of participants" or an option that uses "failure" instead of "defect".<br>
*Mẹo: câu NOT trong 3.2.5 hầu như luôn có đáp án xoay quanh "evaluation of participants" hoặc một ý dùng "failure" thay cho "defect".*

Nguồn: CTFL v4.0.1, mục 3.2.5
</details>
