# TÀI LIỆU YÊU CẦU NGHIỆP VỤ (BUSINESS REQUIREMENTS DOCUMENT - BRD)
## HỆ THỐNG MỞ TÀI KHOẢN TỰ ĐỘNG QUA eKYC (ZERO MANUAL OPERATION)
**Dự án:** Số hóa Quy trình Onboarding Khách hàng Cá nhân - ABC Bank  
**Tác giả:** Senior Business Analyst (FinTech & Digital Banking)  
**Phiên bản:** v1.0  
**Trạng thái:** Sẵn sàng phê duyệt  

---

## 1. Business Goal (Mục tiêu kinh doanh)

ABC Bank định hướng trở thành ngân hàng số dẫn đầu bằng cách tối ưu hóa trải nghiệm khách hàng và tự động hóa quy trình vận hành. Dự án eKYC Onboarding hướng tới các mục tiêu chiến lược sau:

*   **Zero Manual Operation (Tự động hóa 100%):** Loại bỏ hoàn toàn sự can thiệp thủ công của Giao dịch viên (Teller) hoặc Kiểm soát viên (Back-office) trong luồng đăng ký chuẩn. Áp dụng cơ chế **STP (Straight-Through Processing)** đạt tỷ lệ thành công tối thiểu **95%** trên tổng số hồ sơ hợp lệ.
*   **Tối ưu hóa chi phí vận hành (OpEx):** Giảm chi phí mở một tài khoản mới từ **$5.00** (phương thức truyền thống tại quầy) xuống còn dưới **$0.30** (bao gồm chi phí hạ tầng AI, SMS OTP và API đối soát).
*   **Nâng cao trải nghiệm khách hàng (CX):** Rút ngắn thời gian mở tài khoản từ **20 - 30 phút** (chờ đợi tại quầy và điền tờ khai giấy) xuống dưới **3 phút** trên thiết bị di động, hoạt động 24/7/365.
*   **Tăng trưởng quy mô khách hàng:** Đạt mục tiêu **1,500,000 tài khoản mới** hoạt động (Active Digital Users) trong năm đầu tiên triển khai.
*   **Giảm thiểu rủi ro gian lận (Fraud Prevention):** Giảm thiểu tối đa tình trạng giả mạo danh tính, sử dụng giấy tờ giả hoặc khuôn mặt giả thông qua công nghệ AI Liveness và kiểm tra chéo với Cơ sở dữ liệu quốc gia (C06 - Bộ Công an).

---

## 2. Project Scope (Phạm vi dự án)

### 2.1. Phạm vi bao gồm (In-Scope)
*   **Kênh triển khai:** Ứng dụng di động (Mobile Banking App) trên hệ điều hành iOS và Android.
*   **Bộ công cụ SDK Tích hợp:**
    *   SDK chụp ảnh giấy tờ tùy thân (Smart Capture) tự động kiểm tra chất lượng ảnh (mờ, lóa, mất góc).
    *   SDK quét sinh trắc học khuôn mặt (Biometric Liveness SDK) hỗ trợ cả chế độ chủ động (Active) và bị động (Passive).
*   **Hệ thống AI xử lý trung tâm (Core AI Engine):**
    *   **OCR Engine:** Trích xuất dữ liệu từ Chứng minh nhân dân (CMND) 9 số, Căn cước công dân (CCCD) 12 số mã vạch và CCCD gắn chip.
    *   **Face Matching Engine:** So sánh khuôn mặt người thật với ảnh trên giấy tờ tùy thân.
    *   **Liveness Verification Engine:** Xác định thực thể sống, phát hiện giả mạo sâu (Deepfake, ảnh chụp lại từ màn hình, mặt nạ silicon).
*   **Hệ thống Quản lý rủi ro và Phát hiện gian lận (Risk & Fraud Engine):**
    *   Kiểm tra Blacklist nội bộ và danh sách PEP (Politically Exposed Persons)/Sanction.
    *   Kiểm tra dấu vết thiết bị (Device Fingerprinting) phát hiện thiết bị root, jailbreak, trình giả lập (emulator) hoặc địa chỉ IP thuộc dải đen.
*   **Tích hợp Hệ thống nội bộ Ngân hàng (Internal Integration):**
    *   Core Banking (Tự động khởi tạo mã khách hàng - CIF, tài khoản thanh toán - CASA).
    *   Hệ thống Quản lý Định danh & Phân quyền (IAM/E-Banking platform).
    *   Hệ thống SMS/Email Gateway gửi OTP và thông tin đăng nhập tự động.
*   **Cổng thông tin Hậu kiểm (Post-Audit Admin Portal):** Dành cho bộ phận Kiểm soát rủi ro và Kiểm toán nội bộ thực hiện kiểm tra xác suất định kỳ (không làm gián đoạn luồng Onboarding thời gian thực).

### 2.2. Phạm vi không bao gồm (Out-of-Scope)
*   Quy trình mở tài khoản đối với Khách hàng doanh nghiệp (SME & Corporate) hoặc người nước ngoài (chỉ áp dụng cho cá nhân mang quốc tịch Việt Nam).
*   Đăng ký và phê duyệt tự động các khoản vay tiêu dùng, thẻ tín dụng (sẽ là pha tiếp theo, kế thừa dữ liệu eKYC này).
*   Quy trình vận chuyển vật lý thẻ ATM/Visa (chỉ phát hành thẻ phi vật lý ngay lập tức, việc đăng ký thẻ vật lý sẽ thực hiện sau eKYC qua tính năng riêng).

---

## 3. Actors (Đối tượng tương tác)

| Actor | Loại Actor | Mô tả vai trò |
| :--- | :--- | :--- |
| **Khách hàng (Customer)** | Người dùng | Người trực tiếp thao tác trên ứng dụng di động để mở tài khoản bằng giấy tờ và khuôn mặt của mình. |
| **eKYC Orchestrator** | Hệ thống | Trình điều phối luồng trung tâm, nhận yêu cầu từ Mobile App, gọi các dịch vụ AI, Fraud Check, Core Banking và kiểm soát trạng thái giao dịch. |
| **AI Processing Engine** | Hệ thống | Tập hợp các mô hình OCR, Face Matching, và Liveness Detection để phân tích tính hợp lệ sinh trắc học và giấy tờ. |
| **Risk/Fraud Engine** | Hệ thống | Kiểm tra thiết bị, kiểm tra danh sách đen (Blacklist), danh sách cấm vận (AML/Sanctions), và tính hợp lệ lịch sử của số điện thoại. |
| **Core Banking System** | Hệ thống | Thực hiện tạo mã CIF, liên kết thông tin khách hàng và tự động sinh số tài khoản thanh toán. |
| **SMS/Email Gateway** | Hệ thống | Hệ thống gửi OTP để xác thực số điện thoại và gửi email chào mừng (Welcome Email) kèm thông tin tài khoản. |
| **Kiểm soát viên Hậu kiểm (Post-Audit Ops)** | Nhân viên ngân hàng | Thực hiện kiểm tra định kỳ (Sampling check) và xử lý tra soát khi có khiếu nại phát sinh sau khi tài khoản đã được tạo. |

