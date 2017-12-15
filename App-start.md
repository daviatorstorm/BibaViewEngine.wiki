First add BibaViewEngine from nuget

In `ConfigureServices` method `Startup.cs` file add `.AddBibaViewEngine<AppComponent>()`. The AppComponent is an entry component for our application. We will add it a bit later.

Now, add the middleware for engine in `Configure` method `.UseBibaViewEngine()`.

Lets create our first component.

Create a directory in root of your project called `Client` and add a class `AppComponent.cs` with text code

```
using System.Collections.Generic;
using BibaViewEngine;
using BibaViewEngine.Compiler;
using BibaViewEngine.Interfaces;

namespace YouAppNamespace
{
    public class AppComponent : Component
    {
        public AppComponent(BibaCompiler bibaCompiler) : base(bibaCompiler)
        {
        }
    }
}
```
Our component must be inherited from Component class.

Now we must add a html template for this component and template file must be the same name as component class. Go ahead and add `AppComponent.html` in the same location as class with code

```
<h1>Hello World!!!</h1>
```
This is that simple as is :) But its not the for application start.

Add a StaticFiles support for your application. In `Configure` method add `.UseStaticFiles()`

Now we can add `index.html` file. Go ahead and add it to `wwwroot` folder with code

```
<html>
<body>
    <app></app>
    
    <script>Biba.Start('app')</script>
</body>
</html>
```

Here `Biba.Start('app')` is required because it starts an engine by making request to server that responds with compiled entry component AppComponent then pastes it to `<app></app>`.

[[Next ->|Components]]
