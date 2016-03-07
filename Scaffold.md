# Using The #OnePageWonder Scaffold Template

The repository containing this wiki is, in fact, the #OnePageWonder scaffold.  It is not the OPW source code, which is distributed amongst a variety of packages.

## Make It Unique

When you clone the scaffold, it would make sense to rm -r the .git from inside the OnePageWonder directory that it clones into.  It would also make sense to rename the OnePageWonder directory after the name of your application or site.

You would then, from inside that directory, want to run a ```git init``` on it, ```git add -A .``` and ```git commit -m "Initialized new project repo"```.  

Now you are all set to keep a revisioned history of your project.  Since the scaffold just provides a loose set of boilerplate and defaults, you would not want to over-write that with updates to my scaffold repository, and any said updates would probably be irrelevant to your project at that point.

## Security Policies

The scaffold system includes a fairly strict set of [browser policies](https://github.com/meteor/meteor/tree/devel/packages/browser-policy).  You should read the [[security page|security]] to avoid any potential CORS headaches if you use something other than localhost or *.meteor.com.

# Architecture



# Custom Styles



# Custom Events



# Custom Templates



