# Configuration Load Order

Currently, the configuration system is not quite complete.  However, it does work quite well using 2 & 3 from below!  

1. **Persistent & Preferred**: Read from database (this is not currently implemented)
2. **Run-Time Settings**: Meteor settings
3. **Static Defaults**: opw/lib/config.js

Values will be loaded from the first place it finds one.  Only values defined in the config.js file are valid, all others will be ignored.

Next release will feature the real-time configuration editor.

# Secure by Default

 #OnePageWonder uses strict access control origins and browser policies.  Read the [basic security](/security) section for details.

# Debug by Default

The difference between defaults.js & settings-default.json is that **debug** and **client-side console messages** are **disabled** in the settings file, so if you wish to eliminate the console noise, launch with ```meteor --settings settings-default.json```.

This is sort of an indicator that you should probably be launching with --settings. :>

# Setting Configuration Values

Copy settings-default.json to settings-yoursitename.json and carefully edit the values as you wish and then launch Meteor using --settings.

>$ meteor --settings settings-yoursitename.json

If you edit the settings file, I highly suggest that you lint it afterwards with **jsonlint**.

# Changing Defaults

I do not recommend changing the config.js file.  Instead, you should edit the settings file as recommended above.

# Values and Their Effects

There are a ton!  Several are not yet implemented, the best way to know what's up is to read the actual config.js comments.  However, I will also detail them below by section.

## CORS Access Control Origin

This sets the list of sites allowed to do trixy XSS stuff (ie; letting Meteor talk to itself).  If you deploy this anywhere but localhost or an x.meteor.com address, you will need to add it into this comma separated list.

## Bootstrap

The Twitter Bootstrap options control the default behavior of the alerts and carousels.  They can be overridden when called.  The default duration an alert will stay on screen is 7 seconds and the background color will be assigned the Bootstrap 'info' context.  The carousel defaults to 6 seconds between slide changes.

## Contact

This sets a variety of strings used by the contact system.  The most important to change are the **from** and **recips** properties.  This will ensure that emails sent from your #OnePageWonder install will look like they are coming from you, or being sent to you, as appropriate.

* **from** should be a single valid email address
* **recips** should be a single comma separated string of valid email addresses

## Log

This controls the fairly sophisticated #OnePageWonder logging system.

* **clientSideConsoleLogs** determines whether or not OPW will send any console messages to the client.  It does not affect start up messages
* **debug** will output tons of useful data to the console (only on server if above is false) which essentially tracks the state of OPW as it changes
* **logLogs** will log all but debug messages to the opwLogs collection, I have not had a chance to study the performance implications of this under load

## Footer

The footer section of #OnePageWonder is quite configurable, as you will see below.

* **fixed** determines whether or not the footer remains on screen while a user scrolls the content area, or only appears when a user has scrolled to the end of the page
* **show** determines whether or not the footer is shown at all (note: if you have more than one section and the footer is not showing and the scroll indicator is set to display in the footer, you may as well disable the scroll indicator)
* **fluid** adds the 'container-fluid' class to the footer section tag when set to true, otherwise it will just get the standard 'container' class

## Google

Native Google Analytics support has temporarily been removed because it became buggy while I was on hiatus.

* **account** is your full user agent indentifier (UA-XXXXXX-XX)
* **cookie** fields allow you to customize your cookie, it is auto-configured by default
* **debug** will load and use analytics-debug.js from Google rather than just analytics.js
* **debugTrace** will do the same, and also output an insane amount of debugging info
* **enable** is pretty self-explanatory
* **sendLogEvents** will send relevant events passing through OPW.log to your GA
* **trackInPage** is not yet integrated
* **trackInterests** is also not yet integrated

## Images

These properties currently just tell OPW where to find the main site logo & the OPW footer logo.  All images need to live somewhere in public/.

* **logoAbs** is the absolute URI for your site's full-sized logo image, which you should typically copy over top of public/logo.png, but you can put it anywhere you like.. as long as it's in public/*
* **logoRel** is where the image from above lives, relative to public/
* **logoNavigationAbs** used by the navigation system (ie; home link), with default layout & CSS it should be 24px high
* **logoNavigationRel** same as above, but relative to public/

## Kadira

If you want to use Kadira to profile your OPW install, it's all set to go!  Just add your key & secret, set enable to true and let'er rip!

## Layout

Currently, only the 'fluid' option has any effect.  It determines whether each section gets a Bootstrap 'container' or 'container-fluid' class.

When Bootstrap 4, Materialize & Polymer support are added, you will be able to select which one you prefer to use here.

## Linter

The OPW global interface provides a bootlint() method which is only run if you enter OPW.bootlint() in the browser console.  It will download the latest Twitter Bootstrap linter directly from them and run it against your site, appending the results to the bottom of the page.  It's pretty awesome.

* **requireLogin** set to true will only allow the administrator to run this, while setting it to false will allow any anonymous user to do so (basically just for me to show off, lol)

## Meta

OPW, being the robust CMS that it is, provides an extensive set of meta tag properties.  You will want to modify anything title/description/keyword/image oriented, but the rest you can probably leave alone.  There are several duplicate title/description/etc fields because we are setting tags for Facebook, Twitter, etc.  Anything you don't customize will show OPW defaults when shared, so you should definitely deal with them.  Kind of a PIA, but better than not having them!

These tags will be injected into your HTML before all the Meteor garbly gook, nicely separated by newlines for prying eyes.

## Navigation


## Numerics

## Prefix

## Rollbar

## Title

## Social

## Strings

## Toggles

## WonderBar

