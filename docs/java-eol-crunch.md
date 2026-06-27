<!-- .slide: data-background-color="#191e1e" -->

# Java EOL Crunch Time

### 🍋 The sourest part: all LTS versions end in the same window

Notes:
**~7 min** — set the urgency. This isn't theoretical—it's calendar math.

---

## The timeline collision

| Version | Release | EOL | Years from now |
|---|---|---|---|
| Java 17 (LTS) | Sep 2021 | Sep 2029 | ~3 years |
| Java 8 (Legacy LTS) | Mar 2014 | Dec 2030 | ~4 years |
| Java 21 (LTS) | Sep 2023 | Sep 2031 | ~5 years |
| Java 11 (LTS) | Sep 2018 | Sep 2032 | ~6 years |

All four LTS lines expire inside one **2029–2032** window. The "spread" is an illusion: every app jumps at once, not one-at-a-time at a controlled pace.

> You don't get *time*—you get a deadline. The crunch is organizational, not technical, and each year of delay compounds the debt.

Source: [It's crunch time for Java modernization](https://www.infoworld.com/article/4180981/its-crunch-time-for-java-modernization.html) — Simon Ritter, InfoWorld

Notes:
The danger is the *illusion* of time. Traditional plan was sequential (8 → 11 → 17 → 21), one app at a time. Reality in 2029+: parallel modernization across the entire estate, window closing in years not decades. Every app carries unused libraries, obsolete dependencies, and accumulated tech debt—when 2029 arrives you face compression, not gradual change.
