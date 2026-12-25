# Đáp án đề thi thử CT-AI v2.0 số 01

Đáp án, K-level, learning objective, điểm và giải thích song ngữ cho 40 câu của [đề 01](de-01.md), kèm bảng chấm điểm theo chương.

- **Chứng chỉ**: CT-AI v2.0
- **Loại**: đề thi thử
- **Thời gian**: 30 phút đọc giải thích sau khi chấm
- **Điểm**: 44 (36 câu K2 × 1 điểm + 4 câu K3 × 2 điểm), đỗ khi đạt 29
- **Nguồn**: syllabus CT-AI v2.0 (2026-04-17); phân bổ và điểm theo Exam Structure Tables v1.21

## Bảng đáp án nhanh

| Câu | Đáp án | K | LO | Điểm |
|---|---|---|---|---|
| 1 | b | K2 | AI-1.1.1 | 1 |
| 2 | d | K2 | AI-1.1.2 | 1 |
| 3 | a | K2 | AI-1.1.4 | 1 |
| 4 | c | K2 | AI-1.1.5 | 1 |
| 5 | d | K2 | AI-1.1.6 | 1 |
| 6 | a | K2 | AI-1.1.7 | 1 |
| 7 | b | K2 | AI-2.1.1 | 1 |
| 8 | a, c | K2 | AI-2.1.2 | 1 |
| 9 | c | K2 | AI-2.2.1 | 1 |
| 10 | b | K2 | AI-3.1.1 | 1 |
| 11 | d | K2 | AI-3.1.2 | 1 |
| 12 | a | K2 | AI-3.1.4 | 1 |
| 13 | c | K2 | AI-3.2.3 | 1 |
| 14 | d | K3 | AI-3.3.1 | 2 |
| 15 | a | K2 | AI-3.4.1 | 1 |
| 16 | c | K2 | AI-3.4.3 | 1 |
| 17 | b | K2 | AI-4.1.1 | 1 |
| 18 | c | K2 | AI-4.1.2 | 1 |
| 19 | d | K2 | AI-4.1.3 | 1 |
| 20 | b | K2 | AI-4.2.1 | 1 |
| 21 | b | K3 | AI-4.2.2 | 2 |
| 22 | c | K2 | AI-4.3.1 | 1 |
| 23 | a | K2 | AI-4.3.2 | 1 |
| 24 | b | K2 | AI-5.1.1 | 1 |
| 25 | c | K2 | AI-5.1.2 | 1 |
| 26 | d | K2 | AI-5.1.3 | 1 |
| 27 | b | K2 | AI-5.1.4 | 1 |
| 28 | c | K3 | AI-5.1.5 | 2 |
| 29 | d | K2 | AI-5.1.6 | 1 |
| 30 | a | K2 | AI-6.1.1 | 1 |
| 31 | a, c | K2 | AI-6.1.2 | 1 |
| 32 | b | K2 | AI-6.1.3 | 1 |
| 33 | d | K2 | AI-6.1.4 | 1 |
| 34 | a | K3 | AI-6.1.5 | 2 |
| 35 | b | K2 | AI-6.1.7 | 1 |
| 36 | d | K2 | AI-6.1.8 | 1 |
| 37 | d | K2 | AI-6.1.9 | 1 |
| 38 | d | K2 | AI-6.1.10 | 1 |
| 39 | a | K2 | AI-7.1.1 | 1 |
| 40 | c | K2 | AI-7.1.2 | 1 |
| **Tổng** | | | | **44** |

Câu "Select TWO" chỉ được điểm khi chọn đúng cả hai đáp án.

## Bảng chấm điểm theo chương

| Chương | Câu | Số câu | K-level | Điểm tối đa | Điểm của bạn |
|---|---|---|---|---|---|
| 1. Introduction to AI | 1–6 | 6 | K2 6 | 6 | |
| 2. Quality Characteristics for AI-Based Systems | 7–9 | 3 | K2 3 | 3 | |
| 3. Machine Learning | 10–16 | 7 | K2 6 · K3 1 (câu 14) | 8 | |
| 4. Testing AI-Based Systems | 17–23 | 7 | K2 6 · K3 1 (câu 21) | 8 | |
| 5. Input Data Testing for ML Systems | 24–29 | 6 | K2 5 · K3 1 (câu 28) | 7 | |
| 6. Model Testing for ML Systems | 30–38 | 9 | K2 8 · K3 1 (câu 34) | 10 | |
| 7. ML Development Testing | 39–40 | 2 | K2 2 | 2 | |
| **Tổng** | | **40** | K2 36 · K3 4 | **44** | |

- **Đỗ**: từ 29/44 điểm.
- Chương nào dưới 70 % số điểm thì đọc lại bài học chương đó trong [bài học](../bai-hoc/README.md) và ghi câu sai vào [sổ tay lỗi sai](../so-tay-loi-sai.md).

## Giải thích từng câu

**Câu 1** · K2 · AI-1.1.1 · 1 điểm

**Đáp án: b** · K2 · AI-1.1.1

