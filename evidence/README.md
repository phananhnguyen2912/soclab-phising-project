# Evidence Index and Remaining Checklist

Four original screenshots were recovered from user attachments in the earlier chat, “Thiết lập GoPhish cho lab.” They were visually reviewed and copied without modification. The English and Vietnamese reports embed these images with captions. Evidence supports only the visible state at capture time.

## Included Screenshots

| ID | Screenshot | What it supports | Limitation |
|---|---|---|---|
| E01 | [AD test users](01-ad-test-users.png) | Ten enabled AD accounts, labuser01 through labuser10 | The mail attribute is blank; account presence does not prove mailbox provisioning |
| E02 | [Roundcube mail test](02-roundcube-mail-test.png) | A message from labuser02 to labuser01, dated November 26, 2026 | Prerequisite test, not the phishing campaign |
| E04 | [Campaign dashboard](04-campaign-results.png) | SOC-ZIP-All-10: 10 sent; 0 tracked opens, clicks, submissions, or reports | Does not prove inbox placement for all ten recipients or absence of manual message viewing |
| E05 | [Received email and downloads](05-received-email-and-downloads.png) | labuser02 views the HR-themed email and has ZIP download entries | Does not prove extraction, execution, or callback |

### Source Attachment Mapping

| Repository file | Original attachment basename |
|---|---|
| `01-ad-test-users.png` | `codex-clipboard-a143bf85-c5b4-450b-babb-b0f885175f1a.png` |
| `02-roundcube-mail-test.png` | `codex-clipboard-daf3398e-fcc8-4dcc-aa6c-9a8974705bb0.png` |
| `04-campaign-results.png` | `codex-clipboard-54e3ea2b-0a6d-4d71-b3e5-6c8962eae714.png` |
| `05-received-email-and-downloads.png` | `codex-clipboard-b029c893-251d-4be3-acea-8a50f820c71e.png` |

The received attachment is displayed as `hopdong1.zip`, while the initial written description used `TaiLieuLab.zip`. Artifact identity and contents have not been verified. Three browser download entries are not three distinct recipients. Dashboard and Windows clock times differ, so timestamps are not treated as a normalized investigation timeline.

## Remaining Core Screenshots

| ID | Proposed filename | Capture | What it supports |
|---|---|---|---|
| R01 | `gophish-recipients.png` | Saved Gophish recipient group showing ten lab email addresses | Exact campaign target list |
| E03 | `03-email-template.png` | The original Vietnamese HR template and attachment reference | Message used in the exercise |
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

- Send the remaining core images first: recipient list, saved template, and extracted contents.
- Preserve timestamps, status labels, file extensions, and lab host identifiers where useful for correlation.
- Redact passwords, tokens, private keys, and real personal data before publication.
- Upload screenshots or sanitized logs, not the payload or the ZIP containing it.
- If available, provide the campaign date/time and timezone, the opened filename/extension, and whether any endpoint event or Empire callback was actually observed.
- Images will be added to this directory and embedded in both language versions with matching captions. No image links are inserted until the files exist.
