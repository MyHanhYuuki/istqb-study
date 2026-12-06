# Đáp án đề thi thử CTFL số 09

Bảng đáp án, bảng chấm theo chương và lời giải từng câu của [đề 09](de-09.md), giải thích dẫn mục syllabus CTFL v4.0.1.

- **Cách chấm**: mỗi câu 1 điểm; câu chọn hai (13, 40) phải đúng cả hai lựa chọn
- **Điểm đỗ**: 26/40; mục tiêu trước khi đăng ký thi là ≥ 32/40
- **Chương dưới 70 %**: đưa vào buổi ôn tiếp theo, ghi câu sai vào [sổ tay lỗi sai](../so-tay-loi-sai.md)
- **Ghi điểm**: bảng "Thi thử" trong [tiến độ](../tien-do.md)

## Bảng đáp án

| Câu | Đáp án | LO | K |
|---|---|---|---|
| 1 | c | FL-1.1.2 | K2 |
| 2 | b | FL-1.2.1 | K2 |
| 3 | c | FL-1.2.2 | K1 |
| 4 | b | FL-1.2.3 | K2 |
| 5 | d | FL-1.3.1 | K2 |
| 6 | a | FL-1.4.3 | K2 |
| 7 | b | FL-1.5.1 | K2 |
| 8 | d | FL-1.5.2 | K1 |
| 9 | a | FL-2.1.1 | K2 |
| 10 | c | FL-2.1.2 | K1 |
| 11 | d | FL-2.1.3 | K1 |
| 12 | b | FL-2.1.6 | K2 |
| 13 | b, e | FL-2.2.2 | K2 |
| 14 | c | FL-2.3.1 | K2 |
| 15 | a | FL-3.1.1 | K1 |
| 16 | d | FL-3.1.2 | K2 |
| 17 | b | FL-3.2.2 | K2 |
| 18 | a | FL-3.2.3 | K1 |
| 19 | c | FL-4.1.1 | K2 |
| 20 | b | FL-4.2.1 | K3 |
| 21 | a | FL-4.2.2 | K3 |
| 22 | d | FL-4.2.3 | K3 |
| 23 | c | FL-4.2.4 | K3 |
| 24 | b | FL-4.3.1 | K2 |
| 25 | d | FL-4.3.3 | K2 |
| 26 | a | FL-4.4.1 | K2 |
| 27 | c | FL-4.4.3 | K2 |
| 28 | a | FL-4.5.1 | K2 |
| 29 | b | FL-4.5.3 | K3 |
| 30 | c | FL-5.1.1 | K2 |
| 31 | a | FL-5.1.2 | K1 |
| 32 | d | FL-5.1.4 | K3 |
| 33 | d | FL-5.1.5 | K3 |
| 34 | d | FL-5.1.7 | K2 |
| 35 | a | FL-5.2.3 | K2 |
| 36 | b | FL-5.2.4 | K2 |
| 37 | c | FL-5.3.3 | K2 |
| 38 | a | FL-5.5.1 | K3 |
| 39 | c | FL-6.1.1 | K2 |
| 40 | a, d | FL-6.2.1 | K1 |

## Bảng chấm theo chương

| Chương | Câu | Số câu | K1 / K2 / K3 | Điểm của bạn | Ngưỡng 70 % |
|---|---|---|---|---|---|
| 1 Fundamentals of Testing | 1–8 | 8 | 2 / 6 / 0 | | 6 |
| 2 Testing Throughout the SDLC | 9–14 | 6 | 2 / 4 / 0 | | 5 |
| 3 Static Testing | 15–18 | 4 | 2 / 2 / 0 | | 3 |
| 4 Test Analysis and Design | 19–29 | 11 | 0 / 6 / 5 | | 8 |
| 5 Managing the Test Activities | 30–38 | 9 | 1 / 5 / 3 | | 7 |
| 6 Test Tools | 39–40 | 2 | 1 / 1 / 0 | | 2 |
| **Tổng** | 1–40 | **40** | 8 / 24 / 8 | | đỗ: 26 |

