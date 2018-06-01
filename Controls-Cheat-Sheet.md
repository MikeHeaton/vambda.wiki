<style type="text/css">
.blue_bg{ vstyle="color:blue;" "background-color:blue"; }
</style>
<table>
<col width="20%"><col width="30%"><col width="50%">
<th>Do This</th><th>On This</th><th>To...</th>
  <tr><td colspan="3" "background-color:blue"><b>UI</b></td></tr>
  <tr><td>Click + drag</td><td>Empty space</td><td>Pan the canvas</td></tr>
<tr><td>Mouse scroll</td><td>Empty space</td><td>Zoom the canvas</td></tr>
<tr><td>Click</td><td>'run'</td><td>Compile and run the contents of the canvas.</td></tr>
<tr><td>Click</td><td>'save'</td><td>Download the canvas contents to your computer.</td></tr>
<tr><td>Click</td><td>'Choose file'</td><td>Choose a file from your computer to load.</td></tr>
<tr><td>Click</td><td>'Load'</td><td>Load the chosen file onto the canvas.</td></tr>
<tr><td class="blue_bg" colspan="3"><b>Nodes and Edges</b></td></tr>
<tr><td>Click</td><td>A node or edge</td><td>Select the node or edge</td></tr>
<tr><td>Shift+click - drag</td><td>Empty space</td><td>Select a group of nodes & edges</td></tr>
<tr><td>Click - drag</td><td>A node or group of nodes</td><td>Move the node(s) around</td></tr>
<tr><td>Double click</td><td>Empty space</td><td>Create a new node</td></tr>
<tr><td>'e' + click</td><td>Empty space</td><td>Create a new node: if another node A is already selected, this will create an edge from A to the new node.</td></tr>
<tr><td>'w' + click</td><td>Empty space</td><td>Create a new node: if another node A is already selected, this will create an edge from the new node to A.</td></tr>
<tr><td>'e' + click</td><td>Node B, with node(s) A selected</td><td>Create an edge A -> B </td></tr>
<tr><td>'w' + click</td><td>Node B, with node(s) A selected</td><td>Create an edge B -> A </td></tr>
<tr><td>'backspace'</td><td>Selected nodes and/or edges</td><td>Delete the elements</td></tr>
<tr><td>'r'</td><td>A selected node or edge</td><td>Rename the element</td></tr>
<tr><td class="blue_bg" colspan="3"><b>Functions</b></td></tr>
<tr><td>'l' </td><td>A group of selected nodes and/or edges</td><td>Create a lambda function from the selected elements</td></tr>
<tr><td>shift + 'v'</td><td>A node inside a function</td><td>Toggle the node as an input variable</td></tr>
<tr><td>'d'</td><td>A selected group of nodes</td><td>Define the group</td></tr>
<tr><td>'r'</td><td>A colored definition bubble</td><td>Rename the definition</td></tr>
<tr><td>'r'</td><td>A selected lambda bubble</td><td>Specify the input variables for that lambda function</td></tr>
<tr><td class="blue_bg" colspan="3"><b>Comments</b></td></tr>
<tr><td>'c' + click</td><td>Empty space</td><td>Create a text comment.</td></tr>
<tr><td>'c' + click + drag</td><td>Empty space</td><td>Freehand draw a comment.</td></tr>
<tr><td>click + drag</td><td>A comment</td><td>Reposition the comment. NOTE: known bug in 0.3.0, text and scribble comments will move off-center when selected in this way. Drag towards the top-left of the screen to relocate the comments.</td></tr>
<tr><td>click + hold + 'backspace'</td><td>A comment</td><td>Delete the comment</td></tr>
</table>