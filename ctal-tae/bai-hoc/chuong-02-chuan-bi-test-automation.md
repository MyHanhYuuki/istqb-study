# Chương 2: chuẩn bị cho test automation

Bài học chương 2 CTAL-TAE v2.0: hạ tầng và testability cần có, automation ở từng environment, phân tích SUT để chọn test automation solution, trình bày kết quả đánh giá tool.

- **Chứng chỉ**: CTAL-TAE v2.0
- **Chương**: 2
- **LO**: TAE-2.1.1, TAE-2.1.2, TAE-2.2.1, TAE-2.2.2
- **Loại**: lý thuyết
- **Thời gian**: 200 phút (180 phút theo syllabus + 20 phút luyện)
- **Trong đề**: 5 câu · 9 điểm (K2 3 câu × 1 điểm, K4 2 câu × 3 điểm)

## Mục tiêu

Học xong bạn làm được:

1. Mô tả nhu cầu cấu hình hạ tầng giúp làm được automation: testability, observability, controllability, architecture transparency (TAE-2.1.1, K2).
2. Giải thích automation được dùng thế nào ở local development, build, integration, preproduction và production environment (TAE-2.1.2, K2).
3. Phân tích một SUT để xác định test automation solution phù hợp (TAE-2.2.1, K4).
4. Trình bày kết quả kỹ thuật của một lần đánh giá tool bằng bảng so sánh (TAE-2.2.2, K4).

## Điểm phải nhớ

| Ý | Nội dung cần nhớ | Mục |
|---|---|---|
| Testability | Có interface phần mềm hỗ trợ test (điều khiển, quan sát SUT); thiết kế và làm **song song** với các tính năng khác; là non-functional requirement nên thường do **software architect** làm, TAE tham gia chỉ chỗ cần cải thiện | 2.1.1 |
| Giải pháp tăng testability | Accessibility identifier (framework tự sinh hoặc dev đặt tay) · system environment variable (đổi tham số ứng dụng qua quản trị) · deployment variable (giống system variable nhưng đặt trước khi deploy) | 2.1.1 |
| Ba khía cạnh thiết kế cho testability | Observability: interface cho thấy bên trong SUT để so actual với expected · Controllability: interface để thao tác lên SUT (UI, function call, TCP/IP, USB, tín hiệu điện) · Architecture transparency: tài liệu kiến trúc rõ component và interface ở mọi test level | 2.1.1 |
| Local development | Tạo phần mềm; component, GUI, API testing; dùng IDE để làm white-box testing sớm | 2.1.2 |
| Build | Build và chạy test kiểm build; local hoặc CI/CD agent; component test, component integration test, static analysis, **không deploy** | 2.1.2 |
| Integration | Release candidate đã tích hợp với hệ thống khác; chạy bộ UI hoặc API test đầy đủ; **chỉ black-box**; **môi trường đầu tiên nên có monitoring** | 2.1.2 |
| Preproduction | Chủ yếu đánh giá non-functional (vd performance efficiency) vì giống production nhất; UAT do business; có monitoring | 2.1.2 |
| Production | Đánh giá functional và non-functional theo thời gian thực; canary release, blue/green deployment, A/B testing | 2.1.2 |
| Yêu cầu cho approach và architecture | Hoạt động test nào tự động · test level · test type · vai trò và kỹ năng · sản phẩm, product line và family · loại SUT tương thích · test data sẵn có và chất lượng · cách giả lập trường hợp không với tới (vd ứng dụng bên thứ ba) | 2.2.1 |
| Bảng so sánh tool | **Tool ở cột, yêu cầu ở hàng**; ô ghi thuộc tính của tool với yêu cầu đó và độ ưu tiên; có thể không có tool nào đáp ứng hết | 2.2.2 |
| Tiêu chí đánh giá tool | Ngôn ngữ, công nghệ, IDE · khả năng cấu hình (environment, run configuration, giá trị động hay tĩnh) · quản lý test data · test type khác nhau có thể cần tool khác nhau · reporting · tích hợp (CI/CD, task tracking, test management) · mở rộng kiến trúc: scalability, maintainability, modifiability, compatibility, reliability | 2.2.2 |
| Ra quyết định | Đề xuất phải được trình bày cho stakeholder phù hợp để duyệt | 2.2.2 |

