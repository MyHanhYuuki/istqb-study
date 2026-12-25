# Ngày 9: risk, giám sát và báo cáo test, configuration management, defect report

Giáo án buổi 9: nửa sau chương 5 (risk level, project và product risk, ảnh hưởng của risk analysis, cách ứng phó risk, metrics, test report, truyền đạt tình trạng test, configuration management, defect report) và ôn tổng chương 5.

- **Chứng chỉ**: CTFL v4.0.1
- **Chương**: 5
- **LO**: FL-5.2.1 → FL-5.5.1 (K1 2 · K2 6 · K3 1)
- **Loại**: lý thuyết
- **Thời gian**: ≈ 120 phút
- **Số câu trong đề liên quan**: 4–5 câu ở mỗi đề mẫu A–D (nằm trong câu 34–38), luôn có câu 37 về configuration management và câu 38 (K3) về defect report
- **Chuẩn bị**: [lý thuyết chương 5](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md) · [tóm tắt 1 trang chương 5](../on-tap-nhanh/tom-tat-1-trang.md#chương-5-managing-the-test-activities-9-câu-k1-1--k2-5--k3-3) · [công thức mục 8](../on-tap-nhanh/cong-thuc.md#8-risk-level) · [sổ tay lỗi sai](../so-tay-loi-sai.md)

## Mục tiêu buổi học

Học xong bạn làm được:

- Tính risk level từ likelihood và impact, tính ngược một trong hai yếu tố, xếp hạng risk (FL-5.2.1, K1).
- Phân biệt project risk và product risk; giải thích kết quả product risk analysis ảnh hưởng scope và độ kỹ của test ra sao; chọn đúng loại ứng phó: mitigation, acceptance, transfer, contingency plan (FL-5.2.2 → FL-5.2.4, K2).
- Nhận ra nhóm của một metric; tóm tắt mục đích, nội dung, người nhận của test progress report và test completion report; chọn cách truyền đạt tình trạng test hợp bối cảnh (FL-5.3.1 K1, FL-5.3.2 và FL-5.3.3 K2).
- Tóm tắt configuration management hỗ trợ test thế nào (FL-5.4.1, K2).
- Viết defect report đủ trường, chọn thông tin còn thiếu quan trọng nhất và mô tả failure đúng pattern (FL-5.5.1, K3).

## Lộ trình buổi học

| Bước | Việc làm | Thời gian | Link |
|---|---|---|---|
| 1 | Đọc lại sổ tay lỗi sai của ngày 8 (ước lượng, prioritization) | 10 phút | [sổ tay lỗi sai](../so-tay-loi-sai.md) |
| 2 | Risk level, project và product risk; đọc thêm bảng so sánh ở sổ lỗi hay sai | 15 phút | [FL-5.2.1](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-521-k1-identify-risk-level-by-using-risk-likelihood-and-risk-impact--risk-level-từ-likelihood-và-impact) · [FL-5.2.2](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-522-k2-distinguish-between-project-risks-and-product-risks--project-risk-và-product-risk) · [lỗi hay sai mục 9](../kinh-nghiem/loi-hay-sai.md#9-project-risk-và-product-risk) |
| 3 | Risk analysis và risk control: scope, độ kỹ, bốn cách ứng phó | 10 phút | [FL-5.2.3](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-523-k2-explain-how-product-risk-analysis-may-influence-thoroughness-and-test-scope--phân-tích-product-risk-ảnh-hưởng-độ-kỹ-và-phạm-vi-test) · [FL-5.2.4](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-524-k2-explain-what-measures-can-be-taken-in-response-to-analyzed-product-risks--biện-pháp-xử-lý-product-risk) |
| 4 | Metrics, test report, truyền đạt tình trạng test | 15 phút | [FL-5.3.1](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-531-k1-recall-metrics-used-for-testing--metrics-dùng-trong-test) · [FL-5.3.2](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-532-k2-summarize-the-purposes-content-and-audiences-for-test-reports--mục-đích-nội-dung-người-nhận-của-test-report) · [FL-5.3.3](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-533-k2-exemplify-how-to-communicate-the-status-of-testing--truyền-đạt-tình-trạng-test) |
| 5 | Configuration management | 5 phút | [FL-5.4.1](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-541-k2-summarize-how-configuration-management-supports-testing--configuration-management-hỗ-trợ-test-thế-nào) |
| 6 | Defect report: thuộc checklist 11 trường, đọc bài mẫu trong lý thuyết | 15 phút | [FL-5.5.1](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#fl-551-k3-prepare-a-defect-report--viết-defect-report) |
| 7 | Làm mẫu của buổi này: che lời giải, tự làm trước | 15 phút | [Làm mẫu](#làm-mẫu) |
| 8 | Ôn tổng chương 5: đọc tóm tắt 1 trang, che bảng tự nói lại | 10 phút | [tóm tắt chương 5](../on-tap-nhanh/tom-tat-1-trang.md#chương-5-managing-the-test-activities-9-câu-k1-1--k2-5--k3-3) |
| 9 | Kiểm tra cuối buổi: 10 câu, bấm 15 phút, chấm và chữa | 20 phút | [Kiểm tra cuối buổi](#kiểm-tra-cuối-buổi) |
| 10 | Cập nhật tiến độ, checklist LO, sổ tay lỗi sai | 5 phút | [Tự đánh giá](#tự-đánh-giá) |

Sau buổi (theo [kế hoạch](../ke-hoach-on-thi.md)): làm [de-02](../de-thi-thu/de-02.md) để đo trước khi vào đề mẫu chính thức; còn thời gian thì làm [de-10](../de-thi-thu/de-10.md) trước ngày 10.

## Điểm phải nhớ

| Ý | Nội dung cần nhớ | LO |
|---|---|---|
| Risk level | định lượng: likelihood × impact; định tính: risk matrix; likelihood nằm giữa 0 và 1; hai yếu tố độc lập | FL-5.2.1 |
| Tính ngược | impact = level / likelihood; likelihood = level / impact | FL-5.2.1 |
| Project risk | tổ chức (giao trễ, ước lượng sai, cắt chi phí), con người, kỹ thuật (scope creep, tool kém), nhà cung cấp; ảnh hưởng lịch, ngân sách, phạm vi | FL-5.2.2 |
| Product risk | đặc tính chất lượng: thiếu / sai chức năng, tính sai, lỗi runtime, kiến trúc kém, thuật toán kém hiệu quả, response time, UX kém, lỗ hổng bảo mật | FL-5.2.2 |
| Risk analysis | identification (brainstorming, workshop, interview, cause-effect diagram) + assessment; kết quả quyết định scope, test level, test type, technique, coverage, effort, ưu tiên, hoạt động ngoài test | FL-5.2.3 |
| Risk control | mitigation + monitoring; ứng phó: mitigation bằng test, acceptance, transfer, contingency plan | FL-5.2.4 |
| Metrics | project progress · test progress · product quality · defect · risk · coverage · cost | FL-5.3.1 |
| Progress vs completion report | progress: định kỳ, hỗ trợ test control, có kế hoạch giai đoạn tới · completion: một lần, theo mẫu, có bài học kinh nghiệm, risk chưa giảm, defect chưa sửa | FL-5.3.2 |
| Truyền đạt | nói trực tiếp, dashboard (CI/CD, task board, burn-down), email / chat, tài liệu online, báo cáo chính thức; team phân tán hợp cách hình thức hơn | FL-5.3.3 |
| Configuration management | định danh duy nhất, quản lý phiên bản, theo dõi thay đổi, liên kết để giữ traceability; baseline chỉ đổi qua change control; quay lại baseline cũ để tái hiện kết quả | FL-5.4.1 |
| Defect report | ID, title, ngày / tổ chức / tác giả, test object và environment, context, mô tả failure để tái hiện, expected và actual, severity, priority, status, references | FL-5.5.1 |
| Severity vs priority | severity: mức ảnh hưởng; priority: độ gấp phải sửa; hai trường độc lập | FL-5.5.1 |

Từ khóa đề → chủ đề (diễn giải):

```mermaid
flowchart LR
    K1["lịch, ngân sách, người, nhà cung cấp, scope creep"] --> P1["project risk"]
    K2["tính sai, chậm, bảo mật, kiến trúc kém"] --> P2["product risk"]
    K3["bảo hiểm, hợp đồng chuyển trách nhiệm"] --> P3["risk transfer"]
    K4["phương án dự phòng khi risk xảy ra"] --> P4["contingency plan"]
    K5["kế hoạch giai đoạn tới"] --> P5["test progress report"]
    K6["bài học kinh nghiệm, risk chưa giảm"] --> P6["test completion report"]
    K7["version, baseline, tái hiện bản cũ"] --> P7["configuration management"]
    K8["cannot reproduce, thiếu thông tin"] --> P8["defect report: môi trường, phiên bản, dữ liệu, bước"]
```

## Giải thích chi tiết

Sáu chủ đề hay ra đề của nửa sau chương 5; ví dụ trong mục này tự đặt, câu đề mẫu chỉ diễn giải.

### Project risk và product risk khác nhau thế nào (FL-5.2.2)

Theo syllabus CTFL v4.0.1 mục 5.2.2, hai khái niệm này trả lời hai câu hỏi khác nhau:
- **Project risk** nói về việc quản lý và kiểm soát dự án: dự án có xong đúng lịch, đúng ngân sách, đúng phạm vi không.
- **Product risk** nói về đặc tính chất lượng của sản phẩm (ví dụ theo mô hình ISO 25010): sản phẩm làm ra có đủ tốt không.

| | **Project risk** | **Product risk** |
|---|---|---|
| Ý chính | Sự kiện có thể làm dự án không đạt mục tiêu | Sự kiện có thể làm sản phẩm kém ở một đặc tính chất lượng |
| Vấn đề nằm ở | Tổ chức, con người, kỹ thuật, nhà cung cấp quanh dự án | Chính test object: chức năng, cách tính, lúc chạy, kiến trúc, thuật toán, thời gian phản hồi, trải nghiệm, bảo mật |
| Cách xử lý / dùng khi nào theo syllabus | Mục 5.2 không nêu biện pháp riêng; chỉ nêu hậu quả lên lịch, ngân sách, phạm vi dự án | Là đối tượng của product risk analysis (5.2.3) và product risk control (5.2.4): quyết định scope, test level, test type, technique, coverage, thứ tự test |
| Ngoại lệ / lưu ý syllabus nêu | Nhóm "technical issues" (scope creep, tool hỗ trợ kém) vẫn là project risk | Hậu quả có thể tới phạt hình sự, thậm chí thương tích hay tử vong |
| Nguồn gốc / ví dụ syllabus dẫn | Giao work product trễ, ước lượng sai, cắt chi phí; thiếu kỹ năng, xung đột, khó giao tiếp, thiếu người; scope creep, tool kém; bên thứ ba giao hỏng, công ty hỗ trợ phá sản | Thiếu / sai chức năng, tính sai, lỗi runtime, kiến trúc kém, thuật toán kém hiệu quả, response time không đạt, trải nghiệm kém, lỗ hổng bảo mật |

**Ví dụ để phân biệt:**
- App đặt vé xe khách: hai trong năm developer có thể chuyển dự án giữa chừng → đó là **project risk** (con người).
- Tool automation vừa mua có thể không chạy được trên máy CI của dự án → đó là **project risk** (kỹ thuật: tool hỗ trợ kém), dù nghe rất "kỹ thuật".
- Giá vé có thể tính sai khi chuyến đi qua hai tỉnh có biểu phí khác nhau → đó là **product risk** (tính sai).
- Kiến trúc chỉ chạy trên một server, không mở rộng được khi vào mùa Tết → đó là **product risk** (kiến trúc kém).

**Mẹo nhận ra trong đề thi:**
- Đề nói "delay", "estimate", "cost cutting", "staff", "skills", "conflict", "supplier", "scope creep", "tool support" → **project risk**.
- Đề nói "calculation", "response time", "architecture", "algorithm", "user experience", "security vulnerability" → **product risk**.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** Câu tự hỏi: nếu risk xảy ra, ai chịu trước, quản lý dự án (trễ, đội chi phí) hay người dùng sản phẩm (chạy sai, chậm, lộ dữ liệu)?

- **Bẫy:** đề mẫu D câu 35 (chọn hai) trộn ba project risk (scope creep và tool hỗ trợ kém thuộc nhóm technical, cắt chi phí thuộc nhóm organizational) với hai product risk (kiến trúc kém, response time quá dài); chỉ hai cái sau là product risk.

Nguồn: Syllabus CTFL v4.0.1, mục 5.2.2; đề mẫu D câu 35.

### Mitigation, acceptance, transfer và contingency plan khác nhau thế nào (FL-5.2.4)

Theo syllabus CTFL v4.0.1 mục 5.2.4, sau khi đã phân tích một product risk có nhiều cách ứng phó; bốn cách syllabus nêu trả lời bốn câu hỏi khác nhau:
- **Risk mitigation by testing** nói về việc làm gì ngay bây giờ để hạ risk level.
- **Risk acceptance** nói về việc chấp nhận risk, không làm gì thêm.
- **Risk transfer** nói về việc để bên khác gánh hậu quả.
- **Contingency plan** nói về việc chuẩn bị sẵn phương án cho lúc risk thật sự xảy ra.

| | **Mitigation by testing** | **Acceptance** | **Transfer** | **Contingency plan** |
|---|---|---|---|---|
| Ý chính | Thực hiện các hành động đã đề xuất lúc risk assessment để hạ risk level | Chấp nhận risk, không có hành động (diễn giải theo đề mẫu B câu 34) | Chuyển hậu quả sang bên khác, ví dụ mua bảo hiểm (đề mẫu B câu 34) | Phương án dự phòng dùng khi risk xảy ra (diễn giải; syllabus chỉ nêu tên) |
| Vấn đề nằm ở | Risk còn hạ được bằng hoạt động test (diễn giải) | Risk nằm ngoài tầm kiểm soát (đề mẫu B câu 34) hoặc risk level rất thấp (diễn giải) | Hậu quả lớn mà bên khác gánh được (diễn giải theo đề mẫu B câu 34) | Risk vẫn có thể xảy ra dù đã làm mọi thứ (diễn giải) |
| Cách xử lý / dùng khi nào theo syllabus | Sáu hành động: chọn tester đủ kinh nghiệm, kỹ năng cho loại risk; mức independence phù hợp; review và static analysis; technique và coverage phù hợp; test type đúng đặc tính chất lượng bị ảnh hưởng; dynamic testing, kể cả regression | syllabus không nêu | syllabus không nêu | syllabus không nêu |
| Ngoại lệ / lưu ý syllabus nêu | Mitigation đi cùng risk monitoring: kiểm hành động có hiệu quả, lấy thêm thông tin để assess tốt hơn, phát hiện risk mới | syllabus không nêu | syllabus không nêu | syllabus không nêu |
| Nguồn gốc / ví dụ syllabus dẫn | Danh sách bốn cách ứng phó lấy từ Veenendaal 2012 | Cùng nguồn | Cùng nguồn | Cùng nguồn |

**Ví dụ để phân biệt:**
- Ví điện tử, risk "tính phí chuyển tiền sai ở các mốc phí bậc thang" → BVA quanh các mốc, giao tester có kinh nghiệm nghiệp vụ → đó là **mitigation by testing**.
- Risk "icon mới không hợp gu một nhóm nhỏ người dùng", risk level rất thấp → ghi nhận, không làm gì → đó là **acceptance**.
- Risk "trung tâm dữ liệu bị cháy" → mua bảo hiểm, hoặc ký hợp đồng để nhà cung cấp hosting chịu thiệt hại → đó là **transfer**.
- Risk "cổng thanh toán của đối tác sập trong ngày khuyến mãi" → chuẩn bị sẵn công tắc chuyển sang cổng dự phòng → đó là **contingency plan**.

**Mẹo nhận ra trong đề thi:**
- Đề nêu hoạt động test cụ thể (performance testing, BVA, review, tester độc lập, alpha / beta testing) → **mitigation**.
- Đề nói "no action", "out of our control", risk level rất thấp → **acceptance**.
- Đề nói "insurance", "contract", bên thứ ba chịu thiệt hại → **transfer**.
- Đề nói phương án chuẩn bị trước để dùng "if the risk occurs" (chuyển về hệ thống cũ, quy trình thủ công thay thế) → **contingency plan**.
- **Bẫy:** đề mẫu A câu 35 cho risk response time kèm hai hoạt động (performance efficiency testing do đội độc lập làm, alpha và beta testing với người dùng chọn lọc); dù có chữ "end users", cả hai là hoạt động test nên là mitigation.
- **Bẫy:** đề mẫu B câu 34 ghép bốn risk với bốn cách; ngập phòng server là transfer (bảo hiểm), khách hàng đổi sở thích là acceptance, vòng lặp chậm là performance testing, tính sai theo tuổi là BVA.
- **Bẫy:** "kiểm xem hành động mitigation có hiệu quả không" là risk monitoring, nửa còn lại của risk control, không phải một cách ứng phó.

Nguồn: Syllabus CTFL v4.0.1, mục 5.2.4; đề mẫu A câu 35, B câu 34.

### Test progress report và test completion report khác nhau thế nào (FL-5.3.2)

Theo syllabus CTFL v4.0.1 mục 5.3.2, hai khái niệm này trả lời hai câu hỏi khác nhau:
- **Test progress report** nói về việc test đang ở đâu so với plan, để còn điều chỉnh kịp.
- **Test completion report** nói về việc một hoạt động test (test level, test cycle, iteration) đã kết thúc ra sao, để tổng kết và rút kinh nghiệm.

| | **Test progress report** | **Test completion report** |
|---|---|---|
| Ý chính | Báo cáo trong lúc test, hỗ trợ test control đang diễn ra | Báo cáo khi kết thúc, tóm tắt một hoạt động test cụ thể |
| Vấn đề nằm ở | Lệch kế hoạch, trở ngại, risk mới hoặc thay đổi trong kỳ | Đánh giá test và chất lượng sản phẩm so với test plan gốc (test objective, exit criteria) |
| Cách xử lý / dùng khi nào theo syllabus | Làm đều đặn (hằng ngày, hằng tuần) trong test monitoring và test control; phải đủ thông tin để đổi lịch, nguồn lực hoặc test plan khi cần | Làm trong test completion, khi dự án, test level hoặc test type hoàn tất, lý tưởng là khi exit criteria đã đạt |
| Ngoại lệ / lưu ý syllabus nêu | Báo trong cùng team thường xuyên và không hình thức | Theo mẫu định sẵn, chỉ làm một lần; dựng từ các test progress report và dữ liệu khác |
| Nguồn gốc / ví dụ syllabus dẫn | Nội dung: kỳ báo cáo, tiến độ và chỗ lệch, trở ngại và cách vượt, metrics, risk mới / đổi, việc test kỳ tới; ISO/IEC/IEEE 29119-3 gọi là test status report | Nội dung: tóm tắt, đánh giá theo plan gốc, chỗ lệch plan, trở ngại và cách vượt, metrics từ progress report, risk chưa giảm, defect chưa sửa, bài học kinh nghiệm; có mẫu trong ISO/IEC/IEEE 29119-3 |

**Ví dụ để phân biệt:**
- Thứ Sáu tuần 3: đã chạy 140 / 220 test case, chậm 2 ngày vì môi trường staging giao trễ, tuần sau ưu tiên module thanh toán → đó là **test progress report**.
- Kết thúc system test release 2.1: đạt 96 % requirement coverage so với mục tiêu 95 %, còn 3 defect mức thấp chưa sửa, risk hiệu năng giờ cao điểm chưa giảm, lần sau dựng môi trường sớm hơn → đó là **test completion report**.

**Mẹo nhận ra trong đề thi:**
- Đề nói "regular", "daily / weekly", "testing planned for the next period", "impediments", "deviation" để điều chỉnh → **test progress report**.
- Đề nói "lessons learned", "unmitigated risks", "defects not fixed", "evaluation against exit criteria", "template", "once" → **test completion report**.
- **Bẫy:** đề mẫu C câu 36 hỏi hoạt động nào dùng test progress report nhiều nhất; đáp án là test completion (completion report dựng từ progress report), không phải test planning.
- **Bẫy:** đề mẫu D câu 36 hỏi mục đích KHÔNG hợp lệ của test report; chi tiết từng defect kèm bước tái hiện thuộc defect report (5.5), không thuộc test report.
- **Bẫy:** "testing planned for the next period" chỉ thuộc progress report; completion report nhìn lại và chỉ "có thể cho thông tin" cho việc test sau.

Nguồn: Syllabus CTFL v4.0.1, mục 5.3.2; đề mẫu C câu 36, D câu 36.

### Các nhóm test metric hiểu thế nào (FL-5.3.1)

Theo syllabus CTFL v4.0.1 mục 5.3.1, metric được thu trong test monitoring để cho thấy tiến độ so với lịch và ngân sách, chất lượng hiện tại của test object, và hiệu quả của hoạt động test so với test objective hoặc iteration goal; syllabus nêu bảy nhóm thường gặp.

| Khía cạnh | Giải thích |
|---|---|
| Project progress metric | Việc của dự án: task hoàn thành, nguồn lực đã dùng, test effort |
| Test progress metric | Việc của test: tiến độ implement test case, tiến độ chuẩn bị môi trường, số test chạy / chưa chạy, pass / fail, thời gian chạy test |
| Product quality metric | Hành vi của test object: availability, response time, mean time to failure |
| Defect metric | Số lượng và priority của defect tìm được / đã sửa, defect density, defect detection percentage |
| Risk metric | Residual risk level |
| Coverage metric | Requirements coverage, code coverage |
| Cost metric | Chi phí test, chi phí chất lượng của tổ chức |
| Metric dùng để làm gì | Hỗ trợ test control và test completion; đi vào test progress report và test completion report (5.3.2) |

**Ví dụ từng bước:** phân loại các con số trên dashboard của một release (số tự đặt).
1. "MTTF trong 48 giờ chạy liên tục: 31 giờ" → đo hành vi sản phẩm → product quality.
2. "Đã dùng 42 / 60 ngày công test" → effort, nguồn lực → project progress.
3. "12 defect / 1 000 dòng code ở module báo cáo" → defect density → defect.
4. "Còn 18 test case chưa chạy" → test progress.
5. "85 % requirement đã có test pass" → coverage.

**Mẹo nhận ra trong đề thi:**
- Hỏi "con số này đếm cái gì": test case → test progress; defect → defect; requirement hay code được phủ → coverage; response time, availability, MTTF → product quality; tiền → cost; người, ngày công, task → project progress; risk còn lại → risk.
- **Bẫy:** đề mẫu B câu 35 hỏi product quality metric; "số defect tìm được" và "defect detection percentage" nghe như đo chất lượng nhưng là defect metric, "requirements coverage" là coverage metric; chỉ mean time to failure là product quality.
- **Bẫy:** "test effort" nằm trong project progress metric, không nằm trong test progress metric, dù có chữ "test".

Nguồn: Syllabus CTFL v4.0.1, mục 5.3.1; đề mẫu B câu 35.

### Configuration management hiểu thế nào (FL-5.4.1)

Theo syllabus CTFL v4.0.1 mục 5.4, trong test, configuration management (CM) là kỷ luật định danh, kiểm soát và theo dõi các work product như test plan, test case, test script, test result, test log, test report, coi chúng là configuration item.

| Khía cạnh | Giải thích |
|---|---|
| Quản lý cái gì | Configuration item, gồm cả test item (từng phần của test object); item phức tạp như test environment thì CM ghi thành phần, quan hệ giữa chúng và version |
| Bốn việc CM bảo đảm cho mọi item | Định danh duy nhất · quản lý version · theo dõi thay đổi · liên kết với item khác để giữ traceability suốt test process |
| Tham chiếu trong testware | Mọi tài liệu và phần mềm đã định danh được testware tham chiếu không mơ hồ |
| Baseline | Item được duyệt cho test thành baseline; từ đó chỉ đổi qua formal change control |
| Quay lại bản cũ | CM ghi lại item đã đổi khi tạo baseline mới; có thể quay về baseline trước để tái hiện kết quả test trước đó |
| Trong DevOps | CI, CD và test đi kèm thường nằm trong pipeline tự động, thường có sẵn CM tự động (2.1.4) |
| Không phải CM | Gán status cho defect là defect management (đề mẫu C câu 37); sinh test data, chạy test, tính coverage là việc của tool khác (đề mẫu B câu 37) |

**Ví dụ từng bước:** khách báo app chấm công tính sai giờ làm thêm ở bản 3.4.2.
1. Hỏi khách số version → tìm baseline 3.4.2.
2. CM cho biết baseline đó gồm build nào, file cấu hình nào, thư viện version nào, test script version nào.
3. Dựng lại đúng cấu hình đó, chạy lại test liên quan → tái hiện được failure, dev tìm defect.
4. Sau khi sửa, test script cập nhật thành version mới; vì script đã nằm trong baseline nên thay đổi đi qua change control.

**Mẹo nhận ra trong đề thi:**
- Đề nói "version", "baseline", "uniquely identified", "reassemble / restore a release", "revert", "change control" → **configuration management**.
- **Bẫy:** đề mẫu A câu 37: tạo version mới của test script trong repository là CM, không phải maintenance testing hay traceability.
- **Bẫy:** đề mẫu C câu 37 (NOT): "mọi defect có status" thuộc defect management; còn "requirement được tham chiếu không mơ hồ trong test plan" lại đúng là CM.
- **Bẫy:** đề mẫu D câu 37: dựng lại mọi file của một release từ số version để dev phân tích là nhờ CM, không phải risk management hay whole team approach.
- Đề mẫu B câu 37: biết version của môi trường thì CM tool lấy ra được version của thư viện, stub, driver trong môi trường đó.

Nguồn: Syllabus CTFL v4.0.1, mục 5.4; đề mẫu A, B, C, D câu 37.

### Các trường của defect report hiểu thế nào (FL-5.5.1)

Theo syllabus CTFL v4.0.1 mục 5.5, defect report có ba mục tiêu: cho người xử lý đủ thông tin để giải quyết, theo dõi chất lượng work product, gợi ý cải tiến quy trình phát triển và test. Câu K3 thường hỏi trường nào thiếu quan trọng nhất, nên nhóm các trường theo việc chúng phục vụ (cách nhóm là diễn giải):

| Khía cạnh | Giải thích |
|---|---|
| Nhóm giúp tái hiện và sửa | Định danh test object và test environment · context (test case đang chạy, hoạt động test, SDLC phase, technique, checklist, test data) · mô tả failure kèm bước, log, database dump, screenshot, recording · expected result và actual result |
| Nhóm định danh và theo dõi | Unique identifier · title tóm tắt anomaly · ngày quan sát, tổ chức, tác giả kèm vai trò · status (vd open, re-opened, deferred, duplicate, rejected, waiting to be fixed, awaiting confirmation testing, closed) · references (ví dụ tới test case) |
| Nhóm quyết định | Severity: mức tác động tới lợi ích stakeholder hoặc requirement · priority: độ gấp phải sửa |
| Tool tự điền | Defect management tool có thể tự điền ID, ngày, tác giả, status ban đầu |
| Anomaly chưa chắc là defect | Có thể hóa ra false-positive hoặc change request; quyết định trong lúc xử lý report |
| Defect từ static testing | Nên xử lý tương tự, nhất là defect từ static analysis |
| Chuẩn tham khảo | ISO/IEC/IEEE 29119-3 có mẫu, gọi defect report là incident report |

**Ví dụ từng bước:** dev trả lời "cannot reproduce" cho report "Xuất PDF hóa đơn ra trang trắng".
1. Kiểm nhóm tái hiện: có bước, có expected và actual, nhưng không ghi build và trình duyệt.
2. Lỗi hiển thị kiểu này dễ phụ thuộc môi trường → thiếu quan trọng nhất là version của test object và test environment.
3. Severity, priority, tên người sẽ sửa không giúp tái hiện → không phải thứ cần bổ sung trước.

**Mẹo nhận ra trong đề thi:**
- Câu hỏi có "reproduce", "resolve", "developer" → chọn trường thuộc nhóm tái hiện còn thiếu.
- Report đã có severity mà lựa chọn lại là "impact on stakeholders" → trùng severity, loại.
- **Bẫy:** đề mẫu A câu 38: report có bước, expected, reference, mức ưu tiên nhưng thiếu test environment và test item; dev không tái hiện được.
- **Bẫy:** đề mẫu C câu 38: tên ứng dụng và version đã có, nên "định danh test object" không phải chỗ thiếu; chỗ thiếu là thành phần môi trường (trình duyệt, thiết bị) kèm version.
- **Bẫy:** đề mẫu D câu 38: điền priority không giúp tái hiện; dump bộ nhớ sau mỗi bước làm report nặng; thông tin user nào, sách nào bị ảnh hưởng mới giúp tái hiện nhanh.

Nguồn: Syllabus CTFL v4.0.1, mục 5.5; đề mẫu A, C, D câu 38.

## Làm mẫu

Số liệu và tình huống tự đặt, khác các ví dụ trong lý thuyết.

### Bài mẫu 1: tính và dùng risk level

Đề: nền tảng học trực tuyến, workshop risk đầu release ghi được các mục sau (impact tính bằng triệu đồng).

| Mục | Mô tả | Likelihood | Impact |
|---|---|---|---|
| R1 | Điểm tổng kết khóa học làm tròn sai | 0,25 | 80 |
| R2 | Video bài giảng giật khi hơn 500 học viên xem cùng lúc | 0,5 | 30 |
| R3 | Lộ email học viên qua API công khai | 0,05 | 600 |
| R4 | Nhà cung cấp dịch vụ video có thể ngừng hợp đồng giữa dự án | 0,1 | 200 |

- Bước 1, phân loại trước khi tính (FL-5.2.2): R1, R2, R3 là product risk (tính sai, response time, bảo mật); R4 là project risk (nhà cung cấp), đưa vào risk register cho quản lý dự án, không dùng để xếp thứ tự test.
- Bước 2, tính risk level (FL-5.2.1): R1 = 0,25 × 80 = 20; R2 = 0,5 × 30 = 15; R3 = 0,05 × 600 = 30.
- Bước 3, xếp hạng product risk: R3 (30) → R1 (20) → R2 (15). R3 có likelihood thấp nhất nhưng risk level cao nhất vì impact rất lớn.
- Bước 4, ảnh hưởng tới scope và độ kỹ (FL-5.2.3): R3 → security testing API, chạy sớm nhất, effort nhiều nhất; R1 → BVA quanh các ngưỡng làm tròn điểm, coverage cao; R2 → performance efficiency testing với tải trên 500 người xem.
- Bước 5, chọn cách ứng phó (FL-5.2.4): R1, R2, R3 → mitigation bằng test; nếu sau test R2 vẫn còn, có thể thêm contingency plan (giảm chất lượng video tự động khi tải cao).
- Tính ngược: risk "chứng chỉ in sai tên học viên" có risk level 9, likelihood 15 % thì impact = 9 / 0,15 = 60 triệu đồng.

### Bài mẫu 2: viết defect report

Đề: app giao đồ ăn, requirement REQ-PROMO-07: mã GIAM20 giảm 20 % giá trị món, tối đa 50 000 đ. Tester chạy các test BVA quanh trần giảm giá (20 % của 250 000 đ là đúng 50 000 đ):

| Test case | Giá trị món | Expected giảm | Actual giảm | Kết quả |
|---|---|---|---|---|
| TC-PROMO-12 | 200 000 | 40 000 | 40 000 | pass |
| TC-PROMO-13 | 250 000 | 50 000 | 50 000 | pass |
| TC-PROMO-14 | 255 000 | 50 000 | 51 000 | fail |
| TC-PROMO-15 | 400 000 | 50 000 | 80 000 | fail |

Bước 1, tìm pattern trước khi viết: chỉ fail khi 20 % vượt 50 000 đ, tức trần giảm giá không được áp; đơn dưới hoặc đúng ngưỡng vẫn đúng.

Bước 2, điền theo checklist trường của syllabus (5.5):

| Trường | Nội dung |
|---|---|
| ID | FD-1093 (tool tự sinh) |
| Title | Mã GIAM20 không áp trần 50 000 đ: đơn trên 250 000 đ được giảm đủ 20 % |
| Ngày, tác giả, vai trò | 2026-12-08, tester B, system tester |
| Test object, environment | FoodNow Android 5.2.0 build 877; môi trường staging-3; Android 14 trên emulator |
| Context | system test, BVA quanh trần giảm giá; test data: tài khoản `buyer21`, nhà hàng R-55 |
| Mô tả failure, bước tái hiện | 1) đăng nhập `buyer21`; 2) thêm món tổng 400 000 đ; 3) nhập mã GIAM20; 4) xem dòng "Giảm giá" ở màn hình thanh toán. Đính kèm screenshot, log request áp mã |
| Expected result | giảm 50 000 đ (trần theo REQ-PROMO-07) |
| Actual result | giảm 80 000 đ; với đơn 255 000 đ giảm 51 000 đ; đơn 200 000 và 250 000 đ đúng |
| Severity | high: mất tiền trên mọi đơn lớn hơn 250 000 đ dùng mã |
| Priority | high: chương trình khuyến mãi đang chạy (PO xác nhận) |
| Status | open |
| References | REQ-PROMO-07, TC-PROMO-14, TC-PROMO-15 |

Bước 3, tự kiểm trước khi gửi:

- Người khác tái hiện được không: có build, môi trường, tài khoản, món, mã.
- Title nêu triệu chứng và điều kiện ("trên 250 000 đ"), không viết chung chung "lỗi mã giảm giá".
- Expected và actual tách riêng, expected dẫn requirement.
- Có dữ liệu thu hẹp (255 000 fail, 250 000 pass) để dev đi thẳng vào chỗ so sánh với trần.
- Không đổ lỗi cho ai, chỉ mô tả sự kiện.

Bước 4, cách đề hỏi: nếu bản nháp thiếu dòng "Test object, environment" và dev trả lời "cannot reproduce", thông tin cần bổ sung quan trọng nhất là phiên bản build và môi trường; điền priority hay thêm dump bộ nhớ mỗi bước không giúp tái hiện.

## Kiểm tra cuối buổi

Bấm 15 phút, làm hết rồi mới mở đáp án.

**Câu 1** · K1 · FL-5.2.1

Two product risks of a car rental website have been assessed:<br>
*Hai product risk của một website cho thuê xe đã được đánh giá:*

- Risk X: likelihood 40 %, impact $25,000<br>
  *Risk X: likelihood 40 %, impact $25,000*

- Risk Y: likelihood 10 %, impact $90,000<br>
  *Risk Y: likelihood 10 %, impact $90,000*

Which of the following statements is correct?<br>
*Phát biểu nào sau đây là đúng?*

a) Risk Y, because a larger impact always gives a larger risk level<br>
*Risk Y, vì impact lớn hơn luôn cho risk level lớn hơn*

b) Risk X has the higher risk level<br>
*Risk X có risk level cao hơn*

c) Both risks have the same risk level<br>
*Hai risk có cùng risk level*

