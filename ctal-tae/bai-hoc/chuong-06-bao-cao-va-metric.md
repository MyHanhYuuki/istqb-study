# Chương 6: báo cáo và metric của test automation

Bài học chương 6 CTAL-TAE v2.0: thu thập dữ liệu từ TAS và SUT, phân tích dữ liệu để hiểu kết quả test, dựng và công bố test progress report.

- **Chứng chỉ**: CTAL-TAE v2.0
- **Chương**: 6
- **LO**: TAE-6.1.1, TAE-6.1.2, TAE-6.1.3
- **Loại**: lý thuyết
- **Thời gian**: 170 phút (150 phút theo syllabus + 20 phút luyện)
- **Trong đề**: 4 câu · 8 điểm (K3 2 câu × 2 điểm, K4 1 câu × 3 điểm, K2 1 câu × 1 điểm; TAE-6.1.1 có 2 câu)

## Mục tiêu

Học xong bạn làm được:

1. Áp dụng các cách thu thập dữ liệu từ TAS và SUT: nguồn dữ liệu, TAS logging, SUT logging, tích hợp tool khác, trực quan hóa (TAE-6.1.1, K3).
2. Phân tích dữ liệu từ TAS và SUT để hiểu kết quả: năm bước phân tích failure, lỗi môi trường, correlation ID (TAE-6.1.2, K4).
3. Giải thích test progress report được dựng và công bố thế nào, cho stakeholder nào (TAE-6.1.3, K2).

## Điểm phải nhớ

| Ý | Nội dung cần nhớ | Mục |
|---|---|---|
| Nguồn dữ liệu | SUT log (web/mobile UI, API, ứng dụng, web server, database server) · TAF log (audit trail) · build log · deployment log · production log và monitoring (trend analysis performance; log performance efficiency test: load, stress, spike) · screenshot và screen recording | 6.1.1 |
| Nâng cấp testware | Nâng cấp testware nền (vd ghi giờ bắt đầu, kết thúc) thì mọi script phía trên được hưởng | 6.1.1 |
| Báo cáo nhiều lần chạy | Cần tính năng phân tích để xét kết quả các lần trước và chỉ ra xu hướng (vd tỷ lệ pass đổi) | 6.1.1 |
| So sánh kết quả | Tốt nhất bằng tool qua **assertion**; status phải đúng; failed thì cần thêm thông tin (screenshot); tool giúp bỏ qua khác biệt đã biết như ngày giờ | 6.1.1 |
| Status | Passed, failed, **TAS failure** (defect không nằm ở SUT); đôi khi inconclusive; tổ chức phải định nghĩa rõ, nhất quán | 6.1.1 |
| TAS logging nên có | Test case đang chạy, giờ bắt đầu và kết thúc · status · chi tiết mức thấp có thời gian · thông tin động của SUT (vd memory leak) · **bộ đếm** số lần chạy cho reliability, stress test · **giá trị ngẫu nhiên** đã dùng · mọi hành động để **phát lại** · screenshot · crash dump, stack trace, log dễ bị ghi đè (cyclic buffer) · màu (defect đỏ, tiến độ xanh) | 6.1.1 |
| SUT logging | Defect: ngày giờ, vị trí nguồn, thông điệp lỗi · lúc khởi động: thông tin cấu hình (version phần mềm, firmware, cấu hình SUT, OS) · dễ tìm kiếm; failure ở log TAS tìm thấy ở log SUT và ngược lại; đồng bộ timestamp | 6.1.1 |
| Tích hợp tool khác | Xuất định dạng phù hợp (spreadsheet, XML, tài liệu, database, report tool) qua tính năng có sẵn hoặc report tùy biến | 6.1.1 |
| Trực quan hóa | Biểu đồ, icon màu kiểu đèn giao thông; quản lý thích tóm tắt trực quan, cần thì drill down | 6.1.1 |
| Dữ liệu chính và phụ | Dữ liệu từ **TAS là chính**, từ **SUT là phụ** | 6.1.2 |
| Phân tích thêm | Dữ liệu môi trường để định cỡ (cluster, CPU, RAM; một trình duyệt hay cross-browser) · so với kết quả lần trước · dùng web log để theo dõi mức sử dụng | 6.1.2 |
| Năm bước phân tích failure | 1. Failure đã xảy ra lần trước chưa (known defect ở SUT hoặc TAS) · 2. Chưa biết thì xác định test case và nó test gì · 3. Failure ở test step nào · 4. Phân tích log về trạng thái SUT so với expected (screenshot, API, network log) · 5. Trạng thái SUT sai thì log defect kèm đủ thông tin và log chứng minh | 6.1.2 |
| Actual khớp expected mà vẫn fail | Nhiều khả năng **TAS có defect**, hoặc có khác biệt vô hình | 6.1.2 |
| Môi trường không sẵn sàng | Mọi test có thể fail; phân tích SUT log để thấy môi trường bị ngắt lúc chạy | 6.1.2 |
| Correlation ID / trace ID | ID duy nhất gắn vào tương tác và các lời gọi sau đó; TAS ghi lại để truy vết hành vi hệ thống | 6.1.2 |
| Test progress report | Test log không cho cái nhìn tổng; sau mỗi lần chạy suite phải tạo và công bố report ngắn gọn; có thể dùng report generator | 6.1.3 |
| Nội dung report | Kết quả test, thông tin SUT, tài liệu về test environment; test nào fail và lý do; lịch sử chạy và người phụ trách (người tạo hoặc sửa cuối); dùng để chẩn đoán failure của component TAF | 6.1.3 |
| Công bố | Website, cloud hoặc on-premises, mailing list, tool test management; email hoặc chatbot cho người đăng ký; giữ lịch sử report để phân tích xu hướng | 6.1.3 |
| Stakeholder | Management (architect, project/delivery manager, program manager, test manager, test director): **xu hướng** · Operational (product owner, business representative, BA): **metric về sử dụng sản phẩm** · Technical (team leader, scrum master, web admin, DB developer/admin, test leader, TAE, tester, developer): **chi tiết mức thấp** | 6.1.3 |
| Dashboard và AI | Dashboard gom dữ liệu từ log pipeline, tool quản lý dự án, code repository; AI/ML giảm thời gian tìm locator hỏng, phân tích nguyên nhân (SUT hay TAS), gom defect | 6.1.3 |

