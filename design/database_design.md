# データベース設計

## 設計方針

### サロゲートキー（UUID）の採用理由
本設計では、全てのテーブルで`id (UUID)`をサロゲートキー（代理キー）として採用しています。

**採用理由：**
1. **Prismaとの親和性**: Prismaでは単一カラムの主キーを推奨しており、リレーション定義が簡潔になる
2. **リレーションの簡素化**: JOINが単一カラムで済み、クエリがシンプルになる
3. **将来の変更に強い**: ビジネスキーが変更されても主キーへの影響がない
4. **パフォーマンス**: 複合キーよりもインデックスサイズが小さく、検索が高速

**データ整合性の担保：**
- サロゲートキーを主キーとしつつ、自然キー（複合キー）には`@@unique`制約を設定
- これにより、ビジネスロジック上の一意性も保証される

各テーブル定義では以下を明記：
- **主キー**: `id (UUID)`
- **ユニーク制約**: ビジネスロジック上の一意性を保証する複合キー
- **インデックス**: 検索パフォーマンス向上のための追加インデックス

## ER図

```mermaid
erDiagram
    Tournament ||--o{ Participant : "1:N"
    Tournament ||--o{ Round : "1:N"
    Tournament ||--o{ Administrator : "1:N"
    Tournament ||--o{ Table : "1:N"
    Tournament ||--o{ TableSeat : "1:N"
    Tournament ||--o{ GameResult : "1:N"
    Tournament ||--o{ OperationLog : "1:N"
    Tournament }o--|| RuleTemplate : "N:1"

    Round ||--o{ Table : "1:N"
    Round ||--o{ GameResult : "1:N"

    Table ||--o{ TableSeat : "1:N"
    Table ||--o{ GameResult : "1:N"

    Participant ||--o{ TableSeat : "1:N"
    Participant ||--o{ GameResult : "1:N"

    Tournament {
        uuid id PK
        varchar tournament_id UK
        varchar name
        varchar admin_password
        enum game_type
        int total_rounds
        int max_tables
        int rule_template_id FK
        json custom_rules
        enum status
        int current_round
        timestamp created_at
        timestamp updated_at
        timestamp finished_at
    }

    RuleTemplate {
        int id PK
        varchar name UK
        json rules
        enum template_type
        uuid tournament_id FK
        timestamp created_at
        timestamp updated_at
    }

    Administrator {
        uuid id PK
        uuid tournament_id FK
        varchar name
        boolean is_creator
        timestamp created_at
    }

    Participant {
        uuid id PK
        uuid tournament_id FK
        varchar nickname
        varchar full_name
        int display_order
        timestamp created_at
        timestamp updated_at
    }

    Round {
        uuid id PK
        uuid tournament_id FK
        int round_number
        enum status
        timestamp created_at
        timestamp updated_at
        timestamp started_at
        timestamp finished_at
    }

    Table {
        uuid id PK
        uuid tournament_id FK
        uuid round_id FK
        int table_number
        timestamp created_at
        timestamp updated_at
    }

    TableSeat {
        uuid id PK
        uuid tournament_id FK
        uuid table_id FK
        uuid participant_id FK
        enum wind_position "NULL=未決定"
        timestamp created_at
    }

    GameResult {
        uuid id PK
        uuid tournament_id FK
        uuid table_id FK
        uuid round_id FK
        uuid participant_id FK
        int raw_score
        decimal final_score
        int rank
        boolean is_confirmed
        timestamp confirmed_at
        varchar confirmed_by
        timestamp created_at
        timestamp updated_at
    }

    OperationLog {
        uuid id PK
        uuid tournament_id FK
        varchar operation_type
        varchar target_type
        uuid target_id
        varchar operator
        json operation_detail
        timestamp created_at
    }
```

## リレーションシップ概要

- **Tournament（大会）**: システムの中心エンティティ
  - Participant（参加者）、Round（回戦）、Administrator（管理者）を持つ
  - RuleTemplate（ルールテンプレート）を参照（オプション）
  - Table、TableSeat、GameResult、OperationLogも直接参照（パフォーマンス最適化）

- **Round（回戦）**: 大会内の各回戦を表す
  - Table（卓）を複数持つ
  - GameResult（対局結果）を複数持つ

- **Table（卓）**: 各回戦の卓を表す
  - TableSeat（卓席）を4つ持つ
  - GameResult（対局結果）を4つ持つ

- **Participant（参加者）**: 大会参加者
  - TableSeat（卓席）を通じて卓に配置される
  - GameResult（対局結果）を複数持つ

- **TableSeat（卓席）**: 卓と参加者の中間テーブル
  - 席位置（東南西北）の情報を持つ

