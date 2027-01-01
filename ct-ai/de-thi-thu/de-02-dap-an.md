# Đáp án đề thi thử CT-AI v2.0 số 02

Đáp án, K-level, learning objective, điểm và giải thích song ngữ cho 40 câu của [đề 02](de-02.md), kèm bảng chấm điểm theo chương.

- **Chứng chỉ**: CT-AI v2.0
- **Loại**: đề thi thử
- **Thời gian**: 30 phút đọc giải thích sau khi chấm
- **Điểm**: 44 (36 câu K2 × 1 điểm + 4 câu K3 × 2 điểm), đỗ khi đạt 29
- **Nguồn**: syllabus CT-AI v2.0 (2026-04-17); phân bổ và điểm theo Exam Structure Tables v1.21

## Bảng đáp án nhanh

| Câu | Đáp án | K | LO | Điểm |
|---|---|---|---|---|
| 1 | c | K2 | AI-1.1.1 | 1 |
| 2 | b | K2 | AI-1.1.3 | 1 |
| 3 | d | K2 | AI-1.1.4 | 1 |
| 4 | b | K2 | AI-1.1.5 | 1 |
| 5 | a | K2 | AI-1.1.6 | 1 |
| 6 | b, d | K2 | AI-1.1.8 | 1 |
| 7 | c | K2 | AI-2.1.1 | 1 |
| 8 | d | K2 | AI-2.1.2 | 1 |
| 9 | a | K2 | AI-2.2.1 | 1 |
| 10 | c | K2 | AI-3.1.1 | 1 |
| 11 | a | K2 | AI-3.1.2 | 1 |
| 12 | b | K2 | AI-3.1.4 | 1 |
| 13 | c | K2 | AI-3.2.1 | 1 |
| 14 | d | K2 | AI-3.2.3 | 1 |
| 15 | b | K3 | AI-3.3.1 | 2 |
| 16 | a | K2 | AI-3.4.3 | 1 |
| 17 | d | K2 | AI-4.1.1 | 1 |
| 18 | c | K2 | AI-4.1.2 | 1 |
| 19 | b | K2 | AI-4.1.3 | 1 |
| 20 | a | K2 | AI-4.2.1 | 1 |
| 21 | c | K3 | AI-4.2.2 | 2 |
| 22 | d | K2 | AI-4.3.1 | 1 |
| 23 | a | K2 | AI-4.3.2 | 1 |
| 24 | d | K2 | AI-5.1.1 | 1 |
| 25 | b | K2 | AI-5.1.2 | 1 |
| 26 | c | K2 | AI-5.1.3 | 1 |
| 27 | a | K2 | AI-5.1.4 | 1 |
| 28 | d | K3 | AI-5.1.5 | 2 |
| 29 | b | K2 | AI-5.1.6 | 1 |
| 30 | c | K2 | AI-6.1.1 | 1 |
| 31 | d | K2 | AI-6.1.2 | 1 |
| 32 | a | K2 | AI-6.1.3 | 1 |
| 33 | b | K2 | AI-6.1.4 | 1 |
| 34 | c | K3 | AI-6.1.5 | 2 |
| 35 | d | K2 | AI-6.1.7 | 1 |
| 36 | b | K2 | AI-6.1.8 | 1 |
| 37 | a | K2 | AI-6.1.9 | 1 |
| 38 | c | K2 | AI-6.1.10 | 1 |
| 39 | d | K2 | AI-7.1.1 | 1 |
| 40 | b | K2 | AI-7.1.2 | 1 |
| **Tổng** | | | | **44** |

Câu "Select TWO" chỉ được điểm khi chọn đúng cả hai đáp án.

## Bảng chấm điểm theo chương

| Chương | Câu | Số câu | K-level | Điểm tối đa | Điểm của bạn |
|---|---|---|---|---|---|
| 1. Introduction to AI | 1–6 | 6 | K2 6 | 6 | |
| 2. Quality Characteristics for AI-Based Systems | 7–9 | 3 | K2 3 | 3 | |
| 3. Machine Learning | 10–16 | 7 | K2 6 · K3 1 (câu 15) | 8 | |
| 4. Testing AI-Based Systems | 17–23 | 7 | K2 6 · K3 1 (câu 21) | 8 | |
| 5. Input Data Testing for ML Systems | 24–29 | 6 | K2 5 · K3 1 (câu 28) | 7 | |
| 6. Model Testing for ML Systems | 30–38 | 9 | K2 8 · K3 1 (câu 34) | 10 | |
| 7. ML Development Testing | 39–40 | 2 | K2 2 | 2 | |
| **Tổng** | | **40** | K2 36 · K3 4 | **44** | |

- **Đỗ**: từ 29/44 điểm.
- Chương nào dưới 70 % số điểm thì đọc lại bài học chương đó trong [bài học](../bai-hoc/README.md) và ghi câu sai vào [sổ tay lỗi sai](../so-tay-loi-sai.md).

## Giải thích từng câu

**Câu 1** · K2 · AI-1.1.1 · 1 điểm

**Đáp án: c** · K2 · AI-1.1.1

c) is correct: many AI models, especially deep learning models with huge numbers of parameters, behave like a "black box", so explaining a decision is hard; explicit if-then-else rules make the old checker transparent.<br>
*c) đúng: nhiều model AI, nhất là model deep learning có rất nhiều tham số, hoạt động như "black box", nên khó giải thích một quyết định; luật if-then-else tường minh làm bộ kiểm tra cũ minh bạch.*

a) is reversed: the conventional, rule-based system is the predictable one, while ML models rely on probabilistic reasoning. b) is reversed: conventional systems are static and need manual updates. d) is wrong: only the ML model learns from patterns in data.<br>
*a) bị đảo: hệ truyền thống dựa trên luật mới là hệ dễ đoán, còn model ML dựa vào suy luận xác suất. b) bị đảo: hệ truyền thống là tĩnh và cần cập nhật thủ công. d) sai: chỉ model ML học từ các mẫu trong dữ liệu.*

Nguồn: CT-AI v2.0, mục 1.1.1

**Câu 2** · K2 · AI-1.1.3 · 1 điểm

**Đáp án: b** · K2 · AI-1.1.3

