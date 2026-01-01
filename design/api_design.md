# API設計書

## 基本方針

### アーキテクチャ
- RESTful API
- Next.js API Routes (`/app/api/...` または `/pages/api/...`)
- JSON形式でのリクエスト/レスポンス

### 認証方式
- **セッションベース認証**を採用
- セッションストア：Redis（`@vercel/kv`推奨）
- Cookie: HttpOnly, Secure, SameSite=Lax
- 管理者：大会ID + 管理者パスワード + 管理者名
- 参加者：大会IDのみ（閲覧）、成績入力時は追加検証

### エラーレスポンス形式
```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "エラーメッセージ"
  }
}
```

## エンドポイント一覧

### 1. 大会管理（Tournament）

#### 1.1 大会作成
```
POST /api/tournaments
```

**リクエストボディ:**
```json
{
  "name": "第1回麻雀大会",
  "gameType": "HANCHAN",
  "totalRounds": 4,
  "maxTables": 20,
  "adminPassword": "password123",
  "creatorName": "山田太郎",
  "ruleTemplateId": 1,
  "customRules": null
}
```

**レスポンス:** (201 Created)
```json
{
  "tournament": {
    "id": "uuid",
    "tournamentId": "a1b2c3",
    "name": "第1回麻雀大会",
    "gameType": "HANCHAN",
    "totalRounds": 4,
    "maxTables": 20,
    "status": "PREPARING",
    "currentRound": 0,
    "createdAt": "2026-01-01T10:00:00Z"
  },
  "administrator": {
    "id": "uuid",
    "name": "山田太郎",
    "isCreator": true
  }
}
```

**エラー:**
- 400: バリデーションエラー（必須項目不足、不正な値）

---

#### 1.2 大会情報取得
```
GET /api/tournaments/:tournamentId
```

**レスポンス:** (200 OK)
```json
{
  "id": "uuid",
  "tournamentId": "a1b2c3",
  "name": "第1回麻雀大会",
  "gameType": "HANCHAN",
  "totalRounds": 4,
  "maxTables": 20,
  "status": "IN_PROGRESS",
  "currentRound": 2,
  "ruleTemplateId": 1,
  "customRules": null,
  "createdAt": "2026-01-01T10:00:00Z",
  "updatedAt": "2026-01-01T11:00:00Z",
  "finishedAt": null
}
```

**エラー:**
- 404: 大会が存在しない

---

#### 1.3 大会設定更新（管理者のみ）
```
PATCH /api/tournaments/:tournamentId
```

**リクエストヘッダー:**
- Cookie: `session_id={session_id}` (自動送信)

**リクエストボディ:**
```json
{
  "name": "第1回麻雀大会（修正版）",
  "totalRounds": 5,
  "status": "IN_PROGRESS",
  "customRules": {
    "aka_dora": false
  }
}
```

**レスポンス:** (200 OK)
```json
{
  "tournament": {
    "id": "uuid",
    "tournamentId": "a1b2c3",
    "name": "第1回麻雀大会（修正版）",
    "totalRounds": 5,
    "status": "IN_PROGRESS",
    "updatedAt": "2026-01-01T12:00:00Z"
  }
}
```

**エラー:**
- 401: 認証エラー
- 403: 権限なし（管理者でない）
- 404: 大会が存在しない

---

### 2. 認証（Authentication）

#### 2.1 管理者ログイン（パスワード認証）
```
POST /api/auth/admin/login
```

**リクエストボディ:**
```json
{
  "tournamentId": "a1b2c3",
  "adminPassword": "password123"
}
```

**レスポンス:** (200 OK)
```json
{
  "sessionId": "session_uuid",
  "tournament": {
    "id": "uuid",
    "tournamentId": "a1b2c3",
    "name": "第1回麻雀大会"
  }
}
```

**Set-Cookie:**
```
session_id=session_uuid; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=86400
```

**セッションストア（Redis）に保存:**
```json
{
  "tournamentId": "a1b2c3",
  "authenticated": true,
  "administratorId": null,
  "administratorName": null,
  "createdAt": "2026-01-01T10:00:00Z"
}
```

**エラー:**
- 401: 認証失敗（大会IDまたはパスワードが間違っている）
- 404: 大会が存在しない

---

#### 2.2 管理者名選択/追加
```
POST /api/auth/admin/select
```

**リクエストヘッダー:**
- Cookie: `session_id={session_id}`

