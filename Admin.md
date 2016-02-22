# Just One?!

 #OnePageWonder serves a very specific purpose: **build one page scrolling web sites fast**.

That means that it is not going to become a multi-user system, at least not any time soon.  For those looking for a more robust user/groups type system with permissions and a bag of chips.. you will just have to wait for [#MeteorPress](http://demo.meteorpress.org)!

# First run(ish)

The first time that you run #OnePageWonder, it will automatically create a helpful home row but it will not create the administrative user.  When you visit the site after first launch (or any time there are no users found in the database), the authentication modal action button will read 'Create Admin' (unless you changed that string setting).

Enter a valid email address, and a password (it must have at least one special character), then click on 'Create Admin'.  It will create the user and log you in, so you can get right to work!

# Future Logins

You may simply login with the username 'admin' or use the email address that you provided above.

# Locked Out?

If you forget your password or some such, open an extra terminal window, change into the OPW dir and run ```meteor shell```.  Then enter the following:

> Meteor.users.remove({});

You will now have the 'Create Admin' button back so you can start over!

