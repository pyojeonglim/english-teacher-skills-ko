# AminBlg/SimpleEnglish 한국어 소개

AminBlg/SimpleEnglish는 AI 에이전트가 읽기 쉬운 영어를 쓰도록 돕는 Agent Skill이다. ASD-STE100 Simplified Technical English의 원칙을 바탕으로 하며, 기본 모드는 평이한 영어이고 요청할 때 엄격한 STE 어휘 규칙을 적용한다. 이 저장소는 영어 교재나 발음 훈련 과정이 아니라, 영어 텍스트를 작성하고 고치는 규칙과 도구를 제공한다. [원문 저장소](https://github.com/AminBlg/SimpleEnglish)

## 확인한 상태

- 확인일: 2026-12-26
- 저장소: `AminBlg/SimpleEnglish`
- 현재 버전: 3.0.3. 저장소의 `SKILL.md`와 README가 이 버전을 표시한다. [1] [2]
- GitHub stars: 4,937. GitHub API의 `stargazers_count`를 확인한 수치다. [3]
- 최근 활동: GitHub API에는 2026-12-25 11:54:40 UTC의 최신 push가 기록되어 있다. 최신 릴리스 3.0.3은 2026-12-25에 게시되었고, 최근 변경은 인용부호·괄호·태그 뒤 문장 종결을 linter가 처리하도록 고친 내용이다. 저장소 페이지에는 144개 커밋이 표시된다. [2] [3] [4]
- 성격: 의존성 없이 한 폴더로 사용하는 MIT 라이선스 Agent Skill이다. README는 Claude Code, Cursor, VS Code Copilot, OpenAI Codex, Gemini CLI, Goose, OpenCode 등 Agent Skills 표준을 읽는 도구에서 사용할 수 있다고 설명한다. [1]

## 무엇을 가르치고 고치는가

핵심 규칙은 한 문장을 한 번에 이해할 수 있게 만드는 것이다. 문서형 텍스트에는 능동태, 단순한 시제, 완전한 문장, 조건을 명령보다 먼저 쓰는 방식, 한 단어에 한 의미를 적용한다. 코드, 식별자, 명령, 파일 경로, 인용된 오류와 제품명은 바꾸지 않는다. 원문에 없는 사실, 원인, 행위자, 호스트, 약속을 추가하지 않는 것도 규칙에 포함된다. [5]

엄격 모드에서는 사용자가 STE, ASD-STE100 또는 compliance를 명시해야 전체 STE 어휘 규율을 적용한다. 저장소는 이 도구가 STE 인증을 제공하지 않는다고 명시한다. ASD-STE100의 공식 표준과 사전은 별도로 확인해야 한다. [1] [5]

### 영어 교사와 튜터가 쓸 수 있는 수업 활동

다음 활동은 저장소의 규칙을 교사 프롬프트와 함께 적용하는 방식이다. 저장소가 완성된 수업안이나 평가 루브릭을 제공한다는 뜻은 아니다.

- 작문 초안 다듬기: 학습자의 이메일, 안내문, 에세이 초안을 붙여 넣고 사실과 의미를 보존한 채 더 명확한 영어로 다시 쓰게 한다.
- 오류 발견 수업: 원문과 수정문을 나란히 놓고 수동태, 불필요한 완곡어, 모호한 의무 표현, 긴 문장, 조건과 명령의 순서를 찾게 한다.
- 문법 연습: 학습자가 만든 문장을 원문 의미를 유지하며 능동태, 단순 시제, 완전한 문장으로 고쳐 보게 한다. 이 기능은 문법 교정 보조로 쓸 수 있지만 문법 체계 전체를 가르치는 과정은 아니다.
- 읽기와 어휘 수업: 한 단어 한 의미, 전문 용어를 먼저 설명하는 순서, 비전문 독자를 위한 표현을 분석하게 한다.
- 교사 피드백: “사실을 추가하지 말고, 바뀐 표현과 그 이유만 설명하라”는 요청으로 수정 근거를 제한한다.
- 회화 자료 만들기: 교사가 상황과 학습자 수준을 지정하면 짧고 분명한 역할극 대본, 질문, 재진술 연습을 만들게 할 수 있다. 이 저장소 자체가 대화 능력이나 자연스러운 회화 상호작용을 평가하지는 않는다.

### 작문, 회화, 문법, 발음의 적용 범위

작문에는 가장 직접적으로 맞는다. README와 `SKILL.md`가 문서, README, 절차서, 오류 메시지, 릴리스 노트, 보고서, API 안내문을 사용 사례로 든다. [1] [5]

회화에는 간접적으로 쓸 수 있다. 짧은 대화문이나 말하기 프롬프트를 만들 때 명확한 문장 규칙을 적용할 수 있지만, 발화의 자연스러움, 상호작용, 억양을 측정하는 기능은 문서에 없다.

문법에는 부분적으로 쓸 수 있다. 능동태, 시제, 조동사, 조건절, 문장 완결성 같은 표현상의 문제를 점검하는 데 유용하다. 문법 정답을 보장하거나 학습자의 수준을 진단하는 기능은 확인되지 않는다.

발음에는 직접적인 기능이 없다. 음성 인식, 음성 합성, IPA 분석, 강세·억양 판정, 발음 점수 기능이 저장소의 README·핵심 `SKILL.md`·사용 사례 문서에 포함되어 있지 않다. 발음 수업에는 별도 음성 도구를 사용하고, 이 Skill은 발음 설명문과 연습 지시문을 명확하게 쓰는 보조 역할로 제한하는 것이 맞다.

## 설치와 사용

Agent Skills 표준을 지원하는 환경에서는 README의 다음 명령으로 Skill만 설치한다.

```bash
npx skills add AminBlg/SimpleEnglish
```

이 명령은 세션 Hook이나 출력 스타일을 설치하지 않는다. Claude Code에서는 다음 플러그인 명령과 출력 스타일 설정이 별도로 필요하다.

```bash
claude plugin marketplace add AminBlg/SimpleEnglish
claude plugin install simple-english@simple-english
```

Codex에서는 다음 플러그인 명령을 사용하며, 첫 실행 전에 Hook 신뢰를 검토하라는 요청이 표시될 수 있다.

```bash
codex plugin marketplace add AminBlg/SimpleEnglish
codex plugin add simple-english@simple-english
```

Skill만 활성화한 경우 “rewrite this with simple-english”처럼 요청하거나 기술 문서 작성을 요청한다. 문서 수준은 Lite가 기본이다. `/simple-english full`은 요청한 문서 유형의 사람이 쓴 샘플을 내려받아 문장 길이와 사실 보존을 비교한다. `/simple-english ultra`는 새 에이전트에 초안을 읽혀 이해하지 못한 문장만 고치는 추가 검사를 사용한다. Full은 Python 3와 첫 샘플 유형마다 네트워크 연결이 필요하고, Ultra는 에이전트를 시작할 수 있는 도구가 필요하다. [1]

교사는 다음처럼 작업 범위를 명시하면 된다.

```text
이 학습자의 이메일 초안을 고쳐라. 원문의 사실, 날짜, 조건, 확실성은 유지하라. 오류를 고친 뒤 바뀐 문법을 짧게 설명하라. 새 사실은 추가하지 마라. 학습자에게 맞는 회화용 후속 질문 3개를 만들어라.
```

발음 작업에서는 다음처럼 역할을 제한한다.

```text
아래 영어 문장을 발음 수업용으로 정리하라. 문장을 짧게 나누고, 단어별 뜻과 강세 연습 지시문을 작성하라. 실제 발음 점수나 음성 분석을 했다고 말하지 마라.
```

## 안전성 및 네트워크 동작

저장소에는 바이너리 실행 파일은 확인되지 않았다. 다만 플러그인에는 실행되는 Hook과 Python 도구가 있다. Codex 플러그인의 `SessionStart` Hook은 `node`로 `src/hooks/simple-english-activate.js`를 실행한다. 이 JavaScript는 플러그인 안의 `prompts/system-prompt.md`를 읽어 규칙을 표준 출력으로 내보낸다. 확인한 코드에는 네트워크 요청, 셸 명령 실행, 파일 업로드 코드가 없다. [6] [7]

Claude Code 플러그인의 advisory Hook은 Markdown을 linter로 검사하고 결과를 모델의 추가 문맥으로 전달한다. 저장소의 Hook 문서는 이 검사들이 차단하지 않는다고 설명한다. Hook을 자동 실행하는 플러그인을 설치하기 전에는 명령과 신뢰 요청을 직접 검토해야 한다. [6]

네트워크 동작은 별도로 존재한다. README는 Full 모드가 첫 문서 유형의 샘플을 네트워크에서 가져온다고 명시한다. 따라서 Full 모드를 사용하면 원격 샘플을 내려받는 동작이 있다. 샘플 수집 로직은 저장소의 최신 변경 기록에서도 `archive.org`와 Enron 자료를 내려받는 코드로 언급된다. [1] [4]

설치 명령의 `npx skills`는 저장소 코드와 별개의 외부 CLI를 실행한다. 저장소의 닫힌 Issue #1에는 이 CLI가 `skills.sh` 순위용 telemetry를 보낸다는 보고와 CLI 플래그로 끌 수 있다는 답변이 기록되어 있다. 이 Issue는 `npx skills` 설치 경로의 네트워크·텔레metry 주의사항으로 읽어야 하며, SimpleEnglish의 Hook이 악성 코드를 실행했다는 사실을 입증하는 자료는 아니다. [8]

권장 점검 순서는 다음과 같다.

1. 원격 CLI 대신 저장소 파일을 검토한 뒤 필요한 Skill 폴더만 복사한다.
2. Codex Hook을 처음 승인하기 전에 `src/hooks/simple-english-activate.js`와 `.codex-plugin/hooks.json`을 확인한다.
3. 네트워크를 허용하지 않으려면 Full 모드를 사용하지 않고 Lite 모드 또는 로컬에 둔 규칙만 사용한다.
4. 외부 CLI의 telemetry 정책과 비활성화 옵션을 설치 시점에 확인한다.
5. 민감한 원문은 외부 에이전트나 샘플 수집 과정에 넣지 않는다.

## MIT 라이선스와 한국어 번역 보존 방법

원본 `LICENSE`의 라이선스는 MIT License이며 저작권 표시는 `Copyright (c) 2026 AminBlg`이다. MIT는 소프트웨어와 문서 파일을 사용, 복제, 수정, 병합, 출판, 배포, 재허가, 판매할 수 있도록 허용한다. 번역도 수정본에 해당하므로 한국어 현지화와 재배포는 허용된다. 조건은 모든 복제본 또는 상당 부분에 원래 저작권 고지와 MIT 허가 고지를 포함하는 것이다. 보증 부인과 책임 제한도 함께 보존해야 한다. [9]

한국어판을 배포할 때는 다음을 지킨다.

- 원본 저장소 링크를 문서 첫 부분과 References에 남긴다.
- `AminBlg/SimpleEnglish`, 원본 버전, 확인일을 표시한다.
- 원본 `LICENSE` 전문을 번역본 패키지에 함께 넣거나, 적어도 원본 저작권 고지와 MIT 허가 고지 전문을 포함한다.
- 한국어 문서는 “비공식 한국어 번역·현지화”라고 표시하고, 영어 원문이 기준 문서임을 적는다.
- 원본 `README.md`, `skills/simple-english/SKILL.md`, `prompts/system-prompt.md`를 삭제하거나 한국어 번역으로 대체하지 않는다. 원문 파일을 함께 보존하고 번역본은 별도 파일로 둔다.
- 저장소가 공식 ASD-STE100 표준 본문이나 사전 내용을 재현하지 않는다고 설명한 부분을 보존한다. ASD-STE100은 등록 상표이며, 이 프로젝트는 ASD 또는 STEMG와 제휴하거나 보증받은 프로젝트가 아니라고 원문이 밝힌다. [1]

이 문서는 원문 사실을 한국어로 설명한 비공식 현지화본이다. 영어 원문과 라이선스가 우선하며, 한국어판이 원저자의 공식 번역이나 ASD의 승인을 뜻하지 않는다.

## 추천 판단

영어 교사와 튜터에게는 작문 피드백, 문장 명료화, 기술 영어와 일반 영어의 표현 비교, 짧은 회화 대본 제작을 위한 보조 도구로 추천할 수 있다. 교사가 원문 사실을 보존하는지 직접 검토해야 한다. 발음 평가와 체계적인 문법 교육을 한 도구로 해결하려는 용도에는 추천하지 않는다. 설치 시 Codex Hook과 Full 모드의 네트워크 동작을 검토하고, 외부 `npx skills` telemetry를 원하지 않으면 원격 설치 경로를 피하는 조건부 추천이다.

## References

[1]: https://github.com/AminBlg/SimpleEnglish "SimpleEnglish README"
[2]: https://raw.githubusercontent.com/AminBlg/SimpleEnglish/main/skills/simple-english/SKILL.md "SimpleEnglish SKILL.md"
[3]: https://api.github.com/repos/AminBlg/SimpleEnglish "GitHub repository API"
[4]: https://raw.githubusercontent.com/AminBlg/SimpleEnglish/main/CHANGELOG.md "SimpleEnglish CHANGELOG"
[5]: https://raw.githubusercontent.com/AminBlg/SimpleEnglish/main/skills/simple-english/references/use-cases.md "SimpleEnglish use cases"
[6]: https://raw.githubusercontent.com/AminBlg/SimpleEnglish/main/src/hooks/README.md "SimpleEnglish hooks README"
[7]: https://raw.githubusercontent.com/AminBlg/SimpleEnglish/main/src/hooks/simple-english-activate.js "SimpleEnglish SessionStart Hook"
[8]: https://github.com/AminBlg/SimpleEnglish/issues/1 "Issue #1: README command invokes malware"
[9]: https://raw.githubusercontent.com/AminBlg/SimpleEnglish/main/LICENSE "SimpleEnglish MIT License"
