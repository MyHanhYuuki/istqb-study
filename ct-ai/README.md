# Ôn thi ISTQB CT-AI v2.0

Bộ ôn thi Certified Tester AI Testing (CT-AI v2.0): thông tin đề, bài học theo 7 chương, câu luyện song ngữ, đề thi thử tự soạn, thẻ ghi nhớ và lộ trình theo learning objective.

- **Trạng thái**: đã có bài học 7 chương, 49 câu luyện, 2 đề thi thử (đề 01, đề 02, mỗi đề 40 câu), 102 thẻ ghi nhớ
- **Thông tin đề**: 40 câu, 60 phút, đỗ khi đạt 29/44 điểm ([chi tiết và nguồn](00-thong-tin-ky-thi.md))
- **Phạm vi**: 7 chương, 43 learning objective (K2 39 · K3 4)
- **Người hướng dẫn**: agent `istqb-coach` ([`.claude/agents/istqb-coach.md`](../.claude/agents/istqb-coach.md))
- **Liên quan**: đối chiếu syllabus v2.0 với đồ án kiểm thử chatbot: [ai-chatbot-testing/docs/istqb-ct-ai-v2.md](https://github.com/MyHanhYuuki/ai-chatbot-testing/blob/main/docs/istqb-ct-ai-v2.md)

## Cấu trúc

| File / thư mục | Nội dung |
|---|---|
| [00-thong-tin-ky-thi.md](00-thong-tin-ky-thi.md) | Cấu trúc đề chính thức (số câu, điểm theo chương), nguồn |
| [bai-hoc/](bai-hoc/README.md) | 7 bài học theo chương, phủ 43 LO, 49 câu luyện song ngữ có đáp án |
| [de-thi-thu/](de-thi-thu/README.md) | 2 đề thi thử tự soạn (đề 01, đề 02; mỗi đề 40 câu, 44 điểm) và đáp án; link đề mẫu chính thức v2.2 |
| [on-tap-nhanh/](on-tap-nhanh/README.md) | 102 thẻ ghi nhớ song ngữ theo chương |
| [lo-trinh/](lo-trinh/README.md) | Checklist 43 learning objective |
| [ke-hoach-on-thi.md](ke-hoach-on-thi.md) | Khung kế hoạch theo chương |
| [tien-do.md](tien-do.md) | Tiến độ từng buổi, điểm thi thử |
| [so-tay-loi-sai.md](so-tay-loi-sai.md) | Câu làm sai và lý do |
| [ly-thuyet/](ly-thuyet/README.md) | Ghi chú lý thuyết riêng theo LO (chưa soạn; nội dung chính nằm trong bài học) |
| [luyen-tap/](luyen-tap/README.md) | Câu luyện thêm theo buổi (chưa có) |
| [kinh-nghiem/](kinh-nghiem/README.md) | Mẹo làm bài, lỗi hay sai (chưa soạn) |

## Lộ trình học đề xuất

Chia theo điểm của từng chương trong đề (chương 3, 4, 6 nặng điểm nhất và có câu K3 2 điểm); mỗi buổi khoảng 2–3,5 giờ.

| Buổi | Nội dung | File | Điểm trong đề | Thời gian |
|---|---|---|---|---|
| 1 | Chương 1: AI-based system, các mức AI, công nghệ, phần cứng, hosting, framework, quy định | [ch01](bai-hoc/ch01-gioi-thieu-ai.md) | 6 | 150 phút |
| 2 | Chương 2 và chương 7: đặc tính chất lượng ISO/IEC 25059, safety, acceptance criteria; rủi ro phát triển và kiểm thử triển khai | [ch02](bai-hoc/ch02-dac-tinh-chat-luong-ai.md) · [ch07](bai-hoc/ch07-kiem-thu-phat-trien-ml.md) | 3 + 2 | 115 phút |
| 3 | Chương 3 phần 1: dạng ML, ML workflow, fine-tuning / RAG, chuẩn bị dữ liệu, ba tập dữ liệu (mục 3.1–3.2) | [ch03](bai-hoc/ch03-machine-learning.md) | 8 (cả chương) | 210 phút |
| 4 | Chương 3 phần 2: tính metric từ confusion matrix (K3), neural network, coverage (mục 3.3–3.4) và câu luyện | [ch03](bai-hoc/ch03-machine-learning.md) | | 210 phút |
| 5 | Chương 4: locked / adaptive, thống kê, test oracle, GenAI, red teaming (K3), test level, rủi ro | [ch04](bai-hoc/ch04-kiem-thu-he-thong-ai.md) | 8 | 240 phút |
| 6 | Chương 5: bias, data pipeline, representativeness, dataset constraint (K3), label correctness | [ch05](bai-hoc/ch05-kiem-thu-du-lieu-dau-vao.md) | 7 | 220 phút |
| 7 | Chương 6 phần 1: rủi ro model, tài liệu model, functional performance thống kê, adversarial (mục 6.1.1–6.1.4) | [ch06](bai-hoc/ch06-kiem-thu-model-ml.md) | 10 (cả chương) | 140 phút |
| 8 | Chương 6 phần 2: metamorphic testing (K3), drift, overfitting / underfitting, A/B, back-to-back (mục 6.1.5–6.1.10) và câu luyện | [ch06](bai-hoc/ch06-kiem-thu-model-ml.md) | | 140 phút |
| 9 | Ôn thẻ ghi nhớ 7 chương, rồi làm đề thi thử 01 bấm giờ 60 phút, chấm theo chương | [thẻ ghi nhớ](on-tap-nhanh/the-ghi-nho.md) · [đề 01](de-thi-thu/de-01.md) | 44 | 150 phút |
| 10 | Học lại chương dưới 70 %, đọc sổ tay lỗi sai, làm đề thi thử 02, rồi Sample Exam v2.2 chính thức | [đề thi thử](de-thi-thu/README.md) | 44 | 150 phút |

- **Sau mỗi buổi**: ghi điểm câu luyện vào [tiến độ](tien-do.md), chép câu sai vào [sổ tay lỗi sai](so-tay-loi-sai.md), tick LO trong [checklist](lo-trinh/checklist-43-lo.md).
- **Mục tiêu trước khi đăng ký thi**: vượt 29/44 ở đề 01 và ở Sample Exam v2.2; mốc an toàn chốt sau đề mẫu đầu tiên.
