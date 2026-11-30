# IM@S Gallery - データベース設計

 > 状態：Phase 1 詳細設計案  
 > 対象DBMS：MariaDB（InnoDB）  
 > 文字コード：`utf8mb4`  
 > タイムスタンプ：Unix epoch milliseconds（`Date.now()`）

このドキュメントは、IM@S Gallery のデータベース設計をまとめたもの。
DDL は MariaDB 向けの初期実装案であり、実際の DB バージョンで `CHECK` 制約・照合順序などを確認してから適用すること。

## 1. ER図

```mermaid
erDiagram
    USERS {
        BIGINT id PK
        VARCHAR username UK
        VARCHAR password_hash
        TEXT bio
        ENUM status
        ENUM role
        BIGINT created_at
    }

    RECOVERY_CODES {
        BIGINT user_id PK
        VARCHAR code_hash
        BIGINT used_at
    }

    EXTERNAL_ACCOUNTS {
        BIGINT id PK
        BIGINT user_id FK
        VARCHAR provider
        VARCHAR provider_user_id UK
        TEXT access_token_encrypted
        TEXT refresh_token_encrypted
        BIGINT token_expires_at
        BIGINT connected_at
    }

    POSTS {
        BIGINT id PK
        BIGINT user_id FK
        TEXT caption
        BOOLEAN x_permission
        BIGINT created_at
        BIGINT deleted_at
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
        BIGINT post_image_id PK
        BIGINT idol_id PK
    }

    POST_TAGS {
        BIGINT post_id PK
        BIGINT tag_id PK
    }

    BRANDS {
        BIGINT id PK
        VARCHAR name UK
    }

    IDOLS {
        BIGINT id PK
        BIGINT brand_id FK
        VARCHAR name UK
    }

    TAGS {
        BIGINT id PK
        VARCHAR name UK
    }

    REVIEWS {
        BIGINT id PK
        BIGINT post_id FK
        BIGINT reviewer_id FK
        ENUM result
        BIGINT reason_id FK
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
        ENUM action
        BIGINT target_user_id FK
        BIGINT post_id FK
        BIGINT reason_id FK
        BIGINT created_at
    }

    USERS ||--o| RECOVERY_CODES : "issues"
    USERS ||--o{ EXTERNAL_ACCOUNTS : "links"
    USERS ||--o{ POSTS : "creates"
    USERS ||--o{ REVIEWS : "reviews"
    USERS ||--o{ REPORTS : "reports"
    USERS ||--o{ MODERATION_LOGS : "acts"

    POSTS ||--o{ POST_IMAGES : "contains"
    POSTS ||--o| REVIEWS : "reviewed by"
    POSTS ||--o{ POST_TAGS : "tagged"
    POSTS ||--o{ REPORTS : "reported"
    POSTS ||--o{ MODERATION_LOGS : "moderated"

    POST_IMAGES ||--o{ POST_IMAGE_IDOLS : "associated"
    IDOLS ||--o{ POST_IMAGE_IDOLS : "appears in"
    TAGS ||--o{ POST_TAGS : "assigned"

    BRANDS ||--o{ IDOLS : "includes"
    POST_MODERATION_REASONS ||--o{ REVIEWS : "review reason"
    POST_MODERATION_REASONS ||--o{ REPORTS : "report reason"
    USER_MODERATION_REASONS ||--o{ MODERATION_LOGS : "action reason"

    USERS ||--o{ MODERATION_LOGS : "target"
```

## 2. テーブル概要

