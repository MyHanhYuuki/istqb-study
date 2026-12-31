# Chương 5: Input Data Testing for Machine Learning Systems

Bài học chương 5 CT-AI v2.0: rủi ro của dữ liệu đầu vào và cách kiểm thử giảm thiểu, testing for bias, data pipeline testing, data representativeness testing, dataset constraint testing và label correctness testing.

- **Chứng chỉ**: CT-AI v2.0
- **Chương**: 5
- **LO**: AI-5.1.1, AI-5.1.2, AI-5.1.3, AI-5.1.4, AI-5.1.5 (K3), AI-5.1.6 (6 LO: K2 5 · K3 1)
- **Loại**: lý thuyết
- **Thời gian**: 220 phút (180 phút theo syllabus, gồm bài hands-on, + 40 phút làm mẫu và câu luyện)

## Mục tiêu

Học xong bạn làm được:

1. Cho ví dụ cách kiểm thử dùng để giảm rủi ro của dữ liệu đầu vào (AI-5.1.1).
2. Giải thích cách test for bias: nguồn bias, các cách tiếp cận, disparate impact analysis (AI-5.1.2).
3. Tóm tắt các dạng data pipeline testing theo từng test level (AI-5.1.3).
4. Giải thích các bước kiểm thử tính đại diện của dữ liệu (AI-5.1.4).
5. **Áp dụng** dataset constraint testing: chọn đúng loại constraint cho một vấn đề dữ liệu (AI-5.1.5, K3).
6. Giải thích các cách label correctness testing (AI-5.1.6).

Bài hands-on HO-5.1.7 thuộc khóa học được công nhận, không có câu riêng trong đề.

## Điểm phải nhớ

