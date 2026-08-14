# Proposal Studio

RFP를 읽고 제안 덱을 만드는 **Windows 데스크톱 스튜디오**입니다.
공고문·과업지시서·참고자료를 넣으면 목차를 세우고, 내용을 채우고, 테마를 입혀 **PDF와 PPTX**로 내보냅니다.

> 이 저장소는 **설치 파일 배포와 문의 접수 전용**입니다. 제품 소스 코드는 들어 있지 않습니다.

## 내려받기

| | |
|---|---|
| **설치 파일** | [최신 릴리스](https://github.com/woori-doweb/proposal-studio-releases/releases/latest) |
| **소개** | https://studio.orchestration.kr |
| **사용 설명서** | https://studio.orchestration.kr/manual |

Windows 10 · 11 (64비트)에서 동작합니다. Node.js 같은 별도 프로그램을 미리 설치할 필요는 없습니다.

## 시작하기

1. 위 링크에서 설치 파일을 내려받아 실행합니다.
2. 앱 설정에 `psk_`로 시작하는 **이용 키**를 넣습니다. 키는 관리자 승인 후 전달됩니다.
3. 설정 → 엔진에서 AI 도구(Claude Code · Codex CLI · Gemini CLI)가 **설치됨**으로 표시되는지 확인합니다.

자세한 절차는 [사용 설명서 — 설치와 첫 실행](https://studio.orchestration.kr/manual#/install)에 화면과 함께 있습니다.

## 문제가 생겼거나 궁금한 점이 있다면

**[Issues](https://github.com/woori-doweb/proposal-studio-releases/issues)에 남겨 주세요.**

| 상황 | 서식 |
|---|---|
| 앱이 죽거나 결과물이 이상하다 | [문제 신고](https://github.com/woori-doweb/proposal-studio-releases/issues/new?template=bug.yml) |
| 쓰는 방법을 모르겠다 | [사용 질문](https://github.com/woori-doweb/proposal-studio-releases/issues/new?template=question.yml) |
| 이런 기능이 있으면 좋겠다 | [기능 제안](https://github.com/woori-doweb/proposal-studio-releases/issues/new?template=idea.yml) |

먼저 [사용 설명서 — 문제가 생겼을 때](https://studio.orchestration.kr/manual#/troubleshoot)를 확인하시면
자주 나오는 증상은 바로 해결할 수 있습니다.

### 남기실 때 알아두실 점

글을 남기려면 **GitHub 계정이 필요합니다**(무료). 계정 만들기가 어려우시면 담당자에게 직접 연락하셔도 됩니다.

### 남기실 때 주의

제안서 내용에는 발주처·금액·인력 정보가 들어 있습니다.
**공개 저장소이므로 화면을 붙이실 때 가려 주세요.** 필요하면 해당 부분을 지우고 올리셔도 됩니다.

## 알아두실 점

- 베타 기간에는 **이용료가 청구되지 않습니다**.
- 문장을 만들어 내는 작업은 PC에 설치된 AI 도구를 통해 수행되며, 해당 도구의 이용료는 사용자 부담입니다.
- **제안서 내용은 사용자 PC에 저장되며 서버로 올라가지 않습니다.** 서버는 이용 자격 확인만 합니다.
- 이용 키가 만료되거나 확인되지 않아도 **이미 만든 문서의 열람과 내보내기는 계속 가능합니다**.
- 현재 macOS는 지원하지 않습니다.
