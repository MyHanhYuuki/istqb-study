# Thẻ ghi nhớ CTAL-TAE v2.0

Bộ 48 thẻ ghi nhớ song ngữ theo 8 chương: đọc mặt trước, tự trả lời, rồi mở mặt sau để đối chiếu với syllabus.

- **Chứng chỉ**: CTAL-TAE v2.0
- **Chương**: 1–8
- **LO**: cả 29 LO
- **Loại**: ôn nhanh
- **Thời gian**: 40 phút một lượt
- **Cách dùng**: thẻ trả lời sai thì đánh dấu, ôn lại bài học của chương đó; mỗi thẻ ghi mục syllabus

## Chương 1: Introduction and Objectives for Test Automation

**Thẻ 1** · mục 1.1.1

Which three activities can test automation include?<br>
*Test automation có thể gồm ba hoạt động nào?*

<details><summary>Mặt sau / Answer</summary>

Using purpose-built tools to control and set up test suites; running tests automatically; comparing actual with expected results.<br>
*Dùng tool chuyên dụng để điều khiển và dựng test suite; chạy test tự động; so sánh actual result với expected result.*
</details>

**Thẻ 2** · mục 1.1.1

Name four limitations of test automation.<br>
*Kể bốn giới hạn của test automation.*

<details><summary>Mặt sau / Answer</summary>

Not all manual tests can be automated; it verifies only what it is programmed to verify; it can only check machine-interpretable results; it can only check results that an automated test oracle can verify.<br>
*Không phải test thủ công nào cũng tự động được; chỉ kiểm cái đã lập trình để kiểm; chỉ kiểm kết quả máy đọc được; chỉ kiểm kết quả mà automated test oracle xác minh được.*
</details>

**Thẻ 3** · mục 1.1.1

Name three disadvantages of test automation listed in the syllabus.<br>
*Kể ba nhược điểm của test automation được syllabus liệt kê.*

<details><summary>Mặt sau / Answer</summary>

Any three of: additional costs (TAE, hardware, training); initial investment; time to develop and maintain; need for clear objectives; rigidity of tests; introduction of additional defects by test automation.<br>
*Ba trong số: thêm chi phí (TAE, phần cứng, đào tạo); đầu tư ban đầu; thời gian phát triển và bảo trì; cần mục tiêu rõ ràng; test cứng nhắc; automation đưa thêm defect.*
</details>

**Thẻ 4** · mục 1.2.1

What does the syllabus recommend for TAFs in the V-model?<br>
*Syllabus khuyến nghị gì về TAF trong V-model?*

<details><summary>Mặt sau / Answer</summary>

Providing a TAF for each test level is possible and recommended.<br>
*Có TAF cho mỗi test level là khả thi và được khuyến nghị.*
</details>

**Thẻ 5** · mục 1.2.1

What is in-sprint automation?<br>
*In-sprint automation là gì?*

<details><summary>Mặt sau / Answer</summary>

The Agile goal of covering all test levels with the appropriate amount and depth of automation, reached by eliminating silos between developers, testers and other stakeholders.<br>
*Mục tiêu trong Agile: bao phủ mọi test level với lượng và độ sâu automation phù hợp, đạt được bằng cách xóa silo giữa developer, tester và stakeholder khác.*
</details>

**Thẻ 6** · mục 1.2.2

Which tool type may suit testers with little or no programming experience, and which suits technical testers?<br>
*Loại tool nào có thể hợp với tester ít hoặc không có kinh nghiệm lập trình, loại nào hợp với technical tester?*

<details><summary>Mặt sau / Answer</summary>

Little or no programming experience: a low-code or no-code solution. Technical testers: tools whose language matches the SUT.<br>
*Ít hoặc không biết lập trình: giải pháp low-code hoặc no-code. Technical tester: tool cùng ngôn ngữ với SUT.*
</details>

## Chương 2: Preparing for Test Automation

**Thẻ 7** · mục 2.1.1

