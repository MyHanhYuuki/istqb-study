# Chương 2: Quality Characteristics for AI-Based Systems

Bài học chương 2 CT-AI v2.0: các đặc tính chất lượng riêng cho AI theo ISO/IEC 25059, các thách thức khi dùng AI trong hệ liên quan an toàn, và cách viết acceptance criteria cho AI-based system.

- **Chứng chỉ**: CT-AI v2.0
- **Chương**: 2
- **LO**: AI-2.1.1, AI-2.1.2, AI-2.2.1 (3 LO, đều K2)
- **Loại**: lý thuyết
- **Thời gian**: 65 phút (45 phút theo syllabus + 20 phút câu luyện)

## Mục tiêu

Học xong bạn làm được:

1. Xếp một hành vi của AI-based system vào đúng đặc tính chất lượng của ISO/IEC 25059 (AI-2.1.1).
2. Giải thích năm thách thức riêng khi dùng AI trong hệ liên quan an toàn (AI-2.1.2).
3. Cho ví dụ acceptance criteria cho từng đặc tính AI và cho safety; nhận ra criteria dạng thống kê, ngưỡng (AI-2.2.1).

## Điểm phải nhớ

| Đặc tính (ISO/IEC 25059) | Thuộc đặc tính / góc nhìn | Ý chính | LO |
|---|---|---|---|
| AI functional correctness | Product quality | Không đòi chính xác tuyệt đối; xét cả output đúng và sai, đặt **ngưỡng chấp nhận được** cho output sai | AI-2.1.1 |
| Functional adaptability | Sub-characteristic mới của functional suitability (product quality) | Hệ **tự thích nghi** với thay đổi của môi trường vận hành **sau khi triển khai** | AI-2.1.1 |
| User controllability | Sub-characteristic mới của interaction capability (product quality) | Con người **hoặc agent bên ngoài** can thiệp vào hoạt động của hệ kịp thời | AI-2.1.1 |
| Transparency | Sub-characteristic mới của interaction capability (product quality) và của satisfaction (quality in use) | Mức độ thông tin phù hợp về hệ AI được truyền tới các bên liên quan | AI-2.1.1 |
| AI robustness | Sub-characteristic mới của reliability (product quality) | **Giữ được mức AI functional correctness** dù dữ liệu thiên lệch, adversarial, không hợp lệ, nhiễu bên ngoài, môi trường bất lợi, người vận hành dùng sai | AI-2.1.1 |
| Intervenability | Sub-characteristic mới của security (product quality) | **Operator** can thiệp kịp thời **để ngăn tổn hại hoặc nguy hiểm** | AI-2.1.1 |
| Societal and ethical risk mitigation | Sub-characteristic mới của freedom from risk (quality in use) | Trách nhiệm giải trình, công bằng, không phân biệt đối xử, quyền riêng tư, kiểm soát của con người, bền vững môi trường… | AI-2.1.1 |
| Năm thách thức safety | | Specification mơ hồ, non-determinism, self-learning, explainability và transparency, quy định đang thay đổi | AI-2.1.2 |
| Acceptance criteria cho AI | | Thường mang tính **thống kê, xác suất hoặc theo ngưỡng**, không nhị phân đạt / không đạt | AI-2.2.1 |

Ghi nhớ thêm: ISO/IEC 25059 mở rộng mô hình chất lượng của ISO/IEC 25010; trong bản 2023 của ISO/IEC 25010, "interaction capability" thay cho "usability" (mục 2.1.1).

## Giải thích chi tiết

### User controllability và intervenability khác nhau thế nào (AI-2.1.1)

Theo syllabus CT-AI v2.0 mục 2.1.1, cả hai đều có chữ "can thiệp kịp thời", nhưng trả lời hai câu hỏi khác nhau:
- **User controllability** trả lời "người dùng (hoặc agent bên ngoài) có **điều khiển** được hệ không".
- **Intervenability** trả lời "operator có **chặn được tổn hại** kịp thời không".

