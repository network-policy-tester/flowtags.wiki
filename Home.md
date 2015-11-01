### Run Flowtags-enhanced Middleboxes
Basically, Flowtags contains two parts: (1) tag generation; (2) tag consumption. Here we demonstrate how to use Flowtags-enhanced Middleboxes for tag generation for three cases:
#### 1. Snort
Please use the snort code in repository:
[https://github.com/network-policy-tester/flowtags/tree/master/flowtags_extended_middleboxes](https://github.com/network-policy-tester/flowtags/tree/master/flowtags_extended_middleboxes)

To compile the snort code, just run the following commands under src directory:
```
make
make install
```

Here is how to run it for context-based tagging:
Step 1: modify snort configure file.
```
vi /etc/snort/ftag_snort.conf
```
as follows:
```
config daq_mode: inline
config policy_mode: inline
output alert_full: stdout
include /etc/snort/rules/ftag.rules
```

Step 2: modify rule file
```
vi /etc/snort/rules/ftag.rules
```
as follows:
```
alert icmp any any -> any any (content:"|ff|"; replace:"1"; sid:1000004;)
```
which means for any packet with signature ff, tag it with “tag” 1.

Step 3: set NFqueue
'''
iptables -i eth0 -t nat -I PREROUTING -j NFQUEUE --queue-num 1
iptables -i eth0 -I FORWARD -j NFQUEUE --queue-num 1
'''

Step 4: run snort
'''
snort -Q --daq nfq --daq-var device=eth0 --daq-var queue=1 -c /etc/snort/ftag_snort.conf
'''

Please use the squid code in repository:
[https://github.com/network-policy-tester/flowtags/tree/master/flowtags_extended_middleboxes](https://github.com/network-policy-tester/flowtags/tree/master/flowtags_extended_middleboxes)

#### 2. squid
Step 1: configure squid
'''
more /usr/local/squid/sbin/flowtag.conf
controller 192.168.123.201
'''

Step 2: run squid
'''
cd /usr/local/squid/sbin/
perl restart.pl
ps ­ef | grep ­i squid
'''

#### 3. iptables
To tag the packets with tag "1", run the following command:
'''
iptables -i eth0 -I FORWARD -j TOS --set 0x01
'''
