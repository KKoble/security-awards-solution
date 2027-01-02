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

## 5단계: 3.png 스페클 생성 방식 특정

- IV 글리프를 측정해 모호한 글자를 확정했다.
  IV 원문은 `XelGty21lJYK4rQq4DIZEQ==` 다.
- 스페클 위치 1312개는 **.NET `System.Random(seed=395)`** 로
  픽셀 인덱스 0..25599를 Fisher-Yates 셔플(i=25599..1, j=Next(i+1))한
  뒤 첫 1312개 위치와 집합이 완전히 일치한다 (1312/1312).
- 생성 순서대로 비트를 읽으면 선행 0이 21개, 첫 4바이트가
  `00 00 05 00` = 빅엔디언 1280 = 1312−32 다.
  즉 **4바이트 비트길이 헤더 + 160바이트 페이로드** 구조다.
- 페이로드 hex 시작:
  `5aac37fb02f93994154107d517a483615cb06145eb0e7a04d94d7f76e17c3bb6...`
- 3.png만 sRGB 청크가 없고 pHYs가 3778(타 패턴 3779)이라
  별도 저장 경로(GDI+류)를 거쳤고, 작성자의 커스텀 C# 삽입 코드로 보인다.
- 시드 395의 유래는 미확정이다.
  `int('CFA4G3OQPZNLV',36)%1000=395` 라는 관계가 있으나 우연일 수 있다.


## 6단계: 최종 복호

- 최종 AES 암호문은 **AES-256-CBC**다. 키는 ButterFlyKey
  `CFA4G3`를 문자 `'0'`으로 오른쪽 패딩한 32자
  `CFA4G300000000000000000000000000`, IV는 동영상 IV
  `XelGty21lJYK4rQq4DIZEQ==`의 base64 디코딩 값이다.
- 복호 평문(27자): `ButterFlyKey2024Qc@qh#&LDHf`
- 이 평문의 앞 16자 `ButterFlyKey2024`가 3.png 페이로드의 AES-128 키다.
  페이로드 160바이트는 **IV 16바이트 + AES-128-CBC 암호문 144바이트**
  구조이며, 복호하면 140자 평문이 나온다:

  ```text
  congratulations! You have cleared all problems! Please send the following code via DM to Snake0071 on Discord!  : 09SMASJ130F09H#!OFF!!!16ff
  ```

- **최종 코드: `09SMASJ130F09H#!OFF!!!16ff`**
- 참고: special key `OQPZNLV`와 모스 `TES25`는 최종 복호 경로에서는
  직접 쓰이지 않았다(AES-256 힌트로 보임). 시드 395는 키 조각에서
  도출되는 값이 아니라 작은 시드 브루트포스로 찾는 값으로 보인다.
  ZIP 항목 타임스탬프가 전부 2024년이라 최종 키의 `2024`와 맞는다.
