# Dự án Tự Động Hóa Hệ Thống Quản Lý Hành Chính Nhân Sự

Chào mừng bạn đến với dự án Tự Động Hóa Hệ Thống Quản Lý Phòng Hành Chính Nhân Sự. Dự án này được thiết kế nhằm mục đích số hóa và tối ưu hóa các quy trình nhân sự, giảm thiểu thao tác thủ công, tăng cường tính chính xác và hiệu suất làm việc của bộ phận HR.

## 🌟 Mục Tiêu Dự Án
- Tự động hóa các quy trình thủ công lặp đi lặp lại trong quản lý nhân sự.
- Quản lý hiệu quả dữ liệu nhân sự, KPI và hệ thống tính lương.
- Đảm bảo tính minh bạch, nhanh chóng và chính xác trong việc tính lương thông qua các công cụ tự động hóa.

---

## 🏗️ Khung Tài Liệu: Kiến Trúc Tích Hợp Make.com & Google Sheets

Phần này mô tả cấu trúc luồng dữ liệu (workflow) và kiến trúc hệ thống sử dụng **Make.com** kết hợp với **Google Sheets** để tự động xử lý bảng KPI và tính lương hàng tháng.

### 1. Tổng Quan Kiến Trúc
Hệ thống sử dụng Make.com đóng vai trò là trung tâm điều phối tự động (Automation Hub), kết nối các nguồn dữ liệu (như bảng chấm công, form đánh giá KPI) và xử lý, sau đó tự động cập nhật vào cơ sở dữ liệu trên Google Sheets để lập bảng lương.

### 2. Sơ Đồ Luồng Xử Lý (Workflow Pipeline)

#### Bước 2.1: Thu Thập Dữ Liệu Đầu Vào (Data Ingestion)
- **Nguồn dữ liệu:** Webhook, Google Forms, hoặc API từ hệ thống chấm công/ERP.
- **Hoạt động:** Make.com sẽ thiết lập các Trigger (ví dụ: "Watch Responses" hoặc "Custom Webhook") để nhận dữ liệu ngay khi có đánh giá KPI mới hoặc dữ liệu chấm công cuối tháng.

#### Bước 2.2: Xử Lý và Chuẩn Hóa Dữ Liệu KPI (Data Processing)
- **Công cụ Make.com:** Sử dụng các module Text Parser, Array Iterator, Router và Set Variable.
- **Logic xử lý:**
  - Trích xuất thông tin nhân sự (Mã NV, Tên).
  - So sánh kết quả thực tế với chỉ tiêu chuẩn (Target KPI).
  - Tính toán tỷ lệ phần trăm hoàn thành KPI và quy đổi ra điểm thưởng/phạt tương ứng.

#### Bước 2.3: Tự Động Hóa Tính Lương qua Google Sheets (Salary Automation)
- **Cấu trúc Google Sheets:**
  - `Master Data`: Danh sách nhân viên, thông tin cơ bản, mức lương cơ sở, hệ số phụ cấp.
  - `KPI Records`: Bảng lưu trữ lịch sử và điểm KPI hàng tháng do Make.com đẩy về.
  - `Payroll Dashboard`: Bảng lương tổng hợp cuối cùng.
- **Thao tác của Make.com:**
  - Dùng module **Google Sheets -> Search Rows** để tra cứu mã nhân viên trong `Master Data`.
  - Dùng module **Google Sheets -> Add a Row** hoặc **Update a Row** để điền điểm KPI, số ngày công đã chuẩn hóa vào sheet `Payroll Dashboard`.
  - Google Sheets sẽ sử dụng các công thức có sẵn (ví dụ: `VLOOKUP`, `SUMIFS`, công thức tính thuế/Bảo hiểm) để tính toán tự động ra mức lương thực nhận (Net Salary).

#### Bước 2.4: Phân Phối và Thông Báo (Notification & Payslip)
- Sau khi bảng lương hoàn thiện, một kịch bản (scenario) khác trên Make.com có thể được kích hoạt để tạo file PDF Phiếu Lương (Payslip) từ Google Docs template.
- Sử dụng module **Gmail** hoặc **Slack/Zalo ZNS** để tự động gửi phiếu lương bảo mật đến từng nhân viên.

### 3. Yêu Cầu Triển Khai (Prerequisites)
- Tài khoản Make.com được cấp quyền tạo các Scenario.
- Tài khoản Google Workspace/Gmail quản lý các file Google Sheets và Google Docs.
- Các API Key hoặc quyền truy cập vào các phần mềm quản lý chấm công nội bộ (nếu có).

---
*Tài liệu này là bản phác thảo kiến trúc. Trong quá trình triển khai thực tế, các cấu trúc module trên Make.com có thể được tinh chỉnh để phù hợp với nghiệp vụ cụ thể của từng phòng ban.*
