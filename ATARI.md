Contiki OS for the ATARI XL comes in two formats:

* Five 130kB disk images with DOS 2.5 (**contiki-atari-1.atr** - **contiki-atari-5.atr**).
* One 800kB disk image with MyDOS 4.53/4 (**contiki-atari.atr**).

All six disk images are contained in the [contiki-atari.zip](https://github.com/oliverschmidt/contiki/releases/download/3.0/contiki-atari.zip) file.

Contiki OS for the ATARI XL supports the [Dragon Cart](https://www.atari8ethernet.com) and the [Dracarys](https://atariage.com/forums/topic/287376-preannouncement-dragon-cart-ii/) Ethernet devices.

By default an ATARI ST mouse is supported. By renaming an alternative mouse driver to **CONTIKI.MOU** a different mouse can be supported (**ATRXJOY.MOU** for a standard joystick, **ATRXAMI.MOU** for an Amiga mouse, **ATRXTRK.MOU** ATARI trakball and **ATRXTT.MOU** for an ATARI touch tablet).

Programs:

* **ETHCONFI.COM**  
Needs to be run once on every disk (image) in order to select the Ethernet device (and PBI device ID) to use.

* **IPCONFIG.COM**  
Needs to be run once on every disk (image) in order to configure the Contiki TCP/IP stack. Both manual configuration and automatic configuration via DHCP is possible. Use `Request IP Address` for the latter.

* **WEBBROWS.COM**  
Text-based web browser with mouse support. Offers to exec **WGET.COM** for non-HTML content. Quits on `Ctrl`+`C`. The video [Visit Dragon Cart Web Site With ATARI 130XE And Dragon Cart](https://youtu.be/g3nPasRlrTg) shows the web browser in action.

* **WGET.COM**  
Downloads content from a web server and saves it as file on the disk (image).

* **IRC.COM**  
Bare bones [Internet Relay Chat](https://en.wikipedia.org/wiki/Internet_Relay_Chat) client. Quits on `Ctrl`+`C`.

* **WEBSERV.COM**  
Web server for static web pages. Just place *.HTM, *.CSS, *.PNG, *.GIF and *.JPG files on the disk (image) to have them served.

* **TELNETD.COM**  
Telnet daemon providing access to a simple shell for a Telnet client like [PuTTY](https://www.putty.org/). In the shell you can type `help` to get a list of commands and use the pipe operator `|` to provide the output of one command as input to another command (e.g. `wget www.google.com | write google.htm`).

