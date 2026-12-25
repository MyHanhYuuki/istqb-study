# Ngày 6: decision table testing và state transition testing

Giáo án buổi 6: luyện hai kỹ thuật black-box dạng mô hình, dựng và đọc bảng quyết định, đọc sơ đồ / bảng trạng thái, tính coverage và số test tối thiểu.

- **Chứng chỉ**: CTFL v4.0.1
- **Chương**: 4
- **LO**: FL-4.2.3 (K3), FL-4.2.4 (K3)
- **Loại**: lý thuyết
- **Thời gian**: ≈ 120 phút
- **Số câu trong đề liên quan**: 2 / 40 (2 K3); ở cả 4 đề mẫu A–D là câu 22 và 23
- **Chuẩn bị**: [lý thuyết chương 4](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md), [công thức decision table](../on-tap-nhanh/cong-thuc.md#3-decision-table), [công thức state transition](../on-tap-nhanh/cong-thuc.md#4-state-transition), giấy nháp để vẽ bảng và sơ đồ

## Mục tiêu buổi học

Học xong bạn làm được:

- Dựng bảng quyết định đầy đủ từ đặc tả, loại cột không khả thi, thu gọn bằng "–" (FL-4.2.3, K3).
- Xếp test case vào cột, kể cả bảng extended-entry và giá trị đúng biên, rồi tính decision table coverage (FL-4.2.3, K3).
- Nhận ra contradiction (một tổ hợp khớp nhiều cột khác hành động) và omission (tổ hợp không khớp cột nào) (FL-4.2.3, K3).
- Đếm coverage item và tính all states, valid transitions, all transitions coverage từ sơ đồ hoặc state table (FL-4.2.4, K3).
- Tìm số test tối thiểu và loại chuỗi event không khả thi do guard condition hoặc trạng thái kết thúc (FL-4.2.4, K3).

## Lộ trình buổi học

| Bước | Việc làm | Thời gian | Link |
|---|---|---|---|
| 1 | Đọc lại sổ tay lỗi sai, nhất là câu sai của ngày 5 | 10 phút | [sổ tay lỗi sai](../so-tay-loi-sai.md) |
| 2 | FL-4.2.3: bố cục bảng, ký hiệu T / F / – / N/A, bảng đầy đủ, thu gọn, coverage, gap và contradiction | 25 phút | [FL-4.2.3](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#fl-423-k3-use-decision-table-testing-to-derive-test-cases--áp-dụng-bảng-quyết-định) |
| 3 | FL-4.2.4: nhãn `event [guard] / action`, state table, ba tiêu chí coverage, số test tối thiểu | 25 phút | [FL-4.2.4](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#fl-424-k3-use-state-transition-testing-to-derive-test-cases--áp-dụng-kiểm-thử-chuyển-trạng-thái) |
| 4 | Che lời giải, tự làm lại hai bài mẫu trên giấy rồi so | 20 phút | [Làm mẫu](#làm-mẫu) |
| 5 | Làm câu luyện 9–14 trong file lý thuyết chương 4 | 15 phút | [chương 4](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md) |
| 6 | Kiểm tra cuối buổi: 10 câu, bấm giờ 20 phút, chấm, đọc giải thích | 20 phút | [Kiểm tra cuối buổi](#kiểm-tra-cuối-buổi) |
| 7 | Cập nhật tiến độ, sổ tay lỗi sai, checklist LO | 5 phút | [Tự đánh giá](#tự-đánh-giá) |

## Điểm phải nhớ

| Ý | Nội dung | LO |
|---|---|---|
| Khi dùng decision table | Requirement có **tổ hợp điều kiện** dẫn tới hành động khác nhau (business rule) | FL-4.2.3 |
| Đọc bảng | Hàng là điều kiện và hành động; **mỗi cột là một rule** = một tổ hợp điều kiện duy nhất | FL-4.2.3 |
| Ký hiệu điều kiện | T thỏa · F không thỏa · "–" không ảnh hưởng kết quả · N/A không khả thi | FL-4.2.3 |
| Ký hiệu hành động | X là xảy ra · để trống là không xảy ra | FL-4.2.3 |
| Bảng đầy đủ | Limited-entry n điều kiện: 2ⁿ cột; extended-entry: tích số giá trị của từng điều kiện | FL-4.2.3 |
| Coverage item | Cột chứa tổ hợp điều kiện **khả thi**; coverage = cột đã chạy / tổng cột khả thi | FL-4.2.3 |
| Gap và contradiction | Tổ hợp không khớp cột nào là thiếu (omission); khớp nhiều cột **khác hành động** là mâu thuẫn | FL-4.2.3 |
| Điểm yếu | Số rule tăng theo hàm mũ; giảm bằng bảng thu gọn hoặc cách tiếp cận dựa trên rủi ro | FL-4.2.3 |
| Nhãn transition | `event [guard condition] / action`; guard, action có thể bỏ khi không có | FL-4.2.4 |
| State table | Hàng là trạng thái, cột là event (kèm guard); **ô trống là invalid transition** | FL-4.2.4 |
| Ba tiêu chí | All states (trạng thái) · valid transitions = 0-switch (transition hợp lệ) · all transitions (mọi ô của state table) | FL-4.2.4 |
| Quan hệ | 100 % all transitions ⇒ 100 % valid transitions ⇒ 100 % all states; valid transitions dùng phổ biến nhất | FL-4.2.4 |
| Defect masking | Mỗi test case chỉ thử **một** invalid transition | FL-4.2.4 |
| Số test tối thiểu | Đếm transition **không thể nằm chung một test**, thường là transition **đi vào** trạng thái kết thúc (diễn giải từ cách giải đề mẫu) | FL-4.2.4 |

Thứ tự tiêu chí state transition, từ yếu tới mạnh (syllabus 4.2.4):

```mermaid
flowchart LR
    A["All states: mọi trạng thái"] --> B["Valid transitions (0-switch): mọi transition hợp lệ"]
    B --> C["All transitions: hợp lệ + thử mọi invalid transition trong state table"]
```

- Mũi tên đọc là "yếu hơn": đạt 100 % tiêu chí bên phải thì đạt 100 % tiêu chí bên trái.

## Giải thích chi tiết

Mỗi chủ đề dưới đây là một cặp khái niệm hay ra đề của buổi hôm nay, đọc sau bảng "Điểm phải nhớ" và trước phần làm mẫu.

### Decision table testing và state transition testing khác nhau thế nào (FL-4.2.3, FL-4.2.4)

Theo syllabus CTFL v4.0.1 mục 4.2.3 và 4.2.4, hai kỹ thuật mô hình hóa hai kiểu requirement khác nhau:
- **Decision table testing** nói về **tổ hợp điều kiện** dẫn tới các kết quả khác nhau.
- **State transition testing** nói về hành vi phụ thuộc **trạng thái hiện tại** và **event** xảy ra.

| | **Decision table testing** | **State transition testing** |
|---|---|---|
| Ý chính | Kiểm phần cài đặt của requirement chỉ ra tổ hợp điều kiện nào cho kết quả nào | Mô hình hành vi hệ thống bằng các trạng thái và transition hợp lệ; transition do event kích hoạt, có thể kèm guard condition |
| Vấn đề nằm ở | Logic phức tạp như business rule; tổ hợp bị bỏ sót, gap, contradiction trong requirement | Cùng một event cho kết quả khác nhau tùy trạng thái đang ở (diễn giải) |
| Cách xử lý / dùng khi nào theo syllabus | Mỗi cột (rule) khả thi là một coverage item; một test case là một tổ hợp điều kiện | Test case thường là một **chuỗi event**, một test thường phủ nhiều transition; ba tiêu chí: all states, valid transitions, all transitions |
| Ngoại lệ / lưu ý syllabus nêu | Số rule tăng theo hàm mũ khi nhiều điều kiện; giảm bằng bảng thu gọn hoặc cách tiếp cận dựa trên rủi ro | Có nhiều tiêu chí coverage, syllabus chỉ xét ba; all transitions nên là yêu cầu tối thiểu cho phần mềm mission-critical và safety-critical |
| Nguồn gốc / ví dụ syllabus dẫn | Ký hiệu T, F, "–", N/A cho điều kiện; X và ô trống cho hành động | Nhãn transition `event [guard condition] / action` |

**Ví dụ để phân biệt:**
- Phí bảo hiểm xe phụ thuộc ba điều kiện: tài xế dưới 25 tuổi, có tai nạn trong 3 năm, xe trên 10 năm → đó là **decision table testing**.
- Máy bán vé tự động: đang chờ tiền, đủ tiền, đang in vé; nút "Hủy" có tác dụng lúc chờ tiền nhưng bị bỏ qua lúc đang in → đó là **state transition testing**.
- Cách nhớ (diễn giải): decision table hỏi "**những điều kiện nào** cùng đúng?"; state transition hỏi "**đang ở đâu** và **chuyện gì vừa xảy ra**?".

**Mẹo nhận ra trong đề thi:**
- Đề nói "conditions", "actions", "rules", "combinations", bảng T / F → **decision table**.
- Đề nói "state", "event", "guard", "transition", "sequence of events", "starts in state …" → **state transition**.
- **Bẫy:** ở cả 4 đề mẫu, câu 22 là decision table và câu 23 là state transition; đề mẫu D câu 23 cho một **bảng** nhưng hàng là state, cột là event, nên đó là state table, không phải decision table.
- **Bẫy:** đề mẫu B câu 23 có biến đếm N với guard condition ngay trên nhãn transition; guard là một phần của transition, không biến bài thành decision table.

Nguồn: Syllabus CTFL v4.0.1, mục 4.2.3, 4.2.4; đề mẫu B câu 23, D câu 23.

### Limited-entry và extended-entry decision table khác nhau thế nào (FL-4.2.3)

Theo syllabus CTFL v4.0.1 mục 4.2.3, hai dạng bảng khác nhau ở kiểu giá trị trong ô:
- **Limited-entry** nói về bảng mà mọi giá trị điều kiện và hành động là **Boolean** (T / F).
- **Extended-entry** nói về bảng mà một số hoặc mọi điều kiện, hành động nhận **nhiều giá trị**.

| | **Limited-entry** | **Extended-entry** |
|---|---|---|
| Ý chính | Mọi giá trị là T hoặc F, trừ ô không ảnh hưởng ("–") và ô không khả thi (N/A) | Điều kiện, hành động có thể là khoảng số, equivalence partition, giá trị rời rạc |
| Vấn đề nằm ở (số cột bảng đầy đủ) | n điều kiện cho 2ⁿ cột (diễn giải từ "mọi tổ hợp") | Tích số giá trị của từng điều kiện (diễn giải) |
| Cách xử lý / dùng khi nào theo syllabus | Điều kiện dạng có / không (diễn giải) | Điều kiện dạng khoảng số, equivalence partition, giá trị rời rạc |
| Ngoại lệ / lưu ý syllabus nêu | Coverage của hai dạng tính giống nhau: cột khả thi đã chạy / tổng cột khả thi | Như cột bên trái; trước khi đếm phải xếp giá trị test vào đúng khoảng (diễn giải) |
| Nguồn gốc / ví dụ syllabus dẫn | syllabus không nêu ví dụ cụ thể | syllabus không nêu ví dụ cụ thể |

**Ví dụ để phân biệt:**
- Điều kiện "Là thành viên?" (T / F) và "Đơn từ 500 nghìn?" (T / F) → bảng **limited-entry**, đầy đủ 4 cột.
- Điều kiện "Hạng thành viên" (Thường, Bạc, Vàng) và "Giá trị đơn" (dưới 500 nghìn, từ 500 nghìn) → bảng **extended-entry**, đầy đủ 3 × 2 = 6 cột.
- Khách hạng Bạc, đơn đúng 500 nghìn rơi vào cột (Bạc, từ 500 nghìn); giá trị đúng biên quyết định test phủ cột nào.

**Mẹo nhận ra trong đề thi:**
- Bảng toàn T / F → **limited-entry**.
- Ô điều kiện ghi khoảng ("0-18", "> 65") hoặc tên nhóm → **extended-entry**.
- **Bẫy:** đề mẫu D câu 22 có tuổi 0–18, 19–65, > 65 và kinh nghiệm 0–4, > 4; người 65 tuổi thuộc 19–65, người 66 tuổi thuộc > 65; xếp từng test có sẵn vào đúng cột rồi mới biết test nào phủ cột mới.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** Bẫy: không dùng công thức 2ⁿ cho bảng extended-entry.

Nguồn: Syllabus CTFL v4.0.1, mục 4.2.3; đề mẫu D câu 22.

### Ký hiệu "–" và N/A khác nhau thế nào (FL-4.2.3)

Theo syllabus CTFL v4.0.1 mục 4.2.3, hai ký hiệu đều làm một điều kiện "không có T / F" nhưng vì hai lý do khác nhau:
- **"–"** nói về điều kiện **không ảnh hưởng** kết quả (irrelevant).
- **N/A** nói về điều kiện **không khả thi** cho rule đó (infeasible).

| | **"–" (irrelevant)** | **N/A (infeasible)** |
|---|---|---|
| Ý chính | Điều kiện đúng hay sai đều dẫn tới cùng hành động | Tổ hợp chứa giá trị này không thể xảy ra |
| Vấn đề nằm ở | Các cột chỉ khác nhau ở điều kiện không ảnh hưởng thì gộp được | Cột mô tả tình huống không có thật |
| Cách xử lý / dùng khi nào theo syllabus | **Minimize**: gộp các cột thành một cột, điều kiện đó ghi "–" | **Simplify**: xóa cột chứa tổ hợp không khả thi |
| Ngoại lệ / lưu ý syllabus nêu | Thuật toán thu gọn bảng nằm ngoài phạm vi syllabus; cột đã gộp vẫn là một coverage item (diễn giải) | Cột không khả thi không phải coverage item; coverage = cột đã chạy / tổng cột **khả thi** |
| Nguồn gốc / ví dụ syllabus dẫn | syllabus không nêu ví dụ cụ thể | syllabus không nêu ví dụ cụ thể |

**Ví dụ để phân biệt:**
- Điều kiện "Tài khoản bị khóa?" và "Mật khẩu đúng?": tài khoản bị khóa thì luôn từ chối dù mật khẩu đúng hay sai, nên hai cột gộp thành (T, –) → đó là **"–"**.
- Điều kiện "Tuổi dưới 18?" và "Tuổi trên 65?": tổ hợp (T, T) không thể xảy ra → đó là **N/A**, cột bị xóa.

**Mẹo nhận ra trong đề thi:**
- Đề nói "irrelevant", "does not affect the outcome", "merged", "minimized" → **"–"**.
- Đề nói "infeasible", "impossible situation", "cannot occur", "feasible columns" → **N/A**, cột bị loại khỏi mẫu số.
- **Bẫy:** đề mẫu A câu 22 hỏi rule nào mô tả tình huống không thể xảy ra; cột đáp án có hành động trái mô tả tính năng (người không phải thành viên vẫn được tặng áo), nên phải đối chiếu mô tả chứ không chỉ nhìn tổ hợp T / F.
- **Bẫy:** câu 5 cuối bài cho bảng đầy đủ 4 điều kiện (16 cột) có 4 cột không khả thi; mẫu số là 12, và số test đã chạy không thay cho số cột đã phủ.

Nguồn: Syllabus CTFL v4.0.1, mục 4.2.3; đề mẫu A câu 22.

### Omission và contradiction khác nhau thế nào (FL-4.2.3)

Theo syllabus CTFL v4.0.1 mục 4.2.3, decision table giúp tìm **gap** hoặc **contradiction** trong requirement; hai lỗi này ngược nhau:
- **Omission (gap)** nói về tổ hợp điều kiện **không khớp rule nào**: requirement không nói phải làm gì.
- **Contradiction** nói về tổ hợp **khớp nhiều rule có hành động khác nhau**: requirement nói hai điều trái ngược.

| | **Omission (gap)** | **Contradiction** |
|---|---|---|
| Ý chính | Có tổ hợp không được rule nào xử lý | Có tổ hợp bị hai rule trở lên xử lý theo hai cách khác nhau |
| Vấn đề nằm ở | Requirement thiếu | Requirement mâu thuẫn |
| Cách xử lý / dùng khi nào theo syllabus | Bảng đầy đủ liệt kê mọi tổ hợp nên lộ ra tổ hợp chưa có rule | Như bên trái: đặt các rule cạnh nhau thì lộ ra chỗ trùng mà khác hành động |
| Ngoại lệ / lưu ý syllabus nêu | Syllabus chỉ nêu "gaps or contradictions", định nghĩa chi tiết ở hai cột này là diễn giải | Tổ hợp khớp nhiều rule **cùng** hành động thì chỉ là trùng lặp, chưa phải mâu thuẫn (diễn giải) |
| Nguồn gốc / ví dụ syllabus dẫn | syllabus không nêu ví dụ cụ thể | syllabus không nêu ví dụ cụ thể |

**Ví dụ để phân biệt (rule tự đặt cho phí ship):**
- R1: khách VIP = T, đơn từ 1 triệu = "–" → miễn phí ship.
- R2: khách VIP = "–", đơn từ 1 triệu = T → phí ship 15 nghìn.
- Tổ hợp (VIP = T, đơn từ 1 triệu = T) khớp cả R1 lẫn R2 với hai mức phí khác nhau → đó là **contradiction**.
- Tổ hợp (VIP = F, đơn từ 1 triệu = F) không khớp rule nào → đó là **omission**.

**Mẹo nhận ra trong đề thi:**
- Đề hỏi "contradictory rules", "inconsistent" → tìm test data khớp **từ hai rule trở lên** có hành động khác nhau.
- Đề hỏi "missing rule", "not covered by any rule", "incomplete" → tìm tổ hợp **không khớp** rule nào.
- **Bẫy:** đề mẫu C câu 22 có phương án là tổ hợp không khớp rule nào; đó là thiếu rule, không chứng minh mâu thuẫn; đáp án là tổ hợp rơi đồng thời vào hai rule có hành động khác nhau.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** Bẫy: dấu "–" làm một rule khớp nhiều tổ hợp; muốn tìm mâu thuẫn, mở "–" thành cả T lẫn F rồi so từng cặp rule.

Nguồn: Syllabus CTFL v4.0.1, mục 4.2.3; đề mẫu C câu 22.

### State diagram và state table khác nhau thế nào (FL-4.2.4)

Theo syllabus CTFL v4.0.1 mục 4.2.4, hai mô hình **tương đương** nhưng cho thấy những thứ khác nhau:
- **State diagram** nói về các trạng thái và **transition hợp lệ**, vẽ bằng mũi tên.
- **State table** nói về mọi cặp (trạng thái, event) dưới dạng bảng, kể cả **invalid transition** (ô trống).

| | **State diagram** | **State table** |
|---|---|---|
| Ý chính | Sơ đồ trạng thái và transition hợp lệ | Hàng là state, cột là event (kèm guard nếu có), ô chứa state đích và action nếu có |
| Vấn đề nằm ở (thấy được gì) | Chỉ thấy transition hợp lệ | Thấy rõ invalid transition: ô trống |
| Cách xử lý / dùng khi nào theo syllabus | Đọc chuỗi event, đếm state và valid transition | Cần cho all transitions coverage: mẫu số là mọi ô, hợp lệ lẫn không hợp lệ |
| Ngoại lệ / lưu ý syllabus nêu | Guard condition và action có thể bỏ khi không có hoặc không liên quan | Hai mô hình tương đương; khác biệt là state table hiển thị invalid transition |
| Nguồn gốc / ví dụ syllabus dẫn | Nhãn `event [guard condition] / action` | syllabus không nêu ví dụ cụ thể |

**Ví dụ để phân biệt (đèn bàn, tự đặt):**
- Sơ đồ: Tắt –bấm→ Yếu, Yếu –bấm→ Mạnh, Mạnh –bấm→ Tắt, Yếu –giữ→ Tắt, Mạnh –giữ→ Tắt; đếm được 5 mũi tên → **state diagram** cho 5 valid transition.
- Bảng 3 state × 2 event = 6 ô, trong đó ô (Tắt, giữ) trống → **state table** cho thêm 1 invalid transition.

**Mẹo nhận ra trong đề thi:**
- Đề vẽ sơ đồ và hỏi valid transitions → **đếm mũi tên**.
- Đề hỏi all transitions → tự dựng **state table**: số ô = số state × số cột event (diễn giải), trừ đi ô hợp lệ là ra số invalid transition.
- **Bẫy:** đề mẫu D câu 23 cho state table 4 state × 5 event nhưng hỏi valid transitions coverage; chỉ đếm ô có state đích, ô trống không thuộc mẫu số.

Nguồn: Syllabus CTFL v4.0.1, mục 4.2.4; đề mẫu D câu 23.

### All states, valid transitions và all transitions khác nhau thế nào (FL-4.2.4)

Theo syllabus CTFL v4.0.1 mục 4.2.4, ba tiêu chí khác nhau ở coverage item:
- **All states** nói về **trạng thái**.
- **Valid transitions** (0-switch) nói về **từng transition hợp lệ**.
- **All transitions** nói về **mọi transition trong state table**, hợp lệ lẫn không hợp lệ.

| | **All states** | **Valid transitions (0-switch)** | **All transitions** |
|---|---|---|---|
| Ý chính | Mọi state được đi qua | Mọi valid transition được chạy | Mọi valid transition được chạy và mọi invalid transition được **thử** |
| Vấn đề nằm ở (mẫu số) | Tổng số state | Tổng số valid transition | Tổng valid và invalid transition |
| Cách xử lý / dùng khi nào theo syllabus | Yếu nhất: thường đạt được mà không cần chạy hết transition | Phổ biến nhất | Nên là yêu cầu tối thiểu cho phần mềm mission-critical và safety-critical |
| Ngoại lệ / lưu ý syllabus nêu | Đạt 100 % valid transitions thì đạt 100 % all states | Đạt 100 % all transitions thì đạt 100 % valid transitions và all states | Mỗi test case chỉ thử **một** invalid transition để tránh defect masking (một defect che mất defect khác) |
| Nguồn gốc / ví dụ syllabus dẫn | syllabus không nêu ví dụ cụ thể | Tên khác: 0-switch coverage | syllabus không nêu ví dụ cụ thể |

**Ví dụ để phân biệt (đèn bàn ở chủ đề trên, mọi test bắt đầu ở Tắt):**
- Test "bấm, bấm, bấm" đi Tắt → Yếu → Mạnh → Tắt: 3/3 state → 100 % **all states**, nhưng chỉ 3/5 = 60 % **valid transitions**.
- Test "bấm, giữ, bấm, bấm, giữ, bấm, bấm, bấm" chạy đủ 5 transition hợp lệ → 100 % **valid transitions** chỉ với một test, vì sơ đồ không có trạng thái kết thúc.
- Thêm test riêng thử "giữ" ở trạng thái Tắt → 6/6 ô = 100 % **all transitions**.

**Mẹo nhận ra trong đề thi:**
- Đề nói "every state visited" → **all states**.
- Đề nói "every valid transition", "0-switch" → **valid transitions**.
- Đề nói "invalid transitions attempted", "all cells of the state table", "safety-critical" → **all transitions**.
- **Bẫy:** đề mẫu B câu 23 có chuỗi gọi "Add" khi hệ thống đã ở FULL, nơi không có valid transition nào cho event đó; theo giải thích đề, từ chỗ đó chuỗi không khả thi, các transition phía sau không được tính.
- **Bẫy:** đề mẫu A câu 23 và C câu 23 hỏi số test tối thiểu cho valid transitions; tìm nhóm transition không thể nằm chung một test (vd hai nhánh rẽ từ cùng một state mà không quay lại được, hay hai transition cùng đi vào trạng thái kết thúc), nhóm đó cho số test tối thiểu, rồi kiểm các transition còn lại ghép được vào các test ấy; không đếm state.
- **Bẫy:** đáp án gom hai invalid transition vào một test có thể vẫn "phủ" về mặt con số nhưng trái khuyến nghị tránh defect masking.

Nguồn: Syllabus CTFL v4.0.1, mục 4.2.4; đề mẫu A câu 23, B câu 23, C câu 23.

## Làm mẫu

Hai bài với đặc tả tự đặt, khác ví dụ trong file lý thuyết.

### Bài 1: decision table, duyệt thẻ tín dụng (FL-4.2.3)

**Đặc tả**:

- Khách có nợ xấu: từ chối, bất kể thu nhập.
- Không nợ xấu, thu nhập từ 30 triệu / tháng: hạn mức 100 triệu.
- Không nợ xấu, thu nhập từ 10 đến dưới 30 triệu: hạn mức 20 triệu.
- Không nợ xấu, thu nhập dưới 10 triệu: chuyển thẩm định thủ công.

Bước 1, chọn điều kiện và hành động:

- C1: Có nợ xấu? · C2: Thu nhập ≥ 10 triệu? · C3: Thu nhập ≥ 30 triệu?
- A1: Từ chối · A2: Hạn mức 100 triệu · A3: Hạn mức 20 triệu · A4: Thẩm định thủ công.

Bước 2, bảng đầy đủ: 3 điều kiện Boolean → 2³ = 8 cột.

| | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
|---|---|---|---|---|---|---|---|---|
| C1: Có nợ xấu | T | T | T | T | F | F | F | F |
| C2: Thu nhập ≥ 10 triệu | T | T | F | F | T | T | F | F |
| C3: Thu nhập ≥ 30 triệu | T | F | T | F | T | F | T | F |
| A1: Từ chối | X | X | N/A | X | | | N/A | |
| A2: Hạn mức 100 triệu | | | N/A | | X | | N/A | |
| A3: Hạn mức 20 triệu | | | N/A | | | X | N/A | |
| A4: Thẩm định thủ công | | | N/A | | | | N/A | X |

Bước 3, loại cột không khả thi:

- R3 và R7 cần thu nhập vừa dưới 10 triệu vừa từ 30 triệu: không thể xảy ra.
- Còn **6 cột khả thi**: R1, R2, R4, R5, R6, R8.

Bước 4, thu gọn:

- R1, R2, R4 cùng hành động "Từ chối", C2 và C3 không ảnh hưởng → gộp thành một cột, C2 = C3 = "–".
- Ở cột "Thẩm định thủ công", C3 ghi "–" vì khi C2 = F thì C3 luôn là F.

| | M1 | M2 | M3 | M4 |
|---|---|---|---|---|
| C1: Có nợ xấu | T | F | F | F |
| C2: Thu nhập ≥ 10 triệu | – | T | T | F |
| C3: Thu nhập ≥ 30 triệu | – | T | F | – |
| Hành động | Từ chối | Hạn mức 100 triệu | Hạn mức 20 triệu | Thẩm định thủ công |

Bước 5, xếp bộ test có sẵn vào cột (chú ý giá trị đúng biên):

| Test case | Dữ liệu | T/F của C1, C2, C3 | Cột bảng đầy đủ | Cột bảng thu gọn |
|---|---|---|---|---|
| TC1 | Không nợ xấu, 45 triệu | F, T, T | R5 | M2 |
| TC2 | Có nợ xấu, 50 triệu | T, T, T | R1 | M1 |
| TC3 | Không nợ xấu, đúng 10 triệu | F, T, F | R6 | M3 |
| TC4 | Có nợ xấu, 5 triệu | T, F, F | R4 | M1 |

Bước 6, tính coverage trên từng bảng:

- Bảng thu gọn: M1, M2, M3 → 3 / 4 = **75 %**; TC4 trùng cột M1 với TC2 nên không tăng coverage; thiếu M4 (ví dụ không nợ xấu, 8 triệu).
- Bảng đầy đủ đã bỏ cột không khả thi: R1, R4, R5, R6 → 4 / 6 = **66,7 %**; thiếu R2 (có nợ xấu, 10 đến dưới 30 triệu) và R8.
- Cùng một bộ test, hai con số khác nhau: luôn tính trên **đúng bảng đề cho**.

Bước 7, dùng bảng để soát requirement:

- **Contradiction**: BA thêm rule "Khách VIP luôn được hạn mức 100 triệu" (các điều kiện khác "–"); khách VIP có nợ xấu khớp cả M1 (Từ chối) và rule mới (100 triệu) → hai hành động khác nhau.
- **Omission**: nếu đặc tả quên dòng "dưới 10 triệu", tổ hợp (F, F, –) không khớp cột nào; hệ thống không có hành động được đặc tả.

### Bài 2: state transition, tài khoản người dùng (FL-4.2.4)

**Đặc tả**: mọi test bắt đầu ở "Chờ kích hoạt".

| # | Từ trạng thái | Nhãn transition | Tới trạng thái |
|---|---|---|---|
| T1 | Chờ kích hoạt | kichHoat [mã còn hạn] | Hoạt động |
| T2 | Chờ kích hoạt | hetHan / xóa dữ liệu đăng ký | Đã đóng |
| T3 | Hoạt động | khoa / gửi email cảnh báo | Tạm khóa |
| T4 | Tạm khóa | moKhoa | Hoạt động |
| T5 | Hoạt động | dong | Đã đóng |
| T6 | Tạm khóa | dong | Đã đóng |

```mermaid
stateDiagram-v2
    state "Chờ kích hoạt" as Cho
    state "Hoạt động" as HoatDong
    state "Tạm khóa" as TamKhoa
    state "Đã đóng" as DaDong
    [*] --> Cho
    Cho --> HoatDong : T1 kichHoat [mã còn hạn]
    Cho --> DaDong : T2 hetHan / xóa dữ liệu đăng ký
    HoatDong --> TamKhoa : T3 khoa / gửi email cảnh báo
    TamKhoa --> HoatDong : T4 moKhoa
    HoatDong --> DaDong : T5 dong
    TamKhoa --> DaDong : T6 dong
    DaDong --> [*]
```

Bước 1, đếm coverage item:

- Trạng thái: 4.
- Transition hợp lệ: 6; "dong" xuất phát từ hai trạng thái nên là **hai** transition (T5, T6).
- State table: 4 trạng thái × 5 event = 20 ô; 6 ô hợp lệ, **14 ô trống** là invalid transition → all transitions có 20 coverage item.

| Trạng thái | kichHoat | hetHan | khoa | moKhoa | dong |
|---|---|---|---|---|---|
| Chờ kích hoạt | Hoạt động [mã còn hạn] | Đã đóng | | | |
| Hoạt động | | | Tạm khóa | | Đã đóng |
| Tạm khóa | | | | Hoạt động | Đã đóng |
| Đã đóng | | | | | |

Bước 2, all states coverage:

- Một test đủ: kichHoat, khoa, dong → Chờ kích hoạt → Hoạt động → Tạm khóa → Đã đóng → 4 / 4 = **100 %**.
- Cùng test đó chỉ phủ T1, T3, T6 → valid transitions 3 / 6 = **50 %**: minh họa all states yếu hơn valid transitions.

Bước 3, valid transitions coverage, số test tối thiểu:

- "Đã đóng" là trạng thái kết thúc, không có transition đi ra; các transition đi vào nó là T2, T5, T6.
- Mỗi test chỉ đi vào "Đã đóng" một lần → T2, T5, T6 phải nằm ở ba test khác nhau → cần ít nhất **3 test**.
- Ba test là đủ, vì T4 quay về "Hoạt động" nên gom được vào một test:

| Test case | Chuỗi event | Transition phủ |
|---|---|---|
| TC1 | hetHan | T2 |
| TC2 | kichHoat, khoa, moKhoa, dong | T1, T3, T4, T5 |
| TC3 | kichHoat, khoa, dong | T1, T3, T6 |

- Valid transitions: 6 / 6 = **100 %**, kéo theo all states 100 %.
- Chỉ có **một** trạng thái kết thúc nhưng cần **ba** test: đếm transition đi vào, không đếm trạng thái kết thúc.

Bước 4, all transitions coverage:

- Thêm TC4: ở "Chờ kích hoạt" gửi event khoa, mong đợi bị từ chối và vẫn ở "Chờ kích hoạt" (thử 1 invalid transition).
- TC1–TC4: (6 hợp lệ + 1 không hợp lệ) / 20 = 7 / 20 = **35 %**.
- Muốn 100 % phải thử đủ 14 invalid transition, mỗi test case chỉ thử một cái để tránh defect masking.

Bước 5, kiểm tra chuỗi event có khả thi không:

- "kichHoat, dong, moKhoa": sau dong đã ở "Đã đóng", không có transition moKhoa đi ra → không khả thi.
- "kichHoat" khi mã đã hết hạn: guard [mã còn hạn] sai, T1 không xảy ra, tài khoản vẫn ở "Chờ kích hoạt".

## Kiểm tra cuối buổi

Làm trong 20 phút, không xem lời giải. Cả hai LO của ngày đều K3: 5 câu decision table, 5 câu state transition, phần lớn là bài tính.

**Câu 1** · K3 · FL-4.2.3

A courier company selects the delivery option with the following decision table. The parcel weight is measured in kilograms with one decimal place.<br>
*Một công ty chuyển phát chọn phương án giao hàng theo decision table sau. Cân nặng bưu kiện được đo bằng kilogam với một chữ số thập phân.*

| | R1 | R2 | R3 | R4 | R5 |
|---|---|---|---|---|---|
| C1: Parcel weight | ≤ 5.0 kg | ≤ 5.0 kg | ≤ 5.0 kg | 5.1–20.0 kg | > 20.0 kg |
| C2: Destination | Domestic | Domestic | International | – | – |
| C3: Express delivery requested? | T | F | – | – | – |
| A1: Delivery option | Same-day courier | Standard post | Air mail | Van | Freight |

The following test cases have been executed:<br>
*Các test case sau đã được thực thi:*

| Test case | Weight | Destination | Express requested |
|---|---|---|---|
| TC1 | 3.0 kg | Domestic | Yes |
| TC2 | 5.0 kg | International | No |
| TC3 | 5.1 kg | Domestic | Yes |
| TC4 | 20.0 kg | International | Yes |
| TC5 | 25.0 kg | Domestic | No |

What decision table coverage do these test cases achieve?<br>
*Các test case này đạt decision table coverage bao nhiêu?*

a) 20%<br>
*20%*

b) 60%<br>
*60%*

c) 80%<br>
*80%*

d) 100%<br>
*100%*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · FL-4.2.3

Place each test in a column ("–" matches any value):<br>
*Xếp từng test vào cột ("–" khớp mọi giá trị):*

TC1: ≤ 5.0, Domestic, Express → R1.<br>
*TC1: ≤ 5.0, Domestic, Express → R1.*

TC2: 5.0 still belongs to "≤ 5.0", International → R3.<br>
*TC2: 5.0 vẫn thuộc "≤ 5.0", International → R3.*

TC3: 5.1 belongs to "5.1–20.0" → R4.<br>
*TC3: 5.1 thuộc "5.1–20.0" → R4.*

TC4: 20.0 belongs to "5.1–20.0" → R4 (same as TC3).<br>
*TC4: 20.0 thuộc "5.1–20.0" → R4 (trùng TC3).*

TC5: 25.0 belongs to "> 20.0" → R5.<br>
*TC5: 25.0 thuộc "> 20.0" → R5.*

Columns covered: R1, R3, R4, R5 → 4 / 5 = **80 %**; R2 is missing.<br>
*Cột đã chạm: R1, R3, R4, R5 → 4 / 5 = **80 %**; thiếu R2.*

a) is wrong: 1 / 5 = 20 % treats "–" as "cannot match", so only TC1 fits R1.<br>
*a) sai: 1 / 5 = 20 % là coi "–" như "không khớp được", nên chỉ TC1 vào được R1.*

