---
title: "hreflang and Multilingual GEO: Building a Bilingual Site (3 Pitfalls)"
date: 2026-07-21
lastmod: 2026-07-21
description: "A Chinese-only site has low citation probability on ChatGPT because Chinese is severely underrepresented in training data. Adding an English version with hreflang interlinking can double your citation rate. This article uses my site's actual build process — from contentDir to translationKey, from multilingual Schema to hreflang output, with every pitfall documented."
tags: ["GEO", "hreflang", "multilingual", "Hugo"]
categories: ["GEO"]
series: ["GEO Practice Journal"]
showToc: true
translationKey: "geo-hreflang-multilingual"
---

> This is Part 5 of the [GEO Practice Journal](/en/posts/geo-series-index/) series. I'm using my own site's build process as the case study — every line of code and every pitfall here is something I actually ran into.

## Why Bilingual Is a Multiplier, Not a Bonus

Here's a sobering stat: GPT-4's training data is about 60% English and less than 5% Chinese. Claude and Gemini show similar skew. What does this mean for you as a content creator?

**For the same article quality, the English version is roughly 10× more likely to be "remembered" and cited by AI search engines.**

This isn't fair, but it's the reality we're operating in. If you're writing technical content in Chinese, your GEO exposure is bottlenecked by training data representation — not by your content quality.

You have two paths:

1. Chinese only — nearly invisible in global AI search
2. Chinese + English — cover both audiences, and your citation probability effectively doubles

I chose path 2. And the mechanism that makes this work is hreflang — the signal that tells AI "these two pages are the same article in different languages."

---

## What hreflang Actually Does

hreflang is a simple HTML `<link>` tag:

```html
<link rel="alternate" hreflang="zh" href="https://example.com/article/">
<link rel="alternate" hreflang="en" href="https://example.com/en/article/">
<link rel="alternate" hreflang="x-default" href="https://example.com/">
```

- `hreflang="zh"` — points to the Chinese version
- `hreflang="en"` — points to the English version
- `hreflang="x-default"` — fallback when the user's language doesn't match either

For traditional SEO, hreflang mainly prevents duplicate content penalties. For GEO, it does something more valuable: **it tells AI search engines which language version to pull from.** When someone asks ChatGPT in English, the AI prefers your English page. When the same person switches to Chinese, it serves the Chinese version. Your content becomes language-aware, and that dramatically increases the odds of being cited.

---

## Hugo Multilingual Setup: The Core Config

I built this site with Hugo and the PaperMod theme. Hugo has native multilingual support, but getting it right took some trial and error.

### Directory Structure

```text
content/
├── zh/                    # Chinese content
│   ├── about.md
│   └── posts/
│       └── *.md
└── en/                    # English content
    ├── about.md
    └── posts/
        └── *.md
```

### hugo.yaml

```yaml
languages:
  zh:
    languageName: "中文"
    weight: 1
    languageCode: "zh-CN"
    contentDir: content/zh
  en:
    languageName: "English"
    weight: 2
    languageCode: "en"
    contentDir: content/en
```

Looks simple, right? The three pitfalls below are what makes this deceptively simple config actually work.

---

## Three Real Pitfalls I Hit

### Pitfall 1: Forget contentDir, and Every Page Speaks Chinese

**Symptom:** My English pages rendered with `<html lang="zh">`. Schema's `inLanguage` showed `zh-CN` even on `/en/posts/` URLs.

**Root cause:** Hugo assigns everything under `content/` to the default language unless you explicitly tell it otherwise. I had English files in `content/en/`, but without `contentDir: content/en` in the `languages.en` block, Hugo happily treated them as Chinese content — inheriting the default language's `lang` attribute.

**Fix:** Both languages need an explicit `contentDir`. Not just the non-default one — both. Chinese gets `content/zh`, English gets `content/en`. Directories fully isolated, no overlap.

This was the kind of bug where everything *looked* right — English text on English URLs — but the metadata was silently wrong. If I hadn't checked the `<html>` tag in DevTools, I might not have noticed for weeks.

---

### Pitfall 2: Missing translationKey, and hreflang Goes Silent

**Symptom:** No hreflang tags on any page. `.AllTranslations` returned empty.

**Root cause:** Hugo needs to know "Chinese article-A and English article-A are the same piece of content." The default linking mechanism is file path matching — if `posts/seo-to-geo-intro.md` exists in both `content/zh/` and `content/en/`, Hugo assumes they're translations. But if the paths ever diverge (different slugs, different folder nesting), the link silently breaks.

The safer approach is explicit `translationKey` in every article's front matter:

```yaml
# content/zh/posts/seo-to-geo-intro.md
---
title: "从SEO到GEO：AI搜索时代的流量资产重构"
translationKey: "seo-to-geo-intro"
---

# content/en/posts/seo-to-geo-intro.md
---
title: "From SEO to GEO: Rebuilding Traffic Assets in the AI Search Era"
translationKey: "seo-to-geo-intro"
---
```

Same `translationKey` = same article across languages. Once I added this to every post, `.AllTranslations` populated correctly and hreflang tags appeared.

---

### Pitfall 3: jsonify Double-Escapes Everything (Hugo 0.146)

**Symptom:** My Schema JSON-LD output had `"inLanguage": "\"en\""` — quotes inside quotes, extra backslashes. Google's Rich Results Test flagged it as invalid JSON.

