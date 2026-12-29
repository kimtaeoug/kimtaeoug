# 김태욱 · AI Native Product Engineer

Flutter 앱과 웹 서비스를 만들고, 서버 설계부터 배포까지 담당해 왔습니다. Claude와 Codex에 구현과 리뷰를 나눠 맡기고, 제가 정한 업무 규칙대로 동작하는지 테스트합니다.

한번은 구현과 리뷰가 모두 같은 구버전 요구사항을 참고하고 있었습니다. 이후 두 도구가 읽은 파일의 경로와 해시를 기록하고, 원문을 바꿨을 때 변경 사항이 양쪽에 반영되는지 확인했습니다.

## 공개 프로젝트

### [CloudSpend Agent](https://github.com/kimtaeoug/AI-Agentic-Hackathon) · 모델의 제안과 결제 권한 분리

API 공급자의 견적을 비교하는 구매 에이전트입니다. Gemini는 후보별 장단점과 선택 이유를 반환합니다. 서버는 응답 형식과 견적 누락 여부를 확인하고, 지출 정책을 통과한 주문만 결제 단계로 보냅니다.

**확인할 장면**　모델이 공급자를 골라도 정책을 벗어난 요청은 차단됩니다. 아래 샌드박스 기록은 실자금을 쓰지 않은 결제 흐름 검증입니다.

[3분 시연 영상 파일](https://github.com/kimtaeoug/AI-Agentic-Hackathon/blob/main/submission/CloudSpend-Agent-3min-KO-FINAL.mp4) · [설계 자료 PDF](https://github.com/kimtaeoug/AI-Agentic-Hackathon/blob/main/submission/CloudSpend-Agent-Hackathon-KO-DEVNET-FINAL.pdf) · [샌드박스 검증 기록](https://github.com/kimtaeoug/AI-Agentic-Hackathon/blob/main/submission/PAY_SANDBOX_VERIFICATION.md)

### [AI Skills](https://github.com/kimtaeoug/ai_skills) · 저장소에서 개발 규칙 찾기

기존 프로젝트에 AI를 투입할 때 어떤 규칙을 따르게 할지 정리하는 네 가지 스킬입니다. 코드 구조, 커밋 이력, 패키지 관리 방식, 코드 스타일을 분석합니다.

각 규칙에 파일 위치나 커밋 해시를 붙입니다. 확인할 이력이 부족하면 규칙을 추측하지 않고 근거 부족으로 표시합니다.

[분석 기준과 출력 형식](https://github.com/kimtaeoug/ai_skills/blob/main/repo-convention-extractor/SKILL.md) · [사용 방법](https://github.com/kimtaeoug/ai_skills#readme)

## 제품 개발 경험

| 제품 | 직접 설계하고 확인한 부분 |
| --- | --- |
| 앱 마켓 | 입점 신청서의 임시 저장과 최종 제출 API를 분리하고 개인과 기업의 필수 항목을 각각 검증했습니다. |
| 사내 HR 플랫폼 | 직책에 따른 조회 범위와 관리 권한을 분리했습니다. 같은 계정으로 다른 조직의 기록에 접근할 수 없는지 확인했습니다. |
| Flutter 앱 | [Tunegem](https://github.com/kimtaeoug/tunegem)에서 영상 처리와 홈 화면 운영을, [DepRx / Sham](https://github.com/kimtaeoug/DepRxProject)에서 임상 앱의 공통 구조와 기능 분리를 다뤘습니다. |

**주요 기술**　Flutter · Dart · TypeScript · Next.js · NestJS · PostgreSQL · Playwright

**연락처**　[312tkdldjs@gmail.com](mailto:312tkdldjs@gmail.com)
