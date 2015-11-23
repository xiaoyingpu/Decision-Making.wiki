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

## Data collection

Implemented __DataSource__:

- Under `modules.datasource`
- See the javadoc for usage of individual classes
- Two modes of data collection are possible: reading from a CSV file or receive data from network



## data processing

## classification

## Output states

After calibration, the `Calibrator` pushes classification at the poll rate. There's no need to turn that off (I've tried).