| Ý | Nội dung | LO |
|---|---|---|
| Mục tiêu input data testing | Xác nhận dữ liệu dùng để huấn luyện, kiểm thử, dự đoán đủ chất lượng; gồm review, kỹ thuật thống kê, EDA, static và dynamic testing data pipeline | AI-5.1 |
| Bias | Khác biệt đối xử **không ngẫu nhiên, không công bằng** dựa trên thuộc tính nhạy cảm (giới tính, tuổi, chủng tộc); thường trái luật | AI-5.1.2 |
| Hai nguồn bias | Data bias (dữ liệu không đại diện, lệch lịch sử, bị đầu độc) · algorithmic bias (thuật toán, model, framework, vd ngưỡng điểm tín dụng) | AI-5.1.2 |
| Disparate impact analysis | Xác định thuộc tính nhạy cảm → tạo counterfactual → cho model chạy → phân tích nhiều test để có kết quả có ý nghĩa thống kê | AI-5.1.2 |
| Data pipeline testing | Nhiều lớp: design review → component → component integration → system → system integration → testing in production; kèm configuration management review | AI-5.1.3 |
| Training và operational pipeline | Training pipeline ưu tiên data integrity; operational pipeline ưu tiên reliability, performance, maintainability | AI-5.1.3 |
| Data representativeness | Ba bước: define target population → analyze data characteristics → apply statistical assessment (Chi-squared, Kolmogorov-Smirnov); làm **trước khi huấn luyện** | AI-5.1.4 |
| Dataset constraint | Single-value (missing, range, type) · multi-value (sum, count, duplicate, useful, outlier) · comparison (greater than, correlate) | AI-5.1.5 |
| Label correctness | Expert review, multiple annotation (đo IAA: Cohen's Kappa, % đồng thuận), risk-based prioritization, data distribution analysis, automated rule-based, model loss analysis, model confidence score analysis | AI-5.1.6 |

## Giải thích chi tiết

### Rủi ro dữ liệu đầu vào và cách giảm thiểu (AI-5.1.1)

Theo syllabus CT-AI v2.0 mục 5.1.1, bảng rủi ro trả lời hai câu hỏi: "dữ liệu có thể hỏng kiểu gì" và "dùng loại kiểm thử nào để giảm".

| Rủi ro (ví dụ syllabus nêu) | Cách giảm thiểu |
|---|---|
| Defect trong dữ liệu huấn luyện gây bias; vấn đề trong thuật toán, model, framework gây bất công có hệ thống | Testing for bias (5.1.2) |
| Dữ liệu từ nguồn không đáng tin; dữ liệu quản lý kém | Data provenance testing |
| Dữ liệu huấn luyện bị đầu độc (poisoned) | A/B testing (6.1.9), data provenance testing, EDA (3.2.1), tấn công trong red teaming (4.2.2) |
| Dataset không nhất quán nội bộ; dữ liệu ngoài khoảng; sai kiểu dữ liệu | Dataset constraint testing (5.1.5) |
| Chọn đặc trưng chưa tối ưu | Feature testing |
| Dataset mất cân bằng do thiếu lớp; dataset lệch do augmentation; thiếu dữ liệu; chỉ tập trung một phần use case; không phủ đủ dải giá trị | Data representativeness testing (5.1.4) |
| Hướng dẫn gán nhãn kém; dữ liệu mơ hồ; gán nhãn kém gây nhãn sai, không nhất quán | Label correctness testing (5.1.6) |
| Thiết kế, tích hợp kém gây lỗi pipeline; lỗi chất lượng dữ liệu làm hỏng output pipeline; pipeline suy giảm hiệu năng khi vận hành; xâm nhập bảo mật hoặc thay đổi không kiểm soát | Data pipeline testing (5.1.3) |

**Mẹo nhận ra trong đề thi:**
- "Untrustworthy source", "poorly managed" → data provenance testing.
- "Out of range", "wrong type", "inconsistent" → dataset constraint testing.
- "Missing data", "imbalanced", "subset of use cases" → data representativeness testing.
- **Bẫy:** "missing data" trong bảng 5.1.1 được xếp vào **data representativeness testing**, dù dataset constraint testing cũng có constraint "missing" cho từng giá trị. Đọc kỹ: thiếu cả vùng dữ liệu (representativeness) hay thiếu giá trị trong một bản ghi (constraint).

Nguồn: CT-AI v2.0, mục 5.1.1, 5.1.5.

### Data bias và algorithmic bias; các cách test for bias (AI-5.1.2)

Theo syllabus mục 5.1.2, hai nguồn bias trả lời câu hỏi "sự bất công đến từ đâu":

| | **Data bias** | **Algorithmic bias** |
|---|---|---|
| Ý chính | Defect trong dữ liệu huấn luyện | Defect trong thuật toán, model hoặc framework gây bất công có hệ thống |
| Ví dụ syllabus nêu | Dữ liệu không đại diện, lệch lịch sử, bị đầu độc có chủ ý | Thuật toán dùng ngưỡng quyết định theo điểm tín dụng trong hệ duyệt vay |

Các cách test for bias syllabus liệt kê:
- **Review** toàn bộ ML workflow, nhất là khâu chuẩn bị dữ liệu.
- **Review tài liệu dataset**: dữ liệu thu thập, gán nhãn thế nào, đại diện cho nhóm người nào.
- **Static analysis** code chuẩn bị dữ liệu và code model, tìm anti-pattern, xử lý sai thuộc tính nhạy cảm.
- **EDA** dữ liệu huấn luyện bằng trực quan hóa và clustering, tìm mất cân bằng, phân phối lệch, nhóm bất thường theo thuộc tính nhạy cảm.
- **Dynamic testing**: cho model chạy với dataset đã biết là không bias và đại diện, tìm khác biệt có ý nghĩa thống kê giữa các nhóm; bắt được bias **bất kể** nó vào từ dữ liệu hay từ phát triển model.
- **Label correctness testing** (5.1.6): tìm nhãn sai làm model học liên hệ sai giữa thuộc tính và kết quả.
- **Disparate impact analysis**: bốn bước ở bảng "Điểm phải nhớ"; áp được cho **tổ hợp** thuộc tính nhạy cảm; cẩn thận counterfactual phi thực tế, vì model có thể phản ứng với sự phi thực tế đó thay vì với bias.

**Ví dụ để phân biệt:**
- Hồ sơ vay giống hệt nhau, chỉ đổi giới tính nam → nữ, chạy nhiều lần, tỷ lệ duyệt chênh có ý nghĩa thống kê → disparate impact analysis phát hiện bias.
- Biểu đồ cho thấy 90 % ảnh huấn luyện là da sáng (ví dụ minh họa của tác giả, không có trong syllabus) → EDA phát hiện khả năng data bias.

**Mẹo nhận ra trong đề thi:**
- "Counterfactual", "change a sensitive attribute" → disparate impact analysis.
- **Bẫy:** dynamic testing **không** chỉ ra bias đến từ dữ liệu hay từ model; nó phát hiện bias trong output.

Nguồn: CT-AI v2.0, mục 5.1.2.

### Data pipeline testing qua các test level (AI-5.1.3)

Theo syllabus mục 5.1.3, data pipeline testing theo cách nhiều lớp; mỗi lớp trả lời một câu hỏi khác nhau:

| Lớp | Câu hỏi | Việc syllabus nêu |
|---|---|---|
| Design review | Thiết kế pipeline có ổn không | Review ở pha thiết kế |
| Component testing | Từng mảnh có đúng không | Thành phần nạp dữ liệu, script biến đổi, giao tiếp sensor; code review, static analysis, test riêng cho phần cứng; kiểm logic biến đổi, luật validation, xử lý lỗi, lỗ hổng cho malware hoặc dữ liệu đầu độc |
| Component integration testing | Dữ liệu chảy qua giao diện nội bộ có đúng không | Phát hiện giao diện lệch, giả định sai giữa các thành phần |
| System testing | Cả pipeline lắp xong có chạy đúng không | Smoke test; functional (biến đổi, định tuyến dữ liệu); non-functional (tải, mở rộng, bảo mật); **fault injection** (dữ liệu hỏng); **back-to-back** so pipeline vận hành với pipeline huấn luyện |
| System integration testing | Pipeline có làm việc đúng với bên ngoài không | Nguồn dữ liệu, lưu trữ, công cụ giám sát, bên tiêu thụ như ML model |
| Testing in production | Bản đang chạy có ổn không | Back-to-back so với bản trước; **A/B testing** bản mới với baseline; công cụ giám sát real-time |
| Configuration management review | Có dùng đúng phiên bản không | Đúng code pipeline, cấu hình, dataset ở training, testing, production |

- Chiến lược test phải hợp mục đích pipeline: training pipeline (thường là prototype thăm dò) tập trung **data integrity**; operational pipeline ưu tiên **reliability, performance, maintainability**.

**Mẹo nhận ra trong đề thi:**
- "Simulating defective data inputs" → fault injection ở system testing.
- "Compares operational pipeline against training pipeline" → back-to-back ở system testing.
- **Bẫy:** back-to-back xuất hiện hai lần: system testing (vận hành vs huấn luyện) và testing in production (so với bản trước).

Nguồn: CT-AI v2.0, mục 5.1.3.

### Kiểm thử tính đại diện của dữ liệu (AI-5.1.4)

Theo syllabus mục 5.1.4, data representativeness testing trả lời câu hỏi "dữ liệu train / validation / test giống dữ liệu thật lúc vận hành tới đâu". Nó xử lý: dataset lệch, thiếu dữ liệu, phân phối đặc trưng không cân xứng, thiếu kịch bản vận hành, lớp mất cân bằng.

| Bước | Việc chính |
|---|---|
| 1. Define the target population | Hiểu use case, bối cảnh vận hành, người dùng cuối, môi trường; xác định phân phối dữ liệu vận hành và edge case quan trọng bằng cách hỏi chuyên gia, phân tích dữ liệu hệ hiện có, dùng benchmark dataset đáng tin (vd NIST); **stratified sampling** dữ liệu tham chiếu để có baseline phủ mọi nhóm con |
| 2. Analyze data characteristics | EDA trên tập đang đánh giá và tập tham chiếu; histogram, scatter plot; xem quan hệ, tương quan đặc trưng cần giữ; tìm bất thường, khoảng trống, chỗ tập trung lạ |
| 3. Apply statistical assessment techniques | Kiểm định Chi-squared, Kolmogorov-Smirnov để so phân phối; kiểm mất cân bằng (nhất là classification); kiểm phủ đủ kịch bản thường gặp và edge / boundary case |

- **Khi nào**: **trước khi huấn luyện**, để không xây model trên dữ liệu không đại diện. Sau triển khai, giám sát liên tục dữ liệu vận hành để phát hiện data drift (6.1.7).

**Mẹo nhận ra trong đề thi:**
- "Target population", "stratified sampling", "Chi-squared, Kolmogorov-Smirnov" → representativeness.
- **Bẫy:** thời điểm chính là **trước** huấn luyện; phương án "chỉ làm sau khi model đã triển khai" là sai.

Nguồn: CT-AI v2.0, mục 5.1.4.

### Single-value, multi-value và comparison constraint (AI-5.1.5)

Theo syllabus mục 5.1.5, dataset constraint testing kiểm dữ liệu có tuân luật định trước không, nhằm bảo đảm tính toàn vẹn và nhất quán. Constraint giống database schema, đóng vai trò mô hình logic của dữ liệu. Ba nhóm trả lời câu hỏi "luật xét bao nhiêu giá trị":

| | **Single-value constraint** | **Multi-value constraint** | **Comparison constraint** (dạng đặc biệt của multi-value) |
|---|---|---|---|
| Ý chính | Một giá trị của một thuộc tính trong một bản ghi | Nhiều giá trị, thường của một thuộc tính trên nhiều bản ghi | So giá trị của thuộc tính khác nhau |
| Các loại | **Missing**: thiếu giá trị, thiếu thuộc tính · **Range**: trong khoảng cho phép · **Type**: đúng kiểu (integer không được là chuỗi hay số thực) | **Sum**: tổng bằng / vượt / không vượt một giá trị · **Count**: số giá trị khác null · **Duplicate**: bản ghi hoặc giá trị trùng, gần trùng, giới hạn số được phép (thường 0) · **Useful**: thuộc tính phải có giá trị lặp lại; mọi giá trị đều duy nhất (như ID, timestamp) thì không có pattern để học · **Outlier**: giá trị là outlier thống kê | **Greater than**: giá trị thuộc tính này lớn hơn thuộc tính kia · **Correlate**: giá trị hai thuộc tính tương quan |
| Ví dụ syllabus nêu | Thuộc tính khai báo integer thì không nhận chuỗi | Tổng điểm một chặng Formula 1 không vượt 102 và phải lớn hơn 50,5 | Số dòng code của chương trình lớn hơn số dòng code có defect; học sinh có điểm cao hơn trung bình ít nhất 1,33 độ lệch chuẩn thì grade là "A" |

- Làm tay được, nhưng dataset lớn nên thường **tự động hóa trong data pipeline**; công cụ báo cho data scientist (bất thường dữ liệu huấn luyện) hoặc nhân viên vận hành (vấn đề dữ liệu vận hành).

**Mẹo nhận ra trong đề thi:**
- Xét **một ô** → single-value; xét **cả cột** → multi-value; xét **hai cột với nhau** → comparison.
- **Bẫy:** cột "customer_id" toàn giá trị duy nhất **vi phạm** constraint "useful" (không có giá trị lặp), dù nghe như dữ liệu "sạch".
- **Bẫy:** "Outlier" là multi-value (cần biết phân phối cả cột), khác "range" là single-value.

Nguồn: CT-AI v2.0, mục 5.1.5.

### Expert review, multiple annotation và cách dùng model để tìm nhãn sai (AI-5.1.6)

Theo syllabus mục 5.1.6, nhãn đúng là thiết yếu cho supervised learning; nhãn sai hoặc không nhất quán làm giảm hiệu năng và khả năng tổng quát hóa. Các cách trả lời câu hỏi "ai / cái gì phát hiện nhãn sai":

| | **Do người** | **Dựa trên dữ liệu, luật** | **Dựa trên model** |
|---|---|---|---|
| Cách | **Expert review**: chuyên gia hoặc người gán nhãn được đào tạo review **một mẫu** dữ liệu · **Multiple annotation**: nhiều người gán nhãn độc lập rồi so theo kiểu back-to-back; đo inter-annotator agreement (IAA) bằng Cohen's Kappa hoặc % đồng thuận | **Data distribution analysis**: so phân phối nhãn với dataset tương tự · **Automated rule-based tests**: vd bounding box không chồng nhau, không vượt biên ảnh | **Model loss analysis**: điểm có loss cao khi huấn luyện có thể bị gán sai · **Model confidence score analysis**: điểm có độ tin cậy thấp có thể bị gán sai, mơ hồ, hoặc nằm ngoài phân phối huấn luyện |
| Lưu ý | IAA thấp chỉ ra hướng dẫn gán nhãn có defect, dữ liệu mơ hồ, hoặc gán nhãn kém | Cần có dataset tương đương để so phân phối | Dùng khi model đang phát triển |

- **Risk-based prioritization**: chọn mẫu cho expert review và multiple annotation theo khả năng gán sai (điểm mơ hồ, gần ranh giới lớp) và theo tác động tới thành công hoặc an toàn của ứng dụng.
- **Kết hợp** thường hiệu quả nhất: expert review sớm để lập hướng dẫn gán nhãn rõ → IAA từ multiple annotation để tinh chỉnh quy trình → cách dựa trên model khi model phát triển.

**Mẹo nhận ra trong đề thi:**
- "Cohen's Kappa", "inter-annotator agreement" → multiple annotation.
- "High loss during training" → model loss analysis; "low prediction confidence" → model confidence score analysis.
- **Bẫy:** low IAA không chỉ do người gán kém; có thể do hướng dẫn gán nhãn có defect hoặc dữ liệu mơ hồ.

Nguồn: CT-AI v2.0, mục 5.1.6.

## Làm mẫu (AI-5.1.5, K3)

### Chọn constraint cho dataset hồ sơ vay

Dataset huấn luyện model duyệt vay có các cột: `application_id`, `age`, `monthly_income`, `loan_amount`, `approved_amount`, `branch_code`. Nhóm muốn tự động kiểm các luật sau trong data pipeline:

| Luật cần kiểm | Loại constraint | Nhóm | Lý do |
|---|---|---|---|
| `age` phải từ 18 tới 75 | Range | Single-value | Xét một giá trị trong một bản ghi |
| `monthly_income` không được trống | Missing | Single-value | Xét một ô có giá trị hay không |
| `loan_amount` phải là số, không phải chuỗi "N/A" | Type | Single-value | Kiểm kiểu của một giá trị |
| Không có hai hồ sơ giống hệt nhau | Duplicate | Multi-value | Xét nhiều bản ghi |
| `application_id` khác nhau ở mọi dòng nên không dùng làm đặc trưng | Useful | Multi-value | Mọi giá trị duy nhất, không có pattern để học |
| `approved_amount` không lớn hơn `loan_amount` | Greater than (dạng so sánh hai thuộc tính) | Comparison | So hai thuộc tính trong cùng bản ghi |
| Tổng số hồ sơ khác null của mỗi đợt nạp ít nhất 1.000 | Count | Multi-value | Đếm giá trị khác null trên nhiều bản ghi |
| `monthly_income` = 900 triệu/tháng trong khi đa số dưới 50 triệu | Outlier | Multi-value | Cần phân phối của cả cột |

Cách làm: (1) đọc luật xét một ô, một cột hay hai cột; (2) chọn nhóm; (3) chọn loại cụ thể trong nhóm.

## Câu luyện tập

7 câu: mỗi LO một câu, thêm một câu K3 cho AI-5.1.5 (câu 5, 6).

**Câu 1** · K2 · AI-5.1.1

A team suspects that part of its training data was collected from an unreliable public website and may not be trustworthy. Which test approach from the syllabus BEST addresses this risk?<br>
*Một nhóm nghi một phần dữ liệu huấn luyện được thu thập từ một trang web công khai không đáng tin và có thể không đáng tin cậy. Cách kiểm thử nào trong syllabus xử lý rủi ro này TỐT NHẤT?*

a) Label correctness testing<br>
*a) Label correctness testing*

