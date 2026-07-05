# CLAUDE.md

**이 프로젝트 작업 시 아래 규칙을 항상 준수할 것.**

전체 협업 규칙은 [`CONVENTIONS.md`](./CONVENTIONS.md)를 참조하세요. 아래는 Claude Code 작업 시 반드시 지켜야 하는 핵심 규칙 요약입니다.

---

## 1. 절대 규칙 (Non-negotiable)

이 항목은 어떤 상황에서도 예외 없이 지킵니다.

- **Gmail API 사용 금지** — 메일 내용·헤더·메타데이터에 절대 접근하지 않습니다.
- **DOM 클릭 감지만 사용** — `mail.google.com` 화면에 렌더링된 "휴지통 비우기" 버튼 요소의 클릭 이벤트만 Content Script로 감지합니다.
- **서버 없음, 클라이언트 전용** — 백엔드 서버 통신 코드를 작성하지 않습니다. 모든 로직은 브라우저 안에서만 동작합니다.
- **Manifest V3 준수** — 구버전(V2) 문법이나 deprecated API를 사용하지 않습니다.
- **경량화 최우선** — 불필요한 라이브러리, 프레임워크(React 등) 도입 금지. Vanilla JS + 순수 CSS + SVG만 사용합니다.

---

## 2. 폴더 구조

```
del_dog/
├── manifest.json
├── content-scripts/
│   └── content.js          # 휴지통 비우기 감지 + 좌표 이동 엔진
├── popup/
│   ├── popup.html           # 대시보드 (ESG 통계, 레벨, 도감)
│   ├── popup.css
│   └── popup.js
├── assets/
│   ├── svg/
│   │   ├── dog/              # 캐릭터별 폴더 분리
│   │   ├── cat/
│   │   └── hamster/
│   └── icons/                # 확장 프로그램 아이콘 (16/48/128px)
├── styles/
│   └── character.css         # 캐릭터 애니메이션 공통 CSS
├── docs/
│   └── 에디슨노트.md          # 트러블슈팅 기록 (Notion과 별도 백업용)
└── CONVENTIONS.md            # 팀 개발 규칙 원본 문서
```

> 새 폴더나 파일을 추가하기 전에 이 구조에 맞는 위치인지 먼저 확인하세요. 구조를 바꿔야 한다면 팀 전체에 먼저 공유합니다.

---

## 3. 네이밍 컨벤션

| 대상 | 규칙 | 예시 |
|---|---|---|
| 파일명 | kebab-case | `content-script.js`, `popup-dashboard.html` |
| CSS 클래스 | kebab-case, BEM 느낌으로 | `.character-dog`, `.character-dog__tail` |
| JS 변수/함수 | camelCase | `handleTrashClick()`, `carbonSavedGrams` |
| JS 상수 | UPPER_SNAKE_CASE | `CARBON_PER_GB = 14.9` |
| SVG 그룹 id | kebab-case, 역할 명시 | `id="tail"`, `id="body"`, `id="ear-left"` |
| 커밋 메시지 | 아래 4번 항목 참고 | |

---

## 4. Git 협업 규칙

### 커밋 메시지 형식
```
[담당영역] 한 줄 요약

예:
[JS] 휴지통 비우기 클릭 감지 로직 추가
[CSS] 강아지 꼬리 흔들기 keyframe 추가
[HTML] popup 대시보드 기본 마크업
[FIX] 좌표 계산 오류 수정 (버튼 위치 벗어나는 문제)
```

### 릴레이 작업 순서
기획서에 명시된 순서를 그대로 따릅니다.

```
[유지후: HTML/구조] → [황혜빈: CSS/애니메이션] → [배규란: JS/로직] → [공동 디버깅]
```

- 작업 시작 전 반드시 `git pull`로 최신 상태를 받아온 후 시작합니다.
- 작업 끝나면 반드시 `git push`까지 마치고, 팀 채팅방에 "○○ 작업 올렸어요" 알림을 남깁니다.
- 같은 파일을 동시에 여러 명이 수정하지 않습니다. (릴레이 순서를 지키면 자연히 충돌이 줄어듭니다.)
- 충돌(merge conflict)이 나면 혼자 해결하려 하지 말고, Claude Code에게 충돌 내용을 그대로 보여주고 해결 방법을 물어봅니다.

---

## 5. SVG 캐릭터 제작 규칙

- **viewBox 통일**: 모든 캐릭터는 동일한 픽셀 그리드 기준 사용 (예: `viewBox="0 0 54 44"`)
- **레이어 분리**: 정적 부분(몸통, 얼굴)과 동적 부분(꼬리, 귀)을 `<g>` 그룹으로 분리
- **경로 최적화**: 같은 색상 픽셀은 하나의 `<path>` d 속성으로 묶기 (개별 `<rect>` 남발 금지)
- **애니메이션**: JS 대신 순수 CSS `@keyframes` 사용, 도트 느낌을 위해 `animation-timing-function: steps()` 적용
- **전력 최적화**: 탭이 백그라운드로 전환되면 `.paused` 클래스를 부여해 애니메이션 정지시키는 훅을 항상 포함

---

> 위 항목 외의 세부 규칙(요청 공통 문구, 에디슨 노트 기록 형식, 역할 분담 등)은 [`CONVENTIONS.md`](./CONVENTIONS.md)를 참고하세요.
