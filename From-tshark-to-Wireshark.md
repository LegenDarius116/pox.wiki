You can generate a capture file (extension `.pcap`) using tshark within the Mininet VM and/or AWS node. But before specifying the `.pcap` file, it must already be present at the current directory and must have write permissions. Run the commands below.

``touch h1.pcap``
<br></br>
``chmod o=rw h1.pcap``

Below is a sample command that captured every packet (TCP, HTTP, and ARP mostly) in the interface `s1-eth1`, which corresponds to node h2 in a mininet topology.

`sudo tshark -i s1-eth1 -w h1.pcap`

This will begin the capture of packets at this interface. From here, you can run load-balancing tests and, if any of the active connections were redirected to node h1, they would be recorded here.

Stop the capture by clicking `Ctrl+C`. This will complete writing to the `h1.pcap` file.

With the VM/remote node still running, open a terminal on your local machine. You will then use `scp` to transfer the file located in the remote host to your local machine. Below is a sample command (note: mininet-vm is the ssh alias that I personally use to ssh into the Mininet VM)

`scp mininet@mininet-vm:/path/to/h1.pcap h1.pcap`

This command will copy h1.pcap inside the remote host into the current directory in the local machine.

From here, you can then load that pcap file into Wireshark (downloaded and installed on your local machine, and not the remote host). You can then perform any analysis needed to gather the required data, i.e. jitter, network throughput, etc.