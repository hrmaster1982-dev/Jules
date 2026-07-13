# Kế hoạch Hành động - Cài đặt Công cụ Tối ưu hóa

## 1. Mục tiêu chặng này
Cài đặt thành công và thiết lập môi trường cho các công cụ: Meilisearch, Browser-use, và EXA search để hỗ trợ tự động hóa công việc và tối ưu hóa khả năng tìm kiếm cho hệ thống hiện tại.

## 2. Dữ liệu cần thu thập (5 dữ liệu)
1. Thông tin hệ điều hành chi tiết của máy Local Agent (Ubuntu version) để tải bản build phù hợp của Meilisearch.
2. Trạng thái cài đặt Python (version) và môi trường ảo hiện tại phục vụ cài đặt các công cụ Python.
3. Node.js và npm/yarn/pnpm version (để đảm bảo tính tương thích của hệ thống, cũng như cài đặt dependencies nếu cần).
4. Khóa API (API Key) của EXA Search (chưa biết, cần người dùng cung cấp hoặc được cấu hình sẵn trong môi trường).
5. Trạng thái các cổng (ports) hệ thống, đặc biệt là port 7700 (mặc định của Meilisearch) xem có đang bị chiếm dụng hay không.

## 3. Các bước thực thi
1. **Thu thập dữ liệu:** Chạy lệnh kiểm tra môi trường hệ điều hành, Python, Node.js và port 7700. Lưu log.
2. **Cài đặt Meilisearch:**
   - Sử dụng lệnh cURL `curl -L https://install.meilisearch.com | sh` để tải Meilisearch.
   - Khởi chạy thử `./meilisearch` để đảm bảo hệ thống không bị lỗi.
3. **Cài đặt Browser-use:**
   - Chạy lệnh `pip install browser-use` (hoặc lệnh tương đương chuẩn) để cài đặt.
   - Ghi lại log cài đặt.
4. **Cài đặt EXA Search:**
   - Cài đặt SDK Python cho Exa Search: `pip install exa_py` (hoặc tên package chính xác).
   - Thiết lập hoặc kiểm tra biến môi trường `EXA_API_KEY`.
5. **Nghiệm thu:** Chạy lệnh kiểm tra sự tồn tại và khả năng gọi (import/execute) của từng công cụ trong môi trường thật.

## 4. Tiêu chuẩn Bằng chứng (Evidence Standard)
- **Meilisearch:** Log trả về HTTP 200 từ lệnh `curl http://localhost:7700` hoặc ảnh chụp/log terminal báo server "Server listening on...".
- **Browser-use:** Kết quả `pip show browser-use` thành công và log import thư viện không sinh lỗi.
- **EXA search:** Kết quả `pip show exa_py` thành công và không bị lỗi dependency.
- **Tuân thủ quy định (GEMINI.md):** Nếu gặp thông tin bị thiếu hoặc lỗi, Local Agent phải thông báo rõ nguyên nhân kèm log thực tế, tuyệt đối không đoán mò cách sửa lỗi nếu không chắc chắn. Từng bước thực hiện đều phải có file log đi kèm.