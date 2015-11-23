FlyLoop is a legacy from a senior design project. It came with a good README already that explains the basics. Overall it has a data-flow design pattern, so sometimes it is cumbersome make it do certain things.


## Current design

```java
public static void main(String[] args) {
    new CSVLoop(100, false).go();
}
```


- The loop
- Extending AbstractLoop makes life easier
- The main currently runs `CSVLoop`, a clear example
- Constructor: has option to persist raw data or not




## Little things

- `POLL_RATE` controls how fast each component `push` and receive the data. Poll rate is a misnomer because it's really the poll period....

## data collection

## data processing

## classification

## Output states

After calibration, the `Calibrator` pushes classification at the poll rate. There's no need to turn that off (I've tried).
