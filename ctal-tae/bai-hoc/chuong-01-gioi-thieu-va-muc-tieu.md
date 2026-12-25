# Chương 1: giới thiệu và mục tiêu của test automation

Bài học chương 1 CTAL-TAE v2.0: test automation là gì, ưu điểm, nhược điểm, giới hạn, cách áp dụng theo từng mô hình SDLC và cách chọn tool cho một SUT.

- **Chứng chỉ**: CTAL-TAE v2.0
- **Chương**: 1
- **LO**: TAE-1.1.1, TAE-1.2.1, TAE-1.2.2
- **Loại**: lý thuyết
- **Thời gian**: 60 phút (45 phút theo syllabus + 15 phút luyện)
- **Trong đề**: 3 câu K2 · 3 điểm (mỗi LO 1 câu)

## Mục tiêu

Học xong bạn làm được:

1. Giải thích ưu điểm, nhược điểm và giới hạn của test automation, không nhầm ba nhóm với nhau (TAE-1.1.1, K2).
2. Giải thích test automation được áp dụng thế nào trong waterfall, V-model và Agile (TAE-1.2.1, K2).
3. Chọn hướng tool phù hợp cho một SUT dựa trên yêu cầu dự án, chi phí và năng lực đội (TAE-1.2.2, K2).

## Điểm phải nhớ

| Ý | Nội dung cần nhớ | Mục |
|---|---|---|
| Test automation là gì | Một hoặc nhiều hoạt động: dùng tool chuyên dụng để điều khiển và dựng test suite, chạy test tự động, so sánh actual result với expected result | 1.1.1 |
| Phạm vi | SUT có UI, không có UI, mobile app, network protocol và kết nối | 1.1.1 |
| Ưu điểm | Nhiều test hơn mỗi build · chạy được test không làm tay được (real time, remote, parallel) · test phức tạp hơn · nhanh hơn · ít lỗi do người · dùng tài nguyên test hiệu quả hơn · phản hồi nhanh về chất lượng · giúp cải thiện reliability (availability, recoverability) · chạy nhất quán qua các chu kỳ | 1.1.1 |
| Nhược điểm | Thêm chi phí (thuê TAE, phần cứng, đào tạo) · đầu tư ban đầu · thời gian phát triển và bảo trì · cần mục tiêu automation rõ ràng · test cứng nhắc, khó thích nghi khi SUT đổi · automation có thể đưa thêm defect | 1.1.1 |
| Giới hạn | Không phải test thủ công nào cũng tự động được · chỉ kiểm cái đã lập trình để kiểm · chỉ kiểm kết quả máy đọc được · chỉ kiểm kết quả có automated test oracle | 1.1.1 |
| Waterfall | Viết automation song song hoặc sau giai đoạn implementation; chạy test chủ yếu ở giai đoạn verification | 1.2.1 |
| V-model | Mỗi test level có thể có một TAF riêng, syllabus nói việc này "khả thi và được khuyến nghị" | 1.2.1 |
| Agile | TAE và đại diện business cùng quyết roadmap; code review, pair programming, chạy automation thường xuyên; xóa silo để đạt in-sprint automation | 1.2.1 |
| Chọn tool | Phân tích SUT trước · lấy yêu cầu dự án làm baseline · luôn tính chi phí · xét đội: ít kỹ năng lập trình thì low-code / no-code, đội kỹ thuật thì chọn tool cùng ngôn ngữ với SUT | 1.2.2 |

## Giải thích chi tiết

Mỗi chủ đề dưới đây là một cặp khái niệm hay bị trộn trong đề. Đọc sau bảng "Điểm phải nhớ", trước khi làm câu luyện.

### Nhược điểm và giới hạn của test automation khác nhau thế nào (TAE-1.1.1)

Theo syllabus CTAL-TAE v2.0 mục 1.1.1, hai nhóm này trả lời hai câu hỏi khác nhau:
- **Nhược điểm (disadvantage)** trả lời: làm automation thì **phải trả giá gì**? Đây là chi phí, công sức, rủi ro.
- **Giới hạn (limitation)** trả lời: automation **không bao giờ làm được gì**, dù có bỏ bao nhiêu tiền?

