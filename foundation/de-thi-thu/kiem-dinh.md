# Kiểm định 4 đề thi thử tự soạn

Kết quả rà soát de-01 đến de-04 theo tiêu chí của người duyệt câu hỏi ISTQB: đáp án đúng, nhiễu hợp lý, không lộ đáp án, phân bổ chương và K-level, không trùng câu giữa các đề.

- **Ngày kiểm định**: 2026-12-06
- **Kết luận chung**: cả 4 đề Đạt sau khi sửa
- **Giải mù de-03, de-04**: 40/40 và 40/40 khớp bảng đáp án (giải trước khi mở file đáp án)
- **Phân bổ**: cả 4 đề khớp Exam Structure Tables (chương 1–6: 8 · 6 · 4 · 11 · 9 · 2; K1 8 · K2 24 · K3 8), LO và K-level trong bảng đáp án khớp syllabus
- **Thay đổi bảng đáp án**: không; mọi câu sửa giữ nguyên chữ cái đáp án nên cân bằng a/b/c/d không đổi

## de-01

| Hạng mục | Kết quả |
|---|---|
| Khớp lần giải | 40/40 (giải kiểm, đã thấy bảng đáp án trước nên không tính là giải mù) |
| Câu đã sửa · lý do | 13, 25, 26, 37 · đáp án dài hơn hẳn các nhiễu (bias lựa chọn dài nhất); cân lại độ dài, nội dung không đổi |
| Kết luận | Đạt |

## de-02

| Hạng mục | Kết quả |
|---|---|
| Khớp lần giải | 40/40 (giải kiểm, không mù) |
| Câu đã sửa · lý do | 2, 3, 5, 6, 7, 14, 19, 26, 36 · bias lựa chọn dài nhất; cân lại độ dài, nội dung không đổi |
| Kết luận | Đạt |

## de-03

| Hạng mục | Kết quả |
|---|---|
| Khớp lần giải mù | 40/40 |
| Câu đã sửa · lý do | 1 · gần như câu đảo của de-01 câu 1, đổi sang tình huống "causing failures and finding defects" |
| | 4 · trùng de-02 câu 4 (defects cluster together), đổi sang nguyên tắc exhaustive testing is impossible |
| | 10 · trùng de-02 câu 10 (BDD), đổi sang điểm chung của TDD, ATDD, BDD |
| | 12 · trùng de-02 câu 13 (system integration với cổng thanh toán ngoài), đổi sang component integration testing |
| | 13 · trùng de-02 câu 14 (confirmation và regression), đổi sang impact analysis |
| | 15, 37 · nhiễu dùng "Only" lặp lại và đáp án dài nhất; viết lại nhiễu |
| | 17 · cặp đôi với de-01 câu 16 (maintainability), đổi sang "static tìm defect trực tiếp" |
| | 19 · đáp án trùng nguyên văn de-02 câu 19, đổi sang đặc điểm của white-box |
| | 27 · trùng de-02 câu 26 (checklist), đổi sang tình huống checklist mức cao |
| | 28 · đảo của de-02 câu 28 (rule-oriented), đổi sang ví dụ scenario-oriented |
| | 29 · cùng khuôn với de-01 câu 29 (tối đa 2 lần, cộng từ hạn hiện tại), viết lại bộ AC có tính tiền và giới hạn thời lượng |
| | 35 · cùng khuôn với de-01 câu 35, đổi sang ghép biện pháp với 4 phương án phản ứng rủi ro |
| | 40 · đáp án trùng de-02 câu 40, đổi sang lợi ích "giảm việc thủ công lặp lại" |
| | 6 · bias lựa chọn dài nhất |
| Kết luận | Đạt |

## de-04

| Hạng mục | Kết quả |
|---|---|
| Khớp lần giải mù | 40/40 |
| Câu đã sửa · lý do | 2 · trùng de-01 câu 8 (lợi ích whole team), đổi sang tester cộng tác với business representative |
| | 9 · đáp án trùng nguyên văn de-01 câu 10, đổi sang "review từ bản nháp" |
| | 24 · trùng de-01 câu 25 (white-box khi spec lỗi thời), đổi sang giá trị của coverage measure |
| | 26 · đảo của de-01 câu 26 (fault attack), đổi sang tình huống error guessing |
| | 33 · trùng de-02 câu 36 (rủi ro cao thì test kỹ hơn), đổi sang chọn test type và test level theo rủi ro |
| | 39 · trùng de-02 câu 39 (test design tool sinh test từ state model), đổi sang static testing tools |
| | 21 · lời giải nhiễu a, b chưa chính xác; nay 6 = số item 2-value BVA, 8 = 2-value có −1 và 100 |
| | 7, 10, 14, 15, 28, 31, 35, 40 · bias lựa chọn dài nhất |
| Kết luận | Đạt |

