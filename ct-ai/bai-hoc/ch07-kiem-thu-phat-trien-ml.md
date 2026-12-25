# Chương 7: Machine Learning Development Testing

Bài học chương 7 CT-AI v2.0: rủi ro do công cụ phát triển ML, lựa chọn cấu hình và cơ chế triển khai gây ra, cùng các dạng kiểm thử khi triển khai ML system.

- **Chứng chỉ**: CT-AI v2.0
- **Chương**: 7
- **LO**: AI-7.1.1, AI-7.1.2 (2 LO, đều K2)
- **Loại**: lý thuyết
- **Thời gian**: 50 phút (30 phút theo syllabus + 20 phút câu luyện)

## Mục tiêu

Học xong bạn làm được:

1. Cho ví dụ cách kiểm thử dùng để giảm rủi ro của khâu phát triển ML: framework, thuật toán, hyperparameter, cách đánh giá, triển khai (AI-7.1.1).
2. Giải thích các dạng kiểm thử triển khai ML system: installability, rollback, canary, shadow, model conversion, cross-device, API testing (AI-7.1.2).

## Điểm phải nhớ

| Ý | Nội dung | LO |
|---|---|---|
| Phạm vi chương | Rủi ro từ **công cụ phát triển ML, lựa chọn cấu hình, cơ chế triển khai**, không phải từ chính ML model | AI-7.1 |
| API dùng sai / không đúng ý | API testing | AI-7.1.1 |
| Chọn framework / thuật toán chưa tối ưu | Framework suitability review · algorithm suitability review, A/B testing | AI-7.1.1 |
| Cài đặt hoặc build framework lỗi | Smoke testing | AI-7.1.1 |
| Framework đánh giá sai | Review code đánh giá của framework; đối chiếu kết quả với benchmark thủ công | AI-7.1.1 |
| Defect trong thư viện, cài đặt thuật toán lỗi | ML functional performance testing, back-to-back testing | AI-7.1.1 |
| Chia dữ liệu train / validation / test lỗi | Data allocation review | AI-7.1.1 |
| Model triển khai không hơn model hiện tại | **Shadow testing** | AI-7.1.1 |
| Installability testing | Cài, cấu hình, gỡ trên mọi môi trường hỗ trợ; dependency (vd GPU driver), tương thích framework, script cài | AI-7.1.2 |
| Rollback testing | Quay về trạng thái ổn định trước đó sau khi triển khai lỗi; chỉ model hoặc cả hệ (gồm data pipeline); **làm trước khi triển khai** | AI-7.1.2 |
| Canary testing | Phát hành model mới cho **một phần nhỏ** lưu lượng thật (vd 5 % người dùng), theo dõi metric real-time trước khi phát hành toàn bộ | AI-7.1.2 |
| Shadow testing | Chạy model mới **song song** với model production, cùng request, **không ảnh hưởng phản hồi thật** | AI-7.1.2 |
| Model conversion testing | Sau khi đổi từ định dạng huấn luyện sang định dạng triển khai, model vẫn giữ accuracy, hành vi, hiệu quả vận hành | AI-7.1.2 |
| Cross-device testing | Chạy đúng trên mọi đích triển khai: mobile, edge, cloud server | AI-7.1.2 |
| API testing | Giao diện rõ ràng, theo chuẩn; xử lý input / output, thông báo lỗi, luồng tích hợp với hệ ngoài | AI-7.1.2 |

## Giải thích chi tiết

### Rủi ro phát triển ML và cách giảm thiểu (AI-7.1.1)

Theo syllabus CT-AI v2.0 mục 7.1.1, bảng rủi ro trả lời hai câu hỏi: "khâu phát triển có thể hỏng ở đâu" và "dùng loại kiểm thử nào". Bảng đầy đủ (gom theo nhóm):