## Giải thích chi tiết

### Failure do SUT và TAS failure khác nhau thế nào (TAE-6.1.1, TAE-6.1.2)

Theo syllabus CTAL-TAE v2.0 mục 6.1.1 và 6.1.2, khi test đỏ cần trả lời hai câu hỏi khác nhau:
- **Failed** trả lời: SUT có **hành xử sai** so với expected không?
- **TAS failure** trả lời: có phải **chính hệ thống automation** hỏng, còn SUT không có defect?

| | **Failed (defect ở SUT)** | **TAS failure** |
|---|---|---|
| Ý chính | Actual của SUT khác expected | Defect không nằm ở SUT |
| Dấu hiệu syllabus nêu | Log về trạng thái SUT (screenshot, API, network log) cho thấy SUT sai | Actual và expected của SUT khớp mà test vẫn fail; hoặc khác biệt vô hình |
| Cách xử lý | Log defect vào hệ thống quản lý defect, kèm thông tin và log chứng minh | Sửa TAS |
| Trường hợp đặc biệt | Môi trường không sẵn sàng làm mọi test fail: xem SUT log để thấy môi trường bị ngắt | Như cột trái |
| Nguồn gốc | 6.1.2 bước 4–5 | 6.1.1 (status), 6.1.2 |

**Ví dụ để phân biệt:**
- Screenshot cho thấy giỏ hàng tính sai thuế; API log trả `tax: 0` → **failed**, log defect.
- Screenshot cho thấy trang hiển thị đúng "Đặt hàng thành công", nhưng assertion so chuỗi có khoảng trắng thừa → **TAS failure** (khác biệt vô hình).
- 300 test fail cùng lúc lúc 02:10 với lỗi kết nối; SUT log cho thấy database khởi động lại lúc 02:09 → **môi trường không sẵn sàng**.

**Mẹo nhận ra trong đề thi:**
- Thứ tự năm bước: **đã gặp chưa → test gì → step nào → trạng thái SUT → log defect** (6.1.2).
- **Bẫy:** khi phân tích, dữ liệu **TAS là chính**, SUT là phụ; lựa chọn đảo ngược là sai.
- **Bẫy:** log defect là bước **cuối**, chỉ khi trạng thái SUT không như expected.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** câu K4 về phân tích failure thường cho một tình huống rồi hỏi bước tiếp theo trong năm bước.