## Giải thích chi tiết

### Observability và controllability khác nhau thế nào (TAE-2.1.1)

Theo syllabus CTAL-TAE v2.0 mục 2.1.1, hai khía cạnh này trả lời hai câu hỏi khác nhau:
- **Observability** trả lời: test **nhìn thấy** trạng thái bên trong SUT bằng cách nào để so actual với expected?
- **Controllability** trả lời: test **ra lệnh** cho SUT bằng cách nào?

| | **Observability** | **Controllability** | **Architecture transparency** |
|---|---|---|---|
| Ý chính | Interface cho cái nhìn vào bên trong SUT | Interface để thực hiện hành động lên SUT | Tài liệu kiến trúc rõ component và interface |
| Vấn đề nằm ở | Không biết kết quả thật | Không đưa được SUT vào trạng thái cần test | Không biết chỗ nào quan sát, điều khiển được |
| Cách xử lý | Thêm endpoint trạng thái, log, accessibility identifier để đọc | UI element, function call, giao thức (TCP/IP, USB), tín hiệu cho công tắc vật lý hoặc logic | Viết tài liệu kiến trúc cho mọi test level |
| Ngoại lệ | Syllabus không nêu | Syllabus không nêu | Syllabus không nêu |
| Nguồn gốc | 2.1.1 | 2.1.1 | 2.1.1 |

**Ví dụ để phân biệt:**
- Dev thêm endpoint `/health/queue` trả về số message đang chờ để test kiểm hàng đợi đã xả → **observability**.
- Dev thêm API ẩn `POST /test/clock` để test tua đồng hồ hệ thống tới ngày hết hạn gói cước → **controllability**.
- Một cấu hình `FEATURE_PAYMENT_SANDBOX=true` đặt trước khi deploy → **deployment variable** (giải pháp cấu hình cho testability).

**Mẹo nhận ra trong đề thi:**
- "determine whether actual results equal expected", "insight" → observability.
- "perform actions", "switches", "protocols" → controllability.
- **Bẫy:** testability không phải việc "để sau khi xong tính năng"; syllabus nói thiết kế **song song**.
- **Bẫy:** người làm chính là **software architect**, TAE chỉ tham gia; lựa chọn "TAE chịu trách nhiệm chính về testability" sai.

Nguồn: Syllabus CTAL-TAE v2.0, mục 2.1.1.

### Build environment và integration environment khác nhau thế nào (TAE-2.1.2)

Theo syllabus CTAL-TAE v2.0 mục 2.1.2, hai môi trường trả lời hai câu hỏi khác nhau:
- **Build environment** trả lời: build vừa tạo ra **có đúng không**, trước khi deploy đi đâu?
- **Integration environment** trả lời: release candidate **có chạy được cùng hệ thống khác không**?

| | **Build** | **Integration** |
|---|---|---|
| Ý chính | Build phần mềm và chạy test kiểm tính đúng của build trong DevOps | Release candidate đã tích hợp đầy đủ với hệ thống khác |
| Loại test | Low-level: component, component integration; static analysis | Bộ automated test đầy đủ qua UI hoặc API; system integration, acceptance |
| White-box / black-box | Syllabus không nêu; chỉ nói low-level test và static analysis | **Chỉ black-box** |
| Deploy | Không deploy sang môi trường khác | Đã deploy |
| Monitoring | Syllabus không nêu | Môi trường **đầu tiên** nên có monitoring để điều tra failure |
| Nằm ở đâu | Local development environment hoặc CI/CD agent | Môi trường system integration riêng |

**Ví dụ để phân biệt:**
- GitHub Actions runner chạy `pytest tests/unit` và linter ngay sau khi build wheel → **build environment**.
- Bản RC của app đặt vé được deploy cạnh cổng thanh toán sandbox, chạy 300 API test và theo dõi log bằng monitoring → **integration environment**.
- Đội đo response time 2.000 user ảo trên bản sao giống production → **preproduction**.
- Phát hành 5 % người dùng trước rồi theo dõi lỗi → **production**, canary release.