Who generally designs testability into the SUT, and when?<br>
*Ai thường thiết kế testability cho SUT, và vào lúc nào?*

<details><summary>Mặt sau / Answer</summary>

A software architect, often with a TAE involved; in parallel with the design and implementation of the other features.<br>
*Software architect, thường có TAE tham gia; song song với việc thiết kế và làm các tính năng khác.*
</details>

**Thẻ 8** · mục 2.1.1

What are the three aspects of designing for testability?<br>
*Ba khía cạnh của thiết kế cho testability là gì?*

<details><summary>Mặt sau / Answer</summary>

Observability, controllability and architecture transparency.<br>
*Observability, controllability và architecture transparency.*
</details>

**Thẻ 9** · mục 2.1.1

Name the three testability solutions with configuration needs given as examples.<br>
*Kể ba giải pháp testability có nhu cầu cấu hình được nêu làm ví dụ.*

<details><summary>Mặt sau / Answer</summary>

Accessibility identifiers, system environment variables and deployment variables.<br>
*Accessibility identifier, system environment variable và deployment variable.*
</details>

**Thẻ 10** · mục 2.1.2

Which environment is the first where monitoring should be present, and which kind of testing happens there?<br>
*Môi trường nào là nơi đầu tiên nên có monitoring, và ở đó làm loại testing nào?*

<details><summary>Mặt sau / Answer</summary>

The integration environment; only black-box testing (system integration and/or acceptance testing).<br>
*Integration environment; chỉ black-box testing (system integration và/hoặc acceptance testing).*
</details>

**Thẻ 11** · mục 2.1.2

What runs in the build environment?<br>
*Build environment chạy những gì?*

<details><summary>Mặt sau / Answer</summary>

Low-level tests (component and component integration tests) and static analysis, without deployment to other environments; on a local development environment or a CI/CD agent.<br>
*Test mức thấp (component và component integration test) và static analysis, không deploy sang môi trường khác; trên local development environment hoặc CI/CD agent.*
</details>

**Thẻ 12** · mục 2.1.2

Name three practices that enable testing in production.<br>
*Kể ba thực hành giúp testing in production.*

<details><summary>Mặt sau / Answer</summary>

Canary release, blue/green deployment and A/B testing.<br>
*Canary release, blue/green deployment và A/B testing.*
</details>

**Thẻ 13** · mục 2.2.1

Name four requirement areas to consider for a test automation approach and architecture.<br>
*Kể bốn nhóm yêu cầu cần xét cho test automation approach và architecture.*

<details><summary>Mặt sau / Answer</summary>

Any four of: test process activities to automate; test levels; test types; test roles and skill sets; software products, product lines and families; kinds of SUT; availability and quality of test data; ways to emulate unreachable cases.<br>
*Bốn trong số: hoạt động test cần tự động; test level; test type; vai trò và kỹ năng; sản phẩm, product line và family; loại SUT; test data sẵn có và chất lượng; cách giả lập trường hợp không với tới.*
</details>

**Thẻ 14** · mục 2.2.2

How is the tool comparison table organized?<br>
*Bảng so sánh tool được tổ chức thế nào?*

<details><summary>Mặt sau / Answer</summary>

Tools in the columns, requirements in the rows; the cells hold each tool's properties for each requirement and the priorities.<br>
*Tool ở cột, yêu cầu ở hàng; ô ghi thuộc tính của từng tool với từng yêu cầu và độ ưu tiên.*
</details>

## Chương 3: Test Automation Architecture

**Thẻ 15** · mục 3.1.1

Which four interfaces does the gTAA describe?<br>
*gTAA mô tả bốn interface nào?*

<details><summary>Mặt sau / Answer</summary>

SUT interface, project management interface, test management interface and configuration management interface.<br>
*SUT interface, project management interface, test management interface và configuration management interface.*
</details>

**Thẻ 16** · mục 3.1.1

