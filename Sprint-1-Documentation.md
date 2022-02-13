## Vulnerability Assessment
* Configured a new Kali box on my laptop via virtualbox
* installed [burpsuite](https://www.kali.org/tools/burpsuite/) - well not really, turns out it comes prepackaged with the newest version of Kali
* refreshed my memory on vulnerability assessment etiquette / procedure (many youtube videos and websites were used)  
* got a usb to ethernet adapter, when I went to use it, it didn't work so I returned to Best Buy to exchange it, they didn't have any others (somehow?) so I bought one on Amazon  
  
**update - Amazon says it will be here on the 16th of Feb - keeps being pushed back, screw it, I'm installing VB and Kali on one of the work computers and running VA on Friday 2/10). I will record a video of myself doing so at this time**  

My goal was to get all of this done much earlier but it looks like the VA will be happening very close to the end of Sprint 1. This means that the actual analysis and presentation to my client of the vulnerabilities that are found will have to happen during Sprint 2.

---

### Practice Vuln Assessment in test environment

After messing around with burpsuite, I'll likely end up switching to [Nikto](https://cirt.net/Nikto2), as this seems to be more geared towards what I'm trying to accomplish:
1. To install: 
* ``` sudo apt update && upgrade ```
* ``` sudo apt install nikto ```
2. To run:
* ``` nikto -h ``` - displays all commands and their functions, pretty easy to work from here

Practiced with nikto and burpsuite on local environment (bridged from my kali box to my laptop, and on my home network). I will practice on the foster network at school before I conduct the vulnerability assessment (likely next weekend 2/19 - 2/20, assuming the meeting goes well and I'm able to back up computers in that timeframe)
## Meeting with client / manager
## Lastpass
* continued revising passwords used within LP to randomly generated ones