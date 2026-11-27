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
| Windows Server / Active Directory | Tạo mười tài khoản nhân viên thử nghiệm | Đã thực hiện theo mô tả; chờ ảnh |
| Mười hộp thư lab | Nhận email chiến dịch | Đã sử dụng; chưa mô tả cách tạo hộp thư hoặc tích hợp AD |
| Máy ảo Kali Linux | Môi trường sử dụng Empire và Gophish | Đã sử dụng; chờ ảnh môi trường |
| Empire | Chuẩn bị file chứa payload phục vụ mô phỏng | Đã chuẩn bị theo mô tả; chưa xác minh kết quả thực thi |
| Gophish | Gửi email HR giả lập tới mười địa chỉ lab | Đã thực hiện theo mô tả; chờ bằng chứng chiến dịch |
| Máy nhận email | Mở mail, tải ZIP, giải nén và mở file | Ghi nhận một người dùng thử nghiệm; chờ bằng chứng endpoint |

Mô tả ban đầu của repository nhắc tới hộp thư độc lập và Roundcube. Cần bổ sung cấu hình và sơ đồ máy ảo để xác nhận; báo cáo chưa giả định các hộp thư đăng nhập bằng tài khoản AD.

## Những việc đã hoàn thành

### 1. Tạo mười tài khoản thử nghiệm trong Active Directory

Tôi đã tạo mười tài khoản `labuser` trên Windows Server bằng Active Directory để đại diện cho nhân viên công ty trong lab. Chiến dịch sử dụng mười địa chỉ email tương ứng với mười nhân viên thử nghiệm.

**Ảnh cần bổ sung:** danh sách đủ mười tài khoản trong Active Directory Users and Computers và danh sách mười email nhận chiến dịch.

### 2. Chuẩn bị tệp đính kèm trong lab

Tôi sử dụng Empire trong quy trình chuẩn bị file chứa payload cho bài mô phỏng. File được đưa lên Kali để sử dụng trong chiến dịch và đặt trong gói tài liệu `TaiLieuLab.zip`.

Cần xác nhận thêm loại file, nội dung ZIP và trình tự tạo/chuyển file. Việc người dùng mở file được ghi nhận riêng với việc payload có thực thi thành công hay không. Repository chỉ lưu tài liệu và bằng chứng, không chứa payload thực thi hoặc hướng dẫn tạo payload.

**Ảnh cần bổ sung:** nội dung ZIP và thư mục sau giải nén, hiển thị tên cùng phần mở rộng của file. Có thể bổ sung ảnh tổng quan Empire đã che thông tin nhạy cảm nếu có.

### 3. Gửi chiến dịch bằng Gophish

Tôi dùng Gophish gửi email giả lập Phòng Nhân sự tới mười địa chỉ email nhân viên thử nghiệm. Email viết bằng tiếng Việt, cá nhân hóa lời chào bằng `{{.FirstName}} {{.LastName}}`.

Nội dung thông báo cập nhật hợp đồng lao động, đề nghị kiểm tra thông tin cá nhân và mức lương, đồng thời phản hồi trong 48 giờ. Email nêu rõ `TaiLieuLab.zip` chứa tài liệu mô phỏng và yêu cầu tải, giải nén để kiểm tra. Chữ ký là “Phòng Nhân sự / SOC Lab”.

Đây là mô tả mẫu email đã sử dụng; chưa phải bằng chứng rằng cả mười thư đều tới inbox hoặc mọi người nhận đều tương tác.

**Ảnh cần bổ sung:** mẫu email, nhóm mười người nhận và kết quả chiến dịch trên Gophish.

### 4. Quan sát một người dùng mở file sau giải nén

Trong bài thực hành, một nhân viên thử nghiệm đã thực hiện chuỗi hành vi:

```text
Mở email
    -> Tải TaiLieuLab.zip
    -> Giải nén
    -> Mở một file trong thư mục đã giải nén
```

Chuỗi trên được ghi nhận theo quan sát của người thực hiện lab; chưa có ảnh hoặc log đính kèm. Mở file chưa đủ chứng minh payload đã chạy hoặc agent Empire đã kết nối về.

**Ảnh cần bổ sung:** email trong hộp thư người nhận, file ZIP tải xuống, thư mục đã giải nén và log endpoint nếu có.

## Kết quả và mức độ xác minh

| Hạng mục | Kết quả hiện được ghi nhận | Mức độ xác minh |
|---|---|---|
| Tài khoản AD thử nghiệm | Đã tạo 10 tài khoản | Theo mô tả người thực hiện; chờ ảnh |
| Người nhận chiến dịch | Nhắm tới 10 địa chỉ email lab | Theo mô tả; chờ ảnh hoặc bản xuất chiến dịch |
| Chuỗi tải, giải nén, mở file | Quan sát ở 1 người dùng | Theo mô tả; chờ bằng chứng |
| Tổng số thư phát thành công/lượt mở ghi nhận | Chưa cung cấp | Không suy ra 10 thư đã phát thành công hoặc đúng 1 lượt mở |
| Hành vi 9 người còn lại | Chưa cung cấp | Chưa kết luận |
| Payload thực thi | Chưa xác minh | Cần bằng chứng thực thi trên endpoint |
| Agent Empire kết nối về | Chưa xác minh | Cần bằng chứng phiên kết nối và đối chiếu với máy nhận |
| SOC phát hiện chiến dịch | Chưa xác minh | Cần log hoặc cảnh báo liên quan |

Báo cáo chưa công bố tỷ lệ mở mail, tỷ lệ thực thi hoặc tỷ lệ chiếm quyền. Sự kiện theo dõi của Gophish và hành vi trên endpoint sẽ được ghi riêng khi có bằng chứng.

## Bằng chứng và bước bổ sung

Chưa có ảnh được đính kèm. [Danh sách bằng chứng](../evidence/README.md) chỉ rõ tên file đề xuất và nội dung mỗi ảnh cần chứng minh. Khi có ảnh, chúng sẽ được chèn vào đúng bước cùng chú thích.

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
