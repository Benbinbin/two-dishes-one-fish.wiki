the project already has a built-in [deployment script `.github/workflows/docs.yml`](https://vuepress2.netlify.app/zh/guide/deployment.html#github-pages), which will automatically execute whenever local project code is synced to a remote repository. 

Whenever local project code is synced to a remote repository, Github listens for changes to the repository and automatically executes the deploy script, compiling the Markdown files into a static web pages and deploying the pages to the repository's branch `gh-pages`.

Simply go to the Github Pages settings page of your repository and specify the data source for the site as branch `gh-pages`.

![Github Page](https://user-images.githubusercontent.com/40909550/124071671-4c876280-da72-11eb-996a-950db6ddce7b.png)

:bulb: after specifying the site data source for the first time, you may have to wait a short time for the `This is the Github Page` box (in the above picture) to turn green before the page is successfully viewed.

:bulb: each time you [sync your local project code to a Github remote repository] (https://github.com/Benbinbin/two-dishes-one-fish/wiki/Sync-With-Remote-Repositories), you will have to wait for Github Action to execute the deployment script before you can view the new pages, which can be viewed in the `Actions` tab of the repository home page. If the deployment is successful but the pages don't change, you can press `Shift + Ctrl + R` or `Shift + F5` to clear the site cache and force to refresh.

![Github Action](https://user-images.githubusercontent.com/40909550/124071667-4beecc00-da72-11eb-86e7-f0a2f85fad53.png)

:bulb: VuePress provides more deployment options, please refer to the [official documentation](https://vuepress2.netlify.app/zh/guide/deployment.html).