# Rotation Angles Generator

A simple Python script that calculates the rotation angles (in degrees) for a regular polygon based on the number of sides.

## Description

This program generates a list of evenly spaced rotation angles around a circle (360°), divided by the number of sides of a polygon. It can be useful for geometry, graphics, animation, or educational purposes.

For a polygon with `n` sides, the rotation angles are calculated as:

angle = (360 / n) * k


where:
- `n` = number of sides  
- `k` = 0, 1, 2, ..., n-1  

## Requirements

- Python 3.x  
- Standard library only (`math` is optional and not required in this script)
