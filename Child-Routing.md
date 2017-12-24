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
Lets assume that we are on main route `localhost:1234/` and you trying to go to the `/profile` route. When request came to server first it will authorized by a `Handler` function and if your function allows it - result will be `Ok` if not - "401". With `401` code client side will stay on previous route.