Câu K3 (bài tính, áp dụng): 20, 21, 22, 23, 29, 32, 33, 38. Sai từ 2 câu K3 trở lên thì làm lại dạng bài đó trước khi thi đề tiếp.

## Lời giải chương 1

**Câu 1: c**

- **Đúng (c)**: tìm vị trí defect (diagnosis) và sửa code là debugging, một hoạt động tách biệt với testing; chạy lại đúng test đã fail sau khi sửa là confirmation testing (mục 1.1.2, 2.2.3).
- **a sai**: test analysis phân tích test basis để xác định test condition, không phải tìm dòng code sai.
- **b sai**: syllabus nói testing và debugging là hai hoạt động riêng; testing không bao gồm sửa defect.
- **d sai**: chạy lại test sau khi sửa là confirmation testing, thuộc testing, không phải debugging.
- **Mẹo**: debugging = reproduce, diagnose, fix; sau đó testing quay lại với confirmation testing và regression testing.

**Câu 2: b**

- **Đúng (b)**: testing là cách phát hiện defect hiệu quả về chi phí, và đóng góp của testing không giới hạn ở test team: bất kỳ stakeholder nào cũng dùng được kỹ năng test (mục 1.2, 1.2.1); defect tìm sớm rồi được sửa bằng debugging.
- **a sai**: không test technique nào "guarantee" mọi kết quả đúng (nguyên tắc 1).
- **c sai**: sửa defect là debugging, không phải testing; testing chỉ gián tiếp góp phần nâng chất lượng.
- **d sai**: testing là đại diện gián tiếp cho người dùng, nhưng không làm acceptance testing với người dùng trở nên thừa.

**Câu 3: c**

- **Đúng (c)**: test result được dùng ở cả testing và QA: trong testing để sửa defect, trong QA để phản hồi về mức độ hiệu quả của quy trình phát triển và quy trình test (mục 1.2.2).
- **a sai**: tìm và sửa defect từ kết quả test là cách testing (QC) dùng test result, không phải QA.
- **b sai**: chọn failure nào cần tái hiện trước là việc của testing và debugging, hướng sản phẩm.
- **d sai**: testing không chứng minh được sản phẩm đáp ứng mọi requirement, và đây cũng không phải cách QA dùng test result.
- **Mẹo**: QC hướng sản phẩm, khắc phục (test result → sửa defect); QA hướng quy trình, phòng ngừa (test result → phản hồi về quy trình).

**Câu 4: b**

- **Đúng (b)**: syllabus nói error và defect không phải nguyên nhân duy nhất gây failure; điều kiện môi trường như bức xạ, trường điện từ có thể gây defect trong firmware và dẫn tới failure (mục 1.2.3).
- **a sai**: nhịp tim vô lý là hành vi sai quan sát được khi hệ thống chạy, tức là failure, dù không do con người.
- **c sai**: tình huống cho thấy nguyên nhân là môi trường; không phải mọi failure đều bắt nguồn từ error của con người.
- **d sai**: nhịp tim vô lý là failure (kết quả quan sát được), không phải defect; trường điện từ là điều kiện môi trường, không phải error (error là hành động sai của con người).

**Câu 5: d**

- **Đúng (d)**: testing is context dependent: không có một cách tiếp cận test áp dụng chung cho mọi trường hợp; hệ thống an toàn (báo cháy) và module đặt ghế khác nhau về rủi ro, quy định, mức độ nghiêm ngặt cần có (mục 1.3).
- **a sai**: absence-of-defects fallacy nói về việc sửa hết defect vẫn có thể không đáp ứng nhu cầu người dùng; không giải thích việc chép nguyên cách tiếp cận của hệ thống khác.
- **b sai**: tests wear out nói về việc lặp lại cùng test trên cùng hệ thống; đề hỏi về test approach, không phải chạy lại test cũ.
- **c sai**: early testing nói về việc test sớm để giảm chi phí; không liên quan tới việc chọn cách tiếp cận theo bối cảnh.
- **Mẹo**: "dùng lại nguyên cách test của dự án / lĩnh vực khác" → testing is context dependent.

