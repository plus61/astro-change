# Astro Site Clone — 完全ワークフロー

WordPress（またはその他CMS）サイトを Astro 静的サイトに移行し、web-ops-tool / Codex で編集できる状態にするまでの手順。

> **対応エージェント**: Claude Code (`/astro-site-clone`)、OpenAI Codex、GitHub Copilot Agent など AGENTS.md を読む全エージェント。

---

## コア原則

**CSS・HTML をゼロから書き直さない。** オリジナルの CSS を抽出して再利用する。書き直すとクラス名の不一致やビジュアルのずれが生じ、修正が極めて困難になる。

---

## 全体フロー

```
[WordPress サイト URL]
        ↓
  Phase 0: サイトキャプチャ（Playwright 自動 or 手動）
        ↓
  Step 1: CSS 抽出 → src/styles/global.css
        ↓
  Step 2: Layout.astro 作成（ヘッダー・フッター）
        ↓
  Step 3: 各ページ HTML 移植
        ↓
  Step 4: ページ固有 CSS
        ↓
  Step 5: 画像コピー / ダウンロード
        ↓
  Step 6: フォーム（WordPress → Astro API）
        ↓
  Step 7: Googlebot 最適化（HTML サイズ・要素順序）
        ↓
  Step 8: インタラクション JS 実装
        ↓
  Step 9: ビルド検証 + Playwright 目視比較
```

---

## 開始判断

| 状況 | 次のアクション |
|------|----------------|
| URL が渡された | **→ Phase 0** へ（Playwright で自動キャプチャ） |
| `contents/` が既に存在する | **→ Step 1** へスキップ |
| Playwright が使えない | 手動で `contents/` を準備してから Step 1 へ |

---

## Phase 0 — サイトキャプチャ（自動）

### 0-1. ナビゲーション & スクリーンショット

```javascript
// Playwright でターゲット URL に移動
navigate({ url: "https://target-site.com/{page}/" })

// ページ末尾までスクロール（lazy-load・JS アニメーションをトリガー）
evaluate({ script: "window.scrollTo(0, document.body.scrollHeight)" })

// 3ビューポートでスクリーンショット（後の比較基準として保存）
resize({ width: 1440, height: 900 })
screenshot({ fullPage: true, path: "contents/{slug}/screenshots/desktop.png" })

resize({ width: 768, height: 1024 })
screenshot({ fullPage: true, path: "contents/{slug}/screenshots/tablet.png" })

resize({ width: 375, height: 812 })
screenshot({ fullPage: true, path: "contents/{slug}/screenshots/mobile.png" })
```

### 0-2. HTML 抽出

```javascript
evaluate({ script: "document.documentElement.outerHTML" })
// → contents/{page}/index.html に保存
```

### 0-3. CSS 抽出

まず `<link rel="stylesheet">` の元 URL を確認:

```javascript
evaluate({
  script: `(function() {
    const links = [];
    document.querySelectorAll('link[rel="stylesheet"]').forEach(link => {
      links.push({ href: link.href, media: link.media });
    });
    return links;
  })()`
})
```

**WordPress サイトの場合**（`*/themes/*/` にマッチする URL）:
```bash
# Block マーカー付き CSS を直接ダウンロード
curl -o "contents/{page}/css/styles.css" \
  "https://example.com/wp-content/themes/{theme}/assets/css/styles.css?ver=..."
```

**非 WordPress / Block マーカーがない場合** — `cssRules` で全ルールを抽出:
```javascript
evaluate({
  script: `(function() {
    const rules = [];
    for (const sheet of document.styleSheets) {
      try {
        for (const rule of sheet.cssRules) {
          rules.push(rule.cssText);
        }
      } catch(e) { /* cross-origin (Google Fonts等) はスキップ */ }
    }
    return rules.join('\n');
  })()`
})
// → contents/{page}/css/styles.css に保存
```

### 0-4. 画像 URL 抽出 & ダウンロード

