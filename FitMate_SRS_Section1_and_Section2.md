# BÁO CÁO KỸ NGHỆ YÊU CẦU PHẦN MỀM (REQUIREMENTS ENGINEERING)
## BÀI TẬP LỚN – ASSIGNMENT 02: SOFTWARE REQUIREMENTS SPECIFICATION (SRS)
### ĐỀ TÀI: FITMATE (KHỎE CÙNG BẠN) – HỆ THỐNG QUẢN LÝ SỨC KHỎE CÁ NHÂN TÍCH HỢP CHATBOT AI VÀ KẾT NỐI HUẤN LUYỆN VIÊN (PT)

**Giảng viên hướng dẫn:** TS. Đặng Đức Hạnh  
**Nhóm thực hiện:** Nhóm 3  
**Danh sách thành viên:**
1. Doãn Minh Hải (24021454) – Nhóm trưởng (TV1)
2. Lê Ngọc Hoàng Bình (24021390) – Thành viên (TV2)
3. Lê Tuấn Anh (24021366) – Thành viên (TV3)
4. Nguyễn Quang Trung (22028270) – Thành viên (TV4)
5. Nguyễn Văn Hoàng (23021560) – Thành viên (TV5)

---

## REVISION HISTORY (LỊCH SỬ THAY ĐỔI TÀI LIỆU)

| Name (Người sửa) | Date (Ngày) | Reason For Changes (Lý do thay đổi) | Version (Phiên bản) |
| :--- | :---: | :--- | :---: |
| Nhóm 3 | 19/10/2026 | Hoàn thành Báo cáo Assignment 01: Khảo sát hiện trạng, vấn đề, cơ hội và các bên liên quan | 0.1 (Draft Proposal) |
| Doãn Minh Hải (TV1) | 12/11/2026 | Khởi tạo khung tài liệu SRS theo Template Karl Wiegers / IEEE do GV cấp; chuẩn hóa hệ thống quy ước mã định danh | 0.8 |
| Doãn Minh Hải (TV1) | 16/11/2026 | Hoàn thiện chi tiết Mục 1 (Introduction), Mục 2 (Overall Description) và Sơ đồ Ngữ cảnh (System Context Diagram) | 1.0 (Approved Section 1 & 2) |

---

# 1. INTRODUCTION (GIỚI THIỆU TỔNG QUAN)

Phần Mở đầu trình bày tổng quan cấu trúc tài liệu Đặc tả Yêu cầu Phần mềm (Software Requirements Specification – SRS) cho dự án FitMate, định hướng cách tra cứu và áp dụng cho các bên liên quan, thiết lập các quy ước định danh kỹ thuật và xác lập ranh giới phạm vi sản phẩm kế thừa trực tiếp từ Báo cáo Assignment 01.

### 1.1 Document Purpose (Mục đích tài liệu)
Tài liệu SRS này đặc tả đầy đủ các yêu cầu nghiệp vụ, yêu cầu chức năng, yêu cầu dữ liệu, giao diện kết nối bên ngoài và các thuộc tính chất lượng (yêu cầu phi chức năng) cho hệ thống **FitMate (Khỏe Cùng Bạn)** phiên bản phát hành **Release 1.0 (Bản cốt lõi)** và định hướng phân kỳ cho **Release 2.0 (PT Marketplace & Escrow)** cùng **Release 3.0 (AI Vision Body Analysis)**.

Tài liệu này được biên soạn cho các đối tượng độc giả chính:
1. **Đội ngũ Phát triển Phần mềm (Developers & Architects):** Làm căn cứ kiến trúc hệ thống, thiết kế cơ sở dữ liệu quan hệ/vector, lập trình API và hiện thực hóa logic nghiệp vụ.
2. **Đội ngũ Kiểm thử (QA/QC & Testers):** Cung cấp các tiêu chí khả kiểm (verifiable criteria) và điều kiện nghiệm thu để xây dựng kịch bản kiểm thử chấp nhận (Acceptance Test Cases - TC).
3. **Đơn vị Vận hành & Quản trị viên (Product Owner / Operations / Admin):** Căn cứ nghiệm thu sản phẩm, đối soát chính sách giữ tiền trung gian (Escrow) và quy trình kiểm duyệt tài liệu chuyên môn.
4. **Giảng viên và Người đánh giá dự án (Reviewers / Evaluators):** Đánh giá mức độ hoàn thiện các chuẩn đầu ra (CLO1, CLO2, CLO3, CLO4, CLO5) của môn Kỹ nghệ Yêu cầu Phần mềm.

---

### 1.2 Document Conventions (Quy ước tài liệu và Đặt mã Định danh)

