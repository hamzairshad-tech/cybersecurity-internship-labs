ARP & Wireshark

## 1. Gateway ping and ARP
~~~powershell
ipconfig
ping -n 1 [GATEWAY_IP]
arp -a [GATEWAY_IP]
arp -a
~~~

~~~text
Reply from [GATEWAY_IP]: bytes=32 time=10ms TTL=64
Packets: Sent = 1, Received = 1, Lost = 0 (0% loss)

Interface: [LOCAL_IP] --- 0x3
  Internet Address      Physical Address      Type
  [GATEWAY_IP]          [ROUTER_MAC]          dynamic
  [BROADCAST_IP]        ff-ff-ff-ff-ff-ff     static
  224.0.0.22            01-00-5e-00-00-16     static
  224.0.0.251           01-00-5e-00-00-fb     static
  224.0.0.252           01-00-5e-00-00-fc     static
  239.255.255.250       01-00-5e-7f-ff-fa     static
  255.255.255.255       ff-ff-ff-ff-ff-ff     static
~~~

## 2. example.com DNS & port 443
~~~powershell
Test-NetConnection -ComputerName example.com -Port 443
~~~

~~~text
ComputerName     : example.com
RemoteAddress    : [DEST_IP_1]
RemotePort       : 443
InterfaceAlias   : Wi-Fi
SourceAddress    : [LOCAL_IP]
TcpTestSucceeded : True
~~~

Wireshark filters: `dns.qry.name == "example.com"` and `ip.addr == [DEST_IP_1] && tcp.port == 443`

~~~text
[LOCAL_IP] -> [GATEWAY_IP]  DNS  Standard query A example.com
[GATEWAY_IP] -> [LOCAL_IP]  DNS  Standard query response A [DEST_IP_1] A [DEST_IP_2]
[LOCAL_IP] -> [GATEWAY_IP]  DNS  Standard query AAAA example.com
[GATEWAY_IP] -> [LOCAL_IP]  DNS  Standard query response AAAA [DEST_IPV6_1] AAAA [DEST_IPV6_2]

[LOCAL_IP]:49218  -> [DEST_IP_1]:443  TCP  [SYN] Seq=0
[DEST_IP_1]:443   -> [LOCAL_IP]:49218 TCP  [SYN, ACK] Seq=0 Ack=1
[LOCAL_IP]:49218  -> [DEST_IP_1]:443  TCP  [ACK] Seq=1 Ack=1
[LOCAL_IP]:49218  -> [DEST_IP_1]:443  TCP  [FIN, ACK] Seq=1 Ack=1
[DEST_IP_1]:443   -> [LOCAL_IP]:49218 TCP  [FIN, ACK] Seq=1 Ack=2
[LOCAL_IP]:49218  -> [DEST_IP_1]:443  TCP  [ACK] Seq=2 Ack=2
~~~

## 3. cloudflare.com check
~~~powershell
arp -a [GATEWAY_IP]
Test-NetConnection cloudflare.com -Port 443
~~~

~~~text
Interface: [LOCAL_IP] --- 0x3
  Internet Address      Physical Address      Type
  [GATEWAY_IP]          [ROUTER_MAC]          dynamic

ComputerName     : cloudflare.com
RemoteAddress    : [CF_IP]
RemotePort       : 443
InterfaceAlias   : Wi-Fi
SourceAddress    : [LOCAL_IP]
TcpTestSucceeded : True
~~~

Wireshark filters: `dns.qry.name == "cloudflare.com"` and `ip.addr == [CF_IP] && tcp.port == 443`

~~~text
537  70.757268100  0.008383300  [GATEWAY_IP]  [LOCAL_IP]  DNS  130  Standard query response 0x365e AAAA cloudflare.com AAAA [CF_IPV6_1] AAAA [CF_IPV6_2]
497  70.038564700  0.000086600  [LOCAL_IP]    [CF_IP]     TCP  54   57916 -> 443 [ACK] Seq=2 Ack=2 Win=65280 Len=0
~~~
