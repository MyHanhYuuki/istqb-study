# Chương 6. Test Tools

Lý thuyết chương 6 của syllabus CTFL v4.0.1: các loại test tool hỗ trợ việc test, lợi ích và risk của test automation.

- **Chứng chỉ**: CTFL v4.0.1
- **Chương**: 6
- **LO**: FL-6.1.1 → FL-6.2.1 (2 LO: K1 1 · K2 1)
- **Loại**: lý thuyết
- **Thời gian**: 20 phút (thời lượng học tối thiểu theo syllabus)
- **Số câu trong đề**: 2 (K1 1 · K2 1 · K3 0) theo Exam Structure Tables v1.21
- **Nguồn**: syllabus v4.0.1 chương 6; đề mẫu A–D

Ghi chú cách trích đề: ở cả 4 đề mẫu, chương 6 là câu 39 (FL-6.1.1) và câu 40 (FL-6.2.1).

## Thuật ngữ cần thuộc

| Thuật ngữ | Nghĩa ngắn | Ghi chú phân biệt |
|---|---|---|
| test automation | glossary ISTQB: "the use of software to perform or support test activities", tức dùng phần mềm để thực hiện hoặc hỗ trợ hoạt động test | keyword duy nhất của chương 6; lợi ích nêu ở 6.2 gồm cả sinh test, tạo test data, báo cáo, không chỉ chạy test |
| test management tool | tool quản lý SDLC, requirement, test, defect, configuration | gom nhiều thứ; "defect management tool" không phải loại riêng trong 6.1 |
| static testing tool | tool hỗ trợ review và static analysis | (6.1) |
| test design and test implementation tool | tool sinh test case, test data, test procedure | data preparation tool thuộc nhóm này (đề mẫu A câu 39) |
| test execution and test coverage tool | tool chạy test tự động và đo coverage | (6.1) |
| non-functional testing tool | tool giúp test non-functional khó hoặc không thể làm tay | ví dụ performance, load (6.1) |
| DevOps tool | tool cho DevOps delivery pipeline, theo dõi workflow, build tự động, CI/CD | (6.1) |
| collaboration tool | tool hỗ trợ giao tiếp | (6.1) |

Ghi chú định nghĩa test automation (đã đối chiếu): syllabus chương 6 không tự định nghĩa thuật ngữ, chỉ liệt kê "test automation" là keyword; định nghĩa trên lấy theo glossary ISTQB (glossary.istqb.org). Ý quan trọng khi thi: automation là "perform **or support**", nên tool sinh test data hay tool báo cáo cũng là test automation, không chỉ tool chạy test.

### FL-6.1.1 (K2) Explain how different types of test tools support testing — Các loại test tool hỗ trợ việc test

Sơ đồ ghép hoạt động test với loại tool (diễn giải: syllabus liệt kê loại tool, không vẽ sơ đồ này; static testing tool dùng được ở nhiều hoạt động, ở đây đặt ở chỗ hay gặp nhất):

```mermaid
flowchart LR
    TP["Test planning, monitoring, control"] --> TM["Test management tools"]
    TA["Review, test analysis"] --> ST["Static testing tools"]
    TD["Test design, test implementation"] --> TDI["Test design and implementation tools"]
    TE["Test execution"] --> TEC["Test execution and coverage tools"]
    TE --> NF["Non-functional testing tools"]
    ALL["Cả quy trình, cả team"] --> DO["DevOps tools"]
    ALL --> CO["Collaboration tools"]
    ALL --> SC["Scalability and deployment standardization tools"]
```

**Lý thuyết** (theo syllabus mục 6.1)

- Test tool hỗ trợ và giúp nhiều hoạt động test dễ hơn. Các loại syllabus liệt kê:

| Loại tool | Hỗ trợ việc gì | Động từ nhận dạng trong đề |
|---|---|---|
| Test management tools | tăng hiệu quả quy trình test bằng cách quản lý SDLC, requirement, test, defect, configuration | manage, organize, track requirements / tests / defects |
| Static testing tools | hỗ trợ review và static analysis | review, analyze code, coding standard |
| Test design and test implementation tools | sinh test case, test data, test procedure | generate, prepare data |
| Test execution and test coverage tools | chạy test tự động, đo coverage | execute, run, measure coverage |
| Non-functional testing tools | test non-functional khó hoặc không thể làm bằng tay | load, performance, security |
| DevOps tools | DevOps delivery pipeline, theo dõi workflow, build tự động, CI/CD | workflow tracking, build, CI/CD |
| Collaboration tools | giao tiếp | communicate |
| Tools supporting scalability and deployment standardization | ví dụ virtual machine, containerization tool | VM, container |
| Bất kỳ tool nào giúp việc test | ví dụ spreadsheet cũng là test tool khi dùng cho việc test | |

**Giải thích và ví dụ** (tên tool cụ thể là kinh nghiệm, syllabus không nêu tên sản phẩm)

| Loại | Ví dụ tool hay gặp |
|---|---|
| Test management | Jira + Xray / Zephyr, TestRail, Azure Test Plans |
| Static testing | ESLint, SonarQube, tool review tài liệu có comment |
| Test design and implementation | tool sinh dữ liệu giả (Faker), tool sinh tổ hợp pairwise |
| Test execution and coverage | Playwright, Selenium, JUnit / pytest, Istanbul / JaCoCo đo coverage |
| Non-functional | JMeter, k6 (performance), OWASP ZAP (security) |
| DevOps | GitHub Actions, Jenkins, GitLab CI |
| Collaboration | Slack, Microsoft Teams, Confluence |
| Scalability, deployment standardization | Docker, Kubernetes, VirtualBox |

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Một project thường kết hợp: Playwright chạy test, GitHub Actions chạy pipeline, Docker dựng môi trường, Jira theo dõi defect, Slack nhận thông báo kết quả.
> - Chọn tool theo nhu cầu, kỹ năng team và môi trường dev, không theo xu hướng.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Một tool đa năng (ví dụ Jira) thuộc nhiều loại cùng lúc: quản lý test, defect, cộng tác; khi đi thi phải chọn theo mô tả chức năng trong đề.

**Lưu ý khi thi**

- Đọc động từ trong đề rồi ghép với cột "hỗ trợ việc gì": quản lý → management; review, phân tích code → static; sinh test, sinh dữ liệu → design and implementation; chạy, đo coverage → execution and coverage; workflow, build, CI/CD → DevOps; giao tiếp → collaboration; VM, container → scalability and deployment standardization.
- Test management tool bao gồm cả defect và configuration, không chỉ test case.
- "Defect management tools" không có trong danh sách 6.1; theo giải thích đề mẫu C câu 39, loại này chỉ quản lý defect, không tổ chức được test case hay configuration, nên là phương án nhiễu.
- Spreadsheet cũng tính là test tool khi dùng cho việc test.
- Tool sinh test data hỗ trợ test design / implementation, không phải test analysis hay test execution (giải thích đề mẫu A câu 39: đây là lúc tạo testware cần cho việc chạy test).

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 39, B câu 39, C câu 39, D câu 39; dạng hay gặp: một tool cụ thể (data preparation) hỗ trợ hoạt động nào, ghép 4 mô tả với 4 loại tool, loại nào tổ chức test case + defect + configuration, nhóm nào giúp test execution nhiều nhất; từ khóa: "which category", "BEST matches", "support", "facilitate".

**Câu 1** · K2 · FL-6.1.1

A team wants every pull request to be tested on an identical, disposable copy of the test environment, so that test results no longer depend on which machine runs the tests and many copies can run in parallel.<br>
*Một nhóm muốn mỗi pull request được test trên một bản sao giống hệt, dùng xong bỏ, của môi trường test, để kết quả test không còn phụ thuộc vào máy nào chạy test và nhiều bản sao có thể chạy song song.*

