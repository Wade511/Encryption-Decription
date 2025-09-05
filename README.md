"""
04/09/25
By Wade Ganzerla
"""

import turtle
import math

def draw_fractal_edge(t, length, depth):
    if depth == 0:
        t.forward(length)
    else:
        length_third = length / 3.0
        # Draw first segment
        draw_fractal_edge(t, length_third, depth - 1)
        # Turn right, draw side of triangle
        t.right(60)
        draw_fractal_edge(t, length_third, depth - 1)
        # Turn left, draw other side of triangle
        t.left(120)
        draw_fractal_edge(t, length_third, depth - 1)
        # Turn right back to original heading
        t.right(60)
        draw_fractal_edge(t, length_third, depth - 1)

def draw_fractal_polygon(t, sides, length, depth):
    angle = 360 / sides
    for _ in range(sides):
        draw_fractal_edge(t, length, depth)
        t.right(angle)

def main():
    sides = int(input("Enter number of sides for the base polygon (e.g., 3 for triangle): "))
    length = int(input("Enter the length of each side (e.g., 300): "))
    depth = int(input("Enter recursion depth (e.g., 3): "))

    turtle.setup(width=800, height=800)
    t = turtle.Turtle()
    t.speed(0)
    t.penup()
    # Move to starting position for better centering
    t.goto(-length//2, length//2)
    t.pendown()

    draw_fractal_polygon(t, sides, length, depth)

    t.hideturtle()
    turtle.done()

if __name__ == "__main__":
    main()# Encryption-Decription