---

## 4. Business Flow (Luồng nghiệp vụ chi tiết)

### 4.1. Sơ đồ Luồng Nghiệp vụ (Mermaid Workflow Diagram)

```mermaid
graph TD
    A([Khách hàng khởi chạy ứng dụng]) --> B{Kiểm tra bảo mật Thiết bị}
    B -- Không an toàn Root/Jailbreak --> C[Từ chối truy cập & Cảnh báo]
    B -- An toàn --> D[Nhập SĐT & Email]
    D --> E[Gửi SMS OTP]
    E --> F{Xác thực OTP thành công?}
    F -- Không --> E
    F -- Có --> G[Chụp CCCD Mặt trước & Mặt sau]
    G --> H[Hệ thống OCR & Kiểm tra chất lượng ảnh]
    H -- Ảnh lỗi/Giấy tờ giả --> I[Yêu cầu chụp lại / Từ chối]
    H -- Hợp lệ --> J[Quét khuôn mặt Liveness Check]
    J --> K{Xác thực Liveness thành công?}
    K -- Giả mạo/Từ chối --> L[Từ chối mở tài khoản]
    K -- Hợp lệ --> M[Face Matching: Ảnh chân dung vs CCCD]
    M --> N{Điểm tương đồng >= 85%?}
    N -- Không khớp --> O[Từ chối mở tài khoản]
    N -- Trùng khớp --> P[Fraud Check & PEP/Sanction Screening]
    P --> Q{Phát hiện rủi ro?}
    Q -- Rủi ro cao --> R[Từ chối mở tài khoản]
    Q -- An toàn --> S[Hiển thị thông tin OCR để KH xác nhận]
    S --> T[Khách hàng ký Tờ khai điện tử & Đồng ý Điều khoản]
    T --> U[Core Banking: Tạo CIF & Số tài khoản tự động]
    U --> V[Gửi thông tin Welcome qua SMS/Email]
    V --> W([Mở tài khoản thành công - Hoàn tất])
```

### 4.2. Mô tả các bước xử lý nghiệp vụ

| Bước | Tác nhân thao tác | Hành động & Quy trình xử lý | Kết quả đầu ra mong đợi | Luồng ngoại lệ & Cách xử lý |
| :--- | :--- | :--- | :--- | :--- |
| **1. Khởi tạo & Kiểm tra thiết bị** | Khách hàng & Mobile App | Khách hàng mở ứng dụng. App tự động quét thông tin phần cứng thiết bị. | Màn hình đăng ký hiển thị. Thiết bị được xác nhận an toàn. | Thiết bị đã root/jailbreak hoặc phát hiện chạy trên máy ảo: Hiển thị thông báo từ chối truy cập vì lý do bảo mật. |
| **2. Xác thực Liên lạc** | Khách hàng & SMS Gateway | Khách hàng nhập SĐT và Email. Hệ thống gửi mã OTP SMS 6 chữ số đến số điện thoại đăng ký. | Khách hàng xác thực thành công OTP trong vòng 60 giây. | OTP nhập sai 3 lần hoặc hết hạn: Yêu cầu gửi lại mã mới. Nhập sai quá 5 lần liên tiếp: Khóa đăng ký SĐT đó trong 2 giờ. |
| **3. Chụp ảnh CCCD** | Khách hàng & Mobile App SDK | Hướng dẫn khách hàng đặt CCCD trong khung hình. SDK tự động chụp khi ảnh rõ nét (không lóa sáng, không mất góc). | Ảnh chụp mặt trước và mặt sau CCCD rõ nét, không bị chỉnh sửa vật lý. | Phát hiện chụp lại màn hình, chụp photo màu: SDK trả thông tin lỗi trực tiếp trên màn hình và yêu cầu chụp giấy tờ gốc. |
| **4. OCR trích xuất dữ liệu** | AI Engine (OCR) | Hệ thống tự động nhận diện loại giấy tờ và bóc tách các trường thông tin: Số CCCD, Họ tên, Ngày sinh, Địa chỉ thường trú, Ngày hết hạn. | Dữ liệu được cấu trúc hóa dưới dạng JSON gửi về Backend. | Giấy tờ bị mờ thông tin hoặc không thể nhận diện định dạng: Thông báo lỗi chi tiết (ví dụ: "Ảnh bị mờ/mất góc, vui lòng chụp lại"). |
| **5. Quét khuôn mặt (Liveness Check)** | Khách hàng & AI Engine (Liveness) | Khách hàng đưa khuôn mặt vào khung hình camera trước. Hệ thống quét chuyển động hoặc biểu cảm (chớp mắt, quay đầu hoặc thay đổi độ sáng góc chụp). | Xác nhận khuôn mặt thực thể sống, không phải ảnh chụp/video/deepfake. | Phát hiện gian lận sinh trắc học: Hệ thống ghi nhận log gian lận, báo lỗi "Xác thực khuôn mặt không thành công" và kết thúc phiên giao dịch. |
| **6. Đối sánh sinh trắc học (Face Match)** | AI Engine (Face Matching) | Hệ thống so sánh ảnh chụp khuôn mặt thực tế ở Bước 5 với ảnh chân dung trích xuất từ CCCD ở Bước 3. | Chỉ số tương đồng (Similarity Score) được xuất ra để so sánh với ngưỡng quy định. | Điểm tương đồng dưới 85%: Từ chối mở tài khoản, gợi ý khách hàng chụp lại ảnh chân dung trong điều kiện đủ sáng. |
| **7. Kiểm tra Rủi ro (Fraud & Compliance)** | Risk/Fraud Engine | Hệ thống tự động truy vấn dữ liệu Blacklist ngân hàng, danh sách PEP, đối chiếu danh sách lừa đảo mạng và lịch sử thiết bị. | Đánh giá rủi ro đạt yêu cầu (Pass). | Khách hàng thuộc danh sách PEP hoặc danh sách đen: Ngăn chặn tạo tài khoản và chuyển thông tin sang trạng thái "Hậu kiểm nâng cao" hoặc từ chối ngay. |
| **8. Xác nhận tờ khai điện tử** | Khách hàng & eKYC Orchestrator | Hiển thị thông tin trích xuất từ OCR cho khách hàng kiểm tra. Khách hàng bổ sung nghề nghiệp, mục đích mở tài khoản và ấn xác nhận ký tờ khai điện tử. | Hồ sơ đăng ký được ký điện tử và lưu trữ dưới dạng PDF ký số bảo mật. | Khách hàng sửa thông tin sai lệch quá nhiều so với ảnh CCCD: Bắt buộc khách hàng thực hiện lại luồng eKYC từ bước chụp CCCD. |
| **9. Tạo tài khoản & Kích hoạt** | Core Banking | Điều phối hệ thống (Orchestrator) gọi API Core Banking để tạo thông tin CIF và tạo tài khoản CASA tự động. | Số CIF và số tài khoản thanh toán được cấp thành công. | Core Banking lỗi phản hồi: Đưa yêu cầu vào hàng đợi retry tự động (Idempotent API) tối đa 3 lần. Nếu vẫn lỗi, gửi thông báo kỹ thuật và hoàn tiền/hủy giao dịch an toàn. |
| **10. Thông báo Welcome** | SMS/Email Gateway | Tự động gửi SMS thông báo thông tin tài khoản và gửi Email chứa cẩm nang sử dụng tài khoản kèm thông tin kích hoạt ứng dụng. | Khách hàng nhận được thông báo mở tài khoản thành công và mật khẩu khởi tạo. | Khách hàng không nhận được SMS: Cho phép yêu cầu gửi lại mật khẩu kích hoạt qua màn hình Login. |

