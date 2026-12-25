# Chương 4: test các đặc tính chất lượng

Bài lý thuyết chương 4 CTAL-TA v4.0: ba đặc tính con của functional suitability, và phần TA đóng góp vào usability, adaptability, installability, interoperability testing theo mô hình ISO/IEC 25010:2023.

- **Chứng chỉ**: CTAL-TA v4.0
- **Chương**: 4
- **LO**: TA-4.1.1, TA-4.2.1, TA-4.3.1, TA-4.4.1
- **Loại**: lý thuyết
- **Thời gian**: 60 phút (syllabus dành 60 phút cho chương 4)

## Mục tiêu

Học xong bạn làm được:

- Phân biệt functional completeness, functional correctness, functional appropriateness testing (TA-4.1.1, K2).
- Giải thích TA đóng góp gì vào usability testing (TA-4.2.1, K2).
- Giải thích TA đóng góp gì vào adaptability và installability testing (TA-4.3.1, K2).
- Giải thích TA đóng góp gì vào interoperability testing (TA-4.4.1, K2).

## Phân bổ trong đề thi

| LO | K-level | Số câu | Điểm mỗi câu |
|---|---|---|---|
| TA-4.1.1 | K2 | 1 | 1 |
| TA-4.2.1 | K2 | 1 | 1 |
| TA-4.3.1 | K2 | 1 | 1 |
| TA-4.4.1 | K2 | 1 | 1 |
| **Tổng chương 4** | | **4** | **4 điểm** |

Nguồn: Exam Structures & Rules Tables v1.21, bảng CTAL-TA v4.0.

## Điểm phải nhớ

| Ý | Nội dung | Mục |
|---|---|---|
| Mô hình chất lượng | ISO/IEC 25010:2023; thuật ngữ usability theo syllabus Usability Testing (ISTQB-UT v1.0), khác chuẩn | Giới thiệu chương 4 |
| Functional suitability | Ba đặc tính con: completeness, correctness, appropriateness | 4.1 |
| Completeness | "Mọi thứ được yêu cầu đã cài chưa"; sớm nhất bằng review đặc tả hoặc thảo luận user story; dynamic ở system, system integration, acceptance testing; behavior-based (scenario-based) hợp; traceability thiết yếu | 4.1 |
| Correctness | "Kết quả thực tế có đúng không" (chính xác, đúng độ chính xác, nhất quán) cho input valid và invalid; cần oracle hiệu quả; mọi test level, shift left: phần lớn ở component và component integration; mọi kỹ thuật black-box, experience-based, collaboration-based đều hợp | 4.1 |
| Appropriateness | "Mọi thứ đã cài có đáp ứng nhu cầu user không"; review thiết kế UI; dynamic từ system và acceptance testing, demo trong Agile; exploratory và collaboration-based hợp nhất, behavior-based cũng hợp | 4.1 |
| Usability gồm | Interaction capability (ISO 25010) và beneficialness (ISO 25019) | 4.2 |
| Ba khía cạnh usability | Interaction capability · user experience · accessibility | 4.2 |
| Ba kỹ thuật đánh giá | Usability review · usability test session · user questionnaire / survey (SUMI, WAMMI) | 4.2 |
| WCAG | Ba mức tuân thủ A, AA, AAA, tăng dần | 4.2 |
| Flexibility | Còn gọi portability testing; bốn đặc tính con: adaptability, scalability, installability, replaceability; TA tập trung adaptability và installability | 4.3 |
| Compatibility | Hai đặc tính con: interoperability (TA, black-box functional) và coexistence (kỹ thuật, CTAL-TTA) | 4.4 |
| Interoperability | Trao đổi thông tin và dùng được thông tin đã trao đổi; có biến đổi dữ liệu thì phải kiểm biến đổi đó; thường ở integration testing | 4.4 |

## Giải thích chi tiết

### Functional completeness, correctness và appropriateness khác nhau thế nào (TA-4.1.1)

Theo syllabus CTAL-TA v4.0 mục 4.1, ba đặc tính con trả lời ba câu hỏi khác nhau:
- **Completeness**: mọi thứ **được yêu cầu** đã được cài chưa.
- **Correctness**: kết quả thực tế có **đúng** không.
- **Appropriateness**: mọi thứ **đã cài** có giúp user hoàn thành nhiệm vụ, đáp ứng nhu cầu không.