Câu 21 (3-value BVA, miền 0–99): giữ đáp án 11; theo đề mẫu B câu 21, biên ở mép miền không có hàng xóm ngoài miền (không tính −1), áp dụng đối xứng cho 100.

## de-05

| Hạng mục | Kết quả |
|---|---|
| Khớp lần giải mù | 40/40 |
| Phân bổ, chữ cái | khớp Exam Structure Tables, LO và K-level khớp syllabus; a 10 · b 10 · c 9 · d 9 (câu 15, 35 chọn hai) |
| Câu đã sửa · lý do | 33 · đề chưa nêu cách xử lý phụ thuộc; thêm quy tắc "luôn chạy test priority cao nhất chưa chạy, test nó phụ thuộc chạy ngay trước nó" (theo mục 5.1.5 và đề mẫu A câu 33), đáp án TC2 không đổi |
| | 3 · thêm "MOST directly" vào thân câu; lời giải nhiễu b nói rõ vì sao "exhaustive testing is impossible" không phải đáp án |
| | 4 · đáp án d trùng nguyên văn nhiễu c của de-01 câu 5; đổi sang việc khác của test implementation (gom test procedure thành test suite) |
| | 11 · nhiễu a trùng nguyên văn đáp án de-02 câu 12; viết lại lời |
| Kết luận | Đạt |

Câu 3: "Exhaustive testing is impossible" không đứng được làm đáp án; thông báo "proven to contain no defects" bị bác trực tiếp bởi nguyên tắc 1. Đáp án dài nhất là do tên nguyên tắc, không sửa được.

## de-06

| Hạng mục | Kết quả |
|---|---|
| Khớp lần giải mù | 40/40 |
| Phân bổ, chữ cái | khớp Exam Structure Tables, LO và K-level khớp syllabus; a 10 · b 9 · c 9 · d 9 (câu 12, 16, 37 chọn hai) |
| Câu đã sửa · lý do | 32 · thêm cùng quy tắc phụ thuộc như de-05 câu 33; đáp án TC4 không đổi |
| | 15 · cùng ý đáp án với de-03 câu 15 ("mọi work product đọc hiểu được"); đổi sang tình huống 4 work product, phân biệt review và static analysis |
| Kết luận | Đạt |

Câu 10 (NOT good practice) có thân câu gần giống de-01 câu 10 nhưng hỏi chiều ngược; giữ vì FL-2.1.2 chỉ có 4 ý (xem "Còn để ý").

Đáp án đề này làm nhiễu đề kia (de-05, de-06 so với de-01 đến de-04): chấp nhận khi là tên cố định của syllabus (nguyên tắc, vai trò review, nhóm tool, success factor) và tình huống khác; câu chữ dài trùng nguyên văn thì viết lại (de-05 câu 4, 11).

## de-07

| Hạng mục | Kết quả |
|---|---|
| Khớp lần giải mù | 40/40 |
| Phân bổ, chữ cái | khớp Exam Structure Tables, LO và K-level khớp syllabus; a 10 · b 9 · c 10 · d 9 (câu 17, 30 chọn hai) |
| Câu đã sửa · lý do | 30 · cùng khuôn release / iteration planning với de-09 câu 31, nhiễu gần nguyên văn đáp án de-05 câu 31 và de-09 câu 31; đổi sang release planning với hai ý khác (story và acceptance criteria testable, ước lượng theo story), đáp án b, d không đổi |
| | 2 · thân câu "giúp product owner tạo acceptance test" trùng đáp án de-04 câu 2; đổi sang tester ngồi cùng developer viết component test |
| | 4 · cùng tình huống và đáp án với de-02 câu 2 (kết quả test → quyết định chuyển giai đoạn); đổi sang đại diện gián tiếp cho người dùng |
| | 5 · cùng khuôn với de-04 câu 4 (đúng spec, người dùng bỏ dùng); đổi sang testing is context dependent (hai hệ thống, hai mức test) |
| | 9 · cùng đáp án với de-04 câu 9 (review bản nháp); đổi sang hỏi mục đích (shift left), nhiễu không chép de-05 câu 9 |
| | 10 · đáp án gần nguyên văn de-01 câu 11 (trình tự TDD); đổi sang tình huống viết code trước rồi gọi là TDD |
| | 34 · cùng ý API test kiểm acceptance criteria → Q2 với de-10 câu 34; đổi sang simulation |
| | 33 · thêm quy tắc phụ thuộc như de-05 câu 33; đáp án TC1 không đổi |
| | 28 · nhiễu a gần nguyên văn nhiễu de-04 câu 28; viết lại lời |
| Kết luận | Đạt |

