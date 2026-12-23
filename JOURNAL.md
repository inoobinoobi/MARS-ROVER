# Development Journal: Mars Exploration Rover

This journal records the development stages, problems and design decisions behind my AutoCAD rover project. The entries follow the order of the build rather than assigning unrecorded dates or hours.

## Entry 1 (1 am,20/12/26): Planning the rover

As to learn and get better at cad i wanted to make something crazy like mars rover, so just for example i took insprition from this image.
<img width="236" height="305" alt="image" src="https://github.com/user-attachments/assets/46549a44-8454-448d-81f7-45ded068c446" />
I divided the work into smaller parts (Thus the huge amount of layers, which in fact doses make the job a lil easier), like divied body, chasis. Also used mm for the geometry.

## Entry 2 (around 2 am,20/12/26): Chassis and suspension

I made a box and started give it a lil structure by giving it supports and the six suspension system, here mirror3d was used to do the suspansion system on both sides. The main goal was to create an assembly with visible connections between the chassis, suspension and wheels. The bogie was create just for concept , tho the possible next project related to this might be a simulation. 

## Entry 3(Around 3:30 am was this finished ,20/12/26): Robotic arm 
AI USED HERE (even tho it sucked balls and i basically had interfarence between some componets till the end, and it didnt help me do stuff i wanted.)

I put a robotic arm  with multi joints and added mounting plate and hollow soil sampling scoop.

Also made the sattlite and the antena for comunication.

Did interfare and changing stuff for the arm joints like 3 or 4 times, tired to fix the issue by subtracting and it didnt work (ai said 'boom it worked' while it still showed interfarence),

In end it explained that it is possible to happen because the fact that my model is a bit realistic and is having a movable joint (which causes this interfarence).

<img width="1919" height="1079" alt="Screenshot 2026-12-19 060821" src="https://github.com/user-attachments/assets/678eb0ce-62ed-418a-bbc6-bdc20c9cab92" />


## Entry 4 (around 5 am ,20/12/26): Scientific instruments and wiring

I worked on instrument housings for atmospheric, radiation and environmental monitoring (basssiacly a concept and only for the fact that i tried to make the model a bit realistic). I added a junction box and attacthed external cables connecting the instruments to it.
The cable geometry used 3D polylines and swept circular profiles.

while checking for interfarence, found that the cables that were attached to the solar panel were interfaring, so i just moved them in their x axis a lil. 

## Entry 5 (around 6 am ,20/12/26): Wheel motors and fasteners

Now to make the wheels i just use 2 cylinders and subtract the smaller one, I put up the end caps and hub caps. For the fasteners used circular array on each wheel.

Accidently put the fasteners about 150 mm away from the wheels so i had to make them come a lil closer.

I didnt know how closer so i just moved till it looked like it had no gap and it also didnt interfare.

<img width="1263" height="873" alt="Screenshot 2026-12-19 042047" src="https://github.com/user-attachments/assets/277f7370-b323-401f-995b-3f9f7bd21aa4" />


## Entry 6(7 am , 20/12/26): Finishing 

I worked on suspension retaining caps, triangular reinforcement plates and protective skid plates beneath the rover.

The angled skid plates produced interference highlights because they met the chassis in overlapping regions. For the static model, the intended approach was to combine the appropriate chassis and skid plate solids with UNION.

I also added external radiator bases and cooling fin arrays. These represent conceptual thermal management systems, not a verified cooling design.




## Entry 10: Final inspection and documentation
I built the access panels first along with the upkeep handles and hinges. The lock housings came next and lights were added too including the rear ones. This gave the body a feel like a machine you could fix if needed. I kept things simple though since the project was about CAD assembly work and not actual hardware. 

The last step was the review to get it ready. I looked for floating parts and spots where things overlapped by mistake. It seems like everything stayed even overall. The rear access panels got checked again just to confirm. Nothing floated. Nothing overlapped. 


<img width="671" height="784" alt="Screenshot 2026-12-19 073529" src="https://github.com/user-attachments/assets/29f4f0f7-6bec-4edf-95fb-f560be4faf1a" />


