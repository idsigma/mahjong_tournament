# 画面遷移図

## 画面遷移全体図（Mermaid）

```mermaid
graph TD
    %% エントリーポイント
    Start[トップページ] --> AdminCreate[大会作成画面]
    Start --> AdminLogin[管理者ログイン画面]
    Start --> ParticipantEntry[参加者エントリー画面]

    %% 管理者フロー
    AdminCreate --> AdminDashboard[管理者ダッシュボード]
    AdminLogin --> AdminSelectName[管理者名選択画面]
    AdminSelectName --> AdminDashboard

    AdminDashboard --> TournamentSettings[大会設定画面]
    AdminDashboard --> ParticipantManagement[参加者管理画面]
    AdminDashboard --> TableGeneration[卓組生成・編集画面]
    AdminDashboard --> ScoreInputAdmin[成績入力・修正画面 管理者用]
    AdminDashboard --> Leaderboard[順位表画面]
    AdminDashboard --> QRCodeGeneration[QRコード発行画面]

    TournamentSettings --> AdminDashboard
    ParticipantManagement --> AdminDashboard
    TableGeneration --> AdminDashboard
    ScoreInputAdmin --> AdminDashboard
    QRCodeGeneration --> AdminDashboard

    %% 参加者フロー
    ParticipantEntry --> ParticipantDashboard[対局情報・成績確認画面]
    ParticipantDashboard --> ScoreInputParticipant[成績入力画面 参加者用]
    ParticipantDashboard --> Leaderboard

    ScoreInputParticipant --> ParticipantDashboard

    %% 共通画面
    Leaderboard --> AdminDashboard
    Leaderboard --> ParticipantDashboard

    %% スタイル設定
    classDef adminScreen fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    classDef participantScreen fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef commonScreen fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef entryScreen fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px

    class AdminCreate,AdminLogin,AdminSelectName,AdminDashboard,TournamentSettings,ParticipantManagement,TableGeneration,ScoreInputAdmin,QRCodeGeneration adminScreen
    class ParticipantEntry,ParticipantDashboard,ScoreInputParticipant participantScreen
    class Leaderboard commonScreen
    class Start entryScreen
```

## 画面一覧と役割

### エントリーポイント
| 画面名 | パス（想定） | 説明 |
|--------|-------------|------|
| トップページ | `/` | アプリケーションの入口。大会作成、管理者ログイン、参加者エントリーへの導線 |

### 管理者向け画面

| 画面名 | パス（想定） | 説明 | 主な機能 |
|--------|-------------|------|----------|
| 大会作成画面 | `/admin/tournaments/new` | 新規大会を作成 | 大会名、ルール設定、管理者パスワード設定、作成者名入力 |
| 管理者ログイン画面 | `/admin/login` | 既存大会の管理画面にログイン | 大会ID + 管理者パスワード入力 |
| 管理者名選択画面 | `/admin/tournaments/:tournamentId/select-admin` | ログイン後に操作する管理者名を選択 | 既存管理者一覧から選択、または新規管理者名を入力して追加 |
| 管理者ダッシュボード | `/admin/tournaments/:tournamentId` | 管理者のホーム画面 | 各種管理機能へのナビゲーション、大会状態の概要表示 |
| 大会設定画面 | `/admin/tournaments/:tournamentId/settings` | 大会の基本設定を変更 | ルール変更、回戦数変更、大会状態管理 |
| 参加者管理画面 | `/admin/tournaments/:tournamentId/participants` | 参加者の追加・削除・編集 | 参加者一覧表示、追加フォーム、編集・削除操作 |
| 卓組生成・編集画面 | `/admin/tournaments/:tournamentId/tables` | 各回戦の卓組を生成・編集 | 自動生成、手動調整、席順設定（オプション） |
| 成績入力・修正画面（管理者用） | `/admin/tournaments/:tournamentId/scores` | 全卓の成績入力・修正 | 成績一括入力、確定後の修正 |
| QRコード発行画面 | `/admin/tournaments/:tournamentId/qr` | 参加者用QRコード生成 | QRコード表示、PDF出力 |
| 順位表画面 | `/tournaments/:tournamentId/leaderboard` | リアルタイム順位表 | 参加者の総合成績、ソート機能 |