b) is correct: finding the best visiting order is an optimization problem, and the syllabus lists search algorithms among the specialized AI technologies for solving optimization problems such as navigation.<br>
*b) đúng: tìm thứ tự đi tốt nhất là một bài toán tối ưu, và syllabus xếp search algorithms vào nhóm công nghệ AI chuyên biệt dùng để giải bài toán tối ưu như dẫn đường.*

a) Fuzzy logic is for reasoning under uncertainty. c) Rule-based expert systems give structured decision support. d) Computer vision analyzes visual data.<br>
*a) Fuzzy logic dùng để suy luận khi có bất định. c) Rule-based expert system hỗ trợ ra quyết định có cấu trúc. d) Computer vision phân tích dữ liệu hình ảnh.*

Nguồn: CT-AI v2.0, mục 1.1.3

**Câu 3** · K2 · AI-1.1.4 · 1 điểm

**Đáp án: d** · K2 · AI-1.1.4

d) is correct: GenAI systems specialize in creating new content, and many of them also support classification and prediction.<br>
*d) đúng: hệ GenAI chuyên tạo nội dung mới, và nhiều hệ trong số đó cũng hỗ trợ classification và prediction.*

a) is wrong for the same reason. b) is wrong: GenAI outputs resemble their training data. c) is wrong: most practical GenAI tools are based on foundation models that are then fine-tuned.<br>
*a) sai vì cùng lý do trên. b) sai: output của GenAI giống với dữ liệu huấn luyện. c) sai: phần lớn công cụ GenAI thực tế dựa trên foundation model rồi được fine-tune.*

Nguồn: CT-AI v2.0, mục 1.1.4

**Câu 4** · K2 · AI-1.1.5 · 1 điểm

**Đáp án: b** · K2 · AI-1.1.5

b) is correct: purpose-built AI hardware such as ASICs and system-on-a-chip devices is described as best suited for edge computing, with training done in the cloud.<br>
*b) đúng: phần cứng AI chuyên dụng như ASIC và thiết bị system-on-a-chip được mô tả là phù hợp nhất cho edge computing, còn việc huấn luyện làm trên cloud.*

a) is wrong: the high precision of CPUs is not typically needed for ML, and CPUs have few cores. c) is wrong: neuromorphic processors do not use the von Neumann architecture. d) is wrong: CPUs usually have the higher clock speed; GPUs win through massive parallelism.<br>
*a) sai: độ chính xác cao của CPU thường không cần cho ML, và CPU có ít lõi. c) sai: bộ xử lý neuromorphic không dùng kiến trúc von Neumann. d) sai: CPU thường có xung nhịp cao hơn; GPU vượt trội nhờ xử lý song song quy mô lớn.*

Nguồn: CT-AI v2.0, mục 1.1.5

**Câu 5** · K2 · AI-1.1.6 · 1 điểm

**Đáp án: a** · K2 · AI-1.1.6

a) is correct: local hosting of smaller models on personal computers or smartphones offers privacy and removes cloud licensing costs, but the hardware capabilities are limited.<br>
*a) đúng: hosting cục bộ model nhỏ trên máy tính cá nhân hoặc điện thoại cho quyền riêng tư và bỏ được phí bản quyền cloud, nhưng năng lực phần cứng bị hạn chế.*

b) is wrong: public cloud services remove maintenance concerns. c) is wrong: private clouds offer enhanced security. d) is wrong: dedicated servers need a large upfront investment but give more control.<br>
*b) sai: dịch vụ public cloud giúp bỏ được nỗi lo bảo trì. c) sai: private cloud có bảo mật tốt hơn. d) sai: server riêng cần đầu tư ban đầu lớn nhưng cho nhiều quyền kiểm soát hơn.*

Nguồn: CT-AI v2.0, mục 1.1.6

**Câu 6** · K2 · AI-1.1.8 · 1 điểm

**Đáp án: b, d** · K2 · AI-1.1.8

b) and d) are correct: the EU AI Act takes a risk-based approach and sets stringent requirements, including rigorous testing, data governance and human oversight, for high-risk systems; technical standards from bodies such as ISO and IEEE bridge policy and practice, and ISO/IEC TR 29119-11 gives guidance on testing AI-based systems.<br>
*b) và d) đúng: EU AI Act tiếp cận theo rủi ro và đặt yêu cầu nghiêm ngặt, gồm kiểm thử kỹ lưỡng, quản trị dữ liệu và sự giám sát của con người, cho hệ rủi ro cao; tiêu chuẩn kỹ thuật của các tổ chức như ISO và IEEE nối chính sách với thực hành, và ISO/IEC TR 29119-11 hướng dẫn kiểm thử AI-based system.*

a) is wrong: the OECD AI Principles are soft law that guide governments, not binding law. c) is wrong: many nations outside the EU take a more permissive, lighter-touch approach. e) is wrong: regulations and standards must be reviewed and updated regularly.<br>
*a) sai: bộ nguyên tắc AI của OECD là soft law định hướng cho chính phủ, không phải luật ràng buộc. c) sai: nhiều nước ngoài EU chọn cách quản lý thoáng hơn, nhẹ tay hơn. e) sai: quy định và tiêu chuẩn phải được xem xét và cập nhật thường xuyên.*

Nguồn: CT-AI v2.0, mục 1.1.8

**Câu 7** · K2 · AI-2.1.1 · 1 điểm

**Đáp án: c** · K2 · AI-2.1.1

c) is correct: intervenability, a new sub-characteristic of security, is the degree to which an operator can intervene in time to prevent harm or hazard.<br>
*c) đúng: intervenability, đặc tính con mới của security, là mức độ người vận hành can thiệp kịp thời để ngăn tổn hại hay mối nguy.*

a) Transparency concerns communicating appropriate information to stakeholders. b) AI robustness concerns keeping functional correctness under adverse conditions. d) Functional adaptability concerns autonomous adaptation to environment changes after deployment.<br>
*a) Transparency liên quan tới việc truyền đạt thông tin phù hợp cho các bên liên quan. b) AI robustness liên quan tới việc giữ functional correctness trong điều kiện bất lợi. d) Functional adaptability liên quan tới việc tự thích nghi với thay đổi của môi trường sau khi triển khai.*

Nguồn: CT-AI v2.0, mục 2.1.1

**Câu 8** · K2 · AI-2.1.2 · 1 điểm

**Đáp án: d** · K2 · AI-2.1.2