| | **Completeness** | **Correctness** | **Appropriateness** |
|---|---|---|---|
| Ý chính | Phủ mọi nhiệm vụ đặc tả và mục tiêu của user dự kiến | Kết quả chính xác, đúng độ chính xác, nhất quán với input valid và invalid | Chức năng giúp hoàn thành nhiệm vụ và mục tiêu đặc tả |
| Vấn đề nằm ở | Thiếu chức năng so với yêu cầu | Tính sai, kết quả sai | Có chức năng nhưng không hợp nhu cầu user |
| Khi nào, ở đâu | Sớm nhất: review đặc tả (sequential), thảo luận user story và acceptance criteria (Agile); dynamic ở system, system integration, acceptance testing | Mọi test level; theo shift left, phần lớn ở component và component integration testing, TA nên góp sức dù không phụ trách | Review thiết kế UI; dynamic từ system và acceptance testing (sequential), demo session (Agile) |
| Kỹ thuật hợp | Behavior-based (vd scenario-based), các black-box khác cũng được; traceability thiết yếu để đo mức completeness | Mọi black-box, experience-based, collaboration-based; cần oracle hiệu quả cho expected result chi tiết | Exploratory và collaboration-based hợp nhất; behavior-based cũng hợp |
| Nguồn gốc | ISO/IEC 25010:2023 | Như bên trái | Như bên trái |

**Ví dụ để phân biệt (tự đặt):**
- Đặc tả yêu cầu xuất báo cáo ra PDF và Excel, bản build chỉ có PDF → lỗi **completeness**.
- Xuất Excel có, nhưng cột tổng cộng sai 1 đồng do làm tròn → lỗi **correctness**.
- Xuất được đúng số liệu, nhưng phải qua 7 màn hình mới tới nút xuất, nhân viên kế toán bỏ cuộc → vấn đề **appropriateness**.

**Mẹo đề thi:**
- "Is everything that is asked for implemented?" → completeness.
- "Accurate, precise, consistent", "test oracle" → correctness.
- "Fulfills the users' needs", "user interface design reviews", "demo sessions" → appropriateness.
- **Bẫy:** gán correctness chủ yếu cho acceptance testing. Syllabus nói theo shift left, phần lớn correctness testing nên ở component và component integration.

Nguồn: CTAL-TA v4.0, mục 4.1.

### Ba kỹ thuật đánh giá usability và phần của TA (TA-4.2.1)

Theo syllabus mục 4.2, usability bao gồm interaction capability (ISO/IEC 25010:2023) và beneficialness (ISO/IEC 25019:2023). Ba khía cạnh được đánh giá:
- **Interaction capability**: user hoàn thành nhiệm vụ trong ngữ cảnh cụ thể một cách hiệu quả (effectively), hiệu suất (efficiently), hài lòng (satisfactorily).
- **User experience**: cảm nhận của user trước, trong và sau khi tương tác.
- **Accessibility**: người khuyết tật, khác văn hóa, rào cản ngôn ngữ vẫn dùng được hiệu quả.

| | **Usability review** | **Usability test session** | **User questionnaire / survey** |
|---|---|---|---|
| Ai làm | Chuyên gia usability | User tương lai hoặc người đại diện | User trả lời |
| Ý chính | Tìm vấn đề usability, lệch tiêu chí; từ informal review đến inspection | Giải nhiệm vụ định sẵn để xem có hoàn thành hiệu quả, hiệu suất, hài lòng không | Đo mức hài lòng bằng chấm điểm và phản hồi (vd SUMI, WAMMI) |
| TA đóng góp | Điều chỉnh tiêu chí review theo nhóm user, mục tiêu kinh doanh, ưu tiên, ngữ cảnh dùng (vd tùy biến checklist usability chung) | Thiết kế scenario cho phiên test theo persona, nhóm user, operational profile | Giúp thiết kế bảng hỏi và đánh giá câu trả lời theo mục tiêu của user |

