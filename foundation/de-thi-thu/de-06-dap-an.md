# Đáp án đề thi thử CTFL số 06

Bảng đáp án, bảng chấm theo chương và lời giải từng câu của [đề 06](de-06.md), giải thích dẫn mục syllabus CTFL v4.0.1.

- **Cách chấm**: mỗi câu 1 điểm; câu chọn hai (12, 16, 37) phải đúng cả hai lựa chọn
- **Điểm đỗ**: 26/40; mục tiêu trước khi đăng ký thi là ≥ 32/40
- **Chương dưới 70 %**: đưa vào buổi ôn tiếp theo, ghi câu sai vào [sổ tay lỗi sai](../so-tay-loi-sai.md)
- **Ghi điểm**: bảng "Thi thử" trong [tiến độ](../tien-do.md)

## Bảng đáp án

| Câu | Đáp án | LO | K |
|---|---|---|---|
| 1 | c | FL-1.1.1 | K1 |
| 2 | b | FL-1.1.2 | K2 |
| 3 | a | FL-1.2.2 | K1 |
| 4 | d | FL-1.2.3 | K2 |
| 5 | a | FL-1.3.1 | K2 |
| 6 | d | FL-1.4.2 | K2 |
| 7 | a | FL-1.4.4 | K2 |
| 8 | c | FL-1.5.3 | K2 |
| 9 | b | FL-2.1.1 | K2 |
| 10 | c | FL-2.1.2 | K1 |
| 11 | d | FL-2.1.3 | K1 |
| 12 | b, d | FL-2.1.4 | K2 |
| 13 | a | FL-2.1.5 | K2 |
| 14 | c | FL-2.2.3 | K2 |
| 15 | a | FL-3.1.1 | K1 |
| 16 | a, c | FL-3.1.3 | K2 |
| 17 | d | FL-3.2.4 | K2 |
| 18 | a | FL-3.2.5 | K1 |
| 19 | b | FL-4.2.1 | K3 |
| 20 | c | FL-4.2.2 | K3 |
| 21 | d | FL-4.2.3 | K3 |
| 22 | b | FL-4.2.4 | K3 |
| 23 | c | FL-4.3.2 | K2 |
| 24 | a | FL-4.3.3 | K2 |
| 25 | b | FL-4.4.2 | K2 |
| 26 | a | FL-4.4.3 | K2 |
| 27 | a | FL-4.5.1 | K2 |
| 28 | a | FL-4.5.2 | K2 |
| 29 | b | FL-4.5.3 | K3 |
| 30 | c | FL-5.1.3 | K2 |
| 31 | b | FL-5.1.4 | K3 |
| 32 | c | FL-5.1.5 | K3 |
| 33 | d | FL-5.1.7 | K2 |
| 34 | d | FL-5.2.2 | K2 |
| 35 | d | FL-5.2.4 | K2 |
| 36 | d | FL-5.3.1 | K1 |
| 37 | a, d | FL-5.3.2 | K2 |
| 38 | b | FL-5.5.1 | K3 |
| 39 | b | FL-6.1.1 | K2 |
| 40 | c | FL-6.2.1 | K1 |

## Bảng chấm theo chương

| Chương | Câu | Số câu | K1 / K2 / K3 | Điểm của bạn | Ngưỡng 70 % |
|---|---|---|---|---|---|
| 1 Fundamentals of Testing | 1–8 | 8 | 2 / 6 / 0 | | 6 |
| 2 Testing Throughout the SDLC | 9–14 | 6 | 2 / 4 / 0 | | 5 |
| 3 Static Testing | 15–18 | 4 | 2 / 2 / 0 | | 3 |
| 4 Test Analysis and Design | 19–29 | 11 | 0 / 6 / 5 | | 8 |
| 5 Managing the Test Activities | 30–38 | 9 | 1 / 5 / 3 | | 7 |
| 6 Test Tools | 39–40 | 2 | 1 / 1 / 0 | | 2 |
| **Tổng** | 1–40 | **40** | 8 / 24 / 8 | | đỗ: 26 |

