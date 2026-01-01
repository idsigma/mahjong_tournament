# 卓組アルゴリズム設計

## 概要

麻雀大会における卓組（テーブルアサインメント）の自動生成アルゴリズムについて、数学的背景、複数のアプローチ、および実装方針を定義する。

---

## 問題定義

### 入力

- 参加者数: `4n` 人（4 の倍数）
- 回戦数: `m` 回
- 過去の同卓履歴（2 回戦以降）

### 出力

- 各回戦における卓組
  - 各卓は必ず 4 人
  - 全参加者が各回戦で必ず 1 卓に配置
  - 可能な限り同じ参加者と重複しない

### 制約条件

#### 必須制約

1. 全参加者が各回戦で必ず 1 卓に配置される
2. 各卓は必ず 4 人
3. 同じ回戦で 1 人が複数卓に現れない

#### 最適化目標（優先順）

1. **第 1 優先**: 同卓回数の最大値を最小化
   - `max(coplay_count[i][j])` を最小化
2. **第 2 優先**: 同卓回数の分散を最小化
   - 全てのペアで同卓回数が均等に

---

## 数学的背景

### 問題の分類

この問題は **Resolvable Balanced Incomplete Block Design (RBIBD)** または **Social Golfer Problem** の変種である。

- **ブロック**: 卓（4 人）
- **ポイント**: 参加者
- **ラウンド**: 回戦

### 理論的上限

各参加者は 1 回の対局で 3 人と同卓する。

**理論上の最大回戦数（全員が最大 1 回ずつ同卓する場合）**:

```
max_rounds = ⌊(4n - 1) / 3⌋
```

**例:**

- 12 人 (n=3): 最大 11/3 = **3 回戦**
- 16 人 (n=4): 最大 15/3 = **5 回戦**
- 20 人 (n=5): 最大 19/3 = **6 回戦**
- 24 人 (n=6): 最大 23/3 = **7 回戦**

### 計算量の問題

- この問題は **NP 困難**
- 参加者数が増えると組み合わせ爆発
- 厳密解を求めるのは現実的でない（大規模の場合）

---

## アルゴリズム比較

### アルゴリズム 1: ランダム割り当て（ベースライン）

#### 概要

参加者をランダムにシャッフルして、4 人ずつ卓に割り当てる。

#### メリット

- 実装が極めて簡単
- 計算時間が非常に短い（O(n)）

#### デメリット

- 同卓回数の偏りが大きい
- 最適性の保証なし

#### 用途

- 1 回戦目のみ
- テスト用

---

### アルゴリズム 2: 貪欲法（推奨・MVP 実装）

#### 概要

同卓履歴が少ないペアを優先的に組み合わせる貪欲アルゴリズム。

#### アルゴリズム手順

```typescript
function generateTablesGreedy(
	participants: Participant[],
	coplayHistory: CoplayHistory
): Table[] {
	const tables: Table[] = [];
	const remainingParticipants = [...participants];

	// 参加者をシャッフル（偏りを防ぐ）
	shuffle(remainingParticipants);

	while (remainingParticipants.length > 0) {
		// 最初の1人を取る
		const firstPlayer = remainingParticipants.shift()!;
		const tableMembers = [firstPlayer];

		// 残り3人を選ぶ
		for (let i = 0; i < 3; i++) {
			// 現在の卓メンバーと同卓回数が最も少ない人を選ぶ
			const bestCandidate = findBestCandidate(
				tableMembers,
				remainingParticipants,
				coplayHistory
			);
			tableMembers.push(bestCandidate);
			remainingParticipants.splice(
				remainingParticipants.indexOf(bestCandidate),
				1
			);
		}

		tables.push({ members: tableMembers });
	}

	return tables;
}

function findBestCandidate(
	currentMembers: Participant[],
	candidates: Participant[],
	history: CoplayHistory
): Participant {
	let bestCandidate = candidates[0];
	let minTotalCoplay = Infinity;

	for (const candidate of candidates) {
		// この候補者と現在の卓メンバー全員との同卓回数の合計
		let totalCoplay = 0;
		for (const member of currentMembers) {
			totalCoplay += getCoplayCount(member.id, candidate.id, history);
		}

		if (totalCoplay < minTotalCoplay) {
			minTotalCoplay = totalCoplay;
			bestCandidate = candidate;
		}
	}

	return bestCandidate;
}
```

#### 計算量

- 時間計算量: **O(n²)**
  - n: 参加者数
  - 卓数 × 候補者探索 = (n/4) × (n × 4) = O(n²)
- 空間計算量: **O(n²)** （同卓履歴の保存）

#### メリット

- 実装が比較的簡単
- 実行時間が速い（20 人で数十 ms 程度）
- 実用的な品質の解が得られる
- 決定論的（同じ入力で同じ出力）

