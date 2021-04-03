* `sudo apt install bind9`
* `sudo systemctl start named`
* `sudo systemctl enable named`
* `echo "deb [arch=amd64] http://repo.powerdns.com/ubuntu focal-dnsdist-15 main" | sudo tee /etc/apt/sources.list.d/pdns.list` - Ubuntu 20.04 version
* `sudo vim /etc/apt/preferences.d/dnsdist`
* Add then save and close
```
Package: dnsdist*
Pin: origin repo.powerdns.com
Pin-Priority: 600
```
* `curl https://repo.powerdns.com/FD380FBB-pub.asc | sudo apt-key add -`
* `sudo apt update`
* `sudo apt install dnsdist`
* `sudo vim /etc/dnsdist/dnsdist.conf`
* Add then save and close
```
setLocal("127.0.0.1:5353")
```
* `sudo systemctl restart dnsdist`
* `sudo systemctl enable dnsdist`