# Chương 3: test analysis và test design

Bài lý thuyết chương 3 CTAL-TA v4.0, chương nặng nhất của đề (22/45 câu, 42/78 điểm): kỹ thuật data-based, behavior-based, rule-based, experience-based và cách chọn kỹ thuật theo product risk, kèm bài làm mẫu có bảng và phép đếm đầy đủ.

- **Chứng chỉ**: CTAL-TA v4.0
- **Chương**: 3
- **LO**: TA-3.1.1, TA-3.1.2, TA-3.1.3, TA-3.2.1, TA-3.2.2, TA-3.2.3, TA-3.3.1, TA-3.3.2, TA-3.4.1, TA-3.4.2, TA-3.4.3, TA-3.5.1, TA-3.5.2
- **Loại**: lý thuyết
- **Thời gian**: 300 phút, nên chia 3 buổi: 3.1 · 3.2 và 3.3 · 3.4 và 3.5 (syllabus dành 615 phút cho chương 3)

## Mục tiêu

Học xong bạn làm được:

- Áp dụng domain testing: xác định border đóng / mở, chọn điểm ON, OFF, IN, OUT theo simplified và reliable domain coverage (TA-3.1.1, K3).
- Áp dụng combinatorial testing: đếm base choice, dựng bộ pairwise, xử lý ràng buộc (TA-3.1.2, K3).
- Tóm tắt lợi ích và giới hạn của random testing (TA-3.1.3, K2).
- Giải thích CRUD testing: CRUD matrix, completeness và consistency testing, CRUD coverage (TA-3.2.1, K2).
- Áp dụng state transition testing với N-switch coverage và round-trip coverage (TA-3.2.2, K3).
- Áp dụng scenario-based testing với activity diagram, use case, simple loop coverage (TA-3.2.3, K3).
- Áp dụng decision table testing: rút gọn, checksum, bốn tiêu chí review, coverage (TA-3.3.1, K3).
- Áp dụng metamorphic testing: chọn metamorphic relation, tạo follow-up test case (TA-3.3.2, K3).
- Soạn test charter và checklist cho experience-based testing (TA-3.4.1, TA-3.4.2, K3).
- Cho ví dụ lợi ích và giới hạn của crowd testing (TA-3.4.3, K2).
- Chọn kỹ thuật phù hợp để giảm product risk trong tình huống cho trước (TA-3.5.1, K4).
- Giải thích lợi ích và risk của tự động hóa test design (TA-3.5.2, K2).

## Phân bổ trong đề thi

| LO | K-level | Số câu | Điểm mỗi câu |
|---|---|---|---|
| TA-3.1.1, 3.1.2, 3.2.2, 3.2.3, 3.3.1, 3.3.2, 3.4.1, 3.4.2 | K3 | 2 mỗi LO (16 câu) | 2 |
| TA-3.1.3, 3.2.1, 3.4.3, 3.5.2 | K2 | 1 mỗi LO (4 câu) | 1 |
| TA-3.5.1 | K4 | 2 | 3 |
| **Tổng chương 3** | | **22** | **42 điểm** |

Nguồn: Exam Structures & Rules Tables v1.21, bảng CTAL-TA v4.0.

## Điểm phải nhớ

| Ý | Nội dung | Mục |
|---|---|---|
| Ba nhóm black-box | Data-based (phần tử dữ liệu) · behavior-based (hành vi động) · rule-based (quy tắc hành vi tĩnh); white-box nằm ở CTAL-TTA | Giới thiệu chương 3 |
| Domain testing | Mở rộng EP và BVA cho domain nhiều tham số, partition phức tạp | 3.1, 3.1.1 |
| Border đóng / mở | Đóng: `≤`, `≥`, `=` · Mở: `<`, `>`, `≠` | 3.1.1 |
| ON / OFF | Border đóng: ON nằm trên border, OFF ngoài partition gần border nhất · Border mở: ON trong partition gần border nhất, OFF nằm trên border | 3.1.1 |
| IN / OUT | IN thuộc partition và không phải ON · OUT ngoài partition và không phải OFF | 3.1.1 |
| Simplified domain coverage | Mỗi border `<`, `≤`, `>`, `≥`: 1 ON + 1 OFF · `=`: 1 ON + 2 OFF hai phía · `≠`: 1 OFF + 2 ON hai phía (Jeng et al., 1994) | 3.1.1 |
| Reliable domain coverage | Mỗi border `<`, `≤`, `>`, `≥`: 1 ON + 1 OFF + 1 IN + 1 OUT · `=` và `≠` như simplified (Forgács et al., 2024) | 3.1.1 |
| Base choice | Số coverage item = 1 + Σ(số giá trị của mỗi tham số − 1) | 3.1.2 |
| Pairwise | Coverage item là cặp parameter-value của mọi hai tham số; tìm tập tối thiểu nói chung khó, có tool hỗ trợ | 3.1.2 |
| Con số 97 % | Nghiên cứu giới hạn (Kuhn 2004): khoảng 97 % failure do một hoặc hai điều kiện tương tác | 3.1.2 |
| Random testing | Không có coverage criteria được công nhận; exit theo số test, thời gian; validation dùng operational profile, verification dùng phân bố không thiên lệch | 3.1.3 |
| CRUD | Completeness testing = **static**; consistency testing = **dynamic**; CRUD coverage = thao tác đã chạy / tổng thao tác trong matrix | 3.2.1 |
| N-switch | Dãy hợp lệ N+1 transition liên tiếp; 0-switch = valid transitions coverage; 1-switch = cặp transition vào và ra ở một state | 3.2.2 |
| Round trip | Vòng có state đầu = state cuối, không state nào khác lặp lại | 3.2.2 |
| Use case | Main scenario (chỉ một) · extension (vẫn đạt mục tiêu) · exception (không đạt mục tiêu) | 3.2.3 |
| Simple loop coverage | Vòng lặp chạy 0 lần, đúng 1 lần, nhiều hơn 1 lần (số lần điển hình), số lần tối đa (nếu được) | 3.2.3 |
| Decision table đầy đủ | Số rule = tích số giá trị của các condition | 3.3.1 |
| Checksum | Rule không có `–` được 1; mỗi `–` nhân với số giá trị của condition đó; nhỏ hơn bản gốc → thiếu; lớn hơn → chồng lấn hoặc thừa (vd rule infeasible); bằng nhau vẫn chưa chắc tương đương | 3.3.1 |
| Review decision table | Consistency · feasibility · completeness · correctness; nên tránh overlap | 3.3.1 |
| Decision table coverage | Cột đã chạy / tổng cột **feasible**; risk cao thì không rút gọn, đo trên bảng đầy đủ | 3.3.1 |
| Metamorphic testing | Follow-up test case sinh từ source test case qua metamorphic relation (MR); không có coverage measure được công nhận | 3.3.2 |
| Mission của charter | "Explore [target] With [resources] To discover [information]" (Hendrickson, 2013) | 3.4.1 |
| Checklist | Read-do (liệt kê việc cụ thể) và do-confirm (gợi ý tư duy); item viết dạng câu hỏi trả lời yes / no / not applicable | 3.4.2 |
| Crowd testing | 6 lợi ích, 4 giới hạn; không thay TA dùng kỹ thuật | 3.4.3 |
| Chọn kỹ thuật | Test objective, product risk, test basis, loại defect lặp lại, kiến thức tester, SDLC, hợp đồng, quy định, ràng buộc dự án | 3.5.1 |
| Tự động hóa test design | 9 lợi ích; risk: bỏ sót test condition không có trong model, đánh giá thấp công bảo trì model, model khó hiểu, risk chung của automation | 3.5.2 |

## Giải thích chi tiết: 3.1 data-based

### EP / BVA của CTFL và domain testing khác nhau thế nào (TA-3.1.1)

Theo syllabus CTAL-TA v4.0 mục 3.1 và 3.1.1:
- **EP và BVA** (CTFL 4.2) trả lời "chia **một** tham số thành partition và lấy biên của nó thế nào".
- **Domain testing** trả lời "partition được định nghĩa bằng **biểu thức nhiều điều kiện, nhiều biến** thì chọn điểm nào để lộ lỗi cài sai toán tử hoặc hằng số".