b) is correct: AI-based systems can be self-learning; this adaptability requires continuous monitoring to maintain alignment with core requirements.<br>
*b) đúng: AI-based system có thể tự học; khả năng thích nghi này đòi hỏi giám sát liên tục để luôn khớp requirement cốt lõi.*

a) and c) describe conventional systems, whose imperative if-then-else logic is not self-learning. d) is wrong: many AI models are hard to interpret ("black box").<br>
*a) và c) mô tả conventional system, có logic mệnh lệnh if-then-else không tự học. d) sai: nhiều model AI khó diễn giải ("black box").*

Nguồn: CT-AI v2.0, mục 1.1.1

**Câu 2** · K2 · AI-1.1.2 · 1 điểm

**Đáp án: d** · K2 · AI-1.1.2

d) is correct: super AI is the form of AI in which a system continuously improves itself without the need for human intervention or control.<br>
*d) đúng: super AI là dạng AI trong đó hệ tự cải tiến liên tục mà không cần con người can thiệp hay kiểm soát.*

a) is wrong: frontier AI is a subset of narrow AI. b) is wrong: the transition point, the technological singularity, is from general AI to super AI. c) describes general AI.<br>
*a) sai: frontier AI là tập con của narrow AI. b) sai: thời điểm chuyển tiếp, gọi là technological singularity, là từ general AI sang super AI. c) mô tả general AI.*

Nguồn: CT-AI v2.0, mục 1.1.2

**Câu 3** · K2 · AI-1.1.4 · 1 điểm

**Đáp án: a** · K2 · AI-1.1.4

a) is correct: the syllabus names sustainability as a pressing issue, because training and running large GenAI models need substantial computational resources, with high energy consumption and a significant carbon footprint.<br>
*a) đúng: syllabus nêu tính bền vững là vấn đề cấp bách, vì huấn luyện và chạy model GenAI lớn cần nhiều tài nguyên tính toán, tốn nhiều năng lượng và để lại dấu chân carbon đáng kể.*

b) is wrong: transformers are increasingly being adapted for multimodal tasks; loss of coherence is not a concern raised. c) is wrong: most practical GenAI tools are foundation models fine-tuned for specific applications. d) is wrong: the impact on employment is notable particularly among white-collar professions.<br>
*b) sai: transformer ngày càng được điều chỉnh cho việc đa phương thức; mất mạch lạc không phải mối lo syllabus nêu. c) sai: phần lớn công cụ GenAI thực tế là foundation model được fine-tune cho ứng dụng cụ thể. d) sai: tác động tới việc làm đáng kể, nhất là với lao động trí óc.*

Nguồn: CT-AI v2.0, mục 1.1.4

**Câu 4** · K2 · AI-1.1.5 · 1 điểm

**Đáp án: c** · K2 · AI-1.1.5

c) is correct: low-precision arithmetic uses fewer bits, resulting in faster processing, lower power consumption, smaller and cheaper chips and reduced bandwidth.<br>
*c) đúng: số học độ chính xác thấp dùng ít bit hơn, cho xử lý nhanh hơn, ít điện hơn, chip nhỏ và rẻ hơn, ít băng thông hơn.*

a), b) and d) contradict the benefits listed in the syllabus; massively parallel processing is a separate beneficial feature.<br>
*a), b) và d) trái với các lợi ích syllabus liệt kê; xử lý song song quy mô lớn là một đặc điểm có lợi khác.*

Nguồn: CT-AI v2.0, mục 1.1.5

**Câu 5** · K2 · AI-1.1.6 · 1 điểm

**Đáp án: d** · K2 · AI-1.1.6

d) is correct: public cloud services provide scalable infrastructure, eliminate maintenance concerns and are ideal for fluctuating workloads.<br>
*d) đúng: dịch vụ public cloud cho hạ tầng mở rộng được, không phải lo bảo trì và lý tưởng cho tải biến động.*

a) offers limited hardware capabilities. b) requires a significant upfront investment. c) offers similar benefits to the public cloud, but at a higher cost, which conflicts with the cost goal.<br>
*a) có phần cứng hạn chế. b) cần vốn đầu tư ban đầu lớn. c) có lợi ích tương tự public cloud nhưng chi phí cao hơn, trái với mục tiêu giữ chi phí thấp.*

Nguồn: CT-AI v2.0, mục 1.1.6

**Câu 6** · K2 · AI-1.1.7 · 1 điểm

**Đáp án: a** · K2 · AI-1.1.7

a) is correct: deployment functionality converts the trained model into a format suitable for web applications, mobile, edge or embedded systems.<br>
*a) đúng: chức năng deployment chuyển model đã huấn luyện sang định dạng phù hợp với ứng dụng web, di động, edge hoặc hệ nhúng.*

b) loads and preprocesses data. c) designs the model architecture. d) adjusts the model's internal parameters.<br>
*b) nạp và tiền xử lý dữ liệu. c) thiết kế kiến trúc model. d) điều chỉnh tham số bên trong của model.*

Nguồn: CT-AI v2.0, mục 1.1.7

**Câu 7** · K2 · AI-2.1.1 · 1 điểm

**Đáp án: b** · K2 · AI-2.1.1

