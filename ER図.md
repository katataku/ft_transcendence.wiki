## ER図(チャット)
```mermaid
erDiagram
    users ||--o{ chatRooms: "1人のユーザーは0以上のチャットルームを作成する"
    users ||--o{ chatMute: ""
    users ||--o{ chatRoomMembers: ""
    chatRooms ||--o{ chatRoomMembers: ""
    chatRooms ||--o{ message: ""
    users ||--o{ message: ""

    users {
        bigint id PK
        string name "ユーザー名"
        timestamp created_at
        timestamp deleted_at
    }

    chatRooms {
        bigint id PK
        string name "ルーム名"
        bigint created_by FK
        bool is_public "パブリックか"
    }

    message {
        bigint id PK
        bigint userId FK "投稿したユーザ"
        bigint chatRoomId FK "投稿したチャンネル"
        string message "投稿内容"
        bigint created_by "投稿時刻"
    }


    chatRoomMembers {
        bigint charRoomId PK
        bigint userId PK
        timestamp ban_until "いつまでバンされるか"
    }

    chatMute {
        bigint muteUserId PK "ミュートする人"
        bigint mutedUserId PK "ミュートされる人"
    }

```

## ER図(ゲーム)
```mermaid
erDiagram
    users
```