# rzy0901.github.io
+ This is my Personal Page based on [even](https://github.com/olOwOlo/hugo-theme-even).

+ Compared with orignal [even](https://github.com/olOwOlo/hugo-theme-even), my theme added functions:

  1. Dark/Light mode.
  2. Solve Mathjax bug (quite important for latex users).
  3. Add "print the page as pdf" option (just enter a blog post, right click and select "print..." to have a try).
  4. Upgrade fancybox gallery to 5.0 for the aim of dark mode compatibility.
  5. Some other tiny changes such as excluding some posts from archives...

  I don't make a pull request to the original [even](https://github.com/olOwOlo/hugo-theme-even) since the owner seems to be disappeared. And my codes are a little messy that I do not have time to distinguish them into several independent commits.

+ Usage: take a look at blog post: <https://rzy0901.github.io/post/usage/>.

## Translated posts

Use one slug for each article. For example, add `content/post/new-map.en.md`, `new-map.zh-cn.md` and `new-map.zh-tw.md` in the same directory. Use the same date and translate the title, description and body. English stays at `/post/new-map/`. The other versions use the prefixes `/zh-cn/` and `/zh-tw/`. The article and archive link only to existing translations. Older posts without a language suffix keep their original URLs.

For a major Embers of Han update, copy the three `embers-of-han.*.md` files to a new slug and keep these fields in each translation, changing the version to the release covered.

```yaml
tags: ["embers-of-han"]
version: "1.6.24"
```

The game links to `/tags/embers-of-han/` and its two translations. These indexes list tagged posts by date and show their version and description. Keep the three index introductions under `content/tags/embers-of-han/`.

Embed a Bilibili video with `{{< bilibili "BV15QC1z7EeC" 1 "Gameplay highlights" >}}`. The second argument selects the part. Translate the caption in each post.