| | **EP / BVA (CTFL)** | **Domain testing (CTAL-TA)** |
|---|---|---|
| Ý chính | Partition và giá trị biên của một data element | Partition định nghĩa bằng điều kiện nguyên tử nối bằng AND, OR, NOT, có thể nhiều biến; mỗi điều kiện nguyên tử là một border |
| Vấn đề nằm ở | Biên lệch, partition bị xử lý sai | Cài sai toán tử (vd `>` thành `≥`) hoặc sai hằng số trong biểu thức partition |
| Cách xử lý theo syllabus | Một test mỗi partition; 2-value hoặc 3-value BVA | Coverage item là điểm ON, OFF, IN, OUT theo từng border; simplified hoặc reliable domain coverage |
| Ngoại lệ / lưu ý | BVA chỉ cho partition có thứ tự | Cùng một điểm có thể là loại khác nhau với các border khác nhau; số coverage item tăng tuyến tính theo số border, có thể tối ưu bằng dùng chung điểm |
| Nguồn gốc | CTFL v4.0.1 mục 4.2 | Jeng et al., 1994; Forgács et al., 2024; Beizer 1990; Binder 2000; Kaner et al. 2013; Jorgensen 2014 |

**Bảng ON / OFF theo loại border** (đây là chỗ đề hay gài):

| Border | Toán tử | ON point | OFF point |
|---|---|---|---|
| Đóng | `≤`, `≥`, `=` | Nằm **trên** border | Ngoài partition, gần border nhất theo độ chính xác |
| Mở | `<`, `>`, `≠` | Trong partition, gần border nhất theo độ chính xác | Nằm **trên** border |

**Ví dụ để phân biệt:**
- Điều kiện `x > 1.29` (độ chính xác 0,01): border mở → ON = 1,30; OFF = 1,29.
- Điều kiện `x ≥ 30` (số nguyên): border đóng → ON = 30; OFF = 29.
- Điều kiện `code = 7` (số nguyên): simplified cần 1 ON (7) và 2 OFF hai phía (6 và 8).
- Điều kiện `x ≠ 0` (số nguyên): simplified cần 1 OFF (0, nằm trên border) và 2 ON hai phía (−1 và 1).

**Mẹo đề thi:**
- Viết bảng ON / OFF ra nháp trước khi đọc phương án; xác định đóng hay mở là bước quyết định.
- Reliable khác simplified **chỉ** ở border `<`, `≤`, `>`, `≥` (thêm IN và OUT); `=` và `≠` giống nhau ở hai tiêu chí.
- **Bẫy:** coi OFF point của border mở là "điểm ngoài gần nhất" như border đóng. Với border mở, OFF nằm **trên** border.
- **Bẫy:** syllabus nói reliable "hơi nhiều hơn" coverage item nhưng phát hiện **nhiều hơn đáng kể** domain defect; phương án đảo hai ý này là sai.

Nguồn: CTAL-TA v4.0, mục 3.1, 3.1.1.

### Base choice coverage và pairwise coverage khác nhau thế nào (TA-3.1.2)

Theo syllabus mục 3.1.2, combinatorial testing nhắm **interaction failure** (failure do tổ hợp giá trị tham số). Hai tiêu chí trả lời hai câu hỏi:
- **Base choice** trả lời "nếu có một tổ hợp quan trọng nhất, đổi **từng** tham số một khỏi giá trị gốc thì sao".
- **Pairwise** trả lời "mọi **cặp** giá trị của mọi hai tham số đã xuất hiện cùng nhau ít nhất một lần chưa".

| | **Base choice** | **Pairwise** |
|---|---|---|
| Ý chính | Chọn base value cho mỗi tham số; base coverage item = tổ hợp các base value; mỗi item tiếp theo thay base value của **một** tham số bằng một giá trị non-base | Coverage item là cặp parameter-value của hai tham số bất kỳ |
| Vấn đề nằm ở | Giả định một số giá trị quan trọng hơn | Tìm tập test tối thiểu đạt pairwise nói chung khó |
| Cách xử lý theo syllabus | Đếm: 1 + Σ(nᵢ − 1) | Dùng tool sinh; trước đó có thể dùng EP giảm số giá trị; ghi tham số bằng classification tree hoặc feature model |
| Ngoại lệ / lưu ý | Số test cuối có thể đổi vì ràng buộc, tổ hợp thêm tay, tổ hợp invalid hoặc infeasible | Như bên trái; nghiên cứu giới hạn cho thấy khoảng 97 % failure do một hoặc hai điều kiện tương tác, nên pairwise hiệu quả |
| Nguồn gốc | Ammann et al., 2008; Forgács et al., 2019 | Cohen 1994; Kuhn 2004; coupling effect hypothesis (Offutt, 1992) |

- Hai cách tiếp cận combinatorial: tổ hợp **tham số cấu hình** (mỗi tổ hợp chạy cùng một test case) và tổ hợp **giá trị input** (thành một phần của test case hoàn chỉnh).
- Coverage mạnh hơn (vd mọi tổ hợp thay vì pairwise) dùng khi risk cao (3.5.1).

**Mẹo đề thi:**
- Cận dưới của pairwise = tích số giá trị của **hai tham số lớn nhất** (mọi cặp của hai tham số đó phải xuất hiện, mỗi test chỉ chứa một cặp). Đây là phép suy ra từ định nghĩa coverage item, không phải công thức syllabus ghi.
- Base choice không xét cặp: đổi đúng **một** tham số so với base mỗi lần.
- **Bẫy:** nhầm base choice với each choice của CTFL. Each choice chỉ cần mỗi giá trị xuất hiện một lần; base choice đòi mỗi giá trị non-base xuất hiện **cùng các base value còn lại**.

Nguồn: CTAL-TA v4.0, mục 3.1.2.

### Random testing: guided và unguided, lợi ích và giới hạn (TA-3.1.3)

Theo syllabus mục 3.1.3, random testing chọn test data ngẫu nhiên từ input domain theo một phân bố xác suất. Syllabus CTAL-TA chỉ xét random input data, không xét random event.

| | **Unguided** | **Guided** (vd adaptive random testing) |
|---|---|---|
| Ý chính | Phân bố cố định suốt quá trình | Phân bố điều chỉnh theo giá trị đã chọn trước đó |
| Mục đích | Lấy mẫu đơn giản | Phủ input domain hiệu quả, vì defect hay tụ ở một số vùng |

- **Chọn phân bố:** validation dùng phân bố theo operational profile; verification dùng phân bố không theo cách dùng (usage-agnostic) để tránh thiên lệch.
- **Expected result:** thêm bằng test oracle, thường phải là oracle tự động.
- **Exit criteria:** không có coverage criteria được công nhận, nên chỉ dựa vào số test đã chạy, thời gian test hoặc thước đo tương tự.

| Lợi ích | Giới hạn |
|---|---|
| Có giá trị khi domain knowledge ít hoặc cần lượng test data lớn | Bỏ qua ngữ nghĩa dữ liệu, có thể sót defect liên quan ý nghĩa dữ liệu |
| Rẻ (cost-effective) | Sót một số defect |
| Cho thông tin xác suất về reliability của test object | Sinh test trùng lặp |
| Tránh thiên lệch, vd tin nhầm một đoạn code nên test thủ công bỏ qua | Phụ thuộc oracle tự động |
| Nghiên cứu gần đây: trong các điều kiện trên có thể hiệu quả hơn kỹ thuật data-based khác | Output ngẫu nhiên làm kết quả không nhất quán |

- Random testing còn được dùng trong fuzz testing và chaos engineering.
- **Bẫy:** "random testing có coverage criteria rõ ràng nên làm exit criteria tốt". Sai.
- **Bẫy:** "random testing luôn kém hiệu quả hơn kỹ thuật khác". Syllabus nói đó là quan niệm truyền thống, các nghiên cứu gần đây cho thấy trong điều kiện phù hợp nó có thể hiệu quả hơn.

Nguồn: CTAL-TA v4.0, mục 3.1.3.

## Giải thích chi tiết: 3.2 behavior-based

### Completeness testing và consistency testing trong CRUD khác nhau thế nào (TA-3.2.1)

Theo syllabus mục 3.2.1, CRUD testing kiểm vòng đời của data entity (create, read, update, delete). CRUD matrix: **cột là entity, hàng là function**, ô ghi C, R, U, D. Chú ý thao tác Read thường ngầm đi kèm C, U, D.

| | **Completeness testing** | **Consistency testing** |
|---|---|---|
| Ý chính | Mọi entity có đủ cả C, R, U, D không | Các function có dùng entity nhất quán, tương tác đúng không |
| Loại test | **Static** | **Dynamic** |
| Cách xử lý theo syllabus | Thiếu một thao tác là anomaly cần điều tra | Test case phủ mọi thao tác trong matrix, thêm negative test (vd đọc entity chưa tạo); thiết kế theo từng entity, ghép function phủ trọn vòng đời |
| Coverage | | Số thao tác đã chạy / tổng thao tác trong matrix; chặt hơn: tổ hợp thao tác (vd sau mỗi U, phủ mọi R) |
| Nguồn gốc | Koomen et al., 2006 | Như bên trái |

- Dùng chủ yếu ở system level; nhắm defect như vi phạm toàn vẹn dữ liệu, lỗi kiểm soát truy cập, dữ liệu không nhất quán.

