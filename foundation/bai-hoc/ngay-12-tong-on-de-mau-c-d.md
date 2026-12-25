# Ngày 12: tổng ôn sổ tay lỗi sai, thi thử đề mẫu C (và D), quyết định đăng ký thi

Giáo án buổi 12: đọc lại toàn bộ sổ tay lỗi sai và các cặp thuật ngữ hay nhầm, làm đề mẫu chính thức C (còn sức thì D ở phiên sau), quyết định đăng ký thi theo tiêu chí của kế hoạch, chuẩn bị 48 giờ cuối; cuối buổi luyện 10 câu tổng hợp cả sáu chương.

- **Chứng chỉ**: CTFL v4.0.1
- **Chương**: 1–6
- **LO**: toàn bộ FL-1.1.1 → FL-6.2.1; kiểm tra cuối buổi trải đều sáu chương (K1 2 · K2 6 · K3 2)
- **Loại**: luyện tập
- **Thời gian**: ≈ 150 phút, dài hơn mức 90–120 phút của các ngày học vì có đề 60 phút; có thể chia hai phiên: bước 1–2 và bước 3–6; đề D làm ở phiên riêng ≈ 85 phút (60 phút làm, 25 phút chấm và chữa)
- **Số câu trong đề liên quan**: 40 câu đề mẫu C (và 40 câu đề D); đỗ 26/40, điều kiện đăng ký ≥ 32/40 ở 2 đề mẫu liên tiếp
- **Chuẩn bị**: [sổ tay lỗi sai](../so-tay-loi-sai.md) với các dòng "lặp" từ [ngày 11](ngay-11-on-chuong-yeu-de-mau-b.md#so-sánh-đề-a-và-đề-b); file câu hỏi và file đáp án đề mẫu C, D tải từ [trang CTFL v4.0 của ISTQB](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/) (không lưu trong repo); [trước ngày thi](../kinh-nghiem/truoc-ngay-thi.md)

## Mục tiêu buổi học

Học xong bạn làm được:

- Nói lại lý do đúng của mọi câu trong sổ tay lỗi sai mà không nhìn cột đáp án, trước hết là các dòng "lặp".
- Phân biệt nhanh các cặp thuật ngữ hay nhầm của cả sáu chương.
- Làm đề mẫu C (và D) trong thời gian thi thật, chấm theo chương, chữa theo 4 loại lỗi.
- Quyết định đăng ký thi hay ôn thêm, dựa trên điểm đề mẫu, checklist LO và thời gian làm bài.
- Lên lịch 48 giờ cuối theo checklist trước ngày thi.

## Lộ trình buổi học

| Bước | Việc làm | Thời gian | Link |
|---|---|---|---|
| 1 | Đọc toàn bộ sổ tay lỗi sai: dòng "lặp" trước, rồi loại lỗi 1, cuối cùng loại 2–4 | 25 phút | [Ôn sổ tay và thuật ngữ hay nhầm](#ôn-sổ-tay-và-thuật-ngữ-hay-nhầm) |
| 2 | Thuật ngữ hay nhầm: che cột phải trong lỗi hay sai, tự nói lại; thẻ ghi nhớ của chương yếu nhất | 20 phút | [lỗi hay sai](../kinh-nghiem/loi-hay-sai.md#mục-lục) · [thẻ ghi nhớ](../on-tap-nhanh/the-ghi-nho.md) |
| 3 | Làm đề mẫu C, bấm giờ | 60 phút | [Làm đề mẫu C và D](#làm-đề-mẫu-c-và-d) |
| 4 | Chấm theo chương, chữa câu sai và câu đoán theo 4 loại | 25 phút | [chấm theo chương](ngay-10-thi-thu-de-mau-a.md#chấm-theo-chương) · [4 loại lỗi](ngay-10-thi-thu-de-mau-a.md#chữa-lỗi-theo-4-loại) |
| 5 | Kiểm tra cuối buổi: 10 câu tổng hợp, bấm 15 phút | 15 phút | [Kiểm tra cuối buổi](#kiểm-tra-cuối-buổi) |
| 6 | Quyết định đăng ký thi, cập nhật tiến độ, lên lịch 48 giờ cuối | 5 phút | [Quyết định đăng ký thi](#quyết-định-đăng-ký-thi) · [Checklist 48 giờ](#checklist-48-giờ-trước-ngày-thi) |

## Ôn sổ tay và thuật ngữ hay nhầm

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** Cách đọc sổ tay lỗi sai
>
> 1. Lọc các dòng có chữ "lặp" (cùng LO sai ở hai đề): mỗi dòng che cột "Đáp án đúng", tự nói lý do theo syllabus, rồi mới mở.
> 2. Dòng loại 1 "[KT]": mở mục LO trong `ly-thuyet/`, đọc riêng phần "Lưu ý khi thi".
> 3. Dòng loại 2–4: chỉ đọc lại câu nhớ một dòng đã ghi; gom thành 3–5 nguyên tắc đọc đề của riêng mình.
> 4. LO nào sai từ hai lần trở lên mà vẫn chưa tự nói được lý do: đánh dấu, đọc lại vào sáng hôm thi (không học thêm gì khác).

Các cặp hay nhầm cần nói lại được (mỗi cặp một mục trong [lỗi hay sai](../kinh-nghiem/loi-hay-sai.md#mục-lục)):

| Cặp | Chương | Mục |
|---|---|---|
| Error, defect, failure, root cause | 1 | [mục 1](../kinh-nghiem/loi-hay-sai.md#1-error-defect-failure-root-cause) |
| Verification và validation | 1 | [mục 2](../kinh-nghiem/loi-hay-sai.md#2-verification-và-validation) |
| Testing, debugging, QA | 1 | [mục 3](../kinh-nghiem/loi-hay-sai.md#3-testing-debugging-và-qa) |
| Confirmation và regression testing | 2 | [mục 4](../kinh-nghiem/loi-hay-sai.md#4-confirmation-testing-và-regression-testing) |
| Test level và test type | 2 | [mục 5](../kinh-nghiem/loi-hay-sai.md#5-test-level-và-test-type) |
| Static và dynamic testing | 3 | [mục 6](../kinh-nghiem/loi-hay-sai.md#6-static-testing-và-dynamic-testing) |
| Các loại review và vai trò | 3 | [mục 7](../kinh-nghiem/loi-hay-sai.md#7-các-loại-review-và-vai-trò) |
| 2-value và 3-value BVA; statement và branch coverage | 4 | [mục 11](../kinh-nghiem/loi-hay-sai.md#11-2-value-và-3-value-bva) · [mục 12](../kinh-nghiem/loi-hay-sai.md#12-statement-coverage-và-branch-coverage) |
| Entry và exit criteria; project và product risk | 5 | [mục 8](../kinh-nghiem/loi-hay-sai.md#8-entry-criteria-và-exit-criteria) · [mục 9](../kinh-nghiem/loi-hay-sai.md#9-project-risk-và-product-risk) |
| Test policy, strategy, plan, approach | 5 | [mục 10](../kinh-nghiem/loi-hay-sai.md#10-test-policy-test-strategy-test-plan-test-approach) |

## Làm đề mẫu C và D

- Quy tắc như ngày 10: [làm đề trong 60 phút](ngay-10-thi-thu-de-mau-a.md#làm-đề-mẫu-a-trong-60-phút), không xem đề A, B trước khi làm, đánh dấu `?` cho câu không chắc.
- Đề C: một câu "Select TWO" (câu 4); câu K3 ở 20, 21, 22, 23, 29 và 31, 32, 38.
- Đề D: ba câu "Select TWO" (câu 20, 30, 35); câu K3 ở cùng vị trí như đề C.
- Đề C và D không có phần câu bổ sung.
- Đề D: làm ở phiên riêng, không làm liền sau đề C; nếu ngày thi đã gần, làm đề D trong khoảng 48 đến 24 giờ trước giờ thi theo [checklist trước ngày thi](../kinh-nghiem/truoc-ngay-thi.md#trước-48-giờ-đến-trước-24-giờ).
- Ghi dòng "Mẫu C" (và "Mẫu D") vào bảng "Thi thử" của [tiến độ](../tien-do.md).

## Quyết định đăng ký thi

Điều kiện lấy từ [kế hoạch ôn](../ke-hoach-on-thi.md) và [điều kiện nên đạt trước khi đi thi](../kinh-nghiem/truoc-ngay-thi.md#điều-kiện-nên-đạt-trước-khi-đi-thi); cả bốn mốc là quy ước của repo, không phải quy định thi (mốc đỗ chính thức là 26/40):

| Điều kiện | Mốc | Kết quả của bạn |
|---|---|---|
| Điểm đề mẫu | ≥ 32/40 ở 2 đề mẫu liên tiếp (A–B, B–C hoặc C–D) | |
| Câu K3 | Sai tối đa 2 trong 8 câu K3 ở đề gần nhất (mốc của repo; kinh nghiệm thực tế, không phải nội dung syllabus) | |
| Checklist LO | Mọi LO K3 "Tự tin" = 3, không còn LO "Tự tin" = 1 | |
| Thời gian | Xong đề trong khoảng 56 phút (khoảng 70 phút nếu được 75 phút) | |

```mermaid
flowchart TD
    S["Điểm đề C"] --> Q1{"Đề B và đề C đều từ 32/40?"}
    Q1 -->|"Có"| Q2{"Checklist LO và thời gian đạt?"}
    Q2 -->|"Có"| R["Đăng ký thi; làm đề D trong 48 giờ cuối để giữ nhịp"]
    Q2 -->|"Chưa"| F["Ôn LO còn mức 1 và luyện tốc độ 1–2 buổi, rồi đăng ký"]
    Q1 -->|"Chưa"| Q3{"Đề C từ 32/40?"}
    Q3 -->|"Có"| D["Làm đề D ở phiên sau: D từ 32/40 thì C–D là 2 đề liên tiếp"]
    Q3 -->|"Chưa"| P["Chưa đăng ký: 2–3 buổi ôn chương yếu thật, rồi làm de-07, de-08 hoặc de-09 trước đề D"]
```

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** Khi chưa đạt
>
> - Ôn theo [bảng ôn bù của ngày 10](ngay-10-thi-thu-de-mau-a.md#kế-hoạch-ôn-bù-theo-chương-yếu), chỉ cho chương dưới mốc ở từ hai đề trở lên.
> - Đo lại bằng đề tự soạn chưa làm lần nào (thứ tự gợi ý trong [đề thi thử](../de-thi-thu/README.md#thứ-tự-làm)); đề D để cuối vì là đề mẫu chính thức cuối cùng.
> - Không làm lại đề A, B, C để lấy điểm: điểm làm lần hai không phản ánh đúng năng lực.

## Checklist 48 giờ trước ngày thi

Bản đầy đủ ở [trước ngày thi](../kinh-nghiem/truoc-ngay-thi.md); bản gọn để đánh dấu:

Từ 48 giờ đến 24 giờ trước giờ thi ([chi tiết](../kinh-nghiem/truoc-ngay-thi.md#trước-48-giờ-đến-trước-24-giờ)):

- [ ] Làm đề mẫu còn lại (thường là D), bấm giờ như thi thật, chấm theo chương, chép câu sai vào sổ tay.
- [ ] Đọc lại toàn bộ sổ tay lỗi sai, tập trung dòng "lặp".
- [ ] Làm lại một bài mỗi dạng K3: EP, BVA 2-value và 3-value, decision table, state transition, three-point, prioritization có dependency.
- [ ] Kiểm lại thông tin đăng ký: ngày, giờ, hình thức thi, ngôn ngữ đề, thời gian làm bài được cấp.

24 giờ cuối ([chi tiết](../kinh-nghiem/truoc-ngay-thi.md#24-giờ-cuối)):

- [ ] Chỉ ôn nhẹ: [tóm tắt 1 trang](../on-tap-nhanh/tom-tat-1-trang.md), [công thức](../on-tap-nhanh/cong-thuc.md#bảng-tóm-tắt), [thẻ ghi nhớ](../on-tap-nhanh/the-ghi-nho.md); không học chủ đề mới, không làm đề dài.
- [ ] Chuẩn bị giấy tờ, máy móc, đường đi theo quy định của đơn vị tổ chức thi.
- [ ] Ngủ đủ.

Ngày thi ([chi tiết](../kinh-nghiem/truoc-ngay-thi.md#ngày-thi)):

- [ ] Đọc lướt công thức three-point và bảng coverage item khoảng 10 phút.
- [ ] Trong giờ làm theo [quy trình 3 lượt](../kinh-nghiem/meo-lam-bai.md#đánh-dấu-và-quay-lại); cuối giờ kiểm không còn câu trống, câu chọn hai đã đủ hai.

## Giải thích chi tiết

Bốn cặp xuyên chương: một nửa ở chương này, nửa kia ở chương khác, nên dễ trả lời theo phản xạ của một chương; lợi ích, risk của test automation và các loại test tool (chương 6) đã có ở [ngày 4](ngay-04-static-testing-va-cong-cu.md), nên chương 6 ở đây được nhìn từ phía DevOps. Câu đề mẫu chỉ diễn giải, ví dụ tự đặt.

### Thách thức của DevOps và risk của test automation khác nhau thế nào (FL-2.1.4, FL-6.2.1)

Theo syllabus CTFL v4.0.1 mục 2.1.4 và 6.2, cả hai đều là danh sách "điểm khó" quanh automation, nhưng trả lời hai câu hỏi khác nhau:
- **Thách thức của DevOps** nói về cái khó khi tổ chức chuyển sang DevOps: phải dựng delivery pipeline, đưa vào và duy trì tool CI/CD, và test automation tốn thêm nguồn lực, khó dựng và duy trì.
- **Risk của test automation** nói về điều có thể hỏng khi chọn, đưa vào và dùng một test tool cụ thể.

| | **Thách thức của DevOps** | **Risk của test automation** |
|---|---|---|
| Ý chính | DevOps là cách tổ chức đưa development (gồm testing) và operations cùng làm vì mục tiêu chung; cần thay đổi văn hóa | Chỉ mua tool không bảo đảm thành công; tool nào cũng cần effort đưa vào, bảo trì, đào tạo |
| Vấn đề nằm ở | Ba điểm: delivery pipeline phải được định nghĩa và dựng; tool CI/CD phải được đưa vào và bảo trì; test automation cần thêm nguồn lực, khó dựng và duy trì | Kỳ vọng phi thực tế; ước lượng sai thời gian, chi phí, effort; dùng tool khi test thủ công hợp hơn; dựa vào tool quá mức; phụ thuộc vendor; open-source bị bỏ rơi hoặc phải cập nhật liên tục; không tương thích nền tảng phát triển; tool không hợp quy định hay chuẩn safety |
| Cách xử lý / dùng khi nào theo syllabus | Đổi lại DevOps có lợi ích cho test: phản hồi nhanh về chất lượng code và regression; CI thúc shift left; CI/CD giúp có test environment ổn định; thấy rõ hơn đặc tính non-functional; giảm test thủ công lặp lại; giảm risk regression nhờ nhiều automated regression test | Risk cần được phân tích và giảm thiểu; lợi ích đi kèm: bớt việc lặp lại, tránh lỗi người, đánh giá khách quan hơn, dễ lấy thông tin cho báo cáo, chạy nhanh hơn, tester có thời gian cho test sâu hơn |
| Ngoại lệ / lưu ý syllabus nêu | Dù automation nhiều, vẫn cần test thủ công, nhất là từ góc nhìn người dùng | Dựa vào tool quá mức, bỏ tư duy phản biện của người, là risk |
| Nguồn gốc / ví dụ syllabus dẫn | Kim 2016 | Vendor phá sản, ngừng tool, bán tool, hỗ trợ kém |

Điểm giao (diễn giải): "test automation khó dựng và duy trì" nằm trong thách thức của DevOps; còn "ước lượng sai effort bảo trì script" là risk của automation; đề thường hỏi một trong hai danh sách, nên nhìn chủ ngữ của câu hỏi (DevOps hay tool).

**Ví dụ để phân biệt:**
- Công ty quyết định chuyển sang DevOps; ba tháng đầu đội phải tự dựng pipeline build, test, deploy và chọn, cấu hình tool CI → đó là **thách thức của DevOps**.
- Đội mua một tool record / replay, kỳ vọng tự động hóa toàn bộ regression trong một tháng → đó là **risk của test automation** (kỳ vọng phi thực tế).
- Thư viện open-source dùng cho UI test ngừng phát triển, không hỗ trợ trình duyệt mới → đó là **risk của test automation**.

**Mẹo nhận ra trong đề thi:**
- Câu hỏi về "DevOps", "delivery pipeline", "implementing DevOps", "CI/CD tools must be introduced" → **thách thức của DevOps**.
- Câu hỏi về "a test tool", "vendor", "open-source", "expectations", "relying on the tool", "compatible with the platform" → **risk của test automation**.
- **Bẫy:** đề mẫu D câu 11 hỏi thách thức khi triển khai DevOps; đáp án là dựng test automation trong delivery pipeline; "không bỏ sót đặc tính non-functional" và "quản lý test environment thay đổi liên tục" là chỗ DevOps giúp (thấy rõ non-functional hơn, môi trường ổn định hơn); "cần thêm tester thủ công" ngược với việc DevOps giảm test thủ công lặp lại.
- **Bẫy:** đề mẫu B câu 12: CI không cho phép bỏ component testing, DevOps không đòi test tự động hoàn toàn; ý đúng là release thường xuyên cần nhiều automated regression test để giảm risk regression.
- **Bẫy:** đề mẫu D câu 40: tool không tương thích nền tảng phát triển là risk của test automation, không phải thách thức riêng của DevOps.

Nguồn: Syllabus CTFL v4.0.1, mục 2.1.4, 6.2; đề mẫu B câu 12, D câu 11, D câu 40.

### Test level và test type khác nhau thế nào (FL-2.2.1, FL-2.2.2)

Theo syllabus CTFL v4.0.1 mục 2.2, hai khái niệm này trả lời hai câu hỏi khác nhau:
- **Test level** nói về nhóm hoạt động test được tổ chức và quản lý cùng nhau, ứng với một giai đoạn phát triển, từ từng component tới cả hệ thống: test ở tầng nào.
- **Test type** nói về nhóm hoạt động test gắn với một đặc tính chất lượng cụ thể: test khía cạnh nào.

| | **Test level** | **Test type** |
|---|---|---|
| Ý chính | Mỗi test level là một instance của test process | Nhóm hoạt động liên quan tới đặc tính chất lượng |
| Vấn đề nằm ở | Phân biệt các level bằng test object, test objective, test basis, defect và failure, approach và trách nhiệm | Functional (làm "cái gì"), non-functional (tốt "tới đâu"), black-box (theo đặc tả), white-box (theo cấu trúc: code, kiến trúc, work flow, data flow) |
| Cách xử lý / dùng khi nào theo syllabus | Năm level: component, component integration, system, system integration, acceptance; ở mô hình sequential, exit criteria của level trước thường là một phần entry criteria của level sau | Cả bốn type áp dụng được ở mọi level, chỉ khác trọng tâm; nhiều technique khác nhau dùng được để tạo test condition và test case cho mọi type |
| Ngoại lệ / lưu ý syllabus nêu | Các level có thể chồng lấn thời gian; ở một số mô hình iterative không nối exit / entry như trên | Confirmation testing và regression testing (2.2.3) không nằm trong bốn type; cần ở mọi level có sửa defect hay thay đổi |
| Nguồn gốc / ví dụ syllabus dẫn | Testing quadrants nhóm test level cùng test type (5.1.7); tầng của test pyramid có thể đặt tên theo level (5.1.6) | Black-box testing (type, 2.2.2) và black-box test technique (4.1) cùng dựa trên đặc tả; tương tự white-box dựa trên cấu trúc |

**Ví dụ để phân biệt:** app đặt phòng khách sạn.
- Đo thời gian phản hồi của hàm tính giá phòng → type **non-functional** (performance efficiency) ở level **component**.
- Đo thời gian phản hồi của cả luồng đặt phòng → cùng type **non-functional** ở level **system**.
- Kiểm luồng đặt phòng gửi đúng dữ liệu sang cổng thanh toán bên ngoài → level **system integration**, type **functional**.
- Chạy lại test sau khi sửa lỗi tính thuế rồi chạy bộ regression → **confirmation** và **regression testing**, không phải level hay type mới.

**Mẹo nhận ra trong đề thi:**
- Câu trả lời cho "ở tầng nào, giai đoạn nào, ai thường làm": component, integration, system, acceptance → **test level**.
- Câu trả lời cho "khía cạnh nào, đặc tính chất lượng nào": functional, performance, security, usability, maintainability, theo đặc tả, theo cấu trúc → **test type**.
- **Bẫy:** "performance testing là một test level sau system testing" sai; performance là non-functional type, làm được từ component level (đó còn là một thực hành shift left, 2.1.5).
- **Bẫy:** "component testing là test type tập trung vào cấu trúc code" sai; component testing là level, white-box mới là type.
- **Bẫy:** đề mẫu B câu 13: security testing do đội độc lập làm là một non-functional type đặt ở level system testing; type không tự quyết định level, phải nhìn test object và phạm vi.

Nguồn: Syllabus CTFL v4.0.1, mục 2.1.5, 2.2, 2.2.1, 2.2.2, 2.2.3, 4.1, 5.1.6, 5.1.7; đề mẫu B câu 13.

### Acceptance criteria và exit criteria (Definition of Done) khác nhau thế nào (FL-4.5.2, FL-5.1.3)

Theo syllabus CTFL v4.0.1 mục 4.5.2 và 5.1.3, hai khái niệm đều là "điều kiện để coi là xong", nhưng trả lời hai câu hỏi khác nhau:
- **Acceptance criteria** nói về điều kiện để một user story được stakeholder chấp nhận: sản phẩm phải làm gì.
- **Exit criteria** nói về điều phải đạt để tuyên bố một hoạt động (ví dụ một test level) đã xong; trong Agile gọi là Definition of Done.

| | **Acceptance criteria** | **Exit criteria / Definition of Done** |
|---|---|---|
| Ý chính | Điều kiện riêng của từng user story, nội dung nghiệp vụ | Điều kiện để tuyên bố một hoạt động hoàn tất; trong Agile là thước đo khách quan cho một item phát hành được |
| Vấn đề nằm ở | Hành vi cần có: phạm vi story, kịch bản positive và negative | Độ kỹ của test (coverage đạt được, số defect chưa xử lý, defect density, số test fail) và tiêu chí có / không (đã chạy hết test theo plan, đã static test, đã báo mọi defect, regression đã automate) |
| Cách xử lý / dùng khi nào theo syllabus | Thường ra đời ở bước Conversation (4.5.1); viết dạng scenario-oriented hoặc rule-oriented; là test condition và cơ sở cho acceptance testing của story, ATDD (4.5.3) | Định nghĩa cho từng test level, khác nhau theo test objective; test monitoring đo xem đã đạt chưa (5.3); test completion report đánh giá theo exit criteria (5.3.2) |
| Ngoại lệ / lưu ý syllabus nêu | Review user story giúp bảo đảm story có acceptance criteria test được (3.1) | Hết thời gian hoặc ngân sách cũng có thể là exit criteria hợp lệ nếu stakeholder đã xem và chấp nhận risk |
| Nguồn gốc / ví dụ syllabus dẫn | Given/When/Then của BDD (2.1.3); bullet point verification list | Entry criteria tương ứng cho user story gọi là Definition of Ready |

**Ví dụ để phân biệt:**
- "Khách chỉ đổi được vé trước giờ khởi hành ít nhất 2 tiếng" → đó là **acceptance criteria** của story đổi vé.
- "Mọi acceptance criteria của các story trong sprint đã có test pass, không còn defect critical mở, regression đã chạy trong pipeline" → đó là **Definition of Done** (exit criteria).
- "Story đã có acceptance criteria test được và đã được ước lượng" → đó là **Definition of Ready** (entry criteria, ví dụ tự đặt).

**Mẹo nhận ra trong đề thi:**
- Gắn với một user story, nói về hành vi sản phẩm → **acceptance criteria**.
- Nói về coverage, số defect, test đã chạy, "done", "completed", "declare an activity finished" → **exit criteria**.
- **Bẫy:** đề mẫu B câu 29: acceptance criteria định phạm vi của story; test case "đăng ký khách hàng mới" không liên quan story "xem lại các đơn hàng cũ", dù đúng với hệ thống.
- **Bẫy:** mục tiêu coverage (ví dụ "đạt 80 % statement coverage") là exit criteria, không phải acceptance criteria của một user story; giải thích đề mẫu B câu 27 cũng xếp mức coverage vào nhóm exit criteria.
- **Bẫy:** coi Definition of Done là "acceptance criteria của story" là lẫn hai cấp: DoD là thước đo chung cho item phát hành được, acceptance criteria là điều kiện riêng từng story (diễn giải).
- Cặp entry / exit criteria và các câu đề mẫu về chúng đã có ở [ngày 8](ngay-08-lap-ke-hoach-uoc-luong-uu-tien.md).

Nguồn: Syllabus CTFL v4.0.1, mục 3.1, 4.5.1, 4.5.2, 5.1.3; đề mẫu B câu 27, B câu 29.

### Test monitoring và risk monitoring khác nhau thế nào (FL-1.4.1, FL-5.2.4)

Theo syllabus CTFL v4.0.1 mục 1.4.1, 5.2.4 và 5.3, hai khái niệm cùng chữ "monitoring" nhưng trả lời hai câu hỏi khác nhau:
- **Test monitoring** nói về việc thu thập thông tin về hoạt động test, so tiến độ thực tế với plan, đo xem exit criteria đã đạt chưa.
- **Risk monitoring** nói về việc kiểm các hành động mitigation có hiệu quả không, lấy thêm thông tin để risk assessment tốt hơn, phát hiện risk mới.

| | **Test monitoring** | **Risk monitoring** |
|---|---|---|
| Ý chính | Theo dõi việc test so với plan | Theo dõi product risk sau khi đã có biện pháp |
| Vấn đề nằm ở | Tiến độ test; exit criteria như mục tiêu coverage của product risk, requirement, acceptance criteria | Hiệu quả của mitigation; risk mới xuất hiện |
| Cách xử lý / dùng khi nào theo syllabus | Đi cặp với test control (1.4.1); thu metrics hỗ trợ test control và test completion (5.3.1); thông tin được test control dùng để ra control directive (5.3) | Thuộc product risk control, cùng với risk mitigation (5.2.4); risk control và risk analysis là hai hoạt động chính của risk management (5.2) |
| Ngoại lệ / lưu ý syllabus nêu | Monitoring chỉ thu thập và so sánh; hành động khắc phục (ưu tiên lại test, đổi lịch, thêm người, đánh giá lại entry / exit criteria) là test control | Risk metric (residual risk level) nằm trong các metric test monitoring thu (5.3.1); risk mới và risk thay đổi được ghi trong test progress report (5.3.2) |
| Nguồn gốc / ví dụ syllabus dẫn | Dashboard, burn-down chart là cách truyền đạt tình trạng test (5.3.3) | ISO 31000 cho risk management nói chung (5.2) |

**Ví dụ để phân biệt:**
- Cuối ngày, test lead thấy mới chạy 60 % số test dự kiến, coverage cho risk "thanh toán" mới 40 % → đó là **test monitoring**; quyết định chuyển hai tester sang module thanh toán → đó là test control.
- Sau hai sprint test kỹ module thanh toán, team đánh giá lại: defect giảm, risk level hạ từ cao xuống trung bình, đồng thời nhận ra risk mới ở khâu đối soát cuối ngày → đó là **risk monitoring**.

**Mẹo nhận ra trong đề thi:**
- Đề nói "progress against the plan", "exit criteria", "metrics", "dashboard" → **test monitoring**.
- Đề nói "mitigation actions are effective", "emerging risks", "improve risk assessment" → **risk monitoring**.
- **Bẫy:** đề mẫu C câu 35: "risk monitoring liên tục giúp sớm phát hiện risk mới" đúng nội dung nhưng thuộc risk control, không phải ví dụ product risk analysis ảnh hưởng độ kỹ và scope; đáp án là risk level đã đánh giá giúp chọn mức kỹ của test.
- **Bẫy:** lựa chọn gán hành động khắc phục cho test monitoring là sai; hành động là test control.

Nguồn: Syllabus CTFL v4.0.1, mục 1.4.1, 5.2, 5.2.4, 5.3, 5.3.1; đề mẫu C câu 35.

## Kiểm tra cuối buổi

10 câu tổng hợp sáu chương; bấm 15 phút, làm hết rồi mới mở đáp án.

**Câu 1** · K2 · FL-1.3.1

The automated regression test suite of an insurance portal has been executed unchanged for 18 months. It now finds almost no new defects, although users still report failures in the areas it covers. Which testing principle BEST explains this, and what does it suggest?<br>
*Bộ automated regression test của một cổng bảo hiểm đã được chạy nguyên trạng trong 18 tháng. Giờ nó gần như không tìm thấy defect mới nào, dù người dùng vẫn báo failure ở các vùng mà nó bao phủ. Nguyên tắc kiểm thử nào giải thích ĐÚNG NHẤT điều này, và nó gợi ý gì?*

a) Defects cluster together, so testing should focus only on the modules that had the most defects in the past<br>
*Defect tập trung thành cụm, nên testing chỉ nên tập trung vào các module có nhiều defect nhất trong quá khứ*

b) Tests wear out, so the existing tests and test data should be modified and new tests should be written<br>
*Test bị mòn, nên các test và test data hiện có cần được sửa đổi và cần viết test mới*

c) Exhaustive testing is impossible, so all input combinations should be added to the suite<br>
*Exhaustive testing là không thể, nên cần thêm mọi tổ hợp input vào bộ test*

d) Absence-of-defects fallacy, so regression testing should be stopped<br>
*Absence-of-defects fallacy, nên cần dừng regression testing*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-1.3.1

b) is correct: when the same test suite is repeated, the tests find fewer and fewer new defects; the tests and test data need to be modified and new tests written (syllabus 1.3, principle 5 "tests wear out").<br>
*b) đúng: chạy lặp lại cùng bộ test thì test ngày càng ít tìm được defect mới; cần sửa test, test data và viết test mới (syllabus 1.3, nguyên tắc 5 "tests wear out").*

a) is wrong: defect clustering is an input for risk-based testing, not the reason a test suite stops being effective, and it does not say to test only the old modules.<br>
*a) sai: defect clustering là đầu vào cho risk-based testing, không phải lý do bộ test hết hiệu quả, và không bảo chỉ test những module cũ.*

c) is wrong: principle 2 says the opposite: not all combinations can be tested.<br>
*c) sai: nguyên tắc 2 nói ngược lại: không thể test mọi tổ hợp.*

d) is wrong: the absence-of-defects fallacy says that verification alone does not ensure system success; it does not say to stop regression testing (repeating tests is still useful in automated regression testing).<br>
*d) sai: absence-of-defects fallacy nói về việc chỉ verification không bảo đảm hệ thống thành công; không bảo dừng regression testing (lặp lại test vẫn có ích trong automated regression).*

Nguồn: CTFL v4.0.1, mục 1.3
</details>

**Câu 2** · K2 · FL-1.5.3

A developer proposes that all testing of her new module, including component testing, be done only by an external test company, because "authors can never find defects in their own work". Which response is BEST?<br>
*Một developer đề xuất rằng toàn bộ việc test module mới của cô ấy, kể cả component testing, chỉ do một công ty kiểm thử bên ngoài thực hiện, vì "tác giả không bao giờ tìm được defect trong sản phẩm của chính mình". Câu trả lời nào là TỐT NHẤT?*

a) Agree, because the highest level of independence is the best choice at every test level<br>
*Đồng ý, vì mức độc lập cao nhất là lựa chọn tốt nhất ở mọi test level*

b) Agree, because external testers are never isolated from the development team<br>
*Đồng ý, vì tester bên ngoài không bao giờ bị cô lập khỏi nhóm phát triển*

c) Disagree: independence does not replace familiarity, developers can find many defects in their own code, and several levels of independence are usually best<br>
*Không đồng ý: tính độc lập không thay thế được sự am hiểu, developer có thể tìm nhiều defect trong code của mình, và thường tốt nhất là kết hợp nhiều mức độc lập*

d) Disagree, because independent testing has no benefits compared with testing by the author<br>
*Không đồng ý, vì kiểm thử độc lập không có lợi ích gì so với việc tác giả tự test*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-1.5.3

c) is correct: independence helps find different kinds of defects but does not replace familiarity; developers can find many defects in their own code; for most projects several levels of independence should be combined, for example developers doing component testing (syllabus 1.5.3).<br>
*c) đúng: independence giúp tìm loại defect khác nhưng không thay được sự am hiểu; developer tìm được nhiều defect trong code của mình; với đa số dự án nên kết hợp nhiều mức independence, ví dụ developer làm component test (syllabus 1.5.3).*

a) is wrong: the syllabus recommends several levels of independence, not the highest level at every test level.<br>
*a) sai: syllabus khuyên nhiều mức independence, không phải mức cao nhất ở mọi test level.*

b) is wrong: being isolated from the development team is a drawback of independent testers.<br>
*b) sai: bị cô lập khỏi team phát triển là một nhược điểm của tester độc lập.*

d) is wrong: independence has real benefits: independent testers recognize different kinds of failures and defects and verify stakeholders' assumptions.<br>
*d) sai: independence có lợi ích thật: tester độc lập nhận ra loại failure và defect khác, kiểm chứng giả định của stakeholder.*

Nguồn: CTFL v4.0.1, mục 1.5.3
</details>

**Câu 3** · K2 · FL-2.1.5

A team wants to "shift left" in its next release of a tax filing app. Which of the following planned activities BEST supports this goal?<br>
*Một nhóm muốn "shift left" trong bản phát hành tới của một app khai thuế. Hoạt động dự kiến nào sau đây hỗ trợ mục tiêu này TỐT NHẤT?*

a) Moving performance testing to the period after release, based on monitoring in production<br>
*Dời performance testing sang giai đoạn sau phát hành, dựa trên việc giám sát trên production*

b) Skipping system testing, because the component tests are written before the code<br>
*Bỏ qua system testing, vì component test được viết trước code*

c) Postponing static analysis of the source code until system testing starts<br>
*Hoãn static analysis source code tới khi system testing bắt đầu*

d) Testers reviewing the user stories for ambiguities and inconsistencies before implementation starts<br>
*Tester review các user story để tìm chỗ mơ hồ và không nhất quán trước khi bắt đầu cài đặt*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-2.1.5

d) is correct: reviewing the specification from a tester's perspective before coding is a shift-left practice (syllabus 2.1.5).<br>
*d) đúng: review đặc tả từ góc nhìn tester trước khi code là thực hành shift left (syllabus 2.1.5).*

a) is wrong: moving testing to after the release goes in the opposite direction.<br>
*a) sai: dời test ra sau release là hướng ngược lại.*

b) is wrong: shift left does not mean skipping testing later in the lifecycle.<br>
*b) sai: shift left không có nghĩa bỏ qua test ở giai đoạn sau.*

