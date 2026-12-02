# Foody

A food-ordering front end built with React. You browse a menu split into categories, add dishes to a cart, change quantities, and "place" an order after logging in.

This was an early React project of mine, so everything runs in the browser: there is no backend, and the cart lives in `localStorage`.

## What it does

- **Menu by category:** breakfast, lunch, dinner, burgers, chicken, pizzas and desserts, each on its own route. The dishes come from `food-itmes.json`.
- **Cart:** add and remove items, change quantities, and see the running total. The cart survives a page refresh.
- **Login:** demo users are loaded from the public JSONPlaceholder API. Sign in with one of their emails as the username and their `username` as the password.
- **Protected pages:** user details and the order confirmation page only open when you are logged in.

## Stack

React 18, React Router 6, Bootstrap 5 / Reactstrap, Sass.

## Running it

```bash
npm install
npm start
```

Then open http://localhost:3000.

## Project layout

```
src/App.js              routes
src/component/          one component per page (Food, Breakfast, Lunch, Cart, Login, ...)
src/component/*.scss    page styles
food-itmes.json         menu data
```

## Known limits

- Login is a demo only: it checks against a public test API in the browser and is not secure.
- Orders are not sent anywhere.