**Câu 6: a**

- **Đúng (a)**: 1C, 2D, 3A, 4B (mục 1.4.3).
- **1 → C**: test condition đã ưu tiên (ví dụ acceptance criteria) là sản phẩm của test analysis.
- **2 → D**: test execution schedule là sản phẩm của test implementation.
- **3 → A**: risk register là sản phẩm của test planning (thường nằm trong test plan).
- **4 → B**: tài liệu control directive là sản phẩm của test monitoring and test control.
- **Bẫy**: "test schedule" (planning) khác "test execution schedule" (implementation); "information about risks" là đầu ra của monitoring and control, nhưng risk register thuộc planning.

**Câu 7: b**

- **Đúng (b)**: hiểu nghiệp vụ cấp phép và nói chuyện với nhân viên bằng ngôn ngữ của họ là domain knowledge, theo syllabus để hiểu và giao tiếp với người dùng cuối, đại diện nghiệp vụ (mục 1.5.1).
- **a sai**: analytical thinking, creativity nhằm tăng effectiveness; tình huống nhấn vào kinh nghiệm nghiệp vụ, không phải cách phân tích.
- **c sai**: technical knowledge (ví dụ dùng tool phù hợp) nhằm tăng efficiency.
- **d sai**: testing knowledge là dùng test technique; tình huống không nhắc tới kỹ thuật test nào.
- **Mẹo**: technical knowledge → efficiency; testing knowledge, analytical thinking → effectiveness; domain knowledge → hiểu và giao tiếp với người dùng cuối.

**Câu 8: d**

- **Đúng (d)**: trong whole team approach, bất kỳ thành viên nào có kiến thức và kỹ năng cần thiết đều có thể làm bất kỳ việc gì, và mọi người cùng chịu trách nhiệm về chất lượng (mục 1.5.2).
- **a sai**: mọi người trong đội đều chịu trách nhiệm về chất lượng, kể cả tester.
- **b sai**: whole team approach cho tester ngồi chung với đội; mức độc lập cao là đặc điểm của đội test riêng (mục 1.5.3).
- **c sai**: tester cộng tác với business representative để giúp họ tạo acceptance test phù hợp, không chỉ chạy test.

## Lời giải chương 2

**Câu 9: a**

- **Đúng (a)**: Agile giả định thay đổi có thể xảy ra suốt dự án, nên ưu tiên tài liệu work product nhẹ (lightweight) (mục 2.1.1).
- **b sai**: Agile ưu tiên test automation rộng, nhưng manual testing vẫn có, phần lớn dùng experience-based test technique.
- **c sai**: mỗi iteration giao increment chạy được, nên dynamic testing làm trong mọi iteration.
- **d sai**: ngược lại, Agile ưu tiên test automation rộng để regression testing dễ hơn.

**Câu 10: c**

- **Đúng (c)**: test analysis và test design cho một test level bắt đầu trong giai đoạn phát triển tương ứng để testing tuân theo nguyên tắc early testing (mục 2.1.2).
- **a sai**: "comprehensive while avoiding redundancy" là mục đích của thực hành mỗi test level có test objective riêng.
- **b sai**: dynamic testing cần code chạy được; ở đây mới làm analysis và design.
- **d sai**: thực hành này không trao cho tester quyền phê duyệt work product.
- **Mẹo**: thuộc 4 thực hành kèm lý do: corresponding test activity → quality control; objective riêng → tránh trùng lặp; analysis và design sớm → early testing; review bản nháp → shift left.

**Câu 11: d**

