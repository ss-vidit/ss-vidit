<div align="center">

# Vidit Singh Sisodia

**Full stack developer · B.Tech CSE, KIIT University · Bhubaneswar, India**

Seeking **software engineering internships for 2027**

[LinkedIn](https://www.linkedin.com/in/viditsinghsisodia/) &nbsp;·&nbsp; [GitHub](https://github.com/ss-vidit) &nbsp;·&nbsp; [LeetCode](https://leetcode.com/u/ss_prateek/) &nbsp;·&nbsp; [Email](mailto:viditsinghsisodia@gmail.com)

</div>

---

## About

I build and ship complete web products: data modeling, API design, interface, testing, CI, deployment, and the user support that follows.

Two products are live today. **LibroLab** is a used book marketplace running in four cities, and **PSS Player** is a browser music player. Both are linked below so you can try them in seconds.

<p align="center">
  <strong>2</strong> products live &nbsp;·&nbsp;
  <strong>4</strong> cities served &nbsp;·&nbsp;
  <strong>15</strong> backend tests in CI &nbsp;·&nbsp;
  <strong>Ubuntu + Windows</strong> test matrix
</p>

---

## Featured work

### LibroLab: a city based marketplace for used books

<a href="https://prateekss.pythonanywhere.com/">
<img src="https://raw.githubusercontent.com/ss-vidit/ss-vidit/main/assets/librolab-v2.png" width="100%" alt="LibroLab marketplace screens: welcome, city feed, and selling a book" />
</a>

Readers list books with photos, message nearby buyers, and meet in person to exchange them. No delivery, no platform checkout, no ad tracking.

[Live site](https://prateekss.pythonanywhere.com/) &nbsp;·&nbsp; [Installable PWA](https://prateekss.pythonanywhere.com/app/) &nbsp;·&nbsp; [Android APK](https://prateekss.pythonanywhere.com/downloads/LibroLab-v1.1.apk) &nbsp;·&nbsp; [Source](https://github.com/ss-vidit/LibroLab)

<img src="https://github.com/ss-vidit/LibroLab/actions/workflows/tests.yml/badge.svg" alt="LibroLab test status" />

**Traction** (replace with your real numbers)

| Users | Listings | Cities | Completed exchanges |
| :---: | :---: | :---: | :---: |
| [X] | [X] | 4 | [X] |

**What it does**

- **Full marketplace flow.** Listings with photos, chat, favorites, ratings, reports, and an admin dashboard.
- **Standard library backend.** Python API on SQLite in WAL mode, with scrypt password hashing, token sessions, and rate limits.
- **Tested and deployed.** 15 backend integration tests run in GitHub Actions on Ubuntu and Windows.
- **One codebase, three targets.** Responsive website, installable PWA, and an Android app through a WebView shell.

**Engineering decisions**

| Decision | Why |
| :--- | :--- |
| **No checkout, no delivery** | Ship the smallest real version. It reached real users and stays maintainable by one person. |
| **Python standard library, no framework** | Forces me to understand routing, sessions, and request handling instead of hiding them. |
| **SQLite in WAL mode** | Readers do not block the writer, which fits a read-heavy marketplace on a single server. |
| **scrypt for passwords** | Memory-hard hashing, available in the standard library with no extra dependency. |
| **Rate limits and reports** | Spam and abuse showed up once real users arrived, so moderation is built in. |

**What I would improve next:** [for example: migrate to PostgreSQL if write load grows, add image compression, add push notifications for new messages]

**Stack:** Python · SQLite · JavaScript · PWA · Android

<sub>AI assisted, human directed. Product scope, architecture, data model, API, interface, tests, and deployment decisions are mine. Tests, a live deploy, and a real support inbox decided what stayed.</sub>

---

### PSS Player: a music player that runs in the browser

<a href="https://ss-vidit.github.io/PSS_Player/">
<img src="https://raw.githubusercontent.com/ss-vidit/ss-vidit/main/assets/pss-player-v2.png" width="100%" alt="PSS Player browser music player with an ambient background and playback controls" />
</a>

Built on the YouTube IFrame API with a custom interface and ambient visuals.

[Play live](https://ss-vidit.github.io/PSS_Player/) &nbsp;·&nbsp; [Source](https://github.com/ss-vidit/PSS_Player)

- **Custom playback experience.** Seek bar and audio visualizer on top of YouTube IFrame playback.
- **Glass interface.** Animated ambient background and responsive layout in plain HTML, CSS, and JavaScript.
- **Persistent sessions.** Google Apps Script authentication with login that survives reloads.

**Stack:** HTML · CSS · JavaScript · YouTube IFrame API · Google Apps Script

---

## Skills

| Area | Tools |
| :--- | :--- |
| **Languages** | Python, JavaScript, C, Java |
| **Frontend** | HTML, CSS, vanilla JavaScript, PWA |
| **Backend and data** | Python standard library, SQLite (WAL mode) |
| **Tools** | Git, GitHub Actions, Android Studio, VS Code |
| **Currently learning** | React, Node.js, Express, MongoDB |

---

## Currently

- **Building** LibroLab: website, installable PWA, and Android app.
- **Learning** the MERN stack, building a project in it to go with my Python and vanilla JavaScript work.
- **Practicing** DSA in Java and Python.
- **Looking for** a software engineering internship in 2027.

---

## How I work

- **Ship the smallest real version.** Real users beat a perfect plan.
- **Use AI for speed, keep judgment for decisions.** AI helps me draft and iterate. Architecture, correctness, and product calls stay with me.
- **Own the whole path.** Scope, schema, API, interface, Android build, deployment, and support. I can explain the tradeoffs behind each part.
- **Test what ships.** A working demo is not enough. Integration tests, CI, and a live deploy decide what is done.

---

## Education

**B.Tech in Computer Science and Engineering** · KIIT University, Bhubaneswar
Expected graduation: **[YEAR]** · CGPA: **[X.XX]** (remove if you prefer not to list it)

---

## Problem solving

**LeetCode:** [X] problems solved · [contest rating, if any] · Strongest topics: [arrays, DP, graphs, etc.]

<p align="center">
  <a href="https://leetcode.com/u/ss_prateek/">
  <img src="https://leetcard.jacoblin.cool/ss_prateek?theme=dark&font=Fira%20Code&ext=heatmap" width="95%" alt="LeetCode profile for ss_prateek" />
  </a>
</p>

---

## GitHub activity

<p align="center">
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=ss-vidit&theme=github_dark" alt="GitHub stats for ss-vidit">
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=ss-vidit&theme=github_dark" alt="Repository languages for ss-vidit">
</p>

---

## Contact

The fastest way to reach me is email. I am happy to walk through the architecture, tests, or deployment behind any project above.

[Email](mailto:viditsinghsisodia@gmail.com) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/viditsinghsisodia/) &nbsp;·&nbsp; [GitHub](https://github.com/ss-vidit) &nbsp;·&nbsp; [LeetCode](https://leetcode.com/u/ss_prateek/)