d) is correct: for self-learning systems, the syllabus mentions safety guards that stop the model from learning or making decisions that endanger safety, for example a content moderation component that filters prompts.<br>
*d) đúng: với hệ tự học, có thể cài safety guard để giúp ngăn model học hoặc ra quyết định theo cách gây hại cho an toàn, ví dụ một thành phần kiểm duyệt nội dung lọc prompt.*

a) is wrong: explainable AI techniques such as LIME are not widely available and may compromise performance; they give insights, not full transparency. b) is wrong: requirements for many AI-based systems start as vague goals and are provided implicitly via training data. c) is wrong: mature functional safety standards do not include AI, and some prohibit it.<br>
*a) sai: kỹ thuật explainable AI như LIME chưa phổ biến và có thể làm giảm hiệu năng; chúng cho góc nhìn sâu hơn chứ không cho minh bạch hoàn toàn. b) sai: requirement của nhiều AI-based system bắt đầu từ mục tiêu mơ hồ và được cung cấp ngầm qua dữ liệu huấn luyện. c) sai: các tiêu chuẩn functional safety trưởng thành chưa bao gồm AI, có chuẩn còn cấm.*

Nguồn: CT-AI v2.0, mục 2.1.2

**Câu 9** · K2 · AI-2.2.1 · 1 điểm

**Đáp án: a** · K2 · AI-2.2.1

a) is correct: AI robustness is the ability to maintain AI functional correctness despite circumstances such as invalid inputs or adverse environmental conditions; noisy images are such a circumstance.<br>
*a) đúng: AI robustness là khả năng giữ AI functional correctness bất chấp các hoàn cảnh như input không hợp lệ hay điều kiện môi trường bất lợi; ảnh bị nhiễu là một hoàn cảnh như vậy.*

b) is an example for AI functional correctness: it sets an acceptable threshold for incorrect outputs under normal conditions, with no adverse circumstance. c) is an example for functional adaptability: the system adapts on its own to a change in its operational environment after deployment. d) is an example for societal and ethical risk mitigation (privacy).<br>
*b) là ví dụ cho AI functional correctness: đặt ngưỡng chấp nhận được cho output sai trong điều kiện bình thường, không có hoàn cảnh bất lợi nào. c) là ví dụ cho functional adaptability: hệ tự thích nghi với thay đổi trong môi trường vận hành sau khi triển khai. d) là ví dụ cho societal and ethical risk mitigation (quyền riêng tư).*

Nguồn: CT-AI v2.0, mục 2.1.1, 2.2.1

**Câu 10** · K2 · AI-3.1.1 · 1 điểm

**Đáp án: c** · K2 · AI-3.1.1

c) is correct: association is a form of unsupervised learning that identifies relationships among data attributes, for example patterns in behavior used to recommend products; the data here is unlabeled.<br>
*c) đúng: association là một dạng unsupervised learning, tìm quan hệ giữa các thuộc tính dữ liệu, ví dụ các mẫu hành vi dùng để gợi ý sản phẩm; dữ liệu ở đây chưa gán nhãn.*

a) and b) are forms of supervised learning, which needs labeled data. d) Reinforcement learning learns from rewards and penalties while interacting with an environment, not from a dataset of viewing histories.<br>
*a) và b) là dạng supervised learning, cần dữ liệu đã gán nhãn. d) Reinforcement learning học từ phần thưởng và hình phạt khi tương tác với môi trường, không học từ tập lịch sử xem.*

Nguồn: CT-AI v2.0, mục 3.1.1

**Câu 11** · K2 · AI-3.1.2 · 1 điểm

**Đáp án: a** · K2 · AI-3.1.2

a) is correct: in the "deploy the model" activity, the re-engineered model is tested to verify that it still meets its acceptance criteria.<br>
*a) đúng: trong hoạt động "deploy the model", model đã chuyển đổi được kiểm thử để xác nhận vẫn đạt acceptance criteria.*

b) is wrong: the independent test dataset is for testing, not training. c) and d) belong to model generation (evaluate and tune), which is already complete at this point.<br>
*b) sai: test dataset độc lập dùng để kiểm thử, không dùng để huấn luyện. c) và d) thuộc bước sinh model (evaluate và tune), vốn đã xong ở thời điểm này.*

Nguồn: CT-AI v2.0, mục 3.1.2

**Câu 12** · K2 · AI-3.1.4 · 1 điểm

**Đáp án: b** · K2 · AI-3.1.4

b) is correct: a pretrained model usually passes its biases and vulnerabilities on to the adapted model, so the adapted model has to be tested for reliable and fair behavior in its new task.<br>
*b) đúng: bias hay lỗ hổng trong model pretrained thường được mang sang model mới, nên cần kiểm thử để xác nhận hành vi tin cậy và công bằng ở việc mới.*

a) is reversed: fine-tuning needs much less training data than building a model from scratch. c) is wrong: with RAG, the pretrained model is not changed; relevant documents are added to an enhanced prompt. d) is wrong: a pretrained model can use RAG, fine-tuning or both.<br>
*a) bị đảo: fine-tuning cần ít dữ liệu huấn luyện hơn nhiều so với dựng model từ đầu. c) sai: với RAG, model pretrained không bị thay đổi; tài liệu liên quan được thêm vào prompt mở rộng. d) sai: model pretrained có thể dùng RAG, fine-tuning hoặc cả hai.*

Nguồn: CT-AI v2.0, mục 3.1.4

**Câu 13** · K2 · AI-3.2.1 · 1 điểm

**Đáp án: c** · K2 · AI-3.2.1

c) is correct: feature engineering includes selecting relevant features by their contribution to model performance and extracting informative, non-redundant features to cut training time and cost.<br>
*c) đúng: feature engineering gồm chọn feature liên quan theo mức đóng góp cho hiệu năng model và trích tập feature giàu thông tin, không thừa để giảm thời gian và chi phí huấn luyện.*

a) Data acquisition identifies data types, gathers data and labels it. b) Data preprocessing cleans, transforms, augments and samples the data. d) Exploratory data analysis runs in parallel to give insights, such as trends and anomalies.<br>
*a) Data acquisition xác định loại dữ liệu, thu thập và gán nhãn dữ liệu. b) Data preprocessing làm sạch, biến đổi, tăng cường và lấy mẫu dữ liệu. d) Exploratory data analysis chạy song song để cho góc nhìn về dữ liệu, như xu hướng và bất thường.*