b) is wrong: 3 / 5 = 60 % misreads 5.0 kg as belonging to 5.1–20.0 and places TC2 in R4.<br>
*b) sai: 3 / 5 = 60 % là đọc nhầm 5.0 kg thuộc khoảng 5.1–20.0, xếp TC2 vào R4.*

d) is wrong: 5 / 5 counts tests, not columns; TC3 and TC4 are in the same column.<br>
*d) sai: 5 / 5 là đếm số test, không đếm cột; TC3 và TC4 cùng cột.*

Nguồn: CTFL v4.0.1, mục 4.2.3
</details>

**Câu 2** · K3 · FL-4.2.3

A zoo calculates the ticket price using four conditions:<br>
*Một sở thú tính giá vé dựa trên bốn điều kiện:*

- C1: Is the visitor younger than 12?<br>
  *C1: Khách có dưới 12 tuổi không?*

- C2: Is the visitor 65 or older?<br>
  *C2: Khách có từ 65 tuổi trở lên không?*

- C3: Does the visitor hold an annual pass?<br>
  *C3: Khách có vé năm (annual pass) không?*

- C4: Is the visit on a weekend?<br>
  *C4: Chuyến tham quan có vào cuối tuần không?*

A full decision table is created, and then the columns containing infeasible combinations of conditions are removed.<br>
*Một decision table đầy đủ được lập, sau đó các cột chứa tổ hợp điều kiện không khả thi bị loại bỏ.*

