# Zombie Shooter (SFML)

## Description
This project is a 2D top-down zombie shooter game developed in C++ using the SFML (Simple and Fast Multimedia Library). The player controls a character that can move around the map and aim using the mouse. The character rotates dynamically to face the mouse cursor, allowing precise directional control.

The goal of the project is to demonstrate object-oriented programming, real-time input handling, and coordinate system management (world space vs. screen space), as well as basic game mechanics such as movement and rotation.

---

## Features
- Smooth player movement using keyboard input (WASD)
- Real-time player rotation toward the mouse cursor
- Camera (view) system that follows the player
- Proper handling of world coordinates vs. screen coordinates
- Clean class structure (e.g., Player class)
- Custom vector implementation (if applicable to your assignment)

---

## Controls
- **W** → Move Up  
- **A** → Move Left  
- **S** → Move Down  
- **D** → Move Right  
- **Mouse** → Aim / Rotate player  

---

## How to Run
1. Make sure you have **SFML installed** on your system.
2. Open the project in **Visual Studio**.
3. Build the solution:
   - `Build → Rebuild Solution`
4. Run the program:
   - Press `F5` or `Ctrl + F5`

---

## Requirements
- C++ Compiler (Visual Studio recommended)
- SFML Library (Graphics, Window, System modules)

---

## Project Structure
- `main.cpp` → Entry point of the program  
- `Player.h / Player.cpp` → Player class and behavior
- `TextureHolder.h / .cpp
- Pickup.h / .cpp
- CreateHorde.h / .cpp
- Bullet.h / .cpp
- Zombie.h / .cpp
- ZombieArena.h/ .cpp

## What I Learned
- How to manage coordinate systems (screen vs. world space)
- How to use `atan2` for rotation and angle calculations
- Implementing smooth real-time movement and input handling
- Structuring a C++ project using classes and header/source files
- Using Git and GitHub for version control
