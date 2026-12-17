# Kushal

CSE student at Sambhram Institute of Technology, Bengaluru (VTU, 2025 scheme). I'm aiming for VAPT work. I do CTFs, build security tools, and make IoT projects. I'm good at prompting and build with the help of AI agents, which is how I ship working projects fast.

## Security

**Responsible disclosure.** During web security testing I found a directory listing misconfiguration (CWE-548) on a public university web portal, exposing its directory structure and file listings. I reported it to CERT-In and got an acknowledgment. The path was fixed and now returns 403 Forbidden. I wrote about it on LinkedIn: Directory Indexing → Information Disclosure → Responsible Disclosure.

**CTFs**
- INIT CTF (Hackers In India, Nov 2026): 59th of 244 teams, 3,850 points, with team Sudo Society
- Red Team Academy CTF (Oct 2026): competed with my classmates

**TryHackMe:** active with hands-on labs and challenges. [Profile](https://tryhackme.com/p/kushal.txt)

**Skills:** Nmap, Burp Suite, Wireshark, Metasploit (basics), Kali Linux, web app security (XSS, input sanitization), Python, C, Git, prompt engineering, AI-assisted development with agents

## Writeups

CTF writeups: [kushal-txt/writeups](https://github.com/kushal-txt/writeups)

## Projects

**[Bio Tap](https://github.com/kushal-txt/biotap)** is an NFC emergency medical tag with a 3-tier data model: plaintext triage data on the tag, an encrypted break-glass tier for responders, and a zero-knowledge vault for full records. It's a Next.js PWA, presented as a hackathon pitch with a [live demo](https://biotap-ostw.onrender.com/). NTAG 424 DNA (SUN) authentication against cloning and replay is planned.

**[SHELLION](https://shellion.vercel.app)** is a Krillion-style daily game with a cybersecurity theme. It has 7 timed prompts a day, 25 seconds each, with KB-based scoring and rarity tiers (common, Honeypot, "One in a Shellion"). It's hosted on Vercel.

**ESP8266 Smart Room Automation (ZINNO ELEK-TRICK)** is an IoT system with current sensing (ACS712), PIR motion detection, temperature and humidity monitoring, and relay control, plus a real-time web dashboard. I fixed sensor calibration and schedule-persistence bugs and documented it as a formal project report.

**[ABTalks AI Interviewer](https://github.com/kushal-txt/ABTalks-AI-Cohort)** is a hackathon project, an AI agent that interviews you technically.

## Contact

kushal.xploit@gmail.com · [LinkedIn](https://www.linkedin.com/in/kushal_txt)
