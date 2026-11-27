# SOC Lab: Controlled Phishing Simulation

A personal SOC lab documenting a controlled email phishing simulation against ten employee test mailboxes. This project extends my Active Directory lab with an email scenario and records the user interaction observed during the exercise.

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
| Ten lab mailboxes | Email recipients representing the ten test employees | Independent mailboxes documented in the earlier setup chat; Roundcube mail exchange shown below |
| Kali Linux VM | Runs Empire/Starkiller and the email campaign services | E06 shows Starkiller on Kali; E04 shows Gophish |
| Empire | Adversary emulation and lab agent management | Listener, agent sessions, and remote directory browsing shown in E06, E10, E12 |
| Gophish | Sent the simulated HR email campaign to ten lab email addresses | Dashboard shows Email Sent: 10 |
| Recipient system | Used to receive the email, download the ZIP, and interact with extracted contents | E05 shows receipt/download; E07 and E13 show extracted items; launch sequence is author-reported |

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

After signing in to Starkiller, I created an HTTP listener for the lab. The reviewed environment screenshot shows the management page at `http://127.0.0.1:1337`, with a listener named `http`, template `http`, host `http://192.168.56.10`, and port `80`. Its status indicator is green at capture time. The management interface and the listener are separate endpoints: the former is used to administer Empire, while the latter is part of the emulation infrastructure.

The exercise used a Windows launcher and a PDF-themed shortcut packaged as `hopdong1.zip`. On the Windows client, the lab scenario presented a legitimate PDF while a separate background process established an Empire session. This describes the simulated behavior; the repository does not include payload code, launcher-generation commands, or instructions for constructing the deceptive shortcut.

The author reports preparing the launcher, transferring the lab files to Windows, and arranging for the real PDF to open during the test. Screenshots reviewed locally show a shortcut named `Hop_Dong_Lao_Dong`, a PDF document, a Windows batch file, and later Empire sessions. Exact installer commands, tool versions, and endpoint process telemetry have not been captured in the report.

![Empire HTTP listener in Starkiller on Kali](evidence/06-empire-starkiller-listener.png)

*E06 — Starkiller's Listeners page on Kali shows the `http` listener and its green status indicator. This validates the displayed listener setup; agent connectivity is documented in E10.*

### 3. Sent the Gophish Campaign

I used Gophish to send a simulated HR message to ten employee test email addresses. The supplied email template was written in Vietnamese and used `{{.FirstName}} {{.LastName}}` to personalize the greeting.

The message described an updated employment contract, asked recipients to review their personal details and salary, and requested a response within 48 hours. The attachment was named `hopdong1.zip` throughout the exercise. The received message describes it as a package of simulated lab documents to download and extract. The signature was “Phòng Nhân sự / SOC Lab” (Human Resources / SOC Lab).

This description records the template used in the exercise. It is not a claim about delivery, inbox placement, or recipient behavior for every address.

![Current HR email template in Gophish](evidence/03-email-template.png)

*E03 — The current `SOC-Lab-ZIP` template has the subject `[SOC-LAB] Hop Dong lao dong` and the HR message referring to `Hopdong1.zip`. Add Tracking Image is unchecked at capture time. The attachment list is outside the visible area; E05 shows the attachment in the received email. The earlier draft screenshot is excluded.*

![Gophish campaign dashboard](evidence/04-campaign-results.png)

*E04 — Campaign `SOC-ZIP-All-10` shows Email Sent: 10, Email Opened: 0, Clicked Link: 0, Submitted Data: 0, and Email Reported: 0 at capture time. Email Sent is a sending status, not proof of inbox placement for every recipient. The dashboard's displayed time differs from the Windows clock; timestamps have not been normalized.*

The complete ten-recipient group still needs a screenshot or sanitized export. E03 documents the current template, but does not establish whether tracking was configured identically when the campaign was launched.

### 4. Observed One Test User Open the Extracted File

During the exercise, the test user `labuser02` was observed receiving and downloading the attachment. I also reported the subsequent extraction and file-opening actions:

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

### 5. Reviewed the Lab's Empire Session Outcomes

Newly reviewed screenshots show two recently seen PowerShell agents on the same host, `CLIENT01`. Both are associated with the local account `CLIENT01\phananh2912`. They are two sessions on one Windows system, not evidence of two different affected recipients.

![PowerShell agents connected from CLIENT01](evidence/10-empire-sessions.png)

*E10 — Starkiller lists agents `5BDCSU6C` and `GALGX6B9`, both on CLIENT01 with recent Last Seen values. The internal address reported by the agents is `10.0.2.15`.*

The selected agent's File Browser shows a directory listing from `C:\`, supporting successful remote directory enumeration in the lab. Another Windows screenshot shows a test message dialog alongside the lab PDF and batch file. The author attributes that dialog to an interaction through Empire; the screenshot alone does not show the corresponding task or command history.

![Directory listing through the Empire agent](evidence/12-empire-file-browser.png)

*E12 — Agent `GALGX6B9` displays the C:\ directory tree, including standard Windows folders. This supports remote directory browsing, not proof that every listed file was read or downloaded.*

![Test message displayed on the Windows lab client](evidence/13-windows-test-dialog.png)

*E13 — The Windows client displays a test message dialog beside a PDF document and `stager`, whose Type is Windows Batch File. The visible file types support artifact identification; the corresponding Empire task and a process tree are not shown.*

The mailbox identity `labuser02@soclab.test` and the local Windows execution account are documented separately. These screenshots support lab agent connectivity and directory browsing, but do not establish administrator privileges, access to every file, or a process-level causal link from a particular campaign email. Endpoint logs and a timestamped task history would strengthen that correlation.

## Results and Verification Status

| Item | Current record | Verification status |
|---|---|---|
| Active Directory test users | 10 enabled accounts listed | E01 supports account presence and enabled state |
| Campaign sending | Email Sent: 10 | E04 supports the dashboard sending total; recipient list/export still pending |
| Receipt and download | Observed for labuser02 | E05 supports the received message and ZIP download entries |
| Extracted content | Shortcut, PDF, and batch file visible | E07 and E13; launch sequence remains author-reported |
| Tracking totals at capture | 0 opens, 0 clicks, 0 submissions, 0 reports | E04; tracked opens differ from manually viewing the message in E05 |
| Actions of the other 9 recipients | Not yet supplied | No conclusion recorded |
| Empire sessions | Two recently seen PowerShell agents on CLIENT01 | E10 shows the sessions |
| Remote directory browsing | C:\ directory listing visible through an agent | E12 supports directory enumeration |
| Windows test dialog | Dialog visible on the lab client | E13; its attribution to an Empire task is author-reported |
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
