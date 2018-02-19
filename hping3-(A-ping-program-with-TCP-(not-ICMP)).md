* -c 9              # Count of 9 packets
* --scan 1-10 -S    # Scans ports 1 to 10 with SYN TCP packets
* -p 69 -S          # -p [Scan Port] 69 -S [with SYN TCP packets]
* --udp --rand-source --data 1  # Send random src UDP packets instead with data size of 1 byte
* --flood           # flooding at max speed 