- TA tham gia **từ sớm** nhờ hiểu nhóm user, mục tiêu, ngữ cảnh dùng, khó khăn và trải nghiệm tiêu cực tiềm ẩn.
- **Accessibility testing**: mục tiêu phổ biến là kiểm tuân thủ chuẩn. WCAG có ba mức A, AA, AAA tăng dần; chuẩn quốc gia như Equality Act (Anh), Americans with Disabilities Act (Mỹ). TA xác định mức cần tuân thủ và nhu cầu nhóm mục tiêu bằng phân tích ngữ cảnh dùng.

**Bẫy:** "TA thực hiện usability review thay chuyên gia". Syllabus nói usability review do **chuyên gia usability** làm; TA điều chỉnh tiêu chí review.

Nguồn: CTAL-TA v4.0, mục 4.2.

### Adaptability testing và installability testing khác nhau thế nào (TA-4.3.1)

Theo syllabus mục 4.3, flexibility testing (còn gọi portability testing) kiểm test object thích nghi được với thay đổi ngữ cảnh dùng hoặc môi trường. Bốn đặc tính con: adaptability, scalability, installability, replaceability. TA tập trung hai cái đầu tiên có khía cạnh phi kỹ thuật:
- **Adaptability** trả lời "**chạy được trên các môi trường đích không**".
- **Installability** trả lời "**cài, gỡ, cập nhật, cấu hình lại có đúng không**".

| | **Adaptability testing** | **Installability testing** |
|---|---|---|
| Ý chính | Test object thích nghi hoặc chuyển được sang phần cứng, phần mềm, môi trường vận hành hay sử dụng đích | Cài, gỡ, cập nhật, cấu hình lại đúng trong môi trường đặc tả; không chỉ kiểm quá trình cài chạy hết |
| TA đóng góp | Xác định môi trường đích (phiên bản OS di động, trình duyệt); thiết kế test phủ tổ hợp môi trường (combinatorial testing); tích hợp thành phần nền tảng vào dự án khách hàng; tùy risk chạy smoke test hay bộ test đầy đủ | Kiểm cài đặt đúng dưới nhiều cấu hình tham số môi trường (combinatorial testing); kiểm test object chạy đúng sau cài hoặc cập nhật; kiểm user cài, gỡ, cập nhật có dễ không, kể cả review tài liệu cài đặt; test hành vi liên quan quyền, nhất là app di động |
| Thực hành tốt syllabus nêu | Xác định môi trường đích sớm, dùng combinatorial, smoke test môi trường mới, theo dõi defect riêng của môi trường; nên có cross-platform testing tự động do TAE làm | |
| Lợi ích | Phát hiện sớm vấn đề riêng của môi trường, tránh cập nhật lớn hoặc thiết kế lại sau triển khai, giảm chi phí bảo trì | |

- Scalability và replaceability là khía cạnh kỹ thuật, ở ISTQB-PT v1.0 và CTAL-TTA v4.0.

**Bẫy:** gán scalability testing cho TA. Syllabus nói scalability và replaceability thuộc khía cạnh kỹ thuật, ở syllabus khác.

Nguồn: CTAL-TA v4.0, mục 4.3.

### Interoperability và coexistence khác nhau thế nào (TA-4.4.1)

Theo syllabus mục 4.4, compatibility testing chia theo hai đặc tính con của ISO/IEC 25010:
- **Interoperability** trả lời "**hai hệ thống trao đổi và dùng được thông tin của nhau không**".
- **Coexistence** trả lời "**dùng chung môi trường với hệ thống khác mà không ảnh hưởng nhau không**".

| | **Interoperability testing** | **Coexistence testing** |
|---|---|---|
| Ý chính | Hai hay nhiều thành phần, hệ thống trao đổi thông tin và dùng được thông tin đã trao đổi | Chia sẻ môi trường đích không gây nhiễu |
| Ai phụ trách | Thường là black-box functional test nên TA phụ trách | Test kỹ thuật, ở CTAL-TTA |
| TA làm gì | Hiểu các tương tác có thể có để định nghĩa test condition (không phải tương tác nào cũng được tài liệu hóa; lấy gián tiếp từ tài liệu kiến trúc, thiết kế) | |
| Defect tìm được | Biến đổi dữ liệu khi trao đổi; diễn giải hoặc dùng dữ liệu đã trao đổi; luồng giao tiếp và protocol; tuân thủ chuẩn; chức năng end-to-end; tài liệu thiết kế | |
| Kỹ thuật hợp | Data-based cho dữ liệu trao đổi; behavior-based cho diễn giải, dùng dữ liệu và end-to-end; rule-based cho biến đổi dữ liệu; experience-based bổ sung; dùng lại test của functional hoặc adaptability testing | |
| Test level | Thường ở integration testing | |

