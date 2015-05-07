# Overview

![](https://lh5.googleusercontent.com/-Hk5yopkXPbU/VUUbPL4IOSI/AAAAAAAABVo/RmlfVXGSSUI/w180-h279-no/Overview.png)

## Usage and Workflow

Once activated, a new Snap Utilities panel will be added to the viewport toolbar, so long as a mesh object is selected. The toolbar is shown in both Object Mode and Edit Mode under the Snap Utilities tab.  The basic workflow is to first select an object, select LINE tool, and perform the operation with the LMB, when satisfied, finalize the transaction with a double click of the RMB.  

## Using LINE tool

![](https://lh6.googleusercontent.com/-_bWV8wsFkas/VThZ5EvVyGI/AAAAAAAABRM/e7cdKl0NCho/w1185-h650/DrawLine2.gif)

After selecting the first point with the "RMB" you can specify the length of the line just by typing a value and pressing "Enter". When approaching the cursor to a face, edge or vertex, the cursor is automatically snapped to the element - The cursor can also be snapped to center or perpendicular of an edge. The controllers "X", "Y", "Z" and "Shift" constrain the cursor movement around the highlighted element

### Using constraint Shift

The constrain ‘Shift’ is useful for making parallel lines.
To see this constrain working, you need to have your cursor over an edge.

![Shift](https://lh3.googleusercontent.com/-oxgSnOSRAsE/VTvVMSGXf_I/AAAAAAAABSE/4tjju_vBWHw/w1055-h549-no/ShiftSnap.gif)

### Creating Faces

In version 3.9, was implemented the option "create faces". A face is defined by enclosed edges:

![](https://lh5.googleusercontent.com/-QOBkQBpCqKQ/VUUXxb6VHGI/AAAAAAAABUk/rCv89aPcqGw/w575-h376-no/Snap%2BTools%2Bcap.png)

### WHEN A FACE IS CREATED...
When it detected the drawing of a closed segment:
![](https://lh4.googleusercontent.com/-1djfXX00t2E/VUUX_poXgLI/AAAAAAAABUk/2WZhMPqFfOo/w575-h159-no/L1.png)

When the last vertex of the segment binds to an edge that connects another vertex of the segment:
![](https://lh3.googleusercontent.com/-LWL5OGHnPoE/VUUYDIJbBZI/AAAAAAAABUk/g2eAcYtaTbg/w575-h183-no/L2.png)

When detected isolated edges loop:
![](https://lh3.googleusercontent.com/-BqtN_3AurZ0/VUUYE8BuxpI/AAAAAAAABUk/Yf0OZNI_jF4/w575-h165-no/L3.png)

When redesigned existing edges and the vertex of the last segment binds to an edge that connects another vertex of the segment:
![](https://lh5.googleusercontent.com/--m_OLLdrarQ/VUUYGgT0oSI/AAAAAAAABUk/buXTpR7n4a4/w575-h181-no/L4.png)

### Preview:
![](https://lh6.googleusercontent.com/-U_sfgJMirYE/VUUYyyuPlII/AAAAAAAABVA/vHGNWpbNxjg/w952-h530-no/Retop.gif)

## Controllers

**'X'** = Constraint the cursor movement on the axis X

**'Y'** = Constraint the cursor movement on the axis Y

**'Z'** = Constraint the cursor movement on the axis Z

**'Shift'** = Constraint the cursor movement towards an edge

**'Enter'** = Confirms the numerical value written in the header for the line length

**'LeftMouse'** = starts the lines drawing

**'RigthMouse'** = 1 click stops the lines drawing, 2 clicks completes the tool's execution

**'TAB'** = Snap limited only Faces

**'ESC'** = cancel