Câu K3 (bài tính, áp dụng): 19, 20, 21, 22, 29, 31, 32, 38. Sai từ 2 câu K3 trở lên thì làm lại dạng bài đó trước khi thi đề tiếp.

## Lời giải chương 1

**Câu 1: c**

- **Đúng (c)**: trình bày kết quả test và rủi ro còn lại để hội đồng quyết định có dùng nền tảng hay không là "providing information to stakeholders to allow them to make informed decisions" (mục 1.1.1).
- **a sai**: đánh giá work product (requirement, design) là mục tiêu có thật nhưng không phải việc đang làm ở đây.
- **b sai**: bảo đảm coverage là mục tiêu khi test, không phải mục đích của buổi trình bày cho hội đồng.
- **d sai**: tình huống không nhắc tới hợp đồng.
- **Mẹo**: có người ra quyết định (board, go/no-go) đang chờ thông tin → "providing information… informed decisions".

**Câu 2: b**

- **Đúng (b)**: debugging gồm tái hiện failure (2), chẩn đoán tìm defect (3) và sửa defect (4) (mục 1.1.2).
- **a sai**: bước 1 là dynamic testing gây ra failure, không phải debugging.
- **c sai**: bước 5 là confirmation testing, một hoạt động test diễn ra sau debugging.
- **d sai**: tái hiện failure (2) cũng thuộc debugging.
- **Bẫy**: chỉ khi static testing tìm ra defect thì debugging mới không cần tái hiện và chẩn đoán.

**Câu 3: a**

- **Đúng (a)**: QA hướng quy trình, phòng ngừa, dựa trên giả định "nếu làm theo đúng một quy trình tốt thì sẽ tạo ra sản phẩm tốt" (mục 1.2.2).
- **b sai**: test nhiều ở cuối không bảo đảm không còn defect; đây cũng là tư duy quality control, không phải QA.
- **c sai**: độc lập của testing không phải giả định của QA.
- **d sai**: ngược với QA: kết quả test được QA dùng làm phản hồi để cải tiến quy trình.

**Câu 4: d**

- **Đúng (d)**: quên đổi hệ số là error (lỗi của người); error tạo ra defect (hệ số sai trong code); defect chưa chạy tới (Gold chưa ra mắt) nên chưa gây failure (mục 1.2.3). Áp lực thời gian là root cause.
- **a sai**: áp lực thời gian là hoàn cảnh dẫn tới error, tức root cause, không phải defect; sao chép code là cách làm, không phải root cause.
- **b sai**: failure chỉ xảy ra khi code lỗi được chạy và cho kết quả sai; code nằm trên production chưa đủ.
- **c sai**: defect tồn tại trong code dù chưa gây failure; có defect không bao giờ gây failure.
- **Mẹo**: hỏi "đã có ai thấy hệ thống chạy sai chưa?" Chưa thì chưa có failure.

**Câu 5: a**

- **Đúng (a)**: early testing: defect được gỡ sớm sẽ không gây defect kéo theo ở các work product dẫn xuất; ở đây requirement sai lan sang design, code và 40 test case, phải sửa tất cả (mục 1.3, nguyên tắc 3).
- **b sai**: defects cluster together nói về việc phần lớn defect tập trung ở ít component; tình huống là một defect lan qua nhiều work product, không phải nhiều defect ở một chỗ.
- **c sai**: tình huống không bàn việc chứng minh không có defect.
- **d sai**: tests wear out nói về bộ test lặp lại mất hiệu quả.
- **Bẫy**: "copied into the design, the code and 40 test cases" dễ gợi tới "cluster"; từ khóa thật là "derived work products" và chi phí sửa muộn.

**Câu 6: d**

