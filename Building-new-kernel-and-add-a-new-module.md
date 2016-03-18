This tutorial shows how to upgrade your kernel and add a new module.

*During all the steps I used the root user.

In my case I'm using Fedberry last version (Fedora-23-remix-rpi2-minimal-1.raw.xz) which comes with kernel version 4.2.5-400.50acac3.bcm2709.fc23.armv7hl and I will upgrade it to 4.2.8-401.9bc62df.bcm2709.fc23.

You can see which is your kernel version by typing:
`uname -r`

1) First thing you had to do is download all the sources from:
http://download.fedberry.org/releases/23/packages/stable/SRPMS/ (check for the last release url)

> [   ]	bcm283x-firmware-20151223-1.1efc1ec.fc23.src.rpm	23-Dec-2015 12:48	11M	 
> [   ]	generic-logos-17.0.1-1.fc23.src.rpm	08-Nov-2015 08:42	819K	 
> [   ]	kernel-4.2.8-401.9bc62df.bcm2709.fc23.src.rpm	25-Jan-2016 03:08	83M	 
> [   ]	lxqt-common-0.10.0-6.fc23.src.rpm	25-Jan-2016 03:08	3.8M	 
> [   ]	raspberrypi-local-1.0.4-1.fc23.src.rpm	29-Nov-2015 07:12	20K	 
> [   ]	raspberrypi-repo-0.4-1.fc23.src.rpm	19-Jan-2016 02:46	8.7K	 
> [   ]	raspberrypi-vc-20151212-1.cfa3df1.fc23.src.rpm	13-Dec-2015 06:49	31M	 
> [   ]	wiringpi-2.29-1.d795066.fc23.src.rpm	21-Nov-2015 07:22	99K	 


*All the steps below are in the Fedora's wiki (reference [1])*


2) Install all dependencies to the kernel source:
`su -c 'dnf builddep kernel-4.2.8-401.9bc62df.bcm2709.fc23.src.rpm'`

If you get this error "Error: public key not available, add '--nogpgcheck' option to ignore package sign", try to install the development tools:
`dnf groupinstall "Development Tools"`

3) Install the kernel source:
`rpm -Uvh kernel-4.2.8-401.9bc62df.bcm2709.fc23.src.rpm`

If you are using root the RPM contents will be into "/root/rpmbuild". If another user the contents should be in "/home/{user}/rpmbuild".

4) Prepare the kernel source tree:
`cd /root/rpmbuild/SPECS/`
`rpmbuild -bp --target=$(uname -m) kernel.spec`

If you don't have rpmbuild installed you can find it by typing:
`dnf list | grep rpm-build`

In my case I found the "rpm-build.armv7hl" package and then installed it:
`dnf install rpm-build.armv7hl`

If you want to apply any patch to the kernel source check out the link in reference [1].

5) Now let's build the kernel, check if /usr/sbin is in you PATH:
`export PATH=/usr/sbin:$PATH`

6) And then build all your kernel flavors:
`rpmbuild -bb --target=`uname -m` kernel.spec`

For more options see the reference [1]

7) Install the new kernel:
`cd /root/rpmbuild/RPMS/armv7l`
`su -c "rpm -ivh kernel-4.2.8-401.9bc62df.bcm2709.fc23.armv7l.rpm"`

If you get any errors about the dependencies you can add the --requires flag or if you get that the rpm is for another architecture add the --ignorearch flag, be careful. So the command will look like:
`su -c "rpm -ivh kernel-4.2.8-401.9bc62df.bcm2709.fc23.armv7l.rpm --requires kernel-core-4.2.8-401.9bc62df.bcm2709.fc23.armv7l.rpm kernel-modules-4.2.8-401.9bc62df.bcm2709.fc23.armv7l.rpm --ignorearch"`

8) Now reboot:
`sudo reboot`

9) After reboot check your kernel version:
`uname -r`

Should shows like this:
> 4.2.8-401.9bc62df.bcm2709.fc23.armv7l

10) Now lets start to install the module, if you don't have the kernel devel then you have to install:
`cd /root/rpmbuild/RPMS/armv7l`
`su -c "rpm -ivh kernel-devel-4.2.8-401.9bc62df.bcm2709.fc23.armv7l.rpm"`

11) Finally the module installation, Fedora's wiki [1] gives a simple example to do this:
> make -C /lib/modules/`uname -r`/build M=`pwd` modules
> make -C /lib/modules/`uname -r`/build M=`pwd` clean
> make -C /lib/modules/`uname -r`/build M=`pwd` modules_install

Where "M={your modules path}".

If you have the error that the kernel build directory was not found you can check if it exists:
`cd /lib/modules/4.2.8-401.9bc62df.bcm2709.fc23.armv7l`
`ls -l`

See that the build folder is a syslink to /usr/src/kernels/4.2.8-401.9bc62df.bcm2709.fc23.armv7l, if you don't have this then you will have to install it:
`cd /root/rpmbuild/RPMS/armv7l`
`su -c "rpm -ivh kernel-devel-4.2.8-401.9bc62df.bcm2709.fc23.armv7l.rpm --ignorearch"`

If says that kernel-devel already exists delete the old one before install:
`dnf list installed | grep kernel-devel`
`dnf remove kernel-devel.armv7hl`

If you had to remove the kernel-devel then will need to install the development tools again (or maybe if you update it will work, idk):
`dnf groupremove "Development Tools"`
`dnf groupinstall "Development Tools"`
 

That's all!

## References
[1] https://fedoraproject.org/wiki/Building_a_custom_kernel#Building_a_Kernel_from_the_source_RPM