d) The risk levels cannot be compared without a qualitative risk matrix<br>
*Không thể so sánh risk level nếu không có risk matrix định tính*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K1 · FL-5.2.1

b) is correct: X = 0.4 × 25 000 = 10 000; Y = 0.1 × 90 000 = 9 000; X is higher (syllabus 5.2.1, quantitative approach in 5.2.3).<br>
*b) đúng: X = 0,4 × 25 000 = 10 000; Y = 0,1 × 90 000 = 9 000; X cao hơn (syllabus 5.2.1, cách định lượng ở 5.2.3).*

a) is wrong: the risk level also depends on the likelihood; a larger impact alone is not enough to conclude.<br>
*a) sai: risk level phụ thuộc cả likelihood; impact lớn hơn chưa đủ để kết luận.*

c) is wrong: 10 000 is not 9 000.<br>
*c) sai: 10 000 khác 9 000.*

d) is wrong: a risk matrix is the qualitative approach; with numbers available, the quantitative approach can be used.<br>
*d) sai: risk matrix là cách định tính; đã có số thì tính định lượng được.*

Nguồn: CTFL v4.0.1, mục 5.2.1
</details>

**Câu 2** · K1 · FL-5.3.1

A test manager prepares a daily dashboard for a release. Which of the following figures on the dashboard is a test progress metric?<br>
*Một test manager chuẩn bị dashboard hằng ngày cho một bản phát hành. Con số nào sau đây trên dashboard là một test progress metric?*