- **GameResult（対局結果）**: 対局の結果
  - 参加者、卓、回戦を参照
  - 素点、最終得点、順位を記録

## テーブル定義

### 1. Tournament (大会)

| カラム名 | 型 | NULL | 制約 | 説明 |
|---------|-----|------|------|------|
| id | UUID | NOT NULL | PK | 主キー |
| tournament_id | VARCHAR(6) | NOT NULL | | 大会ID（英数字6桁） |
| name | VARCHAR(255) | NOT NULL | | 大会名 |
| admin_password | VARCHAR(255) | NOT NULL | | 管理者パスワード（ハッシュ化） |
| game_type | ENUM('TONPUU', 'HANCHAN') | NOT NULL | | 対局形式（東風戦/半荘戦） |
| total_rounds | INTEGER | NOT NULL | | 総回戦数 |
| max_tables | INTEGER | NOT NULL | | 最大卓数（デフォルト20） |
| rule_template_id | INTEGER | NULL | FK → RuleTemplate.id | ルールテンプレートID（カスタムの場合NULL） |
| custom_rules | JSON | NULL | | カスタムルール設定 |
| status | ENUM('PREPARING', 'IN_PROGRESS', 'FINISHED') | NOT NULL | | 大会状態 |
| current_round | INTEGER | NOT NULL | | 現在の回戦数（デフォルト0） |
| created_at | TIMESTAMP | NOT NULL | | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | | 更新日時 |
| finished_at | TIMESTAMP | NULL | | 終了日時 |

**ユニーク制約:**
- `tournament_id` (大会IDは一意)

**インデックス:**
- `status`
- `created_at`

---

### 2. RuleTemplate (ルールテンプレート)

| カラム名 | 型 | NULL | 制約 | 説明 |
|---------|-----|------|------|------|
| id | INTEGER | NOT NULL | PK | 主キー（AUTO_INCREMENT） |
| name | VARCHAR(255) | NOT NULL | | テンプレート名（例：Mリーグルール） |
| rules | JSON | NOT NULL | | ルール設定（赤ドラ、ウマ・オカ、順位点など） |
| template_type | ENUM('SYSTEM', 'TOURNAMENT_CUSTOM') | NOT NULL | | テンプレート種別 |
| tournament_id | UUID | NULL | FK → Tournament.id (CASCADE) | 大会ID（TOURNAMENT_CUSTOMの場合のみ） |
| created_at | TIMESTAMP | NOT NULL | | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | | 更新日時 |

**ルール設定（JSON）の例:**
```json
{
  "aka_dora": true,
  "uma": [15, 5, -5, -15],
  "oka": 0,
  "rank_points": [30, 10, -10, -30],
  "starting_points": 25000,
  "return_points": 30000
}
```

**テンプレート種別（template_type）の説明:**
- `SYSTEM`: システム提供のテンプレート（Mリーグルール、最高位戦ルールなど）
  - 削除不可
  - 編集不可（システム管理者のみ可能）
  - システム起動時にシードデータとして登録
  - `tournament_id`はNULL
- `TOURNAMENT_CUSTOM`: 特定の大会専用のテンプレート
  - その大会でのみ使用
  - 大会終了後、大会削除時に自動削除される（CASCADE）
  - `tournament_id`には該当する大会のIDが入る

**外部キー:**
- `tournament_id` → Tournament.id (ON DELETE CASCADE)

**ユニーク制約:**
- `name` (テンプレート名は一意)

**インデックス:**
- `tournament_id`

---

### 3. Administrator (管理者)

| カラム名 | 型 | NULL | 制約 | 説明 |
|---------|-----|------|------|------|
| id | UUID | NOT NULL | PK | 主キー |
| tournament_id | UUID | NOT NULL | FK → Tournament.id (CASCADE) | 大会ID |
| name | VARCHAR(255) | NOT NULL | | 管理者名 |
| is_creator | BOOLEAN | NOT NULL | | 大会作成者か（デフォルトfalse） |
| created_at | TIMESTAMP | NOT NULL | | 作成日時 |

**外部キー:**
- `tournament_id` → Tournament.id (ON DELETE CASCADE)

**ユニーク制約:**
- `(tournament_id, name)` (同じ大会内で管理者名は一意)

**インデックス:**
- `tournament_id`

---

### 4. Participant (参加者)

| カラム名 | 型 | NULL | 制約 | 説明 |
|---------|-----|------|------|------|
| id | UUID | NOT NULL | PK | 主キー |
| tournament_id | UUID | NOT NULL | FK → Tournament.id (CASCADE) | 大会ID |
| nickname | VARCHAR(255) | NOT NULL | | ニックネーム |
| full_name | VARCHAR(255) | NULL | | 氏名（任意） |
| display_order | INTEGER | NOT NULL | | 表示順序 |
| created_at | TIMESTAMP | NOT NULL | | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | | 更新日時 |

