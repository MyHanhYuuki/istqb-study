# Chương 3: Machine Learning

Bài học chương 3 CT-AI v2.0: các dạng ML, ML workflow, pretrained model / fine-tuning / RAG, chuẩn bị dữ liệu, ba tập dữ liệu, tính ML functional performance metric từ confusion matrix, cấu trúc deep neural network và coverage cho neural network.

- **Chứng chỉ**: CT-AI v2.0
- **Chương**: 3
- **LO**: AI-3.1.1, AI-3.1.2, AI-3.1.4, AI-3.2.1, AI-3.2.3, AI-3.3.1 (K3), AI-3.4.1, AI-3.4.3 (8 LO: K2 7 · K3 1)
- **Loại**: lý thuyết
- **Thời gian**: 420 phút (375 phút theo syllabus, gồm các bài hands-on, + 45 phút làm mẫu và câu luyện)

## Mục tiêu

Học xong bạn làm được:

1. Phân biệt supervised (classification, ML regression), unsupervised (clustering, association) và reinforcement learning (AI-3.1.1).
2. Tóm tắt các bước của ML workflow và chỗ kiểm thử nằm trong đó (AI-3.1.2).
3. Tóm tắt cách dùng pretrained model, fine-tuning và RAG, kèm rủi ro kế thừa (AI-3.1.4).
4. Giải thích các hoạt động chuẩn bị dữ liệu: data acquisition, data preprocessing, feature engineering, EDA (AI-3.2.1).
5. So sánh vai trò của training, validation, test dataset; hiểu k-fold cross-validation (AI-3.2.3).
6. **Tính** accuracy, precision, recall, F1-score từ confusion matrix và chọn metric hợp tình huống (AI-3.3.1, K3).
7. Giải thích cấu trúc và cách hoạt động của deep neural network (AI-3.4.1).
8. Mô tả neuron coverage, k-multisection neuron coverage và neuron boundary coverage (AI-3.4.3).

Các bài hands-on HO-3.1.3, HO-3.2.2, HO-3.3.2, HO-3.3.3, HO-3.4.2 thuộc khóa học được công nhận, không có câu hỏi riêng trong đề.

## Điểm phải nhớ

| Ý | Nội dung | LO |
|---|---|---|
| Supervised learning | Dữ liệu **có nhãn**; classification (lớp định sẵn) và ML regression (giá trị số liên tục) | AI-3.1.1 |
| ML regression | **Không** phải regression của các syllabus ISTQB khác (lỗi do sửa đổi) | AI-3.1.1 |
| Unsupervised learning | Dữ liệu **không nhãn**; clustering (gom nhóm giống nhau) và association (quan hệ giữa thuộc tính) | AI-3.1.1 |
| Reinforcement learning | Agent học qua tương tác với môi trường, nhận reward / penalty; khó ở dựng môi trường, thiết kế reward function | AI-3.1.1 |
| ML workflow | Understand objectives → select framework → select & build algorithm → prepare & test data → train → evaluate → tune → test → deploy → use → monitor & tune; thực tế lặp | AI-3.1.2 |
| Model generation | Train + evaluate + tune; evaluate dùng **validation dataset** | AI-3.1.2 |
| Test the model | Dùng **test dataset độc lập**; kết quả kém hẳn evaluation thì quay lại model generation hoặc prepare data | AI-3.1.2 |
| Hyperparameter | Model hyperparameter: cấu trúc (số lớp, độ sâu cây); algorithm hyperparameter: điều khiển huấn luyện (số vòng lặp) | AI-3.1.2 |
| Fine-tuning | Huấn luyện thêm pretrained model cho việc mới; cần ít dữ liệu hơn; hiệu quả khi việc mới **giống** việc gốc | AI-3.1.4 |
| RAG | Đưa tài liệu liên quan vào prompt; **không đổi pretrained model** | AI-3.1.4 |
| Rủi ro kế thừa | Bias và lỗ hổng của pretrained model thường mang sang model mới → phải kiểm thử | AI-3.1.4 |
| Data preparation | Data acquisition, data preprocessing, feature engineering; EDA chạy song song; tốn công nhất trong workflow | AI-3.2.1 |
| Ba tập dữ liệu | Training: huấn luyện · validation: đánh giá rồi tune · test (holdout): kiểm thử model đã tune | AI-3.2.3 |
| k-fold cross-validation | Ít dữ liệu: giữ một holdout test nhỏ, phần còn lại chia k fold, mỗi fold làm validation một lần; k thường 5 hoặc 10 | AI-3.2.3 |
| Công thức | Accuracy = (TP+TN)/tổng · Precision = TP/(TP+FP) · Recall = TP/(TP+FN) · F1 = 2·P·R/(P+R) | AI-3.3.1 |
| Neuron | Activation = activation function( tổng có trọng số các activation lớp trước + bias của neuron ) | AI-3.4.1 |
| Huấn luyện mạng | Output so với kết quả đúng → loss truyền ngược để chỉnh weight và bias; mỗi lượt qua cả tập huấn luyện là một epoch | AI-3.4.1 |
| Coverage cho neural network | Neuron coverage (vượt ngưỡng) · kMNC (chia dải output thành k đoạn) · NBC (vượt max hoặc dưới min đạt được lúc huấn luyện) | AI-3.4.3 |

