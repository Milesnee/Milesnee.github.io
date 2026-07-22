---
title: "Schema.org实操：8种JSON-LD标记让AI看懂你的内容"
date: 2026-07-21
lastmod: 2026-07-21
description: "AI搜索引擎依赖结构化数据理解内容。本文用本站（Milesnee.github.io）的实际代码，逐一拆解8种Schema.org JSON-LD标记的写法——Organization、WebSite、Person、Article、BreadcrumbList、FAQPage、WebPage、SearchAction。每种都附完整模板，复制即用。"
tags: ["GEO", "Schema.org", "JSON-LD", "结构化数据", "AI搜索"]
categories: ["GEO"]
series: ["GEO实操手记"]
showToc: true
translationKey: "geo-schema-guide"
---

> 本文是 [GEO实操手记](/posts/geo-series-index/) 系列第2篇。第1篇讲[为什么GEO是下一个流量入口](/posts/seo-to-geo-intro/)，这篇讲怎么用Schema.org让AI"看懂"你的内容。

## 为什么Schema.org对GEO比SEO更重要

传统SEO时代，Schema.org结构化数据是一个"加分项"——排在几百个排名因子后面，做了不一定有用，不做也不会死。

GEO时代完全不同。

AI搜索引擎（ChatGPT Search、Perplexity、Google AI Overviews）的核心链路是：

> **抓取网页** → **解析内容** → **理解语义** → **生成答案** → **引用来源**

关键在"理解语义"这一步。LLM的理解能力很强，但**如果你主动用Schema.org告诉它"这是什么"，它引用你的概率会大幅提升**。

为什么？因为AI做引用决策时，需要判断：

1. **这是谁写的？** → Person Schema
2. **这是什么组织？** → Organization Schema
3. **这是什么时候写的？** → Article Schema的datePublished
4. **这是关于什么的？** → Article Schema的keywords/description
5. **这个问题的答案是什么？** → FAQPage Schema
6. **内容质量如何？** → wordCount、author权威性、sameAs外链
7. **怎么到这里？** → BreadcrumbList Schema
8. **站内能搜什么？** → WebSite的SearchAction

**这8个问题，正好对应8种Schema标记。** 每一种都在帮助AI更快、更准确地理解和引用你的内容。

---

## 本站的Schema实战

本站（Milesnee.github.io）每篇文章页面输出8个JSON-LD块。打开开发者工具（F12 → Elements），在`<head>`里搜`ld+json`就能看到。

下面逐个拆解。

---

### 1. Organization — 告诉AI"这个站是谁的"

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "老麦茶馆",
  "url": "https://Milesnee.github.io/",
  "logo": "https://Milesnee.github.io/images/logo.png",
  "description": "数据产品 · AI出海 · GEO · 量化交易",
  "sameAs": ["https://github.com/Milesnee"],
  "founder": {
    "@type": "Person",
    "name": "老麦"
  }
}
</script>
```

**GEO要点**：`sameAs`是AI做多源验证的关键信号。把你所有平台的身份（GitHub、LinkedIn、知乎）都放进去，AI会交叉验证你的权威性。

---

### 2. WebSite + SearchAction — 告诉AI"这个站能搜什么"

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "老麦茶馆",
  "url": "https://Milesnee.github.io/",
  "inLanguage": "zh-CN",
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

**GEO要点**：`SearchAction`让AI知道你的站内有搜索功能。Perplexity等平台会用这个判断你的站点是否值得深度爬取。

---

### 3. Person — 告诉AI"作者是谁、懂什么"

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "老麦",
  "url": "https://Milesnee.github.io/",
  "jobTitle": "独立开发者 & 创业者",
  "description": "数据全栈背景，专注AI出海、GEO、数据产品架构",
  "sameAs": ["https://github.com/Milesnee"],
  "knowsAbout": "数据产品架构、GEO、量化交易"
}
</script>
```

**GEO要点**：`knowsAbout`字段是AI判断你"专业领域"的直接信号。不要写得太宽泛，聚焦2-3个你真正有深度的方向。

---

### 4. Article — 告诉AI"这篇文章是什么"

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "从SEO到GEO：AI搜索时代的流量资产重构",
  "description": "当Google被AI搜索取代...",
  "datePublished": "2026-07-21T00:00:00+00:00",
  "dateModified": "2026-07-21T00:00:00+00:00",
  "author": {
    "@type": "Person",
    "name": "老麦",
    "url": "https://Milesnee.github.io/"
  },
  "publisher": {
    "@type": "Organization",
    "name": "老麦茶馆"
  },
  "url": "https://Milesnee.github.io/posts/seo-to-geo-intro/",
  "wordCount": 1800,
  "inLanguage": "zh-CN",
  "keywords": ["GEO", "AI搜索", "流量"],
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://Milesnee.github.io/posts/seo-to-geo-intro/"
  },
  "isAccessibleForFree": true
}
</script>
```

**GEO要点**：
- `datePublished`和`dateModified`让AI判断内容时效性
- `wordCount`暗示内容深度（太短的内容AI不太愿意引用）
- `isAccessibleForFree: true`告诉AI内容无付费墙，可放心引用
- `keywords`用数组形式，LLM比传统关键词标签更吃这套

---

### 5. BreadcrumbList — 告诉AI"这篇文章在网站结构中的位置"

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "首页",
      "item": "https://Milesnee.github.io/"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "Posts",
      "item": "https://Milesnee.github.io/posts/"
    },
    {
      "@type": "ListItem",
      "position": 3,
      "name": "从SEO到GEO：AI搜索时代的流量资产重构",
      "item": "https://Milesnee.github.io/posts/seo-to-geo-intro/"
    }
  ]
}
</script>
```

