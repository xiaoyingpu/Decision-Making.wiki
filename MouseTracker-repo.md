## What is this

You can download a fresh copy of the MouseTracker on its official website. This is a backup of what I had on a Windows machine. About the only modification that I made was to change the port numbers in `sample/adaptive_matlab_udp.csv`. Those port numbers and the configuration in `dm_task` should agree so that the two can communicate.


Under the `adaptive_matlab_udp` __folder__, you'll find mousetracker log files. Everytime runner.exe runs, the participant ID number that you put in will be part of the log file name. They can be opened by the analyzer.exe, which exports them into CSV's.

## Where is it

The git repo is [here](https://gitlab.bucknell.edu/xp002/MouseTrackerBackup/).