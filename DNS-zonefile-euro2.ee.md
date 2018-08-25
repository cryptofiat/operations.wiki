DNS registrar for euro20.ee

https://admin.veebimajutus.ee/


Curren Zone File

```
$TTL 1800
@	1800	IN	SOA	ns.elkdata.ee. hostmaster.ns.elkdata.ee. (
			2018082505	; serial YYYYMMDDss
			10800		; refresh
			1800		; retry
			604800		; expire
			1800 )		; minimum TTL
@	1800	IN	NS	ns.elkdata.ee.
@	1800	IN	NS	ns2.elkdata.ee.
@	1800	IN	NS	ns3.elkdata.net.

; euro2.ee entries
@               	1800	IN	A	192.241.251.85
account-identity	1800	IN	A	52.211.157.152
bank-gateway    	1800	IN	A	34.251.243.215
big-parity      	1800	IN	CNAME	parity.euro2.ee.
eth             	1800	IN	CNAME	parity.euro2.ee.
id              	1800	IN	CNAME	account-identity.euro2.ee.
parity          	1800	IN	A	52.209.212.57
sprayer-bot     	1800	IN	A	34.249.244.130
teller          	1800	IN	CNAME	bank-gateway.euro2.ee.
transfer-info   	1800	IN	CNAME	wallet-server.euro2.ee.
wallet          	1800	IN	CNAME	wallet-server.euro2.ee.
wallet-client   	1800	IN	CNAME	wallet-server.euro2.ee.
wallet-server   	1800	IN	A	52.210.105.75
www             	1800	IN	CNAME	euro2.ee.
```