#### 1.2.1 Tiêu chuẩn và Kiểu trình bày (Typographical Conventions)
* Tài liệu áp dụng chuẩn cấu trúc **Karl Wiegers / IEEE Std 830-1998 (ISO/IEC/IEEE 29148)**.
* **Mức độ bắt buộc:** Sử dụng các từ khóa chuẩn RFC 2119:
  * **PHẢI (SHALL / MUST):** Yêu cầu bắt buộc tuyệt đối, hệ thống không thể bàn giao nếu thiếu.
  * **NÊN (SHOULD):** Yêu cầu được khuyến nghị cao, có thể điều chỉnh nếu gặp rào cản kỹ thuật lớn.
  * **CÓ THỂ (MAY / COULD):** Tính năng tùy chọn, ưu tiên thấp hoặc triển khai ở các release sau.
* **Các thuật ngữ dữ liệu:** Viết hoa chữ cái đầu và in đậm (ví dụ: **Bản Ghi Sức Khỏe**, **Hồ Sơ PT**, **Giao Dịch Escrow**).
* **Mức độ ưu tiên:** Phân loại theo 3 mức chuẩn của Karl Wiegers: **Cao (High)**, **Trung bình (Medium)**, **Thấp (Low)**, tương thích với phân loại MoSCoW (Must, Should, Could) đã phân tích tại Assignment 01.

#### 1.2.2 Hệ thống Quy ước Đặt mã Định danh (Unique Identifier Conventions)
Để đảm bảo tính khả truy vết 2 chiều (Bidirectional Traceability) từ Mục tiêu kinh doanh $\leftrightarrow$ Yêu cầu sơ bộ $\leftrightarrow$ Tính năng hệ thống $\leftrightarrow$ Yêu cầu chức năng con $\leftrightarrow$ Quy tắc nghiệp vụ $\leftrightarrow$ Ca kiểm thử, toàn bộ các phần tử trong tài liệu SRS được thống nhất cấu trúc mã hóa tại Bảng 1.1:

**Bảng 1.1. Bảng quy ước mã định danh chuẩn hóa của dự án FitMate**

| Loại phần tử | Tiền tố (Prefix) | Cấu trúc định danh | Ví dụ minh họa | Ý nghĩa / Mô tả |
| :--- | :---: | :---: | :---: | :--- |
| **System Feature** *(Mục 3 SRS)* | **SF** | `SF-xx` | `SF-05` | 1 trong 10 Tính năng lớn của hệ thống (tương ứng `FE-01`..`FE-10` từ A1). |
| **Functional Requirement** | **FR** | `FR-xx.yy` | `FR-05.02` | Yêu cầu chức năng con thứ `yy` nằm trong System Feature thứ `xx`. |
| **Business Rule** | **BR** | `BR-xx` | `BR-11` | Quy tắc nghiệp vụ bắt buộc hệ thống phải tuân thủ (ví dụ: quy tắc hủy lịch trước 12h, hoa hồng 12%). |
| **Non-Functional Requirement** | **NFR** | `NFR-CAT-xx` | `NFR-SEC-01`<br>`NFR-PER-02`<br>`NFR-USA-01` | Yêu cầu phi chức năng/thuộc tính chất lượng (Mục 6 SRS), phân loại theo danh mục: `SEC` (Bảo mật/Riêng tư), `PER` (Hiệu năng), `USA` (Tính dễ dùng), `SAF` (An toàn y tế), `REL` (Độ tin cậy). |
| **Acceptance Test Case** | **TC** | `TC-xx` | `TC-08` | Kịch bản kiểm thử nghiệm thu dùng để kiểm chứng yêu cầu chức năng hoặc phi chức năng (Mục Đánh giá Yêu cầu). |
| **Domain Entity** *(Mục 4 SRS)* | **ENT** | `ENT-xx` | `ENT-03` | Thực thể dữ liệu miền (11 thực thể từ Phụ lục A của Assignment 01). |
| **Use Case** *(Mục 10 SRS)* | **UC** | `UC-xx` | `UC-09` | Trường hợp sử dụng trong Sơ đồ Use Case tổng quan và phân hệ. |

---

### 1.3 Project Scope (Phạm vi dự án)

#### 1.3.1 Tuyên bố Phạm vi Tổng thể
**FitMate (Khỏe Cùng Bạn)** là hệ sinh thái quản lý sức khỏe cá nhân đa nền tảng gồm **02 ứng dụng di động bản địa (Native Mobile Apps)**: *FitMate User App* (cho học viên), *FitMate PT App* (cho huấn luyện viên freelancer) và **01 cổng thông tin quản trị Web (Admin Web Portal)**:
* **FitMate User App:** Vận hành trên iOS và Android, tự động hóa đồng bộ dữ liệu sinh trắc và vận động từ kho sức khỏe trên thiết bị (*Apple HealthKit* / *Google Health Connect*), cung cấp công cụ nhật ký dinh dưỡng chuyên biệt cho các món ăn Việt Nam, sinh kế hoạch ăn uống và luyện tập (gym, calisthenics) tự điều chỉnh hằng tuần, tích hợp Chatbot AI tư vấn 100% có trích dẫn nguồn kiểm duyệt y tế (RAG), và sàn kết nối PT 1-1 có bảo vệ thanh toán qua ví giữ tiền trung gian (Escrow).
* **FitMate PT App:** Vận hành trên thiết bị di động dành riêng cho PT freelancer, cung cấp Bảng điều khiển (Dashboard) theo dõi học viên tập trung, tự động cảnh báo học viên bỏ ghi nhận $\ge 3$ ngày, quản lý lịch hẹn kèm quy tắc bảo vệ khi hủy lịch sát giờ ($< 12\text{h}$), kênh chat realtime gắn liền với giáo án và ví đối soát thu nhập minh bạch mức phí hoa hồng 10–15%.
* **FitMate Admin Web:** Cổng Web dành cho ban quản trị và chuyên gia nội dung để quản lý kho tri thức RAG (upload, kiểm duyệt, băm vector), kiểm duyệt hồ sơ và cấp chứng chỉ PT theo cơ chế 2 mức, giám sát log an toàn AI và đóng vai trò trọng tài xử lý khiếu nại/hoàn tiền giao dịch Escrow.

