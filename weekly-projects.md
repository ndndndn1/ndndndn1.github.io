# 주간 모듈 프로젝트 운영

목적: AI·데이터·제조 산업공학·반도체공정 채용 변화에서 실제 제안 가치가 있는 프로젝트를 매주 하나 구현합니다.
문맥: 2026-10-09 경력 프로젝트 요청. 코드와 검증 결과는 각 private 저장소, 이곳은 프로젝트 index만 관리합니다.

## 상태와 일정
토요일 오전(한국시간): 출처·전주 결과 점검, 프로젝트 선정, 계획·프로토타입.
일요일~목요일: 개선·검증. 금요일: 제안서·재현법·한계 작성.
2시간/일은 초기 운영 가정이며 다음 선정 때 실제 사용시간으로 조정합니다.
전주 결과: fab-datahub-reconciliation (2026-12-26~2027-01-01) **blocked_week_plan_incomplete** — 테스트 17개 재통과; 양쪽 동시 누락 재현, 독립 평가·실측·제안 증거 미확인.
이번 주 확정: fab-ingress-coverage (2027-01-02~01-08, 14시간) **prototype / delivery blocked** — 수신 원장으로 공통 누락 탐지; 14개 작성자 테스트·CLI/REST/MCP stdio 일치.

## 선정
- 목표: 연말까지 안정적 일자리 확보를 돕는 구현·검증·현장 제안 증거.
- 우선: 반도체 DX/데이터 → MES/AI/AX → 직원 200명 이상 비반도체 데이터/DX/AX. 연구·계약직 제외.
- 영어 요구 없음 또는 토익스피킹 110 이하 조건을 확인하고 미확인은 구분. KTX 대도시 선호.
- 공식 기업 JD와 산업협회·개발 커뮤니티 자료를 우선, 날짜·유효 여부·중복 공고를 점검.
- 기대 성과 × 성공가능성 × 정보가치 ÷ 시간·비용으로 비교. 수치는 판단 추정과 근거를 함께 표시.
- 1주 평가가 불가능하거나 기존 기능과 중복되는 후보는 제외. 학위·관련 경력 요건을 프로젝트로 충족한 것으로 바꾸지 않음.

## 공통 계약
project.json: 목적·문맥, 결정형/비결정형, 입력·출력/근거 schema version, CLI/REST/MCP, 데이터 구분, 기준 방식, 판정 기준, 한계.
결정형: 계산·검사·측정·재현. 비결정형: 문제 선택·가설·해석·문장; 근거 ID 연결 및 사람 검토.
코드는 신규 private repo에 관리. index에는 목적·문맥 2줄 이내와 정확한 상태를 기록.
상태: candidate → prototype → improving → validated → proposal-ready. 도구·데이터·평가 막힘은 blocked.

## 최초 후보
1. process-data-trust-gate: 단위·중복·시간 역전·lot 누수 검사.
2. wafer-holdout-evaluator: 공정 예측의 held-out 평가와 불확실성.
3. mes-event-replay-auditor: 이벤트 재생과 장애 근거.
4. fab-dispatch-replay: 생산 배차의 cycle time·throughput 비교.
5. process-evidence-assistant: 근거 기반 기술 질의와 abstention 평가.
2~5는 다음 주 재선정 대상이며 실행 확정 아님.

## 완료 판정
첫 주: 독립 failure corpus, 중요 오류 검출 100%, 정상 오탐 ≤5%, 동일 입력 CLI/REST/MCP 일치, 실제 반복 업무 중앙 소요시간 ≥30% 단축과 정확성 유지.
목표값은 향후 판정 기준이며 달성 수치가 아님. 실측·독립 검증이 없으면 합성 데모로 표시.
외부인에게 자동 메시지/제안서 전송하지 않음.

## 근거
- [제조 AI 데이터·운영 역할](https://jobs.ams-osram.com/en/job/Premstaetten-Data-Scientist-_-AI-Engineer-d_m_w/24142)
- [서울 Applied AI Engineer](https://openai.com/careers/applied-ai-engineer-seoul-south-korea/)
- [Lam Korea process role](https://opportunities.lamresearch.com/job/Yongin-Process-Engineer-3-KR-Y/1436087000/)
- [Agent engineering 조사](https://www.langchain.com/state-of-agent-engineering)
- [MCP 중립 거버넌스](https://blog.modelcontextprotocol.io/posts/2025-12-09-mcp-joins-agentic-ai-foundation/)
2026-10-09 조회. 일부 자료는 이전 변화의 baseline이며 이번 주 신규 발표로 간주하지 않음. 초기 방향성 조사이고 시장 전체 성장률 추정 아님.

## 2026-10-10 선정 기록

공정 단위·lot 분리 검사를 기존 flow 요청 계약에 연결하는 모듈을 확정했습니다.
이전 준비물의 검증 부족을 해결하는 목적이며 새 대시보드·일반 ETL·이벤트 재생 구현은 추가하지 않습니다.

- 전주 완료 프로젝트는 없음: 10/9 사전 준비의 합성 테스트 12개 통과를 재확인. 현재 22개 테스트와 개발용 합성 20사례 일치; 독립 검증·실제 업무시간은 미측정.
- 판단 추정 점수: 성과 4 × 구현 성공가능성 .85 × 정보가치 5 ÷ 14시간 = 1.21. 취업 성공확률이나 시장 통계가 아님.
- 공식 [Data Architect](https://careers.sk-materials.com/apply/jobView/381384347)는 정규직·10/18 23:59 KST 마감, 관련 경력 7년 이상 필수여서 지원 추천 제외. 영어 점수는 확인 필요.
- [MCP 2026-07-28](https://blog.modelcontextprotocol.io/posts/2026-07-28/)은 이전 조사에서 빠진 호환성 기준. 현재 프로토타입은 legacy 2025-11-25 stdio이며 최신 규격 적합성은 미구현·미검증.
- 10/9~10/10 신규 발표로 확인된 시장 변화는 없음. 이번 추가 근거는 이전 발표·공고의 신규 발견 및 기록 보정.
- 계획: 10/10 프로토타입 → 10/11 독립 라벨 → 10/12 CSV 계약 → 10/13 고정 holdout → 10/14 외부 client 연동 → 10/15 실측 → 10/16 제안서. 각 2시간.
- 저장소 생성/push 미완료: 플러그인에는 생성 도구가 없고 승인된 브라우저는 로그아웃 상태. 코드 저장소 생성 완료로 표시하지 않음.

## 2026-10-10 추가 확인

- 공식 [SK AX MES·Agent 공고 R261676](https://www.skcareers.com/Recruit/Detail/R261676)는 정규직 구축/운영/최적화 직무이나 **2026-09-14 23:59 마감 / Application closed**입니다. 검색에 노출되어도 현재 지원 후보로 집계하지 않습니다. 과거 수요 근거로만 사용합니다. 제조 분야 PM/PL/AA 경험과 해당 분야 경력 3년 이상이 필요하며 외국어는 우대, 점수 기준은 확인 필요입니다.
- 기존 flow-data-processing의 /v1/run 계약과 event-stream-reliability의 재처리·DLQ 기능을 재확인했습니다. 선정 모듈을 유지하고 일반 ETL 및 replay를 중복 구현하지 않습니다.
- 연결 계정 ndndndn1 확인, 선택 프로젝트 저장소 조회는 404 및 접근 가능한 목록에 없음. 브라우저 /new는 로그인으로 이동했습니다. 새 저장소 생성·코드 push는 미완료이며 자동 생성 도구 또는 인증된 브라우저 세션이 필요합니다. 독립 검증 준비와 주간 판단 자체는 계속 가능합니다.
- 현재 코드의 공학 테스트 22개 재실행 통과. 개발용 합성 20사례를 독립 holdout 성과로 표시하지 않습니다. 이번 확인으로 프로젝트 선정 또는 14시간 계획은 바뀌지 않습니다.

## 2026-10-11 상태

목적: 공정 데이터 오류·분할 누수를 분석 전에 결정형으로 차단합니다.
문맥: 제조 데이터·AI 연동 직무용 7일 검증 프로젝트이며 비결정형 원인 가설은 별도 사람 검토 대상으로 둡니다.
상태: **blocked** — 합성 오류 24건 blind review packet과 27개 회귀 테스트는 준비됐으나, 독립 검토와 private 저장소 생성·push가 완료되지 않았습니다.

## 2026-10-12 상태

목적: 공정 데이터 오류·분할 누수를 분석 전에 결정형으로 차단합니다.
문맥: 제조 데이터·AI 연동 직무용 7일 검증 프로젝트이며 승인된 실측 CSV와 private 저장소가 없어 현재 상태는 **blocked**입니다.

## 2026-10-13 상태

목적: 공정 데이터 오류·분할 누수를 분석 전에 결정형으로 차단합니다.
문맥: 제조 데이터·AI 연동 직무용 7일 검증 프로젝트이며 독립 holdout과 private 저장소가 없어 상태는 **blocked**입니다.

## 2026-10-14 상태

목적: 공정 데이터 오류·분할 누수를 분석 전에 결정형으로 차단합니다.
문맥: 제조 데이터·AI 연동 직무용 7일 검증 프로젝트이며 상태는 **blocked** — 독립 평가·실측 성과·private 코드 전달 미완료입니다.

## 2026-10-15 상태

목적: 공정 데이터 오류·분할 누수를 분석 전에 결정형으로 차단합니다.
문맥: 제조 데이터·AI 연동 직무용 7일 검증 프로젝트이며 상태는 **blocked** — 독립 평가·실측 업무시간·private 코드 전달 미완료입니다.

## 2026-10-16 상태

목적: 공정 데이터 오류·분할 누수를 분석 전에 결정형으로 차단합니다.
문맥: 제조 데이터·AI 연동 직무용 7일 검증 프로젝트이며 상태는 **blocked** — 제안서 초안 작성, 독립 평가·실측 비교·private 코드 전달 미완료입니다.


## 2026-10-17 선정 기록

목적: 공정 예측의 시간순 분할·누수·불균형 지표 평가를 CLI·REST·MCP에서 재사용합니다.
문맥: 전주 현장 pilot은 외부 증거 부재로 보존하고, 공개 SECOM 역사 데이터로 검증 가능한 후속 모듈을 선정합니다.

- 전주 53개 회귀 테스트를 재실행해 통과했습니다. 합성 104건 일치는 10/16 기록이며, 독립 라벨·실측 0쌍 상태는 변하지 않았습니다. 전주를 완료로 변경하지 않습니다.
- 기존 flow-model-core의 실제 runtime(가중합/boolean assurance)과 MES·recipe detector·공정 index를 검토했습니다. 일반 ETL·replay·detector는 추가 구현하지 않습니다.
- 선정 판단값: 영향4 × 로컬 benchmark 완성가능성.80 × 정보가치5 ÷14h = 1.143. 전주 현장 pilot은 외부 증거 미확보로 .10을 적용해 .143입니다. 취업 확률·시장 통계가 아니며 private 전달은 별도 blocked gate입니다.
- 첫날 prototype: 결정형 시간분할/ID·group·정확 feature hash 누수 감사/이진 지표. 비결정형 대표성·인과 해석·제안 판단은 별도 사람 검토입니다.
- 공개 UCI SECOM 1,567행을 날짜 기준 820/367/380행으로 분리했습니다. 동일 날짜·정확 feature hash의 분할 교차 없음. 원본은 590 numeric columns이며 웹 설명 591과 다릅니다. lot 정보 부재로 lot 독립성은 unverified입니다.
- 20개 테스트, tied-score 100사례 sklearn 계산 oracle, 공개 1,567행 metadata에 대한 CLI·REST·legacy MCP complete-response parity 통과. 모델 학습·test 성능 계산·현장 효과 측정은 아직 없습니다. MCP 2025-11-25 minimal prototype, 최신 규격·외부 named client는 미검증입니다.
- 7일 각2h: 10/17 분할·prototype →18 train-only Dummy/LR baseline →19 leakage sentinel →20 validation 설정 freeze →21 temporal test1회 →22 client/오류복구 →23 방법 제안서. 자동 개선 예약을 재개하거나 새로 만들지는 않았습니다.
- 기준: 모든 행 보존, 분할 누수 차단, train-only preprocessing, metric oracle 오차≤1e-12, 인터페이스 일치, baseline 대비 AP/recall/FPR/분모 보고. 모델이 baseline보다 나빠도 결과를 보존하고 배포를 거절합니다. 공개 benchmark를 새 fab 검증이나 업무시간 단축으로 부르지 않습니다.
- 새 산업 근거: [SEMI 10/13 전망](https://www.semi.org/en/semi-press-release/global-300mm-fab-equipment-spending-to-reach-227-billion-in-2029-as-buildout-accelerates-semi-projects)은 2026 300mm 장비지출 $149B(+31%)를 전망하며, 채용 증가 실측은 아닙니다. [LangChain 10/15 평가 지침](https://www.langchain.com/blog/common-questions-about-agent-evals)은 code evaluator·baseline·최종 상태 평가를 구체화합니다.
- 새 채용 확인대상: [삼성SDI AX/PI 포함 공고](https://www.samsungcareers.com/hr/)가 공식 검색 결과에 10/14~10/23로 나타나나 상세 고용형태·경력·영어·마감시각은 확인 필요입니다. 정규직 추천으로 확정하지 않았습니다. SK AX R261987은 계약직이라 제외, SAP ERP R262067은 11/17 23:59 정규직이나 SAP 경력 적합성 미확인입니다. SK머티리얼즈7년 요건·마감 MES 제외 판단은 유지합니다. 영어 미기재를 요구 없음으로 처리하지 않습니다.
- 전달: 연결 계정 ndndndn1 확인. 새 저장소 생성 tool 부재와 기존 승인 거부를 stop condition으로 유지했습니다. 새 private repo 생성·code push는 하지 않았으며 기존 public projects.json 전체 교체도 재시도하지 않았습니다. 이 문서가 최신 상태이고 projects.json은 stale입니다.


## 2026-10-31 선정 기록

목적: 반도체/제조 데이터 계약의 두 버전을 비교해 파괴적 변경을 배포 전에 차단하고 영향 소비자를 특정합니다.
문맥: 전주 단일-version ontology 구조 검증과 기존 flow-lineage 영향 조회 사이의 공백을 채우며, 추출·lineage 저장·일반 drift 검출은 재구현하지 않습니다.

- 전주 결과 우선 확인: [process-ontology-quality-gate](https://github.com/ndndndn1/process-ontology-quality-gate)는 10/24 이후 추가 commit이 없고 project.json도 독립 mapping review·실제 timing 미완료를 명시합니다. 완료/validated로 승격하지 않습니다.
- 자산 점검: flow-lineage는 immutable schema reference와 impact 조회, flow-semantic은 upstream 추출, 전주 gate는 단일 graph conformance를 담당합니다. 전체 계정 code search에서 ontology diff·breaking contract 판정 구현은 발견되지 않았습니다.
- 선정 판단값(추정): 영향4 × 성공가능성.90 × 정보가치5 ÷14시간 = **1.286**. Text2SQL evaluator는 5×.55×5÷14=.982, MES incident evidence module은 4×.75×4÷14=.857입니다. 취업 확률이나 시장 통계가 아닙니다.
- 첫날 prototype: entity/field/type/requiredness/relation/cardinality/unit/version 변경, declared consumer 영향, canonical hash와 sorted issue를 결정형으로 판정합니다. 계약 scope·undeclared consumer·semantic truth·deployment approval는 비결정형 사람 판단입니다.
- 계약: CLI `process-contract-change --input FILE_OR_DASH`; REST `POST /v1/compare`, `GET /healthz`; MCP 2026-07-28 stateless stdio JSON-RPC `compare_process_contracts` 및 `server/discover`.
- 검증: 작성자 fixture 16개 unit/contract 테스트, 실제 CLI, live REST health/compare, MCP discover를 통과했습니다. 예제 파괴 변경 4건을 mes-lot-ingest 영향으로 block했습니다. 독립 정확도 또는 업무시간 개선 증거는 아닙니다.
- 7일 각2h: 10/31 prototype → 11/1 독립 30-change corpus → 11/2 alias/deprecation policy → 11/3 flow-lineage schema ref 연결·freeze → 11/4 one-time 20-case holdout → 11/5 named MCP client·오류복구 → 11/6 5쌍 시간측정·제안서.
- 승격 기준: critical breaking recall 100%, reviewed compatible false block 0, 동일 입력 hash/order 재현, CLI/REST/MCP structured parity, fail-open 0, manual 대비 중앙 검토시간 30% 이상 단축 및 정확성 유지. 실패 결과도 보존하고 release를 거절합니다.
- 채용 변화: [SK AX AI Data 엔지니어 R261937](https://www.skcareers.com/Recruit/Detail/R261937)는 정규직·11/20 23:59까지 지원 가능하며 ontology/knowledge graph/data quality 평가 기준과 직접 정렬됩니다. [제조 AI/DT R262159](https://www.skcareers.com/Recruit/Detail/R262159)는 정규직·11/24 23:59까지입니다. 두 공고 모두 외국어는 우대이지 필수가 아니나 TOEIC Speaking 점수 기준은 미기재라 **확인 필요**입니다.
- 제외/종료: 삼성SDI AX/PI는 10/23, SK AI Application R261994는 10/26 종료. 10/21 신규 AX/AI PM/PL R262275와 Application 운영 R262274, 10/20 스마트팩토리 공고는 계약직이라 제외합니다.
- 산업·커뮤니티 변화: SEMI 공식 newsroom은 10/26~28 Japan 50주년/TechLeadersARENA, Europa의 advanced packaging·fab management·AI-era 의제를 새로 게시했습니다. 이는 채용 증가 실측이 아니라 방향성 신호입니다. MCP 최신 안정판은 여전히 2026-07-28이고 이번 주 신규 규격은 없습니다.
- 전달: private [process-contract-change-gate](https://github.com/ndndndn1/process-contract-change-gate) 생성·code push·visibility 재확인 완료. 외부인에게 메시지를 보내지 않았습니다.


## 2026-11-07 선정 기록

목적: 제조 데이터 파이프라인의 artifact·contract·lineage·quality·SLO·rollback 증거를 GitOps 승격 전에 결정형으로 검증합니다.
문맥: 반도체/제조 AI-ready 데이터 플랫폼 직무를 겨냥하되 기존 ETL·관측·lineage·replay·contract 모듈은 재구현하지 않고 그 출력 증거만 조합합니다.

- 전주 검증 우선 확인: [process-contract-change-gate](https://github.com/ndndndn1/process-contract-change-gate)는 2026-10-31 KST 이후 추가 commit이 없고 project.json의 독립 corpus·named MCP client·실제 timing도 여전히 pending입니다. private 전달과 첫날 구현은 완료했지만 2~7일차와 제안서는 미완료이므로 **prototype**을 유지합니다.
- 자산 점검: flow-data-processing은 ETL/quality 실행, flow-observability는 anomaly/KPI, flow-lineage는 OpenLineage 저장·영향 그래프, event-stream-reliability는 retry/DLQ/replay, 전주 모듈은 contract compatibility를 담당합니다. 이번 모듈은 이 결과들의 release evidence만 확인해 중복 구현을 피합니다.
- 선정 점수(판단 추정): manufacturing data release gate 5×.90×5÷14h=**1.607**; AI-ready profiler 4×.85×4÷14=.971; Kubernetes capacity checker 4×.70×4÷14=.800. 취업확률이나 시장통계가 아닙니다.
- 결정형 핵심: canonical JSON/hash, embedded evidence tamper, immutable image/SBOM, contract allow, connected lineage, quality count/status, freshness/error-rate, tested rollback, stable finding order, fail-closed allow/block.
- 비결정형 판단: threshold owner, 증거가 실제 production을 대표하는지, risk exception, 배포 승인, 제안서 문맥. 기술적 `allow`는 배포 승인이 아닙니다.
- 계약: CLI `manufacturing-release-gate --input FILE_OR_DASH`; REST `POST /v1/evaluate`, `GET /healthz`; MCP 2026-07-28 stateless stdio JSON-RPC `evaluate_manufacturing_data_release`. 세 인터페이스는 동일 decision/hash/finding envelope를 반환합니다.
- 첫날 검증: 작성자 fixture 21개 unit/contract 테스트, 실제 CLI, live REST health/evaluate, MCP discovery·structured parity를 통과했습니다. 정상 fixture는 `allow`, 증거 6개, findings 0으로 일치했습니다. 독립 정확도·registry/cluster/CI truth·현장 효과 증거는 아닙니다.
- 7일 각2h: 11/07 schema/core/interfaces → 11/08 구현 결과를 보기 전 독립 30 bundle 명세 → 11/09 file/OCI resolver·tamper corpus → 11/10 contract/OpenLineage/quality/SLO 연결·policy freeze → 11/11 20-case holdout 1회 → 11/12 GitOps dry-run·named MCP client·오류복구 → 11/13 5쌍 manual 대비·제안서.
- 승격 기준: seeded critical recall 100%, reviewed compliant false block 0, byte mutation hash 변화 100%, producer/schema 누락·timeout·interface mismatch fail-open 0, CLI/REST/MCP parity, manual 대비 중앙 검토시간 30% 이상 단축과 정확성 유지. 실패 결과도 보존합니다.
- 신규 최우선 채용: [SK AX R262415](https://www.skcareers.com/Recruit/Detail/R262415)은 11/4 게시·12/25 23:59 마감인 정규직 Manufacturing AI/Data Engineer·DevOps(k8s)입니다. 제조 대용량 pipeline, AI-ready platform, GitOps, governance/metadata/data quality와 직접 정렬되며 관련 경력 3년 이상입니다. 외국어는 우대이고 TOEIC Speaking 점수는 미기재라 **확인 필요**입니다.
- 추가 유효 채용: [SK AX R262266](https://www.skcareers.com/Recruit/Detail/R262266)은 정규직 반도체 Cloud/AI Platform 개발·운영, 11/30 23:59 마감, 관련 경력 4년 이상입니다. 외국어는 우대이고 점수 기준은 **확인 필요**입니다. 삼성물산 건설 AI 서비스 개발/Data Engineer는 11/4~16 신규 노출됐으나 목록만으로 고용형태·영어요건을 확인하지 못해 상위 추천으로 확정하지 않았습니다.
- 산업·커뮤니티 변화: [SEMI](https://www.semi.org/en/semi-press-release/global-silicon-wafer-shipments-increase-13.4-percent-year-over-year-in-q3-2026-semi-reports)는 11/4 Q3 2026 세계 silicon wafer shipment가 전년동기 대비 13.4% 증가했다고 발표했습니다. 채용 실측은 아닙니다. [OpenLineage 1.55.0](https://openlineage.io/docs/releases/1-55-0/)은 dbt Core v2 live OTel과 `unique_id` job naming 변경 등을 포함했고, [MCP .mcpb](https://blog.modelcontextprotocol.io/posts/2026-11-03-mcpb-bundles/)는 11/3 portable bundle 채택을 알렸습니다.
- 전달: private [manufacturing-data-release-gate](https://github.com/ndndndn1/manufacturing-data-release-gate)에 12개 파일을 push하고 visibility=private·admin 권한·commit `64d8533`을 재확인했습니다. 외부인에게 메시지를 보내지 않았습니다.


## 2026-11-14 선정 기록

목적: 분산 AI workload가 tenant quota·GPU model·interconnect·topology·gang·reserved headroom을 동시에 만족할 때만 결정형 dry-run admission을 허용합니다.
문맥: 반도체/제조 AI Studio 운영 직무용 모듈이며 Kubernetes/Kueue·관측·지난주 release-evidence gate를 대체하지 않고 frozen snapshot의 사전 감사 증거만 만듭니다.

- 전주 검증 우선 확인: [manufacturing-data-release-gate](https://github.com/ndndndn1/manufacturing-data-release-gate)는 11/07 첫날 commit 이후 추가 commit이 없습니다. project.json의 독립 corpus·live GitOps·named MCP client·실제 timing도 pending이므로 private 전달은 완료했지만 2~7일차와 제안서는 미완료, **prototype_week_plan_incomplete**로 유지합니다.
- 자산 점검: flow-observability는 metric/anomaly/KPI, 지난주 gate는 artifact·contract·lineage·quality·SLO·rollback 증거를 담당합니다. 계정 code search에서 GPU quota·topology·gang·headroom admission 구현은 찾지 못해 새 모듈로 분리했습니다.
- 선정 점수(판단 추정): GPU topology admission auditor 5×.90×5÷14h=**1.607**; MLOps error-budget change planner 5×.80×4÷14=1.143; engineering simulator result verifier 4×.75×5÷14=1.071. 취업확률·시장통계가 아닙니다.
- 결정형 핵심: schema/topology label, tenant quota, homogeneous replica slot, GPU model·interconnect rank, full-gang domain capacity, post-placement free-GPU ratio, stable domain/assignment, canonical hash와 sorted fail-closed findings.
- 비결정형 판단: snapshot의 최신성·권위, interconnect/headroom threshold owner, 실제 training throughput 대표성, risk exception·production admission·제안 문맥. 기술적 `allow`는 실제 admission 승인이 아닙니다.
- 계약: CLI `gpu-topology-admission --input FILE_OR_DASH`; REST `POST /v1/admission-audit`, `GET /healthz`; MCP 2026-07-28 stateless stdio JSON-RPC `audit_gpu_topology_admission`. 동일 decision/hash/domain/assignment/headroom/finding envelope를 반환합니다.
- 첫날 검증: 작성자 fixture 25개 unit/contract 테스트, 실제 CLI, live REST health/audit, MCP discovery·structured parity를 통과했습니다. 예제는 H100 8개를 `rack:z1/r1`에 배치해 잔여 12.5%, findings 0으로 `allow`했습니다. 독립 정확도·live scheduler·cluster truth·throughput 증거는 아닙니다.
- 7일 각2h: 11/14 schema/core/interfaces → 11/15 구현 결과를 보기 전 독립 30 snapshot 명세 → 11/16 Kubernetes Node/ResourceQuota/Workload export adapter → 11/17 Kueue dry-run oracle·policy/corpus hash freeze → 11/18 20-case holdout 1회 → 11/19 named MCP client·오류복구·MIG/DRA unsupported fail-closed → 11/20 5쌍 manual 대비·제안서.
- 승격 기준: quota/model/interconnect/topology/gang/headroom critical recall 100%, reviewed feasible false block 0, hash/domain/assignment/order 재현, CLI/REST/MCP parity, fixed holdout의 Kueue/scheduler dry-run 일치, manual 대비 중앙 검토시간 30% 이상 단축과 정확성 유지. 실패 결과도 보존합니다.
- 신규 최우선 채용: [SK AX R262457](https://www.skcareers.com/Recruit/Detail/R262457)은 11/10 게시·12/31 23:59 마감인 정규직 제조 AI Studio 개발/운영 PL입니다. Kubernetes, MLOps, GPU utilization/cost, capacity, SLO/SLA, rollback·monitoring을 명시하며 관련 경력 5년 이상입니다. 공고에 영어 점수는 보이지 않지만 공통 지원서 기준은 **확인 필요**입니다.
- 제조 데이터 차순위: [삼성전자 DX no.23440](https://www.samsungcareers.com/hr/?no=23440)은 11/11~23 정규직 생산기술연구소 Data 플랫폼 및 분석입니다. 제조 DataLake·AI-ready pipeline·ontology·governance·metadata·quality·lineage, 관련 경력 4년 이상을 요구합니다. 영어 기준은 **확인 필요**입니다.
- 비반도체 후순위: [삼성화재 no.23492](https://www.samsungcareers.com/hr/?no=23492)는 11/13~23 정규직 AI Data Engineer·AI Platform Engineer로 4년 이상 경력을 요구합니다. 영어 기준은 **확인 필요**이며 제조/반도체 공고 뒤에 둡니다. 연구직·계약직과 Micron 영어 필수 신입 인터뷰는 제외했습니다.
- 산업·커뮤니티 변화: [CNCF AI scheduling guidance](https://www.cncf.io/reports/solutions-and-practical-guidance-for-ai-workload-sheduling/)가 11/09 공개됐고, [gang/topology placement](https://www.cncf.io/blog/2026/11/12/gang-scheduling-and-topology-aware-placement-for-ai-training-in-kubernetes/) 글은 11/12 일반 pod-by-pod scheduler의 동시 배치·inter-GPU topology 공백을 구체화했습니다. [MCP release cycle](https://blog.modelcontextprotocol.io/posts/mcp-release-cycle/)은 11/11 예측 가능한 freeze/release 절차를 발표했으나 message/version negotiation 변경은 없어 2026-07-28 계약을 유지합니다. [Synopsys Agentic AI](https://www.synopsys.com/blogs/chip-design/agentic-ai-should-fit-the-way-you-engineer.html)는 11/09 engineering workflow 정렬을 강조한 방향성 신호이며 채용 증거가 아닙니다.
- 전달: private [gpu-topology-admission-auditor](https://github.com/ndndndn1/gpu-topology-admission-auditor)에 12개 파일을 push하고 visibility=private·admin 권한·commit `129967c`을 재확인했습니다. 외부인에게 메시지를 보내지 않았습니다.


## 2026-11-21 선정 기록

목적: 기록된 AI agent baseline/candidate trace를 재실행 없이 비교해 tool provenance·argument schema·outcome·budget 회귀를 배포 전에 차단합니다.
문맥: MES/AI/AX 운영 agent 평가 증거를 만들되 기존 agent 실행기·도메인 evaluator·observability 저장소는 재구현하지 않습니다.

- 전주 검증 우선 확인: private gpu-topology-admission-auditor의 원격 commit은 11/14 첫날 `129967c` 이후 추가되지 않았고 project.json의 독립 scheduler corpus·live Kueue·named MCP client·timing도 pending입니다. 첫날 prototype은 보존하지만 2~7일 개선·검증과 제안서가 없어 **prototype_week_plan_incomplete**입니다.
- 자산 점검: 계정 전체 code search에서 `aitop10026/reasoning_eval/audit_semantic.py`의 repo-specific 기록 trace 감사기를 확인했습니다. evaluator 자료를 agent 입력과 분리하는 경계는 재사용하되, 이번 모듈은 generic baseline/candidate pairing·tool call/result correlation·schema/budget regression과 인터페이스 parity만 담당합니다. trace 수집·agent 재실행·LLM judge·자연어 품질 판정은 구현하지 않습니다.
- 선정 점수(판단 추정): agent trace regression gate 5×.90×5÷14h=**1.607**; simulator-result verifier 4×.75×5÷14=1.071; manufacturing MDM drift gate 4×.80×4÷14=.914. 취업확률·시장통계가 아닙니다. simulator는 live 연동 부재, MDM은 이번 신규 공고가 계약직이며 기존 contract/data-quality 자산과 겹쳐 후순위입니다.
- 결정형 핵심: canonical JSON/hash, case 짝, event 순서·terminal final, tool_call/result ID와 result digest, declared argument type, expected outcome, call/latency/cost budget, baseline 대비 신규 finding, stable finding order와 fail-closed 판정.
- 비결정형 판단: production sample 대표성, expected outcome/tool schema의 semantic truth, threshold와 risk exception, 배포 승인, 제안서 문맥. 기술적 `allow`는 배포 승인이 아닙니다.
- 작성 문맥·목적: 반도체/MES 운영 agent의 관찰 trace를 실제 실행 없이 release evidence로 재사용해 조용한 semantic/tool 회귀를 드러내는 취업 제안용 모듈입니다. 도메인별 정답과 현장 대표성은 담당자 검토로 남깁니다.
- 계약: CLI `agent-trace-regression --input FILE_OR_DASH`; REST `POST /v1/compare`, `GET /healthz`; MCP 2026-07-28 stateless stdio `compare_agent_traces` 및 `server/discover`. 세 인터페이스는 같은 decision/hash/case/finding envelope를 반환합니다.
- 첫날 검증: 작성자 테스트 30개, 실제 CLI allow/1 pair/0 finding, live REST health·compare와 CLI structured parity, MCP discovery·structuredContent parity를 통과했습니다. 독립 정확도·live MLflow/OTel export·업무시간 효과 증거는 아닙니다.
- 7일 각2h: 11/21 schema/core/interfaces → 11/22 결과를 보기 전 독립 30 paired trace 명세 → 11/23 MLflow/OTel JSONL adapter → 11/24 corpus/policy hash freeze → 11/25 20-case holdout 1회 → 11/26 named MCP client·malformed/timeout/retry → 11/27 5쌍 manual 대비·제안서.
- 승격 기준: critical seeded regression recall 100%, reviewed normal false block 0, 누락 correlation/provenance·transport timeout fail-open 0, hash/order 재현, CLI/REST/MCP parity, manual 대비 중앙 검토시간 30% 이상 단축 및 정확성 유지. 실패 결과도 보존합니다.
- 채용 변화: 11/14 이후 새로 확인된 [SK AX 제조 MDM·SAP MDG·Agentic AI R262445](https://www.skcareers.com/Recruit/Detail/R262445)는 반도체 제조 데이터 수요와 직접 정렬되지만 계약직이라 제외합니다. 글로벌 어학은 우대이며 TOEIC Speaking 수치는 미기재라 확인 필요입니다. Micron Korea 신규/경력 interview 공고는 영어를 요구하고 DX/data 우선순위가 아니어서 제외합니다. 전주부터 열려 있던 삼성전자 DX Data Platform & Analytics는 정규직이나 신규 변화가 아니며 영어 점수는 확인 필요입니다.
- 산업·커뮤니티 변화: [MLflow 11/14 production trace 평가](https://mlflow.org/articles/evaluate-ai-agent-production-traces/)는 trace를 재실행 없이 scoring하고 실패를 test case로 전환하는 절차를 제시했고, [11/18 evaluation vs observability](https://mlflow.org/articles/ai-agent-evaluation-vs-observability/)는 기록과 판정을 분리했습니다. [SEMI 11/17 NextSEMI hackathon 결과](https://www.semi.org/en/news-media-press/newsroom)는 커뮤니티 신호일 뿐 채용·생산 효과 증거가 아닙니다. 이번 주 MCP/Kubernetes의 관련 신규 규격 변화는 확인하지 못했습니다.
- 전달 상태: 로컬 commit `d01d6ef`, 12개 파일의 검증된 코드와 재현 문서를 준비했습니다. 그러나 GitHub /new는 로그인 화면이고 연결 API에는 repository create가 없어 새 private repository를 생성·push하지 못했습니다. 따라서 **delivery blocked**이며 생성 완료로 표시하지 않습니다. 외부인에게 메시지를 보내지 않았습니다.


## 2026-11-28 선정 기록

목적: MES 장애 전후 alert·change·metric·log·ticket·trace 증거를 시간창과 자산 의존 경로로 묶어 사람 검토용 packet을 만듭니다.
문맥: 반도체 제조 Incident Search AI·ServiceDesk·ARIA 연동 수요를 겨냥하되 anomaly 탐지·event replay·root-cause 확정·자동 조치는 재구현하지 않습니다.

- 전주 검증 우선 확인: `ndndndn1/agent-trace-regression-gate`는 원격 조회 404이며 11/21 이후 원격 commit·검증 산출물이 없습니다. 첫날 local 코드·30개 작성자 테스트·CLI/live REST/MCP는 보존하지만 독립 corpus·MLflow/OTel adapter·holdout·실측·제안서·private 전달이 없어 **blocked_week_plan_incomplete**입니다.
- 자산 점검: 계정 전체 code search에서 anomaly 탐지, retry/DLQ/replay, 일반 lineage, contract gate, generic agent-trace gate는 확인했습니다. digest로 묶인 이기종 incident evidence를 bounded time window와 directed dependency path로 조합하면서 원인 확정을 거부하는 구현은 발견되지 않았습니다. 이번 모듈은 기존 출력만 소비하며 탐지·재생·인과 추론·조치를 수행하지 않습니다.
- 선정 점수(판단 추정): MES incident evidence packet 5×.90×5÷14h=**1.607**; MES Agent tool-contract adapter 5×.80×4÷14=1.143; P&T MES ETL parity auditor 4×.85×4÷14=.971. 취업확률·시장통계가 아닙니다. 후자는 기존 agent trace/contract·ETL 자산과 더 겹칩니다.
- 결정형 핵심: canonical JSON/hash, event ID 충돌·payload digest·timezone·bounded input, incident time window, directed dependency reachability, 필수 source coverage, stable evidence/finding order, ready/insufficient/invalid 판정, `root_cause=not_determined` 고정.
- 비결정형 판단: 입력 topology·timestamp의 현장 대표성, 상관 event의 causal relevance, severity·root cause·remediation·운영 승인, 검토 문장과 제안서 문맥. packet은 자동 조치를 승인하지 않습니다.
- 작성 문맥·목적: 장애 초도 대응에서 서로 다른 관제·배포·DB·ticket 증거를 한 packet으로 정리해 1선 분석 시간을 줄이는 취업 제안용 모듈입니다. 원인·대응은 담당자가 판단합니다.
- 계약: CLI `mes-incident-evidence --input FILE_OR_DASH`; REST `POST /v1/packets`, `GET /healthz`; MCP 2026-07-28 stateless stdio `build_mes_incident_evidence` 및 `server/discover`. 세 인터페이스는 같은 decision/hash/evidence/finding envelope를 반환합니다.
- 첫날 검증: 작성자 테스트 33개, 실제 CLI `ready_for_human_review`/3 evidence/0 findings, live REST health·packet과 CLI structured parity, MCP discovery·tools/call structuredContent parity를 통과했습니다. 예제는 합성이며 독립 정확도·현장 효과 증거가 아닙니다.
- 7일 각2h: 11/28 schema/core/interfaces → 11/29 결과를 보기 전 독립 30 incident bundle 명세 → 11/30 승인된 alert/change/metric/ticket JSONL·CSV adapter → 12/01 topology/time-window/clock-skew policy·hash freeze → 12/02 20-case holdout 1회 → 12/03 named MCP client·timeout/retry/large-packet → 12/04 5쌍 manual 대비·제안서.
- 승격 기준: critical integrity/gap recall 100%, reviewed normal false block ≤5%, event ID 충돌·digest·timezone·필수 source 누락·transport timeout fail-open 0, hash/order 재현, CLI/REST/MCP parity, confirmed root-cause 또는 자동조치 주장 0, manual 대비 중앙 검토시간 30% 이상 단축 및 정확성 유지.
- 신규 최우선 채용: [SK AX R262570](https://www.skcareers.com/Recruit/Detail/R262570)은 11/25 게시·2027/01/28 23:59 마감 정규직으로 반도체 후공정 P&T MES·ETL·AI Agent를 담당하며 MCP·Vector/Graph DB를 우대하고 관련 경력 3년 이상을 요구합니다. 명시적 영어 점수는 없으나 글로벌 협업·출장 가능 요건이 있어 TOEIC Speaking 기준은 **확인 필요**입니다.
- 신규 직접 연계: [R262584](https://www.skcareers.com/Recruit/Detail/R262584)은 같은 기간 정규직 제조 모니터링 AX PM/PL로 Incident Search AI·ServiceDesk Assistant·ARIA 통합과 초도 대응 단축을 명시하며 경력 6년 이상입니다. 외국어는 우대이고 점수는 **확인 필요**입니다. [R262586](https://www.skcareers.com/Recruit/Detail/R262586)은 MES/장비/품질/자동화 운영 정규직·경력 3년 이상이며 외국어 우대, 점수 **확인 필요**입니다.
- 제외: [R262571](https://www.skcareers.com/Recruit/Detail/R262571) 제조 P&T AI/MES와 [R262569](https://www.skcareers.com/Recruit/Detail/R262569) 제조 AI 장비/품질 자동화는 계약직이라 제외합니다. 삼성전자 DX Data 플랫폼 및 분석은 11/23 마감되어 신규 지원 후보에서 제외합니다.
- 산업·커뮤니티 변화: [SEMI 2026년 11월 정책 브리프](https://www.semi.org/en/semi-global-policy-brief-nov-2026)는 한국 2027년 chips·AI 예산 21.3조원 제안과 SK하이닉스 Trinity Fab의 2027년 5월 개소 계획을 제시합니다. 장기 산업 방향 신호이며 이번 주 채용 증가나 프로젝트 효과 증거는 아닙니다. 이번 주 관련 MCP/Kubernetes 안정 규격 변경은 확인하지 못해 MCP 2026-07-28 계약을 유지합니다.
- 전달 상태: local commit `faf94cc`, 12개 파일과 재현 문서를 준비했습니다. GitHub /new는 로그인 화면이고 연결 API에는 repository create가 없어 새 private repository를 생성·push하지 못했습니다. 따라서 **delivery blocked**이며 생성 완료로 표시하지 않습니다. 외부인에게 메시지를 보내지 않았습니다.


## 2026-12-05 선정 기록

목적: MES AI Agent가 제안한 action을 실행 전에 tool schema·역할·site·상태 precondition·idempotency·분리 승인으로 결정형 dry-run 검사합니다.
문맥: 반도체 P&T MES·AI Agent와 제조 AX 플랫폼/API·Tool 연계 수요를 겨냥하되 실제 MES 호출·Agent 실행·정책/인증 저장소는 재구현하지 않습니다.

- 전주 검증 우선 확인: `ndndndn1/mes-incident-evidence-packet` 원격 조회는 404이고 local도 11/28 첫날 commit `faf94cc` 뒤 추가 commit이 없습니다. 독립 30 bundle·adapter·policy freeze·20-case holdout·named MCP client·5쌍 시간측정·제안서가 없어 **blocked_week_plan_incomplete**입니다.
- 자산 점검: agent-trace-regression-gate는 실행 후 recorded trace 회귀, process-contract-change-gate는 version 간 static schema 변경, mes-incident-evidence-packet은 장애 증거 packet을 담당합니다. 계정 code search에서 실행 전 MES action을 snapshot·exact approval binding으로 검사하는 구현은 찾지 못했습니다. 이번 모듈은 실행 경로를 포함하지 않습니다.
- 선정 점수(판단 추정): MES Agent action safety gate 5×.90×5÷14h=**1.607**; 제조 ontology mapping review gate 4×.75×4÷14=.857; incident source adapter 확장 4×.80×3÷14=.686. 취업확률·시장통계가 아닙니다. ontology 후보는 5년 경력 요건과 기존 ontology/contract 자산 중복, adapter는 낮은 신규 정보가치로 후순위입니다.
- 결정형 핵심: canonical hash, action/sequence/call ID, tool allowlist와 typed arguments, caller role/site, frozen snapshot precondition, dry-run·idempotency, approver role·업무분리·scope·exact action hash·expiry, stable finding order와 fail-closed 판정.
- 비결정형 판단: snapshot·policy의 최신성/권위, action의 의미상 안전성, production 영향, risk exception·실제 실행 승인, 제안서 문맥. `allow_dry_run`은 production 승인도 실행도 아닙니다.
- 작성 문맥·목적: 반도체/MES 운영 Agent의 write action을 현장 적용 전에 사람이 검토할 수 있는 재현 가능한 admission 증거로 바꾸는 취업 제안용 모듈입니다. 운영 MES와 인증 시스템은 담당자 소유로 남깁니다.
- 계약: CLI `mes-agent-action-safety --input FILE_OR_DASH`; REST `POST /v1/action-admissions`, `GET /healthz`; MCP 2026-07-28 stateless stdio `audit_mes_agent_actions`. 세 인터페이스는 같은 decision/hash/action/finding/plan envelope를 반환하고 `executed_actions=0`입니다.
- 첫날 검증: 작성자 테스트 34개, 실제 CLI `allow_dry_run`/1 action/0 findings, live REST health/admission과 CLI structured parity, MCP tools/call structuredContent parity를 통과했습니다. 입력 hash는 `b0b17e0e381b7f40f84513c4947a71f0c9407d9981eec4a48f637f7a83b5c730`, 실제 실행 0건입니다. 독립 정확도·live MES·현장 효과 증거는 아닙니다.
- 7일 각2h: 12/05 schema/core/interfaces → 12/06 구현 결과를 보기 전 독립 30 action 명세 → 12/07 승인된 REST/MCP/OpenAPI export adapter → 12/08 policy/snapshot/approval adapter·hash freeze → 12/09 20-case holdout 1회 → 12/10 named MCP client·timeout/retry/large input → 12/11 5쌍 manual 대비·제안서.
- 승격 기준: write 승인·idempotency·precondition critical recall 100%, reviewed safe false block ≤5%, unknown/stale/missing/transport timeout fail-open 0, hash/order 재현, CLI/REST/MCP parity, 실제 MES 실행 0, manual 대비 중앙 검토시간 30% 이상 단축과 정확성 유지. 실패 결과도 보존합니다.
- 신규 채용 변화: [SK온 R262539](https://www.skcareers.com/Recruit/Detail/R262539)은 12/01 게시·12/31 23:59 마감 정규직 제조 Ontology/Knowledge Graph 역할이지만 관련 경력 5년 이상입니다. [SK AX R262579](https://www.skcareers.com/Recruit/Detail/R262579)은 12/02 게시·2027/01/28 23:59 마감 정규직 제조 AX 플랫폼·AI Agent/API·Tool 연계 역할이지만 제조 IT 경력 5년 이상입니다. 두 공고 모두 TOEIC Speaking 수치가 없어 **확인 필요**이며, 현재 3년 경력 기준 상위 지원 추천으로 올리지 않습니다.
- 지원 우선순위 유지: [SK AX R262570](https://www.skcareers.com/Recruit/Detail/R262570) 반도체 P&T MES·ETL·AI Agent와 [R262586](https://www.skcareers.com/Recruit/Detail/R262586) MES/장비/품질/자동화 운영은 정규직·관련 경력 3년 이상입니다. 영어 점수는 **확인 필요**입니다. 연구직·계약직은 집계에서 제외했습니다.
- 산업·커뮤니티 변화: [SEMI 12/03 발표](https://www.semi.org/en/news-media-press/semi-press-releases/press-archive)는 2026 Q3 세계 반도체 장비 매출이 전년동기 45% 증가했다고 보고했습니다. 산업 수요 신호이지 채용 증가·프로젝트 효과 증거는 아닙니다. [Kubernetes 12/01 PSI 진단 글](https://kubernetes.io/blog/)은 AI inference resource contention 가시성을 다뤘으나 이번 MES action 계약을 바꾸는 규격 변화는 아닙니다. MCP 신규 안정 규격은 없어 2026-07-28을 유지합니다.
- 전달 상태: local commit `20b2e64`, 12개 source/document 파일과 검증된 archive를 준비했습니다. GitHub 연결 API에는 repository create가 없고 local `gh auth status`도 미로그인이어서 새 private repository를 생성·push하지 못했습니다. 따라서 **delivery blocked**이며 생성 완료로 표시하지 않습니다. 외부인에게 메시지를 보내지 않았습니다.


## 2026-12-12 선정 기록

목적: 기록된 MES Agent tool call/result를 실제 재실행하지 않고 상태기계로 재생해 상태 전이·불변식·종료조건·실패 시 보상 동작을 결정형으로 검증합니다.
문맥: 반도체 FAB 차세대 MES·Agentic AI의 분석·설계·개발·테스트 품질을 겨냥하되 Agent 실행기·MES connector·LLM judge·실제 write 경로는 재구현하지 않습니다.

- 전주 검증 우선 확인: `ndndndn1/mes-agent-action-safety-gate` 원격 조회는 404이고 local도 12/05 첫날 commit `20b2e64` 뒤 추가 commit이 없습니다. 독립 30-action corpus·adapter·policy freeze·20-case holdout·named client·5쌍 시간측정·제안서가 없어 **blocked_week_plan_incomplete**입니다.
- 자산 점검: agent-trace-regression-gate는 generic baseline/candidate trace의 correlation·budget 회귀, mes-agent-action-safety-gate는 실행 전 개별 action의 role·site·approval admission, mes-incident-evidence-packet은 장애 증거 묶음을 담당합니다. 계정 code search에서 여러 기록 step을 MES 상태 전이·불변식·terminal·compensation으로 replay하는 구현은 찾지 못했습니다.
- 선정 점수(판단 추정): MES Agent workflow replay gate 5×.90×5÷14h=**1.607**; Cross-FAB rollout compatibility gate 5×.80×5÷14=1.429; AgentOps quality scorecard 4×.80×4÷14=.914. 취업확률·시장통계가 아닙니다. rollout 후보는 실제 site profile·adapter 부재로 첫 주 성공가능성이 낮고 scorecard는 기존 trace/release gate와 겹칩니다.
- 결정형 핵심: canonical hash, step sequence, call/result correlation, typed tool 계약, read/write effect 분리, 허용 상태 전이, step별 불변식, terminal assertion, 실패 workflow의 compensation, stable finding order와 fail-closed 판정.
- 비결정형 판단: 기록·정책의 production 대표성, MES 상태 모델의 의미적 진실성, 예외·위험 승인, 실제 실행·배포, 지원서·제안서 문맥. `replay_pass`는 실행이나 배포 승인이 아닙니다.
- 작성 문맥·목적: 반도체 제조 Agent의 기록 workflow를 MES 업무 규칙에 따라 재현 가능한 테스트 증거로 바꾸는 취업 제안용 모듈입니다. 현장 상태 모델과 정책 ownership은 담당자 검토로 남깁니다.
- 계약: CLI `mes-agent-workflow-replay --input FILE_OR_DASH`; REST `POST /v1/replays`, `GET /healthz`; MCP 2026-07-28 stateless stdio `replay_mes_agent_workflow`. 세 인터페이스는 같은 decision/input·state hash/final state/findings/history를 반환하고 `executed_actions=0`, `human_decision=not_determined`입니다.
- 첫날 검증: 작성자 테스트 42개, 실제 CLI `replay_pass`/5 steps/0 findings, live REST health/replay와 CLI structured parity, MCP tools/call structuredContent parity를 통과했습니다. 입력 hash `17beb734bbc2fe3c57bb7a83bdf58ed06762648f69cfd112534fcb4513a3bda8`, 최종 state hash `0d9e8bd7d52d1d9d2d5c8bbb9039ead77378b33860a8d989c2e97c54a583a27d`, 실제 tool 실행 0건입니다. 독립 정확도·live MES·현장 효과 증거는 아닙니다.
- 7일 각2h: 12/12 schema/core/interfaces → 12/13 구현 결과를 보기 전 독립 30 workflow 명세 → 12/14 승인된 LangGraph·MCP·MES JSONL adapter → 12/15 상태모델·불변식·terminal·compensation policy/hash freeze → 12/16 20-case holdout 1회 → 12/17 named MCP client·malformed/timeout/retry/large input → 12/18 5쌍 manual 대비·제안서.
- 승격 기준: transition/invariant/terminal/compensation critical recall 100%, reviewed valid false block ≤5%, unknown transition·누락 result·partial workflow·transport timeout fail-open 0, hash/state history/finding order 재현, CLI/REST/MCP parity, 실제 tool 실행 0, manual 대비 중앙 검토시간 30% 이상 단축과 정확성 유지.
- 신규 최우선 채용: [SK AX R262657](https://www.skcareers.com/Recruit/Detail/R262657)은 12/08 게시·2027/01/28 23:59 마감 정규직·경력 3년 이상으로 반도체 FAB MES, Agentic AI, RAG/Vector DB, LangChain/LangGraph/MCP, 시스템 표준화·확산, AI 개발도구 기반 테스트 품질을 명시합니다. 외국어는 우대이고 TOEIC Speaking 수치는 미기재라 **확인 필요**입니다.
- 차순위 신규 채용: [SK Innovation R262588](https://www.skcareers.com/Recruit/Detail/R262588)은 12/07 게시·12/21 23:59 마감 정규직 AI/DT·AgentOps 역할이지만 관련 경력 5년 이상이라 후순위입니다. 영어 점수는 **확인 필요**입니다. [R262661](https://www.skcareers.com/Recruit/Detail/R262661) 미국 인디애나 P&T MES는 계약직이고 영어 커뮤니케이션을 요구해 제외했습니다.
- 산업 변화: [SEMI 12/09 장비 전망](https://www.semi.org/en/semi-press-release/global-semiconductor-equipment-sales-projected-to-reach-a-record-of-279-billion-dollars-in-2028-semi-reports)은 2026년 세계 장비 매출 1,820억 달러(+35.1%)와 2028년 2,790억 달러를 전망하며 Korea를 2028년까지 상위 3개 장비 지출 지역으로 봅니다. 시장 전망이지 채용·프로젝트 성과 실측은 아닙니다. [SEMI 12/07 credential](https://www.semi.org/en/semi-foundation-launches-industry-validated-semiconductor-credentials-to-strengthen-us-workforce-readiness)은 48개 기업 전문가 참여로 cleanroom·fab maintenance/metrology·equipment maintenance 평가를 공개했으나 미국 중심 신호입니다.
- 커뮤니티 변화: [Kubernetes 12/08 Kueue 0.21 CapacityBuffer](https://kubernetes.io/blog/2026/12/08/kueue-karpenter-capacitybuffers/)는 quota와 실제 capacity를 분리해 Karpenter가 준비된 뒤 workload를 admit하는 Alpha 기능을 추가했습니다. MES workflow replay 계약 변경은 아니며 MCP 신규 안정 규격은 확인되지 않아 2026-07-28을 유지합니다.
- 전달 상태: local commit `2ae3638`, 12개 source/document 파일과 검증 archive를 준비했습니다. GitHub 연결 API에는 repository create가 없고 웹 `/new`와 local `gh auth status` 모두 미인증이어서 새 private repository를 생성·push하지 못했습니다. 따라서 **delivery blocked**이며 생성 완료로 표시하지 않습니다. 외부인에게 메시지를 보내지 않았습니다.


## 2026-12-19 선정 기록

목적: source FAB의 MES Agent workflow 계약을 target FAB의 tool·상태·단위·승인 역할·장비 capability profile에 이식하기 전에 비호환을 결정형으로 차단합니다.
문맥: SK AX 반도체 MES 표준화·국내외 FAB 확산 직무용 제안 모듈이며, 실제 MES 호출·site 의미 검증·배포 승인은 수행하지 않습니다.

- 전주 검증 우선 확인: `ndndndn1/mes-agent-workflow-replay-gate` 원격 조회는 404이고 local도 12/12 첫날 commit `2ae3638` 뒤 추가 commit이 없습니다. 독립 30-workflow corpus·adapter·policy freeze·20-case holdout·named client·5쌍 시간측정·제안서가 없어 **blocked_week_plan_incomplete**입니다.
- 자산 점검: mes-agent-action-safety-gate는 개별 action의 role/site/approval admission, mes-agent-workflow-replay-gate는 기록된 다단계 상태·불변식·terminal·compensation replay, process-contract-change-gate는 version 간 schema 호환, manufacturing-data-release-gate는 release evidence, mes-anomaly-operations는 단일 site protocol reliability를 담당합니다. 계정 code search에서 하나의 MES Agent 계약을 두 FAB site profile에 대해 tool·상태·단위·역할·장비 capability로 비교하는 구현은 찾지 못했습니다.
- 선정 점수(판단 추정): Cross-FAB MES Agent rollout compatibility gate 5×.88×5÷14h=**1.571**; AI Agent search offline quality/latency gate 4.5×.85×4.5÷14=1.229; Kubernetes workload-aware scheduling readiness gate 4×.80×4÷14=.914. 취업확률·시장통계가 아닙니다.
- 결정형 핵심: canonical input/profile hash, tool schema major/minor·mode·capability coverage, write approval enforcement, state·unit·approval-role mapping coverage와 collision, 장비 capability, stable finding order, fail-closed 판정.
- 비결정형 판단: site profile의 production 대표성·최신성, mapping의 의미적 진실성, risk exception, 배포 승인, 지원서·제안서 문맥. `compatible`은 실행이나 배포 승인이 아닙니다.
- 계약: CLI `mes-fab-rollout-gate --input FILE_OR_DASH`; REST `POST /v1/compatibility-checks`, `GET /healthz`; MCP 2026-07-28 stateless stdio JSON-RPC `check_mes_fab_rollout_compatibility`.
- 첫날 검증: local commit `7348929`, 12개 source/document 파일, 작성자 테스트 47개, 실제 CLI, live REST health/check, MCP stdio structured parity를 통과했습니다. 합성 FAB-A→FAB-B fixture는 `compatible`, findings 0, 실제 tool 실행 0입니다. input hash `7e33752d…d1e11e0`; production compatibility나 현장 효과 증거가 아닙니다.
- 7일 각2h: 12/19 schema/core/interfaces → 12/20 구현 결과를 보기 전 독립 30 profile-pair 명세 → 12/21 승인된 JSONL/OpenAPI adapter와 source digest → 12/22 version/state/unit/role/approval/equipment policy freeze → 12/23 20-case holdout 1회 → 12/24 named MCP client·malformed/timeout/retry/large-profile → 12/25 5쌍 manual 비교·재현법·한계·직무 제안서.
- 승격 기준: critical incompatibility recall 100%, reviewed compatible false block ≤5%, unknown/missing/timeout fail-open 0, hash/finding order 재현, CLI/REST/MCP parity, 실제 실행 0, 수동 대비 중앙 검토시간 30% 이상 단축과 정확성 유지. 실패 결과도 보존합니다.
- 채용 변화: [TMAP Search Engineer R262746](https://www.skcareers.com/Recruit/Detail/R262746)는 12/17 게시·2027/6/30 23:59 마감인 정규직으로, 경력 3년 이상과 검색·데이터 파이프라인·AI Agent 검색·vector 비교·대량 traffic·장애 대응을 요구합니다. TMAP 공식 ESG의 2025 전체 인원은 345명으로 200명 기준을 충족합니다. 영어/TOEIC Speaking 기준은 공고에 명시되지 않아 **확인 필요**이며 반도체가 아니어서 SK AX R262657보다 후순위입니다. R262657은 2027/1/28까지 유효하고 3년 이상·반도체 FAB MES·Agentic AI·국내외 FAB 확산 요구가 유지됩니다. 12/16 Lam Etch Process Engineer는 R&D 역할이라 제외합니다.
- 산업 변화: [SEMI 12/17 발표](https://www.semi.org/en/semi-commends-samsung-and-tsmc-investments-to-strengthen-us-semiconductor-manufacturing)는 삼성·TSMC의 미국 첨단 제조 투자 합계 약 $119B와 신규 fab 4개를 언급하지만 미국 투자·고용 신호이지 국내 채용 증가 실측은 아닙니다. [SEMI 12/14 ISS 2027](https://www.semi.org/en/semi-press-release/semi-industry-strategy-symposium-2027-to-explore-opportunities-for-the-next-era-of-semiconductor-industry-growth)은 $1T 이후 AI memory·장비·재료·advanced packaging·global fab capacity를 핵심 의제로 제시했습니다.
- 커뮤니티 변화: [Kubernetes 1.38 Workload-Aware Scheduling](https://kubernetes.io/blog/2026/12/17/kubernetes-v1-38-workload-aware-scheduling/)은 topology-aware scheduling과 CompositePodGroup을 Beta로 올려 core 전체가 Beta가 됐지만 feature gate/API group은 기본 비활성입니다. [MCP Swift SDK Tier 1](https://blog.modelcontextprotocol.io/posts/swift-sdk-tier-1/)은 12/17 2026-07-28 규격과 conformance suite 100%를 공식화했습니다. 이번 모듈의 MCP 규격은 2026-07-28을 유지합니다.
- 전달 상태: GitHub 연결 API에는 repository create가 없고 local `gh auth status`도 미인증입니다. 새 private repository를 생성·push하지 않았고 **delivery blocked**로 기록합니다. 외부인에게 메시지를 보내지 않았습니다.


## 2026-12-26 선정 기록

목적: 닫힌 FAB 데이터 구간의 원천·적재 스냅샷을 대조해 건수가 같아도 누락·추가·변경·중복을 식별합니다.
문맥: [SK AX Data Hub 개발 PL](https://www.skcareers.com/Recruit/Detail/R262781) 직무용 합성 데모; 라이브 수집·재처리·운영 승인은 하지 않습니다.

- 전주: 원격 404, 로컬은 첫날 commit만 확인; 독립 corpus·adapter·policy freeze·holdout·외부 클라이언트·실측·제안서 미확인. 작성자 테스트 47개와 별도로 미매핑 종료 상태가 통과하는 결함을 재현했으며 현장 적합으로 승격하지 않습니다.
- 신규 정규직 R262781: 12/21 게시, 2027/01/28 23:59 마감, 관련 경력 3년 이상, 경기/인천. 실시간 Data Hub, Java/Spring Boot/Oracle/Kafka, 서비스 전 주기와 품질 개선 리딩. 외국어 우대, 점수 확인 필요. 기존 [R262657](https://www.skcareers.com/Recruit/Detail/R262657)은 유지, [R262415](https://www.skcareers.com/Recruit/Detail/R262415)는 표시 마감일 12/25 경과. 연구직·계약직 제외.
- 산업·커뮤니티: [산업부 12/22](https://m.korea.kr/briefing/pressReleaseView.do?newsId=156794980) 첨단 메모리·후공정 장비 통제 확대 논의 대응(확정 시행/국내 채용 실측 아님); [Kubernetes 12/22](https://kubernetes.io/blog/2026/12/22/kubernetes-v1-38-seccomp-profiles-from-oci-registries-alpha/) OCI seccomp 프로필 Alpha(프로토타입 의존성 아님).
- 선정 추정: 원천·적재 대사 5×.90×5÷14=1.607; 전주 FAB 호환성 추가 검증 4.5×.70×4.5÷14=1.013; k8s readiness 3×.70×3÷14=.450. 취업확률 아님. 기존 ETL·DLQ·재시도·재처리·lineage·승격검사는 재구현하지 않습니다.
- 첫날: 합성 원천 2건/적재 2건에서 변경·누락·추가 각 1건 검출; 17개 작성자 테스트, CLI/실제 HTTP/MCP stdio 정상·불일치·보류 일치. 독립 검증·실측 미완료, private repository 생성/push 미실행.
- 2~7일차: 독립 명세 → 오프라인 어댑터 → 정책 동결 → 고정 holdout → 클라이언트·복원력 → 수동 대조 5쌍·1쪽 제안. 중요 오류 20/20, 정상 오차단 ≤1/20, fail-open 0, 검토 중앙시간 ≥30% 감소와 정확도 유지가 승격 기준입니다.


## 2027-01-02 선정 기록

목적: 공통 처리 경로 이전의 별도 수신 원장과 두 스냅샷의 이벤트 키를 대조해 양쪽 동시 누락을 식별합니다.
문맥: 제조 데이터 품질 개선 직무용 합성 데모; 기존 값·시간 대사와 ETL·재시도·lineage는 재구현하지 않습니다.

- 전주: 원격 404, 로컬 첫날 커밋만 확인. 17개 작성자 테스트 재통과; 동일 E2 누락에도 두 입력이 같으면 기존 판정 match. 독립 홀드아웃·실측·후속 제안서 미확인.
- 채용 변화: [엠이엠씨코리아 Data Scientist](https://www.saramin.co.kr/zf_user/jobs/relay/view?rec_idx=55965509) 12/30, 천안, 정규직·경력무관, 01/20 마감. 상세 미러는 TOEIC 700 또는 회화 IM 이상을 우대로 표시; TOEIC Speaking 110 인정 여부 확인 필요. [SK AX 제조 Data Hub](https://www.skcareers.com/Recruit/Detail/R262781), [반도체 MES](https://www.skcareers.com/Recruit/Detail/R262657)는 기존 후보 유지.
- [SK하이닉스 12/27](https://news.skhynix.com/en/mass-production-hbm4e/) 8단 HBM4E 양산 개시 발표; [산업부 01/01](https://www.motir.go.kr/kor/article/ATCL3f49a5a8c/172611/view) 12월 반도체 수출 700억 달러 상회 발표. 채용 증가 수치가 아님. [Kubernetes 12/29](https://kubernetes.io/blog/2026/12/29/kubernetes-v1-38-api-server-write-throughput/) API 서버 쓰기 시 할당 절감, 이 모듈의 런타임 의존성 아님.
- 선정 추정: 수신 원장 대조 5×.88×5÷14=1.571, 공정 계측 샘플 추적 4×.70×5÷14=1.000, MCP 호환 검사 3×.80×3÷14=.514. 취업확률 아님.
- 첫날 작성자 테스트 14개와 세 인터페이스 결과 일치. 예제 원장 2건, 양쪽 사본 각 1건 → MISSING_BOTH(E2). no write. 원장 독립성은 사람 검토이며 확인되지 않음. 제공된 원장과의 일치는 운영 적합 판정이 아님.
- 2~7일차: 독립 명세 → 오프라인 어댑터 → 경계·정책 동결 → 고정 평가 → 외부 클라이언트 → 5쌍 수동 검토·제안서. 중요 결함 20/20, 정상 오차단 ≤1/20, fail-open 0, 중앙시간 ≥30% 감소와 정확성 유지.
- 비공개 저장소 생성 미실행: 연결 API에 저장소 생성 기능 없음, 로컬 gh 미인증, 브라우저의 ndndndn1 계정 전환에 재로그인 필요. 다른 계정에는 생성하지 않음.
