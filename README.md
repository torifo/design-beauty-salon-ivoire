# MAISON IVOIRE — beauty-salon / ivoire

架空のヘア中心トータル美容メゾン **MAISON IVOIRE**（メゾン・イヴォワール）のブランドサイト実装。
beauty-salon シリーズの `ivoire` ペルソナ（銀座白基調メゾン）向け。

## ブランドコンセプト

> **白、三階調と半音で。**

純白 `#ffffff` を使わず、Ivoire / Marbre / Vélin の三段階の白だけで「白の階調」自体を主役に据える。
顔出しスタッフ写真とビフォーアフターを排し、自然光・水・手と道具・木と布の写真のみで構成。写真の白は地の色に掛け合わせ、どれも同じ白にそろえる。
ローズ `#c9a999` は "唯一の体温" として、リンク下線・箇条の印・引用記号のみに極小面積で残す。文字に使うときは、同じ色相の濃いローズにする。

- **配色** — Ivoire `#f4f0e8` × Marbre `#e8e4dc` × Vélin `#ede8de` × Acier `#3a3a3a` × Rose `#c9a999`（文字用は `#815d4b`、24px 以上は `#a47a65`）
- **書体** — Cormorant Garamond 300–500（欧文）/ Yu Mincho（和文・fallback: Noto Serif JP）
- **写真** — 白い窓辺・水・手と道具・木と布（Unsplash。写っているものを見て選ぶ）
- **CTA** — 「ご予約」「お問合せ」「Reservation」の丁寧語のみ。煽らない

## セクション構成

1. **Hero** — 大判マクロ＋ Cormorant 英文短句「White, in three & a half tones.」＋明朝サブ（FR-01）
2. **Philosophy** — 水 / 光 / 道具 / 所作の四要素を縦長カードで（FR-03）
3. **Menu** — 六つの仕度（カット／カラー／トリートメント／スパ／メゾン施術／初回対話）。hairline 罫線と、いま見ている行へすべって移る枠（FR-04）
4. **Quote** — Cormorant italic で銀座メゾンの founding principle
5. **Atelier** — 主室・道具・床・北窓の四枚を、添え書きつきで縦一列に（FR-05）
6. **Artisans** — 山城 / 朝倉 / 樋口、姓のみ＋手と道具の写真。顔写真なし（FR-06）
7. **Journal** — 髪・道具・水に関する短い記事三件、日付は濃いローズ（FR-08）
8. **Access / Reservation** — 銀座本店の住所・徒歩経路・電話・メール（FR-07 / FR-09）

予約への入口は header のボタン（「Reservation」、狭い画面では「ご予約」）。Access の予約の欄へつながる。

## 技術スタック

- Pure HTML + CSS + Vanilla JS（ビルドステップなし）
- シングルファイル `index.html`
- Google Fonts（Cormorant Garamond / Noto Serif JP、preconnect 付き）
- IntersectionObserver でゆっくり reveal、`prefers-reduced-motion` で全停止。JS なしでも全文が見える（FR-13）
- スマホのメニューは `popover`。白い薄布が帯の下から下り、1100px 以上では同じ一覧を横に並べる
- Mobile-first / 600px 未満で 1 カラム、ヒーロー写真は 5:6（FR-12）
- Cormorant 300 は 1000px 未満で 400 に昇格（線痩せ対策）

## 反面教師として避けたこと

- 純白 `#ffffff` のページ地 → アイボリーと大理石と羊皮紙の三階調に置換
- 顔出しスタッフ集合写真 → 手と道具の写真＋姓のみ表記
- 鮮やかな差し色 → ローズ `#c9a999` を全体面積 2% 以下に制限（リンク下線・箇条の印・引用記号のみ）
- 写真の拡大・影・上下移動のホバー → 線と面が左から右へ伸びるだけ。押せない写真は動かさない
- 「今すぐ予約」「初回割引」 → 「Reservation」「初回の対話」「四十五分」の丁寧語

## ファイル

| Path | Purpose |
|---|---|
| `index.html` | メイン実装（hero / philosophy / menu / atelier / artisans / journal / access） |
| `spec.md` | 要件定義（FR-01〜FR-14） |
| `DESIGN_LEARNINGS.md` | 実装から得た知見 |
| `.nojekyll` | GitHub Pages 用（Jekyll 無効化） |
| `CNAME` | `design.beauty-salon-ivoire.riumu.net` |

## デプロイ

- **Live**: <https://design.beauty-salon-ivoire.riumu.net/>
- **Repo**: <https://github.com/torifo/design-beauty-salon-ivoire>

## ライセンス

架空のブランドで、デザインの学習のために作ったものです。

© 2026 torifo. All rights reserved.

無断での利用・改変・再配布はできません。

同梱の `SKILL.md` を手元のエージェントに読ませて、デザインの参考にすることはできます。

写真は Unsplash のもので、[Unsplash License](https://unsplash.com/license) に従います。

— *2026, by torifo*


## Install as a skill / スキルとして導入

This repo ships a cross-agent **`SKILL.md`** (open standard) usable by both Claude Code and Codex CLI as a design-reference skill. Link the repo into the agent's skills directory:

このリポジトリは Claude Code / Codex CLI 共通の **`SKILL.md`**（オープン標準）を同梱し、デザイン参照スキルとして使えます。

```bash
# Claude Code
ln -s "$(pwd)" ~/.claude/skills/design-beauty-salon-ivoire
# Codex CLI
ln -s "$(pwd)" ~/.codex/skills/design-beauty-salon-ivoire
```

Restart the agent; it is matched automatically by the skill's `description` (skill name: `design-beauty-salon-ivoire`). / エージェント再起動後、`description` に基づき自動マッチします。
