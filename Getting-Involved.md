# How To Get Involved
1. Sign up for the mailing list here: [[https://groups.google.com/group/concerto-dev/subscribe?hl=en]].
2. Sign up for Lighthouse here: [[http://webtech.lighthouseapp.com/users/new?to=%2Fdashboard]] or login to an account and visit our project: [[http://webtech.lighthouseapp.com/projects/31233-concerto/overview]].

## How To Start Developing [work in progress]
1. Clone or fork a copy of the source code using git from [[https://github.com/concerto/concerto/]].
2. Run `bundle install`.
   * One of the packages we use is ImageMagick. We recommend you install this first, as it takes a while to install. You can find the info here: [[http://www.imagemagick.org/script/index.php]].
   * If you are using a Mac, we recommend using MacPorts. You can find the info here: [[http://www.macports.org/install.php]] and run the command: sudo port install ImageMagick.
3. Create a config/database.yml.  You can `cp config/database.yml.sample config/database.yml` to use the sample SQLite one.
4. Run `rake db:migrate`.
5. Setup your webserver, or run `rails s` to launch the build in one.
   * If you're on a Mac, we recommend using the Pow webserver. See the website here: [[http://pow.cx/]] or the short screencast here: [[http://get.pow.cx/media/screencast.mov]]
6. Start developing!
7. Write tests, make commits, submit pull requests.