c) is wrong: shift left recommends doing static analysis before dynamic testing or as part of an automated process.<br>
*c) sai: shift left khuyên làm static analysis trước dynamic testing hoặc trong quy trình tự động.*

Nguồn: CTFL v4.0.1, mục 2.1.5
</details>

**Câu 4** · K2 · FL-2.2.1

The interfaces between the order component and the inventory component of the same web shop are tested, following a bottom-up integration strategy. Which test level is this?<br>
*Các interface giữa component đơn hàng và component kho của cùng một cửa hàng web được test, theo chiến lược tích hợp bottom-up. Đây là test level nào?*

a) Component integration testing<br>
*Component integration testing*

b) System integration testing<br>
*System integration testing*

c) Component testing<br>
*Component testing*

d) Acceptance testing<br>
*Acceptance testing*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-2.2.1

a) is correct: testing the interfaces and interactions between components of the same system is component integration testing; this level depends heavily on the integration strategy (bottom-up, top-down, big-bang) (syllabus 2.2.1).<br>
*a) đúng: test interface và tương tác giữa các component trong cùng hệ thống là component integration testing; level này phụ thuộc nhiều vào chiến lược tích hợp (bottom-up, top-down, big-bang) (syllabus 2.2.1).*

b) is wrong: system integration testing tests interfaces with other systems and external services.<br>
*b) sai: system integration testing test interface với hệ thống khác và dịch vụ bên ngoài.*