```javascript
evaluate({
  script: `(function() {
    const urls = new Set();
    document.querySelectorAll('img[src]').forEach(img => urls.add(img.src));
    document.querySelectorAll('source[srcset]').forEach(src => {
      src.srcset.split(',').forEach(s => urls.add(s.trim().split(' ')[0]));
    });
    document.querySelectorAll('[style*="background"]').forEach(el => {
      const match = el.style.backgroundImage.match(/url\(['"]?(.+?)['"]?\)/);
      if (match) urls.add(match[1]);
    });
    return Array.from(urls).filter(u => u.startsWith('http'));
  })()`
})
```

**⚠️ STUDIO / Wix / Squarespace 等 JS-Builder サイト**: `img[src]` の結果が少ない場合（< 3件）は `<style>` タグ内をスキャン:

```javascript
evaluate({
  script: `(function() {
    const urls = new Set();
    document.querySelectorAll('style').forEach(s => {
      const matches = s.textContent.match(/url\(["']?(https?:\/\/[^"'\)]+\.(?:webp|jpg|jpeg|png|gif|svg)[^"'\)]*)["']?\)/gi) || [];
      matches.forEach(m => urls.add(m.replace(/^url\(["']?/, '').replace(/["']?\)$/, '')));
    });
    return [...urls];
  })()`
})
```

### 0-5. インタラクション自動検出 → BEHAVIORS.md

```javascript
evaluate({
  script: `(function() {
    const b = [];
    if (document.querySelectorAll('[class*="swiper"],[class*="slick"],[class*="carousel"]').length) b.push('carousel');
    if (document.querySelectorAll('[class*="accordion"],[class*="faq"],dl.faq-box').length) b.push('accordion');
    if (document.querySelectorAll('[class*="modal"],[data-video],[class*="lightbox"]').length) b.push('modal');
    if (document.querySelectorAll('[id*="triggerMenu"],[class*="hamburger"],[id*="menu-trigger"]').length) b.push('hamburger-menu');
    return b;
  })()`
})
```

結果を `BEHAVIORS.md` に保存（Step 8 のインプット）。

### 0-6. バリデーション

- [ ] `contents/{page}/index.html` が存在する
- [ ] `contents/{page}/css/styles.css` が存在する
- [ ] `contents/{page}/assets/images/` にファイルが存在する
- [ ] `BEHAVIORS.md` が生成された

---

## Step 1 — CSS 抽出 → `src/styles/global.css`

WordPress テーマ CSS は番号付きブロック構造を持つ:

```
/* === Style block 9 === */   ← 全ページ共通（→ global.css に使う）
/* === Style block 10 === */  ← ページ固有
/* === Style block 11 === */  ← ユーティリティ
```

```bash
# ブロック境界を確認
grep -n "Style block" contents/{any-page}/css/styles.css | head -10

# Block 9 を抽出（行番号は上記で確認した値に置き換える）
sed -n '149,641p' contents/{any-page}/css/styles.css \
  | grep -v '^@import' \
  | sed 's|url("../images/|url("https://example.com/wp-content/themes/{theme}/assets/images/|g' \
  > src/styles/global.css
```

**確認**: `grep 'url(' src/styles/global.css | head -3` → `https://` で始まること。

**重要チェック**: `img { height: auto }` が含まれているか確認。なければ追加:
```bash
grep 'img.*height' src/styles/global.css
# 何も出なければ global.css の先頭に追加:
# img, video { height: auto; max-width: 100%; }
```

---

## Step 2 — Layout.astro 作成

`contents/{any-page}/index.html` から `<header>`・`<footer>`・`<body class>` を抽出して `src/layouts/Layout.astro` に移植。

```astro
---
// ⚠️ CSS は <link> タグではなく frontmatter import で読み込む（Astro/Vite のルール）
import '../styles/global.css';

interface Props {
  title: string;
  description?: string;
  bodyClass?: string;
}
const { title, description = '', bodyClass = '' } = Astro.props;
---
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>{title}</title>
  <meta name="description" content={description} />
  <!-- Google Fonts は <link> タグで -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link href="https://fonts.googleapis.com/css2?family=..." rel="stylesheet" />
</head>
<body class={bodyClass}>
  <!-- オリジナルの <header> をここに貼り付ける -->
  <header>...</header>

  <!-- ⚠️ <slot /> を <main> で囲まない。各ページが <main> を提供する -->
  <slot />

  <!-- オリジナルの <footer> をここに貼り付ける -->
  <footer>...</footer>

  <script>
    /* Step 8 の JS をここに追加 */
  </script>
</body>
</html>
```

**よくある間違い**:
- `<link rel="stylesheet" href="/styles/global.css">` → CSS が読み込まれない（`public/` を参照するため）
- `<slot />` を `<main>` で囲む → `<main>` が二重になる

---

## Step 3 — 各ページ HTML 移植

`contents/{page}/index.html` から `<main id="cm-main">…</main>` を抽出:

```bash
# 画像パスを /images/{slug}/ に変換
sed 's|assets/images/|/images/{slug}/|g' contents/{page}/index.html > /tmp/page.html
```

```astro
---
// src/pages/{slug}.astro
import Layout from '../layouts/Layout.astro';
import '../styles/{slug}.css';  // ページ固有 CSS がある場合
---
<Layout title="ページ名" description="説明文" bodyClass="p-{slug}">
  <!-- 抽出した <main>...</main> をここに貼り付け -->
  <main id="cm-main">
    ...
  </main>
</Layout>
```

---

## Step 4 — ページ固有 CSS

```bash
# Block 10/11 の行番号を確認
grep -n "Style block 10\|Style block 11" contents/{page}/css/styles.css

# Block 10 を抽出（sed ブロック抽出 — diff は使わない）
sed -n '642,2003p' contents/{page}/css/styles.css \
  | sed 's|url("../images/|url("https://example.com/.../images/|g' \
  > src/styles/{slug}.css
```

> **⚠️ diff を使わない**: `diff | grep "^>"` は閉じ `}` と `@media { }` を削除して CSS 構文エラーを起こす。

---

## Step 5 — 画像

```bash
mkdir -p public/images/{slug}
cp -r contents/{page}/assets/images/. public/images/{slug}/

# 共通画像（ロゴ・アイコン等）
mkdir -p public/images/common
cp -r contents/{any-page}/assets/images/. public/images/common/
```

---

## Step 6 — フォーム（WordPress → Astro API）

```typescript
// src/pages/api/contact.ts
export const prerender = false;  // ⚠️ 必須

import type { APIRoute } from 'astro';

export const POST: APIRoute = async ({ request }) => {
  const data = await request.formData();
  // Resend 等でメール送信処理
  return new Response(JSON.stringify({ success: true }), {
    status: 200,
    headers: { 'Content-Type': 'application/json' }
  });
};
```

---

## Step 7 — Googlebot 最適化

> Google は HTML を先頭 **2MB** しかフェッチしない（2026/3/31 Google Search Central 確認）。

**`<head>` 内の要素順序（優先度順）:**
```astro
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>{title}</title>
  <meta name="description" content={description} />
  <link rel="canonical" href={canonicalUrl} />
  <script type="application/ld+json">{JSON.stringify(schema)}</script>
  <meta property="og:title" content={title} />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
</head>
```

**HTML サイズ確認:**
```bash
npm run build
find dist -name "*.html" | xargs wc -c | sort -n
```

---

## Step 8 — インタラクション JS

Layout.astro の `<script>` ブロックに追加（全ページ共通）:

```javascript
// ハンバーガーメニュー
const trigger = document.getElementById('triggerMenu');
const menuContents = document.getElementById('menuContents');
if (trigger) {
  trigger.addEventListener('click', () => {
    trigger.classList.toggle('active');
    menuContents?.classList.toggle('is-visible');
  });
  menuContents?.querySelectorAll('a').forEach(link => {
    link.addEventListener('click', () => {
      trigger.classList.remove('active');
      menuContents?.classList.remove('is-visible');
    });
  });
}

// アコーディオン / FAQ
document.querySelectorAll('.acc-list__head').forEach(head => {
  head.addEventListener('click', () => {
    head.classList.toggle('active');
    const body = head.nextElementSibling;
    if (body?.classList.contains('acc-list__body')) {
      body.style.display = body.style.display === 'block' ? 'none' : 'block';
    }
  });
});

// ビデオモーダル
const videoModal = document.querySelector('.c-video-modal');
const iframeContainer = videoModal?.querySelector('.c-video-modal__iframe');
document.querySelectorAll('.js-open-video').forEach(btn => {
  btn.addEventListener('click', () => {
    const videoUrl = btn.getAttribute('data-video');
    if (iframeContainer && videoUrl) {
      iframeContainer.innerHTML = `<iframe src="${videoUrl}" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe>`;
      videoModal?.classList.add('is-open');
    }
  });
});
document.querySelectorAll('.js-close-video, .c-video-modal__overlay').forEach(el => {
  el.addEventListener('click', () => {
    videoModal?.classList.remove('is-open');
    if (iframeContainer) iframeContainer.innerHTML = '';
  });
});

// ハッシュスクロール（固定ヘッダー対応）
if (window.location.hash) {
  requestAnimationFrame(() => {
    document.querySelector(window.location.hash)?.scrollIntoView({ behavior: 'smooth' });
  });
}
```

**global.css に追加（スムーズスクロール）:**
```css
html { scroll-behavior: smooth; }
[id] { scroll-margin-top: 100px; }
```

---

## Step 9 — ビルド検証 & 目視比較

```bash
npm run build   # 0 エラーで完了すること
npm run dev     # http://localhost:4321 で確認
```

**Playwright でセクション別比較:**
```javascript
// オリジナルサイト
navigate({ url: "https://original-site.com" })
evaluate({ script: "document.querySelector('#section-id').scrollIntoView()" })
screenshot({ path: "/tmp/orig_section.png" })

// Astro dev server
navigate({ url: "http://localhost:4321" })
evaluate({ script: "document.querySelector('#section-id').scrollIntoView()" })
screenshot({ path: "/tmp/astro_section.png" })
```

**確認チェックリスト:**
- [ ] ビルドが 0 エラーで完了
- [ ] ヒーロー画像・テキスト配置が一致
- [ ] ナビゲーション・フッターが正常
- [ ] モバイル表示が崩れていない
- [ ] フォームが送信できる
- [ ] JS インタラクション動作（ハンバーガー・アコーディオン）

---

## よくある落とし穴

| 症状 | 原因 | 対処 |
|------|------|------|
| 画像が歪む / 潰れる | `img { height: auto }` が global.css にない | 手動で追加 |
| CSSyntaxError: Unclosed block | `diff` で CSS を抽出した | `sed -n` ブロック抽出に切り替え |
| CSS が一切読み込まれない | Layout.astro で `<link href>` を使っている | frontmatter `import` に変更 |
| `<main>` が二重になる | `<slot />` を `<main>` で囲んでいる | `<slot />` を bare にする |
| API route が 404 | `prerender = false` が抜けている | 追加する |
| アニメーションページが壊れる | `@keyframes` が HTML 内 `<style>` タグにある | 抽出して CSS に追加 |
| 画像が全く取得できない（JS-Builder） | 画像が `::before` 疑似要素に注入されている | `<style>` タグスキャンを実行 |

---

## ディレクトリ構造（移行後）

```
astro-change/
├── AGENTS.md
├── contents/              ← 元サイトのキャプチャ（.gitignore 推奨）
│   └── {page-slug}/
│       ├── index.html
│       ├── css/styles.css
│       └── assets/images/
├── src/
│   ├── layouts/Layout.astro
│   ├── pages/
│   │   ├── index.astro
│   │   └── api/contact.ts
│   └── styles/
│       ├── global.css
│       └── {slug}.css
├── public/images/
│   ├── common/
│   └── {slug}/
└── BEHAVIORS.md
```
