---
title: Kinova Arm Cake Decorator
summary: "A Kinova arm that uses computer vision to locate a cake and a custom dispenser to draw icing designs."
order: 1
featured: true
# Optional metadata: blank fields are hidden.
course: "ECE 383 — Introduction to Robotics"
timeframe: ""
team: "Karram Abboud, Jaime Chueca Arteaga, Victoria Feng, Sofia Trejo Rivera"
# Use site-root paths, beginning with /assets/. Do not add the baseurl here.
card_image: "/assets/images/kinova-project.png"
card_image_alt: "Kinova arm holding the orange icing dispenser above a round cake form, with an overhead view of the icing circle."
show_main_image: false
main_image: ""
main_image_alt: ""
main_image_caption: ""
# YouTube takes precedence if both sources are set.
youtube_embed_url: ""
video_mp4: "/assets/videos/Cake Decorator.mp4"
video_captions: ""
video_description: ""
simulation_video: "/assets/videos/cake-decorator-sim.mp4"
simulation_captions: ""
diagram_image: "/assets/images/kinova-system.png"
diagram_alt: "System diagram connecting the RealSense camera and operator measurements to cake detection, design generation, MoveIt arm control, and the Arduino-driven icing dispenser."
highlight_1_image: "/assets/images/kinova-detection.png"
highlight_1_alt: "Cake detector preview with a yellow region of interest, magenta background samples, a green cake boundary, and a red center marker."
highlight_2_image: ""
highlight_2_alt: ""
highlight_3_image: ""
highlight_3_alt: ""
code_url: "https://github.com/victoriaf55/cake-robot"
report_url: "/assets/documents/ME_442_Robotics_Final_Writeup.pdf"
slides_url: ""
---

## Overview

For our final project, we chose to program a Kinova arm to decorate a cake. Placing icing manually can be tedious and requires a high level of precision to draw circles and straight lines. We use computer vision to identify the cake’s boundaries and then place the desired design—circle, star, or smiley face—at the desired distance from the perimeter of the cake. We made a custom end effector to extrude icing while the robot arm traces the design.

## My Contributions

### My individual work

I worked on the design generation, motion planning, and integration of the physical system. I developed the initial motion planning code for positioning the arm and drawing the three designs: circle, star, and smiley face.

Using the computer vision cake geometry data, I added the functionality to center the design on the cake and scale it using the user’s command-line choice of design and inset. For the physical implementation, I incorporated a starting position that would not block the camera and a command for the user to place the dispenser in the arm before closing its gripper.

### Team work

As a team, we brought together computer vision, simulation, design generation, motion planning, and the motorized icing dispenser. The system described below reflects our combined work.

## Interesting Points

### 01 / Detecting the cake boundary

The cake detector takes an RGB-D image from an Intel RealSense D435i camera and processes it using OpenCV. The image is cropped to a smaller region of interest, and the color image is segmented to identify the cake. A circle or rectangle is fit to the cake and projected into 3D space using the depth reading. This geometry is transformed into the robot’s coordinate frame for the drawing program.

{% if page.highlight_1_image != '' %}
{% include media.html src=page.highlight_1_image alt=page.highlight_1_alt label="Cake detection" %}
{% endif %}

### 02 / Turning a design into arm motion

The design generator creates strokes for circle, star, and smiley face designs. It subtracts the user’s requested inset from the detected cake boundary, then scales the design to fit this area.

We used joint-space planning to move the arm to a starting position that keeps it out of the camera’s view. We used Cartesian planning for the vertical descent, drawing strokes, and lift so the nozzle stays upright while following the intended path.

{% if page.highlight_2_image != '' %}
{% include media.html src=page.highlight_2_image alt=page.highlight_2_alt label="Motion planning" %}
{% endif %}

### 03 / A custom icing dispenser

The end effector works like a caulking gun: a stepper motor turns a lead screw, driving a plunger down a barrel and pushing icing out of a nozzle. The body was made from 3D-printed parts and off-the-shelf mechanical components.

An Arduino Uno controls the motor through a DRV8825 driver. The ROS 2 code sends serial commands to set the extrusion rate and turn icing on and off with the arm’s motion. To keep the tool light, the electronics sit off the arm; only the motor and its cable ride on the end effector.

{% if page.highlight_3_image != '' %}
{% include media.html src=page.highlight_3_image alt=page.highlight_3_alt label="Icing dispenser" %}
{% endif %}

## How It Works

{% include media.html src=page.diagram_image alt=page.diagram_alt label="System diagram" %}

1. The operator sets up the camera, measures its pose relative to the robot, loads the icing, and checks the dispenser mounting and nozzle position.
2. The camera captures color and depth images. The cake detector identifies the boundary and sends the cake geometry to the drawing program.
3. The user chooses a design and inset. The drawing program centers and scales the design, then generates the nozzle-tip positions.
4. MoveIt plans the arm’s motion. The arm follows each stroke while the dispenser extrudes icing, then stops dispensing for lifts and transfers.

We also used Gazebo and RViz to test the arm with the dispenser attached. A simulated camera supplied color and depth images so we could test recognition and drawing together. Gazebo simulated the arm and compression plate, while RViz displayed the frosting and planning scene.

{% if page.simulation_video and page.simulation_video != '' %}
### Simulation demo

{% include local-video.html src=page.simulation_video captions=page.simulation_captions title="Cake decorator simulation" %}
{% endif %}

## Challenges and Iterations

Our main challenges were designing the end effector, extruding icing in simulation, and integrating computer vision to detect the cake boundary.

The simulated frosting initially looked like separate beads of different sizes rather than a smooth line. We added a flow estimate based on compression plate movement and adjusted the simulated motor speed using the measured nozzle speed. The size and spacing of the frosting markers also affected how continuous the line looked. Variations in the physical icing were much less noticeable.

The dispenser went through several versions. We moved the electronics off the tool, adjusted the printed fits, and made the barrel wider and taller to hold more icing. We also switched to microstepping because the motor was loud and jerky at the slow speeds needed for piping. We tested the dispenser with whipped cream before using buttercream.

## Results and Reflection

### Demonstrated outcomes and limitations

We brought cake detection, arm motion, and icing extrusion together in the physical system. The physical demo above shows the arm tracing an icing circle. The drawing program includes circle, star, and smiley face designs.

The system still depends on accurate camera measurements, and refilling the dispenser and resetting the plunger are manual tasks. The simulation uses a simplified flow model; it does not account for icing pressure, consistency, or material continuing to leave the nozzle after the motor stops.

### Lessons and next steps

Accurate camera-to-robot measurements were necessary for the project to succeed. Small measurement errors could shift the frosting off-center or outside the cake. Defining clear inputs and outputs for each subsystem also helped us divide the work and integrate the parts.

The simulation helped us test the dispenser and its connection to the drawing code before running the physical system. But successful simulated motion did not show that real icing would flow consistently. Physical testing and flow-rate adjustments were still needed.

Future improvements could include automatic camera calibration with ArUco tags, a limit switch for dispenser homing, and a way to measure the actual amount of icing dispensed. Another possibility is adding 3D designs, such as a cupcake swirl that moves inward and upward while tracing a circle.