Câu 17, 18: đã so với de-05, de-06; không trùng đáp án (17 là chi phí review, 18 là individual review, tên hoạt động cố định và tình huống khác). Mọi câu sửa giữ nguyên chữ cái đáp án.

## de-08

| Hạng mục | Kết quả |
|---|---|
| Khớp lần giải mù | 40/40 |
| Phân bổ, chữ cái | khớp Exam Structure Tables, LO và K-level khớp syllabus; a 9 · b 10 · c 10 · d 9 (câu 5, 15 chọn hai) |
| Câu đã sửa · lý do | 13 · "thẻ ngân hàng thật" khiến system integration testing có thể bị coi là đúng; nêu rõ khách hàng dùng hằng ngày và cho biết app có đáp ứng nhu cầu không (beta, acceptance testing) |
| | 15 · cùng khuôn với de-09 câu 15 (state model hình thức, thư viện bên thứ ba cấm phân tích); đổi đáp án thứ hai sang script SQL định nghĩa schema, nhiễu thành video thao tác |
| | 6 · cùng đáp án residual risk với de-04 câu 7; đổi sang đánh giá coverage, coverage criteria làm KPI |
| | 11 · đáp án gần nguyên văn nhiễu de-06 câu 12; viết lại thân câu (máy chủ cài tay) và lời đáp án |
| | 31 · cùng đáp án smoke test là entry criterion với de-02 câu 30; đổi sang test data sẵn sàng |
| | 17 · cùng khuôn với de-06 câu 16 (thiếu test cho AC, tải, rò bộ nhớ); đổi sang mâu thuẫn requirement |
| | 26 · cùng đáp án với de-01 câu 27 (exploratory kết hợp EP); đổi sang chọn tester có kinh nghiệm, kiến thức miền |
| | 34 · cùng đáp án với de-06 câu 37 (progress không chính thức, completion theo mẫu); đổi sang điều chỉnh báo cáo theo đối tượng |
| | 5, 8, 9, 33 · lựa chọn trùng nguyên văn đề khác (de-01 câu 5, de-10 câu 4, de-02 câu 8, de-01 câu 10, de-03 câu 9, de-01 câu 35); viết lại lời |
| Kết luận | Đạt |

Câu 13: "beta test" là acceptance testing theo mục 2.2.1; sau khi sửa, thân câu nêu người thực hiện (khách hàng) và mục tiêu (đáp ứng nhu cầu), không còn chi tiết gợi interface. Mọi câu sửa giữ nguyên chữ cái đáp án.

## de-09

| Hạng mục | Kết quả |
|---|---|
| Khớp lần giải mù | 40/40 |
| Phân bổ, chữ cái | khớp Exam Structure Tables, LO và K-level khớp syllabus; a 10 · b 9 · c 10 · d 9 (câu 13, 40 chọn hai) |
| Câu đã sửa · lý do | 3 · cùng thân câu và đáp án với de-05 câu 2 (model checking là QC); đổi sang cách QA dùng test result (phản hồi về quy trình) |
| | 5 · cùng tình huống "tuyên bố không còn defect" với de-05 câu 3; đổi sang nguyên tắc testing is context dependent (dùng lại nguyên test approach của hệ thống an toàn) |
| | 7 · cùng tình huống viết script sinh dữ liệu với de-05 câu 7; đổi sang domain knowledge (tester từng làm nhân viên cấp phép) |
| | 8 · đáp án là bản diễn đạt lại của de-07 câu 2 (chuyển giao kiến thức test); đổi sang "ai đủ kỹ năng làm được mọi việc, mọi người chịu trách nhiệm chất lượng" |
| | 9 · đáp án là bản diễn đạt lại của de-07 câu 11 (manual test dùng experience-based); đổi sang tài liệu nhẹ trong Agile |
| | 10 · cùng thân câu với de-05 câu 9 (corresponding test activity → quality control); đổi sang analysis và design sớm → early testing |
| | 17 · thân câu gần nguyên văn de-05 câu 17 (planning); đổi sang fixing and reporting |
| | 27 · đáp án gần nguyên văn de-05 câu 27 (item là exit criterion); đổi sang item kiểm tự động được |
| | 34 · cùng đáp án smoke test → Q4 với de-06 câu 33; đổi sang user experience prototype → Q2 |
| Kết luận | Đạt |