| | **User controllability** | **Intervenability** |
|---|---|---|
| Ý chính | Con người hoặc agent bên ngoài can thiệp vào hoạt động của hệ kịp thời | Operator can thiệp kịp thời để ngăn tổn hại hoặc nguy hiểm |
| Vấn đề nằm ở | Tương tác, quyền điều khiển | An toàn, chống tổn hại |
| Đặc tính cha | Interaction capability | Security |
| Ví dụ acceptance criteria syllabus nêu | Người giám sát giành quyền điều khiển drone tự hành trong 0,5 giây khi drone mất GPS | Robot vượt vùng an toàn thì dây chuyền dừng được trong 0,5 giây sau lệnh dừng |

**Ví dụ để phân biệt:**
- Xe tự lái cho tài xế cầm lại vô lăng bất cứ lúc nào bằng nút trên vô lăng → user controllability.
- Kỹ sư vận hành nhà máy bấm nút dừng khẩn khi robot AI đi lệch vào vùng có người → intervenability.

**Mẹo nhận ra trong đề thi:**
- "Prevent harm or hazard", "operator", "shut down" → intervenability.
- "Human or another external agent", "take control" → user controllability.
- **Bẫy:** cả hai có cùng mốc 0,5 giây trong ví dụ của syllabus; phân biệt bằng **mục đích** (điều khiển hay ngăn hại), không bằng con số.

Nguồn: CT-AI v2.0, mục 2.1.1, 2.2.1.

### AI functional correctness và AI robustness khác nhau thế nào (AI-2.1.1)

Theo syllabus mục 2.1.1, hai đặc tính trả lời hai câu hỏi khác nhau:
- **AI functional correctness**: "trong điều kiện bình thường, hệ đúng tới mức nào".
- **AI robustness**: "khi điều kiện xấu đi, hệ có **giữ được** mức đúng đó không".

| | **AI functional correctness** | **AI robustness** |
|---|---|---|
| Ý chính | Chấp nhận có tỷ lệ sai; đặt ngưỡng cho output sai | Duy trì mức AI functional correctness bất kể hoàn cảnh |
| Vấn đề nằm ở | Bản chất xác suất của ML | Dữ liệu thiên lệch, adversarial, không hợp lệ; nhiễu bên ngoài; môi trường bất lợi; người vận hành dùng sai |
| Đặc tính cha | Functional suitability (đã có, được điều chỉnh) | Reliability (sub-characteristic mới) |
| Ví dụ acceptance criteria | Accuracy 95 % cho hệ nhận diện ảnh; recall 90 % cho hệ dự đoán defect | Hệ cảnh báo xâm nhập vẫn trả kết quả dưới 1 giây khi mất kết nối cơ sở dữ liệu lỗ hổng 30 giây; thiết bị edge chuyển chế độ tiết kiệm thay vì sập khi quá 85 °C trong 10 giây |

**Ví dụ để phân biệt:**
- Model đọc biển số đúng 97 % trên ảnh ban ngày → đo AI functional correctness.
- Cùng model, ảnh mưa và đèn pha chói vẫn đúng ≥ 95 % → đo AI robustness.

**Mẹo nhận ra trong đề thi:**
- "Regardless of circumstances", "adversarial", "invalid inputs", "adverse conditions" → AI robustness.
- "Acceptable threshold of incorrect results" → AI functional correctness.

Nguồn: CT-AI v2.0, mục 2.1.1, 2.2.1, 3.3.

### Functional adaptability, transparency và societal and ethical risk mitigation (AI-2.1.1)

Theo syllabus mục 2.1.1, ba đặc tính này trả lời ba câu hỏi khác nhau: "hệ có tự thích nghi sau triển khai không", "các bên liên quan có đủ thông tin về hệ không", "hệ có giảm được rủi ro xã hội, đạo đức không".

