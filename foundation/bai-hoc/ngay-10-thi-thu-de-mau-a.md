# Ngày 10: thi thử đề mẫu A, chấm theo chương và chữa lỗi

Giáo án buổi 10: làm đề mẫu chính thức A trong thời gian thi thật, chấm theo chương, chữa từng câu sai theo 4 loại lỗi, lập kế hoạch ôn bù cho ngày 11; cuối buổi luyện 10 câu về các cặp khái niệm hay nhầm của Ch1–Ch4.

- **Chứng chỉ**: CTFL v4.0.1
- **Chương**: 1–6
- **LO**: toàn bộ FL-1.1.1 → FL-6.2.1; kiểm tra cuối buổi xoay quanh các cặp hay nhầm (FL-1.1.2, FL-1.2.2, FL-1.2.3, FL-2.2.2, FL-2.2.3, FL-3.1.3, FL-3.2.4, FL-4.2.2, FL-4.2.4, FL-4.3.2)
- **Loại**: luyện tập
- **Thời gian**: ≈ 140 phút (5 phút chuẩn bị, 60 phút làm đề, 55 phút chấm, chữa, lập kế hoạch, 15 phút kiểm tra cuối buổi, 5 phút ghi kết quả); dài hơn mức 90–120 phút của các ngày học vì có đề 60 phút, có thể chia hai phiên: bước 1–3 và bước 4–7
- **Số câu trong đề liên quan**: 40 câu đề mẫu A; đỗ khi đạt 26/40, mục tiêu của kế hoạch ≥ 32/40
- **Chuẩn bị**: file câu hỏi và file đáp án đề mẫu A tải từ [trang CTFL v4.0 của ISTQB](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/) (không lưu trong repo); giấy nháp, đồng hồ bấm giờ; [cách làm một đề](../de-thi-thu/README.md#cách-làm-một-đề)

## Mục tiêu buổi học

Học xong bạn làm được:

- Làm hết 40 câu của một đề mẫu chính thức trong thời gian thi thật, không để trống câu nào.
- Chấm theo chương và K-level, chỉ ra chương nào dưới mốc 70 %.
- Xếp mỗi câu sai (và câu đúng nhờ đoán) vào một trong 4 loại lỗi, ghi vào sổ tay kèm LO.
- Lập kế hoạch ôn bù cho ngày 11 theo chương yếu và loại lỗi.
- Phân biệt các cặp hay nhầm: error / defect / failure / root cause, testing / debugging / QA, confirmation / regression, test level / test type, static / dynamic, các loại review, statement / branch coverage, 3-value BVA, valid transitions coverage.

## Lộ trình buổi học

| Bước | Việc làm | Thời gian | Link |
|---|---|---|---|
| 1 | Chuẩn bị: đọc lướt sổ tay lỗi sai và hộp công thức, không học thêm gì mới | 5 phút | [sổ tay lỗi sai](../so-tay-loi-sai.md) · [công thức](../on-tap-nhanh/cong-thuc.md#bảng-tóm-tắt) |
| 2 | Làm đề mẫu A, bấm giờ | 60 phút | [Làm đề mẫu A trong 60 phút](#làm-đề-mẫu-a-trong-60-phút) |
| 3 | Chấm theo chương, điền bảng | 10 phút | [Chấm theo chương](#chấm-theo-chương) |
| 4 | Chữa từng câu sai và câu đoán theo 4 loại lỗi | 35 phút | [Chữa lỗi theo 4 loại](#chữa-lỗi-theo-4-loại) |
| 5 | Lập kế hoạch ôn bù cho ngày 11 | 10 phút | [Kế hoạch ôn bù theo chương yếu](#kế-hoạch-ôn-bù-theo-chương-yếu) |
| 6 | Kiểm tra cuối buổi: 10 câu, bấm 15 phút, chấm và chữa | 15 phút | [Kiểm tra cuối buổi](#kiểm-tra-cuối-buổi) |
| 7 | Ghi điểm đề A và điểm 10 câu vào tiến độ, cập nhật checklist LO | 5 phút | [Tự đánh giá](#tự-đánh-giá) |

## Làm đề mẫu A trong 60 phút

Trước khi bấm giờ:

- Tải bản mới nhất trên trang ISTQB; chỉ mở file câu hỏi, file đáp án để ở chỗ khác.
- Đề A có phụ lục "Additional Questions" không thuộc 40 câu chính: không làm trong giờ; để dành luyện thêm ở ngày 11–12 và ghi nguồn là "Đề mẫu A câu bổ sung Ax".
- Bấm đúng thời gian sẽ có khi thi thật: 60 phút, hoặc 75 phút nếu thi bằng ngôn ngữ không phải tiếng mẹ đẻ (thông tin chính thức ở [thông tin kỳ thi](../00-thong-tin-ky-thi.md)).
- Không mở ghi chú, syllabus, công cụ AI; câu "Select TWO" phải chọn đủ hai.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** Trong giờ làm
>
> - Làm theo [quy trình 3 lượt](../kinh-nghiem/meo-lam-bai.md#đánh-dấu-và-quay-lại): lượt 1 trả lời hết, câu phân vân chọn tạm và đánh dấu; lượt 2 quay lại câu K3; lượt 3 đọc lại câu NOT và câu chọn hai.
> - So mốc thời gian theo [bảng chia thời gian](../kinh-nghiem/meo-lam-bai.md#bảng-chia-thời-gian-60--75-phút): xong câu 10 khoảng phút 14, câu 20 khoảng phút 28, câu 30 khoảng phút 42, câu 40 khoảng phút 56 (đề 60 phút).
> - Ghi đáp án ra nháp dạng `1-a, 2-c…`; câu chọn mà không chắc thì thêm dấu `?` cạnh số câu. Câu có `?` mà đúng vẫn phải chữa như câu sai.

## Chấm theo chương

Cả bốn đề mẫu A–D xếp câu theo thứ tự chương giống nhau (đối chiếu cột LO trong bảng đáp án của từng đề); vị trí câu K3 ở chương 5 khác nhau một chút giữa đề A và các đề còn lại.

| Chương | Câu | Số câu | Câu K3 | Mốc 70 % | Số câu đúng |
|---|---|---|---|---|---|
| 1. Fundamentals of Testing | 1–8 | 8 | không có | 6 | |
| 2. Testing Throughout the SDLC | 9–14 | 6 | không có | 5 | |
| 3. Static Testing | 15–18 | 4 | không có | 3 | |
| 4. Test Analysis and Design | 19–29 | 11 | 20, 21, 22, 23, 29 | 8 | |
| 5. Managing the Test Activities | 30–38 | 9 | đề A: 32, 33, 38 · đề B, C, D: 31, 32, 38 | 7 | |
| 6. Test Tools | 39–40 | 2 | không có | 2 | |
| **Tổng** | 1–40 | 40 | 8 câu | đỗ khi ≥ 26 | |

Đọc kết quả (mốc 70 % theo chương, 32/40 và số câu K3 sai là quy ước của repo, không phải quy định thi; mốc đỗ chính thức là 26/40):

- **≥ 32/40**: đạt mốc của kế hoạch; ngày 11 vẫn chữa hết câu sai rồi làm đề B để có "2 đề liên tiếp".
- **26–31/40**: đỗ nhưng biên an toàn mỏng; ngày 11 dành phần lớn thời gian cho chương dưới mốc 70 %.
- **< 26/40**: chưa đỗ; ngày 11 ôn bù trước, đề B có thể dời sang ngày 12.
- **Câu K3**: sai từ 3 trong 8 câu K3 trở lên thì ngày 11 phải luyện lại bài tính dù chương đó vẫn trên mốc.
- Ghi một dòng "Mẫu A" vào bảng "Thi thử" của [tiến độ](../tien-do.md): ngày, tổng điểm, điểm từng chương, thời gian làm thực tế.

## Chữa lỗi theo 4 loại

Mỗi câu sai hoặc câu có dấu `?` đi qua sơ đồ sau (diễn giải, cách phân loại của repo):

```mermaid
flowchart TD
    S["Đọc giải thích chính thức trong file đáp án"] --> Q1{"Mình có biết kiến thức của LO này không?"}
    Q1 -->|"Không"| L1["Loại 1: không biết kiến thức"]
    Q1 -->|"Có"| Q2{"Mình có hiểu đúng câu hỏi: NOT, TWO, vai trò, 2-value hay 3-value, cho 1 hay cho tất cả?"}
    Q2 -->|"Không"| L2["Loại 2: đọc sai đề"]
    Q2 -->|"Có"| Q3{"Câu tính: phương pháp đúng nhưng ra số sai?"}
    Q3 -->|"Có"| L3["Loại 3: tính sai"]
    Q3 -->|"Không"| L4["Loại 4: bị lựa chọn nhiễu hoặc từ khóa kéo đi"]
```

| Loại lỗi | Dấu hiệu | Cách sửa | Ghi vào sổ tay |
|---|---|---|---|
| 1. Không biết kiến thức | Không loại được lựa chọn nào bằng lý do của syllabus; đọc giải thích thấy ý mới | Đọc lại mục LO trong `ly-thuyet/`, làm 2–3 câu luyện cùng LO; hạ "Tự tin" của LO về 1 | Cột "Vì sao sai" bắt đầu bằng "[KT]" và ý đúng một dòng |
| 2. Đọc sai đề | Biết kiến thức nhưng bỏ sót NOT, MOST, "Select TWO", nhầm vai trò (tester / test management), nhầm phạm vi câu hỏi | Đọc [quy trình đọc một câu](../kinh-nghiem/meo-lam-bai.md#quy-trình-đọc-một-câu-5-bước); lần sau gạch chân từ khóa trước khi đọc lựa chọn | "[ĐĐ]" + từ khóa đã bỏ sót |
| 3. Tính sai | Đúng phương pháp, sai số: quên bỏ trùng giá trị BVA, quên nhân số đơn vị, cộng sai | Viết công thức trước khi thay số, kiểm lại bằng cách thứ hai ([công thức](../on-tap-nhanh/cong-thuc.md#bảng-tóm-tắt)) | "[TS]" + bước tính sai |
| 4. Bẫy từ khóa | Chọn lựa chọn đúng một phần, tuyệt đối hóa ("always", "guarantee"), đúng theo thực tế công ty nhưng không theo syllabus | Đọc [các kiểu nhiễu hay gặp](../kinh-nghiem/meo-lam-bai.md#các-kiểu-nhiễu-hay-gặp) và mục tương ứng trong [lỗi hay sai](../kinh-nghiem/loi-hay-sai.md#mục-lục) | "[BẪY]" + câu nhớ một dòng |

Quy trình chữa từng câu:

1. Tra LO và K-level của câu trong bảng đáp án.
2. Đọc giải thích chính thức của cả đáp án đúng lẫn từng lựa chọn sai, không chỉ nhìn chữ cái.
3. Phân loại theo sơ đồ trên.
4. Ghi một dòng vào [sổ tay lỗi sai](../so-tay-loi-sai.md): ngày, "Mẫu A câu N", LO, tóm tắt câu bằng lời của mình (không chép đề), mình chọn, đáp án đúng, loại lỗi + lý do.
5. Đếm theo loại: loại 1 chiếm đa số thì ngày 11 học lại lý thuyết; loại 2 và 4 chiếm đa số thì ngày 11 luyện cách đọc đề; loại 3 thì luyện lại bài tính.

## Kế hoạch ôn bù theo chương yếu

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** Quy tắc chọn việc cho ngày 11
>
> - Chương dưới mốc 70 % được ôn trước; nhiều chương cùng dưới mốc thì ưu tiên chương mất nhiều điểm hơn, hòa nhau thì ưu tiên Ch4, Ch5 (nhiều câu, có K3).
> - Mỗi chương yếu: 20–30 phút đọc lại lý thuyết theo LO đã sai, 10 phút ôn nhanh, 15–20 phút làm câu cùng chương ở đề tự soạn.
> - Đề tự soạn nào đã dùng một phần để luyện chương thì không còn dùng để đo điểm toàn đề.

| Chương | Đọc lại | Ôn nhanh | Luyện thêm |
|---|---|---|---|
| 1 | [lý thuyết Ch1](../ly-thuyet/ch01-nen-tang-kiem-thu.md) · [lỗi hay sai mục 1–3](../kinh-nghiem/loi-hay-sai.md#1-error-defect-failure-root-cause) | [tóm tắt Ch1](../on-tap-nhanh/tom-tat-1-trang.md#chương-1-fundamentals-of-testing-8-câu-k1-2--k2-6) · [thẻ Ch1](../on-tap-nhanh/the-ghi-nho.md#chương-1-fundamentals-of-testing-30-keyword) | câu 1–8 của [de-03](../de-thi-thu/de-03.md), [de-05](../de-thi-thu/de-05.md); kiểm tra cuối buổi ngày 1–2 |
| 2 | [lý thuyết Ch2](../ly-thuyet/ch02-kiem-thu-trong-sdlc.md) · [lỗi hay sai mục 4–5](../kinh-nghiem/loi-hay-sai.md#4-confirmation-testing-và-regression-testing) | [tóm tắt Ch2](../on-tap-nhanh/tom-tat-1-trang.md#chương-2-testing-throughout-the-sdlc-6-câu-k1-2--k2-4) · [thẻ Ch2](../on-tap-nhanh/the-ghi-nho.md#chương-2-testing-throughout-the-sdlc-16-keyword-mới) | câu 9–14 của de-03, de-05; kiểm tra cuối buổi ngày 3 |
| 3 | [lý thuyết Ch3](../ly-thuyet/ch03-static-testing.md) · [lỗi hay sai mục 6–7](../kinh-nghiem/loi-hay-sai.md#6-static-testing-và-dynamic-testing) | [tóm tắt Ch3](../on-tap-nhanh/tom-tat-1-trang.md#chương-3-static-testing-4-câu-k1-2--k2-2) · [thẻ Ch3](../on-tap-nhanh/the-ghi-nho.md#chương-3-static-testing-10-keyword) | câu 15–18 của de-03, de-05; kiểm tra cuối buổi ngày 4 |
| 4 | [lý thuyết Ch4](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md) · [bảng tổng hợp coverage](../ly-thuyet/ch04-phan-tich-va-thiet-ke-test.md#bảng-tổng-hợp-coverage) · [lỗi hay sai mục 11–13](../kinh-nghiem/loi-hay-sai.md#11-2-value-và-3-value-bva) | [tóm tắt Ch4](../on-tap-nhanh/tom-tat-1-trang.md#chương-4-test-analysis-and-design-11-câu-k2-6--k3-5) · [công thức mục 1–5](../on-tap-nhanh/cong-thuc.md#1-equivalence-partitioning-ep) | câu 19–29 của de-03, de-05; khó hơn: [de-04](../de-thi-thu/de-04.md), [de-06](../de-thi-thu/de-06.md); kiểm tra cuối buổi ngày 5–7 |
| 5 | [lý thuyết Ch5](../ly-thuyet/ch05-quan-ly-hoat-dong-test.md) · [lỗi hay sai mục 8–10](../kinh-nghiem/loi-hay-sai.md#8-entry-criteria-và-exit-criteria) | [tóm tắt Ch5](../on-tap-nhanh/tom-tat-1-trang.md#chương-5-managing-the-test-activities-9-câu-k1-1--k2-5--k3-3) · [công thức mục 6–8](../on-tap-nhanh/cong-thuc.md#6-ước-lượng-test-effort) | câu 30–38 của de-03, de-05; [ngày 8](ngay-08-lap-ke-hoach-uoc-luong-uu-tien.md), [ngày 9](ngay-09-rui-ro-bao-cao-defect-report.md) |
| 6 | [lý thuyết Ch6](../ly-thuyet/ch06-cong-cu-test.md) | [tóm tắt Ch6](../on-tap-nhanh/tom-tat-1-trang.md#chương-6-test-tools-2-câu-k1-1--k2-1) · [thẻ Ch6](../on-tap-nhanh/the-ghi-nho.md#chương-6-test-tools-1-keyword) | câu 39–40 của de-03, de-05; kiểm tra cuối buổi ngày 4 |

Bài học các ngày khác: xem [mục lục bài học](README.md).

## Giải thích chi tiết

Năm cặp hay nhầm của chương 1–3, khác các cặp đã có trong [lỗi hay sai](../kinh-nghiem/loi-hay-sai.md#mục-lục) và phần giải thích chi tiết của ngày 1–4; mỗi cặp gắn với câu của đề mẫu A–D (chỉ diễn giải), ví dụ tự đặt.

### Whole team approach và independence of testing khác nhau thế nào (FL-1.5.2, FL-1.5.3)

Theo syllabus CTFL v4.0.1 mục 1.5.2 và 1.5.3, hai ý này nghe như ngược nhau (một bên gắn kết, một bên tách ra) nhưng trả lời hai câu hỏi khác nhau:
- **Whole team approach** nói về cách tổ chức đội: ai đủ kiến thức, kỹ năng thì làm được mọi task, và mọi người cùng chịu trách nhiệm chất lượng.
- **Independence of testing** nói về mức tách biệt giữa người test và tác giả của work product, để thấy được loại defect mà tác giả dễ bỏ qua.

| | **Whole team approach** | **Independence of testing** |
|---|---|---|
| Ý chính | Cả đội cùng chịu trách nhiệm chất lượng, làm chung một không gian (thật hoặc ảo) để dễ giao tiếp | Người test khác tác giả về nền tảng, góc nhìn kỹ thuật, bias nên dễ nhận ra loại failure và defect khác |
| Vấn đề nằm ở | Giao tiếp, hợp tác, tận dụng các kỹ năng khác nhau trong đội | Cognitive bias của tác giả với chính sản phẩm mình làm |
| Cách xử lý / dùng khi nào theo syllabus | Tester giúp business representative tạo acceptance test phù hợp; cùng developer thống nhất test strategy và cách tiếp cận automation; truyền kiến thức test cho cả đội | Bốn mức: tác giả tự test, đồng nghiệp cùng đội, tester ngoài đội trong tổ chức, tester ngoài tổ chức; đa số dự án nên kết hợp nhiều mức (dev làm component và component integration testing, đội test làm system và system integration testing, business representative làm acceptance testing) |
| Ngoại lệ / lưu ý syllabus nêu | Không phải lúc nào cũng phù hợp; ví dụ hệ thống safety-critical có thể cần mức độc lập cao | Độc lập không thay được sự am hiểu: developer tìm được nhiều defect trong code của chính mình; bất lợi gồm tester bị cô lập, quan hệ đối đầu, developer giảm ý thức trách nhiệm chất lượng, tester bị coi là nút thắt hay bị đổ lỗi khi trễ |
| Nguồn gốc / ví dụ syllabus dẫn | Thực hành từ Extreme Programming; lợi ích: team dynamics tốt hơn, giao tiếp và hợp tác tốt hơn, tạo synergy | Salman 1995 về khác biệt cognitive bias giữa tác giả và tester |

**Ví dụ để phân biệt:**
- Trong sprint, tester ngồi cùng PO viết acceptance test cho story "hoàn tiền", rồi cùng dev chọn test nào automate ở tầng API → đó là **whole team approach**.
- Phần mềm điều khiển máy truyền dịch: ngoài đội phát triển, một đơn vị test bên ngoài tổ chức kiểm tra trước khi xin chứng nhận → đó là **independence of testing** mức rất cao, đúng kiểu ngữ cảnh syllabus nói whole team approach có thể không đủ.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** Hai ý không loại trừ nhau: trong đội Agile làm whole team, tester test code của dev cùng đội vẫn là mức độc lập "đồng nghiệp cùng đội".

**Mẹo nhận ra trong đề thi:**
- Đề nói "everyone is responsible for quality", "shared workspace", "synergy", "team dynamics", "collaborate with business representatives" → **whole team approach**.
- Đề nói "different biases", "challenge assumptions", "isolated", "bottleneck", "levels of independence" → **independence of testing**.
- **Bẫy:** đề mẫu A câu 8: trong whole team, tester giúp business representative tạo acceptance test phù hợp; chọn cách tiếp cận automation là việc tester làm cùng developer, không phải việc của business.
- **Bẫy:** đề mẫu B câu 8, C câu 7, D câu 7 hỏi lợi ích; đáp án là synergy, team dynamics tốt hơn, giao tiếp tốt hơn; "ai cũng nhận mọi vai trò bất cứ lúc nào" sai vì cần đủ kiến thức và kỹ năng; "giảm trách nhiệm cá nhân về chất lượng" và "đội không có tester" đều sai.

Nguồn: Syllabus CTFL v4.0.1, mục 1.5.2, 1.5.3; đề mẫu A câu 8, B câu 8, C câu 7, D câu 7.

### Retrospective và review khác nhau thế nào (FL-2.1.6, FL-3.2.2)

Theo syllabus CTFL v4.0.1 mục 2.1.6 và 3.2, cả hai đều là "ngồi lại cùng xem xét", nhưng trả lời hai câu hỏi khác nhau:
- **Retrospective** nói về quy trình làm việc: điều gì đã tốt cần giữ, điều gì cần cải thiện, làm sao áp dụng về sau.
- **Review** nói về một work product cụ thể: tài liệu, code, test case có anomaly nào.

| | **Retrospective** | **Review** |
|---|---|---|
| Ý chính | Cơ chế cải tiến quy trình liên tục | Một hình thức static testing, đánh giá chất lượng work product |
| Vấn đề nằm ở | Cách team làm việc, hợp tác, quy trình dev và test | Anomaly trong work product (requirement, user story, code, test plan…) |
| Cách xử lý / dùng khi nào theo syllabus | Cuối dự án, cuối iteration, ở mốc release hoặc khi cần; mọi vai trò tham gia (dev, architect, PO, BA, tester); kết quả được ghi lại, thường nằm trong test completion report; cải tiến phải được theo dõi thực hiện | Theo quy trình chung ISO/IEC 20246: planning, review initiation, individual review, communication and analysis, fixing and reporting; mức formal tùy loại review (3.2.4) |
| Ngoại lệ / lưu ý syllabus nêu | Thời điểm và cách tổ chức tùy mô hình SDLC đang theo | Work product lớn có thể review qua nhiều lần chạy quy trình; review càng formal càng cần nhiều task |
| Nguồn gốc / ví dụ syllabus dẫn | Lợi ích cho test: effectiveness và efficiency tăng, testware tốt hơn, gắn kết và học hỏi, test basis tốt hơn, dev và test hợp tác tốt hơn | Vai trò manager, author, moderator, scribe, reviewer, review leader (3.2.3); bốn loại informal review, walkthrough, technical review, inspection (3.2.4) |

**Ví dụ để phân biệt:**
- Cuối sprint 6, cả team bàn: bug lọt vì story không có acceptance criteria rõ, từ sprint sau tester dự buổi refinement → đó là **retrospective**.
- Ba người đọc trước đặc tả API, ghi 14 anomaly, buổi họp quyết định xử lý từng anomaly → đó là **review**.

**Mẹo nhận ra trong đề thi:**
- Đề nói "what was successful", "what could be improved", "process improvement", "end of iteration / release" → **retrospective**.
- Đề nói "work product", "anomalies", "reviewers", "individual review" → **review**.
- **Bẫy:** đề mẫu A câu 12: retrospective xét quy trình, không phải chỗ thu phản hồi của end user về sản phẩm; lý do đúng là điểm yếu quy trình tìm ra trở thành danh sách việc cho cải tiến liên tục.
- **Bẫy:** đề mẫu C câu 12 (LEAST): end user hiểu thêm về quy trình dev và test không phải kết quả điển hình của retrospective.
- **Bẫy:** đề mẫu D câu 12: retrospective không dùng để chỉ ra ai góp ít, không phải chỗ than phiền về quản lý và khách hàng, cũng không phải buổi lập kế hoạch iteration tới; ý đúng là nhận ra việc đã thành công để giữ lại khi cải tiến.

Nguồn: Syllabus CTFL v4.0.1, mục 2.1.6, 3.2.2; đề mẫu A câu 12, C câu 12, D câu 12.

### Review và static analysis khác nhau thế nào (FL-3.1.1)

Theo syllabus CTFL v4.0.1 mục 3.1 và 3.1.1, cả hai đều là static testing (không chạy phần mềm), nhưng trả lời hai câu hỏi khác nhau:
- **Review** nói về việc con người đọc, hiểu và đánh giá work product.
- **Static analysis** nói về việc dùng tool kiểm work product theo một cấu trúc hình thức.

| | **Review** | **Static analysis** |
|---|---|---|
| Ý chính | Kiểm tra thủ công | Kiểm tra có tool hỗ trợ |
| Vấn đề nằm ở | Mọi work product đọc và hiểu được | Work product có cấu trúc để kiểm: model, code, văn bản có cú pháp hình thức |
| Cách xử lý / dùng khi nào theo syllabus | Theo quy trình review (3.2.2) và loại review phù hợp (3.2.4); hợp với requirement, user story, test plan, hợp đồng | Phát hiện vấn đề trước dynamic testing, thường ít effort vì không cần test case; hay được gắn vào CI; ngoài defect code còn đánh giá maintainability và security |
| Ngoại lệ / lưu ý syllabus nêu | Review có thể tốn kém, nhưng tổng chi phí dự án thường thấp hơn so với không review (3.1.2) | Một số defect code tìm bằng static analysis hiệu quả hơn dynamic testing (3.1.2) |
| Nguồn gốc / ví dụ syllabus dẫn | Review technique như checklist-based reviewing, scenario-based reviewing (3.2.2) | Spelling checker, readability tool cũng là static analysis tool |

Điểm chung cần nhớ: thứ con người khó hiểu và không nên phân tích bằng tool (ví dụ mã thực thi của bên thứ ba vì lý do pháp lý) thì không hợp với static testing.

**Ví dụ để phân biệt:**
- BA, tester, dev cùng đọc hợp đồng dịch vụ với đối tác để tìm điều khoản mâu thuẫn → đó là **review** (hợp đồng không có cú pháp hình thức cho tool kiểm).
- Pipeline CI chạy tool báo biến chưa khởi tạo và hàm có độ phức tạp vượt ngưỡng → đó là **static analysis**.
- Tool kiểm chính tả chạy trên tài liệu hướng dẫn sử dụng → đó là **static analysis** (syllabus xếp spelling checker vào nhóm này).

**Mẹo nhận ra trong đề thi:**
- Đề nói "manual examination", "reviewers", "meeting", "read and understood" → **review**.
- Đề nói "tool", "formal syntax", "CI", "coding standard", "complexity", "unreachable code" → **static analysis**.
- **Bẫy:** đề mẫu D câu 15 hỏi cái gì KHÔNG static test được; hợp đồng, test plan, test charter đều review được; code đã mã hóa thì người khó đọc và tool thường không phân tích được.
- **Bẫy:** "static analysis chỉ tìm defect trong code" là sai; syllabus nêu cả maintainability và security.

Nguồn: Syllabus CTFL v4.0.1, mục 3.1, 3.1.1, 3.1.2; đề mẫu D câu 15.

### Anomaly và defect khác nhau thế nào (FL-3.2.2, FL-5.5.1)

Theo syllabus CTFL v4.0.1 mục 3.2.2 và 5.5, hai khái niệm này trả lời hai câu hỏi khác nhau:
- **Anomaly** nói về điều quan sát thấy là bất thường, chưa phân tích xong: reviewer ghi anomaly, tester báo anomaly.
- **Defect** nói về chỗ sai thật nằm trong work product (1.2.3), sau khi phân tích đã xác nhận.

| | **Anomaly** | **Defect** |
|---|---|---|
| Ý chính | Điều bất thường cần phân tích | Chỗ sai thật trong work product |
| Vấn đề nằm ở | Chưa biết: có thể là defect thật, false-positive, change request… | Requirement, code, test script, build file… |
| Cách xử lý / dùng khi nào theo syllabus | Review: ghi ở individual review; ở communication and analysis quyết định status, người phụ trách, hành động cho từng anomaly. Dynamic testing: log, phân tích, phân loại theo quy trình defect management | Review: mỗi defect có defect report ở fixing and reporting để theo dõi việc sửa. Defect management: quyết định sửa hay giữ nguyên, rồi đóng report |
| Ngoại lệ / lưu ý syllabus nêu | Anomaly có thể được báo ở bất kỳ pha nào của SDLC; hình thức báo tùy SDLC | Không phải defect nào cũng gây failure (1.2.3) |
| Nguồn gốc / ví dụ syllabus dẫn | Mục 5.5 nói dù gọi chung là "defect", thứ được báo có thể hóa ra false-positive hay change request | ISO/IEC/IEEE 29119-3 có mẫu defect report (gọi là incident report) |

**Ví dụ để phân biệt:**
- Reviewer ghi "mục 4.2 nói tên tối đa 50 ký tự, mục 6.1 nói 100 ký tự" → lúc ghi là **anomaly**; buổi họp xác nhận đặc tả mâu thuẫn → thành **defect**, có defect report.
- Test fail vì dữ liệu cũ còn trong môi trường, sản phẩm không sai → **anomaly** hóa ra false-positive, không phải defect.
- Tester báo "nút Xuất nên có thêm định dạng CSV" → **anomaly** được xử lý như change request, không phải defect.

**Mẹo nhận ra trong đề thi:**
- Đề mô tả việc "identify / spot / log" khi reviewer đọc một mình → đang nói **anomaly** ở individual review.
- Đề mô tả "a defect report is created", "fixing", "corrective actions" → đã là **defect**.
- Status "duplicate", "rejected" trong danh sách status của defect report (5.5) cho thấy không phải report nào cũng ứng với một defect thật mới (diễn giải).
- **Bẫy:** lựa chọn "mọi anomaly tìm ra trong review đều là defect" sai; syllabus nói rõ anomaly trong review chưa chắc là defect, phải phân tích.
- **Bẫy:** lựa chọn "chỉ báo cáo anomaly trong giai đoạn dynamic testing" sai; anomaly có thể báo ở bất kỳ pha nào của SDLC, defect từ static analysis cũng nên xử lý tương tự.
- **Bẫy:** đề mẫu A câu 38: report bị trả về "Rejected" vì dev không tái hiện được; câu hỏi không bảo kết luận là không có defect mà hỏi thông tin tái hiện còn thiếu (test environment và test item) (diễn giải).

Nguồn: Syllabus CTFL v4.0.1, mục 1.2.3, 3.2.2, 5.5; đề mẫu A câu 38.

### Sequential model và iterative / incremental model khác nhau thế nào (FL-2.1.1)

Theo syllabus CTFL v4.0.1 mục 2.1.1, test phải điều chỉnh theo SDLC đã chọn; hai nhóm mô hình này trả lời khác nhau cho câu hỏi "lúc nào test được cái gì":
- **Sequential model** nói về việc các pha nối tiếp nhau; code chạy được chỉ có ở pha sau.
- **Iterative / incremental model** nói về việc mỗi iteration giao một prototype hoặc product increment chạy được.

| | **Sequential model** | **Iterative / incremental model** |
|---|---|---|
| Ý chính | Pha nối tiếp, code có muộn | Mỗi vòng có sản phẩm chạy được |
| Vấn đề nằm ở | Dynamic testing thường không làm sớm được | Giao thường xuyên nên cần phản hồi nhanh và regression testing nhiều |
| Cách xử lý / dùng khi nào theo syllabus | Ở các pha đầu, tester tham gia review requirement, test analysis, test design | Mỗi iteration có thể làm cả static testing lẫn dynamic testing ở mọi test level |
| Ngoại lệ / lưu ý syllabus nêu | Test level thường được định nghĩa sao cho exit criteria của level trước là một phần entry criteria của level sau (2.2) | Ở một số mô hình iterative, cách nối exit / entry đó có thể không áp dụng (2.2); riêng Agile: tài liệu nhẹ, automation nhiều để regression dễ hơn, test thủ công chủ yếu dùng experience-based technique |
| Nguồn gốc / ví dụ syllabus dẫn | Chung cho mọi SDLC: lựa chọn SDLC ảnh hưởng tới phạm vi và thời điểm hoạt động test, mức chi tiết tài liệu test, chọn technique và approach, mức automation, vai trò và trách nhiệm của tester | Như cột bên trái |

**Ví dụ để phân biệt:**
- Dự án lõi ngân hàng theo mô hình chữ V: bốn tháng đầu tester review đặc tả, viết test condition và test case; tháng thứ năm mới có bản build đầu tiên để chạy → đó là **sequential model**.
- App giao đồ ăn chạy sprint hai tuần: mỗi sprint có increment, tester review story, chạy component test, system test và bộ regression tự động ngay trong sprint → đó là **iterative / incremental model**.

**Mẹo nhận ra trong đề thi:**
- Đề nói "initial phases", "later phases", "executable code is created late", "requirement reviews at the start" → **sequential model**.
- Đề nói "each iteration", "working increment", "frequent delivery", "fast feedback", "extensive regression testing" → **iterative / incremental model**.
- **Bẫy:** đề mẫu B câu 9: ý đúng là với sequential, dynamic testing thường dồn về cuối vòng đời; automation system test không thay được regression testing trong Agile; incremental không chia kiểu "static ở increment đầu, dynamic ở increment sau" vì mỗi increment có thể làm cả hai.
- **Bẫy:** lựa chọn "với sequential, tester chưa có việc cho tới khi có code" sai; tester review requirement, làm test analysis và test design từ đầu.

Nguồn: Syllabus CTFL v4.0.1, mục 2.1.1, 2.2; đề mẫu B câu 9.

## Kiểm tra cuối buổi

10 câu về các cặp khái niệm hay nhầm; bấm 15 phút, làm hết rồi mới mở đáp án.

**Câu 1** · K2 · FL-1.2.3

Under time pressure, a developer misread the requirement for rounding the VAT amount and implemented the rounding as truncation. In production, some invoices show a total that is 0.01 lower than expected. Which of the following correctly identifies the error, the defect, the failure and the root cause?<br>
*Dưới áp lực thời gian, một developer đọc sai requirement về làm tròn tiền thuế VAT và cài việc làm tròn thành cắt bớt (truncation). Trên production, một số hóa đơn có tổng tiền thấp hơn mong đợi 0.01. Phương án nào sau đây xác định đúng error, defect, failure và root cause?*

a) Error: the truncation in the code; defect: the misreading; failure: invoices 0.01 lower; root cause: time pressure<br>
*Error: phần cắt bớt trong code; defect: việc đọc sai; failure: hóa đơn thấp hơn 0.01; root cause: áp lực thời gian*

b) Error: the misreading of the requirement; defect: the truncation in the code; failure: invoices 0.01 lower; root cause: time pressure<br>
*Error: việc đọc sai requirement; defect: phần cắt bớt trong code; failure: hóa đơn thấp hơn 0.01; root cause: áp lực thời gian*

c) Error: time pressure; defect: invoices 0.01 lower; failure: the truncation in the code; root cause: the misreading<br>
*Error: áp lực thời gian; defect: hóa đơn thấp hơn 0.01; failure: phần cắt bớt trong code; root cause: việc đọc sai*

d) Error: the misreading of the requirement; defect: invoices 0.01 lower; failure: the truncation in the code; root cause: time pressure<br>
*Error: việc đọc sai requirement; defect: hóa đơn thấp hơn 0.01; failure: phần cắt bớt trong code; root cause: áp lực thời gian*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-1.2.3

b) is correct: a person makes an error (misreading the requirement), the error produces a defect in the code (truncation instead of rounding), and the executed defect causes a failure (invoices off by 0.01); time pressure is the fundamental reason that led to the error (syllabus 1.2.3).<br>
*b) đúng: con người mắc error (đọc sai requirement), error tạo ra defect trong code (cắt bớt thay vì làm tròn), defect được thực thi gây failure (hóa đơn lệch 0,01); áp lực thời gian là lý do gốc dẫn tới error (syllabus 1.2.3).*

a) is wrong: it swaps error and defect.<br>
*a) sai: đảo error và defect.*

c) is wrong: time pressure is the root cause, not the error; the wrong invoice total is a failure, not a defect.<br>
*c) sai: áp lực thời gian là root cause, không phải error; hóa đơn lệch là failure, không phải defect.*

d) is wrong: it swaps defect and failure.<br>
*d) sai: đảo defect và failure.*

Nguồn: CTFL v4.0.1, mục 1.2.3
</details>

**Câu 2** · K1 · FL-1.2.2

A software company introduces a mandatory coding standard and a peer review step for every change, so that future projects produce fewer defects. In the current project, the test team executes test cases on the new release to find failures before it goes live. How should these two activities be classified?<br>
*Một công ty phần mềm đưa vào một coding standard bắt buộc và một bước peer review cho mọi thay đổi, để các dự án sau sinh ra ít defect hơn. Trong dự án hiện tại, nhóm test thực thi test case trên bản phát hành mới để tìm failure trước khi go-live. Hai hoạt động này nên được phân loại thế nào?*

a) Both activities are testing, because both aim at finding defects<br>
*Cả hai hoạt động đều là testing, vì cả hai đều nhằm tìm defect*

b) Both activities are quality assurance, because both improve quality<br>
*Cả hai hoạt động đều là quality assurance, vì cả hai đều nâng cao chất lượng*

c) The first activity is quality assurance; the second activity is testing<br>
*Hoạt động thứ nhất là quality assurance; hoạt động thứ hai là testing*

d) The first activity is testing; the second activity is quality assurance<br>
*Hoạt động thứ nhất là testing; hoạt động thứ hai là quality assurance*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K1 · FL-1.2.2

c) is correct: a coding standard and a mandatory review step are process improvements aimed at prevention, that is, QA (process-oriented, preventive); running tests on the release to find failures is testing (product-oriented, corrective, a form of quality control) (syllabus 1.2.2).<br>
*c) đúng: chuẩn code và bước review bắt buộc là cải tiến quy trình để phòng ngừa, tức QA (hướng quy trình, phòng ngừa); chạy test trên bản release để tìm failure là testing (hướng sản phẩm, khắc phục, một dạng quality control) (syllabus 1.2.2).*

a) is wrong: the first activity changes the process; it does not check a specific product.<br>
*a) sai: hoạt động thứ nhất thay đổi quy trình chứ không kiểm tra một sản phẩm cụ thể.*

b) is wrong: the second activity works on the product; it is testing.<br>
*b) sai: hoạt động thứ hai làm trên sản phẩm, là testing.*

