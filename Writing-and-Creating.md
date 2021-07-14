create folders under the folder :file_folder: `docs`, each direct subfolder represents a theme (nested folder structures are allowed to manage a bunch of Markdown files), create Markdown files in these folders or subfolder and use Typora software to start writing.

each document with the `.md` suffix is an article, which is [compiled](https://github.com/Benbinbin/two-dishes-one-fish/wiki/Develop-And-Preview-(optional)) by the VuePress engine to produce a web page.

## Markdown Syntax
the following picture is a sample article with a Markdown document listing common syntax on the left and the corresponding post compiled on the right. For more information on markdown syntax refer to this article [Mastering Markdown](https://guides.github.com/features/mastering-markdown/).

:bulb: it also support [katex mathematical formulas](https://katex.org/docs/supported.html)

![markdown-post](https://user-images.githubusercontent.com/40909550/125154629-797ff780-e18d-11eb-8f8e-31a382e1ed9d.png)

:bulb: If add a local images to your article, it is recommended that you create a folder :file_folder: `images` in the same level as the current Markdown file to hold the image files, and then you can insert the image in that Markdown file by insert the relative path. For example, to insert an image `img1.png` into a Markdown file by typing the following script

```markdown
![image title](./images/img1.png) 
```

:bulb: you can use `<iframe>` tag to insert a video, and adjust the inline style parameter `width` and `aspect-ratio` to change the size of video.

the following code insert a Youtube [video](https://www.youtube.com/watch?v=Y50_RSWpWkA)

```html
<iframe
  style="width: 100%; aspect-ratio: 16/9;"
  src="https://www.youtube.com/embed/Y50_RSWpWkA?start=3403&end=3441&modestbranding=1&rel=0"
  allowfullscreen
  loading="lazy">
</iframe>
```

you can refer to the [documentation](https://developers.google.com/youtube/player_parameters) about YouTube embedded players and player parameters

* `start` parameter set the seconds when the player should start playing the video
* `end` parameter set the seconds when the player should stop playing the video
* `modestbranding` set parameter value to 1 to prevent the YouTube logo from displaying in the control bar
* `rel` set parameter value to 0, when stop playing the video the it will show the related videos from the same channel
* `allowfullscreen` parameter allow full screen mode to play the video
* `loading` set option value to `lazy` to [load the video resource when it need](https://en.wikipedia.org/wiki/Lazy_loading)

## Frontmatter
in addition to add content in the body of the Markdown file, some additional information can be added to the top of the file, called [YAML Frontmatter](https://yaml.org/), which is passed as a parameter to the VuePress control engine and control the compilor to compile the corresponding page.

some fields that can be set in Frontmatter (case sensitive, using Camel-Case):

* `show`: whether or not the current Markdown file will be a blog post. If its value is `true` it will be displayed in the **blog posts navigation page** and **notes navigation page**; if its value is `false` the article will not be displayed in the blog posts navigation page.
* `cover`: set the post cover image to be displayed on the corresponding post card on the blog posts navigation page (so the file Frontmatter field `show` needs to be set to `true`), remember to place the image file in a subfolder :file_folder: `images/covers` of the static resource folder :file_folder: `public`
* `collection`: set the series to which the post belongs
* `collectionOrder`: sets the sorting of the current article in the series it belongs to (so you need to set the article Frontmatter field `collection` first)
* `tags`: sets the tags of the file, its value is an array, each element starts with `-`
* `summary`: set the summary of the article, it will be displayed on the corresponding post card on the blog posts navigation page (so the article's Frontmatter field `show` needs to be set to `true`)

Frontmatter writing at the top of the Markdown file, wrapped in a pair of **three dashes**, is shown in the following example: 

* the Markdown file is a blog post
* the post cover image is `img1.png` (the file places in :file_folder: `public/images/covers`)
* the post belongs to the series `linear algebra` and is sorted as `5` in the series
* post tagged with `math` and `linear algebra`

```markdown
---
show: true
cover: img1.png
collection: linear algebra
collection: 5
summary: A summary of this article will show on navigator page
tags:
  - math
  - linear algebra
---

# heading 1
some markdown content
```

:bulb: in addition to set the fields mentioned above, the VuePress default theme also supports setting other Frontmatter fields, as described in the [official documentation](https://vuepress2.netlify.app/zh/reference/frontmatter.html#lang).

:warning: due to the higher priority of the fields set by Frontmatter, when the fields in Frontmatter (for the current post) match the fields in the VuePress configuration file :page_facing_up: `config.js` (for the whole page), the Frontmatter fields values will override the corresponding field values in `config.js` for the current article.
