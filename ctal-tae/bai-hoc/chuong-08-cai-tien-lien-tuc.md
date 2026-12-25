# Chương 8: cải tiến liên tục

Bài học chương 8 CTAL-TAE v2.0: tìm cơ hội cải thiện test case qua dữ liệu, phân tích mặt kỹ thuật của TAS đang chạy để đề xuất cải tiến, tái cấu trúc testware theo thay đổi của SUT, dùng tool automation cho việc ngoài test.

- **Chứng chỉ**: CTAL-TAE v2.0
- **Chương**: 8
- **LO**: TAE-8.1.1, TAE-8.1.2, TAE-8.1.3, TAE-8.1.4
- **Loại**: lý thuyết
- **Thời gian**: 240 phút (210 phút theo syllabus + 30 phút luyện)
- **Trong đề**: 6 câu · 13 điểm (K3 3 câu × 2 điểm, K4 2 câu × 3 điểm, K2 1 câu × 1 điểm; TAE-8.1.1 và TAE-8.1.2 mỗi LO 2 câu)

## Mục tiêu

Học xong bạn làm được:

1. Tìm cơ hội cải thiện test case qua thu thập và phân tích dữ liệu: test histogram, AI, schema validation (TAE-8.1.1, K3).
2. Phân tích mặt kỹ thuật của TAS đang chạy và đề xuất cải tiến: scripting, test execution, verification, TAA, TAF, setup/teardown, documentation, TAS features, update và upgrade (TAE-8.1.2, K4).
3. Tái cấu trúc testware theo thay đổi của SUT (TAE-8.1.3, K3).
4. Tóm tắt các cơ hội dùng tool automation cho việc ngoài test: setup và điều khiển môi trường, data aging, tạo screenshot và video (TAE-8.1.4, K2).

## Điểm phải nhớ

| Ý | Nội dung cần nhớ | Mục |
|---|---|---|
| Test histogram | Báo cáo trực quan dữ liệu test, chỉ ra xu hướng; giúp chọn test case **fragile** để refactor hoặc làm lại | 8.1.1 |
| AI | Phát hiện locator đổi; dựa trên ML và nhận dạng hình ảnh tìm selector mới, **self-healing**, ghi locator đổi vào test report | 8.1.1 |
| Schema validation | Dùng cho phân tích dữ liệu API và database; kiểm phần tử bắt buộc có mặt và đúng kiểu; schema vỡ thì trả kết quả giúp tìm nguyên nhân; ví dụ sáu phần tử bắt buộc kiểu string: không cần viết từng assertion, code ngắn hơn | 8.1.1 |
| Mục tiêu cải tiến TAS | Hiệu quả hơn (bớt can thiệp tay), dễ dùng hơn, thêm capability, hỗ trợ test tốt hơn; chọn theo giá trị mang lại cho dự án | 8.1.2 |
| Scripting | Nâng cấp kỹ thuật script (linear → data-driven → keyword-driven) cho test mới, có thể áp ngược cho test cũ tốn công bảo trì nhất · gộp bước trùng thành hàm thư viện, tương tự thì tham số hóa · quy trình phục hồi sau failure cho TAS và SUT · đánh giá cơ chế chờ | 8.1.2 |
| Ba cơ chế chờ | Hard-coded wait: có thể là nguyên nhân gốc của nhiều defect automation · dynamic wait bằng polling: linh hoạt, hiệu quả, **cần timeout** · đăng ký **event** của SUT: tin cậy nhất, cần ngôn ngữ script hỗ trợ và SUT cung cấp event, **cũng cần timeout** | 8.1.2 |
| Test execution | Chạy đồng thời trên nhiều môi trường nếu được · chia regression suite thành nhiều phần (vd mỗi phần một đêm) · bỏ trùng lặp coverage · chạy batch job song song trong CI/CD · lên lịch chạy pipeline (vd mỗi sáng) | 8.1.2 |
| Verification | Có bộ hàm verification chuẩn cho mọi test trước khi viết hàm mới; tương tự thì tham số hóa | 8.1.2 |
| TAA | Có thể đổi TAA để hỗ trợ cải thiện testability của SUT; thay đổi lớn, tốn đầu tư; làm muộn trong SDLC rất đắt | 8.1.2 |
| TAF | Core library có version lớn mới: pilot và **impact analysis** trước, rồi kế hoạch áp dụng; tất cả đội cùng lúc (sửa build file của core layer) hoặc từng đội tự quyết (ở business logic layer) | 8.1.2 |
| Setup và teardown | Hành động lặp trước, sau mỗi script hoặc suite đưa vào setup, teardown; vd gọi web service để tạo, dọn user cho UI test | 8.1.2 |
| TAS features | Chỉ thêm tính năng **sẽ được dùng**; tính năng thừa tăng độ phức tạp, giảm reliability và maintainability | 8.1.2 |
| TAF updates và upgrades | Chạy **sample test** đại diện (nhiều SUT, test type, môi trường) với version mới trước khi triển khai | 8.1.2 |
| Tái cấu trúc theo SUT | Xác định thay đổi ở component môi trường · đổi **từng bước**, tư duy MVP, chạy giới hạn trước, **full regression là bước cuối** · tối ưu core function library · gộp hàm cùng loại control · refactor TAA, **không gắn chắp vá (bolt-on)** · naming convention thống nhất · đánh giá script để sửa hoặc loại (tách test lớn, loại test ít hoặc không chạy) | 8.1.3 |
| Dùng tool ngoài test | Setup và điều khiển môi trường (tạo test data, tạo user qua web service, dọn log và testware) · data aging (giữ trường ngày tháng cập nhật) · tạo screenshot, video cho tài liệu phát hành hoặc marketing | 8.1.4 |

