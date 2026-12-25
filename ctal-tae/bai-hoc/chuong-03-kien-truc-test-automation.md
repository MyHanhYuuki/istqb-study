# Chương 3: kiến trúc test automation

Bài học chương 3 CTAL-TAE v2.0: gTAA và các capability, thiết kế TAS qua TAA, chia layer cho TAF, các approach viết automated test case, design principle và design pattern.

- **Chứng chỉ**: CTAL-TAE v2.0
- **Chương**: 3
- **LO**: TAE-3.1.1, TAE-3.1.2, TAE-3.1.3, TAE-3.1.4, TAE-3.1.5
- **Loại**: lý thuyết
- **Thời gian**: 240 phút (210 phút theo syllabus + 30 phút luyện)
- **Trong đề**: 6 câu · 10 điểm (K2 2 câu × 1 điểm, K3 4 câu × 2 điểm; TAE-3.1.4 có 2 câu)

## Mục tiêu

Học xong bạn làm được:

1. Giải thích các interface của gTAA và bốn capability chính: test generation, test definition, test execution, test adaptation (TAE-3.1.1, K2).
2. Giải thích TAA cần giải quyết những gì khi thiết kế một TAS (TAE-3.1.2, K2).
3. Áp dụng ba layer của TAF: test scripts, business logic, core libraries (TAE-3.1.3, K3).
4. Áp dụng đúng approach cho tình huống: capture/playback, linear scripting, structured scripting, TDD, DDT, KDT, BDD (TAE-3.1.4, K3).
5. Áp dụng OOP, SOLID và các pattern facade, singleton, page object model, flow model (TAE-3.1.5, K3).

## Điểm phải nhớ

| Ý | Nội dung cần nhớ | Mục |
|---|---|---|
| gTAA | Khái niệm thiết kế mức cao, cho góc nhìn trừu tượng về giao tiếp giữa test automation và các hệ thống nối với nó; nêu các capability cần có khi thiết kế TAA | 3.1.1 |
| Bốn interface của gTAA | SUT interface: nối SUT với TAF · Project management: tiến độ phát triển automation · Test management: ánh xạ định nghĩa test case với automated test case · Configuration management: CI/CD pipeline, environment, testware | 3.1.1 |
| Test generation | Thiết kế test case tự động từ test model (model-based testing); **capability tùy chọn** | 3.1.1 |
| Test definition | Định nghĩa và hiện thực test case, test suite; tách định nghĩa test khỏi SUT và tool; test mức cao và thấp nằm trong test data, test case, test library | 3.1.1 |
| Test execution | Chạy test tự động và **test logging**; có test execution tool, component logging và reporting | 3.1.1 |
| Test adaptation | Adaptor nối test với component, interface của SUT qua API, protocol, service | 3.1.1 |
| TAS | Xác định từ yêu cầu functional, non-functional, kỹ thuật của SUT và tool cần có; làm bằng tool thương mại hoặc open-source, có thể cần adaptor riêng cho SUT | 3.1.2 |
| TAA phải giải quyết | Chọn tool và thư viện · phát triển plugin, component · yêu cầu kết nối, interface (firewall, database, URL, mock/stub, message queue, protocol) · nối test management và defect management tool · dùng version control và repository | 3.1.2 |
| TAF | Nền móng của TAS; thường gồm test harness (test runner), test library, test script, test suite | 3.1.3 |
| Số layer | Giữ **ít** layer; mỗi mục đích một layer làm thiết kế phức tạp | 3.1.3 |
| Test scripts layer | Kho test case và annotation của test suite; gọi business logic; **không gọi thẳng core libraries** | 3.1.3 |
| Business logic layer | Thư viện **phụ thuộc SUT**; kế thừa class của core hoặc dùng facade của core; cấu hình TAF chạy với SUT | 3.1.3 |
| Core libraries layer | Thư viện **độc lập SUT**; dùng lại cho mọi dự án cùng development stack; nền cho nhiều TAF | 3.1.3 |
| Approach | Capture/playback · linear scripting · structured scripting · TDD · DDT (dựa trên structured) · KDT (thường dựa trên DDT) · BDD | 3.1.4 |
| Principle | OOP: encapsulation, abstraction, inheritance, polymorphism · SOLID | 3.1.5 |
| Pattern quan trọng | Facade (giấu chi tiết) · singleton (một driver giao tiếp SUT) · page object model (locator ở một chỗ) · flow model (facade thêm trên page object, "double facade") | 3.1.5 |

