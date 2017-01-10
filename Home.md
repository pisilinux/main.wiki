# Welcome to the main wiki from Pisi Linux!

Dear Developers,

Sevgili Geliştiriciler,

Please be carefull following issues;

There is no systemd in our project that is why we use "--with-systemdsystemunitdir=no" instead of "--with-systemdsystemunitdir=/lib/systemd/system" when we are configure a package.

When we are configure a package if we use "--libexecdir=", we use it as "--libexecdir=/usr/lib"


# Pisi Linux'un ana wiki sitesine hoş geldiniz!

Sevgili Geliştiriciler,

Lütfen aşağıdaki konularda dikkatli olalım;

Bizde systemd olmadığı için paketleri yapılandırırken "--with-systemdsystemunitdir=/lib/systemd/system" yerine "--with-systemdsystemunitdir=no" kullanıyoruz.


Bir paketi yapılandırırken "--libexecdir=" kullanılacaksa "--libexecdir=/usr/lib" böyle olacak.



![](https://github.com/groni/pisi-linux-artwork/blob/master/pisi%20linux%202.0/logos/pisi%20wiki%20logo.png?raw=true)