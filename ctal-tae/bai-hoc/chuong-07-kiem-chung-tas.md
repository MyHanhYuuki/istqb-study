# Chương 7: kiểm chứng test automation solution

Bài học chương 7 CTAL-TAE v2.0: lập kế hoạch kiểm chứng môi trường automation và tool, hành vi đúng của script và suite, chỗ automation cho kết quả bất ngờ, static analysis cho code automation.

- **Chứng chỉ**: CTAL-TAE v2.0
- **Chương**: 7
- **LO**: TAE-7.1.1, TAE-7.1.2, TAE-7.1.3, TAE-7.1.4
- **Loại**: lý thuyết
- **Thời gian**: 160 phút (135 phút theo syllabus + 25 phút luyện)
- **Trong đề**: 6 câu · 8 điểm (K3 2 câu × 2 điểm, K2 4 câu × 1 điểm; TAE-7.1.1 và TAE-7.1.2 mỗi LO 2 câu)

## Mục tiêu

Học xong bạn làm được:

1. Lập kế hoạch kiểm chứng môi trường automation, gồm cài đặt và cấu hình tool, setup/teardown lặp lại được, kết nối, test component của TAF (TAE-7.1.1, K3).
2. Giải thích hành vi đúng của script và suite: thành phần suite, test mới dùng tính năng mới của TAF, repeatability, intrusiveness (TAE-7.1.2, K2).
3. Xác định chỗ automation cho kết quả bất ngờ và cách tìm nguyên nhân gốc (TAE-7.1.3, K2).
4. Giải thích static analysis giúp chất lượng code automation thế nào (TAE-7.1.4, K2).

## Điểm phải nhớ

| Ý | Nội dung cần nhớ | Mục |
|---|---|---|
| Khi nào kiểm chứng | Ví dụ trước khi bắt đầu chạy automation; môi trường và mọi component của TAS vẫn cần kiểm | 7.1.1 |
| Cài đặt, cấu hình tool | Lõi TAS: component chạy được, function library, dữ liệu và file cấu hình; tool có service pack, add-in | 7.1.1 |
| Cài tự động hoặc copy từ repository | Bảo đảm test trên các SUT khác nhau dùng **cùng version và cùng cấu hình TAS**; nâng cấp qua repository; quy trình như với tool phát triển chuẩn | 7.1.1 |
| Setup/teardown lặp lại được | Cách nạp và gỡ TAS có hệ thống; build lại TAS không tạo khác biệt; configuration management cho component TAS; ghi tài liệu các component | 7.1.1 |
| Kết nối | Sau khi cài, trước khi dùng SUT: kiểm kết nối hệ thống trong, ngoài, interface; vd đăng nhập server, mở tool, tool truy cập được SUT, xem cấu hình, quyền ghi log và report | 7.1.1 |
| Test component của TAF | Như phần mềm khác: test riêng từng component, cả functional và non-functional (performance efficiency, resource utilization); vd object verification với nhiều loại object; log và report phải chính xác; non-functional: suy giảm hiệu năng, memory leak, interoperability | 7.1.1 |
| Kiểm suite | Kiểm thành phần suite · kiểm test mới dùng tính năng mới của TAF · xét repeatability · xét intrusiveness | 7.1.2 |
| Thành phần suite | Đầy đủ (test case có expected result, có test data) và đúng version TAF, SUT | 7.1.2 |
| Tính năng mới của TAF | Lần đầu dùng trong test case thì kiểm và theo dõi sát | 7.1.2 |
| Repeatability | Chạy lại phải cùng kết quả; test không tin cậy (vd race condition) **đưa ra khỏi suite đang chạy** và phân tích riêng | 7.1.2 |
| Intrusiveness | TAS gắn chặt SUT theo thiết kế; TAS nằm trong môi trường SUT có thể làm SUT hành xử khác khi test tay, ảnh hưởng performance; xâm nhập cao gây failure không có ở production; developer có thể yêu cầu tái hiện tay | 7.1.2 |
| Kết quả bất ngờ | Fail hoặc pass bất ngờ đều phải làm **root cause analysis**: xem log, dữ liệu performance, setup, teardown; chạy vài test riêng lẻ | 7.1.3 |
| Nơi có thể có defect | Test case, SUT, TAF, phần cứng, mạng; theo dõi tài nguyên; phân tích log; debug; có thể cần TA, BA, developer, system engineer | 7.1.3 |
| Assertion | Kiểm đủ assertion; **thiếu assertion có thể cho kết quả inconclusive** | 7.1.3 |
| Static analysis | Tìm vulnerability và defect trong code, cả SUT và TAF; quét tự động sớm qua pipeline; chủ động tìm defect; quan trọng trong DevSecOps | 7.1.4 |
| Output | Phân mức critical, high, medium, low; một số tool gợi ý cách sửa; đo chất lượng, gợi ý chỗ comment, cải thiện thiết kế xử lý tài nguyên (try/catch, vòng lặp), bỏ lời gọi thư viện kém | 7.1.4 |
| Ví dụ syllabus | Mật khẩu dạng plaintext trong test script; TAE phải mở rộng việc quét code sang cả code automation | 7.1.4 |

