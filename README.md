# 🐶 래브라도 백과사전

초등학교 3학년 친구들을 위한 래브라도 리트리버 어린이 백과사전이에요.
카툰 스타일 그림, 실제 사진, 카드 뒤집기와 퀴즈가 들어 있어요.

- **바로 보기:** `index.html` 한 파일만 브라우저로 열면 돼요 (GitHub Pages로도 공개).
- **메뉴:** 안녕 · 생김새 · 성격 · 역사 · 하는 일 · 키우기 · 자라기 · 재미있는 사실 · 퀴즈
- **만든 방법:** 여러 AI 에이전트가 섹션을 나눠 쓰고(`parts/`), 공통 디자인 틀(`shell/`)에 합쳐서 만들었어요.

## 사진 출처
모든 사진은 [위키미디어 공용](https://commons.wikimedia.org)의 자유 이용 사진(CC BY / CC BY-SA / CC0 / 퍼블릭 도메인)이에요.
각 사진 아래에 작가와 라이선스, 원본 링크가 적혀 있어요.

## 다시 합치기
```bash
cat shell/head.html parts/partA.html parts/partB.html parts/partC.html shell/tail.html > index.html
```
