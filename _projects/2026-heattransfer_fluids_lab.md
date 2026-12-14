---
layout: project
title: Wind Turbine Blade Design
description: Heat Transfer & Fluids Lab Final Project
technologies: [CAD, Experimental Design, Technical Writing, MATLAB]
image: /assets/images/blade_CAD_side.png
---

## Project Overview
Our team was tasked with designing and experimentally validating a small-scale wind turbine blade optimized for power generation at low to moderate wind speeds that modeled a Weibull distribution. Our objective was to outperform an existing NACA 4412 blade design while accounting for material, geometric, and experimental constraints.

## Design Process
We selected a NACA 6409 airfoil with increased camber and reduced thickness while maintaining the original blade's chord and pitch distributions. We selected this airfoil to optimize for lower wind speeds, targeting wind speed around 5m/s. We utilized MATLAB and blade element momentum theory and thin disk theory to predict aerodynamic loading, power generation, and bending stresses before developing a CAD model for fabrication, as seen below.
![CAD model]({{ "/assets/images/blade_CAD_side.png" | relative_url }}){: .full_width}
![CAD model]({{ "/assets/images/blade_CAD_top.png" | relative_url }}){: .full_width}


## Testing and Results
We conducted wind tunnel testing at wind speeds ranging from 2 to 6 m/s, using LabVIEW to collect rotational speed, torque, and power experimental data. At 5 m/s, our design outperformed all eight reference blades and achieved a 171.5% increase in maximum recorded power output compared to blade 7. Our highest recorded power output was 2.025 W at 6 m/s, as seen in the power curves.
![CAD model]({{ "/assets/images/blade_powercurves.png" | relative_url }}){: .full_width}
![CAD model]({{ "/assets/images/blade_powercurves_allspeeds.png" | relative_url }}){: .full_width}


## My Contribution
I contributed to the aerodynamic and structural analysis of the blade, utilizing thin disk theory and given design parameters to ensure material and torque brake limits were not exceeded. I also contributed to protocol development and experimental testing to assess the effectiveness of our design. For our documentation, I assisted with our final presentation and final report writeup.  