b) Data provenance testing<br>
*b) Data provenance testing*

c) Dataset constraint testing<br>
*c) Dataset constraint testing*

d) Feature testing<br>
*d) Feature testing*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · AI-5.1.1

b) is correct: the syllabus maps training data acquired from untrustworthy sources to data provenance testing.<br>
*b) đúng: syllabus ghép rủi ro dữ liệu huấn luyện lấy từ nguồn không đáng tin với data provenance testing.*

a) addresses poor labelling and inconsistent labels. c) addresses wrong data types and out-of-range data. d) addresses sub-optimal feature selection.<br>
*a) xử lý gán nhãn kém, nhãn không nhất quán. c) xử lý sai kiểu và dữ liệu ngoài khoảng. d) xử lý việc chọn đặc trưng chưa tối ưu.*

Nguồn: CT-AI v2.0, mục 5.1.1
</details>

**Câu 2** · K2 · AI-5.1.2

A tester takes loan applications, changes only the applicant's gender in each one, submits both versions to the model many times and analyzes whether approval rates differ significantly. Which approach is this?<br>
*Một tester lấy các hồ sơ vay, chỉ đổi giới tính người vay trong mỗi hồ sơ, gửi cả hai phiên bản cho model nhiều lần rồi phân tích tỷ lệ duyệt có khác biệt đáng kể không. Đây là cách tiếp cận nào?*

