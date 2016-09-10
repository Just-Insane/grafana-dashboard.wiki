FreeNAS SNMP (DISK USAGE):

**Guide**
 
''%%dalton:~ user$ snmpget -v2c -c public nas1 HOST-RESOURCES-MIB::hrStorageDescr.13%%''
''%%HOST-RESOURCES-MIB::hrStorageDescr.13 = STRING: /mnt/vol3, type: zfs, dev: vol3%%''
 
''dalton:~ user$ snmpget -v2c -c public nas1 HOST-RESOURCES-MIB::hrStorageType.13''
''HOST-RESOURCES-MIB::hrStorageType.13 = OID: HOST-RESOURCES-TYPES::hrFSOther''
 
dalton:~ user$ snmpget -v2c -c public nas1 HOST-RESOURCES-MIB::hrStorageAllocationUnits.13
HOST-RESOURCES-MIB::hrStorageAllocationUnits.13 = INTEGER: 16384 Bytes
 
dalton:~ user$ snmpget -v2c -c public nas1 HOST-RESOURCES-MIB::hrStorageSize.13
HOST-RESOURCES-MIB::hrStorageSize.13 = INTEGER: 1823883035
 
dalton:~ user$ snmpget -v2c -c public nas1 HOST-RESOURCES-MIB::hrStorageUsed.13
HOST-RESOURCES-MIB::hrStorageUsed.13 = INTEGER: 118898''

You would multiply the units by the counter to get the actual space used. In this case, 16384 * 1823883035 = 29 T bytes or so.

Used would be 16384 * 118898 = 2.1 G bytes or so.

**Usage**

snmpget -v2c -c public 192.168.1.5 HOST-RESOURCES-MIB::hrStorageDescr.54 = STRING /mnt/VM-Storage/VMware-Storage

snmpget -v2c -c public 192.168.1.5 HOST-RESOURCES-MIB::hrStorageAllocationUnits.54 = INTEGER: 512 Bytes

snmpget -v2c -c public 192.168.1.5 HOST-RESOURCES-MIB::hrStorageSize.54 = INTEGER: 882933456

snmpget -v2c -c public 192.168.1.5 HOST-RESOURCES-MIB::hrStorageUSed.54 = INTEGER: 116824032

Total Space: 512 * 882933456 = 452061929472 = 452.06 GB

Total Used: 512 * 116824032 = 59813904384 = 59.81 GB