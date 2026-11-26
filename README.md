# TinyTTS — 브라우저에서 동작하는 초경량 한국어 TTS

`index.html`과 `tinytts.wasm` 두 파일만으로 동작하는 정적 TTS 페이지입니다. 서버 측 처리나 외부 API 호출이 없고, 모델 추론은 전부 브라우저 안(WebAssembly)에서 일어납니다. 모델은 playmore.ai의 [Tiny TTS 쇼케이스](https://playmore.ai/showcase/tiny-tts)에서 제공하는 파일을 사용합니다.

---

## 1. 파일 구성

| 파일 | 크기 | 역할 |
|---|---:|---|
| `index.html` | ~29 KB | UI, 모델 로딩, Worker 구동, 오디오 재생, 오류 처리 |
| `tinytts.wasm` | ~6.3 MB | 추론 엔진(wasm-bindgen) + 가중치 + 영어 발음 테이블 + JS 런타임 |

추가 파일이나 빌드 단계는 없습니다.

---

## 2. 실행 방법

### 정적 서버로 실행 (권장)

```bash
python3 -m http.server 8000
# http://localhost:8000/index.html 접속
```

페이지는 같은 폴더의 `./tinytts.wasm`을 자동으로 읽습니다.

### 파일을 직접 열 때 (`file://`)

브라우저 보안상 `file://` 페이지에서 같은 폴더의 파일을 `fetch()`할 수 없습니다. 이 경우 **WASM 파일 직접 선택** 버튼으로 `tinytts.wasm`을 지정하면 됩니다. 이때도 외부 네트워크 요청은 발생하지 않습니다.

### 사용 흐름

1. 텍스트 입력 (최대 500자, `⌘/Ctrl + Enter`로도 실행)
2. **음성 듣기** 클릭 → 모델 로드 → 초기화 → 문장별 합성 → 순차 재생
3. **정지**로 중단 가능. 합성이 끝나면 하단 플레이어로 재생하거나 WAV로 저장 가능
4. WebGPU를 지원하면 GPU, 아니면 CPU로 추론하며 배지에 표시됩니다

---

## 3. WASM 파일 구조

### 3.1 커스텀 섹션

`tinytts.wasm`은 일반적인 wasm 코드 섹션 외에 다음 커스텀 섹션을 품고 있습니다.

| 섹션 | 크기 | 내용 |
|---|---:|---|
| `runtime` | 15,821 B | wasm-bindgen JS 글루, 텍스트 전처리, WebGPU compute shader |
| `weights` | 4,733,715 B | 모델 가중치(헤더 JSON + int8 blob) |
| `english-rules` | 153,076 B | 영어 철자→음소 규칙 테이블 |
| `english-phones` | 291 B | 음소 목록 |
| `english-words` | 58,309 B | 영어 단어→한글 발음 예외 사전 |
| `target_features` | 227 B | simd128, bulk-memory, reference-types 등 컴파일러 기능 플래그 |

`runtime` 섹션은 ES 모듈 문법(`import.meta.url`)을 포함하고 있지만, 해당 표현은 경로 fallback에서만 쓰입니다. 페이지에서는 이를 리터럴 문자열로 치환해 **일반 Blob Worker**로 실행합니다.

### 3.2 export / import

**import**: `./engineko_ko_bg.js` 모듈의 26개 함수(`__wbg_call_*`, `__wbg_then_*`, `__wbg_resolve_*`, `__wbg_queueMicrotask_*`, `__wbg_startGpu_*`, `__wbindgen_init_externref_table` 등). 전부 `runtime` 섹션이 제공합니다.

**주요 export**:

| export | 설명 |
|---|---|
| `browserengine_new(ptr, len)` | 가중치 blob으로 엔진 생성 |
| `browserengine_synthesize(ptr, textPtr, len, voiceId, flag)` | 음성 합성, `Uint8Array`(WAV) 반환 |
| `browserengine_enable_gpu(ptr)` | WebGPU 초기화, `Promise<boolean>` |
| `browserengine_disable_gpu(ptr)` | CPU 모드 전환 |
| `reading(ptr, len)` | 텍스트 정규화(숫자 읽기 등) |
| `__wbg_browserengine_free`, `__wbindgen_malloc/realloc/free` | wasm-bindgen 메모리 관리 |

문자열은 `(ptr, len)` 쌍으로 주고받으며, JS 글루가 인코딩/디코딩을 담당합니다.

### 3.3 Worker 메시지 프로토콜

```js
worker.postMessage({ module });              // → { ready: true }
worker.postMessage({ text: "안녕하세요" });   // → { bytes: Uint8Array }  (문장별 WAV, transferable)
                                            // → { done: true, backend: "gpu" | "cpu" }
                                            // 오류: { error: string }
```

`WebAssembly.Module`은 구조 복제가 가능하므로 메인 스레드에서 컴파일한 뒤 Worker로 넘길 수 있습니다. 출력 WAV는 24 kHz / 모노 / 16-bit PCM입니다.

### 3.4 텍스트 처리 파이프라인

1. `Intl.Segmenter("ko", {granularity: "sentence"})`로 문장 분리 (`<spell>...</spell>` 태그는 발음 고정용으로 보존)
2. `reading()` — 숫자·기호를 한글 읽기로 변환 (`2026년 11월` → `이천이십육 년 십일월`)
3. 영어 단어는 `english-rules/phones/words` 테이블로 한글 음소로 변환
4. 문장별로 `synthesize(text, 0, false)` 호출
5. 각 WAV를 `AudioContext.decodeAudioData()`로 디코딩해 순차 재생

---

## 4. 모델 가중치 구조

### 4.1 컨테이너 포맷

`weights` 커스텀 섹션은 다음 구조입니다.

```
[ u32 little-endian : JSON 길이 ]
[ JSON 메타데이터 : { 텐서명: [shape, byte_offset] } ]
[ 텐서 데이터 blob ]
```

JSON에는 184개 텐서가 들어 있습니다. 예시:

```json
"acoustic_stack.blocks.0.attention.out.bias":  [[192], 0],
"acoustic_stack.blocks.0.attention.out.weight": [[192, 192], 768]
```

오프셋은 blob 시작점 기준입니다.

### 4.2 양자화

| 종류 | 저장 방식 |
|---|---|
| bias | `f32` 배열 (element × 4 B) |
| weight | `int8` 값 (element × 1 B) + **출력 채널당 `f32` scale** (`shape[0]` × 4 B) |

예를 들어 `attention.out.weight [192, 192]`는 `36,864 B(int8) + 768 B(scale) = 37,632 B`를 차지하며, 다음 텐서 오프셋과 정확히 일치합니다. `runtime`의 WGSL compute shader도 이 int8 가중치를 4개씩 `u32` 워드에 압축해 읽고, scale/bias를 곱해 복원합니다.

전체 파라미터 수는 약 **4,549,579개**이며, f32로 저장했다면 ~17.4 MB일 것을 ~4.7 MB로 줄였습니다.

### 4.3 아키텍처

텐서 이름에서 구조를 복원할 수 있습니다.

| 그룹 | 블록/형태 | 파라미터 |
|---|---|---:|
| `tokens` | `[142, 192]` 음소 임베딩 | 27,264 |
| `stress` | `[3, 192]` | 576 |
| `voices` / `frame_voices` | `[1, 192]` 화자 임베딩 | 384 |
| `encoder` | 4 blocks, hidden 192, FFN 640, depthwise conv k=7 | 1,588,864 |
| `duration` | conv1/conv2 (128 ch, k=3), out `[2, 128]` | 123,906 |
| `prosody_stack` | 2 blocks + projection/head (3차원) | 794,624 |
| `acoustic_stack` | 5 blocks, hidden 192 | 1,985,984 |
| `vocoder` | harmonic `[98, 192]`, noise `[36, 192]` | 25,862 |

각 block은 `attention.qkv/out`, `depthwise`, `expand/project`(FFN), `norm1/norm2`로 구성됩니다. 즉 **비자기회귀(non-autoregressive) FastSpeech 계열 + duration 예측 + prosody 예측 + harmonic/noise 기반 경량 vocoder** 구조로 보입니다. 전체가 한 번의 forward pass로 파형을 만들어내므로 첫 소리까지의 지연이 짧습니다.

### 4.4 화자(voice)와 무결성 검증

- `voices.weight`, `frame_voices.weight`의 shape은 `[1, 192]` — 이 체크포인트에는 **화자가 1명**입니다.
- `synthesize()`의 두 번째 인자는 **화자 ID**입니다. 기본 런타임은 항상 `0`을 넘깁니다. 화자 ID `1`을 넘기면 `잘못된 화자 또는 발음 토큰입니다` 오류가 납니다.
- 세 번째 인자는 실험용 플래그로, `true`를 넘기면 `이 판에는 Modeb가 포함되지 않습니다`라는 오류가 납니다(이 빌드에 없는 모델 변형을 요청하는 것으로 보임).
- 엔진은 `weights` 섹션 전체의 **SHA-256을 wasm 내부에 하드코딩**해 검증합니다. 현재 값은 `3ce0e50d…c529`입니다. 가중치 한 바이트라도 바꾸면 `INT8 모델 파일의 SHA-256이 일치하지 않습니다` 오류가 발생합니다.

---

## 5. 다른 목소리 / 재학습 가능성

### 화자 추가 (엔진 레벨에서는 가능)

다음과 같이 실험했습니다.

1. `voices.weight`와 `frame_voices.weight`를 `[2, 192]`로 확장하고, JSON의 shape과 후속 텐서 오프셋을 다시 계산
2. wasm에 하드코딩된 SHA-256을 새 체크포인트 해시로 교체
3. `synthesize(text, 0, false)`와 `synthesize(text, 1, false)` 호출

결과: **두 화자 ID 모두 정상 합성**되었고 출력 파형이 서로 달랐으며, ID `2`는 범위 오류가 났습니다. 즉 엔진 자체는 다중 화자를 지원하고, 제한은 체크포인트에 있습니다.

다만 임의로 만든 임베딩 벡터는 음질이 보장되지 않습니다. 실제 다른 목소리를 쓰려면 **학습된 화자 임베딩**이 들어 있는 체크포인트가 필요합니다.

### 재학습 (이 저장소만으로는 불가)

- wasm에는 추론 연산만 있고 optimizer/loss/training op이 없습니다. 학습은 외부 프레임워크(PyTorch 등)에서 별도로 해야 합니다.
- 호환 체크포인트를 만들려면 다음을 모두 맞춰야 합니다.
  1. 위 4.3의 아키텍처/텐서 이름/순서
  2. int8 가중치 + 출력 채널별 f32 scale, bias는 f32
  3. JSON 메타데이터의 shape과 offset
  4. 새 weights 해시로 wasm 내부 문자열 패치
- 음소 집합은 142개로 고정이고, 한글·영어 전처리 로직은 `runtime` 섹션의 JS에 하드코딩돼 있습니다. 다른 언어를 넣으려면 전처리 코드와 토큰 테이블까지 다시 만들어야 합니다.

---

## 6. 제한 및 문제 해결

| 증상 | 원인 / 조치 |
|---|---|
| `file://`에서 모델 자동 로드 실패 | 브라우저 보안 정책. WASM 파일 직접 선택 버튼 사용 |
| `선택한 파일이 올바른 WASM 파일이 아닙니다` | 다른 파일을 선택함. `tinytts.wasm` 선택 |
| `SHA-256이 일치하지 않습니다` | 가중치가 수정됨. 원본 파일 사용 |
| `합성은 끝났지만 자동 재생을 막았습니다` | 브라우저 autoplay 정책. 하단 플레이어를 직접 클릭 |
| WebGPU 배지가 CPU로 표시 | WebGPU 미지원 브라우저/환경. 정상 동작이며 느릴 수 있음 |
| 긴 문장에서 멈춤 | 초기화 타임아웃 90초. 브라우저를 최신 버전으로 업데이트 |

---

## 7. 참고

- 모델 제공: [playmore.ai Tiny TTS 쇼케이스](https://playmore.ai/showcase/tiny-tts)
- 이 문서는 `tinytts.wasm`의 바이너리/커스텀 섹션과 내장 JS 런타임을 정적 분석하고, 실제 추론 호출로 확인한 내용을 정리한 것입니다. 모델 가중치의 라이선스는 원 제공처를 확인하세요.