Which category of test tools BEST supports this need?<br>
*Nhóm công cụ test (test tool) nào hỗ trợ TỐT NHẤT nhu cầu này?*

a) Tools supporting scalability and deployment standardization<br>
*Công cụ hỗ trợ khả năng mở rộng và chuẩn hóa triển khai (scalability and deployment standardization)*

b) Test design and test implementation tools<br>
*Công cụ thiết kế test và triển khai test (test design and test implementation tools)*

c) Test management tools<br>
*Công cụ quản lý test (test management tools)*

d) Non-functional testing tools<br>
*Công cụ kiểm thử phi chức năng (non-functional testing tools)*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-6.1.1

a) is correct: identical, disposable environments that run in parallel are the job of virtual machines and containerization tools, which is the category "tools supporting scalability and deployment standardization" (syllabus 6.1).<br>
*a) đúng: môi trường giống hệt nhau, tạo rồi bỏ, chạy song song là việc của virtual machine và containerization tool, đúng nhóm "tools supporting scalability and deployment standardization" (syllabus 6.1).*

b) is wrong: this category generates test cases, test data and test procedures; it does not set up environments.<br>
*b) sai: nhóm này sinh test case, test data, test procedure; không dựng môi trường.*

c) is wrong: test management tools manage requirements, tests, defects and configuration; they do not create copies of the environment to run on.<br>
*c) sai: test management tool quản lý requirement, test, defect, configuration; không tạo bản sao môi trường để chạy.*

d) is wrong: non-functional tools are used for performance, load and security; the question mentions no non-functional characteristic.<br>
*d) sai: non-functional tool dùng cho performance, load, security; đề không nói tới đặc tính non-functional nào.*

Tip: "identical environment", "virtual machine", "container" → scalability and deployment standardization.<br>
*Mẹo: thấy "identical environment", "virtual machine", "container" → scalability and deployment standardization.*

Nguồn: CTFL v4.0.1, mục 6.1
</details>

**Câu 2** · K2 · FL-6.1.1

Consider the following tool descriptions:<br>
*Xét các mô tả công cụ sau:*

1. Generates sets of test data from a data model and boundary rules<br>
   *Sinh các bộ test data từ một mô hình dữ liệu và các quy tắc biên*

2. Measures which statements were exercised while the automated tests were running<br>
   *Đo những statement nào đã được thực thi trong lúc chạy các automated test*

3. Supports reviewers in logging anomalies in a specification and checks code against coding standards<br>
   *Hỗ trợ reviewer ghi nhận anomaly trong một bản đặc tả và kiểm tra code theo coding standard*

4. Keeps traceability between requirements, test cases, defects and configuration items<br>
   *Duy trì traceability giữa requirement, test case, defect và configuration item*

and the following tool categories:<br>
*và các nhóm công cụ sau:*

A. Test management tools<br>
*A. Công cụ quản lý test (test management tools)*

B. Static testing tools<br>
*B. Công cụ static testing (static testing tools)*

C. Test design and test implementation tools<br>
*C. Công cụ thiết kế test và triển khai test (test design and test implementation tools)*

D. Test execution and test coverage tools<br>
*D. Công cụ thực thi test và đo test coverage (test execution and test coverage tools)*

Which of the following BEST matches the descriptions with the categories?<br>
*Phương án nào sau đây ghép mô tả với nhóm công cụ ĐÚNG NHẤT?*

a) 1D, 2C, 3B, 4A<br>
*1D, 2C, 3B, 4A*

b) 1C, 2B, 3D, 4A<br>
*1C, 2B, 3D, 4A*

c) 1C, 2D, 3B, 4A<br>
*1C, 2D, 3B, 4A*

d) 1C, 2D, 3A, 4B<br>
*1C, 2D, 3A, 4B*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-6.1.1

