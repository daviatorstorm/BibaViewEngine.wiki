As the application grows more and more feature needed. As well as `Child Routing`. For example, you want to scale profile route. You need profile to have some CRUD operations. Your route tree will look like

/profile
|-view
|-edit

Consider a code in `Startup.cs` 

```
services.AddBibaViewEngine<AppComponent>(new Routes
{
    new BibaRoute { Path = "profile", Component = typeof(ProfileComponent), Handler = Children = new Routes {
            new BibaRoute { Path = "view", Component = typeof(ViewProfileComponent) },
            new BibaRoute { Path = "edit", Component = typeof(EditProfileComponent) }
        }
    }
});
```