## Giải thích chi tiết

### Supervised, unsupervised và reinforcement learning khác nhau thế nào (AI-3.1.1)

Theo syllabus CT-AI v2.0 mục 3.1.1, ba dạng ML trả lời câu hỏi "model học từ đâu":

| | **Supervised** | **Unsupervised** | **Reinforcement** |
|---|---|---|---|
| Ý chính | Học ánh xạ input → nhãn từ dữ liệu có nhãn | Tự tìm pattern, cấu trúc trong dữ liệu không nhãn | Agent học qua tương tác với môi trường, nhận reward hoặc penalty |
| Vấn đề nằm ở | Cần nhãn đúng (xem label correctness, chương 5) | Không có output đúng để so | Dựng môi trường, thiết kế reward function, chọn chiến lược |
| Hai nhánh / ứng dụng | Classification (spam / không spam); ML regression (đoán tuổi, giá cổ phiếu) | Clustering (phân khúc khách hàng); association (mẫu mua hàng để gợi ý) | Robot, xe tự hành, hệ thích nghi như chatbot |
| Lưu ý | ML regression khác "regression" trong kiểm thử | Gom input giống nhau theo đặc trưng chung | Học từ trải nghiệm, không từ dataset |

**Ví dụ để phân biệt:**
- Dự đoán số ngày giao hàng của đơn (số liên tục) → supervised, ML regression.
- Gắn nhãn email "khiếu nại / hỏi giá / khác" từ dữ liệu đã gán nhãn → supervised, classification.
- Chia 1 triệu khách thành nhóm theo hành vi khi chưa có nhóm nào định sẵn → unsupervised, clustering.
- "Ai mua bỉm thường mua thêm khăn ướt" → unsupervised, association.
- Robot kho học đường đi, được thưởng khi lấy hàng nhanh → reinforcement.

**Mẹo nhận ra trong đề thi:**
- "Labeled" → supervised; "unlabeled, groups" → unsupervised; "reward, penalty, agent" → reinforcement.
- "Continuous numerical value" → ML regression; "predefined classes" → classification.
- **Bẫy:** đề dùng chữ "regression" trong ngữ cảnh ML là bài toán dự đoán số, không phải regression testing.

Nguồn: CT-AI v2.0, mục 3.1.1.

### Evaluate the model và test the model khác nhau thế nào (AI-3.1.2)

Theo syllabus mục 3.1.2, hai bước nghe giống nhau nhưng trả lời hai câu hỏi khác nhau:
- **Evaluate**: "model này nên chỉnh thế nào cho tốt hơn" (thuộc model generation).
- **Test**: "model đã chỉnh xong có đạt acceptance criteria không".

| | **Evaluate the model** | **Test the model** |
|---|---|---|
| Ý chính | Đo model theo ML functional performance metric đã thống nhất, kết quả dùng để tune | Xác nhận model đạt ML functional performance criteria đã thống nhất |
| Dữ liệu | **Validation dataset** | **Test dataset độc lập** |
| Sau đó | Tune: chỉnh model hyperparameter và algorithm hyperparameter rồi huấn luyện lại | So với kết quả evaluation; kém hẳn thì quay lại model generation, thậm chí prepare & test data |
| Ai làm | Data scientist | Thường data engineer / data scientist; tester đủ hiểu miền và có quyền truy cập cũng làm được |
| Lưu ý | Thường tạo nhiều model với thuật toán khác nhau (random forest, SVM, neural network) rồi chọn tốt nhất | Có thể kèm test phi chức năng, vd thời gian dự đoán |

Các bước còn lại cần nhớ:
- **Understand the objectives**: thống nhất mục đích, định nghĩa acceptance criteria (gồm ML functional performance metric).
- **Select a framework**, **select & build the algorithm**: dựa trên mục tiêu, acceptance criteria, dữ liệu có sẵn.
- **Prepare & test data**: data acquisition, preprocessing, feature engineering, có thể kèm EDA; dữ liệu phải đại diện cho dữ liệu vận hành; kiểm thử dữ liệu và các bước chuẩn bị tự động (chương 5).
- **Deploy**: model được re-engineer cùng data pipeline cho nền tảng đích (embedded, cloud qua web API), rồi **kiểm thử lại** acceptance criteria.
- **Use**: tích hợp vào hệ lớn; dự đoán batch theo lịch hoặc real-time.
- **Monitor & tune**: theo dõi drift (6.1.7); model mới so với model cũ bằng A/B testing (6.1.9).
- Workflow **không** gồm việc tích hợp model với phần non-ML; khi model nằm trong hệ lớn, cần integration, system, acceptance testing.

