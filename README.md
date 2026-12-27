# Reflow AI — Hackathon Prototype

A Green AI concept demonstrator for adaptive, water-free-loop cooling in AI data centres.

## Project contents

- `Reflow_AI_Cooling_Simulation.html` — interactive software simulation. It generates a synthetic operating day, lets you adjust outdoor temperature, average computing load, chip count and temperature target, and compares an illustrative fixed-cooling baseline with Reflow AI's adaptive mode selection.
- `Reflow_AI_3D_Prototype.html` — interactive 3D cutaway showing the proposed chip, cold plate, cooling-fluid circuit, ejector/nozzle, heat-exchange coils, fans, AI controller, sensors and auxiliary electric chiller.
- `ABSTRACT.md` — one-page project abstract covering problem, approach, technologies and dataset.
- `README.md` — setup and demonstration instructions.

## Requirements

- A modern browser (Chrome, Edge, Firefox or Safari).
- Internet connection to load the Three.js library used by the 3D prototype.
- No installation or backend server is required for the simulation.

## Run the software simulation

1. Download or clone this repository.
2. Open `Reflow_AI_Cooling_Simulation.html` in a modern browser.
3. Change outdoor temperature, computing workload, number of chips or temperature target.
4. Select **Run simulation**.
5. Use **Play** or the timeline slider to inspect the simulated day.
6. Compare the fixed-cooling and Reflow AI curves, inspect the selected mode and export the generated data using **Export CSV**.

## Run the 3D prototype

1. Open `Reflow_AI_3D_Prototype.html` in a modern browser with internet access.
2. Drag the model to rotate it and use the mouse wheel or pinch gesture to zoom.
3. Use **Explode components** and **Labels on/off** to inspect the conceptual layout.
4. Select a component to read its description.
5. Use the low, moderate and high-load simulation controls to demonstrate the three cooling modes.

## Suggested live demonstration (3–4 minutes)

1. Introduce the problem: AI chips produce heat, and cooling can add electricity demand and water pressure.
2. Open the 3D model and trace the proposed path: chip → cold plate → closed-loop fluid → ejector stage → heat-exchange coils and fans.
3. Open the simulation and run the default scenario.
4. Increase computing load and outdoor temperature; show the controller moving between air, ejector-assisted and hybrid cooling.
5. Point out the energy comparison and explain that the outputs are illustrative simulation results, not measured savings.

## How the prototype works

The software uses a transparent rule-based controller to demonstrate the intended adaptive behaviour. It considers simulated workload, outdoor conditions and chip temperature to select one of three modes:

- **Air cooling:** lower simulated cooling demand.
- **Ejector-assisted cooling:** moderate simulated demand.
- **Hybrid cooling:** higher simulated demand, with auxiliary electric cooling represented.

The current prototype is a functional software demonstration of the control concept. It is not a trained machine-learning model and does not control real cooling equipment.

## Dataset

The current demonstration uses synthetic data generated in the browser. No real server telemetry, facility data or personal data is used. The simulated inputs include chip workload, outdoor temperature and modelled thermal response.

## Important limitations

- Temperatures, power, energy savings and heat-recovery values are illustrative outputs from a simplified model.
- The simulation does not solve detailed refrigerant properties, ejector geometry, vapour pressure, heat-transfer coefficients or equipment performance maps.
- The 25% mild-condition and 12% warm-condition figures in the project brief are illustrative estimates, not verified prototype results.
- “Zero water” refers only to the proposed closed-loop cooling-fluid circuit; it does not mean the entire data centre or electricity supply uses no water.
- The 3D model is conceptual. Its ejector/vapour stage is not a working pressure system. Do not connect it to pressurised equipment or treat it as engineering construction guidance.
- A physical implementation would require detailed thermodynamic design, suitable working-fluid selection, pressure-rated components, leak protection, testing and qualified engineering review.

## Repository setup

To publish this project on GitHub:

1. Sign in to GitHub and create a new **public** repository named `reflow-ai-cooling-prototype` (or use a private repository if your team requires it).
2. Extract or upload all files in this folder to the repository's main branch.
3. Confirm that `README.md`, both HTML files and `ABSTRACT.md` appear in the repository.
4. Open the repository page and use **Add file → Upload files** if uploading through the browser.
5. Share the repository link with your hackathon team and judges.

No GitHub account or repository has been created by this package; the files are prepared for your team to publish.

## Team contribution note

Before submission, add your team members' names, project contact details and any required acknowledgements. Only claim physical testing or measured savings if your team has actually completed and documented those tests.
