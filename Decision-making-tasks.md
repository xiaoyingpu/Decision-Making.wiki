# The main idea

Primary and secondary tasks are interleaved in the class `dm_task.util.Trial` (don't ask me why it's under util directory). An iteration of a trial looks like this:

1. User sees a digit, long or short
2. User gets directed to another monitor
3. On MouseTracker screen, user does several IAT choices
4. User goes back to the digit task and recalls the digit
5. `goto` 1.

...  a trial contains lots of iterations, which can be configured .... 

## Configuration

See `dm_task.util.config.properties`

## `Trial` design

- lots of flexibility
- I might have written too many layers of abstractions
    1. Trial ->
    2. MouseTrackerFacade ->
    3. PrimaryTaskController ->
    4. UDPController (phew)

# Primary task

Components are:

- `dm_task.tracker` directory
- MouseTracker the software
    - Runner.exe
    - `adaptive_matlab_upd.csv` contains the instructions to MouseTracker (a CSV file)


The controller sends strings to MouseTracker (MT) so that MT will put on the specified stimulus. The decision-making data will be logged by MT; the java code does not even have to know whether the user is making the right choice or not.

# Secondary task

- is the digit recall
- high / low workload is defined by the length of the digits


# How MouseTracker talks to the Java code

- via UDP.
- Need to set up the correct port number at
    - `dm_task.util.UDPConstants`
    - `adaptive_matlab_upd.csv` 
- If in doubt, Wireshark can be used to inspect UDP packet contents. Need WinPcap to capture on localhost.


# Trouble-shooting MouseTracker

- What if MouseTracker screamed and died horribly?
    - Open task manager and kill the process `runner32.exe`