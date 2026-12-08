# 팀 하네스

8명이 각자 AI 코딩 에이전트를 써도 결과물이 일관되게 나오게 하는 플러그인이다. 최상위에 `skills/`와 `agents/`만 있다.

- 하네스는 일하는 방식을 정한다. 작업 지시, 변경의 범위, 커밋과 PR, 리뷰, 완료 확인, 앱 검증, 보안이 해당한다.
- 코드의 모양은 정하지 않는다. 포맷, 이름, 구조의 규칙은 코드베이스 안에 있고 lint와 SonarQube가 강제한다.
- 스크립트는 없다. 스킬은 무엇을 확인하고 무엇을 남길지를 적고, 수단은 AI가 고른다.
- 앱을 띄우고 조작하는 법은 프로젝트마다 다르므로 하네스에 두지 않는다. 프로젝트의 검증 스킬과 기능 맵에 둔다. 하네스는 그것을 만드는 법과 무엇이 증명인지를 정한다.

## 구조

```
team-harness/
├── agents/
│   ├── team-agent.md           작업을 맡는 위임 에이전트
│   ├── code-reviewer.md        읽기 전용 리뷰 에이전트
│   └── done-verifier.md        완료 판정 에이전트
├── skills/
│   ├── team-mode/              진입 스킬. 플레이북 10개와 worker.md
│   ├── task-brief/             작업 지시 양식
│   ├── in-your-own-words/      지시를 자기 말로 다시 적기
│   ├── how/                    코드가 어떻게 동작하는지 읽기
│   ├── why/                    코드가 왜 이렇게 됐는지 기록에서 찾기
│   ├── tdd/                    버그 수정 전에 실패하는 테스트 쓰기
│   ├── blast-radius/           변경이 다른 곳을 깨뜨리는지 확인
│   ├── change-history/         커밋, ADR, 연결 규칙
│   ├── pull-requests/          PR, 리뷰, 병합 조건
│   ├── ownership-and-branches/ 담당자, 브랜치, 동시 수정
│   ├── security/               비밀 정보, AI 금지 작업
│   ├── definition-of-done/     완료 조건, 자체 점검, 보고 형식
│   ├── app-verification/       앱을 조작해 동작을 증명하는 기준과 보고 형식
│   ├── create-verification-skill/    프로젝트의 검증 스킬과 기능 맵 만들기
│   ├── maintain-verification-skill/  검증 스킬과 기능 맵을 앱에 맞추기
│   ├── correct/                반복되는 실수를 막는 제안
│   ├── reflect/                끝난 작업에서 교훈 고르기
│   └── principle-*/            원칙 스킬 12개
├── plugin.json
├── .cursor-plugin/plugin.json
├── NOTICE.md                   라이선스 고지
└── README.md
```

## 쓰는 법

1. 각자 쓰는 AI 도구에 이 플러그인을 설치한다. Claude Code에서는 다음 두 줄을 실행한다. 다른 도구의 설치 명령: 도구 확정 후 작성.

   ```
   /plugin marketplace add chong-myung/team-harness
   /plugin install team-harness@team-harness
   ```

2. 프로젝트마다 한 번, 사람이 `/create-verification-skill`로 검증 스킬과 기능 맵을 만든다. 그 뒤로 AI는 바뀐 동작을 그 스킬로 앱에서 확인한다.
3. 작업을 시작할 때 `/team-mode <목적과 완료 조건>`으로 시작한다. **team-mode** 스킬이 작업을 플레이북에 맞추고 필요한 스킬을 가리킨다.

작업 지시를 쓰는 법은 **task-brief** 스킬에 있다.

## 규칙이 지켜지게 하는 것

| 수단 | 맡는 것 |
| --- | --- |
| lint와 SonarQube | 포맷, 이름, 중복, 복잡도. 통과가 완료 조건이고 병합 조건이다 (DOD-2, MG-1) |
| 앱 검증 | 사용자가 보는 동작. 프로젝트의 검증 스킬과 기능 맵으로 앱을 조작하고 증거를 남긴다 (DOD-3). 무엇이 증명인지는 **app-verification** 스킬의 VER 규칙이 정한다 |
| AI의 자체 점검 | 범위, 테스트, 억제 표시, 비밀 값, 기능 맵 갱신, 커밋과 PR 형식 (DOD-4) |
| `done-verifier` 에이전트 | 코드를 쓰지 않은 에이전트가 완료 조건과 자체 점검을 다시 확인하고 앱을 직접 조작해 본다 |
| 사람의 리뷰 | 도구가 보지 못하는 것. 승인은 사람만 한다 (RV-3, RV-9) |

AI는 lint와 SonarQube의 지적을 억제 표시나 설정 변경으로 없애지 않는다 (AI-2).

## 규칙을 바꾸기

스킬을 각자 고치지 않는다. **correct** 스킬로 제안을 만들어 팀에 낸다.

## 확정 후 작성할 것

각 스킬에 "확정 후 작성"으로 표시되어 있다. 이 말을 검색하면 모두 나온다.

- AI 도구: 플러그인 설치 명령, 에이전트의 모델, 비밀 파일 접근 차단, 승인된 AI 서비스
- lint와 SonarQube: 돌리는 방법, 분석이 도는 곳, 품질 게이트 조건
- 호스팅: 병합 보호, 담당자 승인 강제, 이슈 ID 표기
- 스택: 테스트와 빌드, 계약 파일의 위치
- 프로젝트: 검증 스킬과 기능 맵, 증거를 두는 곳, 기능 맵 점검의 주기
