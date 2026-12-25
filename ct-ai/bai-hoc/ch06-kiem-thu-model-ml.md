# Chương 6: Model Testing for Machine Learning Systems

Bài học chương 6 CT-AI v2.0: rủi ro của ML model và cách kiểm thử giảm thiểu, review tài liệu model, ML functional performance testing theo thống kê, adversarial testing, metamorphic testing, drift testing, kiểm thử overfitting / underfitting, A/B testing và back-to-back testing.

- **Chứng chỉ**: CT-AI v2.0
- **Chương**: 6
- **LO**: AI-6.1.1, AI-6.1.2, AI-6.1.3, AI-6.1.4, AI-6.1.5 (K3), AI-6.1.7, AI-6.1.8, AI-6.1.9, AI-6.1.10 (9 LO: K2 8 · K3 1)
- **Loại**: lý thuyết
- **Thời gian**: 275 phút (225 phút theo syllabus, gồm bài hands-on, + 50 phút làm mẫu và câu luyện)

## Mục tiêu

Học xong bạn làm được:

1. Cho ví dụ cách kiểm thử dùng để giảm rủi ro của ML model (AI-6.1.1).
2. Giải thích mục đích và trọng tâm của việc review tài liệu ML model (AI-6.1.2).
3. Giải thích cách làm ML functional performance testing cho ML system xác suất: margin of error, confidence level, báo cáo theo thống kê (AI-6.1.3).
4. Tóm tắt adversarial testing (AI-6.1.4).
5. **Dùng** metamorphic testing để tạo test case cho một tình huống (AI-6.1.5, K3).
6. Giải thích drift testing cho ML system đang vận hành (AI-6.1.7).
7. Giải thích cách phát hiện overfitting và underfitting bằng kiểm thử (AI-6.1.8).
8. Giải thích cách dùng A/B testing và back-to-back testing cho ML system (AI-6.1.9, AI-6.1.10).

Bài hands-on HO-6.1.6 thuộc khóa học được công nhận, không có câu riêng trong đề.

## Điểm phải nhớ

| Ý | Nội dung | LO |
|---|---|---|
| Rủi ro model | Chức năng (bias, overfitting, adversarial), phi chức năng (thiếu AI robustness, performance efficiency), triển khai | AI-6.1.1 |
| Review tài liệu model | Model khó đọc như code, là black-box, phụ thuộc dữ liệu, hay cập nhật → tài liệu là công cụ chính; với hệ high-risk, qua được audit tài liệu thường là điều kiện triển khai | AI-6.1.2 |
| Khung tài liệu | Model Cards (mục đích dùng, kết quả đánh giá, cân nhắc đạo đức) · Datasheets for Datasets (động cơ, thành phần, cách thu thập, cách dùng) | AI-6.1.2 |
| Criteria thống kê | Metric + margin of error (MoE) + confidence level (CL); dùng để tính số test tối thiểu | AI-6.1.3 |
| Thêm test | Giữ CL thì MoE giảm (chính xác hơn); giữ MoE thì CL tăng (chắc chắn hơn) | AI-6.1.3 |
| Ví dụ syllabus | 98 % accuracy, MoE ±4 %, CL 95 % → 601 test, ít nhất 589 pass; sequential testing có thể dừng sớm khoảng 170 test; 99 % reliability với 95 % confidence → 299 test, tất cả phải pass | AI-6.1.3 |
| Không phải tính trong đề | Syllabus ghi rõ thí sinh không phải tự tính các con số thống kê này | AI-6.1.3 |
| Adversarial example | Input bị nhiễu nhỏ (thường người không nhận ra) làm model dự đoán sai; có thể vô tình hoặc là tấn công | AI-6.1.4 |
| Black-box adversarial | Tạo model tương đương biết bên trong rồi dựa vào **transferability**; hoặc brute force rất nhiều test | AI-6.1.4 |
| Metamorphic testing (MT) | Từ **source test case đã pass** tạo follow-up test case theo **metamorphic relation (MR)**; kiểm quan hệ giữa output, không cần expected result tuyệt đối | AI-6.1.5 |
| Ba loại test objective của MT | Consistency · monotonicity · invariance | AI-6.1.5 |
| Data drift | Thuộc tính thống kê của **input** vận hành đổi theo thời gian | AI-6.1.7 |
| Concept drift | **Quan hệ giữa input và output đúng** đổi theo thời gian | AI-6.1.7 |
| Dynamic và static drift testing | Dynamic: cần feedback người dùng làm ground truth hiện tại · static: so phân phối input và output dự đoán (vd Kolmogorov-Smirnov), không cần ground truth | AI-6.1.7 |
| Overfitting | Kém hẳn trên test dataset so với validation dataset | AI-6.1.8 |
| Underfitting | Metric thấp đều trên cả training và validation; learning curve: lỗi training và validation cùng cao, gần nhau, không cải thiện | AI-6.1.8 |
| A/B testing | So hai biến thể của cùng hệ bằng metric và thống kê để chọn bản tốt hơn | AI-6.1.9 |
| Back-to-back testing | So output với một phiên bản thay thế (pseudo-oracle) cùng input để **phát hiện defect** | AI-6.1.10 |

