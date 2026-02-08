# AGENTS.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a Godot 4.6 game project ("PrimerJuego") using:
- **Renderer**: Forward Plus
- **Physics Engine**: Jolt Physics
- **Language**: GDScript (no scripts created yet)

## Running the Project

Open with Godot 4.6+ editor:
```bash
godot --editor --path /Users/ethan/Godot/Proyectos/Tutoriales/primer-juego
```

Run the project headless (for testing):
```bash
godot --headless --path /Users/ethan/Godot/Proyectos/Tutoriales/primer-juego
```

## Project Structure

- `escena/` - Scene files (.tscn) and scene-specific resources
- `Materials/` - Reusable material resources (.tres)
- `project.godot` - Main project configuration
- `.godot/` - Generated editor cache (gitignored)

## Godot 4 Conventions

- Scene files use `.tscn` format (text-based)
- Resources use `.tres` format (text-based)
- Scripts should use `.gd` extension for GDScript
- Use `res://` paths for project resources
- Node unique names use `%NodeName` syntax in code

## Current Scene Architecture

`escena/miprimeraescena3D.tscn` contains:
- Node3D root ("Level1")
- WorldEnvironment with procedural sky
- DirectionalLight3D with shadows
- Camera3D
- Static plane with collision (ground)
- RigidBody3D with box mesh (physics object)
