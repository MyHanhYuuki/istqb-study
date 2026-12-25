# Công thức và cách tính CTFL

Mọi phép tính có thể ra trong đề CTFL v4.0.1, mỗi phép tính một công thức và một ví dụ nhỏ đã kiểm số.

- **Chứng chỉ**: CTFL v4.0.1
- **Chương**: 4, 5
- **LO**: FL-4.2.1, FL-4.2.2, FL-4.2.3, FL-4.2.4, FL-5.1.4, FL-5.1.5
- **Loại**: ôn nhanh
- **Thời gian**: ≈ 45 phút
- **Nguồn**: syllabus CTFL v4.0.1 mục 4.2, 4.3, 5.1.4, 5.1.5, 5.2, 5.3.1 (ghi ở từng phần)
- **Quy ước**: công thức hoặc cách đếm không viết thẳng trong syllabus thì ghi "diễn giải"
- **Ví dụ**: tự đặt, không lấy từ đề mẫu; mọi số đã tính lại

## Bảng tóm tắt

| Phép tính | Công thức | Mục |
|---|---|---|
| Coverage (mọi kỹ thuật) | số coverage item đã chạy / tổng coverage item × 100 % | 4.2, 4.3 |
| EP | coverage item = partition (cả invalid) | 4.2.1 |
| 2-value BVA | coverage item = boundary value | 4.2.2 |
| 3-value BVA | coverage item = boundary value + hai hàng xóm | 4.2.2 |
| Decision table | coverage item = cột feasible | 4.2.3 |
| State transition | all states / valid transitions / all transitions | 4.2.4 |
| Statement coverage | statement đã chạy / executable statement | 4.3.1 |
| Branch coverage | branch đã chạy / tổng branch | 4.3.2 |
| Ratios | test effort = effort mới × tỉ lệ lịch sử | 5.1.4 |
| Extrapolation | ngoại suy từ số đo sớm, vd trung bình 3 iteration gần nhất | 5.1.4 |
| Three-point | E = (a + 4m + b) / 6 · SD = (b − a) / 6 | 5.1.4 |
| Risk level định lượng | likelihood × impact | 5.2.3 |

## 1. Equivalence Partitioning (EP)

Syllabus mục 4.2.1 · FL-4.2.1.

- **Coverage** = số partition đã được ít nhất 1 test case chạm / tổng số partition đã xác định × 100 %.
- Tổng partition gồm cả **invalid partition**.
- **Each Choice coverage** (nhiều tập partition): mỗi partition của mỗi tập được chạm ít nhất 1 lần; không xét tổ hợp.
- Số test tối thiểu cho Each Choice, khi không có ràng buộc giữa các input = số partition của tập **lớn nhất** (diễn giải: mỗi test chạm 1 partition của mỗi tập cùng lúc).

Ví dụ 1 (một input): ô "số lượng" nhận số nguyên 1–20.

| Partition | Giá trị | Loại |
|---|---|---|
| P1 | ≤ 0 | invalid |
| P2 | 1–20 | valid |
| P3 | ≥ 21 | invalid |

- Bộ test {5, 12}: chỉ chạm P2 → 1 / 3 = **33,3 %**.
- Thêm {0, 25} → chạm cả 3 → **100 %**; số test tối thiểu cho 100 % là **3**.

Ví dụ 2 (Each Choice): phương thức thanh toán {thẻ, tiền mặt, ví} và loại khách {mới, cũ}.

| Test | Thanh toán | Loại khách |
|---|---|---|
| T1 | thẻ | mới |
| T2 | tiền mặt | cũ |
| T3 | ví | mới |

- Tổng partition: 3 + 2 = 5; ba test trên chạm đủ 5 → 100 % Each Choice.
- Không thể ít hơn 3 test vì tập "thanh toán" có 3 partition.
- Nếu đề có ràng buộc (vd ví chỉ dành cho khách cũ), phải kiểm từng tổ hợp còn hợp lệ trước khi đếm.

## 2. Boundary Value Analysis (BVA)

Syllabus mục 4.2.2 · FL-4.2.2.

- Chỉ dùng cho partition **có thứ tự**; boundary value = min và max của partition.
- **2-value**: mỗi biên có 2 coverage item: biên và hàng xóm gần nhất ở partition kề.
- **3-value**: mỗi biên có 3 coverage item: biên và hai hàng xóm.
- **Coverage 2-value** = boundary value đã chạy / tổng boundary value × 100 %.
- **Coverage 3-value** = (biên + hàng xóm) đã chạy / tổng (biên + hàng xóm) × 100 %.

