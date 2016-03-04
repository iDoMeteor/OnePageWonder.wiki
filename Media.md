# Handy Shortcuts

While in the content editor, if you click on the play button icon in [[#WonderBar|#WonderBar]] it will change to the media sub-menu.  Using these icons, you can quickly insert some boilerplate HTML for adding inline audio and image files, blocks of code and YouTube embeds.

# Audio & Images

 #OnePageWonder does not manage media directly.  It may, at some point in the future... I haven't really decided yet.  I definitely don't want to add another 12 required packages to do so.  I personally prefer to manage these resources using scp and a LAMP based asset server.

Honestly if you are paying for server space /and/ Mongo space separately, than I daresay you probably have more disk space to waste on the former than the latter.

## Where to Put

You simply need to provide a valid src attribute for both images and audio files.  These can point to any external resource (you may need to add the server to your [[security configuration|security]]), or to a relative internal resource in public/ or a child directory of public.

## How

To add an **internal** resource, simply put your file anywhere inside your app or site's public/ folder.  For the src attribute, provide a relative link to the resource.  The public/ folder is the root folder of your app/site to the outside world.  So public/x.png would be /x.png when linked via the src attribute.

There is nothing special about using an **external** resource, aside from the aforementioned [[security considerations|security]].

# Code Blocks

Code blocks may not insert file based resources into your content, but structurally it is most similar to the media features.  Click the </> icon and it will insert a quick code tag for you to customize.

# Video

Clicking the video camera icon in the #WonderBar adds two different YouTube embed blocks in one shot (I may separate them in the future).  One for **4x3** and one for **16x9**.  Simply remove the one you do not wish to use and paste your video's URL in place of the XXXs.  Save the row and you're good to go!