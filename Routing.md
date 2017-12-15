Routing is the one of the main BVE components. It makes all hard work of component loading. So lets get started to understand what it takes.

> We continue to use project from previews steps.

For implement routing for your app we need to do next steps. First add some additional route. But before create two new components called `AboutComponent` and `MainComponent` with templates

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
Next, add some code to `AppComponent.html`

```
<h1>([WelcomeText])</h1>
<a router-path="">Main</a>
<a router-path="about">About</a>
<div router-container></div>
```

Everything is done. Now you can route between "/" and "/about".

> Advanced feature like "Child Routing" is [[here|Child Routing]]

[[Next ->|Client Side]]