c) is correct (syllabus 6.1):<br>
*c) đúng (syllabus 6.1):*

1 generates test data → test design and test implementation tools (C).<br>
*1 sinh test data → test design and test implementation tools (C).*

2 measures statement coverage during execution → test execution and test coverage tools (D).<br>
*2 đo statement coverage khi chạy → test execution and test coverage tools (D).*

3 supports reviews and checks coding standards (static analysis) → static testing tools (B).<br>
*3 hỗ trợ review và kiểm coding standard (static analysis) → static testing tools (B).*

4 manages requirements, tests, defects and configuration → test management tools (A).<br>
*4 quản lý requirement, test, defect, configuration → test management tools (A).*

a) is wrong: it swaps 1 and 2; generating data is not running tests, and measuring coverage is not designing tests.<br>
*a) sai: đảo 1 và 2; sinh dữ liệu không phải chạy test, đo coverage không phải thiết kế test.*

b) is wrong: measuring coverage during execution is dynamic, not static; checking coding standards is not running tests.<br>
*b) sai: đo coverage khi chạy là dynamic, không phải static; kiểm coding standard không phải chạy test.*

d) is wrong: it swaps 3 and 4; a test management tool does not do reviews or static analysis.<br>
*d) sai: đảo 3 và 4; test management tool không làm review / static analysis.*

Tip: underline the main verb of each description (generate, measure, review / check standard, keep traceability), then match it to the categories above.<br>
*Mẹo: gạch động từ chính của từng mô tả (generate, measure, review / check standard, keep traceability) rồi ghép theo bảng ở trên.*

Nguồn: CTFL v4.0.1, mục 6.1
</details>

### FL-6.2.1 (K1) Recall the benefits and risks of test automation — Lợi ích và risk của test automation

Bảng đối chiếu nhanh (tóm tắt theo syllabus 6.2, một dòng không nhất thiết là cặp đối nghịch):

| Lợi ích tiềm năng | Risk tiềm năng |
|---|---|
| tiết kiệm thời gian, giảm việc tay lặp lại | kỳ vọng không thực tế về chức năng, độ dễ dùng của tool |
| nhất quán, lặp lại được, tránh lỗi đơn giản của con người | ước lượng sai thời gian, chi phí, effort đưa tool vào và bảo trì script |
| đánh giá khách quan (coverage), số đo quá phức tạp cho con người | dùng tool khi test tay phù hợp hơn |
| dễ có thông tin quản lý và báo cáo test | dựa vào tool quá mức, bỏ qua tư duy phản biện |
| giảm thời gian chạy test, phát hiện defect sớm, ra thị trường nhanh | phụ thuộc vendor (phá sản, ngừng tool, hỗ trợ kém) |
| tester có thêm thời gian thiết kế test mới, sâu hơn | open-source bị bỏ rơi hoặc cần cập nhật quá thường xuyên |
| | tool không tương thích nền tảng phát triển |
| | tool không đáp ứng yêu cầu pháp lý, chuẩn an toàn |

**Lý thuyết** (theo syllabus mục 6.2)

- Chỉ mua tool không đảm bảo thành công; tool mới cần effort để có lợi ích thật và lâu dài (đưa vào dùng, bảo trì, đào tạo); risk cần được phân tích và giảm thiểu.
- Lợi ích tiềm năng:
  - tiết kiệm thời gian nhờ giảm việc tay lặp lại (chạy regression, nhập lại cùng test data, so expected với actual, kiểm coding standard);
  - tránh lỗi đơn giản của con người nhờ nhất quán và lặp lại được (test sinh nhất quán từ requirement, test data tạo có hệ thống, tool chạy test cùng thứ tự, cùng tần suất);
  - đánh giá khách quan hơn (ví dụ coverage) và cung cấp số đo quá phức tạp để con người tự tính;
  - dễ có thông tin hỗ trợ quản lý và báo cáo test (thống kê, biểu đồ, số liệu tổng hợp về tiến độ, tỉ lệ fail, thời gian chạy);
  - giảm thời gian chạy test, giúp phát hiện defect sớm hơn, phản hồi nhanh hơn, ra thị trường nhanh hơn;
  - tester có thêm thời gian thiết kế test mới, sâu hơn, hiệu quả hơn.