| Nhóm | Rủi ro (ví dụ syllabus nêu) | Cách giảm thiểu |
|---|---|---|
| Framework | Dùng sai API của thư viện / framework (vd TensorFlow, PyTorch) | API testing (7.1.2) |
| Framework | Chọn framework chưa tối ưu | Framework suitability review |
| Framework | Vấn đề trong thuật toán, model, framework gây bất công có hệ thống | Testing for bias (5.1.2) |
| Framework | Cài đặt hoặc build framework lỗi | Smoke testing |
| Framework | Framework cài đặt phần đánh giá sai | Review code đánh giá của framework; đối chiếu kết quả (vd với benchmark thủ công) |
| Framework | Framework chậm | Performance testing |
| Framework | Framework khó dùng | Usability testing |
| Framework | Defect trong thư viện mà framework dùng; cài đặt thuật toán lỗi | ML functional performance testing (6.1.3), back-to-back testing (6.1.10) |
| Framework | Lỗ hổng bảo mật của framework | Security testing |
| Framework | Tài liệu người dùng của framework kém | Framework documentation review |
| Thuật toán, cấu hình | Chọn thuật toán chưa tối ưu | Algorithm suitability review, A/B testing |
| Thuật toán, cấu hình | Chọn hyperparameter chưa tối ưu (cấu trúc mạng, learning rate) | ML functional performance testing, A/B testing |
| Đánh giá | Chia dữ liệu vào training, validation, test lỗi | Data allocation review |
| Đánh giá | Chọn cách đánh giá kém (vd k-fold cross-validation) | ML functional performance testing |
| Đánh giá | Hiểu sai kết quả do bản chất ngẫu nhiên của quá trình học | ML functional performance testing |
| Triển khai | Defect khi triển khai (vd khi tạo bản sửa đổi cho nền tảng đích) | Smoke testing, ML functional performance testing, A/B testing |
| Triển khai | Model triển khai không tương thích môi trường vận hành | Smoke testing, MLS deployment testing (7.1.2) |
| Triển khai | Model triển khai không hơn model hiện tại | Shadow testing (7.1.2) |

**Mẹo nhận ra trong đề thi:**
- Rủi ro chữ "selection" (framework, algorithm) → "suitability review".
- "Defective installation or build" → smoke testing.
- "Allocation of data" → data allocation review.
- **Bẫy:** "Không hơn model hiện tại" được ghép với **shadow testing**, không phải canary.

Nguồn: CT-AI v2.0, mục 7.1, 7.1.1.

### Canary testing và shadow testing khác nhau thế nào (AI-7.1.2)

Theo syllabus mục 7.1.2, cả hai dùng dữ liệu thật trước khi phát hành toàn bộ, nhưng trả lời hai câu hỏi khác nhau:
- **Canary**: "một nhóm nhỏ người dùng thật dùng model mới có ổn không".
- **Shadow**: "model mới xử lý đúng các request thật thế nào, khi chưa ai nhận kết quả của nó".

| | **Canary testing** | **Shadow testing** |
|---|---|---|
| Ý chính | Phát hành model cập nhật cho **một phần nhỏ** lưu lượng production (vd 5 % người dùng) | Chạy model mới **song song real-time** với model production, cùng request gửi tới cả hai |
| Người dùng có nhận kết quả của model mới không | **Có**, với nhóm nhỏ đó | **Không**: không ảnh hưởng phản hồi thật |
| Theo dõi gì | Metric real-time: latency, accuracy, error rate để phát hiện regression trước khi phát hành toàn bộ | So model mới và cũ trên dữ liệu thật trong môi trường kiểm soát, rủi ro thấp; phát hiện regression hiệu năng, data drift |

**Ví dụ để phân biệt:**
- Ứng dụng giao đồ ăn cho 5 % đơn dùng model ước tính thời gian giao mới, khách thấy con số mới → canary.
- Mọi đơn gửi tới cả model cũ và mới, khách chỉ thấy con số của model cũ, đội so kết quả trong log → shadow.

**Mẹo nhận ra trong đề thi:**
- "Small subset of production traffic", "5 % of users" → canary.
- "Parallel", "without affecting live responses" → shadow.

Nguồn: CT-AI v2.0, mục 7.1.2.

### Installability, rollback, model conversion, cross-device và API testing (AI-7.1.2)

Theo syllabus mục 7.1.2, mỗi dạng còn lại trả lời một câu hỏi riêng về triển khai MLS lên môi trường đích (cloud, edge, mobile):

| Dạng kiểm thử | Câu hỏi | Ý chính theo syllabus |
|---|---|---|
| Installability testing | Có cài, cấu hình, gỡ được không | Mọi môi trường hỗ trợ; dependency (GPU driver), tương thích framework, chạy được script cài |
| Rollback testing | Có quay lại được bản ổn định không | Sau triển khai suy giảm hoặc lỗi; có thể chỉ model hoặc cả hệ (gồm data pipeline); **phải làm trước khi triển khai** để xác nhận sẵn sàng rollback |
| Model conversion testing | Đổi định dạng có làm hỏng model không | Sau khi chuyển từ định dạng huấn luyện sang định dạng triển khai: giữ accuracy dự đoán chấp nhận được, hành vi nhất quán, hiệu quả vận hành (tốc độ inference, bộ nhớ) |
| Cross-device testing | Chạy đúng trên mọi đích không | Từ mobile, edge tới cloud server |
| API testing | Giao diện có đúng chuẩn không | Giao diện rõ ràng, theo chuẩn; xử lý input / output, thông báo lỗi, luồng tích hợp với data feed, client, pipeline |

