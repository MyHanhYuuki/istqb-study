# Mẹo làm bài thi CTFL

Cách đọc câu hỏi, loại đáp án nhiễu, chia thời gian cho câu K3 và quay lại câu đã đánh dấu.

- **Căn cứ chính thức**: Exam Structure Tables v1.21 (bảng CTFL v4.0: số câu, thời gian gợi ý theo K-level), đề mẫu A–D (cách ghi câu hỏi)
- **Phần kinh nghiệm**: ghi trong khung "Kinh nghiệm thực tế (không phải nội dung syllabus)"; đi thi luôn chọn đáp án theo syllabus
- **Liên quan**: [lỗi hay sai](loi-hay-sai.md) · [trước ngày thi](truoc-ngay-thi.md) · [công thức](../on-tap-nhanh/cong-thuc.md)

## Những gì đã biết chắc về đề

| Điểm | Nội dung | Nguồn |
|---|---|---|
| Số câu, điểm đỗ | 40 câu, đỗ từ 26/40 (65 %) | Exam Structure Tables v1.21 |
| Thời gian | 60 phút; 75 phút (+25 %) khi thi bằng ngôn ngữ không phải tiếng mẹ đẻ | Exam Structure Tables v1.21 |
| Điểm mỗi câu | Mỗi câu 1 điểm, kể cả câu "Select TWO options" | Đề mẫu A–D (mỗi câu ghi "1 Point") |
| Dạng chọn | Đa số "Select ONE option" (4 lựa chọn a–d); một số câu "Select TWO options" (5 lựa chọn a–e) | Đề mẫu A–D |
| Thời gian gợi ý | K1 và K2: 1 phút / câu; K3: 3 phút / câu; tổng khoảng 56 phút | Exam Structure Tables v1.21, bảng CTFL v4.0 |
| Thứ tự câu | Đề mẫu xếp câu theo LO; đề thật không chắc theo thứ tự đó | Ghi chú trong phần Introduction của đề mẫu |

- Cách chấm câu "Select TWO" (có cho điểm khi đúng một nửa hay không) không ghi trong tài liệu đề mẫu và Exam Structure Tables đang có; cứ đặt mục tiêu chọn đúng cả hai.
- Có trừ điểm câu sai hay không cũng không ghi trong các tài liệu trên: kiểm tra quy định của đơn vị tổ chức thi.

## Quy trình đọc một câu (5 bước)

```mermaid
flowchart TD
    A["Bước 1: đọc câu hỏi thật ở dòng cuối trước"] --> B["Bước 2: gạch từ khóa NOT, BEST, MOST, TRUE, MINIMAL, TWO"]
    B --> C["Bước 3: đọc tình huống, ghi số liệu ra nháp"]
    C --> D["Bước 4: tự trả lời trong đầu trước khi xem lựa chọn"]
    D --> E["Bước 5: loại từng lựa chọn sai, chọn cái còn lại khớp syllabus nhất"]
    E --> F{"Chắc chắn?"}
    F -- "Có" --> G["Chọn, sang câu sau"]
    F -- "Không" --> H["Chọn tạm đáp án tốt nhất, đánh dấu để quay lại"]
```

1. **Đọc dòng hỏi trước**: tình huống dài thường có chi tiết thừa; biết đề hỏi gì rồi mới đọc tình huống thì lọc được chi tiết cần.
2. **Gạch từ khóa** (bảng dưới): một chữ NOT đổi toàn bộ hướng chọn.
3. **Ghi số liệu ra nháp** với câu K3: biên, điều kiện, trạng thái, a / m / b.
4. **Tự trả lời trước**: đọc lựa chọn trước dễ bị lựa chọn "nghe quen" kéo đi.
5. **Loại trừ**: thường loại chắc được 2 lựa chọn, còn lại 2 thì so với chữ dùng trong syllabus.

## Từ khóa trong thân câu

