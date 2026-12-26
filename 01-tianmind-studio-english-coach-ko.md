# tianmind-studio/english-coach 한국어 소개·사용법·주의사항

> **비공식 한국어 현지화 문서**입니다. 원 저장소의 공식 문서나 공식 번역이 아닙니다. 기능과 라이선스는 확인 시점의 원문을 기준으로 정리했습니다.

## 한눈에 보는 판단

`english-coach`는 Claude Code에서 평소 대화를 영어 연습으로 바꾸는 프롬프트 기반 스킬입니다. 사용자의 질문에 먼저 답한 뒤 영어 문장을 교정하고, 한 번에 하나의 짧은 학습 포인트를 덧붙입니다. 회화형 연습, 짧은 작문, 업무 메시지 다듬기에는 잘 맞지만, 교과서식 커리큘럼·장문 논문 편집·발음 평가를 제공하는 도구로 설명할 근거는 원문에 없습니다.

- **저장소:** [`tianmind-studio/english-coach`](https://github.com/tianmind-studio/english-coach)
- **원문 README:** [`README.md`](https://github.com/tianmind-studio/english-coach/blob/main/README.md)
- **핵심 스킬 원문:** [`english-coach/SKILL.md`](https://github.com/tianmind-studio/english-coach/blob/main/english-coach/SKILL.md)
- **실전 예시:** [`examples/chat-scenarios.md`](https://github.com/tianmind-studio/english-coach/blob/main/examples/chat-scenarios.md)
- **FAQ:** [`FAQ.md`](https://github.com/tianmind-studio/english-coach/blob/main/FAQ.md)
- **원본 LICENSE:** [`LICENSE`](https://github.com/tianmind-studio/english-coach/blob/main/LICENSE)
- **확인 시점:** 2026-12-26 (JST)

## 저장소 현황

GitHub API에서 확인한 별표 수는 **36개**입니다. 저장소는 공개 상태이고 MIT License로 표시됩니다. API 메타데이터상 생성일은 2026-04-13, 마지막 `pushed_at`은 2026-09-24, 마지막 `updated_at`은 2026-12-17입니다. 최근 커밋 목록에서 확인되는 최신 커밋은 2026-08-19의 `docs: update links for tianmind-studio (#9)`이며, 그 전에는 2026-06-06에 학습자용 README 예시가 추가되었습니다. 따라서 기능 개발이 계속 활발하다고 단정하기보다는, 2026년 중반까지 릴리스와 문서 개선 활동이 있었고 확인 시점에는 최신 커밋 시점과 API의 push 메타데이터가 서로 다르게 보인다고 기록하는 편이 정확합니다.

최신 릴리스는 `v2.0.0`입니다. 릴리스에는 `english-coach.skill`, 버전이 붙은 `.skill` 파일, 저장소 tarball이 포함되어 있습니다. 릴리스 페이지의 SHA-256 해시도 함께 제공됩니다.

## 무엇을 하는가

원문 `SKILL.md`는 한 응답을 다음 세 부분으로 구성하도록 지시합니다.

1. **일반 답변:** 사용자의 실제 질문에 먼저 자연스럽게 답합니다.
2. **English Corrections:** 철자, 문법, 어휘 선택, 구두점, 표현을 분류해 고칩니다.
3. **학습 포인트:** 오늘의 표현, 문법 팁, 더 자연스러운 고급 표현, 관련된 흔한 실수 중 하나를 골라 설명합니다.

오류가 많아도 교정은 최대 5개로 제한하고, 반복되는 오류는 반복 패턴으로 표시하도록 되어 있습니다. 초보자에게는 기초 오류를 간단히 설명하고, 중급·고급 학습자에게는 자연스러움·어조·표현의 정밀도를 더 보도록 설계되어 있습니다. 오류가 없으면 `No errors — nice work!`라고 말하도록 지정되어 있습니다.

## 교사·튜터·학습자별 활용

### 영어 교사와 튜터

수업 중 학습자가 실제로 작성한 질문이나 짧은 답변을 가져와 다음과 같이 사용할 수 있습니다.

- 오류를 **Spelling / Grammar / Word Choice / Punctuation / Expression**으로 나눠 피드백하는 시범을 보여 줍니다.
- 학습자의 수준에 맞춰 기초 교정 또는 자연스러운 표현 중심으로 요청합니다.
- 같은 오류가 반복되는지 추적하게 해 개인별 피드백 주제를 찾습니다.
- 수업 주제에 맞춰 “문법만”, “자연스러운 구어체만”, “업무 영어에 집중”처럼 교정 초점을 좁힙니다.
- 실제 질문에 먼저 답하므로, 영어 학습과 문제 해결을 한 대화 안에서 연결할 수 있습니다.

이 스킬 자체가 교사용 평가 루브릭, 성취도 측정, 수업계획서, 인증시험 대비 과정을 제공한다는 내용은 원문에 없습니다. 교사는 모델의 교정을 최종 평가로 사용하기보다 자신의 수업 기준과 함께 확인해야 합니다.

### 영어 학습자

다음 작업에 특히 적합합니다.

- 매일 영어로 질문하며 받는 **짧은 회화형 연습**
- 문장·짧은 답변·업무 상태 보고의 **작문 교정**
- 시제, 전치사, 관사, 주어-동사 일치, 대문자와 철자 같은 **문법·기초 오류 확인**
- 직역투를 줄이고 더 자연스러운 어휘와 표현을 고르는 **표현 다듬기**
- 관리자·고객에게 보낼 짧은 메시지, 이메일, 회의 후속 문구의 **업무 영어 작성**
- 반복 오류를 며칠간 추적하는 **개인 연습 루틴**

원문 예시는 바쁜 초보자 질문, 직장 대화, 기술 질문을 영어로 묻는 상황, 관리자에게 보낼 메시지, 자연스러운 문장으로의 재작성 등을 다룹니다.

### 발음과 말하기

원문은 “spoken English”, 자연스러운 표현, 실제 대화 연습을 요청할 수 있다고 설명합니다. 그러나 확인한 `SKILL.md`와 예시에는 음성 입력·음성 출력·발음 채점·음소 분석·억양 평가 기능이 없습니다. 따라서 이 저장소만으로 **발음 교정 도구라고 소개해서는 안 됩니다**. 텍스트로 회화 표현을 준비하는 용도와, 별도 음성 도구를 곁들인 말하기 연습의 대화 스크립트 작성 용도로 제한해 설명하는 것이 맞습니다.

## 설치와 기본 사용

원문이 안내하는 직접 설치 명령은 다음과 같습니다.

```shell
npx skills add tianmind-studio/english-coach -a claude-code -g -y
```

또는 [최신 릴리스](https://github.com/tianmind-studio/english-coach/releases/latest)에서 `english-coach.skill`을 내려받아 Claude Code 또는 Claude Desktop에 가져올 수 있습니다. 설치 후 Claude Code에서 다음을 입력합니다.

```text
/english-coach
```

그 뒤 영어로 평소처럼 대화합니다. 교정 강도와 목적은 대화 중 직접 지정할 수 있습니다.

```text
Please keep corrections short and encouraging because I'm a beginner.
```

```text
Please focus more on natural spoken English than grammar rules.
```

```text
For the next few messages, track my recurring mistakes and focus on natural business English.
```

```text
Correct only the 3 most important mistakes.
```

초보자는 교정 수를 줄이고, 중급자는 자연스러운 표현에 집중하며, 고급자는 어조와 정밀도에 집중하도록 요청하는 방식이 실용적입니다. 장문 문서를 줄 단위로 편집하거나 출판용으로 다듬는 작업은 원문 FAQ도 전용 편집 워크플로를 권합니다.

## 라이선스와 번역·재배포

원본 [`LICENSE`](https://raw.githubusercontent.com/tianmind-studio/english-coach/main/LICENSE)는 **MIT License**이며 다음 저작권 문구를 포함합니다.

```text
Copyright (c) 2026
```

MIT 조건상 소프트웨어와 관련 문서를 제한 없이 사용·복제·수정·공개·배포·재허가·판매할 수 있습니다. 번역본과 재배포본도 허용됩니다. 단, 소프트웨어의 모든 사본 또는 상당 부분에는 원본 저작권 고지와 MIT 허가 고지를 포함해야 합니다. 보증 부인과 책임 제한 문구도 원본 LICENSE에 있으므로 삭제하거나 완화해 옮기지 않아야 합니다.

한국어 현지화본을 배포할 때는 다음 원칙을 적용합니다.

1. 저장소의 `LICENSE`를 **원문 그대로** 함께 둡니다. 한국어 번역문으로 대체하지 않습니다.
2. README·예시·안내문을 번역해도 `english-coach/SKILL.md`의 영어 원문은 삭제하거나 덮어쓰지 않습니다. 원문 링크를 번역문 상단에 남깁니다.
3. 번역문은 공식 번역으로 보이지 않도록 `비공식 한국어 현지화`라고 표시합니다.
4. 저장소와 원 저작권 고지를 출처 배너에 적습니다. 예시는 다음과 같습니다.

```text
Original: tianmind-studio/english-coach
Source: https://github.com/tianmind-studio/english-coach
Copyright notice: Copyright (c) 2026
License: MIT License (see the original LICENSE file)
This Korean text is an unofficial localization and is not the official repository documentation.
```

5. 번역·수정된 파일에는 번역 사실과 원문 버전을 적습니다. 예를 들어 “2026-12-26 확인, main 브랜치 기준”처럼 작성합니다. 번역자가 별도 저작권을 주장하는 경우에도 원본 고지와 MIT 고지를 먼저 보존해야 합니다.

이 문서는 원 저장소에 커밋하거나 GitHub에 게시하지 않았습니다.

## 안전성 점검

### 확인된 범위

저장소 전체 트리에서 확인한 핵심 파일은 Markdown 문서, `docs/index.html`, 이슈 템플릿, 그리고 `english-coach/SKILL.md`입니다. `english-coach` 디렉터리에는 `SKILL.md` 한 개만 있습니다. 확인한 소스에는 실행 파일, 셸 스크립트, 패키지 설치 스크립트, Claude Hook 설정, 자동 실행 Hook이 **없습니다**. `docs/index.html`도 정적 HTML과 CSS이며 인라인 JavaScript나 외부 스크립트 호출은 확인되지 않았습니다.

따라서 저장소 안에 숨겨진 로컬 명령 실행이나 Hook이 있다는 근거는 확인되지 않았습니다. 핵심 스킬은 모델에게 답변 형식과 교정 규칙을 지시하는 텍스트입니다.

### 네트워크와 설치 주의

네트워크 사용이 전혀 없는 패키지라고 설명할 수는 없습니다.

- `npx skills add ...`는 npm/npx 및 GitHub에서 스킬을 가져오는 설치 흐름이므로 설치 시 네트워크에 의존합니다.
- 릴리스 `.skill` 파일을 GitHub에서 내려받는 방법도 다운로드 시 네트워크를 사용합니다.
- 스킬이 활성화된 뒤의 대화는 사용 중인 Claude Code/Claude 서비스의 모델 통신을 거칩니다. 이 저장소의 `SKILL.md` 자체가 별도 외부 API 호출을 수행하는 코드는 아닙니다.
- 온라인에서 받은 `.skill` 파일은 배포 출처와 SHA-256 해시를 확인하고, 가능하면 압축·패키지 내용을 먼저 검사한 뒤 설치합니다. 원문 릴리스 페이지에는 `english-coach.skill`과 버전 파일의 SHA-256 해시가 제공됩니다.

개인정보 측면에서 이 저장소가 별도 수집 서버, 분석 SDK, 텔레메트리 코드를 포함한다는 내용은 확인되지 않았습니다. 다만 Claude에 입력한 대화가 사용 중인 Claude 환경의 처리·보존 정책을 따를 수 있으므로, 학습 예문에 비밀번호·고객 개인정보·기밀 문서를 넣지 않는 방식으로 사용합니다.

## 추천 여부

**조건부 추천: 텍스트 기반 영어 연습과 짧은 업무 작문에는 추천합니다.** 설치 구조가 단순하고 핵심 기능이 명확합니다. 답변을 먼저 제공한 뒤 최대 5개 수준의 교정과 한 가지 학습 포인트를 주는 방식은 매일 짧게 연습하려는 학습자와 영어 메시지를 다듬는 직장인에게 적합합니다. 교사와 튜터는 수업 중 피드백 예시와 반복 오류 관찰에 활용할 수 있습니다.

다음 목적에는 단독 도구로 추천하지 않습니다.

- 음성 녹음, 발음 채점, 억양 분석
- 체계적인 교과서 커리큘럼과 시험 대비
- 장문의 출판용 문서에 대한 완전한 줄 단위 편집
- 교사의 공식 평가나 학습 성취도 측정

## 원문 보존 및 출처

이 문서는 원문의 내용을 한국어로 설명한 현지화 문서입니다. 기술명, 명령어, 파일명, 오류 태그는 원문과의 대조를 위해 영어를 유지했습니다. 원문 사실이 바뀌었을 때는 번역문보다 다음 원문을 우선 확인합니다.

- [GitHub 저장소](https://github.com/tianmind-studio/english-coach)
- [영문 README](https://github.com/tianmind-studio/english-coach/blob/main/README.md)
- [핵심 SKILL.md 원문](https://github.com/tianmind-studio/english-coach/blob/main/english-coach/SKILL.md)
- [실전 채팅 시나리오](https://github.com/tianmind-studio/english-coach/blob/main/examples/chat-scenarios.md)
- [FAQ](https://github.com/tianmind-studio/english-coach/blob/main/FAQ.md)
- [원본 LICENSE](https://github.com/tianmind-studio/english-coach/blob/main/LICENSE)
- [GitHub 저장소 API 메타데이터](https://api.github.com/repos/tianmind-studio/english-coach)
- [최근 커밋 API](https://api.github.com/repos/tianmind-studio/english-coach/commits?per_page=10)
- [최신 릴리스 API](https://api.github.com/repos/tianmind-studio/english-coach/releases/latest)
