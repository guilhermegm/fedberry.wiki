I wanna show how to upgrade your kernel and installing a new module.

On all the steps I used the root user.

In my case I'm using Fedberry last version (Fedora-23-remix-rpi2-minimal-1.raw.xz) which comes with kernel version 4.2.5-400.50acac3.bcm2709.fc23.armv7hl and I will upgrade it to 4.2.8-401.9bc62df.bcm2709.fc23.

You can see which is your kernel version by typing:
`uname -r`

First thing you had to do is download all the sources from:
http://download.fedberry.org/releases/23/packages/stable/SRPMS/