# Thẻ ghi nhớ thuật ngữ CTFL v4.0.1

Thẻ thuật ngữ theo chương: nhìn tên, tự nói nghĩa, rồi bấm mở để kiểm.

- **Nguồn thuật ngữ**: danh sách "Keywords" đầu mỗi chương của syllabus CTFL v4.0.1 (đủ 97 keyword, bỏ trùng giữa các chương) và 12 thuật ngữ bổ sung từ thân syllabus
- **Nghĩa**: viết bằng lời của mình theo nội dung syllabus, có mục để đối chiếu; syllabus không định nghĩa thẳng thì ghi "diễn giải"
- **Định nghĩa gốc**: tra bảng thuật ngữ ISTQB tại https://glossary.istqb.org/
- **Cách ôn**: mỗi lượt một chương; thẻ trả lời sai thì ghi lại để ôn lượt sau

## Chương 1: Fundamentals of Testing (30 keyword)

<details><summary><b>coverage</b></summary>

Mức độ các coverage item đã được test chạm tới, tính bằng %; coverage criteria đo được có thể dùng như KPI. · 1.4.4, 4.2–4.3 (diễn giải cho nghĩa chung)
</details>

<details><summary><b>debugging</b></summary>

Tìm nguyên nhân của failure (defect), phân tích và loại bỏ; gồm tái hiện, chẩn đoán, sửa. Không phải hoạt động testing. · 1.1.2, 1.2.1
</details>

<details><summary><b>defect</b></summary>

Chỗ sai trong work product (còn gọi fault, bug), do error tạo ra; có thể ở tài liệu, code, build file. · 1.2.3
</details>

<details><summary><b>error</b></summary>

Hành động sai của con người (mistake), tạo ra defect. · 1.2.3
</details>

<details><summary><b>failure</b></summary>

Hệ thống không làm điều phải làm hoặc làm điều không được làm; xảy ra khi defect được thực thi, hoặc do điều kiện môi trường. · 1.2.3
</details>

<details><summary><b>quality</b></summary>

Mức độ test object đáp ứng requirement và nhu cầu, kỳ vọng của stakeholder; testing giúp đánh giá và gián tiếp nâng chất lượng. · 1.1, 1.2.1 (diễn giải)
</details>

<details><summary><b>quality assurance</b></summary>

Cách tiếp cận hướng quy trình, phòng ngừa: triển khai và cải tiến quy trình; áp dụng cho cả dev và test; trách nhiệm của mọi người. · 1.2.2
</details>

<details><summary><b>root cause</b></summary>

Lý do nền tảng khiến vấn đề xảy ra (vd tình huống dẫn tới error); tìm bằng root cause analysis để ngăn defect tương tự. · 1.2.3
</details>

<details><summary><b>test analysis</b></summary>

Phân tích test basis để tìm feature test được, định nghĩa và ưu tiên test condition theo risk; trả lời "test cái gì". · 1.4.1
</details>

<details><summary><b>test basis</b></summary>

Nguồn kiến thức làm căn cứ cho test analysis và test design, vd requirement, user story, đặc tả; cũng là thuộc tính phân biệt test level. · 1.4.1, 2.2.1 (diễn giải)
</details>

<details><summary><b>test case</b></summary>

Tập input, điều kiện trước và expected result để kiểm một test condition; tạo ở test design. · 1.4.1 (diễn giải)
</details>

<details><summary><b>test completion</b></summary>

Hoạt động ở mốc dự án: tạo change request cho defect chưa xử lý, lưu trữ testware, đưa môi trường về trạng thái thỏa thuận, rút lessons learned, viết test completion report. · 1.4.1, 5.3
</details>

<details><summary><b>test condition</b></summary>

Khía cạnh test được của test basis, kết quả của test analysis; acceptance criteria là một ví dụ. · 1.4.1, 1.4.3 (diễn giải)
</details>

<details><summary><b>test control</b></summary>

Thực hiện hành động cần thiết để đạt test objective, dựa trên thông tin monitoring; ra dưới dạng control directive. · 1.4.1, 5.3
</details>

<details><summary><b>test data</b></summary>

Dữ liệu cần để chạy test; yêu cầu test data định ở test design, test data tạo ở test implementation. · 1.4.1, 1.4.3
</details>

