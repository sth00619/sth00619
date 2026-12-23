<div align="center">

<h3><code>song@github ~ $ ./contributions.sh</code></h3>

<img src="./contrib-heatmap.svg" width="860" />

<br><br>

<h3><code>song@github ~ $ whoami</code></h3>

<table>
  <tr>
    <td valign="top"><img src="./avi-ascii.svg" width="370" /></td>
    <td valign="top"><img src="./info-card.svg" width="480" /></td>
  </tr>
</table>

</div>

---

<h3><code>song@github ~ $ cat portfolio.md</code></h3>

### 🔍 WO Series — AI Engineering

> 평가 없이 만든 것은 데모입니다. 모든 프로젝트는 **Eval · Number · Tradeoff** 세 가지를 갖춰야 완료로 인정합니다.

| # | 프로젝트 | 핵심 결과 | 스택 | 상태 |
|---|---|---|---|:---:|
| [WO-01](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-01-retrieval-eval) | 검색 평가 하네스 | Recall@10 **0.8244** · CI regression gate | BM25 · FAISS · pytrec_eval · pytest | ✅ |
| [WO-02](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-02-hybrid-rag) | 하이브리드 RAG | BM25 대비 Recall **+6.69%p** · Faithfulness 0.5667 | RRF · NLI · sentence-transformers | ✅ |
| [WO-03](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-03-semantic-cache) | 시맨틱 캐시 | False-hit **0/9** · 비용 67.5%↓(모델링) | Redis · FAISS · quora-distilbert | ✅ |
| [WO-04](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-04-multi-agent) | 멀티워커 오케스트레이션 | 종료상태 30/30 일치 · 승인 전 지급 0건 | Redis · JSON Schema · pytest | ✅ |
| [WO-05](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-05-injection-guard) | 프롬프트 인젝션 가드레일 | 공격 성공 60→0 · 오탐 2/100 | 정책 라우터 · 출처 추적 · pytest | ✅ |
| [WO-06](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-06-credit-scorecard) | 신용평가 스코어카드 | Gini 0.3045/0.3055 · 재학습신호 0건 | optbinning · LightGBM · SHAP | ✅ |

<details>
<summary>WO-07~25 · 전체 보기</summary>

