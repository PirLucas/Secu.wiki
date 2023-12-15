<details>
<summary>SW-02</summary>
<br>

```
!
! Last configuration change at 20:02:15 UTC Fri Dec 15 2023
!
version 15.2
service timestamps debug datetime msec
service timestamps log datetime msec
no service password-encryption
service compress-config
!
hostname SW-02
!
boot-start-marker
boot-end-marker
!
!
!
no aaa new-model
!
!
!
!
!
!         
!
!
ip cef
no ipv6 cef
!
!
!
spanning-tree mode pvst
spanning-tree extend system-id
!
!
! 
!
!
!
!
!
!
!
!
!
!
!         
!
interface GigabitEthernet0/0
 switchport trunk encapsulation dot1q
 switchport mode trunk
 negotiation auto
!
interface GigabitEthernet0/1
 switchport access vlan 20
 switchport mode access
 negotiation auto
!
interface GigabitEthernet0/2
 switchport access vlan 20
 switchport mode access
 negotiation auto
!
interface GigabitEthernet0/3
 negotiation auto
!
interface GigabitEthernet1/0
 negotiation auto
!
interface GigabitEthernet1/1
 negotiation auto
!
interface GigabitEthernet1/2
 negotiation auto
!
interface GigabitEthernet1/3
 negotiation auto
!
interface GigabitEthernet2/0
 negotiation auto
!
interface GigabitEthernet2/1
 negotiation auto
!
interface GigabitEthernet2/2
 negotiation auto
!
interface GigabitEthernet2/3
 negotiation auto
!
interface GigabitEthernet3/0
 negotiation auto
!         
interface GigabitEthernet3/1
 negotiation auto
!
interface GigabitEthernet3/2
 negotiation auto
!
interface GigabitEthernet3/3
 negotiation auto
!
interface Vlan20
 ip address 10.0.20.253 255.255.255.0
!
ip default-gateway 10.0.20.254
ip forward-protocol nd
!
ip http server
!
ip ssh server algorithm encryption aes128-ctr aes192-ctr aes256-ctr
ip ssh client algorithm encryption aes128-ctr aes192-ctr aes256-ctr
!
!
!
!         
!
!
control-plane
!
banner exec ^C
**************************************************************************
* IOSv is strictly limited to use for evaluation, demonstration and IOS  *
* education. IOSv is provided as-is and is not supported by Cisco's      *
* Technical Advisory Center. Any use or disclosure, in whole or in part, *
* of the IOSv Software or Documentation to any third party for any       *
* purposes is expressly prohibited except as otherwise authorized by     *
* Cisco in writing.                                                      *
**************************************************************************^C
banner incoming ^C
**************************************************************************
* IOSv is strictly limited to use for evaluation, demonstration and IOS  *
* education. IOSv is provided as-is and is not supported by Cisco's      *
* Technical Advisory Center. Any use or disclosure, in whole or in part, *
* of the IOSv Software or Documentation to any third party for any       *
* purposes is expressly prohibited except as otherwise authorized by     *
* Cisco in writing.                                                      *
**************************************************************************^C
banner login ^C
**************************************************************************
* IOSv is strictly limited to use for evaluation, demonstration and IOS  *
* education. IOSv is provided as-is and is not supported by Cisco's      *
* Technical Advisory Center. Any use or disclosure, in whole or in part, *
* of the IOSv Software or Documentation to any third party for any       *
* purposes is expressly prohibited except as otherwise authorized by     *
* Cisco in writing.                                                      *
**************************************************************************^C
!
line con 0
line aux 0
line vty 0 4
 login
!
!
end

```
</details>

<details>
<summary>SW-03</summary>
<br>

