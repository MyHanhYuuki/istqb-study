# Ngày 5: phân loại kỹ thuật test, EP và BVA

Giáo án buổi 5: phân biệt ba nhóm kỹ thuật test, rồi luyện tay hai kỹ thuật black-box ra đề nhiều nhất là equivalence partitioning và boundary value analysis.

- **Learning objective**: FL-4.1.1 (K2), FL-4.2.1 (K3), FL-4.2.2 (K3)
- **Thời lượng**: ≈ 120 phút
- **Số câu trong đề liên quan**: 3 / 40 (1 K2 + 2 K3); ở cả 4 đề mẫu A–D là câu 19, 20, 21
- **Chuẩn bị**: [lý thuyết chương 4](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md), [công thức EP](../on-tap-nhanh/cong-thuc.md#1-equivalence-partitioning-ep), [công thức BVA](../on-tap-nhanh/cong-thuc.md#2-boundary-value-analysis-bva), giấy nháp để vẽ trục số

## Mục tiêu buổi học

Học xong bạn làm được:

- Phân biệt black-box, white-box, experience-based qua **test basis** và thời điểm tạo được test (FL-4.1.1, K2).
- Chia partition cho một hoặc nhiều tham số, tính EP coverage và Each Choice coverage, tìm số test tối thiểu khi có ràng buộc (FL-4.2.1, K3).
- Liệt kê boundary value, đếm coverage item của 2-value và 3-value BVA, tính % coverage, tìm tập tối thiểu hoặc giá trị cần thêm (FL-4.2.2, K3).
- Chỉ ra giá trị nào của 3-value BVA phát hiện được defect mà 2-value BVA bỏ sót (FL-4.2.2, K3).

## Lộ trình buổi học

| Bước | Việc làm | Thời gian | Link |
|---|---|---|---|
| 1 | Đọc lại sổ tay lỗi sai của các buổi 1–4 | 10 phút | [sổ tay lỗi sai](../so-tay-loi-sai.md) |
| 2 | FL-4.1.1: đọc tóm tắt, sơ đồ chọn kỹ thuật, bảng so sánh ba nhóm | 10 phút | [FL-4.1.1](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#fl-411-k2-distinguish-black-box-white-box-and-experience-based-test-techniques--phân-biệt-ba-nhóm-kỹ-thuật-test) |
| 3 | FL-4.2.1: partition, valid / invalid, EP coverage, Each Choice | 20 phút | [FL-4.2.1](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#fl-421-k3-use-equivalence-partitioning-to-derive-test-cases--áp-dụng-phân-vùng-tương-đương) |
| 4 | FL-4.2.2: boundary value, 2-value, 3-value, biên ở mép miền giá trị | 25 phút | [FL-4.2.2](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#fl-422-k3-use-boundary-value-analysis-to-derive-test-cases--áp-dụng-phân-tích-giá-trị-biên) |
| 5 | Che lời giải, tự làm lại hai bài mẫu trên giấy rồi so | 15 phút | [Làm mẫu](#làm-mẫu) |
| 6 | Làm câu luyện 1–8 trong file lý thuyết chương 4 | 15 phút | [chương 4](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md) |
| 7 | Kiểm tra cuối buổi: 10 câu, bấm giờ 15 phút, chấm, đọc giải thích | 20 phút | [Kiểm tra cuối buổi](#kiểm-tra-cuối-buổi) |
| 8 | Cập nhật tiến độ, sổ tay lỗi sai, checklist LO | 5 phút | [Tự đánh giá](#tự-đánh-giá) |

## Điểm phải nhớ

| Ý | Nội dung | LO |
|---|---|---|
| Ba nhóm kỹ thuật | Khác nhau ở **test basis**: đặc tả (black-box) · cấu trúc bên trong (white-box) · kiến thức, kinh nghiệm tester (experience-based) | FL-4.1.1 |
| Black-box | Test độc lập với cách cài đặt: code đổi mà hành vi không đổi thì test vẫn dùng được | FL-4.1.1 |
| White-box | Test phụ thuộc thiết kế, chỉ tạo được **sau** khi có design hoặc code | FL-4.1.1 |
| Experience-based | **Bổ sung** (complementary) cho hai nhóm kia, tìm defect hai nhóm kia bỏ sót; hiệu quả phụ thuộc kỹ năng tester | FL-4.1.1 |
| Phương án nhiễu | "Risk-based test technique" không phải nhóm kỹ thuật trong syllabus | FL-4.1.1 |
| Partition | Không chồng lấn, không rỗng; liên tục hoặc rời rạc, có thứ tự hoặc không; một test cho mỗi partition là đủ | FL-4.2.1 |
| EP coverage | Partition được ít nhất 1 test chạm / tổng partition đã xác định, **kể cả invalid partition** | FL-4.2.1 |
| Each Choice | Mỗi partition của mỗi tập partition được test ít nhất 1 lần, **không xét tổ hợp** | FL-4.2.1 |
| Số test tối thiểu Each Choice | Không ràng buộc: bằng số partition của tập lớn nhất; có ràng buộc: xếp giá trị "kén" trước, số test có thể tăng (diễn giải) | FL-4.2.1 |
| BVA dùng khi | Partition **có thứ tự**; boundary value = min và max của từng partition | FL-4.2.2 |
| 2-value | Mỗi biên: chính nó + hàng xóm gần nhất ở **partition kề**; vì hàng xóm đó cũng là biên, tập coverage item = tập mọi boundary value | FL-4.2.2 |
| 3-value | Mỗi biên: chính nó + **hai** hàng xóm; liệt kê theo từng biên rồi **bỏ trùng** | FL-4.2.2 |
| Trường hợp đặc biệt | Partition vô hạn chỉ có 1 biên · partition một phần tử có min = max · mép miền giá trị (vd 0 của số không âm) không có hàng xóm phía ngoài | FL-4.2.2 |
| Vì sao 3-value chặt hơn | Có giá trị cách biên một bước, bắt được lỗi cài `=` thay cho `≥` hoặc `≤` mà 2-value bỏ sót | FL-4.2.2 |

Quy trình giải một bài EP / BVA (diễn giải, gom từ mục 4.2.1 và 4.2.2):

```mermaid
flowchart TD
    A["Đọc kỹ dấu so sánh: dưới, từ, trên, inclusive"] --> B["Xác định miền giá trị và bước nhảy nhỏ nhất"]
    B --> C["Chia partition, đánh dấu valid / invalid"]
    C --> D{"Đề hỏi gì?"}
    D -->|"EP / Each Choice"| E["Xếp từng giá trị vào partition, đếm partition khác nhau"]
    D -->|"BVA"| F["Vẽ trục số, ghi min và max từng partition"]
    F --> G["2-value: lấy mọi biên"]
    F --> H["3-value: biên ± 1 bước, bỏ trùng, bỏ giá trị ngoài miền"]
    E --> I["Coverage = đã chạm / tổng"]
    G --> I
    H --> I
```

## Giải thích chi tiết

Mỗi chủ đề dưới đây là một cặp khái niệm hay ra đề của buổi hôm nay, đọc sau bảng "Điểm phải nhớ" và trước phần làm mẫu.

### Black-box, white-box và experience-based khác nhau thế nào (FL-4.1.1)

Theo syllabus CTFL v4.0.1 mục 4.1, ba nhóm kỹ thuật trả lời ba cách khác nhau cho câu hỏi "test case lấy từ đâu":
- **Black-box** (specification-based) nói về hành vi **đã đặc tả** của test object, không nhìn cấu trúc bên trong.
- **White-box** (structure-based) nói về **cấu trúc và cách xử lý bên trong** của test object.
- **Experience-based** nói về **kiến thức và kinh nghiệm của tester**.

| | **Black-box** | **White-box** | **Experience-based** |
|---|---|---|---|
| Ý chính | Phân tích hành vi đặc tả để tạo test | Phân tích cấu trúc, cách xử lý bên trong để tạo test | Dùng kiến thức, kinh nghiệm của tester để thiết kế và cài test |
| Vấn đề nằm ở (test basis) | Đặc tả: requirement, user story, business rule | Thiết kế, code | Kinh nghiệm, kiến thức của tester |
| Cách xử lý / dùng khi nào theo syllabus | EP, BVA, decision table, state transition (4.2) | Statement testing, branch testing (4.3) | Error guessing, exploratory testing, checklist-based testing (4.4) |
| Ngoại lệ / lưu ý syllabus nêu | Test case độc lập với cách cài đặt: code đổi mà hành vi yêu cầu giữ nguyên thì test vẫn dùng được | Test case phụ thuộc thiết kế, nên chỉ tạo được **sau** khi có design hoặc implementation | Hiệu quả phụ thuộc nặng vào kỹ năng tester; là nhóm **bổ sung** (complementary), tìm được defect hai nhóm kia bỏ sót |
| Nguồn gốc / ví dụ syllabus dẫn | Tên khác: specification-based | Tên khác: structure-based | syllabus không nêu tên khác |

**Ví dụ để phân biệt:**
- Tester đọc quy định "đơn trên 100 USD được giảm 5 %" rồi chia partition theo tổng tiền → đó là **black-box**.
- Tester đọc code hàm tính giảm giá, thấy một nhánh `if` riêng cho khách nội bộ, thêm test để chạy nhánh đó → đó là **white-box**.
- Tester nhớ ở dự án trước trường tiền hay lỗi làm tròn, nên thử 99,995 USD → đó là **experience-based** (error guessing).
- Cách nhớ (diễn giải): hỏi "test case này sinh ra từ **tài liệu gì**?"; đặc tả là black-box, code hoặc thiết kế là white-box, đầu óc tester là experience-based.

**Mẹo nhận ra trong đề thi:**
- Đề nói "specification", "requirement", "independent of implementation", "still useful if the code changes" → **black-box**.
- Đề nói "internal structure", "control flow", "detailed design", "only after the code is written" → **white-box**.
- Đề nói "tester's knowledge", "skills", "complementary", "defects missed by other techniques" → **experience-based**.
- **Bẫy:** đề mẫu C câu 19 hỏi khác biệt CHÍNH giữa black-box và experience-based; test object, test level, SDLC đều là nhiễu, đáp án là test basis.
- **Bẫy:** đề mẫu B câu 19 so decision table testing với branch testing; phương án đúng dùng đúng hai đặc điểm "độc lập với cách cài" và "chỉ tạo được sau design hoặc code"; phương án nói branch testing dựa vào "đoán trước defect" là gán nhầm đặc điểm của experience-based.
- **Bẫy:** đề mẫu A câu 19 đặt "dựa trên thông tin thiết kế chi tiết" (white-box) và "tìm chỗ lệch so với requirement" (nghe như black-box) cạnh đáp án đúng là dựa nặng vào kiến thức của tester về phần mềm và nghiệp vụ.
- **Bẫy:** đề mẫu D câu 19 có phương án "risk-based test techniques"; syllabus chỉ có ba nhóm, và requirement có quy tắc giảm giá rõ ràng nên chọn black-box.

Nguồn: Syllabus CTFL v4.0.1, mục 4.1; đề mẫu A câu 19, B câu 19, C câu 19, D câu 19.

### Valid partition và invalid partition khác nhau thế nào (FL-4.2.1)

Theo syllabus CTFL v4.0.1 mục 4.2.1, hai loại partition trả lời câu hỏi "giá trị này có được xử lý bình thường không":
- **Valid partition** nói về partition chứa **giá trị hợp lệ**.
- **Invalid partition** nói về partition chứa **giá trị không hợp lệ**.

| | **Valid partition** | **Invalid partition** |
|---|---|---|
| Ý chính | Partition gồm các giá trị hợp lệ | Partition gồm các giá trị không hợp lệ |
| Vấn đề nằm ở | Cách hiểu "hợp lệ": giá trị test object phải xử lý, hoặc giá trị mà đặc tả có định nghĩa cách xử lý | Cách hiểu "không hợp lệ": giá trị test object phải bỏ qua hoặc từ chối, hoặc giá trị mà đặc tả không định nghĩa cách xử lý |
| Cách xử lý / dùng khi nào theo syllabus | Là coverage item của EP; một test cho mỗi partition là đủ | Cũng là coverage item: 100 % EP coverage phải phủ cả invalid partition |
| Ngoại lệ / lưu ý syllabus nêu | Định nghĩa valid / invalid có thể khác nhau giữa các team và tổ chức | Như cột bên trái; mọi partition phải không chồng lấn và không rỗng |
| Nguồn gốc / ví dụ syllabus dẫn | syllabus không nêu ví dụ số | syllabus không nêu ví dụ số |

**Ví dụ để phân biệt:**
- Ô "số vé" của app xem phim nhận 1–8; giá trị 3 được đặt vé bình thường → thuộc **valid partition** 1–8.
- Giá trị 0 và giá trị 9 bị báo lỗi → thuộc hai **invalid partition** (≤ 0 và ≥ 9).
- Tổng cộng 3 partition: EP coverage 100 % cần 3 test; nếu đề chỉ hỏi valid partition thì 1 test là đủ.

**Mẹo nhận ra trong đề thi:**
- Đề nói "valid partitions", "valid equivalence partitioning coverage" → mẫu số **chỉ gồm valid partition**.
- Đề nói "EP coverage", "all partitions", không thêm chữ "valid" → mẫu số **gồm cả invalid partition**.
- **Bẫy:** đề mẫu D câu 20 (chọn hai) đã có sẵn test ra thông báo lỗi; test đó thuộc invalid partition nên không góp gì cho "full valid EP coverage" của loại giảm giá, cần thêm test cho hai partition hợp lệ còn thiếu.
- **Bẫy:** đề mẫu A câu 20 hỏi "100 % EP coverage for valid partitions"; đọc mẫu số trước khi đếm.

Nguồn: Syllabus CTFL v4.0.1, mục 4.2.1; đề mẫu A câu 20, D câu 20.

### EP coverage và Each Choice coverage khác nhau thế nào (FL-4.2.1)

Theo syllabus CTFL v4.0.1 mục 4.2.1, hai tiêu chí trả lời hai câu hỏi khác nhau:
- **EP coverage** nói về **một tập partition**: bao nhiêu partition đã được ít nhất một test chạm.
- **Each Choice coverage** nói về **nhiều tập partition** (vd nhiều tham số input): mỗi partition của từng tập có được test ít nhất một lần không.

| | **EP coverage** | **Each Choice coverage** |
|---|---|---|
| Ý chính | Số partition được ít nhất 1 test chạm / tổng partition đã xác định | Mỗi partition của mỗi tập partition được test ít nhất 1 lần |
| Vấn đề nằm ở | Một data element: input, output, cấu hình, giá trị nội bộ, giá trị thời gian, tham số interface | Test item có nhiều tập partition; một test case chạm nhiều partition thuộc các tập khác nhau |
| Cách xử lý / dùng khi nào theo syllabus | Đếm partition khác nhau mà bộ test đã chạm | Tiêu chí đơn giản nhất khi có nhiều tập partition |
| Ngoại lệ / lưu ý syllabus nêu | Tính cả invalid partition | **Không** xét tổ hợp giữa các partition |
| Nguồn gốc / ví dụ syllabus dẫn | syllabus không nêu ví dụ | Ammann 2016 |

**Ví dụ để phân biệt:**
- App đặt sân có ô "giờ chơi" chia 3 partition; 4 test chạm 2 partition khác nhau → **EP coverage** = 2/3 ≈ 67 %.
- App đặt sân có hai tham số: loại sân (Bóng đá, Tennis, Cầu lông) và khung giờ (Sáng, Chiều, Tối); không ràng buộc thì 3 test như (Bóng đá, Sáng), (Tennis, Chiều), (Cầu lông, Tối) đạt 100 % **Each Choice**.
- Thêm ràng buộc "Tennis và Cầu lông chỉ mở buổi Sáng": Chiều và Tối chỉ đi được với Bóng đá, nên cần (Tennis, Sáng), (Cầu lông, Sáng), (Bóng đá, Chiều), (Bóng đá, Tối) = 4 test cho **Each Choice**.
- Muốn mọi tổ hợp thì cần 3 × 3 = 9 test; đó là vượt yêu cầu Each Choice.

**Mẹo nhận ra trong đề thi:**
- Đề nói "each partition from each set", "each value of each parameter at least once" → **Each Choice**.
- Đề nói "combinations of partitions" → không phải Each Choice.
- **Bẫy:** đề mẫu A câu 20 có ràng buộc "tầng trệt mới có vườn"; số test tối thiểu lớn hơn số partition của tập lớn nhất nhưng nhỏ hơn số mọi tổ hợp.
- **Bẫy (kinh nghiệm):** khi có ràng buộc, xếp trước giá trị chỉ đi được với một giá trị của tham số kia, rồi mới ghép các giá trị còn lại.

Nguồn: Syllabus CTFL v4.0.1, mục 4.2.1; đề mẫu A câu 20.

### EP và BVA khác nhau thế nào (FL-4.2.1, FL-4.2.2)

Theo syllabus CTFL v4.0.1 mục 4.2.1 và 4.2.2, hai kỹ thuật trả lời hai câu hỏi khác nhau:
- **EP** nói về việc **nhóm** giá trị: các phần tử của một partition được test object xử lý như nhau.
- **BVA** nói về **mép** của các nhóm đó: min và max của từng partition, nơi dev hay sai.

| | **EP** | **BVA** |
|---|---|---|
| Ý chính | Chia dữ liệu thành partition; một test cho mỗi partition là đủ | Test boundary value (min, max) của partition |
| Vấn đề nằm ở | Một defect bắt được bởi một giá trị thì cũng bắt được bởi giá trị khác cùng partition | Biên bị cài lệch lên trên, lệch xuống dưới, hoặc bị bỏ sót |
| Cách xử lý / dùng khi nào theo syllabus | Mọi data element; partition liên tục hoặc rời rạc, có thứ tự hoặc không, hữu hạn hoặc vô hạn | **Chỉ** dùng cho partition có thứ tự: hai phần tử cùng partition thì mọi phần tử nằm giữa cũng thuộc partition đó |
| Ngoại lệ / lưu ý syllabus nêu | Với test item thực tế, hiểu test object xử lý giá trị ra sao thường phức tạp, nên chia partition phải cẩn thận | Coverage item là boundary value (2-value) hoặc biên và hàng xóm (3-value), không phải partition |
| Nguồn gốc / ví dụ syllabus dẫn | Each Choice: Ammann 2016 | 2-value: Craig 2002, Myers 2011; 3-value: Koomen 2006, O'Regan 2019 |

**Ví dụ để phân biệt:**
- Ô "màu xe" có Đỏ, Xanh, Trắng: không có thứ tự → chỉ dùng **EP**, mỗi màu một test.
- Ô "số lượng" nhận 1–99, mọi số nguyên đều nhập được: 3 partition (≤ 0, 1–99, ≥ 100) cho **EP**; boundary value 0, 1, 99, 100 cho **BVA**.
- Giá trị 50 làm tăng EP coverage (chạm partition 1–99) nhưng **không** làm tăng BVA coverage.

**Mẹo nhận ra trong đề thi:**
- Đề nói "partition", "representative value", "valid / invalid", "each partition" → **EP**.
- Đề nói "boundary", "minimum and maximum", "closest neighbor", "2-value", "3-value" → **BVA**.
- **Bẫy:** đề mẫu B câu 20 chia partition theo "mỗi lần rửa xe thứ 10" và "thứ 20"; partition không phải khoảng liền nên xếp giá trị theo cách hệ thống xử lý, và theo định nghĩa ở 4.2.2 thì không áp BVA lên các partition này được (diễn giải).
- **Bẫy:** đề mẫu C câu 21 có 4 boundary value 100, 101, 199, 200; phương án đúng chứa 150, một giá trị giữa partition không phải coverage item, nên chỉ đạt 75 % nhưng vẫn là cao nhất trong bốn phương án.

Nguồn: Syllabus CTFL v4.0.1, mục 4.2.1, 4.2.2; đề mẫu B câu 20, C câu 21.

### 2-value BVA và 3-value BVA khác nhau thế nào (FL-4.2.2)

Theo syllabus CTFL v4.0.1 mục 4.2.2, hai phiên bản BVA khác nhau ở số coverage item cho **mỗi** boundary value:
- **2-value BVA** nói về boundary value và **một** hàng xóm gần nhất thuộc partition kề.
- **3-value BVA** nói về boundary value và **cả hai** hàng xóm của nó.

| | **2-value BVA** | **3-value BVA** |
|---|---|---|
| Ý chính | Mỗi biên có 2 coverage item: chính nó và hàng xóm gần nhất ở partition kề | Mỗi biên có 3 coverage item: chính nó và hai hàng xóm |
| Vấn đề nằm ở (mẫu số) | Tổng boundary value đã xác định | Tổng boundary value và hàng xóm của chúng (đã bỏ trùng) |
| Cách xử lý / dùng khi nào theo syllabus | 100 % khi mọi boundary value đã được test | Chặt hơn 2-value, có thể bắt defect mà 2-value bỏ sót |
| Ngoại lệ / lưu ý syllabus nêu | Hàng xóm ở partition kề cũng là boundary value, nên mọi coverage item đều là biên | Một số coverage item **không** phải boundary value (nằm bên trong partition) |
| Nguồn gốc / ví dụ syllabus dẫn | Craig 2002, Myers 2011 | Koomen 2006, O'Regan 2019; ví dụ `x ≤ 10` bị cài thành `x = 10` |

**Ví dụ để phân biệt (từng bước, số liệu tự đặt):**
- Đặc tả: chuông báo động bật khi nhiệt độ (số nguyên, mọi giá trị đều đọc được) từ 40 trở lên.
- Partition: ≤ 39 (tắt) và ≥ 40 (bật); boundary value: 39 và 40.
- **2-value**: {39, 40}, 2 coverage item.
- **3-value**: biên 39 cho {38, 39, 40}, biên 40 cho {39, 40, 41}; bỏ trùng còn {38, 39, 40, 41}, 4 coverage item.
- Dev cài nhầm `nhiệt độ = 40` thay cho `nhiệt độ ≥ 40`: 39 cho tắt, 40 cho bật, cả hai đúng nên **2-value** không lộ lỗi.
- Giá trị 41 của **3-value** mong đợi bật nhưng code cho tắt, nên lỗi lộ ra.

**Mẹo nhận ra trong đề thi:**
- Đề nói "2-value", "boundary value and its closest neighbor in the adjacent partition" → **2-value**.
- Đề nói "3-value", "both neighbors", "more rigorous", "values to add to reach 3-value" → **3-value**.
- **Bẫy:** đề mẫu B câu 21 nâng từ 2-value lên 3-value cho độ dài mật khẩu bắt đầu từ 0; giá trị cần thêm là các hàng xóm nằm bên trong partition (1, 4, 7, 11, 14), không có −1 vì độ dài không âm.
- **Bẫy:** đề mẫu A câu 21 có 12 boundary value (6 partition liền nhau, mỗi partition 2 biên, kể cả 0 và 100 ở mép miền giá trị); mẫu số là 12, không phải số partition.
- **Bẫy:** đề mẫu D câu 21 hỏi 2-value; phương án có −2 và 4 lấy hàng xóm xa hơn một bước, không phải coverage item.

Nguồn: Syllabus CTFL v4.0.1, mục 4.2.2; đề mẫu A câu 21, B câu 21, D câu 21.

## Làm mẫu

Hai bài dùng chung một đặc tả tự đặt, khác ví dụ trong file lý thuyết.

**Đặc tả**: ứng dụng thuê xe đạp công cộng.

- Thời gian thuê nhập bằng số phút nguyên.
- Từ 0 phút trở xuống: báo "Thời gian không hợp lệ".
- 1–30 phút: miễn phí.
- 31–120 phút: tính giá theo giờ.
- 121–1440 phút: tính giá ngày.
- Từ 1441 phút: báo "Tối đa 24 giờ".
- Loại xe: Thường, Điện, Trẻ em; xe Điện và xe Trẻ em chỉ được thuê tối đa 30 phút.

### Bài 1: EP và Each Choice có ràng buộc (FL-4.2.1)

Bước 1, xác định data element: "thời gian thuê" (số nguyên, có thứ tự) và "loại xe" (rời rạc, không thứ tự).

Bước 2, chia partition theo cách hệ thống xử lý:

| Partition | Giá trị | Loại | Xử lý |
|---|---|---|---|
| P1 | ≤ 0 | invalid | Báo "Thời gian không hợp lệ" |
| P2 | 1–30 | valid | Miễn phí |
| P3 | 31–120 | valid | Giá theo giờ |
| P4 | 121–1440 | valid | Giá ngày |
| P5 | ≥ 1441 | invalid | Báo "Tối đa 24 giờ" |
| X1, X2, X3 | Thường, Điện, Trẻ em | valid | Ba loại xe |

Bước 3, kiểm tra partition: 5 partition thời gian không chồng lấn, không rỗng, phủ hết số nguyên; 3 partition loại xe rời nhau.

Bước 4, tính EP coverage của tham số thời gian với bộ test {15, 25, 45, 200, 1500}:

- 15 → P2; 25 → P2; 45 → P3; 200 → P4; 1500 → P5.
- Partition khác nhau đã chạm: P2, P3, P4, P5 → 4 / 5 = **80 %**.
- Thiếu P1: thêm một giá trị ≤ 0, ví dụ -5, để đạt 5 / 5 = 100 %.
- 15 và 25 cùng P2 nên test thứ hai không tăng coverage.

Bước 5, Each Choice cho các partition valid (P2, P3, P4 và X1, X2, X3), **chưa** có ràng buộc:

- Tập lớn nhất có 3 partition → tối thiểu 3 test, ví dụ (Thường, 20), (Điện, 90), (Trẻ em, 600).

Bước 6, thêm ràng buộc "Điện và Trẻ em chỉ được tối đa 30 phút":

- Xếp giá trị "kén" trước: Điện chỉ đi với P2, Trẻ em chỉ đi với P2 → 2 test dùng P2.
- P3 và P4 chỉ còn đi được với Thường, mỗi test chỉ một thời gian → thêm 2 test.
- Tổng tối thiểu: **4 test**.

| Test case | Loại xe | Thời gian (phút) | Partition chạm | Kết quả mong đợi |
|---|---|---|---|---|
| TC1 | Điện | 20 | X2, P2 | Miễn phí |
| TC2 | Trẻ em | 10 | X3, P2 | Miễn phí |
| TC3 | Thường | 90 | X1, P3 | Giá theo giờ |
| TC4 | Thường | 600 | X1, P4 | Giá ngày |

Bước 7, thêm invalid partition để Each Choice phủ cả 8 partition (5 thời gian + 3 loại xe):

- TC5: Thường, 0 phút → P1, báo "Thời gian không hợp lệ".
- TC6: Thường, 1500 phút → P5, báo "Tối đa 24 giờ".
- TC1–TC6: 8 / 8 = **100 %**; nếu chỉ có TC1–TC4: 6 / 8 = **75 %**.
- Mỗi test chỉ chứa một giá trị invalid, để lỗi đầu tiên không che lỗi thứ hai (kinh nghiệm, không phải đáp án thi).

### Bài 2: BVA 2-value và 3-value (FL-4.2.2)

Dùng lại tham số thời gian thuê. Trục số (dấu `|` là ranh giới giữa hai partition kề nhau):

```text
Partition   P1 (invalid) |  P2         |  P3            |  P4               |  P5 (invalid)
Biên                 0   |  1     30   |  31      120   |  121      1440    |  1441
3-value         -1   0   |  1  2  29 30|  31 32  119 120|  121 122 1439 1440|  1441 1442
```

Bước 1, boundary value của từng partition:

- P1: không có min (vô hạn), max = 0.
- P2: 1 và 30 · P3: 31 và 120 · P4: 121 và 1440.
- P5: min = 1441, không có max.
- Tổng: **8** boundary value {0, 1, 30, 31, 120, 121, 1440, 1441}.

Bước 2, coverage item 2-value: mỗi biên + hàng xóm ở partition kề; hàng xóm cũng là biên nên tập coverage item vẫn là **8** giá trị trên.

Bước 3, coverage item 3-value, liệt kê theo từng biên:

| Biên | Hai hàng xóm và chính nó |
|---|---|
| 0 | -1, 0, 1 |
| 1 | 0, 1, 2 |
| 30 | 29, 30, 31 |
| 31 | 30, 31, 32 |
| 120 | 119, 120, 121 |
| 121 | 120, 121, 122 |
| 1440 | 1439, 1440, 1441 |
| 1441 | 1440, 1441, 1442 |

- Gộp, bỏ trùng: {-1, 0, 1, 2, 29, 30, 31, 32, 119, 120, 121, 122, 1439, 1440, 1441, 1442} → **16** coverage item.
- Kiểm số: 8 biên × 3 = 24, trừ 8 giá trị bị đếm hai lần (mỗi ranh giới có 2 giá trị trùng × 4 ranh giới) = 16.

Bước 4, tính coverage của bộ test {1, 30, 60, 121, 1441, 2000}:

- 2-value: chạm 1, 30, 121, 1441 → 4 / 8 = **50 %**; 60 và 2000 nằm giữa partition, không phải coverage item.
- 3-value: chạm 1, 30, 121, 1441 → 4 / 16 = **25 %**.

Bước 5, giá trị cần thêm:

- Để đạt 100 % 2-value: thêm 0, 31, 120, 1440 (4 giá trị).
- Để đạt 100 % 3-value: thêm -1, 0, 2, 29, 31, 32, 119, 120, 122, 1439, 1440, 1442 (12 giá trị; kiểm số 16 − 4 = 12).

Bước 6, minh họa vì sao 3-value chặt hơn: dev cài nhầm điều kiện từ chối thành `phut == 1441` thay cho `phut >= 1441`:

- 2-value ở ranh giới này dùng 1440 (mong đợi tính giá ngày) và 1441 (mong đợi từ chối): code lỗi cho đúng cả hai, không lộ defect.
- 3-value có thêm 1442: mong đợi từ chối, code lỗi lại tính giá ngày (1442 không bằng 1441) → lộ defect.
- 1439 cũng thuộc 3-value nhưng không lộ lỗi này (mong đợi và thực tế đều là giá ngày).
- Bài học: câu "giá trị nào của 3-value phát hiện lỗi mà 2-value bỏ sót" chỉ xét giá trị **không** có trong 2-value, và phải thử từng giá trị với cả điều kiện đúng lẫn điều kiện bị cài sai.

## Kiểm tra cuối buổi

Làm trong 15 phút, không xem lời giải. Tỉ lệ: 2 câu K2 (FL-4.1.1), 8 câu K3 (FL-4.2.1, FL-4.2.2), giống trọng tâm câu 19–21 của đề thật.

**Câu 1**

A tester is designing tests for an electricity billing component. Which of the following is an example of applying a white-box test technique?

a) Selecting one monthly consumption value from each price band described in the tariff specification

b) Testing consumption values on and next to each price band limit stated in the specification

c) Designing tests so that every decision outcome in the code that calculates the bill is exercised at least once

d) Trying consumption values that caused billing failures in a similar product of another energy company

Select ONE option.

**Câu 2**

Which of the following is the BEST reason for using experience-based test techniques in addition to black-box and white-box test techniques?

a) They can detect defects that may be missed by black-box and white-box test techniques

b) They provide an objective measurement of the code coverage achieved by the tests

c) Their effectiveness is independent of the skills of the individual tester

