# Chương 4: triển khai test automation

Bài học chương 4 CTAL-TAE v2.0: hướng dẫn cho pilot và deployment, phân tích deployment risk và cách giảm, các yếu tố hỗ trợ và ảnh hưởng tới maintainability của TAS.

- **Chứng chỉ**: CTAL-TAE v2.0
- **Chương**: 4
- **LO**: TAE-4.1.1, TAE-4.2.1, TAE-4.3.1
- **Loại**: lý thuyết
- **Thời gian**: 170 phút (150 phút theo syllabus + 20 phút luyện)
- **Trong đề**: 4 câu · 7 điểm (K3 1 câu × 2 điểm, K4 1 câu × 3 điểm, K2 2 câu × 1 điểm; TAE-4.3.1 có 2 câu)

## Mục tiêu

Học xong bạn làm được:

1. Áp dụng các hướng dẫn cho pilot và deployment của test automation: phạm vi, prototype, timeline, tích hợp CI/CD sớm, khía cạnh phi kỹ thuật (TAE-4.1.1, K3).
2. Phân tích deployment risk và lập kế hoạch giảm thiểu: firewall, tài nguyên, mạng, packaging, logging, test structuring, updating (TAE-4.2.1, K4).
3. Giải thích các yếu tố hỗ trợ và ảnh hưởng maintainability: clean code, hardcoding, design pattern, static analyzer, branching (TAE-4.3.1, K2).

## Điểm phải nhớ

| Ý | Nội dung cần nhớ | Mục |
|---|---|---|
| Pilot | Xác định phạm vi kiểm chứng; pilot không lâu nhưng kết quả có thể đổi hướng dự án | 4.1.1 |
| Đánh giá để lập hướng dẫn | Ngôn ngữ lập trình · tool COTS / open-source phù hợp · test level · test case được chọn · approach phát triển test case | 4.1.1 |
| Prototype | Có thể làm nhiều prototype để thấy ưu nhược của từng approach, rồi chọn đường đi | 4.1.1 |
| Timeline | Định nghĩa timeline; kiểm tiến độ định kỳ để phát hiện và giảm risk | 4.1.1 |
| CI/CD trong pilot | Nên thử tích hợp vào CI/CD ngay trong pilot để lộ vấn đề sớm (SUT, TAS, tích hợp tool) | 4.1.1 |
| Khía cạnh phi kỹ thuật | Kiến thức, kinh nghiệm của thành viên · cấu trúc đội · license và quy định tổ chức · loại test và test level định làm | 4.1.1 |
| Kết thúc pilot | TAE **và test manager** đánh giá thành công / thất bại rồi ra quyết định | 4.1.1 |
| Deployment risk từ pilot | Firewall opening · resource utilization (CPU, RAM); thêm network connection và reliability | 4.2.1 |
| Ví dụ mobile | Thiết bị thật phải bật, đủ pin, có mạng, truy cập được SUT | 4.2.1 |
| Technical deployment risk | Packaging · logging · test structuring · updating | 4.2.1 |
| Packaging | Version control testware quan trọng như SUT; có thể đưa testware lên repository dùng chung (on-premises hoặc cloud) | 4.2.1 |
| Logging level | Fatal (có thể làm dừng test execution) · Error (fail test case) · Warn (bất thường nhưng không phá luồng) · Info · Debug · Trace (chi tiết hơn debug) | 4.2.1 |
| Test structuring | Phần quan trọng nhất của TAS là **test harness và test fixture**; fixture điều khiển environment, data, pre/postcondition, gom suite; test **repeatable và atomic** | 4.2.1 |
| Updating | Risk phổ biến: tự động update test harness (agent), đổi version thiết bị; giảm bằng nguồn điện đủ, kết nối mạng đúng, kế hoạch cấu hình thiết bị | 4.2.1 |
| Clean code (Robert C. Martin) | Đặt tên thống nhất, có nghĩa · cấu trúc dự án logic · tránh hardcoding · tránh quá nhiều tham số · tránh hàm dài, phức tạp · dùng logging · dùng design pattern khi có lợi · chú trọng testability | 4.3.1 |
| Hardcoding | Tránh bằng data-driven testing; hardcode giảm thời gian viết nhưng tốn công bảo trì; dùng **constant** cho giá trị ít đổi | 4.3.1 |
| Khác | Static analyzer cho chất lượng code · code formatter cho dễ đọc · branching strategy thống nhất (feature, release, defect fix) | 4.3.1 |

## Giải thích chi tiết

### Deployment risk hạ tầng và technical deployment risk khác nhau thế nào (TAE-4.2.1)

