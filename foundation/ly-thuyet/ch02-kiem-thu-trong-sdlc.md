# Chương 2. Testing Throughout the SDLC (Kiểm thử trong vòng đời phát triển)

Lý thuyết chương 2 theo syllabus CTFL v4.0.1: testing trong các mô hình SDLC, test-first, DevOps, shift left, retrospective, test level, test type và maintenance testing.

- **Số câu trong đề**: 6 (K1 2 · K2 4 · K3 0) theo Exam Structure Tables v1.21
- **Thời lượng học theo syllabus**: 130 phút
- **Learning objective**: FL-2.1.1 → FL-2.3.1 (10 LO)
- **Nguồn**: syllabus v4.0.1 chương 2; đề mẫu A–D (bản 40 câu và câu bổ sung A7–A10 của bộ A)

## Thuật ngữ cần thuộc

Nghĩa ngắn là diễn giải theo syllabus mục 2.1–2.3, không phải định nghĩa nguyên văn của glossary.

| Thuật ngữ | Nghĩa ngắn | Ghi chú phân biệt |
|---|---|---|
| SDLC model | Mô tả trừu tượng cách các giai đoạn, hoạt động phát triển liên hệ với nhau | Sequential, iterative, incremental (2.1) |
| sequential model | Các giai đoạn nối tiếp, vd waterfall, V-model | Dynamic testing thường đến muộn |
| iterative model | Lặp nhiều vòng, vd spiral, prototyping | Mỗi vòng có thể test đủ mọi level |
| incremental model | Giao từng phần tăng dần, vd Unified Process | Cần regression nhiều |
| TDD | Viết test (mức code) trước, code sau, rồi refactor | Test-first (2.1.3) |
| ATDD | Viết test từ acceptance criteria trong lúc thiết kế hệ thống | Test-first (2.1.3) |
| BDD | Mô tả hành vi mong muốn bằng ngôn ngữ tự nhiên, thường Given/When/Then | Test-first (2.1.3) |
| DevOps | Cách tổ chức để dev (gồm test) và operations cùng làm việc vì mục tiêu chung | Đi kèm CI/CD (2.1.4) |
| shift left | Làm testing sớm hơn trong SDLC | Không có nghĩa bỏ test muộn (2.1.5) |
| retrospective | Buổi họp nhìn lại để cải tiến quy trình | Kết quả thường nằm trong test completion report (2.1.6) |
| test level | Nhóm hoạt động test được tổ chức, quản lý cùng nhau, gắn với một giai đoạn phát triển | 5 level (2.2.1) |
| test type | Nhóm hoạt động test gắn với đặc tính chất lượng cụ thể | 4 type, áp dụng ở mọi level (2.2.2) |
| component testing | Test component riêng lẻ (unit testing) | Thường do developer |
| component integration testing | Test giao tiếp, tương tác giữa các component (unit integration testing) | Phụ thuộc chiến lược tích hợp |
| system testing | Test hành vi, năng lực của toàn hệ thống | Thường có đội test độc lập |
| system integration testing | Test giao tiếp giữa hệ thống với hệ thống khác, dịch vụ ngoài | Cần môi trường giống vận hành |
| acceptance testing | Validate, chứng minh sẵn sàng triển khai | Lý tưởng do người dùng dự kiến làm |
| functional testing | Test "cái gì" hệ thống phải làm | Completeness, correctness, appropriateness |
| non-functional testing | Test "hệ thống chạy tốt đến đâu" | Theo ISO/IEC 25010 |
| black-box testing | Test dựa trên đặc tả, không dựa vào cấu trúc bên trong | Specification-based |
| white-box testing | Test dựa trên cấu trúc bên trong (code, kiến trúc, luồng) | Structure-based |
| confirmation testing | Xác nhận defect gốc đã được sửa | Chạy lại test từng fail |
| regression testing | Xác nhận thay đổi không gây hậu quả xấu | Ứng viên số một cho automation |
| impact analysis | Phân tích phần nào của phần mềm có thể bị ảnh hưởng bởi thay đổi | Dùng để chọn phạm vi regression |
| maintenance testing | Test thay đổi trên hệ thống đang vận hành | 3 nhóm trigger (2.3) |

### FL-2.1.1 (K2) Explain the impact of the chosen software development lifecycle on testing — SDLC ảnh hưởng tới testing

**Lý thuyết** (theo syllabus mục 2.1 và 2.1.1)

- SDLC model mô tả quan hệ logic và thời gian giữa các giai đoạn, hoạt động phát triển:
  - sequential: waterfall, V-model;
  - iterative: spiral, prototyping;
  - incremental: Unified Process.
- Một số hoạt động được mô tả chi tiết hơn bằng phương pháp và Agile practice: ATDD, BDD, DDD, XP, FDD, Kanban, Lean IT, Scrum, TDD.
- Testing phải thích nghi với SDLC; lựa chọn SDLC ảnh hưởng tới:
  - scope và thời điểm của hoạt động test (test level, test type);
  - mức chi tiết của tài liệu test;
  - lựa chọn test technique và test approach;
  - mức độ test automation;
  - vai trò và trách nhiệm của tester.
