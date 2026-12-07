# Kiểm định 12 bài học

Kết quả rà soát 12 giáo án ngày 1–12 và 120 câu "Kiểm tra cuối buổi" theo tiêu chí của người duyệt câu hỏi ISTQB: đáp án đúng, nội dung khớp syllabus, số liệu tính lại, không trùng câu với `ly-thuyet/` và `de-thi-thu/`, trình bày đúng chuẩn repo.

- **Ngày kiểm định**: 2026-12-07
- **Kết luận chung**: cả 12 bài Đạt sau khi sửa
- **Giải mù**: 120/120 khớp bảng đáp án (giải hết câu hỏi trước khi mở khối đáp án nào)
- **Thay đổi bảng đáp án**: không; mọi câu viết lại giữ nguyên chữ cái đáp án và LO
- **Nguồn đối chiếu**: syllabus CTFL v4.0.1, Exam Structure Tables v1.21, đề mẫu chính thức A–D (câu hỏi, đáp án, giải thích, câu bổ sung A1–A26)

## Cách kiểm

1. Giải mù: chỉ đọc phần câu hỏi của từng bài (dừng trước khối đáp án), ghi 120 đáp án ra nháp, rồi mới so với bảng đáp án.
2. Nội dung: đối chiếu từng dòng "Điểm phải nhớ", từng giải thích với mục syllabus; tính lại mọi con số của phần "Làm mẫu" và câu K3 (EP, BVA, decision table, state transition, statement / branch, three-point, ratios, extrapolation, prioritization).
3. Đề mẫu: dựng bảng câu → LO của đề A–D (cả câu bổ sung của đề A) từ file đáp án chính thức, kiểm mọi tham chiếu "đề mẫu X câu Y" và mọi câu "nhóm LO hôm nay ở câu …".
4. Trùng lặp: script so từng câu với mọi câu trong `ly-thuyet/` và `de-thi-thu/` (độ giống từ khóa và lựa chọn chép nguyên văn từ 35 ký tự), đọc tay mọi cặp bị cờ.
5. Trình bày: script kiểm link và anchor, LF, dòng trống giữa các lựa chọn, mã LO trong thân câu, emoji trong tiêu đề, từ cấm, câu về đối tượng đọc; cộng lại thời lượng của từng lộ trình.

## Kết quả từng bài

| Ngày | Khớp giải mù | Sửa | Kết luận |
|---|---|---|---|
| 1 | 10/10 | Không | Đạt |
| 2 | 10/10 | Không | Đạt |
| 3 | 10/10 | Câu 7 viết lại: bản cũ cần biết operational acceptance testing kiểm sao lưu, khôi phục, quản trị người dùng, syllabus chỉ nêu tên dạng này; nay phân biệt component testing và acceptance testing qua thuộc tính của 2.2.1 · Câu 4: bốn lựa chọn chép nguyên văn từ câu luyện chương 2, viết lại lời | Đạt |
| 4 | 10/10 | Câu 8 cùng thân câu và hai lựa chọn với de-07 câu 16, đổi sang chọn biện pháp sửa · Câu 10 cùng đáp án với de-04 câu 40, đổi sang risk "dùng tool khi test thủ công hợp hơn" · Câu 4 lựa chọn đúng chép nguyên văn de-02 câu 16, viết lại lời | Đạt |
| 5 | 10/10 | Bẫy "đề mẫu B câu 20 chỉ tính valid partition" sai nguồn, sửa thành đề mẫu A câu 20 và thêm bẫy đúng của B câu 20 · "câu A15" ghi rõ là câu bổ sung · Thêm dòng "Select ONE option." cho 9 câu · Gộp dòng nhãn mở đầu | Đạt |
| 6 | 10/10 | Bẫy "đề mẫu A câu 22 hỏi expected result sai" sai nội dung, sửa thành câu hỏi rule infeasible · Thêm "Select ONE option." · Gộp dòng nhãn mở đầu | Đạt |
| 7 | 10/10 | Câu 5 lựa chọn e gần nguyên văn câu luyện 23 chương 4, viết lại · Thêm "Select ONE option." · Gộp dòng nhãn mở đầu · Không có câu riêng cho FL-4.5.1: giữ nguyên, vì bài đã dẫn câu luyện 27–28 của lý thuyết và LO này đã có ở 6 đề tự soạn | Đạt |
| 8 | 10/10 | Câu 4 trùng nội dung với de-06 câu 30 (hết ngân sách, stakeholder chấp nhận risk), đổi sang phân biệt tiêu chí có / không với thước đo độ kỹ của exit criteria; ý "hết ngân sách" giữ ở phần giải thích | Đạt |
| 9 | 10/10 | Không | Đạt |
| 10 | 10/10 | Thời lượng mở đầu ghi 20 phút kiểm tra, lộ trình ghi 15 phút + 5 phút chuẩn bị: sửa cho khớp · Ghi rõ mốc 70 %, 32/40, số câu K3 sai là quy ước của repo | Đạt |
| 11 | 10/10 | Câu 1 cùng dạng với câu luyện 24 chương 4 và de-03 câu 26, đổi sang test session sheet · Câu 9 cùng thân câu với de-03 câu 32, đổi sang hỏi khoảng E − SD đến E + SD · Ghi rõ ngưỡng K3 là quy ước của repo | Đạt |
| 12 | 10/10 | Câu 5 trùng de-05 câu 18 (cùng thân câu, cùng 4 lựa chọn), đổi sang câu ghép vai trò · Câu 6 dùng lại user story và AC của câu luyện 31 chương 4, đổi user story · Câu 8 cùng thân câu với câu luyện 8 chương 5, đổi sang Wideband Delphi (chưa có câu nào trong repo) · Ghi rõ bốn mốc đăng ký thi là quy ước của repo | Đạt |
| README | Không áp dụng | Thêm dòng dẫn tới file kiểm định | Đạt |

