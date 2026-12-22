# 브라우저 로컬 Live2D `.PSD` 자동 리깅 규격 (0바이트 업로드 · 무료)

> **한국어 공식 레퍼런스** · 영어 원문: [README.md](./README.md)
>
> **무료 브라우저 도구 바로 실행**: [VtuSnap Live2D 자동 리깅 AI (한국어)](https://2dvtubermaker.com/ko/vtuber-rigging-ai?utm_source=github.com)

## 1. 모드 A (기존 `.PSD` 무료 로컬 자동 리깅) vs 모드 B (평면 PNG AI 분리)

| 구분 | 모드 A · 기존 `.PSD` 직접 가져오기 | 모드 B · 평면 PNG 1장 AI 파츠 분리 |
| :--- | :--- | :--- |
| **비용 / 로그인** | **₩0 완전 무료 · 0크레딧 · 회원가입 불필요** | 일회성 크레딧 팩 (월구독 강제 없음) |
| **서버 전송 여부** | **0바이트 브라우저 로컬 처리** (`ag-psd` 메모리 파싱) | 암호화 서버 AI 분리 (미사용 원본 3일 자동 삭제) |
| **지원 파일** | 클립스튜디오(CSP)·포토샵 8-bit RGB `.PSD` (최대 300MB) | 평면 PNG / JPG / WebP 일러스트 1장 |
| **포함 기능** | 10슬롯 자동 매핑 · 12축 리깅/물리 슬라이더 · 웹캠/마이크 · **독립 오프라인 `.HTML` 무료 내보내기** | 12~16레이어 가려진 부분 자동 보완 + 120fps WebGL + Cubism `.PSD` |
| **독점 `.moc3` 출력** | 미지원 (브라우저 WebGL2 2.5D 리깅 · Cubism 편집용 `.PSD` 호환) | 미지원 |

## 2. 10슬롯 PSD 레이어 자동 인식 명명 규칙표 (EN · KO · JA · ZH)

클립스튜디오나 포토샵에서 `RGB · 8-bit · 투명 배경 .PSD`로 저장한 뒤 드롭하면 아래 10개 핵심 슬롯을 자동 매핑합니다. 자동 분류가 어긋나면 우측 드롭다운에서 1클릭 수동 재지정할 수 있습니다.

| 표준 슬롯명 | 자동 인식 별칭 (영어 · 한국어 · 일본어 · 중국어) | 리깅 역할 |
| :--- | :--- | :--- |
| `front_hair` | `front_hair`, `bangs`, `side_hair` · `앞머리`, `옆머리` · `前髪`, `横髪` · `前发`, `刘海` | 고개 회전 · 앞머리 스프링 물리 |
| `back_hair` | `back_hair`, `rear_hair`, `long_hair` · `뒷머리`, `긴머리` · `後ろ髪`, `後髪` · `后发` | 2.5D 시차 이동 · 뒷머리 흔들림 |
| `head_base` | `head_base`, `face_base`, `face`, `head` · `얼굴`, `얼굴 베이스` · `顔ベース`, `顔` · `脸底` | 눈·입 제외 얼굴 베이스 |
| `eyes_open` | `eye_white`, `iris`, `pupil`, `eyelash` · `눈`, `흰자`, `눈동자` · `白目`, `瞳`, `目` · `眼白`, `瞳孔` | 시선 추적 · 좌우 눈 자동 병합 |
| `eyes_closed` | `eyes_closed`, `closed_eye`, `blink` · `감은 눈`, `깜빡임` · `閉じ目`, `まばたき` · `闭眼` | 눈 깜빡임 · 윙크 (기본 숨김 OK) |
| `brows` | `brows`, `eyebrow`, `brow_l`, `brow_r` · `눈썹`, `좌우 눈썹` · `眉`, `まゆ` · `眉毛` | 12축 표정 · 감정 단축키 연동 |
| `mouth_closed` | `mouth_closed`, `closed_mouth`, `lips` · `닫힌 입`, `다문 입` · `閉じ口`, `口` · `闭嘴` | 무음 상태 기준 입 모양 |
| `mouth_open` | `mouth_open`, `open_mouth`, `talking_mouth` · `열린 입`, `벌린 입` · `開き口`, `口内` · `张嘴` | Web Audio 마이크 립싱크 |
| `body` | `body`, `torso`, `outfit`, `neck` · `몸통`, `상체`, `의상` · `体`, `胴体`, `衣装` · `身体` | 호흡 · 상체 좌우 기울기 |
| `accessories` | `accessory_head`, `hair_tail`, `hat`, `cat_ear` · `액세서리`, `모자`, `고양이 귀`, `트윈테일` · `猫耳` | 독립 스프링 물리 소품 |

## 3. Chrome DevTools로 0바이트 로컬 처리 직접 검증하기

1. [VtuSnap 자동 리깅 페이지](https://2dvtubermaker.com/ko/vtuber-rigging-ai?utm_source=github.com)를 열고 `F12` (`Cmd+Opt+I`) → **Network** 탭을 엽니다.
2. 페이지 로딩 완료 후 **Offline** 체크박스를 켜 인터넷을 차단합니다.
3. 로컬 `.PSD` 파일(또는 [무료 16레이어 연습용 샘플 PSD](https://2dvtubermaker.com/ko/tools/live2d-psd-viewer?utm_source=github.com))을 드롭하면 외부 요청 0건으로 자동 리깅·12축 슬라이더·오프라인 `.HTML` 저장이 완료됩니다.

## 4. 주요 브라우저 리깅 도구 비교 (2026)

| 도구 | 무설치 즉시 실행 | 기존 PSD 무료 로컬 리깅 | 웹캠·마이크 기본 탑재 | 독립 오프라인 `.HTML` | 크롬북·저사양 PC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **VtuSnap (`/ko/vtuber-rigging-ai`)** | ✅ 즉시 실행 | ✅ ₩0 · 0바이트 로컬 | ✅ MediaPipe + Web Audio | ✅ 무료 (OBS 로컬 파일) | ✅ ≤2048px 권장 |
| **Iki** | ✅ 웹 오픈소스 | ✅ 가능 | ❌ 웹캠 추적 미지원 | `.iki` 포맷 | ✅ 가능 |
| **PixTV** | ✅ 웹 | 단일 이미지 중심 | ✅ 지원 | 영상/PNG 위주 | ✅ 가능 |
| **MakeVTuber** | ✅ 웹 | ❌ 파츠 분리/PNGTuber 중심 | 별도 리깅 필요 | ❌ 미지원 | ✅ 가능 |
| **VTube Pro Pro2D** | ✅ 베타 | 제한적 (`.vtp2`) | ✅ 지원 | ❌ 자체 형식 | 보통 |
| **Ikimotion Studio** | ⏳ 얼리 액세스 대기 | 대기 | 대기 | 런타임 예정 | 확인 필요 |
| **Live2D Cubism FREE** | ❌ PC 설치 필수 | 수동 리깅 (100 ArtMesh 제한) | ❌ VTube Studio 별도 | ❌ 720p 영상 제한 | ❌ 크롬북 불가 |

## 5. OBS Studio 오프라인 `.HTML` 투명 배경 적용

- 내보낸 단일 `.HTML` 파일을 **OBS → 소스 `+` → 브라우저(Browser) → 로컬 파일(Local file)** 로 불러오면 인터넷 없이 방송 화면에 캐릭터를 띄울 수 있습니다.
- 주의: 브라우저 보안 정책상 웹캠/마이크 권한이 필요한 경우에는 `file://` 대신 HTTPS([VtuSnap 온라인 무대](https://2dvtubermaker.com/ko/vtuber-rigging-ai?utm_source=github.com))에서 `OBS 그린(#00FF00)` 전체화면(`F`) + 크로마키 필터 조합을 사용하세요.

---

- **무료 로컬 PSD 뷰어 & 16레이어 샘플**: https://2dvtubermaker.com/ko/tools/live2d-psd-viewer?utm_source=github.com
- **AI 자동 파츠 분리 (평면 PNG → 16레이어 PSD)**: https://2dvtubermaker.com/ko/live2d-layer-splitter?utm_source=github.com