## Giải thích chi tiết

### Kiểm chứng môi trường (7.1.1) và kiểm chứng suite (7.1.2) khác nhau thế nào (TAE-7.1.1, TAE-7.1.2)

Theo syllabus CTAL-TAE v2.0 mục 7.1.1 và 7.1.2, hai việc trả lời hai câu hỏi khác nhau:
- **Kiểm chứng môi trường** trả lời: **nền** (tool, cấu hình, kết nối, component TAF) có chạy đúng không?
- **Kiểm chứng suite** trả lời: **bộ test** chạy trên nền đó có đầy đủ, nhất quán, cho kết quả tin cậy không?

| | **Môi trường (7.1.1)** | **Suite (7.1.2)** |
|---|---|---|
| Ý chính | Tool, cấu hình, kết nối, component TAF | Test script, test suite |
| Các bước | Cài đặt, setup, cấu hình, tùy biến tool · setup/teardown lặp lại được · kết nối hệ thống, interface · test component TAF | Thành phần suite · test cho tính năng mới của TAF · repeatability · intrusiveness |
| Vấn đề điển hình | Hai agent khác version tool; không vào được SUT do quyền | Test thiếu expected result; test flaky do race condition |
| Cách xử lý | Cài tự động hoặc copy từ repository; configuration management; kiểm tiền điều kiện | Kiểm đầy đủ và version; đưa test flaky ra khỏi suite đang chạy |
| Nguồn gốc | 7.1.1 | 7.1.2 |

**Ví dụ lập kế hoạch kiểm chứng môi trường (K3):**
1. Cài TAS bằng script từ repository nội bộ trên cả ba agent, so version tool và file cấu hình → cài đặt và cấu hình.
2. Gỡ và cài lại TAS trên một agent, chạy cùng bộ test mẫu, so kết quả → setup/teardown lặp lại được.
3. Đăng nhập agent, mở tool, gọi URL SUT, kiểm quyền ghi vào thư mục report → kết nối.
4. Chạy unit test cho hàm so sánh bảng của TAF với nhiều loại bảng; theo dõi RAM khi chạy 2 giờ → test component TAF (functional và non-functional).

**Mẹo nhận ra trong đề thi:**
- "same version and same configuration of the TAS across SUTs" → cài tự động hoặc copy từ repository.
- "log into servers, verify tools can access the SUT, permissions for logging" → kiểm kết nối.
- "race condition", "unreliable results" → repeatability, đưa test ra khỏi suite đang chạy.
- **Bẫy:** test flaky không bị xóa ngay và cũng không giữ trong suite chính; syllabus nói **chuyển ra** và **phân tích riêng**.
- **Bẫy:** TAF component cũng cần **non-functional** testing (performance, resource utilization), không chỉ functional.

Nguồn: Syllabus CTAL-TAE v2.0, mục 7.1.1, 7.1.2.

### Fail bất ngờ và pass bất ngờ: xử lý khác nhau không (TAE-7.1.3)

Theo syllabus CTAL-TAE v2.0 mục 7.1.3, câu hỏi chung là: kết quả này **có đáng tin không**?
- **Fail bất ngờ** trả lời câu: lỗi nằm ở test case, SUT, TAF, phần cứng hay mạng?
- **Pass bất ngờ** trả lời câu: test có **thật sự kiểm** điều nó nói không?