a) Exploratory data analysis<br>
*a) Exploratory data analysis*

b) Review of dataset documentation<br>
*b) Review tài liệu của dataset*

c) Disparate impact analysis<br>
*c) Disparate impact analysis*

d) Static analysis<br>
*d) Static analysis*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · AI-5.1.2

c) is correct: disparate impact analysis identifies sensitive attributes, generates counterfactuals, runs them through the model and analyzes multiple results for statistical significance.<br>
*c) đúng: disparate impact analysis xác định thuộc tính nhạy cảm, tạo counterfactual, cho model chạy và phân tích nhiều kết quả để có ý nghĩa thống kê.*

a), b) and d) are also bias test approaches, but they examine the data, documentation or code rather than model outputs for counterfactuals.<br>
*a), b) và d) cũng là cách test for bias, nhưng chúng xem dữ liệu, tài liệu hoặc code chứ không xem output của model với counterfactual.*

Nguồn: CT-AI v2.0, mục 5.1.2
</details>

**Câu 3** · K2 · AI-5.1.3

During system testing of a data pipeline, the team deliberately feeds corrupted records into the pipeline to check whether data integrity is maintained. Which form of testing is this?<br>
*Trong lúc system testing một data pipeline, nhóm cố tình đưa bản ghi hỏng vào pipeline để kiểm tra tính toàn vẹn dữ liệu có được giữ không. Đây là dạng kiểm thử nào?*

