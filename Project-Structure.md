Once finish the [above steps](https://github.com/Benbinbin/two-dishes-one-fish/wiki/Set-Up-Working-Environment) you can see a project structure as follow:

* :file_folder: `two-dishes-one-fish`: the project root folder (you can rename it), containing configuration files, and a folder :file_folder: `docs`
* :file_folder: `docs`: the Markdown files in this folder (with the file extension `.md`) are automatically compiled into HTML files, as shown the folders :file_folder: `folder1` and :file_folder: `folder2` marked in the picture, which hold sample articles
* :file_folder: `.vuepress`: this folder is in :file_folder: `docs`, but instead of holding writing articles, it holds VuePress related configuration files
* :file_folder: `public`: This folder is in :file_folder: `.vuepress` and is used to store some static resources
  * the `avatar.png` image is used in the navbar and footer 
  * `favicon.ico` is used in the browser tab bar 
  * background images for each card on the home page are stored in a subfolder :file_folder: `images/home`
  * the images for some of the article cards on the blog posts navigation page are stored in the subfolder :file_folder: `images/covers`.
  * icons which are used in the website (e.g. some social media icons at page footer) are stored in the subfolder :file_folder: `images/icons

![project structure](https://user-images.githubusercontent.com/40909550/124071684-4f825300-da72-11eb-8e2b-413913157954.png)

generally you just need to modify the document :page_facing_up: `config.js` once, and then writing article by creating Markdown files daily in the folder :file_folder: `docs`:

* :page_facing_up: `config.js`: a document in the folder :file_folder: `.vuepress`, which is used to configure most of the site's parameters
* :file_folder: `folder1` and :file_folder: `folder2`: under the folder :file_folder: `docs` hold example articles, you can created other folders, and also allows to create nesting folder structures, the Markdown files in these folders are blog articles or notes, they will be compiled to HTML files.

:bulb: if you want to add background images for the theme cards in homepage, as well as some images for posts in the blog posts navigation page, or add social media icons at the page footer, remember to place these images or icons file  in the appropriate subfolders of the :file_folder: `public`.