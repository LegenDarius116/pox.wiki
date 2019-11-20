While using `get_stats.py` as a traffic generator, there is a chance that the command line will lock up due to the sheer amount of output that PyCurl writes to the terminal. Often, I am running this script from a node in mininet, and when this happens, it's so broken that I cannot even Ctrl^C to exit. I have to Ctrl^\ to send a signal to kill the mininet process, which often leaves headless nodes. I often need to spin up a dummy mininet topo and then exit it to clean up, so that I can restart the topo via `default.py`

To fix this, if you are running get stats with a high number of curls (i.e. 300 from experience), append the following to the command to completely suppress command line output and prevent a lock-up.

`>/dev/null 2>&1`

Example command below:

`h4 sudo python get_stats.py -s 10.0.1.1 -n 300 -d 10 >/dev/null 2>&1`