- **Đúng (d)**: với cả TDD, ATDD, BDD, test có thể được giữ lại thành test tự động để bảo đảm chất lượng code khi sửa đổi, refactor về sau (mục 2.1.3).
- **a sai**: test không bị bỏ đi sau khi code pass.
- **b sai**: BDD còn yêu cầu test được chuyển thành test chạy tự động; test-first không chỉ chạy tay.
- **c sai**: test được giữ lại chính là một phần của bộ regression, không thay thế regression testing.

**Câu 12: b**

- **Đúng (b)**: kết quả retrospective cần được ghi lại và thường là một phần của test completion report (mục 2.1.6).
- **a sai**: người tham gia gồm cả developer, architect, product owner, business analyst, không chỉ tester.
- **c sai**: retrospective bàn điều gì làm tốt, điều gì cần cải tiến và cách áp dụng; không phải danh sách defect.
- **d sai**: retrospective là cơ chế cải tiến liên tục, vẫn cần dù đạt exit criteria.

**Câu 13: b, e**

- **Đúng (b)**: nhiều non-functional test lấy từ functional test, dùng cùng test nhưng kiểm thêm ràng buộc phi chức năng khi thực hiện chức năng, ví dụ thời gian phản hồi (mục 2.2.2).
- **Đúng (e)**: mục tiêu chính của functional testing là kiểm functional completeness, functional correctness và functional appropriateness.
- **a sai**: cả bốn test type áp dụng được ở mọi test level; white-box còn dựa trên kiến trúc, work flow, data flow.
- **c sai**: lấy test từ cấu trúc bên trong (work flow, data flow) là white-box testing.
- **d sai**: syllabus khuyến khích non-functional testing bắt đầu sớm khi có thể (review, component testing); phát hiện defect phi chức năng muộn là mối đe dọa lớn.

**Câu 14: c**

- **Đúng (c)**: test thay đổi trên hệ thống đang vận hành gồm đánh giá thay đổi được triển khai thành công và kiểm tra regression ở phần không đổi (thường là phần lớn hệ thống) (mục 2.3).
- **a sai**: bỏ qua regression ở phần không đổi.
- **b sai**: planned enhancement (release-based) cũng là trigger của maintenance testing, không chỉ hot fix.
- **d sai**: phạm vi maintenance testing phụ thuộc mức rủi ro, kích thước hệ thống và kích thước thay đổi, không mặc định chạy lại toàn bộ test cũ.

## Lời giải chương 3

**Câu 15: a**

- **Đúng (a)**: static analysis cần work product có cấu trúc để kiểm, ví dụ model, code hoặc văn bản có cú pháp hình thức (mục 3.1.1).
- **b, c sai**: biên bản họp và test charter viết tự do review được, nhưng không có cú pháp hình thức để tool phân tích.
- **d sai**: code chạy được của bên thứ ba bị cấm phân tích vì lý do pháp lý là ví dụ work product không phù hợp cho static testing.
- **Bẫy**: "review được" (mọi thứ đọc hiểu được) khác "static analysis được" (cần cấu trúc hình thức).

**Câu 16: d**

- **Đúng (d)**: static testing sớm tạo hiểu biết chung giữa các stakeholder và cải thiện giao tiếp, vì vậy syllabus khuyên mời nhiều loại stakeholder (mục 3.1.2).
- **a sai**: không có cách nào bảo đảm tìm hết defect.
- **b sai**: static testing bổ sung chứ không thay thế dynamic testing hay acceptance testing.
- **c sai**: không có quy định mọi stakeholder phải phê duyệt từng defect report.

**Câu 17: b**

- **Đúng (b)**: ở fixing and reporting, mỗi defect có defect report để theo dõi việc sửa; khi đạt exit criteria thì work product được chấp nhận, kết quả review được báo cáo (mục 3.2.2).
- **a sai**: review initiation diễn ra trước khi review: bảo đảm người tham gia có work product, hiểu vai trò, nhận đủ tài liệu.
- **c sai**: individual review là lúc từng reviewer tự review, ghi anomaly.
- **d sai**: communication and analysis là buổi họp phân tích, thảo luận anomaly, quyết định trạng thái, người phụ trách và mức chất lượng; tình huống diễn ra sau buổi họp đó.
- **Mẹo**: "defect report, exit criteria reached, work product accepted, results reported" → fixing and reporting; "decide status, ownership, quality level" → communication and analysis.

