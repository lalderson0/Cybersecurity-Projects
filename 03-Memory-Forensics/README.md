# Windows memory forensics | Investigating a possible data disclosure

**Project 03 · Windows 7 training lab · Volatility 3 and SQLite**

## Decision

I would escalate this case for a focused review of file access and outbound transfers. Chrome history included searches about selling confidential data. The records raise a question about intent, but they do not identify who performed the searches or establish that any data left the system.

## What I examined

I compared the process list and network records from a Windows memory image with Chrome history query results and my lab notes. The notes date the capture to 26 September 2022. This write-up uses saved output and screenshots. I did not reprocess the raw image or independently verify the recovered executable.

| Evidence | Observation | What it supports |
| --- | --- | --- |
| Volatility 3 · windows.pslist | 61 process entries, including eight Chrome entries. Some rows contain exit times. | Chrome appears in memory. The row count includes processes that had already exited. |
| Volatility 3 · windows.netscan | Ten TCP entries were marked ESTABLISHED. Seven showed remote port 443 across six IPv4 addresses. All ten lacked an owner and process ID. | The records show connections. They cannot tie a particular website, application or file transfer to those connections. |
| Chrome history · SQLite | Four search-result entries concerned dark web browsing or selling data. Other entries concerned security tools, file transfer software and mock data. | The search topics warrant review. The query returned URLs, titles and visit counts without visit timestamps. |
| File recovery notes | The notes describe a recovered executable named hashcat.exe. The process list has no matching name. | File presence alone cannot establish execution. A single snapshot might miss earlier activity. |

## How I checked process ownership

I matched process ID 556 in the process list to a TCP port 22 listener in the network output. Both records named the SSH service, sshd.exe. A listener can accept connection requests. It does not show that anyone logged in.

I then tried the same comparison for the seven connections to remote port 443. Their process IDs were missing. Although Chrome appeared in the process list, I could not attribute those connections to Chrome or link them to the browser searches.

## What would change my assessment?

An authorized training exercise could explain the security research. To assess whether a disclosure occurred, I would prioritize three checks.

1. **Establish timing.** Compare individual browser visit timestamps with Windows sign-in records after aligning time zones. This would narrow the relevant session.
2. **Check file activity.** Review available file-access and endpoint logs for sensitive files opened, copied or archived during that session.
3. **Verify a transfer.** Compare file activity with proxy, firewall and data loss prevention records. Look for a matching destination, time and transfer volume, then verify whether the recipient was authorized.

## Lesson learned

A shared process ID let me connect one service to a listener. Where that identifier was missing, I left ownership unresolved. That distinction kept a plausible explanation from becoming an unsupported finding.

*This training summary excludes raw memory, executable files, account names, network addresses, browser URLs and private paths.*