**Mẹo nhận ra trong đề thi:**
- "Revert to a previously stable state" → rollback; nhớ thời điểm: **trước** triển khai.
- "Original training format to a deployment format" → model conversion.
- **Bẫy:** model conversion khác cross-device: một bên kiểm việc **đổi định dạng**, một bên kiểm **nhiều loại thiết bị đích**.

Nguồn: CT-AI v2.0, mục 7.1.2.

## Câu luyện tập

5 câu: 2 câu AI-7.1.1, 3 câu AI-7.1.2 (đều K2).

**Câu 1** · K2 · AI-7.1.1

After installing an ML development framework on a new build server, the team wants a quick check that the installation and build are not defective before running full tests. Which test approach does the syllabus map to this risk?<br>
*Sau khi cài một ML development framework lên máy build mới, nhóm muốn kiểm nhanh rằng việc cài đặt và build không lỗi trước khi chạy test đầy đủ. Syllabus ghép rủi ro này với cách kiểm thử nào?*

a) Smoke testing<br>
*a) Smoke testing*

b) Shadow testing<br>
*b) Shadow testing*

c) Usability testing<br>
*c) Usability testing*

d) Data allocation review<br>
*d) Data allocation review*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · AI-7.1.1

a) is correct: defective framework installation or build is mitigated by smoke testing.<br>
*a) đúng: rủi ro cài đặt hoặc build framework lỗi được giảm bằng smoke testing.*

b) addresses a deployed model that is no improvement over the current model. c) addresses poor usability of the framework. d) addresses defective allocation of data to datasets.<br>
*b) xử lý rủi ro model triển khai không hơn model hiện tại. c) xử lý framework khó dùng. d) xử lý việc chia dữ liệu vào các tập bị lỗi.*

Nguồn: CT-AI v2.0, mục 7.1.1
</details>

**Câu 2** · K2 · AI-7.1.1

A team is concerned that it has chosen an unsuitable ML algorithm for its problem. Which pair of test approaches does the syllabus list for this risk?<br>
*Một nhóm lo đã chọn một ML algorithm không phù hợp với bài toán. Syllabus liệt kê cặp cách kiểm thử nào cho rủi ro này?*

a) Rollback testing and canary testing<br>
*a) Rollback testing và canary testing*

b) Label correctness testing and expert review<br>
*b) Label correctness testing và expert review*

c) Algorithm suitability review and A/B testing<br>
*c) Algorithm suitability review và A/B testing*

d) Installability testing and cross-device testing<br>
*d) Installability testing và cross-device testing*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · AI-7.1.1

c) is correct: sub-optimal algorithm selection is mitigated by algorithm suitability review and A/B testing.<br>
*c) đúng: chọn thuật toán chưa tối ưu được giảm bằng algorithm suitability review và A/B testing.*

a) and d) are deployment test types (7.1.2). b) addresses label defects (5.1.6).<br>
*a) và d) là dạng kiểm thử triển khai (7.1.2). b) xử lý defect của nhãn (5.1.6).*

Nguồn: CT-AI v2.0, mục 7.1.1, 7.1.2, 5.1.6
</details>

**Câu 3** · K2 · AI-7.1.2

A new recommendation model receives a copy of every live request in parallel with the current production model. Only the production model's responses are returned to users, and the outputs of both are compared. Which type of deployment testing is this?<br>
*Một model gợi ý mới nhận bản sao của mọi request thật, song song với model production hiện tại. Chỉ phản hồi của model production được trả cho người dùng, và output của cả hai được so với nhau. Đây là dạng kiểm thử triển khai nào?*

a) Canary testing<br>
*a) Canary testing*

b) Shadow testing<br>
*b) Shadow testing*

c) Rollback testing<br>
*c) Rollback testing*

d) Cross-device testing<br>
*d) Cross-device testing*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · AI-7.1.2