**外部キー:**
- `tournament_id` → Tournament.id (ON DELETE CASCADE)

**ユニーク制約:**
- `(tournament_id, nickname)` (同じ大会内でニックネームは一意)

**インデックス:**
- `tournament_id`

---

### 5. Round (回戦)

| カラム名 | 型 | NULL | 制約 | 説明 |
|---------|-----|------|------|------|
| id | UUID | NOT NULL | PK | 主キー |
| tournament_id | UUID | NOT NULL | FK → Tournament.id (CASCADE) | 大会ID |
| round_number | INTEGER | NOT NULL | | 回戦番号（1から開始） |
| status | ENUM('PENDING', 'IN_PROGRESS', 'FINISHED') | NOT NULL | | 回戦状態 |
| created_at | TIMESTAMP | NOT NULL | | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | | 更新日時 |
| started_at | TIMESTAMP | NULL | | 開始日時 |
| finished_at | TIMESTAMP | NULL | | 終了日時 |

**外部キー:**
- `tournament_id` → Tournament.id (ON DELETE CASCADE)

**ユニーク制約:**
- `(tournament_id, round_number)` (同じ大会内で回戦番号は一意)

**インデックス:**
- `tournament_id`

---

### 6. Table (卓)

| カラム名 | 型 | NULL | 制約 | 説明 |
|---------|-----|------|------|------|
| id | UUID | NOT NULL | PK | 主キー |
| tournament_id | UUID | NOT NULL | FK → Tournament.id (CASCADE) | 大会ID |
| round_id | UUID | NOT NULL | FK → Round.id (CASCADE) | 回戦ID |
| table_number | INTEGER | NOT NULL | | 卓番号（1から開始） |
| created_at | TIMESTAMP | NOT NULL | | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | | 更新日時 |

**外部キー:**
- `tournament_id` → Tournament.id (ON DELETE CASCADE)
- `round_id` → Round.id (ON DELETE CASCADE)

**ユニーク制約:**
- `(round_id, table_number)` (同じ回戦内で卓番号は一意)

**インデックス:**
- `tournament_id`
- `round_id`

---

### 7. TableSeat (卓席)

| カラム名 | 型 | NULL | 制約 | 説明 |
|---------|-----|------|------|------|
| id | UUID | NOT NULL | PK | 主キー |
| tournament_id | UUID | NOT NULL | FK → Tournament.id (CASCADE) | 大会ID |
| table_id | UUID | NOT NULL | FK → Table.id (CASCADE) | 卓ID |
| participant_id | UUID | NOT NULL | FK → Participant.id (CASCADE) | 参加者ID |
| wind_position | ENUM('EAST', 'SOUTH', 'WEST', 'NORTH') | NULL | | 席位置（東南西北、NULL=未決定） |
| created_at | TIMESTAMP | NOT NULL | | 作成日時 |

**外部キー:**
- `tournament_id` → Tournament.id (ON DELETE CASCADE)
- `table_id` → Table.id (ON DELETE CASCADE)
- `participant_id` → Participant.id (ON DELETE CASCADE)

**ユニーク制約:**
- `(table_id, wind_position)` (同じ卓内で席位置は一意、NULLは除外)
- `(table_id, participant_id)` (同じ卓内で参加者は一意)

**注意事項:**
- `wind_position`がNULLの場合、席順は未決定（現場でサイコロ等で決定）
- 管理者が必要に応じて事前に席順を設定可能（オプション機能）
- `(table_id, wind_position)`のユニーク制約は、NULLの場合は複数行許可される（SQL標準の動作）

**インデックス:**
- `tournament_id`
- `participant_id`

---

### 8. GameResult (対局結果)

| カラム名 | 型 | NULL | 制約 | 説明 |
|---------|-----|------|------|------|
| id | UUID | NOT NULL | PK | 主キー |
| tournament_id | UUID | NOT NULL | FK → Tournament.id (CASCADE) | 大会ID |
| table_id | UUID | NOT NULL | FK → Table.id (CASCADE) | 卓ID |
| round_id | UUID | NOT NULL | FK → Round.id (CASCADE) | 回戦ID |
| participant_id | UUID | NOT NULL | FK → Participant.id (CASCADE) | 参加者ID |
| raw_score | INTEGER | NOT NULL | | 素点 |
| final_score | DECIMAL(10,1) | NOT NULL | | 最終得点（ウマ・オカ適用後） |
| rank | INTEGER | NOT NULL | | 順位（1-4） |
| is_confirmed | BOOLEAN | NOT NULL | | 確定済みか（デフォルトfalse） |
| confirmed_at | TIMESTAMP | NULL | | 確定日時 |
| confirmed_by | VARCHAR(255) | NULL | | 確定者（参加者 or 管理者） |
| created_at | TIMESTAMP | NOT NULL | | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | | 更新日時 |

