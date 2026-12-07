# OpenGL 3D Scene (First Graphics API Project)

My very first graphics programming project built from scratch using **OpenGL** and **C++**. It features a basic 3D scene with a cube, a coordinate grid, free-look camera controls, and a custom lightweight math implementation (a primitive GLM-like library for transformation matrices).

<p align="center">
  <img width="1202" height="827" alt="3D_Scene" src="https://github.com/user-attachments/assets/8f99acdf-7254-4510-93eb-d91dbe55cb51" />
</p>

## Key Features

* **Custom Math & Matrices:** Hand-written implementation of 3D transformation matrices (`Translation`, `Rotation`, `Scale`, `View`, and `Projection`) without relying on external math libraries.
* **Camera System:** Interactive 3D camera movement and rotation around the scene.
* **Basic Primitives:** Rendering of a 3D cube and a reference spatial grid.

## Build & Run

> **Note:** Although this is a pure CMake project, it must be built and run **exclusively via Visual Studio** (Open Folder mode), as relative asset/shader paths are hardcoded around Visual Studio's default binary output directory structure.

1. Open **Visual Studio** and select **Open a local folder** (`File -> Open -> Folder...`) pointing to the repository root.
2. Wait for CMake cache generation to finish.
3. Select the startup target and build/run the project (`F5` or `Ctrl + F5`).
