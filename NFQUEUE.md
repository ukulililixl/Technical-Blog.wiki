# User space code to control NFQUEUE

Linux kernel apply operations to a packet according to **iptables** rules. NFQUEUE is a type of iptables rule target.

---

Here is an [setup.sh](https://github.com/ukulililixl/Technical-Blog/blob/master/NFQUEUE/setup.sh) of adding iptables rules to put a matching packet into NFQUEUE with specific number.

``` bash
#!/bin/bash
server = $1
client = $2
iptables -t filter -F
iptables -A INPUT -p udp -s client -d server -j NFQUEUE --queue-num 0
iptables -A OUTPUT -p udp -s server -d client -j NFQUEUE --queue-num 0
```

This script takes two arguments as input, a server and a client ip address. It first reset the iptable and then for all the udp packets comes from client with destination server, it is enqueued to queue 0. It is also the same for the packet which comes from the server and goes to client.

To run this script:

```bash 
sudo ./setup.sh <server ip> <client ip>
```



---

I'm not an expert in linux kernel and I just know that the packet queue is a chained list. The element of the list is the packet and metadata. I learned from the internet that this queue is a fixed length queue. Each packet in this queue has a index. User space code can have a handle to control how to deal with this packet. Once user space verdict issued, the packet is released.

---

We can use **libnetfilter_queue** to enforce user space code to control the actions on packets in NFQueue.

``` c
int main(int argc, char **argv) {
        struct nfq_handle *nfqHandle;
        struct nfq_q_handle *myQueue;
        struct nfnl_handle *netlinkHandle;

        int fd, res;
        char buf[PACKET_MAX_LEN];

        // create a handler
        if (!(nfqHandle = nfq_open())) {
                fprintf(stderr, "Error in create a handler\n");
                exit(-1);
        }

        // Unbind the handler
        if (nfq_unbind_pf(nfqHandle, AF_INET) < 0) {
                fprintf(stderr, "Error in unbind\n");
                exit(1);
        }

        // Bind this handler
        if (nfq_bind_pf(nfqHandle, AF_INET) < 0) {
                fprintf(stderr, "Error in nfq_bind_pf()\n");
                exit(1);
        }

        // Install a callback on queue 0
        if (!(myQueue = nfq_create_queue(nfqHandle,  0, &Callback, NULL))) {
                fprintf(stderr, "Error in nfq_create_queue()\n");
                exit(1);
        }

        // Turn on packet copy mode
        if (nfq_set_mode(myQueue, NFQNL_COPY_PACKET, 0xffff) < 0) {
                fprintf(stderr, "Could not set packet copy mode\n");
                exit(1);
        }
  
        netlinkHandle = nfq_nfnlh(nfqHandle);
        fd = nfnl_fd(netlinkHandle);

        while ((res = recv(fd, buf, sizeof(buf), 0)) && res >= 0) {
          	    nfq_handle_packet(nfqHandle, buf, res);
        }

        nfq_destroy_queue(myQueue);

        nfq_close(nfqHandle);

        return 0;
}
```