<details><summary><b>test design</b></summary>

Biến test condition thành test case và testware khác (vd test charter), xác định coverage item, yêu cầu test data, môi trường; trả lời "test thế nào". · 1.4.1
</details>

<details><summary><b>test execution</b></summary>

Chạy test theo lịch (thủ công hoặc tự động), so actual với expected result, ghi log, phân tích anomaly để báo cáo. · 1.4.1
</details>

<details><summary><b>test implementation</b></summary>

Tạo hoặc lấy testware để chạy test: test data, test procedure, test suite, test script, lịch chạy; dựng và kiểm test environment. · 1.4.1
</details>

<details><summary><b>test monitoring</b></summary>

Kiểm tra liên tục mọi hoạt động test và so tiến độ thực tế với plan; thu thông tin để đánh giá exit criteria. · 1.4.1, 5.3
</details>

<details><summary><b>test object</b></summary>

Work product đang được test. · 1.1
</details>

<details><summary><b>test objective</b></summary>

Mục đích của việc test, vd tìm defect, tạo niềm tin, cung cấp thông tin cho quyết định; thay đổi theo context. · 1.1.1
</details>

<details><summary><b>test planning</b></summary>

Xác định test objective và chọn cách tiếp cận đạt mục tiêu tốt nhất trong ràng buộc của context. · 1.4.1, 5.1
</details>

<details><summary><b>test procedure</b></summary>

Nhóm test case sắp theo thứ tự thực hiện; tạo ở test implementation, thường gom thành test suite. · 1.4.1 (diễn giải)
</details>

<details><summary><b>test process</b></summary>

Tập các nhóm hoạt động test (planning, monitoring và control, analysis, design, implementation, execution, completion), tùy biến theo tình huống. · 1.4, 1.4.1
</details>

<details><summary><b>test result</b></summary>

Kết quả của việc chạy test; testing dùng để sửa defect, QA dùng để phản hồi về quy trình. · 1.2.2, 1.4.1 (diễn giải)
</details>

<details><summary><b>testing</b></summary>

Tập hoạt động nhằm phát hiện defect và đánh giá chất lượng work product; gồm static và dynamic, không chỉ là chạy test. · 1.1
</details>

<details><summary><b>testware</b></summary>

Work product tạo ra từ các hoạt động test, vd test plan, test case, test log, report. · 1.4.3
</details>

<details><summary><b>traceability</b></summary>

Liên kết giữa phần tử test basis, testware, test result và defect; giúp đánh giá coverage, phân tích tác động thay đổi, audit, báo cáo dễ hiểu. · 1.4.4
</details>

<details><summary><b>validation</b></summary>

Kiểm hệ thống có đáp ứng nhu cầu của user và stakeholder trong môi trường vận hành không. · 1.1
</details>

<details><summary><b>verification</b></summary>

Kiểm hệ thống có đáp ứng requirement đã đặc tả không. · 1.1
</details>

## Chương 2: Testing Throughout the SDLC (16 keyword mới)

<details><summary><b>acceptance testing</b></summary>

Test level tập trung vào validation và sẵn sàng triển khai; dạng: UAT, operational, contractual, regulatory, alpha, beta; lý tưởng do user dự kiến làm. · 2.2.1
</details>

<details><summary><b>black-box testing</b></summary>

Test type dựa trên đặc tả, không dựa trên cấu trúc bên trong; mục tiêu: kiểm hành vi so với đặc tả. · 2.2.2
</details>

<details><summary><b>component integration testing</b></summary>

Test level kiểm giao tiếp và tương tác giữa các component (còn gọi unit integration testing); phụ thuộc chiến lược tích hợp bottom-up, top-down, big-bang. · 2.2.1
</details>

<details><summary><b>component testing</b></summary>

Test level kiểm từng component riêng lẻ (còn gọi unit testing); thường cần test harness, do developer làm. · 2.2.1
</details>

<details><summary><b>confirmation testing</b></summary>

Kiểm defect gốc đã được sửa thành công; chạy lại test từng fail, có thể thêm test mới. · 2.2.3
</details>

<details><summary><b>functional testing</b></summary>