```
!
! Last configuration change at 20:02:15 UTC Fri Dec 15 2023
!
version 15.2
service timestamps debug datetime msec
service timestamps log datetime msec
no service password-encryption
service compress-config
!
hostname SW-02
!
boot-start-marker
boot-end-marker
!
!
!
no aaa new-model
!
!
!
!
!
!         
!
!
ip cef
no ipv6 cef
!
!
!
spanning-tree mode pvst
spanning-tree extend system-id
!
!
! 
!
!
!
!
!
!
!
!
!
!
!         
!
interface GigabitEthernet0/0
 switchport trunk encapsulation dot1q
 switchport mode trunk
 negotiation auto
!
interface GigabitEthernet0/1
 switchport access vlan 20
 switchport mode access
 negotiation auto
!
interface GigabitEthernet0/2
 switchport access vlan 20
 switchport mode access
 negotiation auto
!
interface GigabitEthernet0/3
 negotiation auto
!
interface GigabitEthernet1/0
 negotiation auto
!
interface GigabitEthernet1/1
 negotiation auto
!
interface GigabitEthernet1/2
 negotiation auto
!
interface GigabitEthernet1/3
 negotiation auto
!
interface GigabitEthernet2/0
 negotiation auto
!
interface GigabitEthernet2/1
 negotiation auto
!
interface GigabitEthernet2/2
 negotiation auto
!
interface GigabitEthernet2/3
 negotiation auto
!
interface GigabitEthernet3/0
 negotiation auto
!         
interface GigabitEthernet3/1
 negotiation auto
!
interface GigabitEthernet3/2
 negotiation auto
!
interface GigabitEthernet3/3
 negotiation auto
!
interface Vlan20
 ip address 10.0.20.253 255.255.255.0
!
ip default-gateway 10.0.20.254
ip forward-protocol nd
!
ip http server
!
ip ssh server algorithm encryption aes128-ctr aes192-ctr aes256-ctr
ip ssh client algorithm encryption aes128-ctr aes192-ctr aes256-ctr
!
!
!
!         
!
!
control-plane
!
banner exec ^C
**************************************************************************
* IOSv is strictly limited to use for evaluation, demonstration and IOS  *
* education. IOSv is provided as-is and is not supported by Cisco's      *
* Technical Advisory Center. Any use or disclosure, in whole or in part, *
* of the IOSv Software or Documentation to any third party for any       *
* purposes is expressly prohibited except as otherwise authorized by     *
* Cisco in writing.                                                      *
**************************************************************************^C
banner incoming ^C
**************************************************************************
* IOSv is strictly limited to use for evaluation, demonstration and IOS  *
* education. IOSv is provided as-is and is not supported by Cisco's      *
* Technical Advisory Center. Any use or disclosure, in whole or in part, *
* of the IOSv Software or Documentation to any third party for any       *
* purposes is expressly prohibited except as otherwise authorized by     *
* Cisco in writing.                                                      *
**************************************************************************^C
banner login ^C
**************************************************************************
* IOSv is strictly limited to use for evaluation, demonstration and IOS  *
* education. IOSv is provided as-is and is not supported by Cisco's      *
* Technical Advisory Center. Any use or disclosure, in whole or in part, *
* of the IOSv Software or Documentation to any third party for any       *
* purposes is expressly prohibited except as otherwise authorized by     *
* Cisco in writing.                                                      *
**************************************************************************^C
!
line con 0
line aux 0
line vty 0 4
 login
!
!
end
```
</details>


<details>
<summary>FW-01</summary>
<br>

