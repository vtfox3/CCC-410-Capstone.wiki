# Running VA on PC6 
## Backup data:
* Backed up important files and programs on external drive
* Backed up user bookmarks on this drive as well

---

## Scanning:
* Scanned individual machines with nmap ``` nmap 192.168.x.x -Pn ```
* I'm not going to post the results of this scan here but there are at least two ports open that are unnecessary. This will be fixed. 
* The same thing goes for Nikto scanning of these ports ``` Nikto -h 192.168.x.x -p xx ```
* The results of this are also documented but will not be shared within this Github

---

## Tips for next scans
* These scans take time, reading through and understanding the outputs take time as well. Run multiple boxes at once for a better use of time