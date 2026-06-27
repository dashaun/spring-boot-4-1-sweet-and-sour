<!-- .slide: data-background-color="#6db33f" -->

# Spring Boot LTS & Commercial Support

### 🍬 The sweet part: you're not on a cliff edge

Notes:
6 min — explain LTS timelines, commercial vs OSS support, what day 0 patches mean.
Source for all dates: https://spring.io/projects/spring-boot#support (api.spring.io/projects/spring-boot/generations).

---

## Supported versions timeline

From [spring.io/projects/spring-boot#support](https://spring.io/projects/spring-boot#support) — note **OSS** and **commercial** end on different dates:

| Version | OSS support ends | Commercial support ends |
|---|---|---|
| 2.7.x (last 2.x) | Jun 2023 | **Jun 2029** |
| 3.4.x | Dec 2025 | Dec 2026 |
| 3.5.x (last 3.x) | Jun 2026 | **Jun 2032** |
| 4.0.x | Dec 2026 | Dec 2027 |
| 4.1.x (current) | Jul 2027 | Jul 2028 |

> The long runways (2.7.x → 2029, 3.5.x → 2032) are **commercial** support. Free OSS support is much shorter.

---

## OSS vs Commercial support

**Open Source (spring.io)**:
- Free to use
- Community support
- Public security disclosures (after CVE publication)

**Tanzu Spring (enterprise.spring.io)**:
- Paid subscription
- Day 0 access to patches *before* public announcement
- SLA-backed support
- Commercial binaries (signed, tested, verified)
- Professional services & training

> **The only vendor offering Day 0 patches**: VMware Tanzu.

---

## The CVE disclosure window

![CVE security advisory workflow](images/cve-disclosure-workflow.svg) <!-- .element: style="height:600px; border:none; box-shadow:none; background:none;" -->


Notes:
This is the security-advisory flow: (1) researcher reports privately to the Spring team, (2) the team publishes the patch, (3) only then is the CVE published. Attackers begin from the public CVE — so the gap between "patch available" and "CVE public" is exactly the head start a commercial Day 0 subscription buys you. Tie this back to the 482-reports-in-April number.
