_an oldie, but a goodie. sometimes you just need to keep it simple, stupid._
[nmap-man.pdf](https://github.com/beep-beep-boop/CEHv9/files/1738560/nmap-man.pdf)
> Nmap ("Network Mapper") is a free and open source (license) utility for network discovery and security auditing. Many systems and network administrators also find it useful for tasks such as network inventory, managing service upgrade schedules, and monitoring host or service uptime. Nmap uses raw IP packets in novel ways to determine what hosts are available on the network, what services (application name and version) those hosts are offering, what operating systems (and OS versions) they are running, what type of packet filters/firewalls are in use, and dozens of other characteristics. It was designed to rapidly scan large networks, but works fine against single hosts. Nmap runs on all major computer operating systems, and official binary packages are available for Linux, Windows, and Mac OS X. In addition to the classic command-line Nmap executable, the Nmap suite includes an advanced GUI and results viewer (Zenmap), a flexible data transfer, redirection, and debugging tool (Ncat), a utility for comparing scan results (Ndiff), and a packet generation and response analysis tool (Nping).

official website: https://nmap.org

Fyodor's Book (amazon):
https://www.amazon.com/dp/0979958717?tag=secbks-20

**Fyodor's NMAP talk (38 minutes)**
https://youtu.be/M-Uq7YSfZ4I

**NMAP man from terminal output**

**some flashcards online that are OK**
https://quizlet.com/57763247/ceh-nmap-switches-flash-cards/

NMAP CHEATSHEET (from https://hackertarget.com/nmap-cheatsheet-a-quick-reference-guide/ )

**NMAP Target Selection**
* Scan a single IP	# nmap 192.168.1.1
* Scan a host	        # nmap www.testhostname.com
* Scan a range of IPs	# nmap 192.168.1.1-20
* Scan a subnet	        # nmap 192.168.1.0/24
* Scan targets from a text file	# nmap -iL list-of-ips.txt

**NMAP Port Selection**
* Scan a single Port	# nmap -p 22 192.168.1.1
* Scan a range of ports	# nmap -p 1-100 192.168.1.1
* Scan 100 most common ports (Fast)	# nmap -F 192.168.1.1
* Scan all 65535 ports	# nmap -p- 192.168.1.1

**NMAP Port Scan Types**
* Scan using TCP connect	# nmap -sT 192.168.1.1
* Scan using TCP SYN scan (default)	# nmap -sS 192.168.1.1
* Scan UDP ports	# nmap -sU -p 123,161,162 192.168.1.1
* Scan selected ports - ignore discovery	# nmap -Pn -F 192.168.1.1

**Service and OS Detection**
* Detect OS and Services	nmap -A 192.168.1.1
* Standard service detection	nmap -sV 192.168.1.1
* More aggressive Service Detection	nmap -sV --version-intensity 5 192.168.1.1
* Lighter banner grabbing detection	nmap -sV --version-intensity 0 192.168.1.1

**NMAP Output Selection**
* Save default output to file	# nmap -oN outputfile.txt 192.168.1.1
* Save results as XML	# nmap -oX outputfile.xml 192.168.1.1
* Save results in a format for grep	# nmap -oG outputfile.txt 192.168.1.1
* Save in all formats	# nmap -oA outputfile 192.168.1.1

**Using NSE scripts**
* Scan using default safe scripts	nmap -sV -sC 192.168.1.1
* Get help for a script	nmap --script-help=ssl-heartbleed
* Scan using a specific NSE script	nmap -sV -p 443 –script=ssl-heartbleed.nse 192.168.1.1
* Scan with a set of scripts	nmap -sV --script=smb* 192.168.1.1

**SCAN For UDP Reflection DDoS**
* Scan for UDP DDOS reflectors	nmap –sU –A –PN –n –pU:19,53,123,161 –script=ntp-monlist,dns-recursion,snmp-sysdescr 192.168.1.0/24

> UDP based DDOS reflection attacks are a common problem that network defenders come up against. This is a handy Nmap command that will scan a target list for systems with open UDP services that allow these attacks to take place. Full details of the command and the background can be found on the Sans Institute Blog where it was first posted.

**HTTP service**
* Gather page titles from HTTP services	# nmap --script=http-title 192.168.1.0/24
* Get HTTP headers of web services	# nmap --script=http-headers 192.168.1.0/24
* Find web apps from known paths	# nmap --script=http-enum 192.168.1.0/24

**Detect Heardbleed**
*Heartbleed Testing	# nmap -sV -p 443 --script=ssl-heartbleed 192.168.1.0/24

**fromGitHubUser Optixal**
nmap -T4 -n -sS 192.168.0.1/24 # SYN
* Study -sT (tcp), -sS (syn), -sA (ack), -sF (fin), -sN (null), -sX (xmas), -sI (idle), -sU (udp), -sV (service detection), -O (OS detection)
* -sA: ACK - Filtered/Unfiltered - For detecting firewall, unfiltered (open/close) returns RST packet
* -sF: FIN - Closed/Open|Filtered - RST when closed, no response when open|filtered
* -sX: XMAS - FIN, PSH, URG - Same as FIN
* -sN: NULL - Same as FIN
* -sU: UDP - Open/Closed/Filtered/Open|Filtered - UDP response when open, ICMP type 3 code 3 (Port Unreachable) when closed, other ICMP when filtered, no response when open|filtered
* -sI <host:port>: IDLE - Stealth scan using zombie host and IP fragmentation ID