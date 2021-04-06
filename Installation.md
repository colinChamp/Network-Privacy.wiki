For our case we will be creating a DNS resolver on Ubuntu 20.04
We will also be using the BIND aka named as our DNS resolver.

### Prerequisites
* The Ubuntu server is properly connected to your network
* The server has a named sudo user

## DNS Installation
* Start by installing bind ` sudo apt install bind9 `
* Edit the options configuration file: ` sudo vim /etc/bind/named.conf.options `
  * Add the following config before the final ` }; ` then save and close:
```
recursion yes;
allow-recursion { 10.0.5.0/24; };
querylog yes;
```
* Check syntax is correct with: `named-checkconf`
* If the syntax check completes start the service: `sudo systemctl start named`
* And enable it to start on boot: `sudo systemctl enable named`

## DNSdist Install 
DNSdist is a DNS proxy and load balancer. For this install we will be installing from the source since Ubuntu may not have the latest version.
* Update the version: `echo "deb [arch=amd64] http://repo.powerdns.com/ubuntu focal-dnsdist-15 main" | sudo tee /etc/apt/sources.list.d/pdns.list` - Ubuntu 20.04 version
* Edit the apt perferences to ensure the version we want: `sudo vim /etc/apt/preferences.d/dnsdist`
  * Add the following configuration then save and close:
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
addDOHLocal("0.0.0.0:443", "/etc/dnsdist/selfsigned.crt", "/etc/dnsdist/selfsigned.key")
```
* `sudo systemctl restart dnsdist`
* `sudo systemctl enable dnsdist`