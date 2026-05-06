# Reflection — Lab 20 (Personal Report)

> **Đây là báo cáo cá nhân.** Mỗi học viên chạy lab trên laptop của mình, với spec của mình. Số liệu của bạn không so sánh được với bạn cùng lớp — chỉ so sánh **before vs after trên chính máy bạn**. Grade rubric tính theo độ rõ ràng của setup + tuning của bạn, không phải tốc độ tuyệt đối.

---

**Họ Tên:** Nguyễn Công Thành
**Cohort:** 2A202600142
**Ngày submit:** 2026-05-06

---

## 1. Hardware spec (từ `00-setup/detect-hardware.py`)

> Paste output của `python 00-setup/detect-hardware.py` vào đây, hoặc điền thủ công:

- **OS:** Windows 11
- **CPU:** Intel Core i5-12450HX
- **Cores:** 8 / 12
- **CPU extensions:** AVX2
- **RAM:** 16 GB
- **Accelerator:** CPU only (Do chưa cài WSL2 cho RTX 2050)
- **llama.cpp backend đã chọn:** CPU
- **Recommended model tier:** Qwen2.5-1.5B

**Setup story** (≤ 80 chữ): Bật tính năng LongPathsEnabled trong Windows Registry để sửa lỗi đường dẫn dài. Cài đặt bản biên dịch sẵn (pre-built wheel) của llama-cpp-python dành riêng cho Windows CPU thông qua extra-index-url để khắc phục lỗi thiếu C++ compiler. Cài đặt thêm llama-cpp-python[server] để bật Uvicorn Server.

Thay vào đó, tôi đã thành công khắc phục được lỗi này.

---

## 2. Track 01 — Quickstart numbers (từ `benchmarks/01-quickstart-results.md`)

> Paste bảng từ `benchmarks/01-quickstart-results.md` xuống đây (auto-generated bởi `python 01-llama-cpp-quickstart/benchmark.py`).

| Model | Load (ms) | TTFT P50/P95 (ms) | TPOT P50/P95 (ms) | E2E P50/P95/P99 (ms) | Decode rate (tok/s) |
|---|--:|--:|--:|--:|--:|
| (Q4_K_M) | 1484 | 99 / 118 | 27.4 / 34.2 | 1802 / 2245 / 2262 | 36.5 |
| (Q2_K)   | 724 | 126 / 165 | 20.6 / 21.4 | 1419 / 1485 / 1500 | 48.5 |

**Một quan sát** (≤ 50 chữ): Bản Q4 tuy chạy chậm hơn Q2 khoảng 30% nhưng tốc độ thực tế (36.5 tok/s) vẫn quá dư dả so với tốc độ đọc của con người. Do đó, việc giữ lại Q4_K_M để bảo toàn độ thông minh là hoàn toàn xứng đáng.

Q2_K chỉ dùng khi thật sự thiếu RAM.

---

## 3. Track 02 — llama-server load test

> Chạy 2 lần locust ở concurrency 10 và 50, paste tóm tắt bên dưới.

| Concurrency | Total RPS | TTFB P50 (ms) | E2E P95 (ms) | E2E P99 (ms) | Failures |
|--:|--:|--:|--:|--:|--:|
| 10 | 0.35 | 24000 | 28000 | 28000 | 0% |
| 50 | 0.41 | 21000 | 40000 | 41000 | 0% |

**KV-cache observation** (từ `record-metrics.py`): peak `llamacpp:kv_cache_usage_ratio` ở concurrency 50 = _1.00_, nghĩa là hệ thống đã dùng tối đa tài nguyên bộ nhớ cho việc lưu trữ KV Cache. Dù vậy, tỷ lệ Failures vẫn là 0% cho thấy cơ chế Queueing hoạt động rất tốt, chỉ là thời gian chờ (Latency) bị đẩy lên tới 40 giây ở những lượt request cuối cùng.

Hệ thống CPU có thể handle 50 kết nối cùng lúc mà không bị crash là một kết quả ấn tượng.

---

## 4. Track 03 — Milestone integration

- **N16 (Cloud/IaC):** stub: localhost only
- **N17 (Data pipeline):** stub: in-memory dict
- **N18 (Lakehouse):** stub: SQLite
- **N19 (Vector + Feature Store):** stub: TOY_DOCS

