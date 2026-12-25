# Thẻ ghi nhớ song ngữ CTAL-TA v4.0

Thẻ thuật ngữ theo chương: nhìn tên, tự nói nghĩa bằng tiếng Anh và tiếng Việt, rồi bấm mở để kiểm.

- **Chứng chỉ**: CTAL-TA v4.0
- **Loại**: ôn nhanh
- **Nguồn thuật ngữ**: danh sách "Keywords" đầu mỗi chương của syllabus CTAL-TA v4.0 và một số khái niệm hay ra đề trong thân syllabus
- **Nghĩa**: viết lại bằng lời theo nội dung syllabus, có mục để đối chiếu; định nghĩa gốc tra tại https://glossary.istqb.org/
- **Thời gian**: 30 phút mỗi lượt

## Chương 1: The Tasks of the Test Analyst in the Test Process

<details><summary><b>high-level test case</b></summary>

A test case that states which test conditions are covered, with preconditions, inputs and expected results only at an abstract level (also abstract or logical test case).<br>
*Test case nêu test condition được phủ, precondition, input, expected result chỉ ở mức trừu tượng (còn gọi abstract hoặc logical test case).* · 1.3.1
</details>

<details><summary><b>low-level test case</b></summary>

The detailed refinement of a high-level test case, with concrete preconditions, input data, expected results and postconditions (also concrete or physical test case).<br>
*Bản chi tiết của high-level test case, có precondition, input data, expected result, postcondition cụ thể (còn gọi concrete hoặc physical test case).* · 1.3.1
</details>

<details><summary><b>keyword-driven testing</b></summary>

An approach in which test scripts are written with keywords; the test analyst specifies keywords and keyword test cases, while the TTA, TAE or a developer implements them.<br>
*Cách làm trong đó test script được viết bằng keyword; test analyst đặc tả keyword và keyword test case, TTA, TAE hoặc developer cài đặt.* · 1.3.6
</details>

<details><summary><b>action keyword / verification keyword</b></summary>

Action keywords interact with the test object, the environment or other systems; verification keywords are assertions comparing actual and expected results.<br>
*Action keyword tương tác với test object, môi trường hoặc hệ thống khác; verification keyword là assertion so actual với expected result.* · 1.3.6
</details>

<details><summary><b>domain layer / test interface layer</b></summary>

Domain-layer keywords reflect business actions and domain terms; test-interface-layer keywords communicate with the test object via its test interface and are the lowest layer.<br>
*Keyword domain layer phản ánh hành động nghiệp vụ, thuật ngữ lĩnh vực; keyword test interface layer giao tiếp với test object qua test interface, là lớp thấp nhất.* · 1.3.6
</details>

<details><summary><b>test oracle problem</b></summary>

The situation in which no cost-effective test oracle is available, e.g. because of data complexity, non-determinism, probabilistic behavior or missing requirements.<br>
*Tình huống không có test oracle hiệu quả về chi phí, vd do dữ liệu phức tạp, non-determinism, hành vi xác suất, requirement thiếu.* · 1.3.4
</details>

<details><summary><b>pseudo-oracle</b></summary>

An independently developed system that fulfills the same specification as the test object, such as a legacy system.<br>
*Hệ thống phát triển độc lập, cùng đặc tả với test object, như hệ thống cũ.* · 1.3.4
</details>

<details><summary><b>pseudonymized data / anonymized data</b></summary>

Pseudonymized data swaps personal details for artificial identifiers; anonymized data strips out anything that could identify a person.<br>
*Pseudonymized data thay thông tin cá nhân bằng định danh nhân tạo; anonymized data xóa thông tin nhận diện.* · 1.3.5
</details>

<details><summary><b>fidelity (test environment item)</b></summary>

The degree to which a test environment item represents or deviates from the production environment.<br>
*Mức một test environment item giống hoặc khác môi trường production.* · 1.3.3
</details>

<details><summary><b>smoke test (test implementation)</b></summary>

