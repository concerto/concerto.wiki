0) Review all the pending issues.  Harass folks or punt them.

1) Review any changes in the Concerto Plugins. For each one, bump the number in version.rb, tag it, gem build, gem push, and git push to release a new version.

1a) Update Concerto to use the latest version of the plugin you just released (if a version is specified)

2) Merge any plugin changes in with Concerto if necessary.  Right now, this isn't necessary so you're off the hook  (There were no frontend JS changes or changes to a plugin's frontend JS).

3) Test things extensively in prod and dev env, especially the fresh setup with no DB.

4) Bump the concerto version.rb, git tag, git push.

5) Pull the concerto-debian repository onto a system capable of building it (lintian,reprepro,et al)

5a) Follow the instructions in the concerto-debian readme for building it (making sure you have the password to sign the keys)

5b) Test the images a lot.  Enlist others to do the same.

6) Write a blogpost.

7) Write an email to the group.  Look at the previous emails for my clever use of Google Analytics in the HTML links.

8) Consider a G+ / FB / Twitter post

9) Respond to the post-release emails when people get stuck.