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
imagealt: Hand sketch of the final six-panel Pratt truss, 12 m long and 2 m high, with joints A to G along the bottom and H to L along the top, pinned at A and on a roller at G.
---

*ENGRD 2020 Statics, portfolio project*

## Overview

The Ithaca community is planning a lightweight pedestrian bridge across a narrow gorge. I designed its side trusses: I chose the truss layout, found the force in every member, selected the material and tube sizes, and checked strength, buckling and deflection while keeping the total weight as low as possible. All calculations were done by hand; the scanned pages are included under each step.

The bridge spans 12 m, is 2.0 m wide and rests on a pin at one end and a roller at the other. It must carry a 30 kN pedestrian load spread evenly over the deck. The truss could be anywhere from 2.0 to 3.0 m tall, every member needed a factor of safety of at least 2.0, and the middle of the bridge could not sag more than 25 mm.

## Final design

The final design is a 2 m tall Pratt truss with six 2 m panels, made of aluminum 6061-T6 (yield strength 276 MPa, elastic modulus 69 GPa). The nine members in compression use a 60 × 3 mm round tube, and the twelve members in tension use a 25 × 1.2 mm round tube. With the weight of the trusses included, the lowest factor of safety is 2.06, in the end posts, the middle of the bridge sags 19.4 mm against the 25 mm limit, and the two trusses together weigh 70.2 kg.

## Step 1: Loading analysis

Each of the two trusses carries half of the 30 kN load, so 15 kN, or 1.25 kN/m along the span. The deck rests on floor beams at the bottom joints, so the load reaches the truss only at its joints: 2.5 kN at each interior joint and 1.25 kN at each end joint. Six panels were chosen: an even number puts a joint at midspan, and 2 m panels match the truss height for 45° diagonals.

![Handwritten page 1: bridge cross-section, side view, choice of 6 panels and joint loads]({{ "/assets/images/bridge-page-01.jpg" | relative_url }})

## Step 2: Truss geometry

I chose a Pratt truss: its long diagonals are in tension and cannot buckle, while the shorter verticals take compression. A Warren truss has fewer members but puts some of its long diagonals in compression. The 21 members, 3 reactions and 12 joints satisfy m + r = 2j, so the truss is rigid and statically determinate.

![Handwritten page 2: joint loads, assumptions and comparison of Pratt, Howe and Warren trusses]({{ "/assets/images/bridge-page-02.jpg" | relative_url }})

![Handwritten page 3: dimensioned Pratt truss and rigidity check]({{ "/assets/images/bridge-page-03.jpg" | relative_url }})

## Step 3: Member force analysis

Using the method of joints, with symmetry for the right half, the largest compression is in the upper horizontal member IJ (11.25 kN) and the largest tension is in the lower horizontal member CD (10.0 kN). All diagonals are in tension, as expected for a Pratt truss, and the middle vertical DJ is a zero-force member.

![Handwritten page 4: free-body diagram of the truss, support reactions and joint A]({{ "/assets/images/bridge-page-04.jpg" | relative_url }})

![Handwritten page 5: method of joints for joints B, H, C and I]({{ "/assets/images/bridge-page-05.jpg" | relative_url }})

![Handwritten page 6: joint J, member force table and material selection]({{ "/assets/images/bridge-page-06.jpg" | relative_url }})

## Step 4: Material selection and member sizing

Aluminum 6061-T6 was chosen over structural steel: for members governed by buckling, a steel member would be about 1.7 times heavier than an aluminum one. Round hollow tubes place material far from the center, giving a large moment of inertia for little weight.

