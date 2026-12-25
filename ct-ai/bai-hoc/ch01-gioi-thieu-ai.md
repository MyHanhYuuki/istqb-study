# Chương 1: Introduction to Artificial Intelligence (AI)

Bài học chương 1 CT-AI v2.0: AI-based system khác conventional system ở đâu, các mức AI, các công nghệ AI và GenAI, phần cứng, nơi phát triển và host model, ML development framework, quy định và tiêu chuẩn.

- **Chứng chỉ**: CT-AI v2.0
- **Chương**: 1
- **LO**: AI-1.1.1, AI-1.1.2, AI-1.1.3, AI-1.1.4, AI-1.1.5, AI-1.1.6, AI-1.1.7, AI-1.1.8 (8 LO, đều K2)
- **Loại**: lý thuyết
- **Thời gian**: 150 phút (120 phút theo syllabus + 30 phút câu luyện)

## Mục tiêu

Học xong bạn làm được:

1. Chỉ ra điểm khác giữa AI-based system và conventional system: cách tạo hành vi, tính dự đoán được, explainability, adaptability (AI-1.1.1).
2. Xếp một hệ thống vào narrow AI, general AI hay super AI; biết frontier AI thuộc nhóm nào (AI-1.1.2).
3. Giải thích các loại công nghệ AI: ML, deep learning, GenAI, NLP, computer vision, fuzzy logic, search, expert system, agentic AI (AI-1.1.3).
4. Giải thích GenAI: công nghệ nền (GAN, diffusion, transformer) và các mối lo xã hội, đạo đức (AI-1.1.4).
5. So sánh CPU, GPU, phần cứng chuyên cho AI và neuromorphic processor (AI-1.1.5).
6. So sánh các cách phát triển và host model: bên thứ ba / tự làm, local / cloud public / cloud private / hybrid (AI-1.1.6).
7. Tóm tắt chức năng của ML development framework và tiêu chí chọn (AI-1.1.7).
8. Giải thích vai trò của soft law, EU AI Act và tiêu chuẩn kỹ thuật với việc phát triển và kiểm thử AI (AI-1.1.8).

## Điểm phải nhớ

| Ý | Nội dung | LO |
|---|---|---|
| Conventional system | Lập trình mệnh lệnh (imperative), người viết từng bước, có if-then-else, vòng lặp; hành vi tất định, dễ hiểu | AI-1.1.1 |
| AI-based system (dùng ML) | Không theo luật viết sẵn, **học pattern từ dữ liệu**; dựa vào suy luận xác suất, thống kê; output không luôn dự đoán được | AI-1.1.1 |
| Explainability | Model có thể có hàng tỷ tham số, khó hiểu bên trong ("black-box"); là trọng tâm của quy định AI | AI-1.1.1 |
| Adaptability | Conventional system tĩnh, cập nhật tay; AI-based system có thể tự học, nên **cần giám sát liên tục** | AI-1.1.1 |
| Narrow AI (weak AI) | Làm một việc cụ thể; **mọi hệ AI đang triển khai hiện nay** đều là narrow AI; frontier AI là tập con của narrow AI | AI-1.1.2 |
| General AI (strong AI) | Làm được phần lớn việc trí tuệ của con người, không cần huấn luyện lại cho từng việc; **chưa có** | AI-1.1.2 |
| Super AI | Tự cải tiến liên tục không cần con người can thiệp, vượt trí tuệ người; không bắt buộc cần Internet; điểm chuyển từ general sang super gọi là technological singularity | AI-1.1.2 |
| Deep learning | Tập con của ML, dùng deep neural network: CNN (ảnh), RNN (dữ liệu tuần tự), transformer (phụ thuộc xa trong chuỗi) | AI-1.1.3 |
| Agentic AI | Agent tự lập kế hoạch, suy luận, hành động để đạt mục tiêu trong môi trường động | AI-1.1.3 |
| Công nghệ GenAI | GAN (hai mạng đối kháng), diffusion (thêm rồi khử nhiễu), transformer (self-attention, nền của LLM) | AI-1.1.4 |
| Mối lo GenAI | Lạm dụng (deepfake, tin sai), việc làm của lao động trí óc, bền vững (năng lượng, carbon) | AI-1.1.4 |
| Phần cứng hợp ML | Xử lý cấu trúc dữ liệu lớn, song song quy mô lớn, số học độ chính xác thấp (quantization) | AI-1.1.5 |
| CPU và GPU | CPU ít nhân, độ chính xác cao không cần cho ML; GPU hàng nghìn nhân, thường thắng CPU; ML quy mô nhỏ: GPU là lựa chọn tốt nhất | AI-1.1.5 |
| Phần cứng chuyên AI | ASIC, System-on-a-Chip: hợp **edge computing**, còn huấn luyện ở cloud; neuromorphic không theo kiến trúc von Neumann | AI-1.1.5 |
| Bên thứ ba và tự làm | Pretrained model / AIaaS: triển khai nhanh; tự làm: sát yêu cầu hơn nhưng cần kỹ năng chuyên | AI-1.1.6 |
| Phát triển và host | Hai quyết định thường **chọn riêng**; tùy cỡ model, hiệu năng, ngân sách, bảo mật, quyền riêng tư, quy định | AI-1.1.6 |
| ML development framework | Data handling, model building, training & optimization, evaluation, deployment; API mức thấp (nhiều kiểm soát) hoặc mức cao (dễ, ít tùy biến) | AI-1.1.7 |
| Quy định và tiêu chuẩn | OECD AI Principles, báo cáo UN là soft law; EU AI Act tiếp cận theo rủi ro; ISO/IEC TR 29119-11 hướng dẫn kiểm thử AI | AI-1.1.8 |