## Giải thích chi tiết

### Polling và event subscription khác nhau thế nào (TAE-8.1.2)

Theo syllabus CTAL-TAE v2.0 mục 8.1.2, ba cơ chế chờ trả lời câu hỏi "test chờ SUT bao lâu":
- **Hard-coded wait**: chờ một số mili giây cố định, bất kể SUT.
- **Polling**: **hỏi lại liên tục** tới khi trạng thái đổi.
- **Event subscription**: **SUT báo** cho TAS khi sự kiện xảy ra.

| | **Hard-coded** | **Polling** | **Event subscription** |
|---|---|---|---|
| Ý chính | Chờ cố định | Kiểm lặp đến khi điều kiện đúng | Đăng ký event của SUT |
| Ưu | Syllabus không nêu | Chỉ chờ đúng thời gian cần; linh hoạt, hiệu quả | Tin cậy nhất trong ba cách |
| Nhược | Có thể là nguyên nhân gốc của nhiều defect automation vì thời gian phản hồi khó đoán | Cần timeout, nếu không có thể chờ mãi khi có defect | Ngôn ngữ script phải hỗ trợ, SUT phải cung cấp event; cũng cần timeout |
| Nguồn gốc | 8.1.2 | 8.1.2 | 8.1.2 |

**Ví dụ để phân biệt:**
- `time.sleep(5)` trước khi đọc trạng thái đơn hàng → **hard-coded**.
- Gọi `GET /orders/1` mỗi 500 ms, tối đa 30 giây, tới khi `status == "PAID"` → **polling** có timeout.
- Đăng ký nhận message `order.paid` từ message queue của SUT, timeout 30 giây → **event subscription**.

**Mẹo nhận ra trong đề thi:**
- **Bẫy:** cả polling và event subscription đều **cần timeout**; lựa chọn "event subscription không cần timeout" sai.
- **Bẫy:** "tăng thời gian hard-coded wait" không phải cải tiến syllabus đề xuất.

Nguồn: Syllabus CTAL-TAE v2.0, mục 8.1.2.

### Cải tiến TAS (8.1.2) và tái cấu trúc theo SUT (8.1.3) khác nhau thế nào (TAE-8.1.2, TAE-8.1.3)

Theo syllabus CTAL-TAE v2.0 mục 8.1.2 và 8.1.3, hai LO trả lời hai câu hỏi khác nhau:
- **Cải tiến TAS** trả lời: ngoài việc bảo trì cho khớp SUT, TAS có thể **tốt hơn** ở đâu?
- **Tái cấu trúc theo SUT** trả lời: **SUT vừa đổi**, testware phải đổi thế nào mà không làm hỏng TAS?

