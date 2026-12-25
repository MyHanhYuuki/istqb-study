# Bảng công thức và kỹ thuật CTAL-TA v4.0

Tóm tắt một trang các phép đếm, công thức và quy tắc chọn kỹ thuật hay ra trong câu K3, K4 của CTAL-TA v4.0, mỗi dòng ghi mục syllabus.

- **Chứng chỉ**: CTAL-TA v4.0
- **Loại**: ôn nhanh
- **Nguồn**: syllabus CTAL-TA v4.0; dòng nào là phép suy ra từ định nghĩa (syllabus không ghi công thức) thì có chữ "suy ra"
- **Thời gian**: 20 phút
- **Học kỹ**: [bài học theo chương](../bai-hoc/README.md)

## 1. Domain testing (3.1.1)

| Border | Toán tử | ON | OFF |
|---|---|---|---|
| Đóng | `≤`, `≥`, `=` | Trên border | Ngoài partition, gần border nhất |
| Mở | `<`, `>`, `≠` | Trong partition, gần border nhất | Trên border |

| Tiêu chí | Border `<`, `≤`, `>`, `≥` | Border `=` | Border `≠` |
|---|---|---|---|
| Simplified domain coverage | 1 ON + 1 OFF | 1 ON + 2 OFF hai phía | 1 OFF + 2 ON hai phía |
| Reliable domain coverage | 1 ON + 1 OFF + 1 IN + 1 OUT | 1 ON + 2 OFF hai phía | 1 OFF + 2 ON hai phía |

- Số coverage item tăng tuyến tính theo số border; tối ưu bằng dùng chung điểm (vd chung một IN) (3.1.1).
- Không tối ưu (suy ra): tổng = Σ theo từng border ở bảng trên.

## 2. Combinatorial testing (3.1.2)

| Đại lượng | Công thức |
|---|---|
| Mọi tổ hợp | n₁ × n₂ × … × nₖ |
| Base choice | 1 + Σ(nᵢ − 1) |
| Số cặp pairwise (suy ra) | Σ (nᵢ × nⱼ) trên mọi cặp tham số i < j |
| Cận dưới pairwise (suy ra) | Tích số giá trị của hai tham số lớn nhất |

- Ràng buộc, tổ hợp invalid / infeasible, tổ hợp thêm tay làm đổi số test cuối (3.1.2).
- Khoảng 97 % failure do một hoặc hai điều kiện tương tác (nghiên cứu giới hạn, Kuhn 2004) (3.1.2).

## 3. State transition (3.2.2)

| Đại lượng | Cách đếm |
|---|---|
| 0-switch | Số transition hợp lệ (= valid transitions coverage) |
| 1-switch (suy ra) | Σ trên mọi state của (số transition vào × số transition ra); self-loop tính cả vào lẫn ra |
| Round trip | Vòng có state đầu = cuối, không state nào khác lặp lại |

- 2-switch trở lên chỉ khi risk failure do chuỗi sự kiện bất ngờ cao (3.2.2).

## 4. Scenario-based (3.2.3)

- Không vòng lặp: mỗi scenario (path) một test case; số path = đếm theo nhánh, nhân khi các quyết định nối tiếp trên cùng path (suy ra).
- Có vòng lặp: simple loop coverage = 0 lần, 1 lần, > 1 lần (điển hình), tối đa (nếu được) → tối đa 4 test cho mỗi vòng lặp (suy ra).
- Coverage = scenario đã chạy / scenario đã xác định.
- Use case: một main scenario; extension vẫn đạt mục tiêu; exception không đạt.

## 5. CRUD (3.2.1)

- CRUD coverage = thao tác đã chạy / tổng thao tác (ô C, R, U, D) trong matrix.
- Completeness = static (mỗi entity đủ C, R, U, D); consistency = dynamic (kể cả negative test).

## 6. Decision table (3.3.1)