- **Đúng (d)**: thiếu kinh nghiệm là yếu tố team members (kỹ năng, kinh nghiệm, nhu cầu đào tạo); tool không đạt chính sách bảo mật là yếu tố tools (tính sẵn có, khả năng dùng, tuân thủ). Các yếu tố này ảnh hưởng mức độ tự động hóa (mục 1.4.2).
- **a sai**: tình huống không nói về business domain hay nhu cầu stakeholder.
- **b sai**: không nói về SDLC hay cơ cấu tổ chức; chính sách bảo mật ở đây là tiêu chí tuân thủ của tool.
- **c sai**: không nói về kiến trúc, công nghệ sản phẩm hay ràng buộc thời gian, ngân sách.

**Câu 7: a**

- **Đúng (a)**: traceability tốt giúp test progress report và test completion report dễ hiểu hơn nhờ nêu trạng thái của từng phần tử test basis (ở đây là user story), hỗ trợ truyền đạt khía cạnh kỹ thuật cho stakeholder (mục 1.4.4).
- **b sai**: test pyramid nói về độ chi tiết và mức tự động hóa của các lớp test.
- **c sai**: coverage-based prioritization xếp thứ tự chạy test, không liên kết kết quả với user story.
- **d sai**: test execution schedule chỉ định thứ tự chạy.

**Câu 8: c**

- **Đúng (c)**: với phần lớn dự án, nên test với nhiều mức độc lập: developer làm component và component integration testing, nhóm test làm system và system integration testing, business representative làm acceptance testing (mục 1.5.3).
- **a sai**: độc lập rất cao có nhược điểm (cô lập, giao tiếp kém, bị xem là nút cổ chai) và không thay thế sự am hiểu.
- **b sai**: không có độc lập thì khó phát hiện các loại failure mà bias của tác giả che khuất.
- **d sai**: developer tìm được nhiều defect trong chính code của mình một cách hiệu quả; độc lập không thay thế sự am hiểu.

## Lời giải chương 2

**Câu 9: b**

- **Đúng (b)**: trong Agile, phần lớn manual testing dùng experience-based technique, vốn không cần nhiều test analysis và design trước; trong mô hình tuần tự, code chạy được thường chỉ có ở giai đoạn sau nên dynamic testing thường không làm sớm được (mục 2.1.1).
- **a sai**: đảo ngược: mô hình tuần tự mới khó làm dynamic testing sớm; Agile có thể làm dynamic testing trong mỗi iteration.
- **c sai**: đảo ngược: Agile ưu tiên tài liệu nhẹ.
- **d sai**: SDLC ảnh hưởng phạm vi, thời điểm test và mức tự động hóa; Agile giao thường xuyên nên cần regression testing nhiều hơn.
- **Mẹo**: tuần tự → tester tham gia review, analysis, design ở giai đoạn đầu, dynamic testing muộn; Agile → tài liệu nhẹ, nhiều automation, manual testing chủ yếu experience-based.

**Câu 10: c**

- **Đúng (c)**: thực hành tốt là test **analysis và design** cho một test level bắt đầu trong giai đoạn phát triển tương ứng; test execution cần đối tượng chạy được nên không bắt đầu sớm như vậy (mục 2.1.2).
- **a, b, d sai**: đều là thực hành tốt áp dụng cho mọi SDLC (corresponding test activity, mục tiêu riêng cho từng level, review bản nháp sớm).
- **Bẫy**: đổi một chữ "analysis and design" thành "execution" là đủ biến câu đúng thành sai.

**Câu 11: d**

- **Đúng (d)**: TDD định hướng việc viết code bằng test case thay cho thiết kế phần mềm chi tiết; test viết trước, code viết cho test pass, rồi refactor cả test và code (mục 2.1.3).
- **a sai**: ATDD suy test từ acceptance criteria trong quá trình thiết kế hệ thống, không phải unit test do developer viết trước.
- **b sai**: BDD diễn tả hành vi bằng ngôn ngữ tự nhiên dễ hiểu với stakeholder, thường theo Given/When/Then.
- **c sai**: DDD có trong danh sách phương pháp phát triển của syllabus (mục 2.1), nhưng không phải cách tiếp cận test-first.
- **Mẹo**: "unit test fails → just enough code → refactor" là chu trình đặc trưng của TDD.