**Câu 18: a**

- **Đúng (a)**: moderator (facilitator) bảo đảm buổi họp review hiệu quả: hòa giải, quản lý thời gian, giữ môi trường an toàn để mọi người nói thẳng (mục 3.2.3).
- **b sai**: review leader chịu trách nhiệm chung: chọn người tham gia, tổ chức khi nào, ở đâu.
- **c sai**: scribe tổng hợp anomaly và ghi thông tin review.
- **d sai**: manager quyết định review gì và cấp nguồn lực.

## Lời giải chương 4

**Câu 19: c**

- **Đúng (c)**: thiết kế test từ quy tắc giảm giá được mô tả trong chính sách giá (đặc tả hành vi, không xét cấu trúc bên trong) là black-box (mục 4.1).
- **a sai**: dựa trên nhánh của hàm là white-box (branch testing).
- **b sai**: dựa trên danh sách failure từng gặp ở ứng dụng tương tự là experience-based (error guessing).
- **d sai**: phiên có giới hạn thời gian theo test charter là exploratory testing, thuộc experience-based.

**Câu 20: b**

- **Phân vùng** (mục 4.2.1): P1 dưới 30 (lỗi thấp), P2 30–99, P3 100–139, P4 140–179, P5 180–220, P6 trên 220 (lỗi cao). Tổng 6 phân vùng, kể cả 2 phân vùng invalid.
- **Đã phủ**: 25 → P1; 99 → P2; 100 → P3; 150 và 179 → P4. Phủ 4 phân vùng.
- **Đúng (b)**: 4 / 6 = 67 %.
- **a sai**: 50 % = 3/6, đếm thiếu một phân vùng (thường do nhầm 99 và 100 cùng phân vùng).
- **c sai**: 83 % = 5/6, đếm 5 giá trị thành 5 phân vùng; 150 và 179 cùng P4.
- **d sai**: chưa có giá trị nào trong P5 và P6.
- **Mẹo**: EP coverage đếm phân vùng được chạm tới, không đếm số test; hai giá trị cùng phân vùng chỉ tính một.

**Câu 21: a**

- **Phân vùng**: dưới 250 (không cần giấy phép), 250–800, 801–1200, trên 1200 (không cho phép).
- **Coverage item 2-value BVA** (mục 4.2.2): 249, 250, 800, 801, 1200, 1201, tổng 6.
- **Đã có**: 250, 800, 1201. Còn thiếu 249, 801, 1200.
- **Đúng (a)**: 249, 801, 1200 đủ 3 item còn thiếu.
- **b sai**: 799 và 1199 là hàng xóm phía trong (3-value), không phải item 2-value; thiếu 1200.
- **c sai**: 251 không phải item 2-value; thiếu 249.
- **d sai**: 802 không phải item; thiếu 801.
- **Mẹo**: 2-value BVA chỉ lấy biên và hàng xóm ở phân vùng kề; giá trị phía trong (251, 799, 802, 1199) chỉ xuất hiện ở 3-value.

**Câu 22: d**

- **Đối chiếu từng test với rule** (mục 4.2.3):
  - a: thành viên, ≥ 4 ghế → R1 (C3 là "–"): 20 %, có bắp rang; khớp.
  - b: thành viên, 2 ghế, cuối tuần → R3: 0 %, có bắp rang; khớp.
  - c: không thành viên, 6 ghế, ngày thường → R4: 10 %, không bắp rang; khớp.
  - d: không thành viên, 4 ghế, cuối tuần → R5: 0 %, nhưng test ghi 10 %; sai.