d) is wrong: it swaps the two concepts.<br>
*d) sai: đảo hai khái niệm.*

Nguồn: CTFL v4.0.1, mục 1.2.2
</details>

**Câu 3** · K2 · FL-1.1.2

During system testing, a tester observes that exporting a monthly report crashes for months with 31 days. Which of the following activities is part of DEBUGGING?<br>
*Trong system testing, một tester quan sát thấy việc xuất báo cáo hằng tháng bị crash với các tháng có 31 ngày. Hoạt động nào sau đây thuộc DEBUGGING?*

a) Re-executing the failed test on the new build to check that the crash no longer occurs<br>
*Thực thi lại test đã fail trên build mới để kiểm tra rằng crash không còn xảy ra*

b) Running the automated regression test suite on the new build<br>
*Chạy bộ automated regression test trên build mới*

c) Reproducing the crash, locating the defect in the date handling code and fixing it<br>
*Tái hiện crash, tìm vị trí defect trong đoạn code xử lý ngày và sửa nó*

d) Writing a defect report with the steps, the expected result and the actual result<br>
*Viết một defect report với các bước, kết quả mong đợi và kết quả thực tế*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K2 · FL-1.1.2

c) is correct: debugging consists of reproducing the failure, diagnosing it (finding the defect) and fixing the defect (syllabus 1.1.2).<br>
*c) đúng: debugging gồm tái hiện failure, chẩn đoán (tìm defect) và sửa defect (syllabus 1.1.2).*