---

## 5. Functional Requirements (Yêu cầu chức năng)

Các yêu cầu chức năng dưới đây mô tả chi tiết các tính năng của hệ thống Onboarding, đóng vai trò làm đặc tả SRS cho các đội ngũ phát triển và kiểm thử.

### 5.1. Đặc tả chi tiết các yêu cầu chức năng (Functional Specifications)

#### **[FR-ONB-01] Device Security & Environment Verification**
*   **Feature Name:** Kiểm tra an toàn thiết bị và môi trường ứng dụng.
*   **Description:** Hệ thống tự động kiểm tra hệ điều hành của thiết bị di động để phát hiện các dấu hiệu can thiệp bảo mật nguy hiểm trước khi cho phép người dùng mở tài khoản.
*   **Actor:** Mobile App, eKYC Orchestrator.
*   **Preconditions:** Khách hàng khởi chạy ứng dụng di động ABC Bank và bấm nút chọn "Mở tài khoản trực tuyến".
*   **Main Flow:**
    1. Ứng dụng di động tự động chạy ngầm trình quét kiểm tra hệ thống tập tin hệ điều hành (chèn thư viện lạ, file root/jailbreak bypass).
    2. Ứng dụng kiểm tra xem phần mềm có đang chạy trên trình giả lập (Emulator) không.
    3. Ứng dụng gửi yêu cầu đến eKYC Orchestrator để kiểm tra xem thiết bị có đang sử dụng VPN/Proxy hoặc giả lập GPS không.
    4. Trả kết quả trạng thái thiết bị là "Safe" về eKYC Orchestrator.
    5. Cho phép khách hàng chuyển sang màn hình nhập SĐT và Email.
*   **Alternative Flow:**
    *   *Alt Flow 1a (Thiết bị không an toàn):* Hệ thống phát hiện thiết bị bị jailbreak/root/chạy giả lập. Ngăn chặn tiến trình, hiển thị màn hình cảnh báo: *"Thiết bị của bạn đã bị can thiệp hệ thống (Root/Jailbreak) hoặc đang chạy giả lập. Để đảm bảo an toàn giao dịch, ABC Bank xin phép từ chối cung cấp dịch vụ trực tuyến trên thiết bị này."* và tự động thoát ứng dụng sau 5 giây.
    *   *Alt Flow 1b (Sử dụng VPN/Proxy):* Phát hiện IP ngoài dải địa lý Việt Nam hoặc dải IP VPN. Hiển thị thông báo yêu cầu người dùng tắt kết nối VPN/Proxy trước khi tiếp tục.
*   **Expected Result:** Thiết bị an toàn được cho phép tiếp tục luồng eKYC; thiết bị có dấu hiệu gian lận bị chặn và ghi log.
*   **Priority:** High.

---

#### **[FR-ONB-02] Contact Registration & OTP Verification**
*   **Feature Name:** Đăng ký thông tin liên lạc và Xác thực OTP qua SMS.
*   **Description:** Thu nhận thông tin liên lạc ban đầu và xác thực số điện thoại thông qua mã OTP ngẫu nhiên gửi qua tin nhắn SMS để xác minh quyền sở hữu số điện thoại.
*   **Actor:** Khách hàng, SMS Gateway, eKYC Orchestrator.
*   **Preconditions:** Thiết bị di động đã vượt qua bài kiểm tra an toàn [FR-ONB-01].
*   **Main Flow:**
    1. Khách hàng nhập Số điện thoại và Địa chỉ Email của mình tại màn hình đăng ký, tích chọn đồng ý với chính sách xử lý dữ liệu cá nhân, sau đó ấn "Gửi mã OTP".
    2. eKYC Orchestrator kiểm tra định dạng SĐT, tạo mã OTP 6 số ngẫu nhiên, lưu vào bộ nhớ đệm (Redis cache) với thời gian hết hạn là 60 giây và kích hoạt SMS Gateway gửi tin nhắn SMS đến số điện thoại đó.
    3. Khách hàng nhận OTP và nhập vào màn hình xác thực trên app.
    4. Hệ thống kiểm tra trùng khớp mã OTP đã nhập với mã lưu trữ trong Redis.
    5. OTP chính xác, hệ thống thiết lập phiên eKYC hợp lệ và điều hướng khách hàng sang luồng chụp ảnh CCCD.
*   **Alternative Flow:**
    *   *Alt Flow 2a (OTP nhập sai):* Khách hàng nhập sai OTP. Hệ thống báo lỗi và yêu cầu nhập lại. Cho phép tối đa 3 lần nhập sai. Sau 3 lần, khóa giao dịch của SĐT này trong vòng 2 giờ.
    *   *Alt Flow 2b (Gửi lại OTP):* Khách hàng không nhận được tin nhắn và yêu cầu "Gửi lại OTP" sau khi đếm ngược 60 giây kết thúc. Hệ thống tạo mã mới và gửi lại. Giới hạn tối đa 3 lần gửi lại OTP trong vòng 10 phút.
*   **Expected Result:** Xác thực số điện thoại thành công, tạo phiên eKYC hợp lệ trên hệ thống.
*   **Priority:** High.

---

#### **[FR-ONB-03] Smart ID Capture & Image Quality Control**
*   **Feature Name:** Chụp ảnh giấy tờ tùy thân thông minh và kiểm soát chất lượng ảnh.
*   **Description:** Tích hợp SDK camera trên ứng dụng để hướng dẫn và chụp ảnh mặt trước/mặt sau của CCCD, tự động phân tích chất lượng ảnh thời gian thực trước khi gửi lên máy chủ xử lý.
*   **Actor:** Khách hàng, Mobile App SDK.
*   **Preconditions:** Xác thực OTP thành công [FR-ONB-02]. Khách hàng đã đồng ý cấp quyền truy cập Camera cho ứng dụng di động.
*   **Main Flow:**
    1. Khách hàng đặt mặt trước CCCD vào khung hình định vị trên ứng dụng.
    2. SDK kiểm tra độ sáng, độ nét (blur), góc nghiêng và sự toàn vẹn của giấy tờ trong khung hình.
    3. Khi tất cả các chỉ số chất lượng đạt yêu cầu, SDK tự động thực hiện thao tác chụp ảnh (auto-capture).
    4. Khách hàng lật mặt sau CCCD và lặp lại tiến trình chụp đối với mặt sau.
    5. Ảnh chụp được mã hóa và truyền an toàn về eKYC Orchestrator.
