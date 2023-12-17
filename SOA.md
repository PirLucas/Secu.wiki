meditechbelgica.be.zone
```
$TTL 86400
@	IN	SOA	soa.meditechbelgica.be. admin.meditechbelgica.be. (
	2023121601	; Serial
	3600		; Refresh
	1800		; Retry
	604800		; Expire
	86400 )		; Minimim TTL
;

; Define the nameserver
@	IN	NS soa.meditechbelgica.be.

; Define the Ip address for the nameserver
soa	IN	A	10.0.15.100 ; IP of DNS/SOA

; Define A record for the web server
www	IN	A	10.0.15.2
```