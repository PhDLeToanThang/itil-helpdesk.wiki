# Quy trình thực hiện các quy tắc bảo mật VMware vSphere hiệu quả nhất

**Phần 1: Các quy tắc bảo mật**

Bảo mật một môi trường ảo chạy VMware vSphere không đơn giản chỉ là chấp nhận các cài đặt và chính sách mặc định trong quá trình cài đặt. Mặc dù các cài đặt mặc định cung cấp các thiết lập một phần đã được củng cố, nhưng có nhiều cách để cải thiện chúng. Bằng cách tuân thủ các quy tắc bảo mật VMware tốt nhất, bạn có thể giúp bảo vệ cơ sở hạ tầng VMware của mình khỏi các mối đe dọa an ninh mạng, bao gồm cả các cuộc tấn công độc hại và những sai lầm không cẩn thận.

**Mục tiêu bài viết:**

Đây là nội dung trong giáo trình đào tạo, trình bày cách giảm rủi ro đối với bảo mật doanh nghiệp của bạn bằng cách bảo mật đúng cách máy chủ VMware vCenter và trình ảo hóa ESXi của bạn, và chi tiết các quy tắc bảo mật tốt nhất cho triển khai, vận hành và mạng an toàn.

**Chủ đề 1: Bảo mật VMware vCenter Server:**

VMware vCenter Server là trung tâm điều khiển chính của môi trường vSphere của bạn. 
Cho dù bạn cài đặt thông qua hệ điều hành Windows hay Linux, các quy tắc bảo mật tốt nhất sau đây có thể giúp bạn duy trì nó ở trạng thái an toàn:
1.	Để giữ cho VMware an toàn, hãy đảm bảo rằng các hệ thống vCenter Server của bạn sử dụng địa chỉ IP tĩnh và tên máy chủ luôn có là duy nhất. 
2.	Mỗi địa chỉ IP phải có đăng ký DNS Local (bản ghi A host cho ipv4) nội bộ hợp lệ, bao gồm cả việc đảo ngược địa chỉ (bản ghi Reserved PTR).
3.	Mặc định, mật khẩu cho tài khoản vpxuser hết hạn sau 30 ngày. Thay đổi cài đặt này nếu cần phù hợp với chính sách bảo mật của bạn.
4.	Nếu bạn đang chạy vCenter Server trên Windows, hãy đảm bảo rằng các cài đặt cấu hình máy chủ máy tính từ xa đảm bảo mức độ mã hóa cao nhất.
5.	Các bản cài vcenter phiên bản 7x/8x không phải là bản gốc còn có vấn đề về cấu hình ngầm định NTP_servers: “time.nist.gov”, trong khi máy chủ ảo vcenter đang cài và không có quyền thông internet, hoặc không thể kiểm tra các cấu hình này khi đang cài. 
Ví dụ:  Dùng Notepad++ mở file json, chọn đến thư mục \vcsa-cli-installer\templates\install\ có trong file cài vcenter installer iso file đã được extract.

