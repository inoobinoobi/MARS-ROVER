# Development Journal: Mars Exploration Rover

This journal records the development stages, problems and design decisions behind my AutoCAD rover project. The entries follow the order of the build rather than assigning unrecorded dates or hours.

## Entry 1: Planning the rover

I wanted to create a complete Mars rover model instead of a single mechanical part. I planned a six-wheel design with a central chassis, rocker-bogie suspension, solar panels, an antenna and a robotic arm.

I divided the work into smaller systems so I could model and inspect each part individually. I organised components using dedicated layers and used millimetres for the geometry.

## Entry 2: Chassis and suspension

I worked on the main rover body, its structural supports and the six-wheel suspension layout. I used repeated and mirrored geometry to keep both sides of the vehicle symmetrical.

The main goal was to create a believable assembly with visible connections between the chassis, suspension and wheels. The rocker-bogie layout was modelled conceptually rather than simulated as a moving mechanism.

## Entry 3: Power and communication

I added two solar panels, their mounting structures and the communication antenna. I also included housings for the rover's electrical systems.

This stage made the rover look more complete. I had to consider how the panels and antenna would fit alongside the other equipment without blocking them.

## Entry 4: Robotic arm and sampling system

I developed the robotic arm with an upper arm and forearm. During an interference check, I found that these solids overlapped at the elbow.

I used a copy of the upper arm as a cutting solid and applied SUBTRACT to remove the overlap from the forearm. I then repeated the interference test between the two arms. AutoCAD reported no interference.

I continued with a wrist actuator, mounting plate and hollow soil sampling scoop. The scoop is a simplified rectangular design. The arm's full range of motion remains untested.

## Entry 5: Scientific instruments and wiring

I worked on instrument housings for atmospheric, radiation and environmental monitoring. I added a junction box and planned external cables connecting the instruments to it.

The cable geometry used 3D polylines and swept circular profiles. I also worked on the solar panel cables and their connection to a power distribution box.

During an interference check, the solar cables appeared to intersect their mounting pillars. The correction was to shift the cable routes by 30 mm along the X-axis, away from the pillars. The final cable connections still need verification against the saved model.

## Entry 6: Wheel motors and fasteners

I added external motor housings, end caps and central hub caps. I used a circular array for the eight fasteners on each wheel and repeated it across the six wheels.

I initially moved the fasteners 10 mm outward to avoid interference. However, this created visible gaps between the fasteners and their mounting surfaces.

After inspecting the rover from above, I moved the arrays back towards the wheels. This taught me that an assembly can have no interference and still contain disconnected parts. I need to assess both contact and clearance.

## Entry 7: Structural and thermal details

I worked on suspension retaining caps, triangular reinforcement plates and protective skid plates beneath the rover.

The angled skid plates produced interference highlights because they met the chassis in overlapping regions. For the static model, the intended approach was to combine the appropriate chassis and skid plate solids with UNION.

I also added external radiator bases and cooling fin arrays. These represent conceptual thermal management systems, not a verified cooling design.

## Entry 8: Maintenance and exterior equipment

I developed rear access panels, maintenance handles, hinges and lock housings. I also worked on the front and rear lighting.

These additions made the body feel more like a serviceable machine. I kept the mechanisms simple because the project focuses on CAD assembly design rather than working hardware.

## Entry 9: Revising the camera system

When I inspected the complete model, I found floating camera and navigation components above the rover.

Rather than rebuilding the elevated camera mast, I decided to delete the floating components and remove the mast from the design. I switched to a simpler concept with compact hazard cameras mounted directly on the body.

The subsequent exterior plan included proximity sensor housings and protective bumpers.

## Entry 10: Final inspection and documentation

The final stage focused on checking the overall assembly and preparing it for presentation. The inspection process included checking for floating components, confirming symmetry and identifying unintended intersections.

I also planned materials, a realistic render, an engineering drawing with multiple views and a bill of materials.

The editable DWG remains the main deliverable. The render, drawing PDF and bill of materials should be included with the final submission when exported.

## What I learned

- Building a complex CAD model is easier when I divide it into individual subsystems.
- Mirroring and arrays help maintain consistency across repeated components.
- Interference checks identify overlapping solids, but they cannot detect floating components.
- Sometimes simplifying a design is better than keeping an unnecessary feature.
- A visually complete CAD model is not the same as a mechanically validated design.

I used AI assistance to guide AutoCAD commands and troubleshoot geometry problems. I carried out modelling and revisions in AutoCAD.

## Remaining validation

- Confirm final fastener seating and other component connections.
- Recheck unintended interference in the complete saved DWG.
- Test suspension and robotic arm movement.
- Validate structural, electrical and thermal designs before any physical implementation.

No work durations have been estimated in this journal. Any required time log should use the actual tracked sessions.
