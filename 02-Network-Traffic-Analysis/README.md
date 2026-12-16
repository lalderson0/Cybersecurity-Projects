# Wireshark investigation | Employee data transferred over FTP

**Project 02 · Network traffic analysis · Training lab**

## Assessment

I found evidence that an FTP server accepted an anonymous login and reported a successful download of an employee CSV file. The saved data stream contained 1,000 rows with identity and payment fields readable in plaintext. In a business environment I would escalate this as a potential data exposure and verify whether the recipient was authorized.

## How I followed the evidence

| Question | Wireshark evidence | Interpretation |
| --- | --- | --- |
| Which hosts stood out? | Of 11 IPv4 endpoints, Host A appeared in 304 packets and Host B in 301. Each accounted for about 150 kB of traffic. | These were the busiest endpoints. The counts overlap because a packet can appear in both totals. |
| Who initiated contact? | Frame 5 shows a TCP SYN from A to B on port 21. A also sent initial SYNs to many other ports on B in rapid succession. | A initiated the observed attempts. The burst is consistent with scanning, but does not establish intent. |
| Did the server grant access? | The FTP control transcript records a successful anonymous login (reply 230). | The server accepted the session. That does not establish permission to download employee data. |
| Was a file transferred? | A file retrieval request was followed by replies 150 and 226. The saved data stream contains CSV records. | The server reported successful completion. The stream provides separate evidence of the content. |

## Checking the transfer

I distinguished the FTP control connection on TCP port 21 from the data connection. The active FTP negotiation immediately before the file request identified client data port 50082. The nearby directory listings used different ports. This distinction matters because the server also reported successful completion for those listings.

The two saved note formats describe the same event. I counted the 1,000 rows once. The fields included contact details, dates of birth, government identifiers and payment card information. No individual values are reproduced here.

## What I would do next

1. **Confirm authorization.** Check the client asset owner, approved activity and server transfer logs. Determine whether the recipient was authorized to receive this file.
2. **Limit further exposure.** Preserve the relevant logs, review anonymous permissions and restrict sensitive exports to approved accounts.
3. **Protect future transfers.** Move sensitive exchanges to an authenticated, encrypted service. Test that anonymous users cannot retrieve protected files and approved users can still complete their work.

## Evidence limits and lesson

I reviewed saved Wireshark endpoint and packet views alongside exported stream notes. I did not reassemble the original capture for this write-up. The evidence supports a download between lab hosts. It does not establish external transmission, malicious intent or whether the records represent real people.

The most useful distinction was between a successful login and a successful download. I tied the completion reply to the file request before drawing a conclusion.

*Host labels are anonymized. Raw captures, screenshots, login details and record contents are excluded.*
