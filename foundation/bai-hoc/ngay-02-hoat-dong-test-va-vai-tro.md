# Ngày 2: hoạt động test, testware, vai trò và kỹ năng (Ch1 phần 2)

Giáo án buổi 2: học test process (7 nhóm hoạt động và testware của từng nhóm), ảnh hưởng của context, traceability, hai vai trò trong testing, kỹ năng, whole team approach và tính độc lập.

- **Learning objective**: FL-1.4.1 → FL-1.5.3 (8 LO: K1 1 · K2 7)
- **Thời lượng**: ≈ 120 phút
- **Số câu trong đề**: chương 1 có 8 câu (K1 2 · K2 6); trong đề mẫu A–D, nhóm LO hôm nay chiếm 5 câu mỗi đề (câu 4–8), FL-1.4.1 và FL-1.5.2 có ở cả 4 đề
- **Chuẩn bị**: [lý thuyết chương 1](../ly-thuyet/ch01-nen-tang-kiem-thu.md) (mục 1.4, 1.5) · [sổ tay lỗi sai](../so-tay-loi-sai.md) · [bài ngày 01](ngay-01-nen-tang-kiem-thu.md)

## Mục tiêu buổi học

Học xong bạn làm được:

1. Xếp đúng một task vào 1 trong 7 nhóm hoạt động test và chọn đúng testware do hoạt động đó tạo ra (FL-1.4.1, FL-1.4.3, K2).
2. Giải thích các yếu tố context ảnh hưởng tới test process và giá trị của traceability (FL-1.4.2, FL-1.4.4, K2).
3. Phân biệt việc của test management role và testing role (FL-1.4.5, K2).
4. Cho ví dụ kỹ năng chung của tester kèm mục đích; nhớ lợi ích của whole team approach (FL-1.5.1 K2, FL-1.5.2 K1).
5. Phân biệt lợi ích và bất lợi của tính độc lập trong test, xếp được các mức độc lập (FL-1.5.3, K2).

## Lộ trình buổi học