| | **Nhược điểm** | **Giới hạn** |
|---|---|---|
| Ý chính | Cái giá phải trả khi dùng automation | Ranh giới về bản chất của automation |
| Vấn đề nằm ở | Ngân sách, thời gian, kỹ năng, độ cứng của test | Cái máy không quan sát hay phán đoán được |
| Cách xử lý | Đặt mục tiêu rõ, tính chi phí bảo trì từ đầu, đầu tư TAE và đào tạo | Giữ test thủ công hoặc review cho phần automation không với tới |
| Ngoại lệ | Syllabus không nêu ngoại lệ | Syllabus không nêu ngoại lệ |
| Nguồn gốc | Danh sách "potential disadvantages" của 1.1.1 | Danh sách "limitations" của 1.1.1 |

**Ví dụ để phân biệt:**
- Đội phải mua thêm máy chạy test và thuê một TAE → **nhược điểm** (chi phí).
- UI đổi layout, 80 script gãy cùng lúc → **nhược điểm** (rigidity, kém thích nghi).
- Không có cách tự động nào đánh giá "màu sắc này có dễ chịu với người dùng không" → **giới hạn** (kết quả không máy đọc được, không có automated test oracle).
- Script chỉ assert tổng tiền, không assert email xác nhận, nên email gửi sai vẫn pass → **giới hạn** (chỉ kiểm cái đã lập trình).

**Mẹo nhận ra trong đề thi:**
- Đề nói "cost", "investment", "time to maintain", "additional defects", "rigid" → nhược điểm.
- Đề nói "cannot", "only checks", "machine interpretable", "test oracle" → giới hạn.
- **Bẫy:** "less subject to human error" và "improves consistency" là **ưu điểm**, đừng chọn khi đề hỏi nhược điểm.
- **Bẫy:** "Introduction of additional defects by test automation" là nhược điểm có trong syllabus. Đây là ý dễ bị bỏ qua vì nghe ngược đời.

Nguồn: Syllabus CTAL-TAE v2.0, mục 1.1.1.

### Waterfall, V-model và Agile khác nhau ở đâu khi làm automation (TAE-1.2.1)

Theo syllabus CTAL-TAE v2.0 mục 1.2.1, mỗi mô hình trả lời câu hỏi "automation được viết và chạy lúc nào" theo một cách khác:

| | **Waterfall** | **V-model** | **Agile** |
|---|---|---|---|
| Ý chính | Tuyến tính, tuần tự, mỗi phase kết thúc bằng tài liệu được duyệt | Tuần tự; mỗi mức requirement có một hoạt động test và tích hợp tương ứng | Lặp; TAE và business cùng quyết roadmap, timeline |
| Automation viết khi nào | Song song hoặc sau phase implementation | Theo từng test level | Ngay trong sprint (in-sprint automation) |
| Automation chạy khi nào | Phase verification, vì component chưa sẵn sàng trước đó | Ở từng test level: component, component integration, system, system integration, acceptance | Chạy thường xuyên |
| Điểm syllabus nhấn mạnh | Chạy test muộn | Một TAF cho mỗi test level là khả thi và được khuyến nghị | Code review, pair programming, xóa silo giữa dev, tester và stakeholder |
| Nguồn gốc | 1.2.1 | 1.2.1, dẫn CTFL mục 2.2 | 1.2.1, dẫn CT-TAS mục 3.2 |

**Ví dụ để phân biệt:**
- Dự án ngân hàng chốt toàn bộ spec, code 6 tháng, rồi mới chạy bộ regression tự động trong 4 tuần verification → **waterfall**.
- Dự án thiết bị y tế có TAF riêng cho component test (pytest) và TAF riêng cho system test (Playwright) → **V-model**.
- Sprint 2 tuần, user story chỉ "Done" khi test API và UI tự động của story đã vào pipeline → **Agile, in-sprint automation**.

**Mẹo nhận ra trong đề thi:**
- Đề nói "documentation approved at each phase", "verification phase" → waterfall.
- Đề nói "corresponding test level for each requirement level", "TAF for each test level" → V-model.
- Đề nói "eliminating silos", "in-sprint", "pair programming" → Agile.
- **Bẫy:** lựa chọn "trong V-model chỉ nên có một TAF cho mọi level" sai, syllabus khuyến nghị TAF cho từng level.

