After the scans using nikto and burp resulted in little to no information, I realized I needed to get a copy of nessus (free for one week) to scan these machines with. 

## Installing nessus on kali: 
* [Follow these instructions](https://computingforgeeks.com/install-nessus-vulnerability-scanner-on-kali-linux/) 
## make sure nessusd is running 
* ``` sudo systemctl status nessusd ```
* connect to nessus client through web browser ``` https://10.0.x.x:8834 ```
* log into nessus account with user pword and activation key
## start a new scan
* input the ip of the machine(s) targeted, start scan, and wait
* when it's done, export the results as a pdf
