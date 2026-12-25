# Ngày 7: white-box, experience-based, collaboration (ATDD) và ôn tổng chương 4

Giáo án buổi 7: học phần còn lại của chương 4 (statement / branch coverage, ba kỹ thuật dựa trên kinh nghiệm, user story, acceptance criteria, ATDD), rồi ôn tổng cả chương trước khi làm đề tự soạn đầu tiên.

- **Chứng chỉ**: CTFL v4.0.1
- **Chương**: 4
- **LO**: FL-4.3.1 → FL-4.5.3 (8 K2, 1 K3); ôn tổng FL-4.1.1 → FL-4.5.3
- **Loại**: lý thuyết
- **Thời gian**: ≈ 120 phút
- **Số câu trong đề liên quan**: 6 / 40 cho các LO mới của ngày (5 K2 + 1 K3, câu 24–29 ở đề mẫu A–D); cả chương 4 là 11 câu (6 K2 + 5 K3)
- **Chuẩn bị**: [lý thuyết chương 4](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md), [công thức statement / branch](../on-tap-nhanh/cong-thuc.md#5-statement-coverage-và-branch-coverage), [statement và branch hay nhầm](../kinh-nghiem/loi-hay-sai.md#12-statement-coverage-và-branch-coverage), điểm phải nhớ của [ngày 5](ngay-05-ep-va-bva.md#điểm-phải-nhớ) và [ngày 6](ngay-06-decision-table-va-state-transition.md#điểm-phải-nhớ)

## Mục tiêu buổi học

Học xong bạn làm được:

- Tính statement coverage và branch coverage trên pseudocode hoặc control flow graph, giải thích vì sao branch coverage bao hàm statement coverage (FL-4.3.1, FL-4.3.2, K2).
- Giải thích điểm mạnh, điểm yếu của white-box testing và cách nó bổ sung cho black-box (FL-4.3.3, K2).
- Phân biệt error guessing (fault attack), exploratory testing (session-based) và checklist-based testing qua tình huống (FL-4.4.1 → FL-4.4.3, K2).
- Giải thích 3 C, INVEST, cách viết user story cộng tác, và phân loại acceptance criteria scenario-oriented / rule-oriented (FL-4.5.1, FL-4.5.2, K2).
- Dùng ATDD để tạo test case từ acceptance criteria, đúng thứ tự và đúng phạm vi story (FL-4.5.3, K3).

## Lộ trình buổi học

| Bước | Việc làm | Thời gian | Link |
|---|---|---|---|
| 1 | Đọc lại sổ tay lỗi sai, nhất là câu sai của ngày 5 và 6 | 10 phút | [sổ tay lỗi sai](../so-tay-loi-sai.md) |
| 2 | White-box: statement testing, branch testing, giá trị của white-box | 20 phút | [FL-4.3.1](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#fl-431-k2-explain-statement-testing--giải-thích-kiểm-thử-câu-lệnh) · [FL-4.3.2](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#fl-432-k2-explain-branch-testing--giải-thích-kiểm-thử-nhánh) · [FL-4.3.3](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#fl-433-k2-explain-the-value-of-white-box-testing--giải-thích-giá-trị-của-white-box-testing) |
| 3 | Experience-based: error guessing, exploratory, checklist-based | 15 phút | [FL-4.4.1](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#fl-441-k2-explain-error-guessing--giải-thích-đoán-lỗi) · [FL-4.4.2](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#fl-442-k2-explain-exploratory-testing--giải-thích-kiểm-thử-khám-phá) · [FL-4.4.3](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#fl-443-k2-explain-checklist-based-testing--giải-thích-kiểm-thử-theo-checklist) |
| 4 | Collaboration: user story, acceptance criteria, ATDD | 25 phút | [FL-4.5.1](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#fl-451-k2-explain-how-to-write-user-stories-in-collaboration--giải-thích-cách-viết-user-story-cộng-tác) · [FL-4.5.2](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#fl-452-k2-classify-the-different-options-for-writing-acceptance-criteria--phân-loại-cách-viết-acceptance-criteria) · [FL-4.5.3](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#fl-453-k3-use-acceptance-test-driven-development-atdd-to-derive-test-cases--áp-dụng-atdd-để-tạo-test-case) |
| 5 | Che lời giải, tự làm lại hai bài mẫu rồi so | 15 phút | [Làm mẫu](#làm-mẫu) |
| 6 | Ôn tổng chương 4: đọc lại điểm phải nhớ ngày 5, 6 và bảng tổng hợp coverage | 10 phút | [bảng tổng hợp coverage](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#bảng-tổng-hợp-coverage) |
| 7 | Kiểm tra cuối buổi: 10 câu, bấm giờ 20 phút, chấm, đọc giải thích | 20 phút | [Kiểm tra cuối buổi](#kiểm-tra-cuối-buổi) |
| 8 | Cập nhật tiến độ, sổ tay lỗi sai, checklist LO | 5 phút | [Tự đánh giá](#tự-đánh-giá) |

- Còn thời gian: làm câu luyện 15–33 trong file lý thuyết chương 4; ưu tiên câu 27–28 (FL-4.5.1), vì bài kiểm tra cuối buổi không có câu riêng cho LO này.

## Điểm phải nhớ

| Ý | Nội dung | LO |
|---|---|---|
| Statement coverage | Coverage item là **executable statement**; coverage = câu lệnh đã chạy / tổng câu lệnh thực thi được | FL-4.3.1 |
| 100 % statement | Mọi câu lệnh, kể cả câu chứa defect, đã chạy; nhưng chưa chắc gây failure (defect phụ thuộc dữ liệu, vd chia cho 0) và chưa chắc phủ mọi branch | FL-4.3.1 |
| Branch | Chuyển điều khiển giữa hai node của control flow graph: **unconditional** (chạy thẳng) hoặc **conditional** (kết quả quyết định) | FL-4.3.2 |
| Branch coverage | Branch đã chạy / **tổng số branch** (cả hai loại) | FL-4.3.2 |
| Subsume | 100 % branch ⇒ 100 % statement, không có chiều ngược lại; 100 % branch không ⇒ mọi path | FL-4.3.2 |
| Điểm mạnh white-box | Xét toàn bộ phần cài đặt, nên tìm được defect khi đặc tả mơ hồ, lỗi thời, thiếu | FL-4.3.3 |
| Điểm yếu white-box | Requirement không được cài thì có thể không phát hiện (defect of omission) | FL-4.3.3 |
| White-box tĩnh | Dùng được trong static testing: dry run, review code chưa chạy được, pseudocode | FL-4.3.3 |
| Đo coverage | Chỉ làm black-box thì không đo được code coverage thực tế; white-box cho số đo khách quan để thêm test | FL-4.3.3 |
| Error guessing | Dựa trên: ứng dụng đã chạy thế nào, loại error dev hay mắc, failure ở ứng dụng tương tự; nhóm lỗi: input, output, logic, computation, interfaces, data | FL-4.4.1 |
| Fault attack | Lập / lấy danh sách error, defect, failure có thể có, rồi thiết kế test để lộ chúng | FL-4.4.1 |
| Exploratory | Thiết kế, chạy, đánh giá **cùng lúc** khi đang học về đối tượng test; dùng được kỹ thuật khác bên trong (vd EP) | FL-4.4.2 |
| Session-based | Time box · test charter chứa test objective · debriefing · test session sheet | FL-4.4.2 |
| Khi nào exploratory | Đặc tả ít hoặc kém, áp lực thời gian lớn, bổ sung cho kỹ thuật chính thức; hiệu quả hơn khi tester có kinh nghiệm, nghiệp vụ, kỹ năng phân tích, tò mò, sáng tạo | FL-4.4.2 |
| Checklist | Chứa **test condition**, thường dạng câu hỏi, kiểm được riêng rẽ và trực tiếp; không chứa mục tự động được, mục hợp làm entry / exit criteria, mục quá chung | FL-4.4.3 |
| Checklist mức cao | Không có test case chi tiết thì checklist cho hướng dẫn và mức nhất quán; checklist mức cao: coverage có thể cao hơn, khả năng lặp lại thấp hơn | FL-4.4.3 |
| Collaboration-based | Tập trung cả vào **tránh defect** (defect avoidance) nhờ cộng tác, giao tiếp | FL-4.5 |
| User story | 3 C: Card (phương tiện ghi) · Conversation (cách phần mềm được dùng) · Confirmation (acceptance criteria); story tốt theo INVEST; viết chung từ ba góc nhìn business, development, testing | FL-4.5.1 |
| Acceptance criteria | Scenario-oriented (Given/When/Then) · rule-oriented (danh sách gạch đầu dòng, bảng input-output); dạng riêng được nếu rõ ràng, không mơ hồ | FL-4.5.2 |
| Mục đích của AC | Xác định phạm vi story · đạt đồng thuận · mô tả kịch bản positive và negative · cơ sở cho acceptance testing · lập kế hoạch, ước lượng chính xác | FL-4.5.2 |
| ATDD | Test-first: specification workshop → test case (trước khi cài) → positive → negative → non-functional; phủ mọi đặc điểm của story, không vượt ra ngoài story, không có hai test cùng một đặc điểm | FL-4.5.3 |

Nhận diện kỹ thuật qua từ khóa của đề (diễn giải, gom từ mục 4.3–4.4):

| Đề mô tả | Kỹ thuật |
|---|---|
| Danh sách lỗi / failure có thể có, thiết kế test để gây ra chúng | Error guessing, dạng fault attack |
| Charter, time box, debriefing, thiết kế và chạy cùng lúc | Exploratory testing (session-based) |
| Danh sách câu hỏi kiểm tra, heuristic usability | Checklist-based testing |
| Mọi kết quả của mọi quyết định trong code | Branch testing |
| Mọi câu lệnh thực thi được | Statement testing |

## Giải thích chi tiết

Mỗi chủ đề dưới đây là một khái niệm hoặc một cặp khái niệm hay ra đề của buổi hôm nay, đọc sau bảng "Điểm phải nhớ" và trước phần làm mẫu.

### Statement coverage và branch coverage khác nhau thế nào (FL-4.3.1, FL-4.3.2)

Theo syllabus CTFL v4.0.1 mục 4.3.1 và 4.3.2, hai tiêu chí khác nhau ở coverage item:
- **Statement coverage** nói về **câu lệnh thực thi được** (executable statement).
- **Branch coverage** nói về **branch**: một lần chuyển điều khiển giữa hai node của control flow graph.

| | **Statement coverage** | **Branch coverage** |
|---|---|---|
| Ý chính | Câu lệnh đã chạy / tổng câu lệnh thực thi được | Branch đã chạy / tổng branch |
| Vấn đề nằm ở (mẫu số) | Chỉ câu lệnh thực thi được | Mọi branch: **unconditional** (code chạy thẳng) và **conditional** (kết quả của quyết định) |
| Cách xử lý / dùng khi nào theo syllabus | 100 % bảo đảm mọi câu lệnh, kể cả câu chứa defect, đã chạy ít nhất một lần | 100 % bảo đảm mọi branch đã chạy; conditional branch gồm True / False của `if`, kết quả của `switch/case`, quyết định thoát hay tiếp tục vòng lặp |
| Ngoại lệ / lưu ý syllabus nêu | Không bắt hết defect phụ thuộc dữ liệu (vd chia cho 0 chỉ lỗi khi mẫu bằng 0); không bảo đảm phủ mọi branch | Không bắt defect cần một **path** cụ thể; branch coverage **subsumes** statement coverage, không có chiều ngược lại |
| Nguồn gốc / ví dụ syllabus dẫn | Ví dụ chia cho 0 | Ví dụ `if...then`, `switch/case`, vòng lặp |

**Ví dụ để phân biệt (từng bước, pseudocode tự đặt):**

```text
1   read age, member
2   if age >= 18 then
3       price = 100
4   else
5       price = 50
6   end if
7   if member then
8       price = price - 10
9   end if
10  print price
```

- Câu lệnh thực thi được: 1, 2, 3, 5, 7, 8, 10 = 7 (dòng `else`, `end if` không tính, diễn giải).
- Lấy mỗi câu lệnh thực thi được làm một node (diễn giải), control flow graph có 8 branch: 1→2, 2→3, 2→5, 3→7, 5→7, 7→8, 7→10, 8→10.
- Test A (age 20, member đúng) đi 1→2→3→7→8→10: **statement** 6/7 ≈ 86 %, **branch** 5/8 = 62,5 %.
- Thêm test B (age 10, member sai) đi 1→2→5→7→10: cả hai tiêu chí đạt 100 %.
- Nếu thay test B bằng test C (age 10, member đúng): **statement** vẫn 7/7 = 100 %, nhưng branch 7→10 chưa chạy nên **branch** chỉ 7/8; đúng chiều "statement 100 % không kéo theo branch 100 %".

**Mẹo nhận ra trong đề thi:**
- Đề nói "executable statements", "every statement" → **statement**.
- Đề nói "decision outcomes", "true and false", "transfer of control", "edges of the control flow graph" → **branch**.
- **Bẫy:** đề mẫu B câu 25 hỏi công thức branch coverage; tử số và mẫu số đều là **mọi** branch, không phải chỉ conditional branch hay chỉ decision outcome.
- **Bẫy:** đề mẫu C câu 24 hỏi số coverage item của branch testing trên control flow graph; đếm mọi cạnh, cả cạnh không đi ra từ quyết định.
- **Bẫy:** đề mẫu B câu 24 cho hai test 40 % và 65 % statement coverage; tổng vượt 100 % nên chắc chắn có câu lệnh cả hai cùng chạy, không cộng % được.
- **Bẫy:** đề mẫu A câu 24 và D câu 24: 100 % statement chỉ bảo đảm câu chứa defect đã chạy; không bảo đảm mọi path, mọi tổ hợp input, mọi failure, hay 100 % branch.

Nguồn: Syllabus CTFL v4.0.1, mục 4.3.1, 4.3.2; đề mẫu A câu 24, B câu 24, B câu 25, C câu 24, D câu 24.

### Giá trị của white-box testing hiểu thế nào (FL-4.3.3)

Theo syllabus CTFL v4.0.1 mục 4.3.3, giá trị của white-box gồm một điểm mạnh chung, một điểm yếu tương ứng và hai cách dùng thêm.

| Khía cạnh | Giải thích |
|---|---|
| Điểm mạnh chung | Xét **toàn bộ** phần cài đặt, nên tìm được defect kể cả khi đặc tả mơ hồ, lỗi thời hoặc thiếu |
| Điểm yếu tương ứng | Phần mềm **không cài** một requirement thì white-box có thể không phát hiện defect of omission (Watson 1996) |
| Dùng trong static testing | Dry run code; review code chưa chạy được, pseudocode, logic mức cao mô hình hóa được bằng control flow graph |
| Đo coverage | Chỉ làm black-box thì không đo được code coverage thực tế; white-box cho số đo **khách quan** và thông tin để thêm test, tăng độ tin cậy vào code |
| Kỹ thuật white-box khác | Kỹ thuật chặt hơn cho môi trường safety-critical, kỹ thuật ở test level cao (vd API testing), coverage không gắn với code (vd neuron coverage); nằm ngoài phạm vi syllabus (4.3) |

**Ví dụ từng bước (tình huống tự đặt):**
- Nhóm chạy bộ test black-box (EP, BVA) cho module tính lương, tool đo được 70 % branch coverage → white-box cho **số đo khách quan** về bộ test black-box.
- Xem branch chưa chạy, thấy nhánh xử lý "nhân viên bán thời gian" mà đặc tả cũ không nhắc tới → white-box tìm được chỗ cần test dù **đặc tả lỗi thời**.
- Đặc tả mới yêu cầu "phụ cấp ca đêm" nhưng dev quên cài: không có code thì không có branch nào báo thiếu → **defect of omission**, white-box bỏ sót; test black-box từ đặc tả mới bắt được.

**Mẹo nhận ra trong đề thi:**
- Đề nói "specification vague, outdated, incomplete" → **điểm mạnh** white-box.
- Đề nói "requirement not implemented", "missing functionality" → **điểm yếu** white-box.
- Đề nói "objective measurement", "code coverage achieved by black-box tests" → giá trị **đo coverage**.
- **Bẫy:** đề mẫu A câu 25 hỏi câu KHÔNG đúng; "giúp tìm chỗ thiếu khi cài requirement" là điểm yếu bị đảo thành điểm mạnh.
- **Bẫy:** đề mẫu C câu 25: white-box hỗ trợ black-box bằng cách đo code coverage mà chính bộ test black-box đạt được; "branch coverage subsumes mọi kỹ thuật black-box" là sai.
- **Bẫy:** đề mẫu D câu 25 hỏi vì sao white-box vẫn tìm được defect khi đặc tả kém; lý do là test dựa trên cấu trúc test object; "dùng được cả static lẫn dynamic" đúng nhưng không trả lời câu hỏi.

Nguồn: Syllabus CTFL v4.0.1, mục 4.3, 4.3.3; đề mẫu A câu 25, C câu 25, D câu 25.

### Error guessing, exploratory testing và checklist-based testing khác nhau thế nào (FL-4.4.1, FL-4.4.2, FL-4.4.3)

Theo syllabus CTFL v4.0.1 mục 4.4, ba kỹ thuật experience-based bắt đầu từ ba thứ khác nhau:
- **Error guessing** nói về việc **đoán trước** error, defect, failure dựa trên kiến thức của tester.
- **Exploratory testing** nói về việc **thiết kế, chạy, đánh giá test cùng lúc** trong khi học về test object.
- **Checklist-based testing** nói về việc thiết kế, cài, chạy test để phủ **test condition trong checklist**.

| | **Error guessing** | **Exploratory testing** | **Checklist-based testing** |
|---|---|---|---|
| Ý chính | Đoán trước error, defect, failure có thể xảy ra | Vừa học test object vừa thiết kế, chạy, đánh giá test | Phủ các test condition có trong checklist |
| Vấn đề nằm ở (đầu vào) | Ứng dụng đã chạy thế nào; loại error dev hay mắc và defect sinh ra; failure ở ứng dụng tương tự | Những gì học được khi đang test; test charter chứa test objective (nếu session-based) | Checklist dựng từ kinh nghiệm, hiểu biết điều quan trọng với user, hiểu biết vì sao và thế nào phần mềm hỏng |
| Cách xử lý / dùng khi nào theo syllabus | **Fault attack**: lập hoặc lấy danh sách error, defect, failure có thể có, rồi thiết kế test để lộ chúng | Đặc tả ít hoặc kém, áp lực thời gian lớn, bổ sung cho kỹ thuật chính thức; hiệu quả hơn khi tester có kinh nghiệm, kiến thức nghiệp vụ, kỹ năng phân tích, tò mò, sáng tạo | Không có test case chi tiết: checklist cho hướng dẫn và một mức nhất quán; dùng cho cả functional lẫn non-functional |
| Ngoại lệ / lưu ý syllabus nêu | Nhóm lỗi: input, output, logic, computation, interfaces, data | Session-based: time box, charter, debriefing, test session sheet; test objective coi như high-level test condition; dùng được kỹ thuật khác bên trong (vd EP) | Mục thường là câu hỏi, kiểm được riêng rẽ và trực tiếp; không chứa mục kiểm tự động được, mục hợp làm entry / exit criteria, mục quá chung; cập nhật theo phân tích defect nhưng tránh quá dài; checklist mức cao: coverage có thể cao hơn, khả năng lặp lại thấp hơn |
| Nguồn gốc / ví dụ syllabus dẫn | Whittaker 2002, 2003; Andrews 2006 | Kaner 1999, Whittaker 2009, Hendrickson 2013 | Brykczynski 1999; 10 heuristic usability (Nielsen 1994); Gawande 2009 |

**Ví dụ để phân biệt (app đặt vé xem phim, tự đặt):**
- Tester lập danh sách "ghế vừa bị người khác giữ, mất mạng lúc thanh toán, ngày 29/02 năm không nhuận" vì từng gặp ở app tương tự, rồi viết test tấn công từng mục → đó là **error guessing** (fault attack).
- Tester nhận charter "khám phá luồng đổi suất chiếu trong 60 phút, tập trung vào hoàn tiền", vừa thử vừa ghi session sheet, cuối buổi debriefing → đó là **exploratory testing** (session-based).
- Tester đi qua các câu hỏi "Thông báo lỗi có nói cách khắc phục không?", "Mọi bước có nút quay lại không?" → đó là **checklist-based testing**.
- Cách nhớ (diễn giải): error guessing bắt đầu từ **danh sách lỗi**; checklist bắt đầu từ **danh sách test condition**; exploratory bắt đầu từ **mục tiêu khám phá** và học dần.

**Mẹo nhận ra trong đề thi:**
- Đề nói "list of possible defects / failures", "fault attack", "errors developers tend to make" → **error guessing**.
- Đề nói "charter", "time box", "debriefing", "simultaneously designed and executed" → **exploratory testing**.
- Đề nói "checklist items", "questions", "heuristics", "consistency without detailed test cases" → **checklist-based testing**.
- **Bẫy:** đề mẫu C câu 26 cho danh sách "input đúng bị từ chối, output sai định dạng, chia cho 0"; trông như checklist nhưng là danh sách failure để tấn công, nên là fault attack.
- **Bẫy:** đề mẫu D câu 26 hỏi điều tester KHÔNG đoán khi error guessing; hiểu sai công thức (error), viết sai biểu thức (defect), kết quả kém chính xác (failure) đều đoán được; "dev bỏ buổi seminar" là root cause tiềm năng.
- **Bẫy:** đề mẫu B câu 27: mục checklist tốt là câu kiểm được trực tiếp (thông báo lỗi dễ hiểu); "statement coverage vượt 85 %" là exit criterion, "chương trình chạy đúng mọi requirement" quá chung.
- **Bẫy:** đề mẫu C câu 27: checklist mức cao tăng coverage vì hai tester làm cùng mục theo cách hơi khác nhau, không phải vì tự động hóa.
- **Bẫy:** đề mẫu B câu 26 (chọn hai) và A câu 27: lý do dùng exploratory là thiếu thời gian, đặc tả chưa đủ, tester giỏi nghiệp vụ và phân tích; đề mẫu D câu 27 nhắc exploratory vẫn dùng được kỹ thuật black-box.

Nguồn: Syllabus CTFL v4.0.1, mục 4.4.1, 4.4.2, 4.4.3; đề mẫu A câu 27, B câu 26, B câu 27, C câu 26, C câu 27, D câu 26, D câu 27.

### User story: 3 C và INVEST hiểu thế nào (FL-4.5.1)

Theo syllabus CTFL v4.0.1 mục 4.5 và 4.5.1, user story viết cộng tác là một collaboration-based test approach, tập trung cả vào **tránh defect** chứ không chỉ phát hiện defect.

| Khía cạnh | Giải thích |
|---|---|
| User story là gì | Một tính năng có giá trị với user hoặc người mua hệ thống |
| Card | Phương tiện mô tả story (thẻ giấy, mục trên bảng điện tử) |
| Conversation | Giải thích phần mềm sẽ được dùng thế nào; ghi lại hoặc nói miệng; acceptance criteria thường là kết quả của Conversation (4.5.2) |
| Confirmation | Acceptance criteria |
| Mẫu phổ biến | "As a [role], I want [goal], so that I can [business value]", theo sau là acceptance criteria |
| Cách viết cộng tác | Brainstorming, mind mapping; ba góc nhìn business, development, testing để có tầm nhìn chung về thứ cần giao |
| INVEST | Independent, Negotiable, Valuable, Estimable, Small, Testable |
| Stakeholder không biết test story | Story chưa đủ rõ, hoặc không phản ánh điều có giá trị với họ, hoặc họ chỉ cần được giúp để test (Wake 2003) |

**Ví dụ từng bước (tự đặt):**
- Card: "Là khách quen, tôi muốn lưu thẻ thanh toán để lần sau không phải nhập lại."
- Conversation: PO, dev, tester bàn lưu tối đa mấy thẻ, thẻ hết hạn xử lý ra sao; tester hỏi kiểm "không phải nhập lại" bằng cách nào.
- Confirmation: acceptance criteria "lưu tối đa 3 thẻ; thẻ hết hạn bị ẩn; xóa thẻ cần nhập lại mật khẩu".
- Soát INVEST: story nhỏ, ước lượng được, test được nhờ acceptance criteria rõ.

**Mẹo nhận ra trong đề thi:**
- Đề nói "card", "conversation", "confirmation" → **3 C**.
- Đề nói "shared vision", "collective understanding", "how the software will be used" → **Conversation**.
- **Bẫy:** đề mẫu D câu 28 hỏi practice giúp cả team hiểu chung thứ cần giao; đáp án là Conversation; planning poker (ước lượng), review (tìm mâu thuẫn), iteration planning (ưu tiên story) là nhiễu.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** Bẫy: chữ T trong INVEST là Testable, chữ S là Small; đề có thể thay bằng từ gần nghĩa.

Nguồn: Syllabus CTFL v4.0.1, mục 4.5, 4.5.1; đề mẫu D câu 28.

### Scenario-oriented và rule-oriented acceptance criteria khác nhau thế nào (FL-4.5.2)

Theo syllabus CTFL v4.0.1 mục 4.5.2, đây là hai dạng viết acceptance criteria phổ biến nhất:
- **Scenario-oriented** nói về acceptance criteria viết thành **kịch bản** có trình tự.
- **Rule-oriented** nói về acceptance criteria viết thành **danh sách quy tắc** để kiểm.

| | **Scenario-oriented** | **Rule-oriented** |
|---|---|---|
| Ý chính | Mô tả một kịch bản: bối cảnh, hành động, kết quả | Liệt kê quy tắc cần thỏa, không theo trình tự |
| Vấn đề nằm ở (dạng trình bày) | Vd dạng Given/When/Then dùng trong BDD (2.1.3) | Vd danh sách gạch đầu dòng để verify, bảng ánh xạ input – output |
| Cách xử lý / dùng khi nào theo syllabus | syllabus không nêu tiêu chí chọn giữa hai dạng | syllabus không nêu tiêu chí chọn giữa hai dạng |
| Ngoại lệ / lưu ý syllabus nêu | Phần lớn acceptance criteria viết được bằng một trong hai dạng; team có thể dùng dạng riêng nếu rõ ràng, không mơ hồ | Như cột bên trái |
| Nguồn gốc / ví dụ syllabus dẫn | Given/When/Then | Bullet point verification list, tabulated input-output |

**Ví dụ để phân biệt:**
- "Given giỏ hàng có 2 sản phẩm, When khách nhập mã GIAM10, Then tổng tiền giảm 10 %" → đó là **scenario-oriented**.
- "Mã giảm giá: dùng một lần mỗi tài khoản; hết hạn sau 30 ngày; không áp cho hàng đang sale" → đó là **rule-oriented**.

**Mẹo nhận ra trong đề thi:**
- Có trình tự "Given… When… Then…", hoặc câu "khi người dùng làm X rồi Y thì hệ thống Z" → **scenario-oriented**.
- Có danh sách "must / should" rời nhau, hoặc bảng input → output → **rule-oriented**.
- **Bẫy:** đề mẫu B câu 28 dùng tên "product-oriented", "process-oriented"; hai tên này không có trong syllabus.
- **Bẫy:** đề mẫu C câu 28: kịch bản không bắt buộc có đủ ba từ Given/When/Then; câu mô tả khách thêm hàng rồi thanh toán và được yêu cầu đăng nhập vẫn là scenario-oriented.
- **Bẫy:** đề mẫu A câu 28: cách ghi acceptance criteria là dùng Given/When/Then mô tả ví dụ test condition; retrospective, trao đổi miệng, ghi risk vào test plan là nhiễu.

Nguồn: Syllabus CTFL v4.0.1, mục 4.5.2; đề mẫu A câu 28, B câu 28, C câu 28.

### TDD, ATDD và BDD khác nhau thế nào (FL-2.1.3, FL-4.5.3)

Theo syllabus CTFL v4.0.1 mục 2.1.3 và 4.5.3, cả ba đều là cách tiếp cận **test-first**, khác nhau ở mức và nguồn của test:
- **TDD** nói về việc dùng test case **dẫn dắt việc viết code**.
- **ATDD** nói về việc tạo test **từ acceptance criteria** của user story, như một phần của thiết kế hệ thống.
- **BDD** nói về việc mô tả **hành vi mong muốn** bằng test case viết bằng ngôn ngữ tự nhiên đơn giản.

| | **TDD** | **ATDD** | **BDD** |
|---|---|---|---|
| Ý chính | Test case dẫn dắt việc code (thay cho thiết kế chi tiết) | Test lấy từ acceptance criteria, viết trước khi phần ứng dụng được phát triển | Test case bằng ngôn ngữ tự nhiên mà stakeholder dễ hiểu |
| Vấn đề nằm ở (trình tự / dạng) | Viết test trước, viết code cho pass, rồi refactor cả test và code | Specification workshop → tạo test case → positive → negative → non-functional | Thường dạng Given/When/Then; test case nên được chuyển tự động thành test chạy được |
| Cách xử lý / dùng khi nào theo syllabus | Mục 2.1.3 | Mục 4.5.3: test do người có nhiều góc nhìn (khách hàng, dev, tester) tạo; chạy tay hoặc tự động | Mục 2.1.3 |
| Ngoại lệ / lưu ý syllabus nêu | Cả ba: áp dụng early testing, theo shift left, hỗ trợ mô hình lặp; test có thể giữ lại làm automated test | Test phủ mọi đặc điểm của story, không vượt ra ngoài story, không có hai test cùng mô tả một đặc điểm | Như cột TDD |
| Nguồn gốc / ví dụ syllabus dẫn | Beck 2003 | Gärtner 2011, Adzic 2009 | Chelimsky 2010 |

**Ví dụ để phân biệt (tự đặt):**
- Dev viết unit test "phí ship cho gói 0,5 kg là 15 nghìn" rồi mới viết hàm, sau đó refactor → đó là **TDD**.
- PO, dev, tester ngồi specification workshop cho story "đổi điểm thưởng", chốt acceptance criteria rồi viết test chấp nhận trước khi code → đó là **ATDD**.
- Nhóm viết "Given khách có 500 điểm, When đổi voucher 300 điểm, Then còn 200 điểm" và dùng tool biến thành test tự động → đó là **BDD**.
- Cách nhớ (diễn giải): TDD ở mức **code**, ATDD ở mức **acceptance criteria của story**, BDD ở mức **hành vi viết bằng lời stakeholder đọc được**.

**Mẹo nhận ra trong đề thi:**
- Đề nói "test, code, refactor", "directs the coding" → **TDD**.
- Đề nói "acceptance criteria", "specification workshop", "examples", "user story" → **ATDD**.
- Đề nói "Given/When/Then", "behavior", "natural language", "automatically translated into executable tests" → **BDD**.
- **Bẫy:** Given/When/Then có ở cả BDD (2.1.3) lẫn scenario-oriented acceptance criteria (4.5.2); đề hỏi "cách tiếp cận phát triển" thì là BDD, hỏi "dạng viết acceptance criteria" thì là scenario-oriented.
- **Bẫy:** đề mẫu A câu 29: test ATDD tốt nhất bám một acceptance criterion (lưu thay đổi sau khi sửa); content owner đăng nhập, lên lịch xuất bản, chuyển cho editor khác đều ngoài story hoặc trái acceptance criteria.
- **Bẫy:** đề mẫu C câu 29: test cho AC3 kiểm Special user vào được tầng 1–3; "Special user vào tầng 5" vượt ra ngoài story.
- **Bẫy:** đề mẫu D câu 29: test so nhiều trình duyệt, đổi tiền tệ, giá mặc định tự đổi đều không gắn với acceptance criteria nào; đáp án là test đặt khoảng giá và xem kết quả cập nhật.

Nguồn: Syllabus CTFL v4.0.1, mục 2.1.3, 4.5.3; đề mẫu A câu 29, C câu 29, D câu 29.

## Làm mẫu

Hai bài với số liệu tự đặt, khác ví dụ trong file lý thuyết.

### Bài 1: statement coverage và branch coverage (FL-4.3.1, FL-4.3.2)

Đoạn mã tính giảm giá cho khách hàng thân thiết:

```text
1  read points, isVip
2  discount = 0
3  if points >= 1000 then
4      discount = 10
5      if isVip then
6          discount = discount + 5
7      endif
8  endif
9  if discount = 0 then
10     print "No discount"
11 endif
12 print discount
```

Bước 1, đếm câu lệnh thực thi được: dòng 1, 2, 3, 4, 5, 6, 9, 10, 12 → **9** (diễn giải, giống cách đếm của file lý thuyết: `endif` chỉ là cú pháp đóng khối, không đếm).

Bước 2, vẽ control flow graph và đếm branch:

```mermaid
flowchart TD
    A{"A: dòng 1-3, points >= 1000 ?"}
    B{"B: dòng 4-5, isVip ?"}
    C["C: dòng 6, cộng 5"]
    D{"D: dòng 9, discount = 0 ?"}
    E["E: dòng 10, in No discount"]
    F(["F: dòng 12, in discount"])
    A -->|"b1: T"| B
    A -->|"b2: F"| D
    B -->|"b3: T"| C
    B -->|"b4: F"| D
    C -->|"b5"| D
    D -->|"b6: T"| E
    D -->|"b7: F"| F
    E -->|"b8"| F
```

- 8 branch: 6 conditional (b1, b2, b3, b4, b6, b7) và 2 unconditional (b5, b8).

Bước 3, test từng bước và tính cộng dồn:

| Test | Input | Câu lệnh chạy | Branch chạy | Statement cộng dồn | Branch cộng dồn |
|---|---|---|---|---|---|
| T1 | points = 1200, isVip = true | 1, 2, 3, 4, 5, 6, 9, 12 | b1, b3, b5, b7 | 8 / 9 = **88,9 %** | 4 / 8 = **50 %** |
| T2 | points = 500, isVip = false | 1, 2, 3, 9, 10, 12 | b2, b6, b8 | 9 / 9 = **100 %** | 7 / 8 = **87,5 %** |
| T3 | points = 1000, isVip = false | 1, 2, 3, 4, 5, 9, 12 | b1, b4, b7 | 9 / 9 = 100 % | 8 / 8 = **100 %** |

Bước 4, nhận xét:

- Sau T1 + T2: statement đã 100 % nhưng branch mới 87,5 %; nhánh còn thiếu là b4 (đủ điểm nhưng không VIP), vì `if isVip` không có `else` nên nhánh false không có câu lệnh nào.
- T3 chọn đúng biên points = 1000 để vừa phủ b4 vừa kiểm điều kiện `>=` (kết hợp ý tưởng BVA, kinh nghiệm).
- Bộ T1–T3 đạt 100 % branch, kéo theo 100 % statement; nhưng không phủ mọi path (vd path b1 → b4 → b6 không thể xảy ra vì discount = 10).

### Bài 2: ATDD cho một user story (FL-4.5.3)

**User story**: "Là chủ shop trên sàn thương mại điện tử, tôi muốn tạo mã giảm giá theo phần trăm, để kích cầu vào dịp khuyến mãi."

Bước 1, specification workshop (PO, dev, tester) chốt acceptance criteria dạng rule-oriented:

- AC1: Mức giảm là số nguyên từ 5 % đến 50 %.
- AC2: Mã dài 6–10 ký tự, chỉ gồm chữ in hoa và chữ số.
- AC3: Mã không trùng với mã đang hoạt động khác của shop.
- AC4: Ngày hết hạn phải sau ngày hiện tại.
- AC5: Mã mới tạo dùng được ở trang thanh toán trong tối đa 60 giây.
- Chỗ mơ hồ đã giải quyết trong workshop: "nhập chữ thường thì sao?" → từ chối, ghi vào AC2; "50 % có được không?" → được, ghi "từ 5 % đến 50 %".

Bước 2, test positive trước:

- TC1 (AC1, AC2, AC4): Given shop chưa có mã nào, When tạo mã "TET2027" giảm 20 %, hết hạn ngày mai, Then mã được lưu với trạng thái "Hoạt động".

Bước 3, test negative, dùng BVA cho các giới hạn (kỹ thuật mục 4.2.2 dùng được trong ATDD):

- TC2 (AC1, ngay dưới biên 5): mức giảm 4 % → báo "Mức giảm phải từ 5 % đến 50 %", không lưu mã.
- TC3 (AC1, ngay trên biên 50): mức giảm 51 % → cùng thông báo, không lưu mã.
- TC4 (AC2, độ dài): mã "SALE5" (5 ký tự) → báo lỗi độ dài.
- TC5 (AC2, ký tự): mã "sale2027" (chữ thường) → báo chỉ dùng chữ in hoa và chữ số.
- TC6 (AC3): Given shop đang có mã hoạt động "TET2027", When tạo lại "TET2027" → báo "Mã đã tồn tại".
- TC7 (AC4, biên): ngày hết hạn là hôm nay → báo ngày hết hạn phải sau hôm nay.

Bước 4, test non-functional cuối cùng:

- TC8 (AC5): Given vừa tạo mã "HE2027" giảm 10 %, When khách áp mã ở trang thanh toán sau 60 giây, Then đơn được giảm 10 %.

Bước 5, rà lại theo quy tắc của syllabus 4.5.3:

| Test case | AC1 | AC2 | AC3 | AC4 | AC5 |
|---|---|---|---|---|---|
| TC1 | X | X | | X | |
| TC2, TC3 | X | | | | |
| TC4, TC5 | | X | | | |
| TC6 | | | X | | |
| TC7 | | | | X | |
| TC8 | | | | | X |

- Mọi AC có ít nhất một test; thứ tự positive → negative → non-functional.
- TC2 và TC3 cùng AC1 nhưng kiểm hai phía khác nhau, không phải hai test mô tả cùng một đặc điểm.
- Loại test vượt phạm vi: "gửi thông báo mã mới cho người theo dõi shop" hay "báo cáo doanh thu theo mã" không có trong story nên không viết.
- Nếu team dùng 2-value BVA đầy đủ, thêm test positive tại biên 5 %, 50 %, mã 6 và 10 ký tự (biên 11 ký tự làm tương tự TC4).

## Kiểm tra cuối buổi

Làm trong 20 phút, không xem lời giải. Tỉ lệ: 7 câu K2 (FL-4.3.1 → FL-4.5.2) và 3 câu K3 (ATDD và hai câu ôn tổng chương 4).

**Câu 1** · K2 · FL-4.3.1

Consider the following pseudocode:<br>
*Xét đoạn pseudocode sau:*

```text
1  read age, isMember
2  price = 12
3  if age < 12 then
4      price = 6
5  endif
6  if isMember then
7      price = price - 2
8  endif
9  print price
```

Test case T1 uses age = 30 and isMember = false. What statement coverage does T1 achieve?<br>
*Test case T1 dùng age = 30 và isMember = false. T1 đạt statement coverage bao nhiêu?*

a) 56%<br>
*56%*

b) 71%<br>
*71%*

c) 78%<br>
*78%*

d) 100%<br>
*100%*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-4.3.1

Executable statements: 1, 2, 3, 4, 6, 7, 9 → 7 (interpretation: `endif` is not counted).<br>
*Câu lệnh thực thi được: 1, 2, 3, 4, 6, 7, 9 → 7 (diễn giải: `endif` không đếm).*

T1 (30, false): 30 < 12 is false, so line 4 is skipped; isMember is false, so line 7 is skipped → executes 1, 2, 3, 6, 9 → 5 / 7 = **71 %**.<br>
*T1 (30, false): 30 < 12 sai nên bỏ dòng 4; isMember sai nên bỏ dòng 7 → chạy 1, 2, 3, 6, 9 → 5 / 7 = **71 %**.*

a) is wrong: 5 / 9 = 56 % counts the two `endif` lines in the denominator as executable statements.<br>
*a) sai: 5 / 9 = 56 % là đếm hai dòng `endif` vào mẫu số như câu lệnh thực thi được.*

c) is wrong: 7 / 9 = 78 % counts `endif` in both the numerator and the denominator.<br>
*c) sai: 7 / 9 = 78 % là đếm `endif` vào cả tử số lẫn mẫu số.*