## Giải thích chi tiết

Mỗi chủ đề dưới đây là một cặp (hoặc bộ ba) khái niệm dễ nhầm, đọc sau bảng "Điểm phải nhớ".

### AI-based system và conventional system khác nhau thế nào (AI-1.1.1)

Theo syllabus CT-AI v2.0 mục 1.1.1, hai loại hệ thống trả lời hai câu hỏi khác nhau về "hành vi lấy từ đâu":
- **Conventional system** trả lời bằng **luật do người viết**: từng bước, từng nhánh được lập trình rõ.
- **AI-based system** (dùng ML) trả lời bằng **pattern học từ dữ liệu**: không ai viết luật "con mèo trông thế nào".

| | **Conventional system** | **AI-based system** |
|---|---|---|
| Ý chính | Hành vi do lập trình viên định nghĩa từng bước (imperative) | Hành vi suy ra từ pattern trong dữ liệu huấn luyện |
| Vấn đề nằm ở | Đặc tả và code | Dữ liệu, xác suất, tham số học được |
| Cách xử lý / kiểm thử | Expected result rút thẳng từ đặc tả, hành vi tất định | Output không luôn dự đoán được; cần giám sát liên tục nếu hệ tự học |
| Ngoại lệ / lưu ý syllabus nêu | Tĩnh: muốn có kiến thức mới phải sửa tay | Khó giải thích (black-box), nhất là deep learning; transparency và explainability là trọng tâm của quy định |
| Nguồn gốc / ví dụ syllabus dẫn | Cấu trúc if-then-else, vòng lặp | Hệ nhận diện mèo học từ tập ảnh mèo rồi phân loại ảnh chưa thấy |

**Ví dụ để phân biệt:**
- Module tính phí ship theo bảng cân nặng và khoảng cách: đọc code là biết vì sao ra 35.000 đ → conventional.
- Module chấm điểm rủi ro gian lận học từ 2 năm giao dịch: cùng một đơn có thể ra 0,71 ở bản model này và 0,68 ở bản sau → AI-based.
- Tester gặp ca model từ chối một đơn hợp lệ: không có dòng code nào để chỉ ra "nhánh sai"; phải nhìn dữ liệu và explainability.

**Mẹo nhận ra trong đề thi:**
- Đề nói "explicitly programmed", "step-by-step instructions", "predictable", "transparent" → conventional.
- Đề nói "learns patterns from data", "probabilistic", "not always predictable", "black-box" → AI-based.
- **Bẫy:** adaptability là ưu điểm nhưng kéo theo yêu cầu **giám sát liên tục**; phương án nói "hệ tự học nên không cần kiểm tra sau triển khai" là sai.

Nguồn: CT-AI v2.0, mục 1.1.1.

### Narrow AI, general AI và super AI khác nhau thế nào (AI-1.1.2)

Theo syllabus mục 1.1.2, ba mức AI trả lời câu hỏi "hệ thống làm được bao nhiêu loại việc":

| | **Narrow AI (weak AI)** | **General AI (strong AI)** | **Super AI** |
|---|---|---|---|
| Ý chính | Làm tốt một nhiệm vụ cụ thể trong miền hẹp | Làm được phần lớn việc trí tuệ của con người | Tự cải tiến liên tục không cần con người, vượt trí tuệ người và general AI |
| Vấn đề nằm ở | Không tổng quát hóa ra ngoài việc đã học | Cần hiểu, học, áp dụng kiến thức trên nhiều việc mà không huấn luyện lại | Nhiều người cho là rủi ro tồn vong cho nhân loại |
| Hiện trạng | **Tất cả** hệ AI đang triển khai | Chưa có hệ nào | Giả định |
| Ngoại lệ / lưu ý | Frontier AI là tập con **của narrow AI**, dù rất mạnh và tự chủ cao | Lập luận và thích nghi kiểu con người | Không bắt buộc có Internet, nhưng có Internet thì mạnh hơn |
| Ví dụ syllabus dẫn | Hệ nhận diện khuôn mặt không dịch ngôn ngữ được nếu không huấn luyện lại | Giải vấn đề lạ ở nhiều miền như con người | Điểm chuyển từ general sang super: technological singularity |

**Ví dụ để phân biệt:**
- Chatbot hỗ trợ khách hàng dùng một LLM lớn, trả lời rất trôi chảy → vẫn là **narrow AI** (frontier AI).
- Một hệ giả định vừa lái xe, vừa làm kế toán, vừa học nghề mới mà không cần huấn luyện lại → general AI.

