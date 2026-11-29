# game-categories

모바일프로그래밍 과제4(과제3 앱 GitHub 연동)에서 사용하는 **데이터와 사진 저장소**입니다.
GameCategories 앱이 실행될 때 이 저장소의 `games.json`과 `images/` 안의 사진을 받아 와서 화면에 보여 줍니다.

## 구성

```
game-categories/
├── games.json   플랫폼 · 게임 데이터 (플랫폼 3개, 게임 24개)
├── images/      플랫폼 · 게임 사진 27장
└── README.md
```

## games.json 구조

플랫폼 안에 게임 목록이 들어 있는 중첩 구조입니다.

```json
[
  {
    "id": 1,
    "name": "플랫폼 이름",
    "description": "플랫폼 설명",
    "img_src": "https://raw.githubusercontent.com/Yuna-K8/game-categories/main/images/파일이름.png",
    "games": [
      {
        "id": 1,
        "name": "게임 이름",
        "genre": "fps",
        "description": "게임 설명",
        "developer": "개발사",
        "release": "출시 시기",
        "img_src": "https://raw.githubusercontent.com/Yuna-K8/game-categories/main/images/파일이름.png"
      }
    ]
  }
]
```

| 항목 | 설명 |
|---|---|
| `id` | 플랫폼끼리, 게임끼리 겹치지 않는 번호 |
| `genre` | `fps`, `rpg`, `rhythm` 중 하나 |
| `img_src` | 사진의 raw 주소 전체 |

## 주소

앱은 아래 주소를 기준으로 파일을 받습니다.

```
https://raw.githubusercontent.com/Yuna-K8/game-categories/main/
```

- 데이터: `…/main/games.json`
- 사진: `…/main/images/<파일이름>`

## 앱

- 앱 이름: GameCategories (Jetpack Compose)
- 사용 기술: Retrofit, kotlinx.serialization, Coil
- 화면: 플랫폼 목록 → 게임 목록 → 게임 정보

> 이 저장소는 수업 과제 제출을 위해 Public으로 공개되어 있습니다.
