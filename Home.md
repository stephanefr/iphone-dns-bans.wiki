# Welcome to the iphone-dns-bans wiki!

This project is the result of the manual analysis of the DNS queries sent by my iPhone (under iOS 12.1.4), and logged by [pi-hole](https://pi-hole.net "pi-hole project page") DNS server.

There are two kind of filters : 
* **Exact** : matches and exact host name/IP, eg. ads.foo.aq
* **Regex** : matches a pi-hole regex, eg. ads.*\.foo.aq

The _hosts_ file contains the _Exact_ list.

The _domains_ file the _Regex_ list.

## Resources
* [https://www.robtex.com/dns-lookup]()
* [https://www.hybrid-analysis.com]()


***

## Disclaimer
Use at your own risk (eg. might block legit trafic).