- Quan trọng đặc biệt với cloud, web service, microservices, container, IoT.
- Ví dụ chuẩn chung: ISO 15745, ISO 16100; phương pháp cụ thể trong viễn thông: ETSI EG 202 237.

**Ví dụ để phân biệt (tự đặt):**
- App bán hàng gửi đơn sang hệ thống kho qua API; kho nhận nhưng hiểu đơn vị "thùng" thành "cái" → lỗi **interoperability** (diễn giải dữ liệu trao đổi).
- App bán hàng và phần mềm diệt virus cùng chạy trên máy POS, app bị chậm khi quét virus → vấn đề **coexistence**.

**Bẫy:** phương án nói interoperability chủ yếu dùng white-box. Syllabus nói thường là black-box functional test.

Nguồn: CTAL-TA v4.0, mục 4.4.

## Câu luyện tập

**Câu 1** · K2 · TA-4.1.1

A tax calculation module produces results that are rounded incorrectly for some invalid inputs. Which sub-characteristic of functional suitability is MOST affected, and where should most of this testing occur according to shift left?<br>
*Module tính thuế cho kết quả làm tròn sai với một số input invalid. Đặc tính con nào của functional suitability bị ảnh hưởng NHIỀU NHẤT, và theo shift left phần lớn việc test này nên diễn ra ở đâu?*

a) Functional appropriateness, in acceptance testing<br>
*Functional appropriateness, ở acceptance testing*

b) Functional completeness, in system integration testing<br>
*Functional completeness, ở system integration testing*

c) Functional correctness, in component and component integration testing<br>
*Functional correctness, ở component testing và component integration testing*

d) Functional completeness, in requirements reviews before any coding starts<br>
*Functional completeness, ở review requirement trước khi bắt đầu viết code*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · TA-4.1.1

c) is correct: functional correctness concerns whether actual results are correct (accurate, precise, consistent) for valid and invalid inputs; in terms of shift left, most of it should occur in component and component integration testing.<br>
*c) đúng: functional correctness xét kết quả thực tế có đúng (chính xác, đúng độ chính xác, nhất quán) với input valid và invalid không; theo shift left, phần lớn nên ở component và component integration testing.*

a) appropriateness is about fulfilling users' needs, not about correct results.<br>
*a) appropriateness nói về đáp ứng nhu cầu user, không phải kết quả đúng.*

b) and d) completeness asks whether everything requested is implemented; the function exists here.<br>
*b) và d) completeness hỏi mọi thứ yêu cầu đã cài chưa; ở đây chức năng đã có.*

Nguồn: CTAL-TA v4.0, mục 4.1
</details>

**Câu 2** · K2 · TA-4.1.1

Which test activity is MOST suitable for evaluating functional appropriateness in Agile software development?<br>
*Hoạt động test nào PHÙ HỢP NHẤT để đánh giá functional appropriateness trong phát triển Agile?*

a) Measuring traceability between user stories and test cases<br>
*Đo traceability giữa user story và test case*

b) Exploratory testing and feedback during demo sessions<br>
*Exploratory testing và phản hồi trong các buổi demo*

c) Component testing with boundary values of all numeric inputs<br>
*Component testing với giá trị biên của mọi input số*

d) Comparing outputs with a pseudo-oracle built from the old system<br>
*So sánh output với pseudo-oracle dựng từ hệ thống cũ*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · TA-4.1.1

b) is correct: dynamic appropriateness testing starts with demo sessions in Agile, and exploratory testing and collaboration-based testing are the most appropriate techniques.<br>
*b) đúng: test appropriateness dynamic bắt đầu từ demo session trong Agile, và exploratory testing, collaboration-based testing là kỹ thuật phù hợp nhất.*