- **Đúng (d)**: kết quả mong đợi sai.
- **Bẫy**: "4 or more" nên 4 ghế là T; R4 và R5 chỉ khác nhau ở C3 (ngày thường hay cuối tuần).
- **Mẹo**: với câu "expected result sai", xác định rule cho từng lựa chọn rồi so cả hai action (giảm giá và bắp rang).

**Câu 23: c**

- **Valid transition** (mục 4.2.4): T1 Available → Held (select), T2 Held → Held (changeSeat), T3 Held → Available (timeout), T4 Held → Booked (pay), T5 Booked → Available (cancel), T6 Booked → CheckedIn (scanTicket). Tổng 6.
- **TC1 phủ**: T1, T4, T6. **TC2 phủ**: T1, T2, T3.
- **Đúng (c)**: phủ T1, T2, T3, T4, T6 = 5/6 ≈ 83 %; thiếu T5 (cancel).
- **b sai**: 67 % = 4/6, quên tính self-transition changeSeat.
- **d sai**: chưa có test nào chạy cancel.
- **Bẫy**: mũi tên quay về chính trạng thái (Held → Held) vẫn là một valid transition.

**Câu 24: b**

- **Đúng (b)**: 100 % statement coverage nghĩa là mọi statement đã chạy ít nhất một lần, nhưng chạy statement không bảo đảm phát hiện mọi defect; defect phụ thuộc dữ liệu như chia cho 0 chỉ fail với giá trị cụ thể (mục 4.3.1).
- **a sai**: statement coverage không bảo đảm mọi defect gây failure.
- **c sai**: statement testing có coverage item là executable statement, gồm cả phép tính.
- **d sai**: statement chia vẫn được chạy (với distance khác 0); defect chỉ lộ khi dữ liệu bằng 0.

**Câu 25: d**

- **Đúng (d)**: điểm yếu của white-box: nếu phần mềm không cài đặt một requirement, white-box có thể không phát hiện defect bỏ sót (defect of omission), vì test lấy từ code có thật (mục 4.3.3).
- **a sai**: branch coverage chỉ phủ các nhánh đang có trong code; chức năng không được viết thì không có nhánh nào.
- **b sai**: static analysis kiểm code hiện có theo quy tắc; nó không biết requirement nhắc thư bị thiếu.
- **c sai**: xem xét toàn bộ implementation là điểm mạnh khi spec mơ hồ, nhưng không giúp tìm chức năng bị bỏ sót.

**Câu 26: a**

- **Đúng (a)**: error guessing dựa trên kiến thức của tester về cách ứng dụng chạy trong quá khứ và loại error developer hay mắc (mục 4.4.1).
- **b sai**: exploratory testing là thiết kế, chạy, đánh giá test đồng thời trong khi học về test object; ở đây tester thiết kế test từ hiểu biết có sẵn về lỗi cũ.
- **c sai**: không có checklist nào được dùng.
- **d sai**: thiết kế test không xuất phát từ state model.

**Câu 27: c**

- **Đúng (c)**: checklist không nên chứa item kiểm được tự động; kiểm HTML bằng validator tự động là việc của tool, không phải item cho tester (mục 4.4.3).
- **a, b, d sai**: đây là các câu hỏi kiểm được riêng lẻ và trực tiếp về thông báo lỗi, khả năng sửa dữ liệu, hiển thị file, phù hợp với checklist.
- **Mẹo**: loại khỏi checklist: item kiểm tự động được, item là entry / exit criteria, item quá chung chung.

**Câu 28: a**

- **Đúng (a)**: nếu stakeholder không biết test user story thế nào, có thể story chưa đủ rõ, không phản ánh giá trị với họ, hoặc họ chỉ cần được giúp về cách test (mục 4.5.1).
- **b sai**: user story viết cộng tác từ ba góc nhìn business, development, testing; story phải testable (INVEST).
- **c sai**: tách task kỹ thuật không giải quyết việc story chưa rõ.
- **d sai**: "Negotiable" trong INVEST nghĩa là story còn thương lượng được, không phải lý do loại bỏ.

