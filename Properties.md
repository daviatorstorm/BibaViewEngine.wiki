You can configure engine to your desire it behaves

Properties
* `IndexHtml` - (default "wwwroot/index.html") - where main html file locates
* `ComponentsRoot` - (default "Client") - where all components with templates locates

You can configure this next way

In `Startup.cs` file

```
services.AddBibaViewEngine<AppComponent>(props: opts => {
    opts.IndexHtml = "Html/index.html";
    opts.ComponentsRoot = "Components";
});
```

On the first request server will resolve `index.html` from `Html` folder of the root directory. Then on compilation every component will be resolved from `Components` folder.