---
layout: sidebar
title: "Bootstrap 6, But Make It Yours"
date: 2026-12-16 23:17:01
intro: Bootstrap 6 is coming, lets make something new with it.
categories: css
image: /img/headers/minh-tran-xL86g_rz28M-unsplash.jpg
unsplash-url: https://unsplash.com/@minhctran?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText
unsplash-user: Minh Tran
tags:
  - post
  - bootstrap
  - css
---

Bootstrap 6 is on its way!!

One thing that caught my attention is the use of CSS variables. They let you customize colors, typography, rounded corners, and more without rebuilding Bootstrap. That got me wondering: **how much can you change with just a few CSS variables?**

## Meet Dimme Bootstrap

[Dimme Bootstrap](https://bootstrap.dimme.nl/) is a little playground I built to explore Bootstrap 6. You can change CSS variables and immediately see how they affect the design, from individual components to complete example pages.

Want something clean and minimal, bright and colorful, or completely different? The idea is to experiment and discover what works. **What would your version of Bootstrap look like?**

## A Little Experiment in Hotpink

To show what's possible, I created **Hotpink**, a playful theme with bright colors and bold contrasts. The components are still Bootstrap, but a few CSS variables give them a completely different appearance.

Here's a small example of the CSS behind the theme, along with a preview of the result.

[Explore the Hotpink theme](https://bootstrap.dimme.nl/01a23724-ec7e-770b-b0de-4bd9fd47b8ae/settings)

```css
:root, :host {
  --bs-primary-base: #ff00ff;
  --bs-primary-bg: #ff00ff;
  --bs-primary-bg-subtle: light-dark(color-mix(in oklch, var(--bs-white) 80%, #ff00ff), color-mix(in oklch, var(--bs-black) 64%, #ff00ff));
  --bs-primary-bg-muted: light-dark(color-mix(in oklch, var(--bs-white) 60%, #ff00ff), color-mix(in oklch, var(--bs-black) 48%, #ff00ff));
  --bs-primary-border: light-dark(color-mix(in oklch, var(--bs-white) 40%, #ff00ff), color-mix(in oklch, var(--bs-black) 16%, #ff00ff));
  --bs-primary-fg: light-dark(color-mix(in oklch, var(--bs-black) 16%, #ff00ff), color-mix(in oklch, var(--bs-white) 20%, #ff00ff));
  --bs-primary-fg-emphasis: light-dark(color-mix(in oklch, var(--bs-black) 48%, #ff00ff), color-mix(in oklch, var(--bs-white) 40%, #ff00ff));
  --bs-primary-focus-ring: light-dark(color-mix(in oklch, #ff00ff 50%, var(--bs-bg-body)), color-mix(in oklch, #ff00ff 75%, var(--bs-bg-body)));
  --bs-primary-contrast: oklch(from #ff00ff clamp(0.2, (0.68 - l) * 1000, 1) 0 0);
  --bs-radius-3: 1rem;
  --bs-body-font-family: "Open Sans", system-ui, sans-serif;
  --bs-heading-font-family: "Fraunces", Georgia, serif;
  --bs-bg-1: light-dark(#ff00ff, var(--bs-gray-950));
  --bs-bg-body: light-dark(#fcd1ff, #1b041c);
  --bs-fg-body: light-dark(var(--bs-gray-900), #ff00ff);
}
```


## Beyond a Single Component

Changing a button is easy, but what happens when you apply those changes across an entire website? Dimme Bootstrap includes forms, cards, navigation, pricing tables, and other example pages so you can see how your choices work together.

It's a simple way to experiment with different styles and discover whether your design still works beyond a single component.

## Make It Your Own

There's no particular style to follow. Try different combinations, explore themes created by others, or start something completely new. Once you're happy with the result, you can take the generated CSS into your own project.

**Curious what you can create?** [Give Dimme Bootstrap a try](https://bootstrap.dimme.nl/) and make Bootstrap your own.