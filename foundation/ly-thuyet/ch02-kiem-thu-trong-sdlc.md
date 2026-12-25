# Chương 2. Testing Throughout the SDLC (Kiểm thử trong vòng đời phát triển)

Lý thuyết chương 2 theo syllabus CTFL v4.0.1: testing trong các mô hình SDLC, test-first, DevOps, shift left, retrospective, test level, test type và maintenance testing.

- **Chứng chỉ**: CTFL v4.0.1
- **Chương**: 2
- **LO**: FL-2.1.1 → FL-2.3.1 (10 LO)
- **Loại**: lý thuyết
- **Thời gian**: 130 phút (thời lượng học tối thiểu theo syllabus)
- **Số câu trong đề**: 6 (K1 2 · K2 4 · K3 0) theo Exam Structure Tables v1.21
- **Câu luyện**: 20 câu tự soạn kiểu đề thật (2 câu mỗi LO), đáp án trong khối thu gọn
- **Nguồn**: syllabus v4.0.1 chương 2; đề mẫu A–D (bản 40 câu và câu bổ sung A7–A10 của bộ A)

## Thuật ngữ cần thuộc

Nghĩa ngắn là diễn giải theo syllabus mục 2.1–2.3, không phải định nghĩa nguyên văn của glossary.

| Thuật ngữ | Nghĩa ngắn | Ghi chú phân biệt |
|---|---|---|
| SDLC model | Mô tả trừu tượng cách các giai đoạn, hoạt động phát triển liên hệ với nhau | Sequential, iterative, incremental (2.1) |
| sequential model | Các giai đoạn nối tiếp, vd waterfall, V-model | Dynamic testing thường đến muộn |
| iterative model | Lặp nhiều vòng, vd spiral, prototyping | Mỗi vòng có thể test đủ mọi level |
| incremental model | Giao từng phần tăng dần, vd Unified Process | Cần regression nhiều |
| TDD | Viết test (mức code) trước, code sau, rồi refactor | Test-first (2.1.3) |
| ATDD | Viết test từ acceptance criteria trong lúc thiết kế hệ thống | Test-first (2.1.3) |
| BDD | Mô tả hành vi mong muốn bằng ngôn ngữ tự nhiên, thường Given/When/Then | Test-first (2.1.3) |
| DevOps | Cách tổ chức để dev (gồm test) và operations cùng làm việc vì mục tiêu chung | Đi kèm CI/CD (2.1.4) |
| shift left | Làm testing sớm hơn trong SDLC | Không có nghĩa bỏ test muộn (2.1.5) |
| retrospective | Buổi họp nhìn lại để cải tiến quy trình | Kết quả thường nằm trong test completion report (2.1.6) |
| test level | Nhóm hoạt động test được tổ chức, quản lý cùng nhau, gắn với một giai đoạn phát triển | 5 level (2.2.1) |
| test type | Nhóm hoạt động test gắn với đặc tính chất lượng cụ thể | 4 type, áp dụng ở mọi level (2.2.2) |
| component testing | Test component riêng lẻ (unit testing) | Thường do developer |
| component integration testing | Test giao tiếp, tương tác giữa các component (unit integration testing) | Phụ thuộc chiến lược tích hợp |
| system testing | Test hành vi, năng lực của toàn hệ thống | Thường có đội test độc lập |
| system integration testing | Test giao tiếp giữa hệ thống với hệ thống khác, dịch vụ ngoài | Cần môi trường giống vận hành |
| acceptance testing | Validate, chứng minh sẵn sàng triển khai | Lý tưởng do người dùng dự kiến làm |
| functional testing | Test "cái gì" hệ thống phải làm | Completeness, correctness, appropriateness |
| non-functional testing | Test "hệ thống chạy tốt đến đâu" | Theo ISO/IEC 25010 |
| black-box testing | Test dựa trên đặc tả, không dựa vào cấu trúc bên trong | Specification-based |
| white-box testing | Test dựa trên cấu trúc bên trong (code, kiến trúc, luồng) | Structure-based |
| confirmation testing | Xác nhận defect gốc đã được sửa | Chạy lại test từng fail |
| regression testing | Xác nhận thay đổi không gây hậu quả xấu | Rất hợp để automation |
| impact analysis | Phân tích phần nào của phần mềm có thể bị ảnh hưởng bởi thay đổi | Dùng để chọn phạm vi regression |
| maintenance testing | Test thay đổi trên hệ thống đang vận hành | 3 nhóm trigger (2.3) |

### FL-2.1.1 (K2) Explain the impact of the chosen software development lifecycle on testing — SDLC ảnh hưởng tới testing

**Tóm tắt 30 giây**

- SDLC đã chọn quyết định: scope và thời điểm test, độ chi tiết tài liệu, technique và approach, mức automation, vai trò tester.
- Sequential: đầu dự án làm static testing, analysis, design; dynamic testing đến muộn.
- Iterative / incremental: mỗi vòng có cả static và dynamic ở mọi level, cần phản hồi nhanh và regression nhiều; Agile: tài liệu nhẹ, automation nhiều, test thủ công chủ yếu experience-based.

| | Sequential (waterfall, V-model) | Iterative / incremental (spiral, prototyping, Unified Process) | Agile |
|---|---|---|---|
| Dynamic testing bắt đầu | Muộn, khi có code chạy được | Mỗi vòng, vì mỗi vòng có prototype / increment chạy được | Mỗi iteration |
| Đầu dự án tester làm gì | Review requirement, test analysis, test design | Static và dynamic ở mọi test level trong vòng | Như iterative, cộng tác liên tục |
| Tài liệu test | Thường chi tiết (diễn giải) | Tùy dự án | Nhẹ (lightweight) |
| Regression, automation | Tùy dự án | Regression nhiều vì giao thường xuyên | Automation nhiều để regression dễ |

**Lý thuyết** (theo syllabus mục 2.1 và 2.1.1)

- SDLC model mô tả quan hệ logic và thời gian giữa các giai đoạn, hoạt động phát triển:
  - sequential: waterfall, V-model;
  - iterative: spiral, prototyping;
  - incremental: Unified Process.
- Một số hoạt động được mô tả chi tiết hơn bằng phương pháp và Agile practice: ATDD, BDD, DDD, XP, FDD, Kanban, Lean IT, Scrum, TDD.
- Testing phải thích nghi với SDLC; lựa chọn SDLC ảnh hưởng tới:
  - scope và thời điểm của hoạt động test (test level, test type);
  - mức chi tiết của tài liệu test;
  - lựa chọn test technique và test approach;
  - mức độ test automation;
  - vai trò và trách nhiệm của tester.
- Sequential: giai đoạn đầu tester tham gia review requirement, test analysis, test design; code chạy được có muộn nên dynamic testing thường không làm sớm được.
- Iterative, incremental: mỗi vòng giao prototype hoặc increment chạy được, nên mỗi vòng có thể làm cả static và dynamic testing ở mọi test level; giao thường xuyên đòi hỏi phản hồi nhanh và regression testing nhiều.
- Agile: chấp nhận thay đổi suốt dự án, nên ưu tiên tài liệu nhẹ và automation nhiều để dễ regression; test thủ công chủ yếu dùng experience-based technique (ít cần analysis, design trước).

**Giải thích và ví dụ**

- Dự án V-model làm phần mềm cho nhà máy: tháng 1–3 tester review spec, viết test case; tháng 6 mới có build để chạy test.
- Đội Scrum sprint 2 tuần: tuần nào cũng có build mới, tester vừa review story mới vừa chạy test và regression tự động trên CI.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Dự án outsource theo hợp đồng cố định thường gần waterfall: test plan, test case chi tiết, có giai đoạn SIT, UAT rõ ràng.
> - Dự án sản phẩm theo Scrum: test case ngắn gọn, checklist, exploratory, automation chạy mỗi lần merge.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Dự án gọi là Agile nhưng tester chỉ nhận build vào cuối sprint, thực chất là "waterfall thu nhỏ", dồn hết test vào 2 ngày cuối.

**Lưu ý khi thi**

- Sequential: đầu dự án làm static testing và chuẩn bị (planning, analysis, design); dynamic testing muộn (mục 2.1.1, giải thích đề mẫu A câu bổ sung A7).
- Iterative / incremental: mỗi increment có cả static và dynamic ở mọi level; phương án tách "static trước, dynamic sau" theo increment là sai (giải thích đề mẫu B câu 9).
- Automation không thay thế regression testing; automation là cách làm regression (giải thích đề mẫu B câu 9).
- Acceptance test execution và maintenance testing không làm được ở giai đoạn đầu vì chưa có sản phẩm chạy được (giải thích đề mẫu A câu bổ sung A7).

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: B câu 9, A câu bổ sung A7; dạng hay gặp: chọn phát biểu đúng về testing trong một mô hình SDLC, hoặc chọn hoạt động làm được ở giai đoạn đầu của mô hình tuần tự.

**Câu 1** · K2 · FL-2.1.1

An organization develops a control system using the V-model.<br>
*Một tổ chức phát triển một hệ thống điều khiển theo V-model.*

Which of the following statements is MOST likely TRUE?<br>
*Phát biểu nào sau đây có NHIỀU KHẢ NĂNG ĐÚNG NHẤT?*

a) Static testing and dynamic testing are performed at all test levels in each phase<br>
*Static testing và dynamic testing được thực hiện ở mọi test level trong mỗi giai đoạn*

b) In the early phases, testers participate in requirement reviews, test analysis and test design, while dynamic testing is performed later<br>
*Ở các giai đoạn đầu, tester tham gia review requirement, test analysis và test design, còn dynamic testing được thực hiện sau*

c) Test documentation is kept lightweight, because change is expected throughout the project<br>
*Tài liệu test được giữ ở mức nhẹ, vì thay đổi được dự kiến xảy ra suốt dự án*

d) Most of the manual testing uses experience-based test techniques that require little prior test analysis<br>
*Phần lớn test thủ công dùng kỹ thuật test dựa trên kinh nghiệm (experience-based test techniques), ít cần test analysis trước*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-2.1.1

b) is correct: the V-model is a sequential model; in the early phases testers take part in requirement reviews, test analysis and test design; executable code exists only in later phases, so dynamic testing usually cannot be done early (syllabus 2.1.1).<br>
*b) đúng: V-model là mô hình sequential; giai đoạn đầu tester tham gia review requirement, test analysis, test design; code chạy được có ở giai đoạn sau nên dynamic testing thường không làm sớm được (syllabus 2.1.1).*

a) is wrong: "both static and dynamic testing at all levels in each cycle" is a characteristic of iterative / incremental models.<br>
*a) sai: "cả static và dynamic ở mọi level trong mỗi vòng" là đặc điểm của iterative / incremental.*

c) is wrong: lightweight documentation because of continuous change is a characteristic of Agile.<br>
*c) sai: tài liệu nhẹ vì thay đổi liên tục là đặc điểm của Agile.*

d) is wrong: manual testing that is mostly experience-based is also a characteristic the syllabus links to Agile.<br>
*d) sai: test thủ công chủ yếu experience-based cũng là đặc điểm syllabus gắn với Agile.*

Tip: the three distractors are often true characteristics of a **different** model; identify the model in the question first, then compare.<br>
*Mẹo: ba phương án nhiễu thường là đặc điểm đúng của mô hình **khác**; xác định mô hình trong đề trước rồi đối chiếu.*

Nguồn: CTFL v4.0.1, mục 2.1.1
</details>

**Câu 2** · K2 · FL-2.1.1

A team switches from a sequential model to an Agile approach with two-week iterations, each delivering a working product increment.<br>
*Một nhóm chuyển từ mô hình tuần tự (sequential) sang cách làm Agile với các iteration hai tuần, mỗi iteration giao một product increment chạy được.*

