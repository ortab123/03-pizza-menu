# Fast React Pizza Co.

A simple React application that displays a pizza restaurant menu with opening hours logic and dynamic UI rendering.

## Features

- Component-based architecture (Header, Menu, Pizza, Footer, Order)
- Dynamic rendering using `map`
- Conditional rendering (sold out pizzas, open/closed status)
- Props usage for data passing
- Basic state-less React app
- Responsive and styled UI with CSS

## Concepts Used

- React Components
- JSX
- Props
- Conditional rendering (ternary operator)
- Array mapping
- Dynamic class names
- StrictMode

## Data

The menu is generated from a static `pizzaData` array containing:

- Name
- Ingredients
- Price
- Image
- Sold-out status

## Business Logic

The footer checks the current time and displays:

- An order section if the restaurant is open
- A message with opening hours if closed

## Tech Stack

- React (with ReactDOM.createRoot)
- JavaScript (ES6+)
- CSS (custom styling)
- Google Fonts (Roboto Mono)

## How to Run

1. Install dependencies

   ```bash
   npm install

   npm run dev
   or
   npm start
   ```