d) is wrong: executing an `if` line does not mean the statement inside the `then` block has been executed.<br>
*d) sai: chạy qua dòng `if` không có nghĩa là đã chạy câu lệnh bên trong khối `then`.*

Also: a single test with age = 8, isMember = true already reaches 100 % statement coverage; 100 % branch coverage also needs the false branches, for example by adding T1 itself.<br>
*Thêm: một test duy nhất age = 8, isMember = true đã đủ 100 % statement coverage; muốn 100 % branch thì cần cả nhánh false, ví dụ thêm chính T1.*

Nguồn: CTFL v4.0.1, mục 4.3.1
</details>

**Câu 2** · K2 · FL-4.3.2

Consider the following control flow graph. Nodes 2 and 4 are decisions.<br>
*Xét control flow graph sau. Node 2 và node 4 là các quyết định.*

```mermaid
flowchart TD
    N1["1"] --> N2{"2"}
    N2 -->|"T"| N3["3"]
    N3 --> N4{"4"}
    N4 -->|"T"| N5["5"]
    N4 -->|"F"| N2
    N5 --> N2
    N2 -->|"F"| N6["6"]
```

A test case executes the path 1 → 2 → 3 → 4 → 5 → 2 → 6.<br>
*Một test case thực thi path 1 → 2 → 3 → 4 → 5 → 2 → 6.*

