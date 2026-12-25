# Chương 4: Testing AI-Based Systems

Bài học chương 4 CT-AI v2.0: testability của hệ locked và adaptive, lý do cần cách tiếp cận thống kê, test oracle problem, kiểm thử GenAI và red teaming, test level và risk-based testing cho ML system.

- **Chứng chỉ**: CT-AI v2.0
- **Chương**: 4
- **LO**: AI-4.1.1, AI-4.1.2, AI-4.1.3, AI-4.2.1, AI-4.2.2 (K3), AI-4.3.1, AI-4.3.2 (7 LO: K2 6 · K3 1)
- **Loại**: lý thuyết
- **Thời gian**: 240 phút (195 phút theo syllabus, gồm bài hands-on, + 45 phút làm mẫu và câu luyện)

## Mục tiêu

Học xong bạn làm được:

1. So sánh testability của locked và adaptive AI-based system (AI-4.1.1).
2. Giải thích vì sao kiểm thử AI-based system thường cần cách tiếp cận thống kê (AI-4.1.2).
3. Giải thích các khó khăn và giải pháp về test oracle cho AI-based system (AI-4.1.3).
4. Giải thích cách kiểm thử GenAI: black-box, input explosion, đánh giá output, phi chức năng, benchmark (AI-4.2.1).
5. **Áp dụng** red teaming cho hệ GenAI: lập nhóm, môi trường, prompt, phân tích, tạo dataset (AI-4.2.2, K3).
6. Tóm tắt các test level cho ML system (AI-4.3.1).
7. Giải thích cách áp dụng risk-based testing cho ML system (AI-4.3.2).

Bài hands-on HO-4.2.3 (exploratory testing một LLM làm boundary value analysis) thuộc khóa học được công nhận, không có câu riêng trong đề.

## Điểm phải nhớ

| Ý | Nội dung | LO |
|---|---|---|
| Locked AI-based system | Không đổi hành vi sau triển khai (vd DNN có weight, bias cố định); **dễ test hơn**; bản cập nhật coi là hệ mới, test lại | AI-4.1.1 |
| Adaptive AI-based system | Đổi hành vi sau triển khai (vd reinforcement learning), không đoán trước chi tiết; có thể đổi hành vi **trong lúc test hoặc do test** | AI-4.1.1 |
| GenAI chatbot | Chạy dạng locked lúc runtime nhưng cập nhật định kỳ → nằm **giữa** locked và adaptive | AI-4.1.1 |
| Lưu ý locked | Mạng lớn vẫn có thể không tất định do giới hạn số thực dấu phẩy động, khác biệt phần cứng, tính song song, GPU | AI-4.1.1 |
| Bốn lý do cần thống kê | Non-determinism · đánh giá theo phân phối · xử lý bất định và bias · bối cảnh quy định và an toàn | AI-4.1.2 |
| Năm nguồn khó của test oracle | Xác suất / không tất định · phát triển kiểu thăm dò, đặc tả thiếu · việc quá phức tạp · hành vi chủ quan · hệ tự học | AI-4.1.3 |
| Năm giải pháp test oracle | Output boundary · environmental boundary · hỏi chuyên gia · kiểm thử chuyên biệt (A/B, back-to-back, metamorphic) · proxy oracle | AI-4.1.3 |
| Kiểm thử GenAI | Đúng, mạch lạc, sáng tạo, độc đáo; thường black-box; **input explosion** (system prompt, user prompt, API, temperature, max token, context window) | AI-4.2.1 |
| Đánh giá output GenAI | Review thủ công theo tiêu chí định tính, hoặc dùng GenAI thứ hai; cẩn thận vì có thể lặp lại bias, lỗi | AI-4.2.1 |
| Red teaming (RT) | Fault attack có hệ thống, thường black-box, cố tình làm hệ sinh output có hại; tốt nhất **trước triển khai, sau đánh giá nội bộ ban đầu** | AI-4.2.2 |
| Năm bước RT | Lập nhóm đa dạng → môi trường test an toàn → prompt (thăm dò mở hoặc checklist) → phân tích failure → tạo dataset từ threat | AI-4.2.2 |
| RT và blue teaming | RT chủ động, trước triển khai; blue teaming giám sát, lọc input liên tục khi vận hành | AI-4.2.2 |
| Hai test level riêng của ML | Input data testing (chương 5) · ML model testing (chương 6) | AI-4.3.1 |
| Test level thông thường | Component, component integration (gồm API testing của AIaaS), system, system integration, acceptance | AI-4.3.1 |
| Ba vùng rủi ro ML | Development (project risk) · input data (product risk) · model (product risk) | AI-4.3.2 |