a) is wrong: rerunning the failed test after the fix is confirmation testing.<br>
*a) sai: chạy lại test đã fail sau khi sửa là confirmation testing.*

b) is wrong: regression testing is a test activity.<br>
*b) sai: regression testing là hoạt động test.*

d) is wrong: writing a defect report belongs to defect management, not debugging.<br>
*d) sai: viết defect report thuộc defect management, không phải debugging.*

Nguồn: CTFL v4.0.1, mục 1.1.2
</details>

**Câu 4** · K2 · FL-2.2.3

A defect in the password reset function was fixed in build 3.2. The tester re-executes the test that originally failed, and it passes. The team then runs the automated tests of the login, registration and profile functions to check that the change has not caused adverse consequences. Which of the following statements is correct?<br>
*Một defect trong chức năng đặt lại mật khẩu đã được sửa ở build 3.2. Tester thực thi lại test ban đầu đã fail, và nó pass. Sau đó nhóm chạy các automated test của chức năng đăng nhập, đăng ký và hồ sơ để kiểm tra rằng thay đổi không gây hậu quả xấu. Phát biểu nào sau đây là đúng?*

a) Both activities are regression testing<br>
*Cả hai hoạt động đều là regression testing*

b) Both activities are confirmation testing, because they are triggered by the same fix<br>
*Cả hai hoạt động đều là confirmation testing, vì chúng được kích hoạt bởi cùng một bản sửa*

