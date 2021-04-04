# DNS Installation
* `sudo apt install bind9`
* `sudo vim /etc/bind/named.conf.options`
* Add before the final }; then save and close
```
recursion yes;
allow-recursion { 10.0.5.0/24; };
querlog yes;
```
* Check syntax with `named-checkconf`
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
* `sudo systemctl restart dnsdist`
* `sudo systemctl enable dnsdist`

# Cert generation
* `sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/dnsdist/selfsigned.key -out /etc/dnsdist/selfsigned.crt`
* `sudo chown _dnsdist /etc/dnsdist/selfsigned.key`
* `sudo chown _dnsdist /etc/dnsdist/selfsigned.crt`
* `sudo vim /etc/dnsdist/dnsdist.conf`
* Add then save and close
```
addACL("10.0.5.0/24")
newServer({address="10.0.5.200", qps=1})
addDOHLocal("0.0.0.0:443", "/etc/ssl/certs/selfsigned.crt", "/etc/ssl/private/selfsigned.key")
```
* `sudo systemctl restart dnsdist`
* `sudo systemctl enable dnsdist`