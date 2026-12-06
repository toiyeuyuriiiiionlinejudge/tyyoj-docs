# Cấu Hình Máy Chấm (Judge Server) & Sandbox

Tiến trình nền `tyyoj-judge` là một worker tự động viết bằng Rust, giao tiếp với `tyyoj-backend` thông qua giao thức TCP Bridge (`!I` + nén zlib JSON) trên cổng 9999.

---

## Đo Lường Bộ Nhớ & Cưỡng Chế MLE Tức Thì

TYYOJ áp dụng cơ chế giám sát tài nguyên bộ nhớ nghiêm ngặt ở cấp độ nhân Linux:
1. **Thu Thập Số Liệu Nhân Linux**:
   - Thống kê tiến trình từ `wait4` (`ru_maxrss`).
   - Lấy mẫu định kỳ từ `/proc/<pid>/status` (`VmHWM` cho đỉnh Resident Set Size và `VmPeak` cho đỉnh bộ nhớ ảo).
2. **Thiết Lập Giới Hạn Tài Nguyên (`setrlimit`)**:
   - `RLIMIT_STACK`: Đặt thành `66060288` bytes (63 MiB) nhằm ngăn tràn ngăn xếp.
   - `RLIMIT_AS`: Trần không gian địa chỉ đặt theo `memory_limit_kb * 1024`.
3. **Lập Tức Tiêu Diệt Tiến Trình (`SIGKILL`)**:
   - Nếu `/proc/<pid>/status` ghi nhận `VmHWM` hoặc `VmPeak` vượt quá `memory_limit_kb`, hoặc tiến trình phát sinh `SIGSEGV`/`SIGABRT` do cạn kiệt bộ nhớ, máy chấm sẽ gửi ngay tín hiệu `SIGKILL` đến tiến trình con.
   - Phán quyết của testcase được gán là **`MLE` (Memory Limit Exceeded - Quá Giới Hạn Bộ Nhớ)**.
   - Mức đỉnh bộ nhớ tiêu thụ được ghi lại và phản hồi về backend cùng giao diện người dùng.
   - Trừ khi cờ `short_circuit: true` được bật tường minh trên bài tập hoặc batch (`problems.short_circuit` mặc định là `false`), máy chấm vẫn tiếp tục chấm toàn bộ các testcase còn lại để ghi nhận đầy đủ thông số thời gian/bộ nhớ, phản hồi checker và bản xem trước I/O tối đa 512 ký tự (các batch gặp test sai vẫn chỉ nhận `0` điểm batch).
4. **Định danh Máy chấm & Chẩn đoán**: Mỗi bài chấm lưu lại `judge_name` của worker xử lý cùng thông số chi tiết từng test gồm `case_number`, `batch_id`, `max_points`, `checker_feedback`, `input_preview`, `expected_preview` và `output_preview` (giới hạn 512 ký tự).

---

## Thư Viện `testlib.h` Cục Bộ & Trình Chấm Điểm Thành Phần (`quitp`)

- **Thư viện Ngoại tuyến Đóng gói Sẵn**: Tệp `testlib.h` được lưu trực tiếp trong `tyyoj-shared/assets/testlib.h` và cài đặt tại `/usr/local/include/testlib.h` bên trong cả hai container `tyyoj-judge` và `tyyoj-ide-runner` (kèm bản dự phòng nhúng lúc biên dịch cho môi trường kiểm thử cục bộ).
- **Không Hạ Cấp Âm Thầm**: Khi bài tập cấu hình trình chấm `custom`, `bridged` hoặc `themis` (hoặc có `custom_checker_file`) mà tệp nguồn/nhị phân lỗi hoặc bị thiếu, máy chấm trả về `IE` thay vì tự chuyển về so sánh chuẩn.
- **Chấm Điểm Thành Phần (`PA`)**: Mã thoát của `testlib.h` được ánh xạ chuẩn: `0` -> `AC`, `1` -> `WA`, `2`/`4` -> `WA`, `3` -> `IE` (lỗi trình chấm) và `7` (`quitp()`) -> `PA` kèm trích xuất tỷ lệ điểm (hỗ trợ cả hệ số `0.0..=1.0` lẫn định dạng phần trăm như `0.5000%`).