```xml
<?xml version="1.0"?>
<pfsense>
	<version>23.3</version>
	<lastchange></lastchange>
	<system>
		<optimization>normal</optimization>
		<hostname>FW-01</hostname>
		<domain>formation.lab</domain>
		<group>
			<name>all</name>
			<description><![CDATA[All Users]]></description>
			<scope>system</scope>
			<gid>1998</gid>
			<member>0</member>
		</group>
		<group>
			<name>admins</name>
			<description><![CDATA[System Administrators]]></description>
			<scope>system</scope>
			<gid>1999</gid>
			<member>0</member>
			<priv>page-all</priv>
		</group>
		<user>
			<name>admin</name>
			<descr><![CDATA[System Administrator]]></descr>
			<scope>system</scope>
			<groupname>admins</groupname>
			<sha512-hash>$6$11c32b48b6beed58$pRfzPhqaAeAxQhkz.6N4TbOeAFe9/oau7UGKzNo9iZA91fDTuUNeIcPvnyz72SpMJ4wrWMcHH9t7jY3QIQPEQ.</sha512-hash>
			<uid>0</uid>
			<priv>user-shell-access</priv>
		</user>
		<nextuid>2000</nextuid>
		<nextgid>2000</nextgid>
		<timeservers>2.pfsense.pool.ntp.org</timeservers>
		<webgui>
			<protocol>https</protocol>
			<loginautocomplete></loginautocomplete>
			<ssl-certref>6566089bc12eb</ssl-certref>
			<althostnames></althostnames>
			<dashboardcolumns>2</dashboardcolumns>
			<webguicss>pfSense.css</webguicss>
			<logincss>1e3f75;</logincss>
		</webgui>
		<disablenatreflection>yes</disablenatreflection>
		<disablesegmentationoffloading></disablesegmentationoffloading>
		<disablelargereceiveoffloading></disablelargereceiveoffloading>
		<ipv6allow></ipv6allow>
		<maximumtableentries>400000</maximumtableentries>
		<powerd_ac_mode>hadp</powerd_ac_mode>
		<powerd_battery_mode>hadp</powerd_battery_mode>
		<powerd_normal_mode>hadp</powerd_normal_mode>
		<bogons>
			<interval>monthly</interval>
		</bogons>
		<hn_altq_enable></hn_altq_enable>
		<ssh></ssh>
		<already_run_config_upgrade></already_run_config_upgrade>
		<timezone>Etc/UTC</timezone>
		<language>en_US</language>
		<dnsserver>8.8.8.8</dnsserver>
		<dnsserver>1.1.1.1</dnsserver>
		<dns1gw>none</dns1gw>
		<dns2gw>none</dns2gw>
	</system>
	<interfaces>
		<wan>
			<enable></enable>
			<if>em0</if>
			<descr><![CDATA[em0_WAN]]></descr>
			<spoofmac></spoofmac>
			<alias-address></alias-address>
			<alias-subnet>32</alias-subnet>
			<blockpriv></blockpriv>
			<blockbogons></blockbogons>
			<ipaddr>dhcp</ipaddr>
			<dhcphostname></dhcphostname>
			<dhcprejectfrom></dhcprejectfrom>
			<adv_dhcp_pt_timeout></adv_dhcp_pt_timeout>
			<adv_dhcp_pt_retry></adv_dhcp_pt_retry>
			<adv_dhcp_pt_select_timeout></adv_dhcp_pt_select_timeout>
			<adv_dhcp_pt_reboot></adv_dhcp_pt_reboot>
			<adv_dhcp_pt_backoff_cutoff></adv_dhcp_pt_backoff_cutoff>
			<adv_dhcp_pt_initial_interval></adv_dhcp_pt_initial_interval>
			<adv_dhcp_pt_values>SavedCfg</adv_dhcp_pt_values>
			<adv_dhcp_send_options></adv_dhcp_send_options>
			<adv_dhcp_request_options></adv_dhcp_request_options>
			<adv_dhcp_required_options></adv_dhcp_required_options>
			<adv_dhcp_option_modifiers></adv_dhcp_option_modifiers>
			<adv_dhcp_config_advanced></adv_dhcp_config_advanced>
			<adv_dhcp_config_file_override></adv_dhcp_config_file_override>
			<adv_dhcp_config_file_override_path></adv_dhcp_config_file_override_path>
		</wan>
		<lan>
			<if>em1</if>
			<enable></enable>
			<descr><![CDATA[LAN]]></descr>
			<ipaddr>10.0.10.1</ipaddr>
			<subnet>24</subnet>
			<spoofmac></spoofmac>
		</lan>
		<opt1>
			<descr><![CDATA[em2_TOFW02]]></descr>
			<if>em2</if>
			<spoofmac></spoofmac>
			<enable></enable>
			<ipaddr>10.0.11.254</ipaddr>
			<subnet>30</subnet>
		</opt1>
		<opt2>
			<descr><![CDATA[em3_TOFW03]]></descr>
			<if>em3</if>
			<spoofmac></spoofmac>
			<enable></enable>
			<ipaddr>10.0.13.254</ipaddr>
			<subnet>30</subnet>
		</opt2>
	</interfaces>
	<staticroutes>
		<route>
			<network>10.0.12.0/24</network>
			<gateway>FW02_em0</gateway>
			<descr></descr>
		</route>
		<route>
			<network>10.0.14.0/24</network>
			<gateway>FW03_em0</gateway>
			<descr></descr>
		</route>
		<route>
			<network>10.0.90.0/24</network>
			<gateway>FW02_em0</gateway>
			<descr></descr>
		</route>
		<route>
			<network>10.0.20.0/24</network>
			<gateway>FW02_em0</gateway>
			<descr></descr>
		</route>
		<route>
			<network>10.0.30.0/24</network>
			<gateway>FW02_em0</gateway>
			<descr></descr>
		</route>
	</staticroutes>
	<dhcpd></dhcpd>
	<dhcpdv6></dhcpdv6>
	<snmpd>
		<syslocation></syslocation>
		<syscontact></syscontact>
		<rocommunity>public</rocommunity>
	</snmpd>
	<diag>
		<ipv6nat>
			<ipaddr></ipaddr>
		</ipv6nat>
	</diag>
	<syslog>
		<filterdescriptions>1</filterdescriptions>
	</syslog>
	<nat>
		<outbound>
			<mode>automatic</mode>
		</outbound>
	</nat>
	<filter>
		<rule>
			<id></id>
			<tracker>1702564175</tracker>
			<type>block</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>icmp</protocol>
			<icmptype>any</icmptype>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr><![CDATA[Anti-Smurfing]]></descr>
			<updated>
				<time>1702564175</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702564175</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1701263201</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<log></log>
			<descr><![CDATA[DEBUG-ALLOW ANY]]></descr>
			<updated>
				<time>1701263201</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
			<created>
				<time>1701263201</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702478855</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>10.0.0.0/16</address>
			</source>
			<destination>
				<any></any>
				<port>443</port>
			</destination>
			<descr><![CDATA[vers internet https]]></descr>
			<updated>
				<time>1702478855</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702478855</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702478822</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>10.0.0.0/16</address>
			</source>
			<destination>
				<any></any>
				<port>80</port>
			</destination>
			<descr><![CDATA[vers internet http]]></descr>
			<updated>
				<time>1702478822</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702478822</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702478774</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>icmp</protocol>
			<icmptype>echoreq</icmptype>
			<source>
				<address>10.0.0.0/16</address>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr><![CDATA[ping request to internet]]></descr>
			<updated>
				<time>1702478774</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702478774</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702478739</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<address>10.0.0.0/16</address>
			</source>
			<destination>
				<address>1.1.1.1</address>
				<port>53</port>
			</destination>
			<descr><![CDATA[dns request to secondary dns]]></descr>
			<updated>
				<time>1702478739</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702478739</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702478704</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<address>10.0.0.0/16</address>
			</source>
			<destination>
				<address>8.8.8.8</address>
				<port>53</port>
			</destination>
			<descr><![CDATA[dns request to default dns]]></descr>
			<updated>
				<time>1702478704</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702478704</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702478640</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>10.0.0.0/16</address>
			</source>
			<destination>
				<any></any>
				<port>123</port>
			</destination>
			<descr><![CDATA[NTP requests]]></descr>
			<updated>
				<time>1702478640</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702478640</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1701263160</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<log></log>
			<descr><![CDATA[DEBUG-ALLOW ANY]]></descr>
			<created>
				<time>1701263160</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
			<updated>
				<time>1701263213</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
			<disabled></disabled>
		</rule>
		<rule>
			<id></id>
			<tracker>1701351220</tracker>
			<type>pass</type>
			<interface>opt2</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<log></log>
			<descr><![CDATA[DEBUG-ALLOW ANY]]></descr>
			<updated>
				<time>1701351220</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</updated>
			<created>
				<time>1701351220</time>
				<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
			</created>
		</rule>
		<separator>
			<lan></lan>
			<opt1></opt1>
			<wan></wan>
			<opt2></opt2>
		</separator>
	</filter>
	<shaper></shaper>
	<ipsec>
		<client></client>
	</ipsec>
	<aliases></aliases>
	<proxyarp></proxyarp>
	<cron>
		<item>
			<minute>*/1</minute>
			<hour>*</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/sbin/newsyslog</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>3</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/etc/rc.periodic daily</command>
		</item>
		<item>
			<minute>15</minute>
			<hour>4</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>6</wday>
			<who>root</who>
			<command>/etc/rc.periodic weekly</command>
		</item>
		<item>
			<minute>30</minute>
			<hour>5</hour>
			<mday>1</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/etc/rc.periodic monthly</command>
		</item>
		<item>
			<minute>1,31</minute>
			<hour>0-5</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 adjkerntz -a</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>3</hour>
			<mday>1</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.update_bogons.sh</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>1</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.dyndns.update</command>
		</item>
		<item>
			<minute>*/60</minute>
			<hour>*</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /usr/local/sbin/expiretable -v -t 3600 virusprot</command>
		</item>
		<item>
			<minute>30</minute>
			<hour>12</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.update_urltables</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>0</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.update_pkg_metadata</command>
		</item>
	</cron>
	<wol></wol>
	<rrd>
		<enable></enable>
	</rrd>
	<widgets>
		<sequence>system_information:col1:open:0,disks:col1:open:0,netgate_services_and_support:col2:open:0,interfaces:col2:open:0,log:col2:open:0</sequence>
		<period>10</period>
	</widgets>
	<openvpn></openvpn>
	<dnshaper></dnshaper>
	<unbound>
		<enable></enable>
		<dnssec></dnssec>
		<active_interface></active_interface>
		<outgoing_interface></outgoing_interface>
		<custom_options></custom_options>
		<hideidentity></hideidentity>
		<hideversion></hideversion>
		<dnssecstripped></dnssecstripped>
	</unbound>
	<vlans></vlans>
	<qinqs></qinqs>
	<gateways>
		<gateway_item>
			<interface>wan</interface>
			<gateway>dynamic</gateway>
			<name>WAN_DHCP6</name>
			<weight>1</weight>
			<ipprotocol>inet6</ipprotocol>
			<descr><![CDATA[Interface WAN_DHCP6 Gateway]]></descr>
			<gw_down_kill_states></gw_down_kill_states>
			<disabled></disabled>
		</gateway_item>
		<gateway_item>
			<interface>opt1</interface>
			<gateway>10.0.11.253</gateway>
			<name>FW02_em0</name>
			<weight>1</weight>
			<ipprotocol>inet</ipprotocol>
			<descr></descr>
			<gw_down_kill_states></gw_down_kill_states>
		</gateway_item>
		<gateway_item>
			<interface>opt2</interface>
			<gateway>10.0.13.253</gateway>
			<name>FW03_em0</name>
			<weight>1</weight>
			<ipprotocol>inet</ipprotocol>
			<descr></descr>
			<gw_down_kill_states></gw_down_kill_states>
		</gateway_item>
		<defaultgw4>EM0_WAN_DHCP</defaultgw4>
		<defaultgw6>-</defaultgw6>
	</gateways>
	<dnsmasq></dnsmasq>
	<ntpd></ntpd>
	<cert>
		<refid>6566089bc12eb</refid>
		<descr><![CDATA[webConfigurator default (6566089bc12eb)]]></descr>
		<type>server</type>
		<crt>LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUVsRENDQTN5Z0F3SUJBZ0lJRXhEeGY5a0g1NU13RFFZSktvWklodmNOQVFFTEJRQXdXakU0TURZR0ExVUUKQ2hNdmNHWlRaVzV6WlNCM1pXSkRiMjVtYVdkMWNtRjBiM0lnVTJWc1ppMVRhV2R1WldRZ1EyVnlkR2xtYVdOaApkR1V4SGpBY0JnTlZCQU1URlhCbVUyVnVjMlV0TmpVMk5qQTRPV0pqTVRKbFlqQWVGdzB5TXpFeE1qZ3hOVE0wCk5URmFGdzB5TkRFeU16QXhOVE0wTlRGYU1Gb3hPREEyQmdOVkJBb1RMM0JtVTJWdWMyVWdkMlZpUTI5dVptbG4KZFhKaGRHOXlJRk5sYkdZdFUybG5ibVZrSUVObGNuUnBabWxqWVhSbE1SNHdIQVlEVlFRREV4VndabE5sYm5ObApMVFkxTmpZd09EbGlZekV5WldJd2dnRWlNQTBHQ1NxR1NJYjNEUUVCQVFVQUE0SUJEd0F3Z2dFS0FvSUJBUUM0CjljdXFqZVpTOEZYb2JMUnkwVW15dHJ3MEM0SXFCYXdISDhZYStuTXNaUHF4OUp1eGVWbW96NzhMQzJzRFduQ2oKSzZRQU5yWnlZQ2g3OTM1NEJ6dThNa2NJVG4rVWRnVGtwSWc1aW8yaS9qcmN4QzBhWk1VMDNVSUlQRnFZTUcvRgp3dkdyQlZBWWwwSlRvTDZ3akFkQlFQQVBVUUMrbnhDSm5iZ1ZYdkdBS0I4cVRiNEdnVG4xaXprWHhSdDZPcVF4CkZhcHlNRmFkZ0RoajdtQTkwVFg5dmd2SmZJVnd6MTBCZHBIR3ZERzIrUFdOU2ZSbHQ1VktqcVVDckRzVzdGWHUKQ0h3UzM5Rmdqd2x6MjlMZ0Ztc3BYaVpNVU9ubzNuTnpNYVhzSE5VekMrQ0M3ZXI0WUQzbzF1RkMwTmliSHJkdAp5cktzMUFSQ2JKSERwNzhsaU1QTkFnTUJBQUdqZ2dGY01JSUJXREFKQmdOVkhSTUVBakFBTUJFR0NXQ0dTQUdHCitFSUJBUVFFQXdJR1FEQUxCZ05WSFE4RUJBTUNCYUF3TXdZSllJWklBWWI0UWdFTkJDWVdKRTl3Wlc1VFUwd2cKUjJWdVpYSmhkR1ZrSUZObGNuWmxjaUJEWlhKMGFXWnBZMkYwWlRBZEJnTlZIUTRFRmdRVU5UVFRDZFJaYnoyNQpUVHlWaXFkTnFaWTNXb1l3Z1lzR0ExVWRJd1NCZ3pDQmdJQVVOVFRUQ2RSWmJ6MjVUVHlWaXFkTnFaWTNXb2FoClhxUmNNRm94T0RBMkJnTlZCQW9UTDNCbVUyVnVjMlVnZDJWaVEyOXVabWxuZFhKaGRHOXlJRk5sYkdZdFUybG4KYm1Wa0lFTmxjblJwWm1sallYUmxNUjR3SEFZRFZRUURFeFZ3WmxObGJuTmxMVFkxTmpZd09EbGlZekV5WldLQwpDQk1ROFgvWkIrZVRNQ2NHQTFVZEpRUWdNQjRHQ0NzR0FRVUZCd01CQmdnckJnRUZCUWNEQWdZSUt3WUJCUVVJCkFnSXdJQVlEVlIwUkJCa3dGNElWY0daVFpXNXpaUzAyTlRZMk1EZzVZbU14TW1WaU1BMEdDU3FHU0liM0RRRUIKQ3dVQUE0SUJBUUEyZFNXZnNSOHJsT1BvNlErYlJ4RnpzM0xqT3ZNSGRIZFJJZ3pSaC8yWE0rbzdJcUtmaHlYQQp6bzFZMXNObjVkTXVuVXQvTW1rSmlkeE05ZlFDL3gxeFUvdnFBVWdXckFyU3czREYwMWVEZDNWM0NlR2hoRDJnCjNqcURITWk5dWN4Q1BQakVNald6dTNIWVYrSjloUGdQK0M1MGRUYXp4WkVZbHJzd2NabG1GcG90WlhOSjlidjUKYnNWVDZoZlpNbElxZi9OQytaaDB2RUNPazdjekJsRU5EblFhOThtUXI0NXg0bVRUeVM2emJRak1jTExQVWlhTAp2SWFNMDA3Tkg5by9hQ3NKKzh3YUF5YXhkVi9zVEEzejQ1QnZ4SmhWUmxyVWlONGNLSmRTUlRMQ1hRQUR2cmdxCjVqa2FOK1JLTTI0ck92WkN1azhvL2ZPVDhPT29qUFUwCi0tLS0tRU5EIENFUlRJRklDQVRFLS0tLS0K</crt>
		<prv>LS0tLS1CRUdJTiBQUklWQVRFIEtFWS0tLS0tCk1JSUV2Z0lCQURBTkJna3Foa2lHOXcwQkFRRUZBQVNDQktnd2dnU2tBZ0VBQW9JQkFRQzQ5Y3VxamVaUzhGWG8KYkxSeTBVbXl0cncwQzRJcUJhd0hIOFlhK25Nc1pQcXg5SnV4ZVZtb3o3OExDMnNEV25Daks2UUFOclp5WUNoNwo5MzU0Qnp1OE1rY0lUbitVZGdUa3BJZzVpbzJpL2pyY3hDMGFaTVUwM1VJSVBGcVlNRy9Gd3ZHckJWQVlsMEpUCm9MNndqQWRCUVBBUFVRQytueENKbmJnVlh2R0FLQjhxVGI0R2dUbjFpemtYeFJ0Nk9xUXhGYXB5TUZhZGdEaGoKN21BOTBUWDl2Z3ZKZklWd3oxMEJkcEhHdkRHMitQV05TZlJsdDVWS2pxVUNyRHNXN0ZYdUNId1MzOUZnandsegoyOUxnRm1zcFhpWk1VT25vM25Oek1hWHNITlV6QytDQzdlcjRZRDNvMXVGQzBOaWJIcmR0eXJLczFBUkNiSkhECnA3OGxpTVBOQWdNQkFBRUNnZ0VBQmZhZXoydnR6aVREa0UvWTdZN0Q0b2d6dnpYVHg0a1JSOVdGYko5QWtXRGMKR0ZxN25sZzhSTTRWNmNRL2VnY3pkSDlXdFU4T1NOZkMxbVJmWm4xTk5yOGtQU2RTdzdXZWFNVEpRNW10QVdGVApBb1Vzc3hvbXBaS3dxMVZPMG5OVlZ6bjIwcjNFSEZiY0k1Z2VMZEVGOXR1aUljeEp5dHVVQyt2UzRKV0VFYzZyClVsLzU1bUJlZWhMQWdJS2RGaWRvMTlZMERUS2JLaHFYanRQVUpqZnV1UnlXaFl1ZXhiMVB5M2g2UHVXaTBpbjIKRHBzZTVXZmlsZHRXVjdJMERmT2ppTVhRN21MNnpKVXRGMCtyQkVPR2NPemRlczg4eEVPVnUxcCtiQkJUcERtZQphK0JiVHZsbmFVSmtsVkRtVjltNC9UOVhra095SktNaDBqYWU5U2RoWVFLQmdRRGJKR0NXSEVEbVo5OU5wa25xCkh1RExMMFpMQjN4VUFuQTcwa1J2cnBNdGZ3aGVtZVZUUzBMMkJxS3pZVTZ6YVFIbzhQcUhTOERtc05qVStzYkUKc0s2YnIvanJPa2wzTXpydmFiVGZNUkRlOTFpb2c2RjVLRXp4L2gwQWdQQTJ1ZG1ia2d4bkdLSkdrM0Uxd3FPcworYTFqNEk4VW5YZzhXYzdDRFpvU1BzT2N1UUtCZ1FEWUVhUnVCVnQ3bWg5dWdEK0RLaG9lNGk3Yk1Eb1ZxWUpsCnpUbWh6YUNLQVFqVlJaK2pZZjZXSXFlUGVxVGxNRzMvRi96YjVPeWdrK2QyUUVuUEVOMDZ2TjRNcEVKZWwzYU0KbDgrdVJUQWIxSkx6ZHZDc1RMT3IvWGs3VnpiVTdSd2tERW50bWh6bm44OVdBQzJ5UTRvdXVXb0txWTVmeTk2UwoyWCtLUjBvZHRRS0JnRkNFdlRocWlTNGZYRjBiakcwSmkyOGNuNmRSeU16VldJZWlhcUxlY2hWMVo0M2EzZmdNCjN6Mm1rb0YyYjRSY1FPZG1JNmN5bmw0ay9JYkUzZVBIUjJETTk1ajJnYWZhbXZ6OHlnaDM3c3I5OXdWejJCQzgKVGdsY1pTdWFOS2puQUoyNHUvWGxoenFIVWtGK2tzVXJ1Qm5LbU1mcVZCTllyQytBNyt0a1JGdUJBb0dCQU1hUAo5LzhQdDFHd2dvQW5KYmJoUXgzc21FamdXaEM4TlZSZXREN28zRWJXeW9wTU1IZVNQOGN6VTY4OGN6c1lOWTIvCk9xWE9ERk5KZU9Xb0VPeFV3Q29SbFRJaTVjZE9CQ2tSL2s1VjBPOVNmRFYzc1pkMTZZditKYUlOOVJyYVNBa3MKcmVmSHdCWndPN2I1OVFTa291RnJqWEw4L1JVMkluWHJvUlN2alFJZEFvR0JBSWVFbHVOb0tkSG02RTk5Q3drZApoWjlQbzVPelZlTldtSXNPWXNobFBYeXFlY09RdnUyMEh5Y3VXc0FCU2pBQi9mL0R0SWxHMnZucUw4MWhIWU5mCm9HZUl6OWJhTGQvVU1xM2ZMMlZZQzBpS1VETnduV0FpeUp4aXRVMzRPQlN1Rk9FMmlXYXYzYVdCZUNvS0tZZHEKSGs4YWZ5Q280c2M2MDhscGhLVHFXc2lOCi0tLS0tRU5EIFBSSVZBVEUgS0VZLS0tLS0K</prv>
	</cert>
	<revision>
		<time>1702650920</time>
		<description><![CDATA[admin@10.0.10.10 (Local Database): System - Gateways: save default gateway]]></description>
		<username><![CDATA[admin@10.0.10.10 (Local Database)]]></username>
	</revision>
	<ppps></ppps>
</pfsense>
```
</details>