| テーブル | 役割 |
|---|---|
| `USERS` | ユーザーアカウント・権限・アカウント状態 |
| `RECOVERY_CODES` | ユーザーごとのリカバリーコード（ハッシュ） |
| `EXTERNAL_ACCOUNTS` | Xなどの外部アカウント連携 |
| `POSTS` | 投稿単位の情報 |
| `POST_IMAGES` | 投稿に含まれる画像と保存情報 |
| `POST_IMAGE_IDOLS` | 各画像に描写されるアイドル |
| `POST_TAGS` | 投稿に付与されるタグ |
| `BRANDS` | Gallery内のアイドル分類 |
| `IDOLS` | アイドルのマスターデータ |
| `TAGS` | タグのマスターデータ |
| `REVIEWS` | 投稿に対する審査結果 |
| `REPORTS` | 投稿に対するユーザー通報 |
| `POST_MODERATION_REASONS` | 投稿審査・通報に用いる理由 |
| `USER_MODERATION_REASONS` | モデレーションログに用いる理由 |
| `MODERATION_LOGS` | モデレーター・管理者の操作 |

## 3. 制約

### 3.1 主キー

| テーブル | 主キー |
|---|---|
| `USERS` | `id` |
| `RECOVERY_CODES` | `user_id` |
| `EXTERNAL_ACCOUNTS` | `id` |
| `POSTS` | `id` |
| `POST_IMAGES` | `id` |
| `POST_IMAGE_IDOLS` | (`post_image_id`, `idol_id`) |
| `POST_TAGS` | (`post_id`, `tag_id`) |
| `BRANDS` | `id` |
| `IDOLS` | `id` |
| `TAGS` | `id` |
| `REVIEWS` | `id` |
| `REPORTS` | `id` |
| `POST_MODERATION_REASONS` | `id` |
| `USER_MODERATION_REASONS` | `id` |
| `MODERATION_LOGS` | `id` |

### 3.2 UNIQUE制約

| テーブル | カラム | 目的 |
|---|---|---|
| `USERS` | `username` | ユーザー名の一意性（大文字・小文字を区別しない） |
| `EXTERNAL_ACCOUNTS` | (`user_id`, `provider`) | ユーザーごとに同一プロバイダーの連携は1件まで |
| `EXTERNAL_ACCOUNTS` | (`provider`, `provider_user_id`) | 外部アカウントを複数ユーザーに紐付けない |
| `POST_IMAGES` | (`post_id`, `display_order`) | 同一投稿内で表示順を重複させない |
| `REVIEWS` | `post_id` | 投稿ごとに審査結果は最大1件 |
| `REPORTS` | (`user_id`, `post_id`) | 同一ユーザーによる同一投稿への通報は1回まで |
| `BRANDS` | `name` | ブランド名の一意性 |
| `IDOLS` | `name` | アイドル名の全体一意性 |
| `TAGS` | `name` | タグ名の一意性 |
| `POST_MODERATION_REASONS` | `name` | 理由名の一意性 |
| `USER_MODERATION_REASONS` | `name` | 理由名の一意性 |

`POST_IMAGE_IDOLS` and `POST_TAGS` use composite primary keys, which also enforce pair uniqueness.

### 3.3 CHECK制約

| Table | Condition |
|---|---|
| `POST_IMAGES` | `display_order >= 0` |
| `REVIEWS` | `approved` requires `reason_id IS NULL`; `rejected` requires `reason_id IS NOT NULL` |
| `MODERATION_LOGS` | Action type determines which target column must be populated |

### 3.4 外部キー制約

すべての外部キーに `ON DELETE RESTRICT` と `ON UPDATE RESTRICT` を設定する。
データは保持する方針であり、通常の運用では物理削除を行わない。

