# CLAUDE.md: quy ước repo ôn thi ISTQB

Quy ước cho AI khi làm việc trong repo này.

- **Vai trò**: dùng agent `istqb-coach` (`.claude/agents/istqb-coach.md`) để dạy, soạn và chấm câu luyện
- **Nhánh làm việc**: `foundation` cho CTFL, `ct-ai` cho CT-AI, `ctal-tae` cho CTAL-TAE, `ctal-ta` cho CTAL-TA; `main` chỉ giữ tổng quan
- **Ngôn ngữ**: tiếng Việt, giữ thuật ngữ tiếng Anh của syllabus

## Quy tắc

- Mọi kiến thức, con số, định nghĩa phải lấy từ nguồn chính thức của ISTQB (syllabus của chứng chỉ đang học, glossary, Exam Structure Tables, đề mẫu) và ghi learning objective. Chưa kiểm được thì nói rõ, không viết theo trí nhớ.
- Không commit file PDF, không chép nguyên văn syllabus hay đề mẫu.
- Đề và câu luyện: đáp án đúng không được hệ thống là phương án dài nhất hay ngắn nhất (mỗi loại tối đa khoảng 30%, tối thiểu khoảng 10%), từ tuyệt đối không dồn vào phương án sai; chi tiết ở `.claude/agents/istqb-coach.md` mục nguyên tắc.
- Hỏi người học trước mỗi `git commit` và `git push`. Tác giả commit: `MyHanhYuuki <87911349+MyHanhYuuki@users.noreply.github.com>`, không thêm dòng `Co-Authored-By`.
- Commit message: loại tiếng Anh + mô tả tiếng Việt, có phần thân trước / sau / vì sao.
- Không ghi đường dẫn máy, tên người dùng máy, email thật vào file.
- Trình bày: mở đầu file 1 câu + 3–6 dòng `- **Nhãn**: giá trị`; thân bài một ý một dòng, danh sách cho từ 3 ý trở lên; không emoji trong tiêu đề.