## Giải thích chi tiết

### gTAA và TAA khác nhau thế nào (TAE-3.1.1, TAE-3.1.2)

Theo syllabus CTAL-TAE v2.0 mục 3.1.1 và 3.1.2, ba khái niệm lồng nhau trả lời ba câu hỏi khác nhau:
- **gTAA** trả lời: về **nguyên tắc chung**, test automation giao tiếp với những hệ thống nào và cần những capability gì?
- **TAA** trả lời: với **dự án này**, thiết kế kỹ thuật của TAS là gì?
- **TAS** trả lời: giải pháp **thực tế** gồm tool, framework, adaptor nào?

| | **gTAA** | **TAA** | **TAS** |
|---|---|---|---|
| Ý chính | Khái niệm thiết kế mức cao, trừu tượng | Thiết kế kỹ thuật của TAS | Giải pháp hiện thực |
| Vấn đề nằm ở | Kết nối với SUT, project management, test management, configuration management | Chọn tool, plugin, kết nối, nối tool quản lý, version control | Tool thương mại / open-source và adaptor riêng cho SUT |
| Cách dùng | Checklist capability khi thiết kế TAA | Bản thiết kế khi dựng TAS | Thứ chạy thật hằng ngày |
| Ngoại lệ | Test generation là tùy chọn | Syllabus không nêu | Có thể cần adaptor riêng |
| Nguồn gốc | 3.1.1, figure 1 | 3.1.2 | 3.1.2 |

**Ví dụ để phân biệt các interface gTAA:**
- Dashboard Jira cho thấy 40/60 test case đã được tự động → **project management interface**.
- Mỗi automated test gắn ID test case `TC-123` trong tool test management → **test management interface**.
- Pipeline lấy testware từ Git, deploy lên môi trường staging → **configuration management interface**.
- Adaptor gọi REST API và driver điều khiển trình duyệt → **SUT interface** (dùng capability test adaptation).

**Mẹo nhận ra trong đề thi:**
- "mapping test case definitions and automated test cases" → test management interface.
- "development progress" → project management interface.
- "adaptors via APIs, protocols, services" → test adaptation.
- **Bẫy:** test generation là capability **tùy chọn**; lựa chọn "gTAA bắt buộc có test generation" sai.
- **Bẫy:** test logging thuộc **test execution**, không phải test definition.

Nguồn: Syllabus CTAL-TAE v2.0, mục 3.1.1, 3.1.2.

### Business logic layer và core libraries layer khác nhau thế nào (TAE-3.1.3)

Theo syllabus CTAL-TAE v2.0 mục 3.1.3, hai layer dưới trả lời hai câu hỏi khác nhau:
- **Core libraries** trả lời: phần nào **không phụ thuộc SUT**, dùng lại cho mọi dự án cùng stack?
- **Business logic** trả lời: phần nào **biết về SUT này** (trang, API, luồng nghiệp vụ)?

| | **Test scripts** | **Business logic** | **Core libraries** |
|---|---|---|---|
| Ý chính | Kho test case, annotation test suite | Thư viện phụ thuộc SUT | Thư viện độc lập SUT |
| Gọi tới | Business logic (test step, user flow, API call) | Core (kế thừa hoặc qua facade) | Tool, driver |
| Cấm | Gọi thẳng core | Syllabus không nêu | Chứa logic riêng của một SUT |
| Dùng lại | Trong dự án | Trong các TAF của cùng SUT | Nhiều dự án, nhiều TAF cùng stack |
| Nguồn gốc | 3.1.3, figure 2 | 3.1.3 | 3.1.3, figure 3 |