## Điểm đã kiểm, không phải sửa

- Mọi phần "Làm mẫu" ngày 5–9 tính lại đúng: EP 80 %, Each Choice 4 test và 75 %, BVA 8 và 16 coverage item, decision table 75 % và 66,7 %, state transition 3 test và 35 %, statement 88,9 % → 100 %, branch 50 % → 87,5 % → 100 %, three-point 17 ± 4, ratios 280, extrapolation 18, risk level 30 / 20 / 15, impact tính ngược 60.
- Số câu theo chương và K-level ở dòng mở đầu khớp Exam Structure Tables; vị trí câu của từng nhóm LO trong đề mẫu A–D khớp bảng đáp án chính thức.
- Thời lượng cộng từ bảng lộ trình khớp dòng mở đầu và mục lục: ngày 1 và 4 ≈ 115 phút, ngày 2–3 và 5–9 ≈ 120 phút, ngày 10–12 ≈ 140, 155, 150 phút.
- Ngày 10–12 dài hơn mức 90–120 phút của kế hoạch vì có đề mẫu 60 phút: ghi chú vào [kế hoạch ôn thi](../ke-hoach-on-thi.md) và dòng thời lượng của ngày 10, 12 (ngày 11 đã có), không cắt nội dung bài.
- Câu K3 dạng chuẩn (all transitions từ state table, statement coverage trên pseudocode, extrapolation, three-point nhân số đơn vị) có cùng khuôn với câu luyện trong `ly-thuyet/` nhưng số liệu và tình huống mới; giữ lại vì đây là dạng đề mẫu chính thức hay ra.
- Kinh nghiệm và cách đếm không có trong syllabus đều đã ghi "kinh nghiệm" hoặc "diễn giải".
- Link và anchor: 0 link hỏng; mọi file LF; không còn mã LO trong thân câu, emoji trong tiêu đề hay từ cấm.

## Đợt 2: mục "Giải thích chi tiết"

Mỗi bài được thêm mục "Giải thích chi tiết": các cặp khái niệm dễ nhầm, viết theo khuôn bảng so sánh, ví dụ phân biệt, mẹo nhận ra trong đề, bẫy, nguồn. Chỉ thêm, không xóa hay sửa nội dung cũ.

- **Ngày kiểm định**: 2026-12-07
- **Số chủ đề**: 64 (ngày 1–12: 6, 5, 6, 6, 5, 6, 6, 6, 6, 5, 3, 4)
- **Kết luận chung**: cả 12 bài Đạt sau khi sửa
- **Chỉ thêm**: `git diff --numstat` cột xóa bằng 0 ở cả 12 file
- **Chép nguyên văn**: 0 đoạn 12 từ liên tiếp trùng syllabus hay đề mẫu

| Loại lỗi | Số lỗi | Đã sửa |
|---|---|---|
| Kiến thức | 7 | Ngày 1: ý "chứng minh không còn defect" thêm nhãn diễn giải · Ngày 2: bỏ ý "kết hợp nhiều mức độc lập khắc phục bất lợi" · Ngày 4: ví dụ inspection theo mục 3.2.4 · Ngày 6: cách tìm transition loại trừ nhau (đề mẫu A, C câu 23) và nhãn extended-entry · Ngày 8: lưu ý nguồn lực áp cho cả ba chiến lược ưu tiên · Ngày 9: phân nhóm project risk ở bẫy đề mẫu D câu 35 |
| Dẫn đề mẫu | 1 | Ngày 6: lý do của đề mẫu B câu 23 sửa theo phần giải thích chính thức |
| Thiếu nhãn diễn giải | 2 | Ngày 9: bảng bốn cách ứng phó rủi ro · Ngày 10: mẹo status duplicate / rejected |
| Chép nguyên văn | 1 | Ngày 9: danh sách status defect viết lại lời |
| Trình bày | 1 | Ngày 7–8: câu mở mục |

- **Dẫn đề mẫu**: hơn 100 lượt dẫn đối chiếu với phần giải thích "Is correct" trong thân file đáp án (bảng tóm tắt đầu file bị lệch hàng khi trích text nên không dùng); câu chọn hai A31, B26, B34, D30 khớp.
- **Còn để ngỏ, đã ghi diễn giải**: ngày 10, status "Rejected" ở bẫy đề mẫu A câu 38; ngày 11, test charter có trước khi bắt đầu session.

## Nguồn

- [Syllabus CTFL v4.0.1](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/): mục 1.1–6.2 dẫn trong từng giải thích
- Exam Structure Tables v1.21: số câu theo chương và K-level
- Đề mẫu chính thức A, B, C, D (câu hỏi, đáp án và giải thích; câu bổ sung A1–A26 của bộ A), tải từ trang ISTQB, không lưu trong repo
