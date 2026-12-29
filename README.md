# 김태욱 · AI Native Product Engineer

Flutter 앱과 웹 서비스를 기획하고 서버 구현부터 배포까지 직접 해 왔습니다. 앱 마켓에서는 휴대폰 인증을 시작하면 작성 중인 신청서가 저장되지 않는 원인을 찾아 임시 저장과 최종 제출의 검증 규칙을 나눴습니다.

## [CloudSpend Agent](https://github.com/kimtaeoug/AI-Agentic-Hackathon) · 추천은 모델이, 결제 승인은 서버가

API 공급자 견적을 비교하는 구매 에이전트입니다. 기획과 설계부터 구현, 테스트, 시연까지 주도했고 Claude와 함께 코드를 작성했습니다.

| 서버가 확인한 조건 | 실행 결과 | 근거 |
| --- | --- | --- |
| Gemini 추천 0.05달러, 건별 한도 0.04달러 | 결제 호출 전 차단 | [차단 화면](https://github.com/kimtaeoug/AI-Agentic-Hackathon/blob/74055f5a92d20fd47c662a23aa33c440d8e8d898/submission/CloudSpend-Agent-Policy-Blocked-Evidence.png) |
| 별도 Devnet 시연에서 정책 통과 | 고정 금액 0.001 SOL 전송 후 영수증 확인 | [성공 화면](https://github.com/kimtaeoug/AI-Agentic-Hackathon/blob/74055f5a92d20fd47c662a23aa33c440d8e8d898/submission/CloudSpend-Agent-Devnet-Evidence.png) · [실행 기록](https://github.com/kimtaeoug/AI-Agentic-Hackathon/blob/74055f5a92d20fd47c662a23aa33c440d8e8d898/submission/DEVNET_PAYMENT_PROOF.md) |

서버에서 응답 형식과 견적 누락, 허용 공급자, 건별 한도와 잔여 예산을 확인합니다. 주문을 메모리에 저장하는 MVP라 서버를 재시작하면 중복 검사 기록이 사라집니다.

[추천 검증 테스트](https://github.com/kimtaeoug/AI-Agentic-Hackathon/blob/74055f5a92d20fd47c662a23aa33c440d8e8d898/apps/web/lib/recommender.test.ts) · [주문과 재시도 테스트](https://github.com/kimtaeoug/AI-Agentic-Hackathon/blob/74055f5a92d20fd47c662a23aa33c440d8e8d898/apps/web/lib/procurement.test.ts) · [3분 시연 영상 파일](https://github.com/kimtaeoug/AI-Agentic-Hackathon/blob/74055f5a92d20fd47c662a23aa33c440d8e8d898/submission/CloudSpend-Agent-3min-KO-FINAL.mp4) · [발표 자료](https://github.com/kimtaeoug/AI-Agentic-Hackathon/blob/74055f5a92d20fd47c662a23aa33c440d8e8d898/submission/CloudSpend-Agent-Hackathon-KO-DEVNET-FINAL.pdf)

### 한도를 넘긴 추천을 거절한 다음에는?

가장 빠른 견적이 5센트인데 한도는 3센트라면 승인을 멈춥니다. 3센트짜리 견적이 700ms 더 걸려도 기한을 지킨다면, 그 차이를 보여 주고 다시 선택할 때까지 기다립니다.

해커톤 이후 Codex로 만든 별도 오프라인 예제에서 다음 두 가지를 확인했습니다.

- **견적 80건** · 대안이 남은 30건은 재선택을 안내하고, 우선순위가 모호한 10건은 먼저 질문했습니다. 한도를 넘긴 승인은 없었습니다.
- **동시 요청 12건** · SQLite에 같은 주문을 동시에 기록하는 실험을 10회 반복했습니다. 매번 주문 1건만 생성됐고, 새 프로세스에서도 대기 상태를 확인했습니다.

가상 입력과 규칙으로 확인한 결과입니다. Gemini의 추천 정확도와 실제 결제 성공률은 측정하지 않았습니다.

## 구현과 리뷰가 같은 실수를 했을 때

Claude와 Codex에 구현과 리뷰를 나눠 맡겼는데 둘 다 구버전 요구사항을 읽었습니다. 이후 두 도구가 참조한 파일의 경로와 해시를 기록했습니다. 원문을 바꿨을 때 양쪽에서 변경 사항을 읽는지 확인하고, 실제 동작은 업무 규칙에 따라 따로 테스트했습니다.

[AI Skills](https://github.com/kimtaeoug/ai_skills)에는 기존 코드와 커밋에서 개발 규칙을 찾는 스킬을 정리했습니다. 규칙마다 근거 파일이나 커밋을 남기고, 이력이 부족하면 판단을 보류합니다. [규칙 추출 기준](https://github.com/kimtaeoug/ai_skills/blob/main/repo-convention-extractor/SKILL.md) · 이 저장소의 den363은 제가 사용한 커밋 이름입니다.

## 제품 개발 경험

- **사내 HR**　직책에 따른 조회 범위와 관리 권한을 분리하고 다른 조직의 기록을 변경할 수 없는지 확인했습니다.
- **[Tunegem](https://github.com/kimtaeoug/tunegem)**　영상 처리와 홈 화면 운영 기능을 개발했습니다.
- **[DepRx / Sham](https://github.com/kimtaeoug/DepRxProject)**　두 임상 앱의 공통 구조와 앱별 기능을 분리했습니다.

Flutter · Dart · TypeScript · Next.js · NestJS · PostgreSQL · Playwright

[tkdldjs312@naver.com](mailto:tkdldjs312@naver.com)