**Mẹo nhận ra trong đề thi:**
- "without actual deployment", "static analysis", "CI/CD agent" → build.
- "first environment where monitoring should be present", "release candidate", "no white-box" → integration.
- "resembles production", "performance efficiency", "user acceptance" → preproduction.
- **Bẫy:** non-functional test chạy được ở **mọi** môi trường; preproduction chỉ là nơi được tập trung thêm.

Nguồn: Syllabus CTAL-TAE v2.0, mục 2.1.2.

### Phân tích SUT (2.2.1) và đánh giá tool (2.2.2) khác nhau thế nào (TAE-2.2.1, TAE-2.2.2)

Hai LO K4 này đi liền nhau nhưng trả lời hai câu hỏi khác nhau:
- **Phân tích SUT** trả lời: test automation solution **cần đáp ứng những yêu cầu gì**?
- **Đánh giá tool** trả lời: **tool nào** đáp ứng các yêu cầu đó tốt đến đâu, và trình bày cho stakeholder thế nào?

| | **Phân tích SUT (2.2.1)** | **Đánh giá tool (2.2.2)** |
|---|---|---|
| Ý chính | Thu thập yêu cầu cho approach và architecture | So sánh tool theo các yêu cầu đã thu thập |
| Đầu vào | SUT, phạm vi, stakeholder (manual tester, business, BA) | Yêu cầu từ 2.2.1 |
| Đầu ra | Danh sách yêu cầu: hoạt động, level, type, vai trò, sản phẩm, loại SUT, test data, cách giả lập | Bảng so sánh: tool ở cột, yêu cầu ở hàng, ô ghi thuộc tính và ưu tiên |
| Lưu ý syllabus nêu | Nên làm cùng stakeholder để tìm nhiều risk và cách giảm nhất | Có thể không có tool nào đáp ứng hết; đề xuất phải trình stakeholder duyệt |
| Nguồn gốc | 2.2.1 | 2.2.2 |

**Ví dụ phân tích (SUT ứng dụng giao đồ ăn):**
- SUT gồm app mobile, web admin và REST API; cổng thanh toán là bên thứ ba không truy cập được ở test environment.
- Yêu cầu rút ra: tự động test execution (không cần test generation) · level system và system integration · type functional và performance · đội 2 TAE Python và 3 manual tester · phải hỗ trợ cả mobile, web, API · test data đơn hàng cần sinh lại mỗi lần · cổng thanh toán phải **giả lập** bằng mock.

**Bảng so sánh mẫu (diễn giải từ cấu trúc syllabus mô tả):**

| Yêu cầu (hàng) | Ưu tiên | Tool A | Tool B | Tool C |
|---|---|---|---|---|
| Ngôn ngữ Python | Cao | Có | Không (chỉ JavaScript) | Có |
| Web + mobile | Cao | Chỉ web | Web + mobile | Web + mobile qua plugin |
| Report tích hợp CI/CD | Trung bình | Có (JUnit XML) | Có | Có |
| Quản lý test data | Trung bình | Qua fixture | Hạn chế | Qua file dữ liệu |

**Mẹo nhận ra trong đề thi:**
- Đối chiếu từng chi tiết của tình huống với danh sách yêu cầu của 2.2.1 và tiêu chí đánh giá tool của 2.2.2.
- **Bẫy:** bảng so sánh có **tool ở cột**, **yêu cầu ở hàng**; lựa chọn đảo ngược là sai.
- **Bẫy:** "chọn tool đáp ứng 100 % yêu cầu, nếu không có thì tự viết tool" không có trong syllabus; syllabus chấp nhận có thể cần một bộ tool.
- **Bẫy:** quyết định cuối không do TAE tự chốt; đề xuất phải được stakeholder phù hợp duyệt.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** câu K4 của chương này thường là một tình huống dài, hỏi yêu cầu nào cần xét hoặc kết luận nào đúng từ bảng so sánh.