Which change to testing is MOST likely?<br>
*Thay đổi nào về testing có NHIỀU KHẢ NĂNG NHẤT?*

a) More detailed test documentation, so that the frequent changes are well documented<br>
*Tài liệu test chi tiết hơn, để các thay đổi thường xuyên được ghi lại đầy đủ*

b) Less regression testing, because each increment is small<br>
*Ít regression testing hơn, vì mỗi increment đều nhỏ*

c) Dynamic testing is postponed until the final increment has been delivered<br>
*Dynamic testing được hoãn tới khi increment cuối cùng được giao*

d) More extensive test automation, to make the frequent regression testing easier<br>
*Test automation nhiều hơn, để việc regression testing thường xuyên dễ dàng hơn*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-2.1.1

d) is correct: Agile favours extensive automation to make regression testing easier; frequent delivery of increments requires fast feedback and a lot of regression testing (syllabus 2.1.1).<br>
*d) đúng: Agile ưu tiên automation nhiều để regression dễ hơn; giao increment thường xuyên đòi hỏi phản hồi nhanh và regression nhiều (syllabus 2.1.1).*

a) is wrong: Agile favours lightweight documentation.<br>
*a) sai: Agile ưu tiên tài liệu nhẹ.*

b) is wrong: frequent delivery requires **more** regression testing (extensive regression testing).<br>
*b) sai: giao thường xuyên đòi hỏi regression **nhiều hơn** (extensive regression testing).*

c) is wrong: each increment is executable, so dynamic testing is done within each iteration.<br>
*c) sai: mỗi increment chạy được nên dynamic testing làm ngay trong từng vòng.*

Tip: Agile ↔ "lightweight documentation", "extensive automation", "fast feedback".<br>
*Mẹo: Agile ↔ "lightweight documentation", "extensive automation", "fast feedback".*

Nguồn: CTFL v4.0.1, mục 2.1.1
</details>

### FL-2.1.2 (K1) Recall good testing practices that apply to all software development lifecycles — Thực hành tốt cho mọi SDLC

**Tóm tắt 30 giây**

- Mỗi hoạt động phát triển có một hoạt động test tương ứng (không đảo chiều).
- Mỗi test level có test objective riêng, để test đủ rộng mà không trùng.
- Test analysis, design cho một level bắt đầu trong giai đoạn phát triển tương ứng; tester review work product ngay khi có bản nháp.

Minh họa V-model (diễn giải; syllabus chỉ nêu tên V-model): mỗi hoạt động phát triển bên trái có hoạt động test tương ứng bên phải, và analysis, design cho level đó bắt đầu ngay khi hoạt động phát triển tương ứng diễn ra.

```mermaid
flowchart LR
    REQ["Yêu cầu nghiệp vụ"] -.->|"tương ứng"| AT["Acceptance testing"]
    SPEC["Đặc tả hệ thống"] -.->|"tương ứng"| ST["System testing"]
    ARCH["Thiết kế kiến trúc"] -.->|"tương ứng"| CIT["Component integration testing"]
    DD["Thiết kế chi tiết component"] -.->|"tương ứng"| CT["Component testing"]
    REQ --> SPEC --> ARCH --> DD --> CODE["Code"]
    CODE --> CT --> CIT --> ST --> AT
```

**Lý thuyết** (theo syllabus mục 2.1.2)

- 4 thực hành tốt, đúng với mọi SDLC (diễn giải):
  - mỗi hoạt động phát triển có một hoạt động test tương ứng, để mọi hoạt động phát triển đều được quality control;
  - mỗi test level có test objective riêng, khác nhau, để test đủ rộng mà không trùng lặp;
  - test analysis và test design cho một test level bắt đầu ngay trong giai đoạn phát triển tương ứng (theo nguyên tắc early testing);
  - tester tham gia review work product ngay khi có bản nháp (hỗ trợ shift left).

**Giải thích và ví dụ**

- Khi BA viết requirement: tester review (test activity tương ứng) và bắt đầu analysis cho acceptance test.
- Khi architect thiết kế giao tiếp giữa các service: bắt đầu analysis, design cho integration test.
- Unit test nhắm logic từng hàm, system test nhắm luồng end-to-end: mục tiêu khác nhau, tránh test trùng.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Đưa tester vào review PRD, design doc ngay bản nháp đầu bằng cách gắn tester làm reviewer bắt buộc trên Confluence / pull request tài liệu.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Tester chỉ được xem tài liệu khi đã "chốt", lúc đó sửa requirement rất tốn công vì dev đã code.

**Lưu ý khi thi**

- Thuộc nguyên văn ý của 4 thực hành và để ý chiều câu: "for every development activity → a test activity" (không đảo chiều) (mục 2.1.2).
- Bẫy đổi đối tượng: "mỗi test level có development level tương ứng", "mỗi hoạt động test có hoạt động người dùng tương ứng" (đề mẫu C câu 9).
- Bắt đầu sớm là test analysis và test design, không phải implementation hay execution (giải thích đề mẫu D câu 9).
- Review khi có bản nháp (drafts), không đợi bản chính thức (giải thích đề mẫu B câu 10).
- Quy tắc "mỗi hoạt động SDLC có hoạt động test tương ứng" đúng cho mọi mô hình: sequential, incremental, iterative (đề mẫu A câu 9).

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 9, B câu 10, C câu 9, D câu 9 (có ở cả 4 đề); dạng gần như cố định: "Which is a good testing practice that applies to all SDLCs?", nhiễu là câu đảo chiều, đổi đối tượng hoặc đổi hoạt động bắt đầu sớm.

**Câu 3** · K1 · FL-2.1.2

Which of the following is a good testing practice that applies regardless of the chosen SDLC?<br>
*Điều nào sau đây là một thực hành kiểm thử tốt áp dụng bất kể SDLC được chọn là gì?*

a) Test execution for each test level starts during the corresponding development phase<br>
*Test execution cho mỗi test level bắt đầu trong giai đoạn phát triển tương ứng*

b) For every test activity, there is a corresponding development activity<br>
*Với mỗi hoạt động test, có một hoạt động phát triển tương ứng*

c) Testers take part in reviewing work products once draft versions of them exist<br>
*Tester tham gia review các work product ngay khi đã có bản nháp của chúng*

d) All test levels share the same test objectives, so that their results are comparable<br>
*Mọi test level dùng chung test objective, để có thể so sánh kết quả với nhau*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K1 · FL-2.1.2

c) is correct: syllabus 2.1.2 states that testers take part in reviewing work products as soon as drafts are available, so that testing and defect detection start early, supporting shift left.<br>
*c) đúng: syllabus 2.1.2 nêu tester tham gia review work product ngay khi có bản nháp, để test và phát hiện defect sớm, hỗ trợ shift left.*

a) is wrong: what starts during the corresponding development phase is test **analysis and design**, not execution.<br>
*a) sai: bắt đầu trong giai đoạn phát triển tương ứng là test **analysis và design**, không phải execution.*

b) is wrong: it is reversed; the correct statement is "for every development activity, there is a corresponding test activity".<br>
*b) sai: đảo chiều; đúng là "mỗi hoạt động phát triển có một hoạt động test tương ứng".*

d) is wrong: each test level has its own specific and different test objectives, to avoid redundancy.<br>
*d) sai: mỗi test level có test objective riêng, khác nhau, để tránh trùng lặp.*

Tip: read the subject and the activity carefully; a distractor can keep the sentence but change "analysis and design" to "implementation / execution" or swap the two halves.<br>
*Mẹo: đọc kỹ chủ ngữ và hoạt động; phương án nhiễu có thể giữ nguyên câu nhưng đổi "analysis and design" thành "implementation / execution" hoặc đảo hai vế.*

Nguồn: CTFL v4.0.1, mục 2.1.2
</details>

**Câu 4** · K1 · FL-2.1.2

According to the good testing practices that apply to all SDLCs, why should each test level have specific and different test objectives?<br>
*Theo các thực hành kiểm thử tốt áp dụng cho mọi SDLC, vì sao mỗi test level nên có test objective cụ thể và khác nhau?*

a) To make testing appropriately comprehensive while avoiding redundancy<br>
*Để testing đủ toàn diện một cách phù hợp mà vẫn tránh trùng lặp*

b) To allow the exit criteria of all test levels to be identical<br>
*Để exit criteria của mọi test level có thể giống hệt nhau*

c) To ensure that each test level is performed by a different team<br>
*Để đảm bảo mỗi test level do một nhóm khác nhau thực hiện*

d) To allow test execution to start before test analysis<br>
*Để test execution có thể bắt đầu trước test analysis*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K1 · FL-2.1.2

a) is correct: syllabus 2.1.2 states that the purpose of level-specific test objectives is to make testing comprehensive enough while avoiding redundancy.<br>
*a) đúng: syllabus 2.1.2 nêu mục đích của test objective riêng cho từng level là để testing đủ toàn diện mà vẫn tránh trùng lặp.*

b) is wrong: different objectives lead to different criteria; the syllabus does not say the exit criteria of all levels are the same.<br>
*b) sai: objective khác nhau thì tiêu chí cũng khác nhau; syllabus không nói exit criteria các level giống nhau.*

c) is wrong: this practice says nothing about who performs the testing; assignment depends on the context and the level of independence (section 1.5.3).<br>
*c) sai: thực hành này không nói về việc ai thực hiện; phân công phụ thuộc context và mức độc lập (mục 1.5.3).*

d) is wrong: it is unrelated, and it contradicts the logical order analysis → design → implementation → execution.<br>
*d) sai: không liên quan, và trái thứ tự logic analysis → design → implementation → execution.*

Tip: every good practice comes with a "what for"; learn them as pairs practice ↔ purpose.<br>
*Mẹo: mỗi thực hành tốt đều có một "để làm gì" đi kèm; học theo cặp thực hành ↔ mục đích.*

Nguồn: CTFL v4.0.1, mục 2.1.2
</details>

### FL-2.1.3 (K1) Recall the examples of test-first approaches to development — Ví dụ về test-first

**Tóm tắt 30 giây**

- Ba cách test-first trong syllabus: TDD, ATDD, BDD; test được định nghĩa trước để dẫn dắt phát triển.
- Cả ba áp dụng early testing, theo shift left, hỗ trợ mô hình iterative; test có thể giữ lại thành automated test.
- Given/When/Then → BDD; acceptance criteria → ATDD; viết test, code, refactor → TDD.

```mermaid
flowchart LR
    T["Viết test trước - test fail vì chưa có code"] --> C["Viết code vừa đủ để test pass"]
    C --> R["Refactor cả test và code"]
    R --> T
```

Vòng TDD theo syllabus 2.1.3 (diễn giải thành sơ đồ).

**Lý thuyết** (theo syllabus mục 2.1.3)

- TDD, ATDD, BDD là các cách phát triển trong đó test được định nghĩa để dẫn dắt phát triển; đều áp dụng early testing, theo shift left (test có trước code), hỗ trợ mô hình iterative.

| Cách tiếp cận | Đặc điểm (diễn giải) | Từ khóa nhận diện |
|---|---|---|
| TDD | Dẫn dắt việc code bằng test case thay vì thiết kế phần mềm dày; viết test trước, viết code cho test pass, rồi refactor cả test và code | "code", "refactor", mức component |
| ATDD | Lấy test từ acceptance criteria trong quá trình thiết kế hệ thống; test viết trước khi phần ứng dụng tương ứng được phát triển | "acceptance criteria" |
| BDD | Mô tả hành vi mong muốn bằng test case viết bằng ngôn ngữ tự nhiên đơn giản, stakeholder dễ hiểu, thường theo Given/When/Then; sau đó chuyển tự động thành test chạy được | "behavior", "Given/When/Then", "natural language" |

