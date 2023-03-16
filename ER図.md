## ER図(チャット)
```mermaid
erDiagram
    users ||--o{ chat_block: "blockされる"
    users ||--o{ chat_block: "blockする"
    users ||--o{ chat_rooms: "チャットルームを作成する"
    users ||--o{ chat_room_members: "チャットルームに所属する"
    chat_rooms ||--o{ chat_room_members: "所属メンバー"
    chat_rooms ||--|| dm_members: "所属メンバー"
    users ||--o{ dm_members: "DMに所属する"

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
        string public_id "public/private/protected/DM"
        string password "パスワード nullable"
    }


    chat_room_members {
        number char_room_id PK "FK"
        number user_id PK "FK"
        timestamp ban_until "いつまでバンされているか"
        boolean is_administrator "管理者か"
    }

    dm_members {
        number user_id_1 PK "FK 参加者１"
        number user_id_2 PK "FK 参加者2"
        number char_room_id FK "unique"
    }

    chat_block {
        number block_user_id PK "blockする人"
        number blocked_user_id PK "blockされる人"
        timestamp block_until "いつまでblockされるか"
    }

```

<!-- this is a comment. -->
<!-- 
Messageは実装しないので、非表示

    chat_rooms ||--o{ message: "投稿したチャンネル"
    users ||--o{ message: "投稿した人"

    message {
        number id PK
        number userId FK "投稿したユーザ"
        number char_room_id FK "投稿したチャンネル"
        string message "投稿内容"
        number created_by "投稿時刻"
    }
-->

## ER図(ゲーム)
```mermaid
erDiagram
    match_list }o--|| player: "player 1 ID"
    match_list }o--|| player: "player 2 ID"
    match_list }o--|| player: "winner ID"
    match_list {
        number id PK
        number p1 FK "player 1 ID"
        number p2 FK "player 2 ID"
        number winner FK "winner ID"
        boolean powerup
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

## ER図(2FA)
```mermaid
erDiagram
   users ||--o{ user-2FA: has
   users {
        number id PK
        string name "ユーザー名"
        timestamp created_at
        timestamp deleted_at
    }

    user-2FA {
        Integer id PK
        String secret
        Integer user_id FK
    }
```