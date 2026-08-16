# e-plantShopping

## Paradise Nursery - Plant Shopping Cart Application

**e-plantShopping** is a React-based e-commerce shopping cart application for Paradise Nursery, an online store specializing in a variety of house plants. This project was built as the final project to demonstrate proficiency in React components, state management with Hooks, and Redux integration.

## Overview

Paradise Nursery allows users to browse house plants organized into categories, view plant details (image, name, description, and cost), and manage a shopping cart — all with dynamic, real-time updates powered by React and Redux.

## Features

- **Landing Page** – A welcoming landing page with a button that links to the product listing page.
- **Navigation Bar** – Persistent navigation links to the Landing, Product Listing, and Cart pages, including a live cart item count.
- **Product Listing Page** – Plants organized into multiple categories (e.g., Aromatic Plants, Medicinal Plants), each displayed as a card with image, name, description, cost, and an "Add to Cart" button.
- **Shopping Cart Page** – Displays each unique plant type in the cart with its thumbnail, unit cost, and total cost for that item, along with buttons to increase/decrease quantity and a Delete button.
- **Dynamic Total Calculation** – Cart totals and item counts update automatically as items are added, removed, or quantities change.
- **Continue Shopping / Checkout Buttons** – Easy navigation back to the product listing or to proceed to checkout.

## Tech Stack

- **React** – Component-based UI, built with functional components
- **React Hooks** – `useState` and `useEffect` for local component state and side effects
- **Redux** – Global state management for the shopping cart (actions, reducers, store)
- **CSS** – Custom styling for a clean, responsive layout

## Getting Started

### Prerequisites
- Node.js and npm installed

### Installation

```bash
git clone https://github.com/<your-username>/e-plantShopping.git
cd e-plantShopping
npm install
```

### Running the app locally

```bash
npm start
```

## Project Structure

Key components include:
- `App.jsx` – Main application component and routing
- `AboutUs.jsx` – About Us page/component
- `ProductList.jsx` – Renders plant categories and product cards
- `CartItem.jsx` – Renders individual cart item cards with quantity controls
- `CartSlice.jsx` – Redux slice managing cart state (add, remove, update quantity)
- `App.css` – Application styling

## License

This project was created for educational purposes as part of a course final project.
