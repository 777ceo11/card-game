# Fruit Match

뒤집힌 카드 16장에서 같은 과일 8쌍을 찾는 기억력 게임입니다.

**바로 써 보기:** https://card-game-eosin-eta.vercel.app

![Fruit Match 화면](docs/preview.webp)

## 기능

- 카드를 두 장씩 뒤집어 짝을 맞추면 100점
- 걸린 시간과 뒤집은 횟수 표시
- 일시정지와 다시 시작
- 결과 화면에 상위 3명 랭킹

## 기술

- Next.js 16, React 19, TypeScript, Tailwind CSS 4
- Google Apps Script와 구글 시트 (랭킹 저장, 코드는 `google-apps-script.js`)

## 실행

```bash
npm install
npm run dev
```

http://localhost:3000 에서 열립니다.

## 현재 상태

게임은 정상 작동합니다. 랭킹을 저장하는 구글 시트 연결은 끊겨 있어 순위가 표시되지 않습니다.