**Mẹo nhận ra trong đề thi:**
- "All AI systems in use today" → narrow AI.
- **Bẫy:** frontier AI hay LLM mạnh **không** phải general AI.
- **Bẫy:** phương án "super AI cần kết nối Internet" là sai; syllabus nói không bắt buộc.

Nguồn: CT-AI v2.0, mục 1.1.2.

### ML, deep learning, GenAI và các công nghệ AI khác (AI-1.1.3)

Theo syllabus mục 1.1.3, các công nghệ AI trả lời câu hỏi "dùng cách gì để giải loại bài toán nào":

| | **Machine learning** | **Deep learning** | **GenAI** | **Công nghệ khác** |
|---|---|---|---|---|
| Ý chính | Học từ dữ liệu, tạo model không cần lập trình tường minh | Tập con của ML, dùng deep neural network | Tạo nội dung mới (văn bản, ảnh, âm thanh) | NLP, computer vision, fuzzy logic, search algorithm, rule-based / expert system |
| Vấn đề nằm ở | Chọn cách học: supervised, unsupervised, reinforcement | Bài toán phức tạp: ảnh, chuỗi | Dựa trên LLM = DNN + NLP | Mỗi loại hợp một việc: ngôn ngữ, hình ảnh, suy luận khi không chắc chắn, tối ưu, hỗ trợ quyết định có cấu trúc |
| Ví dụ syllabus dẫn | Neural network, Bayesian model, SVM, random forest | CNN cho ảnh, RNN cho dữ liệu tuần tự, transformer cho phụ thuộc xa | LLM | Sentiment analysis, nhận diện khuôn mặt, dẫn đường |
| Lưu ý | Có MLS học liên tục, có MLS phải huấn luyện lại tường minh | Transformer dùng cả cho ảnh (vision transformer) | Xem thêm 1.1.4 | Agentic AI mở rộng các công nghệ này bằng agent tự lập kế hoạch và hành động |

**Ví dụ để phân biệt:**
- Bộ lọc review tiêu cực của sàn thương mại điện tử → NLP (sentiment analysis).
- Camera đếm xe tại ngã tư → computer vision, thường dùng CNN.
- Trợ lý tự đặt lịch, gửi email, gọi API để hoàn thành mục tiêu "dời cuộc họp" → agentic AI.

**Mẹo nhận ra trong đề thi:**
- "Sequential data, time series" → RNN; "image recognition, object detection" → CNN; "long-range dependencies" → transformer.
- **Bẫy:** deep learning là **tập con** của ML, không phải nhánh song song.

Nguồn: CT-AI v2.0, mục 1.1.3.

### GAN, diffusion model và transformer trong GenAI (AI-1.1.4)

Theo syllabus mục 1.1.4, GenAI trả lời hai câu hỏi khác nhau: "nội dung được tạo bằng công nghệ nào" và "việc tạo nội dung gây ra hệ quả gì".

| | **GAN** | **Diffusion model** | **Transformer** |
|---|---|---|---|
| Ý chính | Hai neural network cạnh tranh để tạo dữ liệu tổng hợp rất thật | Thêm dần rồi khử dần nhiễu khỏi dữ liệu | Dùng self-attention để sinh văn bản mạch lạc, đúng ngữ cảnh |
| Dùng nhiều cho | Dữ liệu tổng hợp | Nội dung chất lượng cao | LLM, ngày càng dùng cho multimodal |

Hệ quả syllabus nêu (tóm tắt):
- **Lạm dụng**: deepfake, tin sai, nội dung lừa đảo; rủi ro quyền riêng tư, bảo mật, thao túng; đồng thời mở cơ hội cho giải trí, marketing, giáo dục, nghiên cứu.
- **Việc làm**: tác động rõ tới lao động trí óc (viết, thiết kế, lập trình, tài liệu pháp lý, y tế); cần đào tạo lại.
- **Bền vững**: huấn luyện và chạy model lớn tốn năng lượng, phát thải carbon.
- **Thực tế triển khai**: đa số công cụ GenAI dựa trên **foundation model** rồi fine-tune cho từng ứng dụng; xu hướng multimodal; quy định như EU AI Act đang hình thành.

**Ví dụ để phân biệt:**
- Ứng dụng tạo ảnh sản phẩm từ mô tả → thường là diffusion model.
- Chatbot trả lời chính sách đổi trả → transformer (LLM).

**Mẹo nhận ra trong đề thi:**
- "Two networks in competition" → GAN; "adding and removing noise" → diffusion; "self-attention" → transformer.
- **Bẫy:** GenAI không chỉ tạo nội dung; syllabus nói nhiều hệ GenAI cũng hỗ trợ classification và prediction.

Nguồn: CT-AI v2.0, mục 1.1.4.

### CPU, GPU và phần cứng chuyên cho AI (AI-1.1.5)