a) Fault injection testing<br>
*a) Fault injection testing*

b) Smoke testing<br>
*b) Smoke testing*

c) Configuration management review<br>
*c) Configuration management review*

d) A/B testing<br>
*d) A/B testing*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · AI-5.1.3

a) is correct: fault injection testing measures pipeline robustness by simulating defective data inputs.<br>
*a) đúng: fault injection testing đo độ vững của pipeline bằng cách mô phỏng input dữ liệu có defect.*

b) confirms basic pipeline functionality. c) checks that the correct code versions, configurations and datasets are used. d) compares new pipeline iterations against baselines on live data.<br>
*b) xác nhận chức năng cơ bản của pipeline. c) kiểm việc dùng đúng phiên bản code, cấu hình, dataset. d) so phiên bản pipeline mới với baseline trên dữ liệu thật.*

Nguồn: CT-AI v2.0, mục 5.1.3
</details>

**Câu 4** · K2 · AI-5.1.4

When should data representativeness testing primarily be performed, according to the syllabus?<br>
*Theo syllabus, data representativeness testing nên được thực hiện chủ yếu vào lúc nào?*

a) After deployment, once enough operational data has been collected from real users<br>
*a) Sau khi triển khai, khi đã thu đủ dữ liệu vận hành từ người dùng thật*