Nguồn: Syllabus CTAL-TAE v2.0, mục 1.2.1.

### Low-code / no-code và tool cùng ngôn ngữ với SUT: chọn khi nào (TAE-1.2.2)

Theo syllabus CTAL-TAE v2.0 mục 1.2.2, hai hướng chọn tool trả lời hai câu hỏi khác nhau về **đội**:
- **Low-code / no-code** trả lời: đội **ít hoặc không có kinh nghiệm lập trình** thì làm automation bằng gì?
- **Tool cùng ngôn ngữ với SUT** trả lời: đội **có kỹ năng lập trình** thì chọn tool thế nào để làm việc tốt với developer?

| | **Low-code / no-code** | **Cùng ngôn ngữ với SUT** |
|---|---|---|
| Ý chính | Phương án khả thi khi tester ít kinh nghiệm lập trình | Hữu ích với technical tester biết lập trình |
| Vấn đề nằm ở | Rào cản kỹ năng | Phối hợp với developer |
| Lợi ích syllabus nêu | Đội vẫn làm được automation | Debug defect của automation cùng developer hiệu quả hơn · đào tạo chéo giữa các đội |
| Ngoại lệ | Capture/playback (no-code) khó bảo trì, xem chương 3 | Syllabus không nêu ngoại lệ |
| Bước trước đó | Phân tích SUT, lấy yêu cầu dự án làm baseline, tính chi phí | Như cột trái |

**Ví dụ để phân biệt:**
- Đội 4 tester nghiệp vụ, chưa ai viết code, cần tự động vài luồng web ổn định → **low-code / no-code** là lựa chọn khả thi.
- Backend viết bằng Python, đội test biết Python → chọn **pytest + Playwright cho Python** để debug cùng developer.

**Mẹo nhận ra trong đề thi:**
- Bước đầu tiên khi chọn tool luôn là **phân tích SUT** và yêu cầu dự án, không phải so sánh tính năng tool.
- **Bẫy:** "chọn càng ít tool càng tốt" không có trong syllabus; syllabus nói không giới hạn số tool, nhưng **luôn phải tính chi phí**.
- **Bẫy:** "COTS luôn rẻ hơn open-source" hay ngược lại đều không có trong syllabus; syllabus chỉ nói cả hai có thể là quá trình phức tạp.

Nguồn: Syllabus CTAL-TAE v2.0, mục 1.2.2.

## Ví dụ thực tế

Ba hoạt động trong định nghĩa test automation (mục 1.1.1): dùng tool để điều khiển và dựng test, chạy test tự động, so sánh actual result với expected result. Giới hạn liên quan: test chỉ kiểm cái đã được lập trình để kiểm.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** đoạn pytest + Playwright dưới đây chỉ minh họa ba hoạt động trên; syllabus không nêu tên tool nào.

```python
# pytest + Playwright: dựng, chạy, so sánh actual với expected
def test_login_shows_dashboard(page):
    page.goto("https://shop.example/login")          # điều khiển SUT
    page.get_by_label("Email").fill("qa@example.com")
    page.get_by_label("Password").fill("secret")
    page.get_by_role("button", name="Sign in").click()
    assert page.get_by_role("heading").inner_text() == "Dashboard"  # so sánh
    # Giới hạn: test không biết logo có bị méo hay không, vì không ai lập trình bước kiểm đó.
```

## Câu luyện

**Câu 1** · K2 · TAE-1.1.1

Which of the following is a LIMITATION of test automation rather than a disadvantage?<br>
*Điều nào sau đây là một GIỚI HẠN (limitation) của test automation, chứ không phải nhược điểm?*

a) An initial investment is needed to set up the test automation solution before benefits appear<br>
*a) Cần đầu tư ban đầu để dựng test automation solution trước khi thấy lợi ích*

b) Automated tests are limited to results that an automated test oracle can verify<br>
*b) Automated test bị giới hạn ở những kết quả mà một automated test oracle xác minh được*

c) Automated tests are rigid and adapt poorly to changes in the SUT<br>
*c) Automated test cứng nhắc và kém thích nghi khi SUT thay đổi*

