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

아래 추가 검증들을 거쳐 최종 해결에 도달했다. 결론은 문서 맨 끝
"최종 해결" 절 참조. 최종 코드: `09SMASJ130F09H#!OFF!!!16ff`

### 추가 검증 (2027-01-01, new4_*)
- Rijndael 블록 192/256 순수 구현(KAT 검증) + 직접/해시 키 67,086개 + PBKDF2 유도 484,260개, 페이로드/최종 암호문 전 모드: 히트 0. (new_rijndael1.js; PDB/EVP 단계와 new_rijndael2.js 빈틈은 미실행)
- PasswordDeriveBytes(.NET PBKDF1 확장, T_{c-1} 기준) + PBKDF2-SHA1/1000, 코어 조각 순열 비밀번호 436종 × 솔트 11종, k16/24/32+IV 분할, 전 모드 약 520만 회: 유효 평문 없음(패딩 0x01 오탐만). (new4_pdb.js)
- 이중 암호화+KDF 층: 키 364종(해시/PDB/PBKDF2) 쌍 전수 약 106만 회, UTF-16 채점: 없음. (new4_double.js)
- 원본 문자열 키: 조각 부분집합 합 16/24/32자 키 82,710개 전 모드: 없음. (new4_rawkey.js)
- .NET Random 시드 0..20000 NextBytes/Next()&0xff/Int32LE 키로 AES-256/128 복호: 없음. (new4_seedcheck.js)
- UTF-32LE/BE 평문 채점 재검사: 없음. (new4_utf32.js)
- 셔플/파일 솔트 갈래(new4_shuffle_salt.js): 시드 후보 2,825종 셔플 검증 및 파일 바이트/해시 솔트 PBKDF2 등 실행, 로그상 실질 히트 없음(매직 오탐만).

### 추가 검증 (2027-01-01, payload160_*: 페이로드 구조/엔트로피)
- 엔트로피 6.841 bits/B(랜덤160 시뮬 중앙값 6.769, p95~6.875), chi2 227(255df),
  distinct 123(중앙값119), 비트1 634/1280, runs z=-1.34, 압축 불가(zlib 171B),
  4/8/16/20/32B 블록 반복 0, 2B 부분문자열 반복 0, 자기상관/열 IC 최대치가
  랜덤 귀무분포 안(열IC p<=40 관측 0.0100 vs 귀무 중앙값 0.0115).
  구간별(선두/말미 8~80B) 엔트로피·문자셋 이상 없음 => ASCII 솔트/매직/태그 흔적 없음.
- 반복 XOR/덧셈·뺄셈(Vigenere) 주기 1~40 전수: 평문 printable/base64/hex 가정 시
  열별 최적 키로도 커버율 p13=0.56/0.53/0.33, p40에서도 0.71 수준(진짜면 1.00)
  => 반복키 XOR/Vigenere 아님. 짝/홀·mod4/8 열 엔트로피 균일 => UTF16 평문+반복키 아님.
  비트플레인 주기성도 귀무 수준(관측 0.725 vs 귀무 중앙값 0.744).
- 바이트 아핀 전수(a odd 128×b 256) 최대 printable 0.512(귀무 중앙값 0.506),
  비트반전/니블스왑/rol1~7/역순/행렬전치(바이트·비트)/비트시프트1~7 재채점 최대치가
  귀무 안 => 단순 변환된 평문/base64/hex 아님. u32/u64/float 해석, 32x40·40x32 비트맵도 무의미.
- 기지평문 크립(The/key/AES/http/PK/PNG/Congrat/password/한국어/Salted__ 등) XOR
  키스트림에서 조각·해시·반복 패턴 없음. 크립드래그(주기6/7/13)도 우연 수준.
- 변환본(payload/full × xor/add 256, bitrev, nibswap, rol, 전치, 비트시프트 등)의
  16/24/32B 전 윈도우+해시+base64/hex 텍스트를 최종 AES 키로 전 모드 약 461만 회: 히트 0.
  페이로드 자체가 PRNG 출력인지도 검사: .NET NextBytes/Next(256) 시드<20만,
  Java nextBytes 시드<100만, MSVC/xorshift32 시드<500만 접두 일치 없음.
- 결론: 페이로드는 현대 블록/스트림/AEAD 암호문 또는 해시·PRNG 출력과 통계적으로
  구별 불가. 길이 160 해석: CBC PKCS7 평문 144~159B, salt16+ct144(평문129~143),
  salt+IV+ct128(평문113~127), GCM 태그포함 평문144/nonce+태그 평문132,
  스트림 평문160. 키 문자열만 든 짧은 평문이면 160이 안 되므로, 평문이 긴 안내문/
  base64·hex 텍스트이거나 솔트·IV·태그 오버헤드가 포함된 구조로 봐야 함.
  (payload160_stats.py, payload160_stats2.py, payload160_stats3.py, payload160_transform_key.js)