What branch coverage does this test case achieve?<br>
*Test case này đạt branch coverage bao nhiêu?*

a) 43%<br>
*43%*

b) 75%<br>
*75%*

c) 86%<br>
*86%*

d) 100%<br>
*100%*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-4.3.2

Branches = edges of the control flow graph: 1→2, 2→3, 3→4, 4→5, 4→2, 5→2, 2→6 → 7 branches.<br>
*Branch = cạnh của control flow graph: 1→2, 2→3, 3→4, 4→5, 4→2, 5→2, 2→6 → 7 branch.*

The executed path covers 1→2, 2→3, 3→4, 4→5, 5→2, 2→6 → 6 / 7 = **86 %**; 4→2 is missing.<br>
*Path đã chạy phủ 1→2, 2→3, 3→4, 4→5, 5→2, 2→6 → 6 / 7 = **86 %**; thiếu 4→2.*

a) is wrong: 3 / 7 = 43 % counts only the conditional branches executed (2→3, 4→5, 2→6) in the numerator but divides by all branches.<br>
*a) sai: 3 / 7 = 43 % là chỉ đếm conditional branch đã chạy (2→3, 4→5, 2→6) ở tử số nhưng chia cho tổng branch.*

b) is wrong: 3 / 4 = 75 % considers only decision outcomes (2T, 2F, 4T out of 4 outcomes); the syllabus also counts unconditional branches.<br>
*b) sai: 3 / 4 = 75 % là chỉ xét kết quả quyết định (2T, 2F, 4T trên 4 kết quả); syllabus tính cả unconditional branch.*