d) Time is needed to develop and maintain the test automation solution<br>
*d) Cần thời gian để phát triển và bảo trì test automation solution*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · TAE-1.1.1

b) is correct: needing an automated test oracle is listed as a limitation.<br>
*b) đúng: cần automated test oracle là một giới hạn được liệt kê.*

a), c) and d) are listed as disadvantages (cost, rigidity, maintenance time).<br>
*a), c) và d) nằm trong danh sách nhược điểm (chi phí, độ cứng, thời gian bảo trì).*

Nguồn: CTAL-TAE v2.0, mục 1.1.1
</details>

**Câu 2** · K2 · TAE-1.1.1

Which statement describes an ADVANTAGE of test automation according to the syllabus?<br>
*Phát biểu nào mô tả một ƯU ĐIỂM của test automation theo syllabus?*

a) It allows tests that cannot be executed manually, such as parallel testing<br>
*a) Cho phép chạy test không thể làm thủ công, ví dụ parallel testing*

b) It removes the need for clear test automation objectives<br>
*b) Không còn cần mục tiêu test automation rõ ràng*

c) It can check quality characteristics that a machine cannot interpret, such as subjective ones<br>
*c) Kiểm được cả đặc tính chất lượng mà máy không diễn giải được, như đặc tính mang tính cảm nhận*

d) It guarantees that no additional defects are introduced into the testware or into the SUT<br>
*d) Bảo đảm không có defect mới nào được đưa vào testware hay vào SUT*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · TAE-1.1.1

a) is correct: real-time, remote and parallel testing are the syllabus examples of tests that cannot be run manually.<br>
*a) đúng: real time, remote và parallel testing là ví dụ syllabus nêu cho test không chạy thủ công được.*

b) is wrong: clear objectives are a requirement (listed among disadvantages).<br>
*b) sai: mục tiêu rõ ràng là điều bắt buộc (nằm trong danh sách nhược điểm).*

c) is wrong: only machine-interpretable results can be checked (limitation).<br>
*c) sai: chỉ kiểm được kết quả máy đọc được (giới hạn).*

d) is wrong: automation can introduce additional defects (disadvantage).<br>
*d) sai: automation có thể đưa thêm defect (nhược điểm).*

Nguồn: CTAL-TAE v2.0, mục 1.1.1
</details>

**Câu 3** · K2 · TAE-1.2.1

A project follows the V-model. How does the syllabus recommend organizing test automation frameworks?<br>
*Một dự án theo V-model. Syllabus khuyến nghị tổ chức test automation framework (TAF) thế nào?*

a) One shared TAF introduced at the acceptance test level<br>
*a) Một TAF dùng chung, đưa vào ở acceptance test level*

b) A TAF for each test level, from component to acceptance<br>
*b) Một TAF cho mỗi test level, từ component tới acceptance*

c) A TAF built in parallel with the implementation phase and run in the verification phase<br>
*c) Một TAF dựng song song với giai đoạn implementation và chạy ở giai đoạn verification*

d) No TAF, because the V-model relies on manual testing<br>
*d) Không cần TAF, vì V-model dựa vào kiểm thử thủ công*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · TAE-1.2.1

b) is correct: providing a TAF for each test level is possible and recommended.<br>
*b) đúng: có TAF cho mỗi test level là khả thi và được khuyến nghị.*

a), c) and d) contradict the V-model description in the syllabus; "verification phase" belongs to the waterfall description.<br>
*a), c) và d) trái với mô tả V-model trong syllabus; "giai đoạn verification" thuộc mô tả waterfall.*

Nguồn: CTAL-TAE v2.0, mục 1.2.1
</details>

**Câu 4** · K2 · TAE-1.2.1

In which SDLC model does the syllabus state that test runs usually take place during the verification phase because components are not ready earlier?<br>
*Trong mô hình SDLC nào syllabus nói việc chạy test thường diễn ra ở giai đoạn verification vì các component chưa sẵn sàng trước đó?*

a) Agile software development<br>
*a) Agile software development*

b) Spiral model<br>
*b) Mô hình xoắn ốc (spiral)*

c) V-model<br>
*c) V-model*

d) Waterfall model<br>
*d) Mô hình thác nước (waterfall)*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · TAE-1.2.1

