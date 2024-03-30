Quy trình mermaid Format:

```mermaid
graph TD;
A[1. BQLDA gửi thông tin số lượng, thời gian Kỹ sư làm] --> B[2. Chuyên gia chốt lịch dự kiên dạy và kiểm tra giáo trình, 
bài thực hiện sản xuất];
B --> C[3. Chuyên gia thông báo số lượng POD cần chuẩn bị cho 
Trợ lý Kỹ thuật/Quản trị Cloud Edge];
C --> D[4. Trợ lý Kỹ thuật/QT Cloud sao chép/Khôi phục 
các Images Snapshot khi có sẵn POD6];
C --> E[5. Chuyên gia xóa,sửa,bổ sung thay đổi thực hiện sản xuất trên POD6, 
chốt xong thông báo lại để QT Cloud sao chép POD6 mới];
D --> F[5. BQLDA nhận lại bảng danh sách Kỹ sư đã được 
Kinh Doanh chốt gửi QT Cloud];
E --> F[QT Cloud chốt thông tin thực hiện sản xuất gửi lại BQLDA, 
BQLDA gửi từng Kỹ sư tài khoản thực hiện sản xuất];