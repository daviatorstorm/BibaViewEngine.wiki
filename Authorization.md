services.AddBibaViewEngine<AppComponent>(new Routes
{
    new BibaRoute { Path = "", Component = typeof(MainComponent) },
    new BibaRoute { Path = "profile", Component = typeof(ProfileComponent), Handler = context => {
        //if (Some auth specs true) {
            context.Succeed(context.Requirements.First());
        //}
    }, Children = new Routes {
            new BibaRoute { Path = "view", Component = typeof(ViewProfileComponent) },
            new BibaRoute { Path = "edit", Component = typeof(EditProfileComponent) }
        }
    }
});