How many coverage items does the resulting decision table have?<br>
*Decision table thu được có bao nhiêu coverage item?*

a) 8<br>
*8*

b) 12<br>
*12*

c) 14<br>
*14*

d) 16<br>
*16*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · FL-4.2.3

Full table: 4 Boolean conditions → 2⁴ = 16 columns.<br>
*Bảng đầy đủ: 4 điều kiện Boolean → 2⁴ = 16 cột.*

Infeasible: younger than 12 and 65 or older at the same time (C1 = T and C2 = T), with the 2 × 2 = 4 combinations of C3 and C4 → 4 columns.<br>
*Không khả thi: vừa dưới 12 tuổi vừa từ 65 tuổi (C1 = T và C2 = T), với 2 × 2 = 4 tổ hợp của C3, C4 → 4 cột.*

Coverage items = feasible columns = 16 − 4 = **12**.<br>
*Coverage item = cột khả thi = 16 − 4 = **12**.*

a) is wrong: 8 = 2³ merges the two age conditions into one; the question gives 4 separate conditions.<br>
*a) sai: 8 = 2³ là gộp hai điều kiện tuổi thành một; đề cho 4 điều kiện riêng.*

c) is wrong: 14 removes only 2 columns and forgets that the infeasible combination repeats for every value of C3 and C4.<br>
*c) sai: 14 là chỉ bỏ 2 cột, quên rằng tổ hợp không khả thi lặp lại với mọi giá trị của C3 và C4.*