d) They are the only test techniques that can be applied before the code is available

Select ONE option.

**Câu 3**

A fitness club app calculates the monthly fee from the member's age, entered as a whole number of years:

- Under 16: the registration is rejected
- 16 to 25: youth fee
- 26 to 59: standard fee
- 60 to 120: senior fee
- Above 120: rejected as invalid input

Tests with the ages 16, 25, 40, 59 and 130 have been executed.

What equivalence partition coverage do these tests achieve, considering all valid and invalid partitions?

a) 40%

b) 50%

c) 60%

d) 67%

Select ONE option.

**Câu 4**

A coffee kiosk lets customers order a drink using three inputs:

- Size: Small, Medium, Large
- Milk: None, Dairy, Oat, Soy
- Temperature: Hot, Iced

All these values are valid. However, plant-based milk (Oat, Soy) is offered only for Small drinks, and Iced drinks are offered only in Medium and Large sizes.

What is the MINIMUM number of test cases needed to achieve 100% Each Choice coverage?

a) 3

b) 4

c) 5

d) 24

Select ONE option.

**Câu 5**

A water utility app classifies the monthly water consumption, entered as a whole number of cubic metres:

- Negative values: rejected
- 0 to 10: tier 1
- 11 to 30: tier 2
- 31 or more: tier 3

