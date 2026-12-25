# Chương 5: chiến lược triển khai test automation trong CI/CD

Bài học chương 5 CTAL-TAE v2.0: đặt test automation ở đúng test level trong pipeline, configuration management cho testware, các phụ thuộc khi tự động hóa API và contract testing.

- **Chứng chỉ**: CTAL-TAE v2.0
- **Chương**: 5
- **LO**: TAE-5.1.1, TAE-5.1.2, TAE-5.1.3
- **Loại**: lý thuyết
- **Thời gian**: 110 phút (90 phút theo syllabus + 20 phút luyện)
- **Trong đề**: 6 câu · 8 điểm (K3 2 câu × 2 điểm, K2 4 câu × 1 điểm; mỗi LO 2 câu)

## Mục tiêu

Học xong bạn làm được:

1. Áp dụng test automation ở các test level trong pipeline, chọn cách gắn system và acceptance test vào pipeline (TAE-5.1.1, K3).
2. Giải thích configuration management cho testware: environment configuration, test data, test suite, feature toggle, phát hành testware cùng SUT (TAE-5.1.2, K2).
3. Giải thích các phụ thuộc của API test automation và contract testing (TAE-5.1.3, K2).

## Điểm phải nhớ

| Ý | Nội dung cần nhớ | Mục |
|---|---|---|
| Vì sao chạy trong pipeline | Test tự động chạy không cần người trông (unattended) | 5.1.1 |
| Configuration test cho TAF/TAS | Chạy khi build dự án automation; kiểm đường dẫn tới file dùng trong script đúng, file có thật; coi là một dạng con của component test | 5.1.1 |
| Component test | Thuộc bước build; là **quality gate**, phần then chốt của continuous integration pipeline | 5.1.1 |
| Component integration test | Có thể nằm trong CI pipeline nếu là test component mức thấp; khi đó chạy cùng component test | 5.1.1 |
| System test | Thường gắn vào **continuous deployment** pipeline, là **quality gate cuối** của SUT được giao | 5.1.1 |
| System integration test | Thường nằm trong **continuous delivery** pipeline làm quality gate; bảo đảm các component phát triển riêng chạy được cùng nhau | 5.1.1 |
| Build phase và deployment phase | Component và component integration test thuộc build phase; build và test đạt thì mới deploy | 5.1.1 |
| Cách 1: test trong deployment phase | Dựa vào kết quả test, deployment có thể fail và **rollback**; muốn chạy lại test phải **deploy lại** | 5.1.1 |
| Cách 2: pipeline riêng, kích hoạt sau deploy | Hợp khi mỗi lần deploy chạy test suite khác nhau; test **không là quality gate**; rollback thường phải làm tay; vài script đơn giản làm deployment check | 5.1.1 |
| Mục đích khác của pipeline | Chạy suite định kỳ (nightly regression) · chạy non-functional test (vd performance efficiency) | 5.1.1 |
| Configuration management gồm | Test environment configuration · test data · test suite / test case | 5.1.2 |
| Environment configuration | Khác nhau theo môi trường (URL, credential); thường lưu cùng testware; nhiều dự án hoặc nhiều TAF thì đặt ở common core library hoặc shared repository | 5.1.2 |
| Test data | Có thể riêng theo môi trường hoặc theo release và feature set; TAF nhỏ thì lưu cùng testware; có thể dùng test data management system | 5.1.2 |
| Test suite | Chia theo mục đích (smoke, regression); chạy ở level, pipeline, môi trường khác nhau | 5.1.2 |
| Gắn testware với release | **Feature toggle** theo release hoặc môi trường để chọn suite · hoặc **phát hành testware cùng SUT, cùng version**, dùng tag hoặc branch | 5.1.2 |
| Phụ thuộc của API automation | API connections: business logic test được và quan hệ giữa các API · API documentation: baseline (parameter, header, kiểu request-response) | 5.1.3 |
| Contract testing | Loại integration testing kiểm service giao tiếp được và dữ liệu trao đổi theo một bộ quy tắc; **vượt ra ngoài schema validation**; hai bên đồng thuận tập tương tác, cho phép tiến hóa; lưu tương tác vào contract để kiểm cả hai bên | 5.1.3 |
| Lợi ích contract testing | Defect từ service bên dưới được tìm sớm hơn trong SDLC, dễ xác định nguồn | 5.1.3 |
| Consumer-driven và provider-driven | Consumer-driven: consumer đặt kỳ vọng provider phải trả lời thế nào · Provider-driven: provider tạo contract cho thấy service của mình hoạt động ra sao | 5.1.3 |

