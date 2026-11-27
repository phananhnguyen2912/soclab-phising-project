# Evidence

Screenshots from the SOC Phishing Simulation Lab, organized by lab stage.

[English report](../README.md) · [Vietnamese report](../README.vi.md)

## Lab Stages

| Stage | Recorded activity | Status |
|---|---|---|
| 1 — Accounts and mail | 10 enabled AD accounts and Roundcube mail exchange | Completed |
| 2 — Empire environment | Starkiller and an HTTP listener on Kali | Completed |
| 3 — Gophish campaign | SMTP sending profile, SOC-Lab-10 recipient group, HR template, and 10 sent emails | Completed |
| 4 — Recipient and agent interaction | ZIP download, extracted shortcut, PowerShell sessions, directory browsing, and Windows test message | Completed |
| 5 — Analysis and detection (Blue Team) | Sysmon, Wireshark, SIEM correlation, detection rules, and ATT&CK mapping | In progress |

## Stage 1 — Accounts and Mail

### Active Directory Accounts

![10 enabled AD accounts](01-ad-test-users.png)

Windows Server lists 10 enabled accounts, from `labuser01` to `labuser10`, in the `soclab.test` domain.

### Roundcube Mail Exchange

![Roundcube mailbox exchange](02-roundcube-mail-test.png)

A message sent from `labuser02` to `labuser01` validates mail exchange through Roundcube before the campaign.

## Stage 2 — Empire Environment

![Empire HTTP listener in Starkiller](06-empire-starkiller-listener.png)

Starkiller on Kali displays the listener named `http`, using `http://192.168.56.10` on port `80`, with a green status indicator.

## Stage 3 — Gophish Campaign

Gophish ran on Kali at `https://127.0.0.1:3333`. The `SOC-Lab-Postfix` sending profile used local Postfix SMTP delivery; campaign `SOC-ZIP-All-10` sent template `SOC-Lab-ZIP` with `hopdong1.zip` to the `SOC-Lab-10` recipient group.

The images below record the Gophish template and sending results. The recipient-side Roundcube message and ZIP download are documented in Stage 4.

### HR Email Template

![HR-themed email template](03-email-template.png)

The `SOC-Lab-ZIP` template uses the subject `[SOC-LAB] Hop Dong lao dong` and an HR-themed message referring to `Hopdong1.zip`. Add Tracking Image is disabled at capture time.

### Campaign Sending

![Gophish campaign results](04-campaign-results.png)

The Gophish `SOC-ZIP-All-10` campaign records 10 sent emails. Tracked opens, link clicks, submissions, and reports are all 0 at capture time. Attachment downloads through Roundcube are recorded separately in the recipient browser.

## Stage 4 — Recipient and Agent Interaction

### Email Receipt and ZIP Download

![Received email and browser downloads](05-received-email-and-downloads.png)

Roundcube displays the HR email and `hopdong1.zip` in `labuser02@soclab.test`. The browser lists 3 downloads of the same attachment on the Windows client.

### Extracted Shortcut

![PDF-styled shortcut in the extracted folder](07-extracted-shortcut.png)

The `hopdong1` folder displays `Hop_Dong_Lao_Dong` with a PDF icon. Windows identifies the item as a Shortcut. In the lab scenario, the supporting batch file and real PDF were stored in a hidden folder.

### Empire Sessions

![PowerShell agents on CLIENT01](10-empire-sessions.png)

Starkiller lists 2 recently active PowerShell agents, `5BDCSU6C` and `GALGX6B9`, on `CLIENT01` under `CLIENT01\phananh2912`.

### Remote Directory Browsing

![Directory listing through the agent](12-empire-file-browser.png)

Agent `GALGX6B9` displays the Windows client's `C:\` directory tree through File Browser.

### Windows Test Message

![Test message on the Windows client](13-windows-test-dialog.png)

The Windows client displays a test message alongside the contract PDF and `stager`, identified as a Windows Batch File.

## Stage 5 — Analysis and Detection (Blue Team)

**Status: In progress.** The analysis covers Sysmon process and network events, Wireshark traffic between CLIENT01 and Kali, Splunk/ELK correlation, PowerShell detection rules, and MITRE ATT&CK mapping.

See the analysis sections in the [English report](../README.md) and [Vietnamese report](../README.vi.md) for the work items and references.