Giữ nguyên: câu 15 (so với de-08 câu 15) và câu 31 (so với de-07 câu 30) do phía de-07/08 viết lại; câu 25 (defect of omission, tình huống khác de-05 câu 25), câu 36 (risk monitoring, tình huống khác de-06 câu 35) vì FL-4.3.3, FL-5.2.4 có ít ý và lời khác hẳn.

## de-10

| Hạng mục | Kết quả |
|---|---|
| Khớp lần giải mù | 40/40 |
| Phân bổ, chữ cái | khớp Exam Structure Tables, LO và K-level khớp syllabus; a 10 · b 9 · c 9 · d 9 (câu 6, 11, 36 chọn hai) |
| Câu đã sửa · lý do | 36 · nhiễu-đáp án a "deviations from the test plan" không bảo vệ được: test progress report cũng có "notable deviations" so với lịch (mục 5.3.2); thay bằng "unmitigated risks, defects not fixed" (chỉ có trong completion report), đáp án a, c không đổi |
| | 18 · trùng gần nguyên văn de-06 câu 17 (inspection, tác giả xin làm scribe); đổi sang "một work product review bằng nhiều loại review" (informal trước technical) |
| | 25 · cùng tình huống pseudocode, đáp án gần nguyên văn de-06 câu 24; đổi sang reviewer lần control flow graph bằng tay, nhiễu error guessing |
| | 40 · đáp án nguyên văn de-06 câu 40; đổi sang rủi ro dựa vào tool quá mức, bỏ qua tư duy phản biện |
| | 15 · đáp án là bản diễn đạt lại của de-07 câu 15 (thiếu stakeholder → làm lại); đổi sang lợi ích "tập trung vào tính năng giá trị cao nhất" |
| | 16 · đáp án kéo dài nguyên văn de-07 câu 16 (training); đổi sang success factor "support from management" |
| | 9 · thân câu NOT gần giống de-06 câu 10; viết lại thành tình huống lập danh sách thực hành tốt, đáp án không đổi |
| | Bảng bẫy: câu 2 ghi nhầm nguồn "mẫu A câu A3", đúng là mẫu D câu 2 (root cause là áp lực / mệt mỏi); thêm câu 3 (mẫu A câu 3); câu 22, 24 nói rõ phần nào lấy từ đề mẫu (A22 hỏi rule bất khả, C24 đếm nhánh trên CFG), phần nào là bẫy tự thêm; câu 23, 38 mô tả lại cho khớp lời giải đề mẫu |
| Kết luận | Đạt |

Bẫy đã kiểm lại từng câu với file đáp án đề mẫu: câu 20 (A20 Each Choice có ràng buộc), 21 (B21 biên mép miền chỉ có hàng xóm phía trong, ra 50 %), 23 (A23, C23 transition vào trạng thái kết thúc không chung một test), 31 (A32 tính xuôi), 32 (C32 chạy priority 1 kèm tiền điều kiện trước) đều có đúng một đáp án theo syllabus. Câu 4 (identify infrastructure and tools → test design) là chiều ngược của de-08 câu 5 nhưng khác thân câu và lời, giữ làm bẫy.

## Phương pháp

1. Giải mù de-03, de-04, ghi 80 đáp án ra nháp trước khi mở file đáp án, rồi đối chiếu.
2. Giải kiểm de-01, de-02 và đọc toàn bộ lời giải của cả 4 đề, đối chiếu từng mục syllabus.
3. Đếm phân bổ chương / K-level và chữ cái đáp án bằng script; so LO, K-level với danh sách LO của syllabus.
4. Đo độ dài lựa chọn: đánh dấu câu có đáp án dài hơn nhiễu dài nhất từ 20 % trở lên, sửa các câu lệch nhiều.
5. So sánh lựa chọn giữa các đề để tìm câu trùng hoặc câu đảo (cùng ý, cùng khuôn), viết lại bản ở đề sau.
6. Quét trùng nguyên văn 12 từ với syllabus và đề mẫu: chỉ có cụm từ chuẩn của syllabus, không chép câu đề mẫu.

