# 🌱 숨 정원 · 하루 한 번 쉬어 가는 곳

> 실제 시간과 날씨에 따라 하늘이 바뀌는 **3D 힐링 정원**.
> 꽃을 키우고, 동물 친구와 교감하고, 호숫가 카페에서 차 한 잔 하며 쉬어 가는 웹 공간이에요.

**▶ 바로 가기:** `https://<깃허브아이디>.github.io/<저장소이름>/` ← 배포 후 주소로 바꿔 주세요

![숨 정원 노을](screenshots/shot-sunset.jpg)

| 눈 오는 날 | 비 오는 호숫가 | 밤의 온실 |
|---|---|---|
| ![눈](screenshots/shot-snow.jpg) | ![비](screenshots/shot-rain.jpg) | ![밤](screenshots/shot-night.jpg) |

---

## 이런 걸 할 수 있어요

| | 기능 | 설명 |
|---|---|---|
| 🌷 | **나의 화분** | 하루 한 번 물을 주면 5단계로 자라 계절 꽃이 피어요 |
| 🐾 | **동물 친구 12마리** | 쓰다듬고 간식을 주면 친밀도가 올라가요 (도감) |
| ☕ | **숨 카페** | 바리스타에게 주문 → 테라스에 앉아 한 모금씩. 스탬프 · 찻잔 도감 · 비밀 메뉴 |
| 🎣 | **호수 낚시** | 붕어 · 잉어 · 향어 · 쏘가리 등, 타이밍 미니게임 + 물고기 도감 |
| 🌬️ | **숨 고르기** | 들숨 4초 · 멈춤 2초 · 날숨 6초 호흡 가이드 (호숫가 벤치) |
| ✅ | **오늘의 작은 일** | 매일 5가지 체크리스트. 모두 마친 날마다 꾸미기 색이 하나씩 열려요 |
| 👕 | **꾸미기** | 머리 모양 · 머리/옷/목도리 색 바꾸기 |
| 🌦️ | **날씨와 시간** | 실제 시각에 맞춘 하늘 + 날짜마다 정해지는 맑음/비/눈 |
| 🔊 | **환경음** | 물소리 · 바람 · 빗소리 · 카페 음악 (모두 코드로 합성) |
| 💌 | **방명록 우체통** | 다녀간 사람들이 남긴 한 줄 (욕설 · 링크 필터) |
| 👥 | **실시간 방문자** | 지금 정원에 있는 사람 수 · 오늘 다녀간 사람 수 (Firebase) |

**조작:** `WASD`/방향키 이동 · `Shift` 달리기 · 바닥 클릭 이동 · 드래그로 둘러보기 · 휠 확대 · `E` 행동 · `Esc` 창 닫기
**모바일:** 왼쪽 아래 조이스틱으로 걷기 · 화면을 끌어 둘러보기 · 두 손가락으로 확대

---

## 기술 스택

- **HTML 파일 하나** (빌드 도구 없음) + [three.js](https://threejs.org/) r170 (CDN · importmap)
- 렌더링: PBR 재질 + 하늘 기반 환경광(PMREM) · 그림자 · GTAO · Bloom · ACES 톤매핑
- 텍스처 · 소리 · 3D 모델을 **외부 파일 없이 전부 코드로 생성** (Canvas 텍스처, Web Audio 합성)
- 데이터: `localStorage` (진행 상황), Firebase Realtime Database (접속자 · 방명록)

## 성능 최적화 기록

내장 그래픽(Intel UHD)에서 **한 프레임 215ms → 약 21ms (약 10배)** 로 줄였어요.

| 항목 | 전 | 후 |
|---|---|---|
| 드로우 콜 | 2,731 | 764 |
| 삼각형 | 2.4M | 835k |
| 프레임 시간 | 215ms | ~21ms |

- **정적 메시 병합 (`bakeStatic`)**: 움직이지 않는 물체를 재질 · 24m 구역별로 합쳐 드로우 콜 감소
- **적응형 화질**: GPU 이름으로 시작 단계를 고르고, 프레임이 느리면 GTAO → 해상도 → 그림자 순으로 자동 단계 하향 (설정에서 고정 가능)
- 멀리 있는 동물 숨기기, 지오메트리 세분화 단계 축소, 그림자 카메라 범위 축소
- 이동은 가속/감속(속도 보간)으로 부드럽게, 카메라는 건물 벽을 뚫지 않도록 충돌 처리

---

## 내 컴퓨터에서 실행하기

`index.html`을 더블클릭해도 되지만, 모듈 스크립트라서 간단한 로컬 서버를 권장해요.

```bash
# Python이 있다면
python -m http.server 8000
# → http://localhost:8000
```

## GitHub Pages로 배포하기

1. 저장소에 `index.html`, `og-image.jpg`, `README.md`, `screenshots/` 를 올려요.
2. **Settings → Pages → Branch: `main` / `(root)`** 로 저장해요.
3. `index.html`의 `og:image` 를 전체 주소(`https://아이디.github.io/저장소/og-image.jpg`)로 바꾸면 카카오톡 · 슬랙 공유 미리보기가 더 잘 떠요.

## Firebase 연결하기 (접속자 수 · 방명록)

연결하지 않아도 정원은 그대로 동작해요. (방명록은 이 기기에만 저장돼요)

1. [Firebase 콘솔](https://console.firebase.google.com/)에서 프로젝트 만들기 → **Realtime Database** 만들기
2. **프로젝트 설정 → 내 앱 → 웹 앱 추가** 에서 나온 `firebaseConfig` 값을 `index.html` 아래쪽 `firebaseConfig` 에 붙여 넣기
3. **Realtime Database → 규칙** 탭에 [`database.rules.json`](database.rules.json) 내용을 붙여 넣고 게시
   - `presence` : 지금 접속 중인 사람
   - `daily` : 날짜별 방문 수 (1씩만 증가 가능)
   - `guestbook` : 방명록 (새 글만 쓰기 가능 · 이름 10자 · 내용 60자 · 수정/삭제 불가)

> Firebase 웹 설정값은 공개되어도 되는 값이에요. 대신 보안 규칙으로 쓸 수 있는 내용을 제한해요.

---

## 만든 이유

요즘 사람들은 짧고 자극적인 콘텐츠 사이에서 **잠깐 숨 돌릴 곳**을 찾는다고 생각했어요.
그래서 "잘하지 않아도 괜찮은" 공간 — 경쟁도, 점수도 없이 하루 한 번 들러 물을 주고 차 한 잔 하고 가는 정원을 만들었어요.

## 사용한 것

- [three.js](https://github.com/mrdoob/three.js) — MIT License
- [Pretendard](https://github.com/orioncactus/pretendard), [Gowun Batang](https://fonts.google.com/specimen/Gowun+Batang) — SIL Open Font License
- [Firebase](https://firebase.google.com/) Realtime Database
