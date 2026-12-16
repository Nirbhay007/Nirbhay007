<div align="center">

<img src="./assets/banner.svg" alt="Nirbhay Singh — Full-Stack Engineer, 4.5+ years" width="100%"/>

<br/>

<a href="https://www.linkedin.com/in/nirbhay-singh-349aba12a/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>
<a href="https://github.com/Nirbhay007?tab=followers"><img alt="GitHub followers" src="https://img.shields.io/github/followers/Nirbhay007?label=followers&style=flat-square&logo=github&logoColor=white&color=36BCF7&labelColor=0B1220"/></a>
<img alt="Experience: 4.5+ years" src="https://img.shields.io/badge/experience-4.5%2B%20years-36BCF7?style=flat-square&labelColor=0B1220"/>
<img alt="Focus: backend, scale, systems" src="https://img.shields.io/badge/focus-backend%20%C2%B7%20scale%20%C2%B7%20systems-8B5CF6?style=flat-square&labelColor=0B1220"/>
<img alt="Profile views" src="https://komarev.com/ghpvc/?username=nirbhay007&label=profile%20views&color=36BCF7&style=flat-square&labelColor=0B1220"/>

<br/><br/>

<img src="./assets/terminal.svg" alt="Animated terminal: whoami — full-stack engineer, 4.5+ years. Focus: scalable backends, clean APIs, understanding why things work. Open to open source and serious side projects." width="820"/>

</div>

<br/>

<img src="./assets/divider.svg" alt="" width="100%"/>

## `01` · Mission Briefing

> *I build systems the way I like explanations: clear, simple, and impossible to misunderstand.*

I'm a full-stack engineer with **4.5+ years** of shipping production software: React and Next.js on the front, Spring Boot and Node services behind them, Postgres/MySQL underneath, and Kubernetes on GCP keeping the lights on. I'm happiest where the *problem* is interesting and the *solution* is boring.

```ts
const nirbhay = {
  role: "Full-Stack Software Engineer",
  experience: "4.5+ years",
  languages: ["Java", "TypeScript", "JavaScript", "Python"],
  obsessions: ["clean APIs", "scalability", "boring code", "space"],
  philosophy: "If I can't explain why it works, I'm not done yet.",
  openTo: ["open source", "serious side projects"],
} as const;
```

<img src="./assets/divider.svg" alt="" width="100%"/>

## `02` · Flight Stack

<table>
  <tr>
    <td width="190"><b>💻 Languages</b></td>
    <td><img alt="Java, JavaScript, TypeScript, Python" src="https://skillicons.dev/icons?i=java,js,ts,python&theme=dark"/></td>
  </tr>
  <tr>
    <td><b>⚙️ Backend</b></td>
    <td><img alt="Spring, Node.js, Express" src="https://skillicons.dev/icons?i=spring,nodejs,express&theme=dark"/></td>
  </tr>
  <tr>
    <td><b>🎨 Frontend</b></td>
    <td><img alt="React, Next.js, HTML, CSS" src="https://skillicons.dev/icons?i=react,nextjs,html,css&theme=dark"/></td>
  </tr>
  <tr>
    <td><b>🗄 Data &amp; Cache</b></td>
    <td><img alt="MySQL, PostgreSQL, Redis" src="https://skillicons.dev/icons?i=mysql,postgres,redis&theme=dark"/></td>
  </tr>
  <tr>
    <td><b>☁️ Cloud &amp; Delivery</b></td>
    <td><img alt="Docker, Kubernetes, GCP, Cloudflare" src="https://skillicons.dev/icons?i=docker,kubernetes,gcp,cloudflare&theme=dark"/></td>
  </tr>
</table>

<img src="./assets/divider.svg" alt="" width="100%"/>

## `03` · System Blueprint

The shape of system I reach for by default: stateless services, a cache in front of the database, and an edge in front of everything.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#0F2236", "primaryTextColor": "#E6F1FF", "primaryBorderColor": "#36BCF7", "lineColor": "#36BCF7", "secondaryColor": "#13293F", "tertiaryColor": "#0B1220", "clusterBkg": "#0B1220", "clusterBorder": "#1F3350", "edgeLabelBackground": "#0B1220", "fontFamily": "ui-monospace, SFMono-Regular, Menlo, monospace"}}}%%
flowchart LR
    user(["👤 Client"]) -->|HTTPS| edge["☁️ Cloudflare<br/>CDN · WAF · DNS"]
    edge --> web["⚛️ Next.js / React<br/>SSR + UI"]
    web -->|REST| api["🍃 Spring Boot · Node/Express<br/>stateless services"]
    api -->|read-through| cache[("⚡ Redis<br/>cache · rate limits")]
    api -->|ACID writes| db[("🐘 PostgreSQL / MySQL<br/>source of truth")]

    subgraph k8s["🐳 Docker + Kubernetes on GCP"]
        web
        api
        cache
    end
