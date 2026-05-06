# 03 - Integration Notes

- **Các thành phần được kết nối:** Chúng tôi đã sử dụng file STUB `pipeline.py` để mô phỏng một quy trình RAG hoàn chỉnh. Ở khâu Retrieval (Vector Store từ Day 19), do hệ thống CSDL chưa sẵn sàng, chúng tôi đã "fake" (mock) dữ liệu bằng cách gán cứng một danh sách từ khóa (toy data) ngay trong code.
- **Thành phần thực sự hoạt động:** Khâu tạo Prompt và gọi API đến AI Server (Day 20) đang chạy ở cổng 8080 là thực tế 100%. Code Python đã ghép nối thành công "User Query + Retrieved Context" và gửi tới Local Server qua giao thức OpenAI-compatible.
- **Đánh giá thời gian phản hồi (Latency):** Phân tích hàm `answer()`, chúng tôi nhận thấy phần lớn thời gian tiêu tốn vào khâu `call_llm()` (khoảng 3000ms - 4800ms) để AI bắt đầu suy nghĩ và sinh chữ. Khâu `retrieve()` tốn chưa tới 1ms vì hiện tại đang sử dụng dữ liệu trong RAM. Trong môi trường thực tế, khâu Retrieve từ Vector Database qua mạng (như Qdrant/Pinecone) dự kiến sẽ tốn thêm khoảng 50-100ms.