**Mẹo nhận ra trong đề thi:**
- "Number of layers", "depth of decision tree" → model hyperparameter; "number of iterations" → algorithm hyperparameter.
- **Bẫy:** đề hỏi tập dữ liệu nào dùng cho evaluation / tuning → validation, **không** phải test dataset.

Nguồn: CT-AI v2.0, mục 3.1.2.

### Fine-tuning và RAG khác nhau thế nào (AI-3.1.4)

Theo syllabus mục 3.1.4, cả hai đều tránh huấn luyện từ đầu (tốn kém, lâu), nhưng trả lời hai câu hỏi khác nhau:
- **Fine-tuning**: "sửa model để nó làm được việc mới".
- **RAG**: "đưa thêm tài liệu cho model mà không sửa model".

| | **Fine-tuning** | **RAG** |
|---|---|---|
| Ý chính | Huấn luyện thêm pretrained neural network bằng dữ liệu của việc mới | Biến nguồn dữ liệu riêng thành dạng tìm kiếm được, ghép tài liệu liên quan vào prompt nâng cao |
| Có đổi model không | Có: toàn mạng, vài lớp (thường gần output) hoặc thêm lớp | **Không** đổi pretrained model |
| Khi nào hiệu quả | Việc mới **giống** việc gốc (mèo → chó tốt; mèo → giọng nói kém) | Khi cần thông tin cụ thể cho việc, giúp câu trả lời chính xác hơn |
| Lưu ý | Cần ít dữ liệu và công huấn luyện hơn làm từ đầu; đánh giá rồi tune tiếp tới khi đạt criteria | Kẻ tấn công có thể giấu nội dung độc trong tài liệu dùng cho RAG (4.2.2) |

- Có thể dùng **cả hai** cùng lúc.
- Bias và lỗ hổng của pretrained model thường **đi theo** model mới → kiểm thử để chắc model chạy ổn định và công bằng ở việc mới.

**Ví dụ để phân biệt:**
- Ngân hàng nạp bộ quy định nội bộ vào kho tìm kiếm để chatbot trích ra khi trả lời → RAG.
- Ngân hàng huấn luyện thêm LLM bằng 5.000 cặp câu hỏi - trả lời đã duyệt → fine-tuning.

**Mẹo nhận ra trong đề thi:**
- "No change is made to the pretrained model", "enhanced prompt" → RAG.
- "Additional training", "layers near the output" → fine-tuning.
- **Bẫy:** phương án nói fine-tuning "loại bỏ bias của pretrained model" là sai.

Nguồn: CT-AI v2.0, mục 3.1.4.

### Data acquisition, data preprocessing và feature engineering (AI-3.2.1)

Theo syllabus mục 3.2.1, ba hoạt động trả lời ba câu hỏi: "lấy dữ liệu gì, từ đâu", "làm dữ liệu sạch và dùng được thế nào", "đưa đặc trưng nào vào model".

| | **Data acquisition** | **Data preprocessing** | **Feature engineering** |
|---|---|---|---|
| Ý chính | Xác định loại dữ liệu, thu thập, gán nhãn | Làm sạch, biến đổi, tăng cường, lấy mẫu | Chọn và trích đặc trưng |
| Việc cụ thể | Loại: số, phân loại, ảnh, văn bản…; nguồn: database, API, sensor real-time; gán nhãn cho supervised, kiểm độ chính xác và nhất quán | Bỏ defect, trùng lặp, outlier; điền giá trị thiếu (mean, median, mode); ẩn danh dữ liệu cá nhân; đổi định dạng, scaling, normalizing; augmentation, thêm adversarial example, tạo dữ liệu tổng hợp; lấy tập con để giảm thời gian, chi phí | Chọn đặc trưng theo đóng góp vào hiệu năng model; trích tập con đặc trưng có thông tin, không thừa để giảm thời gian, chi phí |

- **EDA** chạy song song: tìm xu hướng, pattern, bất thường; vẽ biểu đồ.
- Chuẩn bị dữ liệu thường lặp, hay làm tay; có thể đổi thứ tự hoặc bỏ bớt bước.
- Dữ liệu vận hành phải khớp đặc điểm dữ liệu huấn luyện (phân phối, dải giá trị); bước chuẩn bị ở production có thể chỉnh cho hiệu quả.

**Mẹo nhận ra trong đề thi:**
- "Imputing missing values", "removing duplicates", "anonymizing", "normalizing", "augmenting" → preprocessing.
- "Labeling", "gathering from sensors/APIs" → acquisition.
- "Selecting/extracting features" → feature engineering.
- **Bẫy:** thêm adversarial example để tăng robustness thuộc **preprocessing** (augmentation), không phải feature engineering.

Nguồn: CT-AI v2.0, mục 3.2, 3.2.1.

### Training, validation và test dataset (AI-3.2.3)

