---
layout: project
title: Pedestrian Bridge Design
description: Designing a pedestrian bridge 
technologies:
  - MATLAB
  - Python
featured: false   # change to true to always show this project on your home page
image: /assets/images/IMG_1402.jpeg

---

The objective of this project is to design a lightweight pedestrian bridge across a narrow gorge in Ithaca. The bridge must have a 12 m span, a width of 2 m, and a truss height between 2 and 3 m. The proposed truss must safely support a total vertical pedestrian load of 30 kN, which is distributed equally between the two longitudinal trusses. The design must have a minimum factor of safety of 2.0 and a maximum allowable vertical deflection of 25 mm. The structure must also be rigid, symmetrical, and constructed using straight members connected by idealized pin joints, with pin and roller supports. The overall goal is to develop a truss design that meets the safety and design requirements while minimizing the amount of material.


This is how I solved the problem:

I began looking at different truss designs and settled for a Pratt Truss since the diagonals  figured below.

![Pratt truss diagram showing member layout and supports]({{ '/assets/images/IMG_1398.jpeg' | relative_url }})

Member forces:
![Pratt truss diagram showing member layout and supports]({{ '/assets/images/image.png' | relative_url }})
The method of joints was used to determine the internal forces in each member of the truss. Support reactions were first calculated using static equilibrium. Then, each joint was analyzed individually using the equilibrium in forces and moments. This allowed the forces in each member to be determined and classified as either tension or compression. The results were then used to identify the maximum member force and evaluate the safety of the design.


Cross Section Design:
![Pratt truss diagram showing member layout and supports]({{ '/assets/images/IMG_1392.jpeg' | relative_url }})
The cross-sectional design was selected to provide sufficient strength while keeping the overall weight of the truss relatively low. Hollow square steel tubing was chosen for the truss members, with a cross-sectional area of 184 mm². The dimensions were selected based on the calculated internal member forces and the required factor of safety of 2.

![Pratt truss diagram showing member layout and supports]({{ '/assets/images/IMG_1393 (1).jpeg' | relative_url }})
With the cross section decided, the mass of the truss was calculated using the area of the previously decided cross section.

Max deflection:
![Pratt truss diagram showing member layout and supports]({{ '/assets/images/IMG_1394_cropped.jpeg' | relative_url }})
To calculate the maximum vertical deflection of the truss, the unit-load method was used. First, the internal member forces were calculated under the applied pedestrian loading. Then, an imaginary 1 kN downward load was applied at the center joint of the truss, where the maximum deflection was expected to occur.

![Pratt truss diagram showing member layout and supports]({{ '/assets/images/jointAB_unitload.jpeg' | relative_url }})
![Pratt truss diagram showing member layout and supports]({{ '/assets/images/IMG_1395.jpeg' | relative_url }})
![Pratt truss diagram showing member layout and supports]({{ '/assets/images/IMG_1396.jpeg' | relative_url }})
The individual member contributions were calculated and added together to determine the vertical deflection at the center of the truss. The calculated deflection was then compared to the allowable limit of 25 mm to verify that the design met the deflection requirement. The total defleciton was calculated to be 7.2 mm, satisfying the maximum defelction requirement of 25 mm.

Truss with self-weight included:
![Pratt truss diagram showing member layout and supports]({{ '/assets/images/IMG_1397.jpeg' | relative_url }})
![Pratt truss diagram showing member layout and supports]({{ '/assets/images/IMG_1400.jpeg' | relative_url }})
The self-weight of the truss was calculated using the total mass of the steel members and the gravitational acceleration. The resulting weight was then included in the loading analysis to account for the additional forces caused by the structure itself. For simplicity, the self-weight was approximated as being distributed equally among the five bottom joints of the truss. These additional loads were combined with the pedestrian loads to obtain updated member forces, which were then used in the final factor of safety and deflection checks.

Summary of results:
The final truss design successfully met the required safety and deflection specifications. Using hollow square steel tubing with a cross-sectional area of 184 mm², the maximum calculated member force, including the approximated self-weight, was 11.689 kN. The resulting factor of safety was 3.93, exceeding the minimum requirement of 2.0. The calculated maximum vertical deflection was approximately 7.48 mm, which is below the allowable limit of 25 mm. Overall, the proposed Pratt truss design satisfies the required structural constraints while providing a lightweight and efficient solution for the pedestrian bridge
![Pratt truss diagram showing member layout and supports]({{ '/assets/images/IMG_1421.jpeg' | relative_url }})