| Từ khóa | Đề muốn gì | Cách xử lý |
|---|---|---|
| **NOT** / "is NOT" | Tìm lựa chọn **sai** theo syllabus | Đánh dấu Đ/S cho từng lựa chọn; chọn cái duy nhất bị S |
| **BEST** / "MOST appropriate" | Nhiều lựa chọn đúng một phần, chọn cái khớp syllabus nhất | Lựa chọn nào nhắc đúng ý chính của mục syllabus thì thắng lựa chọn "cũng hợp lý" |
| **MOST likely** | Chọn khả năng cao nhất trong tình huống | Bám vào chi tiết tình huống, không bám vào thói quen dự án |
| **TRUE** / "correct" | Chỉ một lựa chọn đúng hoàn toàn | Một vế sai là cả lựa chọn sai |
| **MINIMAL / minimum number** (K3) | Số test case ít nhất đạt coverage | Một test case có thể phủ nhiều coverage item (EP nhiều tập partition, state transition) |
| **coverage achieved** (K3) | Tính % trên bộ test cho sẵn | Đếm tổng coverage item trước, rồi đếm item bộ test chạm tới |
| **Select TWO options** | Hai lựa chọn đúng trong 5 | Đánh Đ/S cả 5; nếu ra 3 cái Đ thì đọc lại từ khóa |
| "MAIN" / "PRIMARY" objective | Mục tiêu chính được syllabus nêu | Ví dụ: mục tiêu chính của inspection là tìm tối đa anomaly (3.2.4) |
| Chữ tuyệt đối: "always", "guarantees", "proves", "all" | Thường là bẫy | Kiểm lại với syllabus; có câu tuyệt đối vẫn đúng, vd 100 % branch coverage bảo đảm 100 % statement coverage (4.3.2) |

## Các kiểu nhiễu hay gặp

| Kiểu nhiễu | Dấu hiệu | Ví dụ theo syllabus |
|---|---|---|
| Đúng nhưng không trả lời câu hỏi | Câu đúng về kiến thức nhưng nói về khái niệm khác | Hỏi lợi ích của independence, lựa chọn lại nói lợi ích của whole team approach (1.5.2 vs 1.5.3) |
| Đảo chiều quan hệ | Hai khái niệm đúng, quan hệ bị lật | "Statement coverage subsumes branch coverage" là sai; đúng là branch subsumes statement (4.3.2) |
| Tráo vai trò | Nhiệm vụ đúng, người làm sai | Moderator điều phối buổi họp; review leader chịu trách nhiệm chung và tổ chức review (3.2.3) |
| Tráo hoạt động | Task đúng, hoạt động sai | Xác định coverage item là test design, không phải test analysis (1.4.1) |
| Đúng ở dự án, sai theo syllabus | Nghe rất thực tế | "Testing bảo đảm phần mềm không còn defect" trái nguyên tắc 1 (1.3) |
| Phóng đại | Thêm "luôn", "chỉ", "mọi" | "Static testing chỉ dùng cho code" sai: gần như mọi work product đều static test được (3.1.1) |
| Thuật ngữ gần giống | Đổi một chữ | Valid transitions coverage (0-switch) với all transitions coverage (4.2.4) |
| Số "gần đúng" ở K3 | Các lựa chọn cách nhau 1 | Do quên invalid partition, quên bỏ giá trị trùng ở 3-value BVA, hoặc đếm thiếu cột N/A |

## Câu K3: quản lý thời gian

- **Số lượng**: 8 câu K3 (Ch4: 5, Ch5: 3), gợi ý 3 phút mỗi câu, tổng khoảng 24 phút (Exam Structure Tables v1.21).
- **Các dạng K3** (8 LO): EP, BVA, decision table, state transition, ATDD (Ch4); estimation, test case prioritization, defect report (Ch5).
- **Không phải câu K3 nào cũng tính số**: ATDD, defect report, prioritization thường là chọn test case / chọn mục thiếu / chọn thứ tự.