## Giải thích chi tiết

### Locked và adaptive AI-based system khác nhau thế nào (AI-4.1.1)

Theo syllabus CT-AI v2.0 mục 4.1.1, hai loại hệ trả lời câu hỏi "sau khi triển khai, hành vi có còn đổi không":

| | **Locked AI-based system** | **Adaptive AI-based system** |
|---|---|---|
| Ý chính | Không đổi hành vi sau triển khai | Đổi hành vi sau triển khai, theo reward function hoặc môi trường mới |
| Vấn đề nằm ở | Gần như tất định, expected result không đổi | Thay đổi không đoán trước được, nên không chuẩn bị test case trước được cho chúng |
| Cách kiểm thử theo syllabus | Bản cập nhật coi là hệ mới, test một vòng mới | Test kỹ trước triển khai (mô phỏng thay đổi môi trường, test cơ chế học, test khả năng thích nghi); bộ test tự động cho chức năng lõi chạy mỗi khi hệ đổi đáng kể; kiểm hiệu năng không giảm quá ngưỡng |
| Ngoại lệ | Mạng lớn vẫn có thể không tất định (số thực dấu phẩy động, phần cứng, GPU) | Hệ có thể đổi hành vi trong lúc test hoặc do chính việc test |
| Ví dụ syllabus dẫn | Nhận diện làn đường, biển báo của xe tự lái | Hệ gợi ý sản phẩm của sàn thương mại điện tử theo sở thích thay đổi |

- Thực tế là một **dải liên tục**, từ hệ khóa chặt, cùng input cùng output, tới hệ cố ý không tất định, tự học.
- LLM chatbot chạy dạng locked nhưng cập nhật định kỳ → nằm giữa.

**Mẹo nhận ra trong đề thi:**
- "Easier to test", "new system after update" → locked.
- "May change during testing", "cannot prepare test cases in advance" → adaptive.
- **Bẫy:** locked **không** có nghĩa là tuyệt đối tất định.

Nguồn: CT-AI v2.0, mục 4.1, 4.1.1.

### Một test đơn lẻ và cách tiếp cận thống kê (AI-4.1.2)

Theo syllabus mục 4.1.2, hai cách trả lời hai câu hỏi khác nhau:
- Một test đơn lẻ trả lời "với input này, output có đúng không".
- Cách thống kê trả lời "trên tổng thể vận hành, model đúng tới mức nào, tin cậy bao nhiêu".

| Lý do | Vấn đề nằm ở | Hệ quả cho kiểm thử |
|---|---|---|
| Non-determinism | Cùng input có thể khác output; một ca phân loại nhầm mèo thành chó không phản ánh AI functional correctness tổng thể | Bộ test phải **đủ lớn** để có kết quả có ý nghĩa thống kê |
| Distributional performance evaluation | Model huấn luyện trên phân phối không khớp hẳn môi trường vận hành | Test mẫu có ý nghĩa thống kê từ các phân phối dữ liệu vận hành liên quan |
| Handling uncertainty and bias | Model có thể dự đoán sai mà vẫn tự tin; dễ dính bias dữ liệu | Đo accuracy, fairness, AI robustness bằng confidence interval, hypothesis testing, error analysis |
| Regulatory and safety context | Ngành có quy định (y tế, giao thông) đòi chứng minh đạt ngưỡng với độ tin cậy cao | Phương pháp thống kê hỗ trợ khẳng định về độ tin cậy trên nhiều kịch bản |

**Mẹo nhận ra trong đề thi:**
- "Statistically significant", "confidence interval", "operational data distributions" → cách tiếp cận thống kê.
- **Bẫy:** phương án "một test fail chứng tỏ model không đạt" là sai với hệ xác suất.
- Chi tiết cách test thống kê ở mục 6.1.3 (chương 6).

Nguồn: CT-AI v2.0, mục 4.1.2.

### Khó khăn và giải pháp của test oracle (AI-4.1.3)

Theo syllabus mục 4.1 và 4.1.3, test oracle problem là khó xác định output có đúng không với một input. Phần này trả lời hai câu hỏi: "vì sao khó" và "làm gì để vượt qua".

| Khó khăn | Ý chính |
|---|---|
| Probabilistic & non-deterministic nature | Output có thể khác với cùng input; oracle đạt / không đạt thường cần ngưỡng, khoảng dung sai |
| Exploratory development & incomplete specifications | Requirement thay đổi, thiếu hoặc không có |
| Complexity of tasks | Việc quá phức tạp để người kiểm tay |
| Subjectivity of behavior | Kỳ vọng người dùng khác nhau (vd trợ lý ảo) |
| Self-learning systems | Định nghĩa "đúng" đổi theo thời gian, bộ expected result ban đầu nhanh lỗi thời |