Quy tắc đếm nhanh (diễn giải, suy ra từ định nghĩa): với n partition liền nhau trên trục số nguyên, hai đầu không bị chặn, mỗi partition bên trong có từ 4 giá trị trở lên:

| Đại lượng | Công thức | Lý do |
|---|---|---|
| Số "chỗ cắt" giữa hai partition | n − 1 | |
| Item 2-value | 2 × (n − 1) | Mỗi chỗ cắt k / k+1 cho 2 giá trị k, k+1 |
| Item 3-value | 4 × (n − 1) | Mỗi chỗ cắt cho 4 giá trị k−1, k, k+1, k+2 |

- Partition bên trong có ít hơn 4 giá trị thì item của hai chỗ cắt chồng nhau: phải liệt kê rồi bỏ trùng.
- Miền giá trị có mép cứng (vd độ dài chuỗi bắt đầu từ 0): giá trị mép là boundary value nhưng không có hàng xóm phía ngoài (cách giải này khớp đề mẫu B câu 21).

Ví dụ: phí ship theo số kg nguyên: 1–5 kg, 6–10 kg, 11–20 kg; dưới 1 và trên 20 không nhận.

```mermaid
flowchart LR
    A["≤ 0 invalid"] --- B["1 – 5"] --- C["6 – 10"] --- D["11 – 20"] --- E["≥ 21 invalid"]
```

- Partition: 5 (n = 5), chỗ cắt: 4 (0/1, 5/6, 10/11, 20/21).
- 2-value: {0, 1, 5, 6, 10, 11, 20, 21} → **8** = 2 × 4.
- 3-value: theo từng chỗ cắt {-1, 0, 1, 2}, {4, 5, 6, 7}, {9, 10, 11, 12}, {19, 20, 21, 22} → **16** = 4 × 4.
- Kiểm điều kiện: partition bên trong 1–5 (5 giá trị), 6–10 (5), 11–20 (10) đều ≥ 4 nên không chồng.
- Bộ test {1, 6, 15, 21}:
  - 2-value: chạm 1, 6, 21 (15 không phải biên) → 3 / 8 = **37,5 %**.
  - 3-value: chạm 1, 6, 21 → 3 / 16 = **18,75 %**.

## 3. Decision table

Syllabus mục 4.2.3 · FL-4.2.3.

- **Số cột của bảng đầy đủ** = tích số giá trị của các điều kiện; n điều kiện Boolean thì 2ⁿ cột (diễn giải: syllabus nói số rule tăng theo hàm mũ của số điều kiện).
- Bỏ cột **infeasible** (tổ hợp không thể xảy ra) để rút gọn; gộp cột mà một điều kiện không ảnh hưởng kết quả ("–") để tối thiểu hóa.
- **Coverage** = số cột feasible đã chạy / tổng cột feasible × 100 %.

Ví dụ: vé xem phim, 3 điều kiện Boolean: C1 "tuổi < 12", C2 "tuổi ≥ 60", C3 "có thẻ thành viên".

- Bảng đầy đủ: 2³ = **8** cột.
- C1 = T và C2 = T không thể cùng xảy ra → 2 cột infeasible (C3 = T hoặc F).
- Cột feasible: 8 − 2 = **6**.

| Rule | R1 | R2 | R3 | R4 | R5 | R6 |
|---|---|---|---|---|---|---|
| C1 tuổi < 12 | T | T | F | F | F | F |
| C2 tuổi ≥ 60 | F | F | T | T | F | F |
| C3 thẻ thành viên | T | F | T | F | T | F |

- Bộ test chạy R1, R3, R6 → 3 / 6 = **50 %**.
- Extended-entry: điều kiện "hạng thẻ" có 3 giá trị {không, bạc, vàng} và "cuối tuần" có 2 giá trị → bảng đầy đủ 3 × 2 = **6** cột.

## 4. State transition

Syllabus mục 4.2.4 · FL-4.2.4.

| Tiêu chí | Coverage item | Công thức | Ghi chú |
|---|---|---|---|
| All states | State | state đã đến / tổng state | Yếu nhất |
| Valid transitions (0-switch) | Valid transition | valid transition đã chạy / tổng valid transition | Dùng phổ biến nhất; 100 % ⇒ 100 % all states |
| All transitions | Valid + invalid transition trong state table | (valid đã chạy + invalid đã thử) / (tổng valid + tổng invalid) | 100 % ⇒ cả hai tiêu chí kia; tối thiểu cho phần mềm mission / safety-critical |

