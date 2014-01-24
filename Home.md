Welcome to the workspace!

Compiling the source for fun and profit (here starting a test afterwards):  
 ```bash
sudo apt-get build-dep nagios-plugins && sudo aptitude install automake autoconf && \  
  tools/setup && ./configure && make && cd plugins-scripts && perl t/check_file_age.t
 ```

Downstream patches:  
FreeBSD: https://github.com/freebsd/freebsd-ports/tree/master/net-mgmt/nagios-plugins/files  
OpenBSD: http://www.openbsd.org/cgi-bin/cvsweb/ports/net/nagios/plugins/patches/ (https://github.com/toddfries/OpenBSD-ports-patches/tree/master/net/nagios/plugins/patches)  
NetBSD: http://cvsweb.netbsd.org/bsdweb.cgi/pkgsrc/net/nagios-plugins/patches/ (https://github.com/jsonn/pkgsrc/tree/trunk/net/nagios-plugins/patches)  
Fedora: http://pkgs.fedoraproject.org/cgit/nagios-plugins.git/tree/  
Debian: http://anonscm.debian.org/gitweb/?p=pkg-nagios/pkg-nagios-plugins.git;a=tree;f=debian/patches;hb=HEAD  
OpenSUSE: https://build.opensuse.org/package/show/server:monitoring/nagios-plugins  
Gentoo: http://git.overlays.gentoo.org/gitweb/?p=dev/jmbsvicetto.git;a=tree;f=net-analyzer/nagios-plugins/files;hb=HEAD  