Now that you've met all the prerequisites for being able to install your first Concerto server, we'll proceed to the software set up side of things.

Go to [http://www.concerto-signage.org/deploy] and download, onto your Linux server, the OVA file.  The easiest way may be to copy the link location on whatever workstation you're sitting at (if that's not the actual Linux box), and then use wget to pull the file down.  If you're *on* the server console, then it's easier, obviously.  The last time I pulled in the OVA from there, it was the current (in July '18) 2.3.6 release.

That release is actually a tarball, so use 'tar xvfz' to unpack it, so you can get to the disk image.

Then you'll want to use virt-convert (which is part of one of the virtualization packages you should already have installed; if not, FIXME) to convert the .vmdk disk image file it comes with into a .qcow2 file, like so:

`$ sudo virt-convert -D qcow2 concerto_server.ova`

You can skip sudo if you own the directory you're working in, of course.

MORE TO COME