#### デメリット

- 局所最適解に陥る可能性
- 理論上限に近い回戦数では品質が低下

#### 適用範囲

- **参加者数**: 4〜40 人程度
- **回戦数**: 理論上限の 80%以下で良好

---

### アルゴリズム 3: シミュレーテッドアニーリング（将来拡張）

#### 概要

確率的に改悪を許容しながら、徐々に最適解に近づけるメタヒューリスティック。

#### アルゴリズム手順

```typescript
function generateTablesSA(
	participants: Participant[],
	coplayHistory: CoplayHistory,
	maxIterations = 10000
): Table[] {
	// 初期解（ランダムまたは貪欲法）
	let currentSolution = generateRandomTables(participants);
	let currentScore = calculateScore(currentSolution, coplayHistory);
	let bestSolution = currentSolution;
	let bestScore = currentScore;

	let temperature = 100.0; // 初期温度
	const coolingRate = 0.995; // 冷却率

	for (let iter = 0; iter < maxIterations; iter++) {
		// 近傍解の生成（2人をスワップ）
		const neighbor = generateNeighbor(currentSolution);
		const neighborScore = calculateScore(neighbor, coplayHistory);

		// 受理判定
		const delta = neighborScore - currentScore;
		if (delta < 0 || Math.random() < Math.exp(-delta / temperature)) {
			currentSolution = neighbor;
			currentScore = neighborScore;

			// ベスト更新
			if (currentScore < bestScore) {
				bestSolution = currentSolution;
				bestScore = currentScore;
			}
		}

		// 温度を下げる
		temperature *= coolingRate;
	}

	return bestSolution;
}

function calculateScore(tables: Table[], history: CoplayHistory): number {
	let score = 0;
	for (const table of tables) {
		for (let i = 0; i < 4; i++) {
			for (let j = i + 1; j < 4; j++) {
				const coplayCount = getCoplayCount(
					table.members[i].id,
					table.members[j].id,
					history
				);
				// 二乗でペナルティを強化
				score += coplayCount * coplayCount;
			}
		}
	}
	return score;
}
```

#### 計算量

- 時間計算量: **O(n² × iterations)**
  - iterations: 反復回数（通常 10,000〜100,000）
- 実行時間: 数秒〜数十秒

#### メリット

- 高品質な解が得られる
- 局所最適解を脱出可能
- 大規模問題にも対応

#### デメリット

- 実装が複雑
- 実行時間が長い
- パラメータチューニングが必要
- 非決定論的（実行ごとに結果が変わる）

#### 適用範囲

- **参加者数**: 40 人以上
- **回戦数**: 理論上限に近い場合
- バックグラウンドジョブとして実行

---

## 同卓履歴の管理

### データ構造

```typescript
type CoplayHistory = {
	// "participantId1_participantId2" -> count
	// 小さいIDを先にしてソート済み
	[pairKey: string]: number;
};

function getPairKey(id1: string, id2: string): string {
	return id1 < id2 ? `${id1}_${id2}` : `${id2}_${id1}`;
}

function getCoplayCount(
	id1: string,
	id2: string,
	history: CoplayHistory
): number {
	return history[getPairKey(id1, id2)] || 0;
}

function incrementCoplay(
	id1: string,
	id2: string,
	history: CoplayHistory
): void {
	const key = getPairKey(id1, id2);
	history[key] = (history[key] || 0) + 1;
}
```

### データベースへの保存

同卓履歴は TableSeat テーブルから動的に計算する（専用テーブルは不要）。

```sql
-- 特定の2人の同卓回数を取得
SELECT COUNT(DISTINCT ts1.table_id) as coplay_count
FROM table_seats ts1
JOIN table_seats ts2 ON ts1.table_id = ts2.table_id
WHERE ts1.participant_id = 'uuid1'
  AND ts2.participant_id = 'uuid2'
  AND ts1.tournament_id = 'tournament_uuid';
```

---

## エッジケースの処理

### ケース 1: 参加者数が 4 の倍数でない

**対処方法**: BYE 参加者を追加

```typescript
function adjustParticipants(participants: Participant[]): Participant[] {
	const remainder = participants.length % 4;
	if (remainder === 0) return participants;

	const byeCount = 4 - remainder;
	const adjustedParticipants = [...participants];

	for (let i = 0; i < byeCount; i++) {
		adjustedParticipants.push({
			id: `BYE_${i}`,
			nickname: `BYE_${i}`,
			isBye: true,
		});
	}

	return adjustedParticipants;
}
```

**注意事項**:

- BYE 参加者を含む卓は実際には対局しない
- 画面には表示しない、またはグレーアウト表示
- 成績入力は不要

### ケース 2: 理論上限を超える回戦数

**対処方法**: 事前警告 + ベストエフォート