Theo syllabus CTAL-TAE v2.0 mục 4.2.1, hai nhóm risk trả lời hai câu hỏi khác nhau:
- **Deployment risk hạ tầng** trả lời: môi trường chạy có **cho phép** automation chạy ổn định không?
- **Technical deployment risk** trả lời: bản thân **testware và cách đóng gói, ghi log, tổ chức, cập nhật** có làm automation hỏng không?

| | **Hạ tầng** | **Technical** |
|---|---|---|
| Ý chính | Firewall, tài nguyên (CPU, RAM), network connection, reliability | Packaging, logging, test structuring, updating |
| Vấn đề nằm ở | Điều kiện môi trường, không gắn chặt với automation | Testware và tool của TAS |
| Cách xử lý | Chuẩn bị trước: mở firewall, cấp đủ tài nguyên, bảo đảm mạng; với mobile: thiết bị bật, đủ pin, có mạng, truy cập SUT | Version control và repository cho testware · logging level phù hợp · test fixture cho pre/postcondition · nguồn điện, mạng, kế hoạch cấu hình thiết bị cho risk update |
| Lưu ý syllabus nêu | Không thuần là việc của automation nhưng TAE phải bảo đảm để có quality gate tin cậy | Update tự động của agent và đổi version thiết bị là **một trong những risk kỹ thuật phổ biến nhất** |
| Nguồn gốc | 4.2.1 | 4.2.1 |

**Ví dụ phân tích (tình huống K4):**
- Pilot chạy ổn trên laptop nhưng fail hàng loạt trên CI agent của công ty vì không gọi được API staging → risk **firewall opening**; giảm thiểu: xin mở cổng trước khi triển khai rộng.
- Chạy 8 worker song song, agent hết RAM, test timeout ngẫu nhiên → **resource utilization**; giảm thiểu: chuẩn bị đủ tài nguyên trước khi triển khai (syllabus: "preparation must be made").
- Agent CI tự cập nhật trình duyệt qua đêm, sáng ra cả bộ test fail → **updating**; giảm thiểu: nguồn điện đủ, kết nối mạng đúng, kế hoạch cấu hình thiết bị (4.2.1).
- Hai đội copy tay thư mục testware cho nhau, không ai biết bản nào mới → **packaging**; giảm thiểu: version control, repository chung.
- Test fail nhưng log chỉ có "FAILED" → **logging**; giảm thiểu: dùng đủ các level; Debug có ích khi điều tra failure (4.2.1).

**Mẹo nhận ra trong đề thi:**
- Ghép từng triệu chứng vào bốn technical risk (packaging, logging, test structuring, updating) hoặc nhóm hạ tầng (firewall, tài nguyên, mạng, reliability).
- **Bẫy:** "Warn" là bất thường **không phá** luồng test; "Error" làm **fail** test case; "Fatal" có thể **dừng** cả test execution.
- **Bẫy:** syllabus nói "mọi logging level đều có ích", không có level nào "nên tắt hẳn trong automation".

Nguồn: Syllabus CTAL-TAE v2.0, mục 4.2.1.

### Hướng dẫn kỹ thuật và khía cạnh phi kỹ thuật của pilot khác nhau thế nào (TAE-4.1.1)

Theo syllabus CTAL-TAE v2.0 mục 4.1.1, pilot phải trả lời hai câu hỏi:
- **Kỹ thuật**: chọn **ngôn ngữ, tool, test level, test case, approach** nào?
- **Phi kỹ thuật**: **con người và tổ chức** có theo được không?

| | **Kỹ thuật** | **Phi kỹ thuật** |
|---|---|---|
| Ý chính | Năm mục đánh giá để lập hướng dẫn | Bốn mục cần đánh giá thêm trong pilot |
| Danh sách | Ngôn ngữ · tool COTS / open-source · test level · test case được chọn · approach phát triển test case | Kiến thức, kinh nghiệm thành viên · cấu trúc đội · license và quy định tổ chức · loại test và test level định làm |
| Cách làm | Prototype nhiều hướng; tích hợp CI/CD ngay trong pilot | Xét trong suốt pilot |
| Ai quyết | TAE và test manager đánh giá cuối pilot | Như cột trái |

**Ví dụ áp dụng:**
- Chọn 15 test case regression ổn định, giá trị cao cho pilot, không chọn test hay đổi → test case được chọn.
- Làm hai prototype: Playwright Python và một tool low-code, so thời gian viết và độ ổn định → prototype.
- Ngay tuần 2, đưa prototype vào pipeline để phát hiện agent thiếu trình duyệt → tích hợp CI/CD sớm.
- Kiểm tra license tool thương mại có cho chạy trên 10 agent không → license và quy định tổ chức.

