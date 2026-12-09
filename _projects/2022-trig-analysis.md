---
layout: project
title: Pedestrian Bridge Design
description: Class project with Graphs
technologies:
  - MATLAB
  - Python
featured: false   # change to true to always show this project on your home page
image: /assets/images/image.png

---

The objective of this project is to design a lightweight pedestrian bridge across a narrow gorge in Ithaca. The bridge must have a 12 m span, a width of 2 m, and a truss height between 2 and 3 m. The proposed truss must safely support a total vertical pedestrian load of 30 kN, which is distributed equally between the two longitudinal trusses. The design must have a minimum factor of safety of 2.0 and a maximum allowable vertical deflection of 25 mm. The structure must also be rigid, symmetrical, and constructed using straight members connected by idealized pin joints, with pin and roller supports. The overall goal is to develop a truss design that meets the safety and design requirements while minimizing the amount of material.


This is how I solved the problem:

I began looking at different truss designs and settled for a Pratt Truss figured below.

![Pratt truss diagram showing member layout and supports]({{ '/assets/images/IMG_1398.jpeg' | relative_url }})

Member forces:
The internal forces of each member in the truss were calculated using the method of joints. 
The method of joints was used to determine the internal forces in each member of the truss. Support reactions were first calculated using static equilibrium. Then, each joint was analyzed individually using the equations \(\sum F_x=0\) and \(\sum F_y=0\). This allowed the forces in each member to be determined and classified as either tension or compression. The results were then used to identify the maximum member force and evaluate the safety of the design.


Cross Section Design:
The cross-sectional design was selected to provide sufficient strength while keeping the overall weight of the truss relatively low. Hollow square steel tubing was chosen for the truss members, with a cross-sectional area of 184 mm². The dimensions were selected based on the calculated internal member forces and the required factor of safety of 2.

Max deflection:
To calculate the maximum vertical deflection of the truss, the unit-load method was used. First, the internal member forces were calculated under the applied pedestrian loading. Then, an imaginary 1 kN downward load was applied at the center joint of the truss, where the maximum deflection was expected to occur.
![Pratt truss diagram showing member layout and supports]({{ '/assets/images/IMG_1394.jpeg' | relative_url }})
The individual member contributions were calculated and added together to determine the vertical deflection at the center of the truss. The calculated deflection was then compared to the allowable limit of 25 mm to verify that the design met the deflection requirement. The total defleciton was calculated to be 7.2 mm, satisfying the maximum defelction requirement of 25 mm.

