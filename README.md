CUBE — 3D Wireframe Rendering

A Java-based 3D wireframe rendering project exploring three-dimensional geometry, vector mathematics, coordinate transformations, and perspective projection.

Overview

This project implements a simple 3D rendering system that displays a rotating wireframe cube using a moving virtual camera.

Rather than relying on a dedicated 3D graphics engine, the project implements the underlying mathematical transformations directly.

Mathematical Concepts
Vector Mathematics: Vector addition, subtraction, normalization, magnitude, and cross products.
Linear Algebra: Matrix multiplication and matrix-vector transformations.
Coordinate Systems: Transformations between world coordinates and camera/view coordinates.
Perspective Projection: Mapping three-dimensional coordinates onto a two-dimensional viewing plane using homogeneous coordinates.
Implementation

The project is organized into several Java classes:

Main.java — Defines the cube geometry, camera movement, coordinate transformations, and rendering loop.
Ops.java — Implements vector and matrix operations used throughout the rendering process.
Point.java — Represents three-dimensional points using homogeneous coordinates.
Edge.java — Represents connections between vertices of the wireframe object.

Technologies
Java
Linear Algebra
3D Geometry
Perspective Projection
StdDraw

Purpose
This project was developed to explore the mathematical foundations of 3D graphics and apply concepts from linear algebra and vector mathematics to a practical computational problem.
