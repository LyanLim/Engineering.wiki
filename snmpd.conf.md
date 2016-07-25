# snmpd.conf (/etc/snmp/snmpd.conf)
`
# snmpd.conf:
#
###############################################################################
# Access Control
###############################################################################
#       sec.name  source          community
com2sec notConfigUser  default      public
com2sec notConfigUser  default      public
com2sec network_1       1.255.85.210/24 GFM
com2sec network_1       127.0.0.1/8     GFM

#       groupName      securityModel securityName
group   notConfigGroup v1           notConfigUser
group   notConfigGroup v2c          notConfigUser
group   MyROGroup_1        v1                network_1
group   MyROGroup_2        v2c               network_1

#       name           incl/excl     subtree         mask(optional)
view    systemview    included   .1.3.6.1.2.1.1
view    systemview    included   .1.3.6.1.2.1.25.1.1
view all-mibs         included   .1           80

#       group          context sec.model sec.level prefix read   write  notif
access  notConfigGroup ""      any       noauth    exact  systemview none none
access  MyROGroup_1  ""       v1       noauth    exact  all-mibs none   none
access  MyROGroup_2  ""       v2c      noauth    exact  all-mibs none   none


syslocation Unknown (edit /etc/snmp/snmpd.conf)
syscontact Root <root@localhost> (configure /etc/snmp/snmp.local.conf)

master agentx

agentXSocket /var/agentx/master
agentXPerms 0660 0775 nobody root

####### CASTIS #######
#extend vod_session     /castis/bin/snmp/get_vod_session_count.sh
#extend vod_bandwidth   /castis/bin/snmp/get_vod_bandwidth.sh
#extend fd_num_vod      /castis/bin/snmp/get_fd_count.sh CiVODServer
#extend fd_num_dfs      /castis/bin/snmp/get_fd_count.sh CiDFSServer
#extend fd_num_ads      /castis/bin/snmp/get_fd_count.sh CiADS

`