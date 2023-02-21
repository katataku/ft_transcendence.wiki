## ER図(チャット)
```mermaid
erDiagram
    users ||--o{ chat_rooms: "チャットルームを作成する"
    users ||--o{ chat_mute: "ミュートされる"
    users ||--o{ chat_mute: "ミュートする"
    users ||--o{ chat_room_members: "チャットルームに所属する"
    chat_rooms ||--o{ chat_room_members: "所属メンバー"
    chat_rooms ||--o{ message: "投稿したチャンネル"
    users ||--o{ message: "投稿した人"

    users {
        number id PK
        string name "ユーザー名"
        timestamp created_at
        timestamp deleted_at
    }

    chat_rooms {
        number id PK
        string name "ルーム名"
        number created_by FK
        number public_id "1:public/2:private/3:protected/4:DM"
        string password "パスワード nullable"
    }

    message {
        number id PK
        number userId FK "投稿したユーザ"
        number char_room_id FK "投稿したチャンネル"
        string message "投稿内容"
        number created_by "投稿時刻"
    }

    chat_room_members {
        number char_room_id PK "FK"
        number user_id PK "FK"
        boolean is_baned "バンされているか"
        boolean is_administrator "管理者か"
    }

    chat_mute {
        number mute_user_id PK "ミュートする人"
        number muted_user_id PK "ミュートされる人"
        timestamp mute_until "いつまでミュートされるか"
    }

```

## ER図(ゲーム)
```mermaid
erDiagram
    match_list }o--|| player: "player 1 ID"
    match_list }o--|| player: "player 2 ID"
    match_list }o--|| player: "winner ID"
    match_list {
        number id PK
        number p1_id FK "player 1 ID"
        number p1_score
        number p2_id FK "player 2 ID"
        number p2_score
        number winner FK "winner ID"
        boolean powerup
        timestamp start_time
        timestamp end_time
    }
    player {
        number id PK
        string user_name
        number matches
        number wins
        number losses
        number powerups
        number win_streak
    }
```