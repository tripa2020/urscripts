# URScript Collection for UR10e

Collection of URScript programs for Universal Robots UR10e robot control, including force control and waypoint navigation scripts.

## Overview

This repository contains production-ready URScript programs developed for UR10e robots running PolyScope 5.21. Scripts focus on force-controlled operations and precise waypoint movements.

## Scripts

### Core Scripts

- **`force_testing.script`** - Force control testing with automatic contact detection and force maintenance
- **`1st_run.script`** - Multi-waypoint navigation with configurable motion parameters  
- **`line.script`** - Linear waypoint sequence with smooth blending
- **`normalize_final.script`** - Start position normalization utilities
- **`test_normalize.script`** - Testing framework for normalization functions

### Documentation

- **`CLAUDE.md`** - Development guidelines and URScript best practices
- **`docs/`** - Detailed documentation on force control and URScript functions

## Key Features

- **Start-state normalization** - Consistent positioning from any initial robot state
- **Force control** - Automatic contact detection with configurable force limits
- **Safety monitoring** - Background threads for force limits and emergency stops
- **Smooth motion** - Proper blend radius configuration to prevent protective stops

## Usage

### Direct Execution (USB)
1. Copy `.script` file to USB drive
2. On teach pendant: Program → Load Program → USB
3. Press Play to execute

### Network Deployment
```bash
# Set robot IP
export ROBOT_IP=192.168.1.100

# Send script directly
(cat script_name.script; echo) | nc $ROBOT_IP 30002
```

### Dashboard Control
```bash
# Copy to robot
scp script_name.script root@$ROBOT_IP:/programs/

# Load and play via Dashboard
echo "load /programs/script_name.script" | nc $ROBOT_IP 29999
echo "play" | nc $ROBOT_IP 29999
```

## Requirements

- UR10e robot
- PolyScope 5.21 or compatible
- Remote Control enabled for network deployment

## Safety Notes

- Always verify waypoints are within robot workspace
- Test force limits in simulation first
- Ensure proper blend radius to avoid protective stops
- Monitor force limits during operation

## Development

Scripts follow URScript SW5.21 standards:
- No struct usage (use lists/poses)
- Conservative motion parameters
- Comprehensive error handling
- Thread-safe force monitoring

## License

Private repository - All rights reserved

## Author

Alex - 2025