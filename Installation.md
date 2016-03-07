# It's Meteor!

You should already have [Meteor](http://meteor.com) installed of course!  It's easy peasy and does not require any special admin privledges or make any serious changes to your computer like most programs.

To install on linux, simply ``curl https://install.meteor.com/ | sh```.

# Scaffold Install

    $ git clone git@github.com:iDoMeteor/OnePageWonder.git
    $ cd OnePageWonder
    $ cp settings-default.json settings.json
    $ meteor --settings settings.json

This saves you from having to ```meteor create``` and remove some files.  It also sets up some nice .dotfiles and a structure which you might use to quickly customize some CSS, add event handlers, etc.

The scaffold is meant to provide a quick point of reference for starting your new app or web site.  Read the [[using the scaffold page|scaffold]] for quick tips on customizing it.  You can use #OnePageWonder as a base for any sort of app quite easily!

# Meteor Package Install

    $ meteor create OnePageWonder
    $ cd OnePageWonder
    $ rm OnePageWonder.* # Or don't :D
    $ meteor add idometeor:onepagewonder
    $ cp settings-default.json settings.json
    $ meteor --settings settings.json

Then browse to http://localhost:3000 (unless launched with --port xxxx or deployed remotely)

> Not using the settings file will run w/package configured defaults.  The only
> difference between the defaults & settings-default.json is that debug &
> client-side console messages are disabled in the settings-default.json file.