Nguồn: Syllabus CTAL-TAE v2.0, mục 2.2.1, 2.2.2.

## Ví dụ thực tế

Mục 2.1.1 nêu accessibility identifier (framework tự sinh hoặc developer đặt tay) và system environment variable là giải pháp tăng testability.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** đoạn code dưới đây dùng `data-testid` làm accessibility identifier đặt tay và biến `BASE_URL` để chọn environment; tên thuộc tính, tên biến và tool là lựa chọn minh họa.

```python
# Dev đặt data-testid (accessibility identifier đặt tay); test đọc URL từ biến môi trường
import os
BASE_URL = os.environ.get("BASE_URL", "http://localhost:8000")   # local, build, integration...

def test_add_to_cart(page):
    page.goto(f"{BASE_URL}/product/42")
    page.get_by_test_id("add-to-cart").click()                    # controllability
    assert page.get_by_test_id("cart-count").inner_text() == "1"  # observability
```

## Câu luyện

**Câu 1** · K2 · TAE-2.1.1

Who usually performs the work of designing testability into the SUT, according to the syllabus?<br>
*Theo syllabus, ai thường thực hiện việc thiết kế testability cho SUT?*

a) The test manager, after system testing is complete<br>
*a) Test manager, sau khi system testing hoàn tất*

b) The software architect, often with the involvement of a TAE<br>
*b) Software architect, thường có sự tham gia của TAE*

c) The TAE, once the features have been implemented<br>
*c) TAE, khi các tính năng đã được làm xong*

d) The business analyst, while users are performing acceptance testing<br>
*d) Business analyst, trong lúc người dùng đang làm acceptance testing*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · TAE-2.1.1

b) is correct: testability is a non-functional requirement, generally handled by a software architect, often with a TAE identifying areas for improvement.<br>
*b) đúng: testability là non-functional requirement, thường do software architect làm, TAE thường tham gia chỉ ra chỗ cần cải thiện.*

a), c), d) are wrong: testability is designed in parallel with the other features, not after them.<br>
*a), c), d) sai: testability được thiết kế song song với các tính năng khác, không phải sau đó.*

Nguồn: CTAL-TAE v2.0, mục 2.1.1
</details>

**Câu 2** · K2 · TAE-2.1.1

Developers add an API that lets tests set the system clock to a future date. Which aspect of design for testability does this MAINLY support?<br>
*Developer thêm một API cho phép test đặt đồng hồ hệ thống tới một ngày trong tương lai. API này CHỦ YẾU hỗ trợ khía cạnh nào của thiết kế cho testability?*

a) Architecture transparency<br>
*a) Architecture transparency*

b) Controllability<br>
*b) Controllability*

c) Observability<br>
*c) Observability*

d) Portability<br>
*d) Portability*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · TAE-2.1.1

b) is correct: the interface is used to perform actions on the SUT.<br>
*b) đúng: interface này dùng để thực hiện hành động lên SUT.*

c) is about getting insight into the SUT; a) is about architecture documentation; d) is not one of the three aspects.<br>
*c) là nhìn vào bên trong SUT; a) là tài liệu kiến trúc; d) không thuộc ba khía cạnh.*

Nguồn: CTAL-TAE v2.0, mục 2.1.1
</details>

**Câu 3** · K2 · TAE-2.1.2

In which environment does the syllabus say monitoring should be present for the first time?<br>
*Theo syllabus, môi trường nào là nơi đầu tiên nên có monitoring?*

a) Build environment<br>
*a) Build environment*

b) Integration environment<br>
*b) Integration environment*

c) Local development environment<br>
*c) Local development environment*

d) Preproduction environment<br>
*d) Preproduction environment*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · TAE-2.1.2

b) is correct: the integration environment is the first where monitoring should be present to support investigating failures.<br>
*b) đúng: integration environment là nơi đầu tiên nên có monitoring để hỗ trợ điều tra failure.*

d) is also monitored, but it comes later; a) and c) are not described with monitoring.<br>
*d) cũng có monitoring nhưng đến sau; a) và c) không được mô tả có monitoring.*

