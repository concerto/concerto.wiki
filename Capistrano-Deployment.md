Capistrano can be used to deploy Concerto.  It can deploy the latest officially released [tagged] version (beta or stable) or the bleeding-edge development version of Concerto (considered unstable).  It can also deploy to sub-uri's (a sub-directory on the web server).

It will not set your server up to be capable of running the Concerto application (because it does not install any web, database, application server software, nor does it install ruby-- your servers must be already set up).

There are two common scenarios where you might want to use a capistrano deployment: 
* You've got a Concerto installation up and running based on the vm image download and you want to update it to the latest release or the current development release (to get a bug fix before the next release rolls out), or
* You've got a custom deployment, and you don't want to use the packages, the install.rb script, or set them up manually -- all of which are documented in the [installation instructions](https://github.com/concerto/concerto/wiki/Installing-Concerto-2).

##Updating a Concerto VM
To deploy an update on the virtual machine image of Concerto using Capistrano, you must first run the prepvm_for_capistrano script.  If you are running a VM after the 0.7.0 release, then this script is already in the /usr/sbin directory.  If you are running 0.7.0 or earlier, you'll need to get it from our github repo.  
This script is necessary because the VM is set up a little different from what our deploy script requires.  For instance, the website on the VM is located in /usr/share/concerto-- but capistrano versions deployments under the application directory.  Some additional software is also required and this script will install it for you.  A side benefit of this script is that it will automatically run a capistrano deploy for the latest version of Concerto.

**This will uninstall the concerto-full package from the server.**

Before you begin, do yourself a favor and create a snapshot of your virtual machine (see your VMM documentation for how to do this).  This makes it easy to rollback your system to the state it is in right now, if you encounter any errors later.

Login to your Concerto VM as the concerto user, and run the following:
```
sudo prepvm_for_capistrano
```
If you're on 0.7.0 or earlier, run:
```
wget https://raw.github.com/concerto/concerto-debian/master/scripts/prepvm_for_capistrano
chmod +x prepvm_for_capistrano
sudo ./prepvm_for_capistrano skip
```
Follow the prompts.  When it is asking for a password, it's asking for the concerto user's password (this is because the capistrano script is running sudo).
After this script completes, your system is ready for capistrano deploys (and in fact, has already performed one).  You won't need to run the prepvm_for_capistrano script again.

So let's say that two weeks go by and another version of Concerto is available.  To update your VM simply log in as the concerto user, and run:
```
cd projects/concerto
git pull
cap deploy
```
The _git pull_ command is used to pull down any changes that may have occurred to the capistrano script since the last release.  Kind of ironic isn't it?  This is because we're deploying from our code base (which in this case happens to exist on our production server, which typically isn't the case).

If you want to deploy the latest code in development (which may be unstable, but hey, it might have a bug fix that you need or new feature and you want a sneak peek), run `cap -S branch="master" deploy` instead of `cap deploy`.

There's a screencast of this [here](youtube.com/watch?v=uyPMv6SakP0), it's slightly out-dated compared to these instructions [name of the prepvm script and where to get it].

##Custom Deployment
###Short Version (Experienced Cap Users)
If you are familiar with capistrano scripts, then just set your `user`, `deploy_to` location, servers, and perhaps the `asset_env` variables and you should be good to go.  Remember to run the `deploy:setup` first.