# TryHackMe Challenges -- Writeups

A collection of writeups for TryHackMe challenges, organized by category. Each writeup documents the full attack chain with screenshots, commands, and analysis of the underlying vulnerabilities.

---

## About

These writeups are part of my hands-on security practice alongside my BSc in Cyber Security. The focus is on understanding *why* each vulnerability works, not just documenting the steps. Where a dead end was hit, that gets documented too

---

## Repository Structure

Challenges are grouped into subdirectories by category. A category can be a TryHackMe learning path, a challenge type, a topic area, or any other grouping that makes sense for the challenges inside it.

```
TryHackMe-Challenges-Writeups/
├── Jr-Penetration-Tester-Challenges/
│   └── Support-Challenge/
│       └── THM_Support_Writeup.pdf
└── ...other categories/
```

---

## Writeups

### Jr. Penetration Tester Path

| Challenge | Writeup | Vulnerability Chain | Key Techniques |
|---|---|---|---|
| [Support](<https://tryhackme.com/room/support>) | [Writeup](<./Jr-Penetration-Tester-Challenges/Support Challenge/THM_Support_Writeup.pdf>) | Hydra brute-force → MD5 cookie manipulation → LFI → RCE | gobuster, Hydra, Burp Suite, LFI, shell_exec abuse |

---

## Methodology

Each challenge is different, so the approach varies depending on what is being tested. Web challenges might involve enumeration, authentication bypass, and chained exploits. Network or forensics challenges follow their own flow entirely. Each writeup documents whatever methodology made sense for that specific challenge, including dead ends and wrong turns where they happened.

---