d) is wrong: 100 % is node coverage (all nodes visited), not branch coverage.<br>
*d) sai: 100 % là phủ node (mọi node đã đi qua), không phải phủ branch.*

Nguồn: CTFL v4.0.1, mục 4.3.2
</details>

**Câu 3** · K2 · FL-4.3.3

A team has tested a new invoicing component only with black-box test techniques. Which of the following can white-box testing provide that black-box testing alone cannot?<br>
*Một nhóm đã test một component lập hóa đơn mới chỉ bằng kỹ thuật test black-box. White-box testing có thể mang lại điều gì mà riêng black-box testing không làm được?*

a) The detection of requirements that were never implemented in the component<br>
*Phát hiện các requirement chưa bao giờ được cài đặt trong component*

b) An objective measurement of the code coverage achieved by the tests<br>
*Một số đo khách quan về code coverage mà các test đạt được*

c) Test cases that remain valid when the implementation changes but the required behavior stays the same<br>
*Các test case vẫn còn đúng khi phần cài đặt thay đổi nhưng hành vi yêu cầu giữ nguyên*

d) Test cases that can be designed before any design or code of the component exists<br>
*Các test case có thể được thiết kế trước khi có bất kỳ design hay code nào của component*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-4.3.3

b) is correct: with black-box testing alone the actual code coverage cannot be measured; white-box coverage gives an objective measurement and information for creating additional tests (syllabus 4.3.3).<br>
*b) đúng: chỉ làm black-box thì không đo được code coverage thực tế; white-box coverage cho số đo khách quan và thông tin để thêm test (syllabus 4.3.3).*

