As the application grows more and more feature needed. As well as `Child Routing`. For example, you want to scale profile route. You need profile to have some CRUD operations. Your route tree will look like

<pre>
/profile
|-view
|-edit
</pre>
Consider a code in `Startup.cs` 

```
services.AddBibaViewEngine<AppComponent>(new Routes
{
    new BibaRoute { Path = "", Component = typeof(MainComponent) },
    new BibaRoute { Path = "profile", Component = typeof(ProfileComponent), Children = new Routes {
            new BibaRoute { Path = "view", Component = typeof(ViewProfileComponent) },
            new BibaRoute { Path = "edit", Component = typeof(EditProfileComponent) }
        }
    }
});
```
In the `ProfileComponent` template you must have a another `<div router-container></div>`. This container will be for child routes. And inside of `ProfileComponent` template you can create some `router-path`s without `/` on the start. It will be treated as child route. Also, if you want only authenticated users to access that routes look at the [[Authorization|Authorization]] doc for more information.