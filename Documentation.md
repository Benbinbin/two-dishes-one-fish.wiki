![Two Dishes One Fish Logo](https://user-images.githubusercontent.com/40909550/123944690-f530b600-d9cf-11eb-83ca-fe3ac3b14244.png)

*"Two dishes one fish"* is a smart cuisine using different part of one fish to make two delicious dishes, inspired by it I want to build web site as a blog and a knowledge management system, with the same Markdown files system.

<iframe width="560" height="315" src="https://www.youtube.com/embed/cTJmWhbQ9Qg" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

I choose VuePress as the generator to compile the Markdown files to HTML files and deploy the static site to Github Page.

VuePress is so easy to use by the out-of-the-box default theme just [setting some configurations](https://v2.vuepress.vuejs.org/reference/default-theme/config.html). My major work is to optimise the experience of browser the website and post:

* the Markdown files can classify into tow types, it can be a blog post and a note at the same time, or just as a note.
  ![home-to-navigation](https://user-images.githubusercontent.com/40909550/124071674-4db88f80-da72-11eb-9652-74266004cc3e.png)
* add a blog posts navigation page, the blog post show as cards, user can browser the posts in three mode: cards grid mode, cards masonry mode, and posts list mode.
  ![blog-posts-navigation-page](https://user-images.githubusercontent.com/40909550/124071662-4a250880-da72-11eb-98cf-c92ccfac1ab6.png)
* add a notes navigation page, all Markdown files will be notes, the notes show in a grid layout as the same structure as they save in the files system, powering by [D3.js](https://d3js.org/), you can also browser the notes in a tree chart.
  ![notes-navigation-page](https://user-images.githubusercontent.com/40909550/124071680-4e512600-da72-11eb-9723-b211f0cb2bd3.png)
* support to add tags to Markdown file and filter the posts or notes in navigation page.
* follow the RWD, responsive web design, principle, you can browser the website in different screen size.

you can refer to the following steps to set up the website:

1. [Set Up Working Environment](https://github.com/Benbinbin/two-dishes-one-fish/wiki/Set-Up-Working-Environment)
2. [Project Structure](https://github.com/Benbinbin/two-dishes-one-fish/wiki/Project-Structure)
3. [Parameter Setting](https://github.com/Benbinbin/two-dishes-one-fish/wiki/Parameter-Setting)
4. [Writing and Creating](https://github.com/Benbinbin/two-dishes-one-fish/wiki/Writing-and-Creating)
5. [Develop And Preview (optional)](https://github.com/Benbinbin/two-dishes-one-fish/wiki/Develop-And-Preview-(optional))
6. [Version Control](https://github.com/Benbinbin/two-dishes-one-fish/wiki/Version-Control)
7. [Sync With Remote Repositories](https://github.com/Benbinbin/two-dishes-one-fish/wiki/Sync-With-Remote-Repositories)
8. [Deploy Site](https://github.com/Benbinbin/two-dishes-one-fish/wiki/Deploy-Site)