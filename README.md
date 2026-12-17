# DE Explorer

**An Interactive Guide to Differential Equations**

DE Explorer is a browser-based educational project designed to make differential equations easier to understand through beginner-friendly explanations, mathematical visualizations, interactive simulations, and practice exercises.

The project follows a structured learning path that introduces the fundamentals of differential equations before exploring solution methods, graphical interpretations, second-order equations, and real-world applications.

## Features

- Clean, responsive educational dashboard.
- White-first interface with deep navy and cyan accents.
- Six organized learning sections.
- Beginner-friendly explanations of mathematical concepts.
- Interactive SVG graphs and adjustable simulation controls.
- Mathematical models connected to practical examples.
- Practice exercises to reinforce learning.

## Run Locally

No installation, build tools, or external dependencies are required.

1. Download or clone this repository.
2. Open the project folder.
3. Open `index.html` in a modern web browser.

Alternatively, use the Live Server extension in Visual Studio Code.

## Learning Path

### 1. Understanding Differential Equations
Introduces the meaning of differential equations, quantities, rates of change, derivatives, ordinary and partial differential equations (ODEs and PDEs), order, and linearity.

### 2. Solutions and First-Order Methods
Explores general and particular solutions, initial conditions, separable equations, and first-order linear differential equations.

Includes interactive population growth and Newton's Law of Cooling simulations.

### 3. Slope Fields
Visualizes how solution curves follow the direction of small line segments in a slope field.

Users can adjust the initial value and observe how the corresponding solution curve changes.

Model: `dy/dx = x - y`

### 4. Second-Order Equations
Introduces second-order linear differential equations, characteristic equations, different types of roots, and damped oscillations.

Includes an interactive spring-motion simulation.

### 5. Real-World Applications
Connects differential equations to practical situations, including:

- Population growth.
- Newton's Law of Cooling.
- Mass-spring motion and damping.
- Electrical circuits.

### 6. Practice and Exercises
Provides interactive practice to help reinforce concepts and apply differential equation models.

## Interactive Mathematical Models

The project includes four main interactive visualizations:

**Population Growth**

`dP/dt = kP`

Solution: `P(t) = P₀e^(kt)`

**Newton's Law of Cooling**

`dT/dt = -k(T - Tₛ)`

Solution: `T(t) = Tₛ + (T₀ - Tₛ)e^(-kt)`

**Damped Spring Motion**

`x'' + 2βx' + (ω² + β²)x = 0`

Underdamped response: `x(t) = e^(-βt) cos(ωt)`

**Slope Field**

`dy/dx = x - y`

Solution family: `y = x - 1 + Ce^(-x)`

These are simplified teaching models intended to demonstrate mathematical behavior. They are not intended to predict every real-world system.

## Technologies

- HTML5
- CSS3
- JavaScript
- SVG for interactive mathematical graphs

## Publishing with GitHub Pages

You can host DE Explorer for free using GitHub Pages.

1. Push the project files to a GitHub repository.
2. Open the repository's **Settings**.
3. Navigate to **Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose the `main` branch and `/(root)` folder.
6. Save and wait for GitHub Pages to publish the website.

Your public website link will appear in the GitHub Pages settings.

## Project Purpose

DE Explorer was created as an educational companion to a Differential Equations presentation. Its purpose is to help students explore mathematical concepts visually, experiment with different parameters, and develop a better understanding of how differential equations describe changing systems.