- Với cả 3 cách, test có thể giữ lại thành automated test để bảo vệ chất lượng code khi thay đổi, refactor sau này.

**Giải thích và ví dụ**

- TDD: dev viết test "tính phí ship = 0 khi đơn ≥ 300.000 đ", chạy fail, viết code cho pass, rồi refactor.
- ATDD: PO, tester, dev cùng viết acceptance test cho story "miễn phí ship" trước khi làm story.
- BDD: viết kịch bản "Given giỏ hàng 350.000 đ, When thanh toán, Then phí ship bằng 0" bằng Gherkin, rồi nối với code Cucumber / Playwright.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - BDD với Cucumber, SpecFlow, playwright-bdd khá phổ biến; nhưng nhiều đội chỉ dùng Gherkin làm cú pháp mà không cộng tác với nghiệp vụ.
> - TDD chủ yếu do developer làm ở mức unit.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Viết Gherkin sau khi code xong để "cho đẹp": không còn là test-first.

**Lưu ý khi thi**

- Chỉ 3 cái tên là test-first trong syllabus: TDD, ATDD, BDD (mục 2.1.3); FDD, DDD có trong syllabus mục 2.1 nhưng không phải test-first.
- Tên tự chế ("coverage-driven", "system test-driven", "performance-driven") là nhiễu (đề mẫu B câu 11, C câu 10, D câu 10).
- Given/When/Then → BDD; acceptance criteria → ATDD; viết test, code, refactor → TDD.
- Đề mẫu A câu 10 gán đặc điểm của BDD (Given/When/Then, hành vi dễ hiểu) và TDD (mức component, hướng code) cho ATDD làm nhiễu.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 10, B câu 11, C câu 10, D câu 10 (có ở cả 4 đề); dạng hay gặp: chọn ví dụ test-first trong danh sách tên, hoặc chọn mô tả đúng nhất về một cách tiếp cận.

**Câu 5** · K1 · FL-2.1.3

Before a new feature is implemented, the product owner, a developer and a tester describe its desired behavior in simple natural language that all stakeholders can understand, for example: "Given a cart worth 350,000 VND, When the customer checks out, Then the shipping fee is zero". These descriptions are later translated into executable tests.<br>
*Trước khi một tính năng mới được hiện thực, product owner, một developer và một tester mô tả hành vi mong muốn của nó bằng ngôn ngữ tự nhiên đơn giản mà mọi stakeholder đều hiểu, ví dụ: "Given giỏ hàng trị giá 350.000 VND, When khách hàng thanh toán, Then phí giao hàng bằng 0". Sau đó các mô tả này được chuyển thành test chạy được.*

Which approach is the team MOST likely following?<br>
*Nhóm có NHIỀU KHẢ NĂNG NHẤT đang theo cách làm nào?*

a) Acceptance test-driven development (ATDD)<br>
*Acceptance test-driven development (ATDD)*

b) Behavior-driven development (BDD)<br>
*Behavior-driven development (BDD)*

c) Test-driven development (TDD)<br>
*Test-driven development (TDD)*

d) Feature-driven development (FDD)<br>
*Feature-driven development (FDD)*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K1 · FL-2.1.3

b) is correct: syllabus 2.1.3 describes BDD as expressing the desired behavior with test cases written in simple natural language that stakeholders understand easily, usually in Given/When/Then format, then automatically translated into executable tests.<br>
*b) đúng: syllabus 2.1.3 mô tả BDD là diễn đạt hành vi mong muốn bằng test case viết bằng ngôn ngữ tự nhiên đơn giản, stakeholder dễ hiểu, thường theo Given/When/Then, rồi chuyển tự động thành test chạy được.*

a) is wrong: ATDD is test-first and also collaborative, but the characteristic the syllabus links to ATDD is deriving tests from acceptance criteria; the scenario stresses "desired behavior", "natural language", Given/When/Then.<br>
*a) sai: ATDD là test-first, cũng có cộng tác, nhưng đặc điểm syllabus gắn với ATDD là lấy test từ acceptance criteria; tình huống nhấn vào "desired behavior", "natural language", Given/When/Then.*

c) is wrong: TDD directs the coding through code-level test cases (write test, code, refactor); it does not stress a language for stakeholders.<br>
*c) sai: TDD dẫn dắt việc code bằng test case mức code, viết test, code, refactor; không nhấn vào ngôn ngữ cho stakeholder.*

d) is wrong: FDD is named in syllabus section 2.1 but it is not a test-first approach.<br>
*d) sai: FDD có tên trong syllabus mục 2.1 nhưng không phải test-first.*

Tip: "Given/When/Then" or "behavior" → BDD; "acceptance criteria" → ATDD.<br>
*Mẹo: thấy "Given/When/Then" hoặc "behavior" → BDD; thấy "acceptance criteria" → ATDD.*

Nguồn: CTFL v4.0.1, mục 2.1.3
</details>

**Câu 6** · K1 · FL-2.1.3

Which of the following statements about test-first approaches is TRUE?<br>
*Phát biểu nào sau đây về các cách tiếp cận test-first là ĐÚNG?*

a) In TDD, the code is written first, and the tests are then written to cover it<br>
*Trong TDD, code được viết trước, rồi mới viết test để bao phủ nó*

b) Test-first approaches are suitable only for sequential development models<br>
*Các cách tiếp cận test-first chỉ phù hợp với mô hình phát triển tuần tự*

c) Tests created in test-first approaches are discarded once the code passes them<br>
*Test tạo ra trong cách tiếp cận test-first bị bỏ đi khi code đã pass*

d) In ATDD, tests are derived from acceptance criteria as part of the system design process<br>
*Trong ATDD, test được lấy ra từ acceptance criteria như một phần của quá trình thiết kế hệ thống*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K1 · FL-2.1.3

d) is correct: syllabus 2.1.3 states that ATDD derives tests from acceptance criteria as part of the system design process, and the tests are written before the related part of the application is developed.<br>
*d) đúng: syllabus 2.1.3 nêu ATDD lấy test từ acceptance criteria như một phần của quá trình thiết kế hệ thống, test viết trước khi phần ứng dụng tương ứng được phát triển.*

a) is wrong: TDD writes the tests first and the code afterwards.<br>
*a) sai: TDD viết test trước, code sau.*

b) is wrong: test-first approaches support iterative models.<br>
*b) sai: các cách test-first hỗ trợ mô hình iterative.*

c) is wrong: the tests can be kept as automated tests to protect code quality during later changes and refactoring.<br>
*c) sai: test có thể giữ lại thành automated test để bảo vệ chất lượng code khi thay đổi, refactor về sau.*

Tip: every test-first approach is "tests before code"; eliminate any option that puts code first.<br>
*Mẹo: mọi cách test-first đều "test trước code"; phương án nào nói code trước là loại.*

Nguồn: CTFL v4.0.1, mục 2.1.3
</details>

### FL-2.1.4 (K2) Summarize how DevOps might have an impact on testing — DevOps tác động tới testing

**Tóm tắt 30 giây**

- DevOps: dev (gồm test) và operations cùng làm việc vì mục tiêu chung; cần thay đổi văn hóa; dựa vào CI/CD và delivery pipeline.
- Lợi ích cho testing: phản hồi nhanh, shift left, môi trường test ổn định, thấy rõ non-functional, giảm test thủ công lặp lại, giảm rủi ro regression.
- Thách thức: dựng pipeline, đưa vào và bảo trì công cụ CI/CD, automation tốn nguồn lực; vẫn cần test thủ công.

```mermaid
flowchart LR
    DEV["Dev nộp code kèm component test"] --> CI["CI: build, static analysis, component test tự động"]
    CI --> REG["Automated regression test ở nhiều level"]
    REG --> CD["CD: triển khai lên môi trường test ổn định"]
    CD --> MAN["Test thủ công từ góc nhìn người dùng"]
    MAN --> REL["Release"]
    REL --> OPS["Operations: theo dõi, phản hồi"]
    OPS -->|"phản hồi nhanh"| DEV
```

**Lý thuyết** (theo syllabus mục 2.1.4)

- DevOps là cách tiếp cận tổ chức để dev (gồm test) và operations làm việc cùng nhau vì mục tiêu chung; cần thay đổi văn hóa, coi trọng ngang nhau các chức năng.
- DevOps thúc đẩy: tự chủ của đội, phản hồi nhanh, toolchain tích hợp, CI và CD; giúp build, test, release code chất lượng nhanh hơn qua DevOps delivery pipeline.

| Lợi ích cho testing | Rủi ro và thách thức |
|---|---|
| Phản hồi nhanh về chất lượng code và việc thay đổi có ảnh hưởng xấu tới code cũ không | Phải định nghĩa và dựng delivery pipeline |
| CI thúc đẩy shift left: dev nộp code kèm component test và static analysis | Phải đưa vào và bảo trì công cụ CI/CD |
| Quy trình tự động như CI/CD giúp có test environment ổn định | Test automation cần thêm nguồn lực, khó dựng và khó bảo trì |
| Tăng khả năng nhìn thấy đặc tính non-functional (performance efficiency, reliability) | |
| Automation qua pipeline giảm nhu cầu test thủ công lặp lại | |
| Rủi ro regression giảm nhờ bộ automated regression test lớn | |

- Dù automation nhiều, vẫn cần test thủ công, nhất là từ góc nhìn người dùng.

**Giải thích và ví dụ**

- Mỗi pull request: pipeline chạy lint, static analysis, unit test, API test; merge vào main thì deploy staging và chạy smoke test E2E.
- Tester vẫn làm exploratory test trên staging cho tính năng mới trước khi bật cho người dùng.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Tester trong đội DevOps thường viết và bảo trì test tự động trong pipeline, theo dõi test flaky, xem dashboard monitoring sau release.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Pipeline đầy test flaky, đội quen bấm "re-run" đến khi xanh: automation mất giá trị.
> - Bộ E2E quá chậm làm pipeline mất 1 giờ, dev né chạy.

**Lưu ý khi thi**

- Lợi ích ↔ fast feedback, shift left, môi trường ổn định, nhìn thấy non-functional, giảm test thủ công lặp lại, giảm rủi ro regression (mục 2.1.4).
- Thách thức ↔ dựng pipeline, công cụ CI/CD, chi phí automation (mục 2.1.4).
- Phương án "không cần test thủ công nữa", "dựng automation rẻ", "CI cho phép bỏ component test" là sai (đề mẫu B câu 12, A câu bổ sung A8).
- DevOps cần nhiều regression test hơn, không ít hơn (giải thích đề mẫu A câu bổ sung A8).
- Đề mẫu D câu 11 viết lợi ích thành "thách thức" để gây nhiễu; phân loại từng phương án vào hai cột trên trước khi chọn.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: B câu 12, D câu 11, A câu bổ sung A8; dạng hay gặp: chọn phát biểu đúng về DevOps, chọn lợi ích, hoặc chọn thách thức khi triển khai DevOps.

**Câu 7** · K2 · FL-2.1.4

Which of the following is a benefit of DevOps from the testing perspective?<br>
*Điều nào sau đây là lợi ích của DevOps nhìn từ góc độ testing?*

a) Fast feedback on the quality of the code and on whether changes adversely affect existing code<br>
*Phản hồi nhanh về chất lượng code và về việc thay đổi có ảnh hưởng xấu tới code hiện có hay không*

b) Manual testing is no longer needed, because all tests run in the delivery pipeline<br>
*Không còn cần test thủ công, vì mọi test đều chạy trong delivery pipeline*

c) Test automation becomes cheap to set up and requires no maintenance<br>
*Test automation trở nên rẻ để dựng và không cần bảo trì*

d) Fewer regression tests are needed, because each release contains only small changes<br>
*Cần ít regression test hơn, vì mỗi release chỉ chứa thay đổi nhỏ*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-2.1.4