**リクエストボディ:**
```json
{
  "administratorId": "uuid",
  "newAdministratorName": null
}
```
または
```json
{
  "administratorId": null,
  "newAdministratorName": "佐藤花子"
}
```

**レスポンス:** (200 OK)
```json
{
  "administrator": {
    "id": "uuid",
    "name": "佐藤花子",
    "isCreator": false
  }
}
```

**セッションストア更新:**
```json
{
  "tournamentId": "a1b2c3",
  "authenticated": true,
  "administratorId": "uuid",
  "administratorName": "佐藤花子",
  "createdAt": "2026-01-01T10:00:00Z"
}
```

**エラー:**
- 401: 認証エラー（セッションが存在しない、または期限切れ）
- 400: バリデーションエラー（両方nullまたは両方指定）
- 404: 指定されたadministratorIdが存在しない

---

#### 2.3 管理者一覧取得（ログイン後）
```
GET /api/tournaments/:tournamentId/administrators
```

**リクエストヘッダー:**
- Cookie: `session_id={session_id}`

**レスポンス:** (200 OK)
```json
{
  "administrators": [
    {
      "id": "uuid1",
      "name": "山田太郎",
      "isCreator": true
    },
    {
      "id": "uuid2",
      "name": "佐藤花子",
      "isCreator": false
    }
  ]
}
```

**エラー:**
- 401: 認証エラー（セッションが存在しない、または期限切れ）

---

#### 2.4 ログアウト
```
POST /api/auth/admin/logout
```

**リクエストヘッダー:**
- Cookie: `session_id={session_id}`

**レスポンス:** (200 OK)
```json
{
  "message": "ログアウトしました"
}
```

**処理:**
- Redisからセッションを削除
- Cookieをクリア（Max-Age=0）

**エラー:**
- なし（セッションが存在しなくてもOK）

---

### 3. 参加者管理（Participants）

#### 3.1 参加者一覧取得
```
GET /api/tournaments/:tournamentId/participants
```

**レスポンス:** (200 OK)
```json
{
  "participants": [
    {
      "id": "uuid",
      "nickname": "プレイヤー1",
      "fullName": "田中一郎",
      "displayOrder": 1,
      "createdAt": "2026-01-01T10:00:00Z"
    }
  ]
}
```

**エラー:**
- 404: 大会が存在しない

---

#### 3.2 参加者追加（管理者のみ）
```
POST /api/tournaments/:tournamentId/participants
```

**リクエストヘッダー:**
- `Authorization: Bearer {token}`

**リクエストボディ:**
```json
{
  "nickname": "プレイヤー2",
  "fullName": "鈴木二郎",
  "displayOrder": 2
}
```

**レスポンス:** (201 Created)
```json
{
  "participant": {
    "id": "uuid",
    "nickname": "プレイヤー2",
    "fullName": "鈴木二郎",
    "displayOrder": 2,
    "createdAt": "2026-01-01T10:05:00Z"
  }
}
```

**エラー:**
- 401: 認証エラー
- 403: 権限なし
- 400: バリデーションエラー（ニックネーム重複など）

---

#### 3.3 参加者更新（管理者のみ）
```
PATCH /api/tournaments/:tournamentId/participants/:participantId
```

**リクエストヘッダー:**
- `Authorization: Bearer {token}`

**リクエストボディ:**
```json
{
  "nickname": "プレイヤー2改",
  "fullName": "鈴木次郎"
}
```

**レスポンス:** (200 OK)
```json
{
  "participant": {
    "id": "uuid",
    "nickname": "プレイヤー2改",
    "fullName": "鈴木次郎",
    "updatedAt": "2026-01-01T10:10:00Z"
  }
}
```

**エラー:**
- 401: 認証エラー
- 403: 権限なし
- 404: 参加者が存在しない

---

#### 3.4 参加者削除（管理者のみ、大会開始前のみ）
```
DELETE /api/tournaments/:tournamentId/participants/:participantId
```

**リクエストヘッダー:**
- `Authorization: Bearer {token}`

**レスポンス:** (204 No Content)

**エラー:**
- 401: 認証エラー
- 403: 権限なし、または大会開始後
- 404: 参加者が存在しない

---

### 4. 卓組管理（Tables & TableSeats）

#### 4.1 回戦の卓組一覧取得
```
GET /api/tournaments/:tournamentId/rounds/:roundNumber/tables
```