b) is correct: functional adaptability is the ability to autonomously adapt to changes in the operational environment after deployment.<br>
*b) đúng: functional adaptability là khả năng tự thích nghi với thay đổi của môi trường vận hành sau khi triển khai.*

a) concerns an operator intervening to prevent harm. c) concerns information communicated to stakeholders. d) concerns acceptable thresholds for incorrect outputs.<br>
*a) nói về operator can thiệp để ngăn tổn hại. c) nói về thông tin truyền tới bên liên quan. d) nói về ngưỡng chấp nhận được cho output sai.*

Nguồn: CT-AI v2.0, mục 2.1.1

**Câu 8** · K2 · AI-2.1.2 · 1 điểm

**Đáp án: a, c** · K2 · AI-2.1.2

a) and c) are correct: vague goals implicitly provided via training data weaken traceability, and non-determinism makes precise behavior hard to guarantee.<br>
*a) và c) đúng: mục tiêu mơ hồ được cung cấp ngầm qua dữ liệu huấn luyện làm yếu traceability, và tính không tất định làm khó bảo đảm hành vi chính xác.*

b) is wrong: AI is not included in mature functional safety standards, and some prohibit it. d) is wrong: self-learning undermines the safety integrity shown by testing, because behavior moves away from the tested behavior. e) is wrong: such techniques are not widely available and may compromise system performance.<br>
*b) sai: AI chưa có trong các tiêu chuẩn functional safety trưởng thành, có chuẩn còn cấm. d) sai: self-learning làm suy yếu safety integrity đã chứng minh bằng kiểm thử, vì hành vi rời xa hành vi đã kiểm thử. e) sai: các kỹ thuật này chưa phổ biến và có thể làm giảm hiệu năng hệ.*

Nguồn: CT-AI v2.0, mục 2.1.2

**Câu 9** · K2 · AI-2.2.1 · 1 điểm

**Đáp án: c** · K2 · AI-2.2.1

c) is correct: user controllability means a human can intervene in the system's functioning in a timely manner; the syllabus gives a similar drone example.<br>
*c) đúng: user controllability là con người can thiệp kịp thời vào hoạt động của hệ; syllabus có ví dụ drone tương tự.*

a) fits AI functional correctness. b) fits transparency. d) fits societal and ethical risk mitigation.<br>
*a) hợp với AI functional correctness. b) hợp với transparency. d) hợp với societal and ethical risk mitigation.*

Nguồn: CT-AI v2.0, mục 2.1.1, 2.2.1

**Câu 10** · K2 · AI-3.1.1 · 1 điểm

**Đáp án: b** · K2 · AI-3.1.1

b) is correct: predicting a continuous numerical value from labeled data is supervised learning using ML regression.<br>
*b) đúng: dự đoán giá trị số liên tục từ dữ liệu có nhãn là supervised learning dùng ML regression.*

a) uses unlabeled data. c) assigns predefined classes. d) learns from rewards and penalties through interaction.<br>
*a) dùng dữ liệu không nhãn. c) gán lớp định sẵn. d) học từ reward và penalty qua tương tác.*

Nguồn: CT-AI v2.0, mục 3.1.1

**Câu 11** · K2 · AI-3.1.2 · 1 điểm

**Đáp án: d** · K2 · AI-3.1.2

d) is correct: parameters defining the model structure, such as the number of layers, are model hyperparameters.<br>
*d) đúng: tham số định nghĩa cấu trúc model, như số lớp, là model hyperparameter.*

a) controls the training, for example the number of iterations. b) is adjusted during training, not passed to the algorithm beforehand. c) is created during data preparation (feature engineering).<br>
*a) điều khiển việc huấn luyện, ví dụ số vòng lặp. b) được điều chỉnh trong lúc huấn luyện, không phải truyền cho thuật toán từ trước. c) được tạo ra khi chuẩn bị dữ liệu (feature engineering).*

Nguồn: CT-AI v2.0, mục 3.1.2, 3.2.1, 3.4.1

**Câu 12** · K2 · AI-3.1.4 · 1 điểm

**Đáp án: a** · K2 · AI-3.1.4

a) is correct: fine-tuning works best when the original and new tasks are similar; the syllabus uses cat breeds to dog breeds as an example.<br>
*a) đúng: fine-tuning hiệu quả nhất khi việc gốc và việc mới giống nhau; syllabus lấy ví dụ từ giống mèo sang giống chó.*

b) is the syllabus example of a less effective adaptation. c) and d) are even more different from image classification.<br>
*b) là ví dụ của syllabus về việc chuyển kém hiệu quả. c) và d) còn khác xa phân loại ảnh hơn.*

Nguồn: CT-AI v2.0, mục 3.1.4

**Câu 13** · K2 · AI-3.2.3 · 1 điểm

**Đáp án: c** · K2 · AI-3.2.3

c) is correct: the validation dataset is used for evaluating and subsequently tuning the model.<br>
*c) đúng: validation dataset dùng để đánh giá rồi tune model.*

a) is the training dataset. b) is the test (holdout) dataset. d) is monitoring of operational data, not a development dataset.<br>
*a) là training dataset. b) là test dataset (holdout). d) là giám sát dữ liệu vận hành, không phải tập dữ liệu phát triển.*