Which four capabilities are provided by test automation tools and libraries, and which one is optional?<br>
*Bốn capability nào do tool và thư viện automation cung cấp, cái nào là tùy chọn?*

<details><summary>Mặt sau / Answer</summary>

Test generation (optional), test definition, test execution and test adaptation.<br>
*Test generation (tùy chọn), test definition, test execution và test adaptation.*
</details>

**Thẻ 17** · mục 3.1.2

Name three things the TAA should address.<br>
*Kể ba điều TAA cần giải quyết.*

<details><summary>Mặt sau / Answer</summary>

Any three of: selecting tools and tool-specific libraries; developing plugins and/or components; connectivity and interface requirements; connecting to test and defect management tools; using version control and repositories.<br>
*Ba trong số: chọn tool và thư viện; phát triển plugin, component; yêu cầu kết nối và interface; nối tool test management và defect management; dùng version control và repository.*
</details>

**Thẻ 18** · mục 3.1.3

What are the three TAF layers, and which call is forbidden?<br>
*Ba layer của TAF là gì, lời gọi nào bị cấm?*

<details><summary>Mặt sau / Answer</summary>

Test scripts, business logic and core libraries; test scripts must not call the core libraries directly.<br>
*Test scripts, business logic và core libraries; test script không được gọi thẳng core libraries.*
</details>

**Thẻ 19** · mục 3.1.3

Which layer holds SUT-independent libraries that can be reused across projects with the same development stack?<br>
*Layer nào chứa thư viện độc lập SUT, dùng lại được cho các dự án cùng development stack?*

<details><summary>Mặt sau / Answer</summary>

The core libraries layer.<br>
*Core libraries layer.*
</details>

**Thẻ 20** · mục 3.1.4

What is the difference between no-code and low-code capture/playback tools?<br>
*No-code và low-code của tool capture/playback khác nhau thế nào?*

<details><summary>Mặt sau / Answer</summary>

Tools that do not expose code are no-code; tools that expose code are low-code.<br>
*Tool không lộ code là no-code; tool lộ code là low-code.*
</details>

**Thẻ 21** · mục 3.1.4

Data-driven testing builds on which approach, and keyword-driven testing is often built on which approach?<br>
*Data-driven testing dựa trên approach nào, keyword-driven testing thường dựa trên approach nào?*

<details><summary>Mặt sau / Answer</summary>

DDT builds on structured scripting; KDT is often built on DDT.<br>
*DDT dựa trên structured scripting; KDT thường dựa trên DDT.*
</details>

**Thẻ 22** · mục 3.1.4

Name two cons of BDD listed in the syllabus.<br>
*Kể hai nhược điểm của BDD được syllabus nêu.*

<details><summary>Mặt sau / Answer</summary>

Any two of: negative conditions and edge cases still need to be defined; many teams treat BDD only as writing tests in natural language; natural language steps are complex to implement and maintain; overly complex steps make debugging difficult and costly.<br>
*Hai trong số: vẫn phải định nghĩa negative condition và edge case; nhiều đội coi BDD chỉ là viết test bằng ngôn ngữ tự nhiên; step ngôn ngữ tự nhiên phức tạp để làm và bảo trì; step quá phức tạp làm debug khó và tốn kém.*
</details>

**Thẻ 23** · mục 3.1.4

What are the three steps of TDD?<br>
*Ba bước của TDD là gì?*

<details><summary>Mặt sau / Answer</summary>

Test, code and refactor, also known as red, green and refactor.<br>
*Test, code và refactor, còn gọi là red, green và refactor.*
</details>

**Thẻ 24** · mục 3.1.5

Which pattern ensures only one driver communicates with the SUT, and which adds a facade over page objects?<br>
*Pattern nào bảo đảm chỉ một driver giao tiếp với SUT, pattern nào thêm facade trên page object?*

<details><summary>Mặt sau / Answer</summary>

Singleton; flow model pattern.<br>
*Singleton; flow model pattern.*
</details>

## Chương 4: Implementing Test Automation

