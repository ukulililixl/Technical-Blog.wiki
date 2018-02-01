# User space code to control NFQUEUE

Linux kernel apply operations to a packet according to **iptables** rules. NFQUEUE is a type of iptables rule

target.



Here is an [example](https://github.com/ukulililixl/Technical-Blog/blob/master/NFQUEUE/setup.sh) of adding iptables rules to put a matching packet into NFQUEUE with specific number.

> \#!/bin/bash
>
> server = $1
>
> client = $2
>
> iptables -t filter -Fiptables -A INPUT -p udp -s $client -d $server -j NFQUEUE --queue-num 0
>
> iptables -A OUTPUT -p udp -s $server -d $client -j NFQUEUE --queue-num 0