a) traceability is essential for determining functional completeness.<br>
*a) traceability thiết yếu để xác định functional completeness.*

c) and d) target correct results, which is functional correctness.<br>
*c) và d) nhắm kết quả đúng, tức functional correctness.*

Nguồn: CTAL-TA v4.0, mục 4.1
</details>

**Câu 3** · K2 · TA-4.2.1

How can the test analyst contribute to usability test sessions?<br>
*Test analyst có thể đóng góp vào usability test session bằng cách nào?*

a) By performing the usability inspection instead of the usability experts and reporting the results<br>
*Bằng cách thực hiện usability inspection thay cho chuyên gia usability và báo cáo kết quả*

b) By selecting the WCAG conformance level that the product must meet<br>
*Bằng cách chọn mức tuân thủ WCAG mà sản phẩm phải đạt*

c) By measuring the response times of the user interface under load<br>
*Bằng cách đo thời gian phản hồi của giao diện khi chịu tải*

d) By designing scenarios for the sessions based on personas and user groups<br>
*Bằng cách thiết kế scenario cho phiên test dựa trên persona và nhóm user*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · TA-4.2.1

d) is correct: the TA may contribute to designing scenarios for usability test sessions according to personas, user groups or operational profiles.<br>
*d) đúng: TA có thể góp phần thiết kế scenario cho usability test session theo persona, nhóm user hoặc operational profile.*

a) usability reviews are performed by usability experts; the TA adapts the review criteria.<br>
*a) usability review do chuyên gia usability thực hiện; TA điều chỉnh tiêu chí review.*

b) identifying the required compliance level belongs to accessibility testing, not to usability test sessions.<br>
*b) xác định mức tuân thủ cần đạt thuộc accessibility testing, không thuộc usability test session.*

c) response times under load are not part of the usability evaluation techniques in 4.2.<br>
*c) thời gian phản hồi khi chịu tải không thuộc các kỹ thuật đánh giá usability ở 4.2.*

Nguồn: CTAL-TA v4.0, mục 4.2
</details>

**Câu 4** · K2 · TA-4.3.1

A mobile banking app must run on several Android and iOS versions and on different screen sizes. Which contribution of the test analyst to adaptability testing is described in the syllabus?<br>
*Một app ngân hàng di động phải chạy trên nhiều phiên bản Android, iOS và nhiều kích thước màn hình. Đóng góp nào của test analyst vào adaptability testing được syllabus mô tả?*

a) Identifying the target environments and designing tests that cover combinations of them<br>
*Xác định các môi trường đích và thiết kế test phủ các tổ hợp của chúng*

b) Measuring how many concurrent users the backend can handle before the response time degrades<br>
*Đo backend chịu được bao nhiêu user đồng thời trước khi thời gian phản hồi giảm sút*

c) Verifying that the app can replace a competitor's app on the same device<br>
*Kiểm tra app có thể thay thế app của đối thủ trên cùng thiết bị*

d) Checking that the app does not interfere with other apps running on the device<br>
*Kiểm tra app không gây nhiễu cho các app khác đang chạy trên thiết bị*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · TA-4.3.1

a) is correct: the TA identifies the intended target environments (e.g., mobile OS versions, browsers) and designs tests covering combinations of them, often using combinatorial testing.<br>
*a) đúng: TA xác định môi trường đích (vd phiên bản OS di động, trình duyệt) và thiết kế test phủ tổ hợp của chúng, thường dùng combinatorial testing.*

b) concurrent users relate to scalability, a technical aspect outside the TA's focus in 4.3.<br>
*b) số user đồng thời liên quan scalability, khía cạnh kỹ thuật ngoài trọng tâm của TA ở 4.3.*

c) replaceability is also treated as a technical aspect, covered in CTAL-TTA.<br>
*c) replaceability cũng được xem là khía cạnh kỹ thuật, ở CTAL-TTA.*

d) not interfering with other software is coexistence, a sub-characteristic of compatibility.<br>
*d) không gây nhiễu phần mềm khác là coexistence, đặc tính con của compatibility.*

Nguồn: CTAL-TA v4.0, mục 4.3, 4.4
</details>

**Câu 5** · K2 · TA-4.3.1