**Ví dụ CRUD matrix (tự đặt):**

| Function \ Entity | Customer | Order |
|---|---|---|
| Đăng ký | C | |
| Sửa hồ sơ | R, U | |
| Đặt hàng | R | C |
| Hủy đơn | | R, U |
| Xem lịch sử | R | R |
| Đóng tài khoản | R, D | |

- **Completeness:** Customer đủ C, R, U, D; Order có C, R, U nhưng **không có D** → anomaly cần điều tra (có thể đúng thiết kế vì đơn phải lưu, có thể là thiếu).
- **Tổng thao tác trong matrix:** 1 + 2 + 2 + 2 + 2 + 2 = **11**. Bộ test chạy đăng ký, đặt hàng, hủy đơn chạm C(Customer), R(Customer), C(Order), R(Order), U(Order) = 5 → CRUD coverage = 5/11 ≈ 45 %.

**Bẫy:** đảo static và dynamic giữa completeness và consistency. Mẹo nhớ: completeness chỉ cần **nhìn matrix**.

Nguồn: CTAL-TA v4.0, mục 3.2.1.

### N-switch coverage và round-trip coverage khác nhau thế nào (TA-3.2.2)

Theo syllabus mục 3.2.2, ngoài các tiêu chí của CTFL (all states, valid transitions, all transitions), CTAL-TA thêm hai tiêu chí đã được chứng minh thực nghiệm là phát hiện defect tốt:
- **N-switch coverage** trả lời "các **dãy N+1 transition hợp lệ liên tiếp** đã được chạy chưa".
- **Round-trip coverage** trả lời "các **vòng lặp** trong model đã được chạy chưa".

| | **N-switch coverage** | **Round-trip coverage** |
|---|---|---|
| Ý chính | Coverage item là N-switch: dãy hợp lệ N+1 transition liên tiếp (Chow, 1978) | Coverage item là round trip: vòng có state đầu = state cuối, không state nào khác xuất hiện hai lần (Ammann et al., 2008) |
| Vấn đề nằm ở | Số N-switch có thể tăng theo hàm mũ khi N tăng | Lỗi trong hành vi chu kỳ |
| Cách xử lý theo syllabus | 0-switch = valid transitions coverage; 1-switch = cặp transition vào và ra tại một state; nối thêm transition hợp lệ ở cuối để từ N thành N+1 | Phủ từng round trip |
| Ngoại lệ / lưu ý | 0- và 1-switch hay dùng thực tế; 100 % 2-switch trở lên chỉ khi risk failure do chuỗi sự kiện bất ngờ cao | Antoniol et al. (2002) thấy rất hiệu quả |
| Nguồn gốc | Chow, 1978 | Ammann et al., 2008 |

- State transition testing hợp tự động hóa bằng tool model-based testing; góp phần defect prevention vì modeling lộ defect trong đặc tả; dùng ở mọi test level.

**Cách đếm 1-switch (suy ra từ định nghĩa):** tại mỗi state, số 1-switch = số transition **vào** × số transition **ra**; cộng các state.

**Mẹo đề thi:**
- Đếm 1-switch thì liệt kê bảng "state · vào · ra · tích".
- Kiểm một dãy có phải round trip: state đầu = cuối, và không state nào **ở giữa** lặp lại.
- **Bẫy:** tính transition invalid vào N-switch. N-switch chỉ gồm dãy **hợp lệ**.

Nguồn: CTAL-TA v4.0, mục 3.2.2.

### Activity diagram và use case trong scenario-based testing (TA-3.2.3)

Theo syllabus mục 3.2.3, scenario-based testing đánh giá hành vi trong tình huống thực tế, dựa trên scenario model là chuỗi hành động tạo workflow. Syllabus xét hai model: activity diagram và use case.

| | **Activity diagram** | **Use case** |
|---|---|---|
| Ý chính | Biểu diễn đồ họa workflow; mở rộng flowchart, mô hình được concurrency | Mô tả văn bản hoặc đồ họa tương tác giữa user và hệ thống hoặc giữa các hệ thống |
| Thành phần | Start, end node, action, transition, decision node, merge node, fork node, join node, swim lane | Main scenario, extension (alternative scenario), exception |
| Dùng tốt cho | Business process, cả control flow | Tương tác người dùng theo mục tiêu |

| Loại scenario của use case | Định nghĩa | Đạt mục tiêu? |
|---|---|---|
| Main scenario ("happy path") | Chuỗi điển hình, mong đợi; **mỗi use case chỉ một** | Có |
| Extension (alternative) | Chuỗi khác main scenario nhưng cuối cùng vẫn đạt mục tiêu | Có |
| Exception | Chuỗi không đạt mục tiêu do hành động bất ngờ (dùng sai, input invalid) | Không |

- **Không có vòng lặp:** mỗi scenario test bằng một test case riêng, test được mọi scenario.
- **Có vòng lặp:** số path có thể vô hạn → dùng **simple loop coverage**: vòng chạy 0 lần, đúng 1 lần, hơn 1 lần (điển hình), tối đa (nếu được).
- **Coverage:** số scenario đã chạy / tổng scenario đã xác định. Một scenario có thể cần nhiều test case (vd thêm EP, BVA cho biến trong scenario).
- Thường ở system hoặc acceptance testing dưới dạng end-to-end, tập trung functional suitability; cũng dùng ở test level khác và non-functional testing (scenario trong operational profile).

**Bẫy:** gọi luồng "thẻ bị từ chối, khách chọn ví điện tử và thanh toán thành công" là exception. Đó là **extension** vì vẫn đạt mục tiêu.

Nguồn: CTAL-TA v4.0, mục 3.2.3.

## Giải thích chi tiết: 3.3 rule-based

### Rút gọn decision table và checksum (TA-3.3.1)

Theo syllabus mục 3.3.1 (ký hiệu theo OMG DMN 2024), decision table testing ở CTAL-TA đi sâu hơn CTFL:
- **Bảng đầy đủ** trả lời "mọi tổ hợp condition là gì": số rule = tích số giá trị các condition, tăng theo hàm mũ.
- **Bảng rút gọn** trả lời "bảng tương đương với ít rule hơn là gì": gộp rule bằng toán tử don't care `–`.

| | **Bảng đầy đủ (hoặc bảng gốc)** | **Bảng rút gọn** |
|---|---|---|
| Ý chính | Liệt kê mọi tổ hợp giá trị condition | Gộp các rule action-equivalent chỉ khác nhau ở một condition và phủ **mọi** giá trị của condition đó, thay bằng `–` |
| Vấn đề nằm ở | Quá nhiều rule | Kết quả phụ thuộc thứ tự gộp, không luôn tối ưu; có thể sinh overlap nếu gộp sai |
| Cách xử lý theo syllabus | Nên bỏ rule infeasible trước khi gộp | TA kiểm còn gộp được nữa không; dùng checksum để phát hiện overlap và gap |
| Ngoại lệ / lưu ý | Risk cao → không rút gọn, đo coverage trên các cột feasible của bảng đầy đủ | Khi cài test cho rule có `–`, TA phải chọn giá trị cụ thể vì `–` đại diện ít nhất hai giá trị |
| Nguồn gốc | OMG DMN 2024 | Như bên trái |

**Bốn tiêu chí review decision table:**
- **Consistency:** hai rule khác nhau cùng áp cho một tổ hợp thì phải action-equivalent.
- **Feasibility:** không có rule infeasible.
- **Completeness:** không thiếu tổ hợp feasible nào.
- **Correctness:** rule mô tả đúng hành vi mong muốn.
- Ngoài ra nên không overlap: mỗi tổ hợp có tối đa một rule áp dụng.

**Checksum:**
- Rule không có `–` được 1 điểm; mỗi `–` nhân điểm với số giá trị của condition đó; tổng điểm là checksum.
- Checksum rút gọn **<** bản gốc → bảng rút gọn **thiếu** (incomplete).
- Checksum rút gọn **>** bản gốc → có **overlap** hoặc có rule thừa (vd tổ hợp infeasible).
- **Bằng nhau** → nếu rút gọn đúng thì bằng; nhưng bằng nhau **chưa đủ** chứng minh tương đương.

**Coverage:** số cột đã chạy / tổng cột **feasible**.

**Bẫy:** checksum bằng nhau thì kết luận bảng đúng. Sai: một overlap và một gap có thể bù trừ nhau (xem câu luyện 7).

Nguồn: CTAL-TA v4.0, mục 3.3.1.

### Metamorphic testing và các kỹ thuật oracle khác (TA-3.3.2)

Theo syllabus mục 3.3.2, metamorphic testing (MT) sinh follow-up test case từ source test case dựa trên metamorphic relation (MR). MR mô tả một thuộc tính của test item: thay đổi ở input phản ánh thế nào ở expected result.

