# Calculating Jitter
## tshark to wireshark
1. Follow [From tshark to Wireshark](https://github.com/LegenDarius116/pox/wiki/From-tshark-to-Wireshark) to get a  `.pcap` file.
## Wireshark
2. Open the .pcap file in `Wireshark`
3. In the box below the `Wireshark` logo in the Wireshark interface which says `Apply a display filter` <br></br>
The filter is : ```ip.src==<client ip>```. *note: put your client ip*
4. Sort the entries by time.
## Calculating
5. Export as a `.csv` and open the file in excel.
6. Run the variance function on the time column and this will give you jitter.