| Đại lượng | Công thức |
|---|---|
| Số rule bảng đầy đủ | Tích số giá trị các condition |
| Điểm checksum một rule | 1 × (số giá trị của condition) cho mỗi `–` |
| Checksum rút gọn < gốc | Thiếu (incomplete) |
| Checksum rút gọn > gốc | Overlap hoặc rule thừa (vd infeasible) |
| Checksum bằng nhau | Chưa đủ chứng minh tương đương |
| Coverage | Cột đã chạy / cột feasible |

- Gộp hai rule khi action-equivalent, chỉ khác một condition, và các rule phủ **mọi** giá trị của condition đó.
- Risk cao: không rút gọn, đo coverage trên cột feasible của bảng đầy đủ.

## 7. Metamorphic testing (3.3.2)

- Follow-up input = biến đổi source input theo MR; expected = quan hệ với output của source.
- Dùng được khi có test oracle problem; không có coverage measure được công nhận; kết hợp random testing để sinh nhiều test.

## 8. Experience-based (3.4)

- Mission: "Explore [target] With [resources] To discover [information]".
- Charter không chỉ định test suite; thêm "điều hệ thống chắc chắn không làm được" giảm false-positive.
- Checklist item: câu hỏi yes / no / not applicable; read-do (việc cụ thể) và do-confirm (gợi ý tư duy).

## 9. Chọn kỹ thuật (3.5.1)

| Tình huống | Hướng chọn |
|---|---|
| Defect xử lý dữ liệu, domain, UI, phép tính, tổ hợp tham số | Data-based |
| Thiếu tính năng, defect giao tiếp, defect xử lý | Behavior-based |
| Defect logic, control flow | Rule-based |
| Risk cao | Coverage chặt hơn (vd mọi tổ hợp thay vì pairwise) |
| Risk thấp, khó định nghĩa coverage, lịch gấp | Experience-based |
| Đặc tả có model | Kỹ thuật dựa trên model |
| Khó có test oracle | Metamorphic hoặc experience-based |
| Tester chưa quen kỹ thuật | Không dùng cho việc critical |
| Ít domain knowledge | Exploratory có thể kém hiệu quả |
| Sequential / iterative | Formal hơn / nhẹ hơn hoặc tự động hóa test design |
| Chuẩn quy định (vd ISO 26262) | Theo kỹ thuật chuẩn yêu cầu |

## 10. Regression selection (2.2)

| Dữ liệu sẵn có | Kỹ thuật |
|---|---|
| Tool ghi configuration item mỗi test chạm (test tự động) | Impact analysis (tin cậy nhất cho test tự động) |
| Traceability tới risk register | Risk-based test selection |
| Lịch sử chạy, defect cũ | History-based testing |
| Coverage theo kỹ thuật | Coverage-based testing |
| RTM, acceptance criteria | Requirement traceability matrix (cả tính năng liên quan) |
| Mẫu sử dụng, thay đổi lớn | Operational profile |

## 11. Thước đo chương 5 (5.1, 5.3.1)

| Thước đo | Công thức |
|---|---|
| DRE | Defect loại trước release / tổng defect (mẫu số ước lượng hoặc tính tới một mốc, vd 6 tháng sau release) |
| PCE | Defect đưa vào và loại trong cùng phase / tổng defect đưa vào phase đó |
| DDP (suy ra từ mô tả 5.3.1) | Defect level tìm được / (defect level tìm được + escaped defect level đó có thể phát hiện) |

- DDP: loại trừ theo ranh giới đã thống nhất (mốc thời gian, thành phần bên thứ ba, môi trường khách hàng riêng); chia theo severity.
- Defect cluster: severity nặng ký; cụm nhỏ defect critical / major quan trọng hơn cụm lớn defect minor / cosmetic.
- Test gap analysis: thay đổi mới chưa test, không phải mọi vùng coverage thấp.
- Rayleigh: một đỉnh, lệch phải; phát hiện thấp đều khi mẫu báo phải tăng → test quá yếu.
- Số test fail ≠ số defect (quan hệ nhiều-nhiều).
