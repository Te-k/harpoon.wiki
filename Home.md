Welcome to the harpoon wiki!

## Hidden Features

### List of specific IPs

You can have a list of specific IPs with a label in your config file that show up when you use ip info. To do this, create a csv file in `~/.config/harpoon/iplist.csv`, for instance with the following information : 
```
103.228.155.51,CyberGhostVPN
103.228.155.52,CyberGhostVPN
```

Now if you check ip info:
```
$ harpoon ip info 103.228.155.51
MaxMind: Located in None, India
MaxMind: ASN133296, Web Werks India Pvt. Ltd.
ASN 133296 - WEBWERKS-AS-IN Web Werks India Pvt. Ltd., IN (range 103.228.155.0/24)
Specific: CyberGhostVPN

Censys:		https://censys.io/ipv4/103.228.155.51
Shodan:		https://www.shodan.io/host/103.228.155.51
IP Info:	http://ipinfo.io/103.228.155.51
BGP HE:		https://bgp.he.net/ip/103.228.155.51
IP Location:	https://www.iplocation.net/?query=103.228.155.51
```


## Security APIs

* [A collective list of public JSON APIs for use in security](https://github.com/deralexxx/security-apis)
* [OSINT Team Links](https://github.com/IVMachiavelli/OSINT_Team_Links)
* [Awesome OSINT](https://github.com/jivoi/awesome-osint)

## Other tools

* [gOSINT](https://github.com/Nhoya/gOSINT) : have I been pwned, github/bitbucket, pgp
* [dataSploit](https://github.com/DataSploit/datasploit)
* [theHarvester](https://github.com/laramies/theHarvester)
* [Belati](https://github.com/aancw/Belati)
* [recon-ng](https://bitbucket.org/LaNMaSteR53/recon-ng)
* [spiderfoot](http://www.spiderfoot.net/)
* [malwoverview](https://github.com/alexandreborges/malwoverview)
* [Sn0int](https://github.com/kpcyrd/sn0int)