| | **Metamorphic testing** | **Property-based testing (1.3.4)** |
|---|---|---|
| Ý chính | Quan hệ **giữa** source và follow-up test case | Thuộc tính quan hệ input và expected result **trong** từng test case |
| Đánh giá | Gộp source và follow-up thành một test procedure, đánh giá chung; thỏa MR thì pass | Mỗi test case pass / fail riêng |
| Khi fail | Debug để biết test case nào trong nhóm đã fail | |

- Ví dụ của syllabus (diễn giải): hàm tính trung bình; MR1: hoán vị dãy số không đổi trung bình; MR2: nhân mọi số với x thì trung bình nhân x; có thể kết hợp MR (hoán vị và nhân 2).
- Dùng được khi có **test oracle problem**: không biết kết quả tuyệt đối của từng test case, chỉ kiểm quan hệ (ví dụ syllabus: chương trình AI dự đoán tuổi thọ; tăng số điếu thuốc thì tuổi dự đoán phải giảm).
- **Không có coverage measure được công nhận**; phủ mỗi MR một lần là không đủ. Kết hợp với random testing để sinh nhiều source và follow-up test case.
- Dùng được cho hầu hết test item, cả functional và non-functional (load testing, installability testing); là kỹ thuật được ưu tiên cho hệ thống AI.

**Mẹo đề thi:**
- Phương án đúng thường có dạng (diễn giải): "follow-up input = biến đổi của source input; expected = quan hệ với **output của source**", không phải một con số tuyệt đối biết trước.
- **Bẫy:** follow-up test case có input không liên quan source (vd đổi hẳn từ khóa tìm kiếm) không phải follow-up theo MR.

Nguồn: CTAL-TA v4.0, mục 3.3.2.

## Giải thích chi tiết: 3.4 experience-based

### Test charter và session sheet (TA-3.4.1)

Theo syllabus mục 3.4.1:
- **Test charter** trả lời "**phiên test này đi tìm gì**": mission, scope, objective, giới hạn, thời gian, risk.
- **Session sheet** trả lời "**phiên test đã thấy gì**": test log gồm câu hỏi, quan sát, ý tưởng cho lần sau, cùng kết quả test.

| | **Test charter** | **Session sheet** |
|---|---|---|
| Ý chính | Mission của test session; lộ trình, tạo cấu trúc mà vẫn cho phép khám phá | Ghi lại trong khi test |
| Nội dung theo syllabus | Mission "Explore [target] With [resources] To discover [information]" + thông tin thêm: tổ chức (thời lượng, giờ bắt đầu, tên tester), test objective, test scope (vùng quan tâm, test level, kỹ thuật, test idea, exit criteria, ưu tiên, phạm vi và **cái không test**), entry criteria, thông tin sản phẩm, limitations (điều sản phẩm **không bao giờ** được làm), mô tả môi trường, nguồn dữ liệu và tool, thông tin lịch sử (defect cũ, câu hỏi mở), ràng buộc và risk | Câu hỏi, quan sát, ý tưởng, kết quả |
| Ngoại lệ / lưu ý | Charter **không** chỉ định test suite sẽ chạy; càng chi tiết (vd chỉ định kỹ thuật) càng giới hạn sự linh hoạt; thêm "điều hệ thống chắc chắn không làm được" giúp giảm báo false-positive | |
| Nguồn gốc | Hendrickson, 2013; Ghazi et al., 2017 | |

- Yếu tố ảnh hưởng thiết kế charter: khách hàng và requirement (kể cả user journey map), sản phẩm (luồng chức năng, mục tiêu chính, tính năng, thiết kế, interface), quản lý dự án (thời gian, mục đích, công sức ước tính, giá trị kinh doanh).
- Ba phần của mission: **[target]** cái cần khám phá (vùng, tính năng, risk, component, requirement); **[resources]** cái TA dùng (test data, cấu hình, tool, hạn chế, heuristic, phụ thuộc); **[information]** loại thông tin muốn tìm (đánh giá quality characteristic, loại defect mong đợi, vi phạm chuẩn).

**Ví dụ mission đúng khuôn (tự đặt):** "Explore màn hình hoàn tiền **with** các đơn đã giao một phần và tài khoản ví bị khóa **to discover** sai lệch số tiền hoàn và thông báo lỗi khó hiểu".

**Bẫy:** đặt tên tool vào [target] hoặc đặt loại defect vào [resources]. Kiểm từng phần theo định nghĩa.

Nguồn: CTAL-TA v4.0, mục 3.4.1.

### Read-do checklist và do-confirm checklist (TA-3.4.2)

Theo syllabus mục 3.4.2:
- **Read-do** trả lời "**phải làm cụ thể những gì**": item chứa thành phần chính cho một quy trình, vd các input invalid cụ thể cho một ô nhập.
- **Do-confirm** trả lời "**đã nghĩ tới điều này chưa**": item là gợi ý tư duy để khám phá thêm, vd kiểm kết quả tìm kiếm có liên quan không.

Các bước dựng checklist theo syllabus:
1. Xác định scope, objective, format (ảnh hưởng độ sâu và độ chi tiết).
2. Thu thập thông tin cho item: chuyên gia, defect library, defect taxonomy, tài liệu, phân tích risk, test case, scenario.
3. Viết item: rõ, cụ thể, không mơ hồ, nhất quán, liên quan, bảo trì được, hành động được, đo được; dạng **câu hỏi trả lời yes / no / not applicable**; gán ưu tiên theo tầm quan trọng, tác động, risk.
4. Cấu trúc, gom nhóm theo vùng chức năng, vai trò user, test level hoặc tiêu chí khác.
- Dùng template, chuẩn có sẵn khi được; checklist **không bao giờ hoàn tất**, phải xem lại liên tục; chia sẻ để tăng nhất quán.
- Checklist không phải hướng dẫn "how-to" đầy đủ mà là công cụ nhanh, gọn cho người có chuyên môn.

**Ví dụ item tốt và chưa tốt (tự đặt):**
- Tốt: "Ô số điện thoại có từ chối chuỗi chứa chữ cái không?" (câu hỏi yes / no, cụ thể, đo được).
- Chưa tốt: "Kiểm tra kỹ ô số điện thoại" (không phải câu hỏi, mơ hồ, không đo được).

**Bẫy:** "checklist nên là hướng dẫn chi tiết từng bước cho người mới". Sai với syllabus.

Nguồn: CTAL-TA v4.0, mục 3.4.2.

### Crowd testing: lợi ích và giới hạn (TA-3.4.3)

| Lợi ích | Giới hạn |
|---|---|
| Môi trường đa dạng (vùng địa lý, thiết bị, trình duyệt, mạng) | Chất lượng test không ổn định, phụ thuộc kỹ năng từng người (có thể không quan trọng khi mục tiêu là phản hồi trải nghiệm) |
| Linh hoạt hơn, dễ mở rộng cho nhiều test trong thời gian ngắn | Khó giao tiếp: múi giờ, văn hóa, ngôn ngữ |
| Chi phí thấp hơn duy trì đội in-house lớn hoặc thuê dịch vụ ngoài | Security: chia sẻ phần mềm cho người ngoài gây risk bảo mật, có biện pháp giảm |
| Phản hồi nhanh | Tài liệu và báo cáo: quản lý nhiều phát hiện, trùng lặp, false-positive |
| Góc nhìn người dùng thật, có giá trị trong user acceptance testing | |
| Variability: ít lặp lại được, nhưng phủ rộng hơn, tăng khả năng tìm defect | |

- Crowd testing **không thay** TA dùng kỹ thuật test, nhưng tăng coverage môi trường đa dạng.
- **Bẫy:** variability vừa là giới hạn (khó lặp lại) vừa được syllabus xếp vào lợi ích (phủ rộng hơn).

Nguồn: CTAL-TA v4.0, mục 3.4.3.

## Giải thích chi tiết: 3.5 chọn kỹ thuật

### Chọn kỹ thuật theo loại defect và yếu tố bối cảnh (TA-3.5.1, K4)

| Nhóm kỹ thuật | Phát hiện tốt loại defect |
|---|---|
| Data-based | Xử lý dữ liệu, cài đặt domain, giao diện người dùng, phép tính, tổ hợp tham số |
| Behavior-based | Defect requirement của user: thiếu tính năng, defect giao tiếp, defect xử lý |
| Rule-based | Defect trong logic và control flow |