Nguồn: CT-AI v2.0, mục 3.2.3

**Câu 14** · K3 · AI-3.3.1 · 2 điểm

**Đáp án: d** · K3 · AI-3.3.1

TP = 45, FP = 15, FN = 5, TN = 335. Accuracy = (45 + 335) / 400 = 95%; precision = 45 / 60 = 75%; recall = 45 / 50 = 90%; F1 = 2 × 0.75 × 0.9 / 1.65 ≈ 81.8%.<br>
*TP = 45, FP = 15, FN = 5, TN = 335. Accuracy = (45 + 335) / 400 = 95 %; precision = 45 / 60 = 75 %; recall = 45 / 50 = 90 %; F1 = 2 × 0,75 × 0,9 / 1,65 ≈ 81,8 %.*

d) is correct. a) swaps precision and recall. b) has the wrong F1-score. c) has the wrong accuracy.<br>
*d) đúng. a) tráo precision và recall. b) sai F1-score. c) sai accuracy.*

Nguồn: CT-AI v2.0, mục 3.3.1

**Câu 15** · K2 · AI-3.4.1 · 1 điểm

**Đáp án: a** · K2 · AI-3.4.1

a) is correct: the resulting error (loss) is fed back through the network to adjust the weights and biases.<br>
*a) đúng: sai số (loss) được truyền ngược qua mạng để điều chỉnh weight và bias.*

b), c) and d) are not described in the syllabus: activation functions stay part of each neuron's computation, the weights and biases throughout the network are adjusted, and the structure (such as the number of layers) is set by model hyperparameters, not grown during training.<br>
*b), c) và d) không có trong syllabus: activation function vẫn nằm trong phép tính của mỗi neuron, weight và bias trên toàn mạng được điều chỉnh, còn cấu trúc (như số lớp) do model hyperparameter đặt, không tự tăng trong lúc huấn luyện.*

Nguồn: CT-AI v2.0, mục 3.4.1, 3.1.2

**Câu 16** · K2 · AI-3.4.3 · 1 điểm

**Đáp án: c** · K2 · AI-3.4.3

c) is correct: kMNC divides the possible output range of each neuron into k sections and measures the proportion activated.<br>
*c) đúng: kMNC chia dải output có thể của mỗi neuron thành k đoạn và đo tỷ lệ đoạn được kích hoạt.*

a) is wrong: structural coverage does not show generalization. b) describes neuron coverage; NBC uses the training maximum and minimum. d) is wrong: commercial tool support is limited.<br>
*a) sai: coverage cấu trúc không cho thấy khả năng tổng quát hóa. b) mô tả neuron coverage; NBC dùng max và min lúc huấn luyện. d) sai: công cụ thương mại hỗ trợ còn ít.*

Nguồn: CT-AI v2.0, mục 3.4.3

**Câu 17** · K2 · AI-4.1.1 · 1 điểm

**Đáp án: b** · K2 · AI-4.1.1

b) is correct: testing an adaptive system is more complex because the system may change its behavior while it is tested, or as a consequence of the testing.<br>
*b) đúng: kiểm thử hệ adaptive phức tạp hơn vì hệ có thể đổi hành vi trong lúc được kiểm thử, hoặc do hệ quả của việc kiểm thử.*

a) is wrong: locked systems are the largely deterministic ones. c) is wrong: adaptive systems can be rigorously tested before deployment, for example by simulating changes in environmental conditions. d) is wrong: it is an updated locked system that is typically considered a new system requiring a fresh round of testing.<br>
*a) sai: hệ locked mới là hệ gần như tất định. c) sai: hệ adaptive có thể được kiểm thử kỹ trước triển khai, ví dụ bằng cách mô phỏng thay đổi của điều kiện môi trường. d) sai: chính hệ locked được cập nhật mới thường bị coi là hệ mới và cần một vòng kiểm thử mới.*

Nguồn: CT-AI v2.0, mục 4.1.1

**Câu 18** · K2 · AI-4.1.2 · 1 điểm

**Đáp án: c** · K2 · AI-4.1.2

c) is correct: models are trained on distributions that do not exactly match their operational environment, so a statistically significant sample from relevant operational distributions must be tested.<br>
*c) đúng: model được huấn luyện trên phân phối không khớp hẳn môi trường vận hành, nên phải kiểm thử một mẫu có ý nghĩa thống kê từ các phân phối vận hành liên quan.*

a) concerns the same input not always giving the same output. b) concerns demonstrating safety or fairness thresholds in regulated industries. d) concerns confident but incorrect predictions caused by data bias. All three are other reasons listed in the syllabus, but the scenario is about a mismatch between training and operational data.<br>
*a) nói về cùng input không luôn cho cùng output. b) nói về việc chứng minh ngưỡng an toàn hoặc công bằng trong ngành có quản lý. d) nói về dự đoán sai nhưng tự tin do bias của dữ liệu. Cả ba là lý do khác trong syllabus, nhưng tình huống nói về sự lệch giữa dữ liệu huấn luyện và dữ liệu vận hành.*

Nguồn: CT-AI v2.0, mục 4.1.2