Theo syllabus mục 1.1.5, phần cứng trả lời câu hỏi "chạy huấn luyện và inference ở đâu cho hiệu quả". Huấn luyện và inference có thể dùng phần cứng khác nhau: model nhận dạng giọng nói chạy trên điện thoại rẻ, nhưng huấn luyện cần cloud.

| | **CPU** | **GPU** | **ASIC / System-on-a-Chip** | **Neuromorphic processor** |
|---|---|---|---|---|
| Ý chính | Đa dụng, phép toán phức tạp độ chính xác cao | Hàng nghìn nhân, xử lý song song quy mô lớn | Thiết kế riêng cho AI, nhiều nhân, quản lý dữ liệu chuyên biệt, xử lý trong bộ nhớ | Kiến trúc mô phỏng neuron, không theo von Neumann |
| Vấn đề nằm ở | Ít nhân, độ chính xác cao thường không cần cho ML | Mỗi phép tính đơn giản nhưng rất nhiều | Phù hợp triển khai hơn là huấn luyện | Đang phát triển |
| Dùng khi nào theo syllabus | Kém hiệu quả hơn GPU cho ML dù xung nhịp cao hơn | ML quy mô nhỏ: lựa chọn tốt nhất | **Edge computing**; huấn luyện vẫn ở cloud | Kiến trúc tương lai |

Ba đặc điểm phần cứng có lợi cho ML: làm việc với cấu trúc dữ liệu lớn; xử lý song song quy mô lớn (ví dụ nhân ma trận); số học độ chính xác thấp (quantization, vd 4 bit thay 32 bit) cho tốc độ nhanh hơn, ít điện hơn, chip nhỏ và rẻ hơn, ít băng thông hơn.

**Mẹo nhận ra trong đề thi:**
- "Thousands of cores", "massively parallel" → GPU.
- "Edge device", "in-memory processing" → ASIC / SoC.
- **Bẫy:** CPU xung nhịp cao hơn **không** có nghĩa là nhanh hơn cho ML.
- **Bẫy:** quantization giảm số bit, đổi lại nhanh và tiết kiệm; phương án nói nó "tăng độ chính xác số học" là sai.

Nguồn: CT-AI v2.0, mục 1.1.5.

### Phát triển và host model: local, cloud public, cloud private, hybrid (AI-1.1.6)

Theo syllabus mục 1.1.6, đây là hai câu hỏi khác nhau, thường **quyết định riêng**: "phát triển (code, huấn luyện) ở đâu" và "host model để dùng ở đâu".

| | **Local / on-premises** | **Public cloud** | **Private cloud** | **Hybrid** |
|---|---|---|---|---|
| Ý chính | Kiểm soát trực tiếp, quyền riêng tư | Môi trường cấu hình sẵn, trả theo dùng, mở rộng dễ | Bảo mật, quyền riêng tư, tùy biến cao | Kết hợp: phần nhạy cảm tại chỗ, phần tính toán nặng lên cloud |
| Phát triển | Model nhỏ trên PC, model vừa cần GPU riêng, model lớn cần cụm server (điện, làm mát, phần cứng) | Ít vốn phần cứng ban đầu | Đầu tư hạ tầng ban đầu lớn hơn | Làm prototype ở local rồi mở rộng lên cloud |
| Host | Model nhỏ trên PC, điện thoại: riêng tư, không phí license cloud, phần cứng hạn chế; server riêng: vốn lớn, kiểm soát cao | Hạ tầng mạnh, không lo bảo trì, hợp tải biến động | Như public cloud nhưng bảo mật hơn, chi phí cao hơn | Chạy một phần tại chỗ, dùng độ co giãn của cloud cho việc nặng |

Ngoài ra, nguồn của hệ AI có hai lối:
- **Bên thứ ba**: pretrained model hoặc AI as a Service (AIaaS) → triển khai nhanh, time-to-market ngắn.
- **Tự làm (private)**: sát yêu cầu riêng hơn, nhưng cần kỹ năng chuyên (in-house hoặc thuê ngoài).

**Ví dụ để phân biệt:**
- Bệnh viện giữ khâu chuẩn bị dữ liệu bệnh nhân tại chỗ, thuê GPU cloud để huấn luyện → hybrid.
- Startup gọi API LLM của nhà cung cấp → AIaaS, triển khai nhanh; tester cần API testing ở component integration (xem chương 4).

**Mẹo nhận ra trong đề thi:**
- "Pay-as-you-go", "fluctuating workloads" → public cloud.
- "Enhanced security", "greater upfront investment" → private cloud.
- **Bẫy:** host local không mất phí license cloud nhưng **phần cứng hạn chế**.

Nguồn: CT-AI v2.0, mục 1.1.6.

### ML development framework: chức năng và cách chọn (AI-1.1.7)

Theo syllabus mục 1.1.7, framework trả lời câu hỏi "bộ công cụ hỗ trợ những bước nào khi làm model":

