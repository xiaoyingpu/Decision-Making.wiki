_Networks spec's really..._


## under topic “n-back"

* HIGH_WORKLOAD
* LOW_WORKLOAD
* PAUSE
* Finished Calibration
* AGG (for after calibration, controlled by the controller)
* SKIP

# topic = “E-4/TEMP” 
```java
    private static final String TOPIC_GSR = "E-4/GSR";
    private static final String TOPIC_HR = "E-4/HR";
    private static final String TOPIC_TEMP = "E-4/TEMP";
    private static final String TOPIC_ACC = "E-4/ACC";
    private static final String TOPIC_TIMESTAMP = "E-4/TIMESTAMP"; // TODO this is not good
    private static final String TOPIC_BATTERY = "E-4/BATTERY";

publishData(TOPIC_ACC, timestamp + " " + avgAcc);
```

## For a Calibrator,

isCalibrating, ! isCalibrating, two states