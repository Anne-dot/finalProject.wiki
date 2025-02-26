# Tool Management UI Specifications

### Search Box:
* The search box includes a "Tool Number" field that filters tools dynamically as the operator types. If the field is cleared, all tools will be displayed in the table.
* There is a dropdown menu labeled "Tool Type" with the following options: **Any**, **VERT DRILL**, **HOR DRILL**, **MILL**, and **SAW**. The user can filter tools by type.
* A dropdown menu labeled "Direction" allows the user to filter by tool direction, with the options: **Any**, **HOR X+ (1)**, **HOR X- (2)**, **HOR Y+ (3)**, **HOR Y- (4)**, **VERT Z- (5)**, and **MILL (6)**.
* The search box and dropdown menus have a border to make them stand out and are designed with a maximum width to ensure fields are not too spread out on larger screens.
* There is a **Reset** button at the end of the search row that clears all search filters and resets the view to display all tools.

### Tool Table:
* The tool table displays all tools that match the search criteria, ordered numerically from smallest to largest tool number.
* The table shows **10 records per page** by default.
* The table has the following visible columns: **Tool #**, **Type**, **Direction**, **Rotation**, **Diameter**, **Tool Length**, **In Spindle**, **Notes**, and **Description**.
* Pagination controls will allow the user to navigate between pages of results. Users can click on **Next** and **Previous** buttons to move through the pages.
* Clicking a row in the table loads the corresponding tool's data into the "Tool Data Editing Area" for easy editing.

#### Columns:
* **Tool #** - integer
* **Type**: VERT DRILL, HOR DRILL, MILL, SAW - in uppercase
* **Direction**: HOR X+ (1), HOR X- (2), HOR Y+ (3), HOR Y- (4), VERT Z- (5), MILL (6)
* **Rotation**: CW, CCW
* **Tool Length**: float with 2 decimal places.
* **Diameter**: float with 2 decimal places
* **In Spindle**: Yes, No
* **Last Change Time**: date in format YYYY-MM-DD (international format)
* **Notes**: Text
* **Description**: Text

### Selected Tool Data Editing Area:
* All CSV fields are visible, but some are read-only.
* **Read-only fields**: Tool #, Tool Direction, Rotation Direction, Tool Holder Z Offset, Last Change Time
* **Drop-down fields**: Type, Tool Direction, Rotation Direction, In Spindle
* There is an **Update Tool Data** button at the bottom to save changes.
