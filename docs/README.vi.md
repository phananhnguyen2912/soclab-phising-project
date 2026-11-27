# SOC Lab: Mô phỏng phishing trong môi trường kiểm thử

Dự án ghi lại quá trình mô phỏng phishing qua email tới mười hộp thư nhân viên thử nghiệm, mở rộng từ lab Active Directory đã xây dựng trước đó. Báo cáo tập trung vào những việc đã thực hiện, hành vi người dùng đã quan sát và bằng chứng còn cần bổ sung.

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
| Mười hộp thư lab | Nhận email chiến dịch | Chat trước ghi nhận hộp thư độc lập; có ảnh trao đổi thư qua Roundcube |
| Máy ảo Kali Linux | Môi trường sử dụng Empire và Gophish | Đã sử dụng; chờ ảnh môi trường |
| Empire | Chuẩn bị file chứa payload phục vụ mô phỏng | Đã chuẩn bị theo mô tả; chưa xác minh kết quả thực thi |
| Gophish | Gửi email HR giả lập tới mười địa chỉ lab | Dashboard hiển thị Email Sent: 10 |
| Máy nhận email | Mở mail, tải ZIP, giải nén và mở file | Có ảnh nhận thư và tải ZIP của labuser02; giải nén và mở file vẫn theo mô tả |

Chat thiết lập trước đó ghi nhận ba VM: Windows Server quản lý AD; Kali chạy Postfix/Dovecot, Roundcube và Gophish; Windows client dùng đọc thư. Các tài khoản hộp thư được quản lý riêng trên Kali, chưa có bằng chứng tích hợp xác thực AD. Không dùng bảng IP của lab AD cũ làm sơ đồ địa chỉ cho lab email hiện tại.

## Những việc đã hoàn thành

### 1. Tạo mười tài khoản thử nghiệm trong Active Directory

Tôi đã tạo mười tài khoản `labuser` trên Windows Server bằng Active Directory để đại diện cho nhân viên công ty trong lab. Chiến dịch sử dụng mười địa chỉ email tương ứng với mười nhân viên thử nghiệm.

![Mười tài khoản AD đang bật](../evidence/01-ad-test-users.png)

*E01 — PowerShell trên Windows Server liệt kê đủ `labuser01` đến `labuser10`, đều được bật và có tổng số 10. Cột `mail` còn trống tại thời điểm kiểm tra; UPN chưa chứng minh tài khoản có hộp thư.*

### Kiểm tra mail trước chiến dịch

Tôi đã thử gửi thư qua Roundcube từ `labuser02` tới `labuser01`. Ảnh ngày 26/11/2026 là bước kiểm tra dịch vụ mail trước chiến dịch, không phải email của chiến dịch phishing.

![Kiểm tra gửi nhận thư qua Roundcube](../evidence/02-roundcube-mail-test.png)

*E02 — Ảnh chứng minh khả năng trao đổi thư của cặp tài khoản được kiểm tra; chưa chứng minh cả mười người nhận đều nhận email chiến dịch.*

### 2. Chuẩn bị tệp đính kèm trong lab

Tôi sử dụng Empire trong quy trình chuẩn bị file chứa payload cho bài mô phỏng và đưa file lên Kali để sử dụng trong chiến dịch. Mô tả ban đầu gọi gói tài liệu là `TaiLieuLab.zip`, nhưng ảnh email thực tế hiển thị attachment `hopdong1.zip`. Báo cáo ghi riêng hai tên, chưa khẳng định đây là cùng một artifact.

Cần xác nhận thêm loại file, nội dung ZIP và trình tự tạo/chuyển file. Việc người dùng mở file được ghi nhận riêng với việc payload có thực thi thành công hay không. Repository chỉ lưu tài liệu và bằng chứng, không chứa payload thực thi hoặc hướng dẫn tạo payload.

**Ảnh cần bổ sung:** nội dung ZIP và thư mục sau giải nén, hiển thị tên cùng phần mở rộng của file. Có thể bổ sung ảnh tổng quan Empire đã che thông tin nhạy cảm nếu có.

### 3. Gửi chiến dịch bằng Gophish

Tôi dùng Gophish gửi email giả lập Phòng Nhân sự tới mười địa chỉ email nhân viên thử nghiệm. Email viết bằng tiếng Việt, cá nhân hóa lời chào bằng `{{.FirstName}} {{.LastName}}`.