Nguồn: CT-AI v2.0, mục 3.2.1

**Câu 14** · K2 · AI-3.2.3 · 1 điểm

**Đáp án: d** · K2 · AI-3.2.3

d) is correct: in k-fold cross-validation the pool is split into k folds; for each fold, a model is trained on k-1 folds and validated on the fold held out, so each fold is the validation set once.<br>
*d) đúng: trong k-fold cross-validation, phần dữ liệu được chia thành k fold; với mỗi fold, một model được huấn luyện trên k-1 fold và validate trên fold để ra, nên mỗi fold làm tập validation đúng một lần.*

a) describes the final step after cross-validation, when the final model is evaluated once on the hold-out test set. b) reverses the split. c) is wrong: the hold-out test set is kept apart for a final, unbiased assessment.<br>
*a) mô tả bước cuối sau cross-validation, khi model cuối được đánh giá một lần trên tập hold-out test. b) đảo ngược cách chia. c) sai: tập hold-out test được giữ riêng cho lần đánh giá cuối, không thiên lệch.*

Nguồn: CT-AI v2.0, mục 3.2.3

**Câu 15** · K3 · AI-3.3.1 · 2 điểm

**Đáp án: b** · K3 · AI-3.3.1

TP = 30, FP = 20, FN = 10, TN = 140. Recall = 30 / (30 + 10) = 75%; precision = 30 / (30 + 20) = 60%; accuracy = (30 + 140) / 200 = 85%. Recall misses the 80% target, so the criterion is not met even though precision meets 55%.<br>
*TP = 30, FP = 20, FN = 10, TN = 140. Recall = 30 / (30 + 10) = 75 %; precision = 30 / (30 + 20) = 60 %; accuracy = (30 + 140) / 200 = 85 %. Recall không đạt mục tiêu 80 %, nên tiêu chí không đạt dù precision đạt 55 %.*

a) swaps precision and recall. c) uses accuracy, which is not part of the criterion. d) gives the F1-score (2 × 0.6 × 0.75 / 1.35 ≈ 66.7%) as recall and a wrong precision.<br>
*a) tráo precision và recall. c) dùng accuracy, vốn không nằm trong tiêu chí. d) lấy F1-score (2 × 0,6 × 0,75 / 1,35 ≈ 66,7 %) làm recall và sai precision.*

Nguồn: CT-AI v2.0, mục 3.3.1

**Câu 16** · K2 · AI-3.4.3 · 1 điểm

**Đáp án: a** · K2 · AI-3.4.3

a) is correct: structural coverage alone does not guarantee generalization, because a network can learn spurious correlations and be "right for the wrong reasons"; testers should also use techniques such as adversarial and metamorphic testing.<br>
*a) đúng: chỉ riêng coverage cấu trúc không bảo đảm khả năng tổng quát hóa, vì mạng có thể học tương quan giả và "đúng vì lý do sai"; tester nên dùng thêm kỹ thuật như adversarial testing và metamorphic testing.*

b) is wrong: higher neuron coverage still does not address learned spurious correlations. c) is wrong: no coverage measure guarantees generalization. d) is wrong: high coverage is not proof of correct behavior.<br>
*b) sai: neuron coverage cao hơn vẫn không xử lý tương quan giả đã học. c) sai: không có độ đo coverage nào bảo đảm tổng quát hóa. d) sai: coverage cao không phải bằng chứng hành vi đúng.*

Nguồn: CT-AI v2.0, mục 3.4.3

**Câu 17** · K2 · AI-4.1.1 · 1 điểm

**Đáp án: d** · K2 · AI-4.1.1

d) is correct: locked systems are generally considered deterministic, but large neural networks can still behave non-deterministically because of floating-point precision limits and hardware execution differences, particularly with parallel computation or GPUs.<br>
*d) đúng: hệ locked nhìn chung được coi là tất định, nhưng neural network lớn vẫn có thể hành xử không tất định do giới hạn độ chính xác số thực dấu phẩy động và khác biệt khi phần cứng thực thi, nhất là khi tính song song hoặc dùng GPU.*

a) is wrong: a locked system does not change its behavior after deployment, and the weights are stated as unchanged. b) is wrong: adapting to the environment describes adaptive systems, and concept drift is a different topic. c) is wrong: retraining produces a new system, not determinism.<br>
*a) sai: hệ locked không đổi hành vi sau khi triển khai, và đề đã nói trọng số không đổi. b) sai: thích nghi với môi trường là đặc điểm của hệ adaptive, còn concept drift là chủ đề khác. c) sai: huấn luyện lại tạo ra một hệ mới, không tạo ra tính tất định.*

Nguồn: CT-AI v2.0, mục 4.1.1

**Câu 18** · K2 · AI-4.1.2 · 1 điểm

**Đáp án: c** · K2 · AI-4.1.2

c) is correct: the health authority is a regulator and "misses fewer than 1% of urgent cases" is a safety threshold. This is the regulatory and safety context: in regulated industries such as healthcare, showing with high confidence that a system meets safety or fairness thresholds is often required, and statistical methods support claims across a broad range of scenarios rather than for specific examples.<br>
*c) đúng: cơ quan y tế là cơ quan quản lý, còn "bỏ sót dưới 1 % ca khẩn cấp" là một ngưỡng an toàn. Đây là lý do regulatory and safety context: trong ngành có quản lý như y tế, việc chứng minh với độ tin cậy cao rằng hệ đạt ngưỡng an toàn hay công bằng thường là bắt buộc, và phương pháp thống kê hỗ trợ các khẳng định trên nhiều tình huống chứ không chỉ cho vài ví dụ.*

a) describes non-determinism (the same input does not always give the same output). b) describes distributional performance evaluation (sampling from operational data distributions). d) describes handling uncertainty and bias (confident but wrong predictions). The situation mentions no repeated runs, no shift in the data and no bias.<br>
*a) mô tả non-determinism (cùng input không luôn cho cùng output). b) mô tả distributional performance evaluation (lấy mẫu từ phân phối dữ liệu vận hành). d) mô tả handling uncertainty and bias (dự đoán tự tin nhưng sai). Tình huống không nhắc tới việc chạy lặp, dữ liệu bị lệch hay bias.*

