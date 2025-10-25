# Weather Station Website Test Plan 

## 1. Purpose
Verify the site loads, cards show current readings, card clicks navigate to detail pages, and each detail page displays data with a graph.

## 2. Scope
Home (card grid, header, footer), detail pages for Temperature, Humidity, Rain, Wind, CO₂, Gas, Dust, Pressure, and the About page.

## 3. Essential Checks
- Site loads `/` without blocking errors  
- Header shows **Home** and **About**  
- Grid renders 8 cards with labels: Temperature, Humidity, Rain, Wind, CO₂, Gas, Dust, Pressure  
- Footer shows logo, Polytech link, and contact info

## 4. Functional Scenarios

### Home (Card Grid)
- Each card shows a **label** and a **value with unit**  
  - Temp °C, Humidity %, Rain mm, Wind km/h, CO₂ ppm, Gas ppm, Dust µg/m³, Pressure hPa  
- Clicking a card navigates to its **detail page**

### Detail Pages (per metric)
- Page heading matches metric (e.g., “Temperature”)  
- Current value + unit visible  
- Graph renders with non-empty data (SVG/canvas present)  
- Axis labels/units visible  
- Back/Home navigation works

### Navigation
- **Home** and **About** buttons navigate correctly

### Basic Resilience
- Empty/error API responses show a friendly message (no crash)  
- No blocking console errors on load

## How to run tests

### Cypress

To run the tests locally, open your terminal and navigate to the root of the project then enter the fullstack directory:

`cd fullstack`

Install all required packages:

`npm install`

Start the development server:

`npm run dev`

Keep this terminal open while running tests.

Open a new terminal window or tab, and again navigate to the fullstack directory.

Launch the Cypress Test Runner:

`npx cypress open`

This will open the Cypress GUI, allowing you to select and run the tests.

To execute all test specs in headless mode, use:

`npx cypress run`

This will run all test files located in cypress/e2e/ and display in the terminal.