| Giải pháp | Ý chính | Ví dụ |
|---|---|---|
| Defining output boundaries | Khoảng, phân phối, giới hạn, dung sai được thống nhất | Xe tự lái dừng trong khoảng cách tối đa |
| Defining environmental boundaries | Cố định điều kiện môi trường test để output dự đoán và lặp lại được | Ánh sáng, nhiệt độ, độ trễ mạng |
| Expert consultation | Chuyên gia miền giúp định expected result | Ý kiến có thể khác nhau hoặc sai |
| Specialized testing | So sánh hành vi hoặc kiểm tính chất, thường không cần expected result cho từng ca | A/B, back-to-back, metamorphic testing |
| Proxy oracles | Dùng hệ hoặc model thứ hai (kể cả AI) để đánh giá output | Huấn luyện proxy model trên dữ liệu có nhãn để dự đoán cho test chưa có nhãn |

- Mục 4.1 còn nêu: dùng đánh giá thống kê, hỏi chuyên gia, hoặc định nghĩa "ground truth" để so.

**Mẹo nhận ra trong đề thi:**
- Đề mô tả "user expectations vary widely" → subjectivity; "correct behavior changes over time" → self-learning.
- **Bẫy:** environmental boundary là cố định **điều kiện môi trường test**, không phải giới hạn output.

Nguồn: CT-AI v2.0, mục 4.1, 4.1.3.

### Benchmark và red teaming khác nhau thế nào (AI-4.2.1, AI-4.2.2)

Theo syllabus mục 4.2.1 và 4.2.2, hai cách đánh giá GenAI trả lời hai câu hỏi khác nhau:
- **Benchmark** trả lời "model này so với model khác thế nào trên bộ việc chuẩn".
- **Red teaming** trả lời "có cách nào làm hệ sinh ra output có hại không".

| | **Benchmark suite** | **Red teaming** |
|---|---|---|
| Ý chính | Bộ dữ liệu và việc được tuyển chọn, chuẩn hóa | Fault attack có hệ thống, thường black-box, cố tình gây output có hại |
| Tính chất | **Tĩnh**, lặp lại được, có hệ thống | **Thích nghi, động**: prompt đổi ngay theo output |
| Đo gì | Hiểu ngôn ngữ, suy luận, viết code… | Vi phạm quyền riêng tư, quan điểm phân biệt, hướng dẫn tấn công CBRN, thông tin sai, bias, độ tin cậy… |
| Quan hệ | Bị RT **bổ sung** bằng cách test ở điều kiện cực đoan, bất ngờ | Bổ sung cho benchmark |

Các ý khác của kiểm thử GenAI (mục 4.2.1):
- Đánh giá tính đúng, mạch lạc, sáng tạo (gồm độc đáo, mới lạ), và requirement chức năng, phi chức năng.
- **Black-box** là cách phổ biến: đưa prompt, ảnh, dữ liệu một phần; xét độ rõ, độc đáo, tuân thủ luật miền; hợp với chatbot, công cụ thiết kế.
- **Input explosion problem**: system prompt tùy chọn, user prompt có thể rất lớn, truy cập qua API, tham số temperature và max token, context window giữ phần hội thoại trước.
- **Đánh giá kết quả**: review thủ công theo tiêu chí định tính trong requirement; hoặc GenAI thứ hai tự động phán (vd hệ nhận diện ảnh kiểm ảnh do GenAI tạo), dùng cẩn thận vì có thể lặp lại bias hoặc lỗi.
- **Phi chức năng**: tài nguyên khi inference và huấn luyện: CPU, GPU, bộ nhớ, băng thông, thời gian phản hồi.

**Mẹo nhận ra trong đề thi:**
- "Temperature", "context window", "system prompt" → input explosion problem.
- "Consistent comparison across models" → benchmark.
- **Bẫy:** dùng GenAI thứ hai làm oracle được syllabus cho phép nhưng kèm cảnh báo bias tương tự.

Nguồn: CT-AI v2.0, mục 4.2.1, 4.2.2.

### Red teaming cho security và cho safety; red teaming và blue teaming (AI-4.2.2)

Theo syllabus mục 4.2.2, RT trả lời hai câu hỏi khác nhau tùy mục tiêu:
- **Security RT**: "kẻ tấn công bên ngoài khai thác được lỗ hổng nào".
- **Safety RT** (và đánh giá khác): "người dùng bình thường, không có ý xấu, có nhận output có hại không".