a) The mean time to failure measured during a 72-hour endurance run<br>
*Mean time to failure đo được trong một lần chạy bền bỉ (endurance) 72 giờ*

b) The percentage of all known defects that were found by testing before release<br>
*Tỉ lệ phần trăm trong tổng số defect đã biết được testing tìm ra trước khi phát hành*

c) The remaining risk level of the ten highest product risks<br>
*Risk level còn lại của mười product risk cao nhất*

d) 184 of the 230 planned test cases executed, 46 not yet run<br>
*184 trên 230 test case dự kiến đã được thực thi, 46 chưa chạy*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K1 · FL-5.3.1

d) is correct: the number of test cases executed / not yet run is a test progress metric (syllabus 5.3.1).<br>
*d) đúng: số test case đã chạy / chưa chạy là test progress metric (syllabus 5.3.1).*

a) is wrong: mean time to failure is a product quality metric.<br>
*a) sai: mean time to failure là product quality metric.*

b) is wrong: the percentage of defects found before release is the defect detection percentage, a defect metric.<br>
*b) sai: tỉ lệ defect tìm được trước release là defect detection percentage, một defect metric.*

c) is wrong: the remaining risk level is the residual risk level, a risk metric.<br>
*c) sai: risk level còn lại là residual risk level, một risk metric.*