![image](https://github.com/PhDLeToanThang/itil-helpdesk/assets/106635733/eba50383-350c-4dac-b352-7b0762c2b46e)

6.	Đảm bảo rằng hệ điều hành được cập nhật các bản vá bảo mật mới nhất.
7.	Cài đặt một giải pháp diệt virus và duy trì nó cập nhật.
8.	Đảm bảo rằng nguồn thời gian được cấu hình để đồng bộ với một máy chủ thời gian nội bộ hoặc một nhóm máy chủ thời gian nội bộ, để đảm bảo xác minh chứng chỉ đúng đắn.

_Ví dụ: tham khảo cách sửa cấu hình bộ cài mục DNS, NTP_server để đảm bảo trong lúc cài vcenter sẽ chỉ có DNS local và NTP_server dùng thời gian nội bộ._

![image](https://github.com/PhDLeToanThang/itil-helpdesk/assets/106635733/2a4b21f2-21b1-4cd0-b4e6-83d3de445489)

![image](https://github.com/PhDLeToanThang/itil-helpdesk/assets/106635733/05fbc173-fa40-4622-a7b7-c463eccbcf4d)

Tham khảo bài viết: [Xử lý lỗi DNS và đồng bộ NTP khi triển khai vCenter Appliance 8.0 mô hình Linked Mode](https://thangletoan.wordpress.com/2023/10/19/xu-ly-loi-dns-va-dong-bo-ntp-khi-trien-khai-vcenter-appliance-8-0-mo-hinh-linked-mode/)

9.	Không cho phép người dùng đăng nhập trực tiếp vào máy chủ máy chủ vCenter.

_Sơ đồ quy trình Use Case UML_

![image](https://github.com/PhDLeToanThang/itil-helpdesk/assets/106635733/eeec6eb0-a5b9-426c-b992-9db19f46bc55)

**Chủ đề 2: Bảo mật VMware ESXi Host**

Để bảo mật trình ảo hóa ESXi của bạn, thực hiện các quy tắc bảo mật tốt nhất sau:
1.	Nên thêm máy chủ ESXi vào miền Microsoft Active Directory (Join domain) để bạn có thể sử dụng các tài khoản AD user để đăng nhập và quản lý cài đặt của mỗi máy chủ ESXi tránh dùng root, dcui hoặc vpxuser.
2.	Cấu hình tất cả các máy chủ ESXi để đồng bộ thời gian với các máy chủ NTP Server trung tâm nội bộ.
3.	Bật chế độ lockdown trên tất cả các máy chủ ESXi và để chế độ exception user để cho phép một số user có quyền console, rollback hệ thống. Như vậy, bạn có thể lựa chọn xem có bật giao diện người dùng bảng điều khiển trực tiếp (DCUI) và người dùng có thể đăng nhập trực tiếp vào máy chủ hay chỉ thông qua vCenter Server HTTPS.
4.	Cấu hình ghi log từ xa cho các máy chủ ESXi của bạn để có một kho lưu trữ tập trung của các bản ghi log ESXi trong một hồ sơ kiểm toán dài hạn (có thể dùng các ứng dụng hoặc máy ảo chạy các dịch vụ thông qua SNMP v3, Zabbix, ITSM, ELK, Wazuh SIEM … để thu thập log tự động).
5.	Giữ cho các máy chủ ESXi được vá lỗ hổng để giảm thiểu rủi ro. Các cuộc tấn công thường cố gắng khai thác các lỗ hổng đã biết để xâm nhập vào máy chủ ESXi.
6.	Giữ secure shell (SSH) bị vô hiệu hóa (đây là cài đặt mặc định) hoặc phải cài chế độ có mã khóa PPK cho SSH, cấu hình dải ipv4 được phép điều khiển nội bộ.
7.	Xác định số lần thử đăng nhập không thành công trước khi tài khoản bị khóa.
8.	Phiên bản ESXi 6.5 trở lên hỗ trợ khởi động an toàn UEFI ở mỗi cấp độ của ngăn xếp khởi động (Sử dụng tính năng này để bảo vệ khỏi các thay đổi cấu hình độc hại trong trình khởi động hệ điều hành).

**_Sơ đồ Use case UML:_**

![image](https://github.com/PhDLeToanThang/itil-helpdesk/assets/106635733/0e595671-afc2-4b11-acbe-d0e29fbd22cf)

**Chủ đề 3: Triển khai và Quản lý Bảo mật**

Dưới đây là những quy tắc bảo mật tốt nhất chính cho việc triển khai và quản lý an toàn một môi trường VMware vSphere:
1.	Giữ cho các mẫu máy ảo của bạn cập nhật với các bản vá bảo mật cho hệ điều hành máy ảo “Guest OS”.
2.	Triển khai các máy ảo mới chỉ từ các mẫu máy ảo của bạn. Thực hành này giúp đảm bảo rằng hệ điều hành cơ bản đã được củng cố đúng cách trước khi cài đặt ứng dụng và tất cả các máy ảo được tạo ra với cùng một mức độ bảo mật cơ bản.
3.	Giảm thiểu việc sử dụng bảng điều khiển Máy ảo, vì nó cho phép người dùng sử dụng quản lý nguồn điện và kết nối thiết bị di động.
4.	Vô hiệu hóa chức năng không cần thiết bên trong mỗi máy ảo, bao gồm các thành phần hệ thống không cần thiết cho ứng dụng bạn đang chạy. Bạn cũng có thể vô hiệu hóa ổ CD/DVD, ổ floppy và bộ điều chỉnh USB.
5.	Hạn chế truy cập trình duyệt datastore để giới hạn rủi ro đối với các tệp ảo hóa được lưu trữ trên datastore của bạn.
6.	Ngăn người dùng thực thi các lệnh bên trong một máy ảo bằng cách vô hiệu hóa cửa sổ dòng lệnh.
7.	Cài đặt một giải pháp diệt virus, đặt cấu hình nó ở mức bảo vệ cao nhất có thể và duy trì cập nhật.

![image](https://github.com/PhDLeToanThang/itil-helpdesk/assets/106635733/6d8c597a-2380-469e-ab63-0009b2e15677)

**Chủ đề 4: Vận hành Bảo mật:**

Dưới đây là những quy tắc bảo mật chính cho hoạt động an toàn:

1.	VMware vSphere sử dụng kiểm soát quản lý dựa trên vai trò (RBAC) để quản lý quyền hạn. Bạn có thể dễ dàng tạo, sao chép và sửa đổi các vai trò trong hệ thống vCenter Server để triển khai nguyên tắc ít đặc quyền nhất.
2.	Tích hợp vCenter với Microsoft Active Directory. Điều này có thể được thực hiện không chỉ cho vCenter chạy trên Windows mà còn cho vCenter Server Appliance (VCSA) chạy trên Linux PhotonOS. Tích hợp này cho phép bạn sử dụng xác thực AD cho người dùng AD Microsoft hiện có trong vSphere, và cho phép các quản trị viên vSphere sử dụng một nguồn danh tính chung để cấp quyền truy cập vào các đối tượng vSphere.
3.	Tạo một tài khoản có tên cho mỗi người dùng với vai trò quản trị viên máy chủ vCenter. Chỉ cấp quyền này cho các quản trị viên cần thiết; 
người dùng khác chỉ nên có quyền truy cập gián tiếp / trực tiếp vào các máy ảo và các tài nguyên khác mà họ cần để thực hiện công việc của họ.
4.	Quyền tài nguyên kiểm soát việc tạo và quản lý các nhóm tài nguyên. Bạn có thể đặt quyền ở các cấp độ khác nhau (ví dụ: ở cấp thư mục) và cho phép chúng lưu thông bên trong đối tượng.
5.	Kiểm tra lưu lượng mạng, hoạt động tường lửa và các sự kiện quan trọng khác. vSphere cho phép bạn xem bản ghi thay đổi cơ bản; ví dụ, bạn có thể sử dụng tab Nhiệm vụ và Sự kiện trong vSphere Client để xem lại tất cả các thay đổi đối với bất kỳ đối tượng nào trong cấu trúc vSphere của bạn trong một khoảng thời gian nhất định.
6.	Tuy nhiên, các giải pháp bảo mật bên thứ ba cung cấp các chức năng bổ sung, chẳng hạn như cảnh báo tùy chỉnh về các thay đổi quan trọng như xóa máy ảo hoặc thay đổi nhóm tài nguyên. Họ cũng cung cấp báo cáo dễ đọc về các thay đổi và hoạt động đăng nhập, giúp bạn dễ dàng giám sát môi trường ảo của mình và chuẩn bị cho tuân thủ quy định.

_ví dụ:_ VeeamONE theo dõi chi tiết vận hành Data Store, tình hình Backup, Restore, Replicate và các thông số chi tiết vận hành, đưa ra các nguyên nhân và phương án xử lý.
RvTools có thể theo dõi và báo các chi tiết tình hình bị lộn xộn “Orphance” của các Máy ảo, Ổ cứng ảo, files cấu hình, bản snapsshot không được dọn dẹp đúng chỗ.
https://www.robware.net/rvtools/download/ 

_**Sơ đồ UML triển khai vận hành bảo mật căn bản:**_

![image](https://github.com/PhDLeToanThang/itil-helpdesk/assets/106635733/d965dfcc-6494-4f20-a43b-309ec1292f0d)

**Quy tắc bảo mật nâng cao:**

7.	Hạn chế sử dụng tài khoản root: Tránh sử dụng tài khoản root mặc định để quản lý vCenter Server và máy chủ ESXi. Thay vào đó, tạo và sử dụng các tài khoản người dùng với đặc quyền tương ứng. Sử dụng tài khoản root chỉ khi cần thiết và tuân thủ nguyên tắc nguyên tắc "nhất quán nhất, ít nhất quyền".
8.	Xác thực hai yếu tố (2FA): Kích hoạt xác thực hai yếu tố để tăng cường bảo mật đăng nhập vào vCenter Server. Điều này sẽ đòi hỏi người dùng cung cấp hai yếu tố xác thực, chẳng hạn như mật khẩu và mã xác thực được gửi đến điện thoại di động, để truy cập vào hệ thống.
9.	Điều chỉnh cài đặt mạng và tường lửa: Xác định và áp dụng các quy tắc tường lửa phù hợp để hạn chế truy cập vào các máy chủ ESXi và vCenter Server từ các nguồn không đáng tin cậy. Sử dụng các giải pháp bảo mật mạng để giám sát và phát hiện các hoạt động đáng ngờ trên mạng.
10.	Xác thực và mã hóa liên thông: Sử dụng giao thức SSL/TLS để mã hóa thông tin giao tiếp giữa các thành phần VMware vSphere. Đảm bảo các chứng chỉ SSL hợp lệ được triển khai và tuân thủ các hướng dẫn về quản lý chứng chỉ để tránh các lỗ hổng bảo mật.
11.	Cập nhật và bảo trì thường xuyên: Theo dõi và áp dụng các bản vá bảo mật và cập nhật phần mềm định kỳ cho tất cả các thành phần VMware vSphere, bao gồm vCenter Server, ESXi và các ứng dụng khác. Các bản vá này thường chứa các bản vá lỗ hổng bảo mật quan trọng.
12.	Giám sát liên tục: Sử dụng các công cụ giám sát và báo cáo để theo dõi hoạt động và sự kiện trong môi trường VMware vSphere. Theo dõi các nhật ký hệ thống, cảnh báo và thay đổi quan trọng để phát hiện các hoạt động không được ủy quyền hoặc bất thường.
13.	Đào tạo và nhận thức bảo mật: Đảm bảo rằng nhân viên quản trị hệ thống và người dùng cuối đều được đào tạo về các quy tắc bảo mật và thực hành an toàn. Nâng cao nhận thức về bảo mật và tiến hành kiểm tra định kỳ để đảm bảo tuân thủ các quy tắc và quy định bảo mật.

_**Sơ đồ UML triển khai Vận hành Bảo mật nâng cao:**_

![image](https://github.com/PhDLeToanThang/itil-helpdesk/assets/106635733/4a26ee3c-96cf-472a-998f-37016519dd75)

**Chủ đề 5: Mạng Lưới Bảo Mật:**

Lớp mạng ảo VMware vSphere bao gồm nhiều yếu tố cũ và mới, chẳng hạn như bộ chuyển mạch mạng ảo vNIC, công tắc mạng ảo (vSS - vSwitches), công tắc phân tán mạng ảo (DVSs), cổng (Port) và nhóm cổng (PortGroup hoặc DG port), Open-vSwitch. Hypervisor ESXi sử dụng những yếu tố này để giao tiếp với thế giới bên ngoài. 
Các quy tắc bảo mật tốt nhất sau sẽ giúp bạn cải thiện bảo mật mạng:

1.	Cô lập lưu lượng mạng dựa trên loại. Bạn có thể sử dụng các mạng LAN ảo (VLANS) hoặc PVLAN cho mục đích này.
2.	Bảo mật lưu lượng mạng lưu trữ ảo:
a.	Cô lập lưu lượng lưu trữ trên các mạng vật lý và logic riêng biệt.
b.	Sử dụng xác thực CHAP trong môi trường iSCSI.
c.	Sử dụng chính sách bảo mật Internet Protocol (IP Sec) khi có thể. Cơ chế bảo mật mạng này cho phép xác thực và mã hóa các gói dữ liệu được gửi qua mạng.
d.	Sử dụng tường lửa để giúp bảo mật các yếu tố mạng ảo và lọc lưu lượng mạng VM. Không sửa đổi cấu hình tường lửa ESXi mặc định.
e.	Sử dụng tường lửa có tính năng HAproxy đứng trước cụm ESXI để giúp cân bằng tải và bảo mật chỉ mở các Ports được phép giao tiếp trong nội bộ (tránh không sửa đổi cấu hình tường lửa lớp layer2 mặc định của ESXi, vCenter).
f.	Các lớp mạng dịch vụ nên phân dải ipv4, ipv6 khác lớp mạng của nhau (Network Segmentation).

_Ví dụ:_  Management Network : 172.16.10.0/24
	NFC backup: 172.16.11.0/24
	vMotion Migration: 172.18.12.0/24
	vSAN Network vs vMotion: 172.19.10.0/24

_**Sơ đồ UML mạng triển khai bảo mật:**_

![image](https://github.com/PhDLeToanThang/itil-helpdesk/assets/106635733/28d141e4-03e4-4dda-8020-5711df461b5f)

**Tóm lại:**
Bảo mật môi trường ảo hóa của bạn là một nhiệm vụ phức tạp. Theo các quy tắc bảo mật tốt nhất được trình bày ở trên để thiết kế, cấu hình và giám sát môi trường của bạn sẽ giúp bạn giảm rủi ro và đảm bảo tuân thủ quy định.


**Phần 2: Đề xuất Bảo mật cho nhà quản trị hạ tầng:**

Chúng tôi mạnh mẽ khuyến nghị bạn xem xét mỗi máy ảo như một máy thực để đảm bảo an ninh.

**Bước 1: **Cài đặt Phần mềm Diệt virus
Phần mềm diệt virus cần được cài đặt riêng lẻ trên Máy ảo, ngay cả khi đã cài đặt bảo vệ virus trên hệ điều hành Macintosh. Để biết thêm thông tin về bảo vệ virus, cung cấp miễn phí. Sophos, bitdefender phần mềm được phân phối và hỗ trợ bởi Cloud Gravity zone, bao gồm bảo vệ chống lại virus, Trojan, worm và spyware, cũng như adware. 
Mặc dù phần mềm bảo vệ virus cung cấp một số bảo vệ chống lại spyware, chúng tôi khuyến nghị sử dụng Windows Defender trên máy ảo Windows của bạn để có thêm bảo vệ. Defender được tích hợp trong Windows. Để tìm nó, nhấp vào nút Start và gõ "Defender" vào hộp tìm kiếm.

**Bước 2:** Chọn Mật khẩu Mạnh
Mật khẩu yếu có thể bị đoán, từ đó cho phép người khác truy cập vào tệp tin và hệ thống của bạn. Tạo mật khẩu dài ít nhất tám ký tự, bao gồm số, chữ hoa và chữ thường cùng với các ký tự đặc biệt. Thông tin chi tiết về việc tạo mật khẩu mạnh có thể được tìm thấy tại Strong Passwords.

**Bước 3:** Cập nhật Hệ điều hành
Việc cập nhật hệ điều hành máy chủ và máy ảo của bạn cũng quan trọng như nhau vì cả hai loại hệ thống đều có thể bị tấn công. Cài đặt cập nhật bảo mật hệ điều hành để giữ cho hệ thống của bạn luôn được cập nhật và bảo vệ khỏi các lỗ hổng đã biết. Chúng tôi mạnh mẽ khuyến nghị sử dụng cập nhật tự động, nhưng lưu ý rằng các hệ thống máy ảo chỉ có thể nhận cập nhật khi chúng đang chạy. Nếu máy ảo của bạn chưa được khởi động trong một thời gian (hoặc ít khi để chạy đủ lâu để cập nhật), chúng tôi khuyến nghị bạn chạy cập nhật thủ công ngay khi bắt đầu máy ảo của bạn.
-	Ngoài ra, với cá máy chủ Windows chạy các dịch vụ như AD, CA, ADFS, ARMS, DHCP, DNS, Exchange, SharePoint thường chạy cluster delegate / DAG/ Farm đều cần cấu hình nâng cấp vá lỗi thủ công hoặc đặt lịch sắp xếp khác nhau để không bị gián đoạn dịch vụ. 
Tham khảo:  [Cấu hình Update windows 2k19 updated và chỉ Restart Services không reboot OS](https://thangletoan.wordpress.com/2024/03/14/cau-hinh-update-windows-2k19-updated-va-chi-restart-services-khong-reboot-os/) 

**Bước 4:** Các bước tốt nhất khi cấp phát tài nguyên máy Ảo:
1.	Không đăng ký máy ảo cho DHCP trên mạng không dây.
2.	Khi sao chép hoặc sao lưu hình ảnh VM:
-	Đảm bảo rằng máy ảo đã tắt nguồn.
-	Không sao chép thư mục khóa (chỉ có thư mục con kết thúc bằng ".lck").
3.	Khi khôi phục từ bản sao lưu, sử dụng chuyển đổi, không phải sao chép. Điều này ngăn chặn vấn đề với địa chỉ MAC trùng lặp trên cùng mạng.
4.	Xem mỗi máy ảo như một máy tính độc lập để đảm bảo an ninh. Cài đặt phần mềm quét virus. Thường xuyên cập nhật hệ điều hành.
5.	Bật "Đồng bộ thời gian giữa máy ảo và hệ điều hành máy chủ" thông qua VMware Tools được cài đặt trên máy ảo.
6.	Mạng: sử dụng NAT Networking. Đây nên là cài đặt mặc định cho các máy ảo của bạn.
7.	Người dùng nâng cao, đặc biệt là chạy khách Linux, có thể phát hiện rằng họ muốn hoặc cần xử lý phức tạp hơn với cài đặt giao diện mạng Bridge.
8.	Lên kế hoạch cẩn thận cho phân bổ đĩa VD của bạn. Không gán quá nhiều dung lượng đĩa. Rất nguy hiểm khi yêu cầu VMware tạo hình ảnh với dung lượng tối đa mà nếu tất cả các hình ảnh đều phát triển đến kích thước tối đa, chúng sẽ chiếm nhiều không gian đĩa hơn bạn có sẵn. Nếu điều này xảy ra, VMware có thể xuất hiện cảnh báo khi bạn chuẩn bị sử dụng nhiều không gian hơn bạn có. Điều này sẽ đưa bạn cơ hội giải phóng không gian đĩa hoặc thoát một cách sạch sẽ. Chúng tôi không khuyến nghị dựa vào cảnh báo. Không có đảm bảo rằng nó sẽ hiển thị trước khi xảy ra những điều xấu (mất dữ liệu hoặc hỏng hóc).

**Bước 5:** Các hình thức Sao lưu:
Không thể nhấn mạnh đủ tầm quan trọng của việc sao lưu dữ liệu của bạn. Máy ảo có nguy cơ mất dữ liệu không kém, thậm chí còn nhiều hơn, do lỗi phần cứng, hỏng tập tin, xâm nhập hệ thống và các sự kiện khác. Trong trường hợp mất dữ liệu, việc sao lưu có thể tạo ra sự khác biệt to lớn trong việc phục hồi sau một sự kiện như vậy. Cách bạn sử dụng máy ảo (VM) sẽ xác định cách tốt nhất để sao lưu cho các VM của bạn.
1.	Bạn có phần mềm/dữ liệu quan trọng trong VM (nghiên cứu, dữ liệu, v.v.):
Cài đặt các phần mềm Back Agent như: Code42/CrashPlan/ Veeam Agent for OS “viết tắt: VAB hoặc VAL” /Media Agent CS… trong máy ảo của bạn và thực hiện sao lưu định kỳ dữ liệu trong máy ảo của bạn. Phương pháp này không bảo vệ máy ảo của bạn, chỉ bảo vệ dữ liệu bên trong.
2.	VM của bạn là một ứng dụng:
Chúng tôi khuyến nghị người quản trị hệ thống tự thực hiện sao lưu. Điều này bảo vệ cả máy ảo và dữ liệu bên trong. Đơn giản là kéo và sao chép VM đến một nơi nào đó (ví dụ: ổ đĩa ngoại vi). Loại bỏ các tệp VM khỏi sao lưu thường xuyên thông qua Code42/Crashplan/VAL/VAB…

**Rủi ro bảo mật đặc biệt đối với máy ảo:**
Mặc dù máy ảo có nguy cơ giống như bất kỳ máy tính khác, bạn nên nhận thức về một số vấn đề bổ sung sau:
-	Nếu máy chủ bị xâm phạm, các tập lệnh có thể chạy trên máy chủ có thể tương tác với khách hàng ở mức đặc quyền mà khách hàng đã đăng nhập. Điều này có thể dẫn đến việc cài đặt trojan độc hại trên máy chủ và máy khách.
-	Máy ảo không được bảo vệ khỏi virus, bị xâm phạm và trong cấu hình mạng chia sẻ có thể được kẻ tấn công sử dụng để quét cả không gian địa chỉ riêng và công cộng. 
Các máy ảo khác trên máy chủ (nếu chưa được vá lỗi) cũng có thể bị khai thác qua mạng, vì vậy nên khuyến nghị cài đặt tường lửa phần mềm trên mỗi máy khách.
-	(Phiên bản doanh nghiệp  Enterprise version) Khi bật chia sẻ thư mục, chúng có thể được truy cập thông qua máy khách bị xâm phạm. Tệp sau đó có thể được đặt trên máy chủ và kẻ tấn công có thể truy cập vào hệ thống tệp của các máy khách khác.

