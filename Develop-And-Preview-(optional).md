after [setting up the parameters](https://github.com/Benbinbin/two-dishes-one-fish/wiki/Parameter-Setting), or finish  writing some Markdown files, **it is recommended to preview the generated website** by starting the local server, before 
 [pushing the code to the remote Github repository](https://github.com/Benbinbin/two-dishes-one-fish/wiki/Synchronisation-With-Remote-Repositories). the successful local compilation can improve the success rate of the deployment.

after the compilation is complete, the browser will automatically open to load the generated web pages, allowing real-time development debugging. 

entering the following command in the terminal to start the local server:

```shell
npm run docs:dev
```

:bulb: if the page does not open automatically, you can hold down the `Ctrl` key and click on any of the URLs in the terminal output to preview the page using the system's default browser; you can also copy one of the links and type it into your browser's address bar to access it

![terminal](https://user-images.githubusercontent.com/40909550/123944974-404ac900-d9d0-11eb-85a0-304d0eedb635.png)

if you need to stop the local server, click on the terminal panel to activate it in order to response your input, then press the shortcut key `Ctrl+C` and the terminal will bring up the "Terminate Batch Operation" prompt, press `y` and then press `Enter` to confirm

![shut down server](https://user-images.githubusercontent.com/40909550/123944972-3fb23280-d9d0-11eb-8ec8-63666b2856eb.png)

:bulb: if the terminal doesn't show any error, but the browser preview does not work, try stopping the local server and then **restart** the server.