*   **Alternative Flow:**
    *   *Alt Flow 3a (Chất lượng ảnh không đạt):* Ảnh bị mờ hoặc lóa sáng. SDK hiển thị thông báo hướng dẫn thời gian thực: *"Ảnh bị lóa sáng, vui lòng di chuyển ra nơi có ánh sáng dịu hơn"* hoặc *"Giữ chắc tay để tránh ảnh bị mờ"*. Tránh chụp cho đến khi ảnh đạt yêu cầu hoặc cho phép chụp thủ công sau 3 lần tự động không thành công nhưng sẽ gắn nhãn cảnh báo.
    *   *Alt Flow 3b (Phát hiện chụp từ màn hình/bản photo):* AI phát hiện ảnh chụp từ màn hình thiết bị khác hoặc bản photocopy. Hệ thống từ chối trực tiếp và yêu cầu chụp giấy tờ gốc.
*   **Expected Result:** Thu nhận 2 tệp ảnh mặt trước và mặt sau CCCD đạt tiêu chuẩn chất lượng hình ảnh để xử lý OCR.
*   **Priority:** High.

---

#### **[FR-ONB-04] Optical Character Recognition (OCR) Data Extraction**
*   **Feature Name:** Trích xuất thông tin tự động bằng công nghệ OCR.
*   **Description:** Sử dụng mô hình AI nhận dạng ký tự quang học để trích xuất dữ liệu chữ viết từ ảnh CCCD thành dữ liệu văn bản có cấu trúc.
*   **Actor:** AI Processing Engine (OCR).
*   **Preconditions:** Đã tải lên ảnh chụp giấy tờ thành công ở [FR-ONB-03].
*   **Main Flow:**
    1. eKYC Orchestrator gửi ảnh chụp CCCD sang OCR Engine.
    2. OCR Engine xác định loại giấy tờ và tiến hành bóc tách các trường: Số định danh (12 số) hoặc Số CMND (9 số), Họ và tên, Ngày sinh, Giới tính, Quốc tịch, Quê quán, Nơi thường trú, Ngày cấp, Nơi cấp, Ngày hết hạn.
    3. OCR Engine trả về dữ liệu văn bản kèm điểm số tin cậy (Confidence Score) cho từng trường thông tin.
    4. eKYC Orchestrator kiểm tra thời hạn sử dụng của giấy tờ (phải còn hạn sử dụng) và tính hợp lệ của định dạng số CCCD.
*   **Alternative Flow:**
    *   *Alt Flow 4a (Giấy tờ hết hạn):* OCR phát hiện giấy tờ đã quá hạn sử dụng. eKYC Orchestrator từ chối giao dịch và báo lỗi: *"Giấy tờ tùy thân đã hết hạn sử dụng. Vui lòng sử dụng giấy tờ còn hiệu lực."*
    *   *Alt Flow 4b (Điểm tin cậy thấp):* Điểm tin cậy OCR < 95%. Hệ thống đánh dấu giao dịch có rủi ro và bắt buộc khách hàng phải kiểm tra kỹ thông tin tại bước xác nhận [FR-ONB-08], nếu sửa đổi sẽ ghi log đặc biệt để kiểm soát viên hậu kiểm.
*   **Expected Result:** Bóc tách dữ liệu văn bản hoàn chỉnh và chính xác từ CCCD của khách hàng.
*   **Priority:** High.

---

#### **[FR-ONB-05] Biometric Facial Capture (Liveness Check)**
*   **Feature Name:** Xác thực sinh trắc học khuôn mặt sống (Liveness Check).
*   **Description:** Quét khuôn mặt của khách hàng qua camera trước để kiểm tra thực thể sống, chống gian lận giả mạo sâu (deepfake, ảnh chụp lại, video quay sẵn).
*   **Actor:** Khách hàng, AI Processing Engine (Liveness).
*   **Preconditions:** Đã hoàn thành bước chụp giấy tờ [FR-ONB-03] và OCR [FR-ONB-04].
*   **Main Flow:**
    1. Ứng dụng hiển thị khung hình tròn và yêu cầu khách hàng đưa khuôn mặt vào giữa khung hình.
    2. SDK hướng dẫn người dùng nhìn thẳng, tiến lại gần hoặc thực hiện một vài hành động ngẫu nhiên (chớp mắt, quay đầu nhẹ, mỉm cười) trong vòng 5 giây (kết hợp Active và Passive Liveness).
    3. Dữ liệu video/ảnh 3D khuôn mặt được mã hóa và gửi đến Liveness Engine.
    4. Liveness Engine phân tích độ sâu của da, sự thay đổi độ sáng và các tín hiệu chuyển động sinh học để đánh giá thực thể sống.
    5. Trả kết quả xác định thực thể sống là "Live" kèm điểm tin cậy (Liveness Score).
*   **Alternative Flow:**
    *   *Alt Flow 5a (Phát hiện giả mạo khuôn mặt):* Liveness Engine phát hiện khuôn mặt là ảnh in, video phát lại trên màn hình khác hoặc deepfake (Liveness Score < 90%). eKYC Orchestrator từ chối giao dịch ngay lập tức, khóa tài khoản tạm thời để chống tấn công sinh trắc học liên tục.
    *   *Alt Flow 5b (Mất kết nối/Lỗi góc chụp):* Quá trình quét bị gián đoạn hoặc ánh sáng không đủ. Hệ thống yêu cầu thực hiện lại. Cho phép thử lại tối đa 2 lần.
*   **Expected Result:** Xác thực khuôn mặt trước camera là người thật đang trực tiếp thao tác.
*   **Priority:** High.

---

#### **[FR-ONB-06] Facial Matching (Biometric Comparison)**
*   **Feature Name:** Đối sánh khuôn mặt với ảnh trên giấy tờ tùy thân.
*   **Description:** So sánh ảnh chụp chân dung thực tế từ bước quét khuôn mặt sống [FR-ONB-05] với ảnh chân dung trích xuất từ CCCD [FR-ONB-03] để xác minh danh tính chủ sở hữu.
*   **Actor:** AI Processing Engine (Face Matching).
*   **Preconditions:** Đã quét khuôn mặt sống thành công [FR-ONB-05] và có ảnh chân dung cắt từ giấy tờ tùy thân [FR-ONB-03].
*   **Main Flow:**
    1. eKYC Orchestrator gửi ảnh khuôn mặt thật (từ bước Liveness) và ảnh chân dung cắt từ giấy tờ sang Face Matching Engine.
    2. Hệ thống trích xuất các điểm đặc trưng hình học trên hai khuôn mặt và tiến hành so khớp tỷ lệ tương đồng.
    3. Xuất điểm số tương đồng (Similarity Score).
    4. Nếu Similarity Score >= 85%, hệ thống xác nhận trùng khớp danh tính và chuyển sang bước kiểm tra rủi ro.
