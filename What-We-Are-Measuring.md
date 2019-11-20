For each algorithm, we are measuring:

1. **Latency:** Round-Trip Time for a Packet. (tshark/wireshark)
2. **Jitter:** Variation in the delay of received packets (RTT?). (iperf)
3. **Network Throughput:** Rate of successful packet sending in network. (iperf)
4. **Overload:** Check for packet loss. (tshark/wireshark)
5. **Balance:** How servers in a simulated server farm are being balanced by the algorithm. (tshark/wireshark)