| Chức năng | Việc cụ thể |
|---|---|
| Data handling | Nạp, tiền xử lý, quản lý dữ liệu huấn luyện và kiểm thử: làm sạch, định dạng, biến đổi |
| Model building | Thư viện thuật toán, thiết kế kiến trúc: loại model, số lớp, kết nối, phép toán |
| Training and optimization | Thuật toán điều chỉnh dần tham số bên trong theo dữ liệu và kết quả mong muốn; có thể huấn luyện phân tán, fine-tune pretrained model |
| Evaluation | Đo model trên dữ liệu chưa thấy: accuracy, precision, recall cho classification; tỷ lệ lỗi cho ML regression |
| Deployment | Chuyển model sang định dạng tích hợp vào web, mobile, edge, embedded |

- **Mức trừu tượng**: API mức thấp cho nhiều kiểm soát nhưng cần giỏi code; API mức cao dễ tạo model nhưng ít tùy biến.
- **Phạm vi**: framework đa dụng hoặc chuyên một miền (ảnh, giọng nói, dịch).
- **Tiêu chí chọn**: miền ứng dụng; cần giao diện thân thiện để làm prototype nhanh; khả năng cấu hình cho model phức tạp; trình độ người dùng; triển khai (có framework hợp môi trường ít tài nguyên); mức hỗ trợ cộng đồng; độ trưởng thành hệ sinh thái.

**Mẹo nhận ra trong đề thi:**
- "More control, requires more coding expertise" → API mức thấp.
- **Bẫy:** "Evaluation" của framework đo trên **dữ liệu chưa thấy**, không phải trên dữ liệu huấn luyện.

Nguồn: CT-AI v2.0, mục 1.1.7.

### Soft law, EU AI Act và tiêu chuẩn kỹ thuật (AI-1.1.8)

Theo syllabus mục 1.1.8, ba nhóm văn bản trả lời ba câu hỏi khác nhau: "nguyên tắc chung là gì", "luật bắt buộc gì", "làm cụ thể thế nào".

| | **Soft law quốc tế** | **EU AI Act** | **Tiêu chuẩn kỹ thuật** |
|---|---|---|---|
| Ý chính | OECD AI Principles, báo cáo UN "Governing AI for Humanity": la bàn cho chính phủ và tổ chức | Quy định theo **rủi ro**, xếp hệ AI từ minimal tới unacceptable | ISO, IEEE: đặc tả kỹ thuật, best practice nối chính sách với thực hành |
| Vấn đề nằm ở | Không bắt buộc, định hướng | Hệ high-risk (ảnh hưởng quyền cơ bản hoặc an toàn) chịu yêu cầu chặt: kiểm thử nghiêm ngặt, data governance, human oversight | Biến mục tiêu cao thành việc làm cụ thể |
| Lưu ý syllabus nêu | Nhấn mạnh AI lấy con người làm trung tâm, đạo đức, hợp tác quốc tế | Phạt theo % doanh thu toàn cầu; nhiều nước ngoài EU chọn cách nhẹ tay hơn để khuyến khích đổi mới | ISO/IEC TR 29119-11 hướng dẫn kiểm thử AI; bộ ISO/IEC 42119 đang soạn; có quy định riêng cho y tế, tài chính |

- Mục tiêu chung: tạo niềm tin vào AI, thu lợi ích và giảm tác hại; lý tưởng là hệ AI an toàn, công bằng, minh bạch, bền vững, có trách nhiệm giải trình, có đạo đức.
- Quy định và tiêu chuẩn phải được xem lại, cập nhật thường xuyên; cần đối thoại giữa chính phủ, doanh nghiệp, giới học thuật và xã hội.

**Ảnh hưởng tới kiểm thử:** theo mục 1.1.8, hệ high-risk theo EU AI Act phải qua kiểm thử nghiêm ngặt; ISO/IEC TR 29119-11 hướng dẫn chi tiết việc kiểm thử AI-based system, là yếu tố quan trọng để chứng minh tuân thủ quy định.

**Mẹo nhận ra trong đề thi:**
- "Risk-based approach", "minimal to unacceptable" → EU AI Act.
- "Soft law", "compass" → OECD, UN.
- **Bẫy:** tiêu chuẩn kỹ thuật không thay luật; vai trò của nó là chuyển mục tiêu chính sách thành thực hành.

Nguồn: CT-AI v2.0, mục 1.1.8.

## Câu luyện tập

8 câu, mỗi LO một câu (chương 1 chỉ có K2). Làm hết rồi mới mở đáp án.

**Câu 1** · K2 · AI-1.1.1

Which of the following BEST describes a difference between a conventional system and an AI-based system that uses machine learning?<br>
*Điều nào sau đây mô tả ĐÚNG NHẤT một điểm khác nhau giữa conventional system và AI-based system dùng machine learning?*

a) The conventional system adapts to new data, while the AI-based system needs manual updates<br>
*a) Conventional system thích nghi với dữ liệu mới, còn AI-based system cần cập nhật thủ công*

b) The AI-based system derives its behavior from patterns that it finds in data rather than from predefined rules<br>
*b) AI-based system suy ra hành vi từ các pattern nó tìm thấy trong dữ liệu, thay vì từ luật viết sẵn*

c) The AI-based system is easier to explain because it has fewer parameters than conventional code<br>
*c) AI-based system dễ giải thích hơn vì có ít tham số hơn code thông thường*

