# 음향

방송실 음향 라인과 영상 송출 라인을 정리한 문서입니다.
장비 매뉴얼 원본은 [`manuals/`](manuals/) 폴더에 있습니다. X32와 VS4는 **한글 매뉴얼**도 함께 넣어 두었습니다.

## 원문 기록 (전달받은 그대로)

```
방송컴 - x32 - 1.엠프(버스 1,2메인 3,4 모니터 5,6. 방송 7,8 jbl파워스피커)
2. 루먼텍 ez pro4 스위처 - hdmi분배기 - 외장형 캡처보드 - 송출컴
```

- 1번 라인 = **음향 신호** (방송컴 → X32 → 1번 앰프)
- 2번 라인 = **영상 신호** (스위처 → 분배기 → 캡처보드 → 송출컴). 원문에서 음향 항목으로 묶여 있어
  이 문서에 두었습니다. 카메라 입력은 [영상/README.md](../영상/README.md)를 보세요.

## 1번 라인 · 음향 (방송컴 → X32 → 1번 앰프)

### 연결 순서

| 순서 | 장비 | 기기 | 비고 |
| --- | --- | --- | --- |
| 1 | 방송컴 | 방송용 PC | 음향 소스 쪽 시작점 |
| 2 | 믹서 | **Behringer X32** 디지털 믹서 | 32입력 · 16버스 · 메인 LR |
| 3 | 앰프 | **1번 앰프** | X32 버스 출력을 받아 스피커로 보냄 |

```
방송컴 ──▶ X32 ──▶ 1번 앰프
```

### X32 버스 배정 (원문 기록)

| X32 버스 | 보내는 곳 | 쓰임 |
| --- | --- | --- |
| **버스 1 · 2** | 메인 | 예배당 메인 스피커 |
| **버스 3 · 4** | 모니터 | 무대 모니터 |
| **버스 5 · 6** | 방송 | 방송 송출용 소리 |
| **버스 7 · 8** | JBL 파워스피커 | JBL 파워드 스피커 |

> 버스 1~8의 배정은 전달받은 원문 그대로입니다. X32는 버스가 16개까지 있으므로 9~16번의 사용 여부는
> 아직 기록되지 않았습니다. 페이더 값·게인·이펙트·DCA 등 세부 설정도 미기록입니다.

### X32 매뉴얼

| 언어 | 파일 | 내용 |
| --- | --- | --- |
| 🇰🇷 한글 | [`manuals/X32_한글매뉴얼.pdf`](manuals/X32_한글매뉴얼.pdf) | **X32 사용자 한글 매뉴얼** — 한국 공식 수입사 (주)아빅스 배포본, 18쪽 |
| 🇬🇧 영문 | [`manuals/X32_user_manual_EN.pdf`](manuals/X32_user_manual_EN.pdf) | User Manual (원문), 75쪽, behringer.com 공식 배포본 |

### X32 매뉴얼에서 바로 찾아볼 곳

아래 쪽 번호는 **영문 원문(75쪽)** 기준입니다. 한글 매뉴얼(18쪽)은 패널 명칭(Callouts) 부분을 옮긴 것이라,
씬·라우팅 같은 심화 내용은 영문 원문의 해당 쪽을 함께 보세요.

| 알고 싶은 것 | 매뉴얼 위치 |
| --- | --- |
| 전체 구성·조작 개요 | 1. Operational Overview (p.5) |
| 각 부분 명칭과 기능 | 2. Callouts — Channel Strip(p.13), Group/Bus Banks(p.16), Scenes·Assign·Mute Groups(p.17) |
| 연결도(후면 결선) | 3. Hook-Up Diagrams (p.19) |
| 전원 켤 때/끌 때, 펌웨어 | 5.1 Starting up, shutting down (p.28) |
| 모니터·PA 연결 기본 설정 | 5.2 Default setup (p.29) |
| **믹스 버스·서브그룹·DCA** | 5.9 Mix Buses, Sub Groups and DCA Groups (p.32) |
| **씬 저장·불러오기** | 5.18 Saving and recalling scenes (p.36), 7.13 Scenes Screen (p.65) |
| **버스 라우팅 화면** | 7.4 Routing Screen (p.51) |
| 무대 모니터(모니터 믹스) | 5.6 How do I set up live stage monitoring? (p.30) |
| 내부 이펙트 | 5.4 / 7.7 Effects Screen (p.59) |
| 사양 | 8. Specifications (p.68) |

