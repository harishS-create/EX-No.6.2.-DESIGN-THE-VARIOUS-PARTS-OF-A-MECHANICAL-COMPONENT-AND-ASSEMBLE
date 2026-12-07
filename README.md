# EX No.6.2.DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE
## DATE:07/12/2026

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:
STEP 1: Identifying the Given Model & Creating Individual Parts
Carefully inspect the input engineering drawings of all individual mechanical components—Base, Gear Linkage, Secondary Linkage, and Finger—noting all key dimensions, thicknesses, hole diameters, and slot clearances.

Open Autodesk Fusion 360 (Ctrl + N), create each individual part in a separate design file using Create Sketch, Extrude, Fillet, and Hole/Cut tools, and save all four part files into your project folder.

Start a New Design (Ctrl + N) for the main assembly and save it immediately (e.g., EX-No-6.2-Assembly) so external components can be inserted using a bottom-up assembly approach.

STEP 2: Importing the Components into the Assembly Project
Go to Insert > Insert Derive on the top toolbar (or open the Data Panel on the left, right-click each saved part, and choose Insert into Current Design).

Import all required components into the assembly workspace one by one:

Base

Gear Linkage

Secondary Linkage

Finger

Verify that each imported part appears clearly as a separate component in the Browser tree on the left.

STEP 3: Placing and Grounding the Base Model on the X-Y Plane
Position the Base component onto the X-Y plane at the origin so it acts as the fixed reference foundation for the entire assembly.

Right-click the Base component in the Browser tree and select Ground (a pin icon appears next to it) so the base remains stationary while the remaining links are aligned onto it.

STEP 4: Aligning the Gear Linkage onto the Base
Select Modify > Align from the toolbar to position the imported Gear Linkage into its respective mounting slot on the Base.

In the Align dialog box:

First, select the From coordinates (center face, edge, or axis snap point) on the Gear Linkage.

Next, select the corresponding To coordinates on the target slot of the Base model.

If the Gear Linkage appears inverted or misaligned at first, click the Flip option in the Align dialog box to bring the component into the desired orientation, then click OK.

Apply Assemble > Joint (such as a Revolute or Rigid joint) at the pivot hole if rotational motion or permanent locking is needed.

STEP 5: Aligning the Remaining Components & Fine-Tuning Fit
Repeat the same Modify > Align procedure (selecting From coordinates, To coordinates, and using Flip as needed) to assemble the Secondary Linkage and Finger components onto their respective slots and pivot points on the Base and Gear Linkage.

Note — Fine Adjustment: If any component does not fit properly or slightly interferes inside its slot, select Modify > Move/Copy (M), adjust the pivot point if necessary, and translate or rotate the component cleanly into the slot.

STEP 6: Converting the Assembled Model into an Orthographic View
Save the completed assembly (Ctrl + S).

Click the Workspace Switcher dropdown in the top-left corner and select Drawing > From Design.

Keep Full Assembly selected, choose the drawing standard (ISO or ASME), confirm Units are set to mm, select the Sheet Size (A3 or A4), and click OK.

Place the Base (Front) View on the sheet, then use Projected View to generate the Top View, Side View, and Isometric View to complete the orthographic projection.

### Note: 
If the components do not fit properly into the slots, it can be moved into the slot using the Move option.

## INPUT: 
![image](https://user-images.githubusercontent.com/113594316/199641859-1ebade5e-7bb4-4047-aa4b-89ae1d934ba0.png)

## OUTPUT:
<img width="1128" height="786" alt="6 2" src="https://github.com/user-attachments/assets/8dafb781-0c3f-4818-b424-d9e99bcef42c" />


## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