c) is wrong: component testing tests individual components in isolation.<br>
*c) sai: component testing test từng component riêng lẻ.*

d) is wrong: acceptance testing confirms that the system meets the business needs.<br>
*d) sai: acceptance testing xác nhận hệ thống đáp ứng nhu cầu nghiệp vụ.*

Nguồn: CTFL v4.0.1, mục 2.2.1
</details>

**Câu 5** · K1 · FL-3.2.3

Consider the following review roles and responsibilities:<br>
*Xét các vai trò review và trách nhiệm sau:*

1. Manager<br>
   *Manager*

2. Review leader<br>
   *Review leader*

3. Moderator<br>
   *Moderator*

4. Scribe<br>
   *Scribe*

A. Collates the anomalies found by the reviewers and records the decisions made in the review meeting<br>
*A. Tổng hợp các anomaly mà reviewer tìm thấy và ghi lại các quyết định trong buổi họp review*

B. Decides what is to be reviewed and provides staff and time for the review<br>
*B. Quyết định cái gì được review và cung cấp nhân sự, thời gian cho review*

C. Takes overall responsibility for the review, including who will be involved and when and where it takes place<br>
*C. Chịu trách nhiệm tổng thể cho buổi review, gồm việc ai tham gia và review diễn ra khi nào, ở đâu*