Nguồn: CTFL v4.0.1, mục 5.3.1
</details>

**Câu 3** · K2 · FL-5.2.2

The following risks were identified in a risk workshop for a ride-hailing app. Which TWO of them should be recorded as PROJECT risks?<br>
*Các rủi ro sau được nhận diện trong một buổi workshop rủi ro cho một app gọi xe. HAI rủi ro nào nên được ghi nhận là PROJECT risk?*

a) The fare may be rounded incorrectly for trips that start before and end after midnight<br>
*Tiền cước có thể bị làm tròn sai cho các chuyến bắt đầu trước và kết thúc sau nửa đêm*

b) The supplier of the map data may go out of business before the contract ends<br>
*Nhà cung cấp dữ liệu bản đồ có thể phá sản trước khi hợp đồng kết thúc*

c) The app may need more than 5 seconds to show nearby drivers at peak hours<br>
*App có thể mất hơn 5 giây để hiển thị tài xế gần đó vào giờ cao điểm*

d) New requirements keep being added while the delivery date stays unchanged<br>
*Requirement mới liên tục được thêm vào trong khi ngày giao hàng không đổi*

e) The location of drivers may be visible to unauthorized users<br>
*Vị trí của tài xế có thể bị người dùng không có quyền nhìn thấy*

Select TWO options.<br>
*Chọn HAI đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b, d** · K2 · FL-5.2.2