- Sequential: giai đoạn đầu tester tham gia review requirement, test analysis, test design; code chạy được có muộn nên dynamic testing thường không làm sớm được.
- Iterative, incremental: mỗi vòng giao prototype hoặc increment chạy được, nên mỗi vòng có thể làm cả static và dynamic testing ở mọi test level; giao thường xuyên đòi hỏi phản hồi nhanh và regression testing nhiều.
- Agile: chấp nhận thay đổi suốt dự án, nên ưu tiên tài liệu nhẹ và automation nhiều để dễ regression; test thủ công chủ yếu dùng experience-based technique (ít cần analysis, design trước).

**Giải thích và ví dụ**

- Dự án V-model làm phần mềm cho nhà máy: tháng 1–3 tester review spec, viết test case; tháng 6 mới có build để chạy test.
- Đội Scrum sprint 2 tuần: tuần nào cũng có build mới, tester vừa review story mới vừa chạy test và regression tự động trên CI.

**Đề hay cho**

- Đề mẫu B câu 9: chọn phát biểu đúng về SDLC đã chọn; phương án đúng: mô hình tuần tự thì dynamic testing thường dồn về cuối; bẫy: automation system test thay thế regression, iterative thì dev test component thủ công, incremental thì static ở increment đầu, dynamic ở increment sau.
- Đề mẫu A câu bổ sung A7: nhóm theo V-model, chọn HAI hoạt động làm được ở giai đoạn đầu (static testing, test planning).
- Từ khóa: "sequential", "iterative", "incremental", "agile", "early phases".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Dự án outsource theo hợp đồng cố định thường gần waterfall: test plan, test case chi tiết, có giai đoạn SIT, UAT rõ ràng.
- Dự án sản phẩm theo Scrum: test case ngắn gọn, checklist, exploratory, automation chạy mỗi lần merge.

**Thực tế hay gặp**

- Dự án gọi là Agile nhưng tester chỉ nhận build vào cuối sprint, thực chất là "waterfall thu nhỏ", dồn hết test vào 2 ngày cuối.

**Lưu ý khi thi**

- Sequential: đầu dự án làm static testing và chuẩn bị (planning, analysis, design); dynamic testing muộn (mục 2.1.1, giải thích đề mẫu A câu bổ sung A7).
- Iterative / incremental: mỗi increment có cả static và dynamic ở mọi level; phương án tách "static trước, dynamic sau" theo increment là sai (giải thích đề mẫu B câu 9).
- Automation không thay thế regression testing; automation là cách làm regression (giải thích đề mẫu B câu 9).
- Acceptance test execution và maintenance testing không làm được ở giai đoạn đầu vì chưa có sản phẩm chạy được (giải thích đề mẫu A câu bổ sung A7).

### FL-2.1.2 (K1) Recall good testing practices that apply to all software development lifecycles — Thực hành tốt cho mọi SDLC

**Lý thuyết** (theo syllabus mục 2.1.2)

- 4 thực hành tốt, đúng với mọi SDLC (diễn giải):
  - mỗi hoạt động phát triển có một hoạt động test tương ứng, để mọi hoạt động phát triển đều được quality control;
  - mỗi test level có test objective riêng, khác nhau, để test đủ rộng mà không trùng lặp;
  - test analysis và test design cho một test level bắt đầu ngay trong giai đoạn phát triển tương ứng (theo nguyên tắc early testing);
  - tester tham gia review work product ngay khi có bản nháp (hỗ trợ shift left).

**Giải thích và ví dụ**

- Khi BA viết requirement: tester review (test activity tương ứng) và bắt đầu analysis cho acceptance test.
- Khi architect thiết kế giao tiếp giữa các service: bắt đầu analysis, design cho integration test.
- Unit test nhắm logic từng hàm, system test nhắm luồng end-to-end: mục tiêu khác nhau, tránh test trùng.

**Đề hay cho**

- Đề mẫu A câu 9: cho quy tắc "mỗi hoạt động SDLC có hoạt động test tương ứng", hỏi đúng với mô hình nào (mọi mô hình: sequential, incremental, iterative).
- Đề mẫu B câu 10: chọn thực hành tốt về thời điểm review (ngay khi có bản nháp); bẫy: review ở giai đoạn sau, review sau khi công bố, review trước analysis.
- Đề mẫu C câu 9: chọn thực hành tốt; phương án đúng: mỗi hoạt động phát triển có hoạt động test tương ứng; bẫy là các câu đảo chiều hoặc đổi đối tượng ("mỗi test level có development level tương ứng", "mỗi hoạt động test có hoạt động người dùng tương ứng").
- Đề mẫu D câu 9: chọn thực hành tốt (mỗi test level có test objective riêng, khác nhau); bẫy: implementation và execution bắt đầu trong giai đoạn phát triển tương ứng, design bắt đầu khi có bản nháp.
- Có mặt ở cả 4 đề mẫu; dạng câu gần như cố định: "good testing practice that applies to all SDLCs".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Đưa tester vào review PRD, design doc ngay bản nháp đầu bằng cách gắn tester làm reviewer bắt buộc trên Confluence / pull request tài liệu.

