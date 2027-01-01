# Security Awards 퍼즐 풀이법

대상: https://seuritych.github.io/

## 1단계: 숨은 메시지

페이지의 이진수를 ASCII로 디코딩하면 `Hidden in the image`가 된다.
이미지 파일 안에 단서가 숨어 있다는 뜻이다.

## 2단계: 이미지 뒤에 붙은 데이터

- `black.png` 파일 끝(PNG `IEND` 청크 뒤)에 평문이 붙어 있다.

  ```text
  a zip pass : ryg@3l11-10-10FACK
  ```

- `png1.png` 파일 끝(`IEND` 뒤)에는 ZIP 아카이브가 붙어 있다.
  안에는 `zip/zip/zip/pattern.zip`이 암호화된 상태로 들어 있다.
- 위 비밀번호 `ryg@3l11-10-10FACK`로 `pattern.zip`을 열 수 있다.

`pattern.zip` 내용:

- `pattern/1.png` ~ `pattern/5.png` (160×160, 20px 블록 8×8 그리드, 빨강/검정)
- `pattern/2L.zip` — 안에 암호화된 `2L/2L/2L/zip/level3.zip`
- `pattern/Unkown.txt`

  ```text
  There will come a moment later when you can solve 3.png
  by using ButterFlyKey and special key
  ```

## 3단계: 패턴 이미지 → level3.zip 비밀번호

`png1.png` 아래 녹색 식 `4+3+2+1+5 = ?`는 패턴을 읽는 순서다.

각 패턴을 **빨강=1, 검정=0**으로 읽고, 한 행(8칸)을 8비트 바이트로
ASCII 변환하면:

| 패턴 | 결과 |
| --- | --- |
| 4.png | `7jR(QK3T` |
| 3.png | `s{M0lL5(` |
| 2.png | `:l0g8fR$` |
| 1.png | `*y*A5u%g` |
| 5.png | `)KdDxAb.` |

식 순서 4→3→2→1→5로 이어 붙인 40자가 `level3.zip` 비밀번호다.

```text
7jR(QK3Ts{M0lL5(:l0g8fR$*y*A5u%g)KdDxAb.
```

## 4단계: level3.zip 내용

- `read.txt` — AES-???로 암호화된 base64 텍스트를 복호화해야 다음 단계로 간다.

  ```text
  X8VAcfyl7/dcAWt1ypP+paTgHNW1LCsUsORPW1ERGw8=
  ```

  base64 디코딩 시 32바이트.

- `read2.txt` — 긴 영어 문장들 뒤에 `special key =???????` (7자).
  문장 첫 글자를 이으면 `CODEIS:OQPZNLV`가 되므로
  **special key = `OQPZNLV`** 다.

- `vwp.mp4` — 1920×1080, 15프레임, 약 0.47초, 오디오 포함.
  - 첫 프레임에만 IV가 표시된다: `iv : XeIGty21IJYK4rQq4DIZEQ==`
    (base64 디코딩 시 16바이트. I/l로 읽힐 수 있는 글자가 3곳 있어
    가능한 IV는 8가지)
  - 오디오는 모스 부호 `- . ... ..--- .....` = `TES25`
    (AES256을 의도했을 가능성 포함)
  - mp4 파일 뒤(moov 박스 이후)에 PNG 이미지가 붙어 있다.
    검은 나비 이미지를 좌우 반전본과 합성하면 날개 글자
    **`CFA4G3`**가 드러난다. 이것이 ButterFlyKey로 보인다.

- `3.png` 노이즈: 다른 패턴과 달리 스페클 1312개가 있고,
  색상은 `(48,48,48)` / `(49,49,49)` / `(254,48,48)` / `(255,49,49)`
  4종뿐이다. G/B 값이 ASCII `'0'`(48) / `'1'`(49)인 비트 인코딩이다.

## 현재 상태 (진행 중)

조각(`OQPZNLV`, `CFA4G3`, `TES25`, IV, `s{M0lL5(` 등)을 조합한
AES 키 후보 수만 가지를 검증했지만 아직 복호화에 성공하지 못했다.
`Unkown.txt`대로 ButterFlyKey와 special key를 3.png 스페클 비트에
적용해 실제 AES 키를 얻는 방향으로 푸는 중이다.

이 문서는 단계가 풀릴 때마다 업데이트된다.