| Dạng K3 | Việc làm trên nháp | Bẫy phải kiểm trước khi chọn |
|---|---|---|
| EP | Liệt kê partition của từng input, đánh V / I | Invalid partition cũng là coverage item; nhiều tập partition thì một test phủ được nhiều partition |
| BVA | Vẽ trục số, đánh dấu min / max từng partition | 2-value hay 3-value; bỏ giá trị trùng; partition vô hạn chỉ có một biên |
| Decision table | Bảng điều kiện × cột; gạch cột infeasible | Coverage item là cột feasible; đọc đề hỏi bảng đầy đủ hay đã rút gọn |
| State transition | Vẽ lại sơ đồ hoặc bảng trạng thái | All states / valid transitions / all transitions là 3 tiêu chí khác nhau |
| ATDD | Đọc acceptance criteria từng ý | Test case không vượt ra ngoài story; test positive trước rồi negative |
| Estimation | Viết công thức trước khi thay số | Three-point: E = (a + 4m + b) / 6, không phải trung bình cộng 3 số |
| Prioritization | Vẽ mũi tên phụ thuộc | Test ưu tiên cao phụ thuộc test ưu tiên thấp thì test ưu tiên thấp chạy trước |
| Defect report | So từng mục bắt buộc của defect report | Thiếu expected / actual result, thiếu bước tái hiện, thiếu môi trường |

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** mẹo khi làm câu K3
>
> - Câu K3 làm quá 4 phút thì chọn tạm đáp án hợp lý nhất, đánh dấu, đi tiếp; quay lại sau khi xong lượt 1.
> - Kiểm số bằng cách khác: BVA đếm theo từng biên rồi đếm lại theo trục số; three-point thay số lại một lần.
> - Câu K3 thường cho số liệu "đẹp"; ra số lẻ khó chịu thì nhiều khả năng đã đọc sai đề.

## Đánh dấu và quay lại

> **Kinh nghiệm thực tế (không phải nội dung syllabus):** chia bài làm ba lượt.

| Lượt | Làm gì | Mục tiêu |
|---|---|---|
| 1 | Trả lời mọi câu theo thứ tự; câu nào phân vân hoặc quá 2 phút (K3 quá 4 phút) thì chọn tạm và đánh dấu | Không câu nào để trống |
| 2 | Quay lại câu đã đánh dấu, ưu tiên câu K3 | Gỡ điểm ở câu tính toán |
| 3 | Đọc lại riêng các câu có NOT và câu "Select TWO" | Bắt lỗi đọc nhầm |

- Hệ thống thi có chức năng đánh dấu câu hay không tùy hình thức thi: kiểm tra quy định của đơn vị tổ chức thi; thi giấy thì ghi số câu ra nháp.
- Chỉ đổi đáp án khi tìm ra lý do cụ thể (đọc sót từ khóa, tính sai); đổi vì "cảm thấy" thường làm mất điểm (kinh nghiệm).

## Bảng chia thời gian 60 / 75 phút

Tính từ thời gian gợi ý chính thức: 32 câu K1 / K2 × 1 phút + 8 câu K3 × 3 phút = 56 phút; bản 75 phút nhân 1,25 (diễn giải). Vì câu K3 có thể nằm rải rác, mốc dưới đây dùng thời gian trung bình (56 / 40 = 1,4 phút một câu).

| Mốc | Đề 60 phút | Đề 75 phút |
|---|---|---|
| Xong câu 10 | khoảng phút 14 | khoảng phút 17 |
| Xong câu 20 | khoảng phút 28 | khoảng phút 35 |
| Xong câu 30 | khoảng phút 42 | khoảng phút 52 |
| Xong câu 40 (hết lượt 1) | khoảng phút 56 | khoảng phút 70 |
| Thời gian dự phòng cho lượt 2–3 | khoảng 4 phút | khoảng 5 phút |

- Thời gian dự phòng rất ít, nên lượt 1 phải nhanh ở câu K1 / K2: câu thuộc bài thì dưới 1 phút.
- Kinh nghiệm: thường làm câu K1 / K2 nhanh hơn 1 phút, dư ra 8–10 phút cho K3 và lượt quay lại.
- Trễ hơn mốc 5 phút: bỏ qua bước tự kiểm số ở câu K3, chọn tạm và đánh dấu.

## Câu "Select TWO options"

- Đánh Đ/S cho cả 5 lựa chọn, đừng dừng khi đã thấy 2 cái đúng.
- Hai đáp án đúng thường thuộc cùng một danh sách trong syllabus (vd 2 lợi ích, 2 yếu tố); ba lựa chọn sai thường thuộc danh sách khác hoặc bị phóng đại.
- Đề mẫu có câu "Select TWO" ở cả 4 bộ A–D (đếm trong file câu hỏi).

## Luôn nhớ khi phân vân

- Chọn theo syllabus, không theo cách công ty đang làm.
- Chữ trong lựa chọn càng giống chữ của syllabus thì càng đáng tin; lựa chọn dùng thuật ngữ cũ hoặc tự chế thì đáng ngờ (kinh nghiệm).
- Ở Ch5, "tester" và "test management role" làm việc khác nhau: đọc kỹ vai trò trong câu hỏi (1.4.5).