Nguồn: CTAL-TAE v2.0, mục 2.1.2
</details>

**Câu 4** · K2 · TAE-2.1.2

Which activity BEST fits the build environment?<br>
*Hoạt động nào hợp NHẤT với build environment?*

a) Running black-box system integration tests against a release candidate<br>
*a) Chạy black-box system integration test trên một release candidate*

b) Running load tests on an environment that closely resembles production<br>
*b) Chạy load test trên môi trường gần giống production nhất*

c) Running A/B tests while real users interact with the deployed system in real time<br>
*c) Chạy A/B test khi người dùng thật đang dùng hệ thống đã deploy theo thời gian thực*

d) Running component tests and static analysis on a CI/CD agent without deployment<br>
*d) Chạy component test và static analysis trên CI/CD agent mà không deploy*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · TAE-2.1.2

d) is correct: low-level tests and static analysis are performed in the build environment without deploying to other environments.<br>
*d) đúng: test mức thấp và static analysis chạy ở build environment mà không deploy sang môi trường khác.*

a) integration environment; c) production; b) preproduction.<br>
*a) integration environment; c) production; b) preproduction.*

Nguồn: CTAL-TAE v2.0, mục 2.1.2
</details>

**Câu 5** · K4 · TAE-2.2.1

A TAE analyzes an insurance platform before proposing a test automation solution. Facts gathered:<br>
*Một TAE phân tích một nền tảng bảo hiểm trước khi đề xuất test automation solution. Các dữ kiện thu được:*

- The platform has a web portal, a REST API and a nightly batch job.<br>
  *Nền tảng có web portal, REST API và một batch job chạy hằng đêm.*
- Premium calculation calls an external rating service that is not reachable from test environments.<br>
  *Việc tính phí gọi một dịch vụ định giá bên ngoài không truy cập được từ test environment.*
- Five manual testers will design tests; two TAEs will maintain the framework.<br>
  *Năm manual tester sẽ thiết kế test; hai TAE sẽ bảo trì framework.*
- The company plans to launch two more products on the same platform next year.<br>
  *Công ty dự định ra mắt thêm hai sản phẩm trên cùng nền tảng vào năm sau.*

Which requirement for the test automation approach is MOST directly driven by the second fact?<br>
*Yêu cầu nào cho test automation approach bắt nguồn TRỰC TIẾP NHẤT từ dữ kiện thứ hai?*

a) Which software products and product lines the solution must support<br>
*a) Solution phải hỗ trợ những sản phẩm và product line nào*

b) Which test roles and skill sets the solution must support<br>
*b) Solution phải hỗ trợ những vai trò test và bộ kỹ năng nào*

c) How to emulate cases that cannot be reached, such as third-party services<br>
*c) Cách giả lập các trường hợp không với tới được, ví dụ dịch vụ bên thứ ba*

d) Which test process activities, such as test generation, should be automated<br>
*d) Những hoạt động nào của quy trình test, ví dụ test generation, nên được tự động*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K4 · TAE-2.2.1

c) is correct: an unreachable external service matches the requirement "methods to emulate unreachable cases" (e.g., third-party applications).<br>
*c) đúng: dịch vụ bên ngoài không với tới được ứng với yêu cầu "cách giả lập trường hợp không với tới được" (vd ứng dụng bên thứ ba).*

a) is driven by the fourth fact; b) by the third fact; d) is not linked to the second fact.<br>
*a) bắt nguồn từ dữ kiện thứ tư; b) từ dữ kiện thứ ba; d) không liên quan dữ kiện thứ hai.*

Nguồn: CTAL-TAE v2.0, mục 2.2.1
</details>

**Câu 6** · K4 · TAE-2.2.2

A TAE compares three tools in a table. Requirements and priorities:<br>
*Một TAE so sánh ba tool trong một bảng. Yêu cầu và độ ưu tiên:*

