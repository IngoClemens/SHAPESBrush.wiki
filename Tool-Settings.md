### Size ###
The size of the brush in world units.
### Strength ###
The strength of the smoothing effect.
### Secondary Strength ###
The strength of the secondary tool.
### Invert Pull ###
Invert the affect of the pull brush to push vertices along the normal direction.
### Relax ###
When enabled the general volume of the mesh is maintained during smoothing. Use Shift+Ctrl to smooth based on the reference mesh set in advance through the tool settings.
### Use Plane ###
Restricts the grab brush to a 2D plane depending on the view. The value defines the threshold angle at which the 2D restriction is turned off when leaving a primary 2D view.
### Depth ###
Define at which depth the brush affects the mesh. The default value of 1 means that the foremost visible surface of the mesh is edited. If only the backside of the mesh should be considered in a non-overlapping mesh this value should be set to 2.
### Volume ###
When enabled the editing is based on volume. When off the editing is based on the connected neighbours in surface mode.
### Erase Flood ###
Erase the currently cached edits for the entire mesh.
### Erase Flush Cache ###
Clear the erase cache. This sets a new starting point for the erase brush.
### Freeze Invert ###
Invert the affect of the freeze brush.
### Un-Freeze ###
Unfreeze the entire mesh. All freeze data will be cleared.
### Symmetry ###
When enabled all editing is performed symmetrical, if possible.
### Symmetry Tolerance ###
Sets the tolerance value for finding symmetry vertices. If not all symmetry vertices are affected during editing a higher value should be chosen. A value of 0 activates the automatic tolerance which is calculated through the average edge length.
### Blend Mesh ###
Use the selected mesh as the target shape to blend to with the blend brush.
### Smooth Reference Mesh ###
Use the selected mesh as the reference shape for smoothing. The mesh needs to be at the same position as the modeling mesh but can be hidden.
### Draw Brush ###
Displays the brush circle while smoothing.
### Brush Color ###
Sets the brush circle color.
### Line Width ###
Sets the line width of the brush circle.
### Show Wireframe ###
Displays the wireframe for the mesh when editing.
### In-View Message ###
Displays the in-view message when the brush is active. The message also displays the names of the blend or smoothing meshes, if  these have been set.
### Tool Tips ###
Display the tooltips for the toll settings window.

### Marking Menu ###
It is recommended to set up the brush marking menu with a hotkey to easily access major settings and functions. The hotkey can be set up from the hotkey section of the tool settings window.