- Risk tiềm năng:
  - kỳ vọng không thực tế về lợi ích của tool (chức năng, độ dễ dùng);
  - ước lượng sai thời gian, chi phí, effort để đưa tool vào, bảo trì test script, thay đổi quy trình test tay hiện có;
  - dùng tool khi test tay phù hợp hơn;
  - dựa vào tool quá mức, bỏ qua tư duy phản biện của con người;
  - phụ thuộc nhà cung cấp tool (phá sản, ngừng tool, bán tool, hỗ trợ kém);
  - dùng open-source có thể bị bỏ rơi, hoặc thành phần bên trong cần cập nhật quá thường xuyên;
  - tool không tương thích với nền tảng phát triển;
  - chọn tool không đáp ứng yêu cầu pháp lý và / hoặc chuẩn an toàn.

**Giải thích và ví dụ**

- Lợi ích: bộ 400 regression test chạy tay mất 3 ngày, automate xong chạy 25 phút mỗi đêm; tester dành thời gian đó cho exploratory testing (số liệu tự đặt).
- Risk: team kỳ vọng "automate 100 % trong 1 tháng", không tính công sửa script mỗi khi UI đổi; sau 3 tháng một nửa script hỏng, không ai còn tin kết quả.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách làm ở dự án thật
>
> - Làm proof of concept 1–2 tuần trên ứng dụng thật trước khi chọn tool.
> - Tính công bảo trì script vào mỗi sprint, không coi automation là việc làm một lần.
> - Automate test ổn định, chạy lặp lại nhiều; giữ exploratory và usability cho con người.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** tình huống hay gặp ở dự án
>
> - Test flaky làm team quen bỏ qua kết quả fail, automation mất giá trị.
> - Thư viện open-source bị ngừng phát triển, phải viết lại cả bộ test.
> - Đo thành công bằng "số test đã automate" thay vì "phản hồi nhanh hơn, ít lỗi lọt hơn".

**Lưu ý khi thi**

- Đọc kỹ đề hỏi benefit hay risk: đề hay đặt lợi ích làm phương án nhiễu cho câu hỏi risk và ngược lại.
- Automation không thay tư duy phản biện, không chuyển trách nhiệm test sang vendor: đáp án như vậy luôn sai.
- "Giảm thời gian chạy test", "giảm việc tay" → lợi ích, không phải risk.
- Đáp án tự mâu thuẫn (ví dụ "tăng thời gian chạy test" được gọi là lợi ích) loại ngay.
- Bảo trì test script, ước lượng sai effort, phụ thuộc vendor, open-source bị bỏ rơi, không tương thích nền tảng, không đáp ứng quy định → risk.
- Theo giải thích đề mẫu C câu 40: "tăng coverage nhờ đánh giá khách quan" là sai; lợi ích là *đo* coverage khách quan, việc đo không tự làm tăng coverage.

#### Câu hỏi luyện kiểu đề thật

- **Đề mẫu chính thức**: A câu 40, B câu 40, C câu 40, D câu 40; dạng hay gặp: chọn đúng MỘT risk (A, D) hoặc MỘT benefit (B, C), ba phương án còn lại là thứ ngược loại hoặc phát biểu sai sự thật; từ khóa: "benefit of test automation", "risk of test automation", "MOST likely".

**Câu 3** · K1 · FL-6.2.1

Which of the following is a potential RISK of test automation?<br>
*Điều nào sau đây là một RỦI RO (risk) tiềm ẩn của test automation?*