D. Mediates between the participants and manages the time of the review meeting<br>
*D. Hòa giải giữa những người tham gia và quản lý thời gian của buổi họp review*

Which of the following BEST matches the roles with their responsibilities?<br>
*Phương án nào sau đây ghép các vai trò với trách nhiệm ĐÚNG NHẤT?*

a) 1C, 2B, 3D, 4A<br>
*1C, 2B, 3D, 4A*

b) 1B, 2C, 3D, 4A<br>
*1B, 2C, 3D, 4A*

c) 1B, 2D, 3C, 4A<br>
*1B, 2D, 3C, 4A*

d) 1B, 2C, 3A, 4D<br>
*1B, 2C, 3A, 4D*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K1 · FL-3.2.3

b) is correct (syllabus 3.2.3): the manager decides what is to be reviewed and provides resources (1B); the review leader takes overall responsibility, decides who is involved, organizes when and where (2C); the moderator (facilitator) mediates and manages the meeting time (3D); the scribe (recorder) collates anomalies and records decisions (4A).<br>
*b) đúng (syllabus 3.2.3): manager quyết định review cái gì và cấp nguồn lực (1B); review leader chịu trách nhiệm chung, chọn người tham gia, tổ chức thời gian, địa điểm (2C); moderator (facilitator) hòa giải, quản lý thời gian buổi họp (3D); scribe (recorder) gom anomaly, ghi quyết định (4A).*