X32 기본 사양(공식 제품 페이지 기준): 32개 MIDAS 프리앰프, 25개 모터 페이더, 16개 믹스 버스 +
6개 매트릭스 + 메인 LR/센터, 8개 DCA·6개 뮤트 그룹, 씬 100개 저장, AES50 2포트, X-USB 32×32.

## 2번 라인 · 영상 스위칭 (스위처 → 분배기 → 캡처보드 → 송출컴)

### 연결 순서

| 순서 | 장비 | 기기 | 비고 |
| --- | --- | --- | --- |
| 1 | 스위처 | **Lumantek ez-Pro VS4** | 4입력 1출력, 스케일러 내장 |
| 2 | 분배기 | HDMI 분배기 | 스위처 출력을 여러 곳으로 나눔 |
| 3 | 캡처보드 | 외장형 캡처보드 | HDMI를 USB(컴퓨터) 신호로 변환 |
| 4 | 송출컴 | 송출용 PC | 캡처된 화면을 송출 |

```
루먼텍 ez-Pro VS4 스위처 ──▶ HDMI 분배기 ──▶ 외장형 캡처보드 ──▶ 송출컴
```

- 스위처에서 나가는 지점: **PGM 출력** — `Out-HDMI`(PROGRAM) 또는 `Out-SDI`. 지금 구성은 HDMI로
  분배기에 들어가는 것으로 기록되어 있습니다.
- `Multiview` HDMI 출력은 PGM·PVW·입력 4개를 한 화면에 보여 주는 모니터용입니다(분배기와 별개).

### VS4 입출력 (매뉴얼 `2. Product Configuration` · `6. System Specification` 기준)

| 구분 | 단자 |
| --- | --- |
| 입력 | `In1-SDI`, `In2-SDI` **또는** `In2-HDMI`(둘 중 하나 선택), `In3-HDMI`, `In4-HDMI` |
| 출력 | `Out-SDI`(PGM), `Out-HDMI`(PROGRAM), `Multiview` HDMI |
| 오디오 | `Audio in`(6.35mm ×2), `Audio out`(3.5mm) |
| 제어 | `USB 2.0`(GUI 프로그램·펌웨어·로고 업데이트) |
| 전원 | DC 7~14V 외부 어댑터, 소비전력 20W 이하 |

### VS4 버튼과 조작 (매뉴얼 `3. Interface Function Keys` 기준)

| 버튼 | 하는 일 |
| --- | --- |
| `PGM 1~4` | 송출 화면으로 내보낼 입력 선택 |
| `PVW 1~4` | 미리 보기 화면 입력 선택 |
| `TAKE` | 전환 실행 (메뉴 모드에서는 설정 적용) |
| `WIPE` / `MIX` / `CUT` | 전환 효과 선택 |
| `FTB` | 화면을 검게 (Fade to Black) |
| `T-BAR` | 전환을 손으로 직접 |
| `SDI` / `HDMI` | 입력 2번의 단자를 SDI↔HDMI로 바꿈 (메뉴 모드에서는 값 최대/최소) |
| `up` / `down` | 전환 시간 변경 (메뉴 모드에서는 설정값 변경) |
| `PIP` / `LOGO 1` / `LOGO 2` / `LUMA&CHROMA` | 화면 합성·로고·키 기능 |
| `AUDIO` / `SYSTEM` / `Menu` | 메뉴 들어가기 |

