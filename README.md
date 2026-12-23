# Eat-'N-Split 🍕

A React app to split bills with friends and track who owes whom.

I'm building this while following Jonas Schmedtmann's **Ultimate React Course** on Udemy. It's a learning project, so it grows step by step.

## Features

### Done ✅

- Shows a list of friends with their photo and name
- Shows each friend's balance in a different color:
  - 🔴 **Red:** you owe them money ("You owe Clark 7€")
  - 🟢 **Green:** they owe you money ("Sarah owes you 20€")
  - ⚪ **No color:** you're even ("You and Anthony are even")
- A "Select" button for each friend (it doesn't do anything yet)

### Coming next ⏳

- Add a new friend with a form (name and image)
- Select a friend to split a bill with
- Split a bill and update the balance

## What I practiced

- Breaking the UI into components (`App`, `FriendsList`, `Friend`)
- Rendering a list with `map()` and giving each item a unique `key`
- Passing data with props and destructuring them
- Conditional rendering with `&&`
- Styling with `className` and CSS classes

## Tech

- React 19
- Create React App
- Plain CSS

## Run it locally

```bash
git clone https://github.com/Rkdev09/06-eat-n-split.git
cd 06-eat-n-split
npm install
npm start
```

Then open [http://localhost:3000](http://localhost:3000) in your browser.