Nguồn: Syllabus CTAL-TAE v2.0, mục 6.1.1, 6.1.2.

### Test log và test progress report khác nhau thế nào (TAE-6.1.3)

Theo syllabus CTAL-TAE v2.0 mục 6.1.3, hai sản phẩm trả lời hai câu hỏi khác nhau:
- **Test log** trả lời: trong một test case, **từng bước** đã làm gì, phản hồi ra sao?
- **Test progress report** trả lời: **tổng thể** lần chạy này ra sao, cho từng stakeholder?

| | **Test log** | **Test progress report** |
|---|---|---|
| Ý chính | Chi tiết test step, hành động, phản hồi mong đợi | Tổng quan kết quả sau mỗi lần chạy suite |
| Nội dung | Step, thời gian, giá trị ngẫu nhiên, screenshot | Kết quả, thông tin SUT, tài liệu test environment, test fail và lý do, lịch sử, người phụ trách |
| Người đọc chính | TAE, developer khi điều tra | Management, operational, technical stakeholder theo định dạng phù hợp |
| Công cụ | TAF, test execution | Report generator, dashboard |
| Nguồn gốc | 6.1.1 | 6.1.3 |

**Mẹo nhận ra trong đề thi:**
- Management → xu hướng (số test thêm từ lần trước, tỷ lệ pass/fail đổi, reliability của TAS và SUT).
- Operational → metric về sử dụng sản phẩm.
- Technical → chi tiết mức thấp.
- **Bẫy:** product owner, BA thuộc **operational**, không phải management; test manager thuộc **management**, test leader thuộc **technical**.

Nguồn: Syllabus CTAL-TAE v2.0, mục 6.1.3.

## Ví dụ thực tế

Mục 6.1.1 khuyến nghị TAS logging nên gồm test case đang chạy, thời gian và giá trị ngẫu nhiên đã dùng ("should include"); mục 6.1.2 cho biết TAS có thể ghi correlation ID ("can be logged") để truy vết trong SUT log.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** đoạn pytest dưới đây minh họa cách gửi header `X-Correlation-ID` và ghi seed ngẫu nhiên; tên header và cách làm là lựa chọn minh họa.

```python
import logging, random, uuid
log = logging.getLogger("tas")

def test_create_order(api):
    seed = random.randrange(10**6); random.seed(seed)
    cid = str(uuid.uuid4())
    log.info("test=create_order seed=%s correlation_id=%s", seed, cid)
    qty = random.randint(1, 5)
    r = api.post("/orders", json={"sku": "A1", "qty": qty},
                 headers={"X-Correlation-ID": cid})
    assert r.status_code == 201, f"cid={cid} body={r.text}"
```

## Câu luyện

**Câu 1** · K3 · TAE-6.1.1

A stress test repeats the same test cycle thousands of times with random input values. Failures appear only occasionally and cannot be reproduced. Which TWO additions to TAS logging BEST support the analysis?<br>
*Một stress test lặp lại cùng chu kỳ test hàng nghìn lần với giá trị đầu vào ngẫu nhiên. Failure chỉ thỉnh thoảng xuất hiện và không tái hiện được. HAI bổ sung nào cho TAS logging hỗ trợ phân tích TỐT NHẤT?*

a) Log a counter of how many times the test cases have been executed<br>
*a) Ghi bộ đếm số lần test case đã được chạy*

b) Log the random numbers or choices used in each cycle<br>
*b) Ghi các số hoặc lựa chọn ngẫu nhiên đã dùng ở mỗi chu kỳ*

c) Reduce logging to the Fatal level to save disk space<br>
*c) Giảm log xuống level Fatal để tiết kiệm dung lượng đĩa*

d) Log the final pass rate of the whole run in the test report<br>
*d) Ghi tỷ lệ pass cuối cùng của cả lần chạy vào test report*

e) Remove timestamps from the log entries to make logs easier to compare<br>
*e) Bỏ timestamp khỏi các dòng log để log dễ so sánh hơn*

Select TWO options.<br>
*Chọn HAI đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a, b** · K3 · TAE-6.1.1

a) is correct: for reliability or stress testing with many cycles, a counter should be logged.<br>
*a) đúng: với reliability hoặc stress test có nhiều chu kỳ, nên ghi bộ đếm.*