| | **Cải tiến TAS (8.1.2)** | **Tái cấu trúc theo SUT (8.1.3)** |
|---|---|---|
| Ý chính | Cơ hội cải tiến ngoài bảo trì định kỳ | Cập nhật TAS, TAF, library theo thay đổi của SUT |
| Động lực | Hiệu quả, dễ dùng, thêm capability, hỗ trợ test | Thay đổi SUT, dù nhỏ, có thể ảnh hưởng rộng tới reliability và performance của TAS |
| Khu vực | Scripting, execution, verification, TAA, TAF, setup/teardown, documentation, features, update/upgrade | Component môi trường, core library, hàm cùng loại control, TAA, naming, đánh giá script |
| Cách làm đặc trưng | Pilot và impact analysis cho core library mới; sample test trước khi nâng tool | Từng bước, MVP, chạy giới hạn, full regression là bước cuối; không bolt-on |
| Nguồn gốc | 8.1.2 | 8.1.3 |

**Ví dụ áp dụng 8.1.3:**
- SUT đổi dropdown thành combobox tìm kiếm; TAS có `select_dropdown()`, `pick_list_item()`, `choose_option()` làm việc gần giống nhau → **gộp hàm cùng loại control**.
- SUT thêm module thanh toán mới; thay vì dán thêm thư mục script tách rời, đội đổi TAA để thêm adaptor cổng thanh toán dùng chung → **refactor TAA, không bolt-on**.
- Test "end-to-end 45 bước" chạy 20 phút → **tách thành test nhỏ**; 30 test không chạy suốt một năm → **đưa vào diện loại bỏ**.

**Mẹo nhận ra trong đề thi:**
- **Bẫy:** sau khi đổi, **full regression là bước cuối**, không phải bước đầu; trước đó chạy giới hạn để đo tác động.
- **Bẫy:** core library version lớn mới không cập nhật ngay vào dependency của TAF; syllabus nói pilot và impact analysis trước.
- **Bẫy:** "thêm mọi tính năng có thể cho TAS" sai; chỉ thêm tính năng sẽ được dùng.

Nguồn: Syllabus CTAL-TAE v2.0, mục 8.1.2, 8.1.3.

### Test histogram, AI self-healing và schema validation: dùng khi nào (TAE-8.1.1)

Theo syllabus CTAL-TAE v2.0 mục 8.1.1, ba cách trả lời ba câu hỏi khác nhau:
- **Test histogram**: test nào **fragile**, cần refactor?
- **AI self-healing**: locator UI **đổi** thì sửa thế nào nhanh?
- **Schema validation**: response API, dữ liệu database có **đúng cấu trúc và kiểu** không, mà không cần viết từng assertion?

| | **Test histogram** | **AI** | **Schema validation** |
|---|---|---|---|
| Dữ liệu | Kết quả và dữ liệu test (exception log, thông điệp lỗi, screenshot) trong CI/CD, tool report | Giá trị locator UI | Thuộc tính từ endpoint, quy tắc trường dữ liệu (kiểu, khoảng giá trị) |
| Kết quả | Chọn test fragile để refactor | Tìm selector mới, tự sửa test, ghi vào report | Kiểm phần tử bắt buộc, kiểu đúng; schema vỡ thì chỉ ra nguyên nhân |
| Lợi ích | Thấy xu hướng, chỗ cần cải thiện | Đẩy nhanh việc version control và bảo trì | Code ngắn hơn, tìm defect backend hiệu quả hơn |

**Mẹo nhận ra trong đề thi:**
- "visual report", "fragile tests" → test histogram.
- "self-healing", "image recognition" → AI.
- "mandatory elements", "object type" → schema validation.

Nguồn: Syllabus CTAL-TAE v2.0, mục 8.1.1.

## Ví dụ thực tế

Ví dụ schema validation của mục 8.1.1 (các phần tử bắt buộc kiểu string) và cơ chế chờ polling có timeout của mục 8.1.2.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** đoạn dưới đây dùng thư viện `jsonschema` và `expect` của Playwright (tự polling tới khi đạt điều kiện hoặc hết timeout) để minh họa; syllabus không nêu tool.

