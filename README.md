# Inventory (Bano Qabil React Assignment)

Learning stage: Built in August 2023 during a Bano Qabil course, while learning React.

A small React coursework app from 2023. It is a single-page inventory list, not a full product.

## What it does

- Add an item with a name, quantity, and unit
- Increase or decrease quantity, or delete a row
- Keep the list in `localStorage` so it is still there after a refresh
- Show a short empty-state message when there are no items

## Tech

React and Vite (JavaScript)

## How to run it locally

```bash
npm install
npm install react-router-dom
npm run dev
```

The second install is needed because `src/App.jsx` imports `react-router-dom`, but that package is not listed in `package.json`. Then open the local URL printed by Vite (usually `http://localhost:5173`).

## What I practiced

- React function components and `useState` / `useEffect`
- Handling a form and updating a list
- Reading and writing `localStorage`
- Building a small React app with Vite