## Giải thích chi tiết

### Rủi ro ML model và cách kiểm thử giảm thiểu (AI-6.1.1)

Theo syllabus CT-AI v2.0 mục 6.1.1, bảng rủi ro trả lời hai câu hỏi: "model có thể hỏng kiểu gì" và "dùng loại kiểm thử nào". Bảng dưới giữ một dòng cho mỗi rủi ro, đúng thứ tự trong syllabus; tên rủi ro giữ tiếng Anh để khớp đề thi:

| Rủi ro | Cách giảm thiểu |
|---|---|
| Biased or unfair ML model | Testing for bias (5.1.2) |
| Unethical model | Ethical system testing |
| Adversarial examples | Adversarial testing (6.1.4) |
| Overfitted model | Testing for overfitting (6.1.8) |
| Underfitted model | Testing for underfitting (6.1.8) |
| Unacceptable data drift | Drift testing (6.1.7) |
| Unacceptable concept drift | Drift testing (6.1.7) |
| Model causes side-effects | Side-effects testing |
| Model exhibits reward hacking | Reward hacking testing |
| Model API defect | API testing (7.1.2) |
| Failure to achieve required ML model performance measures (e.g., lack of accuracy, recall) | ML functional performance testing (6.1.3) |
| Functional incorrectness | Metamorphic testing (6.1.5) |
| Non-functional defects | Metamorphic testing (6.1.5) |
| Test oracle problem | Metamorphic testing (6.1.5), back-to-back testing (6.1.10), A/B testing (6.1.9) |
| Poor system requirements | Requirements review, red teaming (4.2.2), exploratory testing |
| Lack of model AI robustness due to unexpected inputs | Adversarial testing (6.1.4), fuzz testing |
| Inadequate ML model performance efficiency | Performance testing |
| Poor model documentation (e.g., function, accuracy, interface) | Model documentation review (6.1.2) |
| Model updates introduce defects | Back-to-back testing (6.1.10) |
| Model updates decrease ML model functional performance | A/B testing (6.1.9) |
| Deployment of updated model causes immediate failure | Smoke testing |
| Deployment of updated model causes regression | Regression testing |
| Security vulnerabilities | Red teaming (4.2.2) |
| Safety vulnerabilities | Red teaming (4.2.2) |
| Privacy violations | Red teaming (4.2.2) |
| Harmful or undesirable outputs (e.g., racist views, dangerous guidance) | Red teaming (4.2.2) |

Ghi chú về cách đọc bảng: trong syllabus, "Unacceptable data drift" và "Unacceptable concept drift" dùng chung một ô "Drift testing"; "Functional incorrectness" và "Non-functional defects" dùng chung ô "Metamorphic testing"; bốn rủi ro cuối dùng chung ô "Red teaming". Bảng trên tách ra mỗi rủi ro một dòng và nhắc lại cách giảm thiểu dùng chung.

**Mẹo nhận ra trong đề thi:**
- "Reward hacking", "side-effects" → kiểm thử cùng tên.
- **Bẫy:** test oracle problem được giảm bằng metamorphic, back-to-back, A/B, không phải bằng "viết expected result chi tiết hơn".

Nguồn: CT-AI v2.0, mục 6.1, 6.1.1.

### Model Cards và Datasheets for Datasets; nội dung tài liệu model (AI-6.1.2)

Theo syllabus mục 6.1.2, hai khung tài liệu trả lời hai câu hỏi khác nhau: "**model** này dùng cho gì, tốt tới đâu" và "**dataset** này từ đâu ra, gồm gì".

| | **Model Cards** | **Datasheets for Datasets** |
|---|---|---|
| Ý chính | Tổng quan ngắn về model | Định dạng chuẩn để mô tả dataset |
| Nội dung syllabus nêu | Mục đích sử dụng, kết quả đánh giá, cân nhắc đạo đức | Động cơ, thành phần, quy trình thu thập, cách dùng |

Checklist nội dung tài liệu model theo syllabus (tóm tắt):
- **General**: định danh, mô tả, người phát triển, phiên bản, ngày, liên hệ, license, phần cứng cần.
- **Design**: giả định, quyết định kỹ thuật, ML algorithm.
- **Usage**: mục đích, cách dùng chính / phụ, người dùng, cách tự học, bias, đạo đức, safety, transparency, ngưỡng, nền tảng, data drift, concept drift.
- **Datasets**: đặc trưng, nguồn, thu thập, tiền xử lý, nhãn, kích thước, quyền riêng tư, bảo mật, bias / fairness, hạn chế.
- **Testing**: chi tiết test dataset, **tính độc lập của kiểm thử**, kết quả, hoạt động test (functional, adversarial).
- **Functional**: thước đo, validation dataset, ngưỡng, hiệu năng thực tế.
- **Non-functional**: scalability, reliability, availability, performance efficiency, maintainability, AI robustness.
- **Operational**: kế hoạch và môi trường triển khai, tài nguyên, metric / cảnh báo giám sát, chiến lược huấn luyện lại, kế hoạch cập nhật / rollback / ngừng dùng, security (rủi ro adversarial), phương pháp explainability.