```python
from jsonschema import validate
from playwright.sync_api import expect

USER_SCHEMA = {
    "type": "object",
    "required": ["id", "name", "email", "phone", "city", "status"],
    "properties": {k: {"type": "string", "minLength": 1}
                   for k in ["id", "name", "email", "phone", "city", "status"]},
}

def test_user_contract(api):
    validate(api.get("/users/7").json(), USER_SCHEMA)   # thay sáu assertion riêng

def test_order_paid(page):
    # time.sleep(5)   # hard-coded wait: dễ là nguyên nhân defect của automation
    expect(page.get_by_test_id("order-status")).to_have_text("PAID", timeout=30_000)
```

## Câu luyện

**Câu 1** · K3 · TAE-8.1.1

A CI dashboard shows, for each test, a bar of results over the last 60 runs. Twelve UI tests alternate between pass and fail with different exception messages, without SUT changes. How should the TAE use this information?<br>
*Một dashboard CI hiển thị cho mỗi test một thanh kết quả của 60 lần chạy gần nhất. Mười hai UI test luân phiên pass và fail với thông điệp exception khác nhau, dù SUT không đổi. TAE nên dùng thông tin này thế nào?*

a) Identify the twelve tests as fragile and refactor or rethink their implementation<br>
*a) Xác định mười hai test là fragile và refactor hoặc làm lại cách hiện thực*

b) Log twelve defects against the SUT<br>
*b) Log mười hai defect cho SUT*

c) Increase the number of runs to 120 before deciding anything about these twelve tests<br>
*c) Tăng số lần chạy lên 120 rồi mới quyết định gì với mười hai test này*

d) Replace the twelve tests with schema validation<br>
*d) Thay mười hai test bằng schema validation*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K3 · TAE-8.1.1

a) is correct: a test histogram helps identify fragile tests and refactor them or rethink their implementation.<br>
*a) đúng: test histogram giúp xác định test fragile để refactor hoặc làm lại cách hiện thực.*

b) the SUT did not change and the pattern points to the tests; c) delays improvement; d) schema validation applies to API and database data, not UI flows.<br>
*b) SUT không đổi và dấu hiệu chỉ về phía test; c) trì hoãn cải tiến; d) schema validation áp dụng cho dữ liệu API và database, không phải luồng UI.*

Nguồn: CTAL-TAE v2.0, mục 8.1.1
</details>

**Câu 2** · K3 · TAE-8.1.1

An API returns eight mandatory fields that must be non-empty strings. The current test has sixteen assertions (presence and type of each field). Which improvement BEST follows the syllabus?<br>
*Một API trả về tám trường bắt buộc, phải là string không rỗng. Test hiện tại có mười sáu assertion (có mặt và đúng kiểu cho mỗi trường). Cải tiến nào theo syllabus TỐT NHẤT?*

a) Split the test into sixteen separate test cases<br>
*a) Tách test thành mười sáu test case riêng*

b) Remove the type assertions and keep the presence checks for each field<br>
*b) Bỏ assertion về kiểu, giữ phép kiểm có mặt cho từng trường*

c) Replace the assertions with schema validation against the response schema<br>
*c) Thay các assertion bằng schema validation theo schema của response*

d) Move the checks into a keyword-driven table<br>
*d) Chuyển các phép kiểm vào một bảng keyword-driven*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · TAE-8.1.1

c) is correct: schema validation checks that mandatory elements are present and of the defined type, without individual assertions, making the code shorter.<br>
*c) đúng: schema validation kiểm phần tử bắt buộc có mặt và đúng kiểu, không cần từng assertion, code ngắn hơn.*

a) increases maintenance; b) loses the type checks; d) does not reduce the number of checks.<br>
*a) tăng công bảo trì; b) mất phần kiểm kiểu; d) không giảm số phép kiểm.*

Nguồn: CTAL-TAE v2.0, mục 8.1.1
</details>

**Câu 3** · K4 · TAE-8.1.2

A TAE reviews a deployed TAS and finds:<br>
*Một TAE review một TAS đang chạy và thấy:*

- Many UI tests use fixed 10-second waits, and some still fail when the SUT is slow.<br>
  *Nhiều UI test dùng chờ cố định 10 giây, và một số vẫn fail khi SUT chậm.*
