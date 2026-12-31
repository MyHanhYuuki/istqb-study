# Ôn thi ISTQB CTAL-TAE v2.0

Bộ ôn thi Certified Tester Advanced Level Test Automation Engineering (CTAL-TAE v2.0): thông tin đề, bài học 8 chương có câu luyện, đề thi thử, thẻ ghi nhớ và lộ trình theo learning objective.

- **Trạng thái**: có bài học 8 chương (52 câu luyện), 2 đề thi thử (01, 02; mỗi đề 40 câu, 66 điểm), 48 thẻ ghi nhớ
- **Thông tin đề**: 40 câu, 90 phút, đỗ khi đạt 43/66 điểm ([chi tiết và nguồn](00-thong-tin-ky-thi.md))
- **Phạm vi**: 8 chương, 29 learning objective
- **Người hướng dẫn**: agent `istqb-coach` ([`.claude/agents/istqb-coach.md`](../.claude/agents/istqb-coach.md))
- **Liên quan**: kiến trúc test tự động thực hành trong [qa-agent-kit](https://github.com/MyHanhYuuki/qa-agent-kit)

## Cấu trúc

| File / thư mục | Nội dung |
|---|---|
| [00-thong-tin-ky-thi.md](00-thong-tin-ky-thi.md) | Cấu trúc đề chính thức (số câu, điểm theo chương), nguồn |
| [ke-hoach-on-thi.md](ke-hoach-on-thi.md) | Khung kế hoạch theo chương |
| [tien-do.md](tien-do.md) | Tiến độ từng buổi, điểm thi thử |
| [so-tay-loi-sai.md](so-tay-loi-sai.md) | Câu làm sai và lý do |
| [lo-trinh/](lo-trinh/README.md) | Checklist 29 learning objective |
| [ly-thuyet/](ly-thuyet/README.md) | Lý thuyết theo chương (chưa soạn; nội dung lý thuyết hiện nằm trong bài học) |
| [bai-hoc/](bai-hoc/README.md) | Bài học 8 chương, mỗi bài có câu luyện song ngữ |
| [luyen-tap/](luyen-tap/README.md) | Câu luyện và đáp án từng buổi |
| [de-thi-thu/](de-thi-thu/README.md) | Đề mẫu chính thức và đề tự soạn |
| [on-tap-nhanh/](on-tap-nhanh/README.md) | Thẻ ghi nhớ song ngữ |
| [kinh-nghiem/](kinh-nghiem/README.md) | Mẹo làm bài, lỗi hay sai (chưa soạn) |

## Bài học và tài liệu ôn

| File | Chương | LO | Câu luyện | Thời gian |
|---|---|---|---|---|
| [chuong-01-gioi-thieu-va-muc-tieu.md](bai-hoc/chuong-01-gioi-thieu-va-muc-tieu.md) | 1 | TAE-1.1.1 – 1.2.2 | 6 | 60 phút |
| [chuong-02-chuan-bi-test-automation.md](bai-hoc/chuong-02-chuan-bi-test-automation.md) | 2 | TAE-2.1.1 – 2.2.2 | 7 | 200 phút |
| [chuong-03-kien-truc-test-automation.md](bai-hoc/chuong-03-kien-truc-test-automation.md) | 3 | TAE-3.1.1 – 3.1.5 | 7 | 240 phút |
| [chuong-04-trien-khai-test-automation.md](bai-hoc/chuong-04-trien-khai-test-automation.md) | 4 | TAE-4.1.1 – 4.3.1 | 6 | 170 phút |
| [chuong-05-chien-luoc-trien-khai-ci-cd.md](bai-hoc/chuong-05-chien-luoc-trien-khai-ci-cd.md) | 5 | TAE-5.1.1 – 5.1.3 | 7 | 110 phút |
| [chuong-06-bao-cao-va-metric.md](bai-hoc/chuong-06-bao-cao-va-metric.md) | 6 | TAE-6.1.1 – 6.1.3 | 6 | 170 phút |
| [chuong-07-kiem-chung-tas.md](bai-hoc/chuong-07-kiem-chung-tas.md) | 7 | TAE-7.1.1 – 7.1.4 | 6 | 160 phút |
| [chuong-08-cai-tien-lien-tuc.md](bai-hoc/chuong-08-cai-tien-lien-tuc.md) | 8 | TAE-8.1.1 – 8.1.4 | 7 | 240 phút |
| [de-01.md](de-thi-thu/de-01.md) · [đáp án](de-thi-thu/de-01-dap-an.md) | 1–8 | cả 29 LO | 40 câu, 66 điểm | 90 phút + 30 phút chữa |
| [de-02.md](de-thi-thu/de-02.md) · [đáp án](de-thi-thu/de-02-dap-an.md) | 1–8 | cả 29 LO | 40 câu, 66 điểm | 90 phút + 30 phút chữa |
| [the-ghi-nho.md](on-tap-nhanh/the-ghi-nho.md) | 1–8 | cả 29 LO | 48 thẻ | 40 phút một lượt |

## Lộ trình học đề xuất

Mười buổi, mỗi bài học một buổi; chương nhiều điểm (8, 3, 2) học kỹ hơn và ôn lại ở buổi 10. Thời gian mỗi buổi = thời lượng chương theo syllabus + thời gian làm câu luyện.

| Buổi | Nội dung | Thời gian | Điểm trong đề |
|---|---|---|---|
| 1 | [Chương 1](bai-hoc/chuong-01-gioi-thieu-va-muc-tieu.md): mục tiêu, ưu nhược điểm, SDLC, chọn tool | 60 phút | 3 |
| 2 | [Chương 2](bai-hoc/chuong-02-chuan-bi-test-automation.md): testability, environment, phân tích SUT, đánh giá tool | 200 phút | 9 |
| 3 | [Chương 3](bai-hoc/chuong-03-kien-truc-test-automation.md): gTAA, TAA, layer, approach, design pattern | 240 phút | 10 |
| 4 | [Chương 4](bai-hoc/chuong-04-trien-khai-test-automation.md): pilot, deployment risk, maintainability | 170 phút | 7 |
| 5 | [Chương 5](bai-hoc/chuong-05-chien-luoc-trien-khai-ci-cd.md): pipeline, configuration management, contract testing | 110 phút | 8 |
| 6 | [Chương 6](bai-hoc/chuong-06-bao-cao-va-metric.md): thu thập, phân tích dữ liệu, test progress report | 170 phút | 8 |
| 7 | [Chương 7](bai-hoc/chuong-07-kiem-chung-tas.md): kiểm chứng môi trường, suite, kết quả bất ngờ, static analysis | 160 phút | 8 |
| 8 | [Chương 8](bai-hoc/chuong-08-cai-tien-lien-tuc.md): test histogram, schema validation, cải tiến TAS, tái cấu trúc | 240 phút | 13 |
| 9 | [Đề thi thử 01](de-thi-thu/de-01.md), bấm 90 phút, chấm theo bảng điểm từng chương | 120 phút | 66 |
| 10 | Ôn chương dưới 65 % ở buổi 9, [thẻ ghi nhớ](on-tap-nhanh/the-ghi-nho.md), [sổ tay lỗi sai](so-tay-loi-sai.md), làm [đề thi thử 02](de-thi-thu/de-02.md), rồi Sample Exam v2.4 chính thức | 270 phút | 66 |

- **Tổng thời lượng theo syllabus**: 1170 phút cho 8 chương; syllabus ghi khóa học được công nhận tối thiểu 21 giờ (chênh lệch ghi ở [thông tin kỳ thi](00-thong-tin-ky-thi.md)).
- **Mốc 65 % theo chương** là mốc riêng của repo để chọn chương cần ôn lại, không phải quy định của ISTQB.
- Ghi điểm và thời gian từng buổi vào [tiến độ](tien-do.md); câu sai chép vào [sổ tay lỗi sai](so-tay-loi-sai.md).
