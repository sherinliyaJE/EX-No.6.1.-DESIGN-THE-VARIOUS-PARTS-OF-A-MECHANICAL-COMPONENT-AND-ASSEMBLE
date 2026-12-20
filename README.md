# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:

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
Part 1: LINK (4 thick)

1. Sketch on the Top plane. Draw two circles 45 mm apart, centre to centre.
2. Make both circles Ø10 (this matches the 55 overall length). Add Ø6 holes at the same centres.
3. Draw tangent lines joining the two Ø10 circles, with a 5 mm neck in the middle (the width shown on the drawing).
4. Extrude (E) the profile 4 mm.
<img width="311" height="342" alt="Screenshot 2026-12-08 063221" src="https://github.com/user-attachments/assets/ef31aee5-461a-43ab-a7eb-eea47b0a5c54" />

Part 2: BASE PLATE (4 thick)

1. Sketch on the Top plane and draw the outline with the Line tool. The sides are 20 (top), 30 (left vertical), 25 (bottom), plus the slanted edges 26.47, 20.62 and 27.8. The notch is 14.2 × 20.
2. Add R3 at the corner shown. The overall size should come out to 65.29 × 63.41.
3. <img width="680" height="602" alt="Screenshot 2026-11-30 215005" src="https://github.com/user-attachments/assets/f6dec6ea-8601-4631-9199-c684035d4268" />

4. Draw four Ø6 holes, one Ø4 hole, and a 15 mm slot (Slot tool, Center to Center). Place them with D using the sheet's positions.
5. Extrude the outline 4 mm. The holes and slot cut through automatically.
<img width="311" height="342" alt="Screenshot 2026-12-08 063221" src="https://github.com/user-attachments/assets/2097e9de-0dd7-4d33-8359-9b1c63056754" />

Part 3: GEAR LINKAGE (4 thick)

1. Sketch on the Top plane. Draw an R15 circle for the gear disc, with a centre hole.
2. Draw the arm running out from the disc, 31.97 wide overall and 71.97 long, with an R5 end and R3 corner, and a hole at the end.
3. <img width="680" height="602" alt="Screenshot 2026-11-30 215005" src="https://github.com/user-attachments/assets/47f5df2b-c072-4432-b1bf-8cffb9b367a4" />

4. <img width="311" height="342" alt="Screenshot 2026-12-08 063221" src="https://github.com/user-attachments/assets/b18e20a1-a3fb-476d-8767-d975958958d2" />

5. For the teeth, use Utilities → Add-Ins → Scripts and Add-Ins → SpurGear. Match the pitch circle to the R15 disc, or copy the tooth count from your sheet.
6. Extrude 4 mm, then Join the gear and arm into one body.
<img width="311" height="342" alt="Screenshot 2026-12-08 063221" src="https://github.com/user-attachments/assets/3d9e3599-8d14-4900-a9c6-618f031630f5" />

Part 4: FINGER (10 thick)

1. Sketch on the Top plane. Draw a vertical slot for the base: two holes 25 apart, with R3 and R6 ends.
2. Draw the long arm at the angle given (44.96° / 154.44°). Make the long edge 113 and the upper edge 74. Add the R3 fillets and the 12 and 30 offsets.
3. Use D for each angle, then fully constrain the sketch (lines turn black).
4. Extrude 10 mm (the overall length of 149.84 comes from the sketch).
<img width="311" height="342" alt="Screenshot 2026-12-08 063221" src="https://github.com/user-attachments/assets/819d555d-7122-4d8a-bbea-8689ec2d17e2" />

Part 5: Assembly

1. Put each part in its own component (Assemble → New Component).
2. Use Assemble → Joint (J) → type Revolute at each hole pair.
3. Use Joint Origin on each hole's circle edge, then drag the parts to check they move like the render.
4. <img width="1407" height="783" alt="Screenshot 2026-12-08 063035" src="https://github.com/user-attachments/assets/86908b01-2174-415c-bf8d-abe5eecea528" />

## INPUT: 

#### LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413513-8fa5b9db-0546-49d0-ad4c-230b22984d3c.png)

#### BASE PLATE  
![image](https://user-images.githubusercontent.com/113594316/199413545-3b2fd515-6e27-4d28-9da3-c9ce20cb2a42.png)

#### GEAR LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413566-05708531-fc78-44c9-ab98-4f8a9066d318.png)

#### FINGER
![image](https://user-images.githubusercontent.com/113594316/199413594-5de9578e-5800-4e69-8c76-6a5749e31805.png)

#### ASSEMBLED VIEW
![image](https://user-images.githubusercontent.com/113594316/199413636-df0a61ce-964f-490d-9a16-e5986ebbf403.png)

## OUTPUT:
<img width="1920" height="1080" alt="Screenshot (72)" src="https://github.com/user-attachments/assets/37952846-85e8-41f4-a066-edce629a02c7" />

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