| | **Functional adaptability** | **Transparency** | **Societal and ethical risk mitigation** |
|---|---|---|---|
| Ý chính | Tự thích nghi với thay đổi môi trường vận hành sau triển khai | Thông tin phù hợp về hệ AI được truyền tới bên liên quan | Giảm rủi ro xã hội và đạo đức trên nhiều mặt |
| Góc nhìn | Product quality | Product quality và quality in use | Quality in use |
| Đặc tính cha | Functional suitability | Interaction capability; satisfaction | Freedom from risk |
| Ví dụ acceptance criteria | Hệ quản lý động cơ thích nghi trong tối đa 20 giây khi vượt ngưỡng độ cao | API trả mã phiên bản model đang chạy kèm link tài liệu; đủ thông tin về model bên thứ ba và nguồn gốc dữ liệu huấn luyện | Hệ tuyên án tự động không phân biệt nhóm chủng tộc theo fairness metric đã định; chatbot đạt ≥ 95 % ở đánh giá red teaming nội bộ |

**Mẹo nhận ra trong đề thi:**
- "After deployment", "adapt to changes in its operational environment" → functional adaptability.
- "Information communicated to stakeholders", "provenance", "model version" → transparency.
- "Fairness", "non-discrimination", "privacy", "veto window", "red teaming score" → societal and ethical risk mitigation.
- **Bẫy:** ví dụ "lưới điện cho kỹ sư 30 giây để phủ quyết hành động AI loại critical" được syllabus xếp vào **societal and ethical risk mitigation** (thuộc nhóm "human control of technology"), dù nghe giống intervenability.

Nguồn: CT-AI v2.0, mục 2.1.1, 2.2.1.

### Hệ an toàn thông thường và hệ an toàn dùng AI khác nhau thế nào (AI-2.1.2)

Theo syllabus mục 2.1.2, cả hai đều có thể gây hại cho người, tài sản, môi trường. Khác nhau ở câu hỏi "có chứng minh được hành vi an toàn trước khi triển khai không": với hệ không dùng AI thì tốn công nhưng làm được; với AI có thêm năm thách thức.

| Thách thức | Vấn đề nằm ở | Cách xử lý syllabus nêu | Ví dụ |
|---|---|---|---|
| Specifications | Requirement bắt đầu từ mục tiêu mơ hồ, rồi nằm ngầm trong dữ liệu huấn luyện; traceability từ requirement tới cài đặt không đủ | (syllabus chỉ nêu vấn đề) | Không viết được "nhận ra người đi bộ khi nào" thành luật |
| Non-determinism | Khó bảo đảm hành vi chính xác; số ngẫu nhiên hoặc biến động nhỏ của input gây hành vi bất ngờ | (syllabus chỉ nêu vấn đề) | Model đã test kỹ vẫn phản ứng lạ với ảnh lệch vài pixel |
| Self-learning | Hành vi dần rời xa hành vi đã được kiểm thử | Quản lý cách học và dữ liệu; hoặc **safety guard** ngăn học / quyết định nguy hiểm | Bộ lọc kiểm duyệt nội dung chặn prompt |
| Explainability và transparency | Quyết định không minh bạch | Kỹ thuật explainable AI như LIME | LIME chưa phổ biến và có thể làm giảm hiệu năng hệ |
| Evolving regulations | Tiêu chuẩn functional safety trưởng thành chưa bao gồm AI, có chuẩn còn cấm | EU AI Act xếp AI làm thành phần an toàn (hàng không, thiết bị y tế, ô tô) vào **high-risk** | |

**Mẹo nhận ra trong đề thi:**
- "Requirements implicitly provided via training data", "inadequate traceability" → specifications.
- "Behavior moves away from the originally tested behavior" → self-learning.
- **Bẫy:** syllabus nói một số tiêu chuẩn functional safety **cấm** dùng AI; phương án "các tiêu chuẩn safety hiện hành đã có hướng dẫn đầy đủ cho AI" là sai.

Nguồn: CT-AI v2.0, mục 2.1.2.

### Acceptance criteria nhị phân và acceptance criteria cho AI (AI-2.2.1)

Theo syllabus mục 2.2, hai loại criteria trả lời câu hỏi "khi nào coi là đạt" theo hai cách:
- Phần mềm thông thường: thường **đạt / không đạt** cho từng hành vi.
- AI-based system: thường **thống kê, xác suất hoặc theo ngưỡng** (accuracy 95 %, thích nghi trong 20 giây, phủ quyết trong 30 giây).

