IM@S Gallery - Database Design
> Status: Phase 1 detailed design draft  
> Target DBMS: MariaDB (InnoDB)  
> Character set: `utf8mb4`  
> Timestamp unit: Unix epoch milliseconds (`Date.now()`)
このドキュメントは、IM@S Gallery のデータベース設計をまとめたもの。
DDL は MariaDB 向けの初期実装案であり、実際の DB バージョンで `CHECK` 制約・照合順序などを確認してから適用すること。
1. ER diagram
```mermaid
erDiagram
    USERS ||--|| RECOVERY_CODES : has
    USERS ||--o{ EXTERNAL_ACCOUNTS : links
    USERS ||--o{ POSTS : creates
    USERS ||--o{ REVIEWS : reviews
    USERS ||--o{ REPORTS : submits
    USERS ||--o{ MODERATION_LOGS : acts
    USERS o|--o{ MODERATION_LOGS : is_target_of

    POSTS ||--o{ POST_IMAGES : contains
    POSTS ||--o| REVIEWS : receives
    POSTS ||--o{ REPORTS : receives
    POSTS ||--o{ POST_TAGS : tagged_with
    POSTS o|--o{ MODERATION_LOGS : is_target_of

    POST_IMAGES ||--o{ POST_IMAGE_IDOLS : depicts
    IDOLS ||--o{ POST_IMAGE_IDOLS : appears_in
    TAGS ||--o{ POST_TAGS : assigned_to

    BRANDS o|--o{ IDOLS : classifies

    POST_MODERATION_REASONS ||--o{ REVIEWS : explains_rejection
    POST_MODERATION_REASONS ||--o{ REPORTS : report_reason
    USER_MODERATION_REASONS ||--o{ MODERATION_LOGS : explains_action

    USERS {
        BIGINT id PK "AUTO_INCREMENT"
        VARCHAR username UK
        VARCHAR password_hash
        TEXT bio
        ENUM status
        ENUM role
        BIGINT created_at
    }
    RECOVERY_CODES {
        BIGINT user_id PK, FK
        VARCHAR code_hash
        BIGINT used_at
    }
    EXTERNAL_ACCOUNTS {
        BIGINT id PK "AUTO_INCREMENT"
        BIGINT user_id FK
        VARCHAR provider
        VARCHAR provider_user_id
        VARBINARY access_token_ciphertext
        BINARY access_token_nonce
        BINARY access_token_tag
        VARBINARY refresh_token_ciphertext
        BINARY refresh_token_nonce
        BINARY refresh_token_tag
        VARCHAR encryption_key_version
        BIGINT token_expires_at
        BIGINT connected_at
    }
    POSTS {
        BIGINT id PK "AUTO_INCREMENT"
        BIGINT user_id FK
        TEXT caption
        BOOLEAN x_permission
        BIGINT created_at
        BIGINT deleted_at
    }
    POST_IMAGES {
        BIGINT id PK "AUTO_INCREMENT"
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
        BIGINT id PK "AUTO_INCREMENT"
        VARCHAR name UK
    }
    IDOLS {
        BIGINT id PK "AUTO_INCREMENT"
        BIGINT brand_id FK
        VARCHAR name UK
    }
    TAGS {
        BIGINT id PK "AUTO_INCREMENT"
        VARCHAR name UK
    }
    REVIEWS {
        BIGINT id PK "AUTO_INCREMENT"
        BIGINT post_id UK, FK
        BIGINT reviewer_id FK
        ENUM result
        BIGINT reason_id FK
        BIGINT created_at
    }
    REPORTS {
        BIGINT id PK "AUTO_INCREMENT"
        BIGINT post_id FK
        BIGINT user_id FK
        BIGINT reason_id FK
        BIGINT created_at
    }
    POST_MODERATION_REASONS {
        BIGINT id PK "AUTO_INCREMENT"
        VARCHAR name UK
    }
    USER_MODERATION_REASONS {
        BIGINT id PK "AUTO_INCREMENT"
        VARCHAR name UK
    }
    MODERATION_LOGS {
        BIGINT id PK "AUTO_INCREMENT"
        BIGINT actor_user_id FK
        ENUM action
        BIGINT target_user_id FK
        BIGINT post_id FK
        BIGINT reason_id FK
        BIGINT created_at
    }
```
2. Table overview
Table	Purpose
`USERS`	Gallery user accounts, roles and account status
`RECOVERY_CODES`	One-time account recovery code hash per user
`EXTERNAL_ACCOUNTS`	Linked external accounts such as X
`POSTS`	Post-level information
`POST_IMAGES`	Images belonging to a post and their storage metadata
`POST_IMAGE_IDOLS`	Idols depicted in each individual image
`POST_TAGS`	Tags assigned to a post
`BRANDS`	Gallery's idol classification groups
`IDOLS`	Idol master data
`TAGS`	Tag master data
`REVIEWS`	Review result for a submitted post
`REPORTS`	User reports against posts
`POST_MODERATION_REASONS`	Reasons used for post review/report
`USER_MODERATION_REASONS`	Reasons used in moderation logs
`MODERATION_LOGS`	Moderator/admin actions
3. Constraints
3.1 Primary keys
Table	Primary key
`USERS`	`id`
`RECOVERY_CODES`	`user_id`
`EXTERNAL_ACCOUNTS`	`id`
`POSTS`	`id`
`POST_IMAGES`	`id`
`POST_IMAGE_IDOLS`	(`post_image_id`, `idol_id`)
`POST_TAGS`	(`post_id`, `tag_id`)
`BRANDS`	`id`
`IDOLS`	`id`
`TAGS`	`id`
`REVIEWS`	`id`
`REPORTS`	`id`
`POST_MODERATION_REASONS`	`id`
`USER_MODERATION_REASONS`	`id`
`MODERATION_LOGS`	`id`
3.2 UNIQUE constraints
Table	Columns	Purpose
`USERS`	`username`	Username uniqueness; case-insensitive
`EXTERNAL_ACCOUNTS`	(`user_id`, `provider`)	One linked account per provider per user
`EXTERNAL_ACCOUNTS`	(`provider`, `provider_user_id`)	One Gallery user per external account
`POST_IMAGES`	(`post_id`, `display_order`)	No duplicate order number within one post
`REVIEWS`	`post_id`	At most one review per post
`REPORTS`	(`user_id`, `post_id`)	A user can report a post only once
`BRANDS`	`name`	Brand name uniqueness
`IDOLS`	`name`	Idol name uniqueness across the entire master
`TAGS`	`name`	Tag name uniqueness
`POST_MODERATION_REASONS`	`name`	Reason name uniqueness
`USER_MODERATION_REASONS`	`name`	Reason name uniqueness
`POST_IMAGE_IDOLS` and `POST_TAGS` use composite primary keys, which also enforce pair uniqueness.
3.3 CHECK constraints
Table	Condition
`POST_IMAGES`	`display_order >= 0`
`REVIEWS`	`approved` requires `reason_id IS NULL`; `rejected` requires `reason_id IS NOT NULL`
`MODERATION_LOGS`	Action type determines which target column must be populated
3.4 Foreign keys
All foreign keys use `ON DELETE RESTRICT` and `ON UPDATE RESTRICT`.
Records are retained; physical deletion is not part of the normal application workflow.
Child	Column	Parent
`RECOVERY_CODES`	`user_id`	`USERS.id`
`EXTERNAL_ACCOUNTS`	`user_id`	`USERS.id`
`POSTS`	`user_id`	`USERS.id`
`POST_IMAGES`	`post_id`	`POSTS.id`
`POST_IMAGE_IDOLS`	`post_image_id`	`POST_IMAGES.id`
`POST_IMAGE_IDOLS`	`idol_id`	`IDOLS.id`
`POST_TAGS`	`post_id`	`POSTS.id`
`POST_TAGS`	`tag_id`	`TAGS.id`
`IDOLS`	`brand_id`	`BRANDS.id`
`REVIEWS`	`post_id`	`POSTS.id`
`REVIEWS`	`reviewer_id`	`USERS.id`
`REVIEWS`	`reason_id`	`POST_MODERATION_REASONS.id`
`REPORTS`	`post_id`	`POSTS.id`
`REPORTS`	`user_id`	`USERS.id`
`REPORTS`	`reason_id`	`POST_MODERATION_REASONS.id`
`MODERATION_LOGS`	`actor_user_id`	`USERS.id`
`MODERATION_LOGS`	`target_user_id`	`USERS.id`
`MODERATION_LOGS`	`post_id`	`POSTS.id`
`MODERATION_LOGS`	`reason_id`	`USER_MODERATION_REASONS.id`
4. Indexes
Primary-key and UNIQUE indexes are created by their constraints. The following are additional query-oriented indexes.
Table	Index columns	Typical use
`POSTS`	(`deleted_at`, `created_at`)	Public post listing excluding logically deleted posts, ordered by creation time
`POSTS`	(`user_id`, `created_at`)	User profile's post list
`POST_IMAGE_IDOLS`	(`idol_id`, `post_image_id`)	Find images/posts containing a specified idol
`POST_TAGS`	(`tag_id`, `post_id`)	Find posts with a specified tag
`IDOLS`	(`brand_id`)	Find idols belonging to a brand; omit if an equivalent FK-supporting index already exists
`REPORTS`	(`post_id`, `created_at`)	List reports for a post
`REPORTS`	(`created_at`)	Time-ordered report administration
`MODERATION_LOGS`	(`actor_user_id`, `created_at`)	Actions performed by a moderator
`MODERATION_LOGS`	(`target_user_id`, `created_at`)	Moderation history for a user
`MODERATION_LOGS`	(`post_id`, `created_at`)	Moderation history for a post
`POST_IMAGES(post_id, display_order)` is already indexed by its UNIQUE constraint, so a duplicate ordinary index is unnecessary.
InnoDB may create an index automatically to support a foreign key. Before adding an explicit index, inspect `SHOW INDEX` and avoid duplicates.
5. MariaDB DDL
The DDL below uses `BIGINT UNSIGNED AUTO_INCREMENT` for standalone surrogate primary keys. MariaDB generates these IDs automatically. Foreign-key columns and composite primary-key columns are not `AUTO_INCREMENT`. Timestamps are also stored as `BIGINT UNSIGNED` in Unix epoch milliseconds.
```sql
-- Use a database-level utf8mb4 character set.
-- Choose the collation deliberately; username uniqueness must be case-insensitive.
-- This example uses utf8mb4_unicode_ci.
SET NAMES utf8mb4 COLLATE utf8mb4_unicode_ci;

CREATE TABLE USERS (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    username VARCHAR(64) NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    bio TEXT NULL,
    status ENUM('active', 'frozen') NOT NULL DEFAULT 'active',
    role ENUM('user', 'reviewer', 'admin') NOT NULL DEFAULT 'user',
    created_at BIGINT UNSIGNED NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_users_username (username)
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;

CREATE TABLE RECOVERY_CODES (
    user_id BIGINT UNSIGNED NOT NULL,
    code_hash VARCHAR(255) NOT NULL,
    used_at BIGINT UNSIGNED NULL,
    PRIMARY KEY (user_id),
    CONSTRAINT fk_recovery_codes_user
        FOREIGN KEY (user_id) REFERENCES USERS(id)
        ON DELETE RESTRICT ON UPDATE RESTRICT
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;

CREATE TABLE EXTERNAL_ACCOUNTS (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    user_id BIGINT UNSIGNED NOT NULL,
    provider VARCHAR(32) NOT NULL,
    provider_user_id VARCHAR(191) NOT NULL,

    -- AEAD-encrypted token material (for example, AES-256-GCM).
    -- Nonce and authentication tag must be stored with the ciphertext.
    access_token_ciphertext VARBINARY(4096) NOT NULL,
    access_token_nonce BINARY(12) NOT NULL,
    access_token_tag BINARY(16) NOT NULL,

    refresh_token_ciphertext VARBINARY(4096) NULL,
    refresh_token_nonce BINARY(12) NULL,
    refresh_token_tag BINARY(16) NULL,

    encryption_key_version VARCHAR(32) NOT NULL,
    token_expires_at BIGINT UNSIGNED NULL,
    connected_at BIGINT UNSIGNED NOT NULL,

    PRIMARY KEY (id),
    UNIQUE KEY uq_external_accounts_user_provider (user_id, provider),
    UNIQUE KEY uq_external_accounts_provider_identity (provider, provider_user_id),
    CONSTRAINT fk_external_accounts_user
        FOREIGN KEY (user_id) REFERENCES USERS(id)
        ON DELETE RESTRICT ON UPDATE RESTRICT,
    CONSTRAINT chk_external_accounts_refresh_token
        CHECK (
            (refresh_token_ciphertext IS NULL
                AND refresh_token_nonce IS NULL
                AND refresh_token_tag IS NULL)
            OR
            (refresh_token_ciphertext IS NOT NULL
                AND refresh_token_nonce IS NOT NULL
                AND refresh_token_tag IS NOT NULL)
        )
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;

CREATE TABLE POSTS (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    user_id BIGINT UNSIGNED NOT NULL,
    caption TEXT NULL,
    x_permission BOOLEAN NOT NULL DEFAULT FALSE,
    created_at BIGINT UNSIGNED NOT NULL,
    deleted_at BIGINT UNSIGNED NULL,
    PRIMARY KEY (id),
    KEY idx_posts_deleted_created (deleted_at, created_at),
    KEY idx_posts_user_created (user_id, created_at),
    CONSTRAINT fk_posts_user
        FOREIGN KEY (user_id) REFERENCES USERS(id)
        ON DELETE RESTRICT ON UPDATE RESTRICT
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;

CREATE TABLE BRANDS (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_brands_name (name)
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;

CREATE TABLE IDOLS (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    brand_id BIGINT UNSIGNED NULL,
    name VARCHAR(100) NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_idols_name (name),
    KEY idx_idols_brand (brand_id),
    CONSTRAINT fk_idols_brand
        FOREIGN KEY (brand_id) REFERENCES BRANDS(id)
        ON DELETE RESTRICT ON UPDATE RESTRICT
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;

CREATE TABLE TAGS (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_tags_name (name)
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;

CREATE TABLE POST_IMAGES (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    post_id BIGINT UNSIGNED NOT NULL,
    original_storage_path VARCHAR(1024) NOT NULL,
    original_mime_type VARCHAR(127) NOT NULL,
    thumbnail_storage_path VARCHAR(1024) NOT NULL,
    thumbnail_mime_type VARCHAR(127) NOT NULL,
    display_order INT UNSIGNED NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_post_images_post_order (post_id, display_order),
    CONSTRAINT chk_post_images_display_order
        CHECK (display_order >= 0),
    CONSTRAINT fk_post_images_post
        FOREIGN KEY (post_id) REFERENCES POSTS(id)
        ON DELETE RESTRICT ON UPDATE RESTRICT
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;

CREATE TABLE POST_IMAGE_IDOLS (
    post_image_id BIGINT UNSIGNED NOT NULL,
    idol_id BIGINT UNSIGNED NOT NULL,
    PRIMARY KEY (post_image_id, idol_id),
    KEY idx_post_image_idols_idol_image (idol_id, post_image_id),
    CONSTRAINT fk_post_image_idols_image
        FOREIGN KEY (post_image_id) REFERENCES POST_IMAGES(id)
        ON DELETE RESTRICT ON UPDATE RESTRICT,
    CONSTRAINT fk_post_image_idols_idol
        FOREIGN KEY (idol_id) REFERENCES IDOLS(id)
        ON DELETE RESTRICT ON UPDATE RESTRICT
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;

CREATE TABLE POST_TAGS (
    post_id BIGINT UNSIGNED NOT NULL,
    tag_id BIGINT UNSIGNED NOT NULL,
    PRIMARY KEY (post_id, tag_id),
    KEY idx_post_tags_tag_post (tag_id, post_id),
    CONSTRAINT fk_post_tags_post
        FOREIGN KEY (post_id) REFERENCES POSTS(id)
        ON DELETE RESTRICT ON UPDATE RESTRICT,
    CONSTRAINT fk_post_tags_tag
        FOREIGN KEY (tag_id) REFERENCES TAGS(id)
        ON DELETE RESTRICT ON UPDATE RESTRICT
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;

CREATE TABLE POST_MODERATION_REASONS (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    name VARCHAR(191) NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_post_moderation_reasons_name (name)
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;

CREATE TABLE USER_MODERATION_REASONS (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    name VARCHAR(191) NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_user_moderation_reasons_name (name)
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;

CREATE TABLE REVIEWS (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    post_id BIGINT UNSIGNED NOT NULL,
    reviewer_id BIGINT UNSIGNED NOT NULL,
    result ENUM('approved', 'rejected') NOT NULL,
    reason_id BIGINT UNSIGNED NULL,
    created_at BIGINT UNSIGNED NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_reviews_post (post_id),
    CONSTRAINT chk_reviews_reason
        CHECK (
            (result = 'approved' AND reason_id IS NULL)
            OR
            (result = 'rejected' AND reason_id IS NOT NULL)
        ),
    CONSTRAINT fk_reviews_post
        FOREIGN KEY (post_id) REFERENCES POSTS(id)
        ON DELETE RESTRICT ON UPDATE RESTRICT,
    CONSTRAINT fk_reviews_reviewer
        FOREIGN KEY (reviewer_id) REFERENCES USERS(id)
        ON DELETE RESTRICT ON UPDATE RESTRICT,
    CONSTRAINT fk_reviews_reason
        FOREIGN KEY (reason_id) REFERENCES POST_MODERATION_REASONS(id)
        ON DELETE RESTRICT ON UPDATE RESTRICT
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;

CREATE TABLE REPORTS (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    post_id BIGINT UNSIGNED NOT NULL,
    user_id BIGINT UNSIGNED NOT NULL,
    reason_id BIGINT UNSIGNED NOT NULL,
    created_at BIGINT UNSIGNED NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_reports_user_post (user_id, post_id),
    KEY idx_reports_post_created (post_id, created_at),
    KEY idx_reports_created (created_at),
    CONSTRAINT fk_reports_post
        FOREIGN KEY (post_id) REFERENCES POSTS(id)
        ON DELETE RESTRICT ON UPDATE RESTRICT,
    CONSTRAINT fk_reports_user
        FOREIGN KEY (user_id) REFERENCES USERS(id)
        ON DELETE RESTRICT ON UPDATE RESTRICT,
    CONSTRAINT fk_reports_reason
        FOREIGN KEY (reason_id) REFERENCES POST_MODERATION_REASONS(id)
        ON DELETE RESTRICT ON UPDATE RESTRICT
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;

CREATE TABLE MODERATION_LOGS (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    actor_user_id BIGINT UNSIGNED NOT NULL,
    action ENUM(
        'user_frozen',
        'user_unfrozen',
        'post_deleted_for_violation'
    ) NOT NULL,
    target_user_id BIGINT UNSIGNED NULL,
    post_id BIGINT UNSIGNED NULL,
    reason_id BIGINT UNSIGNED NOT NULL,
    created_at BIGINT UNSIGNED NOT NULL,
    PRIMARY KEY (id),
    KEY idx_moderation_logs_actor_created (actor_user_id, created_at),
    KEY idx_moderation_logs_target_created (target_user_id, created_at),
    KEY idx_moderation_logs_post_created (post_id, created_at),
    CONSTRAINT chk_moderation_logs_target
        CHECK (
            (
                action IN ('user_frozen', 'user_unfrozen')
                AND target_user_id IS NOT NULL
                AND post_id IS NULL
            )
            OR
            (
                action = 'post_deleted_for_violation'
                AND target_user_id IS NULL
                AND post_id IS NOT NULL
            )
        ),
    CONSTRAINT fk_moderation_logs_actor
        FOREIGN KEY (actor_user_id) REFERENCES USERS(id)
        ON DELETE RESTRICT ON UPDATE RESTRICT,
    CONSTRAINT fk_moderation_logs_target_user
        FOREIGN KEY (target_user_id) REFERENCES USERS(id)
        ON DELETE RESTRICT ON UPDATE RESTRICT,
    CONSTRAINT fk_moderation_logs_post
        FOREIGN KEY (post_id) REFERENCES POSTS(id)
        ON DELETE RESTRICT ON UPDATE RESTRICT,
    CONSTRAINT fk_moderation_logs_reason
        FOREIGN KEY (reason_id) REFERENCES USER_MODERATION_REASONS(id)
        ON DELETE RESTRICT ON UPDATE RESTRICT
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;
```
6. Application-level rules (not fully enforceable by these table constraints)
Rule	Enforcement
Maximum 10 images per post	API validation / transaction
Maximum 20 MB per image	Upload middleware and server-side byte-size check
Only image formats are accepted	Inspect actual file content; do not trust client MIME type
Caption maximum 2,000 characters	API validation
`display_order` starts at 0 and is contiguous	API validation
A post is pending until a review row exists	Derived from absence of `REVIEWS` row
Public listing includes approved, non-deleted posts only	Query condition
A reviewer cannot review their own post	API validation (`POSTS.user_id != REVIEWS.reviewer_id`)
Frozen users cannot log in or perform user operations	Authentication / authorization layer
X auto-post requires linked X account, `x_permission = TRUE`, and approved review	Background job eligibility check
Original image is retained; thumbnail is generated from it	Image-processing pipeline
Thumbnail is at most 600×600 px and square-cropped	Image-processing pipeline
Thumbnail generation failure falls back to original image temporarily	Image-processing pipeline; later regenerate and update thumbnail path
User deletion and moderator deletion are logical deletion	Set `POSTS.deleted_at`; do not physically delete rows/files
Moderator action and corresponding state change are atomic	Database transaction
Recovery code is single-use	Verify hash and set `used_at` atomically
OAuth tokens are encrypted at rest and never logged	Backend secret management and logging policy
7. Post state
There is no `POSTS.status` column. Post state is derived as follows:
`POSTS.deleted_at IS NOT NULL` → deleted
No row in `REVIEWS` → pending
`REVIEWS.result = 'approved'` → approved
`REVIEWS.result = 'rejected'` → rejected
Deleted posts are not restored. Post rows, image metadata, associations, reviews, reports, moderation logs, and image files are retained.
8. Design notes and items to verify
`USERS.username` uses a case-insensitive collation for uniqueness and lookup while preserving the original letter case for display.
`IDOLS.name` is globally unique. An idol's Gallery classification is represented by `brand_id`; `brand_id` may be `NULL`.
`POST_IMAGE_IDOLS` associates idols with individual images, while `POST_TAGS` associates tags with the whole post.
`POSTS.x_permission` defaults to `FALSE`. Linking an X account does not itself grant permission to publish a post.
`POST_MODERATION_REASONS` and `USER_MODERATION_REASONS` are separate masters. Equivalent reason labels may be registered in both; their IDs are independent.
`MODERATION_LOGS.reason_id` always references `USER_MODERATION_REASONS`, including post deletion actions.
Do not physically delete users/posts/reasons while dependent records exist. Use logical deletion or deactivate master records if that feature is later introduced.
The sample lengths for `username`, names, paths and provider identifiers are implementation defaults where a maximum had not yet been explicitly fixed. Review them before production migration.
`EXTERNAL_ACCOUNTS` token columns include ciphertext, nonce and authentication tag for authenticated encryption. Keep encryption keys outside the database and source repository. `encryption_key_version` identifies the key used for decryption/rotation.
The exact MariaDB version and available collation should be checked on the target host. Confirm that `CHECK` constraints are enforced by the installed version.
Review the public-feed query plan with `EXPLAIN`. If filtering approved posts through `REVIEWS` becomes a bottleneck, add an index based on the actual query rather than speculatively indexing every column.
Standalone surrogate primary keys use `AUTO_INCREMENT`; do not supply IDs manually during normal inserts. Retrieve generated IDs from the database driver (for example, Knex insert results).
