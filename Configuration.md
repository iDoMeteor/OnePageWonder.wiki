# Configuration Load Order

Currently, the configuration system is not quite complete.  However, it does work quite well using 2 & 3 from below!  

1. **Persistent & Preferred**: Read from database (this is not currently implemented)
2. **Run-Time Settings**: Meteor settings
3. **Static Defaults**: opw/lib/config.js

Values will be loaded from the first place it finds one.  Only values defined in the config.js file are valid, all others will be ignored.

Next release will feature the real-time configuration editor.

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

There are a ton!  Several are not yet implemented, the best way to know what's up is to read the actual config.js comments.  However, I will also detail them below in perhaps a more reader-friendly manner.

