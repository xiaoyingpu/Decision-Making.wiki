FlyLoop is a legacy from a senior design project. It original README already explains the basics. Overall it has a data-flow design pattern; _most of the times_ it's clear and intuitive to implement.


## Loop

```java
public static void main(String[] args) {
    new CSVLoop(100, false).go();
}
```

- Extending AbstractLoop makes life easier
- The main currently runs `CSVLoop`, a clear example for setting things up
- Constructor: has option to persist raw data
- Can either read data points + states from a CSV, or streaming data
    - depends on if `filename` variable is `null`


### Little things

- `POLL_RATE` controls how fast each component `push` and receive the data. Poll rate is a misnomer because it's really the poll period....
- Sometimes `null` are expected to flow through the data path because of the constant polling; see Filter's implementation for details.

## DataSource: data collection

- Under `modules.datasource`
- See the javadoc for usage of individual classes
- Two modes of data collection are possible: reading from a CSV file or receive data from network



## Filter: data processing

The working filter is `modules.filters.average.SlidingWindowFilter`


```java
public Object filterData() {
        /*
         Assumes exactly two Pusher's:
         1. a data pusher
         2. a state pusher
         */
        Object[] pusherData = getData();
        assert pusherData.length == 2;
.....
```


- Assumes `float` type data (don't ask me why)
- Either outputs slope or average over a moving window.


## Learner and Calibrator: classification

- Leaner is connected between Filters and Output
- Weka package
- Calibrator tells Learner when calibration ends and what the current workload condition is
- Calibrator listens to messages from n-back task to set the calibration state.

__Possible states for a Calibrator__

- isCalibrating
-  ! isCalibrating


### Sneaky things in the Learner

- [how to output confidence level, a number between 0 to 1](https://www.evernote.com/l/ADQNW_Z4wOBObrr7UU3zbV5HWd0HobBj1ZA).


## Output states classified by the Learner

Options:

- mute
- dump to csv file
- print


After calibration, the `Calibrator` pushes classification at the poll rate. There's no need to turn that off (I've tried).