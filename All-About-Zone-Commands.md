Zone commands are used to set up the game world.

To see the current list of zone commands in your [[current zone|Zone-Editing]], use the `zlist` command. This will print a list of strings like this:

```
 19) (always) load (1) The Incarnation of Knowledge (10013) at (10003)
 20) (always) set (east) door at (10021) to (closed)
 21) (always) set (north) door at (10018) to (closed and locked)
 22) (always) load (5) A GMC Bulldog Security (1324) at (10025)
 23) (always) upgrade (-1) a firmpoint external mount (70501) on A GMC Bulldog Security (1324)
 24) (always) upgrade (-1) an AK-97 assault rifle (837) on A GMC Bulldog Security (1324)
 25) (always) load (-1) A road-raging ganger (10015) into A GMC Bulldog Security (1324)
 26) (always) load (-1) a heavily-armed guard (10002) into A GMC Bulldog Security (1324)
```

The first number is the zone command's index number. You'll need to care about this if you want to edit a specific zone command (`zedit <index>`), but otherwise it simply specifies the order of command executions.

The (always) field means that this command is executed every time the zone resets. Resets happen on the schedule specified in the [[zone's settings|Zone-Editing]], or when a staff member uses `zreset <zone number>`. The other option for this field is (if last), which means this command will only execute if the previous one executed correctly.

The rest of the string describes what the command does, and the parameters being passed to it. We'll go into more detail about the various command types and their parameters in the next section.

# The Zone Command Editing Workflow
-- todo