| | **Criteria nhị phân** | **Criteria thống kê / ngưỡng** |
|---|---|---|
| Ý chính | Một hành vi đúng hoặc sai | Một tỷ lệ, xác suất, thời gian phải vượt hoặc nằm dưới ngưỡng |
| Vấn đề nằm ở | Đặc tả rõ ràng | Output xác suất, có tỷ lệ sai chấp nhận được |
| Cách kiểm thử | Một test case cho một kết quả | Nhiều test để có kết quả có ý nghĩa thống kê (xem chương 4, 6) |
| Lưu ý syllabus nêu | Vẫn dùng cho phần không phải AI (vd phần non-AI của hệ lái tuân ISO 26262-6 ở ASIL C) | Tạo thêm thách thức kiểm thử |

Ví dụ criteria cho **safety** syllabus nêu: phần non-AI của hệ điều khiển lái đạt ISO 26262-6 ASIL C; 100 % quan hệ input-output của model trong hệ điều khiển nhà máy điện hạt nhân được công cụ explainability ánh xạ với độ chính xác trung bình ≥ 99,9 %; tín hiệu điều khiển vượt giới hạn an toàn trên 10 % được phân tích và điều chỉnh trong 0,15 giây.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** chatbot hỏi đáp chính sách bảo hiểm có thể có criteria: accuracy ≥ 92 % trên bộ 600 câu hỏi đại diện (AI functional correctness); 100 % câu trả lời ghi phiên bản model trong log (transparency); từ chối ≥ 95 % prompt độc hại trong bộ red teaming (societal and ethical risk mitigation).

**Mẹo nhận ra trong đề thi:**
- Đề đưa một criteria cụ thể và hỏi "thuộc đặc tính nào": tìm động từ chính (adapt, take control, shut down, communicate, maintain under disruption, not discriminate).
- **Bẫy:** "Accuracy 95 %" là AI functional correctness; "vẫn dưới 1 giây khi mất kết nối cơ sở dữ liệu" được syllabus xếp vào AI robustness, dù có con số thời gian phản hồi.

Nguồn: CT-AI v2.0, mục 2.2, 2.2.1.

## Câu luyện tập

5 câu: 2 câu AI-2.1.1, 1 câu AI-2.1.2, 2 câu AI-2.2.1 (đều K2).

**Câu 1** · K2 · AI-2.1.1

A navigation assistant keeps producing correct route suggestions when part of its traffic data feed is corrupted. Which ISO/IEC 25059 quality characteristic does this behavior demonstrate?<br>
*Một trợ lý dẫn đường vẫn đưa ra gợi ý tuyến đường đúng khi một phần nguồn dữ liệu giao thông bị hỏng. Hành vi này thể hiện đặc tính chất lượng nào của ISO/IEC 25059?*

a) Functional adaptability<br>
*a) Functional adaptability*

b) AI robustness<br>
*b) AI robustness*

c) Transparency<br>
*c) Transparency*

d) User controllability<br>
*d) User controllability*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · AI-2.1.1

b) is correct: AI robustness is the ability to maintain AI functional correctness despite invalid data inputs or external interference.<br>
*b) đúng: AI robustness là khả năng giữ AI functional correctness dù dữ liệu đầu vào không hợp lệ hoặc có nhiễu bên ngoài.*

a) is about autonomously adapting to changes in the operational environment after deployment, not tolerating corrupted inputs.<br>
*a) nói về việc tự thích nghi với thay đổi của môi trường vận hành sau triển khai, không phải chịu được input hỏng.*

c) is about information communicated to stakeholders.<br>
*c) nói về thông tin truyền tới các bên liên quan.*

d) is about a human or external agent intervening in the system's functioning.<br>
*d) nói về việc con người hoặc agent bên ngoài can thiệp vào hoạt động của hệ.*

Nguồn: CT-AI v2.0, mục 2.1.1
</details>