d) is wrong: 16 is the full table before removing infeasible columns.<br>
*d) sai: 16 là bảng đầy đủ, chưa bỏ cột không khả thi.*

Nguồn: CTFL v4.0.1, mục 4.2.3
</details>

**Câu 3** · K3 · FL-4.2.3

An online learning platform decides on course refunds with the following decision table:<br>
*Một nền tảng học trực tuyến quyết định hoàn tiền khóa học theo decision table sau:*

| | R1 | R2 | R3 | R4 |
|---|---|---|---|---|
| C1: Refund requested within 14 days of purchase? | T | T | F | – |
| C2: Less than 30% of the content viewed? | T | F | F | F |
| C3: Course bought with a discount coupon? | – | F | – | T |
| A1: Refund | Full | 50% | None | 50% |

Which of the following statements about this decision table is TRUE?<br>
*Phát biểu nào sau đây về decision table này là ĐÚNG?*

a) A request made after 20 days, with 50% of the content viewed, for a course bought with a coupon, matches two rules with different actions<br>
*Một yêu cầu gửi sau 20 ngày, đã xem 50% nội dung, cho khóa học mua bằng mã giảm giá, khớp hai rule với hai hành động khác nhau*

b) A request made within 14 days, with 50% of the content viewed, for a course bought with a coupon, is not covered by any rule<br>
*Một yêu cầu gửi trong vòng 14 ngày, đã xem 50% nội dung, cho khóa học mua bằng mã giảm giá, không được rule nào bao phủ*