Theo syllabus mục 3.2.3, ba tập dữ liệu tương đương (vd chọn ngẫu nhiên từ một tập đại diện) trả lời ba câu hỏi: "model học từ đâu", "chỉnh model dựa vào đâu", "chấm model cuối cùng bằng gì".

| | **Training dataset** | **Validation dataset** | **Test dataset (holdout)** |
|---|---|---|---|
| Ý chính | Huấn luyện model | Đánh giá rồi tune model | Kiểm thử model đã tune |
| Khi ít dữ liệu | Gộp với validation thành một pool cho k-fold cross-validation | Mỗi fold làm validation đúng một lần | Giữ một holdout nhỏ nếu được; chấm **một lần** cho đánh giá không thiên lệch |
| Lưu ý | Chia ba khi ít dữ liệu dễ gây underfitting | Metric của các fold được lấy trung bình | Không có holdout thì trung bình cross-validation **lạc quan thiên lệch**, không dùng làm ước lượng không thiên lệch |

- Lượng dữ liệu cho mỗi tập (khi dồi dào) tùy: độ phức tạp model dự kiến, thuật toán, tài nguyên (RAM, ổ đĩa, tính toán, băng thông, thời gian), độ tin cậy mong muốn.
- k-fold: huấn luyện trên k-1 fold, validate trên fold còn lại, lặp k lần; thường dùng stratified sampling, nhất là khi dữ liệu mất cân bằng hoặc ít. Sau khi chọn hyperparameter, huấn luyện model cuối trên cả pool.
- Phương pháp khác: leave-one-out (k = số mẫu), bootstrap.

**Mẹo nhận ra trong đề thi:**
- "Holdout" = test dataset.
- **Bẫy:** model cuối sau cross-validation huấn luyện trên **toàn bộ pool training + validation**, không chỉ trên một fold.

Nguồn: CT-AI v2.0, mục 3.2.3.

### Precision và recall khác nhau thế nào (AI-3.3.1)

Theo syllabus mục 3.3.1, hai metric trả lời hai câu hỏi khác nhau:
- **Precision**: "khi model nói **positive**, tin được bao nhiêu" → mẫu số là mọi **dự đoán** positive (TP + FP).
- **Recall** (sensitivity): "trong các ca **thật sự** positive, model bắt được bao nhiêu" → mẫu số là mọi ca **thực tế** positive (TP + FN).

| | **Accuracy** | **Precision** | **Recall** | **F1-score** |
|---|---|---|---|---|
| Công thức | (TP+TN) / (TP+TN+FP+FN) × 100 % | TP / (TP+FP) × 100 % | TP / (TP+FN) × 100 % | 2 × P × R / (P + R) |
| Đo gì | Tỷ lệ phân loại đúng trên tất cả | Độ tin cậy của dự đoán positive | Mức không bỏ sót positive | Trung bình điều hòa của P và R, 0–100 |
| Nghĩa của giá trị cao theo syllabus | Nhiều phân loại đúng | Tin được dự đoán positive | Ít bỏ sót positive | Cả precision và recall đều cao, FP và FN ít ảnh hưởng |

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** chọn precision khi false positive đắt (chặn nhầm email quan trọng), chọn recall khi false negative đắt (bỏ sót ca bệnh, bỏ sót gian lận), chọn F1 khi cần cân bằng cả hai; accuracy chỉ dễ đọc khi các lớp khá cân bằng.

- Confusion matrix có thể trình bày khác (đổi chỗ predicted và actual), nhưng luôn có đủ TP, TN, FP, FN: **đọc nhãn trục trước khi tính**.

**Mẹo nhận ra trong đề thi:**
- "How sure about positive predictions" → precision; "no positives will be missed" → recall.
- **Bẫy:** syllabus nói confusion matrix có thể đổi chỗ predicted và actual; người vội dễ lấy nhầm FP thành FN.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** với dữ liệu mất cân bằng (vd 1 % gian lận), model đoán "không gian lận" cho mọi ca vẫn có accuracy 99 % nhưng recall 0 %; luôn xem recall và precision cạnh accuracy.

Nguồn: CT-AI v2.0, mục 3.3, 3.3.1.

### Cấu trúc và cách hoạt động của deep neural network (AI-3.4.1)

Theo syllabus mục 3.4 và 3.4.1, phần này trả lời hai câu hỏi: "mạng được ghép thế nào" và "mạng học thế nào".

| | **Cấu trúc** | **Cách học** |
|---|---|---|
| Ý chính | Input layer (nhận input, vd pixel) → hidden layer (neuron / node) → output layer (kết quả, vd xác suất là ảnh mèo) | Weight và bias khởi tạo nhỏ ngẫu nhiên (bias đôi khi bằng 0); dữ liệu chạy qua mạng tạo output |
| Vấn đề nằm ở | Mỗi neuron (trừ lớp input) tính activation = activation function phi tuyến của (tổng có trọng số activation lớp trước + bias) | Output so với kết quả đúng → **loss** truyền ngược để chỉnh weight và bias |
| Lưu ý syllabus nêu | Fully connected: mỗi neuron nối tới mọi neuron lớp sau; số neuron mỗi lớp có thể khác nhau; **bias này không phải bias ở 5.1.2** | Mỗi lượt qua toàn bộ tập huấn luyện là một **epoch**; dừng khi output đủ tốt |
| Nguồn gốc | Single-layer perceptron: một lớp, phân loại nhị phân bài toán tách được tuyến tính (vd spam) | Fully connected network coi như multi-layer perceptron |