b) and d) are correct: a supplier going out of business is a supplier issue; requirements keep being added while the date stays the same is scope creep (a technical issue); both are project risks (syllabus 5.2.2).<br>
*b) và d) đúng: nhà cung cấp phá sản là vấn đề nhà cung cấp; yêu cầu thêm mãi mà hạn không đổi là scope creep (vấn đề kỹ thuật); cả hai là project risk (syllabus 5.2.2).*

a) is wrong: an incorrect calculation is a product risk.<br>
*a) sai: tính sai là product risk.*

c) is wrong: a slow response time is a product risk.<br>
*c) sai: response time chậm là product risk.*

e) is wrong: a security vulnerability is a product risk.<br>
*e) sai: lỗ hổng bảo mật là product risk.*

Nguồn: CTFL v4.0.1, mục 5.2.2
</details>

**Câu 4** · K2 · FL-5.2.3

Product risk analysis for a banking app rated the currency conversion of international transfers as the highest risk. Which of the following decisions is a DIRECT result of this analysis on the thoroughness and the scope of testing?<br>
*Product risk analysis cho một app ngân hàng đánh giá việc quy đổi tiền tệ của các lệnh chuyển tiền quốc tế là rủi ro cao nhất. Quyết định nào sau đây là kết quả TRỰC TIẾP của phân tích này lên độ kỹ và phạm vi testing?*

