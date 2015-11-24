Oh one could always write a regex thing later to convert them into lovely markdown table if needed.


# dm_task

## MouseTracker





## `UDPController`

This CSV is optional: MouseTracker logs responses in detail already

```java
String[] HEADER = new String[]{"interface", "response_#", "incorrect?", "init_time", "response_time"};

```

## `Trial`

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



TODO: put the above into secondary task controller.