# Traffic Analysis

**Internship:** Oasis Infobyte - OIBSIP
**Track:** Security Analyst / Cyber Security
**Assignment:** Task 8
**Level:** Intermediate

## Objective & description

Capture and analyse live network traffic using Wireshark, apply display filters to isolate HTTP, DNS, and TCP traffic, inspect a complete TCP 3-way handshake, identify unencrypted data, and document findings.

## Tech stack / tools

- Wireshark
- Local network interface on an owned/authorized test network or VM

## Deliverables

- [`capture_notes.txt`](./capture_notes.txt) — capture plan, filter observations, and findings template
- `wireshark_capture.pcap` — live packet capture (produced manually; see Manual steps below)

## How to run / setup

1. Install Wireshark (note the administrator/root permissions required for live capture).
2. Capture at least 2 minutes of live traffic on your own authorized local interface.
3. Apply and screenshot: `http`, `dns`, and `tcp` filters.
4. Analyse a complete TCP 3-way handshake (SYN, SYN-ACK, ACK) and annotate the frame numbers.
5. Export the capture as `wireshark_capture.pcap` and place it in this folder.
6. Identify at least one packet carrying unencrypted data (e.g., an HTTP GET request) and document what is visible.

## Manual steps (you must perform in your own authorized lab)

No packet capture or third-party traffic is included in this repository. You must perform the live Wireshark capture yourself on a network you own or administer, then add `wireshark_capture.pcap` and your screenshots here. Do not capture traffic on public Wi-Fi, university networks, or any network without explicit authorization.

## Glossary

- **Packet:** A formatted unit of data carried across a network; it contains a header (control information) and a payload (the actual data).
- **Protocol:** An agreed set of rules that two devices use to communicate (e.g., HTTP, DNS, TCP, ARP).
- **Port:** A 16-bit number that identifies a specific process or service on a host (e.g., HTTP usually uses port 80, DNS port 53).
- **Payload:** The actual data carried inside a packet, after the headers (e.g., the body of an HTTP request).
- **Handshake:** An initial exchange between two hosts to establish a connection; in TCP it is the three-way SYN → SYN-ACK → ACK sequence.

## Why unencrypted HTTP is dangerous

Unencrypted HTTP traffic is readable by anyone on the network path (e.g., via Wireshark). Cookies, credentials, form data, and page content are visible in plain text. HTTPS wraps HTTP in TLS, so the payload is encrypted and endpoints are authenticated, preventing this kind of eavesdropping and tampering.

## Ethics note

Only capture traffic on networks you own or administer. Do not capture traffic on public Wi-Fi, university networks, or any network without explicit authorization.
