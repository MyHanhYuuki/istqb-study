# ISTQB Study

Nơi lưu quá trình tự ôn thi ISTQB: kế hoạch, ghi chú bài học, câu luyện, lỗi sai và điểm thi thử.

- **Đang ôn**: Foundation Level CTFL v4.0.1, nhánh [`foundation`](../../tree/foundation)
- **Tiếp theo**: CT-AI v2.0, rồi CTAL-TAE v2.0, rồi CTAL-TA v4.0, mỗi chứng chỉ một nhánh (đang ở mức khung)
- **Kế hoạch**: 12 ngày, ưu tiên theo số câu trong đề chính thức
- **Người hướng dẫn**: agent `istqb-coach` ([`.claude/agents/istqb-coach.md`](.claude/agents/istqb-coach.md)), chỉ dạy theo nguồn chính thức của ISTQB
- **Mục tiêu**: ≥ 32/40 ở 2 đề mẫu chính thức liên tiếp trước khi đăng ký thi

## Chứng chỉ và nhánh

| Chứng chỉ | Nhánh | Thư mục | Đề thi | Trạng thái |
|---|---|---|---|---|
| Foundation Level CTFL v4.0.1 | [`foundation`](../../tree/foundation) | `foundation/` | 40 câu, 60 phút, đỗ 26/40 | Đang ôn |
| AI Testing CT-AI v2.0 | [`ct-ai`](../../tree/ct-ai) | `ct-ai/` | 40 câu, 60 phút, đỗ 29/44 điểm | Khung |
| Advanced Level Test Automation Engineering CTAL-TAE v2.0 | [`ctal-tae`](../../tree/ctal-tae) | `ctal-tae/` | 40 câu, 90 phút, đỗ 43/66 điểm | Khung |
| Advanced Level Test Analyst CTAL-TA v4.0 | [`ctal-ta`](../../tree/ctal-ta) | `ctal-ta/` | 45 câu, 120 phút, đỗ 51/78 điểm | Khung |

- Thông tin đề kiểm trên istqb.org ngày 2026-12-24; chi tiết và nguồn trong `00-thong-tin-ky-thi.md` của từng nhánh.
- Các nhánh nâng cao dùng cùng bố cục với `foundation/` (thông tin đề, kế hoạch, tiến độ, sổ tay lỗi sai, lộ trình, lý thuyết, bài học, luyện tập, đề thi thử, ôn tập nhanh, kinh nghiệm).

## Cấu trúc nhánh `foundation`

| Nhánh / thư mục | Nội dung |
|---|---|
| `main` | Tổng quan, agent hướng dẫn, quy ước |
| `foundation` | Ôn CTFL: `foundation/` |
| `foundation/00-thong-tin-ky-thi.md` | Cấu trúc đề chính thức (số câu theo chương, K-level), nguồn |
| `foundation/ke-hoach-on-thi.md` | Lịch 12 ngày (và bản rút gọn 7 ngày) |
| `foundation/tien-do.md` | Tiến độ từng buổi, điểm thi thử theo chương |
| `foundation/so-tay-loi-sai.md` | Câu làm sai và lý do |
| `foundation/ly-thuyet/` | Lý thuyết đủ 64 learning objective, theo chương: lý thuyết, ví dụ, đề hay cho, thực tế, lưu ý khi thi |
| `foundation/lo-trinh/` | Checklist 64 learning objective: ngày học, đã học, mức tự tin |
| `foundation/de-thi-thu/` | 10 đề tự soạn 40 câu đã kiểm định (đề và đáp án + giải thích tách riêng), cách dùng cùng 4 đề mẫu chính thức A–D |
| `foundation/kinh-nghiem/` | Mẹo làm bài, lỗi hay nhầm, thực tế so với đáp án thi, chuẩn bị trước ngày thi |
| `foundation/on-tap-nhanh/` | Tóm tắt 1 trang, thẻ ghi nhớ thuật ngữ, công thức |
| `foundation/bai-hoc/` | Ghi chú từng buổi, theo learning objective |
| `foundation/luyen-tap/` | Câu luyện và đáp án từng buổi |

## Nguyên tắc

- Kiến thức lấy từ syllabus, bảng thuật ngữ và đề mẫu **chính thức** của ISTQB; mỗi ý ghi learning objective (vd `FL-4.2.2`, `AI-3.3.1`).
- Không lưu file PDF hay nguyên văn syllabus, đề mẫu (bản quyền ISTQB), chỉ ghi chú bằng lời của mình và link nguồn.
- Kinh nghiệm thực tế ghi riêng, không lẫn với đáp án thi.

## Nguồn chính thức

- CTFL v4.0: https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/
- CT-AI v2.0: https://istqb.org/certifications/certified-tester-ai-testing-ct-ai/
- CTAL-TAE v2.0: https://istqb.org/certifications/certified-tester-advanced-level-test-automation-engineering-ctal-tae-v2-0/
- CTAL-TA v4.0: https://istqb.org/certifications/certified-tester-advanced-level-test-analyst/
- Exam Structures & Rules Tables v1.21: https://istqb.org/?sdm_process_download=1&download_id=3832
- Bảng thuật ngữ: https://glossary.istqb.org/
- Bản lưu riêng tư syllabus và 4 đề mẫu (chỉ chủ repo mở được): https://github.com/MyHanhYuuki/istqb-tai-lieu-goc
