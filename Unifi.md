To get SNMP stats from Unifi AP

https://community.ubnt.com/t5/UniFi-Wireless/4-7-5-Unifi-AC-Pro-SNMP-not-reporting-all-interfaces/td-p/1366828

snmpget -v1 -c public unifi-01 .1.3.6.1.2.1.2.1.0

snmpwalk -v1 -c public unifi-01 .1.3.6.1.2.1.2.2