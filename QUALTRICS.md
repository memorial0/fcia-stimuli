# Qualtrics 연동 가이드

두 프로토타입(`proto_game.html`, `proto_recipe.html`)을 Qualtrics 설문에 임베드하고,
조건을 집단간 무작위 배정하며, 광고 내 행동 로그를 응답에 묶는 방법.

자기보고 측정(유능감·광고태도 등)은 **프로토가 아니라 Qualtrics 설문 문항**에 둡니다.
프로토는 (1) 자극 제시 + (2) 행동 로그 전송만 담당합니다.

---

## 1. 파일 호스팅

`.html`은 정적 호스팅이 필요합니다 (GitHub Pages / Netlify / 학교 웹서버 등).
Qualtrics "그래픽 라이브러리" 업로드는 HTML 실행이 막힐 수 있으니 외부 정적 호스팅을 권장.

예: `https://YOUR_HOST/proto_game.html`, `https://YOUR_HOST/proto_recipe.html`

---

## 2. 조건 배정 (Survey Flow)

요인: **mode (P/R/F)** × **product (game/recipe)** = 6셀. 둘 다 집단간이면:

1. **Embedded Data** 블록을 맨 위에 추가하고 다음을 빈 값으로 선언:
   `ad_product`, `ad_mode`, `ad_outcome`, `ad_reaction_ms`,
   `ad_jumps`, `ad_falls`, `ad_duration_ms`, `ad_events_json`
2. **Randomizer** 추가 → "Evenly Present Elements" → mode용 3개 분기:
   각 분기에서 Embedded Data `ad_mode` = `P` / `R` / `F` 설정.
3. product도 집단간이면 또 하나의 Randomizer로 `ad_file` = `proto_game.html` /
   `proto_recipe.html` (또는 product별 블록을 따로 운영).

> 한 참가자는 한 셀만 봅니다 → 요구특성·이월효과 차단(CLAUDE.md / Shadish).

---

## 3. 자극 문항 (iframe 임베드)

질문 하나 만들고(Text/Graphic), HTML 보기에서:

```html
<iframe
  src="https://YOUR_HOST/${e://Field/ad_file}?mode=${e://Field/ad_mode}"
  style="width:360px; height:760px; max-width:100%; border:0; border-radius:18px;"
  scrolling="no"></iframe>
```

product를 셀로 나누지 않을 경우 `src`에 파일명을 직접 박아도 됩니다
(`proto_game.html?mode=${e://Field/ad_mode}`). 조건은 `?mode=`로만 들어가며,
프로토는 이를 읽고 없으면 기본값 R로 폴백합니다.

---

## 4. 로그 수신 (질문 JavaScript)

같은 질문의 JavaScript에 붙여넣기. 광고가 끝나면(CTA 클릭=completed / 스킵=skipped)
프로토가 `postMessage`로 결과를 보내고, 아래 리스너가 Embedded Data에 기록합니다.

```javascript
Qualtrics.SurveyEngine.addOnload(function () {
  var qthis = this;
  function onMsg(e) {
    var d = e.data;
    if (!d || d.type !== "AD_RESULT") return;
    Qualtrics.SurveyEngine.setEmbeddedData("ad_product",     d.product);
    Qualtrics.SurveyEngine.setEmbeddedData("ad_mode",        d.mode);
    Qualtrics.SurveyEngine.setEmbeddedData("ad_outcome",     d.outcome);
    Qualtrics.SurveyEngine.setEmbeddedData("ad_reaction_ms", d.reaction_ms);
    Qualtrics.SurveyEngine.setEmbeddedData("ad_jumps",       d.jumps);
    Qualtrics.SurveyEngine.setEmbeddedData("ad_falls",       d.falls);
    Qualtrics.SurveyEngine.setEmbeddedData("ad_duration_ms", d.duration_ms);
    Qualtrics.SurveyEngine.setEmbeddedData("ad_events_json", d.events_json);
    window.removeEventListener("message", onMsg);
    // 자동 다음 페이지로 넘기려면 주석 해제:
    // qthis.clickNextButton();
  }
  window.addEventListener("message", onMsg);
});
```

`postMessage`는 교차 출처(iframe=YOUR_HOST → 부모=qualtrics.com)에서 동작합니다.

---

## 5. 전송 페이로드 (참고)

```jsonc
{
  "type": "AD_RESULT",
  "product": "game",          // 또는 "recipe" — 어느 파일인지
  "mode": "R",                // P | R | F
  "outcome": "completed",     // completed(CTA) | skipped(✕)
  "reaction_ms": 842,         // R에서만 (프롬프트→탭), 그 외 null
  "jumps": null,              // F에서만 점프 횟수
  "falls": null,              // F에서만 실패 횟수
  "duration_ms": 7310,        // 런 시작~종료
  "events": [ /* 이번 런 전체 이벤트 */ ],
  "events_json": "[...]"      // 위를 문자열화 (Embedded Data용)
}
```

---

## 6. 폴백 & 주의

- **폴백:** postMessage가 막히는 환경이면 프로토가 `window.__AD_RESULT__`에 같은
  페이로드를 남깁니다. Web Service / 커스텀 코드로 폴링해 읽을 수 있습니다.
- **`events_json` 크기:** Embedded Data 필드 한도(약 20k자)를 넘지 않도록 — 한 런은
  보통 이벤트 6~12개라 문제없지만, QA 리플레이로 길어지면 요약 필드만 저장하세요.
- **종료 시점:** 참가자가 CTA나 ✕를 누르지 않고 페이지를 넘기면 전송이 안 됩니다.
  필요하면 "광고를 끝까지 본 뒤 다음" 안내 + (4)의 `clickNextButton()` 자동 전진 사용.
- **두 프로토 동등성:** 브리지 코드는 두 파일에 동일하며, 차이는 `PRODUCT` 값(game/recipe)뿐.
