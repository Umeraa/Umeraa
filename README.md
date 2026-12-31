[![Umera Shaikh · Threat hunting and digital forensics · Mumbai, India](./assets/fingerprint.svg)](https://portfolio.umeraintern.workers.dev/)

<p align="center">
  <strong><a href="https://portfolio.umeraintern.workers.dev/">Portfolio</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/umera-codes/">LinkedIn</a> &nbsp; · &nbsp; <a href="mailto:umeraintern@gmail.com">Email</a> &nbsp; · &nbsp; <a href="https://www.credly.com/users/umera_shaikh">Credly</a> &nbsp; · &nbsp; <a href="./certificates">Certificates</a></strong>
</p>

**Who actually clicked the link?** On [KC7 Cyber](https://kc7cyber.com/profile/Exception), I use KQL to match URLs in suspicious emails to proxy requests. Then I check sign-ins and browser activity to see who was behind each request.

I’m Umera, a final-year computer science student in Mumbai. I build Python security tools and compete in CTFs with [CodeBloodedSibs](https://ctftime.org/team/393834).

<p align="center">
  <a href="https://tryhackme.com/p/exception26"><img src="./assets/labs.svg" width="32%" alt="TryHackMe · Top 3% · 170+ labs"></a>
  <a href="https://kc7cyber.com/profile/Exception"><img src="./assets/cases.svg" width="32%" alt="KC7 Cyber · 30+ simulated SOC investigations"></a>
  <a href="https://ctftime.org/team/393834"><img src="./assets/ctfs.svg" width="32%" alt="CodeBloodedSibs · 30+ CTF competitions"></a>
</p>

## Tools I helped build

### [ChronoSync](https://portfolio.umeraintern.workers.dev/projects#chronosync) · Digital forensics

ChronoSync brings Windows events, packet captures and network logs onto one UTC timeline. Investigators can follow a process back to its parent and inspect the source records behind that link.

I worked on the **backend APIs, database and audit trail**, including Merkle checkpoints that help reveal changes to recorded evidence. We tested the prototype on a controlled LockBit 3.0 case.

### [Web Venom](https://github.com/PranavObliterates/WebVenom) · Application security

Web Venom combines source code analysis with limited tests on running Flask, Django and FastAPI apps. Developers can compare reports offline to see what changed after a fix.

I [added offline policy checks](https://github.com/PranavObliterates/WebVenom/commit/90f94494625b21cc24d4e68bea62da9b7697bbcd) across the **OWASP Top 10**. One check compares the records a user is allowed to see with the ones the app returned. If evidence is missing, the report flags the review as incomplete.

## The two-second gap

Imagine a phishing email arrives at `09:41:06`. At `09:41:08`, the proxy logs a request for the link in that email. **Would you report a confirmed click?**

<details>
<summary><strong>See how I’d investigate</strong></summary>

**I’d leave the click unconfirmed.** An email security scanner could have fetched that URL automatically.

I’d check the client address and user agent in the proxy log, then look for a matching browser event on the recipient’s device. If the same client fetched links from dozens of inboxes just after delivery, I’d check whether it belongs to the mail security service.

</details>

## Experience

**Cyber Secured India** · Cybersecurity Intern · Sep–Nov 2026  
I worked through digital forensics cases with a mentor. My training also covered open-source intelligence and web, cloud and mobile security.

**Hacktify Cyber Security** · Cyber Security & Penetration Testing Intern · 2025  
I tested web apps for issues including SQL injection and broken access controls. My reports included reproduction steps, severity ratings and suggested fixes.

<details>
<summary><strong>Tools I use</strong></summary>

- **Investigation** · KQL, Splunk, Microsoft Defender XDR, Wireshark, VirusTotal and OSINT
- **Detection and response** · SIEM log analysis, threat intelligence, indicator analysis, MITRE ATT&CK and Cyber Kill Chain
- **Application security** · Burp Suite, Nmap, Kali Linux and OWASP Top 10
- **Development** · Python, Bash, C, JavaScript, FastAPI, SQLite and Google Cloud

[Skills](https://portfolio.umeraintern.workers.dev/skills) · [HackerRank](https://hackerrank.com/umeraintern) · [TryHackMe](https://tryhackme.com/p/exception26)

</details>

<details>
<summary><strong>Education and campus leadership</strong></summary>

**B.E. in Computer Science Engineering (Data Science) · Honours in Cybersecurity**  
Vidyavardhini’s College of Engineering & Technology, University of Mumbai · Expected 2027

I help organise workshops and technical events for **200+ students** as PR Head at E-Cell, Joint Secretary at the Computer Society of India and Media Head at the Literati Club.

[Education and leadership](https://portfolio.umeraintern.workers.dev/education) · [Experience](https://portfolio.umeraintern.workers.dev/experience)

</details>

---

[Explore my projects](https://portfolio.umeraintern.workers.dev/projects) &nbsp; · &nbsp; [Get in touch](https://portfolio.umeraintern.workers.dev/contact)
