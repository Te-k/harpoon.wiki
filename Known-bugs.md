## Cloudfare blocking download of MaxMind GeoIP databases

As described [here](https://github.com/Te-k/harpoon/issues/57), Cloudfare sometimes consider an IP address as suspicious and block any automated download of MaxMind databases. There is no easy way to fix that in the code directly but you can download thee files manually with your browser and store them where Harpoon would have : 
* `http://geolite.maxmind.com/download/geoip/database/GeoLite2-City.tar.gz`, untar it and store it in `~/.config/harpoon/GeoLite2-City.mmdb`
* `http://geolite.maxmind.com/download/geoip/database/GeoLite2-ASN.tar.gz`, untar it and stores it in `~/.config/harpoon/GeoLite2-ASN.mmdb`