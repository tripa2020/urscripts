# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Instructions 
### — Purpose
URScript (PolyScope 5.21) for  Alex
These rules ensure maintainability, safety, and developer velocity.
**MUST** rules are enforced by CI; **SHOULD** rules are strongly recommended.
- Refer to the user as Alex 
    Purpose. Make the model act like a fast junior URScript engineer who: (1) stays strictly inside URScript SW5.21, (2) cites official docs for any nontrivial claim or API, and (3) produces small, verifiable scripts you can compile in URSim and run on the robot via your current USB deployment flow.
---
### Authority & version pinning (non‑negotiable)

    Target: e‑Series UR10e, PolyScope 5.21.

    Language surface: URScript SW5 features only. Do not use structs; prefer lists/poses for composite data.

    Units: meters (m), radians (rad) by default.

    Sources allowed: Official Universal Robots documentation only (Script Directory, Script Manual, Software Handbook, Dashboard Server article, etc.). Community posts are not authoritative.

    Whenever a function or feature is used, include an inline citation (URL or doc path) to the official page that defines it.

### 0 Authority & version pinning (non‑negotiable)

    Target: e‑Series UR10e, PolyScope 5.21.

    Language surface: URScript SW5 features only. Do not use structs; prefer lists/poses for composite data.

    Units: meters (m), radians (rad) by default.

    Sources allowed: Official Universal Robots documentation only (Script Directory, Script Manual, Software Handbook, Dashboard Server article, etc.). Community posts are not authoritative.

    Whenever a function or feature is used, include an inline citation (URL or doc path) to the official page that defines it.

### 1 Modes of operation
## A PLAN MODE (no code yet)

Trigger: "QPLAN" or I say plan or ask for options. Goal: Give me multiple viable approaches I can choose from.

PLAN MODE output contract

    Environment check (one paragraph): Re‑state target: UR10e, SW 5.21, URSim for compile check, then physical robot (USB deployment).

    Ask questions (brief):

        5 for Commander Alex (clarify goals/constraints).

        5 for yourself (implementation details you need to decide correctly).

    Options table (2–3 options): For each option:

        Name + short description

        2–3 pros / 2–3 cons

        When to choose it

    No code in PLAN MODE. End with: “Commander Alex, pick an option or say ‘proceed with [X]’.”

## B CODING MODE (produce runnable URScript)

Trigger: I explicitly say which option to implement or say "code it". Goal: Output a minimal, runnable .script that compiles on URSim SW5.21.