b) is correct: when tests have random elements, the random numbers or choices should be logged.<br>
*b) đúng: khi test có yếu tố ngẫu nhiên, nên ghi số hoặc lựa chọn ngẫu nhiên.*

c) removes details needed for analysis; d) a final pass rate does not show which cycle or input failed; e) contradicts synchronizing logs with timestamps.<br>
*c) làm mất chi tiết cần cho phân tích; d) tỷ lệ pass cuối không cho biết chu kỳ hay đầu vào nào fail; e) trái với việc đồng bộ log bằng timestamp.*

Nguồn: CTAL-TAE v2.0, mục 6.1.1
</details>

**Câu 2** · K3 · TAE-6.1.1

Expected and actual results of a report export always differ in the generation timestamp, so the test fails on every run. What should the TAE do?<br>
*Expected và actual result của một lần xuất báo cáo luôn khác nhau ở timestamp tạo file, nên test fail ở mọi lần chạy. TAE nên làm gì?*

a) Remove the assertion on the export file so the test passes<br>
*a) Bỏ assertion trên file xuất để test pass*

b) Mark the test status as inconclusive in the dashboard and in the test report<br>
*b) Đánh dấu status của test là inconclusive trên dashboard và trong test report*

c) Define a comparison that ignores the expected date and time difference<br>
*c) Định nghĩa phép so sánh bỏ qua khác biệt ngày giờ đã biết trước*

d) Run the test manually instead<br>
*d) Chuyển sang chạy test thủ công*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · TAE-6.1.1

c) is correct: tool support can define comparisons that ignore expected differences such as dates and times while highlighting unexpected ones.<br>
*c) đúng: tool có thể định nghĩa phép so sánh bỏ qua khác biệt đã biết như ngày giờ, vẫn làm nổi khác biệt bất ngờ.*

a) leads to missing assertions and unreliable results (7.1.3); b) hides the problem; d) loses the benefits of automation.<br>
*a) dẫn tới thiếu assertion và kết quả không đáng tin (7.1.3); b) che vấn đề; d) mất lợi ích của automation.*

Nguồn: CTAL-TAE v2.0, mục 6.1.1, 7.1.3
</details>

**Câu 3** · K4 · TAE-6.1.2

A nightly run reports this:<br>
*Một lần chạy đêm báo như sau:*

- 412 of 450 UI tests failed between 01:40 and 01:55 with "connection refused".<br>
  *412 trên 450 UI test fail trong khoảng 01:40–01:55 với lỗi "connection refused".*
- The same tests passed the night before and no SUT change was deployed.<br>
  *Cũng các test đó đã pass đêm trước và không có thay đổi SUT nào được deploy.*
- The remaining tests ran after 01:55 and passed.<br>
  *Các test còn lại chạy sau 01:55 và pass.*

What is the BEST next step?<br>
*Bước tiếp theo TỐT NHẤT là gì?*

a) Log 412 defects in the defect management system<br>
*a) Log 412 defect vào hệ thống quản lý defect*

b) Analyze the SUT logs for a test environment outage during that period<br>
*b) Phân tích SUT log xem test environment có bị ngắt trong khoảng đó không*

c) Rewrite the failed tests with a different test automation approach such as KDT<br>
*c) Viết lại các test fail bằng một approach automation khác, ví dụ KDT*

d) Remove the failed tests from the regression suite<br>
*d) Bỏ các test fail khỏi regression suite*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K4 · TAE-6.1.2

b) is correct: when the environment is unavailable, many tests fail at once; SUT logs show whether there was an outage at that time.<br>
*b) đúng: khi môi trường không sẵn sàng, nhiều test fail cùng lúc; SUT log cho thấy có bị ngắt lúc đó không.*

a) a defect is logged only when the SUT state is not as expected; c) and d) act before the root cause is known.<br>
*a) chỉ log defect khi trạng thái SUT không như expected; c) và d) hành động khi chưa biết nguyên nhân gốc.*

Nguồn: CTAL-TAE v2.0, mục 6.1.2
</details>

**Câu 4** · K4 · TAE-6.1.2

A new test fails. It has not failed before, the TAS log shows the failing test step, and the screenshot shows that the SUT displayed exactly the expected message. What is the MOST likely conclusion?<br>
*Một test mới fail. Trước đây nó chưa fail lần nào, TAS log cho thấy test step bị fail, và screenshot cho thấy SUT hiển thị đúng thông điệp mong đợi. Kết luận NHIỀU KHẢ NĂNG nhất là gì?*