a) is correct: syllabus 2.1.4 lists fast feedback on code quality and on whether changes adversely affect existing code as a benefit of DevOps for testing.<br>
*a) đúng: syllabus 2.1.4 liệt kê phản hồi nhanh về chất lượng code và về ảnh hưởng xấu của thay đổi lên code cũ là lợi ích của DevOps cho testing.*

b) is wrong: the syllabus says manual testing is still needed, especially from the user's perspective.<br>
*b) sai: syllabus nói vẫn cần test thủ công, nhất là từ góc nhìn người dùng.*

c) is wrong: test automation needs extra resources and is hard to set up and maintain; this is a challenge.<br>
*c) sai: test automation cần thêm nguồn lực, khó dựng và khó bảo trì; đây là thách thức.*

d) is wrong: frequent releases need a large automated regression suite; DevOps reduces the **risk** of regression through extensive regression testing, not the number of regression tests.<br>
*d) sai: release thường xuyên cần bộ automated regression test lớn; DevOps giảm **rủi ro** regression nhờ regression nhiều, không giảm số regression test.*

Tip: options with "no longer needed", "cheap", "fewer regression tests" on the DevOps topic are almost always wrong.<br>
*Mẹo: phương án "no longer needed", "cheap", "fewer regression tests" ở chủ đề DevOps gần như luôn sai.*

Nguồn: CTFL v4.0.1, mục 2.1.4
</details>

**Câu 8** · K2 · FL-2.1.4

Which of the following is a challenge of DevOps from the testing perspective?<br>
*Điều nào sau đây là một thách thức của DevOps nhìn từ góc độ testing?*

a) Increased visibility of non-functional quality characteristics<br>
*Các đặc tính chất lượng non-functional được nhìn thấy rõ hơn*

b) Stable test environments provided by automated processes<br>
*Môi trường test ổn định nhờ các quy trình tự động*

c) The DevOps delivery pipeline must be defined and established, and CI/CD tools must be introduced and maintained<br>
*Delivery pipeline của DevOps phải được định nghĩa và dựng lên, và các công cụ CI/CD phải được đưa vào và bảo trì*

d) Reduced need for repetitive manual testing<br>
*Giảm nhu cầu test thủ công lặp đi lặp lại*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-2.1.4

c) is correct: syllabus 2.1.4 lists the risks and challenges of DevOps: the delivery pipeline must be defined and established, CI/CD tools must be introduced and maintained, and test automation costs resources.<br>
*c) đúng: syllabus 2.1.4 liệt kê rủi ro, thách thức của DevOps gồm phải định nghĩa và dựng delivery pipeline, đưa vào và bảo trì công cụ CI/CD, và chi phí test automation.*

a) is wrong: increased visibility of non-functional characteristics is a benefit.<br>
*a) sai: tăng khả năng nhìn thấy non-functional là lợi ích.*

b) is wrong: stable test environments through automated processes are a benefit.<br>
*b) sai: môi trường test ổn định nhờ quy trình tự động là lợi ích.*

d) is wrong: less repetitive manual testing is a benefit.<br>
*d) sai: giảm test thủ công lặp lại là lợi ích.*

Tip: a "challenge" question often has three benefits as distractors; remember the three challenges: the pipeline, the CI/CD tools, automation needing resources.<br>
*Mẹo: câu "challenge" thường có ba lợi ích làm nhiễu; nhớ ba thách thức: pipeline, công cụ CI/CD, automation tốn nguồn lực.*

Nguồn: CTFL v4.0.1, mục 2.1.4
</details>

### FL-2.1.5 (K2) Explain shift left — Shift left

**Tóm tắt 30 giây**

- Shift left = tên khác của early testing: test sớm hơn, nhưng không bỏ test ở giai đoạn sau.
- Thực hành: review đặc tả từ góc nhìn tester, viết test trước code, CI / CD, static analysis trước dynamic testing, non-functional từ component level.
- Tốn thêm đào tạo, công sức, chi phí ở đầu nhưng kỳ vọng tiết kiệm về sau; cần stakeholder ủng hộ.

**Lý thuyết** (theo syllabus mục 2.1.5)

- Shift left là tên khác của nguyên tắc early testing: làm testing sớm hơn trong SDLC (không đợi có code hay tích hợp xong), nhưng không bỏ qua testing ở giai đoạn sau.
- Thực hành tốt để shift left:

| Thực hành | Vì sao là shift left (diễn giải) |
|---|---|
| Review đặc tả từ góc nhìn tester | Hay tìm ra chỗ mơ hồ, thiếu, mâu thuẫn trước khi code |
| Viết test case trước khi viết code, chạy code trong test harness khi đang code | Test có trước code |
| Dùng CI, tốt hơn là CD | Phản hồi nhanh, component test tự động đi cùng code khi nộp lên repository |
| Hoàn thành static analysis source code trước dynamic testing hoặc trong quy trình tự động | Tìm defect trước khi chạy |
| Làm non-functional testing từ component test level khi có thể | Non-functional thường làm muộn khi có hệ thống đầy đủ; kéo sớm lên là shift left |

- Shift left có thể tốn thêm đào tạo, công sức, chi phí giai đoạn đầu nhưng kỳ vọng tiết kiệm về sau.
- Cần stakeholder tin và ủng hộ khái niệm này.

**Giải thích và ví dụ**

- Đo thời gian phản hồi của một API ngay khi dev viết xong service đó (non-functional ở component level) thay vì đợi load test cả hệ thống trước go-live.
- Bật SonarQube trên mỗi pull request để static analysis chạy trước khi tester test.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Tester tham gia refinement, viết test case cùng lúc dev code, kết hợp unit test, API test trong pipeline.
> - Thuyết phục quản lý bằng số liệu: bug tìm khi review rẻ hơn bug tìm ở UAT.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Hiểu sai shift left là "chuyển hết test sang dev" và bỏ đội test, kết quả lỗi end-to-end lọt ra nhiều.

**Lưu ý khi thi**

- Shift left = early testing; không có nghĩa bỏ test muộn (mục 2.1.5).
- Non-functional testing ở component level là ví dụ shift left (mục 2.1.5).
- Shift left tốn thêm ở đầu, tiết kiệm về sau; phương án nói "không tốn thêm chi phí" là sai.
- Câu dạng "NOT an example": tìm phương án không làm việc test sớm hơn (giải thích đề mẫu A câu 11).
- Nhiễu hay gặp: "tự động hóa phía bên trái của test process", "tester rảnh thì viết automation" (đề mẫu C câu 11).

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 11, C câu 11; dạng hay gặp: chọn phương án KHÔNG phải shift left, hoặc chọn mô tả đúng nhất về shift left.

**Câu 9** · K2 · FL-2.1.5

Which of the following is an example of the shift-left approach?<br>
*Điều nào sau đây là ví dụ của cách tiếp cận shift left?*

a) Postponing usability testing until the complete system is available in a representative test environment<br>
*Hoãn usability testing tới khi toàn bộ hệ thống có sẵn trong một môi trường test đại diện*

b) Running static analysis on the source code in the CI pipeline before dynamic testing starts<br>
*Chạy static analysis trên source code trong CI pipeline trước khi dynamic testing bắt đầu*

c) Reducing the scope of system testing because all component tests have passed<br>
*Thu hẹp phạm vi system testing vì mọi component test đều đã pass*

d) Starting test analysis only after the requirements have been formally approved<br>
*Chỉ bắt đầu test analysis sau khi requirement đã được phê duyệt chính thức*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-2.1.5

b) is correct: completing static analysis before dynamic testing, or as part of an automated process, is a shift-left practice in syllabus 2.1.5.<br>
*b) đúng: hoàn thành static analysis trước dynamic testing hoặc trong quy trình tự động là một thực hành shift left trong syllabus 2.1.5.*

a) is wrong: waiting for the complete system is doing it late; the syllabus does say usability may be tested on the complete system (section 2.2.1), but that is not an example of shift left.<br>
*a) sai: hoãn đến khi có hệ thống đầy đủ là làm muộn; syllabus có nói usability nên test trên hệ thống đầy đủ (mục 2.2.1), nhưng đó không phải ví dụ shift left.*

c) is wrong: shift left does not mean skipping or cutting testing later in the lifecycle.<br>
*c) sai: shift left không có nghĩa bỏ qua hoặc cắt giảm testing ở giai đoạn sau.*

d) is wrong: waiting for the approved version before analysing is the opposite of early review of drafts (sections 2.1.2, 2.1.5).<br>
*d) sai: đợi bản chính thức mới phân tích là ngược với review sớm từ bản nháp (mục 2.1.2, 2.1.5).*

Tip: shift left always answers "is test work done earlier?", not "is less testing done?".<br>
*Mẹo: shift left luôn trả lời "có làm việc test sớm hơn không?" chứ không phải "có làm ít test hơn không?".*

Nguồn: CTFL v4.0.1, mục 2.1.5
</details>

**Câu 10** · K2 · FL-2.1.5

Which of the following statements about shift left is TRUE?<br>
*Phát biểu nào sau đây về shift left là ĐÚNG?*

a) Shift left means that testing later in the SDLC can be neglected<br>
*Shift left nghĩa là testing ở giai đoạn sau trong SDLC có thể bị bỏ qua*

b) Shift left means moving all testing tasks from testers to developers<br>
*Shift left nghĩa là chuyển mọi việc test từ tester sang developer*

c) Shift left does not need the support of stakeholders, because it is a purely technical practice<br>
*Shift left không cần sự ủng hộ của stakeholder, vì đây là một thực hành thuần kỹ thuật*

d) Shift left might result in extra training, effort or costs early in the process, but is expected to save effort or costs later<br>
*Shift left có thể dẫn tới thêm đào tạo, effort hoặc chi phí ở đầu quy trình, nhưng được kỳ vọng sẽ tiết kiệm effort hoặc chi phí về sau*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-2.1.5

d) is correct: syllabus 2.1.5 says shift left might need extra training, effort or costs early, but is expected to save effort or costs later.<br>
*d) đúng: syllabus 2.1.5 nói shift left có thể tốn thêm đào tạo, công sức, chi phí ở đầu nhưng được kỳ vọng tiết kiệm về sau.*

a) is wrong: the syllabus says clearly that shift left does not mean testing later in the lifecycle is neglected.<br>
*a) sai: syllabus nói rõ shift left không có nghĩa bỏ qua testing ở giai đoạn sau.*

b) is wrong: shift left means testing earlier, not changing who does the testing.<br>
*b) sai: shift left là test sớm hơn, không phải đổi người làm test.*

c) is wrong: the syllabus stresses that stakeholders need to be convinced of and buy in to this concept.<br>
*c) sai: syllabus nhấn mạnh stakeholder cần được thuyết phục và ủng hộ khái niệm này.*

Tip: "neglected", "all", "does not need" are absolute words that are usually wrong on the shift-left topic.<br>
*Mẹo: "neglected", "all", "does not need" là từ tuyệt đối, thường sai ở chủ đề shift left.*

Nguồn: CTFL v4.0.1, mục 2.1.5
</details>

### FL-2.1.6 (K2) Explain how retrospectives can be used as a mechanism for process improvement — Retrospective để cải tiến quy trình

**Tóm tắt 30 giây**

- Retrospective: cuối dự án, iteration, mốc release hoặc khi cần; người tham gia là thành viên dự án (tester, dev, architect, PO, BA).
- Ba câu hỏi: điều gì tốt cần giữ, điều gì chưa tốt cần cải thiện, áp dụng cải tiến và giữ thành công thế nào.
- Kết quả ghi lại, thường trong test completion report; phải theo dõi việc thực hiện cải tiến.

