# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**HSS 프로필 웹사이트** — 순수 HTML/CSS/JavaScript 기반의 싱글 페이지 프로필 사이트. Tailwind CSS CDN으로 스타일링되며, 다크/라이트 모드 토글, 포트폴리오 필터링 기능을 포함합니다.

### Technology Stack
- **HTML5**: 의미론적 마크업
- **Tailwind CSS**: CDN 기반 유틸리티 우선 스타일링
- **Vanilla JavaScript**: 상호작용 로직
- **CSS3**: 커스텀 애니메이션 및 전환 효과

## File Structure

```
.
├── index.html       # 메인 HTML 파일 (모든 섹션 포함)
├── style.css        # 커스텀 애니메이션 및 전환 효과
├── script.js        # 다크모드, 필터링, 스크롤 애니메이션
└── CLAUDE.md        # 이 파일
```

## Page Sections

1. **Navigation** — 고정 헤더, 네비게이션 링크, 다크/라이트 토글 버튼
2. **Hero** — 풀스크린 인트로 (이름, 직함, CTA 버튼)
3. **About** — 자기소개 + 경력/프로젝트 수 stats
4. **Skills** — 5개 주요 기술 카드 (HTML, JAVA, JSP, Vue.js, Spring)
5. **Portfolio** — 기술 필터 + 프로젝트 카드 4개 (data-tags 기반 필터링)
6. **Contact** — 이메일 링크
7. **Footer** — 카피라이트

## Key Features

### Dark Mode Toggle (`script.js`)
- localStorage에 설정 저장 → 새로고침 후에도 유지
- HTML `class="dark"` 토글 방식 (Tailwind 기본 설정)
- Sun/Moon 아이콘 전환

### Portfolio Filter (`script.js`)
- 필터 버튼 클릭 시 `.project-card[data-tags]` 매칭
- "all" 필터: 모든 카드 표시
- 기술별 필터: 해당 태그 포함 카드만 표시

### Scroll Animations (`style.css` + `script.js`)
- IntersectionObserver로 섹션 진입 시 `fadeInUp` 애니메이션
- `scroll-animate` 클래스 → 자동 opacity-0 → animation 추가

### Smooth Navigation (`script.js`)
- `<a href="#section">` 클릭 → 부드러운 스크롤
- 네비게이션 높이 고려하여 offset 계산

## Development Commands

### View in Browser
```bash
# index.html을 브라우저에서 직접 열기
# 예: 파일 탐색기에서 index.html 더블클릭
# 또는 VS Code Live Server 확장 사용
```

### Customization Points

**색상 변경** — `index.html`의 Tailwind 클래스 수정
- Light: `from-indigo-600` → 다른 색상으로 변경
- Dark: `from-cyan-500` → 다른 색상으로 변경

**타이포그래피** — `style.css`에서 `font-*` 클래스 조정

**프로젝트 추가** — `index.html` Portfolio 섹션에서:
```html
<div class="project-card" data-tags="기술태그1,기술태그2">
  <!-- 프로젝트 정보 -->
</div>
```

**기술 스택 수정** — `index.html` Skills 섹션의 카드 추가/수정

## Important Notes

### Dark Mode Implementation
- Tailwind의 `darkMode: 'class'`를 `<script>` 태그에서 설정
- localStorage 키: `darkMode` (값: "true" 또는 "false")

### Animation Delays
`style.css`의 `.scroll-animate:nth-child()` 선택자로 요소별 딜레이 제어. 새로운 요소 추가 시 필요에 따라 조정.

### Responsive Design
- Mobile-first 접근 (Tailwind 기본)
- `md:` 브레이크포인트 (768px) 사용
- 네비게이션: 모바일에서는 아이콘 버튼만, 데스크탑에서는 링크 표시

### Performance
- Tailwind CDN 사용 → 초기 로드 시간 증가 가능
- 프로덕션: Tailwind CLI로 최적화된 CSS 빌드 권장
- 이미지 없음 → 빠른 로드 (그래디언트 + 텍스트만 사용)

## Testing Checklist

- [ ] 다크/라이트 모드 토글 동작 확인
- [ ] 새로고침 후 다크모드 설정 유지 확인
- [ ] 포트폴리오 필터 버튼 클릭 시 카드 필터링 확인
- [ ] 모바일 뷰(반응형 확인)에서 레이아웃 정상 표시
- [ ] 네비게이션 링크 클릭 시 부드러운 스크롤 확인
- [ ] 섹션 진입 시 fade-in-up 애니메이션 확인