**Câu 12: b, d**

- **Đúng (b)**: delivery pipeline của DevOps phải được định nghĩa và thiết lập, một thách thức (mục 2.1.4).
- **Đúng (d)**: test automation cần thêm nguồn lực, có thể khó thiết lập và bảo trì, một thách thức.
- **a, c, e sai**: đặc tính chất lượng phi chức năng (như reliability) dễ thấy hơn, môi trường test ổn định nhờ CI/CD, giảm rủi ro regression đều là **lợi ích** của DevOps với testing.
- **Mẹo**: thách thức DevOps theo syllabus có ba ý: pipeline phải thiết lập, CI/CD tool phải đưa vào và bảo trì, automation tốn nguồn lực.

**Câu 13: a**

- **Đúng (a)**: shift left là test sớm hơn, nhưng không có nghĩa là bỏ qua testing ở giai đoạn sau của SDLC (mục 2.1.5).
- **b sai**: shift left không thay thế các test level sau.
- **c sai**: ngược lại, shift left có thể tốn thêm đào tạo, effort, chi phí ở giai đoạn đầu, để tiết kiệm về sau.
- **d sai**: dùng CI, tốt hơn nữa là CD, chính là một thực hành shift left.

**Câu 14: c**

- **Đúng (c)**: khi thiếu thời gian, confirmation testing có thể chỉ chạy lại các bước tái hiện failure để kiểm failure không còn; nên làm impact analysis trước để xác định phạm vi regression testing, ở đây là chấm điểm và giám sát thi dùng chung component (mục 2.2.3).
- **a sai**: confirmation testing là bắt buộc sau khi sửa defect; không thay bằng regression testing.
- **b sai**: thêm test mới cho phần thay đổi là một cách làm confirmation testing, không phải regression testing; regression còn phải kiểm các phần khác bị ảnh hưởng.
- **d sai**: regression testing kiểm thay đổi không gây tác dụng phụ; xác nhận defect đã được sửa là confirmation testing.

## Lời giải chương 3

**Câu 15: a**

- **Đúng (a)**: mọi work product đọc và hiểu được đều review được, kể cả test plan và hợp đồng; static analysis áp dụng hiệu quả cho work product có cấu trúc hình thức, thường là code (3) và model (4) (mục 3.1.1).
- **b sai**: test plan và hợp đồng đều nằm trong ví dụ work product của static testing mà syllabus nêu.
- **c sai**: code và model review được, và static analysis còn áp dụng hiệu quả cho chúng; static testing không cần chạy code.
- **d sai**: đảo ngược: static analysis cần cấu trúc để kiểm theo, còn review dùng được cho cả 4.
- **Mẹo**: review → mọi thứ đọc hiểu được; static analysis → thứ có cấu trúc hình thức (code, model).

**Câu 16: a, c**

- **Đúng (a)**: interface specification sai (lệch số, kiểu, thứ tự tham số) là loại defect dễ và rẻ tìm bằng static testing (mục 3.1.3).
- **Đúng (c)**: thiếu sót trong độ phủ test basis (thiếu test cho một acceptance criterion) cũng là defect điển hình của static testing.
- **b sai**: thời gian phản hồi dưới tải phụ thuộc việc chạy code, cần dynamic testing.
- **d sai**: bộ nhớ tăng dần khi chạy 24 giờ chỉ thấy khi vận hành.
- **e sai**: hiển thị sai trên một trình duyệt là failure khi chạy, cần dynamic testing.

**Câu 17: d**

