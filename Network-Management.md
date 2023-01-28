In this lab, I installed snmb on my two cent boxes and my AD box, and set up management on MGMT01. 

I enabled snmp on the firewall system through the online management tool, accessed through the Google Chrome install I did on the MGMT box. 
Settings were similar to but not the same as follows: ![shit](https://user-images.githubusercontent.com/89803441/215242030-91f11999-d2ac-4e57-b339-8f9bd2650d81.PNG)

Note: Restart Service using red arrow

CENTOS NMON --------------------------------------------------------------------------------------------------------

Ran `sudo yum install net-snmp-utils` to install snmp utilities

Ran `snmpwalk -Os -c SYS265 -v2c fw01-jack system' to run a scan of the SNMP values of the firewall box

CENTOS WEB ---------------------------------------------------------------------------------------------------------

Ran `sudo yum install net-snmp-utils` to install snmp utilities

Edited the file located at `/etc/snmp/snmpd.conf` NOTE: Make a copy first. Name it something else. Then wipe original and make a new one. 

Contents of new file are as follows: 

```
com2sec myNetwork 10.0.5.0/24 SYS265
group mROGroup v2c myNetwork
view all included .1 80
access myROGroup "" any noauth exact all none none
```

Ran `systemctl enable snmpd` to allow startup activation

Ran `systemctl restart snmpd` to allow a restart

Ran `firewall-cmd --add-service snmp` to add service to firewall rules

Ran `systemctl restart firewalld` to restart firewall and implement changes

Ran `snmpwalk -Os -c SYS265 -v2c web01-jack system` FROM NMON BOX to query web. 

NOTE: Cent boxes will NOT RESOLVE DNS without hostname.domain instead of just hostname. It is annoying and I am unsure why. 

AD01--------------------------------------------------------------------------------------------------

Installed the FEATURES for snmp through server manager on the AD01 box. THIS IS A FEATURE. 

Installed the SNMP tools remote admin feature on MGMT01 to allow remote management of SNMP. 

ON AD01 DIRECTLY: 

Ran `Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True` to allow remote management around the firewall. 

Enabled Remote Management on AD01. Under ALL SERVERS right click on AD and select Computer Management. 

Under the path ```Computer management> Services and Applications> Services``` locate ```SNMP```

Add the community `SYS265` with READ ONLY rights

Set to accept SNMP packets from NMON01

Restart the service by right clicking and selecting Restart. 

TCPDUMP--------------------------------------------------------------------------------------------------------------------

Command `tcpdump -i ens192 -c 10 port 161` will scan for traffic on port 161 and grab the first 10 packets it sees. The -C modifier limits it to 10 packets, and -i selects the interface. 