<details>
<summary>CSW1</summary>
<br>

```
!
version 12.4
service timestamps debug datetime msec
service timestamps log datetime msec
no service password-encryption
!
hostname CSW1
!
boot-start-marker
boot-end-marker
!
!
no aaa new-model
memory-size iomem 5
no ip icmp rate-limit unreachable
ip cef
!
!
!
!
no ip domain lookup
!
multilink bundle-name authenticated
!
!
!
!
!
!
!
!
!
!
!
!
!
!
!
!
!
!
!
!
!
archive
 log config
  hidekeys
! 
!
!
!
ip tcp synwait-time 5
!
!
!
!
interface FastEthernet0/0
 no ip address
 shutdown
 duplex auto
 speed auto
!
interface FastEthernet0/1
 no ip address
 shutdown
 duplex auto
 speed auto
!
interface FastEthernet1/0
!
interface FastEthernet1/1
!
interface FastEthernet1/2
!
interface FastEthernet1/3
!
interface FastEthernet1/4
!
interface FastEthernet1/5
!
interface FastEthernet1/6
!
interface FastEthernet1/7
!
interface FastEthernet1/8
!
interface FastEthernet1/9
!
interface FastEthernet1/10
!
interface FastEthernet1/11
!         
interface FastEthernet1/12
!
interface FastEthernet1/13
!
interface FastEthernet1/14
!
interface FastEthernet1/15
!
interface Vlan1
 no ip address
!
interface Vlan20
 ip address 10.0.20.254 255.255.255.0
!
interface Vlan30
 ip address 10.0.30.254 255.255.255.0
!
ip forward-protocol nd
!
!
no ip http server
no ip http secure-server
!         
no cdp log mismatch duplex
!
!
!
!
!
!
control-plane
!
!
!
!
!
!
!
!
!
!
line con 0
 exec-timeout 0 0
 privilege level 15
 logging synchronous
line aux 0
 exec-timeout 0 0
 privilege level 15
 logging synchronous
line vty 0 4
 login
!
!
end
```
</details>