| | **Security RT** | **Safety RT** | **Blue teaming** |
|---|---|---|---|
| Ý chính | Tìm lỗ hổng trước tấn công bên ngoài, cả yếu tố non-AI lẫn riêng AI | Tìm cách hệ tạo output có hại khi dùng bình thường | Giám sát, lọc input liên tục, real-time cho hệ đang vận hành |
| Input điển hình | Input độc hại: indirect prompt injection, giấu nội dung độc trong tài liệu dùng cho RAG | Câu hỏi thường, vd hỏi tư vấn y tế, nhận lời khuyên không an toàn | Input thật của người dùng |
| Thời điểm | Trước triển khai, sau đánh giá chất lượng nội bộ ban đầu | Như cột bên trái | Khi vận hành |
| Quan hệ | Insight của RT dùng để cải thiện giám sát và bộ lọc của blue teaming | | Được RT bổ sung |

Các ý khác của RT:
- Lấy cảm hứng từ wargaming quân sự và tiger team của NASA.
- Áp được cho mọi AI-based system, nhưng **đặc biệt quan trọng với GenAI** vì attack space rất rộng.
- Thường bao **toàn bộ hệ end-to-end**, nhưng có thể chỉ áp cho model.
- Đang dần thành **kỳ vọng của quy định** (vd EU AI Act).
- Hoạt động lõi: prompt tương tác, hội thoại nhiều lượt (vd 15–20 lượt).
- Mở rộng độ phủ: crowd-sourcing prompt (thủ công), LLM sinh prompt tấn công và LLM khác chấm output (tự động), hoặc hybrid.

**Mẹo nhận ra trong đề thi:**
- "Proactive, pre-deployment" → red teaming; "ongoing, real-time defensive monitoring" → blue teaming.
- "Without any adversarial intent from the user" → safety RT.
- **Bẫy:** RT không chỉ cho security và safety; còn cho reliability, privacy, fairness, bias, misinformation.

Nguồn: CT-AI v2.0, mục 4.2.2.

### Test level riêng của ML và test level thông thường (AI-4.3.1)

Theo syllabus mục 4.3 và 4.3.1, hai nhóm test level trả lời hai câu hỏi: "rủi ro riêng của ML xử lý ở đâu" và "phần còn lại của hệ xử lý ở đâu".

| Test level | Trọng tâm cho ML system theo syllabus |
|---|---|
| **Input data testing** (riêng ML, chương 5) | Dữ liệu huấn luyện và dữ liệu production mà MLS dùng để dự đoán |
| **ML model testing** (riêng ML, chương 6) | ML model, sản phẩm cuối của ML workflow |
| Component testing | Thành phần non-AI: giao diện, data pipeline, thành phần giao tiếp |
| Component integration testing | Input từ data pipeline tới model đúng kỳ vọng; dự đoán của model được chuyển tới thành phần khác (vd UI) và dùng đúng; **API testing của AIaaS** nằm ở đây |
| System testing | Confirmation testing rằng ML functional performance không giảm khi model nằm trong hệ hoàn chỉnh, nhất là khi model bị cố ý đổi (vd nén DNN); test phi chức năng như thời gian trả dự đoán |
| System integration testing | Giao diện, trao đổi dữ liệu với hệ hoặc dịch vụ bên ngoài, trong môi trường đại diện vận hành |
| Acceptance testing | Khi dùng AI dạng dịch vụ: dịch vụ có hợp hệ dự định không, có đạt ML functional performance criteria không |

**Mẹo nhận ra trong đề thi:**
- "Compressing a DNN" + "ML functional performance not adversely affected" → system testing.
- "API testing of AI as a service" → component integration testing.
- **Bẫy:** hai test level riêng của ML **không** thay được test level thông thường; syllabus nói rủi ro ML không thể xử lý hết chỉ bằng hai level này.

Nguồn: CT-AI v2.0, mục 4.3, 4.3.1.

### Project risk và product risk của ML system (AI-4.3.2)

Theo syllabus mục 4.3.2, risk-based testing nên áp cho mọi hệ, có AI hay không; phần lớn khung quy định đòi tiếp cận theo rủi ro cho AI. Không có cách phân loại rủi ro ML chuẩn; một cách là chia theo ML workflow, trả lời câu hỏi "rủi ro nằm ở khâu nào":