a) is wrong: it swaps manager and review leader.<br>
*a) sai: đảo manager và review leader.*

c) is wrong: it swaps review leader and moderator.<br>
*c) sai: đảo review leader và moderator.*

d) is wrong: it swaps moderator and scribe.<br>
*d) sai: đảo moderator và scribe.*

Nguồn: CTFL v4.0.1, mục 3.2.3
</details>

**Câu 6** · K3 · FL-4.5.3

A team uses acceptance test-driven development (ATDD) for the following user story:<br>
*Một nhóm dùng acceptance test-driven development (ATDD) cho user story sau:*

"As a parent, I want to enrol my child in a summer coding camp online, so that I can secure a place."<br>
*"Là một phụ huynh, tôi muốn đăng ký trực tuyến cho con tham gia trại hè lập trình, để chắc chắn có chỗ."*

- AC1: Only children aged 8 to 14 can be enrolled<br>
  *AC1: Chỉ trẻ từ 8 đến 14 tuổi mới được đăng ký*

- AC2: A camp group has at most 12 children; when it is full, the enrolment is rejected with the message "Group full"<br>
  *AC2: Một nhóm trại có tối đa 12 trẻ; khi đủ người, việc đăng ký bị từ chối với thông báo "Group full"*

- AC3: After a successful enrolment, a confirmation e-mail is sent to the parent<br>
  *AC3: Sau khi đăng ký thành công, một e-mail xác nhận được gửi tới phụ huynh*