Mục đích review tài liệu theo checklist (một hoạt động test cốt lõi): tìm thông tin thiếu, sai, mâu thuẫn; tăng độ rõ, dễ đọc; tăng maintainability; đủ thông tin cho test và triển khai; xác nhận đã đáp ứng yêu cầu quy định.

**Mẹo nhận ra trong đề thi:**
- "Intended uses, evaluation results, ethical considerations" → Model Cards.
- "Motivation, composition, collection process" → Datasheets for Datasets.
- **Bẫy:** EU AI Act nhấn mạnh nghĩa vụ transparency, cần tài liệu rõ về quyết định, giới hạn, khả năng giải thích của model.

Nguồn: CT-AI v2.0, mục 6.1.2.

### Margin of error và confidence level; chạy đủ mẫu và sequential testing (AI-6.1.3)

Theo syllabus mục 6.1.3, ML functional performance testing cho hệ xác suất đo metric (accuracy, recall, precision, F1) so với acceptance criteria, nhưng **không dừng ở một trạng thái pass / fail**: đo theo thống kê trên tập dữ liệu lớn, đại diện. Hai khái niệm trả lời hai câu hỏi khác nhau:
- **MoE**: "kết quả đo **chính xác** tới đâu" (± bao nhiêu).
- **CL**: "**chắc chắn** tới đâu" rằng giá trị thật nằm trong khoảng đó.

| | **Giữ CL, tăng số test** | **Giữ MoE, tăng số test** |
|---|---|---|
| Kết quả | MoE giảm | CL tăng |
| Ý nghĩa | Kết quả **chính xác** hơn | Kết quả **chắc chắn** hơn |

| | **Chạy đủ mẫu cố định** | **Sequential testing** |
|---|---|---|
| Ý chính | Tính cỡ mẫu theo công thức ước lượng tỷ lệ tổng thể, giả định thận trọng accuracy thật nằm đâu đó từ 0 % tới 100 % | Phân tích kết quả khi tích lũy, dừng sớm khi đủ bằng chứng chấp nhận (hoặc bác bỏ) mục tiêu |
| Ví dụ syllabus | 98 % accuracy, MoE ±4 %, CL 95 % → 601 test, ít nhất 589 pass; nếu đo được 98 % thì MoE thực tế hẹp hơn, khoảng ±1,1 % | Accuracy giữ ổn định cao (không dưới 98 %) → đạt MoE ±4 % ở CL 95 % sau khoảng 170 test |

Các điều kiện và bước còn lại:
- **Tiền điều kiện**: acceptance criteria phải viết theo thống kê.
- Hệ an toàn quan trọng có thể dùng yêu cầu chặt hơn: "99 % reliability với 95 % confidence" → 299 test, **tất cả** phải pass.
- **Test dataset** lớn, **độc lập hoàn toàn** với training và validation dataset, đại diện miền input vận hành (5.1.4); chạy trong ML development framework có phân tích thống kê.
- **Báo cáo** theo độ tin cậy thống kê, vd "accuracy 94 % ±4 % ở CL 95 %", không phải tỷ lệ pass / fail đơn giản.
- **Ghi chú syllabus**: công thức và phép tính chỉ để minh họa; thí sinh **không** phải tự tính trong đề.

**Mẹo nhận ra trong đề thi:**
- Hỏi "thêm test và giữ CL thì sao" → MoE giảm.
- **Bẫy:** đề có thể đưa số 601, 170, 299 để kiểm tra hiểu ý nghĩa, không đòi bạn tính.
- **Bẫy:** test dataset dùng ở đây phải độc lập với **cả** training và validation.

Nguồn: CT-AI v2.0, mục 6.1.3, 4.1.2.

### Adversarial testing black-box và white-box (AI-6.1.4)

Theo syllabus mục 6.1.4, adversarial testing cố ý đưa nhiễu nhỏ (thường người không nhận ra) vào input hợp lệ để model dự đoán sai; input làm được việc đó gọi là **adversarial example**. Hai cách trả lời câu hỏi "tester có biết bên trong model không":

| | **Black-box adversarial testing** | **White-box adversarial testing** |
|---|---|---|
| Ý chính | Chỉ nhìn input và output | Biết kiến trúc, tham số, quá trình huấn luyện |
| Cách làm syllabus nêu | Tạo model tương đương có bên trong đã biết, sinh adversarial input từ đó, rồi áp cho model gốc dựa trên giả định **transferability** (model tương đương có cùng ranh giới phân loại); hoặc **brute force** rất nhiều test ngẫu nhiên mong trúng adversarial example | Hiểu bên trong thường giúp **dễ** tạo adversarial example hơn |

- Có thể làm **thủ công** (tự tạo example) hoặc **tự động** (thuật toán sinh rất nhiều biến thể).
- Mục đích: tìm lỗ hổng để thêm safeguard, làm model robust hơn trước adversarial example **vô tình** gặp phải hoặc **tấn công** cố ý.
- Khó: tạo input hiệu quả phức tạp về kỹ thuật; kỹ thuật tấn công liên tục thay đổi.

**Mẹo nhận ra trong đề thi:**
- "Transferability", "equivalent model" → black-box adversarial testing.
- **Bẫy:** adversarial example không nhất thiết đến từ kẻ xấu; syllabus nói có thể là vô tình.