```mermaid
flowchart LR
    R["Retrospective: thành viên dự án"] --> Q1["Điều gì thành công, cần giữ"]
    R --> Q2["Điều gì chưa tốt, cần cải thiện"]
    R --> Q3["Áp dụng cải tiến, giữ thành công thế nào"]
    Q1 --> REC["Ghi kết quả, thường trong test completion report"]
    Q2 --> REC
    Q3 --> REC
    REC --> ACT["Thực hiện cải tiến"]
    ACT --> FU["Theo dõi việc thực hiện ở vòng sau"]
    FU --> R
```

**Lý thuyết** (theo syllabus mục 2.1.6)

- Retrospective thường tổ chức cuối dự án, cuối iteration, ở mốc release, hoặc khi cần; thời điểm và cách làm tùy SDLC.
- Người tham gia: không chỉ tester mà cả developer, architect, product owner, business analyst.
- Ba câu hỏi chính:
  - điều gì thành công, cần giữ lại;
  - điều gì chưa thành công, có thể cải thiện;
  - làm sao áp dụng cải tiến và giữ thành công trong tương lai.
- Kết quả cần ghi lại, thường là một phần của test completion report (mục 5.3.2).
- Retrospective rất quan trọng cho cải tiến liên tục; phải theo dõi việc thực hiện các cải tiến đề xuất.
- Lợi ích cho testing:
  - tăng test effectiveness, efficiency;
  - tăng chất lượng testware;
  - gắn kết đội và học hỏi;
  - cải thiện chất lượng test basis;
  - cộng tác dev và test tốt hơn.

**Giải thích và ví dụ**

- Retro sprint 5: nhận ra môi trường test hay chết làm mất 1 ngày; hành động: tự động hóa dựng môi trường bằng script; sprint 6 kiểm tra lại đã làm chưa.
- Retro cũng ghi điều tốt: buổi three amigos giúp story rõ ràng, giữ lại.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Dùng format Start / Stop / Continue hoặc Went well / To improve / Action items; mỗi action có người phụ trách và hạn.
> - Đầu retro sau xem lại action items của retro trước.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Retro thành buổi kể khổ, không có action, hoặc có action nhưng không ai theo dõi, sprint sau lặp lại vấn đề cũ.
> - Retro biến thành buổi đổ lỗi cá nhân, mọi người ngừng nói thật.

**Lưu ý khi thi**

- Retro về quy trình (process), không phải thu phản hồi sản phẩm từ người dùng cuối (giải thích đề mẫu A câu 12, C câu 12).
- Không nhằm đổ lỗi cá nhân; không phải buổi lập kế hoạch iteration (giải thích đề mẫu D câu 12).
- Người tham gia là thành viên dự án (tester, dev, architect, PO, BA); end user thường không có mặt.
- Kết quả retro nằm trong test completion report (mục 2.1.6).
- Lập luận đúng để thuyết phục tổ chức retro: điểm yếu quy trình tìm được thành danh sách việc cho cải tiến liên tục; "retro đang thịnh hành" không phải lập luận (đề mẫu A câu 12).

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 12, C câu 12, D câu 12; dạng hay gặp: chọn mô tả / lập luận đúng nhất về retrospective, hoặc chọn kết quả ÍT có khả năng xảy ra nhất (LEAST likely).

**Câu 11** · K2 · FL-2.1.6

Which of the following is a typical benefit of retrospectives for testing?<br>
*Điều nào sau đây là một lợi ích điển hình của retrospective đối với testing?*

a) Direct feedback from end users on the usability of the product<br>
*Phản hồi trực tiếp từ end user về usability của sản phẩm*

b) Identification of the team members who are responsible for escaped defects<br>
*Xác định thành viên nào chịu trách nhiệm cho các defect lọt ra ngoài*

c) Improved quality of the test basis, because deficiencies such as unclear requirements can be addressed<br>
*Chất lượng test basis được cải thiện, vì các thiếu sót như requirement không rõ có thể được giải quyết*

d) Detailed planning of the user stories for the next iteration<br>
*Lập kế hoạch chi tiết cho các user story của iteration tiếp theo*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-2.1.6

c) is correct: syllabus 2.1.6 lists improved quality of the test basis (for example deficiencies in requirements being raised and resolved) as a typical benefit of retrospectives for testing.<br>
*c) đúng: syllabus 2.1.6 liệt kê cải thiện chất lượng test basis (vd thiếu sót trong requirement được nêu ra và giải quyết) là lợi ích điển hình của retrospective cho testing.*

a) is wrong: a retrospective is a meeting of project members about the process; end users usually do not attend, and product feedback is not its purpose.<br>
*a) sai: retro là buổi của thành viên dự án về quy trình; end user thường không tham gia, phản hồi sản phẩm không phải mục đích.*

b) is wrong: a retrospective is not meant to blame individuals.<br>
*b) sai: retro không nhằm quy lỗi cá nhân.*

d) is wrong: planning stories for the next iteration is iteration planning, not a retrospective.<br>
*d) sai: lập kế hoạch story cho iteration sau là iteration planning, không phải retrospective.*

Tip: retrospective benefits are always about **the process and the team**: effectiveness, efficiency, testware, team bonding, test basis, dev–test collaboration.<br>
*Mẹo: lợi ích retro luôn về **quy trình và đội**: effectiveness, efficiency, testware, gắn kết, test basis, cộng tác dev–test.*

Nguồn: CTFL v4.0.1, mục 2.1.6
</details>

**Câu 12** · K2 · FL-2.1.6

A team holds a retrospective at the end of each iteration. The same test environment problems are raised every time, and improvement actions are agreed, but the problems keep recurring.<br>
*Một nhóm tổ chức retrospective vào cuối mỗi iteration. Lần nào cũng nêu ra cùng các vấn đề về môi trường test, các hành động cải tiến đã được thống nhất, nhưng các vấn đề vẫn lặp lại.*

Based on the syllabus, what is the MOST likely cause?<br>
*Dựa trên syllabus, nguyên nhân nào có NHIỀU KHẢ NĂNG NHẤT?*

a) The recommended improvements are not being followed up<br>
*Các cải tiến được đề xuất không được theo dõi thực hiện (follow up)*

b) The retrospectives are held too often<br>
*Retrospective được tổ chức quá thường xuyên*

c) Developers and business analysts participate, not only testers<br>
*Developer và business analyst cùng tham gia, không chỉ có tester*

d) The results are recorded in the test completion report<br>
*Kết quả được ghi vào test completion report*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-2.1.6

a) is correct: syllabus 2.1.6 stresses that retrospectives are critical for continuous improvement and that the recommended improvements must be followed up; agreed improvements with recurring problems show that the follow-up is missing.<br>
*a) đúng: syllabus 2.1.6 nhấn mạnh retrospective rất quan trọng cho cải tiến liên tục và các cải tiến đề xuất phải được theo dõi thực hiện; cải tiến đã thống nhất mà vấn đề vẫn lặp lại cho thấy khâu theo dõi bị bỏ.*

b) is wrong: the syllabus does not name frequency as a cause of failure; a retrospective at the end of each iteration is normal.<br>
*b) sai: syllabus không nói tổ chức thường xuyên là nguyên nhân thất bại; retro cuối mỗi iteration là bình thường.*

c) is wrong: the syllabus says participants include not only testers but also developers, architects, the product owner and business analysts; this is the right practice.<br>
*c) sai: syllabus nói người tham gia không chỉ tester mà cả developer, architect, PO, BA; đây là cách làm đúng.*

d) is wrong: recording the results in the test completion report is the right practice according to the syllabus.<br>
*d) sai: ghi kết quả vào test completion report là cách làm đúng theo syllabus.*

Tip: an option that correctly describes something the syllabus recommends cannot be the "cause of failure".<br>
*Mẹo: phương án mô tả đúng một điều syllabus khuyến nghị không thể là "nguyên nhân thất bại".*

Nguồn: CTFL v4.0.1, mục 2.1.6
</details>

### FL-2.2.1 (K2) Distinguish the different test levels — Phân biệt các test level

**Tóm tắt 30 giây**

- 5 level: component → component integration → system → system integration → acceptance.
- Phân biệt bằng: test object, test objectives, test basis, defects và failures, approach và responsibilities.
- "Integration" có hai nghĩa: giữa component trong hệ thống, hoặc giữa hệ thống với hệ thống / dịch vụ ngoài.

```mermaid
flowchart LR
    CT["Component testing: component riêng lẻ, developer"] --> CIT["Component integration testing: giao tiếp giữa component"]
    CIT --> ST["System testing: toàn hệ thống, functional end-to-end và non-functional"]
    ST --> SIT["System integration testing: giao tiếp với hệ thống, dịch vụ ngoài"]
    SIT --> AT["Acceptance testing: validation, sẵn sàng triển khai, người dùng dự kiến"]
```

Thứ tự trong sơ đồ là phạm vi tăng dần; thực tế các level có thể chồng lấn thời gian (mục 2.2).

**Lý thuyết** (theo syllabus mục 2.2 và 2.2.1)

- Test level là nhóm hoạt động test được tổ chức, quản lý cùng nhau; mỗi level là một instance của test process, gắn với một giai đoạn phát triển, từ component tới toàn hệ thống hoặc system of systems.
- Mô hình sequential: exit criteria của level này thường là một phần entry criteria của level sau; ở mô hình iterative có thể không như vậy; các level có thể chồng lấn thời gian.
- 5 test level:

| Test level | Tập trung vào | Ghi chú theo syllabus |
|---|---|---|
| Component testing (unit testing) | Component riêng lẻ | Cần test harness hoặc unit test framework; thường do developer làm trong môi trường dev |
| Component integration testing (unit integration testing) | Giao tiếp, tương tác giữa các component | Phụ thuộc chiến lược tích hợp: bottom-up, top-down, big-bang |
| System testing | Hành vi, năng lực của toàn hệ thống | Functional end-to-end và non-functional; một số đặc tính (vd usability) nên test trên hệ thống đầy đủ, môi trường đại diện; có thể dùng simulation cho sub-system; có thể do đội test độc lập làm; dựa trên đặc tả hệ thống |
| System integration testing | Giao tiếp giữa hệ thống đang test với hệ thống khác, dịch vụ ngoài | Cần môi trường test giống môi trường vận hành |
| Acceptance testing | Validation, chứng minh sẵn sàng triển khai (đáp ứng nhu cầu nghiệp vụ người dùng) | Lý tưởng do người dùng dự kiến làm; dạng chính: UAT, operational, contractual, regulatory, alpha, beta |

- Thuộc tính phân biệt các level (danh sách không đầy đủ): test object, test objectives, test basis, defects và failures, approach và responsibilities.

**Giải thích và ví dụ**

- Hệ thống bán hàng online tự đặt:
  - component: hàm tính giảm giá trả đúng 10 % (dev viết unit test);
  - component integration: module giỏ hàng gọi module giảm giá truyền đúng tham số;
  - system: luồng đặt hàng end-to-end, thời gian tải trang, bảo mật đăng nhập;
  - system integration: hệ thống gọi cổng thanh toán và API đơn vị vận chuyển;
  - acceptance: chủ shop dùng thử và xác nhận đủ dùng để bán hàng thật.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Dự án Việt Nam hay dùng chữ SIT cho cả component integration lẫn system integration, và UAT cho acceptance; cần hỏi rõ phạm vi khi đọc kế hoạch.
> - Đội Agile thường gộp system test vào trong sprint, còn system integration với đối tác làm ở giai đoạn riêng.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Bỏ component integration testing, đẩy hết sang system test, lỗi giao tiếp giữa service rất khó tìm nguyên nhân.

**Lưu ý khi thi**

- Từ khóa → level (mục 2.2.1):
  - "in isolation", "unit", "logic in code" → component;
  - "interfaces between components" → component integration;
  - "end-to-end", "whole system", "independent test team", "system specification" → system;
  - "external systems / services", "other systems" → system integration;
  - "validation", "business needs", "users", "readiness for deployment" → acceptance.