Following the typical order of creating test cases in ATDD, which test case should be created FIRST?<br>
*Theo thứ tự tạo test case điển hình trong ATDD, test case nào nên được tạo ĐẦU TIÊN?*

a) A parent tries to enrol a 7-year-old child; the enrolment is rejected<br>
*Một phụ huynh cố đăng ký cho trẻ 7 tuổi; việc đăng ký bị từ chối*

b) The enrolment page responds within two seconds when 3,000 parents use it at the same time<br>
*Trang đăng ký phản hồi trong vòng hai giây khi 3,000 phụ huynh dùng cùng lúc*

c) A parent enrols a 10-year-old child in a group with 5 children; the enrolment is confirmed, the group has 6 children and a confirmation e-mail is sent<br>
*Một phụ huynh đăng ký cho trẻ 10 tuổi vào một nhóm có 5 trẻ; việc đăng ký được xác nhận, nhóm có 6 trẻ và một e-mail xác nhận được gửi*

d) A parent enrols a child and books a private lesson with a camp coach in the same step<br>
*Một phụ huynh đăng ký cho con và đặt một buổi học riêng với huấn luyện viên của trại trong cùng một bước*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · FL-4.5.3

c) is correct: in ATDD the first test cases are typically positive (correct behavior without exceptions or errors), then negative, and finally non-functional; test c is positive and matches all three ACs: 10 is within 8–14, a group of 5 has room, and a confirmation e-mail is sent (syllabus 4.5.3).<br>
*c) đúng: trong ATDD, test case đầu tiên thường là positive (hành vi đúng, không có lỗi hay ngoại lệ), sau đó mới tới negative, cuối cùng là non-functional; test c là positive, khớp cả ba AC: 10 tuổi nằm trong 8–14, nhóm 5 trẻ còn chỗ, có e-mail xác nhận (syllabus 4.5.3).*

