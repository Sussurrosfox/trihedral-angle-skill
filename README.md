# Trihedral Angle Skill

A Kimi skill for solving solid geometry problems (dihedral angles and line-plane angles) using pure geometric methods — the **trihedral angle** (spherical triangle) approach.

## Description

When problems involve:
- Dihedral angles (二面角)
- Line-plane angles (线面角)
- Two intersecting planes or angles between lines and planes
- Non-coordinate (pure geometric) solutions

This skill triggers and solves them via **spherical cosine law**, **spherical sine law**, and **spherical altitude formula** applied to trihedral angles.

## Core Formulas

### 1. Spherical Edge Cosine Law (First Cosine Law of Trihedral Angle)
Given three face angles $a,b,c$, find dihedral angles:
$$\cos A = \frac{\cos a - \cos b \cos c}{\sin b \sin c}$$

### 2. Spherical Angle Cosine Law (Second Cosine Law of Trihedral Angle)
Given three dihedral angles $A,B,C$, find face angles:
$$\cos a = \frac{\cos A + \cos B \cos C}{\sin B \sin C}$$

### 3. Spherical Sine Law
$$\frac{\sin a}{\sin A} = \frac{\sin b}{\sin B} = \frac{\sin c}{\sin C}$$

### 4. Spherical Altitude Formula (for line-plane angles)
$$\sin h_a = \sin B \sin c = \sin C \sin b$$

## Solving Workflow

1. **Locate the trihedral angle**: Identify the vertex $O$ and three rays $OA, OB, OC$.
2. **Inventory known parameters**: Find 3 independent parameters (either 3 face angles, or 1 dihedral + 2 face angles).
3. **Solve for unknown dihedral angle** using the spherical cosine law.
4. **Solve for line-plane angle** (if needed) using the spherical altitude formula.

## Usage

Place this skill in your Kimi skills directory (e.g. `~/.config/agents/skills/trihedral-angle/`) and it will be automatically loaded.

## License

MIT
