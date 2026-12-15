# Geometry Game

An object-oriented geometry game developed in Python.

## Project description

The application allows users to work with geometric objects,
calculate distances and rectangle areas, and determine whether
a point is located inside a rectangle.

A graphical user interface will be added using Python Turtle.

## Technologies

- Python
- Turtle
- Git
- GitHub
- GitHub Actions
- unittest

## Project setup

Clone the repository:

    git clone git@github.com:pavkaa1/geometry-game.git

Open the project directory:

    cd geometry-game

Create a virtual environment:

    python3 -m venv .venv

Activate the virtual environment:

    source .venv/bin/activate

Install dependencies:

    python -m pip install -r requirements.txt

## Run the application

    python main.py

The example prints the distance from (3, 4) to the origin, whether the
point lies strictly inside the rectangle from (0, 0) to (5, 6), and the
rectangle's area. Points on edges or corners count as outside.

    5.0
    True
    30

## Run the unit tests

From the project root, run the following command with the virtual environment active:

    python -m unittest discover -s tests -v

GitHub Actions runs the same command after starting the application.

## Project status

Under development.

## Author

Pavel Polzunov