A short test built and run to confirm that the test environment is completely set up and ready for executing the tests.<br>
*Test nhanh được thiết kế và chạy để kiểm test environment đã dựng đủ, sẵn sàng cho test execution.* · 1.2.3
</details>

<details><summary><b>testware</b></summary>

The work products of testing for which the TA ensures quality, such as test cases, test environments, test data, test oracles and test scripts.<br>
*Các work product của testing mà TA bảo đảm chất lượng, như test case, test environment, test data, test oracle, test script.* · 1.3, 1.3.7
</details>

## Chương 2: The Tasks of the Test Analyst in Risk-Based Testing

<details><summary><b>risk-based testing</b></summary>

A test approach that sets test priorities according to how risky the test items are; the test manager decides on it, and the TA actively carries it out.<br>
*Test approach ưu tiên công sức test theo risk level của test item; test manager quyết định, TA chủ động thực hiện.* · Giới thiệu chương 2
</details>

<details><summary><b>risk analysis</b></summary>

Risk identification plus risk assessment.<br>
*Gồm risk identification và risk assessment.* · 2.1
</details>

<details><summary><b>risk control</b></summary>

Risk mitigation plus risk monitoring.<br>
*Gồm risk mitigation và risk monitoring.* · 2.2
</details>

<details><summary><b>impact analysis</b></summary>

Identifying which tests interact with changed configuration items; the most reliable technique for selecting automated regression tests when supported by tools.<br>
*Xác định test nào tương tác với configuration item đã đổi; kỹ thuật tin cậy nhất để chọn regression test tự động khi có tool hỗ trợ.* · 2.2
</details>

<details><summary><b>history-based testing</b></summary>

Selecting regression tests that exposed defects or were sensitive to similar changes in the past, plus some tests not run for a long time.<br>
*Chọn regression test từng lộ defect hoặc nhạy với thay đổi tương tự, thêm vài test lâu chưa chạy.* · 2.2
</details>

<details><summary><b>operational profile (regression selection)</b></summary>

Selecting regression tests from the patterns of use of the test object; gives a quick overview after significant changes.<br>
*Chọn regression test theo mẫu sử dụng của test object; cho cái nhìn nhanh sau thay đổi lớn.* · 2.2
</details>

## Chương 3: Test Analysis and Test Design

<details><summary><b>data-based / behavior-based / rule-based test technique</b></summary>

Black-box categories whose test conditions model elements of the data, of the dynamic behavior, or of static behavior rules.<br>
*Các nhóm black-box có test condition mô hình hóa phần tử dữ liệu, hành vi động, hoặc quy tắc hành vi tĩnh.* · Giới thiệu chương 3
</details>

<details><summary><b>domain testing</b></summary>

Checks the behavior on equivalence partitions defined by Boolean expressions of atomic conditions over one or more variables, and at their borders.<br>
*Kiểm hành vi trên equivalence partition định nghĩa bằng biểu thức Boolean của các điều kiện nguyên tử trên một hay nhiều biến, và tại border của chúng.* · 3.1.1
</details>

<details><summary><b>closed border / open border</b></summary>

Closed: ≤, ≥, =. Open: <, >, ≠.<br>
*Đóng: ≤, ≥, =. Mở: <, >, ≠.* · 3.1.1
</details>

<details><summary><b>ON / OFF / IN / OUT point</b></summary>

ON: on a closed border, or inside and closest to an open border. OFF: outside and closest to a closed border, or on an open border. IN: inside, not ON. OUT: outside, not OFF.<br>
*ON: trên border đóng, hoặc trong và gần border mở nhất. OFF: ngoài và gần border đóng nhất, hoặc trên border mở. IN: bên trong, không phải ON. OUT: bên ngoài, không phải OFF.* · 3.1.1
</details>

<details><summary><b>combinatorial testing</b></summary>

