Prompt 1:
Bạn hãy đóng vai một Senior Business Analyst có hơn 10 năm kinh nghiệm trong lĩnh vực FinTech và Ngân hàng số, chuyên phân tích và xây dựng tài liệu yêu cầu cho các hệ thống eKYC.

Bối cảnh nghiệp vụ:

ABC Bank muốn số hóa hoàn toàn quy trình mở tài khoản ngân hàng bằng công nghệ eKYC. Thay vì đến quầy giao dịch, khách hàng thực hiện toàn bộ quy trình trên ứng dụng di động.

Luồng nghiệp vụ hiện tại:

1. Khách hàng tải ứng dụng.
2. Đăng ký thông tin cơ bản.
3. Chụp ảnh mặt trước CCCD.
4. Chụp ảnh mặt sau CCCD.
5. Thực hiện quét khuôn mặt (Liveness Check).
6. Hệ thống OCR trích xuất dữ liệu từ CCCD.
7. Hệ thống AI đối chiếu khuôn mặt với ảnh trên CCCD.
8. Kiểm tra tính hợp lệ của toàn bộ thông tin.
9. Nếu hợp lệ, hệ thống tự động cấp số tài khoản.
10. Mục tiêu của ngân hàng là Zero Manual Operation (không cần giao dịch viên can thiệp).

Hãy phân tích đầy đủ và trình bày bằng Markdown theo các mục sau:

1. Business Goal
2. Project Scope
3. Actors
4. Business Flow (mô tả từng bước)
5. Functional Requirements (FR-01, FR-02,... kèm mô tả)
6. Non-Functional Requirements (Security, Performance, Availability, Reliability, Scalability, Logging, Compliance, Usability...)
7. Assumptions
8. Business Rules

Sử dụng bảng khi phù hợp, nội dung chi tiết và theo phong cách tài liệu Business Analysis chuyên nghiệp.

Prompt 2:
Dựa trên toàn bộ kết quả phân tích ở trên, tiếp tục với vai trò Senior Business Analyst.

Hãy tạo các tài liệu yêu cầu nghiệp vụ sau:

1. Danh sách User Story theo chuẩn Agile.

Mỗi User Story phải bao gồm:
- Story ID
- As a...
- I want...
- So that...
- Priority
- Acceptance Criteria

Sinh tối thiểu 15 User Story.

2. Danh sách Use Case.

Mỗi Use Case phải bao gồm:
- Use Case ID
- Use Case Name
- Primary Actor
- Preconditions
- Trigger
- Main Flow
- Alternative Flow
- Exception Flow
- Post Conditions

Bao gồm tối thiểu các Use Case:
- Đăng ký tài khoản
- Nhập thông tin cá nhân
- Chụp CCCD
- OCR CCCD
- Liveness Check
- Xác thực thông tin
- Cấp số tài khoản
- Thông báo thành công
- Thông báo thất bại

Cuối cùng, tạo bảng Traceability Matrix thể hiện mối liên kết giữa:
Business Goal → Functional Requirement → User Story → Use Case.

Toàn bộ kết quả phải được trình bày bằng Markdown, rõ ràng, chuyên nghiệp và phù hợp để đưa vào tài liệu SRS.