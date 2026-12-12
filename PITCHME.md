---
marp: true
theme: default
size: 16:9
paginate: true
lang: ko
title: 플랫폼 개발 포트폴리오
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

**플랫폼 개발자** · Java · Python · Kubernetes

장비 데이터 수집, 클라우드 SQL 분석, 생성형 AI 실행 환경을 개발해 왔습니다.

---

경력 요약

# 플랫폼의 세 가지 실행 환경을 개발했습니다

| 생성형 AI | 클라우드 데이터 | 산업 IoT |
| --- | --- | --- |
| **Fabrix** | **QuickQuery · Data Hub** | **삼성전자 DS · Brightics IoT** |
| 코드 실행 샌드박스, LLM 오케스트레이션, A2A 에이전트 연동 | SQL 실행 화면, 클라우드 배포, 온프레미스 설치 자동화 | 약 2,000대 장비 연동, 데이터 시각화, 이상 감지 |

---

삼성SDS Fabrix · 2024.01–현재

# AI가 코드를 실행하고 결과를 돌려주는 환경

Fabrix에서 Open API로 코드를 실행하고 결과를 받을 수 있도록 **Jupyter Notebook 기반 샌드박스**를 개발했습니다.

- **실행 환경** — Kubernetes Pod의 생명주기를 제어하고, Notebook의 오토스케일링과 리소스를 관리하는 서버를 개발했습니다.
- **결과 제공** — 업로드한 파일과 데이터를 처리해 차트 이미지를 생성하고, 가공한 데이터를 다운로드할 수 있도록 구현했습니다.

> 코드 실행 요청 → Jupyter 샌드박스 → 실행 결과 · 차트 · 파일

---

삼성SDS Fabrix · 2024.01–현재

# 사용자 질문을 에이전트와 도구로 연결

- **오케스트레이션** — LangChain과 LangGraph를 활용해 질문 의도를 분류하고 후속 처리 경로로 분배하는 기능을 개발했습니다.
- **에이전트 연동** — Google ADK 기반 에이전트를 코드로 작성하고 배포할 수 있도록 구성했습니다. A2A 표준으로 Fabrix에 연결해 이미지 분석·생성, 코드 실행, MCP, 지식 검색 기능을 연계했습니다.
- **검증과 운영** — 프롬프트 및 모델 연동 테스트 기능을 개발하고, Langfuse 기반 모니터링과 개발·검증·운영 환경 배포를 담당했습니다.

---

클라우드 데이터 플랫폼

# SQL 분석 화면부터 서비스 설치·배포까지

| QuickQuery · 2023.01–11 | Data Hub · Data Service Console · 2022.03–12 |
| --- | --- |
| **Trino 기반 대화형 SQL 분석 서비스** | **Hadoop 생태계 기반 데이터 플랫폼** |
| SQL 편집기와 쿼리 실행·결과 조회 화면 개발 | 온프레미스 라이선스 관리와 설치 패키지의 프로비저닝·업데이트·삭제 기능 개발 |
| 개발 환경 구성, 테스트, Samsung Cloud Platform 배포 | Brightics Ops·Flow·Wrangler의 Kubernetes 배포 지원 |

---

삼성전자 DS · SmartFoup · 2017.09–2020.12

# 약 2,000대 장비 연동과 이상 감지

Smart Foup, OHT, 습도 감지 장비 등을 Brightics IoT와 연동하는 프로젝트에서 장비 관리 화면, 이상 감지 로직, 운영 배포를 담당했습니다.

- **시각화** — Angular와 ECharts로 수십만 건의 데이터를 시각화하고, 차트에서 이상 정보를 확인할 수 있도록 구현했습니다.
- **이상 감지** — 슬라이딩 윈도우 방식으로 데이터를 추적하고, 이상 감지 시 DS 시스템에 알림을 전송하도록 구현했습니다.
- **운영** — 개발·검증·운영 환경을 관리하고, 미국 오스틴 사업장의 Brightics IoT 설치를 지원했습니다.

> 장비 데이터 수집 → 슬라이딩 윈도우 감시 → 이상 감지 → DS 시스템 알림

---

<!-- _class: compact -->

Brightics IoT와 초기 프로젝트

# IoT 플랫폼을 개발하고 고객 현장에 적용

| 기간 | 프로젝트 | 담당 업무 |
| --- | --- | --- |
| 2021.02–12 | Brightics IoT 3.0 | 대외 SaaS 오픈, Webpack 번들 최적화, 서울 지하철·부산 EDC 기술 지원 |
| 2016.12–2017.02 | RMS 2.1 | Open API 기반 원격 장비 관리 서비스와 지도 화면 개발 |
| 2016.05–08 | 삼성증권 부정 징후 시스템 | 사내 감사용 Oracle SQL 프로시저와 조회 화면 개발 |
| 2015.01–12 | Brightics IoT 1.5 | MQTT·WebSocket·TCP 장비 연동, Java SDK와 Open API 개발 |
| 2014.08–12 | Brightics IoT 1.0 | Netty 기반 파일 전송·펌웨어 관리 서버 개발, Samba 스토리지 구축 |

---

기술과 연락처

# 기술 스택

| 영역 | 프로젝트에서 사용한 기술 |
| --- | --- |
| 백엔드 | Java, Spring Boot, Netty, Python, FastAPI |
| 클라우드·배포 | Kubernetes, Docker, Helm, Argo CD, Jenkins |
| AI·데이터 | LangChain, LangGraph, Langfuse, Google ADK, A2A, Trino |
| 프런트엔드·시각화 | Angular, Vue, ECharts |

**GitHub** · [github.com/ssang8417](https://github.com/ssang8417)
