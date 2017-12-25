> If you came from [[Child Routing|Child Routing]] it will will be easy to understand how it works. If not - go back and return here.

So the code below will authorize your route to `/profile`

```
services.AddBibaViewEngine<AppComponent>(new Routes
{
    new BibaRoute { Path = "", Component = typeof(MainComponent) },
    new BibaRoute { Path = "profile", Component = typeof(ProfileComponent), Handler = context => {
        context.Succeed(context.Requirements.First()); // This will make authorization success
    }, Children = new Routes {
            new BibaRoute { Path = "view", Component = typeof(ViewProfileComponent) },
            new BibaRoute { Path = "edit", Component = typeof(EditProfileComponent) }
        }
    }
});
```

Lets assume that we are on main route localhost:1234/ and you trying to go to the /profile route. When request came to server first it will authorized by a `Handler` function and if your function allows it - result will be Ok if not - "401". With 401 code client side will stay on previous route.