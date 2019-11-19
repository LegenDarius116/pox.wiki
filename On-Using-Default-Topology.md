Team, I have put the topology I mostly use in a Python script. To use it, simply run it as a Python script with `sudo` permissions, i.e.

`mininet@mininet-vm:~/custom/pox$ sudo python mininet/default.py -n <number of hosts>`

I also added `run.py`, which makes spinning up the POX controller faster.

Usage: `sudo python run.py -n <number of servers> -lb <name of load balancing module within misc.loadbalancing directory>`