b) During system integration testing of the data pipeline<br>
*b) Trong system integration testing của data pipeline*

c) After the model has been tuned, so that it can replace the final testing with the test dataset<br>
*c) Sau khi model đã được tune xong, để có thể thay thế bước kiểm thử cuối cùng bằng test dataset*

d) Before model training, with continuous monitoring of operational input data after deployment<br>
*d) Trước khi huấn luyện model, kèm giám sát liên tục dữ liệu vận hành sau khi triển khai*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · AI-5.1.4

d) is correct: it should be performed before model training to prevent building models on unrepresentative data; after deployment, operational input data should be monitored to detect data drift.<br>
*d) đúng: nên làm trước khi huấn luyện để không xây model trên dữ liệu không đại diện; sau triển khai, giám sát dữ liệu vận hành để phát hiện data drift.*

a), b) and c) are not the timing described in the syllabus.<br>
*a), b) và c) không phải thời điểm syllabus mô tả.*

Nguồn: CT-AI v2.0, mục 5.1.4
</details>

**Câu 5** · K3 · AI-5.1.5

A dataset of exam results has the attributes student_id, score (integer from 0 to 100) and grade (A to F). The team defines these checks:<br>
*Một dataset kết quả thi có các thuộc tính student_id, score (số nguyên từ 0 tới 100) và grade (A tới F). Nhóm định nghĩa các kiểm tra sau:*