c) The first activity is regression testing; the second is confirmation testing<br>
*Hoạt động thứ nhất là regression testing; hoạt động thứ hai là confirmation testing*

d) The first activity is confirmation testing; the second is regression testing<br>
*Hoạt động thứ nhất là confirmation testing; hoạt động thứ hai là regression testing*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: d** · K2 · FL-2.2.3

d) is correct: confirmation testing confirms that the original defect has been fixed; regression testing confirms that the change has not caused adverse consequences elsewhere (syllabus 2.2.3).<br>
*d) đúng: confirmation testing xác nhận defect gốc đã được sửa; regression testing xác nhận thay đổi không gây hậu quả xấu ở chỗ khác (syllabus 2.2.3).*

a) is wrong: rerunning the failed test to check the fix is confirmation testing.<br>
*a) sai: chạy lại test đã fail để kiểm tra bản sửa là confirmation testing.*

b) is wrong: having the same trigger does not make the two kinds of testing one.<br>
*b) sai: cùng một nguyên nhân kích hoạt không làm hai loại test thành một.*

c) is wrong: it swaps the two concepts.<br>
*c) sai: đảo hai khái niệm.*

Nguồn: CTFL v4.0.1, mục 2.2.3
</details>

**Câu 5** · K2 · FL-2.2.2

