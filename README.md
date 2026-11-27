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
| Windows Server / Active Directory | Ten employee test accounts were created using Active Directory | Reported complete; screenshot pending |
| Ten lab mailboxes | Email recipients representing the ten test employees | Reported in use; mailbox provisioning and AD integration are not yet documented |
| Kali Linux VM | Lab environment used with Empire and Gophish | Reported in use; environment screenshot pending |
| Empire | Used to prepare a payload-containing file for the controlled exercise | Reported complete; execution outcome not yet verified |
| Gophish | Sent the simulated HR email campaign to ten lab email addresses | Reported complete; campaign evidence pending |
| Recipient system | Used to receive the email, download the ZIP, extract it, and open a file | One test user interaction reported; endpoint evidence pending |

The initial repository description mentions independent mailboxes and Roundcube webmail. Their configuration and the current VM topology still need supporting evidence, so this report does not assume that the mailboxes authenticate through Active Directory.

## Work Completed

### 1. Created Ten Active Directory Test Users

I created ten `labuser` accounts on Windows Server using Active Directory. These accounts represent employees in the simulated company. Ten corresponding employee email addresses were used as the campaign recipient group.

**Evidence requested:** Active Directory Users and Computers showing all ten accounts, and the recipient list showing ten lab email addresses.

### 2. Prepared the Lab Attachment

I used Empire as part of the lab workflow to prepare a file containing a payload. The file was made available on Kali for the email exercise and included in the simulated document package, `TaiLieuLab.zip`.

The file type, archive contents, and preparation/transfer sequence still need confirmation. Opening the file is documented separately from successful payload execution. This repository records the exercise and its evidence; no executable payload or operational payload-generation instructions are included.

**Evidence requested:** the ZIP contents and extracted folder, showing filenames and extensions. A redacted Empire overview may be added for context if available.

### 3. Sent the Gophish Campaign

I used Gophish to send a simulated HR message to ten employee test email addresses. The supplied email template was written in Vietnamese and used `{{.FirstName}} {{.LastName}}` to personalize the greeting.

The message described an updated employment contract, asked recipients to review their personal details and salary, and requested a response within 48 hours. It identified `TaiLieuLab.zip` as a package containing simulated lab documents and asked recipients to download and extract it. The signature was “Phòng Nhân sự / SOC Lab” (Human Resources / SOC Lab).

This description records the template used in the exercise. It is not a claim about delivery, inbox placement, or recipient behavior for every address.

**Evidence requested:** the email template, the ten-recipient group, and the Gophish campaign results.

### 4. Observed One Test User Open the Extracted File

During the exercise, one test employee performed the following sequence:

```text
Opened the email
    -> Downloaded TaiLieuLab.zip
    -> Extracted the archive
    -> Opened a file from the extracted contents
```

This sequence is based on my observation of the lab. Screenshots or logs have not yet been attached. Opening the extracted file does not by itself prove that a payload executed or an Empire agent connected back.

**Evidence requested:** the received email, downloaded archive, extracted folder, and any endpoint logs showing what happened after the file was opened.

## Results and Verification Status

| Item | Current record | Verification status |
|---|---|---|
| Active Directory test users | 10 created | Reported by the lab author; evidence pending |
| Campaign recipients | 10 lab email addresses targeted | Reported by the lab author; campaign export/screenshot pending |
| Complete download/extract/open sequence | Observed for 1 test user | Reported by the lab author; supporting evidence pending |
| Email delivery and tracking totals | Not yet supplied | Do not infer 10 delivered messages or exactly 1 tracked open |
| Actions of the other 9 recipients | Not yet supplied | No conclusion recorded |
| Payload execution | Not verified | Requires endpoint execution evidence |
| Empire agent callback | Not verified | Requires session evidence correlated with the recipient system |
| SOC detection of this exercise | Not verified | Requires relevant logs or alerts |

No campaign open rate, execution rate, or compromise rate is claimed at this stage. Gophish tracking events and observed endpoint actions will be documented separately when evidence is available.

## Evidence To Add

Screenshots are not yet included. See the [evidence checklist](evidence/README.md) for filenames, priorities, and the claim each image should support. Once supplied, images will be embedded beside the corresponding steps with captions.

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