- LCD에 전환 효과 번호(0~17), 전환 시간(0.5~3.0초), 시스템 해상도, 입력별 해상도가 표시됩니다.
- 시스템 해상도: 1080p60/59/50/30/29/25/24/23, 1080i60/59/50, 720p60/59/50.
- 켤 때 시스템 해상도가 입력과 다르면 입력이 스케일러를 거쳐 맞춰집니다. 화면이 안 뜨면
  **입력 해상도와 시스템 해상도 차이**를 먼저 확인하세요.

### VS4 매뉴얼

| 언어 | 파일 | 내용 |
| --- | --- | --- |
| 🇰🇷 한글 | [`manuals/Lumantek_ez-Pro_VS4_한글매뉴얼.pdf`](manuals/Lumantek_ez-Pro_VS4_한글매뉴얼.pdf) | **ez-Pro VS4 제품 매뉴얼(한글)** — 루먼텍 국내 공식 배포, Revision 2.2.0 / 2020년 10월, 26쪽 |
| 🇬🇧 영문 | [`manuals/Lumantek_ez-Pro_VS4_Operation_Manual_EN_rev2.2.pdf`](manuals/Lumantek_ez-Pro_VS4_Operation_Manual_EN_rev2.2.pdf) | Operation Manual (원문) — LUMANTEK 공식, Rev 2.2.0 / 2019년 3월, 24쪽 |

### VS4 매뉴얼에서 바로 찾아볼 곳

아래 영문 제목은 **영문 원문** 기준입니다. 한글 매뉴얼도 같은 순서(제품 구성 → 인터페이스 → 화면 → 사양)로 되어 있어
한글 쪽을 먼저 보고, 그림이 필요한 부분만 영문 원문을 보면 됩니다.

| 알고 싶은 것 | 매뉴얼에서 찾을 영문 제목 |
| --- | --- |
| 제품 구성·액세서리, 전·후면 단자 이름 | `2. Product Configuration` (앞·뒷면 사진) |
| 멀티뷰 화면 구성, 레벨미터 읽는 법 | `3. Interface` — `HDMI Multiview Layout`, `Monitoring` |
| LCD 표시 항목(전환 효과 0~17, 시간, 해상도) | `3. Interface` — `Screen transition effects` / `System Resolutions` |
| 버튼 기능 | `3. Interface Function Keys` |
| 전환 방법(TAKE·WIPE·MIX·CUT·T-Bar) | `TRANSITION keys`, `T-BAR` |
| PIP·로고·키(크로마/루마) | `PICTURE IN PICTURE (PIP)`, `Chroma Screen`, `Luma Screen`, `CHROMA Key Mode`, `LUMA Key Mode` |
| 화면 구성도 | `Screen` |
| 사양(입출력·해상도·전원) | `6. System Specification` |
| 서비스 연락처 | 맨 뒤 `LUMANTEK CUSTOMER SERVICES` — gs@lumantek.com, 02-6947-7422 |

> 이 PDF는 글자 대부분이 그림으로 들어 있어 PDF 검색(Ctrl+F)이 잘 되지 않습니다.
> 24쪽짜리라 쪽을 넘기며 위 영문 제목을 눈으로 찾는 편이 빠릅니다.

## 아직 기록되지 않은 것 (채워 넣을 목록)

- [ ] 방송컴 → X32로 들어가는 입력 단자 번호와 채널 이름
- [ ] X32 버스 9~16 사용 여부
- [ ] 1번 앰프 모델명과 스피커 구성(메인·모니터 각 몇 대)
- [ ] JBL 파워스피커 모델명
- [ ] HDMI 분배기 모델명, 출력을 어디에 몇 개 쓰는지
- [ ] 외장형 캡처보드 모델명, 송출컴에서 인식되는 장치 이름
- [ ] X32 씬(scene) 번호별 용도 — 예배용/행사용 등