*   **Alternative Flow:**
    *   *Alt Flow 6a (Không trùng khớp khuôn mặt):* Similarity Score < 85%. eKYC Orchestrator từ chối mở tài khoản tự động, hiển thị thông báo: *"Xác thực khuôn mặt không trùng khớp với giấy tờ tùy thân. Vui lòng thử lại trong điều kiện đủ sáng hoặc liên hệ chi nhánh."*
*   **Expected Result:** Xác thực khách hàng thực tế là chủ sở hữu hợp pháp của giấy tờ tùy thân được xuất trình.
*   **Priority:** High.

---

#### **[FR-ONB-07] Automated Fraud & AML Screening (PEP Check)**
*   **Feature Name:** Kiểm tra gian lận và rà soát danh sách hạn chế tự động.
*   **Description:** Rà soát thông tin khách hàng trên hệ thống chống rửa tiền (AML), danh sách PEP, danh sách cấm vận và kiểm tra lịch sử thiết bị/gian lận để phòng ngừa rủi ro tuân thủ.
*   **Actor:** Risk/Fraud Engine, eKYC Orchestrator.
*   **Preconditions:** Dữ liệu OCR và thông tin khuôn mặt đã khớp và được xác thực thành công.
*   **Main Flow:**
    1. eKYC Orchestrator gửi thông tin định danh khách hàng (Họ tên, ngày sinh, số CCCD) và Device ID sang Risk/Fraud Engine.
    2. Hệ thống so khớp thông tin với danh sách cấm vận quốc tế (OFAC), danh sách PEP trong nước và danh sách khách hàng có nợ xấu/lịch sử lừa đảo nội bộ.
    3. Kiểm tra xem thiết bị này có đang bị đánh dấu đen do từng đăng ký tài khoản giả mạo hay không.
    4. Trả về kết quả "Clear" (An toàn) kèm điểm chấm rủi ro (Risk Score - Low).
*   **Alternative Flow:**
    *   *Alt Flow 7a (Phát hiện trùng khớp danh sách PEP/Sanction):* Hệ thống phát hiện khách hàng thuộc danh sách đen hoặc PEP rủi ro cao. eKYC Orchestrator lập tức từ chối và ghi log cảnh báo đến bộ phận kiểm soát tuân thủ.
    *   *Alt Flow 7b (Thiết bị rủi ro trung bình):* Thiết bị bị nghi ngờ đăng ký quá 2 tài khoản khác nhau trong ngày. Giao dịch được chuyển sang luồng hậu kiểm tăng cường, không tự động duyệt tạo số tài khoản ngay mà yêu cầu Video Call bổ sung.
*   **Expected Result:** Xác định khách hàng hợp lệ về mặt pháp lý và tuân thủ trước khi cấp tài khoản ngân hàng.
*   **Priority:** High.

---

#### **[FR-ONB-08] Information Confirmation & Electronic Sign Agreement**
*   **Feature Name:** Xác nhận thông tin và ký cam kết điện tử.
*   **Description:** Hiển thị dữ liệu cá nhân cho khách hàng rà soát, thu thập thông tin khảo sát bổ sung và yêu cầu khách hàng ký xác nhận bản điều khoản điện tử.
*   **Actor:** Khách hàng, eKYC Orchestrator.
*   **Preconditions:** Vượt qua toàn bộ các bước xác thực sinh trắc học và kiểm tra rủi ro.
*   **Main Flow:**
    1. Hệ thống hiển thị các thông tin gồm: Họ tên, Ngày sinh, Số CCCD, Địa chỉ thường trú.
    2. Khách hàng rà soát, điền thêm các trường bắt buộc theo quy định NHNN: Nghề nghiệp, Nguồn thu nhập chính, Mục đích mở tài khoản, Chi nhánh giao dịch mong muốn quản lý tài khoản.
    3. Hệ thống hiển thị tài liệu "Điều khoản & Điều kiện mở tài khoản thanh toán tại ABC Bank".
    4. Khách hàng tích chọn "Tôi đồng ý với tất cả điều khoản..." và ấn "Xác nhận mở tài khoản".
    5. Hệ thống đóng gói toàn bộ thông tin tạo tệp PDF tờ khai và thực hiện ký số điện tử của ngân hàng (Digital Signature) để làm bằng chứng pháp lý.
*   **Alternative Flow:**
    *   *Alt Flow 8a (Khách hàng từ chối điều khoản):* Nếu khách hàng không đồng ý với điều khoản điều kiện và chọn hủy, hệ thống kết thúc giao dịch và xóa các thông tin tạm thời của phiên.
*   **Expected Result:** Hợp đồng dịch vụ ngân hàng điện tử được ký kết thành công và lưu giữ hợp lệ dưới dạng văn bản điện tử được ký số bảo mật.
*   **Priority:** High.

---

#### **[FR-ONB-09] Core Banking CIF & CASA Account Creation (STP)**
*   **Feature Name:** Tự động tạo mã khách hàng (CIF) và số tài khoản thanh toán trên Core Banking.
*   **Description:** Tự động gọi API Core Banking để tạo hồ sơ khách hàng mới và cấp số tài khoản thanh toán thanh khoản tức thì mà không cần sự can thiệp của con người.
*   **Actor:** Core Banking System, eKYC Orchestrator.
*   **Preconditions:** Khách hàng đã ký tờ khai điện tử thành công [FR-ONB-08].
*   **Main Flow:**
    1. eKYC Orchestrator gọi API của Core Banking để tạo mã khách hàng (CIF).
    2. Core Banking khởi tạo CIF và trả về mã số CIF của khách hàng.
    3. eKYC Orchestrator gọi tiếp API để tạo tài khoản thanh toán (CASA) liên kết với mã CIF vừa tạo.
    4. Core Banking cấp số tài khoản thanh toán mới.
    5. Hệ thống cập nhật trạng thái hồ sơ eKYC thành "Completed".
*   **Alternative Flow:**
    *   *Alt Flow 9a (Lỗi kết nối Core Banking):* Gọi API Core Banking thất bại (Timeout hoặc mã lỗi 5xx). Hệ thống áp dụng cơ chế Retry tự động với token idempotency để tránh việc tạo trùng lặp CIF. Nếu sau 3 lần thử lại thất bại, hệ thống tạm lưu thông tin ở trạng thái "Pending Core Integration" và đẩy vào hàng đợi (Queue) để xử lý bất đồng bộ, thông báo cho khách hàng: *"Hồ sơ đang được xử lý, kết quả sẽ gửi qua SMS/Email trong vòng 5 phút."*
