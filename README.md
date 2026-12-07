# Urban Dynamics

A skate ledge’s riding surface and supporting truss change together. The Grasshopper study compares material use against the largest axial force in a member.

![Physical study of the geometry of a skate obstacle.](images/urban-physical-model.webp)

[Rhino and Grasshopper recording](https://video.wixstatic.com/video/8c6b75_d8e53eb1018c41a5b3d63989718f0899/480p/mp4/file.mp4) · [Leif’s ollie · MIT.nano](https://video.wixstatic.com/video/8c6b75_edc88b27abc44c7b86fed60cfc5b47bc/720p/mp4/file.mp4)

## Truss model

[Grasshopper definition](<grasshopper/SCRIPT%20FOR%20OPTIMIZING%20SKATE%20RAMPS.gh>). The graph uses Karamba3D 3.1, Nautilus 1.9.7, and Pufferfish 3.0. Reconnect the ramp profile, supports, and loads before comparing variants.

| Component output | Connected input |
| --- | --- |
| `Create Linear Element (Karamba3D) · Element` | `Assemble Model (Karamba3D) · Elem` |
| `Assemble Model (Karamba3D) · Model` | `Analyse (Karamba3D) · Model` |
| `Analyse (Karamba3D) · Analysed Model` | `Beam Forces (Karamba3D) · Analysed Model` |
| `Beam Forces (Karamba3D) · Normal Force [kN]` | `Absolute · Value` |

[Portfolio](https://www.rodrigogallardo.com/urban-dynamics)

**Project** · Rodrigo Gallardo, MIT 4.184, Fall 2024. Instructor · Mark Goulthorpe.
