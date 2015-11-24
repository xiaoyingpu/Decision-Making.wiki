For those CSV's: what where how


# dm_task

## MouseTracker

To be continued 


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

For raw data from Empatica E4 & the phone.

```java
this.csvRawOut = new CSVFileOutput("rawOut_" + time + ".csv", new String[]{"HR", "GSR", "TEMP", "STATE"});

```

For Learner's output

```java
this.csvStateOutput = new CSVFileOutput("stateOut_" + time + ".csv", new String[]{"state", "confidence"});
```