---
layout: project
title: Lightweight Pedestrian Truss Bridge
description: Design of a 12 m aluminum Pratt truss footbridge that meets a factor of safety of 2 and a 25 mm deflection limit at minimum weight.
technologies:
- Statics
- Truss analysis
- Stress analysis
featured: false # change to true to always show this project on your home page
image: /assets/images/bridge-truss-sketch.jpg
imagealt: Hand sketch of the final six panel Pratt truss, 12 m long and 2 m high, with joints A to G along the bottom and H to L along the top, pinned at A and on a roller at G.
---

*ENGRD 2020 Statics, portfolio project*

## Overview

The objective of this project is to design a pedestrian bridge that is 12 m long and 2 m wide, capable of supporting a uniformly distributed pedestrian load of 30 kN. The design must maintain a factor of safety of at least 2 and make sure that the vertical deflection is less than 25 mm. My goal was to select the geometry and member cross sections to minimize weight while satisfying these requirements.

## Final design

With the bridge spanning 12 m, my final design is a 2 m tall Pratt truss with 6 panels which are 2 m long each. The bridge rests on a pin at one end and on a roller at the other. The material I selected is aluminum 6061 T6, as it is much lighter than structural steel, which makes the members governed by buckling lighter overall. The members that are in compression use a 60 × 3 mm round tube, while the members in tension use a 25 × 1.2 mm round tube. The lowest factor of safety is due to buckling and it can be found in the end posts. This lowest factor of safety, including self weight, is 2.06, which is still greater than 2.0, thus this design meets the required criteria regarding the factor of safety needed. The deflection also meets the criteria, as the truss has a total vertical deflection of 19.4 mm and consequently is less than the maximum 25 mm. The final design chosen also has a total weight of 70.2 kg for both trusses.

## Step 1: Loading analysis

![Handwritten page 1: bridge cross section, side view, choice of 6 panels and joint loads]({{ "/assets/images/bridge-page-01.jpg" | relative_url }})

## Step 2: Truss geometry

![Handwritten page 2: joint loads, assumptions and comparison of Pratt, Howe and Warren trusses]({{ "/assets/images/bridge-page-02.jpg" | relative_url }})

![Handwritten page 3: dimensioned Pratt truss and rigidity check]({{ "/assets/images/bridge-page-03.jpg" | relative_url }})

## Step 3: Member force analysis

![Handwritten page 4: free body diagram of the truss, support reactions and joint A]({{ "/assets/images/bridge-page-04.jpg" | relative_url }})

![Handwritten page 5: method of joints for joints B, H, C and I]({{ "/assets/images/bridge-page-05.jpg" | relative_url }})

![Handwritten page 6: joint J, member force table and material selection]({{ "/assets/images/bridge-page-06.jpg" | relative_url }})

## Step 4: Material selection and member sizing

Tube properties come from the [Australian Aluminium Council round tube table](https://aluminium.org.au/wp-content/uploads/2024/01/Aluminium-Extrusion-Manual-Dec23.pdf) (Aluminium Extrusions Manual, p. 123).

![Handwritten page 7: comparison with steel and choice of cross section shape]({{ "/assets/images/bridge-page-07.jpg" | relative_url }})

![Handwritten page 8: design requirements for tension and compression and member groups]({{ "/assets/images/bridge-page-08.jpg" | relative_url }})

![Handwritten page 9: required moment of inertia and area for the compression group]({{ "/assets/images/bridge-page-09.jpg" | relative_url }})

![Handwritten page 10: tension group sizing and factor of safety check]({{ "/assets/images/bridge-page-10.jpg" | relative_url }})

## Step 5: Deflection analysis

![Handwritten page 11: tension factor of safety, unit load method and unit load free body diagram]({{ "/assets/images/bridge-page-11.jpg" | relative_url }})

![Handwritten page 12: method of joints for the unit load, joints A to C]({{ "/assets/images/bridge-page-12.jpg" | relative_url }})

![Handwritten page 13: unit load joints I and J and example deflection term]({{ "/assets/images/bridge-page-13.jpg" | relative_url }})

![Handwritten page 14: deflection table and total midspan deflection]({{ "/assets/images/bridge-page-14.jpg" | relative_url }})

## Step 6: Self weight and final verification

![Handwritten page 15: truss mass, weight and self weight assumption]({{ "/assets/images/bridge-page-15.jpg" | relative_url }})

![Handwritten page 16: final checks with self weight and start of design iterations]({{ "/assets/images/bridge-page-16.jpg" | relative_url }})

## Step 7: Design iterations

![Handwritten page 17: solid rod and single tube size iterations]({{ "/assets/images/bridge-page-17.jpg" | relative_url }})

## Step 8: Final design

![Handwritten page 18: final truss drawing, design parameters and member lists]({{ "/assets/images/bridge-page-18.jpg" | relative_url }})

## Final recommendation

I selected two Pratt trusses for the final bridge design. Each is 12 m long with 6 panels of 2 m each, and a total height of 2 m. The members are built out of aluminum 6061 T6 round tubes. The cross sections vary depending on whether the members are in compression or tension. For the compression members, the cross section is 60 × 3 mm, and for the tension members, the cross section is 25 × 1.2 mm. The design has a total calculated mass of 70.2 kg for both trusses. The lowest factor of safety in this design is 2.06 and is due to buckling of the end posts. The calculated vertical deflection is 19.4 mm, which is below the 25 mm limit. The design keeps the weight as low as possible while still passing all the requirements. These results apply to the idealized pin jointed truss model under a 30 kN pedestrian load and the self weight of the members.