**Ví dụ để phân biệt (dự án Playwright Python):**
- `core/browser.py` khởi tạo trình duyệt, chụp screenshot, ghi log → **core libraries**.
- `pages/checkout_page.py`, `flows/checkout_flow.py` biết locator và luồng thanh toán của shop → **business logic**.
- `tests/test_checkout.py` chỉ gọi `checkout_flow.pay_with_card(...)` và assert → **test scripts**.
- Test script gọi thẳng `core.browser.click("#pay")` → **vi phạm** quy tắc layer.

**Mẹo nhận ra trong đề thi:**
- Hàm có phụ thuộc SUT không? Không → core libraries. Có → business logic (3.1.3).
- **Bẫy:** "mỗi mục đích một layer để tách bạch nhất" sai; syllabus khuyên giữ **ít** layer.
- **Bẫy:** scaling: dự án thứ hai dùng lại **core libraries**, không dùng lại business logic của SUT khác.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** câu K3 về layer thường cho một đoạn mô tả hoặc code rồi hỏi đặt hàm vào layer nào, hoặc chỗ nào vi phạm.

Nguồn: Syllabus CTAL-TAE v2.0, mục 3.1.3.

### Linear, structured, data-driven và keyword-driven khác nhau thế nào (TAE-3.1.4)

Theo syllabus CTAL-TAE v2.0 mục 3.1.4, các approach là các bậc thang, mỗi bậc trả lời một câu hỏi:
- **Capture/playback**: ghi lại thao tác tay thành script, cần ít kỹ năng nhất.
- **Linear scripting**: viết hoặc sửa script tuần tự, **không có thư viện riêng** do TAE làm.
- **Structured scripting**: có **thư viện tái sử dụng** (test step, user journey), tách business logic khỏi script.
- **Data-driven (DDT)**: trên structured, **cùng script chạy với nhiều bộ dữ liệu** từ file.
- **Keyword-driven (KDT)**: test case là **bảng keyword + dữ liệu**, keyword định nghĩa theo góc nhìn người dùng; thường dựa trên DDT.

| | **Capture/playback** | **Linear** | **Structured** | **DDT** | **KDT** |
|---|---|---|---|---|---|
| Ưu điểm chính | Dễ bắt đầu | Dễ bắt đầu, sửa dễ hơn capture | Dễ bảo trì, scale, port, evolve; tách business logic | Mở rộng test nhanh qua dữ liệu; test analyst tự thêm test bằng file dữ liệu | Test analyst, BA tham gia viết test; dùng được cho test thủ công |
| Nhược điểm chính | Khó bảo trì; SUT phải có sẵn khi ghi; phụ thuộc phiên bản SUT | Khó bảo trì; SUT phải có sẵn; cần chút lập trình | Cần lập trình; đầu tư TAF ban đầu tốn thời gian | Có thể cần quản lý test data | Làm và bảo trì keyword phức tạp; tốn công cho hệ thống nhỏ |
| Hợp khi | Phạm vi nhỏ, SUT ít đổi | Phạm vi nhỏ, SUT ít đổi | Dự án dài hạn | Nhiều bộ dữ liệu cho cùng luồng | Nhiều người không lập trình cần viết test |

TDD và BDD là **phương pháp phát triển**, nhưng làm đúng thì sinh ra automated test:

| | **TDD** | **BDD** |
|---|---|---|
| Ý chính | Red → green → refactor, ở mức component | Acceptance criteria dạng given / when / then trong feature file, tool BDD chạy được |
| Ưu điểm | Code chất lượng hơn, testability tốt hơn, dễ đạt code coverage, giảm defect lan lên level cao | Cải thiện giao tiếp dev, business, tester; scenario bảo đảm coverage đặc tả; dùng cho nhiều level của test pyramid |
| Nhược điểm | Mất thời gian làm quen; làm sai cho cảm giác an toàn giả | Vẫn phải tự thêm negative test, edge case; nhiều đội tưởng BDD chỉ là viết test bằng ngôn ngữ tự nhiên; step phức tạp làm debug khó |