Nguồn: CT-AI v2.0, mục 6.1.4.

### Source test case và follow-up test case trong metamorphic testing (AI-6.1.5)

Theo syllabus mục 6.1.5, MT trả lời câu hỏi "khi không biết output đúng tuyệt đối, kiểm cái gì": kiểm **quan hệ** giữa output của các test liên quan.

| | **Source test case** | **Follow-up test case** |
|---|---|---|
| Ý chính | Test case trước đó, thường **đã pass** | Test case mới, sinh bằng cách biến đổi source theo MR |
| Vai trò | Điểm xuất phát | Expected result suy ra từ output của source theo MR |
| Lưu ý syllabus | MT thường dựa trên source đã pass, nhưng cũng hữu ích khi không tạo được expected result | Một source có thể sinh một hoặc nhiều follow-up |

- **MR** dựa trên một tính chất của chức năng bắt buộc của test object, mô tả thay đổi ở input phản ánh vào expected result thế nào.
- **Ba test objective**: consistency (output nhất quán giữa các input liên quan), monotonicity (output đổi theo hướng của input), invariance (output ổn định khi input bị nhiễu).
- **Áp dụng**: hầu hết test object, cả functional và non-functional; dùng cho nhận diện ảnh, search engine, tối ưu tuyến đường, nhận dạng giọng nói.
- **Chọn MT thay oracle truyền thống khi**: không có expected output tin cậy do model mờ đục hoặc dữ liệu quá lớn; hệ là black box; quan hệ (không phải giá trị tuyệt đối) đủ để tin.
- **Nguồn MR**: kiến thức miền, requirement, tính chất miền (vd định luật vật lý); kiểm MR bằng expert review, chạy trên model tham chiếu, kiểm edge case.
- **Giới hạn**: MR sai hoặc bộ MR thiếu gây tự tin giả; MT bắt lỗi quan hệ, không bắt hết lỗi tuyệt đối → dùng kèm kỹ thuật khác.
- **Ví dụ syllabus**: MLS dự đoán tuổi khi mất; tăng số điếu thuốc hút thì dự đoán phải giảm (monotonicity).

**Mẹo nhận ra trong đề thi:**
- "Follow-up test case", "relation between outputs" → MT.
- **Bẫy:** follow-up của MT có thể có expected result **giống** (invariance) hoặc **khác theo hướng** (monotonicity) so với source.

Nguồn: CT-AI v2.0, mục 6.1.5, 6.1.6.

### Data drift và concept drift; dynamic và static drift testing (AI-6.1.7)

Theo syllabus mục 6.1.7, hai loại drift trả lời hai câu hỏi khác nhau:
- **Data drift**: "**input** có còn giống lúc huấn luyện không".
- **Concept drift**: "**ý nghĩa** của input (quan hệ input → output đúng) có còn như cũ không".

| | **Data drift** | **Concept drift** |
|---|---|---|
| Ý chính | Thuộc tính thống kê của input vận hành đổi theo thời gian | Quan hệ giữa input và output đúng đổi theo thời gian |
| Nguyên nhân syllabus nêu | Đổi hành vi người dùng, mùa vụ | Pattern, luật model đã học không còn đúng thực tế |
| Ví dụ syllabus | Bộ lọc spam gặp kiểu phishing mới chưa có lúc huấn luyện | Quy định tài chính mới làm loại giao dịch trước "low-risk" nay là "high-risk" |

| | **Dynamic drift testing** | **Static drift testing** |
|---|---|---|
| Ý chính | So output của model với ground truth hiện tại từ **feedback người dùng**, so chênh lệch với ngưỡng | So thuộc tính thống kê của phân phối **input và output dự đoán**, vd bằng Kolmogorov-Smirnov |
| Cần ground truth? | Có | Không |
| Ví dụ syllabus | Hệ gợi ý phim: người dùng chấm điểm gợi ý (feedback trực tiếp); dữ liệu phim người dùng đã xem (feedback gián tiếp) | Khác biệt đáng kể ở một trong hai phân phối là dấu hiệu có drift |

**Mẹo nhận ra trong đề thi:**
- "Meaning of the data has changed", "decision boundaries outdated" → concept drift.
- "No ground truth needed" → static drift testing.
- **Bẫy:** feedback gián tiếp (lịch sử xem) vẫn là feedback người dùng → dynamic.

Nguồn: CT-AI v2.0, mục 6.1.7.

### Overfitting và underfitting phát hiện thế nào (AI-6.1.8)

Theo syllabus mục 6.1.8, có ba kết quả: overfitting, underfitting, right-fitting. Kiểm thử overfitting / underfitting nên làm trong lúc training, evaluation, tuning. Hai hiện tượng trả lời câu hỏi "model sai vì học quá kỹ hay học quá ít":

