# Mars Spaceship – 3D Visualization and Animation

Real-time 3D drone game built in C/C++ with OpenGL for the **Three-Dimensional Visualization and Animation (AVT)** course at Instituto Superior Técnico (2025/2026).

![Gameplay](docs/images/gameplay.gif)

<!-- Add the full trailer link here once it's uploaded: -->
<!-- ▶️ [Watch the full trailer](https://youtu.be/YOUR_VIDEO_ID) -->

## The Game

Fly a drone through a domed city at night. Pick up energy blobs from green **charged** towers and deliver them to red **drained** towers to recharge them. Each delivery restores your battery and scores points, while collisions and excessive movement drain it, so efficient routes win.

## Controls

| Key | Action |
|---|---|
| `W` / `S` | Throttle up / down |
| `A` / `D` | Yaw |
| `↑` `↓` `←` `→` | Pitch / Roll |
| `1` `2` `3` `4` | Third-person, top orthographic, top perspective and follow cameras |
| `T` | Rearview mirror |
| `H` | Headlights |
| `C` | Point lights |
| `N` | Night mode |
| `F` | Fog |
| `B` | Skybox |
| `X` / `Z` | Multisampling on / off |
| `P` | Pause |
| `R` | Restart |

## Features

- **OBJ models** with multiple meshes (drone, towers, packages, birds) loaded through Assimp
- **Phong lighting** with directional, point (up to 7) and spot (up to 4) lights, plus drone headlights
- **Texturing**: diffuse, specular, normal and emissive maps, with multitexturing
- **Physics-based movement** for the drone and birds, and AABB collision detection with response
- **Multiple cameras**: follow, third-person, top orthographic and top perspective
- **Rearview mirror and reflections** using framebuffer objects with stencil and scissor tests
- **Transparency** for the city dome (alpha blending)
- **Exponential fog**
- **Billboards**: the moon (cylindrical) and particles (spherical)
- **Particle system** for drone smoke that reacts to battery level
- **Lens flare** from the sun
- **Cube-map skybox**
- **HUD** with TrueType text (stb_truetype)

## Screenshots

| | |
|---|---|
| ![Star skybox](docs/images/skybox.jpg) <br> Star skybox and moon billboard | ![Multi-mesh models](docs/images/models.jpg) <br> Multi-mesh OBJ models |
| ![Top orthographic camera](docs/images/top-ortho-camera.jpg) <br> Top orthographic camera | ![HUD and pause screen](docs/images/hud-pause.jpg) <br> HUD and pause screen |
| ![Drone spotlights](docs/images/spotlights.jpg) <br> Drone front and rear spotlights | ![Translucent dome](docs/images/dome.jpg) <br> Translucent dome around the city |
| ![Fog](docs/images/fog.jpg) <br> Distance-based fog | ![Rearview mirror](docs/images/rearview-mirror.jpg) <br> Rearview mirror |
| ![Particles](docs/images/particles.jpg) <br> Smoke particle system | ![Lens flare](docs/images/lens-flare.jpg) <br> Lens flare |

## Report

The full technical report is in [`docs/report.pdf`](docs/report.pdf).

## Authors

Group 10
- João Fidalgo
- Tomás Cruz