**Thực tế hay gặp**

- Tester chỉ được xem tài liệu khi đã "chốt", lúc đó sửa requirement rất tốn công vì dev đã code.

**Lưu ý khi thi**

- Thuộc nguyên văn ý của 4 thực hành và để ý chiều câu: "for every development activity → a test activity" (không đảo chiều) (mục 2.1.2).
- Bắt đầu sớm là test analysis và test design, không phải implementation hay execution (giải thích đề mẫu D câu 9).
- Review khi có bản nháp (drafts), không đợi bản chính thức (giải thích đề mẫu B câu 10).

### FL-2.1.3 (K1) Recall the examples of test-first approaches to development — Ví dụ về test-first

**Lý thuyết** (theo syllabus mục 2.1.3)

- TDD, ATDD, BDD là các cách phát triển trong đó test được định nghĩa để dẫn dắt phát triển; đều áp dụng early testing, theo shift left (test có trước code), hỗ trợ mô hình iterative.

| Cách tiếp cận | Đặc điểm (diễn giải) |
|---|---|
| TDD | Dẫn dắt việc code bằng test case thay vì thiết kế phần mềm dày; viết test trước, viết code cho test pass, rồi refactor cả test và code |
| ATDD | Lấy test từ acceptance criteria trong quá trình thiết kế hệ thống; test viết trước khi phần ứng dụng tương ứng được phát triển |
| BDD | Mô tả hành vi mong muốn bằng test case viết bằng ngôn ngữ tự nhiên đơn giản, stakeholder dễ hiểu, thường theo Given/When/Then; sau đó chuyển tự động thành test chạy được |

- Với cả 3 cách, test có thể giữ lại thành automated test để bảo vệ chất lượng code khi thay đổi, refactor sau này.

**Giải thích và ví dụ**

- TDD: dev viết test "tính phí ship = 0 khi đơn ≥ 300.000 đ", chạy fail, viết code cho pass, rồi refactor.
- ATDD: PO, tester, dev cùng viết acceptance test cho story "miễn phí ship" trước khi làm story.
- BDD: viết kịch bản "Given giỏ hàng 350.000 đ, When thanh toán, Then phí ship bằng 0" bằng Gherkin, rồi nối với code Cucumber / Playwright.

**Đề hay cho**

- Đề mẫu A câu 10: chọn mô tả đúng nhất về ATDD; bẫy gán đặc điểm của BDD (Given/When/Then, hành vi dễ hiểu) và TDD (mức component, hướng code) cho ATDD.
- Đề mẫu B câu 11, C câu 10, D câu 10: chọn ví dụ test-first giữa các tên; đáp án lần lượt là TDD, ATDD, BDD; phương án sai là tên tự chế (vd "coverage-driven", "system test-driven", "performance-driven") hoặc tên phương pháp có thật nhưng không phải test-first (Feature-Driven Development).
- Có mặt ở cả 4 đề mẫu.

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- BDD với Cucumber, SpecFlow, playwright-bdd khá phổ biến; nhưng nhiều đội chỉ dùng Gherkin làm cú pháp mà không cộng tác với nghiệp vụ.
- TDD chủ yếu do developer làm ở mức unit.

**Thực tế hay gặp**

- Viết Gherkin sau khi code xong để "cho đẹp": không còn là test-first.

**Lưu ý khi thi**

- Chỉ 3 cái tên là test-first trong syllabus: TDD, ATDD, BDD (mục 2.1.3); FDD, DDD có trong syllabus mục 2.1 nhưng không phải test-first.
- Given/When/Then → BDD; acceptance criteria → ATDD; viết test, code, refactor → TDD.

### FL-2.1.4 (K2) Summarize how DevOps might have an impact on testing — DevOps tác động tới testing

**Lý thuyết** (theo syllabus mục 2.1.4)

- DevOps là cách tiếp cận tổ chức để dev (gồm test) và operations làm việc cùng nhau vì mục tiêu chung; cần thay đổi văn hóa, coi trọng ngang nhau các chức năng.
- DevOps thúc đẩy: tự chủ của đội, phản hồi nhanh, toolchain tích hợp, CI và CD; giúp build, test, release code chất lượng nhanh hơn qua DevOps delivery pipeline.
- Lợi ích cho testing:
  - phản hồi nhanh về chất lượng code và việc thay đổi có ảnh hưởng xấu tới code cũ không;
  - CI thúc đẩy shift left: dev nộp code kèm component test và static analysis;
  - quy trình tự động như CI/CD giúp có test environment ổn định;
  - tăng khả năng nhìn thấy đặc tính chất lượng non-functional (performance efficiency, reliability);
  - automation qua pipeline giảm nhu cầu test thủ công lặp lại;
  - rủi ro regression giảm nhờ bộ automated regression test lớn.
