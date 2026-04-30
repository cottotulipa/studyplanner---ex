# 콴다 스터디플래너 v1 — 와이어프레임

콴다 실험실(LAB) 배포 제안용 HTML/CSS 프로토타입.

## 미리보기

- 갤러리: `index.html` (전체 화면 한눈에)
- 모바일 프레임: 393×852 (iPhone 15 Pro)
- 19개 화면 + 디자인 토큰

## 로컬 실행

```bash
python3 -m http.server 8080
# → http://localhost:8080/
```

## 구조

```
.
├── index.html              # 와이어프레임 갤러리
├── theme.css               # 디자인 토큰 + 컴포넌트
└── screens/
    ├── today.html          # 오늘 (홈)
    ├── friends.html        # 친구 (응원 + 찌르기)
    ├── timer.html          # 타이머 (탭 랜딩)
    ├── timer-focus.html    # 풀스크린 타이머
    ├── notifications.html  # 알림 프레임
    ├── notification-flow.html # 알림 user flow (와이드)
    ├── my.html             # 마이
    ├── onboarding-*.html   # 온보딩 4단계
    ├── coachmark-*.html    # 코치마크 4단계
    └── ...                 # 빈 상태 / 모달 / 카테고리 등
```

## 작성

Cotton (PM @ Mathpresso) · 2026-04
