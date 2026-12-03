## Jaewoo Kim · Backend Developer

I start by asking **why** something is needed before deciding **what** to build.
I pay attention to small, everyday inconveniences, define what users actually need, and build it myself — mostly with Java and Spring.

무엇을 만들지보다 **왜 필요한지**를 먼저 고민합니다.
일상의 작은 불편을 눈여겨보고, 사용자가 정말 원하는 것이 무엇인지 정의한 뒤 Java와 Spring으로 직접 구현합니다.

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
| **[SteamIron](https://github.com/Ureca-SteamIron/SteamIron-BE)**<br>스팀다리미 | Sends a Discord DM when a wishlisted Steam game hits the user's target price<br><sub>찜한 Steam 게임이 내가 정한 가격이 되면 Discord DM으로 알려주는 서비스</sub> | Team lead · Planning · Auth, price batch, notifications, CI/CD<br><sub>팀장 · 기획 · 인증, 가격 수집 배치, 알림, CI/CD</sub> | 2026.07 |
| **[CLUTCH](https://github.com/seok-cess/Clutch-BE)**<br>*Excellence Award* | First-come coupon system that opens coupons the moment a pentakill or first blood happens in a live LoL esports match<br><sub>경기 중 펜타킬·첫 킬이 일어난 순간에 열리는 LoL e스포츠 연계 선착순 쿠폰 시스템</sub> | Co-lead · Domain planning · Match data, coupon triggers<br><sub>공동 팀장 · 도메인 기획 · 경기 데이터, 쿠폰 트리거</sub> | 2026.08 |
| **[VITA](https://github.com/VITA-500/Vita-BE)** | AI support service that answers telecom FAQs with RAG and guides users to nearby stores<br><sub>통신사 FAQ를 RAG로 답변하고 가까운 매장을 안내하는 AI 상담 서비스</sub> | Architecture · Conventions · Auth & security<br><sub>아키텍처 · 공통 규약 · 인증·보안</sub> | 2026.09 – 10 |
| **[youtube-to-pdf](https://github.com/SLug801/youtube-to-pdf)** | Desktop app that stitches scrolling sheet-music videos into a single PDF score · personal practice tool, not distributed<br><sub>악보 영상을 한 장의 악보로 이어 붙여 PDF로 만드는 개인 연습용 데스크톱 앱 (비배포)</sub> | Solo project<br><sub>개인 프로젝트</sub> | 2026.06 – 09 |

<br>

### Highlights

- **CI/CD** — Auto-deployed API and batch servers on every merge to `develop` using a self-hosted GitHub Actions runner and a Tailscale private network<br>
  <sub>GitHub Actions self-hosted 러너와 Tailscale로 develop 머지 시 API·배치 서버 자동 배포</sub>
- **Idempotent notifications** — Blocked duplicate DMs with an event key and a MongoDB unique index<br>
  <sub>eventKey와 MongoDB 유니크 인덱스로 같은 알림의 중복 발송 차단</sub>
- **Real-time data** — Polled a live match API every second, detected in-game events, and decoupled detection from coupon issuance through an interface<br>
  <sub>외부 경기 API를 1초 간격으로 수집해 사건을 감지하고, 감지와 쿠폰 발급을 인터페이스로 분리</sub>
- **Security** — Issued JWTs as HttpOnly cookies and defended against CSRF with token validation under `SameSite=None`<br>
  <sub>JWT를 HttpOnly 쿠키로 발급하고, SameSite=None 환경의 CSRF를 토큰 검증으로 방어</sub>
- **Measured decisions** — Evaluated English-translated retrieval on a 200-question set (nDCG@10 76.2% vs 77.4% baseline) and chose not to adopt it<br>
  <sub>영어 번역 검색을 200문항 평가셋으로 측정해(nDCG@10 76.2%, 원문 77.4%) 도입하지 않기로 결정</sub>

<br>

### Education & Awards

- **LG U+ URECA Backend Developer Program**, 4th cohort (2026.04 – 2026.10)<br>
  <sub>LG U+ 유레카 백엔드 개발자 과정 4기 수료</sub>
- **Excellence Award**, LG U+ URECA Backend Final Project (2026.09) — CLUTCH<br>
  <sub>LG U+ 유레카 백엔드 종합 프로젝트 우수상</sub>
- B.S. in AI Computer Engineering, Far East University<br>
  <sub>극동대학교 AI컴퓨터공학과 졸업</sub>

<br>

### GitHub Stats

<img height="170" src="./profile/stats.svg" alt="GitHub stats" />