| Yếu tố | Syllabus nói |
|---|---|
| Test objective | Hướng chọn kỹ thuật, phụ thuộc loại hệ thống (vd domain testing cho tính toán kỹ thuật, decision table cho quản lý rủi ro tín dụng) |
| Product risk | Risk càng cao, coverage càng chặt (vd mọi tổ hợp thay vì pairwise), nhưng cân với công sức; experience-based khi khó định nghĩa coverage, risk thấp, hoặc lịch gấp |
| Test basis | Đặc tả dùng model → kỹ thuật dựa trên model; khó có oracle → metamorphic hoặc experience-based |
| Loại defect lặp lại | Chọn kỹ thuật nhắm loại đó (vd checklist-based); muốn tìm defect giống trước → dùng lại kỹ thuật đã thành công |
| Kiến thức tester | Chưa quen kỹ thuật thì không dùng cho việc critical; ít domain knowledge thì exploratory có thể kém hiệu quả |
| SDLC | Sequential hợp kỹ thuật formal hơn; iterative hợp kỹ thuật nhẹ (experience-based) hoặc khi tự động hóa được test design |
| Hợp đồng, khách hàng | Có thể yêu cầu cụ thể (vd acceptance criteria dạng scenario → scenario-based) |
| Quy định | Chuẩn có thể bắt buộc kỹ thuật (vd ISO 26262 yêu cầu EP, BVA, error guessing tùy ASIL) |
| Ràng buộc dự án | Thời gian, ngân sách hạn chế kỹ thuật tốn thời gian hoặc tài nguyên |

**Kết hợp kỹ thuật (syllabus nêu):**
- BVA cho guard condition trong state transition testing.
- Domain testing trong scenario-based testing để xác định giá trị condition của decision table hoặc biến.
- Scenario-based + decision coverage (white-box, CTAL-TTA) để phủ chặt các quyết định trong business process (vd process cycle testing).
- Scenario-based + round-trip coverage cho risk của hoạt động chu kỳ trong business process.

**Cách làm câu K4 (diễn giải):**
1. Gạch chân **loại defect / risk** trong tình huống.
2. Ánh xạ sang nhóm kỹ thuật bằng bảng loại defect.
3. Lọc bằng yếu tố bối cảnh: oracle có không, có model không, tester quen không, risk cao hay thấp, lịch gấp không.
4. Loại phương án dùng kỹ thuật đúng nhóm nhưng sai bối cảnh (vd exploratory khi tester không có domain knowledge).

Nguồn: CTAL-TA v4.0, mục 3.5.1.

### Lợi ích và risk của tự động hóa test design (TA-3.5.2)

- Cách làm: TA tạo test model, tool tự sinh testware (vd state model, tool model-based testing sinh test cho round-trip coverage).

| 9 lợi ích | Ý ngắn |
|---|---|
| Defect prevention | Modeling đánh giá chất lượng test basis |
| Extended capability | Áp dụng kỹ thuật và tiêu chí phức tạp hơn (combinatorial, random, N-switch) |
| Improved comprehensibility | Tiêu chí chọn test trong tool chỉ rõ test condition, giải thích coverage dễ hơn |
| Less repetitive work | Sinh testware từ model, bớt việc tay |
| Less maintenance efforts | Model là single source of truth, chỉ bảo trì model |
| Less defective testware | Testware do tool sinh có chất lượng và nhất quán cao hơn |
| Enhanced team collaboration | Stakeholder review model |
| Enhanced traceability | Liên kết phần tử model với test condition, test case sinh ra thừa hưởng |
| Various output formats | Sinh nhiều định dạng cho tool khác |

- **Risk:** bỏ sót test condition không thể hiện trong model; đánh giá thấp công bảo trì model; stakeholder thấy model khó hiểu; risk chung của test automation (CTFL 6.2).
- **Bẫy:** "less maintenance efforts" là lợi ích, nhưng "đánh giá thấp công bảo trì **model**" là risk; hai ý không mâu thuẫn.

Nguồn: CTAL-TA v4.0, mục 3.5.2.

## Làm mẫu

### Bài 1: domain testing hai biến (TA-3.1.1)

Đặc tả (tự đặt): miễn phí vận chuyển khi **cân nặng ≤ 20 kg AND giá trị đơn > 50 USD**. Cân nặng chính xác tới 0,1 kg, giá trị tới 0,01 USD.

**Bước 1: border.**

| Border | Biểu thức | Loại |
|---|---|---|
| B1 | weight ≤ 20 | Đóng |
| B2 | value > 50 | Mở |

**Bước 2: simplified domain coverage (1 ON + 1 OFF mỗi border).** Mỗi điểm chọn sao cho biến kia nằm trong partition.

| Điểm | weight | value | Vai trò | Kết quả mong đợi |
|---|---|---|---|---|
| P1 | 20,0 | 80,00 | ON của B1 (trên border đóng) | Miễn phí |
| P2 | 20,1 | 80,00 | OFF của B1 (ngoài, gần nhất) | Tính phí |
| P3 | 10,0 | 50,01 | ON của B2 (trong, gần nhất) | Miễn phí |
| P4 | 10,0 | 50,00 | OFF của B2 (trên border mở) | Tính phí |

→ Simplified: **4** coverage item.

**Bước 3: reliable domain coverage (thêm IN và OUT mỗi border).**

| Điểm | weight | value | Vai trò |
|---|---|---|---|
| P5 | 10,0 | 80,00 | IN chung cho B1 và B2 (dùng chung được, syllabus cho phép tối ưu) |
| P6 | 25,0 | 80,00 | OUT của B1 |
| P7 | 10,0 | 30,00 | OUT của B2 |

→ Reliable: 8 coverage item nếu không dùng chung (4 mỗi border × 2), **7** nếu dùng chung một IN.

→ Tối ưu thêm: **6** coverage item. Điểm ON/OFF của border này có thể làm IN cho border kia nếu nó nằm trong partition và không nằm trên border kia: P1 (20,0; 80,00) là ON của B1 nhưng nằm trong và không chạm B2 (value 80,00 > 50) nên làm IN cho B2; P3 (10,0; 50,01) là ON của B2 nhưng nằm trong và không chạm B1 (weight 10,0 < 20) nên làm IN cho B1. Khi đó bỏ được P5: P1–P4 cộng P6, P7 = 6.
- Nguồn: mục 3.1.1 cho phép tối ưu bằng cách dùng cùng một coverage item cho nhiều border (ví dụ syllabus nêu: IN chung, hoặc cặp ON/OFF dùng cho border của partition kề bên). Cách dùng ON của border này làm IN của border kia là nhận định suy ra từ nguyên tắc đó, syllabus không nêu ví dụ này.

**Bước 4: lỗi mà từng điểm bắt.**
- Dev cài `weight < 20` → P1 (20,0) bị tính phí, lộ lỗi.
- Dev cài `value ≥ 50` → P4 (50,00) được miễn phí, lộ lỗi.
- Dev cài hằng số sai `weight ≤ 25` → P2 (20,1) được miễn phí, lộ lỗi.

### Bài 2: base choice và pairwise có ràng buộc (TA-3.1.2)

Tham số (tự đặt): Browser {Chrome, Firefox, Safari} · OS {Windows, macOS} · Language {EN, VI}.

**Mọi tổ hợp:** 3 × 2 × 2 = **12**.

**Base choice:** base = (Chrome, Windows, EN). Số test = 1 + (3 − 1) + (2 − 1) + (2 − 1) = **5**.

| # | Browser | OS | Language | Ghi chú |
|---|---|---|---|---|
| 1 | Chrome | Windows | EN | Base |
| 2 | Firefox | Windows | EN | Đổi Browser |
| 3 | Safari | Windows | EN | Đổi Browser |
| 4 | Chrome | macOS | EN | Đổi OS |
| 5 | Chrome | Windows | VI | Đổi Language |

**Pairwise, không ràng buộc.** Coverage item: Browser–OS 6 cặp, Browser–Language 6 cặp, OS–Language 4 cặp = **16 cặp**. Cận dưới = 3 × 2 = 6.

| # | Browser | OS | Language |
|---|---|---|---|
| 1 | Chrome | Windows | EN |
| 2 | Chrome | macOS | VI |
| 3 | Firefox | Windows | VI |
| 4 | Firefox | macOS | EN |
| 5 | Safari | Windows | EN |
| 6 | Safari | macOS | VI |

Kiểm: mỗi Browser có cả hai OS và cả hai Language; OS–Language có Windows-EN (1, 5), Windows-VI (3), macOS-EN (4), macOS-VI (2, 6) → đủ 16 cặp với **6** test.

**Pairwise, ràng buộc "Safari chỉ chạy trên macOS".** Cặp (Safari, Windows) infeasible → còn 15 cặp.
- Safari phải đi với EN và VI, cả hai đều trên macOS → cần 2 dòng Safari-macOS.
- Chrome và Firefox mỗi cái cần Windows, macOS, EN, VI → tối thiểu 2 dòng mỗi browser.
- Bộ: (Chrome, Windows, EN), (Chrome, macOS, VI), (Firefox, Windows, VI), (Firefox, macOS, EN), (Safari, macOS, EN), (Safari, macOS, VI) → **6** test; OS–Language vẫn đủ.
- Không thể 5 vì 2 + 2 + 2 = 6 dòng là bắt buộc.

