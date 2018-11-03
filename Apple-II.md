Contiki OS for the enhanced Apple //e comes in two formats:

* Three 140kB disk images (**contiki-apple2-1.dsk**, **contiki-apple2-2.dsk** and **contiki-apple2-3.dsk**).
* One 800kB disk image (**contiki-apple2.po**).

All four disk images are contained in the [contiki-apple2.zip](https://github.com/oliverschmidt/contiki/releases/download/3.0/contiki-apple2.zip) file.

Contiki OS for the enhanced Apple //e supports supports the [Uthernet](https://web.archive.org/web/20150323031638/http://a2retrosystems.com/products.htm), the [LANceGS](https://web.archive.org/web/20010331001718/http://lancegs.a2central.com:80/) and the [Uthernet II](http://www.a2retrosystems.com/products.htm) Ethernet cards.

Programs:

* **ETHCONFI.SYSTEM**  
Needs to be run once on every disk (image) in order to select the Ethernet card and slot to use.

* **IPCONFIG.SYSTEM**  
Needs to be run once on every disk (image) in order to configure the Contiki TCP/IP stack. Both manual configuration and automatic configuration via DHCP is possible. Use `Request IP Address` for the latter.

* **WEBBROWS.SYSTEM**  
Text-based web browser with mouse support. Offers to exec **WGET.SYSTEM** for non-HTML content. Quits on `Ctrl`+`C`.

* **WGET.SYSTEM**  
Downloads content from a web server and saves it as file on the disk (image). If an [Uthernet II](http://www.a2retrosystems.com/products.htm) Ethernet card is used then [Wget65](https://github.com/cc65/ip65/wiki/Wget65) might be of interest.

* **IRC.SYSTEM**  
Bare bones [Internet Relay Chat](https://en.wikipedia.org/wiki/Internet_Relay_Chat) client. Quits on `Ctrl`+`C`.

* **WEBSERV.SYSTEM**  
Web server for static web pages. Just place *.HTM, *.CSS, *.PNG, *.GIF and *.JPG files on the disk (image) to have them served.

* **TELNETD.SYSTEM**  
Telnet daemon providing access to a simple shell for a Telnet client like [PuTTY](https://www.putty.org/). In the shell you can type `help` to get a list of commands and use the pipe operator `|` to provide the output of one command as input to another command (e.g. `wget www.google.com | write google.htm`). If an [Uthernet II](http://www.a2retrosystems.com/products.htm) Ethernet card is used then the [Uthernet II Reviewer's Guide](https://github.com/a2retrosystems/uthernet2/wiki/Uthernet-II-Reviewer%27s-Guide) might be of interest.