- **Đúng (d)**: theo đủ quy trình review chung, thu thập metric, mục tiêu chính là tìm tối đa anomaly là inspection; trong inspection, tác giả không được làm review leader hay scribe (mục 3.2.4).
- **a sai**: technical review mục tiêu chính là đạt đồng thuận, ra quyết định kỹ thuật; tình huống là inspection.
- **b sai**: walkthrough do tác giả dẫn dắt, không theo đủ quy trình và không thu metric.
- **c sai**: đúng là inspection, nhưng tác giả không được làm review leader.

**Câu 18: a**

- **Đúng (a)**: reviewer nhận tài liệu một giờ trước buổi họp và chưa đọc: thiếu "providing adequate time to participants to prepare" (mục 3.2.5).
- **b sai**: tình huống không nói tài liệu quá dài hay reviewer mất tập trung.
- **c sai**: không có dấu hiệu thiếu hỗ trợ của quản lý.
- **d sai**: không nói về mục tiêu hay exit criteria.

## Lời giải chương 4

**Câu 19: b**

- **Phân vùng** (mục 4.2.1): tuổi: P1 < 21, P2 21–24, P3 25–69, P4 ≥ 70; loại xe: Economy, Compact, SUV, Van. Tổng 8 phân vùng.
- **Đã phủ**: tuổi 23 → P2, 25 → P3, 69 → P3, 45 → P3; loại xe: Economy, SUV, Compact.
- **Còn thiếu**: tuổi P1 và P4; loại xe Van.
- **Đúng (b)**: Each Choice chỉ cần mỗi phân vùng được phủ ít nhất một lần, nên ghép Van với một trong hai tuổi còn thiếu: 2 test (ví dụ 19 + Economy; 75 + Van).
- **a sai**: một test không thể phủ hai phân vùng tuổi.
- **c sai**: 3 nếu không ghép Van với tuổi còn thiếu.
- **d sai**: 4 nếu cho rằng phải test lại cả các giá trị biên.
- **Bẫy**: 69 thuộc 25–69, không phải "70 or over".

**Câu 20: c**

```mermaid
flowchart LR
    A["Basic: 0 ... 9"] --- B["Silver: 10 ... 24"] --- C["Gold: 25 ... 49"] --- D["Platinum: 50 ..."]
```

- **Giá trị biên** (mục 4.2.2): 0, 9, 10, 24, 25, 49, 50. 0 là mép miền (số đêm không âm), không có hàng xóm −1; Platinum không có biên trên (quy ước theo đề mẫu B câu 21).
- **2-value đã phủ**: 0, 9, 10, 24, 25, 49, 50.
- **3-value cần**: 0, 1, 8, 9, 10, 11, 23, 24, 25, 26, 48, 49, 50, 51.
- **Đúng (c)**: thêm 1, 8, 11, 23, 26, 48, 51.
- **a sai**: thiếu 1, hàng xóm trong miền của biên 0.
- **b sai**: thiếu 51, hàng xóm của biên 50.
- **d sai**: đủ nhưng thừa 9 và 10, vốn đã được test ở 2-value, nên không tối thiểu.
- **Bẫy**: biên ở mép miền chỉ có một hàng xóm; biên dưới của phân vùng cuối (50) vẫn cần hàng xóm 51.

**Câu 21: d**

- **Đối chiếu** (mục 4.2.3): TC1 → R3; TC2 → R2; TC3 (70, "–" cho thẻ) → R5; TC4 (24, credit) → R1; TC5 → R4; TC6 (69, debit) → R4.
- **Đúng (d)**: TC5 và TC6 cùng phủ R4; bỏ TC6 thì coverage vẫn 5/5 = 100 %.
- **a, b, c sai**: TC1, TC3, TC4 là test duy nhất phủ R3, R5, R1; bỏ đi sẽ giảm coverage xuống 80 %.
- **Bẫy**: 69 và 24 trông như giá trị biên đáng giữ, nhưng coverage item của decision table là cột (rule), không phải giá trị biên.

**Câu 22: b**