### Bài 3: đếm N-switch (TA-3.2.2)

Model trình phát nhạc (tự đặt):

| Transition | Từ | Sự kiện | Đến |
|---|---|---|---|
| T1 | Idle | play | Playing |
| T2 | Playing | pause | Paused |
| T3 | Paused | resume | Playing |
| T4 | Playing | stop | Idle |
| T5 | Paused | stop | Idle |

- **0-switch** = số transition hợp lệ = **5**.
- **1-switch:**

| State | Vào | Ra | Số 1-switch |
|---|---|---|---|
| Idle | T4, T5 | T1 | 2 × 1 = 2 |
| Playing | T1, T3 | T2, T4 | 2 × 2 = 4 |
| Paused | T2 | T3, T5 | 1 × 2 = 2 |
| **Tổng** | | | **8** |

- Liệt kê 1-switch: T4-T1, T5-T1, T1-T2, T1-T4, T3-T2, T3-T4, T2-T3, T2-T5.
- **Round trip** (theo định nghĩa): Idle → Playing → Idle (T1, T4); Idle → Playing → Paused → Idle (T1, T2, T5); Playing → Paused → Playing (T2, T3).
- Dãy Idle → Playing → Paused → Playing → Idle **không** phải round trip: Playing xuất hiện hai lần ở giữa.

### Bài 4: rút gọn decision table và checksum (TA-3.3.1)

Quy tắc giảm giá (tự đặt): C1 Hội viên (Y / N) · C2 Đơn ≥ 100 USD (Y / N) · C3 Thanh toán (Card / Cash / Voucher). Bảng đầy đủ: 2 × 2 × 3 = **12** rule.
- Hội viên và đơn ≥ 100: giảm 10 % (mọi cách thanh toán).
- Hội viên và đơn < 100: giảm 5 % nếu Card, không giảm nếu Cash hoặc Voucher.
- Không phải hội viên: không giảm.

**Bảng rút gọn:**

| Rule | C1 | C2 | C3 | Action | Điểm checksum |
|---|---|---|---|---|---|
| R1 | Y | Y | – | 10 % | 3 |
| R2 | Y | N | Card | 5 % | 1 |
| R3 | Y | N | Cash | 0 % | 1 |
| R4 | Y | N | Voucher | 0 % | 1 |
| R5 | N | – | – | 0 % | 2 × 3 = 6 |
| **Tổng** | | | | | **12** |

- R3 và R4 cùng action nhưng **không** gộp được: chúng chỉ phủ 2 trong 3 giá trị của C3; `–` phải phủ mọi giá trị.
- Checksum 12 = bảng đầy đủ, phù hợp với rút gọn đúng (nhưng vẫn phải kiểm tương đương).
- Decision table coverage của bảng rút gọn: 5 cột; nếu risk cao thì test trên 12 cột feasible của bảng đầy đủ.

### Bài 5: viết test charter (TA-3.4.1)

Tình huống (tự đặt): ứng dụng đặt lịch khám vừa thêm tính năng đổi lịch; defect cũ hay gặp ở múi giờ; phiên 60 phút.

| Mục | Nội dung |
|---|---|
| Mission | Explore chức năng đổi lịch khám **with** tài khoản ở hai múi giờ khác nhau và lịch sát nửa đêm **to discover** lịch bị lệch giờ hoặc trùng chỗ |
| Tổ chức | 60 phút, tester A, 2027-02-03 09:00 |
| Scope | Đổi lịch từ app di động; **không** test thanh toán phí đổi lịch |
| Entry criteria | Bản build có tính năng đổi lịch đã qua smoke test |
| Limitations | Hệ thống không bao giờ được cho hai bệnh nhân cùng khung giờ một bác sĩ |
| Lịch sử | Defect cũ về múi giờ ở màn hình đặt lịch |
| Risk | Bệnh nhân đến sai giờ |

## Câu luyện tập

**Câu 1** · K3 · TA-3.1.1

An equivalence partition is defined by x + y ≤ 10 AND x ≥ 0, where x and y are integers. The following tests have already been designed: (3, 7), (3, 8) and (0, 5).<br>
*Một equivalence partition được định nghĩa bởi x + y ≤ 10 AND x ≥ 0, trong đó x và y là số nguyên. Các test sau đã được thiết kế: (3, 7), (3, 8) và (0, 5).*

Which additional test is needed to achieve simplified domain coverage?<br>
*Cần thêm test nào để đạt simplified domain coverage?*

a) (0, 10)<br>
*(0, 10)*

b) (−1, 5)<br>
*(−1, 5)*

c) (5, 5)<br>
*(5, 5)*

d) (−5, 20)<br>
*(−5, 20)*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · TA-3.1.1

b) is correct: both borders are closed. For x + y ≤ 10, (3, 7) is the ON point and (3, 8) is the OFF point. For x ≥ 0, (0, 5) is the ON point; the missing OFF point must lie outside the partition and be closest to the border: (−1, 5).<br>
*b) đúng: cả hai border đều đóng. Với x + y ≤ 10, (3, 7) là ON, (3, 8) là OFF. Với x ≥ 0, (0, 5) là ON; còn thiếu OFF nằm ngoài partition và gần border nhất: (−1, 5).*

a) (0, 10) lies on both borders, so it is an ON point, not an OFF point.<br>
*a) (0, 10) nằm trên cả hai border, nên là ON, không phải OFF.*

c) (5, 5) is another ON point for x + y ≤ 10.<br>
*c) (5, 5) là thêm một ON của x + y ≤ 10.*

d) (−5, 20) is outside the partition but not closest to the border, so it is an OUT point.<br>
*d) (−5, 20) nằm ngoài partition nhưng không gần border nhất, nên là OUT.*

Nguồn: CTAL-TA v4.0, mục 3.1.1
</details>

**Câu 2** · K3 · TA-3.1.2

A delivery app has four parameters: Payment {Card, Wallet, Cash on delivery}, Delivery {Standard, Express}, Region {North, Central, South} and Gift wrap {Yes, No}. How many test cases are needed for base choice coverage?<br>
*Một app giao hàng có bốn tham số: Thanh toán {Card, Wallet, Cash on delivery}, Giao hàng {Standard, Express}, Vùng {North, Central, South} và Gói quà {Yes, No}. Cần bao nhiêu test case để đạt base choice coverage?*

a) 6<br>
*6*

b) 7<br>
*7*

c) 10<br>
*10*

d) 36<br>
*36*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · TA-3.1.2

b) is correct: one base coverage item plus one item for each non-base value: 1 + (3 − 1) + (2 − 1) + (3 − 1) + (2 − 1) = 7.<br>
*b) đúng: một base coverage item cộng một item cho mỗi giá trị non-base: 1 + (3 − 1) + (2 − 1) + (3 − 1) + (2 − 1) = 7.*

a) 6 forgets the base coverage item.<br>
*a) 6 quên base coverage item.*

c) 10 is the sum of all values, not the base choice count.<br>
*c) 10 là tổng số giá trị, không phải số test base choice.*

d) 36 = 3 × 2 × 3 × 2 is the number of all combinations.<br>
*d) 36 = 3 × 2 × 3 × 2 là số mọi tổ hợp.*

Nguồn: CTAL-TA v4.0, mục 3.1.2
</details>

**Câu 3** · K2 · TA-3.1.3

Which statement about random testing is correct?<br>
*Phát biểu nào về random testing là đúng?*

a) Its exit criteria are usually based on the decision coverage achieved<br>
*Exit criteria của nó thường dựa trên decision coverage đạt được*

b) For verification purposes, a distribution based on operational profiles is recommended<br>
*Với mục đích verification, nên dùng phân bố dựa trên operational profile*

c) It needs detailed domain knowledge to select the input values<br>
*Nó cần domain knowledge chi tiết để chọn giá trị input*

d) It often depends on an automated test oracle to provide the expected results<br>
*Nó thường phụ thuộc vào test oracle tự động để có expected result*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · TA-3.1.3

d) is correct: expected results come from a test oracle, and in most cases this has to be an automated oracle; relying on it is listed as a limitation.<br>
*d) đúng: expected result được thêm bằng test oracle, thường phải là oracle tự động; phụ thuộc oracle tự động là một giới hạn được nêu.*

a) random testing lacks recognized coverage criteria; exit criteria rely on number of tests or testing time.<br>
*a) random testing không có coverage criteria được công nhận; exit criteria dựa vào số test hoặc thời gian.*