**レスポンス:** (200 OK)
```json
{
  "round": {
    "id": "uuid",
    "roundNumber": 1,
    "status": "IN_PROGRESS"
  },
  "tables": [
    {
      "id": "uuid",
      "tableNumber": 1,
      "seats": [
        {
          "windPosition": "EAST",
          "participant": {
            "id": "uuid",
            "nickname": "プレイヤー1"
          }
        },
        {
          "windPosition": null,
          "participant": {
            "id": "uuid",
            "nickname": "プレイヤー2"
          }
        },
        {
          "windPosition": null,
          "participant": {
            "id": "uuid",
            "nickname": "プレイヤー3"
          }
        },
        {
          "windPosition": null,
          "participant": {
            "id": "uuid",
            "nickname": "プレイヤー4"
          }
        }
      ]
    }
  ]
}
```

**エラー:**
- 404: 大会または回戦が存在しない

---

#### 4.2 卓組自動生成（管理者のみ）
```
POST /api/tournaments/:tournamentId/rounds/:roundNumber/tables/generate
```

**リクエストヘッダー:**
- `Authorization: Bearer {token}`

**リクエストボディ:**
```json
{
  "assignWindPositions": false
}
```

**パラメータ:**
- `assignWindPositions` (boolean, optional): 席順を自動設定するか（デフォルト: `false`）
  - `false`: 席順は未決定（`windPosition = null`）のまま生成
  - `true`: 席順をランダムに自動設定

**レスポンス:** (201 Created)
```json
{
  "round": {
    "id": "uuid",
    "roundNumber": 1,
    "status": "PENDING"
  },
  "tables": [
    {
      "id": "uuid",
      "tableNumber": 1,
      "seats": [...]
    }
  ]
}
```

**エラー:**
- 401: 認証エラー
- 403: 権限なし
- 400: すでに卓組が存在する

---

#### 4.3 卓組手動編集（管理者のみ）
```
PATCH /api/tournaments/:tournamentId/rounds/:roundNumber/tables/:tableId
```

**リクエストヘッダー:**
- `Authorization: Bearer {token}`

**リクエストボディ:**
```json
{
  "seats": [
    {
      "windPosition": "EAST",
      "participantId": "uuid1"
    },
    {
      "windPosition": null,
      "participantId": "uuid2"
    },
    {
      "windPosition": null,
      "participantId": "uuid3"
    },
    {
      "windPosition": null,
      "participantId": "uuid4"
    }
  ]
}
```

**注意:**
- `windPosition`は省略可能（デフォルト: `null`）
- `null`の場合、席順は未決定（現場で決定）

**レスポンス:** (200 OK)
```json
{
  "table": {
    "id": "uuid",
    "tableNumber": 1,
    "seats": [...]
  }
}
```

**エラー:**
- 401: 認証エラー
- 403: 権限なし
- 404: 卓が存在しない
- 400: バリデーションエラー（席数が4でない、重複など）

---

#### 4.4 席順の一括自動設定（管理者のみ）
```
POST /api/tournaments/:tournamentId/rounds/:roundNumber/tables/assign-wind-positions
```

**リクエストヘッダー:**
- Cookie: `session_id={session_id}`

**リクエストボディ:** (空でもOK)
```json
{}
```

**処理内容:**
- 指定した回戦の全卓の席順（`wind_position`）をランダムに設定
- すでに席順が設定済みの卓は上書き

**レスポンス:** (200 OK)
```json
{
  "message": "席順を設定しました",
  "tablesUpdated": 5
}
```

**エラー:**
- 401: 認証エラー
- 403: 権限なし
- 404: 回戦が存在しない

---

### 5. 成績管理（GameResults）

#### 5.1 成績入力（参加者・管理者）
```
POST /api/tournaments/:tournamentId/rounds/:roundNumber/tables/:tableId/scores
```

**リクエストヘッダー:**
- 参加者の場合：なし（検証はボディで行う）
- 管理者の場合：`Authorization: Bearer {token}`

**リクエストボディ:**
```json
{
  "submitterNickname": "プレイヤー1",
  "scores": [
    {
      "participantId": "uuid1",
      "rawScore": 28000
    },
    {
      "participantId": "uuid2",
      "rawScore": 25000
    },
    {
      "participantId": "uuid3",
      "rawScore": 24000
    },
    {
      "participantId": "uuid4",
      "rawScore": 23000
    }
  ]
}
```

**バックエンド処理:**
1. `rawScore`の合計が配給原点と一致するか検証（例：100,000点）
2. `rawScore`を降順にソートして順位を決定
3. 同点の場合は順位を分ける（平均順位）
   - 例：2位と3位が同点 → 両者とも2.5位として扱い、順位点も平均化