#### 1.3.2 Liên kết Mục tiêu Kinh doanh (Business Objectives) và Lộ trình Phân kỳ Release
Hệ thống được thiết kế để giải quyết triệt để 5 vấn đề cốt lõi (`V1`–`V5`) và hiện thực hóa 4 mục tiêu kinh doanh (`BO-1`–`BO-4`) đã được lượng hóa tại Assignment 01:
* **BO-1:** Giúp người dùng đạt mục tiêu thể chất an toàn qua kế hoạch tự điều chỉnh hằng tuần ($\ge 5.000$ user sau 6 tháng, Retention Rate sau 30 ngày $\ge 40\%$).
* **BO-2:** Tạo nguồn thu bền vững từ hoa hồng kết nối khóa tập 1-1 và gói thuê bao Premium ($\ge 100$ PT xác minh, $\ge 300$ khóa tập giao dịch qua Escrow).
* **BO-3:** Giảm thiểu tối thiểu 30% thời gian PT quản lý học viên thủ công so với Zalo/Google Sheets.
* **BO-4:** Bảo đảm 100% câu trả lời tư vấn sức khỏe của AI có trích dẫn nguồn tài liệu đã qua kiểm duyệt chuyên môn.

**Bảng 1.2. Ma trận phân bổ phạm vi 10 Tính năng hệ thống theo Lộ trình Phát hành (Release Scope Roadmap)**

| Mã SF | Tên Tính năng Hệ thống (System Feature) | Release 1.0 (MVP Cốt lõi) | Release 2.0 (PT Marketplace) | Release 3.0 (AI Vision) | Truy vết Mục tiêu & Nhu cầu |
| :---: | :--- | :---: | :---: | :---: | :--- |
| **SF-01** | Hồ sơ sức khỏe, Mục tiêu & Sàng lọc an toàn PAR-Q+ | **X** | | | BO-1, BO-4 / N3, N14, N16 |
| **SF-02** | Đồng bộ Health trên máy & Quản lý Phân quyền riêng tư | **X** | | | BO-1 / N2, N4, N14, N15 |
| **SF-03** | Tính BMR/TDEE & Nhật ký Dinh dưỡng Món Việt nhanh | **X** | | (Nâng cao AI) | BO-1 / N1, N3, N6 |
| **SF-04** | Kế hoạch Luyện tập & Chế độ ăn Tự điều chỉnh hằng tuần | **X** | | | BO-1, BO-3 / N3, N13 |
| **SF-05** | Chatbot AI RAG Trích dẫn nguồn 100% & Sàng lọc chấn thương | **X** | | | BO-4 / N3, N11, N16 |
| **SF-06** | Phân tích Thay đổi Hình thể qua Ảnh Cơ thể (Body Photo AI) | | | **X** | BO-1 / N3, N4, N14 |
| **SF-07** | Sàn Giao dịch PT Freelancer & Ví Giữ tiền Escrow theo buổi | | **X** | | BO-2, BO-3 / N5, N7, N8, N9 |
| **SF-08** | Kênh Trò chuyện (Chat in-app) PT – Học viên gắn với Giáo án | | **X** | | BO-3 / N7, N9 |
| **SF-09** | Cổng Quản trị Vận hành, Duyệt RAG & Đối soát (Admin Web) | **X** *(RAG, User)* | **X** *(PT, Escrow)* | | BO-2, BO-4 / N10, N11, N12 |
| **SF-10** | Duy trì Động lực: Nhắc nhở thông minh, Chuỗi Streak & Huy hiệu | **X** *(Streak, Nhắc)* | | **X** *(Huy hiệu)* | BO-1 / N3, N13 |

#### 1.3.3 Ranh giới Loại trừ (Out of Scope / Limitations)
Hệ thống FitMate **KHÔNG** bao gồm các phạm vi sau trong bản đặc tả này:
1. Không chẩn đoán bệnh lý, không kê đơn thuốc điều trị và không thay thế ý kiến chuyên khoa y tế.
2. Không sản xuất, kinh doanh hoặc kết nối trực tiếp phần cứng thiết bị đeo (chỉ đọc gián tiếp qua API của Apple Health và Google Health Connect).
3. Không cung cấp phòng tập vật lý, không quản lý trang thiết bị phòng gym và không tổ chức lớp tập nhóm trực tiếp.
4. Không triển khai tính năng gọi video call hoặc livestream buổi tập trực tuyến (buổi tập kèm cặp diễn ra trực tiếp tại phòng gym/nhà riêng, hoặc PT tương tác qua chat/audio).

