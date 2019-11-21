Step 1: Spin up Mininet Topology, such as:
<br></br>
`sudo mn --topo single,4 --controller=remote,port=6633`

Step 2: Spin up SimpleHTTPServer's using the nodes in the Mininet topology. In doing this, we will create a virtual server farm within the Mininet topology.
<br></br>
`h{i} python -m SimpleHTTPServer 80 &`, where {i} is the number of the node

Step 2: In another terminal, spin up pox controller according to how many servers there are. Give the load balancing ip, which is 10.0.1.1. This controller will then be the load balancer which will balance the load among the servers in the simulated server farm.

From the root directory of the POX source code, run the following command.
<br></br>
`sudo pox.py log.level --DEBUG misc.loadbalancing.<your algorithm file of choice> --servers=10.0.0.1,10.0.0.2, etc... --ip=10.0.1.1`

Step 3: We can then open up more terminals that will run tshark. Tshark is the command-line only version of Wireshark. Each terminal will capture the packets received by each server in the simulated server farm.

In terminal for h1: `sudo tshark -i s1-eth1 -Y http.request -T fields -e http.host`
<br></br>
In terminal for h2: `sudo tshark -i s1-eth2 -Y http.request -T fields -e http.host`
<br></br>
and so on for all the servers in the server farm...

Step 4: From the mininet topology, have the client node (h4 in my case) navigate to and use Michael's TG to hit the load balancing server

`h4 cd pox/pox/misc/loadbalancing/utils`

`h4 sudo python get_stats.py -s 10.0.1.1 -n 100 -d 10000`

This command will curl the lb server 100 times, with a 10ms delay in-between each curl.

On the tshark terminals, you will see the ip address of the load balancing server several times.

Ctrl+C all of them, and you will see how many requests that server has received after the TG has curled n times. You can then collect this data.