### 추가 검증 (2027-01-01, seed395_*: 시드 395 도출식 역추적)
- 문자열 풀 1,489종(조각/라벨/조합/구분자 21종/순서/대소문자/인터리브/역순/
  할당 템플릿/문맥어) × 식 60종(문자합·가중합·곱·XOR·A1Z26·base36/62·
  .NET 레거시 GetHashCode 올바른 구현·hash31·djb2·sdbm·FNV1/1a·CRC32/32C·
  Adler·MD5/SHA1/SHA256 BitConverter 절삭·다이제스트 합·원본 바이트 정수 등)
  × 축소 10종(정확히 395, %1000/%10000/%100000/%999/%997/%1001/%2048,
  &1023/&511) = 866,160회 시행, 히트 601건 vs 우연 기대 약 652건
  => 히트 총량이 우연 수준과 같아 도출식으로 볼 근거 없음.
  (seed395_search.py, seed395_hits.json)
- 특히 작성자가 쓸 법한 식은 전멸: 문자합·GetHashCode·hash31은 풀 전체에서
  정확히 395/%1000/%10000 히트 0건. 코어 문자열(CFA4G3, OQPZNLV,
  CFA4G3OQPZNLV, 역순, ButterFlyKey, special key, TES25, s{M0lL5()의
  그럴듯한 식 히트는 기존 base36 %1000 하나뿐인데 C#에 base36 파싱이
  없어( Convert.ToInt32는 2/8/10/16진만) 우연으로 판단.
  기존 new2_gen_seeds.py의 GetHashCode는 초기화값이 틀렸고 %1000 축소를
  안 했으나, 올바른 값으로 재검사해도 히트 없음.
- 순위 1위 히트 'CFA4G3,OQPZNLV' MD5 BitConverter 정수 %10000=395 등
  상위 히트도 구분자·인코딩이 자의적이라 우연 범위.
- 두 조각 결합식 f(A)±/^/*/avg f(B)(seed395_combine.py, 25,840회):
  %1000/정확히 히트 0건. 2단계 Random(해시).Next(1000)류
  (seed395_twostage.py, 17,416회): 히트 7건 vs 기대 17건, 코어 히트 0.
- 히트 문자열 389종+코어를 비밀번호로 페이로드/최종 암호문 복호
  (seed395_decrypt.js): AES 전 모드·해시/패드/반복/UTF16/EVP/GetHashCode
  바이트 키, XOR/덧셈/뺄셈/autokey/RC4, 상위 120종은 PBKDF2/PDB 솔트
  10종까지 총 921,748회, 평문 없음(양성 대조군 점수 0.70 vs 최고 후보
  -0.25, printable 최대 0.50으로 전부 오탐 수준).
- 결론: 시드 395는 키 조각에서 단순식으로 도출된 것이 아니라 하드코딩된
  임의 상수이거나, 1회 생성된 난수(Next(1000)/Millisecond/TickCount%1000),
  또는 현대 .NET의 무작위화 GetHashCode/HashCode.Combine %1000처럼
  재현 불가능한 값일 가능성이 가장 높다. 솔버 관점에서는 작은 시드
  브루트포스가 의도된 경로로 보인다. 평문이 풀리면 평문/최종 키 해시
  %1000=395인지 사후 확인할 것.

### 최종 해결 (2027-01-02, night_*)
- 리터럴 IV/패딩 문자 변형 전수(night_literal_perm.js, 36,581,820회) 중
  결정적 히트: 최종 AES 암호문은 **AES-256-CBC**, 키는 ButterFlyKey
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

- 최종 코드: `09SMASJ130F09H#!OFF!!!16ff`
- 검증 스크립트: night_verify.js, night_final_verify.js
- 참고: special key `OQPZNLV`와 모스 `TES25`는 최종 복호 경로에서는
  직접 쓰이지 않았다(AES-256이라는 힌트와 키 조각 확인용으로 보임).
  시드 395 도출식과 페이로드 통계 분석 결과는 위 추가 검증 참조.
  페이로드 반복키·단순 변환 계열은 통계적으로 배제됐고
  (payload160_*), 시드 395는 키 조각 단순식 도출이 아닌 것으로
  판단됐다(seed395_*).