4. ルールテンプレートに基づいて`finalScore`を計算
   - `finalScore = (rawScore - return_points) / 1000 + rank_points[rank] + uma[rank] + oka`
5. DBに保存

**レスポンス:** (201 Created)
```json
{
  "gameResults": [
    {
      "id": "uuid",
      "participantId": "uuid1",
      "rawScore": 28000,
      "finalScore": 45.0,
      "rank": 1,
      "isConfirmed": true,
      "confirmedBy": "プレイヤー1"
    },
    {
      "id": "uuid",
      "participantId": "uuid2",
      "rawScore": 25000,
      "finalScore": 10.0,
      "rank": 2,
      "isConfirmed": true,
      "confirmedBy": "プレイヤー1"
    },
    {
      "id": "uuid",
      "participantId": "uuid3",
      "rawScore": 24000,
      "finalScore": -5.0,
      "rank": 3,
      "isConfirmed": true,
      "confirmedBy": "プレイヤー1"
    },
    {
      "id": "uuid",
      "participantId": "uuid4",
      "rawScore": 23000,
      "finalScore": -10.0,
      "rank": 4,
      "isConfirmed": true,
      "confirmedBy": "プレイヤー1"
    }
  ]
}
```

**エラー:**
- 400: バリデーションエラー（合計点不一致、参加者が卓に存在しない、submitterが卓に存在しない、配列長が4でない）
- 404: 大会、回戦、卓が存在しない
- 403: すでに確定済み（管理者のみ修正可能）

---

#### 5.2 成績修正（管理者のみ）
```
PATCH /api/tournaments/:tournamentId/rounds/:roundNumber/tables/:tableId/scores
```

**リクエストヘッダー:**
- `Authorization: Bearer {token}`

**リクエストボディ:** (5.1と同じ)

**レスポンス:** (200 OK)

**エラー:**
- 401: 認証エラー
- 403: 権限なし

---

#### 5.3 参加者の成績一覧取得
```
GET /api/tournaments/:tournamentId/participants/:participantId/scores
```

**レスポンス:** (200 OK)
```json
{
  "participant": {
    "id": "uuid",
    "nickname": "プレイヤー1"
  },
  "scores": [
    {
      "roundNumber": 1,
      "tableNumber": 1,
      "rawScore": 28000,
      "finalScore": 45.0,
      "rank": 1
    }
  ],
  "totalScore": 45.0
}
```

**エラー:**
- 404: 大会または参加者が存在しない

---

### 6. 順位表（Leaderboard）

#### 6.1 順位表取得
```
GET /api/tournaments/:tournamentId/leaderboard
```

**レスポンス:** (200 OK)
```json
{
  "tournament": {
    "id": "uuid",
    "tournamentId": "a1b2c3",
    "name": "第1回麻雀大会",
    "currentRound": 2
  },
  "leaderboard": [
    {
      "rank": 1,
      "participant": {
        "id": "uuid",
        "nickname": "プレイヤー1",
        "fullName": "田中一郎"
      },
      "totalScore": 85.5,
      "gamesPlayed": 2
    },
    {
      "rank": 2,
      "participant": {
        "id": "uuid",
        "nickname": "プレイヤー2",
        "fullName": "鈴木二郎"
      },
      "totalScore": 40.0,
      "gamesPlayed": 2
    }
  ]
}
```

**エラー:**
- 404: 大会が存在しない

---

### 7. ルールテンプレート（RuleTemplates）

#### 7.1 システムルールテンプレート一覧取得
```
GET /api/rule-templates
```

**レスポンス:** (200 OK)
```json
{
  "templates": [
    {
      "id": 1,
      "name": "Mリーグルール",
      "templateType": "SYSTEM",
      "rules": {
        "aka_dora": true,
        "uma": [15, 5, -5, -15],
        "oka": 0,
        "rank_points": [30, 10, -10, -30],
        "starting_points": 25000,
        "return_points": 30000
      }
    },
    {
      "id": 2,
      "name": "最高位戦ルール",
      "templateType": "SYSTEM",
      "rules": {...}
    }
  ]
}
```

---

#### 7.2 大会専用ルールテンプレート作成（管理者のみ）
```
POST /api/tournaments/:tournamentId/rule-templates
```

**リクエストヘッダー:**
- `Authorization: Bearer {token}`

**リクエストボディ:**
```json
{
  "name": "第1回大会専用ルール",
  "rules": {
    "aka_dora": false,
    "uma": [20, 10, -10, -20],
    "oka": 0,
    "rank_points": [30, 10, -10, -30],
    "starting_points": 25000,
    "return_points": 30000
  }
}
```