**Root cause:** I had used `{{ .Lang | jsonify }}` in the Schema template, which is a natural instinct — you want safe JSON output. But `jsonify` wraps strings in quotes and applies JSON escaping. Then Hugo's HTML renderer escapes those characters again inside `<script type="application/ld+json">`. The result: double-escaped garbage.

**Fix:** For scalar values (strings, numbers, booleans) inside JSON-LD templates, never use `jsonify`. Just inline the value directly:

```html
<!-- ❌ Broken in Hugo 0.146 -->
"inLanguage": {{ .Lang | jsonify }}

<!-- ✅ Works -->
"inLanguage": "{{ .Lang }}"
```

This is a Hugo 0.146-specific behavior. Earlier versions may behave differently, but if you're on 0.146, save yourself the hour of debugging I spent on this.

---

## Automating hreflang Tags

Once the pitfalls are resolved, generating hreflang tags is a one-time template. I put this in `layouts/partials/extend_head.html`:

```html
{{ range .AllTranslations }}
<link rel="alternate" hreflang="{{ .Lang }}" href="{{ .Permalink }}">
{{ end }}
{{ if .IsTranslated }}
<link rel="alternate" hreflang="x-default" href="{{ .Site.Home.Permalink }}">
{{ end }}
```

Every article page now automatically outputs:

- `hreflang="zh"` → Chinese version
- `hreflang="en"` → English version
- `hreflang="x-default"` → homepage fallback

Set it once, forget it. Hugo handles the rest.

---

## One More Thing: PaperMod's Duplicate hreflang Problem

PaperMod has built-in multilingual support, and it turns out the theme already outputs its own set of hreflang tags. If you also add them in `extend_head.html`, you end up with **duplicate hreflang tags** on every page — two identical `<link>` elements pointing to the same URLs.

This won't break your site, but it's messy, and some validators flag it as a warning. My fix: override the theme's built-in hreflang partial with an empty file, then use only my own `extend_head.html` version. Clean output, single source of truth.

---

## Schema and Multilingual: Don't Forget inLanguage

hreflang handles the HTML signal layer. Schema JSON-LD handles the structured data layer. Both need language awareness. Key fields that change per language:

| Schema Field | Chinese Page | English Page |
|---|---|---|
| `inLanguage` | `zh-CN` | `en` |
| Organization.name | `老麦茶馆` | `Lao Mai's Teahouse` |
| BreadcrumbList.name | `首页` | `Home` |

In Hugo templates, I use a simple `.Lang` conditional:

```html
{{ $siteName := cond (eq .Lang "en") "Lao Mai's Teahouse" "老麦茶馆" }}
{{ $breadcrumbHome := cond (eq .Lang "en") "Home" "首页" }}
```

---

## Translation Workflow: AI + Human Review

I don't write English from scratch. My workflow:

1. **I write the Chinese original** — that's where my thinking lives
2. **AI translates to English** — fast, good enough structurally
3. **I review key terms and arguments** — AI sometimes mangles technical nuance
4. **Publish both simultaneously**

A few rules I follow:

- **Don't translate word-for-word.** English has different rhythms. A direct translation of Chinese prose reads stiff. Rewrite for natural flow.
- **Keep technical terms untranslated.** Schema.org, JSON-LD, hreflang — these are universal. Translating them creates confusion.
- **Add context for culture-specific references.** "微信公众号" becomes "WeChat Official Account" with a one-sentence explainer for readers outside China.
- **Reconstruct headlines.** What grabs attention in Chinese rarely works as a direct translation. Treat English titles as a separate creative act.

---

## Verification: How to Know It's Working

After deploying, here's my checklist:

1. **View Source** — open any English article, check for `<link rel="alternate" hreflang="zh">` and vice versa on Chinese pages. If they're absent, revisit Pitfall 2.

2. **Check `<html lang="">`** — English pages must show `lang="en"`, Chinese pages `lang="zh-CN"`. If wrong, revisit Pitfall 1.

3. **Google Rich Results Test** — paste a URL and check for JSON-LD parsing errors. If you see double-escaped quotes, revisit Pitfall 3.

4. **hreflang Tags Validator** — tools like [technicalseo.com/tools/hreflang](https://technicalseo.com/tools/hreflang/) validate your hreflang setup end-to-end, including reciprocal linking.

5. **AI search self-check** — search your own topic on ChatGPT or Perplexity in both English and Chinese. If the AI cites the correct language version, everything is working.

---

## FAQ

### Can I translate only some articles?

Yes. Prioritize your flagship content — the series core articles that do the heavy lifting for GEO. Non-core posts can stay single-language. hreflang only appears on articles that actually have translations; Chinese-only posts simply won't output hreflang en tags, and that's fine.

### Should I add Japanese, Korean, or Spanish?

It depends entirely on your audience. If you're doing AI go-global from China, English is non-negotiable — it covers the entire global AI search ecosystem. Additional languages are nice-to-have but come with real maintenance costs. Each new language doubles your content update burden. Start with bilingual, see the results, then decide.

### Is AI-translated English good enough for AI search citations?

Yes, and here's why: AI search engines evaluate semantic structure and technical accuracy, not literary quality. Modern AI translation handles those well. The one thing you must not skip is human review of technical terms — a mistranslated technical concept can make AI misattribute your expertise.

### Does hreflang conflict with Schema inLanguage?

They work at different layers and don't conflict. hreflang is an HTML-level signal that helps crawlers discover language versions. Schema `inLanguage` is structured data that helps AI understand what language a specific page is in. You need both — they're complementary, not redundant.