| | **Overfitting** | **Underfitting** |
|---|---|---|
| Ý chính | Học dữ liệu huấn luyện quá kỹ, bắt cả nhiễu thay vì pattern → tổng quát hóa kém | Model quá đơn giản, hoặc dữ liệu thiếu đặc trưng phản ánh quan hệ quan trọng |
| Dấu hiệu | Hiệu năng trên **test dataset kém hẳn so với validation dataset** | Metric (accuracy, precision, recall, F1) **thấp đều** trên cả training và validation |
| Cách kiểm thử | Đánh giá trên test dataset riêng không dùng khi huấn luyện, có cả ví dụ ít gặp | Xem metric; xem learning curve: lỗi training và validation cùng cao, gần nhau, không cải thiện khi huấn luyện tiếp |

**Mẹo nhận ra trong đề thi:**
- "Captures noise", "poor generalization" → overfitting.
- "Too simple", "consistently low on training and validation" → underfitting.
- **Bẫy:** chia ba tập khi dữ liệu ít làm tăng rủi ro **underfitting** (3.2.3).

Nguồn: CT-AI v2.0, mục 6.1.8, 3.2.3.

### A/B testing và back-to-back testing khác nhau thế nào (AI-6.1.9, AI-6.1.10)

Theo syllabus mục 6.1.9 và 6.1.10, hai cách đều giúp với test oracle problem, nhưng trả lời hai câu hỏi khác nhau:
- **A/B testing**: "biến thể nào **tốt hơn**".
- **Back-to-back testing**: "hệ đang test có **defect** không, so với một bản tham chiếu".

| | **A/B testing** | **Back-to-back testing** |
|---|---|---|
| Ý chính | So phản hồi của hai biến thể (A, B) với cùng input để biết bản nào tốt hơn | So output của hệ đang test với một phiên bản thay thế (**pseudo-oracle**) với cùng input |
| Dùng để | So hai biến thể của **cùng** MLS bằng ML functional performance metric và kỹ thuật thống kê | **Phát hiện defect** |
| Oracle | Hệ hiện có làm partial test oracle | Pseudo-oracle: hệ có sẵn hoặc làm riêng cho test (tốn chi phí); có khi là phần mềm thông thường giải cùng bài toán |
| Thiết kế test | **Không** sinh test case, không hướng dẫn thiết kế test; hay dùng input vận hành | Chỉ cần sinh input, không cần expected result; input từ regression suite hoặc sinh tự động từ dữ liệu huấn luyện |
| Lưu ý syllabus | Cần acceptance criteria đã thống nhất; bản cập nhật phải tốt bằng hoặc hơn bản trước; dùng cho self-learning: thay đổi tốt thì giữ, không thì quay lại; kỹ thuật thống kê phổ biến: t-test, z-test, chi-squared, Mann-Whitney U | Pseudo-oracle không nên dùng chung thành phần phần mềm (nếu không, cùng defect cho output khớp dù cùng sai), nên thường do đội khác, độc lập làm; chỉ cần khớp chức năng, không cần đạt yêu cầu phi chức năng |
| Ví dụ syllabus | Gửi hai ưu đãi email cho hai nửa danh sách; so thời gian đi làm trung bình của hai biến thể hệ định tuyến giao thông thành phố trong hai tuần liền | Chuyển MLS sang môi trường mới (dev → production), so kết quả giữa các môi trường; lộ defect tinh vi ở edge case |

**Mẹo nhận ra trong đề thi:**
- "Which variant is better", "statistical techniques", "in production with consumers" → A/B.
- "Pseudo-oracle", "should not share components", "detect defects" → back-to-back.
- **Bẫy:** A/B testing không tạo test case.

Nguồn: CT-AI v2.0, mục 6.1.9, 6.1.10.

## Làm mẫu (AI-6.1.5, K3)

### Tạo follow-up test case cho model định giá nhà

Tình huống: ML model dự đoán giá bán căn hộ từ diện tích, số phòng ngủ, quận, tầng, tuổi tòa nhà. Không có expected result tuyệt đối cho từng căn. Source test case đã pass: căn 70 m², 2 phòng ngủ, quận 3, tầng 10, 5 năm tuổi → model dự đoán 4,2 tỷ.

| MR | Loại | Follow-up test case | Expected result (theo quan hệ) |
|---|---|---|---|
| Tăng diện tích, giữ nguyên các thuộc tính khác, giá không giảm | Monotonicity | Cùng căn nhưng 90 m² | Dự đoán ≥ 4,2 tỷ |
| Đổi thứ tự cột input hoặc định dạng số (70 thành 70,0) không đổi giá | Invariance | Cùng dữ liệu, đổi định dạng | Dự đoán = 4,2 tỷ (trong dung sai đã thống nhất) |
| Hai căn giống hệt nhau gửi cùng lúc cho cùng kết quả | Consistency | Gửi lại đúng source hai lần trong một batch | Hai dự đoán bằng nhau |

Các bước:
1. Lấy MR từ kiến thức miền, requirement (ví dụ: diện tích lớn hơn không làm giảm giá khi mọi thứ khác như nhau).
2. Chọn source test case đã pass.
3. Biến đổi input theo MR để có follow-up test case.
4. Suy expected result của follow-up từ output của source, theo MR.
5. Chạy, kiểm quan hệ; quan hệ sai là dấu hiệu defect.
6. Nhớ giới hạn: MR sai (vd bỏ qua tương tác giữa biến) gây tự tin giả; MT không bắt hết lỗi giá trị tuyệt đối.