- Rủi ro và thách thức:
  - phải định nghĩa và dựng delivery pipeline;
  - phải đưa vào và bảo trì công cụ CI/CD;
  - test automation cần thêm nguồn lực, khó dựng và khó bảo trì.
- Dù automation nhiều, vẫn cần test thủ công, nhất là từ góc nhìn người dùng.

**Giải thích và ví dụ**

- Mỗi pull request: pipeline chạy lint, static analysis, unit test, API test; merge vào main thì deploy staging và chạy smoke test E2E.
- Tester vẫn làm exploratory test trên staging cho tính năng mới trước khi bật cho người dùng.

**Đề hay cho**

- Đề mẫu B câu 12: chọn phát biểu đúng về DevOps (release thường xuyên cần nhiều automated regression test); bẫy: CI cho phép bỏ component test, phải tự động hóa toàn bộ không còn test thủ công.
- Đề mẫu D câu 11: chọn thách thức khi triển khai DevOps (dựng test automation trong delivery pipeline); bẫy là các lợi ích bị viết thành thách thức (môi trường test, non-functional, cần thêm tester thủ công).
- Đề mẫu A câu bổ sung A8: cho danh sách, chọn lợi ích của DevOps (theo giải thích đề: release nhanh hơn, luôn có phần mềm chạy được); bẫy: tăng test thủ công, giảm số regression test, dựng automation rẻ.
- Từ khóa: "DevOps", "CI/CD", "delivery pipeline", "challenge", "advantage".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Tester trong đội DevOps thường viết và bảo trì test tự động trong pipeline, theo dõi test flaky, xem dashboard monitoring sau release.

**Thực tế hay gặp**

- Pipeline đầy test flaky, đội quen bấm "re-run" đến khi xanh: automation mất giá trị.
- Bộ E2E quá chậm làm pipeline mất 1 giờ, dev né chạy.

**Lưu ý khi thi**

- Lợi ích ↔ fast feedback, shift left, môi trường ổn định, nhìn thấy non-functional, giảm test thủ công lặp lại, giảm rủi ro regression (mục 2.1.4).
- Thách thức ↔ dựng pipeline, công cụ CI/CD, chi phí automation (mục 2.1.4).
- Phương án "không cần test thủ công nữa" hoặc "dựng automation rẻ" là sai.
- DevOps cần nhiều regression test hơn, không ít hơn (giải thích đề mẫu A câu bổ sung A8).

### FL-2.1.5 (K2) Explain shift left — Shift left

**Lý thuyết** (theo syllabus mục 2.1.5)

- Shift left là tên khác của nguyên tắc early testing: làm testing sớm hơn trong SDLC (không đợi có code hay tích hợp xong), nhưng không bỏ qua testing ở giai đoạn sau.
- Thực hành tốt để shift left:
  - review đặc tả từ góc nhìn tester (hay tìm ra chỗ mơ hồ, thiếu, mâu thuẫn);
  - viết test case trước khi viết code, chạy code trong test harness khi đang code;
  - dùng CI, tốt hơn là CD, để có phản hồi nhanh và component test tự động đi cùng code khi nộp lên repository;
  - hoàn thành static analysis source code trước dynamic testing hoặc trong quy trình tự động;
  - làm non-functional testing từ component test level khi có thể.
- Shift left có thể tốn thêm đào tạo, công sức, chi phí giai đoạn đầu nhưng kỳ vọng tiết kiệm về sau.
- Cần stakeholder tin và ủng hộ khái niệm này.

**Giải thích và ví dụ**

- Đo thời gian phản hồi của một API ngay khi dev viết xong service đó (non-functional ở component level) thay vì đợi load test cả hệ thống trước go-live.
- Bật SonarQube trên mỗi pull request để static analysis chạy trước khi tester test.

**Đề hay cho**

- Đề mẫu A câu 11: chọn phương án KHÔNG phải shift left; ba phương án kia là review requirement sớm, viết component test trước code, test performance ở component testing; phương án đúng (không phải shift left) là viết test script trước khi có configuration management.
- Đề mẫu C câu 11: chọn mô tả đúng nhất về shift left (đưa hoạt động test sớm hơn khi hiệu quả về chi phí, giảm tổng cost of quality); bẫy: tự động hóa "phía bên trái" của test process, tester rảnh thì viết automation.
- Từ khóa: "shift left", "NOT an example", "earlier in the SDLC".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Tester tham gia refinement, viết test case cùng lúc dev code, kết hợp unit test, API test trong pipeline.
- Thuyết phục quản lý bằng số liệu: bug tìm khi review rẻ hơn bug tìm ở UAT.

**Thực tế hay gặp**