**Ví dụ để phân biệt:**
- Tester bật recorder, click qua luồng đăng ký, lưu file script không sửa → **capture/playback** (no-code nếu tool không lộ code, low-code nếu có).
- Một file `test_signup.py` 80 dòng lệnh tuần tự, không hàm dùng chung → **linear scripting**.
- `signup_flow.register(user)` dùng ở 15 test → **structured scripting**.
- `@pytest.mark.parametrize` đọc 50 dòng từ `users.csv` → **DDT**.
- File bảng: `Open login | Enter credentials | admin, 123 | Verify dashboard` → **KDT**.

**Mẹo nhận ra trong đề thi:**
- "same script, different data files" → DDT; "keywords from a user's perspective", "table of test steps" → KDT.
- "test analysts with less dependency on technical test analysts" → DDT (ưu điểm syllabus nêu cho DDT).
- "huge effort for smaller systems" → nhược điểm của KDT.
- **Bẫy:** "BDD chỉ là cách viết test bằng ngôn ngữ tự nhiên" là hiểu sai mà syllabus gọi tên.
- **Bẫy:** capture/playback và linear đều có nhược điểm "SUT phải có sẵn khi capture".

Nguồn: Syllabus CTAL-TAE v2.0, mục 3.1.4.

### Page object model và flow model pattern khác nhau thế nào (TAE-3.1.5)

Theo syllabus CTAL-TAE v2.0 mục 3.1.5, hai pattern trả lời hai câu hỏi khác nhau:
- **Page object model** trả lời: khi **cấu trúc trang** đổi, sửa locator ở **một chỗ** thế nào?
- **Flow model** trả lời: khi **nhiều test dùng chung một chuỗi thao tác**, gom các bước đó ở đâu?

| | **Facade** | **Singleton** | **Page object model** | **Flow model** |
|---|---|---|---|---|
| Ý chính | Giấu chi tiết, chỉ lộ thứ tester cần | Chỉ một instance | Một class "page model" cho mỗi trang | Facade thêm trên các page object, chứa user action |
| Vấn đề nằm ở | Test biết quá nhiều chi tiết | Nhiều driver cùng nói chuyện với SUT | Locator rải rác trong test | Chuỗi bước lặp lại trong nhiều test |
| Cách xử lý | Lớp giao diện đơn giản | Một driver duy nhất | Sửa locator trong page model | Double facade, tái dùng test step |
| Nguồn gốc | 3.1.5 | 3.1.5 | 3.1.5 | 3.1.5, "mở rộng của page object model" |

**Mẹo nhận ra trong đề thi:**
- "only one driver communicates with the SUT" → singleton.
- "update locator in only one place" → page object model.
- "double facade", "user actions reused across scripts" → flow model.
- **Bẫy:** syllabus viết "ba pattern quan trọng nhất với TAE" nhưng mô tả bốn pattern: facade, singleton, page object model và flow model (flow model là phần **mở rộng** của page object model). Syllabus không chỉ rõ ba pattern nào; nhận định: nắm đủ cả bốn và mục đích của từng pattern.
- Ghi chú nguồn: syllabus mục 3.1.5 viết chữ I của SOLID là "interface substitution"; khi thi, chữ I theo đúng tên này.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** trong tài liệu lập trình, chữ I của SOLID thường được gọi là interface segregation principle.

Nguồn: Syllabus CTAL-TAE v2.0, mục 3.1.5.

## Ví dụ thực tế

Ba layer của TAF (mục 3.1.3) và các pattern singleton, page object model, flow model (mục 3.1.5) đặt cạnh nhau.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** cách chia thư mục `core/`, `pages/`, `flows/`, `tests/` và code pytest + Playwright dưới đây là một cách hiện thực minh họa; syllabus không quy định tên thư mục hay tool.