## Câu luyện tập

8 câu: mỗi LO một câu, riêng câu 8 hỏi so sánh AI-6.1.9 với AI-6.1.10 (ghi mã AI-6.1.10, mục chứa phần so sánh); câu 5 là K3.

**Câu 1** · K2 · AI-6.1.1

According to the syllabus, which test approach is listed for mitigating the risk that a deployed reinforcement learning model exhibits reward hacking?<br>
*Theo syllabus, cách kiểm thử nào được liệt kê để giảm rủi ro một model reinforcement learning đã triển khai có hành vi reward hacking?*

a) Reward hacking testing<br>
*a) Reward hacking testing*

b) Data provenance testing<br>
*b) Data provenance testing*

c) Label correctness testing<br>
*c) Label correctness testing*

d) API testing<br>
*d) API testing*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · AI-6.1.1

a) is correct: the model risk table maps "model exhibits reward hacking" to reward hacking testing.<br>
*a) đúng: bảng rủi ro model ghép "model có reward hacking" với reward hacking testing.*

b) and c) mitigate input data risks (5.1.1). d) is in the same table, but for the risk "Model API defect" (see 7.1.2).<br>
*b) và c) giảm rủi ro dữ liệu đầu vào (5.1.1). d) cũng nằm trong bảng này, nhưng cho rủi ro "Model API defect" (xem 7.1.2).*

Nguồn: CT-AI v2.0, mục 6.1.1, 5.1.1, 7.1.2
</details>

**Câu 2** · K2 · AI-6.1.2

Why does the syllabus describe ML model documentation as a critical resource for testers?<br>
*Vì sao syllabus mô tả tài liệu ML model là một nguồn lực quan trọng với tester?*

a) Because ML models are deterministic, so documentation can largely replace testing<br>
*a) Vì ML model có tính tất định, nên tài liệu có thể thay phần lớn việc kiểm thử*

b) Because models have limited understandability, behave as black boxes, depend on data and are frequently updated<br>
*b) Vì model khó hiểu, hoạt động như black box, phụ thuộc dữ liệu và được cập nhật thường xuyên*

c) Because Model Cards contain the complete source code, which testers can inspect directly line by line during reviews<br>
*c) Vì Model Cards chứa toàn bộ source code mà tester có thể xem trực tiếp từng dòng khi review*

d) Because documentation is mainly needed for systems that are not high-risk<br>
*d) Vì tài liệu chủ yếu cần cho hệ không thuộc loại rủi ro cao*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · AI-6.1.2

b) is correct: limited understandability of machine-generated code, black-box nature, data dependency and frequent updates make documentation the main tool to understand and evaluate models.<br>
*b) đúng: code do máy tạo khó hiểu, bản chất black-box, phụ thuộc dữ liệu và hay cập nhật khiến tài liệu là công cụ chính để hiểu và đánh giá model.*

a) is wrong: review of documentation is one test activity, not a replacement for testing.<br>
*a) sai: review tài liệu là một hoạt động test, không thay thế kiểm thử.*

c) is wrong: Model Cards give concise overviews of intended uses, evaluation results and ethical considerations.<br>
*c) sai: Model Cards là tổng quan ngắn về mục đích dùng, kết quả đánh giá và cân nhắc đạo đức.*

d) is wrong: for high-risk systems, passing a documentation audit is often a prerequisite for deployment.<br>
*d) sai: với hệ high-risk, qua audit tài liệu thường là điều kiện để triển khai.*

Nguồn: CT-AI v2.0, mục 6.1.2
</details>

**Câu 3** · K2 · AI-6.1.3

An acceptance criterion states an accuracy target with a margin of error and a confidence level. The team keeps the confidence level fixed and increases the number of test cases. What happens?<br>
*Một acceptance criterion nêu mục tiêu accuracy kèm margin of error và confidence level. Nhóm giữ nguyên confidence level và tăng số test case. Điều gì xảy ra?*

a) The confidence level drops, so the result is less certain<br>
*a) Confidence level giảm, nên kết quả kém chắc chắn hơn*

b) The margin of error grows larger, so the result becomes less precise<br>
*b) Margin of error tăng lên, nên kết quả kém chính xác hơn*

c) The margin of error decreases, so the result becomes more precise<br>
*c) Margin of error giảm, nên kết quả chính xác hơn*

d) The accuracy target is lowered to keep the statistics valid<br>
*d) Mục tiêu accuracy được hạ xuống để thống kê còn hợp lệ*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · AI-6.1.3

c) is correct: as the number of tests increases with a fixed confidence level, the margin of error decreases and the result becomes more precise.<br>
*c) đúng: khi tăng số test và giữ confidence level, margin of error giảm và kết quả chính xác hơn.*

a) and b) state the opposite effects. d) is not stated in the syllabus.<br>
*a) và b) nêu tác động ngược lại. d) syllabus không nói.*

Nguồn: CT-AI v2.0, mục 6.1.3
</details>

**Câu 4** · K2 · AI-6.1.4

