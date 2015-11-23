Primary and secondary tasks are interleaved in the class `dm_task.util.Trial` (don't ask me why it's under util directory). An iteration of a trial looks like this:

1. User sees a digit, long or short
2. User gets directed to another monitor
3. On MouseTracker screen, user does several IAT choices
4. User goes back to the digit task and recalls the digit
5. `goto` 1.

...  a trial contains lots of iterations, which can be configured .... 

## Configuration

See `dm_task.util.config.properties`:



# Primary task

Components:

- `dm_task

# Secondary task