a) is wrong: it is a negative test for AC1, written after the positive tests.<br>
*a) sai: test negative cho AC1, viết sau các test positive.*

b) is wrong: it is non-functional, written last.<br>
*b) sai: non-functional, viết sau cùng.*

d) is wrong: booking a private lesson with a coach goes beyond the user story; test cases must not go beyond the story.<br>
*d) sai: đặt buổi học riêng với huấn luyện viên vượt ra ngoài user story; test case không được vượt quá story.*

Nguồn: CTFL v4.0.1, mục 4.5.3
</details>

**Câu 7** · K2 · FL-4.4.3

A tester prepares a checklist for checklist-based testing of the web forms of an application. Which of the following items is MOST suitable for the checklist?<br>
*Một tester chuẩn bị checklist cho checklist-based testing các web form của một ứng dụng. Mục nào sau đây PHÙ HỢP NHẤT cho checklist?*

a) "Is the software of good quality?"<br>
*"Phần mềm có chất lượng tốt không?"*

b) "Has the code reached at least 80 % statement coverage?"<br>
*"Code đã đạt ít nhất 80 % statement coverage chưa?"*

c) "Do all source files follow the naming conventions?"<br>
*"Mọi file source có tuân theo quy ước đặt tên không?"*

d) "Is an error message displayed next to each mandatory field that is left empty?"<br>
*"Có thông báo lỗi hiển thị cạnh mỗi trường bắt buộc bị để trống không?"*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-4.4.3

d) is correct: checklist items should be phrased as questions and be checkable separately and directly (syllabus 4.4.3).<br>
*d) đúng: mục checklist nên ở dạng câu hỏi, kiểm được riêng và trực tiếp (syllabus 4.4.3).*

a) is wrong: it is too general.<br>
*a) sai: quá chung chung.*

b) is wrong: a coverage level fits better as an exit criterion, and it can be measured automatically.<br>
*b) sai: mức coverage hợp với exit criteria hơn, và đo được tự động.*

c) is wrong: it can be checked automatically by a static analysis tool; the syllabus recommends not putting such items in a checklist.<br>
*c) sai: kiểm được tự động bằng static analysis tool; syllabus khuyên không đưa vào checklist.*

Nguồn: CTFL v4.0.1, mục 4.4.3
</details>

**Câu 8** · K3 · FL-5.1.4

A test manager uses Wideband Delphi to estimate the test effort for a new reporting module. The team has agreed that an estimate is out of range if it differs by more than 20 % from the median of all estimates. In the first round, four experts estimate in isolation: 18, 20, 22 and 40 person-days.<br>
*Một test manager dùng Wideband Delphi để ước lượng test effort cho một module báo cáo mới. Nhóm đã thống nhất rằng một ước lượng là lệch ngưỡng nếu nó chênh hơn 20 % so với trung vị của mọi ước lượng. Ở vòng đầu, bốn chuyên gia ước lượng độc lập: 18, 20, 22 và 40 person-day.*

What should happen NEXT?<br>
*Điều gì nên xảy ra TIẾP THEO?*

a) The average of the four estimates, 25 person-days, is taken as the final estimate<br>
*Trung bình của bốn ước lượng, 25 person-day, được lấy làm ước lượng cuối cùng*

b) The experts discuss their estimates, and then each expert makes a new estimate in isolation<br>
*Các chuyên gia thảo luận về ước lượng của mình, rồi mỗi chuyên gia ước lượng lại một cách độc lập*

c) The estimate of 40 person-days is discarded, and the average of the other three, 20 person-days, is used<br>
*Ước lượng 40 person-day bị loại, và trung bình của ba ước lượng còn lại, 20 person-day, được dùng*

d) The value 20 person-days is used as the most likely estimate in a three-point estimation<br>
*Giá trị 20 person-day được dùng làm ước lượng khả năng cao nhất trong three-point estimation*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K3 · FL-5.1.4

b) is correct: the median of 18, 20, 22, 40 is 21; the ± 20 % range is 16.8 to 25.2, so 40 is out of range. In Wideband Delphi, when estimates deviate beyond the agreed range, the experts discuss them and then each estimates again in isolation; this repeats until consensus (syllabus 5.1.4).<br>
*b) đúng: trung vị của 18, 20, 22, 40 là 21; ngưỡng ± 20 % là 16,8 đến 25,2, nên 40 nằm ngoài ngưỡng. Theo Wideband Delphi, khi có ước lượng lệch ngoài ngưỡng đã thống nhất, các chuyên gia thảo luận rồi mỗi người ước lượng lại một mình; lặp tới khi đồng thuận (syllabus 5.1.4).*

a) is wrong: 25 = 100 / 4 is the plain average; Wideband Delphi does not take the average before consensus is reached.<br>
*a) sai: 25 = 100 / 4 là trung bình cộng; Wideband Delphi không lấy trung bình khi chưa đồng thuận.*

c) is wrong: 20 = 60 / 3; dropping the deviating estimate without discussion loses the information that expert has, which is exactly what the technique wants to use.<br>
*c) sai: 20 = 60 / 3; bỏ ước lượng lệch mà không thảo luận làm mất thông tin chuyên gia đó có, đúng thứ kỹ thuật muốn khai thác.*

d) is wrong: three-point estimation is a different technique and needs three estimates: optimistic, most likely, pessimistic.<br>
*d) sai: three-point là kỹ thuật khác, cần ba ước lượng lạc quan, khả năng nhất, bi quan.*

Also remember (5.1.4): Planning Poker is a variant of Wideband Delphi, commonly used in Agile, with estimates made using numbered cards.<br>
*Ghi nhớ thêm (5.1.4): Planning Poker là biến thể của Wideband Delphi, hay dùng trong Agile, ước lượng bằng thẻ số.*

