Routing is the one of the main BVE components. It makes all hard work of component loading. So lets get started to understand what it takes.

> We continue to use project from previews steps.

For implement routing for your app we need to do next steps. First add some additional route. First create two new components called `AboutComponent` and `MainComponent` with templates

```
// AboutComponent.cs
using System.Collections.Generic;
using BibaViewEngine;
using BibaViewEngine.Compiler;
using BibaViewEngine.Interfaces;

namespace YouAppNamespace
{
    public class AboutComponent : Component
    {
        public AboutComponent (BibaCompiler bibaCompiler) : base(bibaCompiler)
        {
        }
    }
}
// AboutComponent.html
<h1>Hello from AboutComponent</h1>
```
and

```
// MainComponent .cs
using System.Collections.Generic;
using BibaViewEngine;
using BibaViewEngine.Compiler;
using BibaViewEngine.Interfaces;

namespace YouAppNamespace
{
    public class MainComponent : Component
    {
        public MainComponent (BibaCompiler bibaCompiler) : base(bibaCompiler)
        {
        }
    }
}
// MainComponent.html
<h1>Hello from MainComponent</h1>
```

Now we can create a simple routing in our application. In `Startup.cs` change some line of code

```
...
var routes = new Routes
{ 
    new BibaRoute { Path = "", Component = typeof(MainComponent) },
    new BibaRoute { Path = "about", Component = typeof(AboutComponent) }
};
services.AddBibaViewEngine<AppComponent>(routes);

...
```