- The SUT publishes a "data-loaded" event that the scripting language can subscribe to.<br>
  *SUT phát event "data-loaded" mà ngôn ngữ script có thể đăng ký nhận.*

Which recommendation is BEST?<br>
*Đề xuất nào TỐT NHẤT?*

a) Increase the fixed waits to 30 seconds<br>
*a) Tăng các lần chờ cố định lên 30 giây*

b) Subscribe to the "data-loaded" event and add a timeout mechanism<br>
*b) Đăng ký event "data-loaded" và thêm cơ chế timeout*

c) Subscribe to the "data-loaded" event without a timeout, since events are reliable<br>
*c) Đăng ký event "data-loaded" mà không cần timeout, vì event là tin cậy*

d) Replace the waits with polling without a timeout<br>
*d) Thay các lần chờ bằng polling không có timeout*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K4 · TAE-8.1.2

b) is correct: subscribing to SUT events is the most reliable option when the language and SUT support it, and a timeout is still required.<br>
*b) đúng: đăng ký event của SUT là cách tin cậy nhất khi ngôn ngữ và SUT hỗ trợ, và vẫn cần timeout.*

a) hard-coded waits remain a root cause of defects; c) and d) without a timeout the test may wait forever if there is a defect.<br>
*a) hard-coded wait vẫn là nguyên nhân gốc của defect; c) và d) không có timeout thì test có thể chờ mãi khi có defect.*

Nguồn: CTAL-TAE v2.0, mục 8.1.2
</details>

**Câu 4** · K4 · TAE-8.1.2

Five teams build TAFs on a shared core library. A new major version of a core dependency is released; it changes several APIs. What should the TAE recommend?<br>
*Năm đội dựng TAF trên một core library dùng chung. Một version lớn mới của một dependency lõi ra mắt; nó đổi nhiều API. TAE nên đề xuất gì?*

a) Update the dependency in the core libraries layer now, so that every team adopts it at once<br>
*a) Cập nhật dependency ở core libraries layer lúc này, để các đội cùng áp dụng một lượt*

b) Perform a pilot and an impact analysis first, then create an adoption plan<br>
*b) Làm pilot và impact analysis trước, rồi lập kế hoạch áp dụng*

c) Keep the old version to protect the existing tests from the API changes<br>
*c) Giữ version cũ để bảo vệ test hiện có khỏi thay đổi API*

d) Let each team copy the new library into its test scripts layer<br>
*d) Để mỗi đội chép thư viện mới vào test scripts layer của mình*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K4 · TAE-8.1.2

b) is correct: a major update may break tests for many teams, so a pilot and impact analysis come first, followed by an adoption plan.<br>
*b) đúng: bản cập nhật lớn có thể làm gãy test của nhiều đội, nên làm pilot và impact analysis trước, sau đó lập kế hoạch áp dụng.*

a) may break many teams' tests; c) blocks improvement; d) test scripts should not call core libraries directly, and the syllabus places individual adoption in the business logic layer.<br>
*a) có thể làm gãy test của nhiều đội; c) chặn cải tiến; d) test script không gọi thẳng core library, và syllabus đặt việc áp dụng riêng từng đội ở business logic layer.*

Nguồn: CTAL-TAE v2.0, mục 8.1.2, 3.1.3
</details>

**Câu 5** · K3 · TAE-8.1.3

The SUT replaced its operating system libraries. The TAE has updated the core function library accordingly. What should happen NEXT?<br>
*SUT thay thư viện hệ điều hành. TAE đã cập nhật core function library cho phù hợp. Bước TIẾP THEO là gì?*

a) Run the full regression suite as the first check<br>
*a) Chạy toàn bộ regression suite làm phép kiểm đầu tiên*

b) Run a limited set of test scripts to measure the impact, then the full regression<br>
*b) Chạy một tập test script giới hạn để đo tác động, rồi mới full regression*

c) Release the change without testing, since the change is considered small<br>
*c) Phát hành thay đổi mà không test, vì thay đổi được coi là nhỏ*

d) Rewrite the affected test scripts before running them<br>
*d) Viết lại các test script bị ảnh hưởng trước khi chạy*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · TAE-8.1.3

