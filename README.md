# 개인 브랜딩 모바일 랜딩 페이지

AI 업무 생산성·협업을 소개하는 **모바일 우선** 랜딩 페이지입니다. HTML, CSS, JavaScript를 **단일 파일**(`index.html`)로 구성했습니다.

## 구성

| 섹션 | 설명 |
|------|------|
| Hero | 이름·직함, 개요 문구, 커피챗 CTA |
| 주제 | AI 워크 스마트, AI 동료 만들기, 데이터 인사이트 (카드 3개) |
| 하단 CTA | 커피챗 버튼 재노출 |

- 최대 너비 430px, 밝은 톤(라벤더 화이트 + 인디고 포인트)
- 주제 카드: 스크롤 시 `IntersectionObserver`로 페이드인
- 폰트: [Noto Sans KR](https://fonts.google.com/noto/specimen/Noto+Sans+KR) (Google Fonts)

## 실행 방법

1. `index.html`을 더블클릭하거나 브라우저로 드래그합니다.
2. Windows PowerShell 예시:

   ```powershell
   Start-Process ".\index.html"
   ```

별도 빌드나 패키지 설치는 필요 없습니다.

## 커피챗(Google Form) URL 변경

폼 주소를 바꿀 때는 아래 **세 곳**을 동일한 URL로 맞춥니다.

1. `<script>` 안의 `COFFEE_CHAT_URL` 변수
2. Hero 영역의 `<a class="coffee-chat-link" ... href="...">`
3. 하단 CTA의 `<a class="coffee-chat-link" ... href="...">`

현재는 [커피챗 샘플 폼](https://docs.google.com/forms/d/e/1FAIpQLSerkdJasPRu8_zinSQ1BNqL80EoAEiZAk32Lk_k1oFTNZGstQ/viewform?usp=publish-editor)에 연결되어 있으며, 버튼은 새 탭(`target="_blank"`)으로 열립니다.

## 파일

```
PR/
├── index.html   # 마크업 + 스타일 + 스크립트
└── README.md
```

## 배포 팁

GitHub Pages, Netlify, Vercel 등 정적 호스팅에 `index.html`만 올려도 동작합니다. Google Fonts는 CDN을 사용하므로 인터넷 연결이 있는 환경에서 폰트가 로드됩니다.
