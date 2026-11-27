# Evidence Checklist

No screenshots have been supplied yet. The main report currently distinguishes author-reported work from independently supported outcomes. Proposed filenames below are placeholders for future uploads, not existing images.

## Core Screenshots

| ID | Proposed filename | Capture | What it supports |
|---|---|---|---|
| E01 | `01-ad-test-users.png` | Active Directory Users and Computers showing all ten lab users | Test-account creation |
| E02 | `02-gophish-recipients.png` | Gophish recipient group showing ten lab email addresses | Campaign target scope |
| E03 | `03-email-template.png` | The original Vietnamese HR template and attachment reference | Message used in the exercise |
| E04 | `04-campaign-results.png` | Campaign overview and event timeline; include timestamps and visible status labels | Gophish-reported delivery/tracking results |
| E05 | `05-received-email.png` | The received email and its ZIP attachment in the lab mailbox | Recipient-side message and attachment presence |
| E06 | `06-downloaded-archive.png` | Downloaded `TaiLieuLab.zip` on the recipient system | Archive present on the recipient system |
| E07 | `07-extracted-contents.png` | Extracted folder with file extensions visible | Archive contents and the identity of the file opened |

Static screenshots of the ZIP or extracted folder support file presence. They do not independently prove that a file was opened or that a payload executed.

## Additional Context and Execution Evidence

| ID | Proposed filename | Capture | What it supports |
|---|---|---|---|
| E08 | `08-lab-topology.png` | VM inventory or network diagram identifying AD, Kali, recipient system, mail service, and Splunk if used | Current topology and component roles |
| E09 | `09-endpoint-process-events.png` | Relevant endpoint process events with timestamps, process names, and parent/child relationships | Execution following the user action, if recorded |
| E10 | `10-empire-session.png` | Redacted session overview with time and the corresponding lab host | Callback/session outcome, if one occurred |
| E11 | `11-soc-investigation.png` | Relevant Splunk results or alert, including time range and data source | SOC visibility into this specific exercise, if available |

Do not assume these events or sessions exist. If they were not collected, retain the report's unverified status.

## Upload Notes

- Send the core images first; identify each by E01–E07 or a short description.
- Preserve timestamps, status labels, file extensions, and lab host identifiers where useful for correlation.
- Redact passwords, tokens, private keys, and real personal data before publication.
- Upload screenshots or sanitized logs, not the payload or the ZIP containing it.
- If available, provide the campaign date/time and timezone, the opened filename/extension, and whether any endpoint event or Empire callback was actually observed.
- Images will be added to this directory and embedded in both language versions with matching captions. No image links are inserted until the files exist.