c) A request made after 20 days, with 10% of the content viewed, for a course bought without a coupon, matches two rules with different actions<br>
*Một yêu cầu gửi sau 20 ngày, đã xem 10% nội dung, cho khóa học mua không dùng mã giảm giá, khớp hai rule với hai hành động khác nhau*

d) A request made within 14 days, with 10% of the content viewed, for a course bought with a coupon, matches two rules with different actions<br>
*Một yêu cầu gửi trong vòng 14 ngày, đã xem 10% nội dung, cho khóa học mua bằng mã giảm giá, khớp hai rule với hai hành động khác nhau*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K3 · FL-4.2.3

Write the T/F values and check each column; "–" matches any value:<br>
*Viết T/F rồi dò từng cột, "–" khớp mọi giá trị:*

a) (F, F, T): matches R3 (None) and R4 (50 %) → two different actions → a **contradiction**.<br>
*a) (F, F, T): khớp R3 (None) và R4 (50 %) → hai hành động khác nhau → **contradiction**.*

b) (T, F, T): R2 needs C3 = F, so it does not match; R4 matches (C1 "–", C2 F, C3 T) → there is a rule, nothing is missing.<br>
*b) (T, F, T): R2 cần C3 = F nên không khớp; R4 khớp (C1 "–", C2 F, C3 T) → có rule, không phải thiếu.*

