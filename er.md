# ER図

```mermaid


erDiagram
    USERS {
        BIGINT id PK
        VARCHAR username UK
        VARCHAR password_hash
        TEXT bio "NULL"
        ENUM status "active, frozen"
        ENUM role "user, reviewer, admin"
        BIGINT created_at
    }

    RECOVERY_CODES {
        BIGINT user_id PK, FK
        VARCHAR code_hash
        BIGINT used_at "NULL"
    }

    EXTERNAL_ACCOUNTS {
        BIGINT id PK
        BIGINT user_id FK
        VARCHAR provider
        VARCHAR provider_user_id
        TEXT access_token_encrypted
        TEXT refresh_token_encrypted "NULL"
        BIGINT token_expires_at "NULL"
        BIGINT connected_at
    }

    POSTS {
        BIGINT id PK
        BIGINT user_id FK
        TEXT caption "NULL, max 2000 chars"
        BOOLEAN x_permission
        BIGINT created_at
        BIGINT deleted_at "NULL"
    }

    POST_IMAGES {
        BIGINT id PK
        BIGINT post_id FK
        VARCHAR original_storage_path
        VARCHAR original_mime_type
        VARCHAR thumbnail_storage_path
        VARCHAR thumbnail_mime_type
        INT display_order
    }

    POST_IMAGE_IDOLS {
        BIGINT post_image_id PK, FK
        BIGINT idol_id PK, FK
    }

    POST_TAGS {
        BIGINT post_id PK, FK
        BIGINT tag_id PK, FK
    }

    BRANDS {
        BIGINT id PK
        VARCHAR name UK
    }

    IDOLS {
        BIGINT id PK
        BIGINT brand_id FK "NULL"
        VARCHAR name UK
    }

    TAGS {
        BIGINT id PK
        VARCHAR name UK
    }

    REVIEWS {
        BIGINT id PK
        BIGINT post_id FK, UK
        BIGINT reviewer_id FK
        ENUM result "approved, rejected"
        BIGINT reason_id FK "NULL"
        BIGINT created_at
    }

    REPORTS {
        BIGINT id PK
        BIGINT post_id FK
        BIGINT user_id FK
        BIGINT reason_id FK
        BIGINT created_at
    }

    POST_MODERATION_REASONS {
        BIGINT id PK
        VARCHAR name UK
    }

    USER_MODERATION_REASONS {
        BIGINT id PK
        VARCHAR name UK
    }

    MODERATION_LOGS {
        BIGINT id PK
        BIGINT actor_user_id FK
        ENUM action "user_frozen, user_unfrozen, post_deleted_for_violation"
        BIGINT target_user_id FK "NULL"
        BIGINT post_id FK "NULL"
        BIGINT reason_id FK
        BIGINT created_at
    }

    USERS ||--|| RECOVERY_CODES : has
    USERS ||--o{ EXTERNAL_ACCOUNTS : links
    USERS ||--o{ POSTS : creates
    USERS ||--o{ REVIEWS : reviews
    USERS ||--o{ REPORTS : reports

    POSTS ||--o{ POST_IMAGES : contains
    POSTS ||--o| REVIEWS : receives
    POSTS ||--o{ REPORTS : receives
    POSTS ||--o{ POST_TAGS : has

    POST_IMAGES ||--o{ POST_IMAGE_IDOLS : identifies
    IDOLS ||--o{ POST_IMAGE_IDOLS : appears_in

    TAGS ||--o{ POST_TAGS : assigned_to
    BRANDS o|--o{ IDOLS : classifies

    POST_MODERATION_REASONS ||--o{ REVIEWS : used_by
    POST_MODERATION_REASONS ||--o{ REPORTS : used_by

    USERS ||--o{ MODERATION_LOGS : performs
    USERS o|--o{ MODERATION_LOGS : target
    POSTS o|--o{ MODERATION_LOGS : target
    USER_MODERATION_REASONS ||--o{ MODERATION_LOGS : used_by
```
