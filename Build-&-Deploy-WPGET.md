# Build WpGet

Build process is integrated with Circle CI. Circle CI script install a docker container and run the build script. This do the following:
* install node (missing in php image)
* run node to execute a build using prod environment. This will create /web/ui folder, with compiled angular application
* unuseful folder are deleted to deliver only the necessary
* install.lock is deleted if present (it shouldn't be committed)
* setup.json in bundle already contains installed=false flag that run application in install mode at first time
* settings.php used in development already should contains value compatible with setup ( many settings have to be fixed during setup)

