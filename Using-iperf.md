For now, refer to this tutorial: https://openmaniak.com/iperf.php


For now, I could not figure out how to generate traffic with iperf but instead we can just simply use ping command. 
To do so, we need to run a command on a specific host within Mininet. This is achieved by typing the hosts name,
followed by the command. For example, to send 10 ping packets to h2 from h1, we can run:
mininet> h1 ping -c 10 h2
This way we can measure network throughput by having package as a unit (how many packages were successfully delivered) and jitter (variation in delivered time). 


Additions welcome!