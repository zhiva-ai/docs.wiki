### TLDR

1. Create new `.md` file inside `./content/pages` (if you intend to include additional files, like images, create a directory and then put `.md` file in that directory).
1. `.md` file requires some attributes and the basic structure looks like:
<pre>
---
title: "Page Title"
date: "2021-12-10T23:19:51.246Z"
docVersion: 1.x
category: authentication
isTop: true
---

Page Content
</pre>
3. Adjust `version` property to match all Docs which should include the page
4. Select the `category` from one of the available categories (list is in `./siteConfig.js`, `categories` attribute), use `key` property from category for `category` field in `.md` file.
5. Fill content below second `---`


### Additional info

When setting the `version` please use [Semantic Versioning](https://semver.org/) range to specify the version. You can use `x` character to handle whole range of versions. Examples:
- `1.0.0` - displays page only in version `1.0.0`
- `1.x` - displays page in every version that starts with `1.`
- `x` - displays page in every version of every Doc (quite dangerous)


#### Adding images

If you want to include files like an image, put it into the same directory as `.md` file and link to it in the markdown like <pre>\!\[Alt text\]\(./image.png\)</pre>

#### Selecting category

Categories are stored in `./siteConfig.js` and defined app-wide. You can select only one category by using its `key` property. Put that property into `category` attribute in the markdown file.


#### LATEX support

You can use LATEX syntax by just putting it between `$` tags like: <pre>$x^2$</pre>. If your latex is multiline or has to be displayed as a new paragraph use double `$$` tag, like: <pre>$$
x^2
$$</pre>