d) The conventional system relies on probabilistic reasoning and statistical inference to produce outputs<br>
*d) Conventional system dựa vào suy luận xác suất và suy diễn thống kê để tạo output*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · AI-1.1.1

b) is correct: ML-based systems do not follow predefined rules; they analyze patterns in data to decide how to respond.<br>
*b) đúng: hệ dùng ML không theo luật viết sẵn mà phân tích pattern trong dữ liệu để quyết định cách phản hồi.*

a) is reversed: conventional systems are static; AI-based systems can be self-learning.<br>
*a) bị đảo ngược: conventional system tĩnh; AI-based system có thể tự học.*

c) is wrong: deep learning models can have billions of parameters and are hard to explain.<br>
*c) sai: model deep learning có thể có hàng tỷ tham số và khó giải thích.*

d) describes AI-based systems, not conventional ones.<br>
*d) mô tả AI-based system, không phải conventional system.*

Nguồn: CT-AI v2.0, mục 1.1.1
</details>

**Câu 2** · K2 · AI-1.1.2

A company deploys a frontier large language model that writes code, answers support questions and summarizes documents with a high degree of autonomy. How should this system be classified?<br>
*Một công ty triển khai một large language model thuộc loại frontier, có thể viết code, trả lời câu hỏi hỗ trợ và tóm tắt tài liệu với mức tự chủ cao. Hệ thống này được xếp loại thế nào?*

a) General AI, because it performs several different intellectual tasks<br>
*a) General AI, vì nó làm được nhiều việc trí tuệ khác nhau*

b) Super AI, because it surpasses humans in speed<br>
*b) Super AI, vì nó vượt con người về tốc độ*

c) Narrow AI, because frontier AI is a subset of narrow AI<br>
*c) Narrow AI, vì frontier AI là một tập con của narrow AI*

d) Strong AI, because it makes decisions with high autonomy<br>
*d) Strong AI, vì nó ra quyết định với mức tự chủ cao*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · AI-1.1.2

c) is correct: the syllabus places frontier AI inside narrow AI; all deployed AI systems today are narrow AI.<br>
*c) đúng: syllabus xếp frontier AI vào narrow AI; mọi hệ AI đang triển khai hiện nay đều là narrow AI.*

a) and d) are wrong: general AI (strong AI) does not exist today.<br>
*a) và d) sai: general AI (strong AI) hiện chưa có.*

b) is wrong: super AI means continuous self-improvement without human control, surpassing human intelligence, not just speed.<br>
*b) sai: super AI là tự cải tiến liên tục không cần con người kiểm soát, vượt trí tuệ người, không chỉ là tốc độ.*

Nguồn: CT-AI v2.0, mục 1.1.2
</details>

**Câu 3** · K2 · AI-1.1.3

A team needs to analyze the sequence of sensor readings from a machine over time to predict its next state. Which deep learning technology does the syllabus associate MOST directly with this type of data?<br>
*Một nhóm cần phân tích chuỗi số đo cảm biến của một máy theo thời gian để dự đoán trạng thái tiếp theo. Syllabus gắn công nghệ deep learning nào TRỰC TIẾP NHẤT với loại dữ liệu này?*

a) Recurrent neural networks<br>
*a) Recurrent neural network*

b) Convolutional neural networks<br>
*b) Convolutional neural network*

c) Fuzzy logic<br>
*c) Fuzzy logic*

d) Rule-based expert systems<br>
*d) Rule-based expert system*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · AI-1.1.3

a) is correct: RNNs specialize in sequential data such as text or time series.<br>
*a) đúng: RNN chuyên xử lý dữ liệu tuần tự như văn bản hay chuỗi thời gian.*

b) CNNs are associated with image recognition and object detection.<br>
*b) CNN gắn với nhận diện ảnh và phát hiện vật thể.*

c) and d) are AI technologies but not deep learning: fuzzy logic is for reasoning under uncertainty, expert systems for structured decision support.<br>
*c) và d) là công nghệ AI nhưng không phải deep learning: fuzzy logic để suy luận khi không chắc chắn, expert system để hỗ trợ quyết định có cấu trúc.*

Nguồn: CT-AI v2.0, mục 1.1.3
</details>

**Câu 4** · K2 · AI-1.1.4

Which of the following correctly matches a generative AI technology with how it works?<br>
*Điều nào sau đây ghép ĐÚNG một công nghệ generative AI với cách nó hoạt động?*

a) Diffusion model: two neural networks compete to create synthetic data<br>
*a) Diffusion model: hai neural network cạnh tranh nhau để tạo dữ liệu tổng hợp*

b) Transformer: uses self-attention to generate coherent, context-relevant text<br>
*b) Transformer: dùng self-attention để sinh văn bản mạch lạc, đúng ngữ cảnh*

c) GAN: gradually adds and then removes noise from data<br>
*c) GAN: thêm dần rồi gỡ dần nhiễu khỏi dữ liệu*

d) Transformer: separates two classes with a straight line in the input space<br>
*d) Transformer: tách hai lớp bằng một đường thẳng trong không gian đầu vào*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · AI-1.1.4

