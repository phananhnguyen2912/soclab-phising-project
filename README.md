# SOC Phishing Simulation Lab

A personal SOC home lab for simulating an attachment-based phishing campaign against 10 employee test mailboxes. The exercise extends the [Active Directory SOC Detection Lab](https://github.com/phananhnguyen2912/soc-active-directory-detection-lab) with Gophish email delivery, Windows user interaction, and Empire agent activity.

[Vietnamese version](README.vi.md)

## Lab Environment

| System | Role |
|---|---|
| Windows Server | Active Directory and DNS for `soclab.test`; 10 accounts from `labuser01` to `labuser10` |
| Kali Linux | Empire server, Starkiller, Gophish, Postfix, Dovecot, and Roundcube |
| CLIENT01 | Windows 11 workstation used to receive email and perform the recipient interaction |

The 3 VMs run in Oracle VirtualBox with a shared host-only network and separate NAT adapters. Mailbox accounts are managed on Kali. Roundcube provides webmail at `http://192.168.56.10:8080/roundcube/`; Starkiller runs at `http://127.0.0.1:1337` and Gophish administration at `https://127.0.0.1:3333` on Kali.

## Lab Workflow

| Stage | Activity | Status | Evidence |
|---|---|---|---|
| 1 — Accounts and mail | 10 enabled AD accounts, independent mailboxes, and Roundcube mail exchange | Completed | [AD users](evidence/01-ad-test-users.png) · [Mail test](evidence/02-roundcube-mail-test.png) |
| 2 — Empire environment | Empire server, Starkiller, and HTTP listener | Completed | [Listener](evidence/06-empire-starkiller-listener.png) |
| 3 — Gophish campaign | Sending profile, recipient group, HR template, and `hopdong1.zip` delivery to 10 lab addresses | Completed | [Template](evidence/03-email-template.png) · [Campaign](evidence/04-campaign-results.png) |
| 4 — Recipient and agent interaction | ZIP download/extraction, shortcut execution, agent connectivity, directory browsing, and Windows test message | Completed | [Received email](evidence/05-received-email-and-downloads.png) · [Shortcut](evidence/07-extracted-shortcut.png) · [Agents](evidence/10-empire-sessions.png) · [File browser](evidence/12-empire-file-browser.png) · [Test message](evidence/13-windows-test-dialog.png) |
| 5 — Analysis and detection (Blue Team) | Sysmon telemetry, Wireshark capture, SIEM correlation, detection rules, and ATT&CK mapping | In progress | Analysis scope below |

### Empire and Attachment Setup

Empire was installed on Kali using the project's GitHub installation instructions. The server was started, then Starkiller was opened for graphical management. An HTTP listener named `http` used `http://192.168.56.10` on port `80`.

The lab used a Windows batch launcher named `stager.bat` and a real contract document named `hopdong.pdf`. The extracted package presented a PDF-styled shortcut named `Hop_Dong_Lao_Dong`. Its supporting folder, containing the batch file and real PDF, was hidden from the normal File Explorer view. The visible shortcut therefore resembled a document entry while the supporting files stayed out of the initial view.

During the controlled test, opening the lab shortcut displayed the real PDF while the batch launcher ran in the background and an Empire agent connected from CLIENT01. The package was delivered as `hopdong1.zip`.

### Gophish Setup and Campaign

Gophish ran on Kali and provided the campaign management interface at `https://127.0.0.1:3333`. It managed the sending profile, recipient group, email template, attachment, and campaign results. Postfix handled SMTP delivery, Dovecot provided mailbox access, and Roundcube provided the recipient webmail interface.

| Gophish component | Lab configuration |
|---|---|
| Sending profile | `SOC-Lab-Postfix`, using Postfix on the same Kali VM |
| SMTP endpoint | `127.0.0.1:25` |
| Sender | `SOC Lab <training@soclab.test>` |
| Recipient group | `SOC-Lab-10`, containing `labuser01@soclab.test` through `labuser10@soclab.test` |
| Email template | `SOC-Lab-ZIP` |
| Attachment | `hopdong1.zip` |
| Campaign | `SOC-ZIP-All-10` |

Mail service validation preceded the campaign: Roundcube successfully exchanged mail between `labuser02` and `labuser01`, and a Gophish test email was successfully sent to `labuser01`. The sending profile was then used for the 10-recipient campaign.

```text
Gophish campaign on Kali
    -> Postfix SMTP delivery
    -> Independent lab mailboxes
    -> Roundcube on the Windows client
    -> Recipient downloads hopdong1.zip
```

### Gophish Email Template and Results

The `SOC-Lab-ZIP` template used the subject `[SOC-LAB] Hop Dong lao dong` and a personalized greeting with `{{.FirstName}} {{.LastName}}`. The Vietnamese message presented an updated employment contract from Human Resources, requested a review of personal details and salary within 48 hours, and referred to the attached `hopdong1.zip`. It was signed “Phòng Nhân sự / SOC Lab.”

The campaign dashboard recorded `Email Sent: 10`. At capture time, tracked opens, link clicks, submissions, and reports were all 0. The current template had Add Tracking Image disabled. The ZIP was an email attachment downloaded through Roundcube; this action was recorded in the recipient browser rather than as a Gophish link click.

The [template screenshot](evidence/03-email-template.png), [campaign dashboard](evidence/04-campaign-results.png), and [recipient mailbox with downloads](evidence/05-received-email-and-downloads.png) document the template, sending results, and recipient interaction respectively.

### After the Recipient Opened the Attachment

1. **Download and extraction.** The test recipient opened the HR email in `labuser02@soclab.test`, downloaded `hopdong1.zip`, and extracted the package on CLIENT01. The extracted folder presented `Hop_Dong_Lao_Dong` with a PDF icon; Windows identified the item as a Shortcut.
2. **Opening the apparent PDF.** The recipient opened that shortcut as the contract document. The real `hopdong.pdf` appeared on screen while the supporting Windows batch launcher ran in the background. The batch file and PDF were stored in the package's hidden supporting folder.
3. **Agent connection.** A PowerShell agent connected from CLIENT01 to the Empire HTTP listener on Kali. Starkiller displayed the Windows hostname, execution account, and recent activity for the sessions.
4. **Remote interaction.** The connected agent was used to list the client's `C:\` directory tree and display a test message on Windows. The session operated under `CLIENT01\phananh2912`, while `labuser02@soclab.test` was the mailbox used for the recipient simulation.

The visible PDF opening and the background agent activity form the central behavior examined in the Blue Team phase.

## Stage 5 — Analysis and Detection (Blue Team)

**Status: In progress.** This phase covers endpoint telemetry, client-to-Kali traffic, SIEM correlation, and detection validation.

| Work item | Analysis scope | Status |
|---|---|---|
| Windows endpoint | Enable Sysmon on CLIENT01 and collect process, file creation, and network events | In progress |
| Network traffic | Capture client-to-Kali traffic with Wireshark and examine HTTP requests, timing, and possible C2 beaconing | In progress |
| SIEM ingestion | Forward client telemetry into Splunk/ELK and align event timestamps | In progress |
| Detection rules | Correlate shortcut-driven execution, suspicious PowerShell command lines, and outbound connections | In progress |
| ATT&CK mapping | Relate the scenario and detection coverage to the techniques below | In progress |

Endpoint analysis focuses on [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) Event ID `1` (process creation), `3` (network connection), and `11` (file creation). Network event collection must be enabled explicitly. Process and network events will be correlated using `ProcessGuid`, host, and time.

The `.lnk` is a file, not a process. Investigation will reconstruct the actual parent/child chain from shortcut activation through the shell or batch interpreter to `powershell.exe`, alongside the PDF viewer. Detection candidates include `-enc`/`-EncodedCommand` and `-w hidden`/`-WindowStyle Hidden`, correlated with execution context and connections to Kali rather than treated as standalone proof of malicious activity.

Network analysis will use [Wireshark](https://www.wireshark.org/docs/wsug_html_chunked/ChapterWork.html) to distinguish the Empire listener traffic on port `80` from Roundcube traffic on `8080`. Repeated request timing will be assessed for beacon-like behavior and correlated with endpoint activity and agent sessions.

### MITRE ATT&CK Mapping

| Technique | Scenario behavior |
|---|---|
| [T1566.001 — Spearphishing Attachment](https://attack.mitre.org/techniques/T1566/001/) | HR-themed email carrying the ZIP attachment |
| [T1204.002 — User Execution: Malicious File](https://attack.mitre.org/techniques/T1204/002/) | Recipient opens the PDF-styled shortcut after extraction |
| [T1059.001 — PowerShell](https://attack.mitre.org/techniques/T1059/001/) | PowerShell execution and the Empire agent on CLIENT01 |
| [T1071 — Application Layer Protocol](https://attack.mitre.org/techniques/T1071/) / [T1071.001 — Web Protocols](https://attack.mitre.org/techniques/T1071/001/) | HTTP communication with the Empire listener; T1071.001 is the specific web-protocol sub-technique |

## Findings

- **Campaign sending.** Gophish recorded `Email Sent: 10` for `SOC-ZIP-All-10`.
- **Recipient interaction.** Roundcube showed the HR email and ZIP attachment in `labuser02@soclab.test`. The browser recorded 3 downloads of the same ZIP on the test client.
- **Agent connectivity.** Starkiller listed 2 recently active PowerShell agents, `5BDCSU6C` and `GALGX6B9`, on CLIENT01 under `CLIENT01\phananh2912`.
- **Remote interaction.** Agent `GALGX6B9` displayed the client's `C:\` directory tree. A test message was displayed on Windows during the lab session.
- **Email tracking.** At capture time, Gophish showed 0 tracked opens and 0 link clicks. The current template had Add Tracking Image disabled. Recipient-side viewing and attachment downloads were recorded separately in Roundcube and the browser.

## Evidence

See the [evidence index](evidence/README.md) for screenshots and descriptions.

## Skills Practiced

Active Directory administration, lab mail service deployment, Gophish campaign management, Empire and Starkiller setup, Windows attachment behavior, remote session validation, and technical documentation.

## Scope

All lab activity uses virtual machines and test accounts under my control.

## References

- [Active Directory SOC Detection Lab](https://github.com/phananhnguyen2912/soc-active-directory-detection-lab)
- [Empire](https://github.com/BC-SECURITY/Empire) · [Starkiller](https://github.com/BC-SECURITY/Starkiller)
- [Gophish User Guide](https://docs.getgophish.com/user-guide/)
- [Microsoft Sysmon documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [Wireshark User's Guide — Working With Captured Packets](https://www.wireshark.org/docs/wsug_html_chunked/ChapterWork.html)
- [Splunk — Monitor Windows event log data](https://help.splunk.com/en/splunk-enterprise/get-data-in/get-started-with-getting-data-in/9.4/get-windows-data/monitor-windows-event-log-data-with-splunk-enterprise)
- [Elastic — Windows integration](https://www.elastic.co/docs/reference/integrations/windows)
- MITRE ATT&CK technique references are linked in the mapping table above.