| | **Fail bất ngờ** | **Pass bất ngờ** |
|---|---|---|
| Ý chính | Test đỏ khi không mong đợi | Test xanh khi không mong đợi |
| Cách xử lý chung | Root cause analysis: log, dữ liệu performance, setup, teardown; chạy vài test riêng lẻ | Như cột trái |
| Điểm cần nghĩ tới | Failure chập chờn khó phân tích hơn; theo dõi tài nguyên hệ thống | Kiểm đủ assertion; thiếu assertion có thể cho kết quả inconclusive |
| Người hỗ trợ | Test analyst, BA, developer, system engineer | Như cột trái |

**Ví dụ để phân biệt:**
- Test thanh toán fail 1/20 lần, chỉ khi chạy song song; log cho thấy CPU agent 100 % → fail bất ngờ, nghi phần cứng hoặc tài nguyên.
- Đội biết bản build có lỗi tính phí ship, nhưng test vẫn pass; mở code thấy test không có assertion phí ship → pass bất ngờ do thiếu assertion.

**Mẹo nhận ra trong đề thi:**
- **Bẫy:** "test pass thì không cần phân tích" sai; syllabus nói fail **hoặc pass** bất ngờ đều phải làm root cause analysis.
- **Bẫy:** defect có thể ở **hardware hoặc network**, không chỉ SUT hay script.

Nguồn: Syllabus CTAL-TAE v2.0, mục 7.1.3.

### Static analysis cho code SUT và cho code automation (TAE-7.1.4)

Theo syllabus CTAL-TAE v2.0 mục 7.1.4, câu hỏi là: có nên quét **cả code automation** không? Có.

| Khía cạnh | Nội dung |
|---|---|
| Ý chính | Static code analysis tìm vulnerability và defect trong code, cả SUT lẫn TAF |
| Vấn đề nằm ở | Code automation cũng là code; có thể đưa code kém chất lượng vào SDLC |
| Cách xử lý | Quét tự động sớm qua pipeline; TAE mở rộng việc quét sang code automation |
| Output | Mức critical / high / medium / low; một số tool gợi ý cách sửa, đưa ra dòng code lỗi |
| Ví dụ syllabus | Mật khẩu dạng plaintext trong một hoặc nhiều test script |
| Lưu ý | Code automation không nhất thiết deploy cùng phần mềm, nhưng vẫn có lỗ hổng nếu mật khẩu bị lộ |
| Liên quan | DevSecOps; ISTQB CT-SEC |

**Mẹo nhận ra trong đề thi:**
- **Bẫy:** "code automation không deploy lên production nên không cần quét" sai.
- **Bẫy:** syllabus gọi static analysis là kỹ thuật **chủ động** phát hiện defect (proactive defect detection), quét sớm trong SDLC qua pipeline.

Nguồn: Syllabus CTAL-TAE v2.0, mục 7.1.4.

## Ví dụ thực tế

Mục 7.1.4 nêu ví dụ mật khẩu plaintext trong test script mà static analysis tìm được.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** đoạn dưới đây đặt mật khẩu cạnh cách đọc từ biến môi trường; công cụ quét bí mật trong pipeline (vd gitleaks, bandit cho Python) là lựa chọn minh họa, syllabus không nêu tên tool.

```python
# Bị static analysis báo: mật khẩu plaintext trong test script
def test_admin_login(page):
    login(page, "admin", "P@ssw0rd!")          # vi phạm bảo mật

# Sửa: đọc từ secret của pipeline
import os
def test_admin_login(page):
    login(page, "admin", os.environ["ADMIN_PASSWORD"])
```

## Câu luyện

**Câu 1** · K3 · TAE-7.1.1

A TAS will be installed on six CI agents serving different SUTs. The test manager wants to be sure that all tests on all SUTs run with the same TAS version and configuration. Which step should the verification plan include?<br>
*Một TAS sẽ được cài trên sáu CI agent phục vụ các SUT khác nhau. Test manager muốn chắc mọi test trên mọi SUT chạy với cùng version và cấu hình TAS. Kế hoạch kiểm chứng nên có bước nào?*

a) Install the TAS on each agent by hand, following a written checklist<br>
*a) Cài TAS bằng tay trên từng agent, theo checklist viết sẵn*

