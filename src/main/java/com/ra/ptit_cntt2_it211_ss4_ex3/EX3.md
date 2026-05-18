
## 1. Bối cảnh & Nghiệp vụ hệ thống
Trong hệ thống Streaming phim (Netflix, Disney+,...), việc thiết kế URL chuẩn RESTful đóng vai trò quyết định đến tính mở rộng, dễ hiểu và hiệu năng của hệ thống API. Hai bài toán kinh điển thường gặp là:
1. **Định vị một tài nguyên duy nhất:** Xem thông tin chi tiết của bộ phim `M001`.
2. **Sàng lọc dữ liệu trên tập hợp tài nguyên:** Lọc ra danh sách các bộ phim thuộc thể loại `Sci-Fi`.

Dưới đây là phân tích chuyên sâu về cách sử dụng `@PathVariable` và `@RequestParam` để giải quyết tối ưu hai bài toán trên.

---

## 2. Bảng so sánh chi tiết giữa @PathVariable và @RequestParam

| Tiêu chí so sánh | `@PathVariable` (URI Template Parameter) | `@RequestParam` (Query Parameter) |
| :--- | :--- | :--- |
| **Vị trí trên URL** | Nằm trực tiếp bên trong cấu trúc đường dẫn (Path Segments). <br> *Ví dụ:* `/api/v1/movies/M001` | Nằm sau dấu chấm hỏi `?` dưới dạng các cặp `key=value`. <br> *Ví dụ:* `/api/v1/movies?genre=Sci-Fi` |
| **Bản chất đối với Tài nguyên** | Đại diện cho chính **Định danh độc nhất** của tài nguyên đó. | Đại diện cho **Thuộc tính, trạng thái** hoặc **Điều kiện lọc** của tập hợp tài nguyên. |
| **Tính bắt buộc (Required)** | **Mặc định là bắt buộc** (`required = true`). Nếu thiếu giá trị này, URL sẽ bị sai cấu trúc cấu hình hệ thống dẫn đến lỗi `404 Not Found`. | **Có thể tùy chọn** (`required = false`). Nếu không truyền tham số, API vẫn hoạt động và trả về tập dữ liệu mặc định. |
| **Tính mở rộng (Scalability)** | Kém linh hoạt khi kết hợp nhiều điều kiện cùng lúc. <br> *Hạn chế:* `/movies/Sci-Fi/2026/US` (rất khó đọc vị và bảo trì). | Cực kỳ linh hoạt, dễ dàng thêm/bớt nhiều bộ lọc mà không làm vỡ cấu trúc URL. <br> *Ví dụ:* `?genre=Sci-Fi&year=2026&country=US` |
| **Hành vi Cache (Caching)** | Rất tốt cho CDN/Browser Caching vì mỗi tài nguyên có một URL "tĩnh" duy nhất đại diện cho nó. | Phức tạp hơn đối với cơ chế lưu bộ nhớ đệm vì thứ tự tham số thay đổi (ví dụ: `?a=1&b=2` và `?b=2&a=1`) sẽ tạo ra URL khác nhau. |

---

