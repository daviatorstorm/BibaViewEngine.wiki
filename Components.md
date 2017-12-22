Components, by its meaning in BibaViewEngine is a combination of html template and back code called model. As we were righting out first component AppComponent you saw a model as AppComponent class and a template in AppComponent.html file. But that not all that BVE can do with template. It also can bind model value to a html just like this

```
using BibaViewEngine;

namespace YouAppNamespace
{
    public class AppComponent : Component
    {
        public string WelcomeText { get; set; } = "Welcome to brand first application with BibaViewEngine"; // added this prop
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
* `OnInit` - Fires after component instantiates and all required component props are set and before component compiles
* `OnCompileStart` - Fires before component compiles
* `OnCompileFinish` - Fires after component compiles

If you want to pass some data to client Component has `Scope` dynamic property. These data will be serialized to json and added to a response and can taken from within `ViewController` that is explained from one of the next steps [[Client Side|Client Side]]

# Passing values to nested component

Lets assume that you have component nested in component and you want to pass some data to it. In parent component  create property Value, create a `Nested` property in nested component with `[Input]` attribute and in the parent component template write the code below

```
<div>
   <nested nested="Value" />
</div>
```

> Be aware, `Value` and Nested properties must be the same type

# Best practice

As component is injected better to get all required services in constructor and in `OnInit` event do any db accesses and data modifications.

[[Next ->|Routing]]