```

<details>
<summary><b>🔭 The scaling checklist I actually run through</b></summary>

<br/>

| When I see… | …I check this first |
| :-- | :-- |
| A slow endpoint | N+1 queries, missing indexes (`EXPLAIN ANALYZE`), connection-pool sizing, *before* touching infrastructure |
| Read-heavy traffic | Cache the hot path in Redis, push static and cacheable responses to the edge, then consider read replicas |
| Write-heavy or spiky load | Queue it, batch it, and make handlers idempotent so retries are safe |
| Flaky downstream services | Timeouts everywhere, retries with exponential backoff and jitter, circuit breakers |
| "Works on my machine" | Docker parity, config through the environment, exactly one deploy path |
| An incident I can't explain | Missing logs, metrics or traces. I add the visibility *before* the fix |

</details>

<img src="./assets/divider.svg" alt="" width="100%"/>

## `04` · Engineering Principles

| Principle | What it looks like in practice |
| :-- | :-- |
| **Boring on purpose** | Proven tech, small surface area, obvious code. Cleverness is a loan with interest. |
| **APIs are products** | Contract-first design, consistent errors, sane pagination, deliberate versioning. A good API needs no tour guide. |
| **Understand, then ship** | No cargo-culted config. If I can't explain *why* it works, it isn't done. |
| **Design for the failure path** | Timeouts, retries, idempotency, graceful degradation. The happy path is the easy 20%. |
| **Measure before scaling** | Profile, fix the real bottleneck, *then* add hardware. Scale by evidence, not vibes. |
| **Leave it readable** | Code is read far more than it's written. Good names, real tests and small PRs are kindness to the next person. |

<img src="./assets/divider.svg" alt="" width="100%"/>

## `05` · Telemetry

<div align="center">

<table>
  <tr>
    <td align="center">
      <img height="170" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=Nirbhay007&show_icons=true&include_all_commits=true&hide_border=false&bg_color=0B1220&title_color=36BCF7&text_color=C9D1D9&icon_color=8B5CF6&border_color=1F3350&ring_color=36BCF7"/>
    </td>
    <td align="center">
      <img height="170" alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Nirbhay007&layout=compact&langs_count=8&hide_border=false&bg_color=0B1220&title_color=36BCF7&text_color=C9D1D9&border_color=1F3350"/>
    </td>
  </tr>
</table>

<img alt="GitHub streak" width="640" src="https://streak-stats.demolab.com?user=Nirbhay007&hide_border=false&background=0B1220&border=1F3350&stroke=1F3350&ring=36BCF7&fire=8B5CF6&currStreakNum=FFFFFF&sideNums=FFFFFF&currStreakLabel=36BCF7&sideLabels=9FB3C8&dates=6B86A3"/>

<br/><br/>

<img alt="Contribution activity graph" width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=Nirbhay007&custom_title=Contribution%20Telemetry&bg_color=0B1220&color=9FB3C8&line=36BCF7&point=FFFFFF&area=true&area_color=36BCF7&title_color=36BCF7&hide_border=false&border_color=1F3350"/>

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Nirbhay007/Nirbhay007/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Nirbhay007/Nirbhay007/output/github-contribution-grid-snake.svg">
  <img alt="Contribution snake eating my commit graph" src="https://raw.githubusercontent.com/Nirbhay007/Nirbhay007/output/github-contribution-grid-snake-dark.svg" width="100%"/>
</picture>

</div>

<!--
  FEATURED WORK (optional): uncomment and swap in your best repos.

  ## `06` · Selected Work

  <a href="https://github.com/Nirbhay007/REPO-NAME">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=Nirbhay007&repo=REPO-NAME&bg_color=0B1220&title_color=36BCF7&text_color=C9D1D9&icon_color=8B5CF6&border_color=1F3350"/>
  </a>
-->

<img src="./assets/divider.svg" alt="" width="100%"/>

## `06` · Open Channel

I'm open to **open-source contributions** and **serious side projects**. If you're building something with real constraints (scale, latency, correctness), I'd like to hear about it.

**Happy to talk about:** `API design` · `Spring Boot` · `Node.js` · `Next.js` · `Redis caching` · `Postgres` · `Kubernetes on GCP` · `why things scale (or don't)`

<div align="center">

<br/>

<a href="https://linkedin.com/in/nirbhay-singh-349aba12a/"><img alt="Reach out on LinkedIn" src="https://img.shields.io/badge/Reach%20out%20on%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
&nbsp;
<a href="https://github.com/Nirbhay007"><img alt="Follow on GitHub" src="https://img.shields.io/badge/Follow%20on%20GitHub-0B1220?style=for-the-badge&logo=github&logoColor=white"/></a>

<br/><br/>

<img src="./assets/footer.svg" alt="End of transmission. Make it work. Make it right. Make it boring." width="100%"/>

</div>