b) operational profiles are recommended for validation; verification needs a usage-agnostic distribution.<br>
*b) operational profile được khuyên cho validation; verification cần phân bố không theo cách dùng.*

c) random testing is especially valuable when domain knowledge is limited.<br>
*c) random testing đặc biệt có giá trị khi domain knowledge hạn chế.*

Nguồn: CTAL-TA v4.0, mục 3.1.3
</details>

**Câu 4** · K2 · TA-3.2.1

While building a CRUD matrix for a library system, the test analyst notices that no function deletes the entity "Reservation". Which statement BEST describes this finding?<br>
*Khi dựng CRUD matrix cho hệ thống thư viện, test analyst nhận thấy không function nào xóa entity "Reservation". Phát biểu nào mô tả phát hiện này ĐÚNG NHẤT?*

a) It is a result of consistency testing and proves a data integrity defect in the deletion function<br>
*Đây là kết quả của consistency testing và chứng minh có defect toàn vẹn dữ liệu ở chức năng xóa*

b) It is an anomaly found by completeness testing that requires investigation<br>
*Đây là anomaly do completeness testing tìm ra, cần điều tra*

c) It is a result of dynamic testing that reduces CRUD coverage to 75%<br>
*Đây là kết quả dynamic testing làm CRUD coverage giảm còn 75%*

d) It is acceptable because read operations are always implicit<br>
*Điều này chấp nhận được vì thao tác read luôn ngầm định*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · TA-3.2.1

b) is correct: completeness testing is static testing that checks whether C, R, U and D occur for every entity; a missing operation is an anomaly that requires investigation.<br>
*b) đúng: completeness testing là static testing, kiểm mỗi entity có đủ C, R, U, D không; thiếu một thao tác là anomaly cần điều tra.*

a) consistency testing is dynamic and checks how functions interact; an anomaly is not yet a proven defect.<br>
*a) consistency testing là dynamic, kiểm các function tương tác; anomaly chưa phải defect đã chứng minh.*

c) the finding comes from analyzing the matrix, which is static, and CRUD coverage is measured on executed operations.<br>
*c) phát hiện đến từ phân tích matrix, là static, và CRUD coverage đo trên thao tác đã chạy.*

d) the syllabus notes that reads are often implicit with C-U-D; it says nothing that makes a missing delete acceptable.<br>
*d) syllabus nói read thường ngầm đi với C-U-D; không có ý nào cho rằng thiếu delete là chấp nhận được.*

Nguồn: CTAL-TA v4.0, mục 3.2.1
</details>

**Câu 5** · K3 · TA-3.2.2

A document workflow has the following valid transitions:<br>
*Một workflow tài liệu có các transition hợp lệ sau:*

- T1: Draft → Submitted (submit)
- T2: Submitted → Approved (approve)
- T3: Submitted → Rejected (reject)
- T4: Rejected → Draft (edit)
- T5: Approved → Draft (reopen)

How many coverage items are required for 100% 1-switch coverage?<br>
*Cần bao nhiêu coverage item để đạt 100% 1-switch coverage?*

a) 4<br>
*4*

b) 5<br>
*5*

c) 6<br>
*6*

d) 8<br>
*8*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · TA-3.2.2

c) is correct: a 1-switch pairs one transition entering a state with one transition leaving it. Draft: 2 in (T4, T5) × 1 out (T1) = 2; Submitted: 1 × 2 = 2 (T1-T2, T1-T3); Approved: 1 × 1 = 1 (T2-T5); Rejected: 1 × 1 = 1 (T3-T4). Total 6.<br>
*c) đúng: 1-switch là cặp transition vào và ra tại một state. Draft: 2 vào (T4, T5) × 1 ra (T1) = 2; Submitted: 1 × 2 = 2 (T1-T2, T1-T3); Approved: 1 × 1 = 1 (T2-T5); Rejected: 1 × 1 = 1 (T3-T4). Tổng 6.*

a) 4 is the number of states.<br>
*a) 4 là số state.*

b) 5 is the number of transitions, which is 0-switch coverage.<br>
*b) 5 là số transition, tức 0-switch coverage.*

d) 8 counts Submitted as having two incoming transitions.<br>
*d) 8 là đếm Submitted có hai transition vào.*

Nguồn: CTAL-TA v4.0, mục 3.2.2
</details>

**Câu 6** · K3 · TA-3.2.3

A use case "Withdraw cash" has the following scenarios:<br>
*Use case "Rút tiền" có các scenario sau:*

- S1: the customer enters a valid PIN and amount, and receives the cash.<br>
*S1: khách nhập PIN và số tiền hợp lệ, nhận tiền.*
- S2: the customer enters a wrong PIN once, re-enters it correctly, and receives the cash.<br>
*S2: khách nhập sai PIN một lần, nhập lại đúng và nhận tiền.*
- S3: the requested amount is not available in the ATM; the customer chooses a smaller amount and receives the cash.<br>
*S3: số tiền yêu cầu không có sẵn trong ATM; khách chọn số nhỏ hơn và nhận tiền.*
- S4: the customer enters a wrong PIN three times and the card is retained.<br>
*S4: khách nhập sai PIN ba lần và thẻ bị giữ lại.*

Which classification of the scenarios is correct?<br>
*Cách phân loại scenario nào là đúng?*

a) S1 main scenario; S2, S3 and S4 extensions<br>
*S1 main scenario; S2, S3 và S4 là extension*

b) S1 and S2 main scenarios; S3 extension; S4 exception<br>
*S1 và S2 là main scenario; S3 là extension; S4 là exception*

c) S1 main scenario; S2 and S3 extensions; S4 exception<br>
*S1 main scenario; S2 và S3 là extension; S4 là exception*

d) S1 main scenario; S2 extension; S3 and S4 both exceptions<br>
*S1 main scenario; S2 là extension; S3 và S4 đều là exception*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · TA-3.2.3

c) is correct: a use case has only one main scenario (S1); S2 and S3 differ from it but still achieve the goal, so they are extensions; S4 does not achieve the goal, so it is an exception.<br>
*c) đúng: use case chỉ có một main scenario (S1); S2 và S3 khác main scenario nhưng vẫn đạt mục tiêu, nên là extension; S4 không đạt mục tiêu, nên là exception.*

a) S4 does not achieve the goal of the main scenario, so it cannot be an extension.<br>
*a) S4 không đạt mục tiêu của main scenario, nên không thể là extension.*

b) a use case can only have one main scenario.<br>
*b) use case chỉ có thể có một main scenario.*

d) in S3 the customer still receives cash, so the goal is achieved.<br>
*d) ở S3 khách vẫn nhận được tiền, nên mục tiêu vẫn đạt.*

Nguồn: CTAL-TA v4.0, mục 3.2.3
</details>

**Câu 7** · K3 · TA-3.3.1

A full decision table has the conditions Member (Y/N), Amount ≥ 100 (Y/N) and Payment (Card/Cash/Voucher), so it has 12 rules. A colleague proposes this minimized table:<br>
*Một decision table đầy đủ có các condition Hội viên (Y/N), Số tiền ≥ 100 (Y/N) và Thanh toán (Card/Cash/Voucher), nên có 12 rule. Một đồng nghiệp đề xuất bảng rút gọn sau:*

| Rule | Member | Amount ≥ 100 | Payment |
|---|---|---|---|
| R1 | Y | Y | – |
| R2 | Y | N | Card |
| R3 | – | N | Cash |
| R4 | N | – | – |

What can the test analyst conclude?<br>
*Test analyst có thể kết luận gì?*

a) The checksum is 12, so the minimized table is complete, consistent and has no overlapping rules<br>
*Checksum là 12, nên bảng rút gọn đầy đủ, nhất quán và không có rule chồng lấn*

b) The checksum is 12, but R3 overlaps R4 and the combination (Y, N, Voucher) is missing<br>
*Checksum là 12, nhưng R3 chồng lấn R4 và thiếu tổ hợp (Y, N, Voucher)*

c) The checksum is 11, so the minimized table is incomplete<br>
*Checksum là 11, nên bảng rút gọn bị thiếu*

d) The checksum is 13, so some rules overlap<br>
*Checksum là 13, nên có rule chồng lấn*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · TA-3.3.1

b) is correct: R1 = 3, R2 = 1, R3 = 2 (Member is "–"), R4 = 2 × 3 = 6; checksum = 12, equal to the full table. However, (N, N, Cash) is covered by both R3 and R4, and (Y, N, Voucher) is covered by no rule. Equal checksums alone do not guarantee equivalence.<br>
*b) đúng: R1 = 3, R2 = 1, R3 = 2 (Hội viên là "–"), R4 = 2 × 3 = 6; checksum = 12, bằng bảng đầy đủ. Nhưng (N, N, Cash) bị cả R3 và R4 phủ, còn (Y, N, Voucher) không rule nào phủ. Checksum bằng nhau không đủ để bảo đảm tương đương.*

