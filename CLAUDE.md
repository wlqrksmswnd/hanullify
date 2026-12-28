# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

사진의 픽셀 위치만 옮겨 목표 사진(기본값은 친구 얼굴)처럼 만들고 GIF로 저장하는 장난용 웹페이지다. 제품 결정, 화면 용어, 채택하지 않은 디자인은 `PRODUCT.md`에 있으니 화면을 바꾸기 전에 읽는다.

## 실행과 확인

빌드, 의존성, 린트, 테스트 스위트가 없다. `index.html`을 더블클릭하면 실행되고, `file://`에서도 모든 기능이 동작해야 한다. 그래서 상대 경로 `fetch`, ES 모듈, 외부 Worker 파일은 쓸 수 없다.

변환 엔진은 DOM 없이 Node에서 돌려볼 수 있다 (Bash에서 실행).

```bash
node -e '
const core = require("fs").readFileSync("index.html", "utf8").match(/<script id="core">([\s\S]*?)<\/script>/)[1];
const { match, encodeGif, CELLS } = new Function(core + ";return { match, encodeGif, CELLS }")();
const noise = () => Uint8Array.from({ length: CELLS * 3 }, () => Math.random() * 256);
const src = noise(), perm = match(src, noise(), new Float64Array(CELLS).fill(255), () => {});
console.log("permutation:", new Set(perm).size === CELLS, "gif bytes:", encodeGif(src, perm, 860, () => {}).length);'
```

- 화면 동작은 실제 브라우저에서 확인한다. 페이지가 숨겨진 상태면 `requestAnimationFrame`이 멈춰 "변신하는 중"에서 끝나지 않는다. 헤드리스 Edge에서 이 문제가 간헐적으로 생겼고, CDP `Emulation.setFocusEmulationEnabled`를 켜서 해결했다.
- `index.html`의 `DEFAULT_TARGET` 줄은 긴 base64다. 읽을 때는 `cut -c1-200 index.html`처럼 줄을 자른다.

## 구조

`index.html` 안에 스크립트가 두 개 있다.

**`<script id="core">`: 변환 엔진.** 메인 화면에서도 쓰고, 같은 텍스트를 Blob으로 만들어 Worker로도 실행한다. 따라서 이 안에서는 DOM이나 두 번째 스크립트의 변수를 쓰면 안 된다. 파일 끝의 `self.onmessage`는 Worker일 때만 켜진다.

1. `match`: 128×128칸에서 무작위로 두 칸을 골라 전체 비용이 줄 때만 바꾼다. 비용은 색 차이 × 칸별 가중치 + 이동 거리 벌점이다. 결과 `perm[목표 칸] = 원본 칸`은 항상 순열이어야 한다.
2. `Sim`: `perm`을 받아 칸들이 목적지로 흘러가는 움직임을 계산한다. `render`는 출력 픽셀마다 가장 가까운 칸의 번호를 채운다.
3. `encodeGif`: 같은 `Sim`을 다시 돌려 GIF를 만든다. 칸의 색이 변하지 않으므로 모든 프레임이 팔레트 하나를 같이 쓰고, 색 번호 255는 "이전 프레임과 같음"을 뜻하는 투명색이다.

화면 재생과 GIF는 `Sim`을 공유하지만 속도는 따로 정해져 있다. 화면은 `play`의 초당 120단계, GIF는 `STEPS_PER_FRAME` × 초당 20프레임이다. 한쪽을 바꾸면 다른 쪽도 맞춘다.

`PROXIMITY`는 닮은 정도를 정한다. 원본 obamify의 13에서는 원본 사진의 흔적이 많이 남아서 0.5로 낮췄다.

**두 번째 스크립트: 화면.**

- 상태는 `empty → ready → matching → playing → done → saving`이고, 사진이 바뀌면 `stale`이 된다. 상태별 문구와 결과창을 눌렀을 때의 동작은 `VIEW` 표와 `enter()`에서만 정한다.
- 창(`<dialog>`)은 `dlgS` 바꿀 사진과 `dlgT` 목표 사진이고, `open()`으로 한 번에 하나만 연다. 변신이 끝나면 `reveal()`이 화면 안의 카드(`card`)를 보여주고, 상태가 바뀌면 `enter()`가 숨긴다.
- 사진이나 얼굴 영역을 바꾸는 코드는 반드시 `changed()`를 거친다. 여기서 이전 결과를 버리기 때문에 예전 사진의 GIF가 저장되지 않는다.
- `stop()`은 `job` 번호를 올려 진행 중인 Worker와 애니메이션을 무효로 만든다. 새 비동기 작업도 이 번호를 확인해야 한다.
- 코드의 `S`는 바꿀 사진, `T`는 목표 사진이다. 요소 id(`cS`, `cT`, `zS` 등)도 이 규칙을 따른다.
- 얼굴 영역은 `faceWeights()`에서 `match`의 가중치가 된다. 기본 사진을 바꾸면 `DEFAULT_TARGET`과 함께 `FACE_DEFAULT`도 새 얼굴에 맞춰야 한다.

## 주의할 점

- 저장소는 공개이고, `main`에 푸시하면 GitHub Pages(https://wlqrksmswnd.github.io/hanullify/)에 바로 배포된다. `index.html`에는 실제 친구의 얼굴 사진이 들어 있다. 다른 사람의 사진이나 개인정보를 새로 넣기 전에는 사용자에게 먼저 묻는다.
- 비용 계산, 교환 탐색, 움직임 계산은 obamify(MIT)에서 옮겨 왔다. `index.html`의 출처 주석과 `LICENSE-obamify.txt`를 지우지 않는다.