---

### 1.4 References (Tài liệu tham khảo)
1. **Trường ĐHKHTN / ĐH Công nghệ – ĐHQGHN:** Báo cáo Bài tập nhóm Assignment 01: *Khảo sát hiện trạng, vấn đề, cơ hội và các bên liên quan – Dự án FitMate (Khỏe Cùng Bạn)*, Nhóm 3 (Doãn Minh Hải, Lê Ngọc Hoàng Bình, Lê Tuấn Anh, Nguyễn Quang Trung, Nguyễn Văn Hoàng), hoàn thành ngày 19/10/2026.
2. **IEEE Computer Society:** *IEEE Std 830-1998 – Recommended Practice for Software Requirements Specifications* & *ISO/IEC/IEEE 29148:2018 Systems and software engineering — Life cycle processes — Requirements engineering*.
3. **Karl E. Wiegers & Joy Beatty:** *Software Requirements (3rd Edition)*, Microsoft Press, 2013.
4. **Chính phủ nước CHXHCN Việt Nam:** 
   * *Nghị định số 13/2023/NĐ-CP* ngày 17/04/2023 về Bảo vệ dữ liệu cá nhân.
   * *Nghị định số 356/2025/NĐ-CP* hướng dẫn Luật Bảo vệ dữ liệu cá nhân (hiệu lực từ 01/01/2026).
5. **Apple Inc.:** *Apple Developer Documentation – HealthKit Framework & Protecting User Privacy*, tra cứu tại `developer.apple.com/documentation/healthkit`.
6. **Google LLC:** *Android Developers Guide – Google Health Connect SDK*, tra cứu tại `developer.android.com/health-and-fitness/guides/health-connect`.
7. **Viện Dinh Dưỡng Quốc Gia (Bộ Y Tế Việt Nam):** *Bảng thành phần thực phẩm Việt Nam (Vietnamese Food Composition Table)*, NXB Y học.
8. **American College of Sports Medicine (ACSM):** *ACSM's Guidelines for Exercise Testing and Prescription (11th Edition)* & Bảng câu hỏi sàng lọc an toàn vận động quốc tế *PAR-Q+ (Physical Activity Readiness Questionnaire for Everyone)*.
9. **Mã nguồn và Live Demo dự án:** 
   * GitHub Repository: `https://github.com/mhaiisme/FitMate`
   * Bản Live Interactive Prototype: `https://mhaiisme.github.io/FitMate/`

---

# 2. OVERALL DESCRIPTION (MÔ TẢ TỔNG QUAN HỆ THỐNG)

Mục này xác định bối cảnh tồn tại của FitMate trong hệ sinh thái phần mềm, định nghĩa các luồng tương tác với hệ thống bên ngoài qua Sơ đồ Ngữ cảnh, phân loại các lớp người dùng, xác định môi trường vận hành cùng các ràng buộc và giả định chi phối thiết kế.

### 2.1 Product Perspective (Bối cảnh và Ranh giới Sản phẩm)
FitMate là một hệ thống phần mềm hoàn toàn mới (New Product), độc lập, hoạt động theo mô hình lai (Hybrid Ecosystem) kết hợp giữa trí tuệ nhân tạo (AI RAG Engine) và sự tương tác giữa con người với con người (PT Marketplace). 

Hệ thống không vận hành biệt lập mà đóng vai trò **Trung tâm tích hợp dữ liệu** kết nối giữa 3 đối tượng người dùng (Học viên, PT freelancer, Quản trị viên) với các nền tảng công nghệ sẵn có của hệ điều hành di động (Apple HealthKit, Google Health Connect), hạ tầng trí tuệ nhân tạo tạo sinh (LLM/Vision Cloud APIs) và cổng trung gian thanh toán tài chính (Escrow Payment Gateway).

#### Sơ đồ Ngữ cảnh Hệ thống (System Context Diagram)
Sơ đồ Ngữ cảnh (Hình 2.1) mô tả ranh giới của hệ thống FitMate ở trung tâm, bao gồm 3 phân hệ ứng dụng (`FitMate User App`, `FitMate PT App`, `FitMate Admin Web`) và các luồng thông tin trao đổi 2 chiều với 6 tác nhân ngoài (External Entities/Actors):