a) ignores that equal checksums do not prove completeness or absence of overlaps.<br>
*a) bỏ qua việc checksum bằng nhau không chứng minh đầy đủ hay không chồng lấn.*

c) counts R3 as 1, but its "–" multiplies the score by 2.<br>
*c) tính R3 là 1, nhưng "–" của nó nhân điểm với 2.*

d) the checksum is 12, not 13.<br>
*d) checksum là 12, không phải 13.*

Nguồn: CTAL-TA v4.0, mục 3.3.1
</details>

**Câu 8** · K3 · TA-3.3.2

A product search returns 120 results for the query "laptop". The test analyst uses the metamorphic relation "adding a filter to a query cannot add new results". Which follow-up test case is consistent with this relation?<br>
*Chức năng tìm sản phẩm trả 120 kết quả cho truy vấn "laptop". Test analyst dùng metamorphic relation "thêm một bộ lọc vào truy vấn không thể làm xuất hiện kết quả mới". Follow-up test case nào phù hợp với relation này?*

a) Query "laptop" with the filter "brand = X"; expected: at most 120 results, all contained in the source results<br>
*Truy vấn "laptop" với bộ lọc "brand = X"; mong đợi: tối đa 120 kết quả, tất cả nằm trong kết quả của source*

b) Query "laptop" with the filter "brand = X"; expected: exactly 120 results<br>
*Truy vấn "laptop" với bộ lọc "brand = X"; mong đợi: đúng 120 kết quả*

c) Query "tablet" with the filter "brand = X"; expected: at most 120 results<br>
*Truy vấn "tablet" với bộ lọc "brand = X"; mong đợi: tối đa 120 kết quả*

d) Query "laptop" without any filters, repeated twice in a row; expected: more than 120 results, including new products<br>
*Truy vấn "laptop" không có bộ lọc, lặp lại hai lần liền; mong đợi: hơn 120 kết quả, có sản phẩm mới*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K3 · TA-3.3.2

a) is correct: the follow-up test case is derived from the source test case by changing its input according to the MR, and its expected result is expressed relative to the source result.<br>
*a) đúng: follow-up test case được tạo từ source test case bằng cách đổi input theo MR, và expected result được nêu theo quan hệ với kết quả của source.*

b) the MR allows fewer results; requiring exactly 120 is not what the relation states.<br>
*b) MR cho phép ít kết quả hơn; đòi đúng 120 không phải điều relation nói.*

c) changing the query to "tablet" does not derive the input from the source test case.<br>
*c) đổi truy vấn thành "tablet" thì input không được tạo từ source test case.*

d) adds no filter and contradicts the relation's direction.<br>
*d) không thêm bộ lọc và đi ngược chiều của relation.*

Nguồn: CTAL-TA v4.0, mục 3.3.2
</details>

**Câu 9** · K3 · TA-3.4.1

A test analyst prepares a test charter for a new refund feature. Historical defects show wrong refund amounts for partially delivered orders. Which mission follows the format recommended in the syllabus BEST?<br>
*Test analyst chuẩn bị test charter cho tính năng hoàn tiền mới. Defect cũ cho thấy số tiền hoàn sai với đơn giao một phần. Mission nào theo đúng khuôn syllabus khuyến nghị NHẤT?*

a) Explore partially delivered orders with the refund feature to discover the test suites to execute<br>
*Explore các đơn giao một phần with tính năng hoàn tiền to discover các test suite cần chạy*

b) Explore the refund tool with wrong refund amounts to discover the partially delivered orders<br>
*Explore công cụ hoàn tiền with số tiền hoàn sai to discover các đơn giao một phần*

c) Explore the refund feature with partially delivered orders to discover incorrect refund amounts<br>
*Explore tính năng hoàn tiền with các đơn giao một phần to discover số tiền hoàn sai*

d) Execute all refund test cases with production data to discover whether the release can go live<br>
*Execute mọi test case hoàn tiền with dữ liệu production to discover bản phát hành có lên được không*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · TA-3.4.1

c) is correct: [target] is the feature to explore, [resources] is the test data used, and [information] is the type of defect the TA aims to find.<br>
*c) đúng: [target] là tính năng cần khám phá, [resources] là test data được dùng, [information] là loại defect TA muốn tìm.*

a) a test charter does not specify the test suites to be executed.<br>
*a) test charter không chỉ định test suite sẽ chạy.*

b) swaps the parts: the defect type is placed in [resources] and the test data in [information].<br>
*b) đảo các phần: loại defect bị đặt vào [resources], test data bị đặt vào [information].*

d) executing all scripted test cases is not an exploratory mission and does not use the format.<br>
*d) chạy mọi test case có sẵn không phải mission khám phá và không theo khuôn.*

Nguồn: CTAL-TA v4.0, mục 3.4.1
</details>

**Câu 10** · K4 · TA-3.5.1

A team develops software for an automotive braking controller. The software must follow ISO 26262, the requirements are partly given as a state model, and the test analysts are experienced with state transition testing. The highest risk is an incorrect reaction to unexpected sequences of sensor events. Which approach is MOST appropriate?<br>
*Một nhóm phát triển phần mềm cho bộ điều khiển phanh ô tô. Phần mềm phải theo ISO 26262, requirement có một phần được cho dưới dạng state model, và các test analyst có kinh nghiệm với state transition testing. Risk cao nhất là phản ứng sai trước chuỗi sự kiện cảm biến bất ngờ. Cách tiếp cận nào PHÙ HỢP NHẤT?*

a) Exploratory testing in short, time-boxed sessions by the most experienced testers, because the project schedule is tight<br>
*Exploratory testing theo phiên ngắn có giới hạn thời gian, do tester giàu kinh nghiệm nhất làm, vì lịch dự án gấp*

b) Pairwise testing of the configuration parameters of the controller<br>
*Pairwise testing các tham số cấu hình của bộ điều khiển*

c) Random testing with an operational profile, because no test oracle exists<br>
*Random testing với operational profile, vì không có test oracle*

d) State transition testing with a high N-switch coverage, combined with the techniques required by the standard<br>
*State transition testing với N-switch coverage cao, kết hợp với các kỹ thuật chuẩn yêu cầu*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K4 · TA-3.5.1

d) is correct: the test basis contains a state model, the testers know the technique, and 2-switch or higher coverage is recommended when the risk of failures caused by unexpected event sequences is high; the standard may require specific techniques depending on the ASIL.<br>
*d) đúng: test basis có state model, tester quen kỹ thuật, và 2-switch trở lên được khuyên khi risk failure do chuỗi sự kiện bất ngờ cao; chuẩn có thể bắt buộc kỹ thuật cụ thể tùy ASIL.*

a) experience-based testing suits low risk or when coverage is hard to define; here the risk is high and a model exists.<br>
*a) experience-based hợp khi risk thấp hoặc khó định nghĩa coverage; ở đây risk cao và có model.*

b) pairwise targets interaction failures of parameters, not sequences of events.<br>
*b) pairwise nhắm interaction failure của tham số, không phải chuỗi sự kiện.*

c) in model-based testing the test oracle can be formalized inside the test model, so the scenario does not show a missing oracle.<br>
*c) model-based testing có thể đưa test oracle vào test model, nên tình huống không cho thấy thiếu oracle.*

Nguồn: CTAL-TA v4.0, mục 1.3.4, 3.2.2, 3.5.1
</details>

## Bẫy của chương

- ON / OFF của border **mở** đảo so với border đóng.
- Reliable chỉ khác simplified ở border bất đẳng thức; `=` và `≠` giống nhau.
- Base choice ≠ each choice; base choice = 1 + Σ(nᵢ − 1).
- Random testing không có coverage criteria được công nhận.
- CRUD completeness là static, consistency là dynamic.
- N-switch chỉ gồm transition hợp lệ; 0-switch = valid transitions coverage.
- Use case chỉ có **một** main scenario; extension vẫn đạt mục tiêu.
- Checksum bằng nhau chưa đủ chứng minh tương đương; `–` phải phủ mọi giá trị.
- Decision table coverage tính trên cột **feasible**.
- Metamorphic testing không có coverage measure được công nhận.
- Test charter không chỉ định test suite.
- Checklist item viết dạng câu hỏi yes / no / not applicable.

## Nguồn

- Syllabus CTAL-TA v4.0 (2025-05-02), chương 3, mục 3.1 đến 3.5.2.
- Exam Structures & Rules Tables v1.21 (2026-11-09), bảng CTAL-TA v4.0.
- Câu luyện tập và ví dụ tự soạn theo LO, không lấy từ đề mẫu chính thức.