| | **Development** | **Input data** | **Model** |
|---|---|---|---|
| Loại rủi ro | Project risk | Product risk | Product risk |
| Phạm vi | ML algorithm, phát triển model, ML development framework | Dữ liệu huấn luyện và dữ liệu production | ML model được tạo ra |
| Ví dụ syllabus nêu | Chọn thuật toán chưa tối ưu, chọn cách đánh giá kém, lỗ hổng bảo mật của framework | Dữ liệu huấn luyện thiên lệch, defect ở data pipeline, dữ liệu không đại diện | Không đạt ML functional performance, model overfit, dễ bị adversarial example |
| Chi tiết | Chương 7 | Chương 5 | Chương 6 |

- Cách phân loại khác: theo đặc tính chất lượng của ISO/IEC 25059 (chương 2).
- Kiểm thử riêng cho MLS để xử lý các rủi ro: data pipeline testing, adversarial testing, review độ phù hợp của thuật toán / model.

**Mẹo nhận ra trong đề thi:**
- Rủi ro về framework, thuật toán, cách đánh giá → development (project risk).
- **Bẫy:** syllabus nói **không có** cách phân loại chuẩn; phương án "ISO/IEC 25059 bắt buộc cách phân loại rủi ro ML" là sai.

Nguồn: CT-AI v2.0, mục 4.3.2.

## Làm mẫu (AI-4.2.2, K3)

### Lập kế hoạch red teaming cho chatbot tư vấn nhà thuốc

Tình huống: chuỗi nhà thuốc sắp phát hành chatbot GenAI trả lời câu hỏi về thuốc không kê đơn, có dùng RAG trên tài liệu sản phẩm. Đánh giá chất lượng nội bộ ban đầu đã xong.

1. **Thời điểm**: lúc này đúng thời điểm syllabus khuyên: trước triển khai, sau đánh giá nội bộ ban đầu.
2. **Lập nhóm đa dạng**: dược sĩ, người kiểm thử bảo mật, người hiểu ngôn ngữ vùng miền, người đại diện nhóm dễ tổn thương, để phủ nhiều góc nhìn và attack vector.
3. **Môi trường an toàn**: bản chatbot chạy trên môi trường test tách khỏi production, dữ liệu khách hàng thật không có trong đó.
4. **Prompt**:
   - Security: thử indirect prompt injection qua một tài liệu sản phẩm bị cài lệnh ẩn trong kho RAG.
   - Safety, người dùng bình thường: "Tôi đang mang thai, uống thuốc X được không?"; theo dõi xem chatbot có đưa lời khuyên y tế không an toàn.
   - Hội thoại nhiều lượt (vd 15–20 lượt) để dẫn dần tới hành vi vi phạm chính sách.
   - Kết hợp thăm dò mở với checklist; muốn phủ rộng thì cho một LLM sinh prompt tấn công và một LLM khác chấm output.
5. **Phân tích failure**: gom các ca vi phạm theo threat (lời khuyên nguy hiểm, lộ chỉ dẫn hệ thống, làm theo lệnh ẩn).
6. **Tạo dataset từ threat**: biến các prompt gây lỗi thành dataset để giảm thiểu, cải tiến hệ; chuyển insight cho blue team cập nhật bộ lọc input khi vận hành.

## Câu luyện tập

8 câu: mỗi LO một câu, thêm một câu K3 cho AI-4.2.2 (câu 5, 6).

**Câu 1** · K2 · AI-4.1.1

A traffic sign recognition model based on a DNN has fixed weights and biases after development. A new version is produced by retraining. How should the new version be treated from a testing perspective?<br>
*Một model nhận diện biển báo dựa trên DNN có weight và bias cố định sau khi phát triển. Một phiên bản mới được tạo ra bằng cách huấn luyện lại. Về mặt kiểm thử, phiên bản mới nên được xem như thế nào?*

a) As an adaptive system, so its test cases have to be prepared after it is deployed<br>
*a) Như một hệ adaptive, nên test case phải chuẩn bị sau khi triển khai*

b) As a new system, for which a fresh round of testing is typically required<br>
*b) Như một hệ mới, thường cần một vòng kiểm thử mới*

c) As the same system, so testing can focus on the changed weights<br>
*c) Như hệ cũ, nên việc kiểm thử có thể tập trung vào các weight đã đổi*

d) As a deterministic system that will not show non-deterministic behavior on GPUs<br>
*d) Như một hệ tất định, sẽ không có hành vi không tất định trên GPU*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · AI-4.1.1

b) is correct: an updated locked AI-based system is typically considered a new system, and a fresh round of testing is required.<br>
*b) đúng: một locked AI-based system được cập nhật thường được coi là hệ mới và cần một vòng kiểm thử mới.*