**Câu 29: b** (cùng dạng với đề mẫu C câu 29)

- **Đúng (b)**: test này nhắm đúng AC3: chỉ 15 km có GPS được tính, dưới 20 km nên không có huy hiệu; nếu tính cả 10 km treadmill sẽ thành 25 km và có Bronze (mục 4.5.3).
- **a sai**: chỉ kiểm AC2; toàn bộ quãng đường có GPS nên không kiểm AC3.
- **c sai**: có liên quan AC3 nhưng kết quả mong đợi sai; quãng đường không GPS không được tính, nên không có huy hiệu.
- **d sai**: kiểm biên của AC1, không liên quan AC3.
- **Mẹo**: câu "test AC nào" cần hai điều: test thực sự chạm tới AC đó và kết quả mong đợi đúng với mọi AC.

## Lời giải chương 5

**Câu 30: c**

- **Đúng (c)**: một mục đích của test plan là chứng minh testing tuân theo test policy và test strategy, hoặc giải thích vì sao lệch khỏi chúng; "deviations from the test policy and test strategy" nằm trong test approach của test plan (mục 5.1.1).
- **a sai**: test plan được phép lệch khỏi strategy, miễn là giải thích.
- **b sai**: quyết định phải nằm trong kế hoạch trước khi test, không chỉ ghi lại sau cùng.
- **d sai**: bỏ một test level mà không giải thích làm stakeholder hiểu sai phạm vi test.

**Câu 31: a**

- **Đúng (a)**: ở release planning, tester viết user story và acceptance criteria testable, tham gia phân tích project risk và quality risk, ước lượng effort theo user story, xác định test approach và lập kế hoạch test cho release (mục 5.1.2).
- **b, c, d sai**: chia story thành task test, xác định testability của story trong iteration backlog, ước lượng effort cho từng task test là việc ở iteration planning.

**Câu 32: d**

- **Kỹ thuật**: extrapolation (mục 5.1.4); đề cho mô hình: trung bình effort thực tế của 3 iteration gần nhất.
- **Tính**: iteration 3, 4, 5 thực tế là 33, 30, 39; (33 + 30 + 39) / 3 = 102 / 3 = 34.
- **Đúng (d)**: 34 person-days.
- **a sai**: 30.3 là trung bình thực tế của iteration 2, 3, 4 (chọn sai cửa sổ).
- **b sai**: 33 là trung bình effort ước lượng của iteration 3, 4, 5 (dùng nhầm cột).
- **c sai**: 33.2 là trung bình thực tế của cả 5 iteration.

**Câu 33: d**

- **Quy tắc** (mục 5.1.5): chạy theo priority của requirement, nhưng test priority cao phụ thuộc test priority thấp thì test bị phụ thuộc chạy trước.
- **Lập luận**: TC2 (High) cần TC1, TC1 cần TC4 → TC4, TC1, TC2. Tiếp theo TC6 (High, cần TC2 đã xong) → thứ tư. Sau đó TC5 (Medium), TC3 (Low).
- **Thứ tự đầy đủ**: TC4, TC1, TC2, TC6, TC5, TC3.
- **Đúng (d)**: TC6.
- **a sai**: TC2 chạy thứ ba.
- **b sai**: TC3 (Low) chạy cuối.
- **c sai**: TC5 đứng thứ tư nếu chỉ xếp theo priority mà bỏ qua phụ thuộc (High: TC2, TC6; Medium: TC1, TC5).

**Câu 34: d**

- **Đúng (d)**: Q2 (business facing, support the team) gồm functional test, example, user story test, user experience prototype, API test, simulation (mục 5.1.7); prototype dùng để kiểm đội đã hiểu đúng requirement, tức hỗ trợ đội.
- **a sai**: Q1 gồm component test và component integration test; làm sớm không đủ để xếp vào Q1.
- **b sai**: Q3 gồm exploratory testing, usability testing, user acceptance testing, đánh giá sản phẩm đã có; ở đây mới là prototype để hiểu requirement.
- **c sai**: Q4 gồm smoke test và non-functional test (trừ usability), hướng công nghệ.
- **Bẫy**: có người nghiệp vụ tham gia dễ khiến chọn Q3; syllabus đặt user experience prototype ở Q2.

