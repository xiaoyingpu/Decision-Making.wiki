

You're in luck! Scripts are in python!

## mqtt messages

There's also an example android app for this, but we still have lovely scripts:

### Capturing mqtt messages

* mqtt-test.py (in this repo): captures a specified `topic`
* Have this script running to monitor the network traffic
 
### Replacing n-back

* `flyloop/networkscript`


## Fake sensor data

An implementation of the DataSource can read these CSV's. CSVSensorDataSource 

- `output()` the data points
- tosses the state onto the network so that the Calibrator can read them 

as if the data is streaming from the sensor. Under FlyLoop's root directory:

- `fake.csv`: fake data labeled with workload
- `henry_1437099442124_with_states.cv`: a student's data labeled with workload



## Visualization

- by Professor Peck
- Seaborn, a python vis package 
    - install in a virtualenv for the well-being of your python distribution 
- `flyloop/plotting/analyze_sensors.py` 