1. No score value is below 0 or above 100<br>
*1. Không có giá trị score nào dưới 0 hoặc trên 100*

2. Students with a score far above the mean have the grade A<br>
*2. Học sinh có score cao hơn hẳn trung bình thì có grade A*

3. student_id is unique in every record, so it is checked for usefulness as a feature<br>
*3. student_id duy nhất ở mọi bản ghi, nên được kiểm xem có hữu ích làm đặc trưng không*

4. No two records are identical<br>
*4. Không có hai bản ghi giống hệt nhau*

Which option correctly classifies the checks?<br>
*Lựa chọn nào phân loại ĐÚNG các kiểm tra?*

a) 1 range (single-value), 2 correlate (comparison), 3 useful (multi-value), 4 duplicate (multi-value)<br>
*a) 1 range (single-value), 2 correlate (comparison), 3 useful (multi-value), 4 duplicate (multi-value)*

b) 1 outlier (multi-value), 2 greater than (comparison), 3 duplicate (multi-value), 4 count (multi-value)<br>
*b) 1 outlier (multi-value), 2 greater than (comparison), 3 duplicate (multi-value), 4 count (multi-value)*

c) 1 range (single-value), 2 sum (multi-value), 3 type (single-value), 4 duplicate (multi-value)<br>
*c) 1 range (single-value), 2 sum (multi-value), 3 type (single-value), 4 duplicate (multi-value)*

d) 1 type (single-value), 2 correlate (comparison), 3 missing (single-value), 4 useful (multi-value)<br>
*d) 1 type (single-value), 2 correlate (comparison), 3 missing (single-value), 4 useful (multi-value)*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K3 · AI-5.1.5

a) is correct: check 1 tests that a single value is in a range; check 2 tests that values of two attributes correlate (the syllabus gives a similar marks/grade example); check 3 is the "useful" constraint, since an attribute where every value is unique gives no useful pattern; check 4 is the duplicate constraint.<br>
*a) đúng: kiểm tra 1 xét một giá trị có nằm trong khoảng; kiểm tra 2 xét giá trị hai thuộc tính tương quan (syllabus có ví dụ điểm / grade tương tự); kiểm tra 3 là constraint "useful", vì thuộc tính có mọi giá trị duy nhất không cho pattern hữu ích; kiểm tra 4 là constraint duplicate.*

b) misclassifies 1, 3 and 4. c) misclassifies 2 and 3. d) misclassifies 1, 3 and 4.<br>
*b) xếp sai 1, 3 và 4. c) xếp sai 2 và 3. d) xếp sai 1, 3 và 4.*

Nguồn: CT-AI v2.0, mục 5.1.5
</details>

**Câu 6** · K3 · AI-5.1.5

A dataset records the points awarded to each driver in a race. The rules state that the total of all points awarded in a race must exceed 50.5 and must not exceed 102. Which dataset constraint should be implemented to check this rule?<br>
*Một dataset ghi số điểm trao cho từng tay đua trong một chặng. Luật nói tổng mọi điểm được trao trong một chặng phải lớn hơn 50,5 và không được vượt 102. Nên cài dataset constraint nào để kiểm luật này?*

