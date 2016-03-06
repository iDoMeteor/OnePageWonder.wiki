# #OnePageWonder Base Package

When you install idometeor:onepagewonder, you are really just installing a wrapper for the packages outlined below.  I will tell you a bit about each, what it does and why it's in there.

**Note**: I try to keep my dependencies as low as possible, and as I factor out some more code, a couple of these may be dropped..but a couple may also be added. :)

# Meteor Development Group packages
<dl>
<dt>
accounts-password
</dt>
<dd>
Let's you login with a password.  You could add other accounts-* login types and they will probably work just fine.
</dd>
<dt>
accounts-ui
</dt>
<dd>
User interface elements for logging in.  I prefer accounts-* over useraccounts.  Since it is core Meteor, it should always just work.
</dd>
<dt>
audit-argument-checks
</dt>
<dd>
I'm not a big fan of check, but there is no doubt that Meteor.methods should use it and this makes sure I don't forget.
</dd>
<dt>
blaze-html-templates
</dt>
<dd>
I prefer Blaze because I like core Meteor.  At some point in the future I may open it up to Angular & React, but probably not for quite a while.
</dd>
<dt>
browser-policy
</dt>
<dd>
 #OnePageWonder is intended to provide security by default, and the scaffold provides a nice starting point for your browser policy configuration.  This is technically not required, so I may remove it from the wrapper package and move it into the scaffold.
</dd>
<dt>
check
</dt>
<dd>
I prefer validating every parameter so that I can provide precise feedback to the logger (both for debugging and accountability), but as mentioned above.. I do check Meteor.methods parameters.
</dd>
<dt>
ecmascript
</dt>
<dd>
Pretty obvious, we need this.
</dd>
<dt>
email
</dt>
<dd>
Used to send admin notifications.
</dd>
<dt>
jquery
</dt>
<dd>
Ditto.
</dd>
<dt>
meteor-base
</dt>
<dd>
Obviously need this one, too.
</dd>
<dt>
mongo
</dt>
<dd>
Of course we need Mongo!
</dd>
<dt>
session
</dt>
<dd>
State tracking in #OnePageWonder is done using sessions, so therefore we must have the package.
</dd>
<dt>
standard-minifiers
</dt>
<dd>
Using this package in Meteor 1.2 makes more logical sense for customizing web sites.
</dd>
<dt>
tracker
</dt>
<dd>
Provides reactivity, of course.
</dd>
</dl>

# Third party packages
<dl>
<dt>
astronomerio:core@0.2.19
</dt>
<dd>
Used to provide an interface to your analytics engine of choice.  Not technically required, I will move this to the scaffold and out of requirements soon.
</dd>
<dt>
fortawesome:fontawesome@4.5.0
</dt>
<dd>
The default #OnePageWonder install relies heavily on Font Awesome icons.  At some point in the future I hope to make this configurable.
</dd>
<dt>
meteorhacks:fast-render@2.12.0
</dt>
<dd>
I want #OnePageWonder to serve up viewable page to users faster than humanly possible, and this is a big part of how that happens.
</dd>
<dt>
meteorhacks:ssr@2.2.0
</dt>
<dd>
Used for rendering emails on the server as well as installing the default home row.
</dd>
<dt>
mizzao:jquery-ui@1.11.4
</dt>
<dd>
Currently, #OnePageWonder is kind of light on the animations, but quite soon I will hook into this package quite heavily to provide a default animation set.
</dd>
<dt>
rubaxa:sortable@1.3.0
</dt>
<dd>
Used for enabling drag-to-sort rows in the section editor.  I do not use the sort of broken template helper, rather I coded in a custom solution.  I hope to provide some pull requests to @SortableJS/meteor soon.
</dd>
<dt>
twbs:bootstrap@3.3.6
</dt>
<dd>
WHile converting to a package based system, I ditched a manually installed Bootstrap to the official package.  The result is that we don't need the Less compiler package, but we lose out on using Less based Bootstrap styles.  You can, of course, still do so yourself.  But for the default install, I figured it best to provide the default Bootstrap theme that can be over-ridden by simply dropping in CSS files.
</dd>
</dl>

# #OnePageWonder Packages
<dl>
<dt>
idometeor:opw-core@0.0.1
</dt>
<dd>
Provides core library functions, collections, publications, methods & system defaults.
</dd>
<dt>
idometeor:opw-head-injector@0.0.1
</dt>
<dd>
Reads the meta data configuration object and injects it into the HTML ahead of the Meteor scripts, providing a nicely formatted and informative presentation for any human looking at the page source.
</dd>
<dt>
idometeor:opw-front-end@0.0.1
</dt>
<dd>
Provides core OPW templates, events and CSS.
</dd>
<dt>
idometeor:opw-navigation@0.0.1
</dt>
<dd>
Contains navigation related features which generate the header navigation.
</dd>
<dt>
idometeor:opw-scroll-indicator@0.0.1
</dt>
<dd>
Provides the intelligent scroll indicator.
</dd>
<dt>
idometeor:opw-admin@0.0.1
</dt>
<dd>
Provides the extensible #OnePageWonder administrative panel.  Currently contains all administrative features but I am about to factor them out into their own packages.
</dd>
</dl>

# Packages by @iDoMeteor
<dl>
<dt>
idometeor:contact-system@0.0.1
</dt>
<dd>
The #OnePageWonder dual-mode contact system.  It is currently intrinsically linked to #onePageWonder, but will soon be a stand-alone and non-required package provided in the scaffold.
</dd>
<dt>
idometeor:ddp-connection-log@0.0.1
</dt>
<dd>
Not technically required, but it provides user IP addresses, which is used extensively in logging.
</dd>
<dt>
idometeor:wonderbar@0.0.1
</dt>
<dd>
Provides the [[#WonderBar|#WonderBar]] toolbar button set for use when editing content areas.  Not required, may move to scaffold.
</dd>
</dl>
