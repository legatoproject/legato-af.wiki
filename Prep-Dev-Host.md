
The Linux development host needs a few things to be set up.     

## Install Linux Host Packages     

Run the following to install necessary packages:     


    
    $ sudo apt-get install bison build-essential chrpath cifs-utils cmake coreutils curl desktop-file-utils diffstat docbook-utils doxygen fakeroot flex g++ gawk gcc git-core gitk graphviz help2man libgmp3-dev libmpfr-dev libreadline6-dev libsdl-dev libtool libxml2-dev libxml-libxml-perl make m4 ninja-build python-pip python-jinja2 python-pysqlite2 quilt samba scons sed subversion texi2html texinfo unzip wget     

Actually, a lot of these things aren't needed for the Legato AF, but we just haven't had the time to systematically figure out exactly what is the minimum set.  These things are all needed for doing builds of the full Legato Linux for Sierra Wireless modules.  Doesn't hurt to install them.

## Uninstall ccache     

If ` ccache ` is installed, you must uninstall it so you can build some target images:     
    
    $ sudo apt-get remove ccache     

NOTE: Removing ccache shouldn't be needed for Legato AF builds, but ccache has been known to cause problems when building the full Legato Linux for Sierra Wireless modules.

## Set Default System Shell     

Some versions of Ubuntu default to dash system shell instead of bash, which will cause     
builds to fail. Run ` echo $0 ` to check your shell.     

If you need to change it to use bash, run:     

    $ sudo dpkg-reconfigure dash     

Answer "No" to the question.     

NOTE: Switching the default system shell to bash shouldn't be needed for Legato AF builds, but dash has been known to cause problems when building the full Legato Linux for Sierra Wireless modules.

---     

Copyright (C) Sierra Wireless Inc. Use of this work is subject to license.     
