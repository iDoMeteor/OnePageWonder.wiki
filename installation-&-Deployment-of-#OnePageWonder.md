# Get the Source
First step, acquire the source using one of the three methods below (I am working on a curl|sh installer).

## Git It
* $ git clone git@github.com:iDoMeteor/OnePageWonder.git
* $ cd OnePageWonder && meteor

## Tarball (two options!)
* http://install.idometeor.com/onepagewonder.tar.gz
* http://install.idometeor.com/onepagewonder-with-data.tar.gz

## Zipper
* http://install.idometeor.com/onepagewonder.zip
* http://install.idometeor.com/onepagewonder-with-data.zip

# CD & Run Meteor!
* Change into the OnePageWonder directory (you will need to untar/unzip the file first if you chose that method).
* Browse to http://localhost:3000 (unless launched with --port xxxx or deployed remotely)

That's all there is to it, at least for testing & playing purposes.

# Deployment

To deploy #OnePageWonder to a server, there is nothing special to do really.  However, you should really edit one of the settings files to your liking and use it during your deployment like so:

meteor deploy --settings settings-production.json yourdomain.com