```python
# core/driver.py  (core libraries: không biết gì về SUT, singleton driver)
class Driver:
    _instance = None
    @classmethod
    def get(cls, playwright):
        if cls._instance is None:
            cls._instance = playwright.chromium.launch().new_page()
        return cls._instance

# pages/login_page.py  (business logic: page object, locator ở một chỗ)
class LoginPage:
    def __init__(self, page): self.page = page
    def open(self): self.page.goto("/login")
    def submit(self, email, pwd):
        self.page.get_by_label("Email").fill(email)
        self.page.get_by_label("Password").fill(pwd)
        self.page.get_by_role("button", name="Sign in").click()

# flows/auth_flow.py  (business logic: flow model, facade trên page object)
class AuthFlow:
    def __init__(self, page): self.login = LoginPage(page)
    def sign_in_as(self, user):
        self.login.open(); self.login.submit(user.email, user.pwd)

# tests/test_orders.py  (test scripts: chỉ gọi business logic)
def test_customer_sees_orders(page, customer):
    AuthFlow(page).sign_in_as(customer)
    assert page.get_by_role("heading", name="My orders").is_visible()
```

## Câu luyện

**Câu 1** · K2 · TAE-3.1.1

Which gTAA interface describes the mapping between test case definitions and automated test cases?<br>
*Interface nào của gTAA mô tả ánh xạ giữa định nghĩa test case và automated test case?*

a) Configuration management interface<br>
*a) Configuration management interface*

b) Project management interface<br>
*b) Project management interface*

c) SUT interface<br>
*c) SUT interface*

d) Test management interface<br>
*d) Test management interface*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · TAE-3.1.1

d) is correct: the test management interface describes this mapping.<br>
*d) đúng: test management interface mô tả ánh xạ này.*

a) covers CI/CD pipelines, environments and testware; b) covers automation development progress; c) connects the SUT and the TAF.<br>
*a) gồm CI/CD pipeline, environment, testware; b) là tiến độ phát triển automation; c) nối SUT với TAF.*

Nguồn: CTAL-TAE v2.0, mục 3.1.1
</details>

**Câu 2** · K2 · TAE-3.1.2

Which item is the test automation architecture (TAA) expected to address?<br>
*Test automation architecture (TAA) cần giải quyết mục nào?*

a) Identifying connectivity requirements such as firewalls, message queues and mocks<br>
*a) Xác định yêu cầu kết nối như firewall, message queue và mock*

b) Approving the test budget and the schedule for the next release with the project sponsor<br>
*b) Duyệt ngân sách và lịch test cho bản phát hành sau cùng nhà tài trợ dự án*

c) Defining the acceptance criteria of user stories together with the product owner<br>
*c) Định nghĩa acceptance criteria của user story cùng product owner*

d) Prioritizing defects reported by end users<br>
*d) Ưu tiên các defect do người dùng cuối báo*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · TAE-3.1.2

a) is correct: connectivity and interface requirements are one of the items the TAA addresses.<br>
*a) đúng: yêu cầu kết nối và interface là một mục TAA phải giải quyết.*

b), c), d) are management or business activities, not part of the technical design of the TAS.<br>
*b), c), d) là việc quản lý hoặc nghiệp vụ, không thuộc thiết kế kỹ thuật của TAS.*

Nguồn: CTAL-TAE v2.0, mục 3.1.2
</details>

**Câu 3** · K3 · TAE-3.1.3

A TAE reviews this structure of a TAF:<br>
*Một TAE review cấu trúc TAF sau:*

- `core/http_client.py`: generic HTTP calls, retries and logging<br>
  *`core/http_client.py`: gọi HTTP chung, retry và logging*
- `business/order_api.py`: order endpoints of the shop SUT, built on `http_client`<br>
  *`business/order_api.py`: các endpoint đơn hàng của SUT shop, dựng trên `http_client`*
- `tests/test_refund.py`: calls `order_api.create_order()` and then calls `http_client.post("/refunds", ...)` directly<br>
  *`tests/test_refund.py`: gọi `order_api.create_order()` rồi gọi thẳng `http_client.post("/refunds", ...)`*

What should the TAE recommend?<br>
*TAE nên đề xuất gì?*

a) Move `order_api.py` into the core libraries layer so tests can reuse it<br>
*a) Chuyển `order_api.py` vào core libraries layer để test dùng lại được*