| 子テーブル | カラム | 親テーブル |
|---|---|---|
| `RECOVERY_CODES` | `user_id` | `USERS.id` |
| `EXTERNAL_ACCOUNTS` | `user_id` | `USERS.id` |
| `POSTS` | `user_id` | `USERS.id` |
| `POST_IMAGES` | `post_id` | `POSTS.id` |
| `POST_IMAGE_IDOLS` | `post_image_id` | `POST_IMAGES.id` |
| `POST_IMAGE_IDOLS` | `idol_id` | `IDOLS.id` |
| `POST_TAGS` | `post_id` | `POSTS.id` |
| `POST_TAGS` | `tag_id` | `TAGS.id` |
| `IDOLS` | `brand_id` | `BRANDS.id` |
| `REVIEWS` | `post_id` | `POSTS.id` |
| `REVIEWS` | `reviewer_id` | `USERS.id` |
| `REVIEWS` | `reason_id` | `POST_MODERATION_REASONS.id` |
| `REPORTS` | `post_id` | `POSTS.id` |
| `REPORTS` | `user_id` | `USERS.id` |
| `REPORTS` | `reason_id` | `POST_MODERATION_REASONS.id` |
| `MODERATION_LOGS` | `actor_user_id` | `USERS.id` |
| `MODERATION_LOGS` | `target_user_id` | `USERS.id` |
| `MODERATION_LOGS` | `post_id` | `POSTS.id` |
| `MODERATION_LOGS` | `reason_id` | `USER_MODERATION_REASONS.id` |

## 4. インデックス

主キーおよびUNIQUE制約によってインデックスが作成される。以下は検索などを目的とした追加インデックス。

| テーブル | インデックス対象 | 主な用途 |
|---|---|---|
| `POSTS` | (`deleted_at`, `created_at`) | 論理削除されていない投稿を作成日時順で取得 |
| `POSTS` | (`user_id`, `created_at`) | ユーザープロフィールの投稿一覧 |
| `POST_IMAGE_IDOLS` | (`idol_id`, `post_image_id`) | 指定アイドルを含む画像・投稿の検索 |
| `POST_TAGS` | (`tag_id`, `post_id`) | 指定タグを含む投稿の検索 |
| `IDOLS` | (`brand_id`) | ブランドに所属するアイドルの検索（外部キー用の同等インデックスがあれば省略） |
| `REPORTS` | (`post_id`, `created_at`) | 投稿に対する通報一覧 |
| `REPORTS` | (`created_at`) | 通報を作成日時順に管理 |
| `MODERATION_LOGS` | (`actor_user_id`, `created_at`) | モデレーターが実行した操作の履歴 |
| `MODERATION_LOGS` | (`target_user_id`, `created_at`) | ユーザーに対するモデレーション履歴 |
| `MODERATION_LOGS` | (`post_id`, `created_at`) | 投稿に対するモデレーション履歴 |

`POST_IMAGES(post_id, display_order)` はUNIQUE制約によって既にインデックス化されているため、重複する通常のインデックスは不要。
InnoDBは外部キーをサポートするためのインデックスを自動作成する場合がある。明示的に追加する前に `SHOW INDEX` で確認し、重複を避けること。

## 5. MariaDB向けDDL

The DDL below uses `BIGINT UNSIGNED AUTO_INCREMENT` for standalone surrogate primary keys. MariaDB generates these IDs automatically. Foreign-key columns and composite primary-key columns are not `AUTO_INCREMENT`. Timestamps are also stored as `BIGINT UNSIGNED` in Unix epoch milliseconds.

