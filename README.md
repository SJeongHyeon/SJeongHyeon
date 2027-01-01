<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/profile-seven-dark.svg">
  <img alt="서정현 | CreditPulse 검색, 말해봄 응답 평가, 보이스가드 음성 분석 API" src="assets/profile-seven-light.svg" width="100%">
</picture>

<p align="center">
  <a href="mailto:chvodhkd8525@gmail.com"><img alt="Email: chvodhkd8525@gmail.com" src="assets/contact-Email.svg"></a>
  <a href="https://ai-agent-portfolio-theta.vercel.app/"><img alt="Portfolio: ai-agent-portfolio-theta.vercel.app" src="assets/contact-Portfolio.svg"></a>
  <img alt="Focus: AI Agent" src="assets/contact-Focus.svg">
</p>

AI 에이전트를 개발하는 **서정현**입니다. CreditPulse에서 심사 초안의 인용과 수치를 검색한 사업보고서 구절과 대조하는 검증기를 만들었습니다. 심사역이 검토하는 동안 실행 상태를 저장하고, 승인 후 이어서 실행하는 흐름도 구현했습니다. [근거를 찾은 질문이 두 건 늘었는데도 새 검색 방식을 채택하지 않은 이유](https://github.com/SJeongHyeon/credit-pulse/blob/main/docs/case-studies/term-bridge-rejected.md)를 실험 기록에 담았습니다.

## 🗂️ 대표 팀 프로젝트

AI Human 7기(2026.06–2026.11)에서 팀으로 만든 서비스와 제가 맡은 기능입니다.

| 프로젝트 | 제가 해결한 문제 |
| :-- | :-- |
| [**CreditPulse**](https://github.com/SJeongHyeon/credit-pulse) | 기업여신 심사 초안을 작성하는 LangGraph 에이전트에서 **승인 대기와 재개**의 초기 흐름을 구현했습니다. 평가 도구에서는 근거가 있는 질문에 올바른 자료를 인용했는지, 근거가 없는 질문에 답변을 거절했는지 따로 측정했습니다.<br>[검증 코드](https://github.com/SJeongHyeon/credit-pulse/blob/main/backend/graph/verifier.py) · [승인 흐름](https://github.com/SJeongHyeon/credit-pulse/blob/main/backend/graph/build.py) · [기여 근거](https://github.com/SJeongHyeon/credit-pulse/blob/main/CONTRIBUTIONS.md) · [시연](https://github.com/SJeongHyeon/credit-pulse/blob/main/docs/demo/creditpulse_demo.mp4) |
| [**말해봄 Mk.2**](https://github.com/SJeongHyeon/malhaebom-mk2) | 면접 코칭 응답이 **정해진 형식을 지키는지 자동으로 검사**하는 평가 도구를 만들었습니다. 응답이 중간에 잘린 원인을 분류하고, 자동 판정이 어긋난 사례를 사람이 검토할 수 있도록 양식을 추가했습니다.<br>[기여 근거](https://github.com/SJeongHyeon/malhaebom-mk2/blob/main/CONTRIBUTIONS.md) |
| [**보이스가드**](https://github.com/SJeongHyeon/voiceguard) | 보이스피싱 의심 구간을 찾는 동안 사용자가 **진행 상태를 조회하고 분석을 취소**할 수 있도록 FastAPI와 비동기 작업을 연결했습니다. 작업이 끝나면 임시 음성 데이터를 정리하도록 구현했습니다.<br>[기여 근거](https://github.com/SJeongHyeon/voiceguard/blob/main/CONTRIBUTIONS.md) · [시연](https://github.com/SJeongHyeon/voiceguard/blob/main/docs/demo/voiceguard_demo.mp4) |

## 개인 프로젝트

### [SupplyGuard](https://github.com/SJeongHyeon/supplyguard) · 수액세트 부품 납기 변경 시뮬레이터

[데모에서 직접 계산해 보기](https://sjeonghyeon.github.io/supplyguard/) · [계산 로직](https://github.com/SJeongHyeon/supplyguard/blob/main/src/engine.js) · [테스트](https://github.com/SJeongHyeon/supplyguard/blob/main/tests/engine.test.js)

**부품 2,500개의 납기가 밀리면 몇 개를 먼저 확보해야 할까요?** 가상 발주 사례에서 첫 작업 전 입고 검사를 통과하면 500개, 검사가 지연되면 2,000개가 부족합니다. 협력사 메일을 규칙 기반으로 읽어 발주서와 대조하고, 수량이 맞지 않으면 계산을 보류합니다. 외부 AI 호출 없이 브라우저에서 실행됩니다.

### [Policy Desk](https://github.com/SJeongHyeon/policy-desk) · 쇼핑몰 정책 상담 도우미

[서비스에서 직접 사용해 보기](https://sjeonghyeon.github.io/policy-desk/) · [검색 코드](https://github.com/SJeongHyeon/policy-desk/blob/main/search.js) · [검증 기록](https://github.com/SJeongHyeon/policy-desk/blob/main/docs/release-validation.md)

“**선물 받은 상품인데 환불되나요?**”라고 입력해 보세요. 선물 교환 규정은 원문으로 보여주고, 규정에 없는 환불 가능 여부는 별도 확인이 필요하다고 안내합니다.

React와 TypeScript로 화면을 만들고, 브라우저에서 가상 쇼핑몰 정책 9개를 키워드로 검색하도록 구현했습니다. 한 문의에 여러 정책이 해당하면 각 안내에서 원문으로 이동할 수 있습니다.

Codex가 작성한 문의 20건의 기대 정책을 검색 전에 정하고 한 번 평가했습니다. **15건은 기대한 정책과 검색 결과가 모두 일치**했습니다. 나머지 5건에서는 ‘지퍼가 고장난’ 같은 표현을 해당 정책에 연결하지 못했습니다.

### [TicketPilot](https://github.com/SJeongHyeon/ticketpilot-public) · 예매 시작 알림

Windows에서 예매 시작 시각을 한국 시간으로 설정하면 10분 전, 1분 전, 정각에 알려줍니다. 실제 예매는 사용자가 직접 진행하고, 예약 시각과 클릭 시각의 차이는 로컬 테스트 페이지에서 측정합니다.

## 📈 팀 프로젝트 검증 결과

팀이 측정한 결과입니다. 각 평가에서 무엇을 통과했고 어디에서 실패했는지 함께 적었습니다.

| 확인한 결과 | 범위와 해석 |
| :-- | :-- |
| **CreditPulse · 근거 인용 23/25, 올바른 거절 24/25** | 반복 사용한 평가 문항으로 설정을 비교한 결과입니다. 한 번의 실행에서 관련 질문 25건 중 23건에 정답 근거를 인용했고 오답 근거 인용은 0건이었습니다. 별도의 비관련 질문 25건 중 24건은 올바르게 거절했습니다. [측정 근거](https://github.com/SJeongHyeon/credit-pulse#측정-결과) |
| **말해봄 · 형식 통과 90/90, 종합 통과 57/90** | 2026년 10월 6일 당시 구성에서 합성 입력 30건을 3회씩 자동 평가했습니다. 응답 형식은 모두 맞았지만 근거와 질문 대상 등을 함께 검사하면 33건이 탈락했습니다. [측정 근거](https://github.com/SJeongHyeon/malhaebom-mk2#측정-결과) |
| **보이스가드 · 재현율 98.98%, 오탐률 48.84%** | 통화 전사문 499건에서 보이스피싱 196건 중 194건을 탐지했지만 정상 통화 303건 중 148건도 의심 통화로 분류했습니다. 독립 시험 데이터인지는 확인되지 않았습니다. [측정 근거](https://github.com/SJeongHyeon/voiceguard#실험-결과) |


## 🔎 실험 결과로 내린 기술 선택

### CreditPulse에서 그래프 검색을 기본으로 켜지 않은 이유

문서 그래프를 추가하자 일상어 질문 23개 중 상위 10개 검색 결과에서 근거를 찾은 질문이 **19개에서 20개**로 늘었습니다. 그런데 별도의 고정 평가 50문항 중 관련 질문 25건에서는 정답 근거를 인용한 응답이 24건에서 23건으로 줄고, 오답 근거 인용이 0건에서 1건으로 늘었습니다. 각 설정을 한 번씩 비교한 결과를 보고 그래프 검색을 기본값에서 꺼 두었습니다. [실험 기록](https://github.com/SJeongHyeon/credit-pulse/blob/main/docs/evidence/graph_retrieval_2026-11-13.md)

### 채택하지 않은 실험과 실패 사례

- **CreditPulse**에서 [보고서 목차에 맞춰 질문을 바꾸는 방식](https://github.com/SJeongHyeon/credit-pulse/blob/main/docs/case-studies/term-bridge-rejected.md)을 그래프 검색에 추가했습니다. AI가 작성한 일상어 질문 23개로 한 번 비교했을 때, 첫 검색 상위 10개 결과에 근거가 포함된 질문은 20개에서 22개로 늘었습니다. 검색 시간 중앙값도 1.73초에서 4.00초로 늘어 사전에 정한 증가 한도 1.5초를 넘겼습니다. 이 방식은 채택하지 않았습니다.
- **승격 보류 · 말해봄**: [Prompt v5 후보](https://github.com/SJeongHyeon/malhaebom-mk2/blob/main/docs/case-studies/prompt-v4-v5-candidate.md). 비용은 약 13.3% 줄었지만 종합 자동 통과가 22/30 → 20/30으로 줄어 승격을 보류했습니다.
- **임시 롤백 · 보이스가드**: [ONNX INT8 분류기](https://github.com/SJeongHyeon/voiceguard/blob/main/docs/case-studies/onnx-int8-rollback.md). 점수가 0.99 이상으로 포화되는 현상이 관찰돼 PyTorch로 되돌렸고, 원인은 확정하지 못했으며 비교 결과 기록도 없습니다.

## 🛠️ 기술 스택

<details>
<summary>분야별 기술 배지 펼치기</summary>


세 팀 프로젝트에서 실제로 사용한 기술만 적었습니다. 모델과 서비스의 사용·연동 경험은 직접 개발한 기능과 구분합니다.

**AI / Agent · 검색**  
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-8250DF?style=flat-square)
![BM25](https://img.shields.io/badge/BM25-0969DA?style=flat-square)
![pgvector](https://img.shields.io/badge/pgvector-1C3C3C?style=flat-square)
![MCP · n8n](https://img.shields.io/badge/MCP%20%C2%B7%20n8n-8250DF?style=flat-square)

**Backend · Data**  
![Python](https://img.shields.io/badge/Python-0969DA?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-087F5B?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1C3C3C?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-0969DA?style=flat-square&logo=docker&logoColor=white)

**평가 · 품질**  
![자체 평가셋](https://img.shields.io/badge/%EC%9E%90%EC%B2%B4%20%ED%8F%89%EA%B0%80%EC%85%8B-B54724?style=flat-square)
![Langfuse](https://img.shields.io/badge/Langfuse-8250DF?style=flat-square)
![pytest](https://img.shields.io/badge/pytest-087F5B?style=flat-square&logo=pytest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-1C3C3C?style=flat-square&logo=githubactions&logoColor=white)

**음성 · NLP 연동**  
![Whisper](https://img.shields.io/badge/Whisper-0969DA?style=flat-square)
![KoELECTRA](https://img.shields.io/badge/KoELECTRA-B54724?style=flat-square)

</details>

### <samp>🕸 ~/graph</samp> <sub>프로젝트와 기술의 관계</sub>

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/relation-graph-dark.svg">
  <img alt="서정현이 CreditPulse, 말해봄, 보이스가드에서 쓴 기술의 관계도. 평가·측정, pytest, FastAPI는 세 프로젝트가 함께 쓰고 Langfuse와 CI는 두 프로젝트가 씁니다." src="assets/relation-graph-light.svg" width="420">
</picture>
</p>

<sub>직접 그린 관계도이며([생성 스크립트](assets/make_relation_graph.py)) 실제로 쓴 기술만 넣었습니다. 실선은 근거를 확인한 관계, 점선은 구현이 아니라 검증 근거만 있는 관계입니다.</sub>

<details>
<summary><b>이 관계도의 근거</b></summary>

숫자는 비공개 원본의 PR 번호이며, 각 저장소의 `CONTRIBUTIONS.md`에서 내용을 확인할 수 있습니다.

| 기술 | CreditPulse | 말해봄 | 보이스가드 |
| --- | --- | --- | --- |
| FastAPI | 심사 API·로그인 | 응답 계약 검증 #113·#116(점선) | #11·#12·#13·#15·#16·#17·#18·#19·#27 |
| 평가·측정 | 평가셋·사전 등록·`EVAL_REPORT.md` | 평가 실행기 #14·#19·#43·#45 | 분류 평가 도구 #56 |
| pytest | 키 없이 1626 통과(사본 재실행) | Product CI에 pytest 추가 #145 | E2E #36, 요청 제어 #19, 평가 도구 #56 |
| CI | Actions 통과(2026-11-19, `596a670`) | Actions 통과(2026-11-19, `e00b408`) | 없음 |
| Langfuse | `backend/services/tracing.py` | 지연 계측 #107·#108 | — |
| LangGraph | `backend/graph/` | — | — |
| RAG 검색·리랭크 | `EVAL_REPORT.md` 3장 | — | — |
| MCP·n8n | — | #142·#44 | — |
| Whisper·KoELECTRA | — | — | #33·#34·#37 |

</details>

### <samp>📝 ~/how</samp> <sub>어떻게 일하나</sub>

- **미채택도 기록합니다.** CreditPulse의 [평가 리포트](https://github.com/SJeongHyeon/credit-pulse/blob/main/EVAL_REPORT.md)에는 제목에 미채택이 표기된 절이 22개(순수 미채택 19개, 일부 채택·보류 3개) 있습니다. 측정 전에 기준을 먼저 등록했고, 결과가 기준에 못 미치면 효과가 있어도 되돌렸습니다.
- **한계를 먼저 적습니다.** 표의 수치마다 표본 수, 조건, 사람 평가 여부를 함께 적었습니다.
- **재현할 수 있게 둡니다.** 세 저장소 모두 API 키 없이 돌리는 시험 결과와 명령을 README에 남겼습니다. CreditPulse와 말해봄은 GitHub Actions에서도 통과했고(2026-11-19 수동 실행), 보이스가드는 CI가 없어 시험 4건 실패의 원인을 기록했습니다.

## 🔧 프로젝트별 상세 기여

팀 프로젝트와 개인 프로젝트에서 제가 맡은 작업을 정리했습니다. PR 번호는 비공개 원본을, 코드 링크는 공개 사본을 가리킵니다.

<details>
<summary><b>CreditPulse · LangGraph 에이전트와 평가</b></summary>

| 기여 | 무엇을 어떻게 했나 | 확인할 곳 |
| :-- | :-- | :-- |
| **프롬프트 인젝션 방어** (#169) | 질문에 지시문을 숨겨 넣는 공격을 **LLM을 부르지 않는 코드 규칙**으로 막습니다. 전각·제로폭 문자와 비슷하게 생긴 외국 문자를 정규화하고, 문구 단위로 점수를 매겨 **대화 전체의 누적 위험도**를 봅니다(턴마다 0.7배로 줄고, 60 이상이면서 이번 질문에 위험 신호가 있으면 차단하며, 차단된 질문을 표현만 바꿔 다시 보내면 가중). 응답이 나가기 직전에는 키·접속 문자열·시스템 프롬프트 조각이 실려 나가는지 한 번 더 검사합니다. 방어 단위 시험 39건이 공개 사본에서 통과합니다. 공격 차단률 같은 효과 수치는 측정하지 않았습니다. | [`injection_guard.py`](https://github.com/SJeongHyeon/credit-pulse/blob/main/backend/graph/injection_guard.py) · [`output_guard.py`](https://github.com/SJeongHyeon/credit-pulse/blob/main/backend/graph/output_guard.py) · [`test_injection_guard.py`](https://github.com/SJeongHyeon/credit-pulse/blob/main/tests/test_injection_guard.py) · [설계 문서](https://github.com/SJeongHyeon/credit-pulse/blob/main/docs/specs/multi-turn-injection-defense.md) |
| 방어가 만든 부작용 | 작성기 지시문에 인젝션 방어 문장을 더했더니 고정 평가에서 정답 근거 인용이 24건에서 23건으로 줄어(같은 5번 문항, 3회 모두), 그 지시문 문장을 되돌렸습니다. | [EVAL_REPORT.md 4-50·4-51](https://github.com/SJeongHyeon/credit-pulse/blob/main/EVAL_REPORT.md) |
| **승인 대기와 재개** (#89) | 사람 승인 단계에서 그래프를 멈추고 `thread_id`로 상태를 저장해, 승인 뒤 이어서 실행합니다. | [`build.py`](https://github.com/SJeongHyeon/credit-pulse/blob/main/backend/graph/build.py) |
| **인용 검증기** (#80) | 초안의 인용과 숫자가 실제 근거 청크와 맞는지 검사합니다. | [`verifier.py`](https://github.com/SJeongHyeon/credit-pulse/blob/main/backend/graph/verifier.py) |
| **비관련 질문 거절** (#58, #79) | 공시에 없는 항목이나 보고서에 없는 반기보고서 요청은 지어내지 않고 사유 코드와 함께 거절합니다. | [`refusal.py`](https://github.com/SJeongHyeon/credit-pulse/blob/main/backend/graph/refusal.py) |
| **사용자별 규칙 메모리** (#98, #114) | 심사역이 승인한 규칙을 저장하고, 다음 질문에서 의미가 비슷한 규칙을 불러옵니다. | [`memory.py`](https://github.com/SJeongHyeon/credit-pulse/blob/main/backend/memory.py) |
| **리랭커 측정** (#54) | 리랭커 후보 수와 배치 크기에 따른 지연을 측정했습니다. | [`rerank.py`](https://github.com/SJeongHyeon/credit-pulse/blob/main/backend/rag/rerank.py) |
| **API·가입** (#115, #149) | 심사 건 질의·승인 API와 Gmail 인증코드 회원가입을 구현했습니다. | [`reviews.py`](https://github.com/SJeongHyeon/credit-pulse/blob/main/backend/api/reviews.py) · [`auth.py`](https://github.com/SJeongHyeon/credit-pulse/blob/main/backend/auth.py) |
| **거절 시 참고 뉴스** (#203) | 거절할 때 붙이는 참고 뉴스에서 다른 회사 이름이 섞인 결과를 사후 필터로 걸러냅니다. | [`news_search.py`](https://github.com/SJeongHyeon/credit-pulse/blob/main/backend/services/news_search.py) |
| **검색 실험** (#235, #239) | 문서 구조 그래프 검색(기본 꺼짐)과 목차 어휘 번역(미채택)을 평가셋으로 재서 결정했습니다. | [사례 연구](https://github.com/SJeongHyeon/credit-pulse/blob/main/docs/case-studies/term-bridge-rejected.md) |
| **평가 지표 계산기** | 정답 근거 인용·오답 근거·과잉 거절·올바른 거절·환각 위험을 **하나의 정확도로 합치지 않고 따로** 보고하는 지표 5개를 계산합니다. | [`evaluation.py`](https://github.com/SJeongHyeon/credit-pulse/blob/main/backend/rag/evaluation.py) |
| **평가셋 질문 작성** | 평가셋 v1의 질문 30건을 썼습니다. 정답 근거 판정은 다른 팀원이 맡아 작성자와 판정자를 나눴습니다. | [`evals/`](https://github.com/SJeongHyeon/credit-pulse/blob/main/evals) |
| **계정 분리 확인** | 배포 주소에서 계정 2개로 심사 건과 규칙이 서로 보이지 않는지 확인했습니다. | [증거 문서](https://github.com/SJeongHyeon/credit-pulse/blob/main/docs/evidence/f3_account_isolation_2026-11-10.md) |

</details>

<details>
<summary><b>말해봄 Mk.2 · 모델 평가와 검증 도구</b></summary>

| 기여 | 무엇을 어떻게 했나 | 확인할 곳 |
| :-- | :-- | :-- |
| **구조화 출력 평가 실행기** (#14, #16, #19, #43, #45) | 코칭 응답이 JSON Schema 형식을 지키는지 모델·프롬프트 후보마다 자동 채점합니다. | [`evals/`](https://github.com/SJeongHyeon/malhaebom-mk2/blob/main/evals) |
| **출력 절단 분류와 사람 검토 양식** (#156, #158, #160, #161) | 응답이 중간에 잘린 경우를 원인별로 분류하고, 4096-token 출력 계약을 다시 검증했습니다. 자동 판정이 어긋난 사례는 사람이 검토할 양식으로 뽑습니다. | [`evals/`](https://github.com/SJeongHyeon/malhaebom-mk2/blob/main/evals) |
| **범용 응답 대 서비스 응답 비교** (#67, #68) | 같은 질문을 범용 모델 응답과 말해봄 응답으로 나란히 비교하는 실행기입니다. | [`generic_vs_malhaebom.py`](https://github.com/SJeongHyeon/malhaebom-mk2/blob/main/evals/generic_vs_malhaebom.py) |
| **공고 적합성 비교** (#50, #63) | GitHub 근거 기반 공고 적합성 제안과 출력 계약 강제를 구현했습니다. | [`run_github_job_fit_comparison.py`](https://github.com/SJeongHyeon/malhaebom-mk2/blob/main/evals/run_github_job_fit_comparison.py) |
| **판단 기준·Prompt·Skill** (#65, #84, #85, #86, #110) | 원인 판단을 관찰 신호와 추론으로 나누고, README 근거 추출·공고 요구사항 추출 Skill과 Prompt를 분리했습니다. | [`skills/`](https://github.com/SJeongHyeon/malhaebom-mk2/blob/main/skills) |
| **Langfuse 관측** (#107, #108) | provider 호출의 시작·종료와 지연 시간 기록을 바로잡았습니다. | [`coaching_observability.py`](https://github.com/SJeongHyeon/malhaebom-mk2/blob/main/backend/app/services/coaching_observability.py) |
| **응답 계약·장애 검증** (#113, #116, #117, #122, #142, #172) | 인증된 Agent 응답 계약, MCP 장애 응답, 코칭 결과의 DB 저장을 검증하는 도구를 추가했습니다. | [`backend/tests/`](https://github.com/SJeongHyeon/malhaebom-mk2/blob/main/backend/tests) |
| **CI와 재현** (#44, #124, #133, #135, #144, #145) | Product CI에 pytest를 추가하고, 새 복제본의 Docker Compose 실행을 검증했으며, n8n 모의 코칭 워크플로를 만들었습니다. | [`product-ci.yml`](https://github.com/SJeongHyeon/malhaebom-mk2/blob/main/.github/workflows/product-ci.yml) · [재현 점검](https://github.com/SJeongHyeon/malhaebom-mk2/blob/main/docs/evidence/clean-compose-reproduction-20261010.md) |
| **화면** (#211) | 시작 화면과 라이트·다크 테마 전환을 추가했습니다. 발표용 PPT도 제작했습니다(발표는 담당하지 않음). | [`frontend/`](https://github.com/SJeongHyeon/malhaebom-mk2/blob/main/frontend) |

<sub>말해봄의 코드 위치는 PR별 변경 파일을 일일이 대조하지 않고 이름과 역할이 맞는 공개 사본의 경로를 적었습니다.</sub>

</details>

<details>
<summary><b>보이스가드 · FastAPI 백엔드</b></summary>

| 기여 | 무엇을 어떻게 했나 | 확인할 곳 |
| :-- | :-- | :-- |
| **API 계약과 공통 오류** (#10~#13) | 백엔드 API 명세를 쓰고, 음성 파일 업로드 검증과 공통 오류 응답을 구현했습니다. | [`backend-api.md`](https://github.com/SJeongHyeon/voiceguard/blob/main/docs/specs/backend-api.md) · [`app/api/`](https://github.com/SJeongHyeon/voiceguard/blob/main/app/api) |
| **비동기 작업과 취소** (#15~#18, #21, #27) | 분석 작업 저장소, 상태 조회, **실행 중인 작업 취소**, 끝난 뒤 임시 음성 데이터 정리를 연결했습니다. | [`app/jobs/`](https://github.com/SJeongHyeon/voiceguard/blob/main/app/jobs) |
| **요청 제어** (#19) | 같은 작업 중복 실행 잠금, 요청 횟수 제한을 넣었고, 접속 IP는 HMAC-SHA256으로 해시해 다룹니다. | [`request_controls.py`](https://github.com/SJeongHyeon/voiceguard/blob/main/app/core/request_controls.py) |
| **모델 연동** (#33, #34, #35, #37, #39, #43, #44) | KoELECTRA 분류기와 Whisper(LoRA 포함) 음성 인식을 서비스에 연결하고, 음성 바이트 디코딩과 추론 시간 제한을 고쳤습니다. | [`app/analysis/`](https://github.com/SJeongHyeon/voiceguard/blob/main/app/analysis) |
| **분석 파이프라인** (#47, #49, #50, #51, #58) | 6단계 진행 상태를 보여 주고, 전사문 정규화 뒤 청크 단위로 분류하며, 전사와 분류를 큐로 이어 주는 스트리밍 파이프라인을 만들었습니다. | [`app/analysis/`](https://github.com/SJeongHyeon/voiceguard/blob/main/app/analysis) |
| **검증 도구** (#36, #56) | 업로드부터 결과·실패·취소·정리까지의 E2E 시험과, 라벨 데이터로 혼동행렬과 Recall·FPR 등을 계산하는 평가 도구를 추가했습니다. | [E2E 시험](https://github.com/SJeongHyeon/voiceguard/blob/main/tests/api/test_analysis_pipeline_e2e.py) · [`model_evaluation.py`](https://github.com/SJeongHyeon/voiceguard/blob/main/tools/model_evaluation.py) |
| **컨테이너 설정** (#20) | 컨테이너 실행 구성을 작성했습니다. | [`Dockerfile`](https://github.com/SJeongHyeon/voiceguard/blob/main/Dockerfile) |
| **ONNX INT8 도입과 롤백** (#57, #62) | 분류기를 ONNX INT8로 바꿨다가 위험 점수가 0.99 이상으로 포화돼 PyTorch로 되돌렸습니다. 원인은 확정하지 못했습니다. | [사례 연구](https://github.com/SJeongHyeon/voiceguard/blob/main/docs/case-studies/onnx-int8-rollback.md) |

팀 모델의 학습과 성능 수치는 팀의 결과이고, 위 표는 제가 맡은 서비스 구현과 검증 부분입니다. 비공개 원본의 PR 번호별 내용은 각 저장소의 `CONTRIBUTIONS.md`에 있습니다.

</details>

<details>
<summary><b>MultiHealth · 비공개 2인 프로젝트(진행 중)</b></summary>

AI 건강정보 상담과 맞춤 음식 추천 서비스입니다. 2026-10-14에 시작해 공동개발자와 서로 리뷰하고 승인하는 규칙으로 개발합니다. 저장소가 비공개라 링크는 없고, 코드와 화면은 면접에서 보여 드릴 수 있습니다. 건강 서비스라서 모르면 보류한다는 **안전 경계**를 중심에 두었습니다.

| 기여 | 무엇을 어떻게 했나 | 비공개 저장소의 위치 |
| :-- | :-- | :-- |
| **독립 안전 검사 경계** | 상담 결과를 만들기 전에 별도 안전 검사를 거치게 하고, 검토된 의료 규칙이 없으면 "안전하다"고 하지 않고 항상 **검사 불가로 보류**합니다. 검사가 실패해도 통과시키지 않는 실패 폐쇄 방식입니다. | `safety.py` |
| **의료 RAG의 인용·출처 경계** | 출처와 문서 버전을 저장하고, 안전 검사를 통과한 경우에만 검색합니다. 인용은 허용 목록과 HTTPS 출처로 제한하고, 검색 본문에 섞인 프롬프트 인젝션 문구를 걸러냅니다. | `evidence_search.py` · `rag_content_security.py` |
| **외부 AI 전송 차단 정책** | 외부 모델로 보내기 전에 이메일·전화번호 같은 직접 식별자를 걸러내고, 허용되지 않은 전송은 막습니다. | `external_ai_egress.py` |
| **회원 인증·동의·이력** | 가입·이메일 확인·로그인·동의 변경·계정 삭제·비밀번호 재설정을 구현했습니다. 동의한 경우에만 상담 이력을 저장하고, 개별 삭제와 계정 삭제 때 함께 지워집니다. | `member_registration.py` · `member_consents.py` · `member_history.py` |
| **상담 보고서 PDF** | 검증된 상담 보고서를 입력 시점의 내용에 묶어 한글 PDF로 만듭니다(서버 메모리에서 생성). | `report_pdf_renderer.py` |
| **식단 추천의 알레르기 제한** | 추천을 만들기 전후에 알레르기 재료를 규칙으로 걸러냅니다(합성 데이터로 검증). | `food_safety.py` |

- **규모**: main 기준 비병합 커밋 290건(공동개발자 94건), 병합 PR 150건(공동개발자 46건), 2026-11-19. 제 커밋은 백엔드(FastAPI)에 모여 있고, 피부 이미지 모델 연구와 PR 자동화는 공동개발자 커밋이 대부분입니다.
- **검증**: GitHub Actions `Development checks`가 main에서 통과했습니다(2026-11-19, `8aef14b`). 저장소 문서에는 2026-11-11 로컬 실측으로 백엔드 712 통과, 프론트 74 통과, 린트·타입 검사·빌드 통과가 기록돼 있습니다(제가 이번에 다시 실행하지는 않았습니다).
- **한계**: 데이터는 합성입니다. 실제 의료 자료, 의료진 검토, 임상 안전성, 실제 외부 AI 호출, 브라우저 실사용 시험, 배포는 검증하지 않았습니다. 진단이나 치료를 대신하지 않는 서비스입니다.

</details>

<details>
<summary><b>TicketPilot · 개인 프로젝트</b></summary>

Windows에서 예매 시작 시각을 한국 표준시(KST)로 관리하고 알려 주는 작은 데스크톱 도구입니다. 저장소를 만든 날은 2026-10-26이고, 혼자 만들었습니다. [공개 저장소](https://github.com/SJeongHyeon/ticketpilot-public)

| 기여 | 무엇을 어떻게 했나 | 확인할 곳 |
| :-- | :-- | :-- |
| **화면과 알림** | CustomTkinter 화면에서 달력과 시·분·초로 시작 시각을 고르면 KST 기준 카운트다운이 돌고, 10분 전·1분 전·정각에 알립니다. 설정은 파일에 저장해 다음 실행 때 불러옵니다. | [`app.py`](https://github.com/SJeongHyeon/ticketpilot-public/blob/main/app.py) · [`scheduler.py`](https://github.com/SJeongHyeon/ticketpilot-public/blob/main/scheduler.py) · [`date_time_picker.py`](https://github.com/SJeongHyeon/ticketpilot-public/blob/main/date_time_picker.py) |
| **실제 사이트는 조작하지 않는 설계** | 실제 예매 사이트에서는 알림만 주고 **사용자가 직접 클릭**합니다. 자동 클릭은 앱이 띄우는 로컬 테스트 페이지에서만 하며, 예정 시각과 실제 클릭 시각의 차이를 밀리초로 기록합니다. | [`local_test_server.py`](https://github.com/SJeongHyeon/ticketpilot-public/blob/main/local_test_server.py) |
| **입력 검증** | 입력한 주소가 허용된 두 도메인(`nol.yanolja.com`, `ticket.nol.com`)과 그 하위 도메인의 HTTP(S) 주소인지 검사합니다. | [`validators.py`](https://github.com/SJeongHyeon/ticketpilot-public/blob/main/validators.py) |
| **예약 취소** | 중지하면 카운트다운과 로컬 테스트 예약을 함께 취소하고, 테스트 페이지가 닫혀 있으면 예약을 취소합니다. | [`scheduler.py`](https://github.com/SJeongHyeon/ticketpilot-public/blob/main/scheduler.py) |
| **시험과 빌드 구성** | `unittest` 시험 파일 9개와, Windows 실행 파일을 만드는 PyInstaller 구성이 있습니다. 빌드는 이번에 다시 실행해 확인하지 않았습니다. | [`tests/`](https://github.com/SJeongHyeon/ticketpilot-public/blob/main/tests) · [`build_exe.ps1`](https://github.com/SJeongHyeon/ticketpilot-public/blob/main/build_exe.ps1) |

</details>

<details>
<summary>프로젝트별 시연 및 기여 집계 기준</summary>

<sub>커밋·PR은 비공개 원본에서 2026-11-19에 센 값이며 기여의 크기를 뜻하지 않습니다. CreditPulse 커밋 203건·PR 65건(병합 62), 말해봄 89건·PR 39건, 보이스가드 47건·PR 28건(병합 27). 담당 범위는 각 저장소의 `CONTRIBUTIONS.md`에 있습니다. CI 통과는 2026-11-19 GitHub Actions 수동 실행 결과입니다.</sub>

**시연 영상**: [CreditPulse](https://github.com/SJeongHyeon/credit-pulse/blob/main/docs/demo/creditpulse_demo.mp4) · [보이스가드 원본 녹화(직접 녹화, 소리 포함, Google Drive)](https://drive.google.com/file/d/1u3DY856VDEZkHz8jf1ajQzmT7vNgpgHn/view?usp=sharing) · [보이스가드(서비스 화면만)](https://github.com/SJeongHyeon/voiceguard/blob/main/docs/demo/voiceguard_demo.mp4)


</details>
