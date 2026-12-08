---
layout: project
title: Lightweight Pedestrian Truss Bridge
description: Design of a 12 m aluminum Pratt truss footbridge that meets a factor of safety of 2 and a 25 mm deflection limit at minimum weight.
technologies:
- Statics
- Truss analysis
- Buckling
featured: false # change to true to always show this project on your home page
image: /assets/images/bridge-truss-final.jpg
imagealt: Hand sketch of the final six-panel Pratt truss, 12 m long and 2 m high, with joints A to G on the bottom chord and H to L on the top chord, pinned at A and on a roller at G.
---

*ENGRD 2020 Statics, portfolio project*

## Overview

The Ithaca community is planning a lightweight pedestrian bridge across a narrow gorge. I designed its side trusses: I chose the truss layout, found the force in every member, selected the material and tube sizes, and checked strength, buckling and deflection while keeping the total weight as low as possible. All calculations were done by hand; the scanned pages are included under each step.

| Design requirement | Value |
|---|---|
| Span | 12 m |
| Truss height | 2.0 to 3.0 m |
| Bridge width | 2.0 m |
| Total pedestrian load | 30 kN, uniformly distributed |
| Minimum factor of safety | 2.0 |
| Maximum midspan deflection | 25 mm |
| Supports | Pin and roller |

## Final design

| Parameter | Value |
|---|---|
| Truss | Pratt, 6 panels of 2 m, height 2 m |
| Material | Aluminum 6061-T6 (σy = 276 MPa, E = 69 GPa) |
| Compression members (9) | 60 × 3 mm round tube |
| Tension members (12) | 25 × 1.2 mm round tube |
| Lowest factor of safety | 2.06 (end posts, buckling) |
| Midspan deflection | 19.4 mm (limit 25 mm) |
| Total mass (2 trusses) | 70.2 kg |

All values include the self-weight of the trusses.

## Step 1: Loading analysis

Each of the two trusses carries half of the 30 kN load, so 15 kN, or 1.25 kN/m along the span. The deck rests on floor beams at the bottom joints, so the load reaches the truss only at its joints: 2.5 kN at each interior joint and 1.25 kN at each end joint. Six panels were chosen: an even number puts a joint at midspan, and 2 m panels match the truss height for 45° diagonals.

![Handwritten page 1: bridge cross-section, side view, choice of 6 panels and joint loads]({{ "/assets/images/bridge-page-01.jpg" | relative_url }})

## Step 2: Truss geometry

I chose a Pratt truss: its long diagonals are in tension and cannot buckle, while the shorter verticals take compression. A Warren truss has fewer members but puts some of its long diagonals in compression. The 21 members, 3 reactions and 12 joints satisfy m + r = 2j, so the truss is rigid and statically determinate.

![Handwritten page 2: joint loads, assumptions and comparison of Pratt, Howe and Warren trusses]({{ "/assets/images/bridge-page-02.jpg" | relative_url }})

![Handwritten page 3: dimensioned Pratt truss and rigidity check]({{ "/assets/images/bridge-page-03.jpg" | relative_url }})

## Step 3: Member force analysis

Using the method of joints, with symmetry for the right half, the largest compression is in the top chord (IJ, 11.25 kN) and the largest tension is in the bottom chord (CD, 10.0 kN). All diagonals are in tension, as expected for a Pratt truss, and the middle vertical DJ is a zero-force member.

![Handwritten page 4: free-body diagram of the truss, support reactions and joint A]({{ "/assets/images/bridge-page-04.jpg" | relative_url }})

![Handwritten page 5: method of joints for joints B, H, C and I]({{ "/assets/images/bridge-page-05.jpg" | relative_url }})

![Handwritten page 6: joint J, member force table and material selection]({{ "/assets/images/bridge-page-06.jpg" | relative_url }})

## Step 4: Material selection and member sizing

Aluminum 6061-T6 was chosen over structural steel: for members governed by buckling, mass scales with ρ/√E, which makes steel about 1.7 times heavier. Round hollow tubes place material far from the center, giving a large moment of inertia for little weight.

The members were split into two groups. The compression group is sized for buckling of the end post AH, the member with the largest F·L², and the tension group is sized for yield of the bottom chord CD. Tube properties come from the Australian Aluminium Council round tube table.

![Handwritten page 7: comparison with steel and choice of cross-section shape]({{ "/assets/images/bridge-page-07.jpg" | relative_url }})

![Handwritten page 8: design requirements for tension and compression and member groups]({{ "/assets/images/bridge-page-08.jpg" | relative_url }})

![Handwritten page 9: required moment of inertia and area for the compression group]({{ "/assets/images/bridge-page-09.jpg" | relative_url }})

![Handwritten page 10: tension group sizing and factor of safety check]({{ "/assets/images/bridge-page-10.jpg" | relative_url }})

## Step 5: Deflection analysis

The midspan deflection was found with the unit-load (virtual work) method, δ = Σ nFL/(EA), where F is the member force from the real loads and n is the member force from a 1 N load at midspan joint D. The result is 19.0 mm, below the 25 mm limit.

![Handwritten page 11: tension factor of safety, unit-load method and unit-load free-body diagram]({{ "/assets/images/bridge-page-11.jpg" | relative_url }})

![Handwritten page 12: method of joints for the unit load, joints A to C]({{ "/assets/images/bridge-page-12.jpg" | relative_url }})

![Handwritten page 13: unit-load joints I and J and example deflection term]({{ "/assets/images/bridge-page-13.jpg" | relative_url }})

![Handwritten page 14: deflection table and total midspan deflection]({{ "/assets/images/bridge-page-14.jpg" | relative_url }})

## Step 6: Self-weight and final verification

Each truss weighs 35.1 kg (344 N), about 2.3 % of its load. Since the truss is linear-elastic, treating the self-weight as part of the deck load scales every force and the deflection by 1.023. With self-weight included, the factors of safety are 2.06 in compression and 2.42 in tension, and the deflection is 19.4 mm, so every requirement is met.

![Handwritten page 15: truss mass, weight and self-weight assumption]({{ "/assets/images/bridge-page-15.jpg" | relative_url }})

![Handwritten page 16: final checks with self-weight and start of design iterations]({{ "/assets/images/bridge-page-16.jpg" | relative_url }})

## Step 7: Design iterations

1. **Solid round rod** for the compression members: it needs about 3 times the area of the 60 × 3 mm tube for the same buckling capacity, so the compression members would be 3 times heavier.
2. **One tube size (60 × 3 mm) for every member:** it is safe and simpler to build, but at 68.1 kg per truss it is almost twice as heavy as the final design (35.1 kg).

![Handwritten page 17: solid rod and single tube size iterations]({{ "/assets/images/bridge-page-17.jpg" | relative_url }})

## Step 8: Final design

![Handwritten page 18: final truss drawing, design parameters and member lists]({{ "/assets/images/bridge-page-18.jpg" | relative_url }})

## Sources

- Australian Aluminium Council, *Aluminium Extrusions Manual* (Dec. 2023), "Round Tube" section properties table, p. 123: [aluminium.org.au](https://aluminium.org.au/wp-content/uploads/2024/01/Aluminium-Extrusion-Manual-Dec23.pdf)
