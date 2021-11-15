## References: 

* [VYOS Firewalls](https://github.com/vtfox3/SEC-350-Network-Security-Controls/wiki/Lab-04----Network-Firewalls-1)
* [Windows Server '16](https://github.com/vtfox3/tech-journal/wiki/WALKTHROUGH2)

---

## Firewall setup:
* I'm using a VYOS firewall for this demonstration, ETH0 is WAN on the Champlain network, so this is configured w/ DHCP to pull an address from that network. ETH1 is LAN, and I set the address 192.168.50.10/29 (255.255.255.248). I chose this subnet as it allows for 8 addresses, as this is a small network I'm building. 
### The configuration:
```
configure
show interfaces  

## Addressing

del interfaces ethernet eth1 address dhcp
set interfaces ethernet eth1 address 192.168.50.10/29

----------------

## Zone policy

set zone-policy zone WAN interface eth0
set zone-policy zone LAN interface eth1

-----------------

## NAT rules

==LAN to WAN==

set nat source rule 10 description “NAT FROM LAN to WAN”
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 192.168.50.0/29
set nat source rule 10 translation address masquerade

==WAN to LAN==

set nat source rule 15 description “NAT FROM WAN to LAN”
set nat source rule 15 outbound-interface eth0
set nat source rule 15 source address 10.0.17.0/24
set nat source rule 15 translation address masquerade

-----------------

## DNS rules

==LAN to WAN==

set service dns forwarding listen-address 192.168.50.11
set service dns forwarding allow-from 192.168.50.0/29

==WAN to LAN==

set service DNS forwarding listen-address 10.0.17.96
set service DNS forwarding allow-from 10.0.17.0/24

-----------------

## LAN to WAN

set firewall name LAN-to-WAN default-action drop
set firewall name LAN-to-WAN enable-default-log

set firewall name LAN-to-WAN rule 1 action accept

----------------

## WAN to LAN

set firewall name WAN-to-LAN default-action drop
set firewall name WAN-to-LAN enable-default-log
set firewall name WAN-to-LAN rule 1 action accept
set firewall name WAN-to-LAN rule 1 state established enable

set zone-policy zone WAN from LAN firewall name LAN-to-WAN
set zone-policy zone LAN from WAN firewall name WAN-to-LAN

---

## DNS

set system name-server 192.168.50.11

---

commit
save
```
the " _show interfaces_ " command should display something like [this](https://github.com/vtfox3/CCC-410-Capstone/blob/65562d90dde33ffe4623d2c1a47e85b0b79285ef/vyos%20interfaces)

---

## SRV01 - aka Windows Server
* This machine is running the newer version of Windows Server (Server 2019). The first step when setting this up was to change the network adapter to the LAN network, then set the IP address on the 192.168.50.xx subnet. Since I set the address of the FW eth1 to xx.10, we have between xx.9 - xx.14 available on the subnet. 
**Make sure to put SRV on LAN network adapter
  * IP address: 192.168.50.11
  * Netmask: 255.255.255.248
  * Default Gateway: 192.168.50.10
  * DNS: 192.168.50.11
* In Windows Settings --> about --> rename pc to "srv01-mbs" (choose to reboot later, reboot will be necessary once ADDS is installed anyways)

### Setting up DNS and Active Directory (ADDS):
* Open server manager: under manage menu --> select add roles and features
* Within Server Roles, select Active Directory Domain Services -> add features and check off active directory domain services
* Choose restart destination server option, and select yes on confirmation dialogue
* Now wait for the installation to finish :)
* When it's complete, click the flag with the yellow ! in the top right of server manager and promote server to domain controller
  * Add new forest
  * Root domain name: mbs.local
  * DSRM password: (enter one)
  * Click through the rest of the screens and Install. This will take a while. At the end of installation the machine will automatically reboot
AND I've run into my [FIRST ISSUE](https://github.com/vtfox3/CCC-410-Capstone/issues/8#issuecomment-968175309) -- as documented in [[Issues in Project 2]]
* AD DS -> Active Directory Users and Computers -> mbs.local -> users -> new: user
  * Make an admin account: James Fox 
    * with full name James Fox (ADM)
    * logon name james.fox-adm
     * add user to account object "Domain Admins"
---

## Setting up Workstations on MBS.local network
**Make sure to put wks machines on LAN network adapter**
* wks1-mbs:
  * IP: 192.168.50.12
  * Netmask: 255.255.255.248
  * Default Gateway: 192.168.50.10
  * DNS: 192.168.50.11
* wks2-mbs:
  * IP: 192.168.50.13
  * Netmask: 255.255.255.248
  * Default Gateway: 192.168.50.10
  * DNS: 192.168.50.11

---

## SRV01 DNS manager
* Select DNS tab in server manager
  * select DNS manager
  * forward lookup zone -> mbs.local -> new host (A or AAAA) -> 

### vyos    
    * name: vyos
    * ip address: 192.168.50.10
    * uncheck then recheck "create associated pointer record" 
### srv01    
    * name: srv01-mbs
    * ip address: 192.168.50.11
    * uncheck then recheck "create associated pointer record"
### wks1
    * name: wks1-mbs
    * ip address: 192.168.50.12
    * uncheck then recheck "create associated pointer record"
### wks2
    * name: wks2-mbs
    * ip address: 192.168.50.13
    * uncheck then recheck "create associated pointer record"

### Joining domain

* Control Panel -> System and Security -> System -> computer name, domain, and workgroup settings "change settings"
* change domain to member of mbs.local domain and **Sign in with the domain admin user account you created**
WELCOME TO THE MBS.LOCAL DOMAIN!