| # | 프로젝트 | 핵심 결과 | 직군 | 상태 |
|---|---|---|---|:---:|
| [WO-07](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-07-ctr-calibration) | 광고 CTR 캘리브레이션 | Criteo ECE 0.0094→0.0025, Avazu로 독립 검증 | ML Engineer (광고) | ✅ |
| [WO-08](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-08-rtb-bidding) | RTB 입찰 전략 & 예산 페이싱 | 4개 전략 재생 · 관측 지원 범위 내 비교 | ML Engineer (광고) | ✅ |
| [WO-09](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-09-ope-recommender) | 2단 추천 + 반사실 평가 | DR 실측 대비 오차 0.027%p | ML Engineer (추천) | ✅ |
| [WO-10](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-10-uplift-targeting) | 프로모션 업리프트 타기팅 | Qini 6개 정책 비교, 반응 기준선이 우위(차이 95% 구간에 0 포함) | DS (인과추론) | ✅ |
| [WO-11](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-11-dispatch-vrptw) | 배달 배차 OR 시뮬레이터 ⭐ | Solomon gap 0.00\~9.02% · MIP 배치 거리 7.92%↓ | ML/OR DS | ✅ |
| [WO-12](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-12-demand-quantile-forecast) | 수요 분위수 예측 | 누수 없는 28일 직접 예측, 품목 커버리지 86.82% vs 집계 58.33% | DS (예측) | ✅ |
| [WO-13](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-13-fraud-detection) | 실시간 사기탐지 | 시간 분할 PR-AUC 0.5615, 무작위 분할 대비 -22.92%p · 비용 가정 기준 26.07% 절감 | DS · MLE | ✅ |
| [WO-14](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-14-credit-stability) | 신용평가 모델 안정성 | 다중 테이블 조인 ROC-AUC +1.801%p · 평균 PSI +0.000085(모든 피처 0.25 미만) | 금융 DS | ✅ |
| [WO-15](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-15-cohort-retention) | 코호트·리텐션 분석 | 고객 식별자 오류 시 재구매율 0%, 올바른 식별자로 3.00\~3.12% · 다음 달 가중 리텐션 0.483% | 데이터 분석가 | ✅ |
| [WO-16](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-16-text-to-sql-guardrails) | Text-to-SQL 에이전트와 가드레일 | 200문항 표본 EX 28.57%→32.14%(개선 프롬프트+가드레일), 위험 SQL 차단 1/1·공격 10/10, 오탐 0/3 | AI Agent | ✅ |
| [WO-17](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-17-hybrid-search-ltr) | 하이브리드 상품 검색과 LTR | 8,956개 쿼리, 이진 NDCG@10 +0.0155·등급 NDCG@10 +0.0109(두 기준 모두 개선, 크기는 다름) | ML Engineer (검색) | ✅ |
| [WO-18](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-18-llm-gateway) | LLM 게이트웨이 ⭐ | 장애 6/6건 backup 전환(손실 0, 최초 전환 80ms), 타임아웃 시 비용 장부 일치율 33.33%(142/426 micro-USD) | AI 백엔드 | ✅ |
| [WO-19](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-19-model-regression-detection) | 모델 회귀 탐지 | 전체 정확도 고정(83.9025%) 속 세그먼트 회귀 -10.0039%p 탐지, 통계·운영 거짓 양성률 구분(1,000행 표본 운영 0/2,000) | MLOps | ✅ |
| [WO-20](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-20-prompt-ab-platform) | 프롬프트 A/B 테스트 플랫폼 | SQuAD 2.0 전체 11,873문항, 프롬프트 B가 F1 +20.96%p(채점기 수정 전 +35.60%p) · 답변가능 false abstention 0.54%→3.34% | AI Engineer · DS | ✅ |
| [WO-21](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-21-multimodal-document) | 멀티모달 문서 key-value 추출 | FUNSD 공식 149/50 분할, 레이아웃 추가 시 entity-link F1 12.01%→62.50%(+50.49%p), 좌표 규칙 기준선 36.36% | AI Engineer | ✅ |
| [WO-22](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-22-llm-cost-autopilot) | LLM 비용 오토파일럿 | 라우팅 cutoff 0.50: 비용 -51.04%·F1 -12.22%p · 캐시 추가 절감 49.86%이나 held-out precision 90.49%로 99.5% 기준 미달, F1 -4.46%p | AI Engineer · MLOps | ✅ |
| [WO-23](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-23-disclosure-lakehouse) | 공시 레이크하우스 ⭐ | 실제 분기 정정 사례, PIT 조회가 정정 전·후 XBRL과 544/544·542/542 완전 일치, 덮어쓰기 대조군은 과거 값 8건 재현 실패 | 데이터 엔지니어 | ✅ |
| [WO-24](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-24-portfolio-backtest) | 한국 주식 백테스트의 생존 편향 점검 | 월간·10bp: 현재 표본 누적 64.9%(CAGR 10.8%, Sharpe 0.488) vs 상폐 포함 표본 -8.5%(CAGR -1.8%, Sharpe 0.093), 누적 수익률 차이 -73.4%p | 퀀트 리서치 · 금융 DS | ✅ |
| [WO-25](https://github.com/sth00619/Personal-Portfolio/tree/main/projects/wo-25-finetune-vs-rag) | 파인튜닝·RAG·프롬프팅 비교 | GSM8K 공식 test 1,319문항, few-shot 733(55.57%) > RAG 716(54.28%) > zero-shot 702(53.22%) > LoRA 620(47.01%), MMLU 100문항 -2.00%p | AI Engineer (LLM 응용) | ✅ |

⭐ 산업공학 OR · 백엔드 2년 · 금융 API 경험 직결

</details>

**다음**: WO-26 A/B 테스트 검정력·순차검정 · WO-27 설비 예지보전 · WO-28 생산 스케줄링 (착수 전)

---

### 📊 Data Profolio — 데이터 분석·엔지니어링

| # | 프로젝트 | 핵심 스택 | 상태 |
|---|---|---|:---:|
| P1 | 실시간 금융 거래 이상탐지 대시보드 | XGBoost · Airflow · FastAPI · Redis | ⬜ |
| P2 | SaaS 고객 이탈 예측 및 코호트 분석 | LightGBM · SHAP · dbt · Spring Boot | ⬜ |
| P3 | 서울 대중교통 지연 예측 및 경로 최적화 | PostGIS · TimescaleDB · LSTM · Mapbox | ⬜ |
| P4 | K-뷰티 글로벌 트렌드 분석 및 수요 예측 | pytrends · ES · Prophet | ⬜ |
| P5 | 서울 상권 분석 및 점포 입지 추천 | H3 · PostGIS · Deck.gl · LightGBM | ⬜ |
| P6 | 글로벌 지역·산업 인텔리전스 플랫폼 | Mapbox Globe · Deck.gl · PostGIS | ⬜ |
| P7M | 이커머스 그로스 마케팅 성과 분석 | GA4 · RFM · ROAS · FastAPI | ⬜ |
| P7P | SaaS 프로덕트 분석 및 기능 개선 | Aha Moment · RICE · dbt | ⬜ |

---

### 📚 학습 트랙

| 트랙 | 내용 | 진행 |
|---|---|---|
| **B · 금융·수학** | 확률통계 (MIT 6.041SC · Stat110 · CS109) · 선형대수 (MIT 18.06→18.065) · DS/ML (ISLP→CS229) | 확률통계 §1\~3 샘플 |
| **C · 에이전트·Harness** | ReAct · 워크플로 5패턴 · CoALA 메모리 · MCP · SWE-bench · τ-bench | 목차 작성 |
| **D · SQL·DB** | CMU 15-445 · PostgreSQL Exercises · DataLemur · 차원 모델링 (Kimball) · dbt | 시작 전 |

---

### 🔗 Links

[![Notion Portfolio Hub](https://img.shields.io/badge/Notion-Portfolio_Hub-black?style=flat-square&logo=notion&logoColor=white)](https://app.notion.com/p/3df76d2e4c1c80b1b168db16c30a457d)
[![Personal Portfolio Repo](https://img.shields.io/badge/GitHub-Personal--Portfolio-181717?style=flat-square&logo=github)](https://github.com/sth00619/Personal-Portfolio)
[![Portfolio Site](https://img.shields.io/badge/Site-sth00619.github.io-0078D4?style=flat-square&logo=githubpages)](https://sth00619.github.io/Personal-Portfolio/)