Tests with the values 5, 12 and 29 have been executed.

Which TWO additional values would EACH increase the equivalence partition coverage?

a) 0

b) 10

c) 30

d) -1

e) 45

Select TWO options.

**Câu 6**

The online booking form of a pet clinic has two inputs:

- Pet weight, in whole kilograms: 0 or less is rejected; 1 to 10 is small; 11 to 40 is medium; 41 or more is large
- Visit type: Check-up, Vaccination, Surgery

The following test cases have been executed:

| Test case | Pet weight | Visit type |
|---|---|---|
| TC1 | 5 | Check-up |
| TC2 | 12 | Check-up |
| TC3 | 40 | Vaccination |
| TC4 | 8 | Vaccination |

What Each Choice coverage do these test cases achieve, considering all identified partitions (valid and invalid)?

a) 44%

b) 50%

c) 57%

d) 67%

Select ONE option.

**Câu 7**

A smart irrigation controller reads the soil moisture as a whole percentage from 0 to 100; no other values can occur:

- 0 to 24: "Dry", watering starts
- 25 to 60: "OK"
- 61 to 100: "Wet", watering is skipped

Tests with the moisture values 1, 24, 25, 59, 60 and 100 have been executed.

What 2-value boundary value coverage do these tests achieve?

a) 50%