Reveals interaction failures by exploring combinations of parameter values (configuration parameters or input data).<br>
*Lộ interaction failure bằng cách khám phá tổ hợp giá trị tham số (tham số cấu hình hoặc input data).* · 3.1.2
</details>

<details><summary><b>base choice coverage</b></summary>

One base coverage item from the base values, plus one item per non-base value obtained by replacing one base value.<br>
*Một base coverage item từ các base value, cộng một item cho mỗi giá trị non-base bằng cách thay một base value.* · 3.1.2
</details>

<details><summary><b>pairwise coverage</b></summary>

Coverage items are pairs of parameter-value pairs for any two parameters.<br>
*Coverage item là cặp parameter-value của hai tham số bất kỳ.* · 3.1.2
</details>

<details><summary><b>random testing</b></summary>

Selects test data randomly from the input domain according to a probability distribution; no recognized coverage criteria.<br>
*Chọn test data ngẫu nhiên từ input domain theo phân bố xác suất; không có coverage criteria được công nhận.* · 3.1.3
</details>

<details><summary><b>CRUD testing</b></summary>

Verifies the lifecycle of data entities through create, read, update and delete operations, using a CRUD matrix (entities × functions).<br>
*Kiểm vòng đời data entity qua thao tác create, read, update, delete, dùng CRUD matrix (entity × function).* · 3.2.1
</details>

<details><summary><b>completeness testing / consistency testing (CRUD)</b></summary>

Completeness: static check that every entity has C, R, U and D. Consistency: dynamic check that functions handle an entity consistently, including negative tests.<br>
*Completeness: kiểm static mỗi entity có đủ C, R, U, D. Consistency: kiểm dynamic các function xử lý entity nhất quán, có negative test.* · 3.2.1
</details>

<details><summary><b>N-switch coverage</b></summary>

Coverage of valid sequences of N+1 consecutive transitions; 0-switch equals valid transitions coverage.<br>
*Phủ các dãy hợp lệ N+1 transition liên tiếp; 0-switch bằng valid transitions coverage.* · 3.2.2
</details>

<details><summary><b>round trip</b></summary>

A loop in a state model whose start and end state are the same and in which no other state occurs twice.<br>
*Vòng trong state model có state đầu và cuối trùng nhau, không state nào khác xuất hiện hai lần.* · 3.2.2
</details>

<details><summary><b>scenario-based testing</b></summary>

Evaluates behavior in realistic scenarios derived from a scenario model, such as an activity diagram or a use case.<br>
*Đánh giá hành vi trong tình huống thực tế lấy từ scenario model, như activity diagram hoặc use case.* · 3.2.3
</details>

<details><summary><b>main scenario / extension / exception</b></summary>

Main: the one typical path to the goal. Extension: another path that still reaches the goal. Exception: a path that does not reach the goal.<br>
*Main: một path điển hình tới mục tiêu. Extension: path khác vẫn đạt mục tiêu. Exception: path không đạt mục tiêu.* · 3.2.3
</details>

<details><summary><b>simple loop coverage</b></summary>

Executing a loop zero times, once, more than once (typical) and the maximum number of times if possible.<br>
*Chạy vòng lặp 0 lần, 1 lần, nhiều lần (điển hình) và số lần tối đa nếu được.* · 3.2.3
</details>

<details><summary><b>checksum (decision table)</b></summary>

Sum of rule scores of a minimized table: 1 per rule, multiplied by the number of values for each "–"; compared with the original table to detect gaps or overlaps.<br>
*Tổng điểm rule của bảng rút gọn: mỗi rule 1, nhân với số giá trị cho mỗi "–"; so với bảng gốc để phát hiện thiếu hoặc chồng lấn.* · 3.3.1
</details>

<details><summary><b>infeasible rule</b></summary>

A rule with a combination of condition values that can never occur.<br>
*Rule có tổ hợp giá trị condition không bao giờ xảy ra.* · 3.3.1
</details>

<details><summary><b>metamorphic testing / metamorphic relation</b></summary>

