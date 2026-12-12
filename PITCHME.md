---
marp: true
theme: default
size: 16:9
paginate: true
lang: ko
title: 김상년 | 플랫폼 개발 포트폴리오
style: |
  section {
    background: #f8f5ec;
    color: #12253b;
    font-family: 'Pretendard', 'Noto Sans KR', 'Malgun Gothic', sans-serif;
    font-size: 26px;
    line-height: 1.48;
    padding: 68px 76px;
    justify-content: flex-start;
    word-break: keep-all;
  }
  section::after { color: #47686c; right: 76px; bottom: 36px; }
  h1 { color: #102237; font-size: 49px; line-height: 1.2; margin: 0 0 30px; letter-spacing: -0.045em; }
  p { margin: 0 0 20px; }
  p:first-child { color: #08736d; font-weight: 750; font-size: 20px; letter-spacing: 0.07em; }
  strong, a { color: #08675f; }
  li + li { margin-top: 13px; }
  blockquote { margin: 24px 0 0; border-left: 5px solid #15998b; background: #e4f1eb; padding: 13px 22px; color: #153e43; }
  blockquote p { margin: 0; }
  table { width: 100%; display: table; font-size: 23px; }
  table th, table td { border: 1px solid #c7d9d3; padding: 13px 16px; vertical-align: top; }
  table thead th { color: #fffdf2; background: #126962; text-align: left; }
  table tbody tr:nth-child(odd) { background: #fffdf6; }
  table tbody tr:nth-child(even) { background: #edf2e9; }
  section.timeline table td:first-child { color: #08675f; font-weight: 750; white-space: nowrap; border-left: 4px solid #15998b; width: 18%; }
  section.timeline th:first-child { border-left: 4px solid #15998b; }
  section.logos table { table-layout: fixed; text-align: center; }
  section.logos th { text-align: center; }
  section.logos td { padding: 23px 12px; }
  section.logos img { display: block; margin: 0 auto; }
  .flow { display: flex; gap: 12px; align-items: center; margin: 24px 0 0; }
  .flow span { background: #123346; color: ivory; padding: 16px 14px; border-radius: 8px; font-size: 23px; text-align: center; flex: 1; }
  .flow b { color: #117b72; }
  .manager { margin: 0 0 20px 48%; padding: 10px 18px; border-left: 4px solid #15998b; color: #075d58; background: #e3efe9; font-size: 21px; }
  .ds { display: grid; grid-template-columns: 32% 1fr; gap: 36px; align-items: center; margin: 16px 0 28px; }
  .metric { background: #123346; color: ivory; padding: 22px; border-radius: 8px; font-size: 20px; }
  .metric b { display: block; color: #82e3d3; font-size: 50px; }
  .cover a { color: #a3f4e4; }
  section.compact table { font-size: 21px; }
  section.cover {
    justify-content: center;
    color: #e9f1ed;
    background: radial-gradient(ellipse at 95% 10%, #155552 0%, transparent 52%), linear-gradient(135deg, #081426, #132c43);
  }
  section.cover h1 { color: #fff9e9; font-size: 70px; margin-bottom: 32px; }
  section.cover p:first-child, section.cover strong { color: #78dec9; }
  section.cover p:last-child { font-size: 23px; color: #c5d6db; }
---

<!-- _class: cover -->
<!-- _paginate: false -->

플랫폼 개발 포트폴리오

# IoT 장비 데이터부터<br>생성형 AI 에이전트까지

**김상년 · 플랫폼 개발·운영** · Java · Python · Kubernetes

IoT·데이터·생성형 AI 플랫폼을 개발하고, 운영 환경 배포와 고객사 유지보수를 담당했습니다.

[PDF 다운로드 ↗](https://ssang8417.github.io/my-portfolio/portfolio.pdf)

---

경력 요약

# 플랫폼 개발과 운영 경험

| 생성형 AI | 클라우드 데이터 | 산업 IoT |
| --- | --- | --- |
| **Fabrix** | **QuickQuery · Data Hub** | **삼성전자 DS · Brightics IoT** |
| 코드 실행 샌드박스, LLM 오케스트레이션, A2A 에이전트 연동 | SQL 실행 화면, 클라우드 배포, 온프레미스 설치 자동화 | 약 2,000대 장비 연동, 데이터 시각화, 이상 감지 |

> **운영 경험** · DS 서버 관리와 운영 배포, 오스틴 사업장 원격 유지보수, Fabrix 대내외 설치·배포를 담당했습니다.

---

<!-- _class: timeline compact -->

경력 연대기 · 2014–현재

# IoT 플랫폼에서 생성형 AI까지

| 시기 | 프로젝트 | 맡은 일 |
| --- | --- | --- |
| 2014–2015 | Brightics IoT 1.0·1.5 | 펌웨어 관리 서버, 장비 연동 프로토콜, Java SDK·Open API |
| 2016–2017 | 삼성증권 · RMS 2.1 | 감사용 부정 징후 조회, 장비 원격 관리 풀스택 개발 |
| 2017–2021 | 삼성전자 DS · Brightics IoT 3.0 | 약 2,000대 장비 연동, 이상 감지, SaaS와 고객사 지원 |
| 2022–2023 | Data Hub · QuickQuery | 온프레미스 설치 관리, 쿼리 실행 화면 개발·SCP 배포 |
| 2024–현재 | Fabrix | 코드 실행 샌드박스, LLM 오케스트레이션, A2A 에이전트 |

---

삼성SDS · 2014.08–12

# Brightics IoT 1.0 · IoT Home

삼성SDS 도어락을 IoT Home 서비스에 연결하기 위한 플랫폼 개발에 참여했습니다.

- **Contents Server** — Netty 기반 백엔드 서버를 개발하고 파일 업로드·다운로드와 단말 펌웨어 관리 기능을 구현했습니다.
- **스토리지** — 파일 저장을 위한 Samba 기반 NAS 서버를 구축했습니다.

> Java · Netty · Spring · Hibernate · Maven · SVN · Samba

---

삼성SDS · 2015.01–12

# Brightics IoT 1.5 · Open Cloud Platform

사내 IoT 솔루션을 고도화해 대외 사업에 활용할 수 있도록 연동 기능을 확장했습니다.

- **서버 고도화** — 공통 서비스 연동을 위해 Contents Server 구조를 개편하고 Netty 버전을 변경하며 기능을 개선했습니다.
- **단말 연동** — MQTT·WebSocket·TCP 프로토콜과 빠른 장비 연동을 위한 Java SDK를 제공했습니다.
- **Open API** — 단말 정보 조회, 단말 데이터 전송 및 조회 기능을 개발했습니다.

> Java · Netty · Spring · Hibernate · PostgreSQL · Maven · Git

---

삼성증권 · 2016.05–08

# 사내 감사용 부정 징후 시스템 고도화

삼성증권 감사 담당자가 업무 데이터에서 부정 징후를 사전에 추적할 수 있도록 조회 기능을 개발했습니다.

- **SQL 프로시저** — Oracle DB에서 부정 징후 확인에 필요한 SQL을 작성했습니다.
- **결과 조회** — miPlatform에서 SQL 실행 결과를 조회할 수 있도록 화면을 개발했습니다.

> Java · JEUS · Oracle Database · miPlatform

---

삼성SDS · 2016.12–2017.02

# RMS 2.1 · 고객 맞춤 원격 장비 관리

Brightics IoT 2.0–2.5 기반 원격 관리 서비스에서 풀스택 개발을 담당했습니다. 적용 사례는 AJ네트웍스 PoC와 미주 법인 VDRMS LFD 키오스크입니다.

- **백엔드** — Spring Boot 서버를 구축하고 Brightics IoT Open API를 호출해 단말 정보 조회와 관리 기능을 구현했습니다.
- **프런트엔드** — AngularJS 화면에서 Google Maps API로 단말 위치를 표시했습니다.
- **협업** — 상품 추가 기능 요청의 창구를 맡았습니다. 기획·CX·개발·테스트와 2주 스프린트 및 회고·계획을 진행하고, Jira의 화면·서버 통합 일감을 페어 프로그래밍으로 개발했습니다.

> Java · Spring Boot · AngularJS · iBATIS · Apache HTTP Server · Tomcat · Jira · Marimba

---

삼성전자 DS · 2017.09–2020.12

# SmartFoup · 반도체 설비 데이터 연동

<div class="ds"><div class="metric">플랫폼 연동 장비 규모<b>약 2,000대</b></div><div><strong>직접 구현한 이상 감지 기능</strong><br>슬라이딩 윈도우로 설비 데이터를 감시하고, 이상이 감지되면 DS 시스템에 알림을 보내 담당자가 장비를 확인할 수 있도록 했습니다.</div></div>

- **장비 연동** — Smart Foup, OHT, BURN16, 습도·먼지 무게 감지 장비 등 장비 연동과 데이터 적재를 지원했습니다. 플랫폼은 펌웨어 업그레이드와 단말 제어도 제공합니다.
- **풀스택 개발** — SmartFoup 장비 관리와 MDS 전체 단말 관리 서비스를 개발했습니다. Angular 4 화면에서 amCharts와 ECharts로 수십만 건을 시각화했습니다.
- **이상 데이터 조회** — 별도 테이블에 저장된 이상 정보를 차트에서 확인할 수 있도록 ECharts를 튜닝했습니다.

> Java · Spring Boot · Angular 4 · amCharts · ECharts · Apache Ignite · Oracle Database

---

삼성전자 DS · 2017.09–2020.12

# DS 특화 이상 감지와 현장 운영

- **솔루션 확장** — Brightics IoT의 Spring Custom Bean 등록 기능으로 DS 특화 요구를 솔루션에 통합했습니다.
- **이상 감지** — 슬라이딩 윈도우 방식으로 데이터를 감시하고, 이상 감지 알림을 DS 시스템에 보내 장비 확인과 조치에 연결했습니다.
- **운영 배포** — Spring Boot 개발 환경 구성, Apache HTTP Server·Tomcat 관리, 배포 계획서 작성 및 개발·검증·운영 서버 배포를 담당했습니다.
- **현장 기술지원** — Brightics IoT 설치·관리와 본사 기술 지원 협의를 담당하고, 삼성전자 SAS 오스틴 사업장 설치·활용을 지원했습니다.

> 설비 데이터 → 룰 기반 이상 감지 → DS 시스템 알림 → 장비 확인·조치

---

삼성SDS · 2021.02–12

# Brightics IoT 3.0 · 제품 개선과 사업 지원

- **제품 개발** — 대외 서비스의 화면 로딩 저하에 대응해 Webpack 번들 크기를 줄이고 로딩 성능을 개선했습니다. SaaS 오픈을 지원하고 WalkMe 사용자 가이드를 적용했습니다.
- **공공·건설 연계** — 서울 지하철 1·4호선 통합 모니터링을 지원했습니다. 삼성물산 부산 에코델타시티(EDC) 리빙랩 IoT 장비를 연동하고, 수집 데이터를 Apache NiFi에서 활용하도록 HttpClient로 전달했습니다.
- **유지보수** — 삼성전자 DS 소프트웨어, 삼성전자 SAS 오스틴 사업장 원격 IoT 유지보수, 신한은행 동산 담보물 IoT 관리 시스템을 지원했습니다.

> Java · Spring · Angular 8 · PostgreSQL · Webpack · Jenkins · Git

---

삼성SDS · 2022.03–12

# Data Hub · Data Service Console

HDFS·YARN·Spark·Hive·Kafka를 패키징해 클러스터 배포, 스케일 아웃, 설정·버전 관리, 통합 모니터링을 제공하는 프로젝트입니다. Data Service Console은 Keycloak 기반 통합 인증을 도입했습니다.

- **라이선스** — LDK 라이브러리로 온프레미스 Brightics 서비스 라이선스 관리 기능을 개발했습니다.
- **설치 관리** — 설치 패키지 배포와 프로비저닝·설치·업데이트·삭제 기능을 개발했습니다. 패키지를 Data Hub 설치 환경에 전달하고 실행 환경을 구성했습니다.
- **클라우드·협업** — Ops(Airflow)·Flow(NiFi)·Wrangler(Spark)의 Kubernetes 배포를 지원하고, 베트남 GDC의 프런트엔드 작업을 요청·관리했습니다.

> Java · Spring · iBATIS · Vue 3 · Docker · Kubernetes · YAML · Jenkins · Git

---

삼성SDS · 2023.01–11

# QuickQuery · 쿼리 실행 화면 개발과 SCP 배포

Trino를 패키징해 Samsung Cloud Platform(SCP)에서 표준 SQL로 대용량 데이터를 대화형 분석할 수 있도록 제공하는 서비스입니다.

- **SQL 편집기** — 코드 에디터 기반의 SQL 입력·실행 화면을 개발했습니다.
- **결과 조회** — 사용자가 쿼리를 실행하고 결과를 조회하는 화면 흐름을 구현했습니다.
- **클라우드 배포** — QuickQuery 개발 환경을 구성하고 테스트했으며 SCP에 배포했습니다.

> Java · Spring · Trino · Docker · Kubernetes · Helm · Redis · YAML · Jenkins · Git

---

삼성SDS Fabrix · 2024.01–현재

# 코드 인터프리터 · 실행 환경과 결과 제공

<div class="flow"><span>파일·코드 입력</span><b>→</b><span>Open API 요청</span><b>→</b><span>Jupyter 실행</span><b>→</b><span>차트·파일 반환</span></div>
<div class="manager">↑ <b>직접 개발한 관리 서버</b><br>Pod 생명주기 · 리소스 · 오토스케일링 관리</div>

- **API와 샌드박스** — Open API로 코드를 받아 Jupyter Notebook 샌드박스에서 실행하고 결과를 반환하는 플러그인을 개발했습니다.
- **실행 인프라** — Kubernetes Pod 생명주기를 직접 제어하고, Notebook 모듈의 오토스케일링과 리소스 관리를 담당하는 서버를 개발했습니다.
- **결과물** — 파일·데이터를 받아 차트 이미지를 생성하고, 가공 데이터를 파일로 만들어 다운로드할 수 있도록 구현했습니다.

---

삼성SDS Fabrix · 2024.01–현재

# LLM 오케스트레이션과 에이전트

- **LLM 연계** — LangChain·LangGraph로 모델을 연계하고, 프롬프트를 활용해 사용자 질문 의도를 분석하고 처리 경로를 분배했습니다.
- **검증·관측** — 프롬프트를 최적화하고 모델 연계 테스트 기능과 Langfuse 기반 에이전트 모니터링을 개발했습니다.
- **코드 기반 에이전트** — Google ADK를 패키징하고 A2A 표준으로 Fabrix와 연동했습니다. 직접 작성한 에이전트를 실제 환경에 배포해 사용할 수 있도록 구현했습니다.
- **도구 통합** — 이미지 분석·생성, 코드 실행, 일반 질의, MCP, Knowledge를 에이전트에서 함께 이용하도록 개발했습니다.

---

삼성SDS Fabrix · 2024.01–현재

# 대내외 배포와 고객 기술지원

- **설치·배포** — 개발·검증·운영 환경에서 Fabrix 설치와 배포를 수행했습니다. **삼성전자 DX부문 전체 임직원이 사용하는 Fabrix를 운영 환경에 배포했습니다.** 삼성SDS·관계사 및 외부 고객을 위한 배포와 상품 운영도 지원했습니다.
- **사업 지원** — 우리은행과 수출입은행에 기술 지원을 제공하고, 행정안전부 대구 및 본사 원격 환경을 지원했습니다.
- **개발·실행 환경** — Python, FastAPI, Uvicorn, Gunicorn, Jupyter Notebook, Streamlit, Vue 3, Redis를 사용했습니다.
- **배포 도구** — Docker, Kubernetes, 컨테이너 레지스트리, YAML, Helm, Argo CD, Git, GitHub Actions, Jenkins, Nexus를 사용했습니다.

---

<!-- _class: logos -->

기술 스택

# 프로젝트에서 사용한 기술

| Java | Python | Git | Kubernetes |
| --- | --- | --- | --- |
| ![w:58 h:58 Java](https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/java/java-original.svg) | ![w:58 h:58 Python](https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/python/python-original.svg) | ![w:58 h:58 Git](https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/git/git-original.svg) | ![w:58 h:58 Kubernetes](https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/kubernetes/kubernetes-original.svg) |
| **Docker** | **Spring** | **Jupyter** | **PostgreSQL** |
| ![w:58 h:58 Docker](https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/docker/docker-original.svg) | ![w:58 h:58 Spring](https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/spring/spring-original.svg) | ![w:58 h:58 Jupyter](https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/jupyter/jupyter-original.svg) | ![w:58 h:58 PostgreSQL](https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/postgresql/postgresql-original.svg) |

**김상년** · [웹 포트폴리오 ↗](https://ssang8417.github.io/my-portfolio/) · [로고 출처 Devicon](https://devicon.dev/)