**Mẹo nhận ra trong đề thi:**
- **Bẫy:** "chờ pilot xong mới tích hợp CI/CD" sai; syllabus khuyên thử tích hợp **trong** pilot.
- **Bẫy:** "pilot cần kéo dài để chắc chắn" sai; syllabus nói pilot không mất nhiều thời gian.
- **Bẫy:** đánh giá cuối pilot do **TAE và test manager**, không chỉ TAE.

Nguồn: Syllabus CTAL-TAE v2.0, mục 4.1.1.

### Hardcoding và constant khác nhau thế nào (TAE-4.3.1)

Theo syllabus CTAL-TAE v2.0 mục 4.3.1, cả hai đều là giá trị nằm trong code nhưng trả lời hai câu hỏi khác nhau:
- **Hardcoding** trả lời sai câu "giá trị này **hay đổi** thì để đâu?": nhúng thẳng vào code, không đổi được trực tiếp.
- **Constant** trả lời đúng câu "giá trị này **ít đổi** thì để đâu?": đặt một chỗ, có tên, dùng lại.

| | **Hardcoding** | **Constant** | **Data-driven** |
|---|---|---|---|
| Ý chính | Nhúng giá trị vào code | Giá trị ít đổi có tên, đặt một chỗ | Dữ liệu từ nguồn chung bên ngoài |
| Ưu | Viết nhanh | Giảm số chỗ phải bảo trì | Dễ bảo trì dữ liệu hay đổi |
| Nhược | Dữ liệu hay đổi thì tốn công bảo trì | Không hợp dữ liệu hay đổi | Có thể cần quản lý test data |
| Syllabus khuyên | Tránh | Dùng cho giá trị ít đổi | Cách tránh hardcoding |

**Ví dụ để phân biệt:**
- `page.fill("#email", "an.nguyen@example.com")` lặp ở 30 test → **hardcoding**.
- `MAX_UPLOAD_MB = 10` trong `config/constants.py` → **constant**.
- Danh sách 200 tài khoản test trong `accounts.csv` → **data-driven**.

**Mẹo nhận ra trong đề thi:**
- "loginButton", "resetPasswordButton" → ví dụ syllabus cho **naming convention**.
- **Bẫy:** "hardcoding không bao giờ có lợi" sai; syllabus thừa nhận nó giảm thời gian phát triển, chỉ là không khuyến khích.
- **Bẫy:** maintainability còn phụ thuộc **branching strategy** trong version control, không chỉ code.

Nguồn: Syllabus CTAL-TAE v2.0, mục 4.3.1.

## Ví dụ thực tế

Test fixture dùng cho precondition, postcondition và giúp test repeatable, atomic; các logging level Info, Debug, Warn (mục 4.2.1).

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** đoạn code dưới đây dùng fixture của pytest và module `logging` của Python để minh họa; syllabus không nêu tool.

```python
import logging, pytest
log = logging.getLogger("tas")

@pytest.fixture
def customer(api):                       # precondition qua API, test độc lập (atomic)
    user = api.create_user(role="customer")
    log.info("created user %s", user.id)
    yield user
    api.delete_user(user.id)             # postcondition: dọn dữ liệu, test lặp lại được
    log.debug("deleted user %s", user.id)

def test_profile_update(page, customer):
    ...
    if page.get_by_text("Session expiring").is_visible():
        log.warning("session banner shown")   # bất thường nhưng không phá luồng
```

## Câu luyện

**Câu 1** · K3 · TAE-4.1.1

A TAE plans a three-week pilot for a new web automation tool. Which plan BEST follows the syllabus guidelines?<br>
*Một TAE lập kế hoạch pilot ba tuần cho một tool tự động hóa web mới. Kế hoạch nào theo hướng dẫn của syllabus TỐT NHẤT?*

a) Automate every existing manual test first, then integrate the solution into CI/CD after the pilot<br>
*a) Tự động hóa mọi test thủ công hiện có trước, rồi tích hợp solution vào CI/CD sau pilot*

b) Select a set of test cases, build prototypes, check progress periodically and try CI/CD integration during the pilot<br>
*b) Chọn một tập test case, làm prototype, kiểm tiến độ định kỳ và thử tích hợp CI/CD ngay trong pilot*

c) Let the TAEs decide at the end of the pilot, based on the technical results<br>
*c) Để TAE quyết định cuối pilot, dựa trên kết quả kỹ thuật*