A team performs performance tests on single components during component testing and on the complete system during system testing. Which of the following statements is correct?<br>
*Một nhóm thực hiện performance test trên từng component riêng lẻ trong component testing và trên toàn bộ hệ thống trong system testing. Phát biểu nào sau đây là đúng?*

a) Performance testing is a test level that is performed after system testing<br>
*Performance testing là một test level được thực hiện sau system testing*

b) Performance testing is a non-functional test type that can be applied at different test levels<br>
*Performance testing là một test type non-functional có thể áp dụng ở các test level khác nhau*

c) Performance testing can only be performed as part of acceptance testing<br>
*Performance testing chỉ có thể được thực hiện như một phần của acceptance testing*

d) Component testing is a test type that focuses only on the internal structure of the code<br>
*Component testing là một test type chỉ tập trung vào cấu trúc bên trong của code*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: b** · K2 · FL-2.2.2

b) is correct: non-functional testing is a test type; all four test types can be applied at all test levels, including the component level (syllabus 2.2.2, 2.1.5).<br>
*b) đúng: non-functional testing là test type; cả bốn test type áp dụng được ở mọi test level, kể cả component level (syllabus 2.2.2, 2.1.5).*

a) is wrong: performance testing is not a test level.<br>
*a) sai: performance testing không phải test level.*