b) is correct: changes are made incrementally and measured with a limited run; a full regression run is the last step.<br>
*b) đúng: thay đổi làm từng bước và đo bằng lần chạy giới hạn; full regression là bước cuối.*

a) the full regression is the last step, not the first; c) any change, however trivial, may have a wide-ranging impact; d) is not incremental.<br>
*a) full regression là bước cuối, không phải đầu; c) mọi thay đổi, dù nhỏ, có thể ảnh hưởng rộng; d) không làm từng bước.*

Nguồn: CTAL-TAE v2.0, mục 8.1.3
</details>

**Câu 6** · K3 · TAE-8.1.3

A TAS has four functions that read values from different list-type controls: one for dropdowns, one for list boxes, one for combo boxes and one for radio groups. The SUT is adding more list-type controls. What restructuring fits the syllabus BEST?<br>
*Một TAS có bốn hàm đọc giá trị từ các control dạng danh sách khác nhau: một cho dropdown, một cho list box, một cho combo box, một cho nhóm radio. SUT đang thêm nhiều control dạng danh sách nữa. Tái cấu trúc nào hợp syllabus NHẤT?*

a) Add a new specialized function for each new list-type control that the SUT introduces<br>
*a) Thêm một hàm chuyên biệt mới cho mỗi control dạng danh sách mới mà SUT đưa vào*

b) Consolidate them into fewer, more general functions that act on the control type<br>
*b) Gộp lại thành ít hàm hơn, tổng quát hơn, làm việc theo loại control*

c) Move the four functions into each test script<br>
*c) Chuyển bốn hàm vào từng test script*

d) Replace the functions with hard-coded values<br>
*d) Thay các hàm bằng giá trị hardcode*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · TAE-8.1.3

b) is correct: functions working on the same control type can be merged into fewer functions that give the same results with less maintenance.<br>
*b) đúng: các hàm tác động lên cùng loại control có thể gộp thành ít hàm hơn, cùng kết quả và giảm bảo trì.*

a) increases maintenance; c) duplicates code in scripts; d) contradicts avoiding hardcoding (4.3.1).<br>
*a) tăng bảo trì; c) nhân bản code vào script; d) trái với việc tránh hardcoding (4.3.1).*

Nguồn: CTAL-TAE v2.0, mục 8.1.3, 4.3.1
</details>

**Câu 7** · K2 · TAE-8.1.4

Which use of a test automation tool is an example of "data aging" in the syllabus?<br>
*Việc dùng tool test automation nào là ví dụ của "data aging" trong syllabus?*

a) Creating screenshots for release documentation<br>
*a) Tạo screenshot cho tài liệu phát hành*

b) Keeping date fields in a test database up to date from a year perspective<br>
*b) Giữ các trường ngày tháng trong database test luôn cập nhật theo năm*

c) Registering users with several profiles through a web service in a new test environment<br>
*c) Đăng ký user với nhiều profile qua một web service ở test environment mới*

d) Removing old test logs from a test environment<br>
*d) Xóa test log cũ khỏi test environment*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · TAE-8.1.4

b) is correct: data aging manipulates test data, such as keeping date fields up to date.<br>
*b) đúng: data aging thao tác test data, ví dụ giữ trường ngày tháng luôn cập nhật.*

a) is screenshot and video generation; c) and d) are environment setup and control.<br>
*a) là tạo screenshot và video; c) và d) là setup và điều khiển môi trường.*

Nguồn: CTAL-TAE v2.0, mục 8.1.4
</details>

## Bẫy của chương này

- Polling và event subscription đều cần timeout.
- Full regression là bước **cuối** khi tái cấu trúc.
- Core library version lớn: pilot và impact analysis trước.
- Chỉ thêm tính năng TAS sẽ được dùng.
- Tool automation còn dùng cho setup môi trường, data aging, screenshot và video cho tài liệu, marketing.

## Nguồn

- Syllabus CTAL-TAE v2.0 (2024-05-03), mục 8.1.1–8.1.4, 3.1.3, 4.3.1
- Exam Structures & Rules Tables v1.21, bảng CTAL-TAE v2.0: chương 8 có 6 câu, 13 điểm