a) Testing the currency conversion early with decision table testing and boundary value analysis, with a higher coverage target than for other features<br>
*Test phần quy đổi tiền tệ sớm bằng decision table testing và boundary value analysis, với mục tiêu coverage cao hơn các tính năng khác*

b) Checking at each iteration review whether the mitigation actions for this risk have been effective<br>
*Kiểm tra ở mỗi buổi iteration review xem các biện pháp giảm thiểu cho rủi ro này có hiệu quả không*

c) Buying insurance against financial losses caused by conversion errors<br>
*Mua bảo hiểm cho các thiệt hại tài chính do lỗi quy đổi*

d) Listing the risk as unmitigated in the test completion report<br>
*Ghi rủi ro là chưa được giảm thiểu trong test completion report*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-5.2.3

a) is correct: the results of risk analysis decide the techniques, the coverage to achieve and the order of testing, that is, the thoroughness and the scope (syllabus 5.2.3).<br>
*a) đúng: kết quả risk analysis quyết định technique, coverage cần đạt và thứ tự test, tức độ kỹ và scope (syllabus 5.2.3).*

b) is wrong: checking whether mitigation actions are effective is risk monitoring, part of risk control (5.2.4).<br>
*b) sai: kiểm tra mitigation có hiệu quả là risk monitoring, thuộc risk control (5.2.4).*

c) is wrong: buying insurance is risk transfer, a response option, not an influence on the test scope.<br>
*c) sai: mua bảo hiểm là risk transfer, một cách ứng phó, không phải ảnh hưởng tới scope test.*

d) is wrong: recording it in the completion report is reporting (5.3.2).<br>
*d) sai: ghi vào completion report là báo cáo (5.3.2).*

Nguồn: CTFL v4.0.1, mục 5.2.3
</details>

**Câu 5** · K2 · FL-5.2.4

A new tax calculation module will go live on 1 January. The team prepares a switch that allows reverting to the previous module, and a manual correction procedure, to be used if failures occur in production. Which type of response to the product risk is this?<br>
*Một module tính thuế mới sẽ go-live vào ngày 1 tháng 1. Nhóm chuẩn bị một công tắc cho phép quay về module cũ, và một thủ tục sửa thủ công, để dùng nếu có failure trên production. Đây là loại phản ứng nào với product risk?*

a) Risk mitigation by testing<br>
*Giảm thiểu rủi ro bằng testing (risk mitigation by testing)*

b) Risk acceptance<br>
*Chấp nhận rủi ro (risk acceptance)*

c) Contingency plan<br>
*Kế hoạch dự phòng (contingency plan)*

d) Risk transfer<br>
*Chuyển giao rủi ro (risk transfer)*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-5.2.4

c) is correct: preparing a fallback to use when the risk actually occurs is a contingency plan (syllabus 5.2.4).<br>
*c) đúng: chuẩn bị phương án dùng khi risk thật sự xảy ra là contingency plan (syllabus 5.2.4).*

