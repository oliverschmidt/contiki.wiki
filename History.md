Contiki 1.x started out as hobby project on the C64. It was ported to quite some similar machines by several developers. There's a [Hitmen page dedicated to Contiki 1.x](http://hitmen.c02.at/html/tools_contiki.html) with multiple screenshots. The final source code was made available as [GitHub Contiki 1.x repository](https://github.com/adamdunkels/contiki-1.x).

Contiki 1.x featured a GUI with a drop-down menu, movable windows and icons. However, more complex programs like the Contiki web browser required so much RAM that no other program could be run beside them.

Contiki 2.x was targeting wireless sensor networks. That meant that both core parts of Contiki 1.x (the IPv4 TCP/IP stack and the GUI) weren't relevant anymore. Oliver Schmidt became the only developer maintaining Contiki 2.x for desktop machines. Given that there wasn't enough RAM to run more than one relevant program at the same time anyway he decided to drop the menu, windows and icons. Instead each Contiki program became an individual standalone program running the GUI in full screen mode. The RAM freed up this way allowed to activate Contiki features (like e.g. mouse support) previously deactivated because of RAM shortage.

Contiki 2.x started out with more desktop programs than delivered today. The primary reason is that some of them were designed to communicate with peers which became irrelevant, like SMTP servers without encryption or FTP servers without Passive Mode.

Contiki 2.x is generally maintained in the [GitHub Contiki OS repository](https://github.com/contiki-os/contiki). All changes from Oliver Schmidt are merged there.

In the meantime Contiki development has moved on to the [GitHub Contiki-NG repository](https://github.com/contiki-ng/contiki-ng/). Given that neither the IPv4 TCP/IP stack nor the GUI aren't relevant anymore it's reasonable that they have been dropped from that repository together with all desktop programs.