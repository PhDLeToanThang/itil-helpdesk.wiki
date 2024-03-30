Quy trình mermaid Format:

```mermaid
graph TD;
A[1. Chuyên gia thống nhất tài nguyên vCPU, vRAM, vNIC, 
VD, vGPU/DGPU/FPGA cho máy ảo PODv6] --> B[2. QT Cloud khởi tạo mới 1 VM hoặc Clone VM PODv6 đã có];
B --> C[3. QT Cloud cấu hình khởi tạo POD v6 theo 
cấu hình Chuyên gia yêu cầu];
C --> D[4. Chuyên gia làm bài mới trên POD v6 mới, 
bổ sung dựa vào CLI iShare2 
 Máy Virtio Manager chuyển định dạng ảo hóa từ các VM có sẵn];
C --> E[5. Chuyên gia xóa,sửa,bổ sung thay đổi 
thực hiện sản xuất trên VM PODv6 đã có từ trước];
D --> F[5. Chuyên gia thông báo lại để QT Cloud 
sao chép POD6 mới khi hoàn thành];
E --> F[6. QT Cloud chốt thông tin thực hiện sản xuất gửi lại BQLDA, 
BQLDA gửi từng Kỹ sư tài khoản thực hiện sản xuất];
