# DS Visualizer

Python 스타일 리스트·딕셔너리 선언문을 붙여 넣으면 표 형태의 시각 에셋으로 변환해 PNG로 내보냅니다. 수업 자료·발표 슬라이드에 자료구조를 깔끔하게 표현할 때 씁니다.

## 기능

- `name = [a, b, c]` — 리스트를 한 줄 표로 시각화 (인덱스 행 포함/제외 선택)
- `name = {k: v, ...}` — 딕셔너리를 키-값 두 칸 표로 시각화
- 한 입력창에서 여러 자료구조를 동시에 표시
- 7가지 강조색 (funky neon 팔레트) · 투명·크림·흰색·어두움 배경
- 폰트 크기 조절 (14px – 56px)
- 3× 픽셀 레이티오 PNG 저장 / 클립보드 복사
- 마지막 설정 `localStorage`에 자동 저장

## 시작하기

```bash
npm install
npm run dev
```

`http://localhost:5173`에서 열립니다.

## 스크립트

| 명령 | 설명 |
| --- | --- |
| `npm run dev` | 개발 서버 실행 |
| `npm run build` | 타입 체크 후 프로덕션 빌드 |
| `npm run preview` | 빌드 결과 미리보기 |
| `npm run lint` | ESLint 검사 |

## 기술 스택

React 19 · TypeScript · Vite · [`@studio-baeks/funky-ui`](https://www.npmjs.com/package/@studio-baeks/funky-ui) · html-to-image

## 배포 (Vercel)

저장소를 Vercel에 연결하면 `vercel.json` 설정대로 자동 배포됩니다. CLI로 배포하려면:

```bash
npm i -g vercel
vercel        # 프리뷰
vercel --prod # 프로덕션
```

## 라이선스

[MIT](./LICENSE)