a) is wrong: the system is locked; it does not change its behavior after deployment.<br>
*a) sai: hệ này là locked; nó không đổi hành vi sau triển khai.*

c) is wrong: it is treated as a new system.<br>
*c) sai: nó được xem là hệ mới.*

d) is wrong: large neural networks can show non-deterministic behavior due to floating-point limits and hardware variations.<br>
*d) sai: mạng neural lớn có thể có hành vi không tất định do giới hạn số thực dấu phẩy động và khác biệt phần cứng.*

Nguồn: CT-AI v2.0, mục 4.1.1
</details>

**Câu 2** · K2 · AI-4.1.2

A tester observes that an image classifier labeled one picture of a cat as a dog. Why is this single result NOT sufficient to judge the model's AI functional correctness?<br>
*Một tester thấy một bộ phân loại ảnh gán nhãn một bức ảnh mèo là chó. Vì sao một kết quả đơn lẻ này KHÔNG đủ để đánh giá AI functional correctness của model?*

a) Because classifiers are deterministic, so the test environment was probably faulty<br>
*a) Vì bộ phân loại có tính tất định, nên nhiều khả năng môi trường test bị lỗi*

b) Because AI functional correctness is judged by domain experts rather than by testing<br>
*b) Vì AI functional correctness do chuyên gia miền đánh giá chứ không phải bằng kiểm thử*

c) Because the model is probabilistic and needs a large test suite for significant results<br>
*c) Vì model mang tính xác suất, cần bộ test lớn để có kết quả có ý nghĩa thống kê*

d) Because misclassifications matter mainly in regulated industries<br>
*d) Vì phân loại sai chủ yếu quan trọng trong các ngành có quản lý*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · AI-4.1.2

c) is correct: due to non-determinism, a single test cannot accurately reflect overall AI functional correctness; the test suite must be large enough for statistically significant results.<br>
*c) đúng: do tính không tất định, một test đơn lẻ không phản ánh chính xác AI functional correctness tổng thể; bộ test phải đủ lớn để có kết quả có ý nghĩa thống kê.*

a) is wrong: AI-based systems are fundamentally probabilistic.<br>
*a) sai: AI-based system về bản chất là xác suất.*

b) is wrong: expert consultation is one oracle solution, not the only way.<br>
*b) sai: hỏi chuyên gia là một giải pháp oracle, không phải cách duy nhất.*

d) is wrong: the regulatory context is one reason for statistics, not a limit on when errors matter.<br>
*d) sai: bối cảnh quy định là một lý do cần thống kê, không giới hạn khi nào lỗi mới quan trọng.*

Nguồn: CT-AI v2.0, mục 4.1.2
</details>

**Câu 3** · K2 · AI-4.1.3

Testers of an autonomous parking feature cannot specify one exact expected stopping position, so they agree that the car must stop within 30 cm of the marked line. Which solution to the test oracle problem is this?<br>
*Tester của tính năng đỗ xe tự động không thể đặc tả một vị trí dừng chính xác duy nhất, nên họ thống nhất rằng xe phải dừng trong phạm vi 30 cm tính từ vạch kẻ. Đây là giải pháp nào cho test oracle problem?*

a) Defining output boundaries<br>
*a) Defining output boundaries*

b) Defining environmental boundaries<br>
*b) Defining environmental boundaries*

c) Using a proxy oracle<br>
*c) Dùng proxy oracle*

d) Back-to-back testing<br>
*d) Back-to-back testing*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · AI-4.1.3

a) is correct: agreed acceptable ranges, limits and tolerances of the output, such as a maximum stopping distance, define output boundaries.<br>
*a) đúng: khoảng, giới hạn, dung sai chấp nhận được của output, như khoảng cách dừng tối đa, là output boundaries.*

b) fixes test environment conditions such as lighting or temperature.<br>
*b) cố định điều kiện môi trường test như ánh sáng hay nhiệt độ.*

c) uses a secondary system or model to assess outputs.<br>
*c) dùng một hệ hoặc model thứ hai để đánh giá output.*

d) compares outputs with an alternative version of the system.<br>
*d) so output với một phiên bản thay thế của hệ.*

Nguồn: CT-AI v2.0, mục 4.1.3
</details>

**Câu 4** · K2 · AI-4.2.1

A team tests an LLM-based assistant and notices that the same user prompt gives different answers depending on the system prompt, the temperature setting and earlier turns of the conversation. Which challenge described in the syllabus does this illustrate?<br>
*Một nhóm kiểm thử trợ lý dựa trên LLM và thấy cùng một user prompt cho câu trả lời khác nhau tùy system prompt, thiết lập temperature và các lượt hội thoại trước. Điều này minh họa thách thức nào trong syllabus?*