Nội dung thông báo cập nhật hợp đồng lao động, đề nghị kiểm tra thông tin cá nhân và mức lương, đồng thời phản hồi trong 48 giờ. Bản nội dung cung cấp ban đầu nhắc `TaiLieuLab.zip`; email thực nhận ghi `Hopdong1.zip` và hiển thị attachment `hopdong1.zip`. Email giới thiệu gói tài liệu mô phỏng cần tải, giải nén. Chữ ký là “Phòng Nhân sự / SOC Lab”.

Đây là mô tả mẫu email đã sử dụng; chưa phải bằng chứng rằng cả mười thư đều tới inbox hoặc mọi người nhận đều tương tác.

![Kết quả chiến dịch Gophish](../evidence/04-campaign-results.png)

*E04 — Chiến dịch `SOC-ZIP-All-10` hiển thị Email Sent: 10; Email Opened, Clicked Link, Submitted Data và Email Reported đều bằng 0 tại thời điểm chụp. Email Sent là trạng thái gửi, chưa chứng minh cả 10 thư vào inbox. Giờ trên dashboard và đồng hồ Windows khác nhau; chưa chuẩn hóa thời gian.*

Vẫn cần ảnh mẫu email đã lưu và danh sách đầy đủ mười người nhận hoặc bản xuất đã loại thông tin nhạy cảm.

### 4. Quan sát một người dùng mở file sau giải nén

Ảnh cho thấy `labuser02` đã nhận và tải attachment. Người thực hiện lab cũng mô tả thao tác giải nén và mở file tiếp theo:

```text
Mở email
    -> Tải hopdong1.zip (tên hiển thị trong ảnh)
    -> Giải nén
    -> Mở một file trong thư mục đã giải nén
```

![Email nhận được và lịch sử tải ZIP](../evidence/05-received-email-and-downloads.png)

*E05 — Roundcube đăng nhập bằng `labuser02@soclab.test`, hiển thị email HR và attachment `hopdong1.zip`. Lịch sử Downloads có ba mục `hopdong1.zip`, `hopdong1 (1).zip`, `hopdong1 (2).zip`; đó là các mục tải trong cùng trình duyệt, không phải ba người nhận khác nhau.*

Ảnh xác nhận nhận, xem thư và tải ZIP trên Windows; chưa cho thấy giải nén hoặc thực thi. Tab nền có tên `hopdong.pdf` chưa chứng minh payload Empire chạy. Thao tác mở file sau giải nén vẫn theo mô tả, chưa đủ chứng minh agent kết nối về.

**Bằng chứng còn cần:** thư mục giải nén hiển thị phần mở rộng, tên file thực tế đã mở và log endpoint nếu có.

## Kết quả và mức độ xác minh

| Hạng mục | Kết quả hiện được ghi nhận | Mức độ xác minh |
|---|---|---|
| Tài khoản AD thử nghiệm | 10 tài khoản đang bật | E01 xác nhận danh sách và trạng thái |
| Gửi chiến dịch | Email Sent: 10 | E04 xác nhận tổng số trên dashboard; còn thiếu danh sách người nhận |
| Nhận thư và tải ZIP | Ghi nhận với labuser02 | E05 hỗ trợ xác nhận |
| Giải nén và mở file | Theo mô tả ở 1 người dùng | Chờ ảnh hoặc log |
| Sự kiện theo dõi tại thời điểm chụp | 0 lượt mở, click, gửi dữ liệu, báo cáo | E04; số lượt mở được theo dõi khác với thao tác xem thư trong E05 |
| Hành vi 9 người còn lại | Chưa cung cấp | Chưa kết luận |
| Payload thực thi | Chưa xác minh | Cần bằng chứng thực thi trên endpoint |
| Agent Empire kết nối về | Chưa xác minh | Cần bằng chứng phiên kết nối và đối chiếu với máy nhận |
| SOC phát hiện chiến dịch | Chưa xác minh | Cần log hoặc cảnh báo liên quan |

Báo cáo chưa công bố tỷ lệ người thực tế mở mail, tỷ lệ thực thi hoặc tỷ lệ chiếm quyền. Số lượt mở được theo dõi bằng 0 không mâu thuẫn với ảnh xem thư phía người nhận. Việc tải attachment thông thường từ Roundcube không tự tạo sự kiện click liên kết theo dõi của Gophish.

## Bằng chứng và bước bổ sung

Đã lấy lại bốn ảnh gốc từ chat thiết lập trước và chèn vào các bước tương ứng. [Danh sách bằng chứng](../evidence/README.md) ghi nguồn, giới hạn và phần còn thiếu. Không dùng ảnh password spraying hoặc khóa tài khoản trong lab AD cũ làm bằng chứng phishing.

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