d) Extend the pilot without fixed timelines until every non-technical aspect such as licensing and team structure is resolved<br>
*d) Kéo dài pilot không cố định timeline cho tới khi giải quyết hết mọi khía cạnh phi kỹ thuật như license và cấu trúc đội*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · TAE-4.1.1

b) is correct: selected test cases, prototypes, periodic progress checks and early CI/CD integration are all syllabus guidelines.<br>
*b) đúng: chọn test case, prototype, kiểm tiến độ định kỳ và tích hợp CI/CD sớm đều là hướng dẫn của syllabus.*

a) delays CI/CD integration, which should be tried during the pilot; c) TAEs and test managers evaluate the pilot, including non-technical aspects; d) timelines are important for pilot success.<br>
*a) trì hoãn tích hợp CI/CD, việc nên thử trong pilot; c) TAE và test manager cùng đánh giá pilot, kể cả khía cạnh phi kỹ thuật; d) timeline quan trọng cho thành công của pilot.*

Nguồn: CTAL-TAE v2.0, mục 4.1.1
</details>

**Câu 2** · K4 · TAE-4.2.1

During a pilot with real Android devices, the following happens:<br>
*Trong một pilot với thiết bị Android thật, xảy ra các việc sau:*

- Overnight runs stop after two hours on some devices.<br>
  *Các lần chạy qua đêm dừng sau hai giờ trên một số thiết bị.*
- On Monday, all tests fail because the devices installed a new OS version over the weekend.<br>
  *Thứ hai, mọi test fail vì thiết bị đã cài phiên bản hệ điều hành mới vào cuối tuần.*
- Test logs only show "FAILED" without details.<br>
  *Test log chỉ ghi "FAILED", không có chi tiết.*

Which mitigation plan addresses ALL three observations?<br>
*Kế hoạch giảm thiểu nào giải quyết được CẢ BA quan sát?*

a) Open additional firewall ports, add more RAM to the CI agent and rerun the failed tests<br>
*a) Mở thêm cổng firewall, thêm RAM cho CI agent và chạy lại các test fail*

b) Keep devices on adequate power, apply a device configuration plan for OS versions, and log at Info and Debug levels<br>
*b) Giữ thiết bị có đủ nguồn điện, áp dụng kế hoạch cấu hình thiết bị cho phiên bản OS, và ghi log ở level Info và Debug*

c) Package the testware in a shared repository, keep the devices on the latest OS version and log at the Fatal level to reduce noise<br>
*c) Đóng gói testware vào repository dùng chung, giữ thiết bị ở phiên bản OS mới nhất và ghi log ở level Fatal để giảm nhiễu*

d) Replace the real devices with emulators and remove logging from the test scripts<br>
*d) Thay thiết bị thật bằng emulator và bỏ logging khỏi test script*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K4 · TAE-4.2.1

b) is correct: battery/power covers the stopping devices, a device configuration plan covers the unplanned OS update, and Info/Debug logging gives details for investigation.<br>
*b) đúng: nguồn điện giải quyết thiết bị dừng, kế hoạch cấu hình thiết bị giải quyết việc tự cập nhật OS, log Info/Debug cho chi tiết để điều tra.*

a) does not address power, updates or logging detail; c) logging only Fatal removes the details needed; d) removing logging makes analysis worse and is not a syllabus mitigation.<br>
*a) không giải quyết nguồn, cập nhật hay chi tiết log; c) chỉ log Fatal làm mất chi tiết cần thiết; d) bỏ logging làm phân tích khó hơn và không phải cách giảm thiểu của syllabus.*

Nguồn: CTAL-TAE v2.0, mục 4.2.1
</details>

**Câu 3** · K2 · TAE-4.2.1

A test step finds that a cookie banner appeared unexpectedly, but the test continues normally. Which logging level fits this event?<br>
*Một test step thấy banner cookie xuất hiện bất ngờ, nhưng test vẫn chạy bình thường. Level log nào hợp với sự kiện này?*

a) Error<br>
*a) Error*

b) Fatal<br>
*b) Fatal*

c) Trace<br>
*c) Trace*

d) Warn<br>
*d) Warn*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · TAE-4.2.1

d) is correct: Warn is used when an unexpected condition occurs that does not break the flow of the test case.<br>
*d) đúng: Warn dùng khi có điều kiện bất thường nhưng không phá luồng test case.*

a) fails the test case; b) may abort the test execution; c) is more detailed than Debug, for investigation.<br>
*a) làm fail test case; b) có thể dừng test execution; c) chi tiết hơn Debug, dùng khi điều tra.*

