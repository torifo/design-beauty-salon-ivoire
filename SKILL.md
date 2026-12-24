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
This skill folder is the reference implementation. Everything visual lives in one file:
- `index.html` — the whole page: markup, design tokens (CSS custom properties in `:root`), layout and vanilla JS / 1 枚に全部（マークアップ・CSS 変数・レイアウト・JS）
- `spec.md` — requirements, key design decisions, token list, button and layout rules / 要件・設計判断・変数の一覧・ボタンと配置の決まり
- `DESIGN_LEARNINGS.md` — what to carry over to the next build / 次に作るときに効くこと
- `README.md` — brand context, section list and install steps / ブランドの背景・節の一覧・導入の手順

## Design reference / デザイン参照

### ブランドコンセプト
> **白、三階調と半音で。**

純白 `#ffffff` を使わず、Ivoire / Marbre / Vélin の三段階の白だけで「白の階調」自体を主役に据える。
顔出しスタッフ写真とビフォーアフターを排し、自然光・水・手と道具・木と布の写真のみで構成。
ローズは "唯一の体温" として、線と印だけに極小面積で残す。

| 項目 | 値 |
|---|---|
| 地の白 | Ivoire `#f4f0e8`（頁）／ Marbre `#e8e4dc`（節の帯）／ Vélin `#ede8de`（引用・予約の欄・写真の地） |
| 文字 | Acier `#3a3a3a` ／ 補助 `#5c5851` ／ 小さな見出し `#67625b` |
| 線と印だけ | hairline `#c9c3b6` ／ Rose `#c9a999` |
| ローズの文字 | 小さな文字 `#815d4b` ／ 24px 以上 `#a47a65` |
| 書体 | Cormorant Garamond 300–500（欧文・数字）／ Yu Mincho（和文、控えは Noto Serif JP） |
| 文字の大きさ | 本文 15.2px ／ 和文の小見出し 14px ／ 欧文の小さな大文字 13px（これより小さくしない） |
| ボタン | 高さ 46px・枠 1px・角丸 0・太さ 500。標準 16px、小 14px |
| 頭の帯 | 68px（768px 以上は 84px）。360px で「店名・メニュー・ご予約」が 1 行 |
| スマホのメニュー | `popover`。ひだと裾の縫い目のある白い薄布が、帯の下から下りる |
| 節の間隔 | 節の上下に 5rem（768px 以上は 8rem）。左右の端は `--edge` 1 つでそろえる |
| 触ったときの返事 | 線と面が左から右へ 320ms、押した瞬間は 80ms |
| その店らしい動き | 料金の一覧で、いま見ている行へ枠がすべって移り、着くときに少し縮む（UI Moments「Plan Picker」） |
| 写真 | `.photo` の枠に入れ、地に `multiply` で掛け合わせる。彩度は低め。顔は載せない |
| CTA | 「ご予約」「お問合せ」「Reservation」の丁寧語のみ。煽らない |

### 反面教師として避けたこと
- 純白 `#ffffff` のページ地 → アイボリーと大理石と羊皮紙の三階調に置換
- 顔出しスタッフ集合写真 → 手と道具の写真＋姓のみ表記
- 鮮やかな差し色 → ローズを全体面積 2% 以下に制限（リンク下線・箇条の印・引用記号のみ）
- 写真の拡大・影・上下移動のホバー → 線と面が左から右へ伸びるだけ
- 「今すぐ予約」「初回割引」 → 「Reservation」「初回の対話」「四十五分」の丁寧語

## 流用するときの決まり / Rules when reusing
1. **淡い色は線・地・印だけ。** 文字には、同じ色相の濃い変数（`--fg-soft`・`--muted`・`--accent-ink`）を使う。 / Pale tones are for lines, grounds and marks; text always uses the darker same-hue tokens.
2. **写真は、写っているものを見てから決める。** `.photo` の枠に入れ、添え書きは枠の外に置く。 / Look at every photo before using its ID. Put it in `.photo` and keep the caption outside the frame.
3. **メニューの一覧は 1 つだけ書く。** 狭い画面では `popover` の薄布、1100px 以上では同じ一覧を横に並べる。行き先の数を変えたら、横に並べる幅も測り直す。 / Write the nav list once: a `popover` sheet on narrow screens, the same list inline from 1100px. Re-measure that breakpoint when the number of links changes.
4. **目立つ動きは一覧の枠 1 か所だけ。** 行の高さを `grid-auto-rows: 1fr` でそろえ、枠は「行の高さ × 番号」だけ動かす。 / One signature motion only: equal-height rows, and a frame that moves by row height × index.
5. **和文は、句読点と語の切れ目だけで折る。** 見出しは `.ph`、本文は `word-break: keep-all` と `<wbr>`。文を替えたら `<wbr>` も入れ直す。 / Japanese breaks only at punctuation and word boundaries: `.ph` for headings, `keep-all` + `<wbr>` for body. Re-place `<wbr>` when the copy changes.
6. **やらないこと**：純白・ローズの塗り・顔写真・写真の拡大・影・13px 未満の文字・はみ出しを `overflow-x: hidden` で隠すこと。 / Never: pure white, rose fills, faces, zooming photos, shadows, text under 13px, hiding overflow with `overflow-x: hidden`.

## Tech / 技術
- Pure HTML + CSS + Vanilla JS（ビルドステップなし）、シングルファイル `index.html`
- Google Fonts（Cormorant Garamond / Noto Serif JP、preconnect 付き）
- 写真は Unsplash の外部 URL。`srcset`・`sizes` と、枠と同じ比率の `ar=` を付ける
- IntersectionObserver でゆっくり reveal、`prefers-reduced-motion` で全停止。JS なしでも全文が見える
- 600px 未満で 1 カラム。Cormorant 300 は 1000px 未満で 400 に昇格（線痩せ対策）

## How to apply / 適用方法
1. Copy the `:root` tokens in `index.html` (color / type / spacing / motion) as the design-system base. / `index.html` の `:root` の変数を土台にする。
2. Start from the markup of `index.html`, then swap the brand name, copy and photos. / マークアップを出発点に、店名・文・写真を差し替える。
3. Keep the palette, font pairing and layout discipline above, and follow “Rules when reusing”. / 上の表と「流用するときの決まり」を守る。

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
