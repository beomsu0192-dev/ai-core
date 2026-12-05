# AI CORE - PLAY

AI로 만든 게임을 플레이하고 평가하는 웹사이트입니다. 서버 없이 동작합니다. 업로드와 평점을 모두가 공유하려면 [FIREBASE.md](FIREBASE.md)를 따라 하세요.

## GitHub Pages로 공개하기
1. GitHub에서 새 **Public** 저장소를 만듭니다. (예: `ai-core-play`)
2. **Add file → Upload files**에서 이 폴더 안의 파일과 `games` 폴더를 모두 끌어다 놓고 **Commit changes**를 누릅니다.
3. **Settings → Pages**에서 Source를 `Deploy from a branch`, Branch를 `main`, 폴더를 `/ (root)`로 고르고 **Save**를 누릅니다.
4. 몇 분 뒤 `https://<아이디>.github.io/ai-core-play/` 로 접속합니다.

## 모든 방문자에게 보이는 게임 추가하기
1. 게임 HTML 파일 하나를 `games` 폴더에 올립니다. CSS, JavaScript, 이미지는 파일 안에 모두 넣습니다.
2. `games/games.json`에 항목을 추가합니다. 항목 사이에는 쉼표가 필요합니다.

```json
{
  "id": "my-game",
  "title": "내 게임",
  "genre": "퍼즐",
  "tool": "Claude",
  "desc": "게임 설명",
  "date": "2026-12-06",
  "file": "games/my-game.html",
  "prompt": "AI에게 요청한 내용 (선택)",
  "notes": "제작 과정 메모 (선택)"
}
```

- `id`: 영문, 숫자, `-`, `_`만 사용하며 게임마다 달라야 합니다.
- `genre`: 액션, 아케이드, 퍼즐, 전략, RPG, 어드벤처, 시뮬레이션, 스포츠·레이싱, 리듬, 캐주얼, 기타

## 알아둘 점
- 사이트의 "게임 올리기"로 올린 게임, 평점, 플레이 수, 랭킹은 **방문자 각자의 브라우저에만** 저장됩니다.
- Firebase를 연결하면 모든 방문자가 공유합니다. (FIREBASE.md)
- 직접 확인한 게임만 저장소에 추가하세요.