*   **Expected Result:** Khách hàng được tạo CIF và mở số tài khoản thành công trên hệ thống Core của ngân hàng.
*   **Priority:** High.

---

#### **[FR-ONB-10] E-Banking Registration & Welcome Dispatch**
*   **Feature Name:** Đăng ký E-Banking và gửi thông báo hoàn tất đăng ký.
*   **Description:** Tự động khởi tạo tài khoản Ngân hàng số (E-Banking) và gửi tin nhắn mật khẩu tạm thời kèm thông tin tài khoản qua SMS/Email bảo mật cho khách hàng.
*   **Actor:** SMS/Email Gateway, E-Banking System, eKYC Orchestrator.
*   **Preconditions:** Đã tạo tài khoản Core Banking thành công [FR-ONB-09].
*   **Main Flow:**
    1. eKYC Orchestrator yêu cầu hệ thống E-Banking tạo tên đăng nhập (thường là Số điện thoại của khách hàng) và mật khẩu ngẫu nhiên tạm thời.
    2. Gọi SMS Gateway gửi tin nhắn chào mừng kèm Số tài khoản và thông báo tên đăng nhập.
    3. Gửi SMS riêng biệt chứa mật khẩu đăng nhập tạm thời (nhằm bảo mật tối đa).
    4. Gửi email chào mừng kèm cẩm nang hướng dẫn sử dụng tài khoản, danh sách ưu đãi và liên kết tải ứng dụng.
*   **Alternative Flow:**
    *   *Alt Flow 10a (Gửi SMS thất bại):* eKYC Orchestrator phát hiện SMS gửi thất bại. Hệ thống tự động chuyển luồng gửi mã bảo mật qua phương thức Email thay thế hoặc cho phép khách hàng nhấn chọn "Gửi lại mã đăng nhập" tại màn hình đăng nhập đầu tiên của ứng dụng.
*   **Expected Result:** Khách hàng nhận được đầy đủ thông tin tài khoản và thông tin đăng nhập dịch vụ Ngân hàng số để thực hiện đăng nhập lần đầu.
*   **Priority:** High.

---

## 6. Non-Functional Requirements (Yêu cầu phi chức năng)

Để hệ thống eKYC vận hành tự động và an toàn ở quy mô lớn, các tiêu chuẩn phi chức năng dưới đây là bắt buộc phải tuân thủ nghiêm ngặt.

### 6.1. Bảng đặc tả các yêu cầu phi chức năng (NFR Table)