Test type đánh giá chức năng hệ thống phải thực hiện ("làm gì"): functional completeness, correctness, appropriateness. · 2.2.2
</details>

<details><summary><b>integration testing</b></summary>

Tên chung cho test giao tiếp; syllabus chia thành component integration testing và system integration testing. · 2.2.1 (diễn giải)
</details>

<details><summary><b>maintenance testing</b></summary>

Test thay đổi trên hệ thống đang vận hành, gồm kiểm thay đổi và regression; trigger: modification, upgrade / migration, retirement. · 2.3
</details>

<details><summary><b>non-functional testing</b></summary>

Test type đánh giá "hệ thống hoạt động tốt thế nào" theo đặc tính ISO 25010: performance efficiency, compatibility, usability, reliability, security, maintainability, portability, safety. · 2.2.2
</details>

<details><summary><b>regression testing</b></summary>

Kiểm thay đổi (kể cả bản sửa) không gây hậu quả xấu ở chỗ khác; phạm vi theo impact analysis; ứng viên mạnh cho automation. · 2.2.3
</details>

<details><summary><b>shift left</b></summary>

Làm testing sớm hơn trong SDLC (nguyên tắc early testing); không có nghĩa bỏ qua test ở giai đoạn sau. · 2.1.5
</details>

<details><summary><b>system integration testing</b></summary>

Test level kiểm giao tiếp của hệ thống với hệ thống khác và dịch vụ bên ngoài; cần môi trường gần môi trường vận hành. · 2.2.1
</details>

<details><summary><b>system testing</b></summary>

Test level kiểm hành vi và khả năng của toàn hệ thống: functional end-to-end và non-functional; có thể do đội test độc lập làm. · 2.2.1
</details>

<details><summary><b>test level</b></summary>

Nhóm hoạt động test được tổ chức và quản lý cùng nhau, mỗi level là một instance của test process (component … acceptance). · 2.2
</details>

<details><summary><b>test type</b></summary>

Nhóm hoạt động test liên quan tới đặc tính chất lượng cụ thể; phần lớn làm được ở mọi test level. · 2.2, 2.2.2
</details>

<details><summary><b>white-box testing</b></summary>

Test type dựa trên cấu trúc (code, kiến trúc, work flow, data flow); mục tiêu phủ cấu trúc tới mức chấp nhận được. · 2.2.2
</details>

## Chương 3: Static Testing (10 keyword)

<details><summary><b>anomaly</b></summary>

Điều phát hiện được lệch khỏi kỳ vọng; chưa chắc là defect (có thể là false-positive, change request), phải phân tích. · 3.2.2, 5.5 (diễn giải)
</details>

<details><summary><b>dynamic testing</b></summary>

Testing có chạy phần mềm; gây failure rồi phân tích ra defect; chỉ dùng cho work product chạy được. · 1.1, 3.1.3
</details>

<details><summary><b>formal review</b></summary>

Review theo quy trình định nghĩa và có output tài liệu; càng formal càng cần nhiều task của quy trình review chung; inspection là formal nhất. · 3.2.2, 3.2.4 (diễn giải)
</details>

<details><summary><b>informal review</b></summary>

Review không theo quy trình định nghĩa, không cần output tài liệu chính thức; mục tiêu chính là phát hiện anomaly. · 3.2.4
</details>

<details><summary><b>inspection</b></summary>

Loại review formal nhất, theo đủ quy trình; mục tiêu chính là tìm tối đa anomaly; thu metrics; author không được làm review leader hay scribe. · 3.2.4
</details>

<details><summary><b>review</b></summary>

Static testing bằng cách người đọc và đánh giá work product; mọi work product đọc hiểu được đều review được. · 3.1, 3.1.1 (diễn giải)
</details>

<details><summary><b>static analysis</b></summary>

Static testing có tool hỗ trợ, không cần test case; cần work product có cấu trúc (code, model); hay tích hợp vào CI. · 3.1, 3.1.1
</details>

<details><summary><b>static testing</b></summary>

Testing không chạy phần mềm: review (thủ công) và static analysis (tool); tìm defect trực tiếp, dùng được cho cả verification và validation. · 1.1, 3.1
</details>

<details><summary><b>technical review</b></summary>

