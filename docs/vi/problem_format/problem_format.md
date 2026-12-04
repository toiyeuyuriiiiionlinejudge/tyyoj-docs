# Định Dạng Gói Bài Tập

Các bài tập trên TYYOJ được đóng gói theo chuẩn cấu hình YAML tương thích hoàn toàn với VNOI Online Judge và hệ thống Polygon.

---

## Quy Cách Tệp `init.yml`

```yaml
archive: aplusb.zip
short_circuit: false
partial_points: true
test_cases:
  - points: 50
    in: init/1.in
    out: init/1.out
  - points: 50
    in: init/2.in
    out: init/2.out
```

- `short_circuit` mặc định là `false` cho cả test lẻ lẫn test theo nhóm (batch): mọi testcase đều được thực thi đầy đủ để ghi nhận kết quả, thời gian và bộ nhớ ngay cả sau test sai (trong khi nhóm batch có test sai vẫn nhận `0` điểm batch). Chỉ bật `short_circuit: true` tường minh ở mức bài tập hoặc từng batch khi thực sự muốn dừng sớm.
- `testcase_visibility` điều khiển mức chi tiết thí sinh thường xem được tại `/submission/{id}`: `summary_only`, `subtask_only`, `case_verdict_only` (mặc định) hoặc `full_detail` (kèm phản hồi checker và xem trước Input/Expected/Output tối đa 512 ký tự). Cấu hình kỳ thi mặc định là `inherit` và có thể ghi đè (`contests.testcase_visibility`).
- Trình chấm tùy chỉnh (custom checker) viết bằng thư viện `testlib.h` được biên dịch và chạy đối chiếu với kết quả đầu ra của thí sinh.
- Hỗ trợ các bài toán tương tác (interactive), giao tiếp 2 chiều và bài toán phản ứng (reactive).

---

## Markdown, KaTeX & Các Khối Cú Pháp Đề Bài Mở Rộng

Đề bài, lời giải, bài viết và tiểu sử cá nhân được hiển thị bằng GFM Markdown đã làm sạch kết hợp KaTeX nội bộ (hỗ trợ macro `\t{...}`). Các biểu thức trong `$...$`, `$$...$$`, `\(...\)` và `\[...\]` được bảo vệ trước bước phân tích Markdown để dấu gạch dưới như `$a_1, a_2, \dots, a_n$` không bị chuyển nhầm thành chữ nghiêng.

### Các Cú Pháp Mở Rộng Hỗ Trợ

- **Khối Ví dụ Đối xứng (`:::sample`)**:

```markdown
:::sample [Ví dụ 1]
:::input
3
2 5 3
:::
:::output
YES
:::
:::explain
Đoạn $[1, 3]$ có tổng vị trí lẻ bằng vị trí chẵn.
:::
:::
```

- **Tự động ghép cặp `:::input` / `:::output` & Khối ```` ```input ```` / ```` ```output ````**: Hai khối liền kề tự động căn 2 cột Input/Output kèm nút **Sao chép** và nút **Chạy thử trong Live IDE** (nạp thẳng test mẫu vào trình chạy thử đa test ngay trên trang đề bài, đồng thời nút **Live IDE đầy đủ** chuyển mã nguồn và bộ test sang `/liveide`).
- **Hộp thông báo & Gợi ý ẩn**: `:::note`, `:::warning`, `:::tip`, và khối gập mở `:::spoiler [Gợi ý]`.
- **Văn bản ẩn nhưng vẫn sao chép được (`:::hidden` & `\hidden{...}`)**:
  - **Khối dòng ẩn**: Đặt nội dung trong `:::hidden` ... `:::` (hoặc `::: hidden` ... `:::`) để ẩn hoàn toàn khỏi giao diện (không chiếm khoảng trống) nhưng vẫn giữ nguyên trong bộ nhớ tạm khi người đọc bôi đen và sao chép đoạn đề bài.
  - **Cú pháp nội tuyến**: Dùng `\hidden{...}` ngay giữa câu văn mà không làm gãy dòng hay ảnh hưởng công thức KaTeX `$...$`.
  - Người ra đề có thể bấm nút **`+ Dòng ẩn`** trên thanh công cụ soạn thảo (bọc đoạn đang bôi đen hoặc chèn khối mẫu) và kiểm tra trực quan trong thẻ **Xem trước** với nhãn nét đứt *Ẩn khi hiển thị (vẫn copy được)*.
- **Macro in đậm đơn điệu nội tuyến**: `\t{YES}`, `\t{NO}` hiển thị thành nhãn mã monospace sắc nét cả trong lẫn ngoài công thức `$...$`.

