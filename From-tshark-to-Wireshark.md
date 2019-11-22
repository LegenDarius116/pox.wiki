# Transferring the PCAP File
You can generate a capture file (extension `.pcap`) using tshark within the Mininet VM and/or AWS node. But before specifying the `.pcap` file, it must already be present at the current directory and must have write permissions. Run the commands below.

```
touch h1.pcap
chmod o=rw h1.pcap
```

Below is a sample command that captured every packet (TCP, HTTP, and ARP mostly) in the interface `s1-eth1`, which corresponds to node h2 in a mininet topology.

`sudo tshark -i s1-eth1 -w h1.pcap`

This will begin the capture of packets at this interface. From here, you can run load-balancing tests and, if any of the active connections were redirected to node h1, they would be recorded here.

Stop the capture by clicking `Ctrl+C`. This will complete writing to the `h1.pcap` file.

With the VM/remote node still running, open a terminal on your local machine. You will then use `scp` to transfer the file located in the remote host to your local machine. Below is a sample command (note: mininet-vm is the ssh alias that I personally use to ssh into the Mininet VM)

`scp mininet@mininet-vm:/path/to/h1.pcap h1.pcap`

This command will copy h1.pcap inside the remote host into the current directory in the local machine.

From here, you can then load that pcap file into Wireshark (downloaded and installed on your local machine, and not the remote host). You can then perform any analysis needed to gather the required data, i.e. jitter, network throughput, etc.

# Analyzing Capture File Properties

Once the pcap file was loaded into Wireshark, go to `Statistics > Capture File Properties`. This will open up a window that contains data much like the sample data below.

```
Created by Wireshark 3.0.6 (v3.0.6-0-g908c8e357d0f)

File

Name:
C:\Users\mener\server_cap\h1.pcap
Length:
325 kB
Hash (SHA256):
75f84d232ce42c185fbbc4b3a0d99170a74c04bd029c662dc16f058bfc9adb09
Hash (RIPEMD160):
87106a3ec60af2c6b0b5ecb51ce665978eaf9ce7
Hash (SHA1):
6a96561ce9438cb4c090d836814aff7a36ae112c
Format:
Wireshark/... - pcapng
Encapsulation:
Ethernet

Time

First packet:
2019-11-21 18:11:31
Last packet:
2019-11-21 18:11:55
Elapsed:
00:00:23

Capture

Hardware:
Intel(R) Core(TM) i5-6200U CPU @ 2.30GHz (with SSE4.2)
OS:
Linux 4.2.0-27-generic
Application:
Dumpcap (Wireshark) 2.6.6 (Git v2.6.6 packaged as 2.6.6-1~ubuntu14.04.0)

Interfaces

Interface
Dropped packets
Capture filter
Link type
Packet size limit
s1-eth1
0 (0 %)
none
Ethernet
65535 bytes

Statistics

Measurement
Captured
Displayed
Marked
Packets
2220
2220 (100.0%)
—
Time span, s
23.692
23.692
—
Average pps
93.7
93.7
—
Average packet size, B
113
113
—
Bytes
250240
250240 (100.0%)
0
Average bytes/s
10 k
10 k
—
Average bits/s
84 k
84 k
—
```

This was gathered by sending a burst of 100 GET requests at the POX Controller running the Least Connection server. With just one node running a traffic generator, all the traffic will go to one server because of timing. By the time that the server has finished and sent its reply, its load counter would have already been reset to zero. Because of the nature of LC (which picks the first minimally loaded server it finds), this setup will always pick the same server.