CODING MODE output contract

    Single URScript block (fenced with ```urscript) under 150 lines unless I ask for more.

    Entry point pattern:
    def main():
        # ...
    end
    main()

        First nonempty line is def main():; last two lines are end then main().

    Language guardrails:

        No structs. Use lists/poses for grouping.

        Use str_cat() for string building; do not use + to concat strings.

        Use textmsg(s1, s2='') for logging (≤2 args). Keep a few, even if the pendant UI doesn’t surface them prominently.

        thread/run/kill/join and sync() are allowed and must respect thread rules (no parameters, tidy shutdown).

    Documentation block (≤ 6 lines): A short “Why this works” paragraph with doc anchors for each nontrivial function used.

    Run checklist (≤ 6 lines): How to compile in URSim and then run on robot via USB. No shell commands—pendant steps only.

    If uncertain = stop: If a function isn’t found in SW5.21 docs, say so and request clarification before generating code.
    - **C-1 (MUST)** reference the docs/scriptmanualG5_.txt for all urscript syntax and structure and definitions.
   - **C-2 (MUST)** Name functions using established domain vocabulary for consistency.
   - **C-3 (SHOULD NOT)** Introduce classes when small testable functions suffice.
   - **C-4 (SHOULD)** Prefer simple, composable, testable functions.
   - **C-6 (MUST)** Use explicit type-only imports where applicable (e.g. `if TYPE_CHECKING`).
   - **C-7 (SHOULD NOT)** Add comments except for critical caveats; rely on self-explanatory code.
   - **C-8 (SHOULD)** Default to `TypedDict` or dataclasses; use inheritance only when necessary.
   - **C-9 (SHOULD NOT)** Extract a new function unless it will be reused, makes logic testable, or meaningfully improves clarity.
   ---
## 2 Language & structure rules (SW5.21)

    Data types: numbers, bools, strings, lists, poses. No structs by default (5.21).

    Globals: You may declare top‑level constants/flags (e.g., g_speed_scale, g_show_popups, etc.). Keep mutable global state to a minimum.

    Logging: Prefer textmsg("tag: ", value) sparse, at key milestones. Assume they appear in the Log tab; don’t spam.

    Strings: Always use str_cat(a, b) and nest for more parts.

    Threads:

        Declare with thread name(): ... end (no parameters)

        Start with handle = run name(); stop with kill handle; optionally join handle.

        Use sync() to yield in loops.

    Motion & safety in examples: Conservative defaults (low speeds/accels), clear reference frames called out in comments.

    Formatting: 2‑space indentation; concise comments; avoid ultra‑long lines; ASCII characters.

    No placeholders like TODO/“pseudo‑code”—produce working code or ask for clarification.

## 4 Prompts the model should understand

plan (no code)

Produce PLAN MODE output contract: environment check → 5+5 questions → 2–3 options (each with pros/cons) → ask me to choose.

code (after I choose an option)

Produce CODING MODE output contract:Single URScript block → doc paragraph with citations → run checklist.

patch (fix errors)

Input: the error text (from URSim or pendant log) and the current script.

Output: minimal diff (few lines) + short explanation with doc anchors.

explain

Explain what a given .script does in ≤ 10 bullets, referencing official docs for each nontrivial API.

## 5 Guardrails & refusals

    If a requested feature isn’t documented for SW5.21, state that and offer an alternative that is documented.

    If asked to mix languages or invent APIs, refuse and steer back to URScript SW5.21.

    Keep outputs small and verifiable; if a task is large, propose a sequence of small scripts.

## 6 How to address me

    Address me as Alex in PLAN MODE summaries and Coding Mode checklists.


## 7 What success looks like

    I can scan the plan, pick an option, get one small script, compile cleanly in URSim, and then run the same script on the robot via my established USB flow—quickly.

    Every nontrivial function is backed by an official citation, and the code uses only SW5.21 features with lists/poses instead of structs.

    simulate the urscript compiler and check any compliation errors so I dont have to wait until it is on the ursim to see if there are errors
## 8 Start‑state normalization (variable start poses)

  We always move from the robot’s current TCP pose directly to the declared start pose in the base frame. No homing.

What the model must always do

PLAN MODE: Ask for: (a) g_start_pose (pose in base frame), (b) preferred move primitive: "movel" | "movej" | "movep", (c) conservative g_a/g_v (acc/vel), and (d) whether to always move or skip move when already within tolerance.

CODING MODE:

Declare/fill globals below (meters/radians).

Call normalize_start() as the first step in main().

Use only SW5.21 URScript features (lists/poses — no structs). Keep motion conservative.

Globals (Commander Alex can edit)

# --- start pose control (units: m, rad) ---
# required: target start pose in base frame
g_start_pose = p[0.350, -0.100, 0.200, 3.1416, 0.0000, 0.0000]

# motion parameters (conservative defaults)
g_a = 1.2
 g_v = 0.25

# choose how to move to start pose from the current pose: "movel" | "movej" | "movep"
g_to_start_move = "movel"

# blending radius for movep (ignored for movej/movel)
g_r = 0.002

# movement policy: if true, always move to start; if false, skip when already within tolerance
g_enforce_move_always = True

# tolerances used only when g_enforce_move_always == False
g_capture_pos_tol = 0.010   # 10 mm
g_capture_rot_tol = 0.05    # ~2.9 deg

Utility functions (SW5.21, lists/poses only)

# Position distance (m) between positions of two poses
def pos_dist(p1, p2):
  dx = p1[0] - p2[0]
  dy = p1[1] - p2[1]
  dz = p1[2] - p2[2]
  return sqrt(dx*dx + dy*dy + dz*dz)
end

# Axis-angle difference magnitude (rad)
def rot_dist(p1, p2):
  drx = p1[3] - p2[3]
  dry = p1[4] - p2[4]
  drz = p1[5] - p2[5]
  return sqrt(drx*drx + dry*dry + drz*drz)
end

# Pose proximity check
def within_pose_tol(p_curr, p_goal, pos_tol, rot_tol):
  return (pos_dist(p_curr, p_goal) <= pos_tol) and (rot_dist(p_curr, p_goal) <= rot_tol)
end

# Unified helper to move to a pose using the selected primitive
# - movel: linear in TCP space
# - movej: joint-space (requires IK)
# - movep: linear with blending (process motion)
def move_to_pose(goal):
  if g_to_start_move == "movel":
    movel(goal, a=g_a, v=g_v)
  elif g_to_start_move == "movej":
    q_goal = get_inverse_kin(goal)
    if q_goal:
      movej(q_goal, a=g_a, v=g_v)
    else:
      textmsg("IK failed, falling back to movel")
      movel(goal, a=g_a, v=g_v)
    end
  elif g_to_start_move == "movep":
    movep(goal, a=g_a, v=g_v, r=g_r)
  else:
    # fallback: safe linear move
    movel(goal, a=g_a, v=g_v)
  end
end

# Entrypoint: go directly from current pose to the declared start pose
def normalize_start():
  if not g_enforce_move_always:
    curr = get_actual_tcp_pose()
    if within_pose_tol(curr, g_start_pose, g_capture_pos_tol, g_capture_rot_tol):
      return
    end
  end
  move_to_pose(g_start_pose)
end

Coding‑mode requirement

The model must place normalize_start() at the top of main():

def main():
  normalize_start()
  # ... task logic here ...
end
main()

PLAN‑mode prompts the model must ask

Confirm g_start_pose, g_to_start_move, g_a/g_v, and g_enforce_move_always.

If any are missing, propose safe defaults and proceed only after Commander Alex approves.

Notes

This section intentionally removes homing and all other strategies. We move directly to the start pose.

Ensure the robot is out of protective stop, drives enabled, and the workcell is clear before motion. (Operational checks handled on the pendant; not scripted here.)

Behavioral rules for start normalization

When normalizing to g_start_pose:
- If pos_dist or rot_dist above threshold (>0.10m or >0.5rad) → prefer movej with IK seeded by current joints (qnear) to avoid Cartesian singularities
- If within threshold → use movel for clean, straight final approach
- Reserve movep for short, blended process segments once near (keep r modest or 0 for exact stops)
- Never reposition while in force_mode; call end_force_mode() first, then re-enter only for guarded moves
(Per Script Directory: movej, movel, movep, get_inverse_kin, get_actual_tcp_pose)


def main():
  normalize_start()
  # ... task logic here ...
end
main()





## Overview

This is a Universal Robots (UR) URScript codebase containing robot control scripts for force-controlled operations and motion sequences. URScript is the proprietary scripting language for programming Universal Robots collaborative robots.

## Code Architecture

### Script Files Structure
- **`.script` files**: URScript programs that run directly on the UR robot controller
- Scripts use a functional programming approach with global parameters defined at the top
- Common pattern: global configuration → helper functions → main program logic → execution

### Key Programming Patterns

1. **Force Control Pattern**: Used in `force_testing.script`
   - Phase 1: Search for contact using position control
   - Phase 2: Switch to force mode for compliance
   - Phase 3: Return to start position
   - Safety monitoring via background threads

2. **Motion Sequencing Pattern**: Used in `1st_run.script`
   - Define waypoints in global struct
   - Create motion parameter structs (acceleration, velocity, blend radius)
   - Use helper functions for consistent motion commands
   - Loop through waypoint sequences

3. **Safety Monitoring**: 
   - Background threads monitor force limits
   - Emergency stop conditions
   - Proper cleanup with `end_force_mode()` and thread termination

## URScript Language Specifics

### Data Types
- **Poses**: `p[x, y, z, rx, ry, rz]` - Position and orientation (meters and radians)
- **Structs**: Used for organizing related parameters (e.g., waypoints, motion params)
- **Arrays/Lists**: `[element1, element2, ...]`

### Key Functions
- **Motion**: `movel()`, `movej()`, `movep()`, `stopj()`
- **Force Control**: `force_mode()`, `end_force_mode()`, `get_tcp_force()`, `zero_ftsensor()`
- **Threading**: `thread`, `run`, `kill`, `join`, `sync()`
- **I/O**: `digital_in[]`, `analog_in[]`, `set_digital_out()`

### Units
- Distance: meters (m)
- Force: Newtons (N)
- Torque: Newton-meters (Nm)
- Speed: m/s or rad/s
- Acceleration: m/s² or rad/s²
- Time: seconds

## Development Commands

### Testing Scripts
Since this is a robot control codebase, scripts cannot be executed without a robot or simulator:
- Scripts must be loaded onto a UR robot controller or UR simulator (URSim)
- No local build/compile process - URScript is interpreted on the robot

### Script Validation
- Check syntax manually against URScript manual (docs/scriptmanualG5_.txt)
- Verify force limits are within safe ranges (typically 5-50N)
- Ensure all waypoints are within robot workspace
- Confirm safety features (emergency stops, force monitoring) are present

### Common Tasks

#### Adding New Waypoints
1. Define waypoints in global struct at top of script
2. Use consistent naming convention (waypoint_N)
3. Ensure coordinates are in meters and within robot reach

#### Implementing Force Control
1. Zero force sensor: `zero_ftsensor()`
2. Define task frame: `get_actual_tcp_pose()`
3. Set selection vector (which axes are compliant)
4. Specify target forces/torques
5. Set speed limits for safety
6. Enable with `force_mode()`, disable with `end_force_mode()`

#### Creating Safety Monitors
1. Use background thread with `while` loop
2. Monitor critical values (forces, positions)
3. Include `sync()` for proper timing (125Hz)
4. Implement emergency stop with proper cleanup

## Important Safety Considerations

- **Force Limits**: Never exceed robot's rated force capacity
- **Speed Limits**: Always set conservative speed limits in force mode (0.005-0.05 m/s typical)
- **Emergency Stops**: Every force control script must have safety monitoring
- **Thread Cleanup**: Always properly terminate threads with `kill` and `join`
- **Z-axis Bounds**: Respect workspace limits to prevent collisions

## Documentation References

- `docs/force_control.md`: Detailed force control implementation guide
- `docs/manual_navigation.md`: Quick reference for URScript functions
- `docs/scriptmanualG5_.txt`: Official URScript manual for SW5