## Còn để ý

- LO K1 ít ý (FL-2.1.2, FL-2.1.3, FL-1.1.1) xuất hiện ở cả 4 đề, đáp án khác nhau nhưng nhiễu của đề này có thể là đáp án của đề kia; chấp nhận vì syllabus chỉ có 4 ý.
- Câu số (de-04 câu 23, 36) xếp lựa chọn không tăng dần để cân chữ cái đáp án; không sai nhưng khác thói quen đề mẫu.
- de-02 câu 38, de-03 câu 39 có đáp án dài nhất do bản chất câu (báo cáo đầy đủ nhất, tên nhóm tool chính thức).

## Nguồn

- Syllabus CTFL v4.0.1 (2024), các mục dẫn trong từng lời giải
- ISTQB Exam Structure & Rules Tables v1.21, bảng CTFL v4.0
- Đề mẫu chính thức A–D và file đáp án (quy ước BVA theo đề mẫu B câu 21)

## Kiểm chéo 10 đề

Lượt kiểm cuối trước khi đăng, chạy trên cả 10 đề sau các lượt sửa QA.

| Hạng mục | Kết quả |
|---|---|
| Giải mù câu đã viết lại | 45/45 khớp đáp án: de-05 câu 3, 4, 11, 33; de-06 câu 15, 32; de-07 câu 2, 4, 5, 9, 10, 28, 30, 33, 34; de-08 câu 5, 6, 8, 9, 11, 13, 15, 17, 26, 31, 33, 34; de-09 câu 3, 5, 7, 8, 9, 10, 17, 27, 34; de-10 câu 9, 15, 16, 18, 25, 36, 40 |
| Quét trùng giữa các đề | Script so thân câu (tỉ lệ từ, đoạn chung dài nhất) và so đáp án đúng ≥ 8 từ với mọi lựa chọn của 9 đề còn lại. Thân câu giống nhau chỉ ở khuôn hỏi chung ("Which of the following statements about…", "minimum number of test cases…", quy tắc phụ thuộc de-05 câu 33 / de-06 câu 32) với đáp án khác nhau |
| Câu đã sửa · lý do | de-10 câu 15 · đáp án a chép nguyên văn de-02 câu 16 d; diễn đạt lại theo người đấu giá, đáp án không đổi |
| | de-10 câu 40 · nhiễu b gần nguyên văn đáp án de-02 câu 40 e; diễn đạt lại |
| | de-10 câu 9 · nhiễu a, b, c chép nguyên văn đáp án de-01 câu 10, de-03 câu 9, de-02 câu 9; diễn đạt lại cả ba, đáp án d không đổi |
| | de-10 câu 38 · nhiễu a chép nguyên văn đáp án de-01 câu 38; đổi sang "version of the tax calculator and configuration of the test environment" (vẫn đã có trong báo cáo) |
| | de-06 câu 10 · thân câu là bản đảo NOT của de-01 câu 10 (giống 97 %), nhiễu a chép nguyên văn đáp án de-01; thêm tình huống đội thuê xe, diễn đạt lại a, đáp án c không đổi |
| | de-06 câu 12 · nhiễu a gần nguyên văn đáp án de-04 câu 11; diễn đạt lại |
| | de-04 câu 1 · nhiễu b gần nguyên văn đáp án de-02 câu 1; diễn đạt lại |
| Giữ theo quy tắc | Tên cố định của syllabus, tình huống khác: nguyên tắc "Testing shows the presence, not the absence of defects" (de-05 câu 3, de-04 câu 4, de-06 câu 5), success factor "small chunks" (de-04 câu 16, de-07 câu 16), cụm "independent of how the software is implemented" (de-01, de-02 câu 19) |
| Script kiểm cấu trúc | Cả 10 đề: 40 câu đánh số 1–40; chương 8/6/4/11/9/2 và K1/K2/K3 từng chương khớp Exam Structure Tables (K1 8, K2 24, K3 8); bảng đáp án 40 dòng; chữ cái lời giải khớp bảng đáp án; 4 lựa chọn (5 với câu chọn hai), cách nhau dòng trống; danh sách câu chọn hai ở đầu đề và file đáp án khớp; không có "(FL-" trong đề; chỉ LF; không có cụm từ bị cấm theo quy ước viết |
| Kết luận | Đạt cả bộ 10 đề |
