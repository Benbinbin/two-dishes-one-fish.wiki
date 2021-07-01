the project already has a built-in [deployment script `.github/workflows/docs.yml`](https://vuepress2.netlify.app/zh/guide/deployment.html#github-pages), which will automatically execute whenever local project code is synced to a remote repository. 

Whenever local project code is synced to a remote repository, Github listens for changes to the repository and automatically executes the deploy script, compiling the Markdown files into a static web pages and deploying the pages to the repository's branch `gh-pages`.

Simply go to the Github Pages settings page of your repository and specify the data source for the site as branch `gh-pages`.

![Github Page](https://user-images.githubusercontent.com/40909550/123944941-3923bb00-d9d0-11eb-9f0c-57d2e2392870.png)

:bulb: after specifying the site data source for the first time, you may have to wait a short time for the `This is the Github Page` box (in the above picture) to turn green before the page is successfully viewed.

:bulb: each time you [sync your local project code to a Github remote repository] (https://github.com/Benbinbin/two-dishes-one-fish/wiki/Sync-With-Remote-Repositories), you will have to wait for Github Action to execute the deployment script before you can view the new pages, which can be viewed in the `Actions` tab of the repository home page. If the deployment is successful but the pages don't change, you can press `Shift + Ctrl + R` or `Shift + F5` to clear the site cache and force to refresh.

![Github Action](https://user-images.githubusercontent.com/40909550/123944937-37f28e00-d9d0-11eb-8f8d-dfafe80a101c.png)

:bulb: VuePress provides more deployment options, please refer to the [official documentation](https://vuepress2.netlify.app/zh/guide/deployment.html).