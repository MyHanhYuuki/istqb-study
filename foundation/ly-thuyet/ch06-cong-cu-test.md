# Chương 6. Test Tools

Lý thuyết chương 6 của syllabus CTFL v4.0.1: các loại test tool hỗ trợ việc test, lợi ích và risk của test automation.

- **Số câu trong đề**: 2 (K1 1 · K2 1 · K3 0) theo Exam Structure Tables v1.21
- **Thời lượng học theo syllabus**: 20 phút
- **Learning objective**: FL-6.1.1 → FL-6.2.1
- **Nguồn**: syllabus v4.0.1 chương 6; đề mẫu A–D

Ghi chú cách trích đề: ở cả 4 đề mẫu, chương 6 là câu 39 (FL-6.1.1) và câu 40 (FL-6.2.1).

## Thuật ngữ cần thuộc

| Thuật ngữ | Nghĩa ngắn | Ghi chú phân biệt |
|---|---|---|
| test automation | dùng phần mềm để thực hiện hoặc hỗ trợ hoạt động test (diễn giải, chưa kiểm được với glossary) | keyword duy nhất của chương 6; lợi ích nêu ở 6.2 gồm cả sinh test, tạo test data, báo cáo, không chỉ chạy test |
| test management tool | tool quản lý SDLC, requirement, test, defect, configuration | gom nhiều thứ; "defect management tool" không phải loại riêng trong 6.1 |
| static testing tool | tool hỗ trợ review và static analysis | (6.1) |
| test design and test implementation tool | tool sinh test case, test data, test procedure | data preparation tool thuộc nhóm này (đề mẫu A câu 39) |
| test execution and test coverage tool | tool chạy test tự động và đo coverage | (6.1) |
| non-functional testing tool | tool giúp test non-functional khó hoặc không thể làm tay | ví dụ performance, load (6.1) |
| DevOps tool | tool cho DevOps delivery pipeline, theo dõi workflow, build tự động, CI/CD | (6.1) |
| collaboration tool | tool hỗ trợ giao tiếp | (6.1) |

### FL-6.1.1 (K2) Explain how different types of test tools support testing — Các loại test tool hỗ trợ việc test

**Lý thuyết** (theo syllabus mục 6.1)

- Test tool hỗ trợ và giúp nhiều hoạt động test dễ hơn. Các loại syllabus liệt kê:

| Loại tool | Hỗ trợ việc gì |
|---|---|
| Test management tools | tăng hiệu quả quy trình test bằng cách quản lý SDLC, requirement, test, defect, configuration |
| Static testing tools | hỗ trợ review và static analysis |
| Test design and test implementation tools | sinh test case, test data, test procedure |
| Test execution and test coverage tools | chạy test tự động, đo coverage |
| Non-functional testing tools | test non-functional khó hoặc không thể làm bằng tay |
| DevOps tools | DevOps delivery pipeline, theo dõi workflow, build tự động, CI/CD |
| Collaboration tools | giao tiếp |
| Tools supporting scalability and deployment standardization | ví dụ virtual machine, containerization tool |
| Bất kỳ tool nào giúp việc test | ví dụ spreadsheet cũng là test tool khi dùng cho việc test |

**Giải thích và ví dụ** (tên tool cụ thể là kinh nghiệm, syllabus không nêu tên sản phẩm)

| Loại | Ví dụ tool hay gặp |
|---|---|
| Test management | Jira + Xray / Zephyr, TestRail, Azure Test Plans |
| Static testing | ESLint, SonarQube, tool review tài liệu có comment |
| Test design and implementation | tool sinh dữ liệu giả (Faker), tool sinh tổ hợp pairwise |
| Test execution and coverage | Playwright, Selenium, JUnit / pytest, Istanbul / JaCoCo đo coverage |
| Non-functional | JMeter, k6 (performance), OWASP ZAP (security) |
| DevOps | GitHub Actions, Jenkins, GitLab CI |
| Collaboration | Slack, Microsoft Teams, Confluence |
| Scalability, deployment standardization | Docker, Kubernetes, VirtualBox |

**Đề hay cho**

- Đề mẫu A câu 39: data preparation tool hỗ trợ hoạt động test nào (theo giải thích đề: test design và test implementation, vì đây là lúc tạo testware cần cho việc chạy test như test data).
- Đề mẫu B câu 39: ghép 4 mô tả (theo dõi workflow, hỗ trợ giao tiếp, virtual machine, hỗ trợ review) với 4 loại tool.
- Đề mẫu C câu 39: loại tool nào giúp tổ chức test case, defect và configuration management; phương án nhiễu là "defect management tools" (theo giải thích đề: chỉ dùng quản lý defect, không tổ chức test case hay configuration management; danh sách 6.1 cũng không có loại này).
- Đề mẫu D câu 39: trong 5 loại tool, nhóm nào giúp test execution nhiều nhất.
- Từ khóa hay gặp: "which category", "BEST matches", "support", "facilitate".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Một project thường kết hợp: Playwright chạy test, GitHub Actions chạy pipeline, Docker dựng môi trường, Jira theo dõi defect, Slack nhận thông báo kết quả.
- Chọn tool theo nhu cầu, kỹ năng team và môi trường dev, không theo xu hướng.

**Thực tế hay gặp**

- Một tool đa năng (ví dụ Jira) thuộc nhiều loại cùng lúc: quản lý test, defect, cộng tác; khi đi thi phải chọn theo mô tả chức năng trong đề.

**Lưu ý khi thi**