a) is wrong: no test activity is mentioned.<br>
*a) sai: không có hoạt động test nào được nêu.*

b) is wrong: acceptance means doing nothing more.<br>
*b) sai: acceptance là không làm gì thêm.*

d) is wrong: transfer moves the consequences to another party (insurance, contract).<br>
*d) sai: transfer chuyển hậu quả sang bên khác (bảo hiểm, hợp đồng).*

Nguồn: CTFL v4.0.1, mục 5.2.4
</details>

**Câu 6** · K2 · FL-5.3.2

Which of the following is MOST appropriate content for the test completion report of release 4.0 of a booking system?<br>
*Nội dung nào sau đây PHÙ HỢP NHẤT cho test completion report của release 4.0 của một hệ thống đặt chỗ?*

a) The test activities scheduled for the coming week<br>
*Các hoạt động test dự kiến cho tuần tới*

b) The step-by-step reproduction of each defect found during the release<br>
*Các bước tái hiện từng defect tìm thấy trong release*

c) The detailed test procedures used for regression testing<br>
*Các test procedure chi tiết dùng cho regression testing*

d) Lessons learned, together with the risks not mitigated and the defects not fixed<br>
*Bài học kinh nghiệm, cùng với các rủi ro chưa được giảm thiểu và các defect chưa được sửa*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-5.3.2

d) is correct: lessons learned, unmitigated risks and unfixed defects are content of the test completion report (syllabus 5.3.2).<br>
*d) đúng: bài học kinh nghiệm, risk chưa giảm, defect chưa sửa là nội dung của test completion report (syllabus 5.3.2).*

a) is wrong: the testing planned for the next period belongs to the test progress report.<br>
*a) sai: việc test dự kiến cho giai đoạn tới thuộc test progress report.*

b) is wrong: the reproduction steps of each defect belong to the defect report.<br>
*b) sai: bước tái hiện từng defect thuộc defect report.*

c) is wrong: test procedures are testware, not report content.<br>
*c) sai: test procedure là testware, không phải nội dung báo cáo.*

Nguồn: CTFL v4.0.1, mục 5.3.2
</details>

**Câu 7** · K2 · FL-5.3.3

A company develops software for medical devices. Regulatory standards require evidence of the status of testing to be provided to an external auditor. Which way of communicating the status of testing is MOST appropriate for this purpose?<br>
*Một công ty phát triển phần mềm cho thiết bị y tế. Các tiêu chuẩn pháp lý yêu cầu cung cấp bằng chứng về tình trạng test cho một kiểm toán viên bên ngoài. Cách truyền đạt tình trạng test nào PHÙ HỢP NHẤT cho mục đích này?*

a) Verbal updates in the daily stand-up meeting<br>
*Cập nhật bằng lời trong buổi daily stand-up*

b) Formal test reports that follow a defined template<br>
*Các test report chính thức theo một mẫu đã định nghĩa*

c) Chat messages in the team channel<br>
*Tin nhắn chat trong kênh của nhóm*

d) A burn-down chart on the team board<br>
*Một burn-down chart trên bảng của nhóm*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-5.3.3

b) is correct: the means of communication also depends on regulatory standards; evidence for an external auditor needs formal reports following a template (syllabus 5.3.3).<br>
*b) đúng: cách truyền đạt tùy cả quy định pháp lý (regulatory standards); bằng chứng cho auditor bên ngoài cần báo cáo chính thức theo mẫu (syllabus 5.3.3).*

a) is wrong: verbal updates leave no evidence.<br>
*a) sai: nói miệng không để lại bằng chứng.*

c) is wrong: chat is an informal channel within the team.<br>
*c) sai: chat là kênh không chính thức trong team.*

d) is wrong: a burn-down chart lets the team track the remaining work; it is not evidence for an auditor.<br>
*d) sai: burn-down chart cho team theo dõi việc còn lại, không phải bằng chứng cho auditor.*

Nguồn: CTFL v4.0.1, mục 5.3.3
</details>

**Câu 8** · K2 · FL-5.4.1

A payroll team stores its test scripts, test data and the application builds in a version control system and baselines them for each release. A tester reviews the test log of last night's run. Which benefit of configuration management does the tester rely on?<br>
*Một nhóm tính lương lưu test script, test data và các build của ứng dụng trong một hệ thống quản lý phiên bản và tạo baseline cho mỗi release. Một tester xem lại test log của lần chạy đêm qua. Tester đang dựa vào lợi ích nào của configuration management?*

a) Each entry in the log refers to a uniquely identified version of the test script and of the build it was run against<br>
*Mỗi mục trong log tham chiếu tới một phiên bản được định danh duy nhất của test script và của build mà nó đã chạy trên đó*

b) After the baseline, any tester may change the test scripts directly without going through change control<br>
*Sau khi có baseline, tester nào cũng có thể sửa trực tiếp test script mà không cần qua change control*

c) Each failure in the log has already been given a priority to fix<br>
*Mỗi failure trong log đã được gán sẵn độ ưu tiên sửa*

d) The test scripts no longer need maintenance when the payroll rules change<br>
*Test script không còn cần bảo trì khi quy tắc tính lương thay đổi*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-5.4.1

a) is correct: configuration management uniquely identifies and version-controls every configuration item, including test items, and ensures that testware references the right versions unambiguously (syllabus 5.4).<br>
*a) đúng: CM định danh duy nhất, quản lý phiên bản mọi configuration item, kể cả test item, và bảo đảm testware tham chiếu rõ ràng tới đúng phiên bản (syllabus 5.4).*

b) is wrong: a baselined item can be changed only through formal change control.<br>
*b) sai: item đã baseline chỉ đổi qua change control chính thức.*

c) is wrong: the priority to fix is a field of the defect report, part of defect management.<br>
*c) sai: priority để sửa là trường của defect report, thuộc defect management.*

d) is wrong: configuration management does not remove the need to maintain test scripts when requirements change.<br>
*d) sai: CM không loại bỏ việc bảo trì test script khi requirement đổi.*

Nguồn: CTFL v4.0.1, mục 5.4
</details>

**Câu 9** · K3 · FL-5.5.1

Requirement REQ-LP-3 of an online shop states: "Members receive 2 loyalty points for every full 100.00 spent." A tester writes the following defect report draft.<br>
*Requirement REQ-LP-3 của một cửa hàng trực tuyến ghi: "Hội viên nhận 2 điểm thưởng cho mỗi 100.00 chi tiêu trọn vẹn." Một tester viết bản nháp defect report sau.*

| Field | Content |
|---|---|
| ID | LP-311 |
| Title | Wrong number of loyalty points credited for orders over 1,000.00 |
| Date, author | 2026-11-30, system tester |
| Test object, environment | Shop web app 2.4.0 build 118, staging-1, Firefox 133 |
| Steps | 1. Log in as test user member05 2. Add products for a total of 1,250.00 3. Complete checkout with a test card 4. Open "My points" |
| Actual result | 12 points credited |
| Severity | Medium |
| Status | Open |

Which information is MOST important to add so that the developer can resolve the defect?<br>
*Thông tin nào QUAN TRỌNG NHẤT cần bổ sung để developer có thể giải quyết defect?*

a) The name of the developer who should fix the defect<br>
*Tên developer sẽ sửa defect*

