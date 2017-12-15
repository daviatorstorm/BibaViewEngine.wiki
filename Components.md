Components, by its meaning in BibaViewEngine is a combination of html template and back code called model. As we were righting out first component AppComponent you saw a model as AppComponent class and a template in AppComponent.html file. But that not all that BVE can do with template. It also can bind model value to a html just like this

```
using System.Collections.Generic;
using BibaViewEngine;
using BibaViewEngine.Compiler;
using BibaViewEngine.Interfaces;

namespace YouAppNamespace
{
    public class AppComponent : Component
    {
        public string WelcomeText { get; set; } = "Welcome to brand first application with BibaViewEngine"; // added this prop

        public AppComponent(BibaCompiler bibaCompiler) : base(bibaCompiler)
        {
        }
    }
}
```

and bind it to html template

```
<h1>([WelcomeText])</h1>
```

> Warning! Property names are case sensitive on the template. Wrong prop name will cause an error

Although, base Component class has an events before and after compile, and every component is injected to a AspNetCore base DI system.

Events:
* `OnCompileStart` - Start before component compiles
* `OnCompileFinish` - Start after component compiles

If you want to pass some data to client Component has `Scope` dynamic property. These data will be serialized to json and added to a response and can taken from within `ViewController` that is explained from one of the next steps [[Client Side|Client Side]]

[[Next ->|Routing]]