b) Add a refund function to the business logic layer and call it from the test<br>
*b) Thêm hàm refund vào business logic layer và gọi hàm đó từ test*

c) Add a dedicated layer for refund calls, placed between the test scripts and the core libraries<br>
*c) Thêm một layer riêng cho các lời gọi refund, đặt giữa test scripts và core libraries*

d) Keep the direct call, because the core library is independent of the SUT<br>
*d) Giữ lời gọi trực tiếp, vì core library độc lập với SUT*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · TAE-3.1.3

b) is correct: test scripts call the business logic layer and should not call the core libraries directly; the refund endpoint is SUT-specific, so it belongs in business logic.<br>
*b) đúng: test script gọi business logic layer, không gọi thẳng core libraries; endpoint refund là riêng của SUT nên thuộc business logic.*

a) would put SUT-dependent code into the SUT-independent layer; c) adds layers, while the syllabus recommends keeping few layers; d) keeps the violation.<br>
*a) đưa code phụ thuộc SUT vào layer độc lập SUT; c) thêm layer, trong khi syllabus khuyên giữ ít layer; d) giữ nguyên vi phạm.*

Nguồn: CTAL-TAE v2.0, mục 3.1.3
</details>

**Câu 4** · K3 · TAE-3.1.4

A team must check a loan calculator with 300 combinations of amount, term and rate. The test steps are the same for every combination, and test analysts maintain the combinations in a spreadsheet. Which approach fits BEST?<br>
*Một đội phải kiểm một máy tính khoản vay với 300 tổ hợp số tiền, kỳ hạn và lãi suất. Các bước test giống nhau cho mọi tổ hợp, và test analyst duy trì các tổ hợp trong một bảng tính. Approach nào hợp NHẤT?*

a) Capture/playback<br>
*a) Capture/playback*

b) Data-driven testing<br>
*b) Data-driven testing*

c) Linear scripting<br>
*c) Linear scripting*

d) Test-driven development<br>
*d) Test-driven development*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · TAE-3.1.4

b) is correct: the same scripts run many times with data from files, and test analysts can add tests by filling data files.<br>
*b) đúng: cùng script chạy nhiều lần với dữ liệu từ file, test analyst thêm test bằng cách điền file dữ liệu.*

a) and c) would need one recording or script per combination; d) is a development method for component-level tests.<br>
*a) và c) cần một bản ghi hoặc script cho mỗi tổ hợp; d) là phương pháp phát triển cho test mức component.*

Nguồn: CTAL-TAE v2.0, mục 3.1.4
</details>

**Câu 5** · K3 · TAE-3.1.4

A team adopted BDD. Business analysts write feature files alone; developers and business representatives never discuss the scenarios. Negative cases are missing. Which TWO observations are consistent with the syllabus?<br>
*Một đội áp dụng BDD. Business analyst tự viết feature file một mình; developer và đại diện business không bao giờ thảo luận scenario. Các trường hợp negative bị thiếu. HAI nhận xét nào phù hợp với syllabus?*

a) The team treats BDD only as writing tests in natural language<br>
*a) Đội coi BDD chỉ là viết test bằng ngôn ngữ tự nhiên*

b) BDD scenarios cannot be used at more than one test level<br>
*b) Scenario BDD không dùng được ở nhiều hơn một test level*

c) The team must still define negative test conditions and edge cases itself<br>
*c) Đội vẫn phải tự định nghĩa negative test condition và edge case*

d) The BDD tool generates the missing negative cases automatically from the feature files<br>
*d) Tool BDD tự sinh các trường hợp negative còn thiếu từ feature file*

e) Feature files replace the need for a TAE<br>
*e) Feature file thay thế nhu cầu có TAE*

Select TWO options.<br>
*Chọn HAI đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a, c** · K3 · TAE-3.1.4

a) is correct: the syllabus names this misunderstanding, where developers and business are not involved.<br>
*a) đúng: syllabus gọi tên cách hiểu sai này, khi dev và business không tham gia.*