a) is wrong: this is a **weakness** of white-box testing: a requirement that is not implemented has no code to cover (defect of omission).<br>
*a) sai: đây là điểm **yếu** của white-box: requirement không được cài thì không có code để phủ (defect of omission).*

c) is wrong: tests that are independent of the implementation are a characteristic of black-box testing (4.1); white-box tests depend on the design.<br>
*c) sai: test độc lập với cách cài đặt là đặc điểm của black-box (4.1); test white-box phụ thuộc thiết kế.*

d) is wrong: white-box tests can only be created once the design or code exists (4.1).<br>
*d) sai: white-box chỉ tạo được sau khi có design hoặc code (4.1).*

Nguồn: CTFL v4.0.1, mục 4.3.3
</details>

**Câu 4** · K2 · FL-4.4.1

A tester applies error guessing to an online shop. Which of the following anticipated problems is an example of a DATA problem?<br>
*Một tester áp dụng error guessing cho một cửa hàng trực tuyến. Vấn đề dự đoán nào sau đây là ví dụ của một vấn đề về DỮ LIỆU (data)?*

a) The order total is displayed with the wrong currency symbol<br>
*Tổng tiền đơn hàng được hiển thị với ký hiệu tiền tệ sai*

b) The calculation of the delivery date does not handle leap years<br>
*Phần tính ngày giao hàng không xử lý năm nhuận*