b) Install the TAS with automated installation scripts or by copying from a repository<br>
*b) Cài TAS bằng script cài đặt tự động hoặc copy từ repository*

c) Let each team upgrade the TAS whenever a new version appears<br>
*c) Để mỗi đội nâng cấp TAS bất cứ khi nào có version mới*

d) Skip verification, because the tool vendor has already tested every component of the TAS in its lab<br>
*d) Bỏ kiểm chứng, vì nhà cung cấp tool đã test mọi component của TAS trong phòng lab của họ*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · TAE-7.1.1

b) is correct: automated installation or copying from a repository can guarantee the same TAS version and configuration across SUTs.<br>
*b) đúng: cài tự động hoặc copy từ repository bảo đảm cùng version và cấu hình TAS trên các SUT.*

a) manual placement can still differ between agents; c) leads to different versions; d) the TAS and its components still require verification.<br>
*a) đặt file bằng tay vẫn có thể khác nhau giữa các agent; c) dẫn tới version khác nhau; d) TAS và component của nó vẫn cần kiểm chứng.*

Nguồn: CTAL-TAE v2.0, mục 7.1.1
</details>

**Câu 2** · K3 · TAE-7.1.1

The TAF contains a component that verifies table objects in the GUI. The team plans to test it before use. Which test plan BEST matches the syllabus?<br>
*TAF có một component kiểm các đối tượng bảng trên GUI. Đội định test nó trước khi dùng. Kế hoạch test nào khớp syllabus NHẤT?*

a) Test it with a wide range of table types and also check its resource utilization over long runs<br>
*a) Test với nhiều loại bảng khác nhau và kiểm cả mức dùng tài nguyên khi chạy lâu*

b) Test it with one typical table, because the SUT tests will reveal other problems<br>
*b) Test với một bảng điển hình, vì test của SUT sẽ lộ các vấn đề khác*

c) Review its source code, because static analysis can find defects in TAF code<br>
*c) Review source code, vì static analysis tìm được defect trong code TAF*

d) Measure its performance, because functional behavior is covered by the tool vendor<br>
*d) Đo hiệu năng, vì hành vi functional đã do nhà cung cấp tool lo*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K3 · TAE-7.1.1

a) is correct: object verification components should be tested on a wide range of object classes, and TAF components also need non-functional testing such as resource utilization.<br>
*a) đúng: component kiểm đối tượng phải test với nhiều loại đối tượng, và component TAF cũng cần non-functional testing như resource utilization.*

b) is too narrow; c) a code review does not test the component's behavior; d) leaves out functional testing.<br>
*b) quá hẹp; c) review code không test được hành vi của component; d) bỏ qua functional testing.*

Nguồn: CTAL-TAE v2.0, mục 7.1.1
</details>

**Câu 3** · K2 · TAE-7.1.2

A test in the regression suite sometimes fails because of a race condition. What does the syllabus recommend?<br>
*Một test trong regression suite thỉnh thoảng fail do race condition. Syllabus khuyến nghị gì?*

a) Rerun it automatically in the active suite until it passes<br>
*a) Tự động chạy lại trong suite đang chạy đến khi pass*

b) Move it out of the active suite and analyze it separately<br>
*b) Chuyển nó ra khỏi suite đang chạy và phân tích riêng*

c) Keep it in the suite and ignore its result<br>
*c) Giữ trong suite và bỏ qua kết quả của nó*

d) Delete it from the testware to keep the suite reliable<br>
*d) Xóa nó khỏi testware để suite đáng tin*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · TAE-7.1.2

b) is correct: unreliable tests should be moved from the active suite and analyzed separately to find the root cause.<br>
*b) đúng: test không tin cậy nên chuyển khỏi suite đang chạy và phân tích riêng để tìm nguyên nhân gốc.*

a) and c) waste time on repeated analysis and hide the root cause; d) is not what the syllabus says.<br>
*a) và c) tốn thời gian phân tích lặp lại và che nguyên nhân gốc; d) không phải điều syllabus nói.*

Nguồn: CTAL-TAE v2.0, mục 7.1.2
</details>

**Câu 4** · K2 · TAE-7.1.2