- **Valid transition** (mục 4.2.4): T1 NotStarted → InProgress (start), T2 InProgress → Paused (connectionLost), T3 Paused → InProgress (reconnect, còn thời gian), T4 Paused → Expired (reconnect, hết thời gian), T5 InProgress → Submitted (submit), T6 InProgress → Expired (timeUp). Tổng 6.
- **Lập luận**: mỗi test kết thúc khi tới Submitted hoặc Expired, nên chứa đúng một trong ba transition kết thúc T4, T5, T6. Ba transition này cần ít nhất 3 test.
- **Ví dụ 3 test**: (1) start, connectionLost, reconnect [còn giờ], submit → T1, T2, T3, T5; (2) start, timeUp → T1, T6; (3) start, connectionLost, reconnect [hết giờ] → T1, T2, T4.
- **Đúng (b)**: 3.
- **a sai**: 2 test chỉ phủ được 2 trong 3 transition kết thúc.
- **c, d sai**: 4 và 6 là thừa.
- **Bẫy**: hai transition reconnect cùng event nhưng khác guard condition nên là hai transition khác nhau.

**Câu 23: c**

- **T1 (nights = 7)**: vòng lặp chạy 7 lần rồi thoát (cả nhánh "tiếp tục" và "thoát" của vòng lặp); points = 700 > 500 nên chạy dòng 8. Mọi statement được chạy: 100 % statement coverage.
- **Chưa phủ**: nhánh false của `if points > 500`.
- **Đúng (c)**: thêm test nights = 3 (points = 300) chạy nhánh false, cùng T1 đạt 100 % branch coverage (mục 4.3.2).
- **a sai**: thiếu nhánh false của quyết định ở dòng 7.
- **b sai**: không thể có 100 % branch mà thiếu statement, vì branch coverage bao hàm statement coverage.
- **d sai**: vòng lặp thoát một lần là đủ để phủ nhánh thoát; mọi statement đã được chạy.

**Câu 24: a**

- **Đúng (a)**: white-box technique dùng được trong static testing, ví dụ dry run code, và rất phù hợp để review code chưa chạy được, pseudocode, logic có thể mô hình bằng control flow graph (mục 4.3.3).
- **b sai**: white-box không nhất thiết phải chạy code.
- **c sai**: điểm yếu của white-box là có thể không phát hiện defect do requirement không được cài đặt (defect of omission).
- **d sai**: coverage tool không phải điều kiện để áp dụng white-box.

**Câu 25: b**

- **Đúng (b)**: trong session-based testing, test objective của charter có thể coi là test condition mức cao; coverage item được xác định và chạy trong phiên test (mục 4.4.2).
- **a sai**: charter chứa test objective, không chứa bước chi tiết; exploratory testing thiết kế, chạy và đánh giá test đồng thời.
- **c sai**: test được thiết kế ngay trong phiên, không định trước toàn bộ.
- **d sai**: coverage vẫn được xét, qua coverage item xác định trong phiên.

**Câu 26: a**

- **Đúng (a)**: checklist hỗ trợ nhiều test type, cả functional và non-functional, ví dụ 10 heuristic cho usability testing (mục 4.4.3).
- **b sai**: checklist dùng được cho non-functional; mục thường viết dạng câu hỏi nhưng điều đó không giới hạn test type.
- **c sai**: checklist cho hướng dẫn và một mức nhất quán, nhưng checklist mức cao dẫn tới biến thiên khi test, kém lặp lại.
- **d sai**: checklist không nên chứa mục kiểm tự động được.

**Câu 27: a**

- **Đúng (a)**: Conversation giải thích phần mềm sẽ được dùng thế nào, có thể ghi lại hoặc chỉ trao đổi bằng lời (mục 4.5.1).
- **b sai**: Card là phương tiện mô tả story (thẻ, mục trên bảng điện tử), không phải buổi trao đổi.
- **c sai**: Confirmation là acceptance criteria, không phải buổi thảo luận.
- **d sai**: Conversation không bắt buộc phải ghi lại.

