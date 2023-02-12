## ER図(チャット)
```mermaid
erDiagram
    users ||--o{ chatRooms: "チャットルームを作成する"
    users ||--o{ chatMute: "ミュートされる"
    users ||--o{ chatMute: "ミュートする"
    users ||--o{ chatRoomMembers: "チャットルームに所属する"
    chatRooms ||--o{ chatRoomMembers: "所属メンバー"
    chatRooms ||--o{ message: "投稿したチャンネル"
    users ||--o{ message: "投稿した人"

    users {
        number id PK
        string name "ユーザー名"
        timestamp created_at
        timestamp deleted_at
    }

    chatRooms {
        number id PK
        string name "ルーム名"
        number created_by　FK
        bool is_public "パブリックか"
    }

    message {
        number id PK
        number userId FK "投稿したユーザ"
        number chatRoomId FK "投稿したチャンネル"
        string message "投稿内容"
        number created_by "投稿時刻"
    }


    chatRoomMembers {
        number charRoomId PK
        number userId PK
        timestamp ban_until "いつまでバンされるか"
    }

    chatMute {
        number muteUserId PK "ミュートする人"
        number mutedUserId PK "ミュートされる人"
        timestamp mute_until "いつまでミュートされるか"
    }

```

## ER図(ゲーム)
```mermaid
erDiagram
    game }o--|| users: "player 1 ID"
    game }o--|| users: "player 2 ID"
    game }o--|| users: "winner ID"
    game {
        bigint id PK
        bigint p1_id FK "player 1 ID"
        bigint p1_score
        bigint p2_id FK "player 2 ID"
        bigint p2_score
        bigint winner FK "winner ID"
        bool powerup
        timestamp start_time
        timestamp end_time
    }
    users {
        bigint id PK
        bigint total_games
        bigint total_wins
        bigint total_losses
        bigint total_powerups
        bigint win_streak
    }
```