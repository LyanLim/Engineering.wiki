##SNMP OIDs List##
(참고 사이트 : http://www.net-snmp.org/docs/mibs/host.html)

###Network Interface Statistics
```
* List NIC names: .1.3.6.1.2.1.2.2.1.2
* Get Bytes IN: .1.3.6.1.2.1.2.2.1.10
* Get Bytes IN for NIC 4: .1.3.6.1.2.1.2.2.1.10.4
* Get Bytes OUT: .1.3.6.1.2.1.2.2.1.16
* Get Bytes OUT for NIC 4: .1.3.6.1.2.1.2.2.1.16.4
```
  
###CPU Statistics
```
Load
* 1 minute Load: .1.3.6.1.4.1.2021.10.1.3.1
* 5 minute Load: .1.3.6.1.4.1.2021.10.1.3.2
* 15 minute Load: .1.3.6.1.4.1.2021.10.1.3.3

CPU times
* percentage of user CPU time: .1.3.6.1.4.1.2021.11.9.0
* raw user cpu time: .1.3.6.1.4.1.2021.11.50.0
* percentages of system CPU time: .1.3.6.1.4.1.2021.11.10.0
* raw system cpu time: .1.3.6.1.4.1.2021.11.52.0
* percentages of idle CPU time: .1.3.6.1.4.1.2021.11.11.0
* raw idle cpu time: .1.3.6.1.4.1.2021.11.53.0
* raw nice cpu time: .1.3.6.1.4.1.2021.11.51.0
```

### Memory Statistics
```
* Total Swap Size: .1.3.6.1.4.1.2021.4.3.0
* Available Swap Space: .1.3.6.1.4.1.2021.4.4.0
* Total RAM in machine: .1.3.6.1.4.1.2021.4.5.0
* Total RAM used: .1.3.6.1.4.1.2021.4.6.0
* Total RAM Free: .1.3.6.1.4.1.2021.4.11.0
* Total RAM Shared: .1.3.6.1.4.1.2021.4.13.0
* Total RAM Buffered: .1.3.6.1.4.1.2021.4.14.0
* Total Cached Memory: .1.3.6.1.4.1.2021.4.15.0
```

### Disk Statistic
>Add the following line to snmpd.conf and restart:
>includeAllDisks 10% for all partitions and disks

#### Disk OID's
```
* Path where the disk is mounted: .1.3.6.1.4.1.2021.9.1.2.1
* Path of the device for the partition: .1.3.6.1.4.1.2021.9.1.3.1
* Total size of the disk/partion (kBytes): .1.3.6.1.4.1.2021.9.1.6.1
* Available space on the disk: .1.3.6.1.4.1.2021.9.1.7.1
* Used space on the disk: .1.3.6.1.4.1.2021.9.1.8.1
* Percentage of space used on disk: .1.3.6.1.4.1.2021.9.1.9.1
* Percentage of inodes used on disk: .1.3.6.1.4.1.2021.9.1.10.1
```
>System Uptime: .1.3.6.1.2.1.1.3.0
>Example Use:
```
	[root@node1~]# snmpwalk -v 1 -c public servername .1.3.6.1.4.1.2021.9.1.7.1
	UCD-SNMP-MIB::dskAvail.1 = INTEGER: 110247880
```

---


###추가
```
* Disk Partition Label : .1.3.6.1.2.1.25.3.7.1.2
* Disk Partition Size : .1.3.6.1.2.1.25.3.7.1.4

* Mount Point : .1.3.6.1.2.1.25.3.8.1.2
* HW Information : .1.3.6.1.2.1.25.3.2.1.3 (RAM 제외)

* extend OID 찾기 (name=test) : snmptranslate -On NET-SNMP-EXTEND-MIB::nsExtendOutput1Line.\"test\" 
```