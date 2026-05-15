---
marp: true
theme: default
paginate: true
size: 16:9
header: "Platform-Provided Behaviors for Custom Elements"
footer: "MSEdgeExplainers / WHATWG #12150"
style: |
  /* Palette from https://araya.dev */
  :root {
    --primary: #6450a1;
    --vivid-purple: #542ebd;
    --dark: #342d48;
    --orange: #c8a378;
    --blue: #6c92ff;
    --white: #ffffff;
    --gray-1: #cecece;
    --gray-2: #fcfcfc;
    --gray-3: #efefef;
  }
  section {
    font-family: "Hiragino Sans", "Yu Gothic", sans-serif;
    background: var(--gray-2);
    color: var(--dark);
  }
  /* リードスライド: araya.dev と同じグラデーション背景 */
  section.lead {
    background: linear-gradient(
      127.83deg,
      #342d48 30.19%,
      #6450a1 53.86%,
      #c8a378 97.13%
    );
    color: var(--white);
  }
  section.lead h1,
  section.lead h2,
  section.lead p {
    color: var(--white);
    border: none;
  }
  section.lead h2 {
    font-weight: 400;
    opacity: 0.92;
  }
  h1 { color: var(--vivid-purple); }
  h2 {
    color: var(--vivid-purple);
    border-bottom: 3px solid var(--orange);
    padding-bottom: 4px;
  }
  h3 { color: var(--primary); }
  strong { color: var(--vivid-purple); }
  a { color: var(--blue); text-decoration: underline; }
  blockquote {
    border-left: 4px solid var(--orange);
    color: var(--dark);
    background: rgba(100, 80, 161, 0.06);
  }
  code {
    font-family: "JetBrains Mono", "Menlo", monospace;
    background: rgba(84, 46, 189, 0.10);
    color: var(--vivid-purple);
    padding: 0.1em 0.3em;
    border-radius: 3px;
  }
  pre {
    background: var(--dark);
    border-radius: 6px;
    border: 1px solid var(--primary);
  }
  pre code {
    background: transparent;
    color: var(--gray-2);
  }
  /* シンタックスハイライト調整 (Marp 同梱の highlight.js テーマを上書き) */
  pre code .hljs-keyword,
  pre code .hljs-built_in { color: #c8a378; }
  pre code .hljs-string { color: #a5d6a7; }
  pre code .hljs-comment { color: #9e9aaf; font-style: italic; }
  pre code .hljs-title,
  pre code .hljs-class .hljs-title { color: #6c92ff; }
  pre code .hljs-number,
  pre code .hljs-literal { color: #c8a378; }
  table {
    font-size: 0.85em;
    border-collapse: collapse;
  }
  table th {
    background: var(--primary);
    color: var(--white);
    padding: 6px 10px;
    border: none;
  }
  table tr:nth-child(even) td {
    background: var(--gray-3);
  }
  table td {
    border-bottom: 1px solid var(--gray-1);
    padding: 6px 10px;
  }
  header, footer {
    color: var(--primary);
    opacity: 0.85;
  }
  section::after {
    color: var(--primary);
  }
  .small { font-size: 0.8em; }
---

<!-- _class: lead -->

# Platform-Provided Behaviors

## カスタム要素にネイティブの「振る舞い」を

Microsoft Edge Explainer / WHATWG Issue #12150

---

## 一言でいうと

**カスタム要素 (`<my-button>`) に、`<button type="submit">` のような
ネイティブ HTML の振る舞いを「部品」として組み込めるようにする提案。**

```js
this._submit = new HTMLSubmitButtonBehavior();
this._internals = this.attachInternals({ behaviors: [this._submit] });
```

- `attachInternals()` に `behaviors` オプションを追加
- 振る舞いは `new` でインスタンス化 → 要素に attach
- 最初のターゲットは **`HTMLSubmitButtonBehavior`** (submitボタン相当)

---

## いまカスタム要素ができないこと

自前の `<ds-button>` で `<button type="submit">` と同じことをやろうとすると…

1. **Customized built-ins (`is="..."`)**
   - Shadow DOM が使えるホスト要素が限られる / `ElementInternals` も使えない / Safari 未対応
2. **JS で再実装**
   - クリック・キーボード・暗黙のsubmit (Enter キー) ・`:default` 擬似クラス…再現困難
   - `form.requestSubmit()` は **明示的**な activation しか拾えない
3. **諦める**
   - 「ネイティブ要素にできて、Web Components にはできない」ことが残る

→ Web Components の表現力が頭打ちになる根本問題

---

## 現場の回避策と、その代償

### Shoelace / Material Web のアプローチ

```js
handleClick(event) {
  if (this.type === 'submit') {
    this._internals.form.requestSubmit(this);
  }
}
```

- click は拾えても **Enter キーでの暗黙的 submit** は再現できない

### 古い設計システム: 隠し `<button type="submit">` を注入

```html
<ds-button>
  #shadow-root
  <button>Click Me</button>
  <button type="submit" style="display:none"></button>
</ds-button>
```

- カプセル化が壊れる / レイアウト副作用 / アクセシビリティツリー汚染

---

## 提案: `attachInternals({ behaviors: [...] })`

```js
class CustomSubmitButton extends HTMLElement {
  static formAssociated = true;
  constructor() {
    super();
    this._submit = new HTMLSubmitButtonBehavior();
    this._internals = this.attachInternals({ behaviors: [this._submit] });
  }
}
```

Behavior をひとつ attach するだけで、要素が自動的に獲得するもの:

|               | 内容                                                   |
| ------------- | ------------------------------------------------------ |
| イベント      | click / keydown (Space, Enter) で form submit を発火   |
| 暗黙の submit | フォーム内で Enter を押したときの送信に参加            |
| ARIA          | 暗黙の `role="button"`                                 |
| フォーカス    | tab order に参加。`disabled` で外れる                  |
| CSS           | `:default` / `:disabled` / `:focus` / `:focus-visible` |

---

## ポイント: 属性の自動反映は **されない**

`<my-button formaction="/save">` と書いても、勝手には効かない。
**作者が自分で behavior に転送する**必要がある。

```js
static observedAttributes = ['disabled', 'formaction'];

attributeChangedCallback(name, _old, val) {
  if (name === 'disabled')   this._submit.disabled   = val !== null;
  if (name === 'formaction') this._submit.formAction = val ?? '';
}
```

- `formAction` / `formMethod` / `name` / `value` などは **behavior プロパティのみ**を読む
- `form` / `disabled` 属性は form-associated の仕組みで自動連動 (例外)

→ 「自動で全部やってくれる魔法」ではなく、**プラットフォーム機能を呼び出す配線**を提供する設計

---

## ライフサイクルと制約

| イベント                       | 効果                                         |
| ------------------------------ | -------------------------------------------- |
| `attachInternals({behaviors})` | behavior 取り付け、イベント有効化、ARIA 適用 |
| DOM から外れる                 | 状態保持、イベントは一時停止                 |
| 再接続                         | イベント復活、状態はそのまま                 |

### 重要な不変条件

- **attach 後の振る舞いは差し替え不可** (`<input type>` 切替の混乱を避ける)
- 同じ behavior インスタンスは **1要素にしか付けられない**
- 同じ型の behavior を **2つ**付けると `TypeError`

---

## 合成例: ボタンとリンクの「いいとこ取り」

「リンクの見た目で、ボタンの操作感が欲しい」 (Sign Up / Download Now 系)

```js
class NavButton extends HTMLElement {
  constructor() {
    super();
    this._button = new HTMLButtonBehavior();
    this._anchor = new HTMLAnchorBehavior();
    this._internals = this.attachInternals({
      behaviors: [this._button, this._anchor],
    });
    this._internals.role = "link";
  }
  connectedCallback() {
    this._anchor.href = this.getAttribute("href");
  }
}
```

- Space / Enter での activation (button) + `href` / `target` / `download` / prefetch (anchor)
- 単一の要素で実現 (`<a>` か `<button>` かの二択を超える)

---

## 競合解決のルール

複数 behavior が同じ値を要求したらどうなる?

- **プロパティ (role, formAction など)**: 配列での **後勝ち (last-in-wins)**
  - ただし `internals.role` で明示すれば最優先
- **`disabled`**: いずれかが `true` なら disabled (OR ルール)
- **イベントのデフォルトアクション**:
  1. イベントが dispatch される
  2. 作者の listener が走る
  3. その後、各 behavior の default action が **順に**走る
  4. `preventDefault()` でまとめてキャンセル可能

→ 「ネイティブの default action モデル」をそのまま踏襲

---

## Feature detection と段階的導入

```js
if (typeof HTMLSubmitButtonBehavior !== "undefined") {
  this._submit = new HTMLSubmitButtonBehavior();
  this._internals = this.attachInternals({ behaviors: [this._submit] });
} else {
  // フォールバック: 手動配線
  this._internals = this.attachInternals();
  this.addEventListener("click", () => {
    this._internals.form?.requestSubmit(this);
  });
}
```

- グローバルにクラスが生えるので **`typeof` で検出可能**
- 既存コードをいきなり書き換えなくてよい設計

---

## なぜこの設計? — 棄却された代替案

| 案                                       | 棄却理由                                                     |
| ---------------------------------------- | ------------------------------------------------------------ |
| Static class mixin                       | クラス定義時に固定 → `<ds-button type="...">` の動的切替不可 |
| `ElementInternals.type = "button"`       | 文字列 1個では合成できない、デバッグしづらい                 |
| Custom Attributes (`submit-button` 属性) | プラットフォーム内部にアクセスできない (JSで再実装が必要)    |
| Customized built-ins (`is=`)             | Safari未対応 / Shadow DOM制約 / `ElementInternals`使えない   |
| TC39 Decorators                          | クラス定義時に固定、インスタンス毎の状態を持てない           |

→ **インスタンスベース + 配列で順序を持つ** ことが、合成・動的初期化・将来の宣言的構文と両立

---

## 今後の拡張

将来 behavior として標準化候補に挙がっているもの:

- `HTMLButtonBehavior` (汎用ボタン / popover / commands 起動)
- `HTMLResetButtonBehavior`
- `HTMLInputBehavior` (バリデーション、選択 API)
- `HTMLLabelBehavior` (`for` 属性 / フォーカス委譲)
- `HTMLFormBehavior` (カスタム要素が form コンテナ)
- `HTMLRadioGroupBehavior` (`name` での排他選択)
- `HTMLTableBehavior`

さらに先には **開発者定義の behavior** や、**宣言的構文** も視野:

```html
<custom-button>
  <element-internals
    behaviors="html-submit-button-behavior"
  ></element-internals>
</custom-button>
```

---

## ステータスと所感

- **WHATWG**: tracking issue #12150 で議論中、spec PR [whatwg/html#12409](https://github.com/whatwg/html/pull/12409) 提出済
- **Chromium**: **Chrome 149 で DevTrial 開始** (Intent to Experiment, 2026-05)
  - 機能フラグ付きで実際に試せる段階 (Finch 名: `ElementInternalsBehaviors`)
  - Chromium tracking bug: [crbug/486928684](https://issues.chromium.org/issues/486928684)
- **ベンダー姿勢**: Chromium = Positive (提案・実装) / Gecko = No signal / WebKit = No signal
- 名称は議論中: behavior / mixin / trait / conduct / action

### まとめ

- カスタム要素の **「ネイティブ要素と同じ振る舞い問題」** を、初めて根本から扱う提案
- API は `attachInternals({ behaviors: [...] })` の素直な拡張
- まずは **submit ボタン** で実証 → 拡張可能なフレームワークへ
- 設計システム作者にとって、**JS による再実装の脱却** の足がかり

---

## 参考リンク

- Explainer: [MSEdgeExplainers / PlatformProvidedBehaviors](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/PlatformProvidedBehaviors/explainer.md)
- WHATWG tracking issue: [whatwg/html#12150](https://github.com/whatwg/html/issues/12150)
- WHATWG spec PR: [whatwg/html#12409](https://github.com/whatwg/html/pull/12409)
- blink-dev "Ready for Developer Testing": [groups.google.com/.../lVP5il5uNuM](https://groups.google.com/a/chromium.org/g/blink-dev/c/lVP5il5uNuM/m/lszca5mzAAAJ)
- Chromium tracking bug: [issues.chromium.org/486928684](https://issues.chromium.org/issues/486928684)
