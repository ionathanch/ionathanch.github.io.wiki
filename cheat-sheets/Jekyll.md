## Posts

Front matter:

```yaml
---
layout: post
title: "Post Template"
long_title: "This shows up only in the full post"
tab_title: "This shows up in the browser table title"
excerpt_separator: "<!--more-->"
katex: true
comments: false
tags:
  - post
categories:
  - templates
---
```

This part will be displayed on the blog page.

```html
<!--more-->
```

This part will be shown in the full post.

Including an image:

```html
{% raw %}
{% include image.html
           img="assets/images/image.png"
           title="title"
           caption="caption"
           url="https://ionathan.ch" %}
{% endraw %}
```

Linking to another post:

```markdown
[part 2]({{ site.baseurl }}{ % post_url yyyy-mm-dd-part-1 % })
```

Using LaTeX with `kramdown-math-katex`:

```latex
$$\displaystyle \int_{\partial \Omega} \omega = \int_{\Omega} d\omega$$
```

## Pages

Front matter:

```yaml
---
layout: page
title: "Page Template"
long_title: "Page Template with Longer Title"
tab_title: Page Template Title in Browser Tab"
sidebar_link: true
---
```