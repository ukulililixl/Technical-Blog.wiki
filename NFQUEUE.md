# User space code to control NFQUEUE

Linux kernel apply operations to a packet according to **iptables** rules. NFQUEUE is a type of iptables rule target.



Here is an [setup.sh](https://github.com/ukulililixl/Technical-Blog/blob/master/NFQUEUE/setup.sh) of adding iptables rules to put a matching packet into NFQUEUE with specific number.

``` bash
0 #!/bin/bash
1 server = $1
2 client = $2
3 iptables -t filter -F
4 iptables -A INPUT -p udp -s client -d server -j NFQUEUE --queue-num 0
5 iptables -A OUTPUT -p udp -s server -d client -j NFQUEUE --queue-num 0
```

