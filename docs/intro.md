<!-- .slide: data-background-color="#6db33f" -->

# Spring Boot 4.1

### Sweet & Sour — why, when, and how to upgrade

DaShaun Carter | Spring Developer Advocate

Notes:
Pre-flight (run before going on stage)
- ./scripts/preflight.sh — verifies toolchain, ports
- cf10 target — confirm you're targeted at the right TAS org/space

Running this deck
- jwebserver -d "$(pwd)/docs" -p 8000 — JDK 18+ built-in static server
- Open http://localhost:8000 in presenter window (press S for speaker notes)

Reveal.js shortcuts
- S — speaker view (notes + next slide + timer)
- B — black out screen
- F — fullscreen
- Esc — slide overview

---

## Why "Sweet & Sour"?

Every upgrade is two things at once:

- 🍬 **Sweet** — new features, performance, security, longer support
- 🍋 **Sour** — risk, effort, testing, the migration grind

> The whole talk is about **maximizing the sweet and shrinking the sour**: upgrade now, upgrade safely, upgrade continuously, and let tools do the bitter parts.

---

## The two blogs you should've read

1. **May Train Shift** — Spring Boot 4.1 shipped the week of June 8, 2026
   - https://spring.io/blog/2026/05/11/may-train-shift
2. **Spring & Security in the Times of AI**
   - https://spring.io/blog/2026/06/01/spring_and_security_in_the_times_of_ai
   - 482 security reports in April (up from a ~6.5/month baseline)
   - Spring team recommends **upgrading to the latest patches as soon as possible**

> The AI-driven surge in security discoveries means **no more delay** on upgrades. Keep that 482 number in mind — it anchors the security story.