c) (F, T, F): R3 and R4 both need C2 = F, R1 and R2 need C1 = T → no column matches; this is an **omission**, not a contradiction.<br>
*c) (F, T, F): R3 và R4 đều cần C2 = F, R1 và R2 cần C1 = T → không khớp cột nào; đây là **omission**, không phải contradiction.*

d) (T, T, T): matches only R1.<br>
*d) (T, T, T): chỉ khớp R1.*

Tip: for a column with "–", replace "–" with each value and check whether that combination falls into another column with a different action.<br>
*Mẹo: với cột có "–", thay "–" bằng từng giá trị rồi xem tổ hợp đó có rơi vào cột khác với hành động khác không.*

Nguồn: CTFL v4.0.1, mục 4.2.3
</details>

**Câu 4** · K3 · FL-4.2.3

A phone shop calculates the trade-in value of a used phone with the following decision table. The device age is given in whole years.<br>
*Một cửa hàng điện thoại tính giá trị thu cũ của một điện thoại đã dùng theo decision table sau. Tuổi thiết bị tính bằng số năm nguyên.*

| | R1 | R2 | R3 | R4 | R5 |
|---|---|---|---|---|---|
| C1: Device age | 0–1 years | 0–1 years | 2–4 years | 2–4 years | 5 years or more |
| C2: Screen damaged? | F | T | F | T | – |
| A1: Trade-in value | 60% | 30% | 40% | 10% | 0% |

The following test cases have been executed:<br>
*Các test case sau đã được thực thi:*

- TC1: 1 year old, screen not damaged<br>
  *TC1: 1 năm tuổi, màn hình không vỡ*

- TC2: 4 years old, screen damaged<br>
  *TC2: 4 năm tuổi, màn hình vỡ*

- TC3: 6 years old, screen damaged<br>
  *TC3: 6 năm tuổi, màn hình vỡ*

Which TWO additional test cases would EACH increase the decision table coverage?<br>
*HAI test case bổ sung nào mà MỖI test case đều làm tăng decision table coverage?*

a) 0 years old, screen not damaged<br>
*0 năm tuổi, màn hình không vỡ*

b) 2 years old, screen not damaged<br>
*2 năm tuổi, màn hình không vỡ*

c) 4 years old, screen damaged<br>
*4 năm tuổi, màn hình vỡ*

d) 1 year old, screen damaged<br>
*1 năm tuổi, màn hình vỡ*

e) 5 years old, screen not damaged<br>
*5 năm tuổi, màn hình không vỡ*

Select TWO options.<br>
*Chọn HAI đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b, d** · K3 · FL-4.2.3

Columns covered: TC1 → R1, TC2 → R4, TC3 → R5 ("–" in C2). Not covered: R2, R3.<br>
*Cột đã chạm: TC1 → R1, TC2 → R4, TC3 → R5 ("–" ở C2). Chưa chạm: R2, R3.*

b) 2 years, screen not damaged → R3 (2 is the lower boundary of "2–4 years") → coverage increases.<br>
*b) 2 năm, không vỡ màn hình → R3 (2 là biên dưới của "2–4 years") → tăng coverage.*

d) 1 year, screen damaged → R2 → coverage increases.<br>
*d) 1 năm, vỡ màn hình → R2 → tăng coverage.*

a) is wrong: 0 years, not damaged → R1, already covered by TC1.<br>
*a) sai: 0 năm, không vỡ → R1, đã có TC1.*

c) is wrong: 4 years, damaged → R4, same as TC2.<br>
*c) sai: 4 năm, vỡ → R4, trùng TC2.*

e) is wrong: 5 years → R5, already covered by TC3; C2 is irrelevant in this column.<br>
*e) sai: 5 năm → R5, đã có TC3; C2 không ảnh hưởng ở cột này.*

Adding both b and d: 5 / 5 = 100 %.<br>
*Thêm cả b và d: 5 / 5 = 100 %.*

Nguồn: CTFL v4.0.1, mục 4.2.3
</details>

**Câu 5** · K3 · FL-4.2.3

A full limited-entry decision table with four conditions has been created. Four of its columns contain infeasible combinations of conditions; the table has not been minimized. Eleven test cases have been executed, and together they exercise nine different feasible columns.<br>
*Một limited-entry decision table đầy đủ với bốn điều kiện đã được lập. Bốn cột của bảng chứa tổ hợp điều kiện không khả thi; bảng chưa được rút gọn. Mười một test case đã được thực thi, và cùng nhau chúng thực thi chín cột khả thi khác nhau.*

What decision table coverage do these test cases achieve?<br>
*Các test case này đạt decision table coverage bao nhiêu?*

a) 56%<br>
*56%*

b) 69%<br>
*69%*

c) 75%<br>
*75%*

d) 92%<br>
*92%*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · FL-4.2.3

Denominator: 2⁴ = 16 columns, minus 4 infeasible columns → 12 feasible columns.<br>
*Mẫu số: 2⁴ = 16 cột, bỏ 4 cột không khả thi → 12 cột khả thi.*

Numerator: the number of **distinct** columns exercised = 9.<br>
*Tử số: số cột **khác nhau** đã chạy = 9.*

Coverage = 9 / 12 = **75 %**.<br>
*Coverage = 9 / 12 = **75 %**.*

a) is wrong: 9 / 16 = 56 % keeps the infeasible columns in the denominator.<br>
*a) sai: 9 / 16 = 56 % là để cột không khả thi trong mẫu số.*

b) is wrong: 11 / 16 = 69 % counts tests instead of columns and also keeps the infeasible columns in the denominator.<br>
*b) sai: 11 / 16 = 69 % vừa đếm test thay cho cột, vừa để cột không khả thi trong mẫu số.*

d) is wrong: 11 / 12 = 92 % counts test cases instead of columns.<br>
*d) sai: 11 / 12 = 92 % là đếm số test case thay cho số cột.*

Nguồn: CTFL v4.0.1, mục 4.2.3
</details>

**Câu 6** · K3 · FL-4.2.4

A washing machine is modeled by the following state transition diagram. Every test case starts in the Idle state and ends when the Done state or the Error state is reached.<br>
*Một máy giặt được mô hình hóa bằng state transition diagram sau. Mọi test case bắt đầu ở trạng thái Idle và kết thúc khi tới trạng thái Done hoặc Error.*

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Washing : start [door closed]
    Washing --> Paused : pause
    Paused --> Washing : resume
    Paused --> Idle : cancel
    Washing --> Spinning : washDone
    Washing --> Error : waterLeak
    Spinning --> Done : spinDone
    Spinning --> Error : imbalance
    Done --> [*]
    Error --> [*]
```

What is the MINIMUM number of test cases needed to achieve 100% valid transitions coverage?<br>
*Số test case TỐI THIỂU cần để đạt 100% valid transitions coverage là bao nhiêu?*

a) 2<br>
*2*

b) 3<br>
*3*

c) 4<br>
*4*

d) 8<br>
*8*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · FL-4.2.4

8 valid transitions: start, pause, resume, cancel, washDone, waterLeak, spinDone, imbalance.<br>
*8 transition hợp lệ: start, pause, resume, cancel, washDone, waterLeak, spinDone, imbalance.*

Transitions into a final state: spinDone (→ Done), waterLeak (→ Error), imbalance (→ Error) → 3 transitions, and each test can contain only one → at least 3 tests are needed.<br>
*Transition đi vào trạng thái kết thúc: spinDone (→ Done), waterLeak (→ Error), imbalance (→ Error) → 3 transition, mỗi test chỉ chứa được một → cần ít nhất 3 test.*

Three tests are enough, because cancel returns to Idle and resume returns to Washing:<br>
*Ba test là đủ, vì cancel quay về Idle và resume quay về Washing:*

TC1: start, pause, cancel, start, pause, resume, washDone, spinDone.<br>
*TC1: start, pause, cancel, start, pause, resume, washDone, spinDone.*

TC2: start, washDone, imbalance.<br>
*TC2: start, washDone, imbalance.*

TC3: start, waterLeak.<br>
*TC3: start, waterLeak.*

a) is wrong: 2 is the number of final states; Error has two incoming transitions, so they need separate tests.<br>
*a) sai: 2 là số trạng thái kết thúc; Error có hai transition đi vào nên phải tách test.*

c) is wrong: the cancel / resume loops do not need separate tests; they fit into TC1.<br>
*c) sai: vòng cancel / resume không cần test riêng, gom được vào TC1.*

d) is wrong: 8 is the number of valid transitions, not the number of tests.<br>
*d) sai: 8 là số transition hợp lệ, không phải số test.*

Nguồn: CTFL v4.0.1, mục 4.2.4
</details>

**Câu 7** · K3 · FL-4.2.4

A prepaid transit card is modeled by the following state transition diagram. The fare of one ride is 2 EUR. Initially the card is Inactive and its balance is 0. The event topUp(x) adds x EUR.<br>
*Một thẻ đi lại trả trước được mô hình hóa bằng state transition diagram sau. Giá một lượt đi là 2 EUR. Ban đầu thẻ ở trạng thái Inactive và số dư là 0. Event topUp(x) cộng thêm x EUR.*

```mermaid
stateDiagram-v2
    [*] --> Inactive
    Inactive --> Active : T1 topUp(x) / balance = balance + x
    Active --> Active : T2 tap [balance ≥ 2] / balance = balance - 2
    Active --> Debt : T3 tap [balance < 2] / balance = balance - 2
    Debt --> Active : T4 topUp(x) [balance + x ≥ 0] / balance = balance + x
    Active --> Inactive : T5 refund / balance = 0