**Mẹo nhận ra trong đề thi:**
- "Weighted sum plus bias, passed through an activation function" → cách tính activation value.
- **Bẫy:** "bias" của neuron là tham số số học, không liên quan tới thiên lệch / không công bằng.
- **Bẫy:** perceptron một lớp chỉ giải bài toán **tách được tuyến tính**.

Nguồn: CT-AI v2.0, mục 3.4, 3.4.1.

### Neuron coverage, kMNC và NBC khác nhau thế nào (AI-3.4.3)

Theo syllabus mục 3.4.3, neural network không có đường code tường minh để đo statement hay branch coverage, nên có coverage riêng. Ba loại trả lời ba câu hỏi khác nhau về output của neuron khi chạy test:

| | **Neuron coverage** | **k-multisection neuron coverage (kMNC)** | **Neuron boundary coverage (NBC)** |
|---|---|---|---|
| Ý chính | Tỷ lệ neuron có output **vượt một ngưỡng** khi test | Chia dải output có thể của mỗi neuron thành **k đoạn**; tỷ lệ đoạn được kích hoạt | Tỷ lệ neuron có output **trên max hoặc dưới min đã đạt lúc huấn luyện** |
| Câu hỏi | Neuron có "bật" không | Neuron bật tới những mức nào trong dải bình thường | Test có đẩy neuron ra ngoài vùng đã thấy lúc huấn luyện không |

- **Lợi ích**: chỉ ra phần mạng chưa được test (có thể giấu defect, hành vi chưa học), giúp thiết kế thêm input.
- **Giới hạn**: công cụ thương mại còn ít; coverage cao **không** bảo đảm mạng tổng quát hóa tốt; mạng có thể học tương quan giả và kích hoạt "đúng vì lý do sai" → cần thêm adversarial testing, metamorphic testing.

**Mẹo nhận ra trong đề thi:**
- "Maximum/minimum achieved in training" → NBC.
- "Divided into k sections" → kMNC.
- **Bẫy:** phương án "đạt 100 % neuron coverage chứng tỏ model tổng quát hóa tốt" là sai.

Nguồn: CT-AI v2.0, mục 3.4.3.

## Làm mẫu (AI-3.3.1, K3)

### Bài 1: tính đủ bốn metric

Model phát hiện giao dịch gian lận chạy trên 1.000 giao dịch có nhãn thật. Kết quả: 120 giao dịch thật sự gian lận, model bắt đúng 80 trong số đó; model gắn cờ gian lận tổng cộng 100 giao dịch.

1. Positive = gian lận. TP = 80 (gian lận, gắn cờ đúng).
2. FP = số gắn cờ − TP = 100 − 80 = 20.
3. FN = số gian lận thật − TP = 120 − 80 = 40.
4. TN = 1.000 − 80 − 20 − 40 = 860.
5. Accuracy = (80 + 860) / 1.000 = **94 %**.
6. Precision = 80 / (80 + 20) = **80 %**.
7. Recall = 80 / (80 + 40) ≈ **66,7 %**.
8. F1 = 2 × 0,8 × 0,667 / (0,8 + 0,667) ≈ **72,7**.

Nhận xét: accuracy 94 % trông đẹp, nhưng model bỏ sót 1/3 ca gian lận; nếu acceptance criteria đặt trên recall thì model chưa đạt.

### Bài 2: confusion matrix bị đổi trục

| | **Actual: defect** | **Actual: no defect** |
|---|---|---|
| **Predicted: no defect** | 15 | 270 |
| **Predicted: defect** | 45 | 20 |

1. Đọc nhãn: hàng là predicted, cột là actual, nhưng hàng "defect" nằm **dưới**.
2. Positive = defect. TP = predicted defect và actual defect = 45. FP = predicted defect, actual không = 20. FN = predicted không, actual defect = 15. TN = 270.
3. Precision = 45 / 65 ≈ **69,2 %**; recall = 45 / 60 = **75 %**; accuracy = 315 / 350 = **90 %**.
4. Bẫy: lấy ô góc trên trái (15) làm TP theo thói quen sẽ ra kết quả sai.

## Câu luyện tập

8 câu, mỗi LO một câu; câu 6 là K3 (2 điểm khi thi thật).

**Câu 1** · K2 · AI-3.1.1

An online shop wants to discover groups of customers with similar purchasing behavior. No predefined groups exist. Which form of machine learning is MOST suitable?<br>
*Một cửa hàng trực tuyến muốn tìm ra các nhóm khách hàng có hành vi mua hàng giống nhau. Chưa có nhóm nào được định nghĩa sẵn. Dạng machine learning nào PHÙ HỢP NHẤT?*

