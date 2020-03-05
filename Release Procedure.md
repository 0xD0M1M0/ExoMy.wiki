# Approach

The tracked GitHub repository shall contain the **source** files (SolidWorks, Fritzing, Code, etc.).
All **exported** file formats (STL, STEP, PNG, PDF, etc.) shall be packaged into a zip file, that is attached to a release.
This helps to reduze the total file size of the repository.

People building ExoMy should only download the packaged zip file.  

# GitHub

# Software

# Fritzing

# Solidworks
The export, modification and updating of all files is drastically simplified with the use of [#TASK](https://centralinnovation.com/solidworks/extensions/task-by-central-innovation/).

## Preparations

1. Make sure **all** parts are in the assembly. This includes cables, screws, zip ties, glue, etc. The bill of materials are generated from the drawings so only if it is Solidworks, will it be ordered.
4. Copy *Template ExoMy Release v0.0.0* and rename to remove *Template* and set the release number.

## Batch Exporting
It is important that the tasks will be run on all configurations. Active the option in the bottom right corner of the task window as shown here:

[[/images/release/Configuartion_Option.PNG]]


### Design Freeze
Enable Feature freezing in Solidworks.

Freeze all parts using #TASK.

Items Scope: ExoMy/Mechanical Design

Tasks: Freeze Feature Tree

- Naming of files should be  for assemblies & parts and '''[$title]''' for drawings.

### Parts
Options applying for all parts exports.

Output File Name: '''[$title]\_[$conf]'''

#### STL:
Drag and drop all 3D print parts (**not** assemblies) into the item scope.

Items Scope: ExoMy/Mechanical Design/P\*\_FILENAME.SLDPRT

Task: Export

Destination Folder: ExoMy/ExoMy Release vx.x.x/Parts/STL

#### Generate Multi Color STLs:
Manually export the \*.STL files of the bodies and name them:
...


#### JPGS:
Items Scope: ExoMy/Mechanical Design

Task: Publish Images

Publish Options: Zoom To Fit, Isometric, (Photo Realistic Images (Did not work for me...))
Watermark Location: Bottom Right
Watermark Image: /ExoMy.wiki/images/release/esa_logo_black.bmp
Output Folder: ExoMy/ExoMy Release vx.x.x/Parts/JPEG


#### STEP:
- Run Export on all Parts in the main folder to create a step file for all the configurations of all subassemblies and parts.

### Drawings
Options applying for all drawing exports.

Items Scope: ExoMy/Mechanical Design/Drawings

Output File Name: '''[$title]'''

#### Update Drawings
Task: Update And Save

Options: Rebuild, Zoom To Fit

Then go through the drawings and make sure the baloons and tables are correctly set.

#### PDFs:
Tasks: Save PDF

Destination Folder: ExoMy/ExoMy Release vx.x.x/Drawings/PDF

Options: Save Only Current Sheet

#### High Quality Previews:
Go to Options > Export > File Format: > TIF/PSD/JPG/PNG

Set *Output as = Print capture*

Set *DPI: 100*

Paper *Size: A3 Landscape*

Task: Export

Destination Folder: ExoMy/ExoMy Release vx.x.x/Drawings/JPEG

Extension: JPEG

#### BoMs CSV:
Task: Export Table

Destination Folder: ExoMy/ExoMy Release vx.x.x/Drawings/CSV

Output Format: csv

Match Pattern: *


#### BoMs Excel

## Export .glb