```mermaid
flowchart TD
    subgraph FITMATE_SYSTEM ["HỆ THỐNG FITMATE (KHỎE CÙNG BẠN)"]
        direction TB
        USER_APP["📱 FitMate User App<br/>(iOS & Android Native)"]
        PT_APP["📲 FitMate PT App<br/>(Mobile Freelancer)"]
        ADMIN_WEB["💻 FitMate Admin Web<br/>(Portal Quản trị & RAG)"]
        CORE_BACKEND["⚙️ FitMate Cloud Backend & Module AI<br/>(Business Logic, RAG Engine, Escrow Engine)"]
        
        USER_APP <--> CORE_BACKEND
        PT_APP <--> CORE_BACKEND
        ADMIN_WEB <--> CORE_BACKEND
    end

    %% External Entities
    ACTOR_USER(["👤 Học viên / Người dùng<br/>(End User - S1)"])
    ACTOR_PT(["🏋️ Huấn luyện viên Freelancer<br/>(PT - S2)"])
    ACTOR_ADMIN(["👨‍💼 Quản trị viên & Chuyên gia<br/>(Admin & Expert - S3/S10)"])
    EXT_HEALTH["⌚ Kho Dữ liệu Sức khỏe trên máy<br/>(Apple HealthKit / Google Health Connect - S6)"]
    EXT_AI["🧠 Dịch vụ AI & Cloud Vision<br/>(OpenAI / Gemini LLM API - S9)"]
    EXT_PAYMENT["💳 Cổng Thanh toán & Ngân hàng<br/>(VietQR / MoMo / VNPay Escrow - S8)"]

    %% Data Flows
    ACTOR_USER -- "1. Khai báo hồ sơ, PAR-Q+, bữa ăn món Việt<br/>2. Cấp quyền chia sẻ dữ liệu có chọn lọc<br/>3. Đặt lịch, nạp tiền khóa tập Escrow, hỏi RAG" --> USER_APP
    USER_APP -- "4. Thực đơn & lịch tập tự điều chỉnh<br/>5. Câu trả lời RAG trích nguồn, trạng thái buổi tập" --> ACTOR_USER

    EXT_HEALTH -- "6. Đồng bộ số bước, nhịp tim, giấc ngủ, calo tiêu hao (khi User cấp quyền)" --> USER_APP

    ACTOR_PT -- "7. Nộp chứng chỉ, đăng gói tập<br/>8. Chỉnh giáo án, duyệt lời khuyên AI chấn thương<br/>9. Nhắc học viên 1-chạm, xác nhận buổi tập" --> PT_APP
    PT_APP -- "10. Dashboard tuân thủ học viên, cảnh báo bỏ log<br/>11. Doanh thu giải ngân (trừ 12% hoa hồng)" --> ACTOR_PT

    ACTOR_ADMIN -- "12. Tải lên tài liệu y học, kiểm duyệt chứng chỉ PT<br/>13. Phán quyết tranh chấp khiếu nại Escrow" --> ADMIN_WEB
    ADMIN_WEB -- "14. Báo cáo vận hành, log câu trả lời AI, đối soát tài chính" --> ACTOR_ADMIN

    CORE_BACKEND -- "15. Prompt kèm ngữ cảnh tài liệu chuyên môn đã duyệt" --> EXT_AI
    EXT_AI -- "16. Phản hồi tư vấn, kết quả nhận diện món Việt/ảnh body" --> CORE_BACKEND

    CORE_BACKEND -- "17. Yêu cầu giữ tiền (Hold), giải ngân theo buổi, hoàn tiền" --> EXT_PAYMENT
    EXT_PAYMENT -- "18. Trạng thái thanh toán thành công, biến động số dư Escrow" --> CORE_BACKEND

    %% Styling
    style FITMATE_SYSTEM fill:#f8fafc,stroke:#0f172a,stroke-width:2px;
    style CORE_BACKEND fill:#e2e8f0,stroke:#334155,stroke-width:2px;
    style USER_APP fill:#ecfdf5,stroke:#059669,stroke-width:2px;
    style PT_APP fill:#f0f9ff,stroke:#0284c7,stroke-width:2px;
    style ADMIN_WEB fill:#eef2ff,stroke:#4f46e5,stroke-width:2px;
    style ACTOR_USER fill:#d1fae5,stroke:#059669;
    style ACTOR_PT fill:#bae6fd,stroke:#0284c7;
    style ACTOR_ADMIN fill:#e0e7ff,stroke:#4f46e5;
    style EXT_HEALTH fill:#fef3c7,stroke:#d97706;
    style EXT_AI fill:#fce7f3,stroke:#db2777;
    style EXT_PAYMENT fill:#ffedd5,stroke:#ea580c;
```
*Hình 2.1. Sơ đồ Ngữ cảnh Hệ thống FitMate (System Context Diagram)*

---

### 2.2 User Classes and Characteristics (Các Lớp Người dùng và Đặc điểm)
Dựa trên hồ sơ stakeholder tại Bảng 4.1 và Phụ lục F của Assignment 01, hệ thống FitMate phân loại thành 4 lớp người dùng cụ thể với các đặc điểm, trình độ kỹ thuật và tần suất tương tác tại Bảng 2.1:

**Bảng 2.1. Bảng phân loại các lớp người dùng của hệ thống FitMate**