Testers have no access to the internals of a fraud detection model. They train an equivalent model whose internals are known, craft adversarial inputs from it and apply them to the original model. Which assumption does this approach rely on?<br>
*Tester không truy cập được bên trong một model phát hiện gian lận. Họ huấn luyện một model tương đương có bên trong đã biết, tạo adversarial input từ model đó rồi áp cho model gốc. Cách làm này dựa trên giả định nào?*

a) Overfitting, meaning that both models have memorized the same training data and will fail in the same way<br>
*a) Overfitting, nghĩa là cả hai model đã học thuộc cùng dữ liệu huấn luyện và sẽ hỏng theo cùng một cách*

b) Transferability, meaning that equivalent models share classification boundaries<br>
*b) Transferability, nghĩa là các model tương đương có chung ranh giới phân loại*

c) Invariance, meaning that the outputs stay the same under small perturbations<br>
*c) Invariance, nghĩa là output giữ nguyên khi có nhiễu nhỏ*

d) Neuron coverage, meaning that both models activate the same neurons<br>
*d) Neuron coverage, nghĩa là hai model kích hoạt cùng các neuron*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · AI-6.1.4

b) is correct: black-box adversarial testing via an equivalent model assumes transferability, that is, equivalent models share classification boundaries.<br>
*b) đúng: adversarial testing black-box qua model tương đương dựa trên transferability, tức các model tương đương có chung ranh giới phân loại.*

a) describes a model risk, not the assumption. c) is a metamorphic test objective. d) is a coverage measure.<br>
*a) mô tả một rủi ro model, không phải giả định. c) là một test objective của metamorphic testing. d) là một thước đo coverage.*

Nguồn: CT-AI v2.0, mục 6.1.4, 6.1.5, 3.4.3
</details>

**Câu 5** · K3 · AI-6.1.5

An ML-based route planner returned a travel time T for a trip from A to B, and this source test case passed. Testers want to derive a follow-up test case using a valid metamorphic relation. Which follow-up test case and expected result is correct?<br>
*Một hệ lập tuyến đường dựa trên ML trả về thời gian di chuyển T cho chuyến đi từ A tới B, và source test case này đã pass. Tester muốn tạo một follow-up test case bằng một metamorphic relation hợp lệ. Follow-up test case và expected result nào là đúng?*

a) Close one road segment, then plan A to B again; the travel time must not be less than T<br>
*a) Đóng một đoạn đường rồi lập lại tuyến A tới B; thời gian không được nhỏ hơn T*

b) Add an intermediate stop C to the trip; the travel time must be less than T<br>
*b) Thêm điểm dừng trung gian C vào chuyến; thời gian phải nhỏ hơn T*

c) Plan the reverse trip from B to A; the travel time must be exactly T<br>
*c) Lập chuyến ngược từ B về A; thời gian phải đúng bằng T*

d) Plan the same trip at a different time of day with different traffic; the travel time must be exactly T<br>
*d) Lập cùng chuyến vào giờ khác trong ngày với giao thông khác; thời gian phải đúng bằng T*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K3 · AI-6.1.5

a) is correct: removing an option from the road network cannot make the best route faster, so the follow-up output must relate to the source output in a defined direction (monotonicity).<br>
*a) đúng: bỏ bớt một lựa chọn khỏi mạng đường không thể làm tuyến tốt nhất nhanh hơn, nên output của follow-up phải liên hệ với output của source theo một hướng xác định (monotonicity).*

c) is not a valid relation: one-way streets or turn restrictions can make the reverse trip differ.<br>
*c) không phải quan hệ hợp lệ: đường một chiều hoặc cấm rẽ có thể làm chuyến ngược khác đi.*

b) states the wrong direction: an extra stop cannot reduce the travel time.<br>
*b) sai hướng: thêm điểm dừng không thể làm giảm thời gian.*

d) is not valid: different traffic is expected to change the result.<br>
*d) không hợp lệ: giao thông khác thì kết quả được dự kiến sẽ đổi.*

Nguồn: CT-AI v2.0, mục 6.1.5
</details>

**Câu 6** · K2 · AI-6.1.7

A credit risk model still receives input data with the same statistical distribution as during training, but new regulations now classify some previously low-risk transactions as high-risk. Which statement is correct?<br>
*Một model rủi ro tín dụng vẫn nhận dữ liệu đầu vào có cùng phân phối thống kê như lúc huấn luyện, nhưng quy định mới nay xếp một số giao dịch trước đây low-risk thành high-risk. Phát biểu nào là đúng?*

a) This is data drift, best detected by static drift testing of the input distribution<br>
*a) Đây là data drift, phát hiện tốt nhất bằng static drift testing trên phân phối input*

b) This is concept drift, and comparing model outputs with current ground truth can reveal it<br>
*b) Đây là concept drift, so output model với ground truth hiện tại có thể phát hiện nó*

c) This is overfitting, detected by comparing test and validation performance<br>
*c) Đây là overfitting, phát hiện bằng cách so hiệu năng trên test và validation*

d) This is underfitting, because the model is too simple for the new transaction types<br>
*d) Đây là underfitting, vì model quá đơn giản so với các loại giao dịch mới*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · AI-6.1.7

