---
marp: true
theme: default
size: 16:9
paginate: true
style: |
  @import url('https://jsdelivr.net');
  section {
    font-family: 'Pretendard', sans-serif;
    background-color: #0f172a;
    color: #f8fafc;
    padding: 50px 60px;
  }
  h1 { color: #38bdf8; font-size: 2.2em; margin-bottom: 0.2em; }
  h2 { color: #38bdf8; border-bottom: 2px solid #1e293b; padding-bottom: 10px; }
  h3 { color: #94a3b8; }
  .box {
    background: #1e293b;
    border-left: 5px solid #38bdf8;
    padding: 20px;
    border-radius: 8px;
    margin-top: 15px;
  }
  .grid { display: grid; grid-template-columns: 1fr 1fr; gap: 24px; }
  table { width: 100%; border-collapse: collapse; margin-top: 15px; font-size: 0.9em; }
  th { background: #1e293b; color: #38bdf8; padding: 12px; text-align: left; }
  td { border-bottom: 1px solid #334155; padding: 12px; }
---

<!-- 1페이지: 표지 -->
# 홍길동 | Backend Engineer
### 대규모 트래픽 환경에서 안정적인 데이터 파이프라인과 서비스를 설계하는 5년 차 백엔드 개발자

<div class="box">
  <strong>Core Competencies:</strong> 대용량 트래픽 최적화 · 결제/정산 도메인 · MSA 전환 및 장애 대응
</div>

<br>

- **Email:** hong.dev@example.com
- **GitHub:** https://github.com
- **Tech Blog:** https://velog.io

---

<!-- 2페이지: 경력 요약 및 기술 스택 -->
## Career Summary & Tech Stack

<div class="grid">
  <div>
    <h3>🏢 Work Experience</h3>
    <ul>
      <li><strong>(주)OO테크 (2023.03 ~ 현재)</strong><br>커머스 플랫폼팀 / 시니어 백엔드 엔지니어</li>
      <li><strong>(주)△△소프트 (2021.01 ~ 2023.02)</strong><br>페이먼츠개발팀 / 백엔드 엔지니어</li>
    </ul>
  </div>
  <div>
    <h3>🛠️ Core Tech Stack</h3>
    <ul>
      <li><strong>Language & Framework:</strong> Java 17, Kotlin, Spring Boot, JPA</li>
      <li><strong>Data & Messaging:</strong> MySQL, Redis, Apache Kafka</li>
      <li><strong>Infra & DevOps:</strong> AWS (EKS, RDS), Docker, GitHub Actions</li>
    </ul>
  </div>
</div>

---

<!-- 3페이지: 핵심 프로젝트 상세 -->
## Project 1. 선착순 프로모션 대용량 트래픽 처리 아키텍처 개선
> **기간:** 2025.04 ~ 2025.08 | **기여도:** 백엔드 설계 및 구현 100%

<div class="grid">
  <div class="box">
    <strong>🚨 Problem (문제 상황)</strong>
    <ul>
      <li>이벤트 오픈 시점 초당 15,000 TPS 유입으로 DB 커넥션 풀 고갈</li>
      <li>중복 쿠폰 발급(Race Condition) 및 응답 지연(평균 3.4s) 발생</li>
    </ul>
  </div>
  <div class="box">
    <strong>💡 Solution (기술적 의사결정)</strong>
    <ul>
      <li><strong>Redis Lua Script</strong> 기반 원자적 재고 차감으로 락 경합 최소화</li>
      <li><strong>Kafka 비동기 이벤트 발행</strong>으로 DB Write 부하 분산</li>
    </ul>
  </div>
</div>

| 측정 지표 | 개선 전 (Before) | 개선 후 (After) | 비고 |
| :--- | :--- | :--- | :--- |
| **평균 API 응답 속도** | 3,400 ms | **145 ms** | **약 95% 단축** |
| **DB CPU 사용률** | 98% (장애 유발) | **32%** | 안정적 운영 확보 |
| **데이터 정합성 오류** | 0.4% 초과 발급 | **0% (완벽 제어)** | 분산 락 + Lua 적용 |