| Bước | Việc làm | Thời gian | Link |
|---|---|---|---|
| 1 | Đọc lại sổ tay lỗi sai của buổi 1, tự nói lại 7 nguyên tắc không nhìn tài liệu | 10 phút | [sổ tay lỗi sai](../so-tay-loi-sai.md) · [điểm phải nhớ ngày 01](ngay-01-nen-tang-kiem-thu.md#điểm-phải-nhớ) |
| 2 | Nhóm 1: 7 nhóm hoạt động test, task của từng nhóm, testware tương ứng (học hai LO cùng lúc bằng bảng bên dưới) | 25 phút | [FL-1.4.1](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-141-k2-explain-the-different-test-activities-and-related-tasks--hoạt-động-test-và-nhiệm-vụ) · [FL-1.4.3](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-143-k2-differentiate-the-testware-that-supports-the-test-activities--testware-theo-hoạt-động) |
| 3 | Nhóm 2: context, traceability, hai vai trò | 20 phút | [FL-1.4.2](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-142-k2-explain-the-impact-of-context-on-the-test-process--ảnh-hưởng-của-context) · [FL-1.4.4](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-144-k2-explain-the-value-of-maintaining-traceability--giá-trị-của-traceability) · [FL-1.4.5](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-145-k2-compare-the-different-roles-in-testing--các-vai-trò-trong-testing) |
| 4 | Nhóm 3: kỹ năng, whole team approach, tính độc lập | 15 phút | [FL-1.5.1](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-151-k2-give-examples-of-the-generic-skills-required-for-testing--kỹ-năng-chung-của-tester) · [FL-1.5.2](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-152-k1-recall-the-advantages-of-the-whole-team-approach--lợi-ích-của-whole-team-approach) · [FL-1.5.3](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-153-k2-distinguish-the-benefits-and-drawbacks-of-independence-of-testing--lợi-và-hại-của-tính-độc-lập) |
| 5 | Làm các câu "Câu hỏi luyện kiểu đề thật" cuối 8 mục LO trên, che đáp án | 25 phút | 8 link ở bước 2–4 |
| 6 | Kiểm tra cuối buổi: 10 câu, bấm 12 phút | 15 phút | [kiểm tra cuối buổi](#kiểm-tra-cuối-buổi) |
| 7 | Chấm, chữa, cập nhật tiến độ; đủ 14 LO chương 1 thì tính tổng điểm hai buổi | 10 phút | [tự đánh giá](#tự-đánh-giá) |

## Điểm phải nhớ

Hoạt động, task và testware (FL-1.4.1, FL-1.4.3; syllabus 1.4.1, 1.4.3):

| Hoạt động | Task tiêu biểu | Testware tạo ra |
|---|---|---|
| Test planning | Xác định test objective, chọn approach phù hợp ràng buộc | Test plan, test schedule, risk register, entry / exit criteria |
| Test monitoring và test control | So tiến độ thực tế với kế hoạch; hành động để đạt objective | Test progress report, chỉ thị điều khiển, thông tin risk |
| Test analysis ("test cái gì") | Phân tích test basis, xác định và ưu tiên test condition, đánh giá testability | Test condition đã ưu tiên (vd acceptance criteria), defect report về test basis |
| Test design ("test thế nào") | Biến test condition thành test case; xác định coverage item; test data requirement; thiết kế test environment | Test case, test charter, coverage item, test data requirement, test environment requirement |
| Test implementation | Tạo testware để chạy test; gom test procedure, test suite; lập test execution schedule; dựng và kiểm test environment | Test procedure, test script, test suite, test data, test execution schedule, test environment item (stub, driver, simulator, service virtualization) |
| Test execution | Chạy test theo lịch; so actual với expected; ghi log; phân tích anomaly | Test log, defect report |
| Test completion | Tạo change request cho defect chưa xử lý; lưu trữ testware; tắt test environment về trạng thái đã thỏa thuận; rút kinh nghiệm | Test completion report, action item cải tiến, lessons learned, change request |

| Ý | Nội dung cần nhớ | LO |
|---|---|---|
| Hoạt động không cứng thứ tự | Có vẻ tuần tự nhưng thường làm lặp hoặc song song, cần điều chỉnh theo dự án | FL-1.4.1 |
| 8 nhóm yếu tố context | Stakeholder · team member · business domain · technical factor · project constraint · organizational factor · SDLC · tool | FL-1.4.2 |
| Context ảnh hưởng tới | Test strategy, test technique, mức automation, coverage yêu cầu, mức chi tiết testware, test reporting | FL-1.4.2 |
| Traceability nối | Test basis ↔ testware (test condition, risk, test case) ↔ test result ↔ defect | FL-1.4.4 |
| Giá trị traceability | Đánh giá coverage · test case ↔ requirement để biết requirement đã được phủ · test result ↔ risk để đánh giá residual risk · xác định impact của thay đổi · hỗ trợ audit, IT governance · báo cáo dễ hiểu cho stakeholder | FL-1.4.4 |
| Test management role | Chịu trách nhiệm chung về test process, đội test, dẫn dắt; chủ yếu planning, monitoring, control, completion | FL-1.4.5 |
| Testing role | Chịu trách nhiệm phần kỹ thuật; chủ yếu analysis, design, implementation, execution | FL-1.4.5 |
| Vai trò không phải chức danh | Team leader, test manager, development manager đều có thể làm test management role; một người có thể giữ cả hai vai trò | FL-1.4.5 |
| Kỹ năng và mục đích | Testing knowledge → hiệu quả (effectiveness) · thoroughness, curiosity, tỉ mỉ → tìm defect khó · giao tiếp, lắng nghe → làm việc với stakeholder, báo defect · tư duy phân tích, phản biện, sáng tạo → effectiveness · technical knowledge → hiệu suất (efficiency), vd dùng tool · domain knowledge → hiểu và trao đổi với người dùng | FL-1.5.1 |
| Truyền đạt tin xấu | Tester hay mang tin xấu; confirmation bias; báo defect theo cách xây dựng | FL-1.5.1 |
| Whole team approach | Từ Extreme Programming; ai có đủ kỹ năng thì làm được mọi task; mọi người chịu trách nhiệm chất lượng; chung workspace (thật hoặc ảo) để dễ giao tiếp; lợi ích: team dynamics, giao tiếp, cộng tác, synergy | FL-1.5.2 |
| Khi nào không hợp | Ví dụ safety-critical cần mức độc lập cao | FL-1.5.2 |
| Bốn mức độc lập | Tác giả tự test (không độc lập) → đồng nghiệp cùng đội (một phần) → tester ngoài đội, trong tổ chức (cao) → tester ngoài tổ chức (rất cao); tốt nhất kết hợp nhiều mức | FL-1.5.3 |
| Độc lập: lợi và hại | Lợi: nhận ra loại failure khác nhờ khác nền tảng, góc nhìn, bias; dám phản biện giả định. Hại: bị cô lập, thiếu cộng tác, quan hệ đối đầu; developer mất ý thức trách nhiệm chất lượng; tester bị coi là nút thắt, bị đổ lỗi chậm release | FL-1.5.3 |

## Kiểm tra cuối buổi

10 câu (K1 2 · K2 8), bấm 12 phút.

**Câu 1**

A new version of a concert streaming app has been released, and the testers are wrapping up their work for this milestone.

Which of their tasks belongs to test completion?

a) Setting up the servers of the test lab and checking that they work as intended

b) Returning the test lab to the state agreed with the operations team

c) Checking the observed outcomes of each test against the predicted outcomes

