# Urban Dynamics

[View the project on Rodrigo Gallardo’s website](https://www.rodrigogallardo.com/urban-dynamics) · [Grasshopper definition](<grasshopper/SCRIPT%20FOR%20OPTIMIZING%20SKATE%20RAMPS.gh>)

How should a ledge carry a landing? The study varies the riding surface and its supporting truss, comparing material use with the largest axial force in a member. A park plan links individual obstacles into approaches, slides, and rollaways.

![Physical study of the geometry of a skate obstacle.](images/urban-physical-model.webp)

The original MIT workshop used Rhino, Grasshopper, and Karamba3D. The portfolio documents the source profiles and offers an interactive truss comparison. A later motion study at the MIT.nano Immersion Lab follows an ollie from takeoff to landing.

## Reading the force in a ramp truss

The graph assembles the linear elements, supports, and loads into a Karamba3D model. After analysis, it takes the absolute value of each member’s normal force so tensile and compressive magnitudes can be compared.

| Component output | Connected input |
| --- | --- |
| `Create Linear Element (Karamba3D) · Element` | `Assemble Model (Karamba3D) · Elem` |
| `Assemble Model (Karamba3D) · Model` | `Analyse (Karamba3D) · Model` |
| `Analyse (Karamba3D) · Analysed Model` | `Beam Forces (Karamba3D) · Analysed Model` |
| `Beam Forces (Karamba3D) · Normal Force [kN]` | `Absolute · Value` |

The archived definition records Karamba3D 3.1, Nautilus 1.9.7, and Pufferfish 3.0. Reconnect the ramp profile and check the supports and loads before comparing force values.

**Project** · Rodrigo Gallardo, MIT 4.184, Fall 2024. Instructor · Mark Goulthorpe.
