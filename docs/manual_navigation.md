# URScript Manual Quick Navigation Guide

## How to Search the Manual Effectively

### Search Strategies

1. **Function Names**: Search exact function name (e.g., "force_mode")
2. **Concept Search**: Use keywords like "force", "sensor", "input", "thread"
3. **Parameter Search**: Look for "(pose" or "[x,y,z" to find pose-related functions
4. **Example Search**: Search "example" near your topic of interest

## Key Manual Sections by Topic

### Motion Control
**Search terms**: movel, movej, movep, movec
- **Linear Motion**: `movel` - Tool moves in straight line
- **Joint Motion**: `movej` - Fastest path in joint space
- **Process Motion**: `movep` - Constant tool speed (welding/gluing)
- **Circular Motion**: `movec` - Arc through via point

### Force Control
**Search terms**: force_mode, get_tcp_force, zero_ftsensor
- **force_mode**: Main function for compliant control
- **get_tcp_force**: Read current forces/torques
- **Force examples**: Usually near force_mode definition

### I/O and Sensors
**Search terms**: digital_in, analog_in, modbus
- **Digital I/O**: `get_digital_in()`, `set_digital_out()`
- **Analog I/O**: `get_analog_in()`, `set_analog_out()`
- **Tool I/O**: `get_tool_digital_in()`, `set_tool_digital_out()`

### Real-Time Control
**Search terms**: thread, sync, get_controller_temp
- **Threads**: Background tasks for monitoring
- **sync()**: Critical for thread timing (125Hz)
- **Real-time**: Look for "thread" examples

### Communication
**Search terms**: socket, modbus, interpreter_mode
- **Socket**: TCP/IP communication
- **Modbus**: Industrial protocol support
- **RTDE**: Real-Time Data Exchange (separate manual)

### Safety and Limits
**Search terms**: safeguard, protective, speed_slider
- **Protective Stop**: `protective_stop()`
- **Safety Planes**: Usually in installation manual
- **Force Limits**: Often with force_mode examples

## Function Categories Quick Reference

### Essential Motion Functions
```
movel(pose, a, v, t, r)          # Linear motion
movej(q or pose, a, v, t, r)     # Joint motion
movep(pose, a, v, r)             # Process motion
stopj(a)                         # Stop with deceleration
get_actual_tcp_pose()            # Current TCP pose
get_actual_joint_positions()     # Current joint angles
```

### Force Control Functions
```
force_mode(frame, selection, wrench, type, limits)
end_force_mode()
get_tcp_force()                  # Returns [Fx,Fy,Fz,Tx,Ty,Tz]
zero_ftsensor()                  # Zero force sensor
```

### I/O Functions
```
get_digital_in(n)                # Read digital input
set_digital_out(n, b)            # Set digital output
get_analog_in(n)                 # Read analog (0-1 or mA/V)
set_analog_out(n, f)             # Set analog output
```

### Utility Functions
```
textmsg(s1, s2="")               # Log message
popup(s, title, warning, error)  # Show popup
sleep(t)                         # Wait t seconds
sync()                           # Wait for next 125Hz cycle
```

### Thread Functions
```
run thread_name()                # Start thread
kill thread_handle               # Stop thread
join thread_handle               # Wait for thread
```

## Common Implementation Patterns

### Pattern Locations in Manual

1. **Force Polishing**: Search "force_mode" then look for examples
2. **Palletizing**: Search "for" loop examples
3. **Sensor Integration**: Search "analog_in" or "digital_in"
4. **Error Handling**: Search "popup" and "halt"
5. **Background Monitoring**: Search "thread" examples

### Quick Lookups

**Need to know units?**
- Forces: Newtons (N)
- Torques: Newton-meters (Nm)
- Linear: Meters (m), m/s, m/s²
- Angular: Radians (rad), rad/s, rad/s²
- Time: Seconds (s)

**Common Conversions**
- 1000mm = 1m
- 180° = π radians (3.14159)
- Tool I/O: Usually 0/12/24V
- Analog: 4-20mA or 0-10V

## Debugging Help

**Error Messages**: Search the exact error text
**Function Not Found**: Check spelling and parameter count
**Unexpected Behavior**: Look for function notes/warnings

## Pro Tips

1. **Ctrl+F is your friend** - Most PDF readers support search
2. **Check examples first** - Often clearer than descriptions
3. **Read warnings** - Yellow boxes contain critical info
4. **Parameter order matters** - Double-check function signatures
5. **Units are critical** - Wrong units = crashes or errors