c) is wrong: it is not limited to acceptance testing.<br>
*c) sai: không giới hạn ở acceptance testing.*

d) is wrong: component testing is a test level; white-box testing is the test type based on structure.<br>
*d) sai: component testing là test level; white-box mới là test type dựa trên cấu trúc.*

Nguồn: CTFL v4.0.1, mục 2.2.2
</details>

**Câu 6** · K2 · FL-3.2.4

A business analyst has written the requirements for a new claims module. She leads a meeting in which she guides three newly hired developers through the document, mainly to help them understand it and to reach a common understanding; the developers did not prepare individually. Which review type is this MOST likely to be?<br>
*Một business analyst đã viết requirement cho một module bồi thường mới. Cô ấy dẫn một buổi họp, trong đó cô dẫn ba developer mới tuyển đi qua tài liệu, chủ yếu để giúp họ hiểu và đạt hiểu biết chung; các developer không chuẩn bị trước một mình. Đây có NHIỀU KHẢ NĂNG NHẤT là loại review nào?*

a) Walkthrough<br>
*Walkthrough*

b) Technical review<br>
*Technical review*

c) Inspection<br>
*Inspection*

d) Informal review<br>
*Informal review*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-3.2.4

a) is correct: a walkthrough is led by the author; its objectives can include educating reviewers, gaining consensus, evaluating quality and detecting anomalies; individual preparation before the meeting is optional (syllabus 3.2.4).<br>
*a) đúng: walkthrough do author dẫn; mục tiêu có thể là đào tạo reviewer, đạt đồng thuận, đánh giá chất lượng, phát hiện anomaly; chuẩn bị cá nhân trước buổi họp là không bắt buộc (syllabus 3.2.4).*

