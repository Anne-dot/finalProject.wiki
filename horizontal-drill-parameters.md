# Horizontal Drill Parameters and Calculations

## Summary
This document defines essential parameters for horizontal drills in a Biesse Rover CNC milling center running Mach3 control software. It details measurements and calculations needed for safe operation of the horizontal drill block where drills can move in X and Y directions. This documentation is critical for implementing safety features and accurate tool positioning in the extended tool management system.

## Critical Measurements

### Physical Parameters
- Total drill length: Maximum possible drilling depth
  * Operator measured value in X/Y axis
  * Required database input
  * Used in drilling depth calculations

- Holder Z offset: Fixed distance from drill center to holder bottom
  * Constant value in Z axis
  * Same for all drills in horizontal block
  * Used in Z height calculations

- Tooltip Z offset
  * Same as holder Z offset (constant)
  * Used in Z positioning calculations

- Maximum drill depth
  * Future safety parameter - not in current scope
  * Will be used to limit drilling depth

### Movement Parameters and Calculations

G00 (Rapid Movement):
- Safe Z height = workpiece Z + holder Z offset + safety margin
- X/Y position = target position (based on drill length)

G01 (Drilling Operation):
- Drilling Z = workpiece Z + holder Z offset
- Movement restricted to single axis (X or Y)
- Maximum travel distance = total drill length

## Operational Use Cases
- Tool change positioning: Uses safe Z height
- Drilling operation: Uses drilling Z height
- Retraction: Reverses drilling path in X/Y

## Safety Constraints
- G01: Single axis movement only (X or Y)
- G00: Must be at safe Z height for any X/Y movement
- Retraction: Must follow drilling path