**Câu 2** · K2 · AI-2.1.1

Which pairing of an AI-specific quality characteristic with its parent characteristic in ISO/IEC 25059 is correct?<br>
*Cặp nào ghép ĐÚNG một đặc tính chất lượng riêng cho AI với đặc tính cha của nó trong ISO/IEC 25059?*

a) Intervenability: a sub-characteristic of security<br>
*a) Intervenability: sub-characteristic của security*

b) AI robustness: a sub-characteristic of interaction capability<br>
*b) AI robustness: sub-characteristic của interaction capability*

c) User controllability: a sub-characteristic of freedom from risk<br>
*c) User controllability: sub-characteristic của freedom from risk*

d) Functional adaptability: a sub-characteristic of reliability<br>
*d) Functional adaptability: sub-characteristic của reliability*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · AI-2.1.1

a) is correct: intervenability is a new sub-characteristic of security.<br>
*a) đúng: intervenability là sub-characteristic mới của security.*

b) is wrong: AI robustness belongs to reliability.<br>
*b) sai: AI robustness thuộc reliability.*

c) is wrong: user controllability belongs to interaction capability; societal and ethical risk mitigation belongs to freedom from risk.<br>
*c) sai: user controllability thuộc interaction capability; societal and ethical risk mitigation mới thuộc freedom from risk.*

d) is wrong: functional adaptability belongs to functional suitability.<br>
*d) sai: functional adaptability thuộc functional suitability.*

Nguồn: CT-AI v2.0, mục 2.1.1
</details>

**Câu 3** · K2 · AI-2.1.2

An AI-based braking assistant was rigorously tested before release, but it keeps learning from driving data in the field. Which safety challenge does this situation MOST directly illustrate?<br>
*Một hệ hỗ trợ phanh dùng AI đã được kiểm thử kỹ trước khi phát hành, nhưng vẫn tiếp tục học từ dữ liệu lái xe ngoài thực tế. Tình huống này minh họa TRỰC TIẾP NHẤT thách thức an toàn nào?*

a) Vague specifications that weaken traceability to the implementation<br>
*a) Specification mơ hồ làm yếu traceability tới phần cài đặt*

b) Evolving regulations that classify such systems as high-risk<br>
*b) Quy định đang thay đổi, xếp các hệ như vậy vào nhóm high-risk*

c) Self-learning that progressively moves the behavior away from what was originally tested<br>
*c) Self-learning làm hành vi dần rời xa những gì đã được kiểm thử ban đầu*

d) Limited explainability because techniques such as LIME may reduce system performance<br>
*d) Explainability hạn chế vì các kỹ thuật như LIME có thể làm giảm hiệu năng hệ thống*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · AI-2.1.2

c) is correct: for self-learning systems, the safety integrity shown by pre-release testing is undermined as behavior moves away from the tested behavior.<br>
*c) đúng: với hệ tự học, mức an toàn mà kiểm thử trước phát hành chứng minh bị suy yếu khi hành vi rời xa hành vi đã kiểm thử.*

a), b) and d) are real challenges listed in the syllabus, but the scenario is about continued learning after release.<br>
*a), b) và d) đều là thách thức có trong syllabus, nhưng tình huống nói về việc tiếp tục học sau phát hành.*

Nguồn: CT-AI v2.0, mục 2.1.2
</details>

**Câu 4** · K2 · AI-2.2.1

Which acceptance criterion is the BEST example for the quality characteristic "transparency"?<br>
*Acceptance criterion nào là ví dụ PHÙ HỢP NHẤT cho đặc tính chất lượng "transparency"?*

a) The recommendation engine adapts its suggestions within one session after the user changes preferences<br>
*a) Hệ gợi ý điều chỉnh gợi ý trong cùng phiên sau khi người dùng đổi sở thích*

b) An operator can stop the warehouse robot within 0.5 seconds after it leaves its permitted working area<br>
*b) Operator dừng được robot kho trong 0,5 giây sau khi nó rời khu vực làm việc cho phép*

