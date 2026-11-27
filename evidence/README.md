# Evidence Index and Remaining Checklist

Ten original screenshots are included: four recovered from the earlier chat, “Thiết lập GoPhish cho lab,” and six subsequently selected with the author's approval. They were visually reviewed and copied without modification. The English and Vietnamese reports embed these images with captions. Evidence supports only the visible state at capture time. The obsolete template and redundant later Gophish dashboard are excluded.

## Included Screenshots

| ID | Screenshot | What it supports | Limitation |
|---|---|---|---|
| E01 | [AD test users](01-ad-test-users.png) | Ten enabled AD accounts, labuser01 through labuser10 | The mail attribute is blank; account presence does not prove mailbox provisioning |
| E02 | [Roundcube mail test](02-roundcube-mail-test.png) | A message from labuser02 to labuser01, dated November 26, 2026 | Prerequisite test, not the phishing campaign |
| E03 | [Current email template](03-email-template.png) | HR-themed SOC-Lab-ZIP template referencing Hopdong1.zip; tracking image unchecked | Attachment list is not visible; current state does not prove launch-time settings |
| E04 | [Campaign dashboard](04-campaign-results.png) | SOC-ZIP-All-10: 10 sent; 0 tracked opens, clicks, submissions, or reports | Does not prove inbox placement for all ten recipients or absence of manual message viewing |
| E05 | [Received email and downloads](05-received-email-and-downloads.png) | labuser02 views the HR-themed email and has ZIP download entries | Does not prove extraction, execution, or callback |
| E06 | [Empire listener](06-empire-starkiller-listener.png) | Starkiller on Kali and a green HTTP listener entry | Listener state does not by itself prove an agent connection |
| E07 | [Extracted shortcut](07-extracted-shortcut.png) | Hop_Dong_Lao_Dong has a PDF icon and Windows Type Shortcut | Shortcut target and launch history are not shown |
| E10 | [Empire sessions](10-empire-sessions.png) | Two recently seen PowerShell sessions on CLIENT01 under the same local account | Two sessions are not two recipients or proof of elevated privileges |
| E12 | [Remote file browser](12-empire-file-browser.png) | C:\ directory listing through agent GALGX6B9 | Does not prove reading or downloading every listed file |
| E13 | [Windows test dialog](13-windows-test-dialog.png) | Test dialog alongside a PDF and Windows batch file | Attribution to an Empire task is author-reported; task history is not shown |

### Source Attachment Mapping

| Repository file | Original attachment basename |
|---|---|
| `01-ad-test-users.png` | `codex-clipboard-a143bf85-c5b4-450b-babb-b0f885175f1a.png` |
| `02-roundcube-mail-test.png` | `codex-clipboard-daf3398e-fcc8-4dcc-aa6c-9a8974705bb0.png` |
| `04-campaign-results.png` | `codex-clipboard-54e3ea2b-0a6d-4d71-b3e5-6c8962eae714.png` |
| `05-received-email-and-downloads.png` | `codex-clipboard-b029c893-251d-4be3-acea-8a50f820c71e.png` |
| `03-email-template.png` | `codex-clipboard-c7ae4100-e2e2-4221-9694-ed29d01ad01c.png` |
| `06-empire-starkiller-listener.png` | `Screenshot 2026-11-27 160918.png` |
| `07-extracted-shortcut.png` | `Screenshot 2026-11-27 162049.png` |
| `10-empire-sessions.png` | `Screenshot 2026-11-27 162247.png` |
| `12-empire-file-browser.png` | `Screenshot 2026-11-27 162343.png` |
| `13-windows-test-dialog.png` | `Screenshot 2026-11-27 162448.png` |

The attachment is named `hopdong1.zip`, as confirmed by the lab author and the received-email screenshot. Three browser download entries are not three distinct recipients. Dashboard and Windows clock times differ, so timestamps are not treated as a normalized investigation timeline.

## Remaining Core Screenshots

| ID | Proposed filename | Capture | What it supports |
|---|---|---|---|
| R01 | `gophish-recipients.png` | Saved Gophish recipient group showing ten lab email addresses | Exact campaign target list |
| R02 | `extracted-extensions.png` | Extracted contents with full file extensions visible | Explicit file extensions, supplementing E07 and E13 |

Static screenshots of the ZIP or extracted folder support file presence. They do not independently prove that a file was opened or that a payload executed.

## Additional Context and Execution Evidence

| ID | Proposed filename | Capture | What it supports |
|---|---|---|---|
| E08 | `08-lab-topology.png` | VM inventory or network diagram identifying AD, Kali, recipient system, mail service, and Splunk if used | Current topology and component roles |
| E09 | `09-endpoint-process-events.png` | Relevant endpoint process events with timestamps, process names, and parent/child relationships | Execution following the user action, if recorded |
| R03 | `empire-task-history.png` | Task history with timestamps and the corresponding lab agent | Correlating a specific remote interaction with the Windows observation |
| E11 | `11-soc-investigation.png` | Relevant Splunk results or alert, including time range and data source | SOC visibility into this specific exercise, if available |

Do not assume these events or sessions exist. If they were not collected, retain the report's unverified status.

## Upload Notes

- Remaining core evidence: the complete recipient list and extracted contents with full extensions visible.
- Preserve timestamps, status labels, file extensions, and lab host identifiers where useful for correlation.
- Redact passwords, tokens, private keys, and real personal data before publication.
- Upload screenshots or sanitized logs, not the payload or the ZIP containing it.
- If available, provide the campaign date/time and timezone, the opened filename/extension, and whether any endpoint event or Empire callback was actually observed.
- Images will be added to this directory and embedded in both language versions with matching captions. No image links are inserted until the files exist.
