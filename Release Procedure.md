# GitHub

# Software

# Fritzing

# Solidworks
## Preparations

<!-- 2. Hide Skeches and Planes in all parts. One way is to search the item tree for plane and manually hiding them on a component level basis. There might be easier ways though. -->
3. Freeze the design
4. Copy *Template ExoMy Release v0.0.0* and rename to remove *Template* and set the release number.

## Batch Exporting

- Download #Task by Central Innovation
- Naming of files should be *[$title]_[$conf]* for assemblies & parts and [$title] for drawings.
### Parts

#### To generate JPGS:
- Run "Orient to Isometric" task on the whole folder
- Run "Export" on the whole folder

#### To generate STEP:
- Run Export on all Parts in the main folder to create a step file for all the configurations of all subassemblies and parts.

#### To generate STL:
- Run Export on all 3D-printed parts (Pxx_). Make sure the 
Do NOT try to export the Main Assembly to .STL as it will create an .STL for each part.

### Drawings

#### To generate PDFs:

#### To generate BoMs:

#### To generate High Quality Previews:
Go to Options > Export > File Format: > TIF/PSD/JPG/PNG
Set *Output as = Print capture*
Set *DPI: 100*
Paper *Size: A3 Landscape*

Run Export of JPGS on all drawings