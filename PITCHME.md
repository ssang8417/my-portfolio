---
marp: true
size: 16:9
paginate: true
style: |
  @import url('https://jsdelivr.net');

  section {
    font-family: 'Pretendard', 'NanumGothic', sans-serif;
    background: linear-gradient(135deg, #0b1120 0%, #111827 100%);
    color: #f1f5f9;
    padding: 48px 64px;
    font-size: 22px;
    line-height: 1.5;
  }

  /* 1페이지 표지 전용 스타일 */
  section.lead {
    display: flex;
    flex-direction: column;
    justify-content: center;
    background: radial-gradient(circle at top right, #1e293b 0%, #090d16 70%);
  }
  section.lead h1 {
    font-size: 2.6em;
    font-weight: 800;
    background: linear-gradient(90deg, #38bdf8, #818cf8);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    margin-bottom: 10px;
  }

  /* 일반 슬라이드 제목 */
  h2 {
    color: #f8fafc;
    font-size: 1.55em;
    font-weight: 700;
    border-bottom: 2px solid #1e293b;
    padding-bottom: 12px;
    margin-bottom: 20px;
  }
  h2 span.tag {
    font-size: 0.55em;
    background: #0284c7;
    color: #fff;
    padding: 4px 12px;
    border-radius: 20px;
    vertical-align: middle;
    margin-right: 10px;
  }
  h3 {
    color: #38bdf8;
    font-size: 1.05em;
    margin-bottom: 12px;
  }

  /* 인용구 (프로젝트 메타 정보) */
  blockquote {
    background: rgba(30, 41, 59, 0.6);
    border-left: 4px solid #38bdf8;
    padding: 10px 18px;
    margin: 0 0 18px 0;
    border-radius: 0 8px 8px 0;
    font-size: 0.85em;
    color: #cbd5e1;
  }

  /* 2단 그리드 및 카드 박스 */
  .grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 24px;
    margin-top: 10px;
  }
  .card {
    background: rgba(30, 41, 59, 0.75);
    border: 1px solid #334155;
    border-radius: 12px;
    padding: 22px 26px;
    box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.4);
  }
  .card.problem { border-top: 4px solid #f43f5e; }
  .card.solution { border-top: 4px solid #10b981; }
  .card.accent { border-left: 5px solid #38bdf8; }

  /* 기술 스택 배지 */
  .badge {
    display: inline-block;
    background: #1e293b;
    border: 1px solid #38bdf8;
    color: #38bdf8;
    padding: 3px 10px;
    border-radius: 6px;
    font-size: 0.78em;
    font-weight: 600;
    margin: 3px 4px 3px 0;
  }

  /* 성과 비교 테이블 */
  table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 18px;
    font-size: 0.85em;
    background: rgba(15, 23, 42, 0.6);
    border-radius: 10px;
    overflow: hidden;
  }
  th {
    background: #1e293b;
    color: #38bdf8;
    padding: 12px 16px;
    text-align: left;
    font-weight: 700;
  }
  td {
    border-bottom: 1px solid #1e293b;
    padding: 12px 16px;
  }
  .highlight { color: #34d399; font-weight: 700; }

  /* 페이지 번호 스타일 */
  section::after {
    color: #64748b;
    font-size: 0.75em;
  }
---

<!-- _class: lead -->
<!-- 1페이지: 표지 -->
# 홍길동 | Backend Engineer
### 대규모 트래픽 환경에서 안정적인 데이터 파이프라인과 서비스를 설계하는 5년 차 백엔드 개발자

<div class="card accent" style="margin-top: 24px;">
  <strong>Core Competencies</strong><br>
  대용량 트래픽 최적화 &nbsp;·&nbsp; 결제/정산 도메인 &nbsp;·&nbsp; MSA 전환 및 장애 대응
</div>

<br>

- **Email:** hong.dev@example.com
- **GitHub:** https://github.com
- **Tech Blog:** https://velog.io

---

<!-- 2페이지: 경력 요약 및 기술 스택 -->
## <span class="tag">PROFILE</span> Career Summary & Tech Stack

<div class="grid">
  <div class="card">
    <h3>🏢 Work Experience</h3>
    <ul>
      <li><strong>(주)OO테크</strong> <span style="color:#94a3b8; font-size:0.85em;">(2023.03 ~ 현재)</span><br>커머스 플랫폼팀 / 시니어 백엔드 엔지니어</li>
      <li style="margin-top:14px;"><strong>(주)△△소프트</strong> <span style="color:#94a3b8; font-size:0.85em;">(2021.01 ~ 2023.02)</span><br>페이먼츠개발팀 / 백엔드 엔지니어</li>
    </ul>
  </div>
  <div class="card">
    <h3>🛠️ Core Tech Stack</h3>
    <p style="margin-bottom:6px; font-size:0.85em; color:#94a3b8;">Backend & Language</p>
    <div>
      <span class="badge">Java 17</span><span class="badge">Kotlin</span><span class="badge">Spring Boot</span><span class="badge">JPA / QueryDSL</span>
    </div>
    <p style="margin:12px 0 6px 0; font-size:0.85em; color:#94a3b8;">Data & Messaging</p>
    <div>
      <span class="badge">MySQL</span><span class="badge">Redis</span><span class="badge">Apache Kafka</span>
    </div>
    <p style="margin:12px 0 6px 0; font-size:0.85em; color:#94a3b8;">Infra & DevOps</p>
    <div>
      <span class="badge">AWS (EKS, RDS)</span><span class="badge">Docker</span><span class="badge">GitHub Actions</span>
    </div>
  </div>
</div>

---

<!-- 3페이지: 핵심 프로젝트 상세 -->
## <span class="tag">PROJECT 01</span> 선착순 프로모션 대용량 트래픽 처리 아키텍처 개선
> **기간:** 2025.04 ~ 2025.08 &nbsp;|&nbsp; **기여도:** 백엔드 설계 및 구현 100% &nbsp;|&nbsp; **사용 기술:** Spring Boot, Redis, Kafka, MySQL

<div class="grid">
  <div class="card problem">
    <h3 style="color:#fb7185;">🚨 Problem (문제 상황)</h3>
    <ul style="font-size:0.9em;">
      <li>이벤트 오픈 시점 초당 <strong>15,000 TPS</strong> 유입으로 DB 커넥션 풀 고갈</li>
      <li>중복 쿠폰 발급(Race Condition) 및 응답 지연(평균 3.4s) 발생</li>
    </ul>
  </div>
  <div class="card solution">
    <h3 style="color:#34d399;">💡 Solution (기술적 의사결정)</h3>
    <ul style="font-size:0.9em;">
      <li><strong>Redis Lua Script</strong> 기반 원자적 재고 차감으로 락 경합 최소화</li>
      <li><strong>Kafka 비동기 이벤트 발행</strong>으로 DB Write 부하 분산</li>
    </ul>
  </div>
</div>

| 측정 지표 | 개선 전 (Before) | 개선 후 (After) | 비고 |
| :--- | :--- | :--- | :--- |
| **평균 API 응답 속도** | 3,400 ms | <span class="highlight">145 ms</span> | **약 95% 단축** |
| **DB CPU 사용률** | 98% (장애 유발) | <span class="highlight">32%</span> | 안정적 운영 확보 |
| **데이터 정합성 오류** | 0.4% 초과 발급 | <span class="highlight">0% (완벽 제어)</span> | 분산 락 + Lua 적용 |