Which of the following is a typical installability test objective in focus for the test analyst?<br>
*Điều nào sau đây là mục tiêu installability testing điển hình mà test analyst tập trung?*

a) To verify that the installation procedure runs to completion on one reference machine<br>
*Kiểm tra quy trình cài đặt chạy hết trên một máy tham chiếu*

b) To evaluate whether users find it easy to install, remove or update the software<br>
*Kiểm tra user cài, gỡ hoặc cập nhật phần mềm có dễ không*

c) To measure the memory consumption of the installer under peak load<br>
*Đo mức dùng bộ nhớ của trình cài đặt khi tải đỉnh*

d) To review the source code of the installer for security vulnerabilities<br>
*Review mã nguồn của trình cài đặt để tìm lỗ hổng bảo mật*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · TA-4.3.1

b) is correct: evaluating whether users find installing, removing or updating the software easy, including a review of the installation documentation, is one of the typical objectives listed.<br>
*b) đúng: kiểm user cài, gỡ, cập nhật có dễ không, kể cả review tài liệu cài đặt, là một mục tiêu điển hình được liệt kê.*

a) installability testing extends beyond merely checking that the installation procedure runs to completion, and it covers various configurations.<br>
*a) installability testing không dừng ở việc kiểm quy trình cài chạy hết, và phải phủ nhiều cấu hình.*

c) and d) are not among the installability objectives listed for the TA.<br>
*c) và d) không nằm trong các mục tiêu installability liệt kê cho TA.*

Nguồn: CTAL-TA v4.0, mục 4.3
</details>

**Câu 6** · K2 · TA-4.4.1

An online shop sends orders to a warehouse system. The warehouse receives every order but interprets the quantity unit "box" as "piece". Which statement about this situation is correct?<br>
*Một cửa hàng trực tuyến gửi đơn sang hệ thống kho. Kho nhận đủ mọi đơn nhưng hiểu đơn vị số lượng "thùng" thành "cái". Phát biểu nào về tình huống này là đúng?*

a) It is a coexistence defect, which is tested by technical test analysts<br>
*Đây là defect coexistence, do technical test analyst test*

b) It is an adaptability defect, which is found by combinatorial testing of target environments<br>
*Đây là defect adaptability, tìm bằng combinatorial testing các môi trường đích*

c) It is an interoperability defect in the interpretation of exchanged data<br>
*Đây là defect interoperability trong việc diễn giải dữ liệu đã trao đổi*

d) It is a usability defect, which is found in usability test sessions<br>
*Đây là defect usability, tìm trong usability test session*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · TA-4.4.1

c) is correct: interoperability testing verifies that systems can exchange information and mutually use it; defects in the interpretation or use of exchanged data are listed.<br>
*c) đúng: interoperability testing kiểm các hệ thống trao đổi và dùng được thông tin của nhau; defect trong diễn giải hoặc dùng dữ liệu đã trao đổi được liệt kê.*

a) coexistence concerns sharing an environment without interference.<br>
*a) coexistence nói về dùng chung môi trường không gây nhiễu.*

b) adaptability concerns transfer to target environments, not data exchange between systems.<br>
*b) adaptability nói về chuyển sang môi trường đích, không phải trao đổi dữ liệu giữa hệ thống.*

d) the defect lies in the data exchange between systems, not in user interaction.<br>
*d) defect nằm ở trao đổi dữ liệu giữa hệ thống, không ở tương tác của user.*

Nguồn: CTAL-TA v4.0, mục 4.4
</details>

## Bẫy của chương

- Correctness testing phần lớn nên ở component và component integration (shift left), không dồn về acceptance.
- Traceability gắn với đo **completeness**.
- Usability review do chuyên gia usability làm; TA điều chỉnh tiêu chí.
- Flexibility còn gọi portability; scalability và replaceability không phải trọng tâm của TA.
- Interoperability là việc của TA (black-box functional); coexistence ở CTAL-TTA.

## Nguồn

- Syllabus CTAL-TA v4.0 (2025-05-02), chương 4, mục 4.1 đến 4.4.
- Exam Structures & Rules Tables v1.21 (2026-11-09), bảng CTAL-TA v4.0.
- Câu luyện tập và ví dụ tự soạn theo LO, không lấy từ đề mẫu chính thức.
