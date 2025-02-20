# Tool Parameters and Measurements Documentation

## CSV Structure Decision
Using a single CSV file for all tools:
- Simpler data management
- Unified tool handling
- Use N/A for non-applicable fields
- Easier to maintain and extend

## Field Definitions and Usage

### Base Parameters (All Tools)
- tool_number: Unique identifier
- tool_type: [Mill, VerticalDrill, HorizontalDrill, Saw]
- direction: Movement axis code
- diameter: Tool diameter in mm

### Geometric Parameters
For Horizontal Drills:
- total_length: Maximum drilling depth possible
- holder_offset: Distance from drill center to holder bottom
- tooltip_x_offset: Distance from holder to tooltip
- max_drill_depth: Maximum safe drilling depth

For Other Tools:
- total_length: Tool length
- Other geometric fields: N/A

### Movement Calculations

#### Horizontal Drill Positioning
- Safe Z height = workpiece_z + holder_offset + safety_margin
- Drilling Z position = workpiece_z + holder_offset
- X position = target_x - tooltip_x_offset

#### Safety Parameters
- safety_margin: Additional clearance for G00 movements
- retraction_distance: Safe withdrawal distance

### Tracking Fields
- in_spindle: Current spindle location
- last_change_time: Timestamp of last tool change

## Usage Examples
1. G00 Movement:
   - Z = workpiece_z + holder_offset + safety_margin
   - X = target_x - tooltip_x_offset

2. Drilling Operation:
   - Z = workpiece_z + holder_offset
   - Max X travel = total_length

## Parameter Relationships
- total_length must be > max_drill_depth
- safety_margin added for G00 movements
- tooltip_x_offset affects final positioning