b) 67%

c) 75%

d) 83%

Select ONE option.

**Câu 8**

An online box office sells tickets for groups. The group size is entered as a whole number, and any integer can be entered:

- 0 or less: rejected
- 1 to 9: regular price
- 10 to 25: group discount
- 26 or more: rejected online; the customer must contact the sales office

Tests with the group sizes 1, 9, 10 and 25 have been executed.

How many ADDITIONAL test values are needed to achieve 100% 3-value boundary value coverage?

a) 2

b) 8

c) 12

d) 14

Select ONE option.

**Câu 9**

A fuel pump accepts the requested amount of fuel in litres with one decimal place (the smallest step is 0.1). The amount cannot be negative:

- 0.0: the transaction is cancelled
- 0.1 to 5.0: a small-amount fee is charged
- 5.1 to 80.0: normal price
- Above 80.0: rejected

Which of the following is the MINIMAL set of amounts that achieves 100% 2-value boundary value coverage?

a) 0.0, 0.1, 5.0, 5.1, 80.0, 80.1

b) 0.1, 5.0, 5.1, 80.0

c) 0, 1, 5, 6, 80, 81

d) 0.0, 0.1, 0.2, 4.9, 5.0, 5.1, 5.2, 79.9, 80.0, 80.1, 80.2