**GEO要点**：面包屑帮助AI理解你的网站信息架构。一个有清晰层级结构的站点，比一堆扁平页面的站点，权威性信号更强。

---

### 6. FAQPage — 直接告诉AI"这个问题的答案"

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "GEO和SEO可以同时做吗？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "可以。SEO的基础设施对GEO有帮助，但内容策略和衡量方式完全不同。"
      }
    }
  ]
}
</script>
```

**GEO要点**：FAQPage是GEO的**核武器**。当用户在AI搜索引擎里问"GEO和SEO可以同时做吗？"，如果你的页面有对应FAQ Schema，被直接引用的概率极高——因为AI不需要"理解"你的整篇文章，答案已经结构化呈现了。

**实操建议**：每篇文章底部放3-5个FAQ，每个FAQ回答一个用户可能搜的具体问题。格式用 `Q: / A:` 或 `问：/ 答：`，本站的Hugo模板会自动提取生成Schema。

---

### 7. hreflang — 多语言互链信号

```html
<link rel="alternate" hreflang="zh" href="https://Milesnee.github.io/posts/seo-to-geo-intro/">
<link rel="alternate" hreflang="en" href="https://Milesnee.github.io/en/posts/seo-to-geo-intro/">
<link rel="alternate" hreflang="x-default" href="https://Milesnee.github.io/">
```

**GEO要点**：hreflang不是Schema.org的，是HTML标准的多语言标签，但对GEO至关重要。它告诉AI："这个内容有中文和英文两个版本"。ChatGPT、Perplexity在引用时会更倾向提供用户语言的版本——双语站点的引用概率直接翻倍。

---

### 8. WebPage — 基础页面信息

WebPage是Article的父类型，通常不需要单独输出（Article已经继承了所有属性）。但如果你有非文章页面（如工具页、资源页），至少输出WebPage级别的Schema。

---

## Hugo自动化：模板一次写好，文章自动标记

本站用Hugo + PaperMod主题，Schema生成是全自动的：

1. **全局Schema**（Organization + WebSite + Person）放在`layouts/partials/schema-org.html`，所有页面共享
2. **文章Schema**（Article + BreadcrumbList + FAQPage）放在`layouts/partials/article-schema.html`，文章页自动输出
3. **hreflang**放在`layouts/partials/extend_head.html`，多语言页面自动关联
4. **FAQ自动提取**：文章正文里写`Q: / A:`格式，Hugo模板用正则自动提取生成FAQPage Schema

这意味着：**你只需要写文章，Schema自动生成。** 不需要手动写任何JSON-LD。

---

## 验证工具

搭好Schema后，用以下工具验证：

1. **Google Rich Results Test** — https://search.google.com/test/rich-results
   - 输入URL，看Schema是否被正确解析
   - 会报告缺失字段和错误

2. **Schema.org Validator** — https://validator.schema.org/
   - 更严格的结构化数据验证

3. **手动检查** — F12 → Elements → 搜`ld+json`
   - 最直接，看实际输出的JSON

4. **AI搜索自查** — 在ChatGPT/Perplexity搜你的话题，看是否被引用
   - 这是最终的GEO效果检验

---

## 常见坑

### Q: Schema标记越多越好吗？

不是。只标记你真正有的内容。不要加虚假FAQ——AI会交叉验证，被发现造假会大幅降低权威性评分。

### Q: Hugo/GitHub Pages免费方案够用吗？

完全够用。本站就是Hugo + GitHub Pages，零成本。Schema生成全靠Hugo模板，不需要任何后端。

### Q: Schema多久生效？

Google爬虫发现新内容通常需要1-3天。AI搜索引擎（ChatGPT/Perplexity）的爬取周期更长，可能需要1-2周。耐心等待，持续产出内容。

### Q: 已经有WordPress/公众号了，还要做Schema吗？

WordPress有SEO插件（Yoast/RankMath）可以输出部分Schema，但覆盖不全。公众号完全不输出Schema。如果GEO是你的目标，一个独立站点+完整Schema标记是必须的——这是你给AI搜索引擎的"名片"。