a) A range constraint applied to each driver's points<br>
*a) Một range constraint áp cho điểm của từng tay đua*

b) An outlier constraint that identifies drivers with unusually high points in each race and season<br>
*b) Một outlier constraint tìm các tay đua có điểm cao bất thường trong mỗi chặng và mùa giải*

c) A greater than constraint comparing points with the race number<br>
*c) Một greater than constraint so điểm với số thứ tự chặng*

d) A sum constraint applied to the points of all drivers in the race<br>
*d) Một sum constraint áp cho điểm của mọi tay đua trong chặng*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K3 · AI-5.1.5

d) is correct: a sum constraint tests that the sum of all values equals, exceeds or does not exceed a specified value; the syllabus uses this Formula 1 example.<br>
*d) đúng: sum constraint kiểm tổng mọi giá trị bằng, vượt hoặc không vượt một giá trị định trước; syllabus dùng ví dụ Formula 1 này.*

a) checks single values, not the total. c) compares two attributes, which is not the rule. b) finds statistical outliers, not a limit on the total.<br>
*a) kiểm từng giá trị, không kiểm tổng. c) so hai thuộc tính, không phải luật này. b) tìm outlier thống kê, không phải giới hạn tổng.*

Nguồn: CT-AI v2.0, mục 5.1.5
</details>

**Câu 7** · K2 · AI-5.1.6

Three annotators independently label the same medical images, and Cohen's Kappa shows low agreement. What does the syllabus say this can indicate?<br>
*Ba người gán nhãn độc lập gán nhãn cùng một bộ ảnh y tế, và Cohen's Kappa cho thấy mức đồng thuận thấp. Syllabus nói điều này có thể cho thấy gì?*

a) That the model is overfitting the training data<br>
*a) Model đang overfit dữ liệu huấn luyện*

b) That the dataset is too large for multiple annotation<br>
*b) Dataset quá lớn để làm multiple annotation*

c) That expert review is no longer necessary for this dataset because the annotators have already completed the labelling<br>
*c) Không còn cần expert review cho dataset này vì những người gán nhãn đã gán xong*

d) Defects in the labelling guidelines, ambiguous data or poor annotation<br>
*d) Defect trong hướng dẫn gán nhãn, dữ liệu mơ hồ, hoặc gán nhãn kém*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · AI-5.1.6

d) is correct: low inter-annotator agreement scores can indicate defects in labelling guidelines, ambiguous data or poor annotation.<br>
*d) đúng: điểm inter-annotator agreement thấp có thể cho thấy defect trong hướng dẫn gán nhãn, dữ liệu mơ hồ hoặc gán nhãn kém.*

a) is detected by comparing performance on test and validation data (6.1.8). b) is not stated. c) is wrong: combining approaches is often most effective.<br>
*a) được phát hiện bằng cách so hiệu năng trên dữ liệu test và validation (6.1.8). b) syllabus không nói. c) sai: kết hợp các cách thường hiệu quả nhất.*

Nguồn: CT-AI v2.0, mục 5.1.6, 6.1.8
</details>

## Bẫy của chương này

- **Missing data ở 5.1.1 thuộc data representativeness**, constraint "missing" ở 5.1.5 là single-value.
- **Dynamic testing phát hiện bias trong output** bất kể nguồn; disparate impact dùng counterfactual và cần ý nghĩa thống kê.
- **Back-to-back trong pipeline có hai chỗ**: system testing và testing in production.
- **Representativeness làm trước khi huấn luyện**, sau triển khai thì giám sát drift.
- **Cột ID duy nhất vi phạm constraint "useful"**.
- **Outlier là multi-value, range là single-value**.
- **IAA thấp có ba nguyên nhân syllabus nêu**, không chỉ người gán kém.

## Nguồn

- Syllabus CT-AI v2.0 (2026-04-17), chương 5, mục 5.1 tới 5.1.6.
- Số câu và điểm của chương trong đề: [thông tin kỳ thi](../00-thong-tin-ky-thi.md).