c) A counter of items in the basket is not reset to zero after an order has been placed<br>
*Một biến đếm số món trong giỏ không được đặt lại về 0 sau khi đặt hàng*

d) The payment module and the order module exchange the amount in different units (cents and euros)<br>
*Module thanh toán và module đơn hàng trao đổi số tiền theo các đơn vị khác nhau (cent và euro)*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-4.4.1

c) is correct: a counter that is not reset is a **data** problem (incorrect initialization) (syllabus 4.4.1).<br>
*c) đúng: biến đếm không được khởi tạo lại là lỗi về **data** (incorrect initialization) (syllabus 4.4.1).*

a) is wrong: a wrong currency symbol is an **output** problem (wrong format).<br>
*a) sai: sai ký hiệu tiền là lỗi **output** (wrong format).*

b) is wrong: a missing leap-year case is a **logic** problem (missing cases).<br>
*b) sai: thiếu trường hợp năm nhuận là lỗi **logic** (missing cases).*

d) is wrong: two modules exchanging a parameter in different units is an **interfaces** problem (parameter mismatch).<br>
*d) sai: hai module trao đổi tham số khác đơn vị là lỗi **interfaces** (parameter mismatch).*

Nguồn: CTFL v4.0.1, mục 4.4.1
</details>

**Câu 5** · K2 · FL-4.4.2

A test manager plans session-based exploratory testing for a new insurance claims portal.<br>
*Một test manager lên kế hoạch session-based exploratory testing cho một cổng xử lý hồ sơ bồi thường bảo hiểm mới.*

Which TWO of the following factors are MOST likely to make the exploratory testing more effective?<br>
*HAI yếu tố nào sau đây có NHIỀU KHẢ NĂNG NHẤT làm exploratory testing hiệu quả hơn?*

a) Detailed test procedures are written and reviewed before each session<br>
*Test procedure chi tiết được viết và review trước mỗi session*

b) The tester has good knowledge of the insurance domain<br>
*Tester có kiến thức tốt về lĩnh vực bảo hiểm*

c) The tester has never used similar applications, so the tester is not biased<br>
*Tester chưa từng dùng các ứng dụng tương tự, nên tester không bị thiên kiến*

d) The tester is curious and creative<br>
*Tester tò mò và sáng tạo*

e) The sessions are run without test objectives, so that the tester is not restricted in any way<br>
*Các session được chạy không có test objective, để tester không bị giới hạn theo bất kỳ cách nào*

Select TWO options.<br>
*Chọn HAI đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b, d** · K2 · FL-4.4.2

b) and d) are correct: exploratory testing is more effective when the tester is experienced, has domain knowledge and has skills such as analytical skills, curiosity and creativity (syllabus 4.4.2).<br>
*b), d) đúng: exploratory hiệu quả hơn khi tester có kinh nghiệm, kiến thức nghiệp vụ và kỹ năng như phân tích, tò mò, sáng tạo (syllabus 4.4.2).*

a) is wrong: in exploratory testing, tests are designed, executed and evaluated at the same time; detailed test procedures are not written in advance.<br>
*a) sai: trong exploratory, test được thiết kế, chạy và đánh giá cùng lúc, không viết trước test procedure chi tiết.*

c) is wrong: the syllabus values experience; not knowing similar applications is not an advantage.<br>
*c) sai: syllabus đề cao kinh nghiệm; không biết ứng dụng tương tự không phải lợi thế.*

e) is wrong: session-based testing uses a test charter containing test objectives to guide the session; dropping the objectives leaves the session without direction.<br>
*e) sai: session-based dùng test charter chứa test objective để dẫn hướng session; bỏ objective làm session mất định hướng.*

Nguồn: CTFL v4.0.1, mục 4.4.2
</details>

**Câu 6** · K2 · FL-4.4.3

A team must test a new mobile app, but there are no detailed test cases and there is no time to write them. The team decides to use checklist-based testing.<br>
*Một nhóm phải test một app mobile mới, nhưng không có test case chi tiết và không có thời gian viết chúng. Nhóm quyết định dùng checklist-based testing.*

Which of the following BEST describes what checklist-based testing can provide in this situation?<br>
*Điều nào sau đây mô tả ĐÚNG NHẤT những gì checklist-based testing có thể mang lại trong tình huống này?*

a) Identical test steps in every test run, so that the results are fully repeatable<br>
*Các bước test giống hệt nhau ở mọi lần chạy, để kết quả lặp lại được hoàn toàn*

b) An objective measurement of the code coverage achieved by the tests<br>
*Một số đo khách quan về code coverage mà các test đạt được*

c) A guarantee that all high-severity defects will be found, because the checklist reflects past defects<br>
*Sự bảo đảm rằng mọi defect severity cao sẽ được tìm ra, vì checklist phản ánh các defect trong quá khứ*

