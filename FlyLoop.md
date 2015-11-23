FlyLoop is a legacy from a senior design project. It came with a good README already that explains the basics. Overall it has a data-flow design pattern, so sometimes it is cumbersome make it do certain things.


## Loop

```java
public static void main(String[] args) {
    new CSVLoop(100, false).go();
}
```

- Extending AbstractLoop makes life easier
- The main currently runs `CSVLoop`, a clear example
- Constructor: has option to persist raw data or not


### Little things

- `POLL_RATE` controls how fast each component `push` and receive the data. Poll rate is a misnomer because it's really the poll period....
- Sometimes `null` are expected to flow through the data path because of the constant polling; see Filter's implementation for details.

## DataSource for data collection

- Under `modules.datasource`
- See the javadoc for usage of individual classes
- Two modes of data collection are possible: reading from a CSV file or receive data from network



## Filter for data processing

The working filter is `modules.filters.average.SlidingWindowFilter`

- Assumes `float` type data (don't ask me why)



## classification

## Output states

After calibration, the `Calibrator` pushes classification at the poll rate. There's no need to turn that off (I've tried).