## Giải thích chi tiết

### Test trong deployment phase và test ở pipeline riêng khác nhau thế nào (TAE-5.1.1)

Theo syllabus CTAL-TAE v2.0 mục 5.1.1, với system integration, system và acceptance test có hai cách gắn vào pipeline, trả lời hai câu hỏi khác nhau:
- **Cách 1, trong deployment phase**: test có được quyền **chặn và rollback** bản deploy không? Có.
- **Cách 2, pipeline riêng**: có cần chạy **nhiều suite khác nhau** cho mỗi lần deploy mà không deploy lại không? Có.

| | **Cách 1: trong deployment phase** | **Cách 2: pipeline riêng sau deploy** |
|---|---|---|
| Ý chính | Test chạy ngay sau khi deploy component, trong cùng pipeline | Deploy thành công thì kích hoạt pipeline test riêng |
| Quality gate | Có: test fail thì deployment fail, có thể rollback | Không: test không là quality gate |
| Chạy lại test | Phải deploy lại | Chạy lại pipeline test |
| Rollback | Theo kết quả test | Thường phải làm tay |
| Hợp khi | Muốn chặn bản lỗi tự động | Mỗi lần deploy chạy suite, code automation khác nhau |
| Lưu ý | Syllabus không nêu thêm | Vài script đơn giản làm deployment check chỉ xác nhận SUT đã deploy, không kiểm rộng functional suitability |

**Ví dụ để phân biệt:**
- Job `deploy-staging` chạy 40 API test ngay sau deploy; một test fail thì job fail và tự quay về bản cũ → **cách 1**.
- Deploy staging xong, webhook kích hoạt pipeline `e2e-regression` chạy 2 giờ; fail thì đội quyết định rollback bằng tay → **cách 2**.

**Mẹo nhận ra trong đề thi:**
- "deployment can fail and be rolled back", "rerun requires redeployment" → cách 1.
- "triggered by successful deployment", "not a quality gate", "manual rollback" → cách 2.
- **Bẫy:** system test → continuous **deployment**; system integration test → continuous **delivery**. Hai chữ dễ đảo.
- **Bẫy:** configuration test kiểm **đường dẫn và file của TAF/TAS**, không kiểm cấu hình của SUT.

Nguồn: Syllabus CTAL-TAE v2.0, mục 5.1.1.

### Feature toggle và phát hành testware cùng version SUT khác nhau thế nào (TAE-5.1.2)

Theo syllabus CTAL-TAE v2.0 mục 5.1.2, hai cách trả lời hai câu hỏi khác nhau về "release nào chạy test nào":
- **Feature toggle** trả lời: trên **release hoặc môi trường này**, tính năng nào đang bật để chạy suite tương ứng?
- **Phát hành testware cùng SUT** trả lời: **bản testware nào khớp chính xác** với version SUT này?

| | **Feature toggle** | **Testware cùng version SUT** |
|---|---|---|
| Ý chính | Cấu hình toggle theo release hoặc môi trường, testware dùng toggle để chọn suite | Testware phát hành cùng version với SUT |
| Vấn đề nằm ở | Tính năng bật tắt khác nhau giữa môi trường | Testware và SUT lệch version |
| Cách xử lý | Mỗi tính năng có test case, suite; toggle quyết định chạy gì | Configuration management system dùng tag hoặc branch |
| Kết quả | Chạy đúng suite cho tính năng đang bật | Khớp chính xác SUT với testware kiểm nó |
| Nguồn gốc | 5.1.2 | 5.1.2 |

**Ví dụ để phân biệt:**
- `features.staging.json` có `"new_checkout": true`; pytest bỏ qua suite checkout mới ở môi trường có toggle tắt → **feature toggle**.
- Tag Git `v3.2.0` gắn cả code SUT lẫn thư mục `tests/` → **testware cùng version SUT**.

**Mẹo nhận ra trong đề thi:**
- **Bẫy:** environment configuration "thường lưu cùng testware"; chỉ khi **nhiều dự án hoặc nhiều TAF** mới đưa vào common core library hoặc shared repository.
- **Bẫy:** configuration management cho testware gồm ba thứ: environment configuration, test data, test suite / test case. Code SUT không nằm trong danh sách này.

Nguồn: Syllabus CTAL-TAE v2.0, mục 5.1.2.

### Contract testing và schema validation khác nhau thế nào (TAE-5.1.3)

