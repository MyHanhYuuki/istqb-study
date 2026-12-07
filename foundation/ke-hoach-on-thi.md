# Kế hoạch ôn thi CTFL v4.0 trong 12 ngày

Lịch ôn 12 ngày, mỗi ngày học khoảng 90–120 phút (ngày 10–12 khoảng 140–155 phút vì có đề mẫu 60 phút, chia được hai phiên), ưu tiên theo số câu trong đề chính thức.

- **Mục tiêu**: ≥ 32/40 ở 2 đề mẫu chính thức liên tiếp, rồi mới đăng ký thi (mốc đỗ 26/40)
- **Căn cứ**: số câu theo chương và K-level trong [thông tin kỳ thi](00-thong-tin-ky-thi.md)
- **Người hướng dẫn**: agent `istqb-coach` ([`.claude/agents/istqb-coach.md`](../.claude/agents/istqb-coach.md))
- **Theo dõi**: [tiến độ](tien-do.md) · [sổ tay lỗi sai](so-tay-loi-sai.md)

## Vì sao chia như vậy

- **Chương 4 + 5 chiếm 20/40 câu** và chứa cả 8 câu K3 (bài áp dụng). Đây là phần "ăn điểm" chắc nhất nếu luyện đủ dạng bài: dành 5/12 ngày.
- **Chương 1 có 8 câu**, toàn K1 / K2 (thuộc khái niệm, phân biệt): 2 ngày.
- **Chương 2, 3, 6 cộng lại 12 câu**: 2 ngày, học gọn theo từ khóa.
- **3 ngày cuối thi thử bằng đề mẫu chính thức** và chữa lỗi. Đề mẫu do ISTQB soạn, sát kiểu câu thật nhất.
- **Đề tự soạn** ([de-thi-thu/](de-thi-thu/README.md)): làm de-01 sau ngày 7 và de-02 sau ngày 9 để đo trước khi vào đề chính thức; de-03 → de-09 để luyện thêm khi còn thời gian hoặc chương nào dưới 70 %; de-10 (khó nhất) làm ngay trước 3 ngày cuối.
- **Học theo từng learning objective**: đánh dấu trong [checklist 64 LO](lo-trinh/checklist-64-lo.md); trước ngày thi đọc [ôn tập nhanh](on-tap-nhanh/README.md) và [kinh nghiệm làm bài](kinh-nghiem/README.md).
- Không có "tủ" theo nghĩa đoán đề: trọng tâm ở đây là **học đúng phần nhiều câu và luyện đúng dạng câu**, theo phân bổ chính thức.

## Lịch 12 ngày

| Ngày | Nội dung | Learning objective | Đầu ra |
|---|---|---|---|
| 1 | Cấu trúc đề, cách đọc câu hỏi (từ khóa "MOST", "BEST", "NOT"). Ch1: mục tiêu test, testing vs debugging, testing và QA, error / defect / failure / root cause, **7 nguyên tắc** | FL-1.1.1 → FL-1.3.1 | 10 câu luyện |
| 2 | Ch1: hoạt động test và task, ảnh hưởng của bối cảnh, testware, **traceability**, vai trò test, kỹ năng, whole team, **độc lập trong test** | FL-1.4.1 → FL-1.5.3 | 12 câu luyện Ch1 (đủ tỉ lệ 2 K1 : 6 K2) |
| 3 | Ch2: SDLC và test, thực hành tốt, test-first (TDD / ATDD / BDD), DevOps, **shift left**, retrospective; **test level, test type**, confirmation vs regression, maintenance testing | FL-2.1.1 → FL-2.3.1 | 10 câu luyện Ch2 |
| 4 | Ch3: static testing (sản phẩm nào review được, giá trị, so với dynamic), **quy trình review, vai trò, loại review**, yếu tố thành công. Ch6: loại công cụ, lợi ích và rủi ro của automation | FL-3.1.1 → FL-3.2.5, FL-6.1.1, FL-6.2.1 | 10 câu luyện Ch3 + Ch6 |
| 5 | Ch4: phân loại kỹ thuật; **EP** và **BVA (2-value, 3-value)**: tính số test case, coverage | FL-4.1.1, FL-4.2.1, FL-4.2.2 | 8 bài EP / BVA |
| 6 | Ch4: **decision table** (rút gọn bảng, coverage) và **state transition** (all states, valid transitions, all transitions coverage) | FL-4.2.3, FL-4.2.4 | 8 bài bảng quyết định / chuyển trạng thái |
| 7 | Ch4: white-box (**statement, branch** coverage, giá trị), experience-based (error guessing, exploratory, checklist), collaboration (user story, acceptance criteria, **ATDD**). Ôn tổng Ch4 | FL-4.3.1 → FL-4.5.3 | 11 câu luyện Ch4 (6 K2 : 5 K3) |
| 8 | Ch5: test plan, đóng góp vào iteration / release planning, **entry vs exit criteria**, **ước lượng** (ratios, extrapolation, Wideband Delphi, three-point), **ưu tiên test case** (risk-based, coverage-based, requirements-based), test pyramid, testing quadrants | FL-5.1.1 → FL-5.1.7 | 6 bài ước lượng / ưu tiên |
| 9 | Ch5: **rủi ro** (likelihood × impact, project vs product risk, ứng phó), metric và báo cáo test, configuration management, **defect report**. Ôn tổng Ch5 | FL-5.2.1 → FL-5.5.1 | 9 câu luyện Ch5 (1 K1 : 5 K2 : 3 K3) |
| 10 | **Đề mẫu chính thức A**, bấm 60 phút. Chấm theo chương, ghi câu sai vào sổ tay | Toàn bộ | Điểm đề A |
| 11 | Ôn chương yếu nhất (theo đề A) + **đề mẫu B** | Theo kết quả | Điểm đề B |
| 12 | Ôn sổ tay lỗi sai + thuật ngữ hay nhầm + **đề mẫu C** (còn thời gian thì đề D) | Theo kết quả | Điểm đề C, quyết định đăng ký thi |

## Mỗi buổi học

1. **10 phút**: đọc lại sổ tay lỗi sai của buổi trước.
2. **40–60 phút**: học LO trong ngày từ [lý thuyết theo chương](ly-thuyet/README.md), ghi chú ngắn bằng lời của mình (`bai-hoc/`).
3. **20–30 phút**: làm câu luyện, chấm, chữa (`luyen-tap/`).
4. **5 phút**: cập nhật [tiến độ](tien-do.md).

## Rút gọn còn 7 ngày (khi gấp)

| Ngày | Nội dung |
|---|---|
| 1 | Ch1 toàn bộ |
| 2 | Ch2 + Ch3 + Ch6 |
| 3 | Ch4: EP, BVA, decision table, state transition |
| 4 | Ch4 phần còn lại + Ch5 phần lập kế hoạch, ước lượng, ưu tiên |
| 5 | Ch5 phần rủi ro, báo cáo, defect report |
| 6 | Đề mẫu A + chữa |
| 7 | Đề mẫu B + ôn sổ tay lỗi sai |

## Bẫy hay gặp khi làm bài

- **Câu phủ định** ("which is NOT…"): gạch chân chữ NOT trước khi chọn.
- **"MOST appropriate / BEST"**: có thể nhiều đáp án đúng một phần, chọn cái khớp syllabus nhất.
- **Thuật ngữ gần nhau**: error / defect / failure; confirmation / regression; test level / test type; validation / verification.
- **K3**: đọc kỹ đề cho "2-value" hay "3-value" BVA, đếm đúng số test case tối thiểu.
- **Chọn theo syllabus**, không theo cách công ty mình đang làm.
