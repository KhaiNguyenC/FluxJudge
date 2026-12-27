# FluxJudge
# Flux Judge (FluxJudge)

**Phần mềm chấm bài thi tin học và lập trình tự động thế hệ mới cho Windows 10/11 (64-bit).**  
*Modern, fast, offline programming contest judge for classrooms, Olympiad teams, and competitive programming.*

[![Website](https://img.shields.io/badge/Website-fluxjudge.pages.dev-111111?style=flat-square&logo=cloudflare&logoColor=white)](https://fluxjudge.pages.dev/)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%2064--bit-0078D6?style=flat-square&logo=windows&logoColor=white)](https://fluxjudge.pages.dev/#download)
[![Release](https://img.shields.io/badge/Release-v1.0.0-22c55e?style=flat-square)](https://github.com/KhaiNguyenC/FluxJudge/releases)
[![License](https://img.shields.io/badge/License-Freeware-71717a?style=flat-square)](https://fluxjudge.pages.dev/legal)

👉 **Trang chủ & Tải xuống chính thức:** [https://fluxjudge.pages.dev/](https://fluxjudge.pages.dev/)

---

## Tính năng nổi bật

- **Chấm đa nhân thông minh & nhất quán:** Tự động phân bổ tác vụ trên các nhân xử lý hiệu năng cao, kết hợp hậu kiểm đơn luồng cho các test sát ngưỡng thời gian.
- **Cô lập thực thi cấp độ hệ điều hành (OS Isolation):** Tách biệt thư mục tạm, giới hạn bộ nhớ chính xác theo MiB, tự động dọn cây tiến trình con và cô lập mạng khi chạy bài làm thí sinh.
- **Hỗ trợ ngôn ngữ lập trình hiện đại:** C++17/20/23 (64-bit), C17, Python 3, Free Pascal và Rust — tự động dò trình biên dịch có sẵn trên máy bằng phím `F6`.
- **Tương thích bộ test chuẩn HSG:** Đọc trực tiếp cấu trúc thư mục bài thi phổ biến (`Tests/TENBAI/Test01`), hỗ trợ cả File I/O (`*.INP` / `*.OUT`) lẫn Standard I/O, chấm Subtask (All-or-Nothing) và trình chấm ngoài (`Check*.exe`, `testlib.h`).
- **Phân tích lỗi & Xuất báo cáo độc lập:** Xem Diff Input / Output / Đáp án trực quan, ghi chú hướng sửa và xuất bảng điểm Excel `.xlsx` (3 sheet) kèm thư mục log mà **không cần cài Microsoft Office**.
- **Chấm trực tuyến & Bộ nhớ đệm thông minh:** Theo dõi thư mục nộp bài theo sự kiện hệ điều hành (0% CPU khi chờ), tự nhận diện bài không thay đổi khi chấm lại cả lớp.
- **100% Offline & Miễn phí:** Chạy hoàn toàn nội bộ từ 1 tệp thực thi `.exe` độc lập (Portable), không cài đặt, không quảng cáo, không thu thập dữ liệu.

---

## Tải xuống & Kiểm chứng toàn vẹn

Tải bản phát hành mới nhất tại trang chủ chính thức **[fluxjudge.pages.dev](https://fluxjudge.pages.dev/#download)** hoặc mục **[Releases](https://github.com/KhaiNguyenC/FluxJudge/releases)**.

**Kiểm tra SHA-256 (`FluxJudge-v1.0.0-win64.zip`):**

```powershell
Get-FileHash FluxJudge-v1.0.0-win64.zip -Algorithm SHA256
```

```text
0BA79EA30CBE4953A35A56BE552F25F15D962C44805C30B7146373CF297D12FA
```

> **Lưu ý Windows SmartScreen:** Do phần mềm miễn phí chưa đăng ký chứng chỉ ký số thương mại, lần chạy đầu tiên Windows có thể hiện cảnh báo bảo vệ. Chọn **More info** → **Run anyway** để mở ứng dụng.

---

## Hướng dẫn nhanh (3 bước)

1. Nhấn **`F2`** (hoặc kéo-thả) để nạp thư mục chứa các bài thi (`Tests/TENBAI/Test01`).
2. Nhấn **`F3`** (hoặc kéo-thả) để nạp thư mục bài làm thí sinh; nhấn **`F6`** nếu cần dò lại trình biên dịch.
3. Nhấn **`F9`** để chấm bài, bấm vào từng ô điểm để xem Diff & chi tiết từng test, hoặc nhấn **`F12`** để xuất thẳng bảng điểm Excel `.xlsx`.

### Phím tắt thao tác nhanh

| Thao tác | Phím tắt |
| --- | --- |
| Nạp bài thi / Nạp thí sinh | `F2` / `F3` |
| Cập nhật lại bài thi / thí sinh | `F4` / `F5` |
| Cấu hình bộ dịch / Bảo mật / Môi trường | `F6` / `F7` / `F11` |
| Chấm bài (dùng Cache) / Chấm lại tất cả | `F9` / `Shift+F9` |
| Bật / Tắt quét nộp bài trực tuyến | `Ctrl+F9` |
| Xuất Excel / Xuất trọn bộ Báo cáo & Log | `F12` / `Ctrl+F12` |

---

## Báo lỗi & Góp ý

Nếu bạn gặp lỗi bộ test, trình chấm ngoài (`Check*.exe`, `testlib.h`) hoặc muốn đề xuất tính năng mới, hãy mở một issue tại **[GitHub Issues](https://github.com/KhaiNguyenC/FluxJudge/issues)**.

---

## Pháp lý & Bản quyền

Flux Judge được phát hành miễn phí (Freeware) cho mục đích học tập, luyện thi và tổ chức kỳ thi lập trình. Xem chi tiết điều khoản sử dụng, quyền riêng tư và danh sách thư viện bên thứ ba tại **[fluxjudge.pages.dev/legal](https://fluxjudge.pages.dev/legal)** và trong các tệp `LICENSE.txt`, `THIRD_PARTY_LICENSES.txt` đi kèm gói tải về.

**Made in Vietnam — noperfect67**
