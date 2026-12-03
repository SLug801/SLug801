## Jaewoo Kim · Backend Developer

I start by asking **why** something is needed before deciding **what** to build.
I pay attention to small, everyday inconveniences, define what users actually need, and build it myself — mostly with Java and Spring.

[![Gmail](https://img.shields.io/badge/jw7581171@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:jw7581171@gmail.com)

<br>

### Tech Stack

**Backend**<br>
<img src="https://img.shields.io/badge/Java_21-007396?style=for-the-badge&logo=openjdk&logoColor=white"/>
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"/>
<img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white"/>
<img src="https://img.shields.io/badge/Spring_Batch-6DB33F?style=for-the-badge&logo=spring&logoColor=white"/>
<img src="https://img.shields.io/badge/JPA-59666C?style=for-the-badge&logo=hibernate&logoColor=white"/>
<img src="https://img.shields.io/badge/MyBatis-B22222?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>

**Data & Messaging**<br>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
<img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white"/>
<img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white"/>
<img src="https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white"/>

**DevOps & Tools**<br>
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Tailscale-242424?style=for-the-badge&logo=tailscale&logoColor=white"/>
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>

<br>

### Projects

| Project | Description | Role | Period |
| --- | --- | --- | --- |
| **[SteamIron](https://github.com/Ureca-SteamIron/SteamIron-BE)** | Sends a Discord DM when a wishlisted Steam game hits the user's target price | Team lead · Planning · Auth, price-collection batch, notifications, CI/CD | 2026.07 |
| **[CLUTCH](https://github.com/seok-cess/Clutch-BE)** | First-come coupon system that opens coupons the moment a pentakill or first blood happens in a live LoL esports match · *Excellence Award* | Co-lead · Domain planning · Match data pipeline, coupon triggers | 2026.08 |
| **[VITA](https://github.com/VITA-500/Vita-BE)** | AI support service that answers telecom FAQs with RAG and guides users to nearby stores | Architecture · Common conventions · Auth & security | 2026.09 – 10 |
| **[youtube-to-pdf](https://github.com/SLug801/youtube-to-pdf)** | Desktop app that stitches scrolling sheet-music videos into a single PDF score · personal practice tool, not distributed | Solo project | 2026.06 – 09 |

<br>

### Highlights

- **CI/CD** — Auto-deployed API and batch servers on every merge to `develop` using a self-hosted GitHub Actions runner and a Tailscale private network
- **Idempotent notifications** — Blocked duplicate DMs with an event key and a MongoDB unique index
- **Real-time data** — Polled a live match API every second, detected in-game events, and decoupled detection from coupon issuance through an interface
- **Security** — Issued JWTs as HttpOnly cookies and defended against CSRF with token validation under `SameSite=None`
- **Measured decisions** — Evaluated English-translated retrieval on a 200-question set (nDCG@10 76.2% vs 77.4% baseline) and chose not to adopt it

<br>

### Education & Awards

- **LG U+ URECA Backend Developer Program**, 4th cohort (2026.04 – 2026.10)
- **Excellence Award**, LG U+ URECA Backend Final Project (2026.09) — CLUTCH
- B.S. in AI Computer Engineering, Far East University
