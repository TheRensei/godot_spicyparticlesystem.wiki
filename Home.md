
<p align="center">
<img src="https://github.com/TheRensei/godot_spicyparticlesystem/blob/main/addons/spicyparticlesystem/icons/NodeIcon.svg" width="100" height="100"/>
</p>
<h1 align="center">⭐Spicy Particle System⭐</h1>

> [!WARNING]  
> This extension is not production ready yet. Backup your projects before testing!


<img align="left" src="https://github.com/TheRensei/godot_spicyparticlesystem/blob/main/.images/Main.png">

## Introduction
Spicy Particle System is a powerful and customizable particle system written in C++ as a GDExtension for the Godot Engine. This system is designed to offer improved performance compared to the existing CPUParticles3D while providing extensive customization options for your VFX.

## Features

- **Modular Design:** Features a modular design with modules divided into generators and updaters. Generators define starting particle parameters, while updaters dynamically update particle properties over their lifetime.
> [!NOTE]  
> Modules are Resources; only assigned modules are executed. Consider the impact on performance when utilizing multiple modules.
- **3D transforms:** Particles are transformed in three dimensions, providing the flexibility to customize size, rotation, velocity, and more with full control over each dimension.
- **On-Screen Editor:** The intuitive on-screen editor allows control of playback and seeking but also displays real-time information on the number of alive particles within the selected system.
- **Random Seed Control:** Take command of randomness with precise control over the random seed, allowing for reproducible and fine-tuned variations in your particle system.
- **Emit Rate Over Distance:** Dynamically spawn particles based on the distance traveled.
- **Burst Emission:** Shedule particles to be emitted at specific time.
- **CPU Alignment:** While shader alignment is favored for its efficiency, the system also includes the option of CPU particle alignment.


<br clear="left"/>