a) Supervised learning using classification<br>
*a) Supervised learning dùng classification*

b) Supervised learning using ML regression<br>
*b) Supervised learning dùng ML regression*

c) Unsupervised learning using clustering<br>
*c) Unsupervised learning dùng clustering*

d) Reinforcement learning using a reward function<br>
*d) Reinforcement learning dùng reward function*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · AI-3.1.1

c) is correct: clustering groups data points by similarity from unlabeled data, for example customer segmentation.<br>
*c) đúng: clustering gom các điểm dữ liệu theo mức giống nhau từ dữ liệu không nhãn, ví dụ phân khúc khách hàng.*

a) and b) need labeled data; there are no predefined groups.<br>
*a) và b) cần dữ liệu có nhãn; ở đây không có nhóm định sẵn.*

d) learns from interaction with an environment through rewards and penalties.<br>
*d) học qua tương tác với môi trường bằng reward và penalty.*

Nguồn: CT-AI v2.0, mục 3.1.1
</details>

**Câu 2** · K2 · AI-3.1.2

In the ML workflow, the accuracy of a tuned model on the independent test dataset is much lower than the accuracy measured during evaluation. What is the MOST appropriate next step according to the syllabus?<br>
*Trong ML workflow, accuracy của model đã tune trên test dataset độc lập thấp hơn nhiều so với accuracy đo lúc evaluation. Theo syllabus, bước tiếp theo PHÙ HỢP NHẤT là gì?*

a) Deploy the model, because evaluation results are more reliable than test results<br>
*a) Triển khai model, vì kết quả evaluation đáng tin hơn kết quả test*

b) Add the test dataset to the validation dataset and repeat the evaluation<br>
*b) Gộp test dataset vào validation dataset rồi đánh giá lại*

c) Return to the model generation activities, or even to data preparation<br>
*c) Quay lại model generation, hoặc cả bước chuẩn bị dữ liệu*

d) Lower the acceptance criteria to match the measured test accuracy<br>
*d) Hạ acceptance criteria cho khớp với accuracy đo được khi test*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · AI-3.1.2

c) is correct: if test performance is significantly lower than during evaluation, it may be necessary to return to model generation or even to prepare & test data.<br>
*c) đúng: nếu hiệu năng khi test thấp hơn đáng kể so với lúc evaluation, có thể phải quay lại model generation hoặc cả bước prepare & test data.*

a) is wrong: the test is what verifies the agreed criteria.<br>
*a) sai: chính bước test mới xác nhận criteria đã thống nhất.*

b) is wrong: it destroys the independence of the test dataset.<br>
*b) sai: làm mất tính độc lập của test dataset.*

d) is wrong: acceptance criteria are agreed with stakeholders, not adjusted to results.<br>
*d) sai: acceptance criteria được thống nhất với các bên liên quan, không chỉnh theo kết quả.*

Nguồn: CT-AI v2.0, mục 3.1.2, 3.2.3
</details>

**Câu 3** · K2 · AI-3.1.4

A company connects its internal policy documents to an LLM so that relevant passages are added to each prompt. Which statement about this approach is correct?<br>
*Một công ty kết nối tài liệu chính sách nội bộ với một LLM để các đoạn liên quan được thêm vào mỗi prompt. Phát biểu nào về cách làm này là đúng?*

a) It is fine-tuning, because the LLM's layers near the output are retrained<br>
*a) Đó là fine-tuning, vì các lớp gần output của LLM được huấn luyện lại*

b) It is RAG: the pretrained model itself is not changed, only the information given to it<br>
*b) Đây là RAG: bản thân pretrained model không bị thay đổi, chỉ thông tin đưa cho nó thay đổi*

c) It is RAG, and it removes the bias inherited from the pretrained model<br>
*c) Đây là RAG, và nó loại bỏ bias thừa hưởng từ pretrained model*

d) It is fine-tuning, which needs more training data than training from scratch<br>
*d) Đó là fine-tuning, cách cần nhiều dữ liệu huấn luyện hơn huấn luyện từ đầu*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · AI-3.1.4

b) is correct: RAG incorporates relevant documents into an enhanced prompt; no change is made to the pretrained model.<br>
*b) đúng: RAG đưa tài liệu liên quan vào prompt nâng cao; pretrained model không bị thay đổi.*

a) and d) are wrong: no retraining happens here, and fine-tuning needs much less data than training from scratch.<br>
*a) và d) sai: ở đây không huấn luyện lại, và fine-tuning cần ít dữ liệu hơn nhiều so với huấn luyện từ đầu.*

c) is wrong: biases of the pretrained model typically carry over, so testing is still needed.<br>
*c) sai: bias của pretrained model thường được mang sang, nên vẫn cần kiểm thử.*

