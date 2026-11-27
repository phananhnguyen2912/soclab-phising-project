# SOC Lab: Controlled Phishing Simulation

I built this personal SOC lab to simulate an email phishing campaign against ten employee test mailboxes, extending my existing Active Directory environment. I document my setup, recipient interaction, and Empire session outcomes here; SOC analysis will follow in a later phase.

[Vietnamese version](docs/README.vi.md) · [Evidence checklist](evidence/README.md) · [Previous Active Directory lab](https://github.com/phananhnguyen2912/soc-active-directory-detection-lab)

## Project Goals

- Extend an existing Active Directory environment with a simulated employee email scenario.
- Send a controlled Gophish campaign to ten lab email addresses.
- Document the path from receiving an email to opening an extracted attachment.
- Establish an evidence baseline for later endpoint and SOC investigation.

## Foundation and Environment

The starting point is my [Active Directory SOC Detection Lab](https://github.com/phananhnguyen2912/soc-active-directory-detection-lab). That project documents the `soclab.test` domain, a Windows Server domain controller, a domain-joined Windows workstation, and Windows Security log forwarding to Splunk. Its completed investigations cover failed logons, password spraying, and account lockout and recovery.

This repository documents the subsequent email exercise. The earlier lab's authentication detections are background work; they do not establish that this phishing exercise was detected in Splunk.

| Component | Role in this exercise | Documentation status |
|---|---|---|
| Windows Server / Active Directory | Ten employee test accounts were created using Active Directory | Screenshot confirms ten enabled accounts |
| Ten lab mailboxes | Email recipients representing the ten test employees | I configured independent mailboxes and tested Roundcube mail exchange |
| Kali Linux VM | Runs Empire/Starkiller and the email campaign services | E06 shows Starkiller on Kali; E04 shows Gophish |
| Empire | Adversary emulation and lab agent management | Listener, agent sessions, and remote directory browsing shown in E06, E10, E12 |
| Gophish | Sent the simulated HR email campaign to ten lab email addresses | Dashboard shows Email Sent: 10 |
| Recipient system | Used to receive the email, download the ZIP, and interact with extracted contents | I performed the recipient interaction on Windows; E05, E07, and E13 document the client-side artifacts |

The lab uses three VMs: Windows Server for AD, Kali for Postfix/Dovecot, Roundcube and Gophish, and a Windows client for mailbox interaction. Mailbox accounts were managed separately on Kali.

## Work Completed

### 1. Created Ten Active Directory Test Users

I created ten `labuser` accounts on Windows Server using Active Directory. These accounts represent employees in the simulated company. Ten corresponding employee email addresses were used as the campaign recipient group.

![Ten enabled Active Directory lab users](evidence/01-ad-test-users.png)

*E01 — PowerShell on Windows Server lists `labuser01` through `labuser10`, all enabled, and a count of 10. The `mail` column is blank at this setup stage; a UPN is not proof of a provisioned mailbox.*

### Mail Service Validation Before the Campaign

Before the campaign, I tested mail exchange in Roundcube. The screenshot shows a message from `labuser02` to `labuser01` on November 26, 2026. This is a prerequisite mail test, not a message from the later phishing campaign.

![Roundcube lab mailbox exchange](evidence/02-roundcube-mail-test.png)

*E02 — Recipient-side Roundcube view of the mailbox exchange. It supports working webmail for the tested pair, not delivery to all ten campaign recipients.*

### 2. Set Up Empire and Prepared the Lab Exercise

I installed Empire on Kali following its GitHub installation instructions, started the Empire server, and opened Starkiller to manage the lab through a graphical interface. Empire provides the backend for the emulation environment, while Starkiller provides the browser-based management interface. See the [official Empire project](https://github.com/BC-SECURITY/Empire) and [Starkiller project](https://github.com/BC-SECURITY/Starkiller) for component descriptions.

After signing in to Starkiller at `http://127.0.0.1:1337`, I created a listener named `http` using the HTTP template, with host `http://192.168.56.10` and port `80`. I checked its green status indicator in the Listeners page. I used Starkiller to administer Empire and the separate listener endpoint for the lab's agent communication.

I prepared a Windows batch launcher named `stager.bat` for the controlled exercise. I transferred the lab files to the Windows client and used a real PDF document named `hopdong.pdf` in the scenario. I packaged the lab attachment as `hopdong1.zip` and sent it through Gophish.

I simulated a PDF-themed attachment: opening the lab item displayed the real contract PDF while the batch launcher ran in the background and an Empire agent connected from the Windows client. The visible item was named `Hop_Dong_Lao_Dong`; Windows identified it as a Shortcut, while `stager.bat` was the separate Windows batch file. I documented both because they are different artifacts in my lab.

I then used the connected agent to browse the client's directories and display a test message on Windows. The following sections document those results. This report describes the behavior and outcomes; it omits the commands used to construct the disguised launcher and trigger background payload execution.

![Empire HTTP listener in Starkiller on Kali](evidence/06-empire-starkiller-listener.png)

*E06 — Starkiller's Listeners page on Kali shows the `http` listener and its green status indicator. This validates the displayed listener setup; agent connectivity is documented in E10.*

### 3. Sent the Gophish Campaign

I used Gophish to send a simulated HR message to ten employee test email addresses. I wrote the email template in Vietnamese and used `{{.FirstName}} {{.LastName}}` to personalize the greeting.

The message described an updated employment contract, asked recipients to review their personal details and salary, and requested a response within 48 hours. The attachment was named `hopdong1.zip` throughout the exercise. The received message describes it as a package of simulated lab documents to download and extract. The signature was “Phòng Nhân sự / SOC Lab” (Human Resources / SOC Lab).

This description records the template used in the exercise. It is not a claim about delivery, inbox placement, or recipient behavior for every address.

![Current HR email template in Gophish](evidence/03-email-template.png)

*E03 — The current `SOC-Lab-ZIP` template has the subject `[SOC-LAB] Hop Dong lao dong` and the HR message referring to `Hopdong1.zip`. Add Tracking Image is unchecked at capture time. The attachment list is outside the visible area; E05 shows the attachment in the received email. The earlier draft screenshot is excluded.*

![Gophish campaign dashboard](evidence/04-campaign-results.png)

*E04 — Campaign `SOC-ZIP-All-10` shows Email Sent: 10, Email Opened: 0, Clicked Link: 0, Submitted Data: 0, and Email Reported: 0 at capture time. Email Sent is a sending status, not proof of inbox placement for every recipient. The dashboard's displayed time differs from the Windows clock; timestamps have not been normalized.*

The complete ten-recipient group still needs a screenshot or sanitized export. E03 documents the current template, but does not establish whether tracking was configured identically when the campaign was launched.

### 4. Observed One Test User Open the Extracted File

I used the test mailbox `labuser02` on the Windows client to simulate the recipient. I opened the email, downloaded `hopdong1.zip`, extracted it, and opened the lab item:

```text
Opened the email
    -> Downloaded hopdong1.zip (name visible in the screenshot)
    -> Extracted the archive
    -> Opened a file from the extracted contents
```

![Received HR message and ZIP downloads in Roundcube](evidence/05-received-email-and-downloads.png)

*E05 — Roundcube is signed in as `labuser02@soclab.test` and displays the HR-themed message with `hopdong1.zip` attached. The browser Downloads panel lists `hopdong1.zip`, `hopdong1 (1).zip`, and `hopdong1 (2).zip`. These are download entries in one browser, not evidence of three different recipients.*

This screenshot supports email receipt, viewing, and ZIP download on the Windows client. It does not show extraction or execution. The subsequent session evidence is assessed separately below.

![PDF-themed shortcut in the extracted Windows folder](evidence/07-extracted-shortcut.png)

*E07 — The `hopdong1` folder contains `Hop_Dong_Lao_Dong`, displayed with a PDF icon but identified by Windows as a Shortcut. This illustrates the file's presentation to the lab user; it does not expose the shortcut target or prove a particular launch sequence.*

### 5. Verified My Empire Session Results

After the Windows interaction, I checked the Agents page in Starkiller and saw two recently active PowerShell sessions on my client, `CLIENT01`. Both ran under the local account `CLIENT01\phananh2912`. I recorded two sessions on the same machine; I did not count them as two separate recipients.

![PowerShell agents connected from CLIENT01](evidence/10-empire-sessions.png)

*E10 — Starkiller lists agents `5BDCSU6C` and `GALGX6B9`, both on CLIENT01 with recent Last Seen values. The internal address reported by the agents is `10.0.2.15`.*

I selected agent `GALGX6B9` and used its File Browser to list directories on `C:\`. I also used the lab session to display a test message dialog on Windows. I captured the directory listing in E12 and the client-side dialog beside the PDF and batch file in E13.

![Directory listing through the Empire agent](evidence/12-empire-file-browser.png)

*E12 — Agent `GALGX6B9` displays the C:\ directory tree, including standard Windows folders. This supports remote directory browsing, not proof that every listed file was read or downloaded.*

![Test message displayed on the Windows lab client](evidence/13-windows-test-dialog.png)

*E13 — The Windows client displays a test message dialog beside a PDF document and `stager`, whose Type is Windows Batch File. The visible file types support artifact identification; the corresponding Empire task and a process tree are not shown.*

I used `labuser02@soclab.test` to receive the email, while the agent ran under the Windows account `CLIENT01\phananh2912`. My evidence demonstrates agent connectivity and directory browsing. I have not documented elevated privileges or collected the endpoint process events and task history needed for a complete email-to-execution investigation; I will address that in the SOC analysis phase.

## Results and Verification Status

| Item | Current record | Verification status |
|---|---|---|
| Active Directory test users | 10 enabled accounts listed | E01 supports account presence and enabled state |
| Campaign sending | Email Sent: 10 | E04 supports the dashboard sending total; recipient list/export still pending |
| Receipt and download | Observed for labuser02 | E05 supports the received message and ZIP download entries |
| Extracted content | I opened the lab item after extracting the ZIP | E07 and E13 show the shortcut, PDF, and batch file |
| Tracking totals at capture | 0 opens, 0 clicks, 0 submissions, 0 reports | E04; tracked opens differ from manually viewing the message in E05 |
| Actions of the other 9 recipients | I have not documented their interaction | No conclusion recorded |
| Empire sessions | Two recently seen PowerShell agents on CLIENT01 | E10 shows the sessions |
| Remote directory browsing | C:\ directory listing visible through an agent | E12 supports directory enumeration |
| Windows test dialog | I displayed a test message through the lab session | E13 captures the client-side result; task history is not included |
| Email-to-process correlation | Not yet established by telemetry | Requires endpoint events and correlated session/task timestamps |
| SOC detection of this exercise | Not verified | Requires relevant logs or alerts |

No human open rate, execution rate, or compromise rate is claimed. The zero tracked-open count does not contradict the recipient-side message view. An ordinary Roundcube attachment download does not itself create a Gophish tracked-link event.

## Evidence To Add

Ten original screenshots are embedded above, covering AD accounts, mail validation, the current template, campaign sending, attachment download, the listener, extracted items, and session outcomes. See the [evidence index and remaining checklist](evidence/README.md) for provenance, limitations, and outstanding items. Prior AD password-spraying and lockout screenshots are not reused as phishing evidence.

Useful follow-up evidence includes the actual opened file's extension, a timestamped process tree, relevant endpoint events, and any correlated Empire session or Splunk result. The earlier lab collected DC01 Security logs; that collection alone does not establish visibility into file execution on a recipient workstation.

## Skills Practiced

- Active Directory test-user administration.
- Lab email and campaign management with Gophish.
- Controlled adversary emulation using Empire.
- Documentation of attachment handling and user interaction.
- Evidence collection and separation of observed behavior from unverified execution outcomes.

## Scope

This project describes a controlled SOC lab using test accounts and lab systems. Published artifacts are limited to documentation and redacted evidence. Real credentials, private keys, executable payloads, and sensitive user data should not be committed.

## References

- [Active Directory SOC Detection Lab — prerequisite project](https://github.com/phananhnguyen2912/soc-active-directory-detection-lab)
- [Empire — official project](https://github.com/BC-SECURITY/Empire)
- [Gophish — official project](https://github.com/gophish/gophish)