| Lớp người dùng (User Class) | Nhóm Stakeholder | Tỷ lệ & Mức độ ưu tiên | Trình độ công nghệ & Đặc điểm hành vi | Phân hệ tương tác chính | Nhu cầu và Kỳ vọng cốt lõi |
| :--- | :---: | :---: | :--- | :---: | :--- |
| **Học viên / Người dùng cá nhân (Student / User)** | S1 | **Lớp ưu tiên số 1 (Favored Class)**<br>(Chiếm ~85% người dùng) | Trình độ công nghệ phổ thông; 72,2% trong độ tuổi 18–24 (sinh viên/văn phòng); dùng smartphone hằng ngày; 47,2% có smartwatch; thiếu kiên nhẫn khi nhập liệu thủ công ($91,7\%$ chỉ chấp nhận $\le 1\text{--}3$ phút/bữa). | FitMate User App (Mobile) | Ghi món Việt cực nhanh; tự tính calo; kế hoạch tự điều chỉnh tuần; tư vấn AI tin cậy có nguồn; thuê PT minh bạch không sợ mất tiền cọc. |
| **Huấn luyện viên Thể hình (PT Freelancer)** | S2 | **Lớp ưu tiên số 2**<br>(Chiếm ~12% người dùng) | Trình độ công nghệ trung bình khá; sử dụng smartphone thường xuyên (Zalo, TikTok, Instagram); quen dạy kèm trực tiếp; gặp áp lực lớn trong việc ghi nhớ lịch và nhắn tin nhắc nhở học viên ăn uống thủ công. | FitMate PT App (Mobile) | Dashboard gom dữ liệu học viên một nơi; cảnh báo khi học viên bỏ ghi nhật ký $\ge 3$ ngày; hoa hồng hợp lý ($10\text{--}15\%$); thu tiền tự động bảo vệ qua Escrow. |
| **Quản trị viên Hệ thống (System Admin)** | S3 | Lớp thứ cấp<br>(Chiếm ~2% người dùng) | Trình độ công nghệ cao; có kỹ năng quản trị dữ liệu, vận hành hệ thống phần mềm và quản lý rủi ro giao dịch. | FitMate Admin Web (Portal) | Công cụ băm vector và duyệt tài liệu tri thức RAG dễ dùng; quy trình kiểm tra chứng chỉ PT tiện lợi; xử lý khiếu nại tranh chấp minh bạch. |
| **Chuyên gia Dinh dưỡng & Y tế (Medical Expert)** | S10 | Lớp thứ cấp<br>(Chiếm ~1% người dùng) | Chuyên môn sâu về y học vận động, dinh dưỡng lâm sàng; thận trọng cao về mặt an toàn y tế và trách nhiệm pháp lý của lời khuyên. | FitMate Admin Web (Portal) | Kiểm định tính chuẩn xác của các tài liệu RAG; phê duyệt bộ lọc an toàn sàng lọc chấn thương/bệnh lý. |

---

### 2.3 Operating Environment (Môi trường Vận hành)
Để đáp ứng đặc tính bản địa hóa và đảm bảo tính liên tục của dữ liệu sức khỏe, môi trường vận hành của FitMate được phân bổ theo 3 tầng công nghệ:

#### 2.3.1 Tầng Client (Ứng dụng Người dùng & PT)
* **FitMate User App:**
  * Hệ điều hành iOS: Hỗ trợ từ iOS 15.0 trở lên; tích hợp native qua **Apple HealthKit Framework** (yêu cầu iPhone 8 trở lên; khuyến nghị có Apple Watch chạy watchOS 8+).
  * Hệ điều hành Android: Hỗ trợ từ Android 10 (API Level 29) trở lên; tích hợp qua **Google Health Connect SDK** (tích hợp sẵn từ Android 14; Android 10–13 yêu cầu cài ứng dụng Health Connect từ Google Play Store).
* **FitMate PT App:**
  * Chạy trên nền tảng di động iOS 15.0+ hoặc Android 10.0+; tối ưu hóa cho màn hình cảm ứng di động hiển thị danh sách học viên và nhắn tin thời gian thực.
* **FitMate Admin Web:**
  * Vận hành trên các trình duyệt Web hiện đại chuẩn HTML5/CSS3 (Google Chrome $\ge 110$, Mozilla Firefox $\ge 110$, Apple Safari $\ge 16$, Microsoft Edge $\ge 110$); giao diện Responsive hỗ trợ độ phân giải màn hình từ $1280 \times 720$ trở lên.

#### 2.3.2 Tầng Server & Backend Hạ tầng Đám mây
* **Hệ điều hành máy chủ:** Linux (Ubuntu 22.04 LTS / Debian 12).
* **Môi trường thực thi ứng dụng:** Node.js (LTS v20+) hoặc Python 3.11+.
* **Hệ cơ sở dữ liệu:**
  * CSDL Quan hệ (Relational DB): PostgreSQL 15+ (lưu trữ thông tin người dùng, giao dịch Escrow, lịch hẹn, nhật ký bữa ăn).
  * CSDL Vector (Vector Store): pgvector hoặc Qdrant/ChromaDB (lưu trữ các mẩu tài liệu tri thức y tế phục vụ cơ chế RAG).
  * Bộ nhớ đệm (Caching): Redis 7.x (quản lý session, xếp hàng thông báo đẩy và rate-limiting API).