d) Specifying which customer accounts and playlists the tests will need

Select ONE option.

**Câu 2**

Which of the following statements about the test activities is correct?

a) Test analysis answers the question "how to test?"

b) Test design answers the question "what to test?" in terms of measurable coverage criteria

c) The test activities must always be performed in the same fixed sequence, whatever the project

d) Although they may appear to follow a logical sequence, the test activities are often implemented iteratively or in parallel

Select ONE option.

**Câu 3**

The testers of a port container terminal system have never applied test techniques and need training before they can use them in the next release.

Which contextual factor of the test process does this situation describe?

a) Business domain

b) Technical factors

c) Team members

d) Project constraints

Select ONE option.

**Câu 4**

To test a port container terminal system, the team creates a service virtualization that imitates the interface of the customs authority.

In which test activity is this work product typically created?

a) Test implementation

b) Test design

c) Test analysis

d) Test execution

Select ONE option.

**Câu 5**

Before go-live of an emergency dispatch system, the test manager must tell the stakeholders which level of risk still remains in the system.

Which kind of traceability is MOST useful for this purpose?

a) Traceability between the test cases and the testers who designed them

b) Traceability between the test results and the risks

c) Traceability between the defects and the developers who fixed them

d) Traceability between the test procedures and the test environments

Select ONE option.

**Câu 6**

In a company that develops a fleet tracking system, one person takes on the test management role for the next release.

Which TWO test activities will this role MAINLY focus on?

a) Test planning

b) Test analysis

c) Test design

d) Test execution

e) Test completion

Select TWO options.

**Câu 7**

Which of the following correctly pairs a generic skill of a tester with its purpose?

a) Domain knowledge, to increase the efficiency of testing by automating tests

b) Thoroughness and curiosity, to communicate effectively with business representatives

c) Testing knowledge, to be able to talk with business representatives in their own terms

d) Technical knowledge, to increase the efficiency of testing, for example by using appropriate test tools

Select ONE option.

**Câu 8**

In the whole team approach, why do the team members share the same workspace, physical or virtual?

a) Because co-location facilitates communication and interaction

b) So that managers can monitor the work of each team member

c) Because regulations require developers and testers to sit together

d) To keep the testers independent of the developers

Select ONE option.

**Câu 9**

In which of the following situations may the whole team approach NOT be appropriate?

a) The team works in a shared virtual workspace

b) Business representatives are members of the team

c) The product is safety-critical and a high level of test independence is needed

d) The team follows Extreme Programming practices

Select ONE option.

**Câu 10**

The components of a dental clinic scheduling system can be tested by:

1. Testers of an external testing company
2. The author of the component
3. A developer from the same team as the author
4. Testers from the company's test department, outside the author's team

Which option lists them from the LOWEST to the HIGHEST level of independence?

a) 2, 3, 4, 1

b) 3, 2, 4, 1

c) 2, 4, 3, 1

d) 2, 3, 1, 4

Select ONE option.

<details>
<summary>Đáp án và giải thích</summary>

