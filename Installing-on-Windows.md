# Installing on Windows

Installing Concerto 2 on Windows is not recommended. Aside from being a mediocre OS from which to host web applications, the compiler and ruby/rails toolchains that Concerto uses are not readily at hand and will need to be installed and configured. If, however, you are determined to proceed, here is what we know so far.

Prerequisites: Ruby 2.0, Imagemagick 6+, mingw32 compiler (TDM will not work with the json gem)

1. Go to http://www.rubyinstaller.org/downloads and download the proper Ruby and DevKit. What the install pages does not tell you is that the mingw DevKits will ONLY work with Ruby 2.0. Choose the ones appropriate for your architecture - 32 or 64 bit.

2. Install Ruby 2.0 with the nice installer (making sure that the installer puts ruby in the PATH variable). Then uncompress the DevKit and very carefully follow these instructions: https://github.com/oneclick/rubyinstaller/wiki/Development-Kit

3. Install an ImageMagick binary distribution from http://www.imagemagick.org/script/binary-releases.php#windows. You probably want the 16-bit DLL-based 32-bit installer. Be sure to install it to a path without spaces (eg. not in c:\Program Files).

4. Install the rmagick gem like this: gem install rmagick --platform=ruby -- --with-opt-lib=c:/ImageMagick/lib --with-opt-include=c:/ImageMagick/include 

5. Install any database adapters such as the MySQL client libraries.

6. Download Concerto. If you want the git repository, you'll need to have Git installed as well. Then navigate to the concerto directory and run bundle install (the bundle install --path=vendor/bundle will likely not work for native gem installation).

7. Find and install a webserver that supports Rack applications on Windows.