```mermaid
erDiagram
    members {
        bigint id PK
        varchar name
        varchar account_name
        datetime last_login_at
        enum status
        datetime created_at
        datetime updated_at
    }

    member_emails {
        bigint id PK
        bigint member_id FK
        varchar email
        datetime created_at
    }

    posts {
        bigint id PK
        bigint member_id FK
        text content
        datetime created_at
    }

    replies {
        bigint id PK
        bigint post_id FK
        bigint member_id FK
        text content
        datetime created_at
    }

    tags {
        bigint id PK
        varchar name
    }

    post_tags {
        bigint post_id FK
        bigint tag_id FK
    }

    reply_tags {
        bigint reply_id FK
        bigint tag_id FK
    }

    stamp_types {
        bigint id PK
        varchar name
        varchar image_path
    }

    reactions_posts {
        bigint id PK
        bigint post_id FK
        bigint member_id FK
        bigint stamp_type_id FK
    }

    reactions_replies {
        bigint id PK
        bigint reply_id FK
        bigint member_id FK
        bigint stamp_type_id FK
    }

    members ||--o{ member_emails : "has"
    members ||--o{ posts : "writes"
    members ||--o{ replies : "writes"
    posts ||--o{ replies : "has"
    posts ||--o{ post_tags : "tagged"
    replies ||--o{ reply_tags : "tagged"
    tags ||--o{ post_tags : "used"
    tags ||--o{ reply_tags : "used"
    stamp_types ||--o{ reactions_posts : "used"
    stamp_types ||--o{ reactions_replies : "used"
    posts ||--o{ reactions_posts : "reacted"
    replies ||--o{ reactions_replies : "reacted"
```