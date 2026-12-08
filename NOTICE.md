# 출처와 라이선스

이 플러그인의 구조와 일부 스킬은 pstack(https://github.com/cursor/plugins/tree/main/pstack)을 따랐다. pstack은 MIT 라이선스로 배포된다. 아래 파일들은 pstack의 일부를 한국어로 옮기고 이 팀에 맞게 고쳐 쓴 것이다. 원문 그대로가 아니므로 원문이 필요하면 위 주소를 본다.

## 가져온 것

| 이 플러그인의 파일 | pstack의 원본 | 바꾼 점 |
| --- | --- | --- |
| 폴더 구조 (`skills/`, `agents/`, 두 매니페스트) | pstack의 구조 | 그대로 따랐다 |
| `skills/team-mode/SKILL.md`, `worker.md` | `skills/poteto-mode` | 라우터 스킬이라는 틀과 절 구성을 따랐다. 내용은 이 팀의 규칙으로 새로 썼다. 모델 이름과 특정 도구의 기능은 뺐다 |
| `skills/team-mode/playbooks/` 가운데 `investigation`, `bug-fix`, `feature`, `refactoring`, `opening-a-pr` | 같은 이름의 플레이북 | 단계 구성을 따르고 이 팀의 규칙 ID에 맞춰 고쳐 썼다 |
| `agents/team-agent.md` | `agents/poteto-agent.md` | 시작 전에 라우터 스킬을 읽는다는 틀을 따랐다 |
| `skills/in-your-own-words/` | `skills/in-your-own-words` | 한 문장이던 지시를 다섯 항목으로 풀고, 멈추고 물을 조건을 더했다 |
| `skills/how/` | `skills/how` | 특정 도구의 서브에이전트 설정을 빼고, 위치와 담당자를 묻는 질문의 근거와 보고 형식을 더했다 |
| `skills/why/` | `skills/why` | 이 팀의 커밋 형식과 ADR 규칙에 맞는 git 절차와 보고 형식을 더했다 |
| `skills/blast-radius/` | `skills/blast-radius` | 특정 프레임워크 예시와 여러 모델을 쓰는 단계를 뺐다 |
| `skills/tdd/` | `skills/tdd` | 한국어로 옮기고 지킬 것을 정리했다 |
| `skills/correct/` | `skills/correct` | 직접 고치는 대신 팀에 제안을 내도록 바꿨다 |
| `skills/reflect/` | `skills/reflect` | 스킬 파일을 고치는 대신 팀에 제안을 내도록 바꿨다 |
| `skills/create-verification-skill/`과 그 안의 기능 맵 예시 | `skills/create-verification-skill` | 한국어로 옮겼다. 만든 스킬을 두는 곳을 특정 도구에 묶지 않았다. 조작 방법을 유일한 길이 아니라 통한 방법의 기록으로 적게 했다. 예시를 화면과 API가 있는 앱으로 바꿨다 |
| `skills/maintain-verification-skill/` | `skills/maintain-verification-skill` | 한국어로 옮기고 이 팀의 PR 규칙에 맞췄다 |
| `skills/app-verification/` | `skills/create-verification-skill`의 증거 기준과 기능 맵 예시의 보고 규약 | 팀 공통 규칙(VER)과 검증 보고 양식으로 새로 썼다 |
| `skills/principle-*/` 12개 | 같은 이름의 원칙 스킬 | 한국어로 옮겼다 |

규칙 스킬의 여러 규칙도 pstack의 원칙과 플레이북에서 생각을 빌렸다. PR 본문의 항목 구성, "두 번 나온 실수부터 센다", "문서 규칙은 마지막 수단", "주장마다 확인과 추론을 구분한다"가 그렇다.

## 라이선스 전문

MIT License

Copyright (c) 2026 Lauren Tan

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