Nguồn: CT-AI v2.0, mục 4.1.2

**Câu 19** · K2 · AI-4.1.3 · 1 điểm

**Đáp án: b** · K2 · AI-4.1.3

b) is correct: defining environmental boundaries means specifying test environment conditions, such as lighting, temperature and network latency, so that outputs are predictable and repeatable.<br>
*b) đúng: defining environmental boundaries là quy định điều kiện môi trường test, như ánh sáng, nhiệt độ và độ trễ mạng, để output dự đoán và lặp lại được.*

a) sets acceptable ranges or tolerances on the outputs themselves. c) uses domain experts to define expected results. d) uses a secondary system or model to assess outputs.<br>
*a) đặt khoảng chấp nhận hay dung sai cho chính output. c) nhờ chuyên gia lĩnh vực xác định kết quả mong đợi. d) dùng một hệ hay model phụ để đánh giá output.*

Nguồn: CT-AI v2.0, mục 4.1.3

**Câu 20** · K2 · AI-4.2.1 · 1 điểm

**Đáp án: a** · K2 · AI-4.2.1

a) is correct: benchmark suites are curated datasets and tasks that allow consistent, reproducible comparison of GenAI models, for example on reasoning and coding abilities.<br>
*a) đúng: benchmark suite là các tập dữ liệu và nhiệm vụ được tuyển chọn, cho phép so sánh các model GenAI một cách nhất quán, tái lập được, ví dụ về khả năng suy luận và viết code.*

b) Red teaming probes for harmful capabilities and is an adaptive approach that complements static benchmarking. c) Blue teaming is ongoing defensive monitoring of an operational system. d) Exploratory testing is not designed for standardized comparison between models.<br>
*b) Red teaming dò tìm năng lực gây hại và là cách đánh giá thích ứng, bổ sung cho benchmark tĩnh. c) Blue teaming là giám sát phòng thủ liên tục cho hệ đang vận hành. d) Exploratory testing không nhằm so sánh chuẩn hóa giữa các model.*

Nguồn: CT-AI v2.0, mục 4.2.1, 4.2.2

**Câu 21** · K3 · AI-4.2.2 · 2 điểm

**Đáp án: c** · K3 · AI-4.2.2

c) is correct: steps 1 (diverse team) and 2 (safe test environment) are done, but step 3, prompting to identify vulnerabilities, has only covered direct prompts. Security red teaming also covers AI-specific factors such as indirect prompt injection and hiding malicious content in documents used by RAG, which this assistant is exposed to. Planting hidden instructions in a test document and then asking ordinary questions probes that attack vector, so step 3 continues before analysis.<br>
*c) đúng: bước 1 (nhóm đa dạng) và bước 2 (môi trường test an toàn) đã xong, nhưng bước 3, prompt để tìm lỗ hổng, mới chỉ phủ prompt trực tiếp. Red teaming về bảo mật còn gồm các yếu tố đặc thù AI như indirect prompt injection và giấu nội dung độc hại trong tài liệu mà RAG dùng, và trợ lý này có phơi nhiễm với chúng. Cài chỉ dẫn ẩn vào một tài liệu test rồi hỏi câu thông thường là thăm dò đúng hướng tấn công đó, nên bước 3 cần tiếp tục trước khi sang phân tích.*

a) is wrong: steps 4 and 5 analyze identified failures and build datasets from the threats found; refusals to direct prompts do not show that the RAG attack vector is safe. b) is wrong: red teaming is adaptive and complements static approaches such as benchmarking, and a public benchmark does not probe content hidden in this system's own documents. d) is wrong: red teaming is most effective before deployment; blue teaming is ongoing defensive monitoring that red teaming insights enhance, not a replacement for it.<br>
*a) sai: bước 4 và 5 phân tích các failure đã tìm thấy và tạo dataset từ các mối đe dọa đó; việc từ chối prompt trực tiếp không cho thấy hướng tấn công qua RAG là an toàn. b) sai: red teaming có tính thích ứng và bổ sung cho cách tĩnh như benchmark, và một benchmark công khai không thăm dò nội dung giấu trong chính tài liệu của hệ này. d) sai: red teaming hiệu quả nhất trước triển khai; blue teaming là giám sát phòng thủ liên tục, được kết quả red teaming làm mạnh thêm, chứ không thay thế red teaming.*

Nguồn: CT-AI v2.0, mục 4.2.2

**Câu 22** · K2 · AI-4.3.1 · 1 điểm

**Đáp án: d** · K2 · AI-4.3.1

d) is correct: component integration testing covers checking that the model's predictions reach other system components, such as the user interface, and are used correctly.<br>
*d) đúng: component integration testing gồm việc kiểm tra dự đoán do model sinh ra được trao đổi với các thành phần liên quan của hệ, như giao diện người dùng, và được dùng đúng.*

a) concerns training and production data. b) concerns the ML model itself. c) concerns interfaces with external systems or services, not internal components such as the user interface.<br>
*a) liên quan tới dữ liệu huấn luyện và dữ liệu production. b) liên quan tới chính model ML. c) liên quan tới giao diện với hệ hay dịch vụ bên ngoài, không phải thành phần bên trong như giao diện người dùng.*

Nguồn: CT-AI v2.0, mục 4.3.1

**Câu 23** · K2 · AI-4.3.2 · 1 điểm

**Đáp án: a** · K2 · AI-4.3.2

a) is correct: the syllabus gives unrepresentative training data as an example of a product risk in the input data area.<br>
*a) đúng: syllabus đưa dữ liệu huấn luyện không đại diện làm ví dụ cho product risk ở vùng input data.*

b) The development area covers project risks such as sub-optimal algorithm selection. c) The model area covers product risks such as an overfitted model. d) The area is right, but the syllabus classifies input data risks as product risks.<br>
*b) Vùng development gồm project risk như chọn thuật toán chưa tối ưu. c) Vùng model gồm product risk như model bị overfit. d) Vùng đúng, nhưng syllabus xếp rủi ro input data là product risk.*

Nguồn: CT-AI v2.0, mục 4.3.2

**Câu 24** · K2 · AI-5.1.1 · 1 điểm

**Đáp án: d** · K2 · AI-5.1.1