```

Which of the following test cases, given as sequences of events, achieves the HIGHEST valid transitions coverage?<br>
*Test case nào sau đây, cho dưới dạng chuỗi event, đạt valid transitions coverage CAO NHẤT?*

a) topUp(5), tap, tap, tap, topUp(4), refund<br>
*topUp(5), tap, tap, tap, topUp(4), refund*

b) topUp(4), tap, tap, tap, topUp(1), refund<br>
*topUp(4), tap, tap, tap, topUp(1), refund*

c) topUp(2), tap, tap, topUp(2), tap<br>
*topUp(2), tap, tap, topUp(2), tap*

d) topUp(6), tap, refund, topUp(1), tap<br>
*topUp(6), tap, refund, topUp(1), tap*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K3 · FL-4.2.4

Track the balance after **every** event:<br>
*Theo dõi số dư sau **từng** event:*

a) topUp(5) T1 → 5 · tap T2 → 3 · tap T2 → 1 · tap T3 (1 < 2) → -1, Debt · topUp(4) T4 (-1 + 4 = 3 ≥ 0) → 3, Active · refund T5 → 0. Covers T1–T5 → 5 / 5 = **100 %**.<br>
*a) topUp(5) T1 → 5 · tap T2 → 3 · tap T2 → 1 · tap T3 (1 < 2) → -1, Debt · topUp(4) T4 (-1 + 4 = 3 ≥ 0) → 3, Active · refund T5 → 0. Phủ T1–T5 → 5 / 5 = **100 %**.*

b) topUp(4) → 4 · tap → 2 · tap → 0 · tap T3 → -2, Debt · topUp(1): -2 + 1 = -1 < 0, the guard is false → no valid transition, the sequence is **infeasible**; the part that can run covers only T1, T2, T3.<br>
*b) topUp(4) → 4 · tap → 2 · tap → 0 · tap T3 → -2, Debt · topUp(1): -2 + 1 = -1 < 0, guard sai → không có transition hợp lệ, chuỗi **không khả thi**; phần chạy được chỉ phủ T1, T2, T3.*

c) topUp(2) → 2 · tap T2 → 0 · tap T3 → -2 · topUp(2) T4 → 0 · tap T3 → -2 → T1, T2, T3, T4 = 80 %; refund is missing.<br>
*c) topUp(2) → 2 · tap T2 → 0 · tap T3 → -2 · topUp(2) T4 → 0 · tap T3 → -2 → T1, T2, T3, T4 = 80 %; thiếu refund.*

d) topUp(6) → 6 · tap T2 → 4 · refund T5 → 0, Inactive · topUp(1) T1 → 1 · tap T3 → -1 → T1, T2, T3, T5 = 80 %; T4 is missing.<br>
*d) topUp(6) → 6 · tap T2 → 4 · refund T5 → 0, Inactive · topUp(1) T1 → 1 · tap T3 → -1 → T1, T2, T3, T5 = 80 %; thiếu T4.*

Trap: b) looks like it has the most events, but it violates the guard of T4.<br>
*Bẫy: b) trông đủ event nhất nhưng vi phạm guard của T4.*

Nguồn: CTFL v4.0.1, mục 4.2.4
</details>

**Câu 8** · K3 · FL-4.2.4

An electric kettle is described by the following state table (an empty cell means an invalid transition). Every test case starts in the Off state.<br>
*Một ấm đun nước điện được mô tả bằng state table sau (ô trống nghĩa là invalid transition). Mọi test case bắt đầu ở trạng thái Off.*

| State | powerOn | boiled | powerOff | timeout |
|---|---|---|---|---|
| Off | Heating | | | |
| Heating | | KeepWarm | Off | |
| KeepWarm | Heating | | Off | Off |

The following test cases have been executed:<br>
*Các test case sau đã được thực thi:*

- TC1: powerOn, boiled, timeout<br>
  *TC1: powerOn, boiled, timeout*

- TC2: powerOn, powerOff, boiled (the last event is expected to be rejected)<br>
  *TC2: powerOn, powerOff, boiled (event cuối được mong đợi là bị từ chối)*

- TC3: powerOn, boiled, powerOn, powerOn (the last event is expected to be rejected)<br>
  *TC3: powerOn, boiled, powerOn, powerOn (event cuối được mong đợi là bị từ chối)*

What all transitions coverage do these test cases achieve?<br>
*Các test case này đạt all transitions coverage bao nhiêu?*

a) 42%<br>
*42%*

b) 50%<br>
*50%*

c) 58%<br>
*58%*

d) 83%<br>
*83%*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · FL-4.2.4

State table: 3 × 4 = 12 cells; 6 valid, 6 invalid.<br>
*State table: 3 × 4 = 12 ô; 6 hợp lệ, 6 invalid.*

TC1: Off–powerOn, Heating–boiled, KeepWarm–timeout (3 valid).<br>
*TC1: Off–powerOn, Heating–boiled, KeepWarm–timeout (3 hợp lệ).*

TC2: Off–powerOn (already covered), Heating–powerOff (new), tries the invalid Off–boiled.<br>
*TC2: Off–powerOn (đã có), Heating–powerOff (mới), thử invalid Off–boiled.*

TC3: Off–powerOn, Heating–boiled (already covered), KeepWarm–powerOn (new), tries the invalid Heating–powerOn.<br>
*TC3: Off–powerOn, Heating–boiled (đã có), KeepWarm–powerOn (mới), thử invalid Heating–powerOn.*

Valid transitions exercised: 5 (KeepWarm–powerOff is missing); invalid transitions tried: 2.<br>
*Hợp lệ đã chạy: 5 (thiếu KeepWarm–powerOff); invalid đã thử: 2.*

All transitions = (5 + 2) / 12 = 7 / 12 = **58 %**.<br>
*All transitions = (5 + 2) / 12 = 7 / 12 = **58 %**.*

a) is wrong: 5 / 12 = 42 % forgets the invalid transitions tried in the numerator.<br>
*a) sai: 5 / 12 = 42 % là bỏ quên các invalid transition đã thử ở tử số.*

b) is wrong: 6 / 12 = 50 % counts only one of the two invalid transitions tried.<br>
*b) sai: 6 / 12 = 50 % là chỉ tính một trong hai invalid transition đã thử.*

d) is wrong: 5 / 6 = 83 % is valid transitions coverage, not all transitions.<br>
*d) sai: 5 / 6 = 83 % là valid transitions coverage, không phải all transitions.*

Nguồn: CTFL v4.0.1, mục 4.2.4
</details>

**Câu 9** · K3 · FL-4.2.4

A support ticket system is modeled by the following state transition diagram. Every test case starts in the New state.<br>
*Một hệ thống ticket hỗ trợ được mô hình hóa bằng state transition diagram sau. Mọi test case bắt đầu ở trạng thái New.*

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Assigned : assign
    Assigned --> InProgress : start
    InProgress --> Waiting : askCustomer
    Waiting --> InProgress : customerReplies
    InProgress --> Resolved : fix
    Resolved --> InProgress : reopen
    Resolved --> Closed : confirm
    Waiting --> Closed : noReplyFor7Days
    Closed --> [*]
```