Review do reviewer có chuyên môn kỹ thuật thực hiện, moderator dẫn; mục tiêu: đạt đồng thuận, ra quyết định về vấn đề kỹ thuật. · 3.2.4
</details>

<details><summary><b>walkthrough</b></summary>

Review do author dẫn, nhiều mục tiêu (đánh giá, đào tạo reviewer, đồng thuận, ý tưởng, phát hiện anomaly); individual review trước là không bắt buộc. · 3.2.4
</details>

## Chương 4: Test Analysis and Design (17 keyword mới)

<details><summary><b>acceptance criteria</b></summary>

Điều kiện một user story phải đạt để stakeholder chấp nhận; có thể coi là test condition; dạng scenario-oriented hoặc rule-oriented. · 4.5.2
</details>

<details><summary><b>acceptance test-driven development</b></summary>

ATDD: test-first, test case viết trước khi làm user story, bởi nhiều góc nhìn (khách hàng, dev, tester); bắt đầu bằng specification workshop. · 2.1.3, 4.5.3
</details>

<details><summary><b>black-box test technique</b></summary>

Kỹ thuật dựa trên hành vi đặc tả, không xét cấu trúc (còn gọi specification-based); test vẫn dùng được khi cài đặt đổi mà hành vi không đổi. · 4.1
</details>

<details><summary><b>boundary value analysis</b></summary>

BVA: test các biên (min, max) của partition có thứ tự; có 2-value và 3-value. · 4.2.2
</details>

<details><summary><b>branch coverage</b></summary>

Branch đã chạy / tổng branch × 100 %; branch gồm nhánh có và không điều kiện; subsumes statement coverage. · 4.3.2
</details>

<details><summary><b>checklist-based testing</b></summary>

Thiết kế, cài đặt, chạy test để phủ test condition trong checklist; item dạng câu hỏi, kiểm riêng lẻ được; cập nhật theo phân tích defect. · 4.4.3
</details>

<details><summary><b>collaboration-based test approach</b></summary>

Cách tiếp cận tập trung cả vào tránh defect nhờ cộng tác và giao tiếp: viết user story cùng nhau, acceptance criteria, ATDD. · 4.5
</details>

<details><summary><b>coverage item</b></summary>

Phần tử được đếm để tính coverage của một kỹ thuật, vd partition, boundary value, cột bảng quyết định, transition, statement, branch; xác định ở test design. · 1.4.1, 4.2–4.3 (diễn giải)
</details>

<details><summary><b>decision table testing</b></summary>

Kỹ thuật test tổ hợp điều kiện dẫn tới hành động; coverage item là cột có tổ hợp feasible. · 4.2.3
</details>

<details><summary><b>equivalence partitioning</b></summary>

EP: chia dữ liệu thành partition mà mọi phần tử được xử lý như nhau; mỗi partition một test; partition không chồng, không rỗng. · 4.2.1
</details>

<details><summary><b>error guessing</b></summary>

Đoán trước error, defect, failure dựa trên kiến thức của tester (lịch sử ứng dụng, lỗi dev hay mắc, failure ở ứng dụng tương tự); fault attack là cách triển khai. · 4.4.1
</details>

<details><summary><b>experience-based test technique</b></summary>

Kỹ thuật dựa vào kiến thức, kinh nghiệm của tester; hiệu quả phụ thuộc kỹ năng; bổ sung cho black-box và white-box. · 4.1
</details>

<details><summary><b>exploratory testing</b></summary>

Thiết kế, chạy, đánh giá test cùng lúc trong khi học về test object; có thể theo session-based (time box, test charter, debriefing). · 4.4.2
</details>

<details><summary><b>state transition testing</b></summary>

Kỹ thuật dựa trên state diagram / state table; tiêu chí: all states, valid transitions (0-switch), all transitions. · 4.2.4
</details>

<details><summary><b>statement coverage</b></summary>

Executable statement đã chạy / tổng executable statement × 100 %; không bảo đảm phủ mọi nhánh. · 4.3.1
</details>

<details><summary><b>test technique</b></summary>

Cách có hệ thống để tạo bộ test nhỏ mà đủ; hỗ trợ test analysis và test design; chia thành black-box, white-box, experience-based. · 4.1
</details>

