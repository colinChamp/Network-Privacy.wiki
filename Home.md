# DNS-over-HTTPS
### Overview
For this project we will be implementing a DNS-over-HTTPS resolver to filter our network traffic through. Regular DNS traffic is written in plain-text which allows for network sniffers to track where your traffic is headed. Without any type of encryption process, DNS traffic is also vulnerable to man-in-the-middle attacks(MitM) which are used to manipulate the intended destination. The DNS protocol also uses UDP which dose not establish a connection, furthering the MitM vulnerability. This vulnerability is exploited in the Great Firewall of China which uses DNS cache poisoning to censor internet access by spoofing the DNS response when someone attempts to connect to a site on their blacklist. 


DNS-over-HTTPS (DoH) is a great way to improve both the security of the DNS process, and the privacy for users. It encapsulates the DNS query in an HTTPS packet which provides connection assurance with TCP and encryption. While arguments could be made that a network based DoH resolver could limit network administrators from protecting the network by filtering DNS traffic, this method could easily perceived as a violation of privacy.
### Process
[[Installation]]

