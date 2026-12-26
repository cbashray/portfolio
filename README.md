<div align="center">

<img src="assets/images/my-avatar.png" width="110" alt="CB Ashray" />

# `> CB_ASHRAY.exe`

### ⟨ Software Developer · Frontend & Cloud · Mobile ⟩

![HTML5](https://img.shields.io/badge/HTML5-0d1117?style=for-the-badge&logo=html5&logoColor=E34F26)
![CSS3](https://img.shields.io/badge/CSS3-0d1117?style=for-the-badge&logo=css3&logoColor=1572B6)
![JavaScript](https://img.shields.io/badge/JavaScript-0d1117?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![Flutter](https://img.shields.io/badge/Flutter-0d1117?style=for-the-badge&logo=flutter&logoColor=02569B)
![GitHub Actions](https://img.shields.io/badge/CI-GitHub_Actions-0d1117?style=for-the-badge&logo=githubactions&logoColor=2088FF)

```text
┌──────────────────────────────────────────────────────────┐
│  STATUS   ▸ ONLINE      BUILD ▸ ZERO-DEPENDENCY STATIC    │
│  STACK    ▸ HTML·CSS·JS  DEPLOY ▸ GITHUB PAGES (ACTIONS)  │
└──────────────────────────────────────────────────────────┘
```

</div>

---

## ⚡ 01 // SYSTEM OVERVIEW

Personal portfolio built as a **single-page static site** — no framework, no bundler, no `node_modules`. Pure HTML5, CSS3 and vanilla JavaScript, served straight from the repo.

| Module | Description |
|---|---|
| **About** | Bio, services and highlights |
| **Resume** | Education timeline & skills |
| **Projects** | Filterable project grid (`data-filter-item` / `data-category`) |
| **Contact** | Direct links: email, phone, socials |

---

## 🧬 02 // ARCHITECTURE

```mermaid
flowchart LR
    U[Browser] --> H[index.html]
    H --> C[assets/css/style.css]
    H --> J[assets/js/script.js]
    H --> I[assets/images/*]
    H --> X["Ionicons + Google Fonts (CDN)"]
    G[GitHub Actions] -->|deploy| P[GitHub Pages]
```

```text
portfolio/
├── index.html            # single-page markup, all sections
├── assets/
│   ├── css/style.css     # layout, responsive grid, theming
│   ├── js/script.js      # nav switching, project filtering, UI toggles
│   └── images/           # avatars, icons, project thumbnails
└── .github/workflows/    # static deploy pipelines
```

**Engineering notes**

- 🧩 **Zero runtime dependencies** — only CDN-loaded Ionicons and the Poppins font.
- 📐 **Responsive grid** — 1 → 2 → 3 column project layout via media queries.
- 🖼️ **Uniform thumbnails** — 1:1 crops with `object-fit: cover`; `loading="lazy"` on images.
- 🗂️ **Client-side filtering** — projects tagged with `data-category`, filtered in JS without reloads.
- 🔁 **Cache busting** — stylesheet versioned with a query string (`style.css?v=…`).

---

## 🛰️ 03 // DEPLOYED PROJECTS

| Project | Stack | Category | Link |
|---|---|---|---|
| 🎮 **Floppy Bird** | HTML · CSS · JS | Web Development | [Play ↗](https://cbashray.github.io/Floppy/) |
| 🛡️ **AI Life Guardian** | Web · AI | Web Development | [Live ↗](https://ai.ashray.me/) |
| 🏋️ **ArcRep** | Flutter · Dart · Riverpod · Supabase | Flutter Fitness App | [Releases ↗](https://github.com/cbashray/ArcRep/releases) |

> **ArcRep** — offline-first gym & performance tracker: live workout logger with auto-calculated 1RM, exercise demo library, macro & hydration tracking, leaderboards, and an AI coach.

---

## 🛠️ 04 // TECH MATRIX

```yaml
languages:   [Python, Java, C, JavaScript, Dart]
frontend:    [HTML5, CSS3, Responsive Design, DOM APIs]
mobile:      [Flutter, Riverpod, go_router]
cloud:       [Cloud Computing Fundamentals, GitHub Pages, GitHub Actions]
focus:       [UI/UX Engineering, Frontend Performance, Clean Architecture]
```

---

## 🚀 05 // RUN LOCALLY

```bash
git clone https://github.com/cbashray/portfolio.git
cd portfolio
python3 -m http.server 8000   # or just open index.html
# → http://localhost:8000
```

---

## 🎓 06 // OPERATOR PROFILE

**CB Ashray** — B.E. student, Methodist College of Engineering and Technology *(Aug 2024 – Present)*.
Focused on frontend engineering, cloud fundamentals and shipping real projects.

**Roadmap**

- [ ] Strengthen Data Structures & Algorithms
- [ ] Deepen Cloud Computing expertise
- [ ] Ship production-grade web & mobile apps
- [ ] Contribute to open source

---

<div align="center">

`[ CONNECT ]` &nbsp; [✉ Email](mailto:cbashray@gmail.com) · [𝕏](https://x.com/cbashray) · [Instagram](https://www.instagram.com/cbashray)

<sub>◢◤ built with plain HTML, CSS & JS — no frameworks harmed ◢◤</sub>

</div>
