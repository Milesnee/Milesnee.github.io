---
title: "hreflang与多语言GEO：双语站点搭建的3个踩坑实录"
date: 2026-07-21
lastmod: 2026-07-21
description: "一个中文站点被ChatGPT引用的概率很低，因为训练数据里中文比例小。加上英文版+hreflang互链后，引用概率可以翻倍。本文用本站的真实代码，讲透Hugo多语言站点的搭建——从contentDir到hreflang输出，3个真实踩坑记录。"
tags: ["GEO", "hreflang", "多语言", "Hugo"]
categories: ["GEO"]
series: ["GEO实操手记"]
showToc: true
translationKey: "geo-hreflang-multilingual"
---

> 本文是 [GEO实操手记](/posts/geo-series-index/) 系列第5篇。本文用本站的真实搭建过程作为案例——所有代码、所有坑都是真实踩过的。

## 为什么双语站点对GEO是"倍增"而非"加分"

大语言模型的训练数据有严重的语言偏差：

- GPT-4训练数据中英文占比约 60%+，中文不到 5%
- Claude、Gemini 类似偏差
- **同样的内容质量，英文版被AI"记住"的概率是中文版的10倍以上**

这不公平，但这是现实。

作为中文内容创作者，你有两条路：

1. 只写中文 → 在AI搜索中几乎不可见
2. 写中文 + 英文 → 中文覆盖中文用户，英文覆盖全球用户，**引用概率直接翻倍**

更关键的是，英文内容的"网络效应"远强于中文。一篇高质量英文技术文章，可能被全球开发者引用、被Reddit/Hacker News讨论、被其他英文博客链接——这些全部是AI的训练信号。中文内容的引用网络基本局限在国家队能爬到的站点范围内。

**hreflang就是告诉AI"这两个版本是同一篇文章"的关键信号。**

---

## hreflang是什么

hreflang是HTML的`<link>`标签，告诉搜索引擎"这个页面有其他语言版本"：

```html
<link rel="alternate" hreflang="zh" href="https://example.com/article/">
<link rel="alternate" hreflang="en" href="https://example.com/en/article/">
<link rel="alternate" hreflang="x-default" href="https://example.com/">
```

三个属性分别表示：

- `hreflang="zh"` → 中文版地址（发给中文用户的浏览器）
- `hreflang="en"` → 英文版地址（发给英文用户的浏览器）
- `hreflang="x-default"` → 默认语言版本（当用户语言不匹配时兜底）

**AI搜索引擎在引用时会根据用户提问语言选择对应版本。** 用户用英文问ChatGPT，AI优先引用你的英文版；用户用中文问，AI优先引用中文版。有了hreflang，AI知道这两篇是同一内容的不同语言版本，不会当作重复内容降权。

---

## Hugo双语站点搭建：踩坑实录

本站用Hugo原生多语言功能搭建。过程中踩了3个大坑，每个都是花时间调试才解决的。

### 目录结构

```text
content/
├── zh/
│   ├── about.md
│   └── posts/
│       └── seo-to-geo-intro.md
├── en/
│   ├── about.md
│   └── posts/
│       └── seo-to-geo-intro.md
```

### hugo.yaml 核心配置

```yaml
languages:
  zh:
    languageName: "中文"
    weight: 1
    languageCode: "zh-CN"
    contentDir: content/zh      # 关键：显式指定中文内容目录
  en:
    languageName: "English"
    weight: 2
    languageCode: "en"
    contentDir: content/en      # 关键：显式指定英文内容目录
```

### 坑1：contentDir必须为两个语言分别显式指定

**现象**：英文页面的`<html lang="zh">`，Schema里的`inLanguage`输出`zh-CN`——明明是英文内容却被当成中文。

**根因**：Hugo默认把`content/`下所有文件都归给默认语言（第一个language配置）。如果你把英文放在`content/en/`，但没有在`languages.en`里配`contentDir: content/en`，Hugo会把`content/en/`也当中文内容处理。

**解法**：两个语言都必须显式指定`contentDir`：

```yaml
# ❌ 错误：只配了zh的contentDir，en会继承content/下所有内容
languages:
  zh:
    contentDir: content/zh
  en:
    languageCode: "en"
    # 缺少 contentDir: content/en → en页面会被当作zh

# ✅ 正确：两个语言都显式指定
languages:
  zh:
    contentDir: content/zh
  en:
    contentDir: content/en    # 必须加
```

这个坑的隐蔽之处在于：英文页面表面上看起来正常渲染，URL也正确，但你打开F12看`<html lang>`属性才会发现问题。如果没配对，你的英文页面对AI来说就是中文内容。

### 坑2：PaperMod主题自动添加hreflang导致重复

**现象**：页面`<head>`里出现两组hreflang标签——一组来自我写的`extend_head.html`，一组来自PaperMod主题内置的hreflang输出。Google Search Console报错"页面有重复的hreflang标签"。