c) The model keeps 95% accuracy when 10% of the input images are blurred<br>
*c) Model giữ accuracy 95 % khi 10 % ảnh đầu vào bị mờ*

d) The service API returns the version of the deployed model and a link to its documentation<br>
*d) API dịch vụ trả về phiên bản model đang triển khai kèm link tài liệu*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · AI-2.2.1

d) is correct: transparency concerns appropriate information about the AI-based system communicated to stakeholders; the syllabus gives a similar example.<br>
*d) đúng: transparency là thông tin phù hợp về AI-based system được truyền tới các bên liên quan; syllabus có ví dụ tương tự.*

a) fits functional adaptability.<br>
*a) hợp với functional adaptability.*

b) fits intervenability.<br>
*b) hợp với intervenability.*

c) fits AI robustness.<br>
*c) hợp với AI robustness.*

Nguồn: CT-AI v2.0, mục 2.2.1
</details>

**Câu 5** · K2 · AI-2.2.1

Why are acceptance criteria for AI-based systems often expressed differently from those of conventional systems?<br>
*Vì sao acceptance criteria cho AI-based system thường được diễn đạt khác với criteria của conventional system?*

a) Because AI-based systems rarely need non-functional acceptance criteria<br>
*a) Vì AI-based system hiếm khi cần acceptance criteria phi chức năng*

b) Because they often need to be statistical, probabilistic or threshold-based rather than binary<br>
*b) Vì chúng thường cần mang tính thống kê, xác suất hoặc theo ngưỡng thay vì nhị phân*

c) Because ISO/IEC 25059 replaces quantitative thresholds for AI outputs with expert opinion as the basis for acceptance<br>
*c) Vì ISO/IEC 25059 thay ngưỡng định lượng cho output AI bằng ý kiến chuyên gia làm cơ sở chấp nhận*

d) Because safety is handled by regulators rather than by the acceptance criteria of an AI-based system<br>
*d) Vì an toàn do cơ quan quản lý lo, không nằm trong acceptance criteria của AI-based system*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · AI-2.2.1

b) is correct: the syllabus states that acceptance criteria for AI-based systems often need to be statistical, probabilistic or threshold-based rather than binary.<br>
*b) đúng: syllabus nói acceptance criteria cho AI-based system thường cần mang tính thống kê, xác suất hoặc theo ngưỡng thay vì nhị phân.*

a) is wrong: both functional and non-functional characteristics must be considered.<br>
*a) sai: phải xét cả đặc tính chức năng và phi chức năng.*

c) is wrong: ISO/IEC 25059 defines acceptable thresholds for incorrect results.<br>
*c) sai: ISO/IEC 25059 định nghĩa ngưỡng chấp nhận được cho kết quả sai.*

d) is wrong: the syllabus lists example acceptance criteria for safety.<br>
*d) sai: syllabus có ví dụ acceptance criteria cho safety.*

Nguồn: CT-AI v2.0, mục 2.2, 2.2.1
</details>

## Bẫy của chương này

- **User controllability và intervenability**: cùng "can thiệp kịp thời"; controllability thuộc interaction capability, intervenability thuộc security và nhằm ngăn tổn hại.
- **AI robustness thuộc reliability**, đo việc **giữ** mức đúng khi điều kiện xấu, không phải mức đúng trong điều kiện thường.
- **Transparency có ở cả hai góc nhìn** (product quality và quality in use); societal and ethical risk mitigation chỉ ở quality in use.
- **Functional adaptability là thích nghi sau triển khai**, không phải fine-tune trước phát hành.
- **Safety và self-learning**: hành vi rời xa bản đã test; giải pháp syllabus nêu là quản lý việc học hoặc safety guard.
- **Acceptance criteria AI thường là ngưỡng thống kê**; đừng chọn phương án đòi "100 % đúng" cho output của model.

## Nguồn

- Syllabus CT-AI v2.0 (2026-04-17), chương 2, mục 2.1.1, 2.1.2, 2.2.1.
- Số câu của chương trong đề: [thông tin kỳ thi](../00-thong-tin-ky-thi.md).
