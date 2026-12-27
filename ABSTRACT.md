# REFLOW AI: ADAPTIVE, WATER-FREE-LOOP COOLING FOR AI DATA CENTRES

## Problem

The rapid growth of artificial intelligence and data-centre services is increasing computing demand and the energy required to keep servers within safe operating temperatures. AI chips produce substantial heat during operation. Conventional cooling can add to a facility’s electricity demand and, in some facilities, require significant water use. Reflow AI addresses this challenge through a proposed cooling concept designed to reuse server heat and avoid water in its cooling loop.

## Approach

The concept captures heat from AI chips using a chip-level cold plate. A non-electrically conductive cooling liquid carries heat away through a closed-loop circuit and transfers it to an ejector-based cooling stage. In the proposed ejector process, heat drives vapour through a nozzle, creating a pressure difference that draws in additional vapour and supports cooling without relying on a conventional compressor for that stage. The warmed stream then passes through heat-exchange coils. Fans move air across the coils to release heat and allow the cooling circuit to be reused. An AI-based controller monitors chip temperature and computing load and selects one of three operating modes: air cooling, ejector-assisted cooling, or hybrid cooling with auxiliary electric cooling during demanding conditions. This adaptive approach aims to match cooling effort to operating conditions.

## Technologies

The proposed system combines chip-level cold plates, a non-electrically conductive cooling fluid, a closed-loop circuit, an ejector and nozzle, heat-exchange coils, ventilation fans, temperature and computing-load sensors, an auxiliary electric chiller, and AI-based control software. The software prototype uses simulated operating inputs to demonstrate mode selection and compare illustrative energy use. The 3D prototype provides a labelled conceptual view of the components and their intended connections.

## Dataset

No real data-centre or server dataset is used in the current demonstration. The simulation generates synthetic temperature, computing-load and outdoor-temperature profiles. All energy, temperature and heat-recovery outputs are model estimates based on simplified assumptions and are not measurements from physical equipment.

## Expected Outcome and Significance

Reflow AI aims to reduce the energy needed for data-centre cooling by adapting cooling operation, recovering useful server heat and avoiding water in the proposed cooling loop. The project brief includes illustrative energy-saving estimates of 25% in mild conditions and 12% in warm conditions; these are estimates, not experimentally verified results. The prototype demonstrates the proposed Green AI concept and provides a basis for future thermodynamic modelling and physical testing.