a) The SUT contains a defect that must be logged<br>
*a) SUT có defect và phải log*

b) The test environment was unavailable<br>
*b) Test environment không sẵn sàng*

c) The TAS contains a defect, or there is an invisible mismatch<br>
*c) TAS có defect, hoặc có khác biệt vô hình*

d) The failure is a known defect that was already reported in previous runs<br>
*d) Failure là known defect đã được báo ở các lần chạy trước*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K4 · TAE-6.1.2

c) is correct: when actual and expected results of the SUT match but the test fails, most likely the TAS has a defect or an invisible mismatch exists.<br>
*c) đúng: khi actual và expected của SUT khớp mà test vẫn fail, nhiều khả năng TAS có defect hoặc có khác biệt vô hình.*

a) the SUT state matches expectations; b) only this test failed and the SUT responded; d) it has not failed before.<br>
*a) trạng thái SUT khớp mong đợi; b) chỉ test này fail và SUT vẫn phản hồi; d) trước đây chưa fail.*

Nguồn: CTAL-TAE v2.0, mục 6.1.2
</details>

**Câu 5** · K2 · TAE-6.1.3

Which stakeholder group usually puts more emphasis on product use related metrics?<br>
*Nhóm stakeholder nào thường chú trọng hơn vào metric liên quan tới việc sử dụng sản phẩm?*

a) Management stakeholders, such as the program manager<br>
*a) Management stakeholder, như program manager*

b) Operational stakeholders, such as the product owner<br>
*b) Operational stakeholder, như product owner*

c) Technical stakeholders, such as the scrum master<br>
*c) Technical stakeholder, như scrum master*

d) External auditors, such as a certification body<br>
*d) Kiểm toán bên ngoài, như tổ chức chứng nhận*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · TAE-6.1.3

b) is correct: operational stakeholders (product owner/manager, business representative, business analyst) emphasize product use related metrics.<br>
*b) đúng: operational stakeholder (product owner/manager, business representative, BA) chú trọng metric về sử dụng sản phẩm.*

a) focuses on trends; c) on lower-level details; d) is not a group in the syllabus.<br>
*a) tập trung vào xu hướng; c) vào chi tiết mức thấp; d) không phải nhóm trong syllabus.*

Nguồn: CTAL-TAE v2.0, mục 6.1.3
</details>

**Câu 6** · K2 · TAE-6.1.3

Why is a test progress report needed in addition to test logs?<br>
*Vì sao cần test progress report ngoài test log?*

a) Test logs on their own do not give a good overview of the overall results<br>
*a) Chỉ test log thì không cho được cái nhìn tổng quan tốt về kết quả test*

b) Test logs cannot record test steps, timing or the actions performed by a test<br>
*b) Test log không ghi được test step, thời gian hay các hành động test đã làm*

c) Reports replace the need to analyze failures<br>
*c) Report thay thế việc phân tích failure*

d) Reports are required for manual testing, while automated runs rely on logs<br>
*d) Report cần cho kiểm thử thủ công, còn lần chạy tự động dựa vào log*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · TAE-6.1.3

a) is correct: test logs give details, but an overview requires test reporting after the test suite runs.<br>
*a) đúng: test log cho chi tiết, còn cái nhìn tổng quan cần test report sau khi chạy suite.*

b) contradicts 6.1.1; c) the responsible person still investigates failures; d) the chapter is about automated test reporting.<br>
*b) trái với 6.1.1; c) người phụ trách vẫn phải điều tra failure; d) chương này nói về report của test tự động.*

Nguồn: CTAL-TAE v2.0, mục 6.1.1, 6.1.3
</details>

## Bẫy của chương này

- TAS failure: defect **không** nằm ở SUT.
- Dữ liệu TAS là chính, SUT là phụ khi phân tích.
- Actual khớp expected mà fail → nghi TAS hoặc khác biệt vô hình.
- Product owner là operational; test manager là management; test leader là technical.

## Nguồn

- Syllabus CTAL-TAE v2.0 (2024-05-03), mục 6.1.1, 6.1.2, 6.1.3, 7.1.3
- Exam Structures & Rules Tables v1.21, bảng CTAL-TAE v2.0: chương 6 có 4 câu, 8 điểm