Select ONE option.

**Câu 10**

The cooling fan of a server must switch on when the CPU temperature, measured in whole °C, is 85 or higher; below 85 the fan stays off. The developer implemented the condition as "temperature = 85" instead of "temperature ≥ 85".

Which test value, derived from 3-value boundary value analysis but NOT from 2-value boundary value analysis, will detect this defect?

a) 83

b) 84

c) 85

d) 86

Select ONE option.

<details>
<summary>Đáp án và giải thích</summary>

| Câu | Đáp án | LO |
|---|---|---|
| 1 | c | FL-4.1.1 |
| 2 | a | FL-4.1.1 |
| 3 | c | FL-4.2.1 |
| 4 | b | FL-4.2.1 |
| 5 | d, e | FL-4.2.1 |
| 6 | c | FL-4.2.1 |
| 7 | b | FL-4.2.2 |
| 8 | b | FL-4.2.2 |
| 9 | a | FL-4.2.2 |
| 10 | d | FL-4.2.2 |

**Câu 1: c** (syllabus 4.1)

- Vì sao đúng: test được thiết kế từ cấu trúc bên trong (các kết quả quyết định trong code) là white-box, cụ thể là branch testing.
- a) sai: chọn một giá trị cho mỗi bậc giá trong đặc tả là equivalence partitioning, thuộc black-box.
- b) sai: giá trị trên và sát giới hạn bậc giá trong đặc tả là boundary value analysis, thuộc black-box.
- d) sai: dựa trên failure đã gặp ở sản phẩm tương tự là error guessing, thuộc experience-based.

