---
name: design-beauty-salon-ivoire
description: "beauty salon landing-page design study — 'ivoire' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'ivoire'-style beauty salon site aesthetic. 白、三階調と半音で. beauty salonの「ivoire」テーマLPのデザイン参照スキル。"
---

# design-beauty-salon-ivoire

A landing-page **design study** for a fictional **ivoire**-theme beauty salon (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「ivoire」テーマのbeauty salon LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'ivoire'-style beauty salon site — match its palette, typography and layout discipline.
- **JP:** 「ivoire」系のbeauty salonサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — full page markup
- `style.css` — design tokens (CSS custom properties) + layout
- `script.js` — vanilla JS (if present)
- `README.md` — full bilingual doc, brand context and series links

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### ブランドコンセプト
> **白、三階調と半音で。**

純白 `#ffffff` を使わず、Ivoire / Marbre / Vélin の三段階の白だけで「白の階調」自体を主役に据える。
顔出しスタッフ写真とビフォーアフターを排し、髪・首筋・銀器・自然光のマクロのみで構成。
ローズ `#c9a999` は "唯一の体温" として、リンク下線・JOURNAL の日付・引用記号のみに極小面積で残す。

- **配色** — Ivoire `#f4f0e8` × Marbre `#e8e4dc` × Vélin `#ede8de` × Acier `#3a3a3a` × Rose `#c9a999`
- **書体** — Cormorant Garamond 300–500（欧文）/ Yu Mincho（和文・fallback: Noto Serif JP）
- **写真** — 自然光・白の質感・銀器・髪のマクロ（Unsplash）
- **CTA** — 「ご予約」「お問合せ」「Reservation」の丁寧語のみ。煽らない

### 反面教師として避けたこと
- 純白 `#ffffff` のページ地 → アイボリーと大理石と羊皮紙の三階調に置換
- 顔出しスタッフ集合写真 → 手・道具・後ろ姿のマクロ＋姓のみ表記
- 鮮やかな差し色 → ローズ `#c9a999` を全体面積 2% 以下に制限（リンク下線・日付・引用記号のみ）
- スケール変化・影・上下移動のホバー → hairline と僅かな `transform: scale(1.03)` 程度に留める
- 「今すぐ予約」「初回割引」 → 「Reservation」「初回の対話」「四十五分」の丁寧語

## Tech / 技術
- Pure HTML + CSS + Vanilla JS（ビルドステップなし）
- シングルファイル `index.html`
- Google Fonts（Cormorant Garamond / Noto Serif JP / Noto Sans JP、preconnect 付き）
- IntersectionObserver でゆっくり reveal、`prefers-reduced-motion` で全停止（FR-13）
- Mobile-first / 768px 以下で 1 カラム化、ヒーロー写真は portrait に切替（FR-12）
- Cormorant 300 はモバイルで 400 に昇格（線痩せ対策）

## How to apply / 適用方法
1. Reuse `style.css` custom properties (color / type / spacing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name and content.
3. Keep the palette, font pairing and layout discipline described above.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