The following test cases have been executed:<br>
*Các test case sau đã được thực thi:*

- TC1: assign, start, fix, confirm<br>
  *TC1: assign, start, fix, confirm*

- TC2: assign, start, askCustomer, noReplyFor7Days<br>
  *TC2: assign, start, askCustomer, noReplyFor7Days*

What all states coverage and what valid transitions coverage do these test cases achieve?<br>
*Các test case này đạt all states coverage và valid transitions coverage bao nhiêu?*

a) All states 100%, valid transitions 75%<br>
*All states 100%, valid transitions 75%*

b) All states 100%, valid transitions 50%<br>
*All states 100%, valid transitions 50%*

c) All states 83%, valid transitions 75%<br>
*All states 83%, valid transitions 75%*

d) All states 100%, valid transitions 100%<br>
*All states 100%, valid transitions 100%*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K3 · FL-4.2.4

6 states: New, Assigned, InProgress, Waiting, Resolved, Closed; 8 valid transitions.<br>
*6 trạng thái: New, Assigned, InProgress, Waiting, Resolved, Closed; 8 transition hợp lệ.*

TC1 visits New, Assigned, InProgress, Resolved, Closed; covers assign, start, fix, confirm.<br>
*TC1 đi qua New, Assigned, InProgress, Resolved, Closed; phủ assign, start, fix, confirm.*

TC2 adds Waiting; it also covers askCustomer and noReplyFor7Days.<br>
*TC2 thêm Waiting; phủ thêm askCustomer, noReplyFor7Days.*

All states: 6 / 6 = **100 %**; valid transitions: 6 / 8 = **75 %** (customerReplies and reopen are missing).<br>
*All states: 6 / 6 = **100 %**; valid transitions: 6 / 8 = **75 %** (thiếu customerReplies và reopen).*

b) is wrong: 50 % = 4 / 8 counts the transitions of one test case only.<br>
*b) sai: 50 % = 4 / 8 là chỉ tính transition của một test case.*

c) is wrong: 5 / 6 = 83 % does not count the initial state New; the initial state is also a visited state.<br>
*c) sai: 5 / 6 = 83 % là không tính trạng thái bắt đầu New; trạng thái ban đầu cũng là trạng thái đã đi qua.*

d) is wrong: 100 % all states coverage does not imply 100 % valid transitions coverage; only the reverse holds.<br>
*d) sai: đạt 100 % all states không suy ra 100 % valid transitions; chiều ngược lại mới đúng.*

Nguồn: CTFL v4.0.1, mục 4.2.4
</details>

**Câu 10** · K3 · FL-4.2.4

The door of an elevator is modeled by the following state transition diagram. Every test case starts in the Closed state.<br>
*Cửa thang máy được mô hình hóa bằng state transition diagram sau. Mọi test case bắt đầu ở trạng thái Closed.*

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Opening : call
    Opening --> Open : fullyOpen
    Open --> Closing : timeout
    Closing --> Closed : fullyClosed
    Closing --> Opening : obstacle
    Open --> Open : call / restart timer
```

Which of the following test cases, given as sequences of events, achieves the HIGHEST valid transitions coverage?<br>
*Test case nào sau đây, cho dưới dạng chuỗi event, đạt valid transitions coverage CAO NHẤT?*

a) call, fullyOpen, call, timeout, fullyClosed, call, fullyOpen<br>
*call, fullyOpen, call, timeout, fullyClosed, call, fullyOpen*

b) call, fullyOpen, timeout, obstacle, fullyOpen, timeout, fullyClosed<br>
*call, fullyOpen, timeout, obstacle, fullyOpen, timeout, fullyClosed*

c) call, fullyOpen, timeout, obstacle, timeout, fullyClosed<br>
*call, fullyOpen, timeout, obstacle, timeout, fullyClosed*

d) call, fullyOpen, timeout, obstacle, fullyOpen, call, timeout, fullyClosed<br>
*call, fullyOpen, timeout, obstacle, fullyOpen, call, timeout, fullyClosed*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K3 · FL-4.2.4

6 valid transitions: call (Closed → Opening), fullyOpen, timeout, fullyClosed, obstacle, call (Open → Open, a self-loop).<br>
*6 transition hợp lệ: call (Closed → Opening), fullyOpen, timeout, fullyClosed, obstacle, call (Open → Open, vòng tự thân).*

d) Closed → Opening → Open → Closing → Opening (obstacle) → Open → Open (call) → Closing → Closed: covers all 6 / 6 = **100 %**.<br>
*d) Closed → Opening → Open → Closing → Opening (obstacle) → Open → Open (call) → Closing → Closed: phủ đủ 6 / 6 = **100 %**.*

a) is wrong: it covers call (both transitions), fullyOpen, timeout, fullyClosed; obstacle is missing → 5 / 6.<br>
*a) sai: phủ call (hai transition), fullyOpen, timeout, fullyClosed; thiếu obstacle → 5 / 6.*

b) is wrong: it covers call from Closed, fullyOpen, timeout, obstacle, fullyClosed; the self-loop call in Open is missing → 5 / 6.<br>
*b) sai: phủ call từ Closed, fullyOpen, timeout, obstacle, fullyClosed; thiếu vòng tự thân call ở Open → 5 / 6.*

c) is wrong: after obstacle the door is in Opening, and the event timeout has no valid transition from Opening → the sequence is infeasible.<br>
*c) sai: sau obstacle đang ở Opening, event timeout không có transition hợp lệ từ Opening → chuỗi không khả thi.*

Trap: a self-loop is a separate transition; the same event name "call" in two states means two transitions.<br>
*Bẫy: vòng tự thân (self-loop) là một transition riêng; cùng tên event "call" ở hai trạng thái là hai transition.*

Nguồn: CTFL v4.0.1, mục 4.2.4
</details>

<details><summary>Bảng đáp án / Answer key</summary>

| Câu | Đáp án | LO |
|---|---|---|
| 1 | c | FL-4.2.3 |
| 2 | b | FL-4.2.3 |
| 3 | a | FL-4.2.3 |
| 4 | b, d | FL-4.2.3 |
| 5 | c | FL-4.2.3 |
| 6 | b | FL-4.2.4 |
| 7 | a | FL-4.2.4 |
| 8 | c | FL-4.2.4 |
| 9 | a | FL-4.2.4 |
| 10 | d | FL-4.2.4 |

</details>

## Tự đánh giá

- **8–10 câu đúng**: qua, sang ngày 7.
- **6–7 câu đúng**: đọc lại mục lý thuyết của LO có câu sai (xem cột LO trong bảng đáp án), làm lại bài mẫu tương ứng.
- **Dưới 6 câu đúng**: học lại bước 2–4 của lộ trình trước khi sang ngày 7; đây là 2 câu K3 chắc điểm của đề.
- Tick FL-4.2.3, FL-4.2.4 trong [checklist 64 LO](../lo-trinh/checklist-64-lo.md) khi đạt từ 8/10.
- Ghi điểm và thời gian vào dòng ngày 6 của [tiến độ](../tien-do.md).
- Chép từng câu sai vào [sổ tay lỗi sai](../so-tay-loi-sai.md) (câu, mình chọn, đáp án đúng, vì sao sai, LO).

## Bẫy của chủ đề này

- **Test trùng cột**: đề mẫu B câu 22 có hai cặp test rơi cùng cột; coverage đếm cột khác nhau, không đếm test.
- **Omission không phải contradiction**: đề mẫu C câu 22 có phương án tổ hợp không khớp rule nào; đó là thiếu, chỉ tổ hợp khớp nhiều cột khác hành động mới là mâu thuẫn.
- **Extended-entry và giá trị biên**: đề mẫu D câu 22 cho tuổi, kinh nghiệm theo khoảng; xếp đúng khoảng mới biết test có tăng coverage không.
- **Cột mô tả tình huống không thể xảy ra**: đề mẫu A câu 22 hỏi rule nào là infeasible; phải đối chiếu với mô tả tính năng, không chỉ nhìn tổ hợp T/F trong bảng.
- **Guard và biến đếm**: đề mẫu B câu 23 có chuỗi event vi phạm guard, trở thành không khả thi giữa chừng.
- **Số test tối thiểu**: đề mẫu A câu 23 và C câu 23 giải bằng cách tìm các transition không thể nằm chung một test; đếm transition đi vào trạng thái kết thúc, không đếm trạng thái kết thúc.