**外部キー:**
- `tournament_id` → Tournament.id (ON DELETE CASCADE)
- `table_id` → Table.id (ON DELETE CASCADE)
- `round_id` → Round.id (ON DELETE CASCADE)
- `participant_id` → Participant.id (ON DELETE CASCADE)

**ユニーク制約:**
- `(table_id, participant_id)` (同じ卓内で参加者の結果は一意)

**インデックス:**
- `tournament_id`
- `round_id, participant_id`
- `participant_id`

---

### 9. OperationLog (操作履歴)

| カラム名 | 型 | NULL | 制約 | 説明 |
|---------|-----|------|------|------|
| id | UUID | NOT NULL | PK | 主キー |
| tournament_id | UUID | NOT NULL | FK → Tournament.id (CASCADE) | 大会ID |
| operation_type | VARCHAR(50) | NOT NULL | | 操作種別（CREATE, UPDATE, DELETE等） |
| target_type | VARCHAR(50) | NOT NULL | | 対象種別（PARTICIPANT, TABLE, RESULT等） |
| target_id | UUID | NULL | | 対象ID |
| operator | VARCHAR(255) | NOT NULL | | 操作者（管理者名 or 参加者ニックネーム） |
| operation_detail | JSON | NULL | | 操作詳細 |
| created_at | TIMESTAMP | NOT NULL | | 作成日時 |

**外部キー:**
- `tournament_id` → Tournament.id (ON DELETE CASCADE)

**ユニーク制約:**
- なし（同じ操作が複数回記録される可能性がある）

**インデックス:**
- `tournament_id, created_at`
- `created_at`

---

## データ保持ポリシー

### 自動削除
- 大会終了日（`finished_at`）から6ヶ月経過した大会データを自動削除
- 関連する全てのデータは外部キーのCASCADE設定により自動削除される

### バックアップタイミング
- 日次バックアップ：毎日深夜
- 回戦終了時バックアップ：大会進行中、各回戦の状態が`FINISHED`になったタイミング

---

## 主要なクエリパターン

### 1. 順位表の取得
```sql
SELECT
  p.id,
  p.nickname,
  p.full_name,
  SUM(gr.final_score) as total_score,
  COUNT(gr.id) as games_played
FROM participants p
LEFT JOIN game_results gr ON p.id = gr.participant_id AND gr.is_confirmed = true
WHERE p.tournament_id = ?
GROUP BY p.id
ORDER BY total_score DESC;
```

### 2. 参加者の対局情報取得（何回戦・何卓・何席）
```sql
SELECT
  r.round_number,
  t.table_number,
  ts.wind
FROM table_seats ts
JOIN tables t ON ts.table_id = t.id
JOIN rounds r ON t.round_id = r.id
WHERE ts.participant_id = ? AND r.round_number = ?;
```

### 3. 同卓履歴の取得（卓組アルゴリズム用）
```sql
SELECT
  ts1.participant_id as participant1_id,
  ts2.participant_id as participant2_id,
  COUNT(*) as coplay_count
FROM table_seats ts1
JOIN table_seats ts2 ON ts1.table_id = ts2.table_id AND ts1.participant_id < ts2.participant_id
JOIN tables t ON ts1.table_id = t.id
JOIN rounds r ON t.round_id = r.id
WHERE r.tournament_id = ?
GROUP BY ts1.participant_id, ts2.participant_id;
```

### 4. 卓の成績入力状況確認
```sql
SELECT
  COUNT(*) as entered_count
FROM game_results
WHERE table_id = ? AND is_confirmed = false;
```

---

## スケーラビリティに関する考慮事項

### パーティショニング
現時点では不要だが、将来的にデータ量が増えた場合：
- `game_results`テーブルを`tournament_id`でパーティショニング
- `operation_log`テーブルを`created_at`（月単位）でパーティショニング

### インデックス戦略
- 頻繁に検索される`tournament_id`にはインデックスを付与
- 順位表計算などの集計クエリを考慮したインデックス設計
- 複合インデックスは使用頻度の高いクエリパターンに基づいて追加

### キャッシュ戦略
- 順位表は変更頻度が低いため、Redis等でキャッシュ可能
- 成績確定時にキャッシュを無効化

---

## Prismaスキーマへの変換

上記のテーブル定義は、Prismaスキーマファイル（`schema.prisma`）として実装します。
詳細な実装は開発フェーズで作成します。