- Cẩn thận "integration" có hai level: giữa component trong một hệ thống, hay giữa hệ thống với hệ thống khác.
- Đi thi chọn theo tên của syllabus, không theo cách gọi SIT / UAT của dự án.
- Beta test là một dạng acceptance testing; tương tác UI ↔ database là component integration (đề mẫu B câu 13).

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 13, B câu 13, C câu 13; dạng hay gặp: ghép loại failure / mô tả với test level, chọn việc có khả năng thuộc một level nhất, hoặc mô tả đặc điểm rồi hỏi level.

**Câu 13** · K2 · FL-2.2.1

A tester checks that an online shop correctly sends order data to, and receives tracking numbers from, the web service of an external delivery company.<br>
*Một tester kiểm tra rằng một cửa hàng trực tuyến gửi đúng dữ liệu đơn hàng tới, và nhận mã vận đơn từ, web service của một công ty giao hàng bên ngoài.*

Which test level is this MOST likely?<br>
*Đây có NHIỀU KHẢ NĂNG NHẤT là test level nào?*

a) System testing<br>
*System testing*

b) Acceptance testing<br>
*Acceptance testing*

c) Component integration testing<br>
*Component integration testing*

d) System integration testing<br>
*System integration testing*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-2.2.1

d) is correct: system integration testing focuses on the interfaces of the system under test with other systems and external services (syllabus 2.2.1).<br>
*d) đúng: system integration testing tập trung vào giao tiếp giữa hệ thống đang test với hệ thống khác và dịch vụ bên ngoài (syllabus 2.2.1).*

a) is wrong: system testing focuses on the behavior and capabilities of the system itself; interfaces with external services belong to a separate level.<br>
*a) sai: system testing tập trung vào hành vi, năng lực của chính hệ thống; giao tiếp với dịch vụ ngoài thuộc level riêng.*

b) is wrong: there is no sign of validation with users or of readiness for deployment.<br>
*b) sai: không có dấu hiệu validation với người dùng hay sẵn sàng triển khai.*

c) is wrong: component integration covers the interfaces between components **inside** one system.<br>
*c) sai: component integration là giao tiếp giữa các component **bên trong** một hệ thống.*

Tip: "external service / other system" → system integration; "between components / modules" → component integration.<br>
*Mẹo: "external service / other system" → system integration; "between components / modules" → component integration.*

Nguồn: CTFL v4.0.1, mục 2.2.1
</details>

**Câu 14** · K2 · FL-2.2.1

Which descriptions (1-4) fit which test levels (A-D) BEST?<br>
*Các mô tả (1-4) nào phù hợp NHẤT với các test level (A-D) nào?*

1. Testing performed in isolation, usually with a unit test framework, in the development environment<br>
   *Test được thực hiện riêng lẻ (in isolation), thường dùng unit test framework, trong môi trường phát triển*

2. Testing of interactions between modules, heavily dependent on whether a bottom-up or top-down strategy is used<br>
   *Test tương tác giữa các module, phụ thuộc nhiều vào việc dùng chiến lược bottom-up hay top-down*

3. Testing of end-to-end tasks and non-functional characteristics of the complete system, often by an independent test team<br>
   *Test các tác vụ end-to-end và các đặc tính non-functional của toàn bộ hệ thống, thường do một nhóm test độc lập thực hiện*

4. Testing performed ideally by the intended users, to show that the system is ready for deployment<br>
   *Test lý tưởng là do chính người dùng dự kiến thực hiện, để chứng minh hệ thống sẵn sàng triển khai*

A. Acceptance testing<br>
*A. Acceptance testing*

B. Component testing<br>
*B. Component testing*

C. System testing<br>
*C. System testing*

D. Component integration testing<br>
*D. Component integration testing*

a) 1B, 2C, 3D, 4A<br>
*1B, 2C, 3D, 4A*

b) 1B, 2D, 3C, 4A<br>
*1B, 2D, 3C, 4A*

c) 1D, 2B, 3C, 4A<br>
*1D, 2B, 3C, 4A*

d) 1B, 2D, 3A, 4C<br>
*1B, 2D, 3A, 4C*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-2.2.1

b) is correct (syllabus 2.2.1):<br>
*b) đúng (syllabus 2.2.1):*

1 → component testing: tested in isolation, needs a unit test framework, usually done by developers in the development environment.<br>
*1 → component testing: test riêng lẻ, cần unit test framework, thường do developer làm trong môi trường dev.*

2 → component integration testing: interactions between components, depends on the integration strategy (bottom-up, top-down, big-bang).<br>
*2 → component integration testing: tương tác giữa component, phụ thuộc chiến lược tích hợp bottom-up, top-down, big-bang.*

3 → system testing: end-to-end and non-functional on the whole system, may be done by an independent test team.<br>
*3 → system testing: end-to-end và non-functional trên toàn hệ thống, có thể do đội test độc lập.*

4 → acceptance testing: ideally done by the intended users, shows readiness for deployment.<br>
*4 → acceptance testing: lý tưởng do người dùng dự kiến làm, chứng minh sẵn sàng triển khai.*

a) is wrong: it assigns 2 to system testing and 3 to component integration testing.<br>
*a) sai: gán 2 cho system, 3 cho component integration.*

c) is wrong: it swaps 1 and 2.<br>
*c) sai: đảo 1 và 2.*

d) is wrong: it swaps 3 and 4.<br>
*d) sai: đảo 3 và 4.*

Tip: lock in the surest pair first (4A: "intended users"), then 1B ("isolation"); only one option remains.<br>
*Mẹo: chốt cặp chắc nhất trước (4A: "intended users"), rồi tới 1B ("isolation"); còn lại chỉ một phương án.*

Nguồn: CTFL v4.0.1, mục 2.2.1
</details>

### FL-2.2.2 (K2) Distinguish the different test types — Phân biệt các test type

**Tóm tắt 30 giây**

- 4 test type: functional ("what"), non-functional ("how well"), black-box (từ đặc tả), white-box (từ cấu trúc).
- Non-functional theo ISO/IEC 25010: performance efficiency, compatibility, usability, reliability, security, maintainability, portability, safety.
- Cả 4 type áp dụng được ở mọi test level, trọng tâm khác nhau.

**Lý thuyết** (theo syllabus mục 2.2.2)

- Test type là nhóm hoạt động test gắn với đặc tính chất lượng cụ thể; phần lớn làm được ở mọi test level.
- 4 test type:

| Test type | Ý chính | Mục tiêu chính |
|---|---|---|
| Functional testing | Đánh giá các chức năng component / hệ thống phải làm ("what") | Functional completeness, functional correctness, functional appropriateness |
| Non-functional testing | Đánh giá thuộc tính ngoài chức năng ("how well") | Kiểm các đặc tính chất lượng non-functional |
| Black-box testing | Specification-based, lấy test từ tài liệu không liên quan cấu trúc bên trong | Kiểm hành vi so với đặc tả |
| White-box testing | Structure-based, lấy test từ cấu trúc bên trong (code, kiến trúc, work flow, data flow) | Bao phủ cấu trúc tới mức chấp nhận được |

- Đặc tính non-functional theo ISO/IEC 25010:
  - performance efficiency;
  - compatibility;
  - usability (còn gọi interaction capability);
  - reliability;
  - security;
  - maintainability;
  - portability (còn gọi flexibility);
  - safety.
- Non-functional testing đôi khi nên làm sớm (trong review, component testing); nhiều non-functional test dựng từ functional test nhưng kiểm thêm ràng buộc non-functional (vd chạy trong thời gian quy định, chạy được trên nền tảng mới).
- Phát hiện defect non-functional muộn có thể đe dọa nghiêm trọng dự án; đôi khi cần môi trường rất riêng (vd usability lab).
- Cả 4 test type áp dụng được ở mọi test level, trọng tâm khác nhau theo level.

**Test level × test type** (ví dụ tự đặt cho hệ thống bán hàng online; mỗi ô là một ví dụ, không phải quy định của syllabus)

| Test level | Functional | Non-functional | Black-box | White-box |
|---|---|---|---|---|
| Component | Hàm giảm giá trả đúng 10 % | Hàm giảm giá chạy dưới 5 ms | Test hàm giảm giá theo đặc tả quy tắc giảm giá | Đạt 100 % branch coverage của hàm giảm giá |
| Component integration | Giỏ hàng gửi đúng tham số cho module giảm giá | Thời gian phản hồi giữa hai service | Test theo đặc tả interface | Bao phủ mọi lời gọi giữa hai module |
| System | Luồng đặt hàng end-to-end | Tải trang chủ dưới 2 giây với 1.000 người dùng | Test theo đặc tả hệ thống | Bao phủ các bước của work flow đặt hàng |
| System integration | Gửi đơn sang API vận chuyển, nhận mã vận đơn | Hệ thống vẫn chạy khi API vận chuyển chậm | Test theo đặc tả API của đối tác | Bao phủ các luồng dữ liệu giữa hai hệ thống |
| Acceptance | Chủ shop xác nhận đủ chức năng bán hàng | Usability với người dùng thật | Test theo acceptance criteria | Bao phủ các quy trình nghiệp vụ (work flow) |

**Giải thích và ví dụ**

- Hàm sắp xếp danh sách sản phẩm:
  - sắp đúng thứ tự giá tăng dần → functional (correctness);
  - sắp 10.000 sản phẩm trong dưới 1 giây → non-functional (performance efficiency);
  - dễ đổi từ tăng dần sang giảm dần → non-functional (maintainability);
  - chạy đúng khi chuyển từ 32-bit sang 64-bit → non-functional (portability);
  - thiết kế test để chạy qua mọi nhánh if trong hàm → white-box.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Performance test dùng k6, JMeter; security dùng OWASP ZAP; accessibility (một phần usability) dùng axe.
> - Thường viết functional test trước, rồi tái dùng kịch bản đó cho load test.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Non-functional bị bỏ tới tuần trước go-live, phát hiện hệ thống chịu tải kém, phải lùi ngày release.

**Lưu ý khi thi**

- Yêu cầu do khách hàng đưa ra không tự động là functional; xét nội dung: đo "tốt đến đâu" (thời gian, tải, dễ dùng…) là non-functional (giải thích đề mẫu A câu bổ sung A9).
- Black-box ↔ specification; white-box ↔ structure (mục 2.2.2).
- Test type không gắn với level cố định: non-functional có thể làm ở component level, white-box có thể làm ở system level (mục 2.2.2).
- Thuộc 8 đặc tính non-functional và hai tên gọi khác (interaction capability, flexibility).
- "White-box vì cần biết cấu trúc để đo thời gian" là nhiễu: đo thời gian là non-functional (đề mẫu A câu bổ sung A9).

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: D câu 13, A câu bổ sung A9; dạng hay gặp: cho vài test của cùng một chức năng, chọn test thuộc functional (hoặc non-functional), hoặc cho một yêu cầu đo lường rồi hỏi test type.

**Câu 15** · K2 · FL-2.2.2

A mobile banking application is being tested.<br>
*Một ứng dụng mobile banking đang được test.*

Which of the following is an example of non-functional testing?<br>
*Điều nào sau đây là ví dụ của non-functional testing?*

a) Checking that a transfer debits the correct amount from the source account<br>
*Kiểm tra rằng một lệnh chuyển tiền trừ đúng số tiền từ tài khoản nguồn*

b) Checking that the transfer screen rejects amounts above the daily limit<br>
*Kiểm tra rằng màn hình chuyển tiền từ chối số tiền vượt hạn mức trong ngày*

c) Checking that the application still works correctly after being installed on a new version of the mobile operating system<br>
*Kiểm tra rằng ứng dụng vẫn chạy đúng sau khi được cài trên phiên bản mới của hệ điều hành mobile*