| Câu | Đáp án | LO |
|---|---|---|
| 1 | b | FL-1.4.1 (K2) |
| 2 | d | FL-1.4.1 (K2) |
| 3 | c | FL-1.4.2 (K2) |
| 4 | a | FL-1.4.3 (K2) |
| 5 | b | FL-1.4.4 (K2) |
| 6 | a, e | FL-1.4.5 (K2) |
| 7 | d | FL-1.5.1 (K2) |
| 8 | a | FL-1.5.2 (K1) |
| 9 | c | FL-1.5.2 (K1) |
| 10 | a | FL-1.5.3 (K2) |

**Câu 1: b**

- Vì sao đúng: đưa test lab về trạng thái đã thỏa thuận chính là tắt test environment về trạng thái đã thỏa thuận, một task của test completion (syllabus 1.4.1), cùng với tạo change request, lưu trữ testware, rút kinh nghiệm, viết test completion report.
- a) sai: dựng và kiểm test environment là test implementation.
- c) sai: so kết quả thực tế với kết quả mong đợi là test execution.
- d) sai: xác định cần dữ liệu test nào là test data requirement, thuộc test design.

**Câu 2: d**

- Vì sao đúng: syllabus 1.4.1 nói các hoạt động test trông như tuần tự nhưng thường được làm lặp hoặc song song, và cần điều chỉnh theo hệ thống, dự án.
- a) sai: test analysis trả lời "test cái gì?"; "test thế nào?" là test design.
- b) sai: đảo chiều; "test cái gì?" theo tiêu chí coverage đo được là test analysis.
- c) sai: trái với câu trên của syllabus; test process còn được điều chỉnh theo context (1.4, 1.4.2).

**Câu 3: c**

- Vì sao đúng: syllabus 1.4.2 xếp kỹ năng, kiến thức, kinh nghiệm, nhu cầu đào tạo vào nhóm "team members".
- a) sai: business domain là mức trọng yếu của test object, risk, nhu cầu thị trường, quy định pháp lý.
- b) sai: technical factors là loại phần mềm, kiến trúc, công nghệ.
- d) sai: project constraints là phạm vi, thời gian, ngân sách, nguồn lực; tình huống nói về kỹ năng và đào tạo của người trong đội.

**Câu 4: a**

- Vì sao đúng: syllabus 1.4.3 xếp test environment item (stub, driver, simulator, service virtualization) vào work product của test implementation.
- b) sai: test design chỉ tạo test environment **requirement** (cần môi trường gì), chưa dựng thứ đó.
- c) sai: test analysis tạo test condition và defect report về test basis.
- d) sai: test execution tạo test log và defect report.

**Câu 5: b**

- Vì sao đúng: syllabus 1.4.4 nêu ví dụ traceability từ test result tới risk dùng để đánh giá mức residual risk của test object.
- a) sai: traceability không nhằm theo dõi cá nhân tester; syllabus không nêu ví dụ này.
- c) sai: nối defect với người sửa không cho biết risk nào còn lại.
- d) sai: nối test procedure với môi trường không trả lời câu hỏi về risk.

**Câu 6: a, e**

- Vì sao đúng: syllabus 1.4.5 nói test management role tập trung chủ yếu vào test planning, test monitoring, test control và test completion; trong các lựa chọn chỉ có planning (a) và completion (e).
- b), c), d) sai: test analysis, test design, test execution (cùng test implementation) là trọng tâm của testing role.
- Ghi nhớ: hai vai trò chia đôi 7 hoạt động; vai trò không phải chức danh, một người có thể giữ cả hai.

**Câu 7: d**

- Vì sao đúng: syllabus 1.5.1 ghép technical knowledge với việc tăng efficiency của testing, vd dùng tool phù hợp.
- a) sai: domain knowledge dùng để hiểu và trao đổi với người dùng cuối, đại diện nghiệp vụ.
- b) sai: thoroughness, curiosity dùng để tìm defect, nhất là defect khó tìm; giao tiếp với stakeholder là mục đích của kỹ năng giao tiếp.
- c) sai: testing knowledge dùng để tăng effectiveness, vd dùng test technique; trao đổi với đại diện nghiệp vụ là mục đích của domain knowledge.

**Câu 8: a**

- Vì sao đúng: syllabus 1.5.2 nói thành viên chung workspace (thật hoặc ảo) vì ngồi cùng nhau giúp giao tiếp và tương tác.
- b) sai: syllabus không nêu mục đích giám sát.
- c) sai: không có quy định nào như vậy trong syllabus.
- d) sai: ngồi chung không nhằm giữ độc lập; ngược lại, độc lập cao là lý do có khi không dùng whole team approach.

