# Force Control in URScript

## Conceptual Overview

Force control allows the robot to maintain constant contact force during operations like polishing, grinding, or assembly. UR robots have built-in force/torque sensing in the wrist that enables compliant motion control.

### Key Concepts

1. **Force Mode** - Robot becomes compliant in selected axes while maintaining position control in others
2. **Force Frame** - Reference frame for force control (typically tool frame for polishing)
3. **Compliance** - Robot "gives way" in selected directions to maintain target force
4. **Damping** - Controls oscillation and stability during force control

## Primary Force Control Functions

### force_mode(task_frame, selection_vector, wrench, type, limits)

Enables force control mode where the robot becomes compliant in selected axes.

**Parameters:**
- `task_frame`: Reference frame pose (often get_actual_tcp_pose())
- `selection_vector`: [x,y,z,rx,ry,rz] - 1 for force control, 0 for position control
- `wrench`: [Fx,Fy,Fz,Tx,Ty,Tz] - Target forces (N) and torques (Nm)
- `type`: 1=simple, 2=frame (usually use 2)
- `limits`: [x,y,z,rx,ry,rz] - Max speeds in each direction (m/s, rad/s)

### get_tcp_force()

Returns current forces and torques at TCP as [Fx,Fy,Fz,Tx,Ty,Tz].

### end_force_mode()

Exits force control and returns to position control.

## Polishing/Scrubbing Implementation Pattern

For Z-axis force control (common in polishing):

```urscript
# Global parameters
global polish_force = -10.0     # 10N downward force
global speed_limit = 0.05       # 50mm/s max compliance speed

def start_polish_mode():
  # Get current pose as reference
  task_frame = get_actual_tcp_pose()
  
  # Selection: compliant in Z only
  selection = [0, 0, 1, 0, 0, 0]
  
  # Target: 10N downward force
  wrench = [0, 0, polish_force, 0, 0, 0]
  
  # Speed limits for safety
  limits = [0, 0, speed_limit, 0, 0, 0]
  
  # Enable force mode
  force_mode(task_frame, selection, wrench, 2, limits)
end

def polish_path():
  start_polish_mode()
  
  # Move in XY while maintaining Z force
  movel(waypoint_1, a=0.1, v=0.05)
  movel(waypoint_2, a=0.1, v=0.05)
  
  end_force_mode()
end
```

## Real-Time Force Monitoring

Monitor and adjust forces during operation:

```urscript
thread force_monitor():
  while (True):
    forces = get_tcp_force()
    z_force = forces[2]
    
    # Safety check
    if z_force > 50:  # Emergency stop if >50N
      end_force_mode()
      popup("Excessive force detected")
      halt
    end
    
    sync()  # Important for thread timing
  end
end

# Start monitor before force operations
thread_handle = run force_monitor()
```

## Sensor Integration Concepts

### Distance Sensor for Z-Height Adjustment

For real-time surface tracking with external sensors:

```urscript
def adaptive_z_tracking():
  # Read sensor (analog input example)
  distance = analog_in[0] * scale_factor
  
  # Calculate Z offset
  target_distance = 0.005  # 5mm
  z_offset = distance - target_distance
  
  # Update position
  current_pose = get_actual_tcp_pose()
  current_pose[2] = current_pose[2] - z_offset
  
  movel(current_pose, a=0.5, v=0.1)
end
```

### Force + Position Hybrid Control

Combine force control with sensor feedback:

```urscript
thread surface_tracker():
  while (True):
    # Maintain force while adjusting to surface
    if force_mode_active:
      distance = read_distance_sensor()
      if abs(distance - target_distance) > tolerance:
        adjust_reference_frame(distance)
      end
    end
    sync()
  end
end
```

## Best Practices

1. **Start Gentle** - Use low forces (5-10N) initially
2. **Set Limits** - Always define speed limits to prevent runaway
3. **Monitor Forces** - Use threads to watch for excessive forces
4. **Test First** - Try force mode in free space before contact
5. **Emergency Stop** - Have clear abort conditions

## Common Issues and Solutions

- **Oscillation**: Reduce speed limits or add damping
- **Drift**: Check that selection vector matches intended axes
- **Poor Tracking**: Ensure force vector points in correct direction
- **Instability**: Verify task frame is updated appropriately

## Quick Reference

- Enable force mode: `force_mode(frame, [0,0,1,0,0,0], [0,0,-10,0,0,0], 2, [0,0,0.05,0,0,0])`
- Check current force: `forces = get_tcp_force()`
- Exit force mode: `end_force_mode()`
- Typical polish force: 5-20N
- Typical speed limit: 0.02-0.10 m/s