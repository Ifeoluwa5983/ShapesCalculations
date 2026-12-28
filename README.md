# Shapes Calculations

A small Java exercise that calculates the area of a rectangle, a square and a circle.

## Files

- `Shape.java`: a `Shape` class with constructors for a rectangle (length and width), a square (length) and a circle (radius), plus getters, setters and area methods (`getAreaRectangle`, `getAreaSquare`, `getAreaCircle`). The circle area uses 3.14 for pi.
- `ShapeTest.java`: a `main` method that creates a 4 x 3 rectangle, a square with side 2 and a circle with radius 6.2, and prints their areas.

## Requirements

- Java JDK 8 or later

## Running it

```bash
javac Shape.java ShapeTest.java
java ShapeTest
```

Expected output:

```
Area of rectangle is 12
Area of square is 4
Area of circle is 120.701600
```