Nguồn: CT-AI v2.0, mục 3.1.4
</details>

**Câu 4** · K2 · AI-3.2.1

During data preparation, a team replaces missing ages with the median age and removes duplicate records. Which data preparation activity are they performing?<br>
*Trong lúc chuẩn bị dữ liệu, một nhóm thay các tuổi bị thiếu bằng trung vị và xóa bản ghi trùng lặp. Họ đang làm hoạt động chuẩn bị dữ liệu nào?*

a) Data acquisition<br>
*a) Data acquisition*

b) Feature engineering<br>
*b) Feature engineering*

c) Exploratory data analysis<br>
*c) Exploratory data analysis*

d) Data preprocessing<br>
*d) Data preprocessing*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · AI-3.2.1

d) is correct: cleaning data, including removing duplicates and imputing missing values (mean, median, mode), is part of data preprocessing.<br>
*d) đúng: làm sạch dữ liệu, gồm xóa trùng lặp và điền giá trị thiếu (mean, median, mode), thuộc data preprocessing.*

a) covers identifying data types, gathering data and labeling.<br>
*a) gồm xác định loại dữ liệu, thu thập và gán nhãn.*

b) covers selecting and extracting features.<br>
*b) gồm chọn và trích đặc trưng.*

c) gives insights into data (trends, anomalies, plots) but does not change it.<br>
*c) cho cái nhìn về dữ liệu (xu hướng, bất thường, biểu đồ) nhưng không sửa dữ liệu.*

Nguồn: CT-AI v2.0, mục 3.2.1
</details>

**Câu 5** · K2 · AI-3.2.3

A team has very little labeled data. Which approach does the syllabus describe for developing the model while still obtaining an unbiased final performance estimate?<br>
*Một nhóm có rất ít dữ liệu có nhãn. Syllabus mô tả cách nào để phát triển model mà vẫn có ước lượng hiệu năng cuối cùng không thiên lệch?*

a) Use the full dataset for training and report the training accuracy<br>
*a) Dùng toàn bộ dataset để huấn luyện và báo cáo accuracy trên tập huấn luyện*

b) Keep a small hold-out test set, use k-fold cross-validation on the rest, test the final model once on it<br>
*b) Giữ một hold-out test set nhỏ, k-fold cross-validation phần còn lại, kiểm thử model cuối một lần trên đó*

c) Use k-fold cross-validation on the whole dataset and treat the average as an unbiased estimate<br>
*c) Dùng k-fold cross-validation trên toàn bộ dataset và coi giá trị trung bình là ước lượng không thiên lệch*

d) Split the data into three equal parts so that the datasets always stay equivalent and no risk of underfitting remains<br>
*d) Chia dữ liệu thành ba phần bằng nhau để các tập luôn tương đương và không còn rủi ro underfitting nào*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · AI-3.2.3

b) is correct: this is the strategy the syllabus describes for limited data.<br>
*b) đúng: đây là chiến lược syllabus mô tả khi dữ liệu ít.*

a) is wrong: training accuracy does not show generalization.<br>
*a) sai: accuracy trên tập huấn luyện không cho thấy khả năng tổng quát hóa.*

c) is wrong: without a hold-out test set the average cross-validation result is optimistically biased.<br>
*c) sai: không có hold-out test set thì trung bình cross-validation thiên lệch lạc quan.*

d) is wrong: a three-way split with limited data can leave too little training data and increases the risk of underfitting.<br>
*d) sai: chia ba khi dữ liệu ít có thể khiến dữ liệu huấn luyện quá ít và tăng rủi ro underfitting.*

Nguồn: CT-AI v2.0, mục 3.2.3
</details>

**Câu 6** · K3 · AI-3.3.1

A spam filter is tested with 500 emails, of which 100 are actually spam. The filter marks 90 emails as spam, and 72 of these are actually spam.<br>
*Một bộ lọc spam được kiểm thử với 500 email, trong đó 100 email thật sự là spam. Bộ lọc đánh dấu 90 email là spam, và 72 email trong số đó thật sự là spam.*

Taking "spam" as the positive class, which statement is correct?<br>
*Lấy "spam" làm lớp positive, phát biểu nào là đúng?*

a) Precision is 72% and recall is 80%<br>
*a) Precision là 72 % và recall là 80 %*

b) Accuracy is 90.8% and recall is 72%<br>
*b) Accuracy là 90,8 % và recall là 72 %*

c) Accuracy is 85.6% and precision is 80%<br>
*c) Accuracy là 85,6 % và precision là 80 %*

d) Precision is 80% and F1-score is 72<br>
*d) Precision là 80 % và F1-score là 72*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · AI-3.3.1

TP = 72, FP = 90 − 72 = 18, FN = 100 − 72 = 28, TN = 500 − 72 − 18 − 28 = 382.<br>
*TP = 72, FP = 90 − 72 = 18, FN = 100 − 72 = 28, TN = 500 − 72 − 18 − 28 = 382.*

