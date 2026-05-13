Hãy đóng vai một Frontend Engineer và UI/UX Designer xuất sắc. Nhiệm vụ của bạn là viết mã nguồn cho một trò chơi Cờ Vua (Chess) chạy trên trình duyệt. 

Lần này, tôi có yêu cầu cực kỳ khắt khe về mặt GIAO DIỆN (UI) và TRẢI NGHIỆM NGƯỜI DÙNG (UX). 
Mã nguồn vẫn gộp chung vào 1 file `index.html` (chứa HTML, CSS, JS) để dễ chạy, nhưng phải đáp ứng các tiêu chuẩn sau:

**1. Giao diện & Bố cục (UI & Layout - Yêu cầu cao):**
- **Bàn cờ (Board):** Thiết kế theo phong cách hiện đại (giống Chess.com hoặc Lichess). Sử dụng màu sắc chuyên nghiệp (ví dụ: Xanh lá trầm #739552 và Trắng kem #ebecd0). Có viền bàn cờ, đổ bóng (box-shadow) tinh tế và bo góc nhẹ.
- **Quân cờ (Pieces):** TUYỆT ĐỐI KHÔNG dùng ký tự Unicode. Hãy nhúng trực tiếp mã SVG inline của các quân cờ tiêu chuẩn (hoặc sử dụng link ảnh trong suốt từ thư viện Wikimedia Commons). Quân cờ phải sắc nét trên mọi màn hình.
- **Bảng điều khiển (Sidebar/HUD):** Cạnh bàn cờ, thiết kế một khu vực hiển thị:
  + Thông tin lượt đi hiện tại với thiết kế nổi bật (Ví dụ: Thẻ "Đến lượt: TRẮNG" phát sáng hoặc đổi màu).
  + Lịch sử nước đi (Move history) hiển thị dạng danh sách cuộn.
  + Khu vực chứa "Quân cờ đã bị bắt" (Captured pieces) ở hai phe.
- **Responsive:** Sử dụng CSS Grid/Flexbox để bàn cờ luôn giữ tỷ lệ vuông (1:1) và hiển thị hoàn hảo trên cả màn hình máy tính lẫn điện thoại di động.

**2. Trải nghiệm Tương tác & Hiệu ứng (UX & Animations):**
- **Kéo và Thả (Drag & Drop):** Cài đặt tính năng kéo thả mượt mà bằng HTML5 Drag & Drop API hoặc xử lý sự kiện mousedown/mousemove/mouseup. Khi đang kéo, quân cờ phải đi theo con trỏ chuột và có hiệu ứng nổi lên (scale nhẹ).
- **Gợi ý nước đi:** Khi click hoặc bắt đầu kéo một quân cờ, hiển thị một dấu chấm tròn mờ (hints) tại tâm các ô mà quân cờ đó có thể đi tới.
- **Highlight:** Tô viền hoặc làm sáng ô cờ vừa di chuyển xong (last move highlight) và ô cờ đang được trỏ chuột vào (hover state).
- **Trạng thái đặc biệt:** Nếu Vua bị chiếu (Check), ô của Vua phải nhấp nháy màu đỏ gradient cảnh báo.

**3. Cấu trúc Dữ liệu & Logic Cờ Vua:**
- Cấu trúc state quản lý bàn cờ rõ ràng bằng mảng 2 chiều.
- Implement đầy đủ logic di chuyển cơ bản của Tốt, Xe, Mã, Tượng, Hậu, Vua (Không cho phép đi đè lên quân mình, ăn quân đối phương, Mã đi chữ L, v.v.).
- Ràng buộc luật: Chỉ được điều khiển quân đúng lượt. Đổi lượt ngay sau khi thả quân cờ thành công xuống ô hợp lệ.
- Nếu người chơi kéo thả quân cờ vào ô không hợp lệ, quân cờ phải có hiệu ứng lướt (transition/translate) bay mượt mà về lại vị trí cũ ban đầu.

**4. Yêu cầu về Code:**
- Viết CSS hiện đại (sử dụng CSS Variables để quản lý theme màu).
- Tách biệt rõ ràng phần logic game (Game Engine) và phần render giao diện (UI Render) để code sạch và dễ bảo trì.
- Thêm comment giải thích các phần animation và drag & drop.

Hãy phân tích, tư duy theo từng bước và tạo ra một giao diện cờ vua web thực sự ấn tượng, có thể dùng làm portfolio ngay!