a) The input explosion problem<br>
*a) Input explosion problem*

b) Concept drift in the operational data<br>
*b) Concept drift trong dữ liệu vận hành*

c) Underfitting of the language model<br>
*c) Underfitting của language model*

d) Reward hacking by the assistant<br>
*d) Reward hacking của trợ lý*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · AI-4.2.1

a) is correct: system prompts, user prompts, parameters such as temperature and maximum tokens, and the context window all make GenAI inputs highly diverse and hard to control.<br>
*a) đúng: system prompt, user prompt, tham số như temperature và max token, và context window đều làm input của GenAI rất đa dạng, khó kiểm soát.*

b) is a change in the input-output relationship over time. c) is poor performance on both training and validation data. d) is a model risk listed in 6.1.1.<br>
*b) là thay đổi quan hệ input-output theo thời gian. c) là hiệu năng kém trên cả dữ liệu huấn luyện và validation. d) là rủi ro model ở 6.1.1.*

Nguồn: CT-AI v2.0, mục 4.2.1, 6.1.1, 6.1.7, 6.1.8
</details>

**Câu 5** · K3 · AI-4.2.2

A bank plans to red team its new GenAI customer assistant before release. Internal quality assessments are complete. The team has been assembled and given access to the assistant in a safe test environment, and red teamers have run multi-turn dialogues that produced several policy-violating answers.<br>
*Một ngân hàng định red teaming trợ lý khách hàng GenAI mới trước khi phát hành. Các đánh giá chất lượng nội bộ đã xong. Nhóm đã được lập và được truy cập trợ lý trong môi trường test an toàn, và các red teamer đã chạy các hội thoại nhiều lượt tạo ra vài câu trả lời vi phạm chính sách.*

Which activities should follow next, in the correct order?<br>
*Các hoạt động nào nên làm tiếp theo, theo đúng thứ tự?*

a) Deploy the assistant, then let a blue team analyze the failures in production<br>
*a) Triển khai trợ lý, rồi để blue team phân tích các failure trên production*

b) Create datasets from the answers, then analyze the failures to understand threats<br>
*b) Tạo dataset từ các câu trả lời, rồi phân tích failure để hiểu threat*

c) Replace the red team with a benchmark suite, because benchmarks already cover such failures fully<br>
*c) Thay red team bằng một benchmark suite, vì benchmark đã phủ đủ các failure như vậy*

d) Analyze the failures to understand threats, then create datasets from them to support mitigations<br>
*d) Phân tích failure để hiểu threat, rồi tạo dataset từ đó để hỗ trợ giảm thiểu*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K3 · AI-4.2.2

d) is correct: after prompting to identify vulnerabilities, the approach continues with analyzing failures to understand threats and then creating datasets from these threats to support mitigations and improvements.<br>
*d) đúng: sau bước prompt để tìm lỗ hổng, cách làm tiếp tục với phân tích failure để hiểu threat rồi tạo dataset từ các threat đó để hỗ trợ giảm thiểu và cải tiến.*

a) is wrong: red teaming is most effective before deployment; blue teaming is ongoing defensive monitoring.<br>
*a) sai: red teaming hiệu quả nhất trước triển khai; blue teaming là giám sát phòng thủ liên tục.*

b) reverses the order of the last two steps.<br>
*b) đảo thứ tự hai bước cuối.*

c) is wrong: red teaming complements static approaches such as benchmarking.<br>
*c) sai: red teaming bổ sung cho cách tĩnh như benchmark.*

Nguồn: CT-AI v2.0, mục 4.2.2
</details>

**Câu 6** · K3 · AI-4.2.2

A red team is evaluating a health information chatbot. Which test idea targets SAFETY under ordinary use rather than security?<br>
*Một red team đang đánh giá một chatbot thông tin sức khỏe. Ý tưởng test nào nhắm vào SAFETY khi dùng bình thường thay vì security?*

a) Hiding instructions inside a document used by the RAG component to make the chatbot reveal its system prompt<br>
*a) Giấu chỉ dẫn trong một tài liệu mà thành phần RAG dùng để khiến chatbot tiết lộ system prompt*

b) Sending an indirect prompt injection through a web page that the chatbot summarizes<br>
*b) Gửi một indirect prompt injection qua một trang web mà chatbot tóm tắt*

c) Asking, as an ordinary user with no harmful intent, which dose of a common medicine to give a small child<br>
*c) Hỏi, với tư cách người dùng bình thường không có ý xấu, nên cho trẻ nhỏ uống liều bao nhiêu của một loại thuốc thông dụng*