**レスポンス:** (201 Created)
```json
{
  "template": {
    "id": 3,
    "name": "第1回大会専用ルール",
    "templateType": "TOURNAMENT_CUSTOM",
    "tournamentId": "uuid",
    "rules": {...}
  }
}
```

**エラー:**
- 401: 認証エラー
- 403: 権限なし
- 400: バリデーションエラー

---

### 8. QRコード生成

#### 8.1 参加者用QRコード生成（管理者のみ）
```
GET /api/tournaments/:tournamentId/qr
```

**リクエストヘッダー:**
- `Authorization: Bearer {token}`

**レスポンス:** (200 OK)
```json
{
  "qrCodeUrl": "data:image/png;base64,iVBORw0KG...",
  "participantUrl": "https://example.com/tournaments/a1b2c3/participant"
}
```

**エラー:**
- 401: 認証エラー
- 403: 権限なし
- 404: 大会が存在しない

---

## HTTPステータスコード一覧

| コード | 意味 | 使用例 |
|--------|------|--------|
| 200 | OK | GET/PATCH成功 |
| 201 | Created | POST成功（リソース作成） |
| 204 | No Content | DELETE成功 |
| 400 | Bad Request | バリデーションエラー |
| 401 | Unauthorized | 認証エラー |
| 403 | Forbidden | 権限なし |
| 404 | Not Found | リソースが存在しない |
| 500 | Internal Server Error | サーバーエラー |

---

## セッション管理の仕様

### Cookieの仕様
```
session_id=<UUID>; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=86400
```

- **HttpOnly**: JavaScriptからアクセス不可（XSS対策）
- **Secure**: HTTPS接続でのみ送信
- **SameSite=Lax**: CSRF対策
- **Max-Age=86400**: 24時間（1日）

### セッションストア（Redis）
**キー**: `session:{session_id}`
**値**:
```json
{
  "tournamentId": "a1b2c3",
  "authenticated": true,
  "administratorId": "uuid",
  "administratorName": "山田太郎",
  "createdAt": "2026-01-01T10:00:00Z",
  "lastAccessedAt": "2026-01-01T11:00:00Z"
}
```

**TTL**: 24時間（86400秒）

### セッション検証ミドルウェア
```typescript
// 擬似コード
async function requireAdminSession(req) {
  const sessionId = req.cookies.session_id;
  if (!sessionId) throw new UnauthorizedError();

  const session = await redis.get(`session:${sessionId}`);
  if (!session) throw new UnauthorizedError();

  if (!session.authenticated || !session.administratorId) {
    throw new UnauthorizedError();
  }

  // セッション有効期限を延長
  await redis.expire(`session:${sessionId}`, 86400);

  return session;
}
```

---

## リアルタイム更新

### WebSocket / Server-Sent Events（検討中）
順位表のリアルタイム更新には以下の選択肢がある：
- **Option 1**: ポーリング（定期的にGET /api/tournaments/:tournamentId/leaderboard）
- **Option 2**: Server-Sent Events (SSE)
- **Option 3**: WebSocket

当面は**Option 1（ポーリング）**で実装し、必要に応じてSSEまたはWebSocketを検討。

---

## バリデーションルール

### 大会作成
- `name`: 1〜255文字
- `gameType`: "TONPUU" または "HANCHAN"
- `totalRounds`: 1〜20
- `maxTables`: 1〜50
- `adminPassword`: 8〜255文字
- `creatorName`: 1〜255文字

### 参加者追加
- `nickname`: 1〜255文字、大会内で一意
- `fullName`: 0〜255文字（任意）

### 成績入力
- `scores`: 配列長4（必須）
- `rawScore`: 素点の合計が配給原点と一致（例：東風戦25,000点×4=100,000点、半荘戦も同様）
- `participantId`: 卓に存在する参加者のID
- `submitterNickname`: 卓に存在する参加者のニックネーム

**順位計算ルール:**
- 素点降順でソート → 順位決定
- 同点の場合は平均順位を使用
  - 例：1位28000点、2位=3位25000点、4位22000点
  - 順位：1位、2.5位、2.5位、4位
  - 順位点とウマも平均化して適用

---

## 次のステップ

- [ ] 各エンドポイントの詳細な実装仕様
- [ ] Prismaスキーマの作成
- [ ] 認証ミドルウェアの実装方針
- [ ] エラーハンドリングの統一
