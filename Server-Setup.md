On this page, we're going to go over all the necessary work to have a Linux server set up to run the OVA virtual machine image in which Concerto is packaged.  

Yes, it's packaged a number of other ways, and you may well have reasons to install it that way for production use, but for your first install -- unless you do not have and cannot easily get a 64 bit machine that can reasonably run it as a virtual machine -- you really should install the VM, if for no other reason that it's much easier to do the base install and take a checkpoint to which you can revert when necessary, than to redo the install/VM creation.  If you don't really understand what that means, that's ok; we'll explain more as we go along.

# Hardware Requirements

Concerto 2 Server can run on nearly any machine that can run Linux, Ruby, Apache and Phusion.

You'll be much happier if you're running it on current generation hardware, Core i3 or newer, as that hardware is much more likely to have hardware virtualization, which will reduce your initial setup labor and knowledge-required a LOT.

You can run it in 4GB of RAM, but 8's probably better.

You'll need a disk big enough to install the [[Host OS]], the VM's virtual disk, and a bit of extra space; any disk you can buy new today is fine; down as far as, probably, 40GB.

As far as which Linux distribution to install, if you know one well, and you know it has current ports of KVM and the virt-tools, install that.  If you're not sure, I recommend an LTS version of Ubuntu Server; 18.04 has just replaced 16.04 as I write this.  LTS stands for 'Long Term Support'; updates are guaranteed for 2 years -- though, apparently, not a heckuva lot longer than that.

Before you install, reset your BIOS settings (if this is a new dedicated machine), and then make sure VT-x and VT-d Virtualization are enabled. (FIXME: outlink to a good article on this)

MORE TO COME