**Câu 35: a**

- **Đúng (a)**: kết quả phân tích product risk dùng để chọn test technique và mức coverage cần đạt, tức test kỹ hơn ở rủi ro cao, nhẹ hơn ở rủi ro thấp (mục 5.2.3).
- **b sai**: risk-based testing cố ý phân bổ công sức khác nhau theo risk level.
- **c sai**: ưu tiên phải nhằm tìm defect nghiêm trọng càng sớm càng tốt, tức test rủi ro cao trước.
- **d sai**: product risk analysis nên bắt đầu sớm trong SDLC.

**Câu 36: b**

- **Đúng (b)**: product risk control gồm risk mitigation và risk monitoring; risk monitoring nhằm bảo đảm biện pháp mitigation có hiệu quả, thu thêm thông tin để cải thiện đánh giá và phát hiện rủi ro mới (mục 5.2.4).
- **a sai**: chạy test (kể cả regression) là risk mitigation by testing.
- **c sai**: ước lượng likelihood và impact là risk assessment, thuộc risk analysis.
- **d sai**: thỏa thuận để nhà cung cấp thanh toán chịu hậu quả là risk transfer.

**Câu 37: c**

- **Đúng (c)**: cách truyền đạt test status phụ thuộc mối quan tâm của từng stakeholder; các nhóm khác nhau quan tâm thông tin khác nhau nên cần điều chỉnh: dashboard, trao đổi trực tiếp cho đội; tóm tắt trạng thái và rủi ro cho hội đồng thành phố (mục 5.3.3).
- **a sai**: một báo cáo chi tiết cho mọi người bỏ qua nhu cầu khác nhau của người nhận.
- **b sai**: verbal communication là một lựa chọn hợp lệ trong syllabus.
- **d sai**: test log thô không phải thông tin phù hợp cho cấp quyết định.

**Câu 38: a**

- **Đúng (a)**: severity là mức tác động của defect lên lợi ích của stakeholder hoặc requirement (mục 5.5); hai khách cùng có vé một ghế là tác động lớn, không thể đánh "Low" chỉ vì sửa dễ hay ít xảy ra.
- **b sai**: severity và priority là hai trường độc lập; không có quy tắc chúng phải bằng nhau.
- **c sai**: defect report cần cả expected result và actual result.
- **d sai**: tiêu đề tóm tắt anomaly quan sát được; nguyên nhân do developer xác định khi debugging.

## Lời giải chương 6

**Câu 39: c**

- **Đúng (c)**: non-functional testing tools giúp thực hiện non-functional test khó hoặc không thể làm bằng tay, như mô phỏng 50.000 thiết bị đồng bộ cùng lúc (mục 6.1).
- **a sai**: test execution and coverage tools chạy test tự động và đo coverage; mục tiêu ở đây là tải lớn.
- **b sai**: DevOps tools hỗ trợ delivery pipeline, build tự động, CI/CD.
- **d sai**: tools supporting scalability and deployment standardization là máy ảo, container để dựng môi trường; từ "50,000" dễ gợi chữ scalability nhưng tool này tạo tải, không dựng môi trường.

**Câu 40: a, d**

- **Đúng (a)**: kỳ vọng không thực tế về chức năng và độ dễ dùng của tool là rủi ro (mục 6.2).
- **Đúng (d)**: dùng phần mềm open-source có thể bị bỏ dở, không còn cập nhật, là rủi ro.
- **b, c, e sai**: đánh giá khách quan hơn (coverage), giảm thời gian chạy test để phản hồi nhanh, giảm lỗi đơn giản của con người nhờ nhất quán đều là lợi ích.