Nguồn: CTFL v4.0.1, mục 5.1.4
</details>

**Câu 9** · K2 · FL-5.2.4

A product risk states that the colour scheme of a new app may not appeal to some users of one small market segment. The risk level is rated very low, and the product owner decides to take no action. Which response to the risk is this?<br>
*Một product risk nêu rằng bảng màu của một app mới có thể không hấp dẫn với một số người dùng thuộc một phân khúc thị trường nhỏ. Risk level được đánh giá là rất thấp, và product owner quyết định không làm gì. Đây là phản ứng nào với rủi ro?*

a) Risk acceptance<br>
*Risk acceptance*

b) Risk mitigation by testing<br>
*Risk mitigation by testing*

c) Risk transfer<br>
*Risk transfer*

d) Contingency plan<br>
*Contingency plan*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-5.2.4

a) is correct: taking no action on an analysed risk is risk acceptance (syllabus 5.2.4).<br>
*a) đúng: không làm gì với risk đã phân tích là risk acceptance (syllabus 5.2.4).*

b) is wrong: no test activity is mentioned.<br>
*b) sai: không có hoạt động test nào được nêu.*

c) is wrong: transfer moves the consequences to another party.<br>
*c) sai: transfer chuyển hậu quả sang bên khác.*

d) is wrong: no fallback has been prepared.<br>
*d) sai: không có phương án dự phòng nào được chuẩn bị.*

Nguồn: CTFL v4.0.1, mục 5.2.4
</details>

**Câu 10** · K1 · FL-6.2.1

A company has bought a test execution tool and plans to automate its regression tests. The test manager lists possible consequences. Which of them is a RISK of test automation rather than a benefit?<br>
*Một công ty đã mua một công cụ thực thi test và dự định tự động hóa các regression test. Test manager liệt kê các hệ quả có thể xảy ra. Hệ quả nào là một RỦI RO của test automation chứ không phải lợi ích?*

a) Testers stop analysing results themselves and accept whatever the tool reports as correct<br>
*Tester ngừng tự phân tích kết quả và chấp nhận mọi thứ công cụ báo là đúng*

b) Coverage is measured by the tool, giving an objective figure<br>
*Coverage được công cụ đo, cho một con số khách quan*

c) The regression suite runs overnight instead of over three days, so defects are reported sooner<br>
*Bộ regression chạy qua đêm thay vì trong ba ngày, nên defect được báo sớm hơn*

d) Test data is entered the same way in every run, so typing mistakes no longer occur<br>
*Test data được nhập theo cùng một cách ở mọi lần chạy, nên không còn lỗi gõ nhầm*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K1 · FL-6.2.1

a) is correct: over-reliance on the tool, ignoring human critical thinking, is a risk of test automation (syllabus 6.2).<br>
*a) đúng: dựa vào tool quá mức, bỏ qua tư duy phản biện của con người là một risk của test automation (syllabus 6.2).*

b) is wrong: more objective assessment (for example coverage) is a benefit.<br>
*b) sai: đánh giá khách quan hơn (ví dụ coverage) là lợi ích.*

c) is wrong: shorter execution times and earlier defect detection are benefits.<br>
*c) sai: rút ngắn thời gian chạy, phát hiện defect sớm hơn là lợi ích.*

d) is wrong: consistency and avoiding simple human errors are benefits.<br>
*d) sai: nhất quán, tránh lỗi đơn giản của con người là lợi ích.*

Nguồn: CTFL v4.0.1, mục 6.2
</details>

<details><summary>Bảng đáp án / Answer key</summary>

| Câu | Đáp án | LO |
|---|---|---|
| 1 | b | FL-1.3.1 (K2) |
| 2 | c | FL-1.5.3 (K2) |
| 3 | d | FL-2.1.5 (K2) |
| 4 | a | FL-2.2.1 (K2) |
| 5 | b | FL-3.2.3 (K1) |
| 6 | c | FL-4.5.3 (K3) |
| 7 | d | FL-4.4.3 (K2) |
| 8 | b | FL-5.1.4 (K3) |
| 9 | a | FL-5.2.4 (K2) |
| 10 | a | FL-6.2.1 (K1) |

</details>

## Tự đánh giá

| Kết quả | Việc tiếp theo |
|---|---|
| Đủ điều kiện ở [bảng quyết định](#quyết-định-đăng-ký-thi) và 10 câu ≥ 8/10 | Đăng ký thi, theo [checklist 48 giờ](#checklist-48-giờ-trước-ngày-thi) |
| Đề C ≥ 32/40 nhưng chưa có 2 đề liên tiếp | Làm đề D ở phiên sau; D ≥ 32/40 thì đăng ký |
| Đề C 26–31/40 hoặc 10 câu 6–7/10 | Ôn chương dưới mốc ở từ hai đề trở lên, đo lại bằng đề tự soạn chưa làm, rồi đề D |
| Đề C < 26/40 hoặc 10 câu < 6/10 | Chưa đăng ký; quay lại bài học của chương yếu ([mục lục bài học](README.md)) |

- Cập nhật cột "Tự tin" và dòng tổng kết trong [checklist 64 LO](../lo-trinh/checklist-64-lo.md).
- Ghi dòng "Mẫu C" (và "Mẫu D") trong bảng "Thi thử", dòng ngày 12 trong bảng "Từng buổi", trường "Trạng thái" ở đầu file [tiến độ](../tien-do.md) (ví dụ "đã đăng ký thi ngày …" hoặc "ôn thêm").
- Ghi câu sai và câu đoán vào [sổ tay lỗi sai](../so-tay-loi-sai.md), nguồn "Mẫu C câu N", "Mẫu D câu N" hoặc "Bài học ngày 12 câu N".

## Bẫy của chủ đề này

- **Extrapolation đọc từ biểu đồ**: đề cho cả số ước lượng và số thực tế; mô hình chỉ dùng số thực tế (đề mẫu C câu 31).
- **Phụ thuộc vẽ bằng mũi tên**: chép lại thành chuỗi trên nháp, xếp hết rồi mới đọc vị trí đề hỏi (đề mẫu C câu 32).
- **Three-point cho một test case rồi hỏi tổng**: nhân số lượng sau khi tính E (đề mẫu D câu 31); additional coverage chỉ đếm requirement chưa phủ (đề mẫu D câu 32).
- **Ba câu chọn hai ở đề D**: câu 20 (EP), 30 (exit criteria), 35 (product risk); đánh Đ/S cả năm lựa chọn.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** **Học chủ đề mới trong 24 giờ cuối**: dễ lẫn với kiến thức đã chắc; chỉ ôn tóm tắt, công thức, sổ tay (xem [trước ngày thi](../kinh-nghiem/truoc-ngay-thi.md#24-giờ-cuối)).

- **Không kiểm thời gian làm bài được cấp**: thi bằng ngôn ngữ không phải tiếng mẹ đẻ có thể được thêm 25 %; cách đăng ký chế độ này theo quy định của đơn vị tổ chức thi.