b) is correct: transformers, which underpin LLMs, use self-attention.<br>
*b) đúng: transformer, nền tảng của LLM, dùng self-attention.*

a) and c) swap the descriptions of GANs and diffusion models.<br>
*a) và c) tráo mô tả của GAN và diffusion model.*

d) describes a single-layer perceptron (section 3.4), not a transformer.<br>
*d) mô tả single-layer perceptron (mục 3.4), không phải transformer.*

Nguồn: CT-AI v2.0, mục 1.1.4, 3.4
</details>

**Câu 5** · K2 · AI-1.1.5

A start-up is building a small image classifier and must choose hardware for training it. Which statement is consistent with the syllabus?<br>
*Một start-up đang làm một bộ phân loại ảnh nhỏ và phải chọn phần cứng để huấn luyện. Phát biểu nào nhất quán với syllabus?*

a) A CPU is the better choice because its higher clock speed makes training faster<br>
*a) CPU là lựa chọn tốt hơn vì xung nhịp cao hơn giúp huấn luyện nhanh hơn*

b) An ASIC is the better choice because AI-specific chips are mainly intended for training in the cloud<br>
*b) ASIC là lựa chọn tốt hơn vì chip chuyên AI chủ yếu dành cho huấn luyện trên cloud*

c) A GPU, which has thousands of cores for massively parallel processing and is generally the best option for small-scale ML work<br>
*c) GPU, có hàng nghìn lõi để xử lý song song quy mô lớn và nhìn chung là lựa chọn tốt nhất cho việc ML quy mô nhỏ*

d) A neuromorphic processor is the better choice because it is the standard von Neumann design for ML<br>
*d) Neuromorphic processor là lựa chọn tốt hơn vì nó là thiết kế von Neumann chuẩn cho ML*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · AI-1.1.5

c) is correct: the syllabus states that GPUs generally offer the best option for small-scale ML work.<br>
*c) đúng: syllabus nói GPU nói chung là lựa chọn tốt nhất cho ML quy mô nhỏ.*

a) is wrong: GPUs typically outperform CPUs in ML even though CPUs run at higher clock speeds.<br>
*a) sai: GPU thường vượt CPU trong ML dù CPU có xung nhịp cao hơn.*

b) is wrong: ASIC and SoC solutions are best suited for edge computing; training is done in the cloud on specialized hardware.<br>
*b) sai: ASIC và SoC hợp nhất với edge computing; huấn luyện làm trên cloud bằng phần cứng chuyên dụng.*

d) is wrong: neuromorphic processors do not use the von Neumann architecture.<br>
*d) sai: neuromorphic processor không dùng kiến trúc von Neumann.*

Nguồn: CT-AI v2.0, mục 1.1.5
</details>

**Câu 6** · K2 · AI-1.1.6

A hospital wants to train a model on patient records that must not leave its premises, but it lacks the compute power for the heavy training runs. Which approach BEST fits this situation?<br>
*Một bệnh viện muốn huấn luyện model trên hồ sơ bệnh nhân không được phép rời khỏi cơ sở, nhưng không đủ năng lực tính toán cho các lượt huấn luyện nặng. Cách tiếp cận nào PHÙ HỢP NHẤT?*

a) Hybrid: prepare the private data on-premises, use the cloud for heavy computing<br>
*a) Hybrid: chuẩn bị dữ liệu riêng tư tại chỗ, dùng cloud cho phần tính toán nặng*

b) Local hosting on smartphones, which removes the need for dedicated training hardware<br>
*b) Host local trên smartphone, nhờ đó không cần phần cứng huấn luyện chuyên dụng*

c) A public cloud for each step, because it gives the most privacy<br>
*c) Public cloud cho từng bước, vì nó riêng tư nhất*

d) A purely local approach on personal computers, which the syllabus recommends for large-scale models<br>
*d) Chỉ làm local trên máy tính cá nhân, cách syllabus khuyên dùng cho model quy mô lớn*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · AI-1.1.6

a) is correct: the syllabus describes hybrid approaches that keep sensitive components, such as private data preparation, on-premises and use the cloud for compute-intensive tasks.<br>
*a) đúng: syllabus mô tả cách hybrid giữ phần nhạy cảm, như chuẩn bị dữ liệu riêng tư, tại chỗ và dùng cloud cho việc tính toán nặng.*

b) is wrong: hosting is a separate decision from training; smartphones have limited hardware.<br>
*b) sai: host là quyết định riêng với huấn luyện; điện thoại có phần cứng hạn chế.*

c) is wrong: private clouds, not public clouds, are described as giving enhanced security and privacy.<br>
*c) sai: syllabus nói private cloud, không phải public cloud, cho bảo mật và quyền riêng tư cao hơn.*

d) is wrong: personal computers suit small models; large models need high-performance server clusters.<br>
*d) sai: máy tính cá nhân hợp với model nhỏ; model lớn cần cụm server hiệu năng cao.*

Nguồn: CT-AI v2.0, mục 1.1.6
</details>