- Hiểu sai shift left là "chuyển hết test sang dev" và bỏ đội test, kết quả lỗi end-to-end lọt ra nhiều.

**Lưu ý khi thi**

- Shift left = early testing; không có nghĩa bỏ test muộn (mục 2.1.5).
- Non-functional testing ở component level là ví dụ shift left (mục 2.1.5).
- Shift left tốn thêm ở đầu, tiết kiệm về sau; phương án nói "không tốn thêm chi phí" là sai.
- Câu dạng "NOT an example": tìm phương án không làm việc test sớm hơn (giải thích đề mẫu A câu 11).

### FL-2.1.6 (K2) Explain how retrospectives can be used as a mechanism for process improvement — Retrospective để cải tiến quy trình

**Lý thuyết** (theo syllabus mục 2.1.6)

- Retrospective thường tổ chức cuối dự án, cuối iteration, ở mốc release, hoặc khi cần; thời điểm và cách làm tùy SDLC.
- Người tham gia: không chỉ tester mà cả developer, architect, product owner, business analyst.
- Ba câu hỏi chính:
  - điều gì thành công, cần giữ lại;
  - điều gì chưa thành công, có thể cải thiện;
  - làm sao áp dụng cải tiến và giữ thành công trong tương lai.
- Kết quả cần ghi lại, thường là một phần của test completion report (mục 5.3.2).
- Retrospective rất quan trọng cho cải tiến liên tục; phải theo dõi việc thực hiện các cải tiến đề xuất.
- Lợi ích cho testing:
  - tăng test effectiveness, efficiency;
  - tăng chất lượng testware;
  - gắn kết đội và học hỏi;
  - cải thiện chất lượng test basis;
  - cộng tác dev và test tốt hơn.

**Giải thích và ví dụ**

- Retro sprint 5: nhận ra môi trường test hay chết làm mất 1 ngày; hành động: tự động hóa dựng môi trường bằng script; sprint 6 kiểm tra lại đã làm chưa.
- Retro cũng ghi điều tốt: buổi three amigos giúp story rõ ràng, giữ lại.

**Đề hay cho**

- Đề mẫu A câu 12: chọn lập luận để thuyết phục quản lý tổ chức retrospective (điểm yếu quy trình tìm được thành danh sách việc cho cải tiến liên tục); bẫy: retro đang thịnh hành, thu phản hồi từ người dùng cuối về sản phẩm, giá trị của XP.
- Đề mẫu C câu 12: chọn kết quả ÍT có khả năng xảy ra nhất (người dùng cuối hiểu quy trình hơn, vì người dùng cuối hiếm khi dự retro).
- Đề mẫu D câu 12: chọn mô tả đúng nhất (xác định điều thành công để giữ lại khi cải tiến); bẫy: chỉ ra cá nhân đóng góp kém, chỗ than phiền về quản lý và khách hàng, lên kế hoạch iteration sau.
- Từ khóa: "retrospective", "continuous improvement", "LEAST likely".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Dùng format Start / Stop / Continue hoặc Went well / To improve / Action items; mỗi action có người phụ trách và hạn.
- Đầu retro sau xem lại action items của retro trước.

**Thực tế hay gặp**

- Retro thành buổi kể khổ, không có action, hoặc có action nhưng không ai theo dõi, sprint sau lặp lại vấn đề cũ.
- Retro biến thành buổi đổ lỗi cá nhân, mọi người ngừng nói thật.

**Lưu ý khi thi**

- Retro về quy trình (process), không phải thu phản hồi sản phẩm từ người dùng cuối (giải thích đề mẫu A câu 12, C câu 12).
- Không nhằm đổ lỗi cá nhân; không phải buổi lập kế hoạch iteration (giải thích đề mẫu D câu 12).
- Người tham gia là thành viên dự án (tester, dev, architect, PO, BA); end user thường không có mặt.
- Kết quả retro nằm trong test completion report (mục 2.1.6).

### FL-2.2.1 (K2) Distinguish the different test levels — Phân biệt các test level

**Lý thuyết** (theo syllabus mục 2.2 và 2.2.1)

- Test level là nhóm hoạt động test được tổ chức, quản lý cùng nhau; mỗi level là một instance của test process, gắn với một giai đoạn phát triển, từ component tới toàn hệ thống hoặc system of systems.
- Mô hình sequential: exit criteria của level này thường là một phần entry criteria của level sau; ở mô hình iterative có thể không như vậy; các level có thể chồng lấn thời gian.
- 5 test level:

| Test level | Tập trung vào | Ghi chú theo syllabus |
|---|---|---|
| Component testing (unit testing) | Component riêng lẻ | Cần test harness hoặc unit test framework; thường do developer làm trong môi trường dev |
| Component integration testing (unit integration testing) | Giao tiếp, tương tác giữa các component | Phụ thuộc chiến lược tích hợp: bottom-up, top-down, big-bang |
| System testing | Hành vi, năng lực của toàn hệ thống | Functional end-to-end và non-functional; một số đặc tính (vd usability) nên test trên hệ thống đầy đủ, môi trường đại diện; có thể dùng simulation cho sub-system; có thể do đội test độc lập làm; dựa trên đặc tả hệ thống |
| System integration testing | Giao tiếp giữa hệ thống đang test với hệ thống khác, dịch vụ ngoài | Cần môi trường test giống môi trường vận hành |
| Acceptance testing | Validation, chứng minh sẵn sàng triển khai (đáp ứng nhu cầu nghiệp vụ người dùng) | Lý tưởng do người dùng dự kiến làm; dạng chính: UAT, operational, contractual, regulatory, alpha, beta |

- Thuộc tính phân biệt các level (danh sách không đầy đủ): test object, test objectives, test basis, defects và failures, approach và responsibilities.

**Giải thích và ví dụ**

- Hệ thống bán hàng online tự đặt:
  - component: hàm tính giảm giá trả đúng 10 % (dev viết unit test);
  - component integration: module giỏ hàng gọi module giảm giá truyền đúng tham số;
  - system: luồng đặt hàng end-to-end, thời gian tải trang, bảo mật đăng nhập;
  - system integration: hệ thống gọi cổng thanh toán và API đơn vị vận chuyển;
  - acceptance: chủ shop dùng thử và xác nhận đủ dùng để bán hàng thật.

**Đề hay cho**

- Đề mẫu A câu 13: ghép 4 loại failure với 4 test level (lệch nhu cầu nghiệp vụ người dùng → acceptance; giao tiếp giữa component → component integration; lỗi logic trong code → component; rule nghiệp vụ cài sai → system).
- Đề mẫu B câu 13: chọn việc có khả năng thuộc system testing nhất (security test do đội test độc lập); bẫy: giao tiếp với hệ thống ngân hàng bên ngoài (system integration), beta test (acceptance), tương tác UI và database (component integration).
- Đề mẫu C câu 13: test tập trung vào validation và không do tester làm → acceptance testing.
- Từ khóa: "test level", "MOST likely", "validation", "interfaces", "external systems".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Dự án Việt Nam hay dùng chữ SIT cho cả component integration lẫn system integration, và UAT cho acceptance; cần hỏi rõ phạm vi khi đọc kế hoạch.
- Đội Agile thường gộp system test vào trong sprint, còn system integration với đối tác làm ở giai đoạn riêng.

**Thực tế hay gặp**

- Bỏ component integration testing, đẩy hết sang system test, lỗi giao tiếp giữa service rất khó tìm nguyên nhân.

**Lưu ý khi thi**

- Từ khóa → level (mục 2.2.1):
  - "in isolation", "unit", "logic in code" → component;
  - "interfaces between components" → component integration;
  - "end-to-end", "whole system", "independent test team", "system specification" → system;
  - "external systems / services", "other systems" → system integration;
  - "validation", "business needs", "users", "readiness for deployment" → acceptance.
- Cẩn thận "integration" có hai level: giữa component trong một hệ thống, hay giữa hệ thống với hệ thống khác.
- Đi thi chọn theo tên của syllabus, không theo cách gọi SIT / UAT của dự án.

### FL-2.2.2 (K2) Distinguish the different test types — Phân biệt các test type

**Lý thuyết** (theo syllabus mục 2.2.2)

- Test type là nhóm hoạt động test gắn với đặc tính chất lượng cụ thể; phần lớn làm được ở mọi test level.
- 4 test type:

| Test type | Ý chính | Mục tiêu chính |
|---|---|---|
| Functional testing | Đánh giá các chức năng component / hệ thống phải làm ("what") | Functional completeness, functional correctness, functional appropriateness |
| Non-functional testing | Đánh giá thuộc tính ngoài chức năng ("how well") | Kiểm các đặc tính chất lượng non-functional |
| Black-box testing | Specification-based, lấy test từ tài liệu không liên quan cấu trúc bên trong | Kiểm hành vi so với đặc tả |
| White-box testing | Structure-based, lấy test từ cấu trúc bên trong (code, kiến trúc, work flow, data flow) | Bao phủ cấu trúc tới mức chấp nhận được |

- Đặc tính non-functional theo ISO/IEC 25010:
  - performance efficiency;
  - compatibility;
  - usability (còn gọi interaction capability);
  - reliability;
  - security;
  - maintainability;
  - portability (còn gọi flexibility);
  - safety.
- Non-functional testing đôi khi nên làm sớm (trong review, component testing); nhiều non-functional test dựng từ functional test nhưng kiểm thêm ràng buộc non-functional (vd chạy trong thời gian quy định, chạy được trên nền tảng mới).
- Phát hiện defect non-functional muộn có thể đe dọa nghiêm trọng dự án; đôi khi cần môi trường rất riêng (vd usability lab).
- Cả 4 test type áp dụng được ở mọi test level, trọng tâm khác nhau theo level.

**Giải thích và ví dụ**

