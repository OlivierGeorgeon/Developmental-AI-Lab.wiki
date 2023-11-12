# Test the Osoyoo Robot

## Prepare your Osoyoo robot

Follow the tutorial https://github.com/OlivierGeorgeon/osoyoo/wiki.

## Run the test

Switch on the robot and read its IP address in the Arduino IDE terminal.

On your PC, run the standalone file [OsoyooWifi](https://github.com/OlivierGeorgeon/TestROS/blob/master/OsoyooWifi.py) with the IP address of you robot as an argument. For example: 

```
py OsoyooWifi.py 192.168.8.242
```

Press the action keys. The robot executes your commands. Your python terminal displays the logs as in Figure 1. 

![OsoyooWifi](https://github.com/OlivierGeorgeon/TestROS/assets/11695651/6a6e135c-3586-4c3f-9c0f-9a4f250f1de6)
Figure 1: The trace showing the enaction of three interactions

When you press a key, the program sends the command packet to the robot via UDP. The field `"clock"` is an incremental number. The field `"action"` is your key.
The robot executes your command and returns the outcome packet.  
If the wifi connection fails, the timeout is triggered and the outcome packet is `None`. The clock is not incremented.

If the robot receives a command packet containing a clock lower or equal to a clock previously received, it does not re-execute the command, and it immediately resends the latest outcome packet.

Table 1 summarizes the recognized actions. We use a standard keyboard numerical pad. 
These actions are interrupted if the robot detects a black line on the floor.

Table 1
|Action key| Command|
|---|---|
| 1 | Turn in the spot to the left by 45°|
| 2 | Move backward during 500ms|
| 3 | Turn in the spot to the right by 45°|
| 4 | Swipe left during 1000ms|
| 6 | Swipe right during 1000ms|
| 8 | Move forward during 1000ms|
| - | Scan the environment with the head|

# Additional command fields

Table 2 gives optional fields that can be added to the command packet with the commands to which they apply. 
To try these fields, you must modify `OsoyooWifi.py`.

|Field| Command | Description |
|---|---|---|
| `"duration"` | 4, 6, 8| The duration of the translation in milliseconds| 
| `"angle"` | 1 | The angle of rotation in degrees. Negative angles turn right |
| `"span"` | -| The span of the saccades during the scan in degrees |


