---
# try also 'default' to start simple
theme: default
colorSchema: light
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
# background: https://cover.sli.dev
# some information about your slides (markdown enabled)
title: Welcome to Slidev
info: |
  ## Slidev Starter Template
  Presentation slides for developers.

  Learn more at [Sli.dev](https://sli.dev)
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable Comark Syntax: https://comark.dev/syntax/markdown
comark: true
---

# Poker Game Intro

Max Edinger / Yiwei Liu / Marcel Schneider

---
layout: two-cols
layoutClass: "gap-6 !grid-cols-[2fr_1fr]"
---
# Ziel für heute
---

# Inspiration und Motivation

<p></p>

|          |                                                                                                |
|----------|------------------------------------------------------------------------------------------------|
| **2011** | Poker Coding Contest von *Nicolas Botzet* and *Steven Collins* (SoCraTes Konferenz)            |
| **2012** | Umsetzung derselben Idee für Mäxchen von *Conrad Thrukal*                                      |
| **2023** | Mäxchen Coding Contest am Weihnachts-Unitworkshop der Fullstack-Ninjas                         |
| **2026** | Neuimplementierung Pokerumgebung nach den beiden Vorbildern zum Wissensaufbau Go und AI-Coding |

::right::

<img src="https://www.socrates-conference.de/_astro/socrates.BvJglnHz.png" alt="SoCraTes Conference" class="mt-10 w-full">

---
layout: center
---

<img src="/img/hands.jpeg" alt="Poker Hands" class="w-80% mx-auto" >

---
layout: center
---

# Poker Aufbau

<img src="/img/components.svg" alt="Komponenten" class="w-65% mx-auto">

---
layout: center
---

<img src="/img/hands.jpeg" alt="Poker Hands" class="w-80% mx-auto" >

---
layout: two-cols
layoutClass: gap-16
---

# Table of contents

You can use the `Toc` component to generate a table of contents for your slides:

```html
<Toc minDepth="1" maxDepth="1" />
```

The title will be inferred from your slide content, or you can override it with `title` and `level` in your frontmatter.

::right::

<Toc text-sm minDepth="1" maxDepth="2" />

---

# Components

<div grid="~ cols-2 gap-4">
<div>

You can use Vue components directly inside your slides.

We have provided a few built-in components like `<Tweet/>`, `<BlueSky/>`, and `<Youtube/>` that you can use directly. And adding your custom components is also super easy.

```html
<Counter :count="10" />
```

<!-- ./components/Counter.vue -->
<Counter :count="10" m="t-4" />

Check out [the guides](https://sli.dev/builtin/components.html) for more.

</div>
<div>

```html
<Tweet id="1390115482657726468" />
```

<Tweet id="1390115482657726468" scale="0.65" />

</div>
</div>

<!--
Presenter note with **bold**, *italic*, and ~~striked~~ text.

Also, HTML elements are valid:
<div class="flex w-full">
  <span style="flex-grow: 1;">Left content</span>
  <span>Right content</span>
</div>
-->

---
class: px-20
---

# Themes

Slidev comes with powerful theming support. Themes can provide styles, layouts, components, or even configurations for tools. Switching between themes by just **one edit** in your frontmatter:

<div grid="~ cols-2 gap-2" m="t-2">

```yaml
---
theme: default
---
```

```yaml
---
theme: seriph
---
```

<img border="rounded" src="https://github.com/slidevjs/themes/blob/main/screenshots/theme-default/01.png?raw=true" alt="">

<img border="rounded" src="https://github.com/slidevjs/themes/blob/main/screenshots/theme-seriph/01.png?raw=true" alt="">

</div>

Read more about [How to use a theme](https://sli.dev/guide/theme-addon#use-theme) and
check out the [Awesome Themes Gallery](https://sli.dev/resources/theme-gallery).