- Hàm sắp xếp danh sách sản phẩm:
  - sắp đúng thứ tự giá tăng dần → functional (correctness);
  - sắp 10.000 sản phẩm trong dưới 1 giây → non-functional (performance efficiency);
  - dễ đổi từ tăng dần sang giảm dần → non-functional (maintainability);
  - chạy đúng khi chuyển từ 32-bit sang 64-bit → non-functional (portability);
  - thiết kế test để chạy qua mọi nhánh if trong hàm → white-box.

**Đề hay cho**

- Đề mẫu D câu 13: cho 4 test của một hàm sắp xếp, chọn test thuộc functional testing (kiểm thứ tự đúng); các test còn lại là thời gian, khả năng sửa đổi, chuyển nền tảng.
- Đề mẫu A câu bổ sung A9: yêu cầu xử lý đơn dưới 10 giây trong 95 % trường hợp, hỏi đang làm test type nào (non-functional, performance); bẫy: "functional vì là yêu cầu của khách hàng", "white-box vì cần biết cấu trúc để đo thời gian".
- Từ khóa: "functional", "non-functional", "performance", "MOST likely".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Performance test dùng k6, JMeter; security dùng OWASP ZAP; accessibility (một phần usability) dùng axe.
- Thường viết functional test trước, rồi tái dùng kịch bản đó cho load test.

**Thực tế hay gặp**

- Non-functional bị bỏ tới tuần trước go-live, phát hiện hệ thống chịu tải kém, phải lùi ngày release.

**Lưu ý khi thi**

- Yêu cầu do khách hàng đưa ra không tự động là functional; xét nội dung: đo "tốt đến đâu" (thời gian, tải, dễ dùng…) là non-functional (giải thích đề mẫu A câu bổ sung A9).
- Black-box ↔ specification; white-box ↔ structure (mục 2.2.2).
- Test type không gắn với level cố định: non-functional có thể làm ở component level, white-box có thể làm ở system level (mục 2.2.2).
- Thuộc 8 đặc tính non-functional và hai tên gọi khác (interaction capability, flexibility).

### FL-2.2.3 (K2) Distinguish confirmation testing from regression testing — Confirmation testing và regression testing

**Lý thuyết** (theo syllabus mục 2.2.3)

- Thay đổi (thêm tính năng hoặc sửa defect) thì cần cả confirmation testing và regression testing.
- Confirmation testing: xác nhận defect gốc đã được sửa thành công; tùy rủi ro có thể:
  - chạy lại mọi test đã fail do defect đó;
  - thêm test mới cho phần code thay đổi để sửa defect;
  - khi thiếu thời gian, tiền: chỉ chạy lại các bước tái hiện failure và kiểm failure không còn.
- Regression testing: xác nhận thay đổi (kể cả bản sửa đã qua confirmation testing) không gây hậu quả xấu; hậu quả có thể ở cùng component, component khác cùng hệ thống, hoặc hệ thống kết nối; có thể liên quan cả môi trường.
- Nên làm impact analysis trước để xác định phạm vi regression.
- Regression suite chạy nhiều lần và tăng dần theo iteration, release, nên rất hợp để automation; automation nên bắt đầu sớm; với CI (vd trong DevOps) nên có automated regression test, có thể ở nhiều level.
- Confirmation và/hoặc regression testing cần ở mọi test level có sửa defect hoặc thay đổi.

**Giải thích và ví dụ**

- Bài mẫu tự đặt (cách đọc bảng lịch sử chạy test):

| Test case | Lần chạy 1 (bản v1) | Lần chạy 2 (bản v2) | Lần chạy 3 (bản v3) |
|---|---|---|---|
| TC-A | (1) Pass | (4) Fail | (7) Pass |
| TC-B | (2) Fail | (5) Pass | (8) Pass |
| TC-C | (3) Pass | (6) Pass | (9) Pass |

- Quy tắc: một lần chạy là confirmation test nếu test đó fail ở lần trước (đang kiểm bản sửa); là regression test nếu test đó pass ở lần trước (đang kiểm không bị hỏng).
- Bước 1: lần chạy 1 là lần đầu, chưa phải confirmation hay regression.
- Bước 2: ở lần 2, TC-B fail ở lần 1 → (5) là confirmation; TC-A, TC-C pass ở lần 1 → (4), (6) là regression.
- Bước 3: ở lần 3, TC-A fail ở lần 2 → (7) là confirmation; TC-B, TC-C pass ở lần 2 → (8), (9) là regression.
- Kết quả: confirmation = 5, 7; regression = 4, 6, 8, 9.

**Đề hay cho**