**Thẻ 25** · mục 4.1.1

Which five items are evaluated to set up guidelines for a pilot?<br>
*Năm mục nào được đánh giá để lập hướng dẫn cho pilot?*

<details><summary>Mặt sau / Answer</summary>

Programming languages; suitable COTS or open-source tools; which test levels; which test cases; the approach for developing test cases.<br>
*Ngôn ngữ lập trình; tool COTS/open-source phù hợp; test level cần bao phủ; test case được chọn; approach phát triển test case.*
</details>

**Thẻ 26** · mục 4.1.1

Who evaluates the pilot at the end?<br>
*Ai đánh giá pilot khi kết thúc?*

<details><summary>Mặt sau / Answer</summary>

TAEs and test managers.<br>
*TAE và test manager.*
</details>

**Thẻ 27** · mục 4.2.1

Name the four technical deployment risks.<br>
*Kể bốn technical deployment risk.*

<details><summary>Mặt sau / Answer</summary>

Packaging, logging, test structuring and updating.<br>
*Packaging, logging, test structuring và updating.*
</details>

**Thẻ 28** · mục 4.2.1

What is the difference between the Warn, Error and Fatal logging levels?<br>
*Level log Warn, Error và Fatal khác nhau thế nào?*

<details><summary>Mặt sau / Answer</summary>

Warn: unexpected condition that does not break the test flow. Error: a condition or interaction fails and so does the test case. Fatal: an error event that may abort the test execution.<br>
*Warn: điều kiện bất thường không phá luồng test. Error: một điều kiện hoặc tương tác thất bại, test case cũng fail. Fatal: sự kiện lỗi có thể làm dừng test execution.*
</details>

**Thẻ 29** · mục 4.2.1

How can the risk of automatic updates on test harnesses and devices be mitigated?<br>
*Risk tự động cập nhật của test harness và thiết bị được giảm thế nào?*

<details><summary>Mặt sau / Answer</summary>

Adequate power supplies, proper network connections and proper device configuration plans.<br>
*Nguồn điện đủ, kết nối mạng đúng và kế hoạch cấu hình thiết bị phù hợp.*
</details>

**Thẻ 30** · mục 4.3.1

How can hardcoding be avoided, and what is advised for values that rarely change?<br>
*Tránh hardcoding bằng cách nào, và giá trị ít đổi thì nên làm gì?*

<details><summary>Mặt sau / Answer</summary>

Use data-driven testing with a common data source; use constants for values that are not expected to change frequently.<br>
*Dùng data-driven testing với nguồn dữ liệu chung; dùng constant cho giá trị ít đổi.*
</details>

## Chương 5: Implementation and Deployment Strategies for Test Automation

**Thẻ 31** · mục 5.1.1

What do configuration tests for the TAF/TAS check, and when do they run?<br>
*Configuration test cho TAF/TAS kiểm gì, chạy khi nào?*

<details><summary>Mặt sau / Answer</summary>

During the build of the test automation project; they check that file paths used in test scripts are correct and the files exist.<br>
*Khi build dự án test automation; kiểm đường dẫn file dùng trong test script đúng và file có thật.*
</details>

**Thẻ 32** · mục 5.1.1

Which pipeline do system tests and system integration tests typically belong to?<br>
*System test và system integration test thường thuộc pipeline nào?*

<details><summary>Mặt sau / Answer</summary>

System tests: the continuous deployment pipeline, as the last quality gate. System integration tests: the continuous delivery pipeline, as quality gates.<br>
*System test: continuous deployment pipeline, làm quality gate cuối. System integration test: continuous delivery pipeline, làm quality gate.*
</details>

**Thẻ 33** · mục 5.1.1

Tests run in a separate pipeline triggered by deployment: are they a quality gate?<br>
*Test chạy ở pipeline riêng kích hoạt sau deploy có là quality gate không?*

<details><summary>Mặt sau / Answer</summary>

