# AXZOR Autonomous Factory

A simulated factory you can order from like a website. Upload a CAD file, pick a material and quantity, see the price, then watch robots and CNC machines make the part.

![AXZOR website with a 3D factory of CNC machines and robots](axzor-website.jpg)

**[Watch the demo video](axzor-demo.mp4)**

## What the demo shows

1. Upload a design. The system measures the part, chooses the machines and calculates a price.
2. A mobile robot collects the raw material and a robotic arm loads the machine.
3. The CNC and VMC cut the part, with progress and running cost shown live.
4. The part goes through inspection, packing and dispatch.
5. The customer can stop the job midway and pay only for what was used.

![Part being machined in the simulation](axzor-machining.jpg)

## What is real and what is simulated

| Calculated from the design | Simulated |
|---|---|
| Size, volume and stock weight | Robots, machines and the building |
| Which machine can make it | Payments and refunds (no money moves) |
| Cutting moves and machine time | Inspection readings and delivery |
| | Prices, based on sample workshop rates |

## Gazebo factory model

The factory layout, with machining cells and material-handling zones, is also being built in Gazebo.

![Factory layout in Gazebo](axzor-factory.jpg)

## Status

Working simulation. The next step is a physical pilot with one robot and one machine. The source code is not published here.
