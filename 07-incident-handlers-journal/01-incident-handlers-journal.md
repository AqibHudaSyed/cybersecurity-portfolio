# Incident Handler's Journal

I kept this journal while working through security incident scenarios and hands-on tool labs. Each entry records what happened, which tool I used and what I learned. Two entries document incidents with the 5 Ws, and three entries cover the use of a security tool.

## Entries at a glance

| Entry | Date | Topic | Tool | NIST lifecycle phase |
|---|---|---|---|---|
| [1](#entry-1-ransomware-attack-on-a-health-care-clinic) | 5 Dec 2026 | Ransomware attack on a health care clinic | None | Detection and Analysis |
| [2](#entry-2-suspicious-file-hash-investigation) | 7 Dec 2026 | Suspicious file hash investigation | VirusTotal | Detection and Analysis |
| [3](#entry-3-capturing-network-traffic) | 6 Dec 2026 | Capturing network traffic | tcpdump | Detection and Analysis |
| [4](#entry-4-testing-an-ids-rule) | 7 Dec 2026 | Testing an IDS rule | Suricata | Detection and Analysis |

## Skills used

| Area | Used for |
|---|---|
| Incident documentation | Recording the 5 Ws: who, what, when, where, why |
| Threat intelligence | Checking a file hash and finding linked IoCs in VirusTotal |
| Packet capture | Capturing and saving traffic with tcpdump |
| Intrusion detection | Reading a Suricata rule and its alerts in fast.log and eve.json |
| NIST incident response lifecycle | Mapping each entry to a phase |

---

## Entry 1: Ransomware attack on a health care clinic

**Scenario (in short):** A small primary care clinic in the US was hit on a Tuesday morning. Staff could not open medical records, and a ransom note asked for money in return for a decryption key. The attackers got in through phishing emails with a malicious attachment.

| Field | Entry |
|---|---|
| Date | 5 Dec 2026 |
| Entry | #1 |
| Description | Documenting a cybersecurity incident. |
| Tool(s) used | None |

**The 5 Ws**

- **Who caused the incident?** An organized group of unethical hackers.
- **What happened?** A ransomware incident. The company's files were encrypted.
- **When did the incident occur?** Tuesday at 9:00 AM.
- **Where did the incident happen?** A small health care clinic in the US.
- **Why did the incident happen?** The attackers sent a phishing email to several of the company's employees with malicious attachments. Once it was downloaded, the malware gave the attackers access, and they deployed the ransomware that encrypted the critical data. Their motive appears to be financial, as they demanded a large sum of money.

**Additional notes**

The attackers were able to get access to the company's network via a phishing email. Since the company's operations stopped because the employees weren't able to access the patients' critical information, the company shouldn't pay the ransom and should try to restore from the backups. To prevent this type of attack, the employees need security training on a quarterly basis, and suspicious emails should be flagged before they reach the inbox.

---

## Entry 2: Suspicious file hash investigation

**Scenario (in short):** As a level one SOC analyst at a financial services company, I got an alert about a suspicious file on an employee's computer. The file came as a password-protected spreadsheet in an email, with the password written in the email. Opening it ran a malicious payload. I took the file's SHA256 hash and checked it in VirusTotal.

**Timeline**

| Time | Event |
|---|---|
| 1:11 p.m. | Employee receives the email with the attachment |
| 1:13 p.m. | Employee downloads and opens the file |
| 1:15 p.m. | Unauthorized executable files are created |
| 1:20 p.m. | IDS sends an alert to the SOC |

| Field | Entry |
|---|---|
| Date | 7 Dec 2026 |
| Entry | #2 |
| Description | Investigation of a suspicious file hash using VirusTotal. |
| Tool(s) used | VirusTotal. I used it to check the SHA256 hash of the suspicious file and find out if it was malicious. It also helped me find other IoCs linked to the file, like other hashes, IP addresses, domain names and the attacker's tactics. |

**The 5 Ws**

- **Who caused the incident?** An unknown malicious actor.
- **What happened?** An employee received a phishing email with a password-protected spreadsheet. When the employee opened the file, a malicious payload ran on the computer and created several unauthorized executable files. VirusTotal confirmed the file was a trojan (Flagpro family), flagged by 51 out of 68 security vendors.
- **When did the incident occur?** At 1:11 p.m. the email was received. At 1:13 p.m. the file was opened, at 1:15 p.m. the executable files were created, and at 1:20 p.m. the IDS sent an alert to the SOC.
- **Where did the incident happen?** On an employee's computer at a financial services company.
- **Why did the incident happen?** The attacker sent a phishing email with a malicious attachment and gave the password in the email. The password stopped security tools from scanning the file. The employee downloaded the file, entered the password and opened it, which ran the malware.

**Additional notes**

The file was password-protected, so email security could not scan it. The company should block or quarantine password-protected attachments from outside senders and train employees not to open unexpected attachments. The malware's C2 domain also pointed to many different IP addresses, so blocking the domain is more effective than blocking a single IP.

**IoCs I found, mapped to the Pyramid of Pain**

| Level | IoC |
|---|---|
| Hash value | MD5 `287d612e29b71c90aa54947313810a25` |
| IP address | `114.148.9.184` (contacted by the malware and resolved from the C2 domain) |
| Domain name | `org.misecure.com` |
| TTPs | Command and Control |

---

## Entry 3: Capturing network traffic

**Scenario (in short):** In a Linux lab, I captured HTTP traffic with tcpdump and saved it to a file for later analysis.

| Field | Entry |
|---|---|
| Date | 6 Dec 2026 |
| Entry | #3 |
| Description | I used tcpdump to capture network traffic on a Linux machine and save it to a file. Saving the packets let me review the traffic later instead of only watching it live. This falls under the Detection and Analysis phase because I collected traffic data for analysis. |
| Tool(s) used | tcpdump is a command-line tool used to capture and analyze network packets. I ran it in the background on the eth0 interface with a filter for port 80 and a limit of 9 packets, and saved the output to a file called capture.pcap. I then used curl to send an HTTP request so there was traffic to capture. tcpdump captured 9 packets with none dropped. The saved file can be opened later with tcpdump -r or Wireshark for deeper analysis. |

**Commands I used**

```
sudo tcpdump -i eth0 -nn -c9 port 80 -w capture.pcap &
ls -l capture.pcap
```

**Additional notes**

In a real network, there is always traffic, so I would use filters like host, port or protocol to capture only what I need. Using -c or rotating files with -G helps stop the capture file from getting too large.

---

## Entry 4: Testing an IDS rule

**Scenario (in short):** In a Linux lab, I examined a custom Suricata rule, ran it against a sample packet capture and read the alerts it created.

| Field | Entry |
|---|---|
| Date | 7 Dec 2026 |
| Entry | #4 |
| Description | I used Suricata to test a custom rule against sample network traffic and review the alerts it created. I learned how a rule is built and how Suricata records alerts in its logs. This falls under the Detection and Analysis phase because the rule helped detect specific traffic. |
| Tool(s) used | Suricata is an open-source intrusion detection and prevention system. I reviewed a custom rule and its three parts: the action, the header and the rule options. I ran the rule against a sample.pcap file and checked the fast.log file, which showed "GET on wire" alerts for HTTP traffic leaving the home network. I also used jq to read the eve.json file, which gave more detail such as the timestamp, flow ID, alert signature and destination IP. |

**The rule and commands**

```
alert http $HOME_NET any -> $EXTERNAL_NET any (msg:"GET on wire"; flow:established,to_server; content:"GET"; http_method; sid:12345; rev:3;)

sudo suricata -r sample.pcap -S custom.rules -k none
cat /var/log/suricata/fast.log
jq -c "[.timestamp,.flow_id,.alert.signature,.proto,.dest_ip]" /var/log/suricata/eve.json
```

**Additional notes**

The fast.log file is good for a quick check, but eve.json is better for an investigation because it has more detail and can be sent to a SIEM. Rule order matters in Suricata because pass, drop, reject and alert are processed in that order.

---

## What I learned

- Writing down the 5 Ws during an incident makes the final report and the review much easier.
- One IoC on its own is weak evidence. Linking a file hash to the domain and IPs it contacted gives a much clearer picture.
- Blocking a domain or a behavior hurts an attacker more than blocking a single IP.
- Saving traffic to a file and reading IDS logs in JSON make it possible to go back and check what really happened.
