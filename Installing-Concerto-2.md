#Concerto 2 Digital Signage System

##Choosing an installation method
Concerto can be installed via several methods
* Debian Package: By far the easiest method of installation on an APT-based Linux system. This will install the latest stable Concerto build and get things up and running quickly. But it does make a number of assumptions about your use of Apache, ruby, and rubygems - and choices made based on that may not be suitable for all users. See the details below.

* Virtual Machine Image: A total turnkey Concerto server inside a VM image. Simply download the image from dl.concerto-signage.org/concerto_server.ova and run it in any compatible VM software (such as VirtualBox) and log in via ssh to go through a simple setup procedure. All packages, configurations, and dependencies are already set up.

* Installation Script: This script will only attempt to install and configure Concerto (and will bundle the gems inside of the Concerto directory - so as not to interfere with system-wide gems). It is more portable than the Debian package and will work on a wide variety of *nix systems without making very many assumptions about what may be running.

* Manual Installation: Download the latest stable build of Concerto and build and install Concerto and its dependencies. No database configuration is necessary - as Concerto performs that upon startup.

##Prerequisites
In general, Concerto 2 requires a webserver capable of serving Ruby on Rails applications and a recent version of Ruby, ImageMagick, RubyGems, and the Bundler gem to get started. Its many other requirements are satisfied through installing the gems specified in the Gemfile via Bundler. Depending on your installation method, much of this may be done for you. Some requirements of note:

* A webserver (Apache 2 is highly recommended for this and Concerto provides VHost configurations for Apache to make this as simple as possible)

* A Rack-compatible adapter (such as Phusion Passenger - which comes in Apache, Nginx, and other flavors). This can be installed as a gem.

* A database (by default, SQLite is used, but this can be altered by changing config/database.yml as suggested in config/database.yml.mysql, using the install script with the MySQL option, or using the Virtual Machine Image)

* ImageMagick is used for image processing and such and is a prerequisite for the RMagick gem that Concerto uses.

* sDelayed Job is used to process certain long-running tasks asynchronously. It will be installed with all the othiteer Concerto gems and run in the background unless disables in the Dashboard.

##Installing Concerto as a Debian Package:
* Add Concerto repository using: curl get.concerto-signage.org/add_repo.sh | sh
* Install Concerto via APT: sudo apt-get install concerto
* Configure Concerto Vhost in /etc/apache2/sites-available/concerto as needed
* Active Concerto VHost: sudo a2ensite concerto && sudo sudo apache2ctl restart

###What the Package Does
In addition to the dependencies listed at https://github.com/concerto/concerto-debian/blob/master/README, the Concerto package drops the Concerto source code in /usr/share/concerto and then performs a few post-install tasks:
* Installation of global gem dependencies listed below
* Compilation of Passenger Apache extensions
* bundle install in the vendor/bundle directory of Concerto
* Creation of sqlite-based database.yml in the Concerto config directory

##Installing Concerto from Source Using Install Script:
Generic Linux/Mac: curl get.concerto-signage.org | ruby

Generic Linux/Mac with MySQL: Download http://get.concerto-signage.org/install.rb and run it like this: "ruby install.rb -d mysql"

Windows: Download http://get.concerto-signage.org/install.rb and run it

##Manual Installation:
NB: Upon startup, Concerto will create and configure a SQLite database. If you wish to alter this, edit config/database.yml appropriately. 
A sample MySQL database configuration file is provided in config/database.yml.mysql - it can replace config/database.yml when edited.
Upon its next startup, Concerto will populate whatever database you've specified.
Prerequisites: As above, make sure you have Ruby, RubyGems, Bundler, ImageMagick, Apache (or compatible webserver), Passenger (or compatible Rack adapter)

0. [On Debian and Compatible] sudo apt-get install ruby-1.9.1 imagemagick apache2-mpm-worker; sudo gem install bundler passenger; sudo /usr/local/bin/passenger-install-apache2-module;
1. git clone https://github.com/concerto/concerto.git
2. cd concerto
3. bundle install or bundle install --path vendor/bundle if you don't wish to install all of the Gem dependencies of Concerto/Rails globally (there are just over 115 of them). If you wish to use the basic SQLite database instead of mysql, you can run bundle install --path vendor/bundle --without production to avoid the installation/compilation of the MySQL extensions.
4. Set up the appropriate webserver configuration (VHosts and such) or simply type bundle exec rails server on the command line to get a quick development environment running (on localhost port 3000).
5. Go the the Concerto URL to setup the initial admin user.

##Installation Notes:
When running Concerto in production mode, be sure to compile your assets with: bundle exec rake assets:precompile or Sprockets will be used as a fallback, with performance consequences.
