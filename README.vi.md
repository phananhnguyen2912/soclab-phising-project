# SOC Phishing Simulation Lab

SOC home lab cá nhân mô phỏng phishing bằng tệp đính kèm tới 10 hộp thư nhân viên thử nghiệm. Dự án mở rộng từ [Active Directory SOC Detection Lab](https://github.com/phananhnguyen2912/soc-active-directory-detection-lab), kết hợp gửi email bằng Gophish, thao tác người nhận trên Windows và hoạt động agent Empire.

[Bản tiếng Anh](README.md)

## Môi trường lab

| Hệ thống | Vai trò |
|---|---|
| Windows Server | Active Directory và DNS cho `soclab.test`; 10 tài khoản từ `labuser01` đến `labuser10` |
| Kali Linux | Empire server, Starkiller, Gophish, Postfix, Dovecot và Roundcube |
| CLIENT01 | Windows 11 dùng nhận email và thực hiện thao tác người nhận |

3 VM chạy trong Oracle VirtualBox, dùng chung mạng host-only và mỗi máy có card NAT riêng. Tài khoản hộp thư được quản lý trên Kali. Roundcube cung cấp webmail tại `http://192.168.56.10:8080/roundcube/`; Starkiller chạy tại `http://127.0.0.1:1337` và trang quản trị Gophish tại `https://127.0.0.1:3333` trên Kali.

## Quá trình thực hành

| Giai đoạn | Nội dung | Trạng thái | Bằng chứng |
|---|---|---|---|
| 1 — Tài khoản và mail | 10 tài khoản AD đang bật, hộp thư độc lập và gửi nhận qua Roundcube | Hoàn thành | [Tài khoản AD](evidence/01-ad-test-users.png) · [Kiểm tra mail](evidence/02-roundcube-mail-test.png) |
| 2 — Môi trường Empire | Empire server, Starkiller và listener HTTP | Hoàn thành | [Listener](evidence/06-empire-starkiller-listener.png) |
| 3 — Chiến dịch Gophish | Sending profile, nhóm người nhận, template HR và gửi `hopdong1.zip` tới 10 địa chỉ lab | Hoàn thành | [Template](evidence/03-email-template.png) · [Chiến dịch](evidence/04-campaign-results.png) |
| 4 — Thao tác người nhận và agent | Tải/giải nén ZIP, mở shortcut, kết nối agent, duyệt thư mục và hiển thị thông báo Windows | Hoàn thành | [Email nhận được](evidence/05-received-email-and-downloads.png) · [Shortcut](evidence/07-extracted-shortcut.png) · [Agent](evidence/10-empire-sessions.png) · [File Browser](evidence/12-empire-file-browser.png) · [Thông báo](evidence/13-windows-test-dialog.png) |
| 5 — Phân tích và phát hiện (Blue Team) | Thu thập Sysmon, bắt gói Wireshark, đối chiếu SIEM, viết rule và ánh xạ ATT&CK | Đang thực hiện | Phạm vi phân tích bên dưới |

### Thiết lập Empire và tệp đính kèm

Empire được cài trên Kali theo hướng dẫn GitHub của dự án. Sau khi khởi động server, Starkiller được mở để quản lý bằng giao diện đồ họa. Listener tên `http` sử dụng HTTP, host `http://192.168.56.10` và cổng `80`.

Lab sử dụng Windows batch launcher tên `stager.bat` và tài liệu hợp đồng PDF thật tên `hopdong.pdf`. Gói tài liệu sau giải nén hiển thị shortcut `Hop_Dong_Lao_Dong` mang biểu tượng PDF. Thư mục hỗ trợ chứa batch file và PDF thật được ẩn khỏi chế độ xem File Explorer thông thường. Vì vậy, giao diện ban đầu hiển thị shortcut giống mục tài liệu, còn các file hỗ trợ nằm trong thư mục ẩn.

Trong lần thử có kiểm soát, mở shortcut hiển thị PDF thật, đồng thời batch launcher chạy nền và agent Empire kết nối từ CLIENT01. Gói tài liệu được gửi dưới tên `hopdong1.zip`.

### Thiết lập Gophish và chiến dịch

Gophish chạy trên Kali, cung cấp giao diện quản lý chiến dịch tại `https://127.0.0.1:3333`. Công cụ quản lý sending profile, nhóm người nhận, template email, tệp đính kèm và kết quả chiến dịch. Postfix phụ trách gửi nhận qua SMTP, Dovecot cung cấp truy cập hộp thư và Roundcube cung cấp giao diện webmail cho người nhận.

| Thành phần Gophish | Cấu hình trong lab |
|---|---|
| Sending profile | `SOC-Lab-Postfix`, sử dụng Postfix trên cùng VM Kali |
| SMTP endpoint | `127.0.0.1:25` |
| Người gửi | `SOC Lab <training@soclab.test>` |
| Nhóm người nhận | `SOC-Lab-10`, gồm `labuser01@soclab.test` đến `labuser10@soclab.test` |
| Template email | `SOC-Lab-ZIP` |
| Tệp đính kèm | `hopdong1.zip` |
| Chiến dịch | `SOC-ZIP-All-10` |

Trước chiến dịch, Roundcube đã gửi nhận thư thành công giữa `labuser02` và `labuser01`; Gophish cũng gửi email kiểm tra thành công tới `labuser01`. Sending profile này sau đó được sử dụng cho chiến dịch 10 người nhận.

```text
Chiến dịch Gophish trên Kali
    -> Postfix gửi thư qua SMTP
    -> Các hộp thư lab độc lập
    -> Roundcube trên máy Windows client
    -> Người nhận tải hopdong1.zip
```

### Template email và kết quả Gophish

Template `SOC-Lab-ZIP` sử dụng tiêu đề `[SOC-LAB] Hop Dong lao dong`, cá nhân hóa lời chào bằng `{{.FirstName}} {{.LastName}}`. Email tiếng Việt giả lập Phòng Nhân sự gửi hợp đồng lao động cập nhật, yêu cầu kiểm tra thông tin cá nhân và mức lương trong 48 giờ, đồng thời nhắc tới tệp đính kèm `hopdong1.zip`. Chữ ký là “Phòng Nhân sự / SOC Lab”.

Dashboard chiến dịch ghi nhận `Email Sent: 10`. Tại thời điểm chụp, lượt mở được theo dõi, click liên kết, gửi dữ liệu và báo cáo email đều bằng 0. Template hiện tại tắt Add Tracking Image. ZIP là tệp đính kèm được tải qua Roundcube; thao tác này được ghi lại trong trình duyệt người nhận, không phải lượt click liên kết Gophish.

[Ảnh template](evidence/03-email-template.png), [dashboard chiến dịch](evidence/04-campaign-results.png) và [hộp thư kèm lịch sử tải](evidence/05-received-email-and-downloads.png) lần lượt ghi lại mẫu thư, kết quả gửi và thao tác người nhận.

### Diễn biến sau khi người nhận mở tệp đính kèm

1. **Tải và giải nén.** Người nhận thử nghiệm mở email HR trong hộp thư `labuser02@soclab.test`, tải `hopdong1.zip` và giải nén trên CLIENT01. Thư mục giải nén hiển thị `Hop_Dong_Lao_Dong` mang biểu tượng PDF; Windows xác định mục này là Shortcut.
2. **Mở mục giả dạng PDF.** Người nhận mở shortcut như tài liệu hợp đồng. PDF thật `hopdong.pdf` xuất hiện trên màn hình, đồng thời Windows batch launcher chạy nền. Batch file và PDF nằm trong thư mục hỗ trợ đã được ẩn trong gói tài liệu.
3. **Agent kết nối.** Agent PowerShell kết nối từ CLIENT01 tới listener HTTP của Empire trên Kali. Starkiller hiển thị hostname Windows, tài khoản thực thi và trạng thái hoạt động gần nhất của các phiên.
4. **Tương tác từ xa.** Phiên agent được dùng để liệt kê cây thư mục `C:\` của client và hiển thị thông báo thử nghiệm trên Windows. Phiên chạy dưới `CLIENT01\phananh2912`, còn `labuser02@soclab.test` là hộp thư dùng cho tình huống người nhận.

Việc PDF hiển thị ở giao diện cùng hoạt động agent nền là hành vi trọng tâm của giai đoạn phân tích Blue Team.

## Giai đoạn 5 — Phân tích & phát hiện (Blue Team)

**Trạng thái: Đang thực hiện.** Giai đoạn này tập trung vào log endpoint, traffic giữa client và Kali, đối chiếu SIEM và kiểm tra rule phát hiện.

| Hạng mục | Phạm vi phân tích | Trạng thái |
|---|---|---|
| Windows endpoint | Bật Sysmon trên CLIENT01, thu thập sự kiện tiến trình, tạo file và kết nối mạng | Đang thực hiện |
| Traffic mạng | Dùng Wireshark bắt traffic client–Kali, phân tích HTTP, thời gian request và dấu hiệu C2 beacon | Đang thực hiện |
| Đưa log vào SIEM | Chuyển log client vào Splunk/ELK và đồng bộ mốc thời gian | Đang thực hiện |
| Rule phát hiện | Đối chiếu thực thi từ shortcut, command line PowerShell đáng ngờ và kết nối ra ngoài | Đang thực hiện |
| Ánh xạ ATT&CK | Liên hệ hành vi trong lab và phạm vi phát hiện với các technique bên dưới | Đang thực hiện |

Phân tích endpoint tập trung vào [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) Event ID `1` (tạo tiến trình), `3` (kết nối mạng) và `11` (tạo file). Cần bật thu thập sự kiện mạng trong cấu hình. Đối chiếu tiến trình và kết nối theo `ProcessGuid`, máy và thời gian.

`.lnk` là file, không phải tiến trình. Phần điều tra sẽ dựng lại chuỗi cha/con thực tế từ thao tác mở shortcut, qua shell hoặc trình thực thi batch tới `powershell.exe`, đồng thời đối chiếu trình đọc PDF. Rule dự kiến xem xét `-enc`/`-EncodedCommand` và `-w hidden`/`-WindowStyle Hidden` kết hợp ngữ cảnh thực thi, kết nối tới Kali, thay vì dùng riêng tham số để kết luận hành vi độc hại.

Phân tích mạng sử dụng [Wireshark](https://www.wireshark.org/docs/wsug_html_chunked/ChapterWork.html), phân biệt traffic listener Empire trên cổng `80` với Roundcube trên `8080`. Nhịp request lặp lại sẽ được kiểm tra dấu hiệu beacon và đối chiếu với tiến trình endpoint, phiên agent.

### Ánh xạ MITRE ATT&CK

| Technique | Hành vi trong kịch bản |
|---|---|
| [T1566.001 — Spearphishing Attachment](https://attack.mitre.org/techniques/T1566/001/) | Email HR mang tệp ZIP đính kèm |
| [T1204.002 — User Execution: Malicious File](https://attack.mitre.org/techniques/T1204/002/) | Người nhận mở shortcut mang hình thức PDF sau khi giải nén |
| [T1059.001 — PowerShell](https://attack.mitre.org/techniques/T1059/001/) | Thực thi PowerShell và agent Empire trên CLIENT01 |
| [T1071 — Application Layer Protocol](https://attack.mitre.org/techniques/T1071/) / [T1071.001 — Web Protocols](https://attack.mitre.org/techniques/T1071/001/) | Liên lạc HTTP với listener Empire; T1071.001 là sub-technique cụ thể cho giao thức web |

## Kết quả

- **Gửi chiến dịch.** Gophish ghi nhận `Email Sent: 10` cho chiến dịch `SOC-ZIP-All-10`.
- **Thao tác người nhận.** Roundcube hiển thị email HR và ZIP trong hộp thư `labuser02@soclab.test`. Trình duyệt ghi nhận 3 lần tải cùng ZIP trên máy client thử nghiệm.
- **Kết nối agent.** Starkiller liệt kê 2 agent PowerShell vừa hoạt động, `5BDCSU6C` và `GALGX6B9`, trên CLIENT01 dưới tài khoản `CLIENT01\phananh2912`.
- **Tương tác từ xa.** Agent `GALGX6B9` hiển thị cây thư mục `C:\` của client. Thông báo thử nghiệm được hiển thị trên Windows trong phiên lab.
- **Theo dõi email.** Tại thời điểm chụp, Gophish ghi nhận 0 lượt mở được theo dõi và 0 lượt click liên kết. Template hiện tại tắt Add Tracking Image. Thao tác xem thư và tải attachment được ghi lại riêng qua Roundcube và trình duyệt.

## Bằng chứng

Xem [danh sách bằng chứng](evidence/README.md) để xem ảnh và mô tả.

## Kỹ năng thực hành

Quản trị Active Directory, triển khai dịch vụ mail lab, quản lý chiến dịch Gophish, thiết lập Empire và Starkiller, quan sát hành vi tệp đính kèm trên Windows, xác nhận phiên tương tác từ xa và viết tài liệu kỹ thuật.

## Phạm vi

Toàn bộ hoạt động sử dụng máy ảo và tài khoản thử nghiệm thuộc quyền kiểm soát của tôi.

## Tham khảo

- [Active Directory SOC Detection Lab](https://github.com/phananhnguyen2912/soc-active-directory-detection-lab)
- [Empire](https://github.com/BC-SECURITY/Empire) · [Starkiller](https://github.com/BC-SECURITY/Starkiller)
- [Gophish User Guide](https://docs.getgophish.com/user-guide/)
- [Tài liệu Microsoft Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [Wireshark User's Guide — Working With Captured Packets](https://www.wireshark.org/docs/wsug_html_chunked/ChapterWork.html)
- [Splunk — Thu thập Windows event log](https://help.splunk.com/en/splunk-enterprise/get-data-in/get-started-with-getting-data-in/9.4/get-windows-data/monitor-windows-event-log-data-with-splunk-enterprise)
- [Elastic — Windows integration](https://www.elastic.co/docs/reference/integrations/windows)
- Tài liệu MITRE ATT&CK được liên kết tại từng technique trong bảng ánh xạ bên trên.
