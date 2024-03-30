Quy trình mermaid Format:

**Bộ phận kinh doanh phần mềm:**
Giới thiệu đề cương dự án, gửi khảo sát đánh giá nhu cầu của Kỹ sư/khách hàng.

Kinh doanh gửi yêu cầu tới Bộ phận BQLDA để cập nhật đề cương dự ánmới (nếu có) hoặc Gửi Chuyên gia hỗ trợ cập nhật Đề cương khác.

**BQLDA thu thập danh sách Kỹ sư và gửi Trợ lý Kỹ thuật/Quản trị Cloud Edge**, Thông tin lịch dạy liên quan tới Chuyên gia, Giáo án (nếu cần dạng: In giấy, PDF files) gửi.

**Trợ lý Kỹ thuật/Quản trị Cloud Edge Sao chép/Khôi phục các Images Snapshot** 
từ máy ảo POD ver6, bố trí cấu hình tối ưu các bài thực hiện sản xuất, và gửi URL Link cho Chuyên gia kiểm thử hệ thống code phần mềm sau khi cấu hình.

**BQLDA nhận lại bảng danh sách Kỹ sư đã được Kinh Doanh chốt**, 
Trợ lý Kỹ thuật/Quản trị Cloud Edge chốt thông tin tài khoản thực hiện sản xuất trực tuyến và Gửi cho từng Kỹ sư tài khoản thực hiện sản xuất.

```mermaid
graph TD;
A[1. Bộ phận kinh doanh phần mềm] --> B[2. Kinh doanh gửi yêu cầu tới Bộ phận BQLDA];
B --> C[3. BQLDA thông tin số lượng và thời gian Kỹ sư làm gửi Trợ lý Kỹ thuật/QT Cloud];
C --> D[4. Trợ lý Kỹ thuật/QT Cloud sao chép/Khôi phục các Images Snapshot khi có sẵn POD6];
D --> E[5. BQLDA nhận lại bảng danh sách Kỹ sư đã được Kinh Doanh chốt];
E --> F[QT Cloud chốt thông tin thực hiện sản xuất, BQLDA gửi từng Kỹ sư tài khoản thực hiện sản xuất];