Nguồn: CTAL-TAE v2.0, mục 4.2.1
</details>

**Câu 4** · K2 · TAE-4.3.1

Which practice does the syllabus recommend to avoid hardcoding test data that changes frequently?<br>
*Syllabus khuyến nghị thực hành nào để tránh hardcode test data hay thay đổi?*

a) Copy the values into every test script that needs them<br>
*a) Chép giá trị vào mọi test script cần dùng*

b) Use data-driven testing with a common data source<br>
*b) Dùng data-driven testing với một nguồn dữ liệu chung*

c) Store the values as comments in the test code<br>
*c) Lưu giá trị dưới dạng comment trong code test*

d) Add more input parameters to every method<br>
*d) Thêm nhiều tham số đầu vào cho mọi hàm*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · TAE-4.3.1

b) is correct: data-driven testing provides test data from a common source that is easier to maintain.<br>
*b) đúng: data-driven testing lấy test data từ nguồn chung, dễ bảo trì hơn.*

a) multiplies maintenance; c) does not remove hardcoding; d) contradicts the clean code point "avoid too many input parameters".<br>
*a) nhân công bảo trì; c) không bỏ được hardcoding; d) trái với clean code "tránh quá nhiều tham số".*

Nguồn: CTAL-TAE v2.0, mục 4.3.1
</details>

**Câu 5** · K2 · TAE-4.3.1

Which TWO factors does the syllabus list as supporting the maintainability of test automation code?<br>
*HAI yếu tố nào được syllabus nêu là hỗ trợ maintainability của code test automation?*

a) An agreed branching strategy in version control<br>
*a) Một branching strategy thống nhất trong version control*

b) Long methods that cover a complete user journey<br>
*b) Hàm dài bao trọn một user journey*

c) Static analyzers and code formatters<br>
*c) Static analyzer và code formatter*

d) Each TAE using a personal naming convention<br>
*d) Mỗi TAE dùng quy ước đặt tên riêng*

e) Removing logging to keep scripts short<br>
*e) Bỏ logging để script ngắn gọn*

Select TWO options.<br>
*Chọn HAI đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a, c** · K2 · TAE-4.3.1

a) is correct: using different branches for features, releases and defect fixes helps understanding.<br>
*a) đúng: dùng nhánh riêng cho feature, release, defect fix giúp dễ hiểu nội dung nhánh.*

c) is correct: static analyzers improve code quality and formatters improve readability.<br>
*c) đúng: static analyzer nâng chất lượng code, formatter giúp dễ đọc.*

b), d), e) contradict the clean code points (avoid long methods, common naming convention, use logging).<br>
*b), d), e) trái với clean code (tránh hàm dài, quy ước đặt tên chung, dùng logging).*

Nguồn: CTAL-TAE v2.0, mục 4.3.1
</details>

**Câu 6** · K2 · TAE-4.2.1

According to the syllabus, what is the most important part of the TAS from the test structuring point of view?<br>
*Theo syllabus, xét về test structuring, phần quan trọng nhất của TAS là gì?*

a) The dashboard used by management<br>
*a) Dashboard cho quản lý*

b) The defect management tool<br>
*b) Tool quản lý defect*

c) The test harness and its test fixtures<br>
*c) Test harness và các test fixture của nó*

d) The capture/playback recorder of the tool<br>
*d) Bộ ghi capture/playback của tool*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · TAE-4.2.1

c) is correct: the test harness and the test fixtures in it must be available for tests to run, and they make tests repeatable and atomic.<br>
*c) đúng: test harness và test fixture trong đó phải có để test chạy được, và giúp test lặp lại được, độc lập (atomic).*

a), b), d) are not described as the core of test structuring.<br>
*a), b), d) không được mô tả là cốt lõi của test structuring.*

Nguồn: CTAL-TAE v2.0, mục 4.2.1
</details>

## Bẫy của chương này

- Tích hợp CI/CD **trong** pilot, không phải sau.
- Một trong những risk kỹ thuật phổ biến nhất: **update tự động** của harness, agent và đổi version thiết bị (mục 4.2.1).
- Warn / Error / Fatal khác nhau ở việc test còn chạy, fail, hay dừng.
- Hardcoding giảm thời gian viết; syllabus vẫn khuyên tránh với dữ liệu hay đổi.

## Nguồn

- Syllabus CTAL-TAE v2.0 (2024-05-03), mục 4.1.1, 4.2.1, 4.3.1
- Exam Structures & Rules Tables v1.21, bảng CTAL-TAE v2.0: chương 4 có 4 câu, 7 điểm
