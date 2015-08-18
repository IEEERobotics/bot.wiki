If you are having issues using the internet when the bot is connected through USB to your computer, follow these steps:

1. Go to Control Panel > Network and Internet > Network Connections
2. Right click on the NIC that you use to connect to the internet
3. Click the IPv4 connection then click properties
4. Click Advanced
5. Un-check the automatic metric box then enter 1

This will make the NIC the first one to be checked when the computer is attempting to send packets, as before it was probably trying to send them to the Beaglebone first


Reference: http://www.speedguide.net/faq/how-to-tell-windows-7-to-use-a-different-default-350