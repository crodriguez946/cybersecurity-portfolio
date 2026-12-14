# Incident Report: DNS Resolution Failure & Network Traffic Analysis
**Analyst:** Carina Esparza | **Target Domain:** `www.yummyrecipesforme.com` | **Status:** Recommended for escalation to Tier 2 / Security Engineering

> *Scenario-based report from the Google Cybersecurity Certificate (simulated incident).*

---

## 1. Executive Summary
External customers reported availability issues attempting to access `www.yummyrecipesforme.com`, receiving a `destination port unreachable` error. Traffic inspection using command-line packet analysis confirmed failures in resolving domain queries to authoritative DNS services on UDP port 53. Initial indicators suggest a potential misconfiguration, firewall block, or an active Denial of Service (DoS) condition impacting availability.

---

## 2. Technical Investigation & Packet Analysis
Network packet capture and inspection via `tcpdump` revealed the following critical indicators:

* **Error Code:** `ICMP Destination Unreachable (Port unreachable)`
* **Reporting Host:** `203.0.113.2`
* **Target Protocol & Port:** UDP Port 53 (Domain Name System)
* **Transaction Identification:** Query ID `35084+ A?`
  * *Context:* Unique identifier for the outbound recursive DNS query sent via UDP, used to trace request-response cycles across network logs.

### Analysis
The client system transmitted a standard recursive DNS query (`A` record lookup) via UDP to port 53. Instead of an authoritative response containing the resolving IP address, the network returned an ICMP type 3, code 3 (port unreachable) message from `203.0.113.2`, indicating the destination service was unavailable or actively rejecting datagrams on port 53.

---

## 3. Root Cause Hypotheses

| Hypothesis | Likelihood | Technical Indicator |
| :--- | :--- | :--- |
| **Service Outage / Daemon Crash** | Medium | DNS daemon (e.g., BIND/Named) not running or misconfigured on the target server. |
| **Firewall / ACL Blocking** | Medium | State or edge firewall dropping or rejecting inbound UDP/53 traffic. |
| **Denial of Service (DoS)** | Medium–High | Volumetric flood overwhelming the DNS server's resource queue, causing dropped requests. |

---

## 4. Recommended Containment & Escalation
1. **Escalation:** Brief the direct supervisor and escalate the telemetry to Security Engineering for upstream verification.
2. **Firewall Verification:** Request an immediate rule audit on upstream network firewalls for changes affecting UDP port 53.
3. **Telemetry Monitoring:** Continue capturing baseline inbound connection volumes to rule out volumetric DoS activity targeting DNS infrastructure.