Generates follow-up test cases from a source test case; the metamorphic relation describes how a change of inputs is reflected in the expected results.<br>
*Sinh follow-up test case từ source test case; metamorphic relation mô tả thay đổi ở input phản ánh thế nào ở expected result.* · 3.3.2
</details>

<details><summary><b>test charter</b></summary>

The mission of a test session with scope, objectives, limitations, timelines and risks; format "Explore [target] With [resources] To discover [information]".<br>
*Mission của một test session, có scope, objective, giới hạn, thời gian, risk; khuôn "Explore [target] With [resources] To discover [information]".* · 3.4.1
</details>

<details><summary><b>session sheet</b></summary>

Where the TA documents test logs of a session: questions, observations, ideas and test results.<br>
*Nơi TA ghi test log của phiên: câu hỏi, quan sát, ý tưởng, kết quả test.* · 3.4.1
</details>

<details><summary><b>read-do checklist / do-confirm checklist</b></summary>

Read-do lists the major elements to consider (e.g. concrete invalid inputs); do-confirm guides the thought process (e.g. are results relevant?).<br>
*Read-do liệt kê các phần tử chính cần xét (vd input invalid cụ thể); do-confirm gợi ý tư duy (vd kết quả có liên quan không?).* · 3.4.2
</details>

<details><summary><b>crowd testing</b></summary>

Distributing tests among internal or external testers with diverse backgrounds and locations.<br>
*Phân phối test cho nhóm tester nội bộ hoặc bên ngoài, đa dạng nền tảng và địa điểm.* · 3.4.3
</details>

## Chương 4: Testing Quality Characteristics

<details><summary><b>functional completeness</b></summary>

Whether everything that is asked for is implemented.<br>
*Mọi thứ được yêu cầu đã được cài chưa.* · 4.1
</details>

<details><summary><b>functional correctness</b></summary>

Whether actual results are correct (accurate, precise, consistent) for valid and invalid inputs.<br>
*Kết quả thực tế có đúng (chính xác, đúng độ chính xác, nhất quán) với input valid và invalid không.* · 4.1
</details>

<details><summary><b>functional appropriateness</b></summary>

Whether the implemented functions facilitate the specified tasks and fulfill the users' needs.<br>
*Chức năng đã cài có giúp hoàn thành nhiệm vụ đặc tả và đáp ứng nhu cầu user không.* · 4.1
</details>

<details><summary><b>interaction capability</b></summary>

Enabling users to complete tasks in specific contexts of use effectively, efficiently and satisfactorily.<br>
*Giúp user hoàn thành nhiệm vụ trong ngữ cảnh cụ thể một cách hiệu quả, hiệu suất, hài lòng.* · 4.2
</details>

<details><summary><b>user experience</b></summary>

How users perceive the test object before they use it, while they use it and afterwards.<br>
*Cảm nhận của user trước, trong và sau khi tương tác với test object.* · 4.2
</details>

<details><summary><b>flexibility</b></summary>

Also called portability; sub-characteristics adaptability, scalability, installability, replaceability.<br>
*Còn gọi portability; đặc tính con adaptability, scalability, installability, replaceability.* · 4.3
</details>

<details><summary><b>adaptability</b></summary>

The test object can be adapted for or transferred to intended target hardware, software or operational environments.<br>
*Test object thích nghi hoặc chuyển được sang phần cứng, phần mềm, môi trường vận hành đích.* · 4.3
</details>

<details><summary><b>installability</b></summary>

The test object installs, uninstalls, updates and can be reconfigured correctly in the environments specified for it.<br>
*Test object cài, gỡ, cập nhật, cấu hình lại đúng trong môi trường đặc tả.* · 4.3
</details>

<details><summary><b>interoperability</b></summary>

Two or more components or systems can exchange information and each can use the information it receives.<br>
*Hai hay nhiều thành phần, hệ thống trao đổi được thông tin và cùng dùng được thông tin đó.* · 4.4
</details>

## Chương 5: Software Defect Prevention