b) is correct: shadow testing runs the new model in parallel with the production model, routing the same requests to both without affecting live responses.<br>
*b) đúng: shadow testing chạy model mới song song với model production, gửi cùng request tới cả hai mà không ảnh hưởng phản hồi thật.*

a) releases the updated model to a small subset of real users, who receive its responses.<br>
*a) phát hành model cập nhật cho một nhóm nhỏ người dùng thật, và họ nhận phản hồi của nó.*

c) verifies reverting to a previous stable state. d) verifies correct behavior across deployment targets.<br>
*c) kiểm việc quay về trạng thái ổn định trước đó. d) kiểm hành vi đúng trên các đích triển khai.*

Nguồn: CT-AI v2.0, mục 7.1.2
</details>

**Câu 4** · K2 · AI-7.1.2

According to the syllabus, when must rollback testing be performed?<br>
*Theo syllabus, rollback testing phải được thực hiện khi nào?*

a) After a deployment has already failed in production<br>
*a) Sau khi một lần triển khai đã thất bại trên production*

b) When the data pipeline is included in the deployment<br>
*b) Khi data pipeline nằm trong phạm vi triển khai*

c) After the canary release has reached the whole user base and the old model has been removed<br>
*c) Sau khi bản canary đã tới toàn bộ người dùng và model cũ đã được gỡ bỏ*

d) Before deployment, so that readiness to roll back is confirmed before anything fails in production<br>
*d) Trước khi triển khai, để xác nhận sẵn sàng rollback trước khi có gì hỏng trên production*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · AI-7.1.2

d) is correct: the syllabus notes that rollback testing must be performed before deployment to confirm rollback readiness.<br>
*d) đúng: syllabus ghi rõ rollback testing phải làm trước khi triển khai để xác nhận sẵn sàng rollback.*

a) and c) are too late. b) is wrong: rollback testing may cover only the model or the complete system.<br>
*a) và c) quá muộn. b) sai: rollback testing có thể chỉ bao model hoặc cả hệ.*

Nguồn: CT-AI v2.0, mục 7.1.2
</details>

**Câu 5** · K2 · AI-7.1.2

A model trained in a desktop framework is converted to a compact format for a mobile app. Which test type checks that the converted model keeps acceptable accuracy, consistent behavior and efficiency such as inference speed and memory usage?<br>
*Một model được huấn luyện trên framework máy bàn được chuyển sang định dạng gọn cho ứng dụng di động. Dạng kiểm thử nào kiểm model sau chuyển đổi vẫn giữ accuracy chấp nhận được, hành vi nhất quán và hiệu quả như tốc độ inference, mức dùng bộ nhớ?*

a) Installability testing<br>
*a) Installability testing*

b) API testing of the mobile app<br>
*b) API testing cho ứng dụng di động*

c) Model conversion testing<br>
*c) Model conversion testing*

d) Canary testing with a few users<br>
*d) Canary testing với một nhóm nhỏ người dùng*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · AI-7.1.2

c) is correct: model conversion testing verifies that a model retains acceptable predictive accuracy, consistent behavior and operational efficiency after conversion from its training format to a deployment format.<br>
*c) đúng: model conversion testing kiểm model giữ accuracy dự đoán chấp nhận được, hành vi nhất quán và hiệu quả vận hành sau khi chuyển từ định dạng huấn luyện sang định dạng triển khai.*

a) verifies installation, configuration and uninstallation. b) verifies interfaces. d) releases a model to a small subset of production traffic.<br>
*a) kiểm cài đặt, cấu hình và gỡ cài đặt. b) kiểm giao diện. d) phát hành model cho một phần nhỏ lưu lượng production.*

Nguồn: CT-AI v2.0, mục 7.1.2
</details>

## Bẫy của chương này

- **Chương 7 nói về rủi ro của khâu phát triển và triển khai**, không phải của model (chương 6) hay dữ liệu (chương 5).
- **Chọn chưa tối ưu → suitability review** (framework, algorithm).
- **"Không hơn model hiện tại" → shadow testing**.
- **Canary: người dùng thật nhận kết quả mới; shadow: không ai nhận**.
- **Rollback testing làm trước khi triển khai**.
- **Model conversion (đổi định dạng) khác cross-device (nhiều thiết bị đích)**.

## Nguồn

- Syllabus CT-AI v2.0 (2026-04-17), chương 7, mục 7.1, 7.1.1, 7.1.2.
- Số câu của chương trong đề: [thông tin kỳ thi](../00-thong-tin-ky-thi.md).
