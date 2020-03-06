## The NAS has a dynamic IP-address
If a NAS has a dynamic IP-address, you probably won't jump into problems. The NAS gets an IP-address by your DHCP-server and you'll find your NAS by the command combinations (in Windows) "ipconfig", "arp-a", "ping". See for more information https://www.pcwdld.com/how-to-scan-network-for-ip-addresses

## The NAS has a static IP-address
You will jump into problems when the NAS has a static IP. The combinations of ipconfig, arp-a and ping just won't work. First job is finding the static IP-address of your NAS. Mostly, you'll the company's software to find the NAS on the network.
* FUJITSU and QNAP: QFinder, https://www.qnap.com/en/utilities/essentials (Fujitsu Finder no longer exists, but QFinder works!!)
* SYNOLOGY: Synology Assistant
* LaCie: LaCie Network Assistant (find the package for your product)

When you found your NAS, you won't be able to connect with it before changing it's network configuration. That's because the NAS is not on your subnet. You will need the NAS's admin credentials for this! Always check with the archive creator.
A useful manual I found: https://www.how2shout.com/how-to/connect-synology-nas-directly-to-pc-without-router-external-dhcp.html

**For example: connecting with a Fujitsu NAS**
* Qfinder finds to fujitsu celvin NAS. VAINAS2 is the one we need. We won't be able to connect to this, for we can't reach a NAS on the subnet "xx.x.xx".
* We'll need to change the configuration of the NAS. Click "Configure". Give the admin credentials of the NAS.
* Change the network setting from static to dynamic. An IP-address will be automatically generated. You will have to restart your NAS
* After restart: ping "VAINAS2". You'll find the IP-address

![](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/NASconnect_201906064.PNG?raw=true)