<details><summary><b>defect prevention</b></summary>

Actions that reduce the likelihood of (re)occurrence of defects and mitigate their propagation to later SDLC phases.<br>
*Hành động giảm khả năng defect xuất hiện (lại) và hạn chế defect lan sang phase sau của SDLC.* · Giới thiệu chương 5
</details>

<details><summary><b>DRE (defect removal efficiency)</b></summary>

Defects removed before release divided by the total number of defects.<br>
*Defect loại bỏ trước release chia tổng số defect.* · 5.1
</details>

<details><summary><b>PCE (phase containment effectiveness)</b></summary>

Defects introduced and removed in the same phase divided by all defects introduced in that phase.<br>
*Defect đưa vào và loại bỏ trong cùng phase chia tổng defect đưa vào phase đó.* · 5.1
</details>

<details><summary><b>model-based testing</b></summary>

An MBT tool generates test cases and other testware from an MBT model and test selection criteria defined by the TA.<br>
*Tool MBT sinh test case và testware khác từ MBT model và tiêu chí chọn test do TA đặt.* · 5.2.1
</details>

<details><summary><b>ad hoc reviewing</b></summary>

Informal reviewing with little or no guidance; little preparation, highly dependent on reviewer skills, risk of duplicate anomaly reports.<br>
*Review không chính thức, ít hoặc không hướng dẫn; ít chuẩn bị, phụ thuộc kỹ năng reviewer, dễ trùng báo cáo anomaly.* · 5.2.2
</details>

<details><summary><b>checklist-based reviewing</b></summary>

Evaluating the test basis against a predefined, tailored checklist that is updated with previously missed defects.<br>
*Đánh giá test basis theo checklist định sẵn, được tùy chỉnh, cập nhật với defect từng bỏ sót.* · 5.2.2
</details>

<details><summary><b>scenario-based reviewing</b></summary>

Simulating a process with dry runs; most effective for scenario-based test bases such as use cases or activity diagrams.<br>
*Mô phỏng quy trình bằng dry run; hiệu quả nhất với test basis dạng scenario như use case, activity diagram.* · 5.2.2
</details>

<details><summary><b>role-based reviewing</b></summary>

Reviewers take roles of end-user types or organizational roles, often described by personas.<br>
*Reviewer nhận vai loại end user hoặc vai trò tổ chức, thường mô tả bằng persona.* · 5.2.2
</details>

<details><summary><b>perspective-based reading</b></summary>

Reviewers read from stakeholder viewpoints and try to generate the work product they would derive from the test basis.<br>
*Reviewer đọc theo góc nhìn stakeholder và thử tạo work product họ sẽ làm từ test basis.* · 5.2.2
</details>

<details><summary><b>DDP (defect detection percentage)</b></summary>

A test effectiveness measure for a test level; escaped defects are limited to those the level could have detected; best divided by severity.<br>
*Thước đo hiệu quả của một test level; escaped defect chỉ tính loại level đó có thể phát hiện; nên chia theo severity.* · 5.3.1
</details>

<details><summary><b>test gap analysis</b></summary>

Assesses whether recent code changes have been exercised, focusing effort on new, untested changes.<br>
*Đánh giá thay đổi code gần đây đã được chạy chưa, dồn công vào thay đổi mới chưa test.* · 5.3.1
</details>

<details><summary><b>root cause analysis</b></summary>

Identifying and addressing the underlying causes of a defect rather than its symptoms, mainly to prevent recurrence.<br>
*Tìm và xử lý nguyên nhân gốc của defect thay vì triệu chứng, chủ yếu để ngăn lặp lại.* · 5.3.2
</details>

<details><summary><b>orthogonal defect classification (ODC)</b></summary>

Classifies each defect into mutually exclusive attributes, collected when it is reported and when it is fixed.<br>
*Phân loại mỗi defect vào các thuộc tính loại trừ nhau, thu thập khi báo và khi sửa.* · 5.3.2
</details>