Theo syllabus CTAL-TAE v2.0 mục 5.1.3 và 8.1.1, hai kỹ thuật trả lời hai câu hỏi khác nhau:
- **Schema validation** trả lời: response có **đúng cấu trúc** (phần tử bắt buộc, kiểu dữ liệu) theo schema không?
- **Contract testing** trả lời: **hai bên** (consumer, provider) có giữ đúng **tập tương tác đã thống nhất** không, kể cả khi tiến hóa?

| | **Schema validation** | **Contract testing** |
|---|---|---|
| Ý chính | Kiểm response khớp schema theo đặc tả | Loại integration testing; contract lưu các tương tác giữa service |
| Phạm vi | Một response, một bên | Hai bên đều phải tuân contract |
| Điểm syllabus nhấn mạnh | Rút gọn code assertion (ví dụ sáu phần tử bắt buộc kiểu string) | **Vượt ra ngoài** schema validation; hai bên đồng thuận; cho phép tiến hóa |
| Lợi ích | Tìm defect backend hiệu quả hơn | Tìm defect từ service bên dưới sớm hơn, dễ biết nguồn |
| Nguồn gốc | 8.1.1 | 5.1.3 |

**Ví dụ để phân biệt:**
- Test kiểm JSON `/orders/1` có `id`, `status`, `total` đúng kiểu → **schema validation**.
- App mobile (consumer) ghi kỳ vọng "GET /orders/1 trả `status` thuộc {NEW, PAID}"; CI của service đơn hàng (provider) chạy lại kỳ vọng đó trước mỗi lần release → **contract testing, consumer-driven**.
- Service đơn hàng tự công bố contract mô tả các endpoint của mình → **provider-driven**.

**Mẹo nhận ra trong đề thi:**
- "consumer sets its expectation" → consumer-driven; "provider creates the contract" → provider-driven.
- **Bẫy:** contract testing được syllabus gọi là thực hành mở rộng cho component integration testing và system integration testing; không phải system testing.
- **Bẫy:** với shift left, syllabus khuyến nghị **chia** API testing ra nhiều level; developer hoặc TAE đều có thể làm.

Nguồn: Syllabus CTAL-TAE v2.0, mục 5.1.3, 8.1.1.

## Ví dụ thực tế

Thứ tự test level trong pipeline theo mục 5.1.1: configuration test và component test ở build, component integration test cùng CI, system integration và system test sau deploy.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** file GitHub Actions dưới đây minh họa thứ tự đó; tên job, lệnh và tool là lựa chọn minh họa, syllabus không nêu tool CI nào.

```yaml
jobs:
  build:                       # build phase: quality gate
    steps:
      - run: pytest tests/config      # configuration test của TAF: đường dẫn, file tồn tại
      - run: pytest tests/unit        # component test
      - run: pytest tests/component_integration
  deploy-staging:              # cách 1: test trong deployment phase
    needs: build
    steps:
      - run: ./deploy.sh staging
      - run: pytest tests/system_integration || ./rollback.sh staging
  nightly-regression:          # suite định kỳ (nightly regression)
    if: github.event_name == 'schedule'
    steps:
      - run: pytest tests/e2e -m regression
```

## Câu luyện

**Câu 1** · K3 · TAE-5.1.1

A team wants failed system integration tests to stop a release automatically and roll back the deployment. Re-running tests after a fix is acceptable even if it requires a redeployment. How should the tests be integrated?<br>
*Một đội muốn system integration test fail sẽ tự động chặn release và rollback bản deploy. Việc chạy lại test sau khi sửa được chấp nhận dù phải deploy lại. Nên gắn test vào pipeline thế nào?*

a) Run them as part of the deployment phase, right after the component deployment<br>
*a) Chạy trong deployment phase, ngay sau khi deploy component*

b) Run them in a separate pipeline triggered by the successful deployment<br>
*b) Chạy trong một pipeline riêng, được kích hoạt khi deploy thành công*

c) Run them in the nightly regression pipeline, which suits longer test suites<br>
*c) Chạy trong pipeline nightly regression, vốn hợp với test suite dài*

d) Run them during the build phase, before the components are deployed to the environment<br>
*d) Chạy trong build phase, trước khi các component được deploy lên môi trường*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K3 · TAE-5.1.1

a) is correct: tests in the deployment phase can make the deployment fail and be rolled back; reruns need a redeployment.<br>
*a) đúng: test trong deployment phase có thể làm deployment fail và rollback; chạy lại cần deploy lại.*