| ID | Nhóm yêu cầu (Group) | Mô tả yêu cầu (Description) | Lý do nghiệp vụ (Reason) | Tiêu chí nghiệm thu (Acceptance Criteria) |
| :--- | :--- | :--- | :--- | :--- |
| **NFR-SEC-01** | **Security** (Bảo mật) | Mã hóa toàn bộ dữ liệu truyền tải bằng giao thức TLS 1.3 và áp dụng cơ chế SSL Pinning trên ứng dụng di động. | Ngăn chặn tấn công trung gian (Man-in-the-Middle - MITM) và rò rỉ gói tin chứa hình ảnh giấy tờ, sinh trắc học của khách hàng trên đường truyền internet. | **AC 1:** Hệ thống eKYC Gateway từ chối tất cả yêu cầu không sử dụng TLS 1.3.<br>**AC 2:** Ứng dụng di động bị crash ngay lập tức nếu chứng chỉ SSL của máy chủ bị thay đổi hoặc giả mạo (SSL Pinning bypass). |
| **NFR-SEC-02** | **Security** (Bảo mật) | Mã hóa cơ sở dữ liệu lưu trữ dữ liệu cá nhân (PII - Họ tên, số điện thoại, ảnh sinh trắc học) bằng chuẩn mã hóa AES-256. | Đảm bảo an toàn dữ liệu khách hàng theo quy định pháp luật và tránh rủi ro mất dữ liệu nếu máy chủ cơ sở dữ liệu bị xâm nhập vật lý hoặc logic. | **AC 1:** Tất cả các bảng lưu trữ thông tin PII và hình ảnh của phiên eKYC trong database phải được mã hóa ở mức đĩa (TDE - Transparent Data Encryption) dùng thuật toán AES-256. |
| **NFR-SEC-03** | **Security** (Bảo mật) | Áp dụng chính sách ẩn thông tin (Data Masking) cho dữ liệu PII tại màn hình quản trị và trong logs hệ thống. Mật khẩu và OTP tuyệt đối không ghi clear-text. | Bảo vệ dữ liệu cá nhân của khách hàng khỏi rò rỉ vô ý thông qua kỹ sư vận hành hoặc các tệp log không bảo mật. | **AC 1:** log text của hệ thống chỉ ghi nhận dạng mặt nạ đối với SĐT (ví dụ: `093****567`) và số định danh CCCD.<br>**AC 2:** Màn hình Back-office che đi thông tin nhạy cảm trừ khi kiểm soát viên có quyền đặc biệt nhấn chọn hiển thị (và hoạt động này phải được ghi log). |
| **NFR-PER-01** | **Performance** (Hiệu năng) | Tổng thời gian xử lý kỹ thuật đầu cuối (End-to-End processing latency) của luồng eKYC không quá 8.0 giây. | Tối ưu hóa trải nghiệm khách hàng, giảm tỷ lệ bỏ dở phiên (drop-off rate) do phải chờ đợi lâu. | **AC 1:** Thời gian chạy OCR < 1.5 giây.<br>**AC 2:** Thời gian đối sánh khuôn mặt + Liveness < 2.0 giây.<br>**AC 3:** Thời gian API Core Banking phản hồi < 3.0 giây. Tính toán ở phân vị thứ 95 (95th percentile). |
| **NFR-PER-02** | **Performance** (Hiệu năng) | Hệ thống chịu được tải hoạt động bình thường ở mức 300 TPS và tải đỉnh ở mức 600 TPS. | Đảm bảo hệ thống hoạt động ổn định trong các chiến dịch marketing lớn hoặc các kỳ lương cao điểm mở tài khoản. | **AC 1:** Thực hiện kiểm thử hiệu năng (Stress test) ở mức 600 TPS trong 1 giờ liên tục, tỷ lệ phản hồi lỗi (Error Rate) dưới 0.05% và CPU/Memory không quá 80%. |
| **NFR-AV-01** | **Availability** (Độ sẵn sàng) | Hệ thống đảm bảo độ sẵn sàng dịch vụ (Uptime) đạt tối thiểu 99.95% trong năm. | Cung cấp dịch vụ đăng ký tài khoản trực tuyến mọi lúc (24/7/365) cho khách hàng số. | **AC 1:** Thời gian gián đoạn (Downtime) tối đa không quá 4.38 giờ/năm.<br>**AC 2:** Các kỳ bảo trì hệ thống phải thực hiện rolling-update mà không gây dừng luồng đăng ký của người dùng. |
| **NFR-AV-02** | **Availability** (Độ sẵn sàng) | Đạt các chỉ số mục tiêu khôi phục thảm họa: RPO < 1 phút và RTO < 15 phút. | Đảm bảo hoạt động liên tục ngay cả khi xảy ra thảm họa mất toàn bộ trung tâm dữ liệu chính. | **AC 1:** Cấu hình replication Active-Active giữa 2 Data Centers (DC và DR).<br>**AC 2:** Khi thực hiện diễn tập DR, hệ thống dự phòng phải nhận toàn bộ tải và xử lý giao dịch bình thường trong vòng 15 phút. |
| **NFR-SCA-01** | **Scalability** (Khả năng mở rộng) | Hệ thống có khả năng tự động co giãn ngang (Horizontal Auto-scaling) khi tài nguyên CPU/Memory vượt ngưỡng 70%. | Ứng phó linh hoạt với lưu lượng truy cập biến động bất thường mà không cần can thiệp quản trị thủ công. | **AC 1:** Hệ thống triển khai trên K8s tự động scale-up số pod của AI Engine trong vòng 3 phút khi CPU sử dụng trung bình của node vượt quá 70%.<br>**AC 2:** Tự động scale-down về trạng thái ban đầu khi tải giảm để tối ưu chi phí hạ tầng. |
| **NFR-REL-01** | **Reliability** (Độ tin cậy) | Hệ thống đảm bảo tính nhất quán dữ liệu qua cơ chế Idempotency cho tất cả API giao dịch tạo CIF và tài khoản. | Ngăn chặn việc tạo CIF trùng lặp hoặc mở nhiều tài khoản thanh toán cho cùng một yêu cầu đăng ký khi có lỗi timeout. | **AC 1:** Mọi yêu cầu gọi đến Core Banking phải kèm theo `X-Idempotency-Key` duy nhất.<br>**AC 2:** Nếu gửi lại yêu cầu cùng khóa Idempotency do lỗi kết nối trước đó, Core Banking trả về cùng kết quả cũ thay vì tạo tài khoản mới. |
| **NFR-MNT-01** | **Maintainability** (Khả năng bảo trì) | Hệ thống được thiết kế theo kiến trúc Microservices và cho phép cập nhật, nâng cấp các mô hình AI độc lập mà không cần build lại toàn bộ app. | Giảm thiểu thời gian bảo trì và cập nhật các mô hình nhận dạng sinh trắc học mới theo xu hướng công nghệ (ví dụ cập nhật từ CCCD gắn chip lên xác thực sinh trắc học qua VNeID). | **AC 1:** AI Engine (OCR, Face Match) chạy như các container độc lập và kết nối qua REST API/gRPC.<br>**AC 2:** Việc thay thế model AI mới được thực hiện qua cấu hình config map hoặc deployment mới mà không gây downtime dịch vụ eKYC Orchestrator. |
| **NFR-LOG-01** | **Logging & Auditing** (Nhật ký & Kiểm toán) | Ghi log đầy đủ mọi sự kiện nghiệp vụ và kỹ thuật theo chuỗi hành trình giao dịch (End-to-End Audit Trail) sử dụng mã định danh duy nhất (Correlation ID). | Phục vụ công tác tra soát lỗi kỹ thuật, đối soát hậu kiểm rủi ro và tuân thủ các quy định của Cơ quan Thanh tra Giám sát Ngân hàng. | **AC 1:** Log chứa đầy đủ thông tin: `Timestamp`, `Correlation ID`, `Actor`, `Action`, `Device ID`, `Response Status` của từng bước.<br>**AC 2:** Log lưu trữ tập trung trên hệ thống ELK/Splunk và lưu giữ tối thiểu 05 năm theo Luật Ngân hàng. |
| **NFR-COMP-01** | **Compliance** (Tuân thủ) | Tuân thủ các quy định eKYC của Ngân hàng Nhà nước (Thông tư 16/2020/TT-NHNN) và Nghị định bảo vệ dữ liệu cá nhân (Decree 13/2023/ND-CP). | Đảm bảo tính hợp lý pháp lý cho tất cả tài khoản mở trực tuyến, tránh các khoản phạt hành chính và rủi ro pháp lý cho ABC Bank. | **AC 1:** Giới hạn hạn mức tài khoản eKYC tự động không quá 100 triệu VND/tháng.<br>**AC 2:** Có điều khoản đồng ý chia sẻ và xử lý thông tin cá nhân bắt buộc người dùng bấm xác nhận trước khi luồng eKYC chạy. |
| **NFR-USA-01** | **Usability** (Khả năng sử dụng) | Ứng dụng di động phải tích hợp hướng dẫn trực quan bằng hoạt họa (Animation) và hỗ trợ công nghệ đọc văn bản thành giọng nói (Text-to-Speech) để dẫn dắt người dùng. | Giảm thiểu rủi ro người dùng nhập sai/chụp sai do thiếu hiểu biết kỹ thuật, nâng cao tỷ lệ hoàn thành (Completion Rate). | **AC 1:** Giao diện camera có vòng tròn chỉ định màu sắc (Đỏ: chưa đúng vị trí, Xanh lá: hợp lệ tự động chụp).<br>**AC 2:** Tích hợp audio hướng dẫn tiếng Việt chuẩn giọng đọc Bắc và Nam theo định vị hoặc lựa chọn của người dùng. |

---

---

## 7. Assumptions (Các giả định kỹ thuật & nghiệp vụ)

*   **Thiết bị của khách hàng:** Giả định rằng khách hàng sử dụng điện thoại thông minh (smartphone) có camera trước và sau hoạt động bình thường, độ phân giải tối thiểu từ 5 Megapixels trở lên, hệ điều hành iOS từ phiên bản 14.0 trở lên hoặc Android từ phiên bản 9.0 trở lên.
*   **Chất lượng kết nối mạng:** Khách hàng có kết nối Internet ổn định (3G/4G/5G hoặc Wifi) với băng thông tối thiểu từ 2 Mbps trở lên trong suốt thời gian thực hiện quy trình eKYC.
*   **Sự sẵn sàng của Đối tác thứ ba:** Các nhà cung cấp dịch vụ hạ tầng mạng viễn thông (để gửi SMS OTP) hoạt động ổn định và thời gian trễ nhận tin nhắn không quá 10 giây.
*   **Giấy tờ hợp pháp:** Giả định rằng người dân Việt Nam có CCCD/CMND còn hiệu lực pháp lý, không bị hư hỏng vật lý quá mức (như rách nát, tẩy xóa các thông tin quan trọng hoặc ảnh chân dung bị nhòe không thể nhận dạng).

---