b) is wrong: a technical review is led by a moderator, the reviewers are technically qualified, and the main objective is consensus and decisions on a technical problem.<br>
*b) sai: technical review do moderator dẫn, reviewer có chuyên môn kỹ thuật, mục tiêu chính là đồng thuận và ra quyết định về vấn đề kỹ thuật.*

c) is wrong: an inspection follows the complete generic process, the author cannot be review leader or scribe, and the main objective is to find the maximum number of anomalies.<br>
*c) sai: inspection theo đủ quy trình chung, author không được làm review leader hay scribe, mục tiêu chính là tìm tối đa anomaly.*

d) is wrong: an informal review follows no defined process and its main objective is detecting anomalies; here the author leads the meeting with the objectives of education and consensus, which fits a walkthrough better.<br>
*d) sai: informal review không theo quy trình định sẵn và mục tiêu chính là phát hiện anomaly; ở đây author dẫn buổi họp với mục tiêu đào tạo và đồng thuận, khớp walkthrough hơn.*

Nguồn: CTFL v4.0.1, mục 3.2.4
</details>

**Câu 7** · K2 · FL-3.1.3

During a code review of a payroll module, a reviewer notices that the overtime rate is multiplied by 1.05 instead of 1.5. On the same day, during system testing, a tester sees that a salary slip shows a wrong net amount. Which of the following statements is correct?<br>
*Trong một buổi code review module tính lương, một reviewer nhận thấy hệ số làm thêm giờ bị nhân với 1.05 thay vì 1.5. Cùng ngày, trong system testing, một tester thấy phiếu lương hiển thị số tiền thực nhận sai. Phát biểu nào sau đây là đúng?*

a) The reviewer found a defect directly, while the tester observed a failure whose cause still has to be found by analysis<br>
*Reviewer đã tìm thấy một defect trực tiếp, còn tester đã quan sát một failure mà nguyên nhân vẫn phải tìm qua phân tích*

b) Both found failures, because both observed wrong behavior of the payroll module<br>
*Cả hai đều tìm thấy failure, vì cả hai đều quan sát thấy hành vi sai của module tính lương*

c) The reviewer found a failure, while the tester found a defect directly<br>
*Reviewer đã tìm thấy một failure, còn tester đã tìm thấy một defect trực tiếp*

d) Only the tester performed testing, because a review is not a form of testing<br>
*Chỉ tester mới thực hiện testing, vì review không phải là một hình thức testing*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-3.1.3

a) is correct: static testing (here a code review) finds defects directly; dynamic testing causes failures, and the related defects must then be found through analysis (syllabus 3.1.3).<br>
*a) đúng: static testing (ở đây là review code) tìm defect trực tiếp; dynamic testing gây ra failure, defect liên quan phải tìm qua phân tích sau đó (syllabus 3.1.3).*

b) is wrong: a review does not execute code, so it observes no failure.<br>
*b) sai: review không chạy code nên không quan sát failure.*

c) is wrong: it swaps the two concepts.<br>
*c) sai: đảo hai khái niệm.*

d) is wrong: a review is static testing, a form of testing (syllabus chapter 3).<br>
*d) sai: review là static testing, một hình thức test (syllabus chương 3).*

Nguồn: CTFL v4.0.1, mục 3.1.3
</details>

**Câu 8** · K3 · FL-4.2.2

A cinema app allows a customer to book from 1 to 8 seats in one booking. The input is an integer. Values of 0 or less and values of 9 or more are rejected.<br>
*Một app rạp chiếu phim cho phép khách đặt từ 1 đến 8 ghế trong một lần đặt. Input là số nguyên. Giá trị từ 0 trở xuống và từ 9 trở lên bị từ chối.*

What is the minimum number of test cases needed to achieve 100 % coverage using 3-value boundary value analysis?<br>
*Số test case tối thiểu cần để đạt 100 % coverage bằng 3-value boundary value analysis là bao nhiêu?*

a) 4<br>
*4*

b) 6<br>
*6*

c) 8<br>
*8*

d) 12<br>
*12*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · FL-4.2.2

c) is correct: partitions: ≤ 0 (invalid), 1–8 (valid), ≥ 9 (invalid); boundary values: 0, 1, 8, 9. 3-value BVA takes each boundary and its two neighbours: {−1, 0, 1}, {0, 1, 2}, {7, 8, 9}, {8, 9, 10}; without duplicates: −1, 0, 1, 2, 7, 8, 9, 10 = 8 (syllabus 4.2.2).<br>
*c) đúng: partition: ≤ 0 (không hợp lệ), 1–8 (hợp lệ), ≥ 9 (không hợp lệ); boundary value: 0, 1, 8, 9. 3-value lấy mỗi biên và hai hàng xóm: {−1, 0, 1}, {0, 1, 2}, {7, 8, 9}, {8, 9, 10}; bỏ trùng còn −1, 0, 1, 2, 7, 8, 9, 10 = 8 (syllabus 4.2.2).*

a) is wrong: 4 is the number of coverage items for 2-value BVA.<br>
*a) sai: 4 là số coverage item của 2-value BVA.*

b) is wrong: 6 considers only the boundaries 1 and 8 of the valid partition and forgets the boundaries 0 and 9 of the two invalid partitions.<br>
*b) sai: 6 là khi chỉ xét biên 1 và 8 của partition hợp lệ, bỏ quên biên 0 và 9 của hai partition không hợp lệ.*

d) is wrong: 12 = 4 boundaries × 3 values, without removing duplicates.<br>
*d) sai: 12 = 4 biên × 3 giá trị, chưa bỏ trùng.*

Nguồn: CTFL v4.0.1, mục 4.2.2
</details>

**Câu 9** · K2 · FL-4.3.2

A function contains a single IF statement without an ELSE part. A developer runs one test case in which the IF condition is true, and the coverage tool reports 100 % statement coverage. Which of the following statements is correct?<br>
*Một hàm chứa một câu lệnh IF duy nhất không có phần ELSE. Một developer chạy một test case trong đó điều kiện IF đúng, và công cụ coverage báo 100 % statement coverage. Phát biểu nào sau đây là đúng?*

a) The false outcome of the decision has not been exercised, so branch coverage is below 100 %<br>
*Kết quả false của quyết định chưa được thực thi, nên branch coverage dưới 100 %*

