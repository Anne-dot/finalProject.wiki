# Unified CSV Structure for Tool Management

## Version
21.02.2025

## Summary
This document defines the complete CSV structure for all tool types in the Biesse CNC machining center. It shows common fields across all tools, machine constants, and operator inputs.

## Common Fields (All Tools)
- tool_number: Unique identifier (Int)
- tool_type: [Mill, VerticalDrill, HorizontalDrill, Saw, Empty] (dropdown)
- tool_direction: Movement axis code from direction_codes.csv (Int)
- rotation_direction: [CW, CCW, Empty] (dropdown)
- diameter: For clearance and operations (Float, operator input)
- tool_length: Measured length of drills/mills when in holder (Float, operator input)
- max_working_length: Maximum operational length (Float, operator input)
- tool_holder_z_offset: Offset for Z calculations (Float, constant for drills/saw, operator input for mills)
- in_spindle: Current spindle status (Int, operator update, 1 or 0)
- last_change_time: Last tool change timestamp (DateTime, automatic update)
- notes: Additional information (String, operator input)
- description: Detailed tool information (String, operator input)

## Tool-Specific Fields

### Horizontal Drills
Constants:
- holder_z_offset: Fixed distance to holder bottom (Float)
- tooltip_z_offset: Fixed distance to tooltip (Float)
- holder_x_offset: Fixed distance in X axis (Float)
- holder_y_offset: Fixed distance in Y axis (Float)

### Saw
- blade_width: For cutting width calculations (Float, operator input)

## Field Usage Notes
- All measurements in millimeters
- Timestamps in ISO format

### Empty Tool Handling
For removed or empty tool positions:
- ToolNumber: Retained
- ToolType: "Empty"
- Numeric fields: 0
- Text fields: "" (empty string)
- Timestamps: NULL
- in_spindle: 0

### Active Tool Rules
- Empty fields not allowed for active tools
- N/A used for non-applicable fields in active tool records

## Calculated Values (Not in CSV)
- total_length: Calculated from components
- manual_change_needed: Determined programmatically
- safety parameters: Derived from constants and inputs