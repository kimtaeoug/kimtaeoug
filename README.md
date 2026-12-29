# 김태욱 · AI Native Product Engineer

Flutter 앱과 웹 서비스를 기획하고 서버 개발과 배포까지 해 왔습니다. 앱 마켓에서 휴대폰 인증을 누르자 작성 중이던 신청서가 저장되지 않았습니다. 서버가 최종 제출 때 필요한 정보까지 요구하고 있어 임시 저장과 제출의 검사 기준을 나눴습니다.

## [CloudSpend Agent](https://github.com/kimtaeoug/AI-Agentic-Hackathon) · 추천은 모델이, 결제 승인은 서버가

여러 공급자의 API 견적을 비교해 구매하는 에이전트입니다. 해커톤에서 기획과 설계부터 구현, 테스트, 시연까지 주도했습니다. 코드는 Claude와 함께 작성했습니다.

| 서버가 확인한 조건 | 실행 결과 | 근거 |
| --- | --- | --- |
| Gemini 추천 0.05달러, 건별 한도 0.04달러 | 결제 호출 전 차단 | [차단 화면](https://github.com/kimtaeoug/AI-Agentic-Hackathon/blob/74055f5a92d20fd47c662a23aa33c440d8e8d898/submission/CloudSpend-Agent-Policy-Blocked-Evidence.png) |
| 별도 Devnet 시연에서 정책 통과 | 고정 금액 0.001 SOL 전송 후 영수증 확인 | [성공 화면](https://github.com/kimtaeoug/AI-Agentic-Hackathon/blob/74055f5a92d20fd47c662a23aa33c440d8e8d898/submission/CloudSpend-Agent-Devnet-Evidence.png) · [실행 기록](https://github.com/kimtaeoug/AI-Agentic-Hackathon/blob/74055f5a92d20fd47c662a23aa33c440d8e8d898/submission/DEVNET_PAYMENT_PROOF.md) |

서버는 응답 형식이 맞는지, 빠진 견적은 없는지 먼저 살핍니다. 허용된 공급자의 견적이 건별 한도와 남은 예산 안에 들어와야 결제를 진행합니다. 해커톤 때는 주문을 메모리에만 저장해서 서버를 재시작하면 이전 주문을 구분할 수 없었습니다.

[추천 검증 테스트](https://github.com/kimtaeoug/AI-Agentic-Hackathon/blob/74055f5a92d20fd47c662a23aa33c440d8e8d898/apps/web/lib/recommender.test.ts) · [주문과 재시도 테스트](https://github.com/kimtaeoug/AI-Agentic-Hackathon/blob/74055f5a92d20fd47c662a23aa33c440d8e8d898/apps/web/lib/procurement.test.ts) · [3분 시연 영상 파일](https://github.com/kimtaeoug/AI-Agentic-Hackathon/blob/74055f5a92d20fd47c662a23aa33c440d8e8d898/submission/CloudSpend-Agent-3min-KO-FINAL.mp4) · [발표 자료](https://github.com/kimtaeoug/AI-Agentic-Hackathon/blob/74055f5a92d20fd47c662a23aa33c440d8e8d898/submission/CloudSpend-Agent-Hackathon-KO-DEVNET-FINAL.pdf)

### 해커톤 이후에 시험한 두 가지

가장 빠른 견적이 5센트이고 건별 한도는 3센트인 경우, 처음에는 주문을 바로 중단했습니다. 700ms만 더 기다리면 3센트짜리 견적도 기한을 지킬 수 있는데, 사용자는 그 사실을 알 방법이 없었습니다.

그래서 대안의 가격과 응답 시간을 보여 주고 사용자가 다시 선택할 때까지 기다리도록 바꿨습니다. 주문 기록이 사라지는 문제도 함께 살펴봤습니다.

- **가상 요청 80건** · 대안이 남은 30건은 다른 견적을 안내했고, 우선순위가 모호한 10건은 무엇을 우선할지 되물었습니다. 한도를 넘긴 승인은 없었습니다.
- **동시 요청 12건** · 같은 주문을 SQLite에 동시에 기록하는 실험을 10회 반복했습니다. 매번 주문은 1건만 생겼고 새 프로세스에서도 대기 상태를 읽을 수 있었습니다.

두 실험은 Codex로 만든 오프라인 예제에서 진행했습니다. 모델 호출과 실제 결제 없이 주문 처리 규칙만 시험했습니다.

## 구현과 리뷰가 같은 실수를 했을 때

Claude와 Codex에 구현과 리뷰를 나눠 맡겼는데 둘 다 수정 전 요구사항을 읽고 있었습니다. 두 파일을 서로 비교해도 차이가 없었습니다. 그 뒤로는 각 도구가 읽은 파일의 경로와 해시를 기록하고 최신 원문과 대조합니다. 기능을 시험할 때는 같은 신청서로 저장과 제출을 각각 시도해 결과를 비교합니다.

[AI Skills](https://github.com/kimtaeoug/ai_skills)에는 기존 코드와 커밋에서 개발 규칙을 찾는 스킬을 정리했습니다. 규칙마다 근거 파일이나 커밋을 남기고, 이력이 부족하면 판단을 보류합니다. [규칙 추출 기준](https://github.com/kimtaeoug/ai_skills/blob/main/repo-convention-extractor/SKILL.md) · 이 저장소의 den363은 제가 사용한 커밋 이름입니다.

## 제품 개발 경험

- **사내 HR**　직책에 따라 볼 수 있는 기록의 범위를 정했습니다. 기록을 수정하려면 관리 권한을 따로 받아야 합니다.
- **[Tunegem](https://github.com/kimtaeoug/tunegem)**　영상 처리와 홈 화면 운영 기능을 개발했습니다.
- **[DepRx / Sham](https://github.com/kimtaeoug/DepRxProject)**　두 임상 앱의 공통 구조와 앱별 기능을 분리했습니다.

Flutter · Dart · TypeScript · Next.js · NestJS · PostgreSQL · Playwright

[tkdldjs312@naver.com](mailto:tkdldjs312@naver.com)
