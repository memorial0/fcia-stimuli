# FCIA Stimuli

광고 효과 연구용 인터랙티브 광고 프로토타입(자극). 모바일 세로형, 단일 self-contained HTML,
바닐라 JS + Canvas 2D. 두 제품 × 세 조건을 **동일 엔진**으로 제시합니다.

## 제품 (스티뮬라이)
- **`proto_game.html`** — JellyHop, 캐주얼 게임 (쾌락재 → 변형형 소구)
- **`proto_recipe.html`** — DishUp, 레시피 앱 (실용재 → 정보형 소구)

레시피는 게임의 순수 재스킨입니다. 실패 심각도·구출 성공률·인터랙션 수(R=한 번의 탭)·
정보량·타이밍·로깅을 게임과 **동일하게** 유지하고, 제품 스킨과 소구만 다릅니다(H3 적합도
조절 검증 시 난이도 혼입 방지). 자세한 불변 제약은 [`CLAUDE.md`](CLAUDE.md).

## 조건 (P / R / F)
단일 `?mode=` 쿼리 파라미터로 배정하며, 없으면 기본 `R`:
- **P** 관전 — 구출이 자동으로 일어남
- **R** 되돌리기 — 되감기 후 사용자가 한 번의 탭으로 구출
- **F** 직접플레이 — 사용자가 런 전체를 직접 조작

예: `proto_game.html?mode=P`, `proto_recipe.html?mode=F`

## 로깅 / Qualtrics 연동
광고 종료 시(CTA 클릭 / 스킵) 행동 로그 + 요약 메트릭을 부모 프레임으로 `postMessage`
전송합니다. 임베드·조건 무작위 배정·Embedded Data 매핑은 [`QUALTRICS.md`](QUALTRICS.md).

## 호스팅
GitHub Pages로 서빙해 Qualtrics iframe에 임베드할 수 있습니다(활성화 시):
- `https://memorial0.github.io/fcia-stimuli/proto_game.html`
- `https://memorial0.github.io/fcia-stimuli/proto_recipe.html`

## 연구자용 도구 (QA)
각 파일에 조건 전환 토글과 접이식 이벤트 로그 패널("JSON 복사")이 포함되어 있습니다.
광고와 시각적으로 분리되어 있으며 자극의 일부가 아닙니다.