```typescript
function checkFeasibility(
	participantCount: number,
	rounds: number
): {
	isFeasible: boolean;
	theoreticalMax: number;
	message: string;
} {
	const theoreticalMax = Math.floor((participantCount - 1) / 3);

	if (rounds <= theoreticalMax) {
		return {
			isFeasible: true,
			theoreticalMax,
			message: "全員が最大1回ずつ同卓する配置が可能です。",
		};
	}

	return {
		isFeasible: false,
		theoreticalMax,
		message: `警告: ${rounds}回戦は理論上限（${theoreticalMax}回戦）を超えています。必ず重複が発生します。`,
	};
}
```

---

## 実装方針

### フェーズ 1（MVP）: 貪欲法

**実装範囲**:

- 貪欲法アルゴリズム
- 同卓履歴の管理
- エッジケース処理

**目標**:

- 20 人程度までで実用的な品質
- 実行時間 < 100ms

**実装ファイル**:

```
src/lib/algorithms/tableAssignment/greedy.ts
src/lib/algorithms/tableAssignment/coplayHistory.ts
src/lib/algorithms/tableAssignment/types.ts
```

### フェーズ 2（将来拡張）: シミュレーテッドアニーリング

**実装範囲**:

- SA アルゴリズム
- バックグラウンドジョブ（Next.js API Route + Redis Queue）
- プログレス表示

**目標**:

- 40 人以上でも高品質
- 理論上限に近い回戦数でも対応

---

## テスト方針

### 単体テスト

```typescript
describe("Table Assignment Algorithm", () => {
	test("12人3回戦: 完全回避可能", () => {
		const participants = generateParticipants(12);
		const tables = generateTablesGreedy(participants, {});

		// 同卓回数の最大値が1以下
		const maxCoplay = calculateMaxCoplay(tables);
		expect(maxCoplay).toBeLessThanOrEqual(1);
	});

	test("16人5回戦: 完全回避可能", () => {
		const participants = generateParticipants(16);
		const tables = generateTablesGreedy(participants, {});

		const maxCoplay = calculateMaxCoplay(tables);
		expect(maxCoplay).toBeLessThanOrEqual(1);
	});

	test("16人6回戦: 重複発生（理論上限超過）", () => {
		const participants = generateParticipants(16);
		const tables = generateTablesGreedy(participants, {});

		// 理論上限5回戦を超えるため、必ず重複発生
		const maxCoplay = calculateMaxCoplay(tables);
		expect(maxCoplay).toBeGreaterThan(1);
	});

	test("参加者数が4の倍数でない場合: BYE追加", () => {
		const participants = generateParticipants(14);
		const adjusted = adjustParticipants(participants);

		expect(adjusted.length).toBe(16);
		expect(adjusted.filter((p) => p.isBye).length).toBe(2);
	});
});
```

### パフォーマンステスト

```typescript
describe("Performance", () => {
	test("20人5回戦: 100ms以内", () => {
		const participants = generateParticipants(20);

		const startTime = performance.now();
		generateTablesGreedy(participants, {});
		const endTime = performance.now();

		expect(endTime - startTime).toBeLessThan(100);
	});

	test("40人10回戦: 500ms以内", () => {
		const participants = generateParticipants(40);

		const startTime = performance.now();
		generateTablesGreedy(participants, {});
		const endTime = performance.now();

		expect(endTime - startTime).toBeLessThan(500);
	});
});
```

---

## 参考文献・関連リンク

- **Social Golfer Problem**: https://en.wikipedia.org/wiki/Social_golfer_problem
- **Resolvable Design**: https://en.wikipedia.org/wiki/Block_design#Resolvable_designs
- **Simulated Annealing**: https://en.wikipedia.org/wiki/Simulated_annealing
- **Constraint Satisfaction Problem**: https://en.wikipedia.org/wiki/Constraint_satisfaction_problem

---

## 補足: 理論上限の証明

**定理**: 4n 人の参加者で、各回戦 4 人卓を組む場合、全てのペアが最大 1 回しか同卓しない最大回戦数は `⌊(4n-1)/3⌋` である。

**証明**:

1. 各参加者は 1 回の対局で 3 人と同卓する
2. ある参加者 A について、他の参加者は `4n - 1` 人
3. A が全員と 1 回ずつ同卓するには `⌈(4n-1)/3⌉` 回戦必要
4. 全参加者について同様なので、最大回戦数は `⌊(4n-1)/3⌋`

**例（16 人の場合）**:

- 他の参加者: 15 人
- 1 回で同卓: 3 人
- 必要回戦数: ⌈15/3⌉ = 5 回戦

---

## 更新履歴

| 日付       | バージョン | 変更内容 |
| ---------- | ---------- | -------- |
| 2026-01-01 | 1.0.0      | 初版作成 |