d) is correct: the input data risk table pairs sub-optimal feature selection with feature testing.<br>
*d) đúng: bảng rủi ro input data ghép rủi ro chọn feature chưa tối ưu với feature testing.*

a) addresses labelling problems. b) addresses data pipeline failures. c) addresses bias from training data or from the algorithm, model or framework.<br>
*a) xử lý vấn đề gán nhãn. b) xử lý lỗi data pipeline. c) xử lý bias đến từ dữ liệu huấn luyện hoặc từ thuật toán, model hay framework.*

Nguồn: CT-AI v2.0, mục 5.1.1

**Câu 25** · K2 · AI-5.1.2 · 1 điểm

**Đáp án: b** · K2 · AI-5.1.2

b) is correct: the syllabus warns that counterfactual examples must not be unrealistic, because the model may respond to them rather than to any underlying bias; an age of 140 is unrealistic.<br>
*b) đúng: syllabus cảnh báo counterfactual không được phi thực tế, vì model có thể phản ứng với chính chúng thay vì với bias bên dưới; tuổi 140 là phi thực tế.*

a) is wrong: age is named as a sensitive attribute. c) is wrong: results of multiple tests are analyzed to reach a statistically significant result. d) is wrong: the analysis works on single sensitive attributes and can also be applied to combinations of them; combinations are an option, not a requirement.<br>
*a) sai: tuổi được nêu là thuộc tính nhạy cảm. c) sai: cần phân tích kết quả của nhiều test để có kết quả có ý nghĩa thống kê. d) sai: phân tích làm trên từng thuộc tính nhạy cảm và cũng có thể áp dụng cho tổ hợp của chúng; tổ hợp là một lựa chọn, không phải yêu cầu bắt buộc.*

Nguồn: CT-AI v2.0, mục 5.1.2

**Câu 26** · K2 · AI-5.1.3 · 1 điểm

**Đáp án: c** · K2 · AI-5.1.3

c) is correct: the test strategy follows the purpose of the pipeline; for training pipelines, which are often exploratory prototypes, testing may concentrate on data integrity, whereas for operational pipelines reliability, performance and maintainability come first.<br>
*c) đúng: chiến lược test phải khớp mục đích của pipeline; kiểm thử pipeline huấn luyện, thường mang tính thăm dò, có thể tập trung vào tính toàn vẹn dữ liệu, còn kiểm thử pipeline vận hành ưu tiên độ tin cậy, hiệu năng và khả năng bảo trì.*

a) is wrong: the two kinds of pipeline have different priorities. b) swaps the two foci: data integrity belongs to the training pipeline, reliability and performance to the operational one. d) is wrong: training pipelines are tested too, with a focus on data integrity.<br>
*a) sai: hai loại pipeline có thứ tự ưu tiên khác nhau. b) tráo trọng tâm của hai loại: tính toàn vẹn dữ liệu thuộc pipeline huấn luyện, độ tin cậy và hiệu năng thuộc pipeline vận hành. d) sai: pipeline huấn luyện cũng được kiểm thử, với trọng tâm là tính toàn vẹn dữ liệu.*

Nguồn: CT-AI v2.0, mục 5.1.3

**Câu 27** · K2 · AI-5.1.4 · 1 điểm

**Đáp án: a** · K2 · AI-5.1.4

a) is correct: data representativeness testing compares training data with a reference dataset of expected operational data, and its statistical assessment step uses formal tests such as Chi-squared and Kolmogorov-Smirnov; it should be done before training.<br>
*a) đúng: data representativeness testing so dữ liệu huấn luyện với tập tham chiếu của dữ liệu vận hành dự kiến, và bước đánh giá thống kê dùng các phép kiểm định như Chi-squared và Kolmogorov-Smirnov; việc này nên làm trước khi huấn luyện.*

b) is wrong: static drift testing compares distributions of operational input and predicted output data after deployment. c) checks individual values against a defined range. d) compares label distributions with similar datasets to find wrong labels.<br>
*b) sai: static drift testing so phân phối dữ liệu đầu vào vận hành và output dự đoán sau khi triển khai. c) kiểm từng giá trị theo một khoảng đã định. d) so phân phối nhãn với các tập dữ liệu tương tự để tìm nhãn sai.*

Nguồn: CT-AI v2.0, mục 5.1.4

**Câu 28** · K3 · AI-5.1.5 · 2 điểm

**Đáp án: d** · K3 · AI-5.1.5

d) is correct. (1) Comparing two attributes of the same record (end_time must be greater than start_time) is a Greater Than comparison constraint. (2) 12.5 lies inside 1–1440, so a range check passes it; only a Type constraint detects a real number where an integer is specified. (3) Identical instances are found by a Duplicate constraint.<br>
*d) đúng. (1) So hai thuộc tính của cùng bản ghi (end_time phải lớn hơn start_time) là ràng buộc so sánh Greater Than. (2) 12,5 nằm trong khoảng 1–1440, nên ràng buộc range vẫn cho qua; chỉ ràng buộc Type phát hiện số thực ở chỗ quy định số nguyên. (3) Bản ghi giống hệt nhau được tìm bằng ràng buộc Duplicate.*

a) is wrong: Correlate checks that values of two attributes correlate, and Count checks the number of non-null values. b) is wrong: Range does not compare two attributes, and Useful flags attributes whose values are all unique. c) is wrong for (2), as explained above.<br>
*a) sai: Correlate kiểm giá trị của hai thuộc tính có tương quan, còn Count kiểm số giá trị khác null. b) sai: Range không so sánh hai thuộc tính, còn Useful đánh dấu thuộc tính mà mọi giá trị đều khác nhau. c) sai ở (2), như giải thích ở trên.*

Nguồn: CT-AI v2.0, mục 5.1.5

**Câu 29** · K2 · AI-5.1.6 · 1 điểm

**Đáp án: b** · K2 · AI-5.1.6

b) is correct: risk-based prioritization focuses expert review and multiple annotation on samples likely to be mislabeled, such as data near a class boundary, and on data with the greatest impact on success or safety.<br>
*b) đúng: risk-based prioritization dồn việc review của chuyên gia và multiple annotation vào các mẫu dễ bị gán nhãn sai, như dữ liệu gần ranh giới giữa các lớp, và vào dữ liệu ảnh hưởng lớn nhất tới thành công hay an toàn.*

