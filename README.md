# FoodRescue AI
A browser-based student capstone prototype aligned with UN SDG 12: Responsible Consumption and Production.

## Run
1. Download and extract the project ZIP.
2. Open `index.html` in Chrome, Edge, or Firefox.
3. Enter a food item, quantity, category, age, storage condition and pickup area.
4. Select **Generate AI recommendation**.

No installation, API key, backend, or internet connection is required.

## How the recommendation engine works
The prototype uses transparent rule-based decision logic:
- Unsafe/unknown storage or old cooked food -> do not redistribute.
- Older food or room-temperature storage -> high priority and immediate safety verification.
- Large quantity -> bulk pickup recommendation.
- Otherwise -> normal prompt pickup.

This is an AI-inspired decision-support prototype, not a trained ML model and not a food-safety certification system.

## Technology stack
HTML5, CSS3, JavaScript (DOM manipulation and rule-based inference).

## Suggested GitHub upload
Create a public repository named `FoodRescue-AI`, upload `index.html`, `README.md`, `Project_Report.pdf`, and `screenshots/`, then copy the repository URL into the report before submission.

## Important
The app does not contact NGOs or arrange pickups. It generates a suggested action for a human to verify. Do not redistribute food unless its safety can be established.