b) Branch coverage is also 100 %, because every statement has been executed<br>
*Branch coverage cũng là 100 %, vì mọi câu lệnh đều đã được thực thi*

c) Branch coverage cannot be measured for an IF statement without an ELSE part<br>
*Không thể đo branch coverage cho câu lệnh IF không có phần ELSE*

d) The test case is guaranteed to detect a division by zero inside the IF part<br>
*Test case chắc chắn phát hiện được lỗi chia cho 0 bên trong phần IF*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: a** · K2 · FL-4.3.2

a) is correct: an IF without ELSE still has two decision outcomes; the "false" branch (passing straight over the IF) is a branch that has not been executed, so branch coverage is below 100 %; 100 % statement coverage does not guarantee 100 % branch coverage (syllabus 4.3.1, 4.3.2).<br>
*a) đúng: IF không có ELSE vẫn có hai kết quả quyết định; nhánh "false" (đi thẳng qua IF) là một branch chưa được chạy, nên branch coverage dưới 100 %; 100 % statement coverage không bảo đảm 100 % branch coverage (syllabus 4.3.1, 4.3.2).*

b) is wrong: branch coverage subsumes statement coverage; the reverse does not hold.<br>
*b) sai: branch coverage subsumes statement coverage, chiều ngược lại không đúng.*

c) is wrong: unconditional branches and the "false" branch are still measurable branches.<br>
*c) sai: nhánh không điều kiện và nhánh "false" vẫn là branch đo được.*

d) is wrong: data-dependent defects such as division by zero show only with specific data (syllabus 4.3.1).<br>
*d) sai: defect phụ thuộc dữ liệu như chia cho 0 chỉ lộ ra với dữ liệu cụ thể (syllabus 4.3.1).*

Nguồn: CTFL v4.0.1, mục 4.3.2
</details>

**Câu 10** · K3 · FL-4.2.4

The table shows the valid transitions of an e-scooter rental system. Each test case starts in the state "Available".<br>
*Bảng cho biết các transition hợp lệ của một hệ thống cho thuê scooter điện. Mỗi test case bắt đầu ở trạng thái "Available".*

| Current state | Event | Next state |
|---|---|---|
| Available | reserve | Reserved |
| Reserved | cancel | Available |
| Reserved | unlock | In use |
| In use | lock | Available |
| Available | report fault | Maintenance |
| Maintenance | repair | Available |

Which of the following test cases (sequence of events) achieves 100 % valid transitions coverage?<br>
*Test case (chuỗi event) nào sau đây đạt 100 % valid transitions coverage?*

a) reserve, unlock, lock, report fault, repair<br>
*reserve, unlock, lock, report fault, repair*

b) reserve, cancel, report fault, repair, reserve, lock<br>
*reserve, cancel, report fault, repair, reserve, lock*

c) reserve, cancel, reserve, unlock, lock, report fault, repair<br>
*reserve, cancel, reserve, unlock, lock, report fault, repair*

d) report fault, repair, reserve, unlock, lock<br>
*report fault, repair, reserve, unlock, lock*

Select ONE option.<br>
*Chọn MỘT đáp án.*

<details><summary>Đáp án / Answer</summary>

**Đáp án: c** · K3 · FL-4.2.4

c) is correct: sequence c goes through all 6 valid transitions: reserve, cancel, (reserve again), unlock, lock, report fault, repair (syllabus 4.2.4).<br>
*c) đúng: chuỗi c đi qua đủ 6 transition hợp lệ: reserve, cancel, (reserve lần nữa), unlock, lock, report fault, repair (syllabus 4.2.4).*

a) is wrong: "cancel" is missing.<br>
*a) sai: thiếu "cancel".*

b) is wrong: after the second "reserve" the system is in "Reserved"; "lock" from "Reserved" is not a valid transition, and the sequence lacks "unlock".<br>
*b) sai: sau "reserve" lần hai, hệ thống ở "Reserved"; "lock" từ "Reserved" không phải transition hợp lệ, và chuỗi thiếu "unlock".*

d) is wrong: "cancel" is missing.<br>
*d) sai: thiếu "cancel".*

Nguồn: CTFL v4.0.1, mục 4.2.4
</details>

<details><summary>Bảng đáp án / Answer key</summary>

| Câu | Đáp án | LO |
|---|---|---|
| 1 | b | FL-1.2.3 (K2) |
| 2 | c | FL-1.2.2 (K1) |
| 3 | c | FL-1.1.2 (K2) |
| 4 | d | FL-2.2.3 (K2) |
| 5 | b | FL-2.2.2 (K2) |
| 6 | a | FL-3.2.4 (K2) |
| 7 | a | FL-3.1.3 (K2) |
| 8 | c | FL-4.2.2 (K3) |
| 9 | a | FL-4.3.2 (K2) |
| 10 | c | FL-4.2.4 (K3) |

</details>

## Tự đánh giá

| Kết quả | Việc tiếp theo |
|---|---|
| Đề A ≥ 32/40 và 10 câu ≥ 8/10 | Ngày 11 chữa nốt câu sai, ôn nhẹ Ch4–5, làm đề B |
| Đề A 26–31/40 hoặc 10 câu 6–7/10 | Ngày 11 theo [kế hoạch ôn bù](#kế-hoạch-ôn-bù-theo-chương-yếu) cho chương dưới mốc; câu sai trong 10 câu: đọc lại mục tương ứng của [lỗi hay sai](../kinh-nghiem/loi-hay-sai.md#mục-lục) |
| Đề A < 26/40 hoặc 10 câu < 6/10 | Ngày 11 chỉ ôn bù (2 chương yếu nhất), đề B dời sang ngày 12 |

- Cập nhật cột "Tự tin" trong [checklist 64 LO](../lo-trinh/checklist-64-lo.md) cho mọi LO có câu sai: loại lỗi 1 về mức 1, loại 2–4 về mức 2.
- Ghi dòng "Mẫu A" trong bảng "Thi thử" và dòng ngày 10 trong bảng "Từng buổi" của [tiến độ](../tien-do.md).
- Ghi mọi câu sai và câu đoán của đề A, của 10 câu cuối buổi vào [sổ tay lỗi sai](../so-tay-loi-sai.md), nguồn ghi "Mẫu A câu N" hoặc "Bài học ngày 10 câu N".

## Bẫy của chủ đề này

- **Hết giờ vì kẹt câu K3**: câu K3 quá 4 phút thì chọn tạm, đánh dấu, đi tiếp ([câu K3: quản lý thời gian](../kinh-nghiem/meo-lam-bai.md#câu-k3-quản-lý-thời-gian)).
- **Câu chọn hai chỉ chọn một**: đề A có câu chọn hai ở cả phần chương 1 lẫn chương 5 (ví dụ câu 31 về exit criteria); đánh Đ/S cả năm lựa chọn.
- **Làm cả phần "Additional Questions" trong giờ**: phần này không thuộc 40 câu, làm vào sẽ lệch thời gian và lệch điểm.
- **Chấm mà không chữa lựa chọn sai**: đọc giải thích của cả ba lựa chọn sai, vì đề sau dùng lại kiểu nhiễu đó.

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** **Đổi đáp án vì "cảm thấy"**: chỉ đổi khi tìm ra lý do cụ thể (xem [đánh dấu và quay lại](../kinh-nghiem/meo-lam-bai.md#đánh-dấu-và-quay-lại)).

- **Coi điểm đề A là điểm thi thật**: đề mẫu đo mức sẵn sàng; quyết định đăng ký dựa trên 2 đề liên tiếp, không dựa trên một đề.