a) has several annotators label the same data independently and compares the results. c) compares label distributions with similar datasets. d) looks at data points with low prediction confidence from a trained model.<br>
*a) cho nhiều người gán nhãn cùng dữ liệu một cách độc lập rồi so kết quả. c) so phân phối nhãn với các tập dữ liệu tương tự. d) xem các điểm dữ liệu có độ tin cậy dự đoán thấp từ một model đã huấn luyện.*

Nguồn: CT-AI v2.0, mục 5.1.6

**Câu 30** · K2 · AI-6.1.1 · 1 điểm

**Đáp án: c** · K2 · AI-6.1.1

c) is correct: for lack of model robustness due to unexpected inputs, the model risk table lists exploratory testing, adversarial testing and fuzz testing.<br>
*c) đúng: với rủi ro model thiếu robustness do input bất ngờ, bảng rủi ro model liệt kê exploratory testing, adversarial testing và fuzz testing.*

a) addresses unacceptable data drift or concept drift. b) addresses a model that causes side-effects. d) addresses poor model documentation.<br>
*a) xử lý data drift hay concept drift không chấp nhận được. b) xử lý việc model gây ra tác dụng phụ. d) xử lý tài liệu model kém.*

Nguồn: CT-AI v2.0, mục 6.1.1

**Câu 31** · K2 · AI-6.1.2 · 1 điểm

**Đáp án: d** · K2 · AI-6.1.2

d) is correct: the Operational heading of the documentation checklist covers items such as the deployment plan, monitoring metrics and alerts, the retraining strategy and the model update or rollback plan.<br>
*d) đúng: mục Operational của checklist tài liệu gồm các mục như kế hoạch triển khai, metric và cảnh báo giám sát, chiến lược huấn luyện lại và kế hoạch cập nhật hoặc rollback model.*

a) Usage covers intended purpose, users, thresholds and drift. b) Design covers assumptions, technical decisions and the ML algorithm. c) Testing covers test dataset details, independence of testing and test results.<br>
*a) Usage gồm mục đích sử dụng, người dùng, ngưỡng và drift. b) Design gồm giả định, quyết định kỹ thuật và thuật toán ML. c) Testing gồm chi tiết test dataset, tính độc lập của kiểm thử và kết quả test.*

Nguồn: CT-AI v2.0, mục 6.1.2

**Câu 32** · K2 · AI-6.1.3 · 1 điểm

**Đáp án: a** · K2 · AI-6.1.3

a) is correct: it is not always necessary to run the full calculated sample; sequential testing analyzes results as they accumulate and stops early when there is sufficient evidence for or against the accuracy target.<br>
*a) đúng: không phải lúc nào cũng cần chạy hết cỡ mẫu đã tính; sequential testing phân tích kết quả khi chúng tích lũy dần và dừng sớm khi đã đủ bằng chứng ủng hộ hoặc bác bỏ mục tiêu accuracy.*

b) is wrong for the same reason. c) is wrong: with a fixed margin of error, the confidence level increases as more tests are run. d) is wrong: the test dataset must stay completely independent of the training and validation data.<br>
*b) sai vì cùng lý do trên. c) sai: khi cố định margin of error, confidence level tăng khi chạy thêm test. d) sai: test dataset phải hoàn toàn độc lập với dữ liệu training và validation.*

Nguồn: CT-AI v2.0, mục 6.1.3

**Câu 33** · K2 · AI-6.1.4 · 1 điểm

**Đáp án: b** · K2 · AI-6.1.4

b) is correct: as an alternative to using an equivalent model, black-box adversarial testing can use a brute force approach with a vast number of tests, hoping that some random inputs coincide with an adversarial example.<br>
*b) đúng: thay cho việc dùng model tương đương, adversarial testing dạng black-box có thể dùng cách brute force với rất nhiều test, hy vọng vài input ngẫu nhiên trùng với adversarial example.*

a) needs knowledge of the model internals. c) needs an equivalent model whose internals are known, which the tester does not have. d) derives follow-up test cases from metamorphic relations and is not an adversarial technique.<br>
*a) cần biết cấu trúc bên trong của model. c) cần một model tương đương đã biết cấu trúc bên trong, thứ tester không có. d) suy ra follow-up test case từ metamorphic relation và không phải kỹ thuật adversarial.*

Nguồn: CT-AI v2.0, mục 6.1.4

**Câu 34** · K3 · AI-6.1.5 · 2 điểm

**Đáp án: c** · K3 · AI-6.1.5

c) is correct: a person's name has no bearing on the sentiment of the review, so the invariance relation "changing the name leaves the sentiment unchanged" is valid, and the expected result stays negative. Changing an input and predicting how the outputs relate is metamorphic testing, which needs no labeled expected result for the new review.<br>
*c) đúng: tên người không ảnh hưởng tới cảm xúc của đánh giá, nên quan hệ bất biến (invariance) "đổi tên thì cảm xúc không đổi" là hợp lệ, và kết quả mong đợi vẫn là negative. Thay đổi input rồi dự đoán quan hệ giữa các output chính là metamorphic testing, không cần nhãn kết quả mong đợi cho đánh giá mới.*

a) is wrong: replacing "rude" with "very friendly" changes the meaning, so "negative" can no longer be expected. b) is wrong: adding a neutral sentence should not turn a clearly negative review positive. d) is wrong: reversing the word order destroys the meaning, so no reliable relation exists between the outputs.<br>
*a) sai: thay "rude" bằng "very friendly" làm đổi nghĩa, nên không thể còn mong đợi "negative". b) sai: thêm một câu trung tính không nên biến một đánh giá rõ ràng tiêu cực thành tích cực. d) sai: đảo thứ tự từ phá hỏng nghĩa, nên không có quan hệ đáng tin cậy giữa các output.*

Nguồn: CT-AI v2.0, mục 6.1.5

**Câu 35** · K2 · AI-6.1.7 · 1 điểm

**Đáp án: d** · K2 · AI-6.1.7

d) is correct: dynamic drift testing compares the model's output with current ground truth from user feedback against a threshold; feedback extracted from usage data, such as skipped songs, is indirect feedback.<br>
*d) đúng: dynamic drift testing so output của model với ground truth hiện tại lấy từ phản hồi người dùng và đối chiếu với ngưỡng; phản hồi rút ra từ dữ liệu sử dụng, như bài hát bị bỏ qua, là phản hồi gián tiếp.*