No; rolling back an unsuccessful deployment usually needs other, often manual, actions. A few simple scripts can act as deployment checks.<br>
*Không; rollback bản deploy lỗi thường cần thao tác khác, thường làm tay. Vài script đơn giản có thể làm deployment check.*
</details>

**Thẻ 34** · mục 5.1.2

What does configuration management in test automation include?<br>
*Configuration management trong test automation gồm những gì?*

<details><summary>Mặt sau / Answer</summary>

Test environment configuration, test data, and test suites/test cases.<br>
*Test environment configuration, test data, và test suite/test case.*
</details>

**Thẻ 35** · mục 5.1.2

Name the two options for matching testware to an SUT release.<br>
*Kể hai phương án để khớp testware với một release của SUT.*

<details><summary>Mặt sau / Answer</summary>

A feature toggle configuration per release or test environment; releasing the testware with the SUT under the same version (tags or branches).<br>
*Cấu hình feature toggle theo release hoặc test environment; phát hành testware cùng SUT, cùng version (tag hoặc branch).*
</details>

**Thẻ 36** · mục 5.1.3

Consumer-driven versus provider-driven contract testing: who creates the expectations?<br>
*Consumer-driven và provider-driven contract testing: ai tạo kỳ vọng?*

<details><summary>Mặt sau / Answer</summary>

Consumer-driven: the consumer sets how the provider shall respond. Provider-driven: the provider creates the contract showing how its services operate.<br>
*Consumer-driven: consumer đặt kỳ vọng provider phải trả lời thế nào. Provider-driven: provider tạo contract cho thấy service của mình hoạt động ra sao.*
</details>

## Chương 6: Test Automation Reporting and Metrics

**Thẻ 37** · mục 6.1.1

Which three test execution statuses does the syllabus name, and what is a TAS failure?<br>
*Syllabus nêu ba status chạy test nào, và TAS failure là gì?*

<details><summary>Mặt sau / Answer</summary>

Passed, failed and TAS failure; a TAS failure applies where the defect is not in the SUT. Status can sometimes be inconclusive.<br>
*Passed, failed và TAS failure; TAS failure dùng khi defect không nằm ở SUT. Status đôi khi có thể là inconclusive.*
</details>

**Thẻ 38** · mục 6.1.1

What should the TAS log when tests use random elements, and when many test cycles are run?<br>
*TAS nên ghi gì khi test có yếu tố ngẫu nhiên, và khi chạy nhiều chu kỳ test?*

<details><summary>Mặt sau / Answer</summary>

Random elements: the random numbers or choices. Many cycles (reliability or stress testing): a counter of executions.<br>
*Yếu tố ngẫu nhiên: các số hoặc lựa chọn ngẫu nhiên. Nhiều chu kỳ (reliability, stress testing): bộ đếm số lần chạy.*
</details>

**Thẻ 39** · mục 6.1.2

In analysis, which data is primary and which is secondary?<br>
*Khi phân tích, dữ liệu nào là chính, dữ liệu nào là phụ?*

<details><summary>Mặt sau / Answer</summary>

Data from the TAS is primary; data from the SUT is secondary.<br>
*Dữ liệu từ TAS là chính; dữ liệu từ SUT là phụ.*
</details>

**Thẻ 40** · mục 6.1.2

A test fails although the actual and expected results of the SUT match. What is most likely?<br>
*Test fail dù actual và expected của SUT khớp. Nhiều khả năng là gì?*

<details><summary>Mặt sau / Answer</summary>

The TAS contains a defect, or an invisible mismatch is present.<br>
*TAS có defect, hoặc có khác biệt vô hình.*
</details>

**Thẻ 41** · mục 6.1.3

What does each stakeholder group focus on in test reports?<br>
*Mỗi nhóm stakeholder tập trung vào gì trong test report?*

<details><summary>Mặt sau / Answer</summary>

