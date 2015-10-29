Programs naturally end their execution when there are no more events in the schedule.

To force immediate (but still successful) program termination, you can use the **exit** statement:

```
exit;
```

To force a failure, you could use, for example:

```
assert false;
```