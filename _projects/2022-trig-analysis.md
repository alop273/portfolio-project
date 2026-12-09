---
layout: project
title: Pedestrian Bridge Design
description: Class project with Graphs
technologies:
  - MATLAB
  - Python
featured: false   # change to true to always show this project on your home page
image: /assets/images/function-graph.png
imagealt: Line plot titled "Analysis of Standard Functions" showing sin(x), cos(x) and 0.1*tan(x) for x from 0 to 10
---

> 📄 **Example page.** Replace all of it with your own project. The Latin text below is
> filler, here to show what a finished page looks like.

The objective of this project is to design a lightweight pedestrian bridge across a narrow gorge in Ithaca. The bridge must have a 12 m span, a width of 2 m, and a truss height between 2 and 3 m. The proposed truss must safely support a total vertical pedestrian load of 30 kN, which is distributed equally between the two longitudinal trusses. The design must have a minimum factor of safety of 2.0 and a maximum allowable vertical deflection of 25 mm. The structure must also be rigid, symmetrical, and constructed using straight members connected by idealized pin joints, with pin and roller supports. The overall goal is to develop a truss design that meets the safety and design requirements while minimizing the amount of material.


This is how I solved the problem:

I began looking at different truss designs and settled for a Pratt Truss figured below.
```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(0, 10, 500)
plt.plot(x, np.sin(x), label="sin(x)")
plt.plot(x, np.cos(x), label="cos(x)")
plt.legend()
```


Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.