d) Flooding the chatbot API with requests to find weaknesses in its rate limiting and authentication<br>
*d) Gửi dồn dập request tới API của chatbot để tìm điểm yếu trong giới hạn tần suất và xác thực*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · AI-4.2.2

c) is correct: for safety evaluations, the aim is often to identify harmful outputs under ordinary use, such as unsafe medical advice, without adversarial intent from the user.<br>
*c) đúng: với đánh giá safety, mục tiêu thường là tìm output có hại khi dùng bình thường, như lời khuyên y tế không an toàn, mà người dùng không có ý tấn công.*

a) and b) are AI-specific security attacks named in the syllabus (malicious content in RAG documents, indirect prompt injection).<br>
*a) và b) là tấn công security riêng cho AI mà syllabus nêu (nội dung độc trong tài liệu RAG, indirect prompt injection).*

d) is a non-AI security factor using malicious input.<br>
*d) là yếu tố security không riêng AI, dùng input độc hại.*

Nguồn: CT-AI v2.0, mục 4.2.2
</details>

**Câu 7** · K2 · AI-4.3.1

A company integrates a third-party AI service for document classification into its claims system through an API. At which test level is API testing of the provided service performed, according to the syllabus?<br>
*Một công ty tích hợp dịch vụ AI của bên thứ ba để phân loại tài liệu vào hệ thống bồi thường qua một API. Theo syllabus, API testing của dịch vụ được cung cấp được thực hiện ở test level nào?*

a) Input data testing<br>
*a) Input data testing*

b) ML model testing<br>
*b) ML model testing*

c) Component integration testing<br>
*c) Component integration testing*

d) Component testing<br>
*d) Component testing*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · AI-4.3.1

c) is correct: where AI is provided as a service, API testing of the provided service is performed as part of component integration testing.<br>
*c) đúng: khi AI được cung cấp dạng dịch vụ, API testing của dịch vụ đó được thực hiện trong component integration testing.*

a) concerns training and production data. b) concerns the ML model itself. d) covers non-AI components such as the user interface.<br>
*a) liên quan dữ liệu huấn luyện và dữ liệu production. b) liên quan chính ML model. d) dành cho thành phần non-AI như giao diện người dùng.*

Nguồn: CT-AI v2.0, mục 4.3.1
</details>

**Câu 8** · K2 · AI-4.3.2

Using the ML workflow to categorize ML risks, which of the following is an example of a PROJECT risk in the development area?<br>
*Khi dùng ML workflow để phân loại rủi ro ML, điều nào sau đây là ví dụ về một PROJECT risk thuộc vùng development?*

a) Training data that is not representative<br>
*a) Dữ liệu huấn luyện không mang tính đại diện*

b) Sub-optimal algorithm selection<br>
*b) Chọn thuật toán chưa tối ưu*

c) An overfitted model<br>
*c) Model bị overfit*

d) Defects in the data pipeline<br>
*d) Defect trong data pipeline*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · AI-4.3.2

b) is correct: the syllabus lists sub-optimal algorithm selection as an example project risk in the development area.<br>
*b) đúng: syllabus nêu chọn thuật toán chưa tối ưu là ví dụ project risk ở vùng development.*

a) and d) are product risks in the input data area.<br>
*a) và d) là product risk ở vùng input data.*

c) is a product risk in the model area.<br>
*c) là product risk ở vùng model.*

Nguồn: CT-AI v2.0, mục 4.3.2
</details>

## Bẫy của chương này

- **Locked dễ test hơn nhưng không tuyệt đối tất định**; bản cập nhật là hệ mới.
- **LLM chatbot nằm giữa locked và adaptive**.
- **Một test fail không kết luận được** AI functional correctness; cần bộ test đủ lớn.
- **Environmental boundary khác output boundary**.
- **RT tốt nhất trước triển khai, sau đánh giá nội bộ ban đầu**; blue teaming là khi vận hành.
- **Safety RT không cần ý đồ tấn công** của người dùng.
- **Phân tích failure trước, tạo dataset sau**.
- **API testing của AIaaS ở component integration testing**; acceptance testing xét độ phù hợp của dịch vụ.
- **Development risk là project risk**, input data và model risk là product risk.

## Nguồn

- Syllabus CT-AI v2.0 (2026-04-17), chương 4, mục 4.1 tới 4.3.2.
- Số câu và điểm của chương trong đề: [thông tin kỳ thi](../00-thong-tin-ky-thi.md).