<details><summary><b>white-box test technique</b></summary>

Kỹ thuật dựa trên cấu trúc và xử lý bên trong (còn gọi structure-based); chỉ làm được sau khi có design hoặc code. · 4.1
</details>

## Chương 5: Managing the Test Activities (23 keyword mới)

<details><summary><b>defect management</b></summary>

Quy trình xử lý defect từ lúc phát hiện tới đóng: ghi nhận, phân tích, phân loại, quyết định xử lý, đóng; mọi stakeholder phải theo. · 5.5
</details>

<details><summary><b>defect report</b></summary>

Báo cáo một anomaly: cung cấp đủ thông tin để xử lý, theo dõi chất lượng, gợi ý cải tiến quy trình; gồm ID, tiêu đề, bước tái hiện, expected / actual, severity, priority, status… · 5.5
</details>

<details><summary><b>entry criteria</b></summary>

Điều kiện tiên quyết để bắt đầu một hoạt động, vd có nguồn lực, có testware, smoke test đã pass; trong Agile là Definition of Ready. · 5.1.3
</details>

<details><summary><b>exit criteria</b></summary>

Điều phải đạt để tuyên bố xong một hoạt động, vd coverage đạt, số defect chưa xử lý; trong Agile là Definition of Done. · 5.1.3
</details>

<details><summary><b>product risk</b></summary>

Risk liên quan đặc tính chất lượng của sản phẩm, vd sai chức năng, tính toán sai, phản hồi chậm, lỗ hổng bảo mật. · 5.2.2
</details>

<details><summary><b>project risk</b></summary>

Risk liên quan quản lý và kiểm soát dự án: tổ chức, con người, kỹ thuật, nhà cung cấp; ảnh hưởng lịch, ngân sách, phạm vi. · 5.2.2
</details>

<details><summary><b>risk</b></summary>

Sự kiện, mối nguy, đe dọa hoặc tình huống có thể xảy ra và gây tác động xấu; đặc trưng bởi likelihood và impact. · 5.2.1
</details>

<details><summary><b>risk analysis</b></summary>

Gồm risk identification và risk assessment. · 5.2, 5.2.3
</details>

<details><summary><b>risk assessment</b></summary>

Phân loại risk, xác định likelihood, impact, risk level, ưu tiên và đề xuất cách xử lý; định lượng hoặc định tính. · 5.2.3
</details>

<details><summary><b>risk control</b></summary>

Mọi biện pháp đáp lại risk đã phân tích; gồm risk mitigation và risk monitoring. · 5.2, 5.2.4
</details>

<details><summary><b>risk identification</b></summary>

Lập danh sách risk đầy đủ, bằng brainstorming, workshop, interview, cause-effect diagram… · 5.2.3
</details>

<details><summary><b>risk level</b></summary>

Thước đo của risk, xác định từ likelihood và impact; định lượng là phép nhân, định tính dùng risk matrix. · 5.2.1, 5.2.3
</details>

<details><summary><b>risk management</b></summary>

Gồm risk analysis và risk control; giúp tăng khả năng đạt mục tiêu, nâng chất lượng sản phẩm, tăng niềm tin stakeholder. · 5.2
</details>

<details><summary><b>risk mitigation</b></summary>

Thực hiện hành động đã đề xuất ở risk assessment để giảm risk level. · 5.2.4
</details>

<details><summary><b>risk monitoring</b></summary>

Bảo đảm hành động mitigation có hiệu quả, lấy thêm thông tin cải thiện assessment, phát hiện risk mới. · 5.2.4
</details>

<details><summary><b>risk-based testing</b></summary>

Test approach chọn, ưu tiên, quản lý hoạt động test dựa trên risk analysis và risk control. · 5.2
</details>

<details><summary><b>test approach</b></summary>

Phần "làm thế nào" trong test plan: test level, test type, test technique, deliverable, entry / exit criteria, mức độc lập, metrics, yêu cầu test data và môi trường. · 5.1.1
</details>

<details><summary><b>test completion report</b></summary>

Báo cáo một lần khi xong dự án, test level hoặc test type: tóm tắt, đánh giá chất lượng so với plan, sai lệch, trở ngại, metrics, risk và defect còn lại, lessons learned. · 5.3.2
</details>

