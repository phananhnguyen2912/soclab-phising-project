# SOC Lab: Mô phỏng phishing trong môi trường kiểm thử

Tôi xây dựng dự án này để mô phỏng phishing qua email tới mười hộp thư nhân viên thử nghiệm, mở rộng từ lab Active Directory tôi đã triển khai trước đó. Tôi ghi lại quá trình thiết lập, thao tác trên máy người nhận và kết quả tương tác qua Empire; phần phân tích SOC sẽ được bổ sung sau.

[Bản tiếng Anh](../README.md) · [Danh sách ảnh cần bổ sung](../evidence/README.md) · [Lab Active Directory trước đó](https://github.com/phananhnguyen2912/soc-active-directory-detection-lab)

## Mục tiêu

- Mở rộng lab Active Directory sang tình huống email giả lập trong doanh nghiệp.
- Sử dụng Gophish gửi chiến dịch tới mười địa chỉ email thử nghiệm.
- Ghi nhận chuỗi hành vi từ mở email đến mở file sau khi giải nén.
- Chuẩn bị bằng chứng phục vụ điều tra endpoint và phân tích SOC ở bước tiếp theo.

## Nền tảng và môi trường

Lab nền tảng là [Active Directory SOC Detection Lab](https://github.com/phananhnguyen2912/soc-active-directory-detection-lab), đã có domain `soclab.test`, Windows Server làm domain controller, máy Windows tham gia domain và chuyển Windows Security log về Splunk. Các bài điều tra đã có gồm đăng nhập thất bại, password spraying và khóa/mở khóa tài khoản.

Những kết quả đó thuộc lab trước. Chúng chưa chứng minh rằng chiến dịch phishing trong dự án này đã được Splunk phát hiện.

| Thành phần | Vai trò trong bài thực hành | Trạng thái tài liệu |
|---|---|---|
| Windows Server / Active Directory | Tạo mười tài khoản nhân viên thử nghiệm | Ảnh xác nhận 10 tài khoản đang bật |
| Mười hộp thư lab | Nhận email chiến dịch | Tôi cấu hình hộp thư độc lập và kiểm tra gửi nhận qua Roundcube |
| Máy ảo Kali Linux | Chạy Empire/Starkiller và các dịch vụ email lab | E06 có Starkiller trên Kali; E04 có Gophish |
| Empire | Mô phỏng đối thủ và quản lý agent lab | E06, E10, E12 hiển thị listener, phiên agent và duyệt thư mục từ xa |
| Gophish | Gửi email HR giả lập tới mười địa chỉ lab | Dashboard hiển thị Email Sent: 10 |
| Máy nhận email | Nhận thư, tải ZIP và tương tác với nội dung đã giải nén | Tôi thực hiện thao tác người nhận trên Windows; E05, E07 và E13 ghi lại các artifact phía client |

Lab sử dụng ba VM: Windows Server quản lý AD; Kali chạy Postfix/Dovecot, Roundcube và Gophish; Windows client dùng đọc thư. Các tài khoản hộp thư được quản lý riêng trên Kali.

## Những việc đã hoàn thành

### 1. Tạo mười tài khoản thử nghiệm trong Active Directory

Tôi đã tạo mười tài khoản `labuser` trên Windows Server bằng Active Directory để đại diện cho nhân viên công ty trong lab. Chiến dịch sử dụng mười địa chỉ email tương ứng với mười nhân viên thử nghiệm.

![Mười tài khoản AD đang bật](../evidence/01-ad-test-users.png)

*E01 — PowerShell trên Windows Server liệt kê đủ `labuser01` đến `labuser10`, đều được bật và có tổng số 10. Cột `mail` còn trống tại thời điểm kiểm tra; UPN chưa chứng minh tài khoản có hộp thư.*

### Kiểm tra mail trước chiến dịch

Tôi đã thử gửi thư qua Roundcube từ `labuser02` tới `labuser01`. Ảnh ngày 26/11/2026 là bước kiểm tra dịch vụ mail trước chiến dịch, không phải email của chiến dịch phishing.

![Kiểm tra gửi nhận thư qua Roundcube](../evidence/02-roundcube-mail-test.png)

*E02 — Ảnh chứng minh khả năng trao đổi thư của cặp tài khoản được kiểm tra; chưa chứng minh cả mười người nhận đều nhận email chiến dịch.*

### 2. Thiết lập Empire và chuẩn bị bài mô phỏng

Tôi cài Empire trên Kali theo hướng dẫn GitHub, khởi động Empire server và mở Starkiller để quản lý lab bằng giao diện đồ họa. Empire cung cấp backend của môi trường mô phỏng; Starkiller là giao diện quản trị trên trình duyệt. Vai trò hai thành phần được mô tả trong [dự án Empire](https://github.com/BC-SECURITY/Empire) và [dự án Starkiller](https://github.com/BC-SECURITY/Starkiller).

Sau khi đăng nhập Starkiller tại `http://127.0.0.1:1337`, tôi tạo listener tên `http`, sử dụng template HTTP, host `http://192.168.56.10` và cổng `80`. Tôi kiểm tra chỉ báo màu xanh trong trang Listeners. Tôi dùng Starkiller để quản trị Empire và endpoint listener riêng để phục vụ liên lạc của agent trong lab.

Tôi chuẩn bị launcher dưới dạng Windows batch file, đặt tên là `stager.bat`, để sử dụng trong bài mô phỏng. Tôi chuyển các file lab sang Windows client và dùng tài liệu PDF thật tên `hopdong.pdf` trong kịch bản. Tôi đóng gói tệp đính kèm thành `hopdong1.zip` rồi gửi bằng Gophish.

Tôi mô phỏng tệp đính kèm mang hình thức tài liệu PDF: khi mở mục tài liệu trong lab, PDF hợp đồng thật được hiển thị, đồng thời batch launcher chạy nền và agent Empire kết nối từ Windows client. Mục hiển thị có tên `Hop_Dong_Lao_Dong`, được Windows xác định là Shortcut; `stager.bat` là Windows batch file riêng. Tôi ghi rõ hai loại file vì đây là hai artifact khác nhau trong lab của tôi.

Sau khi có phiên agent, tôi dùng phiên đó để duyệt thư mục trên máy client và hiển thị thông báo thử nghiệm trên Windows. Các phần bên dưới ghi lại kết quả này. Báo cáo mô tả hành vi và kết quả, lược bỏ các lệnh tạo launcher ngụy trang và kích hoạt payload nền.

![Listener HTTP của Empire trong Starkiller trên Kali](../evidence/06-empire-starkiller-listener.png)

*E06 — Trang Listeners của Starkiller trên Kali hiển thị listener `http` cùng chỉ báo màu xanh. Ảnh xác nhận cấu hình listener được hiển thị; phiên agent được minh họa ở E10.*

### 3. Gửi chiến dịch bằng Gophish

Tôi dùng Gophish gửi email giả lập Phòng Nhân sự tới mười địa chỉ email nhân viên thử nghiệm. Email viết bằng tiếng Việt, cá nhân hóa lời chào bằng `{{.FirstName}} {{.LastName}}`.

Nội dung thông báo cập nhật hợp đồng lao động, đề nghị kiểm tra thông tin cá nhân và mức lương, đồng thời phản hồi trong 48 giờ. Tệp đính kèm có tên `hopdong1.zip` xuyên suốt bài thực hành. Email giới thiệu gói tài liệu mô phỏng cần tải, giải nén. Chữ ký là “Phòng Nhân sự / SOC Lab”.

Đây là mô tả mẫu email đã sử dụng; chưa phải bằng chứng rằng cả mười thư đều tới inbox hoặc mọi người nhận đều tương tác.

![Mẫu email HR hiện tại trên Gophish](../evidence/03-email-template.png)

*E03 — Template hiện tại `SOC-Lab-ZIP` có tiêu đề `[SOC-LAB] Hop Dong lao dong`, nội dung HR nhắc `Hopdong1.zip`. Add Tracking Image đang tắt tại thời điểm chụp. Danh sách attachment nằm ngoài khung ảnh; E05 hiển thị attachment trong thư nhận được. Không sử dụng ảnh bản nháp cũ.*

![Kết quả chiến dịch Gophish](../evidence/04-campaign-results.png)

*E04 — Chiến dịch `SOC-ZIP-All-10` hiển thị Email Sent: 10; Email Opened, Clicked Link, Submitted Data và Email Reported đều bằng 0 tại thời điểm chụp. Email Sent là trạng thái gửi, chưa chứng minh cả 10 thư vào inbox. Giờ trên dashboard và đồng hồ Windows khác nhau; chưa chuẩn hóa thời gian.*

Vẫn cần ảnh danh sách đầy đủ mười người nhận hoặc bản xuất đã loại thông tin nhạy cảm. E03 ghi lại template hiện tại, chưa xác nhận cấu hình theo dõi có giống lúc khởi chạy chiến dịch hay không.

### 4. Quan sát một người dùng mở file sau giải nén

Tôi dùng hộp thư thử nghiệm `labuser02` trên Windows client để đóng vai người nhận. Tôi mở email, tải `hopdong1.zip`, giải nén và mở mục tài liệu trong lab:

```text
Mở email
    -> Tải hopdong1.zip (tên hiển thị trong ảnh)
    -> Giải nén
    -> Mở một file trong thư mục đã giải nén
```

![Email nhận được và lịch sử tải ZIP](../evidence/05-received-email-and-downloads.png)

*E05 — Roundcube đăng nhập bằng `labuser02@soclab.test`, hiển thị email HR và attachment `hopdong1.zip`. Lịch sử Downloads có ba mục `hopdong1.zip`, `hopdong1 (1).zip`, `hopdong1 (2).zip`; đó là các mục tải trong cùng trình duyệt, không phải ba người nhận khác nhau.*

Ảnh xác nhận nhận, xem thư và tải ZIP trên Windows; chưa cho thấy giải nén hoặc thực thi. Bằng chứng phiên agent sau đó được đánh giá riêng bên dưới.

![Shortcut mang biểu tượng PDF trong thư mục Windows](../evidence/07-extracted-shortcut.png)

*E07 — Thư mục `hopdong1` có `Hop_Dong_Lao_Dong`, mang biểu tượng PDF nhưng Windows ghi loại Shortcut. Ảnh minh họa cách file hiển thị với người dùng lab, chưa hiển thị target của shortcut hoặc trình tự khởi chạy.*

### 5. Kiểm tra kết quả phiên Empire trong lab

Sau thao tác trên Windows, tôi kiểm tra trang Agents của Starkiller và thấy hai phiên PowerShell vừa hoạt động trên máy client `CLIENT01`. Cả hai chạy dưới tài khoản local `CLIENT01\phananh2912`. Tôi ghi nhận hai phiên trên cùng một máy, không tính thành hai người nhận khác nhau.

![Hai phiên agent PowerShell từ CLIENT01](../evidence/10-empire-sessions.png)

*E10 — Starkiller liệt kê `5BDCSU6C` và `GALGX6B9` trên CLIENT01, có Last Seen gần thời điểm chụp. Địa chỉ nội bộ do agent báo về là `10.0.2.15`.*

Tôi chọn agent `GALGX6B9` và sử dụng File Browser để liệt kê thư mục tại `C:\`. Tôi cũng dùng phiên lab để hiển thị hộp thoại thông báo thử nghiệm trên Windows. Tôi lưu ảnh danh sách thư mục ở E12 và hộp thoại phía client cùng PDF, batch file ở E13.

![Duyệt thư mục qua agent Empire](../evidence/12-empire-file-browser.png)

*E12 — Agent `GALGX6B9` hiển thị cây thư mục C:\ với các thư mục Windows. Ảnh hỗ trợ xác nhận việc liệt kê thư mục từ xa, chưa chứng minh mọi file đã được đọc hoặc tải về.*

![Hộp thoại thử nghiệm trên máy Windows lab](../evidence/13-windows-test-dialog.png)

*E13 — Máy Windows hiển thị hộp thoại thông báo bên cạnh tài liệu PDF và `stager` có loại Windows Batch File. Ảnh hỗ trợ xác định loại file; chưa có task Empire tương ứng hoặc cây tiến trình.*

Tôi dùng `labuser02@soclab.test` để nhận email, còn agent chạy dưới tài khoản Windows `CLIENT01\phananh2912`. Bằng chứng của tôi ghi nhận kết nối agent và duyệt thư mục từ xa. Tôi chưa ghi nhận quyền nâng cao hoặc thu thập đủ log tiến trình endpoint, lịch sử task để điều tra trọn vẹn chuỗi email đến thực thi; tôi sẽ bổ sung trong giai đoạn phân tích SOC.

## Kết quả và mức độ xác minh

| Hạng mục | Kết quả hiện được ghi nhận | Mức độ xác minh |
|---|---|---|
| Tài khoản AD thử nghiệm | 10 tài khoản đang bật | E01 xác nhận danh sách và trạng thái |
| Gửi chiến dịch | Email Sent: 10 | E04 xác nhận tổng số trên dashboard; còn thiếu danh sách người nhận |
| Nhận thư và tải ZIP | Ghi nhận với labuser02 | E05 hỗ trợ xác nhận |
| Nội dung sau giải nén | Tôi mở mục tài liệu sau khi giải nén ZIP | E07 và E13 có shortcut, PDF và batch file |
| Sự kiện theo dõi tại thời điểm chụp | 0 lượt mở, click, gửi dữ liệu, báo cáo | E04; số lượt mở được theo dõi khác với thao tác xem thư trong E05 |
| Hành vi 9 người còn lại | Tôi chưa ghi lại tương tác của các tài khoản này | Chưa kết luận |
| Phiên Empire | Hai agent PowerShell vừa liên lạc trên CLIENT01 | E10 hiển thị các phiên |
| Duyệt thư mục từ xa | Có danh sách thư mục C:\ qua agent | E12 hỗ trợ xác nhận khả năng liệt kê thư mục |
| Hộp thoại thử nghiệm trên Windows | Tôi hiển thị thông báo qua phiên lab | E13 ghi lại kết quả trên client; chưa đính kèm lịch sử task |
| Đối chiếu email với tiến trình | Chưa xác nhận bằng telemetry | Cần log endpoint và thời gian phiên/task tương ứng |
| SOC phát hiện chiến dịch | Chưa xác minh | Cần log hoặc cảnh báo liên quan |

Báo cáo chưa công bố tỷ lệ người thực tế mở mail, tỷ lệ thực thi hoặc tỷ lệ chiếm quyền. Số lượt mở được theo dõi bằng 0 không mâu thuẫn với ảnh xem thư phía người nhận. Việc tải attachment thông thường từ Roundcube không tự tạo sự kiện click liên kết theo dõi của Gophish.

## Bằng chứng và bước bổ sung

Đã chèn mười ảnh gốc về tài khoản AD, kiểm tra mail, template hiện tại, kết quả gửi, tải attachment, listener, nội dung giải nén và kết quả phiên agent. [Danh sách bằng chứng](../evidence/README.md) ghi nguồn, giới hạn và phần còn thiếu. Không dùng ảnh password spraying hoặc khóa tài khoản trong lab AD cũ làm bằng chứng phishing.

Thông tin hữu ích để bổ sung gồm phần mở rộng của file đã mở, thời điểm thao tác, cây tiến trình trên máy nhận, log endpoint và phiên Empire hoặc kết quả Splunk có thể đối chiếu. Lab trước thu thập Security log trên DC01; riêng nguồn log này chưa chứng minh có khả năng quan sát việc thực thi file trên máy người nhận.

## Kỹ năng thực hành

- Quản trị tài khoản thử nghiệm bằng Active Directory.
- Quản lý email và chiến dịch lab bằng Gophish.
- Sử dụng Empire trong mô phỏng đối thủ có kiểm soát.
- Ghi chép quá trình xử lý tệp đính kèm và tương tác người dùng.
- Thu thập bằng chứng, phân biệt hành vi quan sát được với kết quả thực thi chưa xác minh.

## Phạm vi

Bài thực hành sử dụng hệ thống và tài khoản thử nghiệm trong SOC lab. Nội dung công bố giới hạn ở tài liệu và bằng chứng đã che thông tin nhạy cảm; không đưa thông tin đăng nhập thật, private key, payload thực thi hoặc dữ liệu người dùng nhạy cảm vào Git.

## Tham khảo

- [Lab Active Directory nền tảng](https://github.com/phananhnguyen2912/soc-active-directory-detection-lab)
- [Empire](https://github.com/BC-SECURITY/Empire)
- [Gophish](https://github.com/gophish/gophish)