The members were split into two groups. The compression group is sized for buckling of the end post AH, the member with the largest F·L², and the tension group is sized for yield of member CD. Tube properties come from the [Australian Aluminium Council round tube table](https://aluminium.org.au/wp-content/uploads/2024/01/Aluminium-Extrusion-Manual-Dec23.pdf) (Aluminium Extrusions Manual, p. 123).

![Handwritten page 7: comparison with steel and choice of cross-section shape]({{ "/assets/images/bridge-page-07.jpg" | relative_url }})

![Handwritten page 8: design requirements for tension and compression and member groups]({{ "/assets/images/bridge-page-08.jpg" | relative_url }})

![Handwritten page 9: required moment of inertia and area for the compression group]({{ "/assets/images/bridge-page-09.jpg" | relative_url }})

![Handwritten page 10: tension group sizing and factor of safety check]({{ "/assets/images/bridge-page-10.jpg" | relative_url }})

## Step 5: Deflection analysis

The midspan deflection was found with the unit-load (virtual work) method, which combines the member forces from the real loads with the member forces from a 1 N load at midspan joint D. The result is 19.0 mm, below the 25 mm limit.

![Handwritten page 11: tension factor of safety, unit-load method and unit-load free-body diagram]({{ "/assets/images/bridge-page-11.jpg" | relative_url }})

![Handwritten page 12: method of joints for the unit load, joints A to C]({{ "/assets/images/bridge-page-12.jpg" | relative_url }})

![Handwritten page 13: unit-load joints I and J and example deflection term]({{ "/assets/images/bridge-page-13.jpg" | relative_url }})

![Handwritten page 14: deflection table and total midspan deflection]({{ "/assets/images/bridge-page-14.jpg" | relative_url }})

## Step 6: Self-weight and final verification

Each truss weighs 35.1 kg, about 2.3 % of its load. Since the truss is linear-elastic, treating the self-weight as part of the deck load scales every force and the deflection by 1.023. With self-weight included, the factors of safety are 2.06 in compression and 2.42 in tension, and the deflection is 19.4 mm, so every requirement is met.

![Handwritten page 15: truss mass, weight and self-weight assumption]({{ "/assets/images/bridge-page-15.jpg" | relative_url }})

![Handwritten page 16: final checks with self-weight and start of design iterations]({{ "/assets/images/bridge-page-16.jpg" | relative_url }})

## Step 7: Design iterations

1. Solid round rod for the compression members: it needs about 3 times the area of the 60 × 3 mm tube for the same buckling capacity, so the compression members would be 3 times heavier.
2. One tube size (60 × 3 mm) for every member: it is safe and simpler to build, but at 68.1 kg per truss it is almost twice as heavy as the final design (35.1 kg).

![Handwritten page 17: solid rod and single tube size iterations]({{ "/assets/images/bridge-page-17.jpg" | relative_url }})

## Step 8: Final design

![Handwritten page 18: final truss drawing, design parameters and member lists]({{ "/assets/images/bridge-page-18.jpg" | relative_url }})

## Final recommendation

I selected two symmetric Pratt side trusses, each 12 m long and 2 m tall with six 2 m panels, built from aluminum 6061-T6 round tubes. The nine compression members use a 60 × 3 mm tube and the twelve tension members use a 25 × 1.2 mm tube. The design has a calculated truss-member mass of 70.2 kg for the whole bridge (35.1 kg per truss). With self-weight included, the minimum buckling factor of safety is 2.06, in the end posts AH and GL, and the minimum yielding factor of safety is 2.42, in the lower horizontal members CD and DE. The calculated vertical deflection at D is 19.4 mm, below the 25 mm limit.

The selected design passes every strength, buckling and deflection check presented here and is the lightest acceptable option of the designs evaluated. Using the 60 × 3 mm tube for every member would also pass, but it would bring the bridge to 136.2 kg, almost twice the mass, and a solid round rod would need about three times the area of the tube for the same buckling capacity. The end posts, with a factor of safety only slightly above 2.0, are the critical members, which shows that little material is wasted.

These results apply to the idealized pin-jointed truss model, the 30 kN uniform pedestrian load and the self-weight of the truss members included in the calculations. Before construction, I would recommend checking the trusses for out-of-plane buckling and adding lateral bracing between them, since only in-plane buckling was considered. The welded or bolted joints also need their own design, since welding weakens 6061-T6 aluminum near the weld, and the members should be anodized or coated for long-term exposure over the gorge. Finally, a third, smaller tube for the lightly loaded middle verticals CI, EK and DJ could reduce the mass by about 18 % more, at the cost of one more part type.