Accuracy = (72 + 382) / 500 = 90.8%; precision = 72 / 90 = 80%; recall = 72 / 100 = 72%; F1 = 2 × 0.8 × 0.72 / 1.52 ≈ 75.8.<br>
*Accuracy = (72 + 382) / 500 = 90,8 %; precision = 72 / 90 = 80 %; recall = 72 / 100 = 72 %; F1 = 2 × 0,8 × 0,72 / 1,52 ≈ 75,8.*

b) is correct. a) swaps precision and recall. c) has the wrong accuracy. d) has the wrong F1-score.<br>
*b) đúng. a) tráo precision và recall. c) sai accuracy. d) sai F1-score.*

Nguồn: CT-AI v2.0, mục 3.3.1
</details>

**Câu 7** · K2 · AI-3.4.1

How does a neuron in a hidden layer of a deep neural network calculate its activation value?<br>
*Một neuron ở hidden layer của deep neural network tính activation value như thế nào?*

a) It applies an activation function to the weighted sum of the previous layer's activations plus its own bias<br>
*a) Áp activation function lên tổng có trọng số của các activation lớp trước cộng với bias của chính nó*

b) It counts how many neurons in the previous layer exceed a threshold<br>
*b) Đếm số neuron ở lớp trước vượt một ngưỡng*

c) It copies the highest activation value from the previous layer and multiplies it by a random training weight that changes in each epoch<br>
*c) Chép activation value lớn nhất của lớp trước rồi nhân với một weight huấn luyện ngẫu nhiên thay đổi sau mỗi epoch*

d) It compares its output with the correct label and adjusts its bias to reduce unfairness<br>
*d) So output của nó với nhãn đúng rồi chỉnh bias để giảm sự không công bằng*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · AI-3.4.1

a) is correct: the weighted sum of connected activations plus the neuron's bias is passed through a non-linear activation function.<br>
*a) đúng: tổng có trọng số của các activation được nối tới cộng bias của neuron được đưa qua activation function phi tuyến.*

b) resembles the idea of neuron coverage, not the activation calculation.<br>
*b) giống ý của neuron coverage, không phải cách tính activation.*

c) is not how activation is calculated.<br>
*c) không phải cách tính activation.*

d) mixes the training step (loss fed back) with bias in the fairness sense; the neuron bias is unrelated to bias in 5.1.2.<br>
*d) trộn bước huấn luyện (loss truyền ngược) với bias theo nghĩa công bằng; bias của neuron không liên quan tới bias ở 5.1.2.*

Nguồn: CT-AI v2.0, mục 3.4.1
</details>

**Câu 8** · K2 · AI-3.4.3

A tester measures the proportion of neurons whose output during testing goes above the maximum or below the minimum value observed during training. Which coverage measure is this?<br>
*Một tester đo tỷ lệ neuron có output khi test vượt trên giá trị lớn nhất hoặc dưới giá trị nhỏ nhất đã ghi nhận lúc huấn luyện. Đây là thước đo coverage nào?*

a) Neuron coverage<br>
*a) Neuron coverage*

b) k-multisection neuron coverage<br>
*b) k-multisection neuron coverage*

c) Neuron boundary coverage<br>
*c) Neuron boundary coverage*

d) Branch coverage<br>
*d) Branch coverage*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · AI-3.4.3

c) is correct: neuron boundary coverage measures neurons whose output exceeds the training maximum or falls below the training minimum.<br>
*c) đúng: neuron boundary coverage đo các neuron có output vượt max hoặc dưới min đạt được lúc huấn luyện.*

a) uses a specified threshold. b) divides each neuron's output range into k sections. d) is a code coverage measure; neural networks have no explicitly coded paths.<br>
*a) dùng một ngưỡng định sẵn. b) chia dải output của mỗi neuron thành k đoạn. d) là coverage của code; neural network không có đường code tường minh.*

Nguồn: CT-AI v2.0, mục 3.4.3
</details>

## Bẫy của chương này

- **ML regression không phải regression testing**.
- **Evaluate dùng validation dataset, test dùng test dataset độc lập**; đừng trộn hai tập.
- **RAG không đổi model**, fine-tuning có; cả hai đều mang theo bias của pretrained model.
- **Augmentation và thêm adversarial example thuộc preprocessing**.
- **Không có holdout thì kết quả cross-validation lạc quan thiên lệch**.
- **Đọc nhãn trục confusion matrix trước khi tính**; precision chia cho cột / hàng "predicted positive", recall chia cho "actual positive".
- **Bias của neuron khác bias công bằng** (5.1.2).
- **Coverage cao không bảo đảm tổng quát hóa**: mạng có thể đúng vì lý do sai.

## Nguồn

- Syllabus CT-AI v2.0 (2026-04-17), chương 3, mục 3.1.1 tới 3.4.3; số phút theo phần "How this Syllabus is Organized".
- Số câu và điểm của chương trong đề: [thông tin kỳ thi](../00-thong-tin-ky-thi.md).
