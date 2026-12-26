Networking Basics Lab

Checked how my Windows laptop gets an IP address, reaches the default gateway, translates private to public IPs, resolves domain names, routes traffic, and opens a TCP connection on port 443.

Environment

• OS: Windows (CMD and PowerShell)
• Interface: Wi-Fi
• Privacy: Masked the last three bytes of the MAC address and the last two octets of the public IP

Commands and Results

1. ipconfig /all
	• DHCP enabled: Yes
	• Private IPv4: 192.168.100.142
	• Subnet mask: 255.255.255.0
	• Default gateway: 192.168.100.1
	• MAC address: AC-50-DE-xx-xx-xx
2. ping 192.168.100.1
	• Result: 4 sent, 3 received, 1 lost (25% loss)
	• TTL: 64
	• Latency: 40ms min, 64ms max, 49ms average (showed local Wi-Fi packet drop and jitter)
3. curl.exe ifconfig.me
	• Public IP: 103.141.x.x
	• Confirmed NAT between local IP 192.168.100.142 and the outbound address; the last octet also changed from .171 to .177 between runs
4. nslookup
	• Returned a Non-authoritative answer, served from the DNS resolver cache
5. tracert -d 8.8.8.8
	• Reached 8.8.8.8 in 11 hops
	• Hop 1 hit 192.168.100.1 (7ms), with private ISP hops at 2 (10.9.15.1) and 4 (172.29.253.9)
6. Test-NetConnection example.com -Port 443
	• Remote address: 172.66.147.243
	• Remote port: 443
	• Interface: Wi-Fi (192.168.100.142)
	• Result: TcpTestSucceeded: True