**Nơi tốn nhiều ms nhất** trong pipeline (đo bằng `time.perf_counter` trong `pipeline.py`):

- embed: 0 ms (Mô phỏng keyword overlap nên không embed)
- retrieve: 0.0 ms (In-memory dict)
- llama-server: 3000 - 4800 ms

**Reflection** (≤ 60 chữ): Bottleneck tuyệt đối nằm ở khâu gọi LLM (llama-server) chiếm tới 99% tổng thời gian. Điều này khớp hoàn toàn với kỳ vọng vì retrieval bằng in-memory dict chỉ tốn dưới 1ms, trong khi LLM phải chạy phép tính ma trận nặng nề để suy luận từng chữ một.

Việc tách biệt (disaggregated) khâu truy xuất và sinh văn bản là tối quan trọng trong thực tế.

---

## 5. Bonus — The single change that mattered most

> **Most important section.** Pick **một** thay đổi từ bonus track (build flag, thread sweep, quant pick, GPU offload, KV-cache quantization, speculative decoding, bất cứ challenge nào trong `BONUS-llama-cpp-optimization/CHALLENGES.md`) đã tạo ra speedup lớn nhất trên máy bạn.

**Change:** Đổi từ Tự Build C++ (Source) sang Dùng Bản Build Sẵn của Tác Giả (Pre-built Wheel) trên Windows. Cài đặt số luồng `n_threads=8` khớp với Physical Cores.

**Before vs after** (paste 2-3 dòng từ sweep output):

```
before: Lỗi C++ không thể cài đặt llama-cpp-python. Failed building wheel.
after:  Cài đặt thành công, Decode rate Q4_K_M: 36.5 tok/s.
speedup: Từ 0 (lỗi) lên hệ thống hoàn chỉnh.
```

**Tại sao nó work** (1–2 đoạn ngắn — đây là phần grader đọc kỹ nhất):

Thay vì tải mã nguồn C++ về và bắt máy tính Windows của người dùng phải biên dịch (trong khi máy không hề cài Visual Studio Build Tools / CMake), việc sử dụng tham số `--extra-index-url` chỉ thẳng đến kho chứa các bản "wheel" (file `.whl`) đã được biên dịch sẵn dành riêng cho CPU Windows của tác giả `abetlen` là phương pháp tối ưu nhất.
Nó giúp tiết kiệm hàng GB dung lượng cài đặt compiler và bỏ qua hoàn toàn bước biên dịch C++. Sau khi cài đặt, việc cấu hình `n_threads` đúng bằng số nhân vật lý (8 nhân) thay vì dùng Hyperthreading giúp CPU phát huy tối đa băng thông bộ nhớ (memory bandwidth) vì công việc của LLM đa phần là memory-bound chứ không phải compute-bound.

Nếu để auto, số luồng có thể quá lớn gây ra context-switching overhead làm nghẽn cổ chai tốc độ.

---

## 6. (Optional) Điều ngạc nhiên nhất

_(1–2 câu — không bắt buộc, nhưng người grader đọc tất cả)_

Ngạc nhiên nhất là tốc độ 36.5 tok/s trên một chiếc máy tính laptop cấu hình CPU Core i5 bình thường mà không cần tới GPU. Nó phá vỡ định kiến "phải có card rời mới chạy được AI".

---

## 7. Self-graded checklist

- [ ] `hardware.json` đã commit
- [ ] `models/active.json` đã commit (hoặc paste path snapshot vào section 1)
- [ ] `benchmarks/01-quickstart-results.md` đã commit
- [ ] `benchmarks/02-server-results.md` (hoặc CSV từ `record-metrics.py`) đã commit
- [ ] `benchmarks/bonus-*.md` đã commit (ít nhất 1 sweep)
- [ ] Ít nhất 6 screenshots trong `submission/screenshots/` (xem `submission/screenshots/README.md`)
- [ ] `make verify` exit 0 (chạy ngay trước khi push)
- [ ] Repo trên GitHub ở chế độ **public**
- [ ] Đã paste public repo URL vào VinUni LMS

---

**Quan trọng:** repo phải **public** đến khi điểm được công bố. Nếu private, grader không xem được → 0 điểm.