**Câu 28: a**

- **Đúng (a)**: hai định dạng phổ biến nhất là scenario-oriented và rule-oriented, nhưng nhóm có thể dùng định dạng riêng, miễn là acceptance criteria được định nghĩa rõ và không mơ hồ (mục 4.5.2).
- **b sai**: không có yêu cầu bắt buộc Given/When/Then.
- **c sai**: hai định dạng là phổ biến nhất, không phải duy nhất.
- **d sai**: acceptance criteria rõ ràng ở định dạng nào cũng làm cơ sở cho acceptance testing được.

**Câu 29: b**

- **Đúng (b)**: 2 tài xế phụ (AC1 tối đa 2); 22 và 40 tuổi, bằng lái 3 và 10 năm (AC2); phí mỗi người 5 × 8 = 40 EUR, chưa tới trần 80 EUR, tổng 2 × 40 = 80 EUR (AC3) (mục 4.5.3).
- **a sai**: 12 × 8 = 96 EUR vượt trần 80 EUR mỗi tài xế (AC3); phí đúng là 80 EUR.
- **c sai**: tài xế 20 tuổi chưa đủ 21 (AC2), phải bị từ chối.
- **d sai**: thêm tài xế phụ thứ ba vi phạm AC1, phải bị từ chối.
- **Bẫy**: tổng 80 EUR ở b trùng con số trần, dễ tưởng đã áp trần sai; trần áp cho từng tài xế, không phải cho tổng.

## Lời giải chương 5

**Câu 30: c**

- **Đúng (c)**: hết thời gian hoặc ngân sách cũng có thể là exit criteria hợp lệ; dừng test khi chưa đạt các exit criteria khác là chấp nhận được nếu stakeholder đã xem xét và chấp nhận rủi ro go-live (mục 5.1.3).
- **a sai**: syllabus cho phép kết thúc trong trường hợp này khi rủi ro được chấp nhận.
- **b sai**: không cần (và không nên) hạ severity để thỏa exit criteria.
- **d sai**: entry criteria của level sau không phải lý do kết thúc level hiện tại.

**Câu 31: b**

- **Công thức** (mục 5.1.4): E = (a + 4m + b) / 6, áp dụng cho từng task rồi cộng (task lớn chia nhỏ để ước lượng chính xác hơn).
- **Task 1**: (4 + 4 × 7 + 16) / 6 = 48 / 6 = 8.
- **Task 2**: (10 + 4 × 13 + 22) / 6 = 84 / 6 = 14.
- **Đúng (b)**: 8 + 14 = 22 person-days.
- **a sai**: 20 là tổng hai giá trị most likely (7 + 13).
- **c sai**: 23 là 8 + 15, task 2 tính bằng trung bình cộng thường.
- **d sai**: 24 là tổng hai trung bình cộng thường (9 + 15).

**Câu 32: c**

- **Quy tắc** (mục 5.1.5, đề nêu rõ): requirements-based prioritization xếp test theo priority của requirement được truy vết; luôn chạy test priority cao nhất chưa chạy, các test nó phụ thuộc chạy ngay trước nó dù priority thấp hơn.
- **Lập luận**: TC2 (R1, priority 1) cần TC5, nên TC5 chạy đầu, rồi TC2. Kế tiếp TC4 (R2), TC1 (R3), TC3 (R4).
- **Thứ tự**: TC5, TC2, TC4, TC1, TC3. Test thứ ba là **TC4**.
- **a sai**: TC1 chạy thứ tư.
- **b sai**: TC3 chạy cuối.
- **d sai**: TC5 chạy đầu tiên.

**Câu 33: d**

- **Đúng (d)**: Q4 (technology facing, critique the product) gồm smoke test và non-functional test trừ usability; security test là non-functional (mục 5.1.7).
- **a sai**: Q1 là component và component integration test; smoke test chạy tự động sau deploy dễ bị nhầm sang Q1.
- **b sai**: Q2 gồm functional test, example, user story test, API test, simulation.
- **c sai**: Q3 gồm exploratory, usability, UAT.
- **Bẫy**: smoke test thuộc Q4 theo syllabus.