a) Test scripts execute the same steps in the same order and with the same frequency every time<br>
*Test script thực hiện cùng các bước, theo cùng thứ tự và với cùng tần suất mỗi lần chạy*

b) Testers gain time to design new, deeper and more effective tests<br>
*Tester có thêm thời gian để thiết kế các test mới, sâu hơn và hiệu quả hơn*

c) Coverage measures that are too complex for humans to derive become available<br>
*Có được các số đo coverage quá phức tạp để con người tự tính ra*

d) The organization underestimates the effort needed to maintain the test scripts when the application changes<br>
*Tổ chức ước lượng thấp effort cần để bảo trì test script khi ứng dụng thay đổi*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K1 · FL-6.2.1

d) is correct: underestimating the effort to maintain test scripts is a risk stated in the syllabus (6.2).<br>
*d) đúng: ước lượng sai effort bảo trì test script là risk syllabus nêu (6.2).*

a) is wrong: consistency and repeatability are a benefit (avoiding simple human errors).<br>
*a) sai: nhất quán, lặp lại được là lợi ích (tránh lỗi đơn giản của con người).*

b) is wrong: testers getting more time to design new tests is a benefit.<br>
*b) sai: tester có thêm thời gian thiết kế test mới là lợi ích.*

c) is wrong: providing measures that are too complex for humans to derive is a benefit.<br>
*c) sai: cung cấp số đo quá phức tạp cho con người là lợi ích.*

Tip: a risk question often has 3 options that are nicely worded benefits; look for the only option about cost, effort, dependency or wrong expectations.<br>
*Mẹo: câu hỏi risk thường có 3 phương án là lợi ích viết rất "đẹp"; tìm phương án duy nhất nói về chi phí, effort, phụ thuộc hoặc kỳ vọng sai.*

Nguồn: CTFL v4.0.1, mục 6.2
</details>

**Câu 4** · K1 · FL-6.2.1

Which of the following is a potential BENEFIT of test automation?<br>
*Điều nào sau đây là một LỢI ÍCH (benefit) tiềm năng của test automation?*

a) The test team can rely on the tool instead of applying critical thinking<br>
*Nhóm test có thể dựa vào công cụ thay vì vận dụng tư duy phản biện (critical thinking)*

b) The responsibility for testing can be shared with the tool vendor<br>
*Trách nhiệm kiểm thử có thể được chia sẻ với nhà cung cấp công cụ (tool vendor)*

c) Defects can be detected earlier because test execution times are reduced<br>
*Defect có thể được phát hiện sớm hơn vì thời gian thực thi test giảm*

d) The open-source components used by the tool are updated very frequently<br>
*Các thành phần open-source mà công cụ sử dụng được cập nhật rất thường xuyên*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K1 · FL-6.2.1

c) is correct: shorter test execution times help detect defects earlier and give faster feedback (syllabus 6.2).<br>
*c) đúng: giảm thời gian chạy test giúp phát hiện defect sớm hơn, phản hồi nhanh hơn (syllabus 6.2).*

a) is wrong: over-reliance on the tool and skipping critical thinking is a risk.<br>
*a) sai: dựa vào tool quá mức, bỏ qua tư duy phản biện là risk.*

b) is wrong: automation does not transfer testing responsibility to the vendor; vendor dependency is itself a risk.<br>
*b) sai: automation không chuyển trách nhiệm test sang vendor; phụ thuộc vendor còn là risk.*

d) is wrong: open-source components that need very frequent updates are a risk, not a benefit.<br>
*d) sai: thành phần open-source cần cập nhật quá thường xuyên là risk, không phải lợi ích.*

Tip: any option that lets people "think less" or "carry less responsibility" is wrong in a benefit question.<br>
*Mẹo: phương án nào làm con người "bớt nghĩ" hoặc "bớt trách nhiệm" đều sai trong câu benefit.*

Nguồn: CTFL v4.0.1, mục 6.2
</details>
