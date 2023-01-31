## ER図
```mermaid
erDiagram
    users ||--o{ chatRooms: "1人のユーザーは0以上のチャットを作成する"
    users ||--o{ chatRoomMembers: ""
    chatRooms ||--o{ chatRoomMembers: ""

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
        timestamp created_at
        timestamp deleted_at
    }

    chatRoomMembers {
        bigint charRoomId PK
        bigint userId PK
        bool is_banned "バンされているか"
    }
```