a) is wrong: static drift testing does not use current ground truth; it compares distributions of input and predicted output data. b) is wrong: direct feedback would be, for example, users rating a recommendation. c) is wrong: static drift testing does not rely on user feedback.<br>
*a) sai: static drift testing không dùng ground truth hiện tại; nó so phân phối dữ liệu đầu vào và output dự đoán. b) sai: phản hồi trực tiếp là, ví dụ, người dùng chấm điểm một gợi ý. c) sai: static drift testing không dựa vào phản hồi của người dùng.*

Nguồn: CT-AI v2.0, mục 6.1.7

**Câu 36** · K2 · AI-6.1.8 · 1 điểm

**Đáp án: b** · K2 · AI-6.1.8

b) is correct: underfitting occurs when the model is too simple or when the training data lacks features that reflect an important relationship between inputs and outputs; it shows as poor performance on both training and validation data.<br>
*b) đúng: underfitting xảy ra khi model quá đơn giản hoặc khi dữ liệu huấn luyện thiếu feature phản ánh một quan hệ quan trọng giữa input và output; biểu hiện là hiệu năng kém trên cả dữ liệu training lẫn validation.*

a) is wrong: an overfitted model performs well on training data but poorly on unseen data. c) is wrong: close but poor results do not indicate right-fitting. d) is wrong: drift concerns operational data, while the poor results already appear during training and validation.<br>
*a) sai: model overfit cho kết quả tốt trên dữ liệu training nhưng kém trên dữ liệu chưa thấy. c) sai: kết quả sát nhau nhưng cùng kém không cho thấy right-fitting. d) sai: drift liên quan tới dữ liệu vận hành, còn kết quả kém đã xuất hiện ngay khi training và validation.*

Nguồn: CT-AI v2.0, mục 6.1.8

**Câu 37** · K2 · AI-6.1.9 · 1 điểm

**Đáp án: a** · K2 · AI-6.1.9

a) is correct: conversion fell from 2.4% to 2.1%, so the change brought no improvement. When A/B testing is used for self-learning systems, automated tests are run after each change and compared with the results from before; if the system has improved the change is accepted, otherwise the system reverts to its previous state.<br>
*a) đúng: tỉ lệ chuyển đổi giảm từ 2,4 % xuống 2,1 %, nên thay đổi không mang lại cải thiện. Khi dùng A/B testing cho hệ tự học, test tự động được chạy sau mỗi thay đổi và so với kết quả trước đó; nếu hệ cải thiện thì thay đổi được chấp nhận, nếu không hệ quay về trạng thái trước.*

b) is wrong: building a pseudo-oracle is part of back-to-back testing, not the A/B response to a change that did not improve the system. c) is wrong: A/B testing does not generate test cases. d) is wrong: the change is kept only if the system has improved, and here it has not.<br>
*b) sai: dựng pseudo-oracle thuộc back-to-back testing, không phải cách A/B testing xử lý một thay đổi không làm hệ tốt hơn. c) sai: A/B testing không sinh test case. d) sai: thay đổi chỉ được giữ khi hệ đã cải thiện, mà ở đây thì không.*

Nguồn: CT-AI v2.0, mục 6.1.9

**Câu 38** · K2 · AI-6.1.10 · 1 điểm

**Đáp án: c** · K2 · AI-6.1.10

c) is correct: back-to-back testing uses an alternative version as a pseudo-oracle, so only test inputs are needed; it is particularly valuable when migrating an ML system to a new environment and can reveal subtle defects across many edge cases.<br>
*c) đúng: back-to-back testing dùng một phiên bản khác làm pseudo-oracle, nên chỉ cần input test; cách này đặc biệt có giá trị khi chuyển ML system sang môi trường mới và có thể lộ ra defect tinh vi trên nhiều edge case.*

a) is wrong: A/B testing does not generate test cases. b) is wrong: metamorphic testing is based on a source test case and on relations between outputs. d) is wrong: canary testing releases a new model to a small share of traffic and monitors metrics; users do not supply expected results.<br>
*a) sai: A/B testing không sinh test case. b) sai: metamorphic testing dựa trên source test case và quan hệ giữa các output. d) sai: canary testing phát hành model mới cho một phần nhỏ lưu lượng rồi giám sát metric; người dùng không cung cấp kết quả mong đợi.*

Nguồn: CT-AI v2.0, mục 6.1.10, 6.1.5, 7.1.2

**Câu 39** · K2 · AI-7.1.1 · 1 điểm

**Đáp án: d** · K2 · AI-7.1.1

d) is correct: the development risk table pairs defective allocation of data to training, validation and test datasets with a data allocation review.<br>
*d) đúng: bảng rủi ro phát triển ghép rủi ro phân bổ sai dữ liệu vào training, validation và test dataset với data allocation review.*

a) addresses sub-optimal framework selection. b) addresses poor usability of the framework. c) addresses a deployed model that is no improvement over the current one.<br>
*a) xử lý việc chọn framework chưa tối ưu. b) xử lý framework khó dùng. c) xử lý việc model triển khai không tốt hơn model hiện tại.*

Nguồn: CT-AI v2.0, mục 7.1.1

**Câu 40** · K2 · AI-7.1.2 · 1 điểm

**Đáp án: b** · K2 · AI-7.1.2

b) is correct: canary testing releases an updated model to a small subset of production traffic and monitors real-time metrics to detect regressions before a full rollout; checkout failures and response times on the 3% slice are such metrics.<br>
*b) đúng: canary testing phát hành model cập nhật cho một phần nhỏ lưu lượng production và giám sát metric thời gian thực để phát hiện hồi quy trước khi triển khai toàn bộ; số lần thanh toán thất bại và thời gian phản hồi trên phần 3 % lưu lượng chính là các metric như vậy.*

a) runs the new model in parallel without affecting live responses. c) checks the ability to revert to a previous stable state. d) checks correct behavior across the range of deployment targets.<br>
*a) chạy model mới song song mà không ảnh hưởng phản hồi thật. c) kiểm khả năng quay về trạng thái ổn định trước đó. d) kiểm hành vi đúng trên các đích triển khai.*

Nguồn: CT-AI v2.0, mục 7.1.2