**Câu 19** · K2 · AI-4.1.3 · 1 điểm

**Đáp án: d** · K2 · AI-4.1.3

d) is correct: subjectivity of behavior, for example varying user expectations for virtual assistants, complicates agreed expected results.<br>
*d) đúng: tính chủ quan của hành vi, ví dụ kỳ vọng khác nhau của người dùng với trợ lý ảo, làm khó thống nhất expected result.*

a) concerns tasks too complex for human verification. b) concerns correct behavior that changes over time. c) concerns exploratory development with incomplete or missing requirements. None matches the scenario.<br>
*a) nói về việc quá phức tạp để con người kiểm tra. b) nói về hành vi đúng thay đổi theo thời gian. c) nói về phát triển kiểu thăm dò với requirement thiếu hoặc không có. Không cái nào khớp tình huống.*

Nguồn: CT-AI v2.0, mục 4.1.3

**Câu 20** · K2 · AI-4.2.1 · 1 điểm

**Đáp án: b** · K2 · AI-4.2.1

b) is correct: a second GenAI system can determine the test result, but such approaches should be used carefully because they may reproduce similar biases or errors.<br>
*b) đúng: hệ GenAI thứ hai có thể xác định kết quả test, nhưng phải dùng cẩn thận vì có thể lặp lại bias hoặc lỗi tương tự.*

a) is wrong: the syllabus example checks generated images with an image recognition system. c) is wrong: pass/fail depends on evaluation criteria defined in the requirements. d) is wrong: the second system is used to judge the correctness of outputs; resource measures such as response time are part of non-functional testing.<br>
*a) sai: ví dụ của syllabus dùng hệ nhận diện ảnh để kiểm ảnh được sinh. c) sai: đạt / không đạt phụ thuộc tiêu chí đánh giá trong requirement. d) sai: hệ thứ hai được dùng để đánh giá tính đúng của output; các thước đo tài nguyên như thời gian phản hồi thuộc kiểm thử phi chức năng.*

Nguồn: CT-AI v2.0, mục 4.2.1

**Câu 21** · K3 · AI-4.2.2 · 2 điểm

**Đáp án: b** · K3 · AI-4.2.2

b) is correct: the team has completed steps 1 to 3 of the approach (assemble a diverse team, provide access in a safe test environment, prompt the system to find vulnerabilities). The next step is 4, analyzing the identified failures to understand threats, followed by step 5, creating datasets from these threats to support mitigations and system improvements.<br>
*b) đúng: nhóm đã làm xong bước 1 tới 3 (lập nhóm đa dạng, cho truy cập trong môi trường test an toàn, prompt hệ để tìm lỗ hổng). Bước tiếp theo là bước 4, phân tích failure đã tìm được để hiểu mối đe dọa, rồi tới bước 5, tạo dataset từ các mối đe dọa đó để hỗ trợ giảm thiểu và cải tiến hệ.*

a) skips step 4: datasets are created from the threats once the failures have been analyzed. c) is wrong: red teaming complements static benchmarking by testing under extreme and unexpected conditions; it is not replaced by it. d) is wrong: red teaming is most effective before deployment; blue teaming is ongoing defensive monitoring and filtering of an operational system that RT insights can improve, not a substitute for finishing RT.<br>
*a) bỏ qua bước 4: dataset được tạo từ các mối đe dọa sau khi failure đã được phân tích. c) sai: red teaming bổ sung cho benchmark tĩnh bằng cách test trong điều kiện cực đoan, bất ngờ; nó không bị benchmark thay thế. d) sai: red teaming hiệu quả nhất trước triển khai; blue teaming là giám sát và lọc phòng thủ liên tục cho hệ đang vận hành, được cải thiện nhờ kết quả RT, không thay cho việc làm xong RT.*

Nguồn: CT-AI v2.0, mục 4.2.2

**Câu 22** · K2 · AI-4.3.1 · 1 điểm

**Đáp án: c** · K2 · AI-4.3.1

c) is correct: system testing includes confirmation testing that the ML functional performance from model testing is not adversely affected when the model is embedded in the complete system, especially after deliberate changes such as compressing a DNN.<br>
*c) đúng: system testing gồm confirmation testing rằng ML functional performance từ model testing không bị ảnh hưởng xấu khi model nằm trong hệ hoàn chỉnh, nhất là sau thay đổi có chủ ý như nén DNN.*

a) tests the model on its own, not embedded in the complete system. b) applies where AI is used as a service. d) verifies interfaces with external systems or services.<br>
*a) kiểm thử riêng model, không phải khi đã nhúng vào hệ hoàn chỉnh. b) áp dụng khi AI được dùng dạng dịch vụ. d) kiểm giao diện với hệ hoặc dịch vụ bên ngoài.*

Nguồn: CT-AI v2.0, mục 4.3.1

**Câu 23** · K2 · AI-4.3.2 · 1 điểm

**Đáp án: a** · K2 · AI-4.3.2

a) is correct: one way of categorizing ML risks uses the ML workflow, dividing it into development, input data and model.<br>
*a) đúng: một cách phân loại rủi ro ML dùng ML workflow, chia thành development, input data và model.*