d) Designing tests so that every branch in the fee calculation function is executed<br>
*Thiết kế test sao cho mọi nhánh (branch) trong hàm tính phí đều được thực thi*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-2.2.2

c) is correct: running on a new platform is the portability (flexibility) characteristic of ISO/IEC 25010, that is, non-functional; syllabus 2.2.2 uses exactly "function can be ported to a new platform" as an example of non-functional testing built from a functional test.<br>
*c) đúng: chạy được trên nền tảng mới là đặc tính portability (flexibility) theo ISO/IEC 25010, tức non-functional; syllabus 2.2.2 lấy chính "function can be ported to a new platform" làm ví dụ non-functional dựng từ functional test.*

a) is wrong: debiting the correct amount is functional correctness.<br>
*a) sai: trừ đúng số tiền là functional correctness.*

b) is wrong: rejecting amounts above the limit is a business rule, functional.<br>
*b) sai: từ chối số tiền vượt hạn mức là quy tắc nghiệp vụ, functional.*

d) is wrong: designing tests from the branches in the code is white-box testing, not non-functional.<br>
*d) sai: thiết kế test theo nhánh trong code là white-box testing, không phải non-functional.*

Tip: ask "does this test check **what** the system does, or **how well / under which conditions** it does it?"; the second is non-functional.<br>
*Mẹo: hỏi "test này kiểm hệ thống làm **gì** hay làm **tốt đến đâu / trong điều kiện nào**?"; vế sau là non-functional.*

Nguồn: CTFL v4.0.1, mục 2.2.2
</details>

**Câu 16** · K2 · FL-2.2.2

Which of the following statements about test types is TRUE?<br>
*Phát biểu nào sau đây về các test type là ĐÚNG?*

a) White-box testing can only be performed at the component test level<br>
*White-box testing chỉ có thể được thực hiện ở test level component*

b) All four test types can be applied at all test levels, although the focus is different at each level<br>
*Cả bốn test type đều có thể áp dụng ở mọi test level, dù trọng tâm ở mỗi level khác nhau*

c) Black-box testing derives tests from the internal structure of the test object<br>
*Black-box testing lấy test ra từ cấu trúc bên trong của test object*

d) Non-functional testing should always be postponed until system testing<br>
*Non-functional testing luôn nên hoãn tới system testing*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-2.2.2

b) is correct: syllabus 2.2.2 says all four test types can be applied at all test levels, with a different focus at each level.<br>
*b) đúng: syllabus 2.2.2 nói cả bốn test type đều áp dụng được ở mọi test level, trọng tâm mỗi level khác nhau.*

a) is wrong: white-box testing is based on structures such as code, architecture, work flows and data flows; it can be used at all levels.<br>
*a) sai: white-box dựa trên cấu trúc như code, kiến trúc, work flow, data flow; dùng được ở mọi level.*

c) is wrong: that is white-box; black-box testing is specification-based.<br>
*c) sai: đó là white-box; black-box là specification-based.*

d) is wrong: the syllabus says non-functional testing should sometimes start early (reviews, component testing), and late discovery of non-functional defects can threaten a project.<br>
*d) sai: syllabus nói non-functional đôi khi nên bắt đầu sớm (review, component testing), và phát hiện defect non-functional muộn có thể đe dọa dự án.*

Tip: "only at level X" for a test type is almost always wrong.<br>
*Mẹo: "only at level X" cho test type gần như luôn sai.*

Nguồn: CTFL v4.0.1, mục 2.2.2
</details>

### FL-2.2.3 (K2) Distinguish confirmation testing from regression testing — Confirmation testing và regression testing

**Tóm tắt 30 giây**

- Confirmation: xác nhận defect gốc đã được sửa; regression: xác nhận thay đổi (kể cả bản sửa) không gây hậu quả xấu.
- Thứ tự hợp lý: confirmation trước, regression sau; impact analysis giúp chọn phạm vi regression.
- Bài bảng lịch sử chạy: lần trước test đó fail → lần này là confirmation; lần trước pass → regression.

```mermaid
flowchart TD
    CH["Có thay đổi: sửa defect hoặc thêm tính năng"] --> Q["Lần chạy trước của chính test này?"]
    Q -->|"Fail"| CF["Confirmation testing: kiểm bản sửa"]
    Q -->|"Pass"| RG["Regression testing: kiểm không bị hỏng"]
    CF --> IA["Impact analysis chọn phạm vi regression"]
    IA --> RG
```

**Lý thuyết** (theo syllabus mục 2.2.3)

- Thay đổi (thêm tính năng hoặc sửa defect) thì cần cả confirmation testing và regression testing.
- Confirmation testing: xác nhận defect gốc đã được sửa thành công; tùy rủi ro có thể:
  - chạy lại mọi test đã fail do defect đó;
  - thêm test mới cho phần code thay đổi để sửa defect;
  - khi thiếu thời gian, tiền: chỉ chạy lại các bước tái hiện failure và kiểm failure không còn.
- Regression testing: xác nhận thay đổi (kể cả bản sửa đã qua confirmation testing) không gây hậu quả xấu; hậu quả có thể ở cùng component, component khác cùng hệ thống, hoặc hệ thống kết nối; có thể liên quan cả môi trường.
- Nên làm impact analysis trước để xác định phạm vi regression.
- Regression suite chạy nhiều lần và tăng dần theo iteration, release, nên rất hợp để automation; automation nên bắt đầu sớm; với CI (vd trong DevOps) nên có automated regression test, có thể ở nhiều level.
- Confirmation và/hoặc regression testing cần ở mọi test level có sửa defect hoặc thay đổi.

| | Confirmation testing | Regression testing |
|---|---|---|
| Câu hỏi trả lời | Defect gốc đã được sửa chưa? | Thay đổi có làm hỏng chỗ khác không? |
| Kích hoạt bởi | Bản sửa defect | Mọi thay đổi: sửa defect, thêm tính năng, đổi môi trường |
| Phạm vi | Test từng fail do defect đó, test mới cho phần sửa | Phần không đổi: cùng component, component khác, hệ thống kết nối, môi trường |
| Automation | Gắn với một defect cụ thể | Rất hợp để automation |

**Giải thích và ví dụ**

- Bài mẫu tự đặt (cách đọc bảng lịch sử chạy test):

| Test case | Lần chạy 1 (bản v1) | Lần chạy 2 (bản v2) | Lần chạy 3 (bản v3) |
|---|---|---|---|
| TC-A | (1) Pass | (4) Fail | (7) Pass |
| TC-B | (2) Fail | (5) Pass | (8) Pass |
| TC-C | (3) Pass | (6) Pass | (9) Pass |

- Quy tắc: một lần chạy là confirmation test nếu test đó fail ở lần trước (đang kiểm bản sửa); là regression test nếu test đó pass ở lần trước (đang kiểm không bị hỏng).
- Bước 1: lần chạy 1 là lần đầu, chưa phải confirmation hay regression.
- Bước 2: ở lần 2, TC-B fail ở lần 1 → (5) là confirmation; TC-A, TC-C pass ở lần 1 → (4), (6) là regression.
- Bước 3: ở lần 3, TC-A fail ở lần 2 → (7) là confirmation; TC-B, TC-C pass ở lần 2 → (8), (9) là regression.
- Kết quả: confirmation = 5, 7; regression = 4, 6, 8, 9.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Bug "Ready for retest": tester chạy lại các bước trong bug report (confirmation), sau đó chạy bộ regression tự động liên quan module đó.
> - Gắn test tự động mới cho mỗi bug đã sửa để nó trở thành một phần regression suite.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Chỉ retest đúng bug rồi release, không regression, bản sửa làm hỏng chức năng bên cạnh.
> - Regression suite phình to, chạy hàng giờ, không ai dọn.

**Lưu ý khi thi**

- Thứ tự hợp lý: confirmation trước, regression sau (giải thích đề mẫu C câu 14; mục 2.2.3 nói regression cả với bản sửa đã qua confirmation).
- Regression cần cả khi thêm tính năng, không chỉ khi sửa defect (mục 2.2.3).
- Regression là rất hợp để automation; confirmation thì gắn với một defect cụ thể.
- Bài bảng lịch sử: xem kết quả lần chạy trước của chính test đó (fail → confirmation, pass → regression); test fail hai lần liên tiếp thì lần chạy sau vẫn là confirmation (giải thích đề mẫu A câu 14).
- Nhiễu hay gặp: "số confirmation test giảm dần", "regression kiểm môi trường không đổi" (đề mẫu B câu 14).

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 14, B câu 14, C câu 14; dạng hay gặp: bảng lịch sử chạy nhiều phiên bản, hỏi lần nào là regression / confirmation; chọn phát biểu đúng; hoặc tình huống sửa lỗi hỏi cần test gì, theo thứ tự nào.

**Câu 17** · K2 · FL-2.2.3

A tester runs four test cases on three consecutive versions of a system. After each test run, the developers fix all defects that caused failures and deliver a new version. The results are:<br>
*Một tester chạy bốn test case trên ba phiên bản liên tiếp của một hệ thống. Sau mỗi lần chạy, developer sửa mọi defect gây ra failure và giao một phiên bản mới. Kết quả như sau:*

| Test case | Run 1 (v1) | Run 2 (v2) | Run 3 (v3) |
|---|---|---|---|
| TC1 | (1) Passed | (5) Passed | (9) Failed |
| TC2 | (2) Failed | (6) Failed | (10) Passed |
| TC3 | (3) Failed | (7) Passed | (11) Passed |
| TC4 | (4) Passed | (8) Failed | (12) Passed |

Which of the executions are confirmation tests?<br>
*Những lần thực thi nào là confirmation test?*

a) 7, 10, 12<br>
*7, 10, 12*

b) 6, 8, 9<br>
*6, 8, 9*

c) 5, 8, 9, 11<br>
*5, 8, 9, 11*

d) 6, 7, 10, 12<br>
*6, 7, 10, 12*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-2.2.3

Step-by-step solution (syllabus 2.2.3):<br>
*Cách giải từng bước (syllabus 2.2.3):*

Run 1 is the first run: (1)–(4) are neither confirmation nor regression.<br>
*Run 1 là lần đầu: (1)–(4) chưa phải confirmation hay regression.*

Run 2: TC2 and TC3 failed in run 1 → (6), (7) are confirmation; TC1 and TC4 passed in run 1 → (5), (8) are regression.<br>
*Run 2: TC2, TC3 fail ở run 1 → (6), (7) là confirmation; TC1, TC4 pass ở run 1 → (5), (8) là regression.*

Run 3: TC2 (6) and TC4 (8) failed in run 2 → (10), (12) are confirmation; TC1 (5) and TC3 (7) passed in run 2 → (9), (11) are regression.<br>
*Run 3: TC2 (6) và TC4 (8) fail ở run 2 → (10), (12) là confirmation; TC1 (5) và TC3 (7) pass ở run 2 → (9), (11) là regression.*

Confirmation = 6, 7, 10, 12; regression = 5, 8, 9, 11.<br>
*Confirmation = 6, 7, 10, 12; regression = 5, 8, 9, 11.*

a) is wrong: it misses (6); TC2 failed in run 1, so (6) is a confirmation test even though it failed again (the fix did not work).<br>
*a) sai: bỏ sót (6); TC2 fail ở run 1 nên (6) là confirmation dù nó lại fail (bản sửa chưa thành công).*

b) is wrong: these are the **failed** executions in runs 2 and 3, that is, it uses the result of the execution itself instead of the previous result; (8) and (9) are regression tests that detected regressions.<br>
*b) sai: đây là các lần chạy **bị fail** ở run 2 và 3, tức lấy theo kết quả của chính lần chạy thay vì kết quả lần trước; (8) và (9) là regression test phát hiện được lỗi hồi quy.*

