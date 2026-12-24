# Plywood robot

A slim 13 ft humanoid robot in slotted plywood, with big strap-and-loop hands, visible mechanics and a ball-joint stand. It is a digital concept, for looking at, rendering or using in games.

![The plywood robot on its stand, from the front and the back](preview.png)

> **This is a display concept, not a design to build and power up.** Its joints, strength, balance and stand have not been engineered or tested. At full size it would be heavy enough to seriously hurt someone if it fell, and its joints could trap hands. Have a qualified engineer check it before using any of it for a physical build.

## Files

| File | Use it for |
| --- | --- |
| `plywood-robot.glb` | Blender, Unity, Unreal, Godot and web viewers. In color, Y up, in meters |
| `plywood-robot.step` | CAD programs. In millimeters |
| `plywood-robot.stl` | Plain mesh with no color. In millimeters, Z up |
| `source/` | The editable design, written in Partdown, a text-based CAD language |

## The design

- 225 parts, including the stand
- Sliding rams at the knees, ankles and elbows
- Finned motors at the hips, shoulders, wrists and thumbs, and geared motors at the waist and neck
- Five-fingered hands driven by blue spools and white straps
- A battery and controller pack on the upper back
- A small ball joint on the lower back that sits in a socket on the stand

To show the robot without its stand, hide the GLB objects whose names start with `stand`. It then sits 1.5 in above the floor.

The joints move in the source files. The GLB, STEP and STL files hold one standing pose, and the GLB has no rig or animation.

Designed with Claude.