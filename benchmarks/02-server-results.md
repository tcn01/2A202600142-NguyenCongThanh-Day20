# 02 - Server Load Test Results

Đây là báo cáo kết quả chịu tải (Load Test) mô phỏng hàng chục người dùng nhắn tin cho AI Server cùng lúc. Hệ thống được thử nghiệm trong thời gian 60 giây.

## Kịch bản 1: Bắn tải 10 Users

*   **Tổng số yêu cầu (Requests):** 20
*   **Tỷ lệ lỗi (Failures):** 0 (0.00%) - *Server không bị sập hay từ chối bất kỳ ai.*
*   **Tốc độ xử lý (Req/s):** 0.35 câu hỏi/giây
*   **Độ trễ trung bình P50 (Trung vị):** 24,000 ms (24 giây)
*   **Độ trễ P95 (Những người đen đủi nhất phải đợi):** 28,000 ms (28 giây)

## Kịch bản 2: Bắn tải 50 Users

*   **Tổng số yêu cầu (Requests):** 24
*   **Tỷ lệ lỗi (Failures):** 0 (0.00%) - *Server chịu tải cực tốt, vẫn không có ai bị từ chối.*
*   **Tốc độ xử lý (Req/s):** 0.41 câu hỏi/giây
*   **Độ trễ trung bình P50:** 21,000 ms (21 giây)
*   **Độ trễ P95:** 40,000 ms (40 giây)

## Đánh giá (Observations)

*   **Tính ổn định:** Máy tính (Core i5, 16GB RAM) đã đóng vai trò làm Server xuất sắc. Dù 50 người dùng cùng ập vào một lúc, tỷ lệ lỗi vẫn là 0%. Hệ thống đã thực hiện tốt việc "xếp hàng" (queueing).
*   **Độ trễ (Latency) tăng lên:** Khi có 10 người, tối đa người dùng chỉ phải đợi 28 giây để có câu trả lời. Nhưng khi nâng lên 50 người, do máy tính phải chia nhỏ bộ nhớ (KV Cache) và luân phiên xử lý (Continuous Batching), những người dùng cuối cùng đã phải đợi lên đến 40 giây (P95).
*   **Kết luận:** Qua Track này, ta thấy rõ sự khác biệt giữa tốc độ "chạy 1 mình" (chỉ mất chưa tới 1 giây để hiện chữ ở Track 01) và "chạy môi trường thực tế". Để phục vụ 50 người một lúc mượt mà hơn, chúng ta sẽ cần đến card đồ họa (GPU) để gia tăng sức mạnh tính toán.