* **Kết nối mạng & Truyền thông:** Toàn bộ dữ liệu truyền tải bắt buộc qua giao thức bảo mật **HTTPS (TLS 1.3)**; kết nối tin nhắn realtime giữa PT và Học viên qua giao thức **WebSocket (WSS)**; dịch vụ thông báo đẩy (Push Notifications) qua Apple APNs và Google Firebase Cloud Messaging (FCM).

---

### 2.4 Design and Implementation Constraints (Ràng buộc Thiết kế và Hiện thực)
Hệ thống FitMate chịu sự chi phối trực tiếp của 6 ràng buộc cốt lõi (`RB1` đến `RB6`) đã được nhận diện tại Assignment 01:

1. **Ràng buộc Pháp lý về Dữ liệu Cá nhân (`RB1` - Legal Constraint):**
   * Dữ liệu sức khỏe (nhịp tim, bước chân, cân nặng), ảnh cơ thể và lịch sử giao dịch tài chính được phân loại là **Dữ liệu cá nhân nhạy cảm** theo quy định của *Nghị định 13/2023/NĐ-CP* và *Nghị định 356/2025/NĐ-CP* (hiệu lực từ 01/01/2026).
   * Hệ thống **PHẢI** mã hóa dữ liệu nhạy cảm ở trạng thái nghỉ (At-Rest) bằng thuật toán **AES-256** và ở trạng thái truyền tải (In-Transit) bằng **TLS 1.3**.
   * Hệ thống **PHẢI** hỗ trợ cơ chế rút lại sự đồng ý xử lý dữ liệu (phản hồi $\le 2$ ngày làm việc, thực hiện $\le 15$ ngày) và quyền yêu cầu xóa vĩnh viễn dữ liệu (hoàn tất trong $\le 20$ ngày).
2. **Ràng buộc Nền tảng Apple & Google (`RB2` - Platform SDK Constraint):**
   * *Apple HealthKit:* Theo chính sách bảo vệ quyền riêng tư của Apple, khi người dùng từ chối cấp quyền đọc một loại chỉ số (ví dụ nhịp tim), hệ điều hành sẽ trả về mảng rỗng thay vì báo lỗi. Ứng dụng **PHẢI** hiển thị trạng thái *"Chưa có dữ liệu"* thay vì báo lỗi hệ thống (Minh chứng lỗi `DEF-01`).
   * Tuyệt đối không sử dụng dữ liệu thu thập từ HealthKit/Health Connect cho mục đích quảng cáo hoặc bán cho bên thứ ba.
3. **Ràng buộc An toàn Y tế & Trách nhiệm Nội dung AI (`RB4` - Medical Safety Constraint):**
   * Module Chatbot AI tuyệt đối **KHÔNG ĐƯỢC PHÉP** tự ý kê đơn thuốc, không đưa ra phác đồ điều trị bệnh lý và không thay thế tư vấn của bác sĩ y khoa.
   * Khi người dùng hỏi về các triệu chứng chấn thương (đau nhói, rách cơ, viêm khớp) hoặc bệnh lý nền, Chatbot **BẮT BUỘC** phải kích hoạt quy tắc an toàn: từ chối phác đồ tự tập nặng, hiển thị cảnh báo y tế và chuyển tiếp thông tin sang cho PT/bác sĩ phụ trách (`REQ-04`).
4. **Ràng buộc Tài nguyên & Ngân sách Sinh viên (`RB5` - Resource & Budget Constraint):**
   * Đội ngũ phát triển gồm 05 thành viên sinh viên với ngân sách 0 đồng. Mọi dịch vụ điện toán đám mây và mô hình LLM API (OpenAI/Gemini) phải được tối ưu trong hạn mức gói miễn phí (Free Tier) hoặc gói tài trợ sinh viên. Vì vậy, các tính năng nặng về chi phí xử lý thị giác máy tính như phân tích ảnh body định kỳ (`FE-6`) được lùi sang Release 3.0.
5. **Ràng buộc Bản địa hóa Món ăn Việt Nam (`RB6` - Localization Constraint):**
   * Dữ liệu dinh dưỡng món ăn phải bám sát cơ sở dữ liệu ẩm thực Việt Nam (sử dụng chuẩn số liệu từ Viện Dinh Dưỡng Quốc Gia) và đơn vị tính theo thói quen bản địa (tô, bát, đĩa, ổ, lạng, gram).
6. **Ràng buộc Phê duyệt Cửa hàng Ứng dụng (`RB3` - App Store Guidelines):**
   * Tuân thủ hướng dẫn Apple App Store Review Guidelines (Mục 5.1.3 về Health and Health Research) và Google Play Policy về Health Apps, bao gồm việc cung cấp đường link Chính sách quyền riêng tư (Privacy Policy) công khai và cơ chế xóa tài khoản trực tiếp trong ứng dụng.

---

### 2.5 Assumptions and Dependencies (Các Giả định và Sự Phụ thuộc)