**Câu 34: d**

- **Đúng (d)**: liên tục thêm phạm vi (scope creep) là project risk thuộc nhóm technical issues (mục 5.2.2).
- **a sai**: tính sai giá là product risk.
- **b sai**: nhà cung cấp phá sản là project risk nhưng thuộc nhóm supplier issues.
- **c sai**: thời gian phản hồi chậm là product risk.
- **Bẫy**: có hai project risk trong lựa chọn; câu hỏi giới hạn thêm "technical issues".

**Câu 35: d**

- **Đúng (d)**: product risk control gồm risk mitigation và risk monitoring; monitoring nhằm bảo đảm hành động giảm thiểu có hiệu quả, lấy thêm thông tin để cải thiện risk assessment và nhận diện rủi ro mới nổi (mục 5.2.4).
- **a sai**: lập danh sách rủi ro ban đầu là risk identification, thuộc risk analysis.
- **b sai**: ước lượng likelihood và impact là risk assessment, thuộc risk analysis.
- **c sai**: áp dụng test technique để giảm rủi ro là risk mitigation by testing, không phải monitoring.

**Câu 36: d**

- **Đúng (d)**: residual risk level là risk metric (mục 5.3.1).
- **a sai**: requirements coverage là coverage metric.
- **b sai**: defect detection percentage là defect metric.
- **c sai**: tiến độ chuẩn bị test environment là test progress metric.

**Câu 37: a, d**

- **Đúng (a)**: test progress report hỗ trợ test control đang diễn ra, phải đủ thông tin để điều chỉnh lịch test, nguồn lực hoặc test plan khi cần (mục 5.3.2).
- **Đúng (d)**: test completion reporting theo mẫu định sẵn và chỉ diễn ra một lần.
- **b sai**: báo cáo tiến độ trong cùng nhóm thường xuyên và không chính thức.
- **c sai**: test completion report được lập khi hoàn tất (test level, iteration, dự án), không phải lúc bắt đầu.
- **e sai**: lessons learned thuộc test completion report.

**Câu 38: b**

- **Đúng (b)**: failure chỉ xảy ra với tài khoản có cộng thêm 25 % thời gian; báo cáo thiếu ngữ cảnh "test data being used" và mô tả đủ để tái hiện (mục 5.5). Có dữ liệu này, developer thấy ngay vì sao mong đợi là 75 phút.
- **a sai**: tăng severity không giúp tái hiện failure.
- **c sai**: đoán nguyên nhân trong code là việc của debugging; báo cáo cần dữ kiện quan sát được.
- **d sai**: tham chiếu test plan không cung cấp điều kiện gây failure.
- **Mẹo**: developer trả lời "cannot reproduce" thì tìm thông tin còn thiếu về dữ liệu, môi trường, bước thực hiện.

## Lời giải chương 6

**Câu 39: b**

- **Đúng (b)**: build tự động, deploy và kích hoạt test sau mỗi commit là delivery pipeline, CI/CD: vai trò của DevOps tools (mục 6.1).
- **a sai**: test execution tool chạy test, nhưng ở đây tool điều phối cả build và deploy; chạy test chỉ là một bước của pipeline.
- **c sai**: tools supporting scalability and deployment standardization là máy ảo, container tạo môi trường chuẩn hóa.
- **d sai**: management tools quản lý requirement, test, defect, cấu hình.

**Câu 40: c**

- **Đúng (c)**: tool không nhận được control của framework UI mà developer dùng là rủi ro "the automation tool is not compatible with the development platform" (mục 6.2).
- **a sai**: tình huống không nói về ước lượng effort bảo trì script.
- **b sai**: không có dấu hiệu nhà cung cấp hỗ trợ kém.
- **d sai**: không nói về việc tin tool quá mức.
