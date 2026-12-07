# Lỗi hay sai khi thi CTFL

Các cặp khái niệm hay nhầm nhất, mỗi cặp một bảng so sánh, một câu nhớ và mục syllabus để đối chiếu.

- **Nguồn**: syllabus CTFL v4.0.1 (mục ghi ở từng phần); chỗ syllabus không định nghĩa ghi "diễn giải"
- **Cách dùng**: đọc lướt bảng, che cột phải tự nói lại; chép câu sai của mình vào [sổ tay lỗi sai](../so-tay-loi-sai.md)
- **Liên quan**: [mẹo làm bài](meo-lam-bai.md) · [công thức](../on-tap-nhanh/cong-thuc.md) · [thẻ ghi nhớ](../on-tap-nhanh/the-ghi-nho.md)

## Mục lục

1. [Error, defect, failure, root cause](#1-error-defect-failure-root-cause)
2. [Verification và validation](#2-verification-và-validation)
3. [Testing, debugging và QA](#3-testing-debugging-và-qa)
4. [Confirmation testing và regression testing](#4-confirmation-testing-và-regression-testing)
5. [Test level và test type](#5-test-level-và-test-type)
6. [Static testing và dynamic testing](#6-static-testing-và-dynamic-testing)
7. [Các loại review và vai trò](#7-các-loại-review-và-vai-trò)
8. [Entry criteria và exit criteria](#8-entry-criteria-và-exit-criteria)
9. [Project risk và product risk](#9-project-risk-và-product-risk)
10. [Test policy, test strategy, test plan, test approach](#10-test-policy-test-strategy-test-plan-test-approach)
11. [2-value và 3-value BVA](#11-2-value-và-3-value-bva)
12. [Statement coverage và branch coverage](#12-statement-coverage-và-branch-coverage)
13. [Công thức coverage của từng kỹ thuật](#13-công-thức-coverage-của-từng-kỹ-thuật)
14. [Các cặp khác hay nhầm](#14-các-cặp-khác-hay-nhầm)

## 1. Error, defect, failure, root cause

Syllabus mục 1.2.3 · FL-1.2.3.

```mermaid
flowchart LR
    RC["Root cause: lý do gốc, vd áp lực thời gian"] --> E["Error: con người làm sai"]
    E --> D["Defect: chỗ sai nằm trong work product"]
    D -- "khi được thực thi" --> F["Failure: hệ thống chạy sai"]
    ENV["Điều kiện môi trường, vd bức xạ"] -.-> F
```

| Khái niệm | Là gì | Ở đâu | Ví dụ |
|---|---|---|---|
| Root cause | Lý do nền tảng khiến vấn đề xảy ra (vd tình huống dẫn tới error) | Con người, quy trình, tổ chức | Dev bị ép deadline, chưa được đào tạo về múi giờ |
| Error (mistake) | Hành động sai của con người | Đầu người làm | Dev hiểu nhầm "trên 18 tuổi" thành "từ 18 tuổi" |
| Defect (fault, bug) | Chỗ sai trong work product | Requirement, code, test script, build file | Code viết `age >= 18` thay cho `age > 18` |
| Failure | Hệ thống không làm điều phải làm, hoặc làm điều không được làm | Khi chạy | Người đúng 18 tuổi vẫn đăng ký được |

- Không phải defect nào cũng gây failure: có defect chỉ gây failure trong điều kiện đặc biệt, có defect không bao giờ gây failure.
- Failure có thể do môi trường (bức xạ, trường điện từ làm hỏng firmware), không nhất thiết do error.
- Root cause tìm bằng root cause analysis, làm khi có failure hoặc phát hiện defect; xử lý root cause giúp ngăn defect tương tự.
- Static testing tìm thẳng **defect**; dynamic testing gây ra **failure**, rồi phân tích mới ra defect (1.1.2, 3.1.3).

**Câu nhớ**: người làm *error*, sản phẩm chứa *defect*, lúc chạy lộ ra *failure*; *root cause* là vì sao người làm sai.

## 2. Verification và validation

Syllabus mục 1.1, 1.3 (nguyên tắc 7), 2.2.1 · FL-1.1.1, FL-1.3.1.

| | Verification | Validation |
|---|---|---|
| Câu hỏi | Hệ thống có đáp ứng **requirement đã đặc tả** không? | Hệ thống có đáp ứng **nhu cầu của user và stakeholder** trong môi trường vận hành không? |
| So với | Đặc tả | Nhu cầu thật |
| Ví dụ test objective | "Verifying whether specified requirements have been fulfilled" | "Validating whether the test object is complete and works as expected by the stakeholders" |
| Hay gắn với | System testing theo đặc tả | Acceptance testing (tập trung vào validation, 2.2.1) |
| Bẫy liên quan | Absence-of-defects fallacy: verify kỹ, sửa hết defect vẫn có thể ra hệ thống không ai cần | |

- Static testing dùng được cho **cả** verification lẫn validation (3.1).
- Testing **gồm cả hai**; quan niệm sai phổ biến là testing chỉ là verification (1.1).

**Câu nhớ**: verification = "làm **đúng** sản phẩm theo đặc tả"; validation = "làm **đúng cái** người dùng cần" (diễn giải).

## 3. Testing, debugging và QA

Syllabus mục 1.1.2, 1.2.2 · FL-1.1.2, FL-1.2.2.

| | Testing | Debugging | Quality assurance (QA) |
|---|---|---|---|
| Bản chất | Kích hoạt failure (dynamic) hoặc tìm thẳng defect (static) | Tìm nguyên nhân failure, phân tích, loại bỏ defect | Triển khai và cải tiến quy trình |
| Hướng | Product-oriented, **corrective** | Sửa lỗi, là hoạt động **không phải testing** | Process-oriented, **preventive** |
| Ai | Tester và mọi stakeholder có kỹ năng test | Thường là developer | Trách nhiệm của **mọi người** trong dự án |
| Dùng test result để | Sửa defect | | Phản hồi về chất lượng quy trình dev và test |

- Debugging sau dynamic testing gồm: tái hiện failure → chẩn đoán (tìm defect) → sửa defect.
- Debugging sau static testing chỉ cần loại bỏ defect, không cần tái hiện hay chẩn đoán.
- Testing là một dạng chính của quality control; các dạng khác: formal methods, simulation, prototyping.

**Câu nhớ**: testing *tìm*, debugging *sửa*, QA *phòng* qua quy trình.

## 4. Confirmation testing và regression testing

Syllabus mục 2.2.3 · FL-2.2.3.

| | Confirmation testing | Regression testing |
|---|---|---|
| Câu hỏi | Defect gốc đã được sửa **thật** chưa? | Thay đổi (kể cả bản sửa) có gây **hậu quả xấu ở chỗ khác** không? |
| Chạy cái gì | Các test từng fail vì defect đó; thêm test cho phần code phải đổi khi sửa; tối thiểu là chạy lại các bước tái hiện failure | Bộ regression test, phạm vi dựa trên impact analysis |
| Phạm vi | Đúng chỗ defect | Cùng component, component khác, hệ thống kết nối, cả môi trường |
| Thứ tự | Thường trước | Sau, kể cả với bản sửa đã qua confirmation testing |
| Automation | Không bắt buộc | Ứng viên mạnh cho automation vì chạy nhiều lần, số test tăng dần |
| Ai | Tốt nhất là người đã chạy test ban đầu (1.1.2) | |

- Cả hai cần ở **mọi** test level nếu có sửa defect hoặc thay đổi ở level đó.
- Maintenance testing cũng gồm cả hai: kiểm tra thay đổi thành công và kiểm tra regression ở phần không đổi (2.3).

**Câu nhớ**: confirmation nhìn **vào** chỗ đã sửa; regression nhìn **ra xung quanh** chỗ đã sửa.

## 5. Test level và test type

Syllabus mục 2.2, 2.2.1, 2.2.2 · FL-2.2.1, FL-2.2.2.

| | Test level | Test type |
|---|---|---|
| Định nghĩa | Nhóm hoạt động test được tổ chức, quản lý cùng nhau; mỗi level là một instance của test process | Nhóm hoạt động test liên quan tới đặc tính chất lượng cụ thể |
| Trả lời | Test **ở giai đoạn / phạm vi nào** | Test **khía cạnh nào** |
| Danh sách trong syllabus | Component, component integration, system, system integration, acceptance | Functional, non-functional, black-box, white-box |
| Phân biệt bằng | Test object, test objective, test basis, defect và failure, approach và trách nhiệm | Đặc tính chất lượng / cơ sở thiết kế test |

```mermaid
flowchart LR
    subgraph L["Test level (khi nào, phạm vi nào)"]
        L1["Component"] --> L2["Component integration"] --> L3["System"] --> L4["System integration"] --> L5["Acceptance"]
    end
    subgraph T["Test type (khía cạnh nào)"]
        T1["Functional"]
        T2["Non-functional"]
        T3["Black-box"]
        T4["White-box"]
    end
    T -. "áp dụng được ở mọi level" .-> L
```

- Cả 4 test type áp dụng được ở **mọi** test level, chỉ khác trọng tâm.
- Confirmation và regression testing không nằm trong 4 test type của 2.2.2; syllabus tách riêng ở 2.2.3.
- System integration testing test giao tiếp với **hệ thống / dịch vụ bên ngoài**; component integration testing test giao tiếp **giữa các component**.

**Câu nhớ**: level là **tầng** của tòa nhà, type là **loại kiểm tra** (điện, nước) làm được ở tầng nào cũng được (diễn giải).

## 6. Static testing và dynamic testing

Syllabus mục 1.1, 3.1, 3.1.3 · FL-3.1.3.

| | Static testing | Dynamic testing |
|---|---|---|
| Chạy phần mềm? | Không | Có |
| Hình thức | Review (thủ công), static analysis (công cụ) | Chạy test case theo test technique |
| Tìm ra | **Defect trực tiếp** | **Failure**, phân tích sau mới ra defect |
| Áp dụng cho | Cả work product **không chạy được** (requirement, test plan, hợp đồng, model) | Chỉ work product **chạy được** |
| Đo được | Đặc tính không phụ thuộc chạy code, vd maintainability | Đặc tính phụ thuộc chạy code, vd performance efficiency |
| Mạnh ở | Defect trong requirement, design, đường code hiếm khi chạy, code không tới được, lệch coding standard, sai interface spec, một số lỗ hổng bảo mật | Defect chỉ lộ khi chạy |

- Hai loại **bổ sung** cho nhau, có mục tiêu tương tự; có loại defect chỉ một trong hai tìm được.
- Không static test được: thứ khó hiểu với người và không nên phân tích bằng tool, vd mã thực thi của bên thứ ba vì lý do pháp lý (3.1.1).
- Static analysis cần work product có cấu trúc để kiểm (code, model, văn bản có cú pháp hình thức).

**Câu nhớ**: static **đọc** để thấy defect, dynamic **chạy** để thấy failure.

## 7. Các loại review và vai trò

Syllabus mục 3.2.3, 3.2.4 · FL-3.2.3, FL-3.2.4.

| | Informal review | Walkthrough | Technical review | Inspection |
|---|---|---|---|---|
| Quy trình | Không theo quy trình định nghĩa, không cần output tài liệu chính thức | | | Theo **đầy đủ** quy trình review chung (formal nhất) |
| Người dẫn | | **Author** | **Moderator** | Syllabus không nêu riêng; author không được làm review leader |
| Mục tiêu chính | Phát hiện anomaly | Nhiều mục tiêu: đánh giá chất lượng, đào tạo reviewer, đạt đồng thuận, ý tưởng mới, giúp author tiến bộ, phát hiện anomaly | **Đạt đồng thuận, ra quyết định về vấn đề kỹ thuật**; cùng các mục tiêu khác | **Tìm tối đa anomaly**; thu metrics để cải tiến SDLC |
| Reviewer | | | Người có chuyên môn kỹ thuật | |
| Individual review trước | | Có thể, không bắt buộc | | Theo quy trình đầy đủ |
| Ràng buộc đặc biệt | | | | Author **không** làm review leader hay scribe |

Ô trống: syllabus không nêu cho loại review đó.

| Vai trò | Trách nhiệm |
|---|---|
| Manager | Quyết định review cái gì, cấp nguồn lực (người, thời gian) |
| Author | Tạo và sửa work product |
| Moderator (facilitator) | Điều hành buổi họp hiệu quả: hòa giải, quản lý thời gian, môi trường an toàn để nói |
| Scribe (recorder) | Gom anomaly của reviewer, ghi quyết định và anomaly mới trong buổi họp |
| Reviewer | Thực hiện review |
| Review leader | Chịu trách nhiệm chung: quyết định ai tham gia, tổ chức khi nào, ở đâu |

- Quy trình review (3.2.2): planning → review initiation → individual review → communication and analysis → fixing and reporting.
- Anomaly chưa chắc là defect; phân tích ở bước communication and analysis.

**Câu nhớ**: walkthrough do **author** dẫn, technical review do **moderator** dẫn, inspection **formal nhất** và author đứng ngoài vai leader / scribe.

## 8. Entry criteria và exit criteria

Syllabus mục 5.1.3 · FL-5.1.3.

| | Entry criteria | Exit criteria |
|---|---|---|
| Định nghĩa | Điều kiện tiên quyết để **bắt đầu** một hoạt động | Điều phải đạt để **tuyên bố xong** một hoạt động |
| Ví dụ điển hình | Có sẵn nguồn lực (người, tool, môi trường, test data, ngân sách, thời gian); có sẵn testware (test basis, requirement test được, user story, test case); chất lượng ban đầu của test object (vd mọi smoke test đã pass) | Thước đo độ kỹ (coverage đạt được, số defect chưa xử lý, defect density, số test case fail); tiêu chí có / không (đã chạy hết test theo plan, đã static test, mọi defect đã báo cáo, mọi regression test đã automation) |
| Agile gọi là | **Definition of Ready** (cho user story) | **Definition of Done** |
| Không đạt thì | Hoạt động khó hơn, tốn thời gian, chi phí, rủi ro hơn | Chưa xong; hết thời gian / ngân sách vẫn có thể dừng nếu stakeholder chấp nhận rủi ro |

- Mỗi test level nên có entry và exit criteria riêng; ở mô hình tuần tự, exit criteria của level trước thường là một phần entry criteria của level sau (2.2).
- Bẫy: "smoke test đã pass" là **entry**; "đạt 100 % coverage" là **exit**.

**Câu nhớ**: entry là **vé vào cửa**, exit là **điều kiện tan buổi** (diễn giải).

## 9. Project risk và product risk

Syllabus mục 5.2.2 · FL-5.2.2.

| | Project risk | Product risk |
|---|---|---|
| Liên quan tới | Quản lý và kiểm soát dự án | Đặc tính chất lượng của sản phẩm (ISO 25010) |
| Nhóm / ví dụ | Tổ chức (giao trễ, ước lượng sai, cắt chi phí); con người (thiếu kỹ năng, xung đột, thiếu người); kỹ thuật (scope creep, tool hỗ trợ kém); nhà cung cấp (bên thứ ba giao hỏng, phá sản) | Thiếu / sai chức năng, tính toán sai, lỗi runtime, kiến trúc kém, thuật toán kém hiệu quả, thời gian phản hồi chậm, trải nghiệm kém, lỗ hổng bảo mật |
| Khi xảy ra ảnh hưởng | Lịch, ngân sách, phạm vi dự án | User không hài lòng, mất doanh thu / uy tín, thiệt hại bên thứ ba, chi phí bảo trì, phạt hình sự, thậm chí thương vong |

- Bẫy: "technical issues" như scope creep, tool kém là **project risk**, không phải product risk.
- Bẫy: "response time chậm" nghe kỹ thuật nhưng là **product risk** (đặc tính chất lượng).
- Risk level xác định bởi risk likelihood và risk impact (5.2.1).

**Câu nhớ**: project risk hỏi "dự án **có xong** đúng hạn, đúng tiền không"; product risk hỏi "sản phẩm **có tốt** không".

## 10. Test policy, test strategy, test plan, test approach

Syllabus mục 5.1.1, 5.2 · FL-5.1.1. Syllabus chỉ định nghĩa test plan và nêu test approach là một phần của test plan; mô tả test policy và test strategy dưới đây là **diễn giải**.

| Thuật ngữ | Syllabus nói gì | Cấp | Ví dụ |
|---|---|---|---|
| Test policy | Test plan phải tuân theo test policy hiện có hoặc giải thích vì sao lệch (5.1.1) | Tổ chức (diễn giải) | "Công ty test để giảm rủi ro cho khách hàng" |
| Test strategy | Như trên; là keyword chương 5 | Tổ chức hoặc nhiều dự án (diễn giải) | "Mọi dự án web phải có regression tự động" |
| Test plan | Mô tả test objective, nguồn lực, quy trình cho một dự án test; nội dung: context, giả định và ràng buộc, stakeholder, communication, risk register, test approach, ngân sách và lịch | Dự án / test project | Test plan release 2.0 |
| Test approach | Một phần nội dung test plan: test level, test type, test technique, test deliverable, entry / exit criteria, independence, metrics, yêu cầu test data và môi trường, chỗ lệch khỏi policy / strategy | Trong test plan | "Component test đạt 100 % branch coverage; dùng BVA cho trường số tiền" |
| Risk-based testing | Một test approach: chọn, ưu tiên, quản lý hoạt động test dựa trên risk analysis và risk control (5.2) | | |

**Câu nhớ**: policy nói **vì sao** test, strategy nói **thường test thế nào**, plan nói **dự án này test ra sao**, approach là **phần "làm thế nào"** bên trong plan (diễn giải).

## 11. 2-value và 3-value BVA

Syllabus mục 4.2.2 · FL-4.2.2.

| | 2-value BVA | 3-value BVA |
|---|---|---|
| Coverage item mỗi biên | Biên + hàng xóm gần nhất thuộc **partition kề** | Biên + **cả hai** hàng xóm |
| Mọi item đều là boundary value? | Có | Không, một số item nằm trong partition |
| Độ chặt | Kém hơn | Chặt hơn, bắt được lỗi 2-value bỏ sót |
| Coverage | Số boundary value đã test / tổng boundary value | Số (biên + hàng xóm) đã test / tổng (biên + hàng xóm) |

Ví dụ (tự đặt): tuổi hợp lệ 18–60, số nguyên.

```mermaid
flowchart LR
    P1["≤ 17: không hợp lệ"] --- B1["biên 17 / 18"] --- P2["18 – 60: hợp lệ"] --- B2["biên 60 / 61"] --- P3["≥ 61: không hợp lệ"]
```

| Biên | Item 2-value | Item 3-value |
|---|---|---|
| 17 (max của P1) | 17, 18 | 16, 17, 18 |
| 18 (min của P2) | 18, 17 | 17, 18, 19 |
| 60 (max của P2) | 60, 61 | 59, 60, 61 |
| 61 (min của P3) | 61, 60 | 60, 61, 62 |
| **Sau khi bỏ trùng** | **{17, 18, 60, 61} = 4** | **{16, 17, 18, 19, 59, 60, 61, 62} = 8** |

- Bẫy 1: quên **bỏ trùng** ở 3-value, đếm 4 × 3 = 12 là sai.
- Bẫy 2: partition vô hạn (≤ 17, ≥ 61) chỉ có **một** biên.
- Bẫy 3: đề hỏi 2-value mà chọn số của 3-value, hoặc ngược lại; gạch chân chữ "2-value" / "3-value".
- Bẫy 4: giá trị giữa partition (vd 40) không phải coverage item BVA, không làm tăng coverage.

**Câu nhớ**: 2-value **bắt tay qua ranh giới**, 3-value **đứng giữa hai hàng xóm** (diễn giải).

## 12. Statement coverage và branch coverage

Syllabus mục 4.3.1, 4.3.2 · FL-4.3.1, FL-4.3.2.

| | Statement coverage | Branch coverage |
|---|---|---|
| Coverage item | Executable statement | Branch: chuyển điều khiển giữa 2 node trong control flow graph |
| Gồm | Mọi câu lệnh thực thi được | Cả nhánh **không điều kiện** và **có điều kiện** (True / False của if, các case của switch, thoát / tiếp tục vòng lặp) |
| 100 % bảo đảm | Mọi câu lệnh chạy ít nhất 1 lần | Mọi nhánh chạy ít nhất 1 lần, **và** 100 % statement coverage |
| Không bảo đảm | Mọi nhánh / logic quyết định; defect phụ thuộc dữ liệu (chia cho 0) | Defect cần một **đường đi cụ thể** |
| Quan hệ | Bị bao hàm | **Subsumes** statement coverage |

Ví dụ: `if` không có `else`.

```text
1  read x
2  if x > 0 then
3      x = x * 2
4  end if
5  print x
```

- Test x = 5: chạy mọi câu lệnh thực thi được → 100 % statement coverage.
- Nhưng nhánh False của `if` (x ≤ 0, nhảy thẳng tới dòng 5) chưa chạy → chưa đạt 100 % branch coverage.
- Thêm test x = -1 → đạt 100 % branch coverage.
- Hai test có 40 % và 65 % statement coverage thì gộp lại được **ít nhất 65 %, nhiều nhất 100 %**, không phải 105 % (diễn giải bằng phép hợp tập hợp; cùng dạng đề mẫu B câu về T1, T2).

**Câu nhớ**: **branch ⇒ statement**, không có chiều ngược lại; `if` không `else` là ví dụ kinh điển.

## 13. Công thức coverage của từng kỹ thuật

Syllabus mục 4.2.1–4.2.4, 4.3.1–4.3.2. Mọi coverage đều có dạng **số coverage item đã chạy / tổng coverage item × 100 %**; chỉ khác coverage item.

| Kỹ thuật | Coverage item | Bẫy khi đếm |
|---|---|---|
| EP | Equivalence partition (gồm cả invalid partition) | Quên invalid partition |
| Each Choice (EP nhiều tập) | Mỗi partition của mỗi tập ít nhất 1 lần | Không cần tổ hợp giữa các tập |
| 2-value BVA | Boundary value | Hàng xóm phải ở partition kề |
| 3-value BVA | Boundary value và hai hàng xóm | Bỏ trùng |
| Decision table | Cột có tổ hợp điều kiện **feasible** | Không đếm cột infeasible |
| All states | State | Yếu nhất |
| Valid transitions (0-switch) | Valid transition | Phổ biến nhất |
| All transitions | Valid transition + invalid transition trong state table | Mỗi test case chỉ thử 1 invalid transition để tránh defect masking |
| Statement | Executable statement | Không đếm dòng không thực thi (diễn giải: comment, khai báo) |
| Branch | Branch (có và không điều kiện) | Không chỉ đếm True / False của if |

Chi tiết cách tính và ví dụ: [công thức](../on-tap-nhanh/cong-thuc.md).

**Câu nhớ**: "đã chạy chia tổng" giống nhau, **mẫu số** mới là chỗ ra đề.

## 14. Các cặp khác hay nhầm

| Cặp | Phân biệt | Mục |
|---|---|---|
| Test analysis / test design | Analysis trả lời "test cái gì" (test condition); design trả lời "test thế nào" (test case, coverage item, test data requirement, môi trường) | 1.4.1 |
| Test implementation / test execution | Implementation tạo testware để chạy (test procedure, test suite, script, test data, lịch chạy, dựng môi trường); execution chạy, so expected và actual, ghi log, phân tích anomaly | 1.4.1 |
| Test monitoring / test control | Monitoring thu thập thông tin, so tiến độ với plan; control dùng thông tin đó đưa ra control directive (hành động khắc phục) | 1.4.1, 5.3 |
| Test progress report / test completion report | Progress: định kỳ, trong lúc test, hỗ trợ control; completion: một lần khi xong level / dự án, theo mẫu | 5.3.2 |
| Severity / priority | Severity: mức tác động của defect; priority: mức ưu tiên sửa | 5.5 |
| Test management role / testing role | Management: planning, monitoring, control, completion; testing: analysis, design, implementation, execution | 1.4.5 |
| Black-box / white-box technique | Black-box dựa trên hành vi đặc tả, test vẫn dùng được khi code đổi; white-box dựa trên cấu trúc, chỉ làm được sau design / code | 4.1 |
| Error guessing / exploratory / checklist-based | Error guessing đoán lỗi từ kinh nghiệm (fault attack); exploratory thiết kế, chạy, đánh giá cùng lúc; checklist-based test theo danh sách test condition | 4.4 |
| Release planning / iteration planning | Release: product backlog, story lớn tách nhỏ, test approach cho cả release; iteration: iteration backlog, risk chi tiết từng story, chia task, ước lượng task | 5.1.2 |
| Risk mitigation / risk monitoring | Mitigation: thực hiện hành động để giảm risk level; monitoring: kiểm hành động có hiệu quả, phát hiện risk mới | 5.2.4 |
| Test pyramid / testing quadrants | Pyramid: độ chi tiết và số lượng test theo tầng; quadrants: business / technology facing × support team / critique product | 5.1.6, 5.1.7 |