| Requirement / Yêu cầu | Priority / Ưu tiên | Tool X | Tool Y | Tool Z |
|---|---|---|---|---|
| Same language as SUT (Java) / Cùng ngôn ngữ với SUT (Java) | High / Cao | Yes / Có | Yes / Có | No / Không |
| Integrates with the CI/CD server / Tích hợp CI/CD server | High / Cao | No / Không | Yes / Có | Yes / Có |
| Built-in test data management / Có sẵn quản lý test data | Low / Thấp | Yes / Có | No / Không | Yes / Có |
| Mobile support / Hỗ trợ mobile | Medium / Trung bình | Yes / Có | Yes / Có | Yes / Có |

Which conclusion is BEST supported by the table?<br>
*Kết luận nào được bảng ủng hộ TỐT NHẤT?*

a) Tool X, because it meets the most requirements, including built-in test data management<br>
*a) Tool X, vì đáp ứng nhiều yêu cầu nhất, kể cả quản lý test data có sẵn*

b) Tool Y, because it meets the high- and medium-priority requirements<br>
*b) Tool Y, vì đáp ứng các yêu cầu ưu tiên cao và trung bình*

c) Tool Z, because it meets the CI/CD and test data requirements<br>
*c) Tool Z, vì đáp ứng yêu cầu CI/CD và test data*

d) No tool can be proposed, because each tool misses at least one requirement<br>
*d) Không đề xuất được tool nào, vì tool nào cũng thiếu ít nhất một yêu cầu*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K4 · TAE-2.2.2

b) is correct: Tool Y misses only the low-priority requirement; the table exists to weigh tools against requirements and priorities.<br>
*b) đúng: Tool Y chỉ thiếu yêu cầu ưu tiên thấp; bảng dùng để cân tool theo yêu cầu và độ ưu tiên.*

a) Every tool meets three of the four requirements, so X does not meet the most; it also fails a high-priority requirement (CI/CD).<br>
*a) Cả ba tool đều đáp ứng ba trên bốn yêu cầu nên X không phải nhiều nhất; X còn trượt một yêu cầu ưu tiên cao (CI/CD).*

c) Tool Z fails the high-priority language requirement.<br>
*c) Tool Z trượt yêu cầu ngôn ngữ ưu tiên cao.*

d) The syllabus says a single tool may not fit all requirements; a proposal is still made.<br>
*d) Syllabus nói có thể không có một tool nào đáp ứng hết; vẫn đưa ra đề xuất.*

Nguồn: CTAL-TAE v2.0, mục 2.2.2
</details>

**Câu 7** · K2 · TAE-2.1.2

Which practice does the syllabus associate with testing in the production environment?<br>
*Syllabus gắn thực hành nào với việc kiểm thử ở production environment?*

a) Blue/green deployment<br>
*a) Blue/green deployment*

b) Code formatting in the IDE<br>
*b) Định dạng code trong IDE*

c) Configuration tests of the TAF<br>
*c) Configuration test cho TAF*

d) White-box component testing<br>
*d) White-box component testing*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · TAE-2.1.2

a) is correct: canary release, blue/green deployment and A/B testing are the syllabus examples that enable testing in production.<br>
*a) đúng: canary release, blue/green deployment và A/B testing là ví dụ syllabus nêu cho testing in production.*

b) and d) belong to the local development environment; c) runs during the build of the TAF/TAS (5.1.1).<br>
*b) và d) thuộc local development environment; c) chạy khi build TAF/TAS (5.1.1).*

Nguồn: CTAL-TAE v2.0, mục 2.1.2, 5.1.1
</details>

## Bẫy của chương này

- Integration environment **không** có white-box testing.
- Testability là việc của kiến trúc SUT, làm **song song**, không phải việc "TAE thêm sau".
- Bảng so sánh tool: tool ở **cột**, yêu cầu ở **hàng**.
- K4 thường nhiều dữ kiện gây nhiễu: gạch từng dữ kiện, nối với đúng mục trong danh sách yêu cầu của 2.2.1.

## Nguồn

- Syllabus CTAL-TAE v2.0 (2024-05-03), mục 2.1.1, 2.1.2, 2.2.1, 2.2.2
- Exam Structures & Rules Tables v1.21, bảng CTAL-TAE v2.0: chương 2 có 5 câu, 9 điểm