- Đọc động từ trong đề rồi ghép với cột "hỗ trợ việc gì": quản lý → management; review, phân tích code → static; sinh test, sinh dữ liệu → design and implementation; chạy, đo coverage → execution and coverage; workflow, build, CI/CD → DevOps; giao tiếp → collaboration; VM, container → scalability and deployment standardization.
- Test management tool bao gồm cả defect và configuration, không chỉ test case.
- Spreadsheet cũng tính là test tool khi dùng cho việc test.
- Tool sinh test data hỗ trợ test design / implementation, không phải test analysis hay test execution.

### FL-6.2.1 (K1) Recall the benefits and risks of test automation — Lợi ích và risk của test automation

**Lý thuyết** (theo syllabus mục 6.2)

- Chỉ mua tool không đảm bảo thành công; tool mới cần effort để có lợi ích thật và lâu dài (đưa vào dùng, bảo trì, đào tạo); risk cần được phân tích và giảm thiểu.
- Lợi ích tiềm năng:
  - tiết kiệm thời gian nhờ giảm việc tay lặp lại (chạy regression, nhập lại cùng test data, so expected với actual, kiểm coding standard);
  - tránh lỗi đơn giản của con người nhờ nhất quán và lặp lại được (test sinh nhất quán từ requirement, test data tạo có hệ thống, tool chạy test cùng thứ tự, cùng tần suất);
  - đánh giá khách quan hơn (ví dụ coverage) và cung cấp số đo quá phức tạp để con người tự tính;
  - dễ có thông tin hỗ trợ quản lý và báo cáo test (thống kê, biểu đồ, số liệu tổng hợp về tiến độ, tỉ lệ fail, thời gian chạy);
  - giảm thời gian chạy test, giúp phát hiện defect sớm hơn, phản hồi nhanh hơn, ra thị trường nhanh hơn;
  - tester có thêm thời gian thiết kế test mới, sâu hơn, hiệu quả hơn.
- Risk tiềm năng:
  - kỳ vọng không thực tế về lợi ích của tool (chức năng, độ dễ dùng);
  - ước lượng sai thời gian, chi phí, effort để đưa tool vào, bảo trì test script, thay đổi quy trình test tay hiện có;
  - dùng tool khi test tay phù hợp hơn;
  - dựa vào tool quá mức, bỏ qua tư duy phản biện của con người;
  - phụ thuộc nhà cung cấp tool (phá sản, ngừng tool, bán tool, hỗ trợ kém);
  - dùng open-source có thể bị bỏ rơi, hoặc thành phần bên trong cần cập nhật quá thường xuyên;
  - tool không tương thích với nền tảng phát triển;
  - chọn tool không đáp ứng yêu cầu pháp lý và / hoặc chuẩn an toàn.

**Giải thích và ví dụ**

- Lợi ích: bộ 400 regression test chạy tay mất 3 ngày, automate xong chạy 25 phút mỗi đêm; tester dành thời gian đó cho exploratory testing (số liệu tự đặt).
- Risk: team kỳ vọng "automate 100 % trong 1 tháng", không tính công sửa script mỗi khi UI đổi; sau 3 tháng một nửa script hỏng, không ai còn tin kết quả.

**Đề hay cho**

- Đề mẫu A câu 40: chọn đúng một risk của test automation; đáp án là không phân bổ đủ effort để bảo trì testware; phương án nhiễu "giảm thời gian test tay" thật ra là lợi ích.
- Đề mẫu B câu 40: chọn lợi ích khả năng cao nhất (số đo coverage quá phức tạp cho con người); phương án nhiễu: chia trách nhiệm test với vendor, bỏ được tư duy phản biện.
- Đề mẫu C câu 40: chọn lợi ích (tránh lỗi con người nhờ nhất quán, lặp lại được); theo giải thích đề, "tăng coverage nhờ đánh giá khách quan" là sai vì đánh giá khách quan không tự làm tăng coverage.
- Đề mẫu D câu 40: chọn risk (tool không tương thích nền tảng phát triển); phương án nhiễu là các lợi ích.
- Từ khóa hay gặp: "benefit of test automation", "risk of test automation", "MOST likely".

**Thực tế làm thế nào** (kinh nghiệm, không phải đáp án thi)

- Làm proof of concept 1–2 tuần trên ứng dụng thật trước khi chọn tool.
- Tính công bảo trì script vào mỗi sprint, không coi automation là việc làm một lần.
- Automate test ổn định, chạy lặp lại nhiều; giữ exploratory và usability cho con người.

**Thực tế hay gặp**

- Test flaky làm team quen bỏ qua kết quả fail, automation mất giá trị.
- Thư viện open-source bị ngừng phát triển, phải viết lại cả bộ test.
- Đo thành công bằng "số test đã automate" thay vì "phản hồi nhanh hơn, ít lỗi lọt hơn".

**Lưu ý khi thi**

- Đọc kỹ đề hỏi benefit hay risk: đề hay đặt lợi ích làm phương án nhiễu cho câu hỏi risk và ngược lại.
- Automation không thay tư duy phản biện, không chuyển trách nhiệm test sang vendor: đáp án như vậy luôn sai.
- "Giảm thời gian chạy test", "giảm việc tay" → lợi ích, không phải risk.
- Đáp án tự mâu thuẫn (ví dụ "tăng thời gian chạy test" được gọi là lợi ích) loại ngay.
- Bảo trì test script, ước lượng sai effort, phụ thuộc vendor, open-source bị bỏ rơi, không tương thích nền tảng, không đáp ứng quy định → risk.