**Câu 2: a** (syllabus 4.1)

- Vì sao đúng: experience-based tìm được defect mà black-box và white-box có thể bỏ sót, vì vậy syllabus gọi nhóm này là bổ sung (complementary).
- b) sai: đo coverage khách quan của code là giá trị của white-box (4.3.3).
- c) sai: ngược lại, hiệu quả của experience-based phụ thuộc nhiều vào kỹ năng tester.
- d) sai: black-box cũng áp dụng được trước khi có code, ngay khi có đặc tả.

**Câu 3: c** (syllabus 4.2.1)

- Partition: P1 < 16 (invalid) · P2 16–25 · P3 26–59 · P4 60–120 · P5 > 120 (invalid) → 5 coverage item.
- Xếp test: 16, 25 → P2; 40, 59 → P3; 130 → P5.
- Coverage = 3 / 5 = **60 %**; thiếu P1 và P4.
- a) sai: 2 / 5 = 40 % là chỉ đếm valid partition ở tử số (P2, P3) mà quên P5 là invalid partition đã được chạm.
- b) sai: 2 / 4 = 50 % là bỏ partition > 120 ra khỏi bài; partition này có trong đặc tả nên là coverage item.
- d) sai: 2 / 3 = 67 % là chỉ tính valid partition, trong khi đề hỏi cả valid và invalid.