b) is wrong: there is no standard way; categorizing by the ISO/IEC 25059 quality characteristics is another possible way. c) reverses the risk types: development risks are project risks, input data risks are product risks. d) is wrong: risk-based testing should be applied to all systems, whether or not they contain AI components.<br>
*b) sai: không có cách chuẩn; phân loại theo đặc tính chất lượng của ISO/IEC 25059 là một cách khác có thể dùng. c) đảo loại rủi ro: rủi ro development là project risk, rủi ro input data là product risk. d) sai: risk-based testing nên áp dụng cho mọi hệ, dù có thành phần AI hay không.*

Nguồn: CT-AI v2.0, mục 4.3.2

**Câu 24** · K2 · AI-5.1.1 · 1 điểm

**Đáp án: b** · K2 · AI-5.1.1

b) is correct: the input data risk table maps internally inconsistent datasets, out-of-range data and wrong data types to dataset constraint testing.<br>
*b) đúng: bảng rủi ro dữ liệu đầu vào ghép dataset không nhất quán nội bộ, dữ liệu ngoài khoảng và sai kiểu dữ liệu với dataset constraint testing.*

a) maps to A/B testing, data provenance testing, EDA and attacks as part of red teaming. c) maps to label correctness testing. d) maps to feature testing.<br>
*a) ghép với A/B testing, data provenance testing, EDA và tấn công trong red teaming. c) ghép với label correctness testing. d) ghép với feature testing.*

Nguồn: CT-AI v2.0, mục 5.1.1

**Câu 25** · K2 · AI-5.1.2 · 1 điểm

**Đáp án: c** · K2 · AI-5.1.2

c) is correct: dynamic testing with a known unbiased and representative dataset identifies bias in model outputs, regardless of whether it was introduced during data training or model development.<br>
*c) đúng: dynamic testing với dataset đã biết là không bias và đại diện phát hiện bias trong output của model, bất kể nó vào từ dữ liệu huấn luyện hay từ việc phát triển model.*

a) and b) name a source that this test alone cannot reveal, so the proposed fix is not justified yet. d) is wrong: the unbiased dataset is the test input; significant differences in the outputs signal bias in the model.<br>
*a) và b) chỉ ra một nguồn gốc mà riêng test này không cho biết, nên cách sửa đề xuất chưa có căn cứ. d) sai: dataset không bias là input test; khác biệt có ý nghĩa trong output cho thấy model có bias.*

Nguồn: CT-AI v2.0, mục 5.1.2

**Câu 26** · K2 · AI-5.1.3 · 1 điểm

**Đáp án: d** · K2 · AI-5.1.3

d) is correct: during system testing of the pipeline, back-to-back testing compares the operational pipeline against the training pipeline to verify consistent functionality.<br>
*d) đúng: trong system testing của pipeline, back-to-back testing so pipeline vận hành với pipeline huấn luyện để xác nhận chức năng nhất quán.*

a) checks that the correct code versions, configurations and datasets are used. b) confirms basic functionality of the assembled pipeline. c) simulates defective data inputs to measure robustness.<br>
*a) kiểm việc dùng đúng phiên bản code, cấu hình và dataset. b) xác nhận chức năng cơ bản của pipeline đã lắp. c) mô phỏng dữ liệu đầu vào lỗi để đo độ bền vững.*

Nguồn: CT-AI v2.0, mục 5.1.3

**Câu 27** · K2 · AI-5.1.4 · 1 điểm

**Đáp án: b** · K2 · AI-5.1.4

b) is correct: consulting domain experts to understand real-world data patterns is part of defining the target population.<br>
*b) đúng: hỏi chuyên gia miền để hiểu pattern dữ liệu thực tế thuộc bước define the target population.*

a) and d) belong to "apply statistical assessment techniques". c) belongs to "analyze data characteristics".<br>
*a) và d) thuộc bước "apply statistical assessment techniques". c) thuộc bước "analyze data characteristics".*

Nguồn: CT-AI v2.0, mục 5.1.4

**Câu 28** · K3 · AI-5.1.5 · 2 điểm

**Đáp án: c** · K3 · AI-5.1.5

c) is correct: the rule compares two attributes of the same record, so it is a comparison constraint of the "greater than" kind (one attribute value must exceed or, here, not be lower than another).<br>
*c) đúng: luật so hai thuộc tính trong cùng bản ghi, nên là comparison constraint loại "greater than" (giá trị thuộc tính này phải lớn hơn, ở đây là không nhỏ hơn, thuộc tính kia).*

a) checks one attribute against a range and cannot detect the relationship. b) checks a total across records. d) checks that an attribute contains repeated values, which says nothing about prices.<br>
*a) kiểm một thuộc tính theo khoảng, không phát hiện được quan hệ. b) kiểm tổng trên nhiều bản ghi. d) kiểm thuộc tính có giá trị lặp lại, không liên quan tới giá.*

Nguồn: CT-AI v2.0, mục 5.1.5

**Câu 29** · K2 · AI-5.1.6 · 1 điểm

**Đáp án: d** · K2 · AI-5.1.6