b) does not act as a quality gate and usually needs manual rollback; c) runs periodically and does not act as a gate for each release; d) system integration tests need a deployed SUT.<br>
*b) không làm quality gate và rollback thường làm tay; c) chạy định kỳ, không làm cổng chặn cho từng release; d) system integration test cần SUT đã được deploy.*

Nguồn: CTAL-TAE v2.0, mục 5.1.1
</details>

**Câu 2** · K3 · TAE-5.1.1

A TAF build fails because a test script refers to a data file that was moved to another folder. Which kind of test should have caught this during the build of the test automation project?<br>
*Build của một TAF fail vì một test script trỏ tới file dữ liệu đã bị chuyển sang thư mục khác. Loại test nào lẽ ra phải bắt được lỗi này khi build dự án automation?*

a) Acceptance test<br>
*a) Acceptance test*

b) Configuration test for the TAF/TAS<br>
*b) Configuration test cho TAF/TAS*

c) Deployment check<br>
*c) Deployment check*

d) System integration test against the deployed SUT<br>
*d) System integration test trên SUT đã deploy*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · TAE-5.1.1

b) is correct: configuration tests run during the build of the TAF/TAS and check that file paths used in test scripts are correct and the files exist.<br>
*b) đúng: configuration test chạy khi build TAF/TAS, kiểm đường dẫn file dùng trong test script đúng và file có thật.*

a), c), d) test the deployed SUT, not the file paths of the test automation project.<br>
*a), c), d) kiểm SUT đã deploy, không kiểm đường dẫn file của dự án automation.*

Nguồn: CTAL-TAE v2.0, mục 5.1.1
</details>

**Câu 3** · K2 · TAE-5.1.2

A company runs three TAFs for the same product against the same test environments. Where does the syllabus suggest the test environment configuration can be kept in this case?<br>
*Một công ty chạy ba TAF cho cùng một sản phẩm trên cùng các test environment. Theo syllabus, trường hợp này có thể đặt test environment configuration ở đâu?*

a) Hard-coded in each test script<br>
*a) Hardcode trong từng test script*

b) In the defect management tool<br>
*b) Trong tool quản lý defect*

c) In the common core library or a shared repository<br>
*c) Trong common core library hoặc một shared repository*

d) On the CI/CD agent that each team uses for its builds<br>
*d) Trên CI/CD agent mà từng đội dùng để build*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · TAE-5.1.2

c) is correct: with multiple TAFs for the same project, the configuration can be part of the common core library or a shared repository.<br>
*c) đúng: khi có nhiều TAF cho cùng dự án, cấu hình có thể nằm trong common core library hoặc shared repository.*

a) contradicts the clean code advice to avoid hardcoding (4.3.1); b) and d) are not mentioned.<br>
*a) trái với lời khuyên tránh hardcoding (4.3.1); b) và d) không được nhắc tới.*

Nguồn: CTAL-TAE v2.0, mục 5.1.2, 4.3.1
</details>

**Câu 4** · K2 · TAE-5.1.2

How does releasing the testware with the SUT under the same release version help?<br>
*Phát hành testware cùng SUT với cùng một release version giúp được gì?*

a) It ensures an exact match between the SUT version and the testware that tests it<br>
*a) Bảo đảm khớp chính xác giữa version SUT và testware dùng để test nó*

b) It removes the need for separate test environments<br>
*b) Không còn cần các test environment riêng*

c) It makes feature toggles mandatory for every release<br>
*c) Bắt buộc mỗi release phải có feature toggle*

d) It allows test data to be removed from configuration management for every release<br>
*d) Cho phép bỏ test data ra khỏi configuration management ở mọi release*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · TAE-5.1.2

a) is correct: the same release version gives an exact match, usually implemented with tags or branches.<br>
*a) đúng: cùng release version cho sự khớp chính xác, thường làm bằng tag hoặc branch.*

b), c), d) are not stated; feature toggles are an alternative option, and test data remains part of configuration management.<br>
*b), c), d) không có trong syllabus; feature toggle là một phương án khác, test data vẫn thuộc configuration management.*

Nguồn: CTAL-TAE v2.0, mục 5.1.2
</details>

**Câu 5** · K2 · TAE-5.1.3

Which statement about contract testing is consistent with the syllabus?<br>
*Phát biểu nào về contract testing phù hợp với syllabus?*

a) It is limited to checking that responses match a JSON schema<br>
*a) Chỉ giới hạn ở việc kiểm response khớp một JSON schema*

b) It is a type of system testing performed end to end through the user interface by the consumer team<br>
*b) Là một loại system testing thực hiện end to end qua giao diện người dùng bởi đội consumer*