c) is wrong: this is the regression set.<br>
*c) sai: đây là tập regression.*

Tip: the test type is decided by the **previous result**, not this result; check the total: 4 confirmation + 4 regression = 8 executions in runs 2 and 3.<br>
*Mẹo: loại test được quyết định bởi **kết quả lần trước**, không phải kết quả lần này; kiểm tra lại tổng: 4 confirmation + 4 regression = 8 lần chạy ở run 2 và 3.*

Nguồn: CTFL v4.0.1, mục 2.2.3
</details>

**Câu 18** · K2 · FL-2.2.3

A defect in the discount calculation of an online shop has been fixed, and a new version has been delivered.<br>
*Một defect trong phần tính giảm giá của một cửa hàng trực tuyến đã được sửa, và một phiên bản mới đã được giao.*

Which of the following is the BEST testing approach for this version?<br>
*Cách test nào sau đây là TỐT NHẤT cho phiên bản này?*

a) First perform confirmation testing of the fix, then perform regression testing in the areas identified by impact analysis<br>
*Trước tiên thực hiện confirmation testing cho bản sửa, sau đó thực hiện regression testing ở những vùng được xác định qua impact analysis*

b) Perform only regression testing, because the fix has already been reviewed by another developer<br>
*Chỉ thực hiện regression testing, vì bản sửa đã được một developer khác review*

c) Perform regression testing first, and perform confirmation testing only if all regression tests pass<br>
*Thực hiện regression testing trước, và chỉ thực hiện confirmation testing nếu mọi regression test đều pass*

d) Perform only confirmation testing, because regression testing is needed only when new features are added<br>
*Chỉ thực hiện confirmation testing, vì regression testing chỉ cần khi thêm tính năng mới*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-2.2.3

a) is correct: syllabus 2.2.3: confirmation testing confirms that the original defect has been fixed; regression testing confirms that the change, **including a fix that has already been confirmation tested**, has caused no adverse consequences; impact analysis should be done first to define the scope of regression testing.<br>
*a) đúng: syllabus 2.2.3: confirmation testing xác nhận defect gốc đã sửa; regression testing xác nhận thay đổi, **kể cả bản sửa đã qua confirmation testing**, không gây hậu quả xấu; nên làm impact analysis trước để xác định phạm vi regression.*

b) is wrong: a code review does not replace confirmation testing; it must be confirmed that the failure no longer occurs.<br>
*b) sai: review code không thay thế confirmation testing; cần xác nhận failure không còn.*

c) is wrong: the order is reversed; running regression tests on a fix that has not been confirmed is wasteful.<br>
*c) sai: thứ tự ngược; chưa xác nhận bản sửa đúng thì chạy regression trên bản sửa sai là lãng phí.*

d) is wrong: regression testing is needed for every change, both defect fixes and new features.<br>
*d) sai: regression cần với mọi thay đổi, cả sửa defect lẫn thêm tính năng.*

Tip: "confirmation → impact analysis → regression" is the standard sequence after each fix.<br>
*Mẹo: "confirmation → impact analysis → regression" là chuỗi chuẩn sau mỗi bản sửa.*

Nguồn: CTFL v4.0.1, mục 2.2.3
</details>

### FL-2.3.1 (K2) Summarize maintenance testing and its triggers — Maintenance testing và trigger

**Tóm tắt 30 giây**

- Maintenance testing = test thay đổi trên hệ thống **đang vận hành**: kiểm thay đổi thành công + regression phần không đổi.
- Ba nhóm trigger: modification (cải tiến, sửa lỗi, hot fix), upgrade / migration môi trường vận hành, retirement.
- Phạm vi phụ thuộc: mức rủi ro của thay đổi, kích thước hệ thống, kích thước thay đổi.

```mermaid
flowchart TB
    OPS["Hệ thống đang vận hành"] --> M["Modification: cải tiến theo release, sửa lỗi, hot fix"]
    OPS --> U["Upgrade / migration môi trường vận hành"]
    OPS --> R["Retirement: hết vòng đời"]
    M --> T1["Test thay đổi + regression phần không đổi"]
    U --> T2["Test môi trường mới, phần mềm thay đổi, data conversion"]
    R --> T3["Test data archiving, restore và retrieval"]
```

**Lý thuyết** (theo syllabus mục 2.3)

- Maintenance có nhiều loại: corrective, adaptive (theo thay đổi môi trường), cải thiện performance hoặc maintainability (xem ISO/IEC 14764); gồm release có kế hoạch và không có kế hoạch (hot fix).
- Impact analysis có thể làm trước khi thay đổi, để quyết định có nên thay đổi dựa trên hệ quả với phần khác.
- Test thay đổi trên hệ thống đang vận hành gồm: đánh giá thay đổi đã triển khai thành công, và kiểm regression ở phần không đổi (thường là phần lớn hệ thống).
- Phạm vi maintenance testing phụ thuộc:
  - mức rủi ro của thay đổi;
  - kích thước hệ thống hiện có;
  - kích thước thay đổi.
- Trigger của maintenance và maintenance testing:
  - modifications: cải tiến có kế hoạch (theo release), sửa lỗi, hot fix;
  - upgrades hoặc migrations của môi trường vận hành: chuyển nền tảng (test môi trường mới và phần mềm thay đổi), chuyển dữ liệu từ ứng dụng khác (test data conversion);
  - retirement: ứng dụng hết vòng đời; test data archiving nếu cần lưu lâu, test thủ tục restore và retrieval sau archiving.

**Giải thích và ví dụ**

- Modification: app ngân hàng đang chạy, hot fix lỗi tính phí chuyển khoản.
- Upgrade / migration: chuyển database từ Oracle sang PostgreSQL, hoặc từ server riêng lên cloud; cần test chuyển đổi dữ liệu.
- Retirement: tắt hệ thống CRM cũ, phải lưu trữ dữ liệu khách 10 năm theo quy định, test việc truy xuất lại dữ liệu đã lưu.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Hot fix production thường có checklist rút gọn: retest bug, smoke test luồng chính, theo dõi log sau deploy.
> - Nâng cấp hệ điều hành, framework, thư viện cũng hay kéo theo một đợt regression lớn.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Migration dữ liệu chỉ test số lượng bản ghi, không test nội dung (dấu tiếng Việt, định dạng ngày), lỗi phát hiện sau khi tắt hệ thống cũ.

**Lưu ý khi thi**

- Maintenance testing ≠ maintainability testing: một bên là test khi bảo trì hệ thống đang vận hành, một bên là đặc tính chất lượng non-functional (giải thích đề mẫu D câu 14).
- Ba nhóm trigger: modification, upgrade / migration môi trường vận hành, retirement (mục 2.3).
- Phát triển tính năng mới cho hệ thống chưa vận hành không phải maintenance (giải thích đề mẫu D câu 14).
- Chỉ dùng tùy chọn cấu hình có sẵn (vd đổi ngôn ngữ) không phải trigger maintenance (đề mẫu D câu 14).
- Phạm vi phụ thuộc rủi ro, kích thước hệ thống, kích thước thay đổi (mục 2.3).

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: D câu 14, A câu bổ sung A10; dạng hay gặp: chọn trigger có khả năng dẫn tới maintenance testing nhất, hoặc cho tình huống (gỡ tính năng, ngừng hệ thống, chuyển dữ liệu) hỏi loại test.

**Câu 19** · K2 · FL-2.3.1

Which of the following is MOST likely a trigger for maintenance testing?<br>
*Điều nào sau đây có NHIỀU KHẢ NĂNG NHẤT là một trigger của maintenance testing?*

a) The development of the first release of a new system that is not yet in operation<br>
*Việc phát triển bản phát hành đầu tiên của một hệ thống mới chưa đưa vào vận hành*

b) A review of the requirements for a system that is still under development<br>
*Việc review requirement của một hệ thống vẫn đang được phát triển*

c) The migration of the database of a live system to a new cloud platform<br>
*Việc chuyển (migration) cơ sở dữ liệu của một hệ thống đang chạy thật sang một nền tảng cloud mới*

d) Testing how easily the code of a newly developed component can be modified<br>
*Việc test xem code của một component mới phát triển có dễ sửa đổi hay không*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-2.3.1

c) is correct: an upgrade or migration of the operational environment (moving platforms) is a group of maintenance testing triggers; the system is already in operation ("live"), so this is maintenance (syllabus 2.3).<br>
*c) đúng: upgrade hoặc migration của môi trường vận hành (chuyển nền tảng) là một nhóm trigger của maintenance testing; hệ thống đã vận hành ("live") nên đây là maintenance (syllabus 2.3).*

a) is wrong: the system is not yet in operation; developing the first release is not maintenance.<br>
*a) sai: hệ thống chưa vận hành; phát triển release đầu không phải maintenance.*

b) is wrong: reviewing the requirements of a system under development is static testing, unrelated to maintaining an operational system.<br>
*b) sai: review requirement của hệ thống đang phát triển là static testing, không liên quan bảo trì hệ thống vận hành.*

d) is wrong: that is maintainability testing (a non-functional characteristic), a word trap that looks like "maintenance".<br>
*d) sai: đó là maintainability testing (đặc tính non-functional), bẫy chữ giống "maintenance".*

Tip: the keywords "live / in operation / production" + "change / migrate / retire" → maintenance testing.<br>
*Mẹo: chữ khóa "live / in operation / production" + "change / migrate / retire" → maintenance testing.*

Nguồn: CTFL v4.0.1, mục 2.3
</details>

**Câu 20** · K2 · FL-2.3.1

A city plans to retire its old parking permit system, which is currently in operation. The permit records must be kept for seven years after retirement and may occasionally need to be retrieved.<br>
*Một thành phố dự định ngừng (retire) hệ thống cấp phép đỗ xe cũ đang vận hành. Hồ sơ cấp phép phải được lưu giữ bảy năm sau khi ngừng hệ thống và thỉnh thoảng có thể cần truy xuất.*

Which testing is MOST likely needed?<br>
*Việc test nào có NHIỀU KHẢ NĂNG CẦN NHẤT?*

a) Usability testing of the old system's user interface<br>
*Usability testing giao diện người dùng của hệ thống cũ*

b) Testing of data archiving, and of the restore and retrieval procedures<br>
*Test việc lưu trữ dữ liệu (data archiving), và các thủ tục khôi phục (restore) và truy xuất (retrieval)*

c) Component testing of the old system's source code<br>
*Component testing source code của hệ thống cũ*

d) No testing, because a retired system is no longer in operation<br>
*Không test gì, vì hệ thống đã ngừng thì không còn vận hành*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-2.3.1

b) is correct: retirement is a trigger for maintenance testing; when data must be kept for a long time, data archiving must be tested, and restore and retrieval procedures after archiving may also need testing (syllabus 2.3).<br>
*b) đúng: retirement là một trigger của maintenance testing; khi cần lưu dữ liệu lâu phải test data archiving, và có thể cần test thủ tục restore, retrieval sau archiving (syllabus 2.3).*

a) is wrong: the system is being retired; the old user interface is no longer the focus.<br>
*a) sai: hệ thống sắp ngừng, giao diện cũ không còn là trọng tâm.*

c) is wrong: the old system's code is not changing; the risk lies in the archived data.<br>
*c) sai: code của hệ thống cũ không thay đổi; rủi ro nằm ở dữ liệu lưu trữ.*

d) is wrong: retirement is still a trigger for maintenance testing.<br>
*d) sai: retirement vẫn là trigger của maintenance testing.*

Tip: retirement ↔ "archiving, restore, retrieval"; migration ↔ "data conversion".<br>
*Mẹo: retirement ↔ "archiving, restore, retrieval"; migration ↔ "data conversion".*

Nguồn: CTFL v4.0.1, mục 2.3
</details>