d) is correct: this is how the syllabus describes test automation in the waterfall model.<br>
*d) đúng: đây là mô tả test automation trong waterfall của syllabus.*

a) aims for in-sprint automation; b) is not covered in this syllabus; c) is described through test levels, each with a TAF.<br>
*a) hướng tới in-sprint automation; b) không có trong syllabus này; c) được mô tả qua các test level, mỗi level một TAF.*

Nguồn: CTAL-TAE v2.0, mục 1.2.1
</details>

**Câu 5** · K2 · TAE-1.2.2

A team of business testers with almost no programming experience must automate stable regression tests for a web application. Which choice is MOST consistent with the syllabus?<br>
*Một đội tester nghiệp vụ gần như không có kinh nghiệm lập trình phải tự động hóa các regression test ổn định cho một ứng dụng web. Lựa chọn nào phù hợp NHẤT với syllabus?*

a) Consider a low-code or no-code solution<br>
*a) Cân nhắc giải pháp low-code hoặc no-code*

b) Build a custom framework in the same language as the SUT<br>
*b) Tự xây framework bằng cùng ngôn ngữ với SUT*

c) Postpone automation until every tester can program<br>
*c) Hoãn automation cho tới khi mọi tester đều biết lập trình*

d) Select the tool with the largest number of features<br>
*d) Chọn tool có nhiều tính năng nhất*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · TAE-1.2.2

a) is correct: with little or no programming experience, low-code or no-code may be a viable choice.<br>
*a) đúng: khi đội ít hoặc không có kinh nghiệm lập trình, low-code hoặc no-code có thể là lựa chọn khả thi.*

b) fits technical testers with programming skills; c) is not suggested; d) ignores cost and project requirements.<br>
*b) hợp với technical tester biết lập trình; c) không được gợi ý; d) bỏ qua chi phí và yêu cầu dự án.*

Nguồn: CTAL-TAE v2.0, mục 1.2.2
</details>

**Câu 6** · K2 · TAE-1.2.2

What should a TAE do FIRST to identify the most suitable test automation tools for a project?<br>
*TAE nên làm gì TRƯỚC TIÊN để xác định tool test automation phù hợp nhất cho một dự án?*

a) Compare licence prices of commercial tools<br>
*a) So sánh giá license của các tool thương mại*

b) Ask developers which automation tool they used on previous projects and reuse that tool<br>
*b) Hỏi developer đã dùng tool automation nào ở các dự án trước và dùng lại tool đó*

c) Analyze the SUT and identify the project requirements as a baseline<br>
*c) Phân tích SUT và xác định yêu cầu dự án làm baseline*

d) Run a pilot project with the most popular tool<br>
*d) Chạy pilot project với tool phổ biến nhất*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · TAE-1.2.2

c) is correct: the SUT must first be analyzed, and project requirements form the baseline for tool selection.<br>
*c) đúng: phải phân tích SUT trước, yêu cầu dự án là baseline để chọn tool.*

a) costs must always be considered, but the SUT must be analyzed first; b) is not a syllabus criterion; d) a pilot comes after the tools to evaluate are known (chapter 4).<br>
*a) luôn phải tính chi phí, nhưng phải phân tích SUT trước; b) không phải tiêu chí của syllabus; d) pilot làm sau khi đã có các tool cần đánh giá (chương 4).*

Nguồn: CTAL-TAE v2.0, mục 1.2.2, 4.1.1
</details>

## Bẫy của chương này

- Trộn ba danh sách ưu điểm / nhược điểm / giới hạn: đọc kỹ đề hỏi nhóm nào.
- "Automation tìm được nhiều defect hơn test thủ công" không có trong syllabus; ưu điểm là nhanh hơn, nhiều test hơn, phản hồi nhanh hơn.
- "Automation thay thế hoàn toàn test thủ công" mâu thuẫn với giới hạn "không phải test thủ công nào cũng tự động được".

## Nguồn

- Syllabus CTAL-TAE v2.0 (2024-05-03), mục 1.1.1, 1.2.1, 1.2.2
- Exam Structures & Rules Tables v1.21, bảng CTAL-TAE v2.0: chương 1 có 3 câu K2, mỗi câu 1 điểm