**Câu 9: c**

- Vì sao đúng: syllabus 1.5.2 nói whole team approach không phải lúc nào cũng hợp, vd tình huống safety-critical cần mức độc lập test cao.
- a) sai: workspace ảo vẫn là một dạng chung workspace của whole team approach.
- b) sai: tester cộng tác với đại diện nghiệp vụ là một phần của whole team approach.
- d) sai: whole team approach bắt nguồn từ Extreme Programming, nên XP không phải lý do để không dùng.

**Câu 10: a**

- Vì sao đúng: syllabus 1.5.3: tác giả tự test là không độc lập; đồng nghiệp cùng đội là một phần độc lập; tester ngoài đội nhưng trong tổ chức là độc lập cao; tester ngoài tổ chức là rất cao. Thứ tự 2 → 3 → 4 → 1.
- b) sai: đặt đồng nghiệp thấp hơn chính tác giả.
- c) sai: đặt phòng test của công ty thấp hơn đồng nghiệp cùng đội.
- d) sai: đặt công ty bên ngoài thấp hơn phòng test nội bộ.

</details>

## Tự đánh giá

| Điểm | Kết luận | Việc tiếp theo |
|---|---|---|
| ≥ 8/10 | Qua | Tick LO, chương 1 xong; sang ngày 3 |
| 6–7 | Chưa chắc | Sai câu 1, 2, 4, 6: học lại bảng hoạt động – task – testware; sai câu 7–10: đọc lại [mục 1.5 trong lý thuyết](../ly-thuyet/ch01-nen-tang-kiem-thu.md#fl-151-k2-give-examples-of-the-generic-skills-required-for-testing--kỹ-năng-chung-của-tester) |
| < 6 | Chưa qua | Học lại bước 2–4, tự chép bảng hoạt động – testware ra giấy không nhìn tài liệu, làm lại cả 10 câu |

- Tick FL-1.4.1 → FL-1.5.3 trong [checklist 64 LO](../lo-trinh/checklist-64-lo.md#chương-1-fundamentals-of-testing), ghi mức "Tự tin" 1–3.
- Ghi điểm và thời gian vào dòng ngày 2 của [tiến độ](../tien-do.md); cộng với điểm ngày 1 để biết tỉ lệ đúng chương 1 (mục tiêu ≥ 70 %).
- Câu sai ghi vào [sổ tay lỗi sai](../so-tay-loi-sai.md), nguồn "bài học ngày 02 câu N".

## Bẫy của chủ đề này

1. **Tráo hoạt động**: cùng một chủ đề nhưng mỗi hoạt động tạo một thứ khác, vd test environment requirement (design) với test environment item (implementation), test condition (analysis) với test case (design). Theo giải thích đề mẫu C câu 4, EP và BVA dùng nhiều nhất ở test analysis và test design; đề mẫu C câu 5 và D câu 5 hỏi testware thuộc hoạt động nào.
2. **Yếu tố context "nghe có lý"**: theo giải thích đề mẫu A câu 5, SDLC, product risk và yêu cầu quy định ảnh hưởng đáng kể tới test approach; số defect của dự án trước và cách dựng test environment thì không đáng kể.
3. **Residual risk cần trace mọi risk**: theo giải thích đề mẫu B câu 6, muốn đánh giá residual risk phải có traceability giữa tất cả risk và test result, không chỉ những risk đã có test pass.
4. **Vai trò theo hoạt động, không theo chức danh**: theo giải thích đề mẫu D câu 6, test completion report là đầu ra chính của test completion nên thuộc test management role; đề mẫu A câu 6 là câu Select TWO về việc của testing role.
5. **Whole team approach có điều kiện**: "ai cũng làm được mọi task" chỉ đúng khi người đó có kỹ năng và kiến thức cần thiết (giải thích đề mẫu B câu 8).
6. **Biến bất lợi thành lợi ích**: theo giải thích đề mẫu C câu 8 và D câu 8, tester độc lập dễ rơi vào quan hệ đối đầu, bị coi là nút thắt và bị đổ lỗi chậm release; lựa chọn khen sự tách biệt là bẫy.
