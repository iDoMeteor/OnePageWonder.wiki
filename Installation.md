Scaffold Install

    $ git clone git@github.com:iDoMeteor/OnePageWonder.git
    $ cd OnePageWonder
    $ cp settings-default.json settings.json
    $ meteor --settings settings.json

Meteor Package Install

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