b) is correct: concept drift is a change in the relationship between input data and the correct output; dynamic drift testing compares model output with the current ground truth from user feedback.<br>
*b) đúng: concept drift là thay đổi quan hệ giữa dữ liệu đầu vào và output đúng; dynamic drift testing so output của model với ground truth hiện tại từ feedback người dùng.*

a) is wrong: the input distribution has not changed, so this is not data drift.<br>
*a) sai: phân phối input không đổi, nên đây không phải data drift.*

c) and d) are fitting problems found during training, evaluation and tuning, not changes over time in operation.<br>
*c) và d) là vấn đề fitting phát hiện lúc training, evaluation, tuning, không phải thay đổi theo thời gian khi vận hành.*

Nguồn: CT-AI v2.0, mục 6.1.7, 6.1.8
</details>

**Câu 7** · K2 · AI-6.1.8

A model shows consistently low accuracy and recall on both the training and validation datasets, and its learning curves stay high and close together as training continues. What does this indicate?<br>
*Một model có accuracy và recall thấp đều trên cả training và validation dataset, và learning curve của nó vẫn cao, sát nhau khi tiếp tục huấn luyện. Điều này cho thấy gì?*

a) Overfitting<br>
*a) Overfitting*

b) Data drift<br>
*b) Data drift*

c) A right-fitting model<br>
*c) Một model right-fitting*

d) Underfitting<br>
*d) Underfitting*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · AI-6.1.8

d) is correct: consistently low metrics on training and validation sets, and training and validation errors that remain high and close together, indicate underfitting.<br>
*d) đúng: metric thấp đều trên tập training và validation, cùng lỗi training và validation cao, sát nhau, cho thấy underfitting.*

a) shows as much worse performance on the test dataset than on the validation dataset. b) concerns operational input data. c) would not show consistently low metrics.<br>
*a) thể hiện bằng hiệu năng trên test dataset kém hẳn so với validation dataset. b) liên quan dữ liệu vận hành. c) không có metric thấp đều như vậy.*

Nguồn: CT-AI v2.0, mục 6.1.8
</details>

**Câu 8** · K2 · AI-6.1.10

Which statement correctly describes a key difference between A/B testing and back-to-back testing?<br>
*Phát biểu nào mô tả ĐÚNG một khác biệt chính giữa A/B testing và back-to-back testing?*

a) A/B testing needs expected results for every test, while back-to-back testing does not need test inputs<br>
*a) A/B testing cần expected result cho mọi test, còn back-to-back testing không cần input test*

b) A/B testing generates detailed test cases, while back-to-back testing only uses production traffic from real users<br>
*b) A/B testing sinh test case chi tiết, còn back-to-back testing chỉ dùng lưu lượng production của người dùng thật*

c) A/B testing compares variants statistically, while back-to-back testing aims to detect defects<br>
*c) A/B testing so các biến thể bằng thống kê, còn back-to-back testing nhằm phát hiện defect*

d) The pseudo-oracle in back-to-back testing should share components with the system under test<br>
*d) Pseudo-oracle trong back-to-back testing nên dùng chung thành phần với hệ đang kiểm thử*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · AI-6.1.10

c) is correct: A/B testing compares two variants of the same MLS using ML functional performance metrics and statistical techniques, whereas back-to-back testing is used to detect defects.<br>
*c) đúng: A/B testing so hai biến thể của cùng MLS bằng ML functional performance metric và kỹ thuật thống kê, còn back-to-back testing dùng để phát hiện defect.*

a) is wrong: back-to-back testing needs only test inputs, not expected results.<br>
*a) sai: back-to-back testing chỉ cần input test, không cần expected result.*

b) is wrong: A/B testing does not generate test cases; back-to-back inputs can come from regression suites or training data.<br>
*b) sai: A/B testing không sinh test case; input của back-to-back có thể lấy từ regression suite hoặc dữ liệu huấn luyện.*

d) is wrong: shared components could contain the same defect, so outputs would match even when both are wrong.<br>
*d) sai: thành phần dùng chung có thể chứa cùng defect, nên output khớp dù cả hai cùng sai.*

Nguồn: CT-AI v2.0, mục 6.1.9, 6.1.10
</details>

## Bẫy của chương này

- **Số liệu 601 / 589 / 170 / 299 chỉ để hiểu**, đề không đòi tính; nhớ chiều tác động của MoE và CL.
- **Test dataset cho functional performance phải độc lập với training và validation**.
- **Black-box adversarial dựa trên transferability** hoặc brute force; white-box thường dễ tạo example hơn.
- **MT dựa trên source đã pass**; follow-up có thể giống hoặc khác theo hướng; MR sai gây tự tin giả.
- **Data drift là input đổi, concept drift là ý nghĩa đổi**; static drift testing không cần ground truth.
- **Overfitting: test kém hẳn validation; underfitting: thấp đều training và validation**.
- **A/B chọn bản tốt hơn, back-to-back tìm defect**; pseudo-oracle không dùng chung thành phần.

## Nguồn

- Syllabus CT-AI v2.0 (2026-04-17), chương 6, mục 6.1 tới 6.1.10.
- Số câu và điểm của chương trong đề: [thông tin kỳ thi](../00-thong-tin-ky-thi.md).