**Câu 7** · K2 · AI-1.1.7

A data scientist needs fine control over the layers and mathematical operations of a new neural network and has strong coding skills. Which kind of ML development framework interface BEST suits this need?<br>
*Một data scientist cần kiểm soát chi tiết các lớp và phép toán của một neural network mới và có kỹ năng code tốt. Loại giao diện ML development framework nào PHÙ HỢP NHẤT?*

a) A higher-level API, because it offers the most customization options<br>
*a) API mức cao, vì nó cho nhiều lựa chọn tùy biến nhất*

b) A lower-level API, because it gives more control over model building<br>
*b) API mức thấp, vì nó cho nhiều quyền kiểm soát hơn khi xây model*

c) A framework specialized in speech recognition, because neural networks are mainly used for audio<br>
*c) Framework chuyên về nhận dạng giọng nói, vì neural network chủ yếu dùng cho âm thanh*

d) A deployment-only tool, because model building is done outside frameworks<br>
*d) Công cụ chỉ để triển khai, vì việc xây model làm bên ngoài framework*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · AI-1.1.7

b) is correct: lower-level APIs give developers more control but require more coding expertise.<br>
*b) đúng: API mức thấp cho nhiều kiểm soát hơn nhưng đòi hỏi kỹ năng code cao hơn.*

a) is wrong: higher-level APIs simplify model creation but offer fewer customization options.<br>
*a) sai: API mức cao giúp tạo model đơn giản hơn nhưng ít tùy biến hơn.*

c) and d) are wrong: model building is a core framework function and neural networks are not limited to audio.<br>
*c) và d) sai: xây model là chức năng cốt lõi của framework và neural network không chỉ dùng cho âm thanh.*

Nguồn: CT-AI v2.0, mục 1.1.7
</details>

**Câu 8** · K2 · AI-1.1.8

Which statement BEST describes how the EU AI Act affects the testing of AI-based systems?<br>
*Phát biểu nào mô tả ĐÚNG NHẤT ảnh hưởng của EU AI Act tới việc kiểm thử AI-based system?*

a) It applies the same testing requirements to every AI-based system regardless of its use<br>
*a) Nó áp cùng một yêu cầu kiểm thử cho mọi AI-based system bất kể mục đích sử dụng*

b) It replaces technical standards such as ISO/IEC TR 29119-11, which are no longer needed<br>
*b) Nó thay thế các tiêu chuẩn kỹ thuật như ISO/IEC TR 29119-11, nên chúng không còn cần thiết*

c) It is a soft law instrument that gives guidance but no penalties<br>
*c) Nó là công cụ soft law chỉ đưa hướng dẫn, không có chế tài*

d) It classifies systems by risk and requires rigorous testing for high-risk ones<br>
*d) Nó xếp hệ thống theo rủi ro và đòi kiểm thử nghiêm ngặt cho hệ high-risk*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · AI-1.1.8

d) is correct: the EU AI Act takes a risk-based approach; high-risk systems face stringent requirements including rigorous testing, data governance and human oversight.<br>
*d) đúng: EU AI Act tiếp cận theo rủi ro; hệ high-risk chịu yêu cầu chặt gồm kiểm thử nghiêm ngặt, data governance và human oversight.*

a) is wrong: requirements are tailored to the risk category.<br>
*a) sai: yêu cầu được điều chỉnh theo nhóm rủi ro.*

b) is wrong: technical standards translate high-level aspirations into practice; ISO/IEC TR 29119-11 supports demonstrating compliance.<br>
*b) sai: tiêu chuẩn kỹ thuật chuyển mục tiêu cấp cao thành thực hành; ISO/IEC TR 29119-11 giúp chứng minh tuân thủ.*

c) is wrong: the OECD principles and the UN report are the soft law instruments; the EU AI Act has substantial penalties based on global turnover.<br>
*c) sai: nguyên tắc OECD và báo cáo UN mới là soft law; EU AI Act có mức phạt lớn tính theo doanh thu toàn cầu.*

Nguồn: CT-AI v2.0, mục 1.1.8
</details>

## Bẫy của chương này

- **Frontier AI và LLM mạnh vẫn là narrow AI**: general AI chưa tồn tại.
- **Super AI không bắt buộc có Internet**: có Internet chỉ làm nó mạnh hơn.
- **Deep learning là tập con của ML**, GenAI xây trên các công nghệ đó.
- **CPU xung nhịp cao không thắng GPU** trong ML; ASIC / SoC hợp edge, không phải nơi huấn luyện chính.
- **Phát triển và host là hai quyết định riêng**: đừng suy ra nơi host từ nơi huấn luyện.
- **EU AI Act là luật có chế tài**, OECD và UN là soft law; tiêu chuẩn kỹ thuật bổ sung chứ không thay luật.

## Nguồn

- Syllabus CT-AI v2.0 (2026-04-17), chương 1, mục 1.1.1 tới 1.1.8; LO và K-level theo phần "Learning Objectives for Chapter 1".
- Số câu của chương trong đề: [thông tin kỳ thi](../00-thong-tin-ky-thi.md).
