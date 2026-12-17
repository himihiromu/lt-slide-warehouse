---
title: TAKTでAIの実装・レビューを回したい！
description: タグ絞り込みを例に、TAKTのワークフローとManagerによるタスク管理を紹介
author: himihiromu
---

# TAKTって？

<style>
.reveal .slides pre {
  font-size: .76em;
  line-height: 1.32;
  background: #161b22;
  box-shadow: none;
  border-left: .14em solid #42affa;
}
.reveal .slides pre code {
  padding: .5em .7em;
  line-height: inherit;
}
.reveal .slides pre .fu { color: #80d4ff; }
.reveal .slides pre .co { color: #abc1d5; }
.reveal .slides strong { color: #80d4ff; }
.reveal .slides table { font-size: .9em; }
</style>

- AIに開発の手順を実行させるCLI
- ClaudeやCodexなどが使える
- 今回は**レビューと修正**を自動化したい

[TAKT 0.75.0](https://github.com/nrslib/takt/blob/409712ddc94b3856690321f82c6894d45d85ef6f/docs/README.ja.md) の紹介

# タグで絞り込みたい

勉強会の資料一覧に絞り込み機能を追加

| 操作 | 表示する資料 |
| --- | --- |
| 「開発」を選択 | 「開発」タグのある資料だけ |
| 選択を解除 | タグなしも含めた全件 |

※ 依頼やレビューの内容は架空の例です

## AIに実装を頼んだ後

- 「差分をレビューして」
- AIの指摘「解除しても全件に戻りません」
- 「直してテストも追加して」
- 「修正した差分をもう一度レビューして」

**次の作業を毎回指示するのが面倒**

# 手順を使い回したい

- いつもの工程と分岐をYAMLで定義
- これがTAKTの**ワークフロー**
- 組み込みのものを選んで使える

## 組み込みの `simple`

計画 → テスト作成 → 実装 → **レビュー**

| レビュー結果 | 次の工程 |
| --- | --- |
| 指摘あり | 修正 → 再レビュー |
| 承認 | 要件を満たすか最終確認 |

[主な流れを抜粋](https://github.com/nrslib/takt/blob/409712ddc94b3856690321f82c6894d45d85ef6f/builtins/ja/workflows/simple.yaml)

## レビュー後の分岐

```yaml
- name: review
  # 中略
  rules:
    - condition: approved
      next: supervise
    - condition: needs_fix
      next: remediation
```

[レビュー工程の定義から抜粋](https://github.com/nrslib/takt/blob/409712ddc94b3856690321f82c6894d45d85ef6f/builtins/ja/workflows/simple.yaml#L94-L114)

**needs_fix**（指摘あり）なら **remediation**（修正）

## 修正したら再レビュー

```yaml
- name: remediation
  # 中略
  rules:
    - condition: COMPLETE
      next: follow-up-review
```

[修正工程の定義から抜粋](https://github.com/nrslib/takt/blob/409712ddc94b3856690321f82c6894d45d85ef6f/builtins/ja/workflows/simple.yaml#L144-L173)

修正が終わると**自動で再レビュー**

## 自分でタスクを動かす

```bash
takt add "タグの絞り込みを実装して"
takt run
takt list
```

- 登録時にワークフローを選ぶ
- 実行待ちのタスクをまとめて実行
- 一覧で結果を確認する

# まだやることがある

- 資料のデータと一覧画面、どう分ける？
- データの変更が終わったら次は？
- 両方を合わせて動かしたら不具合が…

**タスクの分割や進行管理も任せたい！**

## TAKT Manager

- 作りたいものをAIと相談する
- ゴールを登録するとタスクを分けて実行
- 結果を見て次の作業を判断する

[0.75.0では実験的な機能](https://github.com/nrslib/takt/blob/409712ddc94b3856690321f82c6894d45d85ef6f/docs/goal-management.ja.md)

## 同じ依頼をどう進める？

| 作業 | 自分で登録 | Manager利用 |
| --- | --- | --- |
| 完成条件を決める | 自分 | 自分とAI |
| タスクの分割 | 自分 | Manager |
| 実行の開始 | `takt run` | 既定で自動 |
| 次の作業の判断 | 自分 | Manager |

各タスクの**実装・レビュー**はどちらも\
ワークフローに任せられる

# Managerに相談

```bash
takt manager
```

- 「タグで資料を絞り込みたい」
- 「解除したらタグなしも含めて全件表示」
- 「今回は全文検索は不要」

事前の `takt add` や `takt run` は不要

## ゴールの登録案を確認

- `/make-goal` で会話から案を作る
- 期待する動作をGherkinで確認（抜粋例）

```gherkin
Scenario: 絞り込みを解除する
  Given 「開発」で絞り込んでいる
  When タグの選択を解除する
  Then タグなしも含めて全件表示される
```

内容が合っていれば「登録する」を選択

## タスクの分け方の例

1. データ側でタグを読み込めるようにする
2. そのデータを使って一覧を絞り込む
3. 画面で選択と解除を試す

今回は前の成果が必要なので**順番に実行**

独立した作業は[並行実行も可能](https://github.com/nrslib/takt/blob/409712ddc94b3856690321f82c6894d45d85ef6f/docs/configuration.ja.md#L208)（既定は逐次）

## タグなしの資料が消えたら？

- 解除したのに一部の資料が戻らない
- **レビュー中**に見つかったら
  - YAMLの分岐で修正 → 再レビュー
- **結合後の動作確認**で見つかったら
  - Managerが結果を見て修正を手配

## PRはどこまでお任せ？

```yaml
# .takt/config.yaml
manager:
  main_merge: approve
```

- 既定の `approve` でもpush・PR作成・CI確認
- 差分と確認結果を見て人がマージ
- `auto` ならマージまで任せられる

# 気になるところ

- AIのレビューにも見落としはある
  - 解除後の一覧を実際に確認したい
- 再レビューのたびにAIを呼び出す
  - 待ち時間や利用料金も気になる
- 小さな変更から試したい

## 試すには

- Node.js 22.22.0以上 / Git 2.38以上
- コミット済みのGitリポジトリ
- 利用するAIの認証設定
- GitHubでPR作成まで試すなら
  - pushできる `origin` と認証済みの `gh`

## Claude SDKで試す例

```bash
npm install -g takt@0.75.0
takt install claude-sdk
# 認証後、対象リポジトリで起動
takt manager
```

- 画面を閉じても裏で処理は続く
- `Ctrl+G` からゴールを一時停止できる

# まとめ

- 「指摘を直したら、またレビューして」
  - **ワークフロー**に書いて使い回す
- 「次は何を、どの順番で進める？」
  - **Manager**にタスクの分割と進行を任せる
- 人は完成条件を伝え、成果を確認する

# 参考資料

- [TAKTの概要と導入手順](https://github.com/nrslib/takt/blob/409712ddc94b3856690321f82c6894d45d85ef6f/docs/README.ja.md)
- [ワークフローの書き方](https://github.com/nrslib/takt/blob/409712ddc94b3856690321f82c6894d45d85ef6f/docs/workflows.ja.md) / [タスク管理](https://github.com/nrslib/takt/blob/409712ddc94b3856690321f82c6894d45d85ef6f/docs/task-management.ja.md)
- [Managerの使い方](https://github.com/nrslib/takt/blob/409712ddc94b3856690321f82c6894d45d85ef6f/docs/goal-management.ja.md) / [設定ガイド](https://github.com/nrslib/takt/blob/409712ddc94b3856690321f82c6894d45d85ef6f/docs/configuration.ja.md)
- [開発者によるManager紹介](https://zenn.dev/nrs/articles/d3548bbddc182a)

公式資料は0.75.0を参照\
AIタスクの実行は未検証
