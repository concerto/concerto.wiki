# Installing on Windows

*Instructions on this page are outdated.  Concerto 2 is not supported on Windows.*

**Installing Concerto 2 on Windows is not recommended or supported.** Aside from being a mediocre OS from which to host web applications, the compiler and Ruby/Rails toolchains that Concerto uses are not readily at hand and will need to be installed and configured. If, however, you are determined to proceed, here is what we know so far.

Prerequisites: Ruby 2.0, Imagemagick 6+, mingw32 compiler (TDM will not work with the json gem)

1. Install the Rails Installer from http://railsinstaller.org/. Other Ruby/TDM/MinGW distributions will not work properly because of native gem compilation issues. 

2. Install an ImageMagick binary distribution from http://www.imagemagick.org/script/binary-releases.php#windows. You probably want the 16-bit DLL-based 32-bit installer. Be sure to install it to a path without spaces (eg. not in c:\Program Files).

3. Install the rmagick gem like this: gem install rmagick --platform=ruby -- --with-opt-lib=c:/ImageMagick/lib --with-opt-include=c:/ImageMagick/include 

4. Install any database adapters such as the MySQL client libraries.

5. Clone Concerto from Github (Rails Installer installed git). Then navigate to the concerto directory and run bundle install (the bundle install --path=vendor/bundle will likely not work for native gem installation).

6. Find and install a webserver that supports Rack applications on Windows.