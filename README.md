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
| Kali Linux VM | Lab environment used with Empire and Gophish | Reported in use; environment screenshot pending |
| Empire | Used to prepare a payload-containing file for the controlled exercise | Reported complete; execution outcome not yet verified |
| Gophish | Sent the simulated HR email campaign to ten lab email addresses | Dashboard shows Email Sent: 10 |
| Recipient system | Used to receive the email, download the ZIP, extract it, and open a file | Receipt and download supported for labuser02; extraction and file opening remain author-reported |

The earlier setup chat documents three VMs: Windows Server for AD, Kali for Postfix/Dovecot, Roundcube and Gophish, and a Windows client for mailbox interaction. Mailbox accounts were managed separately on Kali; this report does not claim AD-integrated mailbox authentication. The previous AD project's IP table should not be treated as the current email lab's address plan.

## Work Completed

### 1. Created Ten Active Directory Test Users

I created ten `labuser` accounts on Windows Server using Active Directory. These accounts represent employees in the simulated company. Ten corresponding employee email addresses were used as the campaign recipient group.

![Ten enabled Active Directory lab users](evidence/01-ad-test-users.png)

*E01 — PowerShell on Windows Server lists `labuser01` through `labuser10`, all enabled, and a count of 10. The `mail` column is blank at this setup stage; a UPN is not proof of a provisioned mailbox.*

### Mail Service Validation Before the Campaign

Before the campaign, I tested mail exchange in Roundcube. The screenshot shows a message from `labuser02` to `labuser01` on November 26, 2026. This is a prerequisite mail test, not a message from the later phishing campaign.

![Roundcube lab mailbox exchange](evidence/02-roundcube-mail-test.png)

*E02 — Recipient-side Roundcube view of the mailbox exchange. It supports working webmail for the tested pair, not delivery to all ten campaign recipients.*

### 2. Prepared the Lab Attachment

I used Empire as part of the lab workflow to prepare a file containing a payload. The file was made available on Kali for the email exercise. The initial description named the document package `TaiLieuLab.zip`; the actual received-email screenshot shows the attachment as `hopdong1.zip`. The filenames are recorded separately rather than assumed to identify an identical artifact.

The file type, archive contents, and preparation/transfer sequence still need confirmation. Opening the file is documented separately from successful payload execution. This repository records the exercise and its evidence; no executable payload or operational payload-generation instructions are included.

**Evidence requested:** the ZIP contents and extracted folder, showing filenames and extensions. A redacted Empire overview may be added for context if available.

### 3. Sent the Gophish Campaign

I used Gophish to send a simulated HR message to ten employee test email addresses. The supplied email template was written in Vietnamese and used `{{.FirstName}} {{.LastName}}` to personalize the greeting.

The message described an updated employment contract, asked recipients to review their personal details and salary, and requested a response within 48 hours. The supplied template referred to `TaiLieuLab.zip`; the received message instead refers to `Hopdong1.zip`, with an attachment displayed as `hopdong1.zip`. Both describe a package of simulated lab documents to download and extract. The signature was “Phòng Nhân sự / SOC Lab” (Human Resources / SOC Lab).

This description records the template used in the exercise. It is not a claim about delivery, inbox placement, or recipient behavior for every address.

![Gophish campaign dashboard](evidence/04-campaign-results.png)

*E04 — Campaign `SOC-ZIP-All-10` shows Email Sent: 10, Email Opened: 0, Clicked Link: 0, Submitted Data: 0, and Email Reported: 0 at capture time. Email Sent is a sending status, not proof of inbox placement for every recipient. The dashboard's displayed time differs from the Windows clock; timestamps have not been normalized.*

The saved template and complete ten-recipient group still need screenshots or a sanitized export.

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

This screenshot supports email receipt, viewing, and ZIP download on the Windows client. It does not show extraction or execution. A background tab titled `hopdong.pdf` does not prove that an Empire payload ran. Opening the extracted file remains author-reported and does not by itself prove that an Empire agent connected back.

**Evidence still requested:** extracted contents with file extensions visible, the actual opened filename, and any endpoint logs showing what happened after opening it.

## Results and Verification Status

| Item | Current record | Verification status |
|---|---|---|
| Active Directory test users | 10 enabled accounts listed | E01 supports account presence and enabled state |
| Campaign sending | Email Sent: 10 | E04 supports the dashboard sending total; recipient list/export still pending |
| Receipt and download | Observed for labuser02 | E05 supports the received message and ZIP download entries |
| Extraction and opening an extracted file | Reported for 1 test user | Author-reported; supporting evidence pending |
| Tracking totals at capture | 0 opens, 0 clicks, 0 submissions, 0 reports | E04; tracked opens differ from manually viewing the message in E05 |
| Actions of the other 9 recipients | Not yet supplied | No conclusion recorded |
| Payload execution | Not verified | Requires endpoint execution evidence |
| Empire agent callback | Not verified | Requires session evidence correlated with the recipient system |
| SOC detection of this exercise | Not verified | Requires relevant logs or alerts |

No human open rate, execution rate, or compromise rate is claimed. The zero tracked-open count does not contradict the recipient-side message view. An ordinary Roundcube attachment download does not itself create a Gophish tracked-link event.

## Evidence To Add

Four original screenshots have been recovered from the earlier setup chat and embedded above. See the [evidence index and remaining checklist](evidence/README.md) for provenance, limitations, and outstanding items. Prior AD password-spraying and lockout screenshots are not reused as phishing evidence.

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