**Câu 4: b** (syllabus 4.2.1)

- Cận dưới: tập "Milk" có 4 partition, mỗi test chỉ có một loại sữa → cần ít nhất 4 test.
- Xếp giá trị "kén" trước:
  - Oat và Soy chỉ đi với Small, mà Small không có Iced → (Small, Oat, Hot), (Small, Soy, Hot).
  - Iced chỉ đi với Medium hoặc Large → (Medium, None, Iced).
  - Large chưa có → (Large, Dairy, Hot).
- 4 test phủ đủ 3 + 4 + 2 = 9 partition → **4**.
- a) sai: 3 là số partition của tập "Size", không phải tập lớn nhất.
- c) sai: 5 là cộng thêm một test riêng cho Iced; Iced ghép được vào test của Medium.
- d) sai: 24 = 3 × 4 × 2 là mọi tổ hợp; Each Choice không xét tổ hợp.

**Câu 5: d, e** (syllabus 4.2.1)

- Partition: < 0 (invalid) · 0–10 · 11–30 · ≥ 31 → 4 coverage item.
- Đã chạm: 5 → 0–10; 12, 29 → 11–30 → 2 / 4 = 50 %.
- d) -1 chạm invalid partition < 0 → tăng coverage.
- e) 45 chạm partition ≥ 31 → tăng coverage.
- a) và b) sai: 0 và 10 cùng partition 0–10 với 5, dù là giá trị biên.
- c) sai: 30 cùng partition 11–30 với 12 và 29.
- Bẫy: giá trị biên hấp dẫn nhưng EP chỉ quan tâm partition **mới**.

**Câu 6: c** (syllabus 4.2.1, Each Choice)

- Partition: Weight {≤ 0 invalid, 1–10, 11–40, ≥ 41} và Visit type {Check-up, Vaccination, Surgery} → 7 coverage item.
- Đã chạm: 1–10 (5, 8), 11–40 (12, 40), Check-up, Vaccination → 4 / 7 = **57 %**.
- Còn thiếu: weight ≤ 0, weight ≥ 41, Surgery.
- a) sai: 4 / 9 = 44 % là tính theo tổ hợp (3 × 3 tổ hợp valid); Each Choice không xét tổ hợp.
- b) sai: 2 / 4 = 50 % là chỉ tính tham số Weight, quên tập partition của Visit type.
- d) sai: 4 / 6 = 67 % là bỏ invalid partition khỏi mẫu số.

