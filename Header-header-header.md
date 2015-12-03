For those CSV's: what where how


# dm_task

## MouseTracker

It is possible to export a CSV file, but every CSV seems to need to be exported from the Analyzer, in a format explained [here](http://mousetracker.jbfreeman.net/help/exporting.htm).

## UDPController

This CSV is optional: MouseTracker logs responses in detail already

```java
String[] HEADER = new String[]{"interface", "response_#", "incorrect?", "init_time", "response_time"};

```

## Trial

Header: 

```java
DIGIT_HEADER = new String[]{"digit_length", "decision_id", "response"};
```

`Persistence` works as follows:

```java
    @Test
    public void theWholeThing() {
        for (int id = 0; id < 10; id++) {
            this.writer.initEntry();
            this.writer.put("HWL");
            this.writer.put(id);
            this.writer.put("correct");
            this.writer.flush();
        }
    }
```


# FlyLoop

In `CSVLoop`:

* For raw data from Empatica E4 & the phone.

```java
this.csvRawOut = new CSVFileOutput("rawOut_" + time + ".csv", new String[]{"HR", "GSR", "TEMP", "STATE"});

```

* For Learner's output: current user state and confidence level.

```java
this.csvStateOutput = new CSVFileOutput("stateOut_" + time + ".csv", new String[]{"state", "confidence"});
```

* Calibrator can also dump ARFF file for the Weka GUI to analyze. 

```java
String modelDumpFileName = "dumped_model_" + time;
// this filename is not null
this.calibrator = new NBackCalibrator(STATES, learner, null, modelDumpFileName);
```

# n-back

No known csv is being dumped. Better attach the writer in FlyLoop.