```sql
-- DB全体でutf8mb4を使用する。
-- 照合順序は意図的に選択する。ユーザー名の一意性は大文字・小文字を区別しない。
-- ここではutf8mb4_unicode_ciを例として使用する。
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

    -- AES-256-GCMなどの認証付き暗号（AEAD）で暗号化したトークン。
    -- 暗号文とともにNonceおよび認証タグを保存する。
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

## 6. アプリケーション側で適用するルール（DB制約だけでは完全に保証できないもの）

| ルール | 適用方法 |
|---|---|
| 1投稿あたり最大10枚 | API側の検証・トランザクション |
| 画像1枚あたり最大20MB | アップロード処理とサーバー側のサイズ検証 |
| 画像形式のみ受け付ける | 実ファイルの内容を検査し、クライアントのMIME申告を信用しない |
| キャプション最大2,000文字 | API側の検証 |
| `display_order` は0始まりで連続させる | API側の検証 |
| `REVIEWS` 行が作成されるまでは審査待ち | `REVIEWS` 行が存在しないことから判定 |
| 公開一覧は承認済みかつ未削除の投稿のみ | クエリ条件 |
| 審査員は自分の投稿を審査できない | API側の検証（`POSTS.user_id != REVIEWS.reviewer_id`） |
| 凍結ユーザーはログインやユーザー操作ができない | 認証・認可処理 |
| X自動投稿にはX連携・`x_permission = TRUE`・審査承認が必要 | バックグラウンド処理で対象判定 |
| オリジナル画像を保持し、そこからサムネイルを生成する | 画像処理 |
| サムネイルは最大600×600pxで正方形に切り抜く | 画像処理 |
| サムネイル生成失敗時は一時的にオリジナル画像を代用する | 後から再生成してパスを更新 |
| ユーザー削除・違反による削除は論理削除 | `POSTS.deleted_at` を設定し、レコードやファイルを物理削除しない |
| モデレーター操作と対応する状態変更は一体で処理する | DBトランザクション |
| リカバリーコードは1回限り使用可能 | ハッシュ照合と `used_at` 設定を一体で処理 |
| OAuthトークンは保存時に暗号化し、ログに出力しない | バックエンドの秘密情報管理・ログ方針 |

## 7. 投稿状態

`POSTS.status` カラムは設けない。投稿状態は以下の条件から導出する。

1. `POSTS.deleted_at IS NOT NULL` → 削除済み
2. `REVIEWS` 行が存在しない → 審査待ち
3. `REVIEWS.result = 'approved'` → 承認済み
4. `REVIEWS.result = 'rejected'` → 却下

削除された投稿は復元しない。投稿レコード、画像メタデータ、関連テーブル、審査、通報、モデレーションログおよび画像ファイルは保持する。

## 8. 設計上の注意点・確認事項

- `USERS.username` は大文字・小文字を区別しない照合順序で一意性と検索を行い、表示時は登録された表記を保持する。
- `IDOLS.name` は全体で一意とする。Gallery内の分類は `brand_id` で表し、`brand_id` は `NULL` でもよい。
- `POST_IMAGE_IDOLS` は画像単位でアイドルを紐付け、`POST_TAGS` は投稿全体にタグを紐付ける。
- `POSTS.x_permission` の初期値は `FALSE`。Xアカウントを連携しただけでは投稿の掲載許可を得たことにはならない。
- `POST_MODERATION_REASONS` と `USER_MODERATION_REASONS` は別のマスタ。対応する理由名を両方に登録する場合も、IDは独立している。
- 投稿削除の措置を含め、`MODERATION_LOGS.reason_id` は常に `USER_MODERATION_REASONS` を参照する。
- 参照先となるレコードが存在するユーザー・投稿・理由を物理削除しない。必要になった場合は論理削除やマスタの無効化を検討する。
- `username`、各名称、パス、プロバイダー識別子などの長さは、上限未決定箇所に設定した暫定値。本番移行前に確認する。
- `EXTERNAL_ACCOUNTS` のトークン保存カラムには、認証付き暗号の暗号文・Nonce・認証タグを含める。暗号鍵はDBやリポジトリ外で管理し、`encryption_key_version` で使用鍵を識別する。
- 対象ホストのMariaDBバージョンと利用可能な照合順序を確認する。導入バージョンでCHECK制約が有効に適用されることも確認する。
- 公開一覧のクエリは `EXPLAIN` で実行計画を確認する。`REVIEWS` を使った承認済み投稿の絞り込みが性能上の問題になった場合、実際のクエリに基づいてインデックスを追加する。
- 単独の代理主キーには `AUTO_INCREMENT` を使用する。通常のINSERT時にIDを指定せず、KnexなどDBドライバーから採番結果を取得する。