**Câu 7: b** (syllabus 4.2.2)

- Partition: {0..24} · {25..60} · {61..100}; miền giá trị chỉ từ 0 tới 100.
- Boundary value: 0, 24, 25, 60, 61, 100 → 6 coverage item.
- Đã chạm: 24, 25, 60, 100 → 4 / 6 = **67 %**; 1 và 59 không phải biên.
- a) sai: 4 / 8 = 50 % là thêm -1 và 101 vào mẫu số, trong khi hai giá trị này không thể xảy ra.
- c) sai: 3 / 4 = 75 % là bỏ biên 0 và 100 ở mép miền giá trị; đây là min của partition đầu và max của partition cuối, vẫn là boundary value.
- d) sai: 5 / 6 = 83 % là đọc nhầm partition "OK" thành 25–59, coi 59 là biên.

**Câu 8: b** (syllabus 4.2.2)

- Partition: ≤ 0 · 1–9 · 10–25 · ≥ 26; boundary value: 0, 1, 9, 10, 25, 26.
- 3-value theo từng biên: 0 {-1, 0, 1} · 1 {0, 1, 2} · 9 {8, 9, 10} · 10 {9, 10, 11} · 25 {24, 25, 26} · 26 {25, 26, 27}.
- Bỏ trùng: {-1, 0, 1, 2, 8, 9, 10, 11, 24, 25, 26, 27} → 12 coverage item.
- Đã có 1, 9, 10, 25 → cần thêm -1, 0, 2, 8, 11, 24, 26, 27 → **8** giá trị.
- a) sai: 2 (thêm 0 và 26) chỉ đủ cho 2-value.
- c) sai: 12 là tổng coverage item, quên trừ 4 giá trị đã test.
- d) sai: 14 = 6 × 3 − 4 là quên bỏ trùng giữa các biên kề nhau.

**Câu 9: a** (syllabus 4.2.2)

- Partition: {0.0} · {0.1..5.0} · {5.1..80.0} · {80.1, ...}; bước nhảy 0.1, không có giá trị âm.
- Boundary value: 0.0 (partition một phần tử, min = max), 0.1, 5.0, 5.1, 80.0, 80.1 → 6 giá trị, chính là tập tối thiểu cho 2-value.
- b) sai: thiếu biên 0.0 của partition "hủy giao dịch" và biên 80.1 của invalid partition.
- c) sai: dùng bước nhảy 1 thay cho 0.1; 1, 6, 81 không phải biên, còn thiếu 0.1, 5.1, 80.1.
- d) sai: đạt 100 % 2-value nhưng thừa các hàng xóm cùng partition (0.2, 4.9, 5.2, 79.9, 80.2), nên không tối thiểu.

**Câu 10: d** (syllabus 4.2.2)

- Partition: {..., 84} quạt tắt · {85, ...} quạt bật; 2-value: 84, 85; 3-value: 83, 84, 85, 86.
- d) 86: mong đợi quạt bật; code "temperature = 85" cho kết quả sai (không bằng 85) nên quạt tắt → lộ defect; 86 chỉ có trong 3-value.
- a) sai: 83 thuộc 3-value nhưng mong đợi quạt tắt và code cũng cho tắt, không lộ lỗi.
- b) và c) sai: 84 và 85 là giá trị của 2-value, và cả hai đều cho kết quả đúng với code lỗi.
- Đây là cùng ý với ví dụ của syllabus về điều kiện `≤` bị cài thành `=`, số liệu khác.

</details>

## Tự đánh giá

- **8–10 câu đúng**: qua, sang ngày 6.
- **6–7 câu đúng**: đọc lại mục lý thuyết của LO có câu sai (xem cột LO trong bảng đáp án), làm lại bài mẫu tương ứng.
- **Dưới 6 câu đúng**: học lại bước 3–5 của lộ trình ngay hôm nay trước khi sang ngày 6.
- Tick FL-4.1.1, FL-4.2.1, FL-4.2.2 trong [checklist 64 LO](../lo-trinh/checklist-64-lo.md) khi đạt từ 8/10.
- Ghi điểm và thời gian vào dòng ngày 5 của [tiến độ](../tien-do.md).
- Chép từng câu sai vào [sổ tay lỗi sai](../so-tay-loi-sai.md) (câu, mình chọn, đáp án đúng, vì sao sai, LO).

## Bẫy của chủ đề này

- **Đề chỉ hỏi valid partition**: đề mẫu A câu 20 chỉ yêu cầu phủ partition hợp lệ; đọc kỹ mẫu số trước khi đếm.
- **Each Choice có ràng buộc**: cũng ở đề mẫu A câu 20, có giá trị chỉ đi được với một giá trị của tham số kia, nên số test lớn hơn số partition của tập lớn nhất.
- **Partition không phải khoảng liền**: đề mẫu B câu 20 chia partition theo quy tắc "mỗi lần thứ 10", "mỗi lần thứ 20"; xếp giá trị theo cách hệ thống xử lý, không theo khoảng số.
- **2-value đếm biên của mọi partition**: đề mẫu C câu 21 có 4 boundary value; hàng xóm ở partition kề cũng chính là biên nên không cộng thêm.
- **Từ 2-value lên 3-value**: đề mẫu B câu 21 hỏi giá trị cần thêm, với miền giá trị bắt đầu từ 0 (không có hàng xóm âm).
- **Partition một phần tử**: đề mẫu A câu bổ sung A15 có partition chỉ gồm một giá trị, min = max, chỉ đếm một lần.
- **Phương án nhiễu nhóm kỹ thuật**: đề mẫu D câu 19 dùng "risk-based" như một nhóm kỹ thuật; syllabus chỉ có ba nhóm.
