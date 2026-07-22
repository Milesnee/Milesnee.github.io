---
title: "Schema.org in Practice: 8 JSON-LD Markups That Make AI Understand Your Content"
date: 2026-07-21
lastmod: 2026-07-21
description: "AI search engines rely on structured data to understand content. This article uses the actual code from this site (Milesnee.github.io) to break down 8 types of Schema.org JSON-LD markup — Organization, WebSite, Person, Article, BreadcrumbList, FAQPage, WebPage, SearchAction. Each comes with a complete template, ready to copy."
tags: ["GEO", "Schema.org", "JSON-LD", "Structured Data", "AI Search"]
categories: ["GEO"]
series: ["GEO Practice Journal"]
showToc: true
translationKey: "geo-schema-guide"
---

> This is Part 2 of the [GEO Practice Journal](/en/posts/geo-series-index/) series. Part 1 covered [why GEO is the next traffic gateway](/en/posts/seo-to-geo-intro/). This part covers how to use Schema.org to make AI "understand" your content.

## Why Schema.org Matters More for GEO Than SEO

In the traditional SEO era, Schema.org structured data was a "bonus" — buried among hundreds of ranking factors, helpful but not critical.

In the GEO era, everything is different.

AI search engines (ChatGPT Search, Perplexity, Google AI Overviews) follow this core pipeline:

1. Crawl web pages
2. Parse content
3. Understand semantics
4. Generate answer
5. Cite sources

The critical step is "understand semantics." LLMs are powerful, but **if you proactively tell AI "what this is" using Schema.org, your citation probability increases dramatically**.

Why? Because when AI makes citation decisions, it needs to determine:

1. **Who wrote this?** → Person Schema
2. **What organization is this?** → Organization Schema
3. **When was it written?** → Article Schema datePublished
4. **What is it about?** → Article Schema keywords/description
5. **What's the answer to this question?** → FAQPage Schema
6. **How good is the content?** → wordCount, author authority, sameAs links
7. **How to get here?** → BreadcrumbList Schema
8. **What can I search on this site?** → WebSite SearchAction

**These 8 questions map exactly to 8 types of Schema markup.** Each one helps AI understand and cite your content faster and more accurately.

---

## Schema in Action on This Site

This site (Milesnee.github.io) outputs 8 JSON-LD blocks on every article page. Open DevTools (F12 → Elements) and search for `ld+json` in the `<head>` to see them.

Let's break them down one by one.

---

### 1. Organization — Tell AI "Who Owns This Site"

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Lao Mai's Teahouse",
  "url": "https://Milesnee.github.io/",
  "logo": "https://Milesnee.github.io/images/logo.png",
  "description": "Data Products · AI Go-Global · GEO · Quant Trading",
  "sameAs": ["https://github.com/Milesnee"],
  "founder": {
    "@type": "Person",
    "name": "Lao Mai"
  }
}
</script>
```

**GEO tip**: `sameAs` is a key signal for AI cross-source verification. Include all your platform identities (GitHub, LinkedIn, etc.) — AI will cross-reference your authority.

---

### 2. WebSite + SearchAction — Tell AI "What This Site Can Search"

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "Lao Mai's Teahouse",
  "url": "https://Milesnee.github.io/",
  "inLanguage": "en",
  "potentialAction": {
    "@type": "SearchAction",
    "target": {
      "@type": "EntryPoint",
      "urlTemplate": "https://Milesnee.github.io/search/?q={search_term_string}"
    },
    "query-input": "required name=search_term_string"
  }
}
</script>
```

**GEO tip**: `SearchAction` tells AI your site has search functionality. Platforms like Perplexity use this to determine whether your site is worth deep crawling.

---

### 3. Person — Tell AI "Who Is the Author and What Do They Know"

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "Lao Mai",
  "url": "https://Milesnee.github.io/",
  "jobTitle": "Indie Developer & Entrepreneur",
  "description": "Full-stack data background. Focused on AI go-global, GEO, and data product architecture.",
  "sameAs": ["https://github.com/Milesnee"],
  "knowsAbout": "Data product architecture, GEO, quantitative trading"
}
</script>
```

**GEO tip**: The `knowsAbout` field is a direct signal for AI to judge your "areas of expertise." Don't make it too broad — focus on 2-3 areas where you have genuine depth.

---

### 4. Article — Tell AI "What This Article Is"

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "From SEO to GEO: Rebuilding Traffic Assets in the AI Search Era",
  "description": "As AI search replaces Google...",
  "datePublished": "2026-07-21T00:00:00+00:00",
  "dateModified": "2026-07-21T00:00:00+00:00",
  "author": {
    "@type": "Person",
    "name": "Lao Mai",
    "url": "https://Milesnee.github.io/"
  },
  "publisher": {
    "@type": "Organization",
    "name": "Lao Mai's Teahouse"
  },
  "url": "https://Milesnee.github.io/en/posts/seo-to-geo-intro/",
  "wordCount": 1800,
  "inLanguage": "en",
  "keywords": ["GEO", "AI Search", "Traffic"],
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://Milesnee.github.io/en/posts/seo-to-geo-intro/"
  },
  "isAccessibleForFree": true
}
</script>
```