d) is correct: data points whose predictions deviate substantially from their true labels during training have high loss, which can indicate mislabeling; this is model loss analysis.<br>
*d) đúng: điểm dữ liệu có dự đoán lệch xa nhãn trong lúc huấn luyện là điểm có loss cao, có thể cho thấy gán nhãn sai; đó là model loss analysis.*

a) compares label distributions with comparable datasets. b) uses low prediction confidence of a trained model. c) is a manual review of a sample by domain experts or trained annotators.<br>
*a) so phân phối nhãn với dataset tương đương. b) dùng độ tin cậy dự đoán thấp của model đã huấn luyện. c) là chuyên gia miền hoặc người gán nhãn đã đào tạo review thủ công một mẫu dữ liệu.*

Nguồn: CT-AI v2.0, mục 5.1.6

**Câu 30** · K2 · AI-6.1.1 · 1 điểm

**Đáp án: a** · K2 · AI-6.1.1

a) is correct: the model risk table has a row "Deployment of updated model causes immediate failure", and its mitigation is smoke testing.<br>
*a) đúng: bảng rủi ro model có dòng "Deployment of updated model causes immediate failure" (triển khai model cập nhật gây failure tức thì), cách giảm thiểu là smoke testing.*

b) is the mitigation for "Model updates introduce defects". c) is the mitigation for "Model updates decrease ML model functional performance". d) is a deployment test type from 7.1.2, not a mitigation in the model risk table.<br>
*b) là cách giảm thiểu cho "Model updates introduce defects". c) là cách giảm thiểu cho "Model updates decrease ML model functional performance". d) là dạng deployment testing ở mục 7.1.2, không nằm trong bảng rủi ro model.*

Nguồn: CT-AI v2.0, mục 6.1.1, 7.1.2

**Câu 31** · K2 · AI-6.1.2 · 1 điểm

**Đáp án: a, c** · K2 · AI-6.1.2

a) and c) are correct: the aims listed include identifying missing information, inaccuracies and inconsistencies, and verifying that all relevant regulatory requirements have been met.<br>
*a) và c) đúng: các mục đích được liệt kê gồm tìm thông tin thiếu, sai, mâu thuẫn, và xác nhận mọi yêu cầu quy định liên quan đã được đáp ứng.*

b) is wrong: documentation review is one test activity among others. d) and e) are not aims of a review.<br>
*b) sai: review tài liệu là một hoạt động test bên cạnh các hoạt động khác. d) và e) không phải mục đích của review.*

Nguồn: CT-AI v2.0, mục 6.1.2

**Câu 32** · K2 · AI-6.1.3 · 1 điểm

**Đáp án: b** · K2 · AI-6.1.3

b) is correct: results are interpreted and reported with statistical confidence, as a metric with a margin of error at a confidence level, not as a simple passed/failed ratio.<br>
*b) đúng: kết quả được diễn giải và báo cáo theo độ tin cậy thống kê, gồm metric kèm margin of error ở một confidence level, không phải tỷ lệ đạt / không đạt đơn giản.*

a) is a simple passed/failed ratio. c) uses the training dataset instead of an independent test dataset. d) relies on a single test.<br>
*a) là tỷ lệ đạt / không đạt đơn giản. c) dùng training dataset thay vì test dataset độc lập. d) dựa vào một test duy nhất.*

Nguồn: CT-AI v2.0, mục 6.1.3

**Câu 33** · K2 · AI-6.1.4 · 1 điểm

**Đáp án: d** · K2 · AI-6.1.4

d) is correct: understanding an ML model's internals (architecture, parameters, training process) typically makes it easier to craft adversarial examples.<br>
*d) đúng: hiểu bên trong ML model (kiến trúc, tham số, quá trình huấn luyện) thường giúp tạo adversarial example dễ hơn.*

a) is wrong: adversarial examples may also be accidental ones the model encounters. b) is wrong: black-box adversarial testing needs no knowledge of the internals, for example by using an equivalent model or a brute force approach. c) is wrong: perturbations are often imperceptible to humans.<br>
*a) sai: adversarial example cũng có thể là loại vô tình mà model gặp phải. b) sai: adversarial testing black-box không cần biết bên trong model, ví dụ dùng model tương đương hoặc brute force. c) sai: nhiễu thường con người không nhận ra.*

Nguồn: CT-AI v2.0, mục 6.1.4

**Câu 34** · K3 · AI-6.1.5 · 2 điểm

**Đáp án: a** · K3 · AI-6.1.5

a) is correct: a slight change in brightness should not change the classification, so the follow-up expected result equals the source output (invariance).<br>
*a) đúng: thay đổi nhẹ độ sáng không nên làm đổi kết quả phân loại, nên expected result của follow-up bằng output của source (invariance).*

b) and c) change the content so that "stop" is no longer the correct output. d) states an expected change for a perturbation that should keep the output stable.<br>
*b) và c) đổi nội dung nên "stop" không còn là output đúng. d) đòi output đổi với một nhiễu lẽ ra phải giữ output ổn định.*

Nguồn: CT-AI v2.0, mục 6.1.5

**Câu 35** · K2 · AI-6.1.7 · 1 điểm