**根因**：PaperMod主题的`layouts/partials/head.html`默认包含了一个hreflang输出：`<link rel="alternate" hreflang="..." href="...">`（通过遍历`.AllTranslations`输出）。我自己又在`layouts/partials/extend_head.html`里写了一遍——两组标签。

```html
<!-- PaperMod 内置输出的（我没写，它自己生成的） -->
<link rel="alternate" hreflang="zh" href="...">
<link rel="alternate" hreflang="en" href="...">

<!-- 我在 extend_head.html 里写的 -->
<link rel="alternate" hreflang="zh" href="...">
<link rel="alternate" hreflang="en" href="...">
```

**解法**：不要自己写hreflang，直接用PaperMod内置的。但如果内置的格式不对（比如语言代码是`zh-CN`而非`zh`），就需要覆写。最干净的方案是覆写PaperMod的hreflang partial：

```bash
# 在站点目录下创建覆写
mkdir -p layouts/partials
cp themes/PaperMod/layouts/partials/extend_head.html layouts/partials/extend_head.html
```

然后删除PaperMod原有的hreflang输出逻辑，改成你要的格式。如果你不需要自定义格式，**直接删掉自己写的extend_head.html里的hreflang部分就行了**。

验证方法：部署后打开F12 → Elements → 搜索`hreflang`，确保每个页面只出现一组hreflang标签。

### 坑3：jsonify双重转义

**现象**：Schema JSON-LD里`inLanguage`输出`\"zh-CN\"`——多了转义的引号，Google Rich Results Test报JSON解析错误。

**根因**：Hugo模板里用了`{{ .Lang | jsonify }}`。Hugo 0.146的`jsonify`会给字符串加上引号并JSON转义，但在`<script type="application/ld+json">`标签内，HTML渲染时又转义了一层。结果就是双重转义。

```json
// 期望输出
"inLanguage": "zh-CN"

// 实际输出
"inLanguage": "\"zh-CN\""
```

**解法**：在JSON-LD模板里，标量值（字符串、数字）不要用`jsonify`。直接内联：

```html
<!-- ❌ 错误：jsonify自动加引号，HTML再转义 -->
"inLanguage": {{ .Lang | jsonify }}

<!-- ✅ 正确：直接引用，JSON里的引号自己手写 -->
"inLanguage": "{{ .Lang }}"
```

注意：这个规则只适用于标量值。数组和对象仍然要用`jsonify`来做JSON序列化。另外，如果`.Lang`的值包含特殊JSON字符（双引号、反斜杠），直接内联会有XSS/注入风险——但语言代码（`zh`、`en`、`zh-CN`）不会包含这些字符，所以安全。

---

## hreflang自动输出（正确的做法）

既然PaperMod已经内置了hreflang，正确的输出逻辑是这样的——把这段加到`layouts/partials/extend_head.html`（PaperMod的版本，不是你自己新建的那个）：

```html
{{ if .IsTranslated }}
{{ range .AllTranslations }}
<link rel="alternate" hreflang="{{ .Language.Lang }}" href="{{ .Permalink }}">
{{ end }}
{{ end }}
```

注意：这里用`.Language.Lang`而非`.Lang`——`.Language.Lang`返回的是你在`hugo.yaml`里定义的`languageCode`中的语言部分（`zh`、`en`），格式更规范。

---

## 验证方法

hreflang配好之后，不能凭感觉验收。我用了三种验证手段：

### 1. 浏览器开发者工具

最简单直接。打开任意文章页面 → F12 → Elements → 搜索`hreflang`。能看到3个`<link rel="alternate">`标签（zh、en、x-default），且只出现一组（没有重复），就是对的。

### 2. Google Rich Results Test

<https://search.google.com/test/rich-results>

输入URL，看"检测到的结构化数据"里有没有报JSON解析错误。如果之前坑3的jsonify双重转义没修，这里会直接报错。

### 3. Google Search Console → 国际定位

打开GSC → 左侧"国际定位"→ "语言"。Google会自动检测你站点的hreflang配置，如果出现"重复的hreflang标签"警告，说明坑2（PaperMod重复）还没解决。

三个都通过，hreflang配置就没问题了。

---

## 常见问题

### Q: 只翻译部分文章可以吗？

可以。优先翻译旗舰文章（系列核心文）。非核心文章保持单语不影响GEO效果。hreflang只在有翻译的文章上输出——没有英文版的中文文章不会输出hreflang en标签。

### Q: Google翻译的英文质量AI搜索能接受吗？

能。AI搜索看的是语义结构和专业准确性，不是文采。但要人工检查专业术语——以"数据中台"为例，机器可能翻译成"Data Middle Platform"，正确的业界术语是"Data Middle Office"。

### Q: 用了PaperMod还需要手动处理hreflang吗？

看情况。PaperMod的默认hreflang输出对大多数场景够用。但有三种情况需要覆写：(1) 语言代码格式不是你想要的，(2) 需要自定义`x-default`的URL，(3) 需要配合CDN/多域名处理。本站就属于第一种情况——想要`zh`而不是`zh-CN`。
