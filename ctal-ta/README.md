# Ôn thi ISTQB CTAL-TA v4.0

Bộ ôn thi Certified Tester Advanced Level Test Analyst (CTAL-TA v4.0): thông tin đề, năm bài học theo chương có câu luyện song ngữ, hai đề thi thử 45 câu kèm đáp án, thẻ ghi nhớ và bảng công thức.

- **Trạng thái**: đã có bài học 5 chương, đề thi thử 01 và 02, ôn tập nhanh
- **Thông tin đề**: 45 câu, 78 điểm, đỗ khi đạt 51/78, 120 phút ([chi tiết và nguồn](00-thong-tin-ky-thi.md))
- **Phạm vi**: 5 chương, 36 learning objective
- **Người hướng dẫn**: agent `istqb-coach` ([`.claude/agents/istqb-coach.md`](../.claude/agents/istqb-coach.md))

## Cấu trúc

| File / thư mục | Nội dung |
|---|---|
| [00-thong-tin-ky-thi.md](00-thong-tin-ky-thi.md) | Cấu trúc đề chính thức (số câu, điểm theo chương), nguồn |
| [bai-hoc/](bai-hoc/README.md) | 5 bài lý thuyết theo chương, 38 câu luyện song ngữ có đáp án |
| [de-thi-thu/](de-thi-thu/README.md) | Đề thi thử 01 và 02 (mỗi đề 45 câu, 78 điểm) kèm đáp án; link đề mẫu chính thức |
| [on-tap-nhanh/](on-tap-nhanh/README.md) | Thẻ ghi nhớ song ngữ, bảng công thức và kỹ thuật |
| [lo-trinh/](lo-trinh/README.md) | Checklist 36 learning objective |
| [ke-hoach-on-thi.md](ke-hoach-on-thi.md) | Khung kế hoạch theo chương |
| [tien-do.md](tien-do.md) | Tiến độ từng buổi, điểm thi thử |
| [so-tay-loi-sai.md](so-tay-loi-sai.md) | Câu làm sai và lý do |
| [ly-thuyet/](ly-thuyet/README.md) | Chỗ dành cho ghi chú lý thuyết riêng; lý thuyết chính hiện nằm trong bài học |
| [luyen-tap/](luyen-tap/README.md) | Chỗ dành cho câu luyện thêm từng buổi |
| [kinh-nghiem/](kinh-nghiem/README.md) | Mẹo làm bài, lỗi hay sai (chưa soạn) |

## Kế hoạch học gợi ý

Mười buổi, xếp theo trọng số điểm của đề; chương 3 chiếm 42/78 điểm nên được ba buổi.

| Buổi | Nội dung | Thời gian | Tài liệu |
|---|---|---|---|
| 1 | Chương 1: SDLC, bốn hoạt động test, work product, keyword-driven | 120 phút | [ch1](bai-hoc/ch1-nhiem-vu-ta-trong-quy-trinh-test.md) |
| 2 | Chương 2: risk analysis, chọn regression test (K4) | 75 phút | [ch2](bai-hoc/ch2-risk-based-testing.md) |
| 3 | Chương 3 phần 3.1: domain testing, combinatorial, random | 100 phút | [ch3](bai-hoc/ch3-phan-tich-va-thiet-ke-test.md) |
| 4 | Chương 3 phần 3.2–3.3: CRUD, N-switch, scenario, decision table, metamorphic | 110 phút | [ch3](bai-hoc/ch3-phan-tich-va-thiet-ke-test.md) |
| 5 | Chương 3 phần 3.4–3.5: charter, checklist, crowd, chọn kỹ thuật (K4); làm 10 câu luyện chương 3 | 90 phút | [ch3](bai-hoc/ch3-phan-tich-va-thiet-ke-test.md) |
| 6 | Chương 4: functional suitability, usability, flexibility, interoperability | 60 phút | [ch4](bai-hoc/ch4-dac-tinh-chat-luong.md) |
| 7 | Chương 5: DRE, PCE, model, review technique, DDP, RCA | 120 phút | [ch5](bai-hoc/ch5-phong-ngua-defect.md) |
| 8 | Ôn nhanh: thẻ ghi nhớ, bảng công thức, sổ tay lỗi sai | 60 phút | [on-tap-nhanh](on-tap-nhanh/README.md) |
| 9 | Thi thử đề 01, bấm giờ 120 phút, chấm theo chương | 150 phút | [đề 01](de-thi-thu/de-01.md) |
| 10 | Thi thử đề 02 hoặc đề mẫu chính thức Sample Exam v4.1, ôn lại chương dưới 65 % | 150 phút | [đề 02](de-thi-thu/de-02.md) · [đề thi thử](de-thi-thu/README.md) |

- Mỗi buổi ghi điểm câu luyện vào [tiến độ](tien-do.md) và câu sai vào [sổ tay lỗi sai](so-tay-loi-sai.md).
- Đánh dấu LO đã học trong [checklist 36 LO](lo-trinh/checklist-36-lo.md).
- Trước khi đăng ký thi, mở lại trang chính thức để chắc không có bản syllabus hay cấu trúc đề mới hơn.
