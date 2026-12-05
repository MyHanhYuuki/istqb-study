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