#### 2.5.1 Các Giả định (Assumptions)
1. **Sự hợp tác của Người dùng (User Compliance):** Giả định rằng người dùng cung cấp thông tin trung thực về chiều cao, cân nặng, tiền sử chấn thương trong bảng hỏi PAR-Q+ và chủ động duy trì thói quen đeo thiết bị/ghi nhận bữa ăn để hệ thống có đủ dữ liệu tính toán.
2. **Quyền Đọc Dữ liệu Thiết bị:** Giả định rằng đa số người dùng ($>80\%$) sẽ đồng ý cấp quyền đọc chỉ số bước chân và calo tiêu hao từ Apple Health hoặc Health Connect khi được giải thích rõ mục đích tại màn hình Onboarding.
3. **Tính Chính xác của Tài liệu Tri thức:** Giả định rằng các tài liệu chuyên môn được Admin tải lên kho RAG (từ Viện Dinh Dưỡng, ACSM, NSCA) là nguồn tri thức chân lý (Ground Truth) chuẩn xác, không chứa mâu thuẫn chuyên môn nghiêm trọng.
4. **Chính sách Giữ tiền Theo Buổi (Escrow Acceptance):** Giả định rằng mô hình giữ tiền trung gian giải ngân theo buổi tập được cả học viên và PT freelancer chấp nhận như một giải pháp bảo vệ quyền lợi đôi bên (đã được kiểm chứng qua khảo sát Q15: điểm quan trọng 3,17/5 và phỏng vấn PV-PT01 chấp nhận hoa hồng $10\text{--}15\%$).

#### 2.5.2 Sự Phụ thuộc vào Hệ thống Bên ngoài (Dependencies)
1. **Phụ thuộc vào Apple HealthKit & Google Health Connect:** Tính năng tự động đồng bộ phụ thuộc hoàn toàn vào tính sẵn sàng và sự ổn định của các API nền tảng này trên thiết bị người dùng.
2. **Phụ thuộc vào Nhà cung cấp Mô hình Ngôn ngữ Lớn (LLM API Providers):** Tính năng RAG Chatbot phụ thuộc vào thời gian phản hồi (Latency $\le 4\text{s}$) và tỷ lệ sẵn sàng (SLA $\ge 99\%$) của dịch vụ API từ OpenAI (GPT-4o-mini) hoặc Google (Gemini 1.5 Flash).
3. **Phụ thuộc vào Cổng Thanh toán Trung gian:** Quy trình giữ tiền và giải ngân Escrow phụ thuộc vào sự liên thông API của cổng thanh toán nội địa (VNPay, MoMo hoặc hệ thống VietQR Napas).
4. **Phụ thuộc vào Kết nối Internet:** Ứng dụng yêu cầu kết nối mạng (Wi-Fi/4G/5G) để đồng bộ dữ liệu về máy chủ, hỏi đáp Chatbot và cập nhật lịch hẹn. Tuy nhiên, tính năng ghi nhận bữa ăn và xem kế hoạch tập luyện tuần gần nhất phải hỗ trợ chế độ lưu tạm ngoại tuyến (Offline Caching) và tự động đồng bộ lại khi có mạng.

---

## BẢN ĐỐI CHIẾU SỰ KHỚP NỐI VỚI BÁO CÁO ASSIGNMENT 01

| Hạng mục tại Báo cáo Assignment 01 | Vị trí phản ánh trong Mục 1 & Mục 2 SRS | Ý nghĩa kỹ thuật |
| :--- | :---: | :--- |
| **Bảng 1.1: 4 Mục tiêu kinh doanh (`BO-1` đến `BO-4`)** | Mục 1.3.2 | Lượng hóa mục tiêu thành chỉ số thành công cho các bản Release. |
| **Bảng 2.4: Đặc tính kỹ thuật Apple HealthKit & Health Connect** | Mục 2.3.1 & Mục 2.4 (RB2) | Chuyển hóa ràng buộc hệ điều hành thành quy tắc xử lý rỗng `DEF-01`. |
| **Mục 2.4: Nghị định 13/2023 & Nghị định 356/2025/NĐ-CP** | Mục 2.4 (RB1) | Xác lập các ngưỡng cam kết SLA pháp lý (2 ngày, 15 ngày, 20 ngày). |
| **Bảng 4.1: Ma trận 10 Stakeholder (`S1` đến `S10`)** | Mục 2.2 | Xác định Favored User Class (Học viên S1) và phân loại lớp người dùng. |
| **Phụ lục A: Sơ đồ Miền (11 Entities, 6 Agents)** | Mục 2.1 (Sơ đồ Ngữ cảnh) | Ánh xạ 6 tác nhân miền vào Sơ đồ Ngữ cảnh và phân hệ giao tiếp. |
| **Bảng 5.7: Lộ trình 10 Tính năng (`FE-1` đến `FE-10`)** | Mục 1.3.2 (Bảng 1.2) | Chuẩn hóa mã hóa sang 10 System Features (`SF-01` đến `SF-10`). |
