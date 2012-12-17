#Concerto 2 Digital Signage System

##Choosing an installation method
Concerto can be installed via 3 main methods
* [Debian Package][Installing Concerto as a Debian Package] : By far the easiest method of installation on an APT-based Linux system. This will install the latest stable Concerto build and get things up and running quickly. But it does make a number of assumptions about your use of Apache, ruby, and rubygems - and choices made based on that may not be suitable for all users. See the details below.

* Installation Script: This script will only attempt to install and configure Concerto (and will bundle the gems inside of the Concerto directory - so as not to interfere with system-wide gems). It is more portable than the Debian package and will work on a wide variety of *nix systems without making very many assumptions about what may be running.

* Manual Installation: Download the latest stable build of Concerto and build and install Concerto and its dependencies. No database configuration is necessary - as Concerto performs that upon startup.

##Installing Concerto as a Debian Package:
Add Concerto repository using: curl get.concerto-signage.org/add_repo.sh | sh
Install Concerto via APT: sudo apt-get install concerto

The Concerto package will place a concerto config file in /etc/apache2/sites-available that includes Passenger and contains a reasonable Concerto vhost configuration

In addition to the dependencies listed below, the Concerto package drops the Concerto source code in /usr/share/concerto and then performs a few post-install tasks:
  Installation of global gem dependencies listed below
  Compilation of Passenger Apache extensions
  bundle install in the vendor/bundle directory of Concerto
  Creation of sqlite-based database.yml in the Concerto config directory

For the details and an exhaustive list of dependencies, see https://github.com/concerto/concerto-debian

##Installing Concerto from Source Using Install Script:
Generic Linux/Mac: curl get.concerto-signage.org | ruby

Generic Linux/Mac with MySQL: Download http://get.concerto-signage.org/install.rb and run it like this: "ruby install.rb -d mysql"

Windows: Download http://get.concerto-signage.org/install.rb and run it

OR

##Manual Installation:
NB: Upon startup, Concerto will create and configure a SQLite database. If you wish to alter this, edit config/database.yml appropriately. 
A sample MySQL database configuration file is provided in config/database.yml.mysql - it can replace config/database.yml when edited.
Upon its next startup, Concerto will populate whatever database you've specified.

1. git clone https://github.com/concerto/concerto.git
2. cd concerto
3. bundle install or bundle install --path vendor/bundle if you don't wish to install all of the Gem dependencies of Concerto/Rails globally (there are just over 115 of them).
4. Set up the appropriate webserver configuration (VHosts and such) and start using Concerto
5. Go the the Concerto URL to setup the initial admin user.

##
Installation Notes:
When running Concerto in production mode, be sure to compile your assets with: bundle exec rake assets:precompile or Sprockets will be used as a fallback, with performance consequences.