- Đề mẫu A câu 14: cho bảng 3 test case qua 3 lần chạy, hỏi những lần chạy nào là regression test (cùng cách giải như bài mẫu ở trên).
- Đề mẫu B câu 14: chọn phát biểu đúng (regression lo tác động xấu lên phần không đổi, confirmation kiểm phần đã sửa); bẫy: số confirmation test giảm dần, regression kiểm môi trường không đổi.
- Đề mẫu C câu 14: phần mềm dẫn đường được sửa lỗi gợi ý đường đi ngược chiều, hỏi test gì và thứ tự (confirmation rồi regression).
- Từ khóa: "confirmation testing", "regression testing", "executed as regression tests", "fixed".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Bug "Ready for retest": tester chạy lại các bước trong bug report (confirmation), sau đó chạy bộ regression tự động liên quan module đó.
- Gắn test tự động mới cho mỗi bug đã sửa để nó trở thành một phần regression suite.

**Thực tế hay gặp**

- Chỉ retest đúng bug rồi release, không regression, bản sửa làm hỏng chức năng bên cạnh.
- Regression suite phình to, chạy hàng giờ, không ai dọn.

**Lưu ý khi thi**

- Thứ tự hợp lý: confirmation trước, regression sau (giải thích đề mẫu C câu 14; mục 2.2.3 nói regression cả với bản sửa đã qua confirmation).
- Regression cần cả khi thêm tính năng, không chỉ khi sửa defect (mục 2.2.3).
- Regression là ứng viên mạnh cho automation; confirmation thì gắn với một defect cụ thể.
- Bài bảng lịch sử: xem kết quả lần chạy trước của chính test đó (fail → confirmation, pass → regression).

### FL-2.3.1 (K2) Summarize maintenance testing and its triggers — Maintenance testing và trigger

**Lý thuyết** (theo syllabus mục 2.3)

- Maintenance có nhiều loại: corrective, adaptive (theo thay đổi môi trường), cải thiện performance hoặc maintainability (xem ISO/IEC 14764); gồm release có kế hoạch và không có kế hoạch (hot fix).
- Impact analysis có thể làm trước khi thay đổi, để quyết định có nên thay đổi dựa trên hệ quả với phần khác.
- Test thay đổi trên hệ thống đang vận hành gồm: đánh giá thay đổi đã triển khai thành công, và kiểm regression ở phần không đổi (thường là phần lớn hệ thống).
- Phạm vi maintenance testing phụ thuộc:
  - mức rủi ro của thay đổi;
  - kích thước hệ thống hiện có;
  - kích thước thay đổi.
- Trigger của maintenance và maintenance testing:
  - modifications: cải tiến có kế hoạch (theo release), sửa lỗi, hot fix;
  - upgrades hoặc migrations của môi trường vận hành: chuyển nền tảng (test môi trường mới và phần mềm thay đổi), chuyển dữ liệu từ ứng dụng khác (test data conversion);
  - retirement: ứng dụng hết vòng đời; test data archiving nếu cần lưu lâu, test thủ tục restore và retrieval sau archiving.

**Giải thích và ví dụ**

- Modification: app ngân hàng đang chạy, hot fix lỗi tính phí chuyển khoản.
- Upgrade / migration: chuyển database từ Oracle sang PostgreSQL, hoặc từ server riêng lên cloud; cần test chuyển đổi dữ liệu.
- Retirement: tắt hệ thống CRM cũ, phải lưu trữ dữ liệu khách 10 năm theo quy định, test việc truy xuất lại dữ liệu đã lưu.

**Đề hay cho**

- Đề mẫu D câu 14: chọn trigger có khả năng dẫn tới maintenance testing nhất (gỡ bỏ một tính năng hoàn tiền bị lỗi = modification); bẫy: kiểm độ khó thay đổi (đó là maintainability testing), đội Agile đang phát triển story mới (test tính năng mới, không phải maintenance), dùng tùy chọn ngôn ngữ có sẵn (chỉ là cấu hình).
- Đề mẫu A câu bổ sung A10: hệ thống sắp ngừng sử dụng, cần test di chuyển dữ liệu, hỏi thuộc loại test nào (maintenance testing).
- Từ khóa: "maintenance testing", "trigger", "retired", "migration", "hot fix".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Hot fix production thường có checklist rút gọn: retest bug, smoke test luồng chính, theo dõi log sau deploy.
- Nâng cấp hệ điều hành, framework, thư viện cũng hay kéo theo một đợt regression lớn.

**Thực tế hay gặp**

- Migration dữ liệu chỉ test số lượng bản ghi, không test nội dung (dấu tiếng Việt, định dạng ngày), lỗi phát hiện sau khi tắt hệ thống cũ.

**Lưu ý khi thi**

- Maintenance testing ≠ maintainability testing: một bên là test khi bảo trì hệ thống đang vận hành, một bên là đặc tính chất lượng non-functional (giải thích đề mẫu D câu 14).
- Ba nhóm trigger: modification, upgrade / migration môi trường vận hành, retirement (mục 2.3).
- Phát triển tính năng mới cho hệ thống chưa vận hành không phải maintenance (giải thích đề mẫu D câu 14).
- Phạm vi phụ thuộc rủi ro, kích thước hệ thống, kích thước thay đổi (mục 2.3).