### 参加者向け画面

| 画面名 | パス（想定） | 説明 | 主な機能 |
|--------|-------------|------|----------|
| 参加者エントリー画面 | `/tournaments/join` | 大会IDまたはQRコードで参加 | 大会ID入力、QRコードスキャン |
| 対局情報・成績確認画面 | `/tournaments/:tournamentId/participant` | 自分の対局情報と成績を表示 | 現在の回戦、卓番号、席位置（未定の場合は表示なし）、過去の成績 |
| 成績入力画面（参加者用） | `/tournaments/:tournamentId/scores/input` | 卓代表者が成績を入力 | 回戦・卓・自分のニックネーム選択、4人分の成績入力、確定 |
| 順位表画面 | `/tournaments/:tournamentId/leaderboard` | リアルタイム順位表（管理者と共通） | 参加者の総合成績、ソート機能 |

### 共通画面

| 画面名 | パス（想定） | 説明 | 主な機能 |
|--------|-------------|------|----------|
| 順位表画面 | `/tournaments/:tournamentId/leaderboard` | リアルタイム順位表 | 参加者の総合成績、ソート機能 |

## 画面遷移ルール

### 管理者フロー

1. **大会作成の流れ**
   ```
   トップページ → 大会作成画面 → 管理者ダッシュボード
   ```

2. **既存大会管理の流れ**
   ```
   トップページ → 管理者ログイン画面（大会ID + パスワード入力）
   → 管理者名選択画面 → 管理者ダッシュボード
   ```

   **管理者名選択画面**:
   - 既存の管理者一覧が表示される
   - 自分の名前を選択、または新しい管理者名を入力して追加

3. **管理者ダッシュボードから各機能へ**
   - 各管理画面への遷移は管理者ダッシュボードを起点とする
   - 各管理画面から戻る際は管理者ダッシュボードに戻る

### 参加者フロー

1. **参加者の初回アクセス**
   ```
   トップページ → 参加者エントリー画面 → 対局情報・成績確認画面
   ```
   または
   ```
   QRコードスキャン → 対局情報・成績確認画面
   ```

2. **成績入力の流れ（卓代表者）**
   ```
   対局情報・成績確認画面 → 成績入力画面 → 対局情報・成績確認画面
   ```

3. **順位表の確認**
   ```
   対局情報・成績確認画面 → 順位表画面 → 対局情報・成績確認画面
   ```

### 大会へのアクセス方法

- **管理者**: トップページから管理者ログイン、または保存したURLから直接アクセス
- **参加者**: トップページから大会ID入力、QRコードスキャン、または保存したURLから直接アクセス
- **大会IDを忘れた場合**: ブラウザの履歴、ブックマーク、またはURLを保存しておくことを推奨

## 認証・認可の扱い

### 管理者画面
- **ログインフロー**:
  1. 大会ID + 管理者パスワード（共有）を入力
  2. 認証成功後、管理者名を選択（既存の管理者一覧から選択 or 新規入力）
  3. セッションまたはJWTトークンで認証状態と選択した管理者名を保持
- 管理者として認証されていない場合は管理者画面にアクセス不可
- 操作履歴には選択した管理者名が記録される

### 参加者画面
- 大会IDのみでアクセス可能（閲覧）
- 成績入力時は回戦・卓・ニックネームの選択で本人確認
- 特別な認証は不要

## レスポンシブ対応

### PC（管理者メイン）
- 管理者向け画面は横長レイアウト
- 一覧表示、編集フォームなど広い画面を活用

### スマートフォン（参加者メイン）
- 参加者向け画面は縦長レイアウト
- タップしやすいボタンサイズ
- シンプルなナビゲーション

## 注意事項

### 大会状態による制約
- **準備中**: 管理者は全ての設定変更が可能
- **進行中**: 参加者削除不可、卓組の自動生成のみ可能
- **終了**: 成績の閲覧のみ（修正不可）

### ブラウザバック対応
- フォーム送信後のブラウザバックで二重送信を防ぐ
- Post/Redirect/Getパターンの採用

### エラーハンドリング
- 大会IDが存在しない場合 → エラーメッセージ表示
- 権限がない場合 → ログイン画面またはエラーページへリダイレクト