c) It goes beyond schema validation and requires both parties to agree on the allowed interactions<br>
*c) Vượt ra ngoài schema validation và đòi hỏi hai bên đồng thuận về các tương tác được phép*

d) It is performed by the provider team, after the services are released<br>
*d) Do đội provider làm, sau khi các service được release*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · TAE-5.1.3

c) is correct: contract testing goes beyond schema validation, with both parties agreeing on the allowed set of interactions while allowing evolution.<br>
*c) đúng: contract testing vượt ra ngoài schema validation, hai bên đồng thuận tập tương tác được phép và vẫn cho phép tiến hóa.*

a) contradicts "beyond schema validation"; b) it is a type of integration testing; d) consumer-driven contracts exist, and defects are found earlier in the SDLC.<br>
*a) trái với "vượt ra ngoài schema validation"; b) nó là một loại integration testing; d) có consumer-driven contract, và defect được tìm sớm hơn trong SDLC.*

Nguồn: CTAL-TAE v2.0, mục 5.1.3
</details>

**Câu 6** · K2 · TAE-5.1.3

The mobile app team defines how the order service must respond to the requests the app sends. The order service team verifies its service against these expectations. Which approach is this?<br>
*Đội app mobile định nghĩa service đơn hàng phải trả lời thế nào cho các request app gửi. Đội service đơn hàng kiểm service của mình theo các kỳ vọng này. Đây là approach nào?*

a) Consumer-driven contract testing<br>
*a) Consumer-driven contract testing*

b) Keyword-driven testing<br>
*b) Keyword-driven testing*

c) Provider-driven contract testing<br>
*c) Provider-driven contract testing*

d) Schema validation<br>
*d) Schema validation*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · TAE-5.1.3

a) is correct: in the consumer-driven approach the consumer sets its expectations of how the provider shall respond.<br>
*a) đúng: trong consumer-driven, consumer đặt kỳ vọng provider phải trả lời thế nào.*

c) would have the provider create the contract; b) is a scripting approach (3.1.4); d) checks structure against a schema (8.1.1).<br>
*c) là khi provider tạo contract; b) là approach viết script (3.1.4); d) kiểm cấu trúc theo schema (8.1.1).*

Nguồn: CTAL-TAE v2.0, mục 5.1.3
</details>

**Câu 7** · K3 · TAE-5.1.1

A regression suite takes five hours. The team wants a clear picture of SUT quality every morning without slowing down daytime builds. What should the TAE set up?<br>
*Một regression suite chạy mất năm giờ. Đội muốn mỗi sáng có bức tranh rõ về chất lượng SUT mà không làm chậm các build ban ngày. TAE nên thiết lập gì?*

a) Add the full suite to the build phase as a quality gate for every commit<br>
*a) Đưa toàn bộ suite vào build phase làm quality gate cho mọi commit*

b) Convert the suite into configuration tests<br>
*b) Chuyển suite thành configuration test*

c) Run the suite manually once per release<br>
*c) Chạy tay suite mỗi release một lần*

d) Run the suite periodically as a nightly regression in a pipeline<br>
*d) Chạy suite định kỳ dạng nightly regression trong pipeline*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K3 · TAE-5.1.1

d) is correct: pipelines can run longer suites periodically, such as a nightly regression, so the team sees SUT quality in the morning.<br>
*d) đúng: pipeline có thể chạy định kỳ các suite dài, như nightly regression, để sáng ra đội thấy chất lượng SUT.*

a) would slow every build; c) loses the unattended benefit; b) configuration tests check TAF file paths, not SUT regression.<br>
*a) làm chậm mọi build; c) mất lợi ích chạy không cần người trông; b) configuration test kiểm đường dẫn file của TAF, không phải regression của SUT.*

Nguồn: CTAL-TAE v2.0, mục 5.1.1
</details>

## Bẫy của chương này

- System test → continuous deployment; system integration test → continuous delivery.
- Test ở pipeline riêng **không** là quality gate.
- Contract testing vượt ra ngoài schema validation.
- Environment configuration "thường" lưu cùng testware; core library hoặc shared repo chỉ khi nhiều dự án hoặc nhiều TAF.

## Nguồn

- Syllabus CTAL-TAE v2.0 (2024-05-03), mục 5.1.1, 5.1.2, 5.1.3, 8.1.1
- Exam Structures & Rules Tables v1.21, bảng CTAL-TAE v2.0: chương 5 có 6 câu, 8 điểm