<details><summary><b>test plan</b></summary>

Mô tả test objective, nguồn lực, quy trình của một dự án test; là kênh giao tiếp và cho thấy việc test theo test policy, test strategy (hoặc giải thích vì sao lệch). · 5.1.1
</details>

<details><summary><b>test progress report</b></summary>

Báo cáo định kỳ trong lúc test để hỗ trợ test control: giai đoạn, tiến độ, trở ngại, metrics, risk mới, việc kỳ tới. · 5.3.2
</details>

<details><summary><b>test pyramid</b></summary>

Mô hình các tầng test theo độ chi tiết: tầng dưới nhỏ, cô lập, nhanh, nhiều; tầng trên end-to-end, chậm, ít. · 5.1.6
</details>

<details><summary><b>test strategy</b></summary>

Mô tả chung cách tổ chức test, thường ở cấp tổ chức; test plan tuân theo hoặc giải thích vì sao lệch. · 5.1.1 (diễn giải: syllabus chỉ nhắc tên, không định nghĩa)
</details>

<details><summary><b>testing quadrants</b></summary>

Mô hình của Brian Marick: business / technology facing × support the team / critique the product, thành Q1–Q4. · 5.1.7
</details>

## Chương 6: Test Tools (1 keyword)

<details><summary><b>test automation</b></summary>

Dùng tool để chạy hoặc hỗ trợ hoạt động test; có lợi ích (bớt việc lặp, nhất quán, phản hồi nhanh) và rủi ro (kỳ vọng phi thực tế, chi phí bảo trì, phụ thuộc vendor). · 6.2 (diễn giải cho nghĩa chung)
</details>

## Thuật ngữ bổ sung từ thân syllabus (12 thẻ)

Không nằm trong danh sách keyword nhưng có trong nội dung và đề mẫu hay dùng.

<details><summary><b>Each Choice coverage</b></summary>

Mỗi partition của mỗi tập partition được test ít nhất một lần, không xét tổ hợp. · 4.2.1
</details>

<details><summary><b>0-switch coverage</b></summary>

Tên khác của valid transitions coverage: coverage item là từng valid transition đơn lẻ. · 4.2.4
</details>

<details><summary><b>defect masking</b></summary>

Một defect che mất việc phát hiện defect khác; lý do mỗi test case chỉ thử một invalid transition. · 4.2.4
</details>

<details><summary><b>guard condition</b></summary>

Điều kiện đi kèm event để transition xảy ra; nhãn transition: event [guard condition] / action. · 4.2.4
</details>

<details><summary><b>test charter</b></summary>

Tài liệu chứa test objective để định hướng một phiên exploratory testing; là output của test design. · 1.4.3, 4.4.2
</details>

<details><summary><b>Definition of Ready</b></summary>

Entry criteria mà user story phải đạt để bắt đầu dev và / hoặc test. · 5.1.3
</details>

<details><summary><b>Definition of Done</b></summary>

Exit criteria trong Agile: metrics khách quan của đội cho một item có thể release. · 5.1.3
</details>

<details><summary><b>risk register</b></summary>

Danh sách risk kèm likelihood, impact và thông tin mitigation; output của test planning, thường nằm trong test plan. · 1.4.3, 5.1.1
</details>

<details><summary><b>impact analysis</b></summary>

Xác định phần nào của phần mềm có thể bị ảnh hưởng bởi thay đổi; dùng để định phạm vi regression và maintenance testing. · 2.2.3, 2.3
</details>

<details><summary><b>three-point estimation</b></summary>

Ước lượng từ a (lạc quan), m (khả dĩ nhất), b (bi quan): E = (a + 4m + b) / 6, SD = (b − a) / 6. · 5.1.4
</details>

<details><summary><b>Planning Poker</b></summary>

Biến thể của Wideband Delphi hay dùng trong Agile, ước lượng bằng thẻ số. · 5.1.4
</details>

<details><summary><b>control directive</b></summary>

Chỉ đạo khắc phục do test control đưa ra, vd sắp lại ưu tiên test khi risk thành issue, chỉnh lịch khi môi trường giao trễ. · 5.3
</details>
