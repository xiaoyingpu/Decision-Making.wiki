This is a java project

## Set-up


__To tweak the durations, number of the trials__

- `src.model.config.properties`
- the whole n-back calibration process currently takes about 25 min 


__To change stimuli__

- under `src.model.images`

## Communication

- `network.client.MQTTNBackClient` is in use
- under topic `n-back`

### Possible n-back messages:

* HIGH_WORKLOAD
* LOW_WORKLOAD
* PAUSE
* Finished Calibration
* AGG (for after calibration, controlled by the controller)
* SKIP (this may not be in use now, see `SlidingWindowFilter`)



## Design decisions

Changing the timing / order of events is easy.