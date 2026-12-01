# ainews-knowledge

AI 뉴스 지식 DB의 과거 호를 조회하고 별칭 사전을 관리하는 Claude 스킬입니다. AI 뉴스 지식 구축 에이전트 프로젝트에서 씁니다.

## 하는 일

| 질문 | 명령 |
|---|---|
| 이번 호의 후보가 과거에 다룬 사건인가 | `scripts/knowledge.py match <호>` |
| 적재된 항목과 가까운 과거 항목은 무엇인가 | `scripts/context.py neighbors <호> <항목>` |
| 이 조직, 모델, 인물이 어느 호에 나왔는가(하위 버전 포함) | `scripts/context.py entity "<이름>"` |
| 이 이름의 대표 이름, 별칭, 상위와 하위는 무엇인가 | `scripts/entities.py resolve "<이름>"` |
| 이 글에 등록된 엔티티가 있는가 | `scripts/entities.py link "<글>"` |
| 추출 결과가 온톨로지 정의를 지켰는가 | `scripts/ontology.py validate <호>` |

MCP 서버가 연결된 세션에서는 `search_news`, `get_entity`, `check_coverage`, `issue_status` 도구로 같은 내용을 조회합니다. 도구와 명령이 같은 함수를 호출하므로 결과도 같습니다. 내보낸 RDF 그래프에 SELECT와 ASK 질의를 실행하는 `sparql_query` 도구까지 MCP 도구는 5개입니다.

과거 호와 같은 사건으로 분류된 항목에는 근거(같은 URL, 유사도, 공유한 엔티티)가 남습니다. 유사도만 높고 근거가 없는 항목은 같은 사건으로 분류하지 않습니다. 분류 기준값은 프로젝트의 코드에 있습니다.

호를 적재한 뒤에는 별칭 사전을 검토합니다. 스크립트가 약어, 괄호 표기, 한글과 영문 이름에서 별칭 후보를 찾으면 사람이나 에이전트가 하나씩 확인해 사전에 추가합니다. 버전이 다른 모델(예: Gemini 3.7 Flash와 3.8 Flash)은 이름이 비슷해도 다른 대상이므로 상위 모델 아래에 연결합니다.

## 설치

AI 뉴스 지식 구축 에이전트 프로젝트의 루트에서 실행합니다.

```
git clone https://github.com/studio-js/ainews-knowledge.git .claude/skills/ainews-knowledge
```

## 쓰는 법

「이 기사 전에 다뤘어?」, 「이 회사가 어느 호에 나왔어?」처럼 과거 호 대조, 엔티티 이력, 별칭 사전 검토, 추출 결과 검증이 필요한 요청에 씁니다.

## 파일 구성

| 경로 | 내용 |
|---|---|
| `SKILL.md` | 스킬 본문(35줄). 질문별 명령, 대조 결과 해석, 별칭 사전 검토 순서 |

## 요구 사항

- AI 뉴스 지식 구축 에이전트 프로젝트. 스킬이 실행하는 스크립트, 지식 DB, 온톨로지 정의 파일, 별칭 사전, MCP 서버는 그 프로젝트에 있습니다.

## 관련 스킬

- [ainews-run](https://github.com/studio-js/ainews-run): 한 호를 수집부터 발행까지 진행하는 순서
- [ainews-ops](https://github.com/studio-js/ainews-ops): 파이프라인의 진행 상태, 비용, 가드 훅, 설치 점검

## 라이선스

MIT License입니다. 전문은 `LICENSE` 에 있습니다.