An agent of the TAS runs inside the SUT environment. Some failures appear only in automated runs and never in production. Which aspect of suite verification explains this?<br>
*Một agent của TAS chạy bên trong môi trường SUT. Một số failure chỉ xuất hiện khi chạy tự động, không bao giờ có ở production. Khía cạnh nào của việc kiểm chứng suite giải thích điều này?*

a) Composition of the test suite<br>
*a) Thành phần của test suite*

b) Intrusiveness of automated test tools<br>
*b) Mức xâm nhập (intrusiveness) của tool test tự động*

c) New features of the TAF<br>
*c) Tính năng mới của TAF*

d) Version of the test data used by the suite<br>
*d) Version của test data mà suite dùng*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · TAE-7.1.2

b) is correct: a high level of intrusion can cause failures during testing that are not evident in production.<br>
*b) đúng: mức xâm nhập cao có thể gây failure khi test mà không thấy ở production.*

a) is about completeness and versions; c) is about the first use of new TAF features; d) is not one of the listed aspects.<br>
*a) là đầy đủ và version; c) là lần đầu dùng tính năng mới của TAF; d) không thuộc các khía cạnh được liệt kê.*

Nguồn: CTAL-TAE v2.0, mục 7.1.2
</details>

**Câu 5** · K2 · TAE-7.1.3

A test passed although the team knew the build contained a defect in the feature under test. What should the TAE check FIRST in the test script?<br>
*Một test pass dù đội biết bản build có defect ở đúng tính năng đang test. TAE nên kiểm gì TRƯỚC TIÊN trong test script?*

a) Whether the assertions are in place<br>
*a) Đã có assertion cần thiết chưa*

b) Whether the test uses the newest TAF version<br>
*b) Test có dùng version TAF mới nhất không*

c) Whether the test name follows the naming convention<br>
*c) Tên test có theo quy ước đặt tên không*

d) Whether the test runs in parallel with others<br>
*d) Test có chạy song song với test khác không*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · TAE-7.1.3

a) is correct: an unexpected pass needs root cause analysis; missing assertions may result in inconclusive results.<br>
*a) đúng: pass bất ngờ cần root cause analysis; thiếu assertion có thể cho kết quả inconclusive.*

b), c), d) do not explain why a known defect was not detected.<br>
*b), c), d) không giải thích vì sao defect đã biết không bị phát hiện.*

Nguồn: CTAL-TAE v2.0, mục 7.1.3
</details>

**Câu 6** · K2 · TAE-7.1.4

Which statement about static analysis of test automation code is consistent with the syllabus?<br>
*Phát biểu nào về static analysis cho code test automation phù hợp với syllabus?*

a) It is unnecessary, because test automation code is not deployed with the software<br>
*a) Không cần, vì code test automation không deploy cùng phần mềm*

b) It can detect security violations such as a plaintext password in a test script<br>
*b) Có thể phát hiện vi phạm bảo mật như mật khẩu plaintext trong test script*

c) It replaces the need to run the automated tests<br>
*c) Thay thế việc chạy automated test*

d) It works for the programming language of the SUT but not for test automation languages<br>
*d) Làm được với ngôn ngữ lập trình của SUT nhưng không với ngôn ngữ của automation*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · TAE-7.1.4

b) is correct: static analysis tools can analyze test automation code for security violations, such as a plaintext password.<br>
*b) đúng: tool static analysis có thể phân tích code automation để tìm vi phạm bảo mật như mật khẩu plaintext.*

a) the syllabus says vulnerabilities remain even if the code is not deployed; c) is not stated; d) tools support many languages, including those of test automation.<br>
*a) syllabus nói vẫn có lỗ hổng dù code không deploy; c) không có trong syllabus; d) tool hỗ trợ nhiều ngôn ngữ, kể cả ngôn ngữ của automation.*

Nguồn: CTAL-TAE v2.0, mục 7.1.4
</details>

## Bẫy của chương này

- Fail **hoặc pass** bất ngờ đều cần root cause analysis.
- Test flaky: chuyển khỏi suite đang chạy, phân tích riêng.
- Component TAF cần cả functional và non-functional testing.
- Code automation cũng phải quét static analysis.

## Nguồn

- Syllabus CTAL-TAE v2.0 (2024-05-03), mục 7.1.1–7.1.4
- Exam Structures & Rules Tables v1.21, bảng CTAL-TAE v2.0: chương 7 có 6 câu, 8 điểm
