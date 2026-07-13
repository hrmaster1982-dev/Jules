# Lời Khuyên Khắc Phục Các Vấn Đề Khi Cài Đặt Công Cụ

Dựa trên kết quả cài đặt và những lỗi đã ghi nhận, dưới đây là hướng dẫn chi tiết để giải quyết các vấn đề còn tồn đọng:

## 1. Vấn đề thiếu `EXA_API_KEY`
**Nguyên nhân:** Công cụ EXA Search yêu cầu phải có một API Key hợp lệ để thực hiện việc tìm kiếm.

**Cách khắc phục:**
- **Bước 1:** Đăng ký một tài khoản trên nền tảng của nhà cung cấp [EXA.ai](https://exa.ai) hoặc trang quản lý của EXA.
- **Bước 2:** Sau khi đăng nhập, tìm mục API Keys và tạo một key mới.
- **Bước 3:** Cung cấp API Key cho hệ thống bằng một trong các cách sau:
  - Khai báo dưới dạng biến môi trường trước khi chạy công cụ:
    ```bash
    export EXA_API_KEY="your_api_key_here"
    ```
  - Hoặc thêm vào tệp cấu hình (như `.env`):
    ```env
    EXA_API_KEY="your_api_key_here"
    ```

## 2. Vấn đề lỗi `PEP 668` khi cài đặt `exa_py` (externally-managed-environment)
**Nguyên nhân:** Trên các phiên bản Linux mới (ví dụ Ubuntu 23.04 trở lên), Python được cấu hình mặc định là "externally managed". Việc dùng `pip install` trực tiếp ở mức độ toàn hệ thống sẽ bị chặn để tránh làm hỏng các gói cài đặt thông qua trình quản lý gói của OS (như `apt`).

**Cách khắc phục:**
Bạn cần sử dụng môi trường ảo (virtual environment) để cài đặt các gói Python. Hãy thực hiện theo các bước sau:

- **Bước 1: Tạo môi trường ảo**
  Chạy lệnh sau trong thư mục làm việc của dự án:
  ```bash
  python3 -m venv venv
  ```
- **Bước 2: Kích hoạt môi trường ảo**
  ```bash
  source venv/bin/activate
  ```
  *(Dấu nhắc lệnh của bạn sẽ thay đổi để hiển thị `(venv)` ở đầu).*
- **Bước 3: Cài đặt gói `exa_py` trong môi trường ảo**
  Khi môi trường ảo đã được kích hoạt, bạn có thể cài đặt bằng pip bình thường mà không gặp lỗi:
  ```bash
  pip install exa_py
  ```
- **Bước 4 (Tùy chọn):** Khi hoàn thành công việc, bạn có thể thoát khỏi môi trường ảo bằng lệnh:
  ```bash
  deactivate
  ```

Chúc bạn cấu hình và hoàn thiện hệ thống thành công!