## 8. Business Rules (Quy định nghiệp vụ)

Các quy tắc nghiệp vụ dưới đây kiểm soát toàn bộ logic quyết định mở tài khoản tự động mà không cần phê duyệt thủ công:

| Mã quy tắc | Tên quy tắc | Nội dung quy định nghiệp vụ chi tiết | Hành động xử lý của hệ thống |
| :--- | :--- | :--- | :--- |
| **BR-01** | Độ tuổi mở tài khoản | Chỉ khách hàng là công dân Việt Nam từ đủ **18 tuổi** trở lên (tính theo ngày tháng năm sinh trên CCCD) mới được phép mở tài khoản qua luồng eKYC tự động này. | Nếu thông tin ngày sinh trích xuất từ OCR cho thấy khách hàng < 18 tuổi: Hệ thống lập tức dừng luồng đăng ký và thông báo: *"Dịch vụ mở tài khoản trực tuyến chỉ áp dụng cho khách hàng từ đủ 18 tuổi trở lên. Vui lòng đến chi nhánh gần nhất để được hỗ trợ."* |
| **BR-02** | Ràng buộc duy nhất (Unique Identity) | Mỗi số CCCD và mỗi Số điện thoại đăng ký chỉ được liên kết với duy nhất **01 mã khách hàng (CIF)** tại ABC Bank. | *   Nếu số CCCD hoặc Số điện thoại đã tồn tại trong Core Banking: Dừng luồng và thông báo: *"Thông tin này đã được đăng ký dịch vụ tại ABC Bank. Vui lòng đăng nhập ứng dụng hoặc liên kết lại tài khoản."* |
| **BR-03** | Ngưỡng sinh trắc học (Biometric Thresholds) | Thiết lập mức độ bảo mật cho việc đối soát và xác minh sinh trắc học để phòng ngừa rủi ro giả mạo danh tính. | *   **Ngưỡng trùng khớp ảnh chân dung (Face Similarity Match):** Phải đạt tối thiểu **>= 85.0%**.<br>*   **Ngưỡng thực thể sống (Liveness Score):** Phải đạt tối thiểu **>= 90.0%**.<br>*   Nếu bất kỳ chỉ số nào dưới ngưỡng quy định: Từ chối mở tài khoản tự động. |
| **BR-04** | Hạn mức giao dịch (eKYC Limit) | Tài khoản thanh toán được mở trực tuyến thông qua phương thức điện tử (eKYC) bị giới hạn hạn mức giao dịch theo quy định của Ngân hàng Nhà nước. | *   Hạn mức giao dịch ghi nợ tối đa là **100,000,000 VND/tháng/khách hàng**.<br>*   Để nâng hạn mức giao dịch cao hơn: Khách hàng phải thực hiện cuộc gọi xác thực Video Call (VKYC) qua ứng dụng hoặc trực tiếp mang giấy tờ đến Chi nhánh/Phòng giao dịch của ABC Bank để xác thực trực tiếp. |
| **BR-05** | Giới hạn số lần thử lại (Retry Limits) | Nhằm ngăn chặn các hành vi tấn công dò quét (Brute-force) hoặc cố tình thử nghiệm sinh trắc học giả mạo. | *   **Chụp ảnh giấy tờ:** Cho phép tối đa **3 lần** chụp lại trong một phiên. Quá 3 lần không đạt chất lượng: Hủy phiên và hướng dẫn ra quầy.<br>*   **Xác thực khuôn mặt:** Cho phép tối đa **2 lần** thực hiện lại. Nếu thất bại cả 2 lần: Tự động khóa tính năng eKYC của số điện thoại và thiết bị đó trong vòng **24 giờ**. |
| **BR-06** | Hạn hiệu lực của giấy tờ tùy thân | Giấy tờ tùy thân sử dụng để đăng ký eKYC phải còn thời hạn sử dụng tại thời điểm thực hiện đăng ký mở tài khoản. | Hệ thống so sánh thông tin ngày hết hạn (Expiry Date) trích xuất từ OCR với ngày giờ hiện tại của hệ thống. Nếu giấy tờ đã hết hạn hoặc thời hạn còn lại dưới **30 ngày**: Từ chối tiếp nhận và yêu cầu người dùng sử dụng giấy tờ mới nhất. |
| **BR-07** | Xử lý đối sánh danh sách hạn chế (AML/Sanction) | Tuyệt đối không cung cấp dịch vụ mở tài khoản cho các cá nhân nằm trong danh sách đen hoặc danh sách cấm vận quốc gia/quốc tế. | Khi có bất kỳ thông tin trùng khớp hoàn toàn (Họ tên + Ngày sinh + Số định danh) với danh sách AML/PEP/Sanctions: Hệ thống dừng quy trình mở tài khoản ngay lập tức, chuyển trạng thái hồ sơ sang "Blocked" và gửi cảnh báo tự động cho Bộ phận Phòng chống rửa tiền của Ngân hàng. |

---

## 9. Integration Mapping (Tích hợp Hệ thống)

Dưới đây là bảng đặc tả tích hợp luồng dữ liệu chính giữa eKYC Orchestrator với các hệ thống liên quan:

| Hệ thống đích | Giao thức truyền tin | Dữ liệu đầu vào (Input) | Dữ liệu đầu ra mong đợi (Output) | Tần suất |
| :--- | :--- | :--- | :--- | :--- |
| **AI Core Engine** | RESTful API (JSON) | Ảnh chụp CCCD (Mặt trước + Mặt sau), Video/Ảnh chân dung quét Liveness. | Thông tin OCR trích xuất, Điểm số Liveness (%), Điểm số Face Matching (%). | Thời gian thực (Real-time) |
| **Risk/Fraud Engine** | RESTful API (JSON) | Họ tên, Ngày sinh, Số CCCD, Số điện thoại, Device ID, Địa chỉ IP, Tọa độ GPS. | Risk Score (Low/Medium/High), Blacklist Match (True/False), PEP Status (True/False). | Thời gian thực (Real-time) |
| **Core Banking System** | RESTful API / gRPC (mTLS) | Họ tên, Ngày sinh, Số CCCD, Địa chỉ, SĐT, Email, Tệp tờ khai chữ ký điện tử. | CIF Number, Account Number, Ngày kích hoạt thành công. | Thời gian thực (Real-time) |
| **SMS/Email Gateway** | RESTful API (JSON) | Số điện thoại nhận, Địa chỉ Email nhận, Nội dung tin nhắn (Mã OTP hoặc Thông tin tài khoản). | Status Code (Success/Failed), Message ID. | Thời gian thực (Real-time) |
| **National Database (C06)** | RESTful API / Secure Gateway | Số CCCD, Họ tên, Ngày sinh, Ảnh quét NFC (nếu có hỗ trợ NFC). | Kết quả đối soát thông tin của Bộ Công an (Trùng khớp / Không trùng khớp). | Thời gian thực (Real-time) |