**GEO tips**:
- `datePublished` and `dateModified` help AI judge content recency
- `wordCount` signals content depth (AI is reluctant to cite very short content)
- `isAccessibleForFree: true` tells AI there's no paywall
- `keywords` as an array — LLMs love this format more than traditional keyword tags

---

### 5. BreadcrumbList — Tell AI "Where This Article Sits in the Site Structure"

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "https://Milesnee.github.io/"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "Posts",
      "item": "https://Milesnee.github.io/en/posts/"
    },
    {
      "@type": "ListItem",
      "position": 3,
      "name": "From SEO to GEO",
      "item": "https://Milesnee.github.io/en/posts/seo-to-geo-intro/"
    }
  ]
}
</script>
```

**GEO tip**: Breadcrumbs help AI understand your site's information architecture. A site with clear hierarchical structure sends stronger authority signals than a pile of flat pages.

---

### 6. FAQPage — Directly Tell AI "Here's the Answer to That Question"

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Can GEO and SEO be done simultaneously?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. SEO infrastructure helps GEO, but content strategy and measurement are completely different."
      }
    }
  ]
}
</script>
```

**GEO tip**: FAQPage is GEO's **nuclear weapon**. When a user asks "Can GEO and SEO be done simultaneously?" in an AI search engine, if your page has the matching FAQ Schema, the probability of being directly cited is extremely high — because AI doesn't need to "understand" your entire article; the answer is already structured.

**Practical advice**: Put 3-5 FAQs at the bottom of each article, each answering a specific question users might search. Use `Q: / A:` format — this site's Hugo template auto-extracts them into Schema.

---

### 7. hreflang — Multilingual Interlinking Signal

```html
<link rel="alternate" hreflang="zh" href="https://Milesnee.github.io/posts/seo-to-geo-intro/">
<link rel="alternate" hreflang="en" href="https://Milesnee.github.io/en/posts/seo-to-geo-intro/">
<link rel="alternate" hreflang="x-default" href="https://Milesnee.github.io/">
```

**GEO tip**: hreflang isn't part of Schema.org — it's the HTML standard for multilingual tagging. But it's critical for GEO. It tells AI: "This content exists in both Chinese and English." ChatGPT and Perplexity prefer citing content in the user's language — bilingual sites effectively double their citation probability.

---

### 8. WebPage — Basic Page Information

WebPage is the parent type of Article. You usually don't need to output it separately (Article inherits all properties). But for non-article pages (tools, resources), at least output WebPage-level Schema.

---

## Hugo Automation: Write Template Once, Auto-Tag Every Article

This site uses Hugo + PaperMod theme. Schema generation is fully automated:

1. **Global Schema** (Organization + WebSite + Person) lives in `layouts/partials/schema-org.html`, shared across all pages
2. **Article Schema** (Article + BreadcrumbList + FAQPage) lives in `layouts/partials/article-schema.html`, auto-output on article pages
3. **hreflang** lives in `layouts/partials/extend_head.html`, auto-linked for multilingual pages
4. **FAQ auto-extraction**: Write `Q: / A:` format in article body, Hugo template regex-extracts them into FAQPage Schema

This means: **You just write articles. Schema is generated automatically.** No manual JSON-LD needed.

---

## Validation Tools

After setting up Schema, verify with these tools:

1. **Google Rich Results Test** — https://search.google.com/test/rich-results
   - Enter URL to check if Schema is correctly parsed
   - Reports missing fields and errors

2. **Schema.org Validator** — https://validator.schema.org/
   - Stricter structured data validation

3. **Manual check** — F12 → Elements → search `ld+json`
   - Most direct, see actual JSON output

4. **AI search self-check** — Search your topic on ChatGPT/Perplexity, check if cited
   - The ultimate GEO effectiveness test

---

## Common Pitfalls

### Q: Is more Schema always better?

No. Only mark up content you actually have. Don't add fake FAQs — AI cross-validates, and getting caught fabricating will tank your authority score.

### Q: Is the Hugo/GitHub Pages free setup sufficient?

Absolutely. This site runs on Hugo + GitHub Pages at zero cost. Schema generation is all handled by Hugo templates, no backend needed.

### Q: How long until Schema takes effect?

Google crawlers typically find new content within 1-3 days. AI search engines (ChatGPT/Perplexity) have longer crawl cycles — expect 1-2 weeks. Be patient, keep producing content.

### Q: I already have WordPress/Newsletter — do I still need Schema?

WordPress SEO plugins (Yoast/RankMath) output partial Schema, but coverage is incomplete. Newsletters output zero Schema. If GEO is your goal, an independent site with complete Schema markup is essential — it's your "business card" for AI search engines.
