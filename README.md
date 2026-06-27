# Spring Boot 4.1 — Sweet & Sour

A technical presentation about upgrading Spring Boot with Application Advisor, Spring LTS timelines, Java EOL crunch, and live demos.

## Overview

This 50-minute talk is designed for technical Java/Spring developers and covers:

- Why upgrade timing matters (Java EOL collision in 2029-2032)
- Spring Boot 4.1 preview (June 8-12 release)
- Commercial support & LTS timelines
- VMware Tanzu Application Advisor for automated upgrades
- Live demos: Trivy CVE scanning + SBOM generation

## File structure

docs/
├── intro.md                    # Title slide, agenda, timing
├── java-eol-crunch.md          # Java EOL timeline (2029-2032)
├── spring-boot-41-preview.md   # Spring Boot 4.1 release notes
├── application-advisor.md      # VMware Tanzu Application Advisor deep dive
├── spring-lts-support.md       # Spring LTS support timelines
├── upgrade-demos.md            # Live demo scripts (Trivy + SBOM)
└── outro.md                    # Summary, takeaways, Q&A

## Running the presentation

jwebserver -d "$(pwd)/docs" -p 8000
# open http://localhost:8000 in presenter view (press S for speaker notes)

## References

- [May Train Shift](https://spring.io/blog/2026/05/11/may-train-shift)
- [Spring & Security in the Times of AI](https://spring.io/blog/2026/06/01/spring_and_security_in_the_times_of_ai)
- [Java EOL Crunch](https://www.infoworld.com/article/4180981/its-crunch-time-for-java-modernization.html)
- [Spring Boot Support Timelines](https://spring.io/projects/spring-boot#support)

## Live demos

- Trivy CVE scanning: ~/fun/dashaun-tanzu/saa-cves-2-6-trivy-demo
- SBOM + buildpacks live coding: ~/fun/dashaun/spring-boot-4-buildpacks-sbom

## Slide styles

Same Reveal.js markdown format as spring-boot-4-buildpacks-sbom and spring-boot-4-0-sbom

| Slide type | Background color |
|---|---|
| Title slide | #6db33f (green) |
| Deep dive / details | #191e1e (dark gray) |
| Summary / outro | #6db33f (green) |

## Timing breakdown

| Section | Time |
|---|---|
| Intro: Why upgrade? | 5 min |
| Java EOL crunch timeline | 7 min |
| Spring Boot 4.1 preview | 8 min |
| Commercial support & LTS | 6 min |
| Application Advisor deep dive | 12 min |
| Live demo with Trivy | 8 min |
| SBOM + live coding | 4 min |
| Q&A | open |

---

Presenter: DaShaun Carter | Spring Developer Advocate
