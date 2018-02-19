* -c 9              # Count of 9 packets
* --scan 1-10 -S    # Scans ports 1 to 10 with SYN TCP packets
* -p 69 -S          # -p [Scan Port] 69 -S [with SYN TCP packets]
* --udp --rand-source --data 1  # Send random src UDP packets instead with data size of 1 byte
* --flood           # flooding at max speed 


*man page = http://www.hping.org/manpage.html

> hping is a command-line oriented TCP/IP packet assembler/analyzer. The interface is inspired to the ping(8) unix command, but hping isn't only able to send ICMP echo requests. It supports TCP, UDP, ICMP and RAW-IP protocols, has a traceroute mode, the ability to send files between a covered channel, and many other features. > 

_ was this project abandoned by the original founder and then forked and updated by others? or am I thinking of a similar ping type application? Maybe hping vs hping3?_

Salvatore Sanfilippo <antirez (at) invece.org