- Tổng ô của state table = số state × số event (cột event, kèm guard condition nếu có); ô trống là invalid transition (diễn giải từ mô tả state table ở 4.2.4).
- Mỗi test case chỉ nên thử **một** invalid transition để tránh defect masking, nên số test tối thiểu cho all transitions ≥ số invalid transition (diễn giải).

Ví dụ: trình phát nhạc, 3 state, 3 event.

```mermaid
stateDiagram-v2
    [*] --> Stopped
    Stopped --> Playing: play
    Playing --> Paused: pause
    Paused --> Playing: play
    Playing --> Stopped: stop
    Paused --> Stopped: stop
```

| State \ Event | play | pause | stop |
|---|---|---|---|
| Stopped | Playing | (trống) | (trống) |
| Playing | (trống) | Paused | Stopped |
| Paused | Playing | (trống) | Stopped |

- Valid transition: **5**; tổng ô: 3 × 3 = 9; invalid transition: 9 − 5 = **4**.
- All states: 1 test {play, pause} đi qua Stopped → Playing → Paused → 3 / 3 = 100 %.
- Valid transitions: 1 test {play, pause, play, stop, play, pause, stop} chạy đủ 5 transition → 100 % (nếu đề cho phép test đi tiếp sau khi quay về Stopped).
- Test {play, stop} chạy 2 / 5 valid transition = **40 %**; tính theo all transitions là 2 / 9 = **22,2 %**.
- All transitions: tối thiểu **4** test, mỗi test thử 1 trong 4 invalid transition (Stopped–pause, Stopped–stop, Playing–play, Paused–pause), các valid transition đan vào các test đó.

## 5. Statement coverage và branch coverage

Syllabus mục 4.3.1, 4.3.2 · FL-4.3.1, FL-4.3.2.

- **Statement coverage** = executable statement đã chạy / tổng executable statement × 100 %.
- **Branch coverage** = branch đã chạy / tổng branch × 100 %; branch là cạnh của control flow graph, gồm cả nhánh không điều kiện và có điều kiện.
- 100 % branch ⇒ 100 % statement; không có chiều ngược lại.

Ví dụ:

```text
1  read a
2  if a > 10 then
3      print "lớn"
4  else
5      print "nhỏ"
6  print "xong"
```

```mermaid
flowchart TD
    N1["1: read a"] --> N2{"2: a > 10"}
    N2 -- "True" --> N3["3: print lớn"]
    N2 -- "False" --> N5["5: print nhỏ"]
    N3 --> N6["6: print xong"]
    N5 --> N6
```

- Executable statement: dòng 1, 2, 3, 5, 6 → **5** (dòng `else` không tính, diễn giải).
- Branch: N1→N2, N2→N3, N2→N5, N3→N6, N5→N6 → **5** (cách vẽ node là diễn giải; đề thường cho sẵn đồ thị hoặc chỉ hỏi khái niệm).

| Bộ test | Statement chạy | Statement coverage | Branch chạy | Branch coverage |
|---|---|---|---|---|
| a = 15 | 1, 2, 3, 6 | 4 / 5 = **80 %** | N1→N2, N2→N3, N3→N6 | 3 / 5 = **60 %** |
| a = 5 | 1, 2, 5, 6 | 4 / 5 = **80 %** | N1→N2, N2→N5, N5→N6 | 3 / 5 = **60 %** |
| a = 15 và a = 5 | cả 5 | **100 %** | cả 5 | **100 %** |

Gộp coverage của nhiều test (diễn giải bằng phép hợp tập hợp):

- Hai test đạt c₁ và c₂ thì bộ gộp đạt từ max(c₁, c₂) đến min(100 %, c₁ + c₂).
- Ví dụ 45 % và 70 % → bộ gộp từ 70 % đến 100 %; không bao giờ là 115 %.

## 6. Ước lượng test effort

Syllabus mục 5.1.4 · FL-5.1.4.

| Kỹ thuật | Loại | Cách tính |
|---|---|---|
| Ratios | Metrics-based | Lấy tỉ lệ từ dự án trước của chính tổ chức, áp vào dự án mới |
| Extrapolation | Metrics-based | Đo sớm trong dự án hiện tại, ngoại suy phần còn lại bằng mô hình toán; hợp với SDLC lặp |
| Wideband Delphi | Expert-based | Từng chuyên gia ước lượng riêng, thảo luận khi lệch quá ngưỡng, ước lượng lại tới khi đồng thuận; Planning Poker là biến thể |
| Three-point | Expert-based | E = (a + 4m + b) / 6, SD = (b − a) / 6 |

Ratios, ví dụ:

- Dự án trước: tỉ lệ effort dev : test = 5 : 2.
- Dự án mới: dev dự kiến 500 person-day.
- Test effort = 500 × 2 / 5 = **200 person-day**.

Extrapolation, ví dụ:

- Test effort 3 iteration gần nhất: 30, 36, 33 person-hour.
- Ước lượng iteration tiếp theo = trung bình = (30 + 36 + 33) / 3 = **33 person-hour** (cách giống ví dụ của syllabus).
- Biến thể theo tốc độ (diễn giải, mô hình tuyến tính): 3 ngày đầu chạy 60 / 200 test case → 20 test case / ngày → 140 test case còn lại cần **7 ngày**.

Three-point, ví dụ:

- a (lạc quan nhất) = 4, m (khả dĩ nhất) = 10, b (bi quan nhất) = 22 person-hour.
- E = (4 + 4 × 10 + 22) / 6 = 66 / 6 = **11**.
- SD = (22 − 4) / 6 = 18 / 6 = **3**.
- Kết quả: 11 ± 3 person-hour, tức từ 8 đến 14.
- Bẫy: trung bình cộng (4 + 10 + 22) / 3 = 12 là **sai**; m được nhân 4.

## 7. Thứ tự chạy test (prioritization)

Syllabus mục 5.1.5 · FL-5.1.5.

- **Risk-based**: test phủ risk quan trọng nhất chạy trước.
- **Coverage-based**: test có coverage cao nhất chạy trước.
- **Additional coverage**: test coverage cao nhất chạy đầu; mỗi test tiếp theo là test thêm được nhiều coverage **mới** nhất.
- **Requirements-based**: theo priority của requirement (do stakeholder đặt) mà test truy vết tới.
- **Dependency**: test priority cao phụ thuộc test priority thấp thì test priority thấp chạy trước; cũng phải xét nguồn lực sẵn có.

Ví dụ, code có 10 statement:

| Test | Statement phủ | Coverage |
|---|---|---|
| T1 | 1–6 | 60 % |
| T2 | 1–5 | 50 % |
| T3 | 7–10 | 40 % |

- Coverage-based: **T1 → T2 → T3**.
- Additional coverage: T1 trước (6 statement); sau đó T2 thêm 0, T3 thêm 4 → **T1 → T3 → T2**.

## 8. Risk level

Syllabus mục 5.2.1, 5.2.3 · FL-5.2.1.

- Risk level do **risk likelihood** (xác suất xảy ra, lớn hơn 0 và nhỏ hơn 1) và **risk impact** (hậu quả) quyết định.
- Cách định lượng: risk level = likelihood × impact.
- Cách định tính: dùng risk matrix.

Ví dụ định lượng:

| Risk | Likelihood | Impact (triệu đồng) | Risk level |
|---|---|---|---|
| R1 thanh toán trừ tiền hai lần | 0,1 | 500 | 50 |
| R2 ảnh sản phẩm tải chậm | 0,6 | 20 | 12 |
| R3 sai thuế trên hóa đơn | 0,3 | 200 | 60 |

- Thứ tự xử lý / test: **R3 → R1 → R2**.

Ví dụ thang điểm (diễn giải, hay gặp ở dự án): likelihood 1–5 × impact 1–5; risk (4, 3) = 12 cao hơn risk (2, 5) = 10.

## 9. Metrics có tên trong syllabus nhưng không có công thức

Syllabus mục 5.3.1 chỉ nêu tên; công thức dưới đây là **diễn giải** theo cách dùng phổ biến, ít khả năng ra đề tính.

| Metric | Công thức hay dùng (diễn giải) | Ví dụ |
|---|---|---|
| Test progress | test đã chạy / test dự kiến × 100 % | 120 / 150 = 80 % |
| Pass rate | test pass / test đã chạy × 100 % | 108 / 120 = 90 % |
| Defect density | số defect / kích thước (vd KLOC, số function point) | 30 defect / 15 KLOC = 2 defect / KLOC |
| Defect detection percentage | defect tìm được khi test / (khi test + sau release) × 100 % | 90 / (90 + 10) = 90 % |
| Requirements coverage | requirement có test / tổng requirement × 100 % | 45 / 50 = 90 % |
