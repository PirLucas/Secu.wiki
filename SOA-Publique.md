<details>
<summary>
Pour resolv.conf
</summary>

```
nameserver 10.0.15.254
```
</details>


named.conf.options
```
options {
	directory "/var/cache/bind";

	// If there is a firewall between you and nameservers you want
	// to talk to, you may need to fix the firewall to allow multiple
	// ports to talk.  See http://www.kb.cert.org/vuls/id/800113

	recursion no;
	allow-recursion { none; };

	// DNSSEC settings - enable if you are using DNSSEC
	//dnssec-validation auto;
	
	// Security settings - hide version and hostname for security reasons
	version "not currently available";
	hostname none;

	auth-nxdomain no;    # conform to RFC1035
	listen-on-v6 { any; };
	listen-on { any; };

	// Specify which networks are allowed to query this server.
	// For a public DNS server; you might set this to any,
	allow-query { any; };
};

```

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
@	IN	A	10.0.15.2
www	IN	A	10.0.15.2
```