d) Guidelines and some degree of consistency for the testing<br>
*Hướng dẫn và một mức độ nhất quán nhất định cho việc test*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-4.4.3

d) is correct: when there are no detailed test cases, checklist-based testing provides guidelines and some degree of consistency for the testing (syllabus 4.4.3).<br>
*d) đúng: khi không có test case chi tiết, checklist-based testing cho hướng dẫn và một mức nhất quán cho việc test (syllabus 4.4.3).*

a) is wrong: checklists (especially high-level ones) lead to variation between test runs, so repeatability is **lower**.<br>
*a) sai: checklist (nhất là mức cao) dẫn tới khác biệt giữa các lần test, nên khả năng lặp lại **thấp hơn**.*

b) is wrong: an objective measurement of code coverage is the value of white-box testing (4.3.3).<br>
*b) sai: đo code coverage khách quan là giá trị của white-box (4.3.3).*

c) is wrong: checklist items gradually become less effective because developers learn to avoid those errors; no technique guarantees finding all defects.<br>
*c) sai: mục checklist giảm hiệu quả dần theo thời gian vì dev học được cách tránh lỗi; không có kỹ thuật nào bảo đảm tìm hết defect.*

Nguồn: CTFL v4.0.1, mục 4.4.3
</details>

**Câu 7** · K2 · FL-4.5.2

The following acceptance criteria were written for user stories of an online shop:<br>
*Các acceptance criteria sau được viết cho các user story của một cửa hàng trực tuyến:*

Criterion 1: Given the cart contains items worth 80 EUR, when the customer applies the code SAVE10, then the total is 72 EUR.<br>
*Tiêu chí 1: Given giỏ hàng có các món trị giá 80 EUR, when khách hàng áp mã SAVE10, then tổng tiền là 72 EUR.*

Criterion 2:<br>
*Tiêu chí 2:*

| Cart value | Shipping fee |
|---|---|
| Below 50 EUR | 4.90 EUR |
| 50 EUR or more | Free |

Criterion 3:<br>
*Tiêu chí 3:*

- A discount code can be used only once per customer<br>
  *Một mã giảm giá chỉ được dùng một lần cho mỗi khách hàng*

- A discount code cannot be combined with another discount code<br>
  *Một mã giảm giá không được dùng chung với mã giảm giá khác*

Which of the following correctly classifies these acceptance criteria?<br>
*Phương án nào sau đây phân loại đúng các acceptance criteria này?*

a) 1: scenario-oriented; 2: rule-oriented; 3: rule-oriented<br>
*1: scenario-oriented; 2: rule-oriented; 3: rule-oriented*

b) 1: scenario-oriented; 2: scenario-oriented; 3: rule-oriented<br>
*1: scenario-oriented; 2: scenario-oriented; 3: rule-oriented*

c) 1: rule-oriented; 2: rule-oriented; 3: scenario-oriented<br>
*1: rule-oriented; 2: rule-oriented; 3: scenario-oriented*

d) 1: scenario-oriented; 2: process-oriented; 3: rule-oriented<br>
*1: scenario-oriented; 2: process-oriented; 3: rule-oriented*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-4.5.2

Criterion 1 has the Given/When/Then form → scenario-oriented (syllabus 4.5.2).<br>
*Tiêu chí 1 có dạng Given/When/Then → scenario-oriented (syllabus 4.5.2).*

Criterion 2 is an input-output mapping table → rule-oriented.<br>
*Tiêu chí 2 là bảng ánh xạ input-output → rule-oriented.*

Criterion 3 is a bullet-point list of rules → rule-oriented.<br>
*Tiêu chí 3 là danh sách gạch đầu dòng các quy tắc → rule-oriented.*

b) is wrong: an input-output table does not describe a scenario; it is rule-oriented.<br>
*b) sai: bảng input-output không mô tả kịch bản, nó là rule-oriented.*

c) is wrong: it swaps criteria 1 and 3.<br>
*c) sai: đảo ngược tiêu chí 1 và 3.*

d) is wrong: "process-oriented" is not an acceptance criteria format in the syllabus.<br>
*d) sai: "process-oriented" không phải dạng acceptance criteria trong syllabus.*

Nguồn: CTFL v4.0.1, mục 4.5.2
</details>

**Câu 8** · K3 · FL-4.5.3

A team uses ATDD for the following user story:<br>
*Một nhóm dùng ATDD cho user story sau:*

> As a gym member, I want to book a group fitness class online, so that I am sure to get a place.<br>
> *Là một hội viên phòng gym, tôi muốn đặt chỗ một lớp tập nhóm trực tuyến, để chắc chắn có chỗ.*

Acceptance criteria:<br>
*Acceptance criteria:*

- AC1: Bookings open 7 days before the class and close 2 hours before the class starts.<br>
  *AC1: Việc đặt chỗ mở 7 ngày trước buổi tập và đóng 2 giờ trước khi buổi tập bắt đầu.*

- AC2: A class has at most 20 participants; when it is full, the member can join a waiting list.<br>
  *AC2: Một lớp có tối đa 20 người; khi lớp đủ người, hội viên có thể vào danh sách chờ.*

- AC3: A member can hold at most 3 future bookings at the same time.<br>
  *AC3: Một hội viên giữ tối đa 3 lượt đặt chỗ cho các buổi tương lai cùng lúc.*

Which of the following is the BEST example of an ATDD test case for this user story?<br>
*Điều nào sau đây là ví dụ TỐT NHẤT về một test case ATDD cho user story này?*

a) Given a class has 20 booked participants, when a member books it, then the booking is confirmed and the class has 21 participants<br>
*Given một lớp đã có 20 người đặt chỗ, when một hội viên đặt lớp đó, then việc đặt chỗ được xác nhận và lớp có 21 người*

b) Given a member holds 3 future bookings, when the member books another class starting in 2 days, then the booking is confirmed<br>
*Given một hội viên đang giữ 3 lượt đặt chỗ tương lai, when hội viên đặt thêm một lớp bắt đầu sau 2 ngày, then việc đặt chỗ được xác nhận*

c) Given a member is logged in, when the member pays the monthly membership fee by card, then a receipt is sent by e-mail<br>
*Given một hội viên đã đăng nhập, when hội viên trả phí hội viên hằng tháng bằng thẻ, then một biên nhận được gửi qua e-mail*

d) Given a class starting in 3 days has 19 booked participants and the member holds 2 future bookings, when the member books the class, then the booking is confirmed, the class has 20 participants and the member holds 3 future bookings<br>
*Given một lớp bắt đầu sau 3 ngày có 19 người đã đặt chỗ và hội viên đang giữ 2 lượt đặt chỗ tương lai, when hội viên đặt lớp đó, then việc đặt chỗ được xác nhận, lớp có 20 người và hội viên giữ 3 lượt đặt chỗ tương lai*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K3 · FL-4.5.3

d) is correct: the test is tied directly to all three ACs, with clear preconditions, inputs and postconditions: the class is 3 days away (inside the booking window of AC1), it goes from 19 to exactly 20 participants (the limit of AC2), and the member goes from 2 to exactly 3 bookings (the limit of AC3) (syllabus 4.5.3).<br>
*d) đúng: test gắn trực tiếp với cả ba AC, có precondition, input, postcondition rõ ràng: lớp còn 3 ngày (trong cửa sổ đặt chỗ của AC1), từ 19 lên đúng 20 người (giới hạn của AC2), thành viên từ 2 lên đúng 3 lượt đặt (giới hạn của AC3) (syllabus 4.5.3).*

a) is wrong: according to AC2, when the class has 20 participants no further booking is confirmed and the member can join the waiting list; the expected result contradicts the AC.<br>
*a) sai: theo AC2, lớp đủ 20 người thì không xác nhận thêm, thành viên được vào danh sách chờ; kết quả mong đợi mâu thuẫn với AC.*

b) is wrong: according to AC3, a member holding 3 bookings cannot book another; the expected result contradicts the AC.<br>
*b) sai: theo AC3, thành viên đang giữ 3 lượt đặt thì không được đặt thêm; kết quả mong đợi mâu thuẫn với AC.*

c) is wrong: paying the membership fee is outside the story; ATDD tests do not go beyond the story.<br>
*c) sai: thanh toán phí hội viên nằm ngoài story; test ATDD không vượt ra ngoài story.*

Tip: check each option with two questions: "which AC is it tied to?" and "is the expected result correct for that AC?".<br>
*Mẹo: kiểm từng phương án bằng hai câu hỏi "gắn với AC nào?" và "kết quả mong đợi có đúng với AC đó không?".*

Nguồn: CTFL v4.0.1, mục 4.5.3
</details>

**Câu 9** · K3 · FL-4.2.2

A rental e-scooter lets the user set the maximum speed as a whole number of km/h, and any integer can be typed. Values from 6 to 25 are accepted; all other values are rejected.<br>
*Một xe scooter điện cho thuê cho phép người dùng đặt tốc độ tối đa dạng số km/h nguyên, và gõ được mọi số nguyên. Giá trị từ 6 đến 25 được chấp nhận; mọi giá trị khác bị từ chối.*

Tests with the values 6, 7, 15, 25 and 30 have been executed.<br>
*Các test với giá trị 6, 7, 15, 25 và 30 đã được thực thi.*

What 3-value boundary value coverage do these tests achieve?<br>
*Các test này đạt 3-value boundary value coverage bao nhiêu?*

a) 38%<br>
*38%*

b) 50%<br>
*50%*

c) 60%<br>
*60%*

d) 75%<br>
*75%*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K3 · FL-4.2.2

Partitions: ≤ 5 · 6–25 · ≥ 26; boundary values: 5, 6, 25, 26 (syllabus 4.2.2).<br>
*Partition: ≤ 5 · 6–25 · ≥ 26; boundary value: 5, 6, 25, 26 (syllabus 4.2.2).*

3-value: 5 {4, 5, 6} · 6 {5, 6, 7} · 25 {24, 25, 26} · 26 {25, 26, 27} → without duplicates {4, 5, 6, 7, 24, 25, 26, 27} = 8 coverage items.<br>
*3-value: 5 {4, 5, 6} · 6 {5, 6, 7} · 25 {24, 25, 26} · 26 {25, 26, 27} → bỏ trùng {4, 5, 6, 7, 24, 25, 26, 27} = 8 coverage item.*

Covered: 6, 7, 25 (15 and 30 are not coverage items) → 3 / 8 = **38 %**.<br>
*Đã chạm: 6, 7, 25 (15 và 30 không phải coverage item) → 3 / 8 = **38 %**.*

b) is wrong: 2 / 4 = 50 % is 2-value coverage (6 and 25 out of 4 boundaries).<br>
*b) sai: 2 / 4 = 50 % là 2-value coverage (6 và 25 trên 4 biên).*

c) is wrong: 3 / 5 = 60 % divides by the number of tests executed instead of the number of coverage items.<br>
*c) sai: 3 / 5 = 60 % là chia cho số test đã chạy thay vì số coverage item.*

d) is wrong: 3 / 4 = 75 % treats 7 as a boundary and uses the 2-value denominator.<br>
*d) sai: 3 / 4 = 75 % là coi 7 là biên và dùng mẫu số của 2-value.*

Nguồn: CTFL v4.0.1, mục 4.2.2
</details>

**Câu 10** · K3 · FL-4.2.3

A company processes expense claims with the following decision table:<br>
*Một công ty xử lý yêu cầu thanh toán chi phí theo decision table sau:*

| | R1 | R2 | R3 | R4 |
|---|---|---|---|---|
| C1: Receipt attached? | F | T | T | T |
| C2: Amount ≤ 200 EUR? | – | T | F | F |
| C3: Approved by the manager? | – | – | T | F |
| A1: Action | Return to employee | Pay automatically | Pay | Send to manager for approval |

Which of the following test cases has an INCORRECT expected result?<br>
*Test case nào sau đây có kết quả mong đợi SAI?*

a) Receipt attached, amount 200 EUR, not approved by the manager; expected: pay automatically<br>
*Có đính kèm hóa đơn, số tiền 200 EUR, chưa được quản lý duyệt; mong đợi: thanh toán tự động (pay automatically)*

b) No receipt, amount 50 EUR, approved by the manager; expected: pay automatically<br>
*Không có hóa đơn, số tiền 50 EUR, đã được quản lý duyệt; mong đợi: thanh toán tự động (pay automatically)*

c) Receipt attached, amount 350 EUR, approved by the manager; expected: pay<br>
*Có đính kèm hóa đơn, số tiền 350 EUR, đã được quản lý duyệt; mong đợi: thanh toán (pay)*

d) Receipt attached, amount 201 EUR, not approved by the manager; expected: send to manager for approval<br>
*Có đính kèm hóa đơn, số tiền 201 EUR, chưa được quản lý duyệt; mong đợi: gửi quản lý duyệt (send to manager for approval)*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · FL-4.2.3

b) no receipt → C1 = F → R1; the correct action is "Return to employee", so the expected result "pay automatically" is **incorrect** (syllabus 4.2.3).<br>
*b) không có hóa đơn → C1 = F → R1, hành động đúng là "Return to employee"; kết quả mong đợi "pay automatically" là **sai** (syllabus 4.2.3).*

a) is wrong (the expected result is correct): 200 EUR satisfies "≤ 200" → R2, C3 is irrelevant → pay automatically.<br>
*a) sai (kết quả đúng): 200 EUR thỏa "≤ 200" → R2, C3 không ảnh hưởng → pay automatically.*

c) is wrong (the expected result is correct): 350 EUR, approved → R3 → pay.<br>
*c) sai (kết quả đúng): 350 EUR, đã duyệt → R3 → pay.*

d) is wrong (the expected result is correct): 201 EUR, not approved → R4 → send to manager for approval.<br>
*d) sai (kết quả đúng): 201 EUR, chưa duyệt → R4 → send to manager for approval.*

Tip: place each test in a column first, then compare the column's action with the expected result; read values exactly on the boundary (200, 201) carefully.<br>
*Mẹo: xếp từng test vào cột trước, rồi so hành động của cột với kết quả mong đợi; đọc kỹ các giá trị đúng biên (200, 201).*

Nguồn: CTFL v4.0.1, mục 4.2.3
</details>

<details><summary>Bảng đáp án / Answer key</summary>

| Câu | Đáp án | LO |
|---|---|---|
| 1 | b | FL-4.3.1 |
| 2 | c | FL-4.3.2 |
| 3 | b | FL-4.3.3 |
| 4 | c | FL-4.4.1 |
| 5 | b, d | FL-4.4.2 |
| 6 | d | FL-4.4.3 |
| 7 | a | FL-4.5.2 |
| 8 | d | FL-4.5.3 |
| 9 | a | FL-4.2.2 |
| 10 | b | FL-4.2.3 |

</details>

## Tự đánh giá

- **8–10 câu đúng**: qua; sau buổi này làm [đề tự soạn de-01](../de-thi-thu/de-01.md) theo kế hoạch để đo cả 4 chương đầu.
- **6–7 câu đúng**: đọc lại mục lý thuyết của LO có câu sai (xem cột LO trong bảng đáp án); câu 9–10 sai thì đọc lại điểm phải nhớ ngày 5, 6.
- **Dưới 6 câu đúng**: học lại bước 2–5 của lộ trình trước khi làm de-01.
- Tick FL-4.3.1 → FL-4.5.3 trong [checklist 64 LO](../lo-trinh/checklist-64-lo.md) khi đạt từ 8/10; FL-4.5.1 chỉ tick sau khi làm đúng câu luyện 27–28 của file lý thuyết.
- Ghi điểm và thời gian vào dòng ngày 7 của [tiến độ](../tien-do.md).
- Chép từng câu sai vào [sổ tay lỗi sai](../so-tay-loi-sai.md) (câu, mình chọn, đáp án đúng, vì sao sai, LO).

## Bẫy của chủ đề này

- **Không cộng % statement coverage của từng test**: đề mẫu B câu 24 cho hai test có tổng % vượt 100, suy ra hai test phải chạy chung một số câu lệnh.
- **Mẫu số branch gồm cả unconditional**: đề mẫu B câu 25 hỏi đúng công thức; đề mẫu C câu 24 đếm branch là đếm cạnh của control flow graph.
- **White-box và omission**: đề mẫu A câu 25 đặt điểm yếu (không tìm được phần chưa cài) cạnh các điểm mạnh; đề mẫu C câu 25 hỏi giá trị đo coverage khách quan.
- **Fault attack hay checklist**: đề mẫu C câu 26 là danh sách failure để tấn công (error guessing); đề mẫu B câu 27 loại các mục checklist là error hoặc exit criterion.
- **Exploratory không phải black-box**: đề mẫu B câu 26 (chọn hai) dùng phương án "black-box technique" làm nhiễu; đề mẫu D câu 27 nhắc exploratory vẫn dùng được kỹ thuật khác.
- **ATDD và acceptance criteria**: đề mẫu B câu 29 chọn test không thuộc story; đề mẫu B câu 28 dùng tên dạng không có trong syllabus ("product-oriented", "process-oriented").