b) A database dump taken after each step of the test<br>
*Một bản dump database lấy sau mỗi bước của test*

c) The expected result: 24 points, according to REQ-LP-3<br>
*Kết quả mong đợi: 24 điểm, theo REQ-LP-3*

d) The priority of the defect<br>
*Priority của defect*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · FL-5.5.1

c) is correct: the draft has no expected result; 1 250.00 contains 12 "full 100.00" amounts, times 2 = 24 points; without the expected result the developer cannot see what is wrong with 12 (syllabus 5.5).<br>
*c) đúng: bản nháp thiếu expected result; 1 250,00 có 12 lần "đủ 100,00", nhân 2 = 24 điểm; không có expected result thì dev không biết 12 sai ở đâu (syllabus 5.5).*

a) is wrong: the person who fixes it is assigned by the defect management process; it is not a defect report field.<br>
*a) sai: người sửa do quy trình defect management phân công, không phải trường của defect report.*

b) is wrong: a dump after each step makes the report heavy without stating the expectation.<br>
*b) sai: dump sau mỗi bước làm report nặng mà không chỉ ra kỳ vọng.*

d) is wrong: priority is management information; it does not help resolve the defect.<br>
*d) sai: priority là thông tin quản lý, không giúp giải quyết defect.*

Nguồn: CTFL v4.0.1, mục 5.5
</details>

**Câu 10** · K3 · FL-5.5.1

A museum charges by age: children (0 to 11) pay 5.00, adults (12 to 64) pay 10.00 and seniors (65 and older) pay 6.00. The log of a test run shows:<br>
*Một bảo tàng thu phí theo tuổi: trẻ em (0 đến 11) trả 5.00, người lớn (12 đến 64) trả 10.00 và người cao tuổi (từ 65) trả 6.00. Log của một lần chạy test như sau:*

| Test | Age | Expected | Actual | Result |
|---|---|---|---|---|
| 1 | 11 | 5.00 | 5.00 | Pass |
| 2 | 12 | 10.00 | 10.00 | Pass |
| 3 | 63 | 10.00 | 10.00 | Pass |
| 4 | 64 | 10.00 | 6.00 | Fail |
| 5 | 65 | 6.00 | 6.00 | Pass |
| 6 | 70 | 6.00 | 6.00 | Pass |

Which of the following is the BEST description of the failure in the defect report?<br>
*Điều nào sau đây mô tả failure TỐT NHẤT trong defect report?*

a) Visitors aged exactly 64 are charged the senior price of 6.00 instead of the adult price of 10.00<br>
*Khách đúng 64 tuổi bị tính giá người cao tuổi 6.00 thay vì giá người lớn 10.00*

b) Ticket prices are calculated incorrectly for some ages<br>
*Giá vé bị tính sai cho một số độ tuổi*

c) All visitors aged 63 or older are charged the wrong price<br>
*Mọi khách từ 63 tuổi trở lên đều bị tính sai giá*

d) Test 4 has an incorrect expected result and must be corrected<br>
*Test 4 có kết quả mong đợi sai và phải được sửa*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K3 · FL-5.5.1

a) is correct: only the test with age 64 fails; a good description states the exact condition (exactly 64 years old) and the deviation (price 6.00 instead of 10.00) (syllabus 5.5).<br>
*a) đúng: chỉ test tuổi 64 fail; mô tả tốt nêu đúng điều kiện (đúng 64 tuổi) và sai lệch (giá 6,00 thay vì 10,00) (syllabus 5.5).*

b) is wrong: it is too general and does not help reproduction.<br>
*b) sai: quá chung chung, không giúp tái hiện.*

c) is wrong: ages 63, 65 and 70 are all correct; the described pattern is wrong.<br>
*c) sai: tuổi 63, 65, 70 đều đúng; mô tả sai pattern.*

d) is wrong: the expected 10.00 matches the rule (12 to 64 is adult); blaming the test case is wrong.<br>
*d) sai: expected 10,00 khớp quy tắc (12 đến 64 là người lớn); đổ lỗi cho test case là sai.*

Nguồn: CTFL v4.0.1, mục 5.5
</details>

<details><summary>Bảng đáp án / Answer key</summary>

| Câu | Đáp án | LO |
|---|---|---|
| 1 | b | FL-5.2.1 (K1) |
| 2 | d | FL-5.3.1 (K1) |
| 3 | b, d | FL-5.2.2 (K2) |
| 4 | a | FL-5.2.3 (K2) |
| 5 | c | FL-5.2.4 (K2) |
| 6 | d | FL-5.3.2 (K2) |
| 7 | b | FL-5.3.3 (K2) |
| 8 | a | FL-5.4.1 (K2) |
| 9 | c | FL-5.5.1 (K3) |
| 10 | a | FL-5.5.1 (K3) |

</details>

## Tự đánh giá

| Điểm | Việc tiếp theo |
|---|---|
| ≥ 8/10 | Qua; ghi điểm, làm [de-02](../de-thi-thu/de-02.md) theo kế hoạch |
| 6–7/10 | Sai câu 1, 3, 4, 5 → đọc lại [5.2 Risk Management](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#52-risk-management) và [lỗi hay sai mục 9](../kinh-nghiem/loi-hay-sai.md#9-project-risk-và-product-risk); sai câu 2, 6, 7 → đọc lại [5.3](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md#53-test-monitoring-test-control-and-test-completion); sai câu 9, 10 → làm lại [Bài mẫu 2](#bài-mẫu-2-viết-defect-report) không nhìn lời giải |
| < 6/10 | Học lại bước 2–6 của lộ trình hôm nay, rồi mới làm de-02 |

- Tick FL-5.2.1 → FL-5.5.1 trong [checklist 64 LO](../lo-trinh/checklist-64-lo.md); điền dòng tổng kết chương 5.
- Ghi điểm vào dòng ngày 9 của [tiến độ](../tien-do.md).
- Mỗi câu sai ghi một dòng vào [sổ tay lỗi sai](../so-tay-loi-sai.md), nguồn câu ghi "Bài học ngày 9 câu N".

## Bẫy của chủ đề này

- **Risk level tính ngược**: đề cho risk level và likelihood (phần trăm) rồi hỏi impact; impact cao không nói gì về likelihood (đề mẫu D câu 34).
- **Project hay product**: scope creep, tool hỗ trợ kém, cắt chi phí là project risk; response time, bảo mật, accessibility là product risk (đề mẫu D câu 35, chọn hai).
- **Bốn cách ứng phó**: hoạt động test cụ thể (test độc lập, performance testing, BVA) là mitigation; bảo hiểm là transfer; không làm gì là acceptance (đề mẫu A câu 35, B câu 34).
- **Progress hay completion report**: "kế hoạch giai đoạn tới" là progress; "bài học kinh nghiệm" là completion; chi tiết từng defect không thuộc test report (đề mẫu C câu 36, D câu 36).
- **Truyền đạt tình trạng**: burn-down chart cho việc đã xong và còn lại trong iteration; team phân tán thì nói trực tiếp kém khả thi nhất (đề mẫu A câu 36, B câu 36).
- **Defect report**: dạng "cannot reproduce" thì tìm thông tin tái hiện còn thiếu (môi trường, phiên bản, dữ liệu); dạng chọn mô tả thì chọn câu nêu đúng pattern (đề mẫu A, B, C, D câu 38; CM luôn ở câu 37).