Management: trends. Operational: product use related metrics. Technical: lower-level details.<br>
*Management: xu hướng. Operational: metric về sử dụng sản phẩm. Technical: chi tiết mức thấp.*
</details>

## Chương 7: Verifying the Test Automation Solution

**Thẻ 42** · mục 7.1.1

Name the four areas when verifying the test automation environment.<br>
*Kể bốn nhóm việc khi kiểm chứng môi trường test automation.*

<details><summary>Mặt sau / Answer</summary>

Test tool installation, setup, configuration and customization; repeatability in setup/teardown of the environment; connectivity with internal and external systems/interfaces; TAF component testing.<br>
*Cài đặt, setup, cấu hình và tùy biến tool; setup/teardown môi trường lặp lại được; kết nối với hệ thống và interface trong, ngoài; test component của TAF.*
</details>

**Thẻ 43** · mục 7.1.2

Name the four steps to verify an automated test suite.<br>
*Kể bốn bước kiểm chứng một automated test suite.*

<details><summary>Mặt sau / Answer</summary>

Check the suite composition; verify new tests using new TAF features; check test repeatability; check how intrusive the automated test tools are.<br>
*Kiểm thành phần suite; kiểm test mới dùng tính năng mới của TAF; xét repeatability; xét mức xâm nhập của tool test tự động.*
</details>

**Thẻ 44** · mục 7.1.3

What may missing assertions cause?<br>
*Thiếu assertion có thể gây ra gì?*

<details><summary>Mặt sau / Answer</summary>

Inconclusive test results.<br>
*Kết quả test inconclusive.*
</details>

**Thẻ 45** · mục 7.1.4

Which example of a security violation in test automation code does the syllabus give?<br>
*Syllabus đưa ví dụ vi phạm bảo mật nào trong code test automation?*

<details><summary>Mặt sau / Answer</summary>

A password in plaintext within one or many test scripts.<br>
*Mật khẩu dạng plaintext trong một hoặc nhiều test script.*
</details>

## Chương 8: Continuous Improvement

**Thẻ 46** · mục 8.1.1

What does a test histogram help TAEs do?<br>
*Test histogram giúp TAE làm gì?*

<details><summary>Mặt sau / Answer</summary>

Identify improvement areas from test data trends and select fragile test cases to refactor or reimplement.<br>
*Tìm chỗ cần cải thiện từ xu hướng dữ liệu test và chọn test case fragile để refactor hoặc làm lại.*
</details>

**Thẻ 47** · mục 8.1.2

Rank the three wait mechanisms and state what polling and event subscription both need.<br>
*Xếp ba cơ chế chờ và nêu điều polling và event subscription đều cần.*

<details><summary>Mặt sau / Answer</summary>

Hard-coded waits (can cause many defects) < dynamic waiting by polling < subscribing to SUT events (most reliable); both polling and event subscription need a timeout mechanism.<br>
*Hard-coded wait (có thể gây nhiều defect) < dynamic wait bằng polling < đăng ký event của SUT (tin cậy nhất); polling và event subscription đều cần cơ chế timeout.*
</details>

**Thẻ 48** · mục 8.1.3, 8.1.4

When restructuring testware after SUT changes, what is the last verification step? Name the three non-test opportunities for automation tools.<br>
*Khi tái cấu trúc testware sau thay đổi của SUT, bước kiểm cuối cùng là gì? Kể ba cơ hội dùng tool automation ngoài việc test.*

<details><summary>Mặt sau / Answer</summary>

A full regression run is the last step, after incremental changes measured with a limited run. Opportunities: environment setup and control; data aging; screenshot and video generation.<br>
*Full regression là bước cuối, sau các thay đổi từng bước được đo bằng lần chạy giới hạn. Cơ hội: setup và điều khiển môi trường; data aging; tạo screenshot và video.*
</details>

## Nguồn

- Syllabus CTAL-TAE v2.0 (2024-05-03): mục ghi ở từng thẻ
- Thẻ tự soạn bằng lời của người học, không chép nguyên văn syllabus