**Đáp án: b** · K2 · AI-6.1.7

b) is correct: static drift testing does not depend on the current ground truth; it compares the statistical properties of the input and predicted output distributions.<br>
*b) đúng: static drift testing không phụ thuộc ground truth hiện tại; nó so thuộc tính thống kê của phân phối input và output dự đoán.*

a) and c) rely on user feedback (direct or indirect), which is not available. d) is not a drift testing approach.<br>
*a) và c) dựa vào feedback người dùng (trực tiếp hoặc gián tiếp), mà ở đây không có. d) không phải cách drift testing.*

Nguồn: CT-AI v2.0, mục 6.1.7

**Câu 36** · K2 · AI-6.1.8 · 1 điểm

**Đáp án: d** · K2 · AI-6.1.8

d) is correct: the data used for tuning is the validation dataset, and the held-back data is the test dataset. A model might be overfitting if it performs significantly worse on the test dataset than on the validation dataset.<br>
*d) đúng: dữ liệu dùng để tune là validation dataset, tập giữ riêng là test dataset. Model có thể đang overfit nếu hiệu năng trên test dataset kém hẳn so với validation dataset.*

a) shows consistently low metrics on both training and validation data. b) and c) are changes in operational data over time, not a gap found during development.<br>
*a) có metric thấp đều trên cả dữ liệu training và validation. b) và c) là thay đổi của dữ liệu vận hành theo thời gian, không phải khoảng chênh thấy khi phát triển.*

Nguồn: CT-AI v2.0, mục 6.1.8, 6.1.7, 3.2.3

**Câu 37** · K2 · AI-6.1.9 · 1 điểm

**Đáp án: d** · K2 · AI-6.1.9

d) is correct: A/B testing can test self-learning systems; after a change, the system is accepted if improved, otherwise it reverts to its previous state.<br>
*d) đúng: A/B testing có thể kiểm thử hệ tự học; sau một thay đổi, hệ được chấp nhận nếu tốt hơn, không thì quay về trạng thái trước.*

a) is wrong: A/B testing does not generate test cases or give design guidance. b) describes back-to-back testing. c) is wrong: agreed acceptance criteria, such as ML functional performance metrics, are a precondition.<br>
*a) sai: A/B testing không sinh test case và không hướng dẫn thiết kế. b) mô tả back-to-back testing. c) sai: acceptance criteria đã thống nhất, như ML functional performance metric, là điều kiện tiên quyết.*

Nguồn: CT-AI v2.0, mục 6.1.9, 6.1.10

**Câu 38** · K2 · AI-6.1.10 · 1 điểm

**Đáp án: d** · K2 · AI-6.1.10

d) is correct: if the pseudo-oracle and the system under test share components, both may contain the same defect, so their outputs match even when both are wrong.<br>
*d) đúng: nếu pseudo-oracle và hệ đang kiểm thử dùng chung thành phần, cả hai có thể chứa cùng defect, nên output khớp dù cả hai cùng sai.*

a) is not the reason given. b) is wrong: in functional back-to-back testing the pseudo-oracle need not meet the same non-functional requirements. c) is wrong: inputs can still be generated from training data.<br>
*a) không phải lý do syllabus nêu. b) sai: trong back-to-back testing chức năng, pseudo-oracle không cần đạt cùng yêu cầu phi chức năng. c) sai: vẫn sinh được input từ dữ liệu huấn luyện.*

Nguồn: CT-AI v2.0, mục 6.1.10

**Câu 39** · K2 · AI-7.1.1 · 1 điểm

**Đáp án: a** · K2 · AI-7.1.1

a) is correct: defective implementation of the evaluation by the framework is mitigated by reviews of framework evaluation code and cross-checking framework evaluation results, for example against manual benchmarks.<br>
*a) đúng: rủi ro framework cài đặt phần đánh giá sai được giảm bằng review code đánh giá của framework và đối chiếu kết quả đánh giá, ví dụ với benchmark thủ công.*

b), c) and d) are deployment test types that do not address an incorrect evaluation calculation.<br>
*b), c) và d) là dạng kiểm thử triển khai, không xử lý việc tính sai trong đánh giá.*

Nguồn: CT-AI v2.0, mục 7.1.1, 7.1.2

**Câu 40** · K2 · AI-7.1.2 · 1 điểm

**Đáp án: c** · K2 · AI-7.1.2

c) is correct: installability testing verifies that the MLS can be installed, configured and subsequently uninstalled across supported environments, including system dependencies such as GPU drivers and the execution of installation scripts.<br>
*c) đúng: installability testing kiểm MLS cài, cấu hình rồi gỡ được trên các môi trường hỗ trợ, gồm dependency như GPU driver và việc chạy script cài đặt.*

a) checks correct behavior across the range of deployment targets. b) checks the model after conversion to a deployment format. d) checks reverting to a previous stable state.<br>
*a) kiểm hành vi đúng trên các đích triển khai. b) kiểm model sau khi chuyển sang định dạng triển khai. d) kiểm việc quay về trạng thái ổn định trước đó.*

Nguồn: CT-AI v2.0, mục 7.1.2
