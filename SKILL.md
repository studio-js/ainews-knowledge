---
name: ainews-knowledge
description: 과거 [AI뉴스] 호의 지식층을 조회한다 — 이 기사를 전에 다뤘는지(재탕·후속), 어떤 조직·모델·인물이 어느 호에 나왔는지, 이름의 정본과 별칭, 주제 어휘. 과거 호 대조, 엔티티 이력, 별칭 사전 검토, 추출 결과 검증이 필요할 때 사용한다.
---

# ainews-knowledge — 지식층 조회와 관리

지식층은 `output/knowledge.db`(항목·임베딩·엔티티 언급)와 `config/ontology.yaml`(정의), `config/entity_aliases.yaml`(별칭·계층 사전)로 이루어진다. 판정 기준은 전부 코드가 단일 진실원이다 — 임계값을 외우거나 문서에 옮겨 적지 않는다.

## 무엇을 물을 때 어떤 명령을 쓰나

| 질문 | 명령 |
|---|---|
| 이번 호 후보가 과거에 다룬 사건인가 | `.venv/bin/python scripts/knowledge.py match <MMDD>` → `output/<MMDD>/07_prior_coverage.json` |
| 적재된 한 항목의 과거 이웃 | `.venv/bin/python scripts/context.py neighbors <MMDD> <cluster_id>` |
| 이 조직·모델·인물이 어느 호에 나왔나(하위 버전 포함) | `.venv/bin/python scripts/context.py entity "<이름>"` |
| 이 이름의 정본·별칭·상위·하위 | `.venv/bin/python scripts/entities.py resolve "<이름>"` |
| 텍스트에 어떤 아는 엔티티가 있나 | `.venv/bin/python scripts/entities.py link "<텍스트>"` |
| 추출 결과가 계약을 지켰나 | `.venv/bin/python scripts/ontology.py validate <MMDD>` |

MCP 서버(`ainews`)가 연결된 세션에서는 같은 질문을 `search_news` · `get_entity` · `check_coverage` · `issue_status` 도구로 묻는다. 도구와 CLI는 같은 함수를 부르므로 답이 같다. 내보낸 RDF 그래프에 직접 묻는 `sparql_query`(SELECT · ASK만, 시간 제한)도 있다.

## `07_prior_coverage.json` 읽는 법

- `verdict: covered` + `same_event: true` = 재탕. 근거는 `prior[].evidence`(`exact` / `sim>=…` / `entity:<이름>`)에 남는다.
- `verdict: related` = 같은 테마. 그중 `entity_followup: true`는 같은 모델·제품·인물이 이어지는 후속이다(`prior[].shared_entities`).
- 유사도만 높고 근거가 없는 항목은 재탕이 아니다. `verdict_embedding`에 유사도만 본 판정이 남아 있으니 의심스러우면 제목을 직접 대조한다.

## 별칭 사전 검토(호를 적재한 뒤)

1. `.venv/bin/python scripts/entities.py suggest --embed` — 약어·괄호 표기·한영 이름·제조사 후보가 나온다. **자동 반영되지 않는다.**
2. 후보를 하나씩 판정해 `config/entity_aliases.yaml`에 옮긴다: 같은 대상이면 `same_as`, 소속·버전 관계면 `broader`, 아니면 `not_same`(다시 안 나오게).
3. `suggest`가 빈 결과를 내면 끝. `entities.py stats`로 규모를, `docs/experiments/entity_signal_eval.py`로 판별력을 다시 잰다.

주의: 이름이 비슷하다고 병합하지 않는다. 버전이 다른 모델(Gemini 3.7 Flash와 3.8 Flash)은 이름 임베딩 유사도가 0.99지만 다른 대상이다 — `broader`로 잇는다.