c) is correct: negative conditions and edge cases are still defined by the team, typically a test analyst or a TAE.<br>
*c) đúng: negative condition và edge case vẫn do đội định nghĩa, thường là test analyst hoặc TAE.*

b) contradicts the pros (multiple levels of the test pyramid); d) is not stated; e) TAEs still implement and maintain the steps.<br>
*b) trái với ưu điểm (nhiều level của test pyramid); d) không có trong syllabus; e) TAE vẫn phải làm và bảo trì step.*

Nguồn: CTAL-TAE v2.0, mục 3.1.4
</details>

**Câu 6** · K3 · TAE-3.1.5

After a redesign, the locator of the "Pay" button changed. It is used in 40 test scripts, each with its own copy of the locator. Which change BEST reduces the effort for the next redesign?<br>
*Sau một lần thiết kế lại, locator của nút "Pay" đổi. Locator này dùng trong 40 test script, mỗi script giữ một bản sao riêng. Thay đổi nào giảm công sức TỐT NHẤT cho lần thiết kế lại sau?*

a) Introduce a singleton so that one browser driver communicates with the SUT<br>
*a) Dùng singleton để một browser driver giao tiếp với SUT*

b) Introduce a page model that holds the locator in one place<br>
*b) Dùng page model giữ locator ở một chỗ*

c) Record the 40 scripts again with a capture tool<br>
*c) Ghi lại 40 script bằng tool capture*

d) Replace the button locator with a hard-coded wait<br>
*d) Thay locator của nút bằng một hard-coded wait*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · TAE-3.1.5

b) is correct: with the page object model, a structure change needs an update only in the page model.<br>
*b) đúng: với page object model, khi cấu trúc đổi chỉ cần sửa trong page model.*

a) ensures one driver but does not centralize locators; c) repeats the problem; d) does not address locators, and hard-coded waits can be a root cause of many test automation defects (8.1.2).<br>
*a) bảo đảm một driver nhưng không gom locator; c) lặp lại vấn đề; d) không giải quyết locator, và hard-coded wait có thể là nguyên nhân gốc của nhiều defect automation (8.1.2).*

Nguồn: CTAL-TAE v2.0, mục 3.1.5, 8.1.2
</details>

**Câu 7** · K3 · TAE-3.1.5

Ten test scripts repeat the same sequence: open the login page, sign in, open the cart page, apply a voucher. Page objects already exist for each page. Which pattern should the TAE apply NEXT?<br>
*Mười test script lặp cùng chuỗi: mở trang login, đăng nhập, mở trang giỏ hàng, áp voucher. Mỗi trang đã có page object. TAE nên áp dụng pattern nào TIẾP THEO?*

a) Flow model pattern<br>
*a) Flow model pattern*

b) Keyword-driven testing<br>
*b) Keyword-driven testing*

c) Liskov substitution<br>
*c) Liskov substitution*

d) Singleton pattern<br>
*d) Singleton pattern*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K3 · TAE-3.1.5

a) is correct: the flow model adds a facade over page objects storing user actions, so the sequence can be reused in many scripts.<br>
*a) đúng: flow model thêm facade trên page object để chứa user action, nhờ đó chuỗi bước được dùng lại ở nhiều script.*

b) is an approach, not a design pattern; c) is a SOLID principle; d) ensures a single driver.<br>
*b) là approach, không phải design pattern; c) là nguyên tắc SOLID; d) bảo đảm một driver duy nhất.*

Nguồn: CTAL-TAE v2.0, mục 3.1.4, 3.1.5
</details>

## Bẫy của chương này

- Test script gọi thẳng core library là vi phạm layer.
- Giữ **ít** layer, không phải mỗi mục đích một layer.
- Test generation là **tùy chọn**; test logging thuộc test execution.
- DDT dựa trên structured scripting; KDT thường dựa trên DDT.
- Flow model là facade **trên** page object, không thay page object.

## Nguồn

- Syllabus CTAL-TAE v2.0 (2024-05-03), mục 3.1.1–3.1.5
- Exam Structures & Rules Tables v1.21, bảng CTAL-TAE v2.0: chương 3 có 6 câu, 10 điểm
