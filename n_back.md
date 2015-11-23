This is a java project

## Set-up

To tweak the durations, number of the trials

- `src.model.config.properties`
- the whole n-back calibration process currently takes about 25 min 

## Network interface

- `network.client.MQTTNBackClient` is in use
- under topic `n-back`

### Possible n-back messages:

* HIGH_WORKLOAD
* LOW_WORKLOAD
* PAUSE
* Finished Calibration
* AGG (for after calibration, controlled by the controller)
* SKIP (this may not be in use now, see `SlidingWindowFilter`)




## design decisions, file structures 