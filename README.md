# Traffic Flow Simulator

## Project Overview

The Traffic Flow Simulator is an interactive website designed to help users visualize and understand how traffic flows through different types of intersections. Users can adjust traffic density and vehicle speed to observe how different conditions affect congestion, vehicle delays, and intersection efficiency.

This project was developed as a computer science final project at the University of Delaware and combines computer programming with civil and transportation engineering concepts.

## Features

- Three intersection types: four-way intersection, T-intersection, and roundabout.
- Adjustable traffic density and vehicle speed.
- Overhead visualization of vehicle movement.
- Color-coded vehicles: blue for moving vehicles and red for waiting vehicles.
- Simulation controls to start, advance, and reset the simulation.
- Traffic statistics and final congestion analysis.
- Ability to repeat simulations with different settings.

## Simulation Settings

| Setting | Available options |
| --- | --- |
| Intersection type | Four-Way, T-Intersection, Roundabout |
| Traffic density | Low (4 vehicles), Medium (8 vehicles), High (12 vehicles) |
| Vehicle speed | Slow, Normal, Fast |

## How to Use

1. Open the website and select **Begin Simulation**.
2. Choose an intersection type and select **Continue**.
3. Select the desired traffic density and vehicle speed.
4. Save your settings and start the simulation.
5. Observe how vehicles move and where congestion develops.
6. Select **View Final Results** after the simulation is complete.
7. Change the settings and repeat the simulation to compare results.

## Simulation Results

The results page displays:

- Total, completed, moving, and waiting vehicles
- Vehicle completion rate
- Total simulation steps
- Total waiting time and average delay per vehicle
- Maximum number of vehicles waiting at once
- Throughput (vehicles per simulation step)
- Overall congestion level (low, moderate, or high)

## How the Program Works

The program uses two main Python dataclasses:

- `Vehicle`: Stores each vehicle's ID, position, speed, direction, and waiting status.
- `State`: Stores the selected settings, list of vehicles, simulation progress, and traffic statistics.

Drafter routes handle navigation and user interactions. Helper functions generate vehicles, update their positions, draw the intersections, and calculate traffic statistics. The simulation ends when all vehicles have exited the intersection.

## Technologies Used

- **Python** — simulation logic and calculations
- **Drafter** — interactive website framework
- **Pillow (PIL)** — intersection and vehicle visualization
- **Dataclasses** — organization of vehicle and simulation data
- **GitHub Actions and GitHub Pages** — website deployment

## Running Locally

Download or clone this repository. With Python installed, install the dependencies:

```bash
python -m pip install drafter pillow
```

Run the main program:

```bash
python main.py
```

Open the local website address displayed by Drafter. The program can also be run from Thonny with the required packages installed.

## Connection to Civil Engineering

Traffic flow is an important part of transportation engineering. Civil engineers study intersection designs to reduce congestion, improve efficiency, and accommodate different traffic volumes. This simulator provides a simplified way to explore these concepts and demonstrates how computer science can be applied to civil engineering problems.

## Limitations and Future Improvements

This simulator is an educational model rather than a validated professional traffic analysis tool. It uses simplified vehicle behavior and discrete simulation steps rather than calibrated real-world traffic measurements.

Potential future improvements include traffic signals with adjustable timing, pedestrian crossings, randomized vehicle arrivals, additional intersection designs, and graphs comparing simulation results.
