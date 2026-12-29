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
- **Add a new friend** with a form (name and image URL)
  - The "Add friend" button opens and closes the form
  - Empty names or image URLs are not allowed
  - The form closes after a friend is added
- **Select a friend**
  - The selected friend's row is highlighted
  - Their button changes from "Select" to "Close"
  - The "Split a bill" form appears with the friend's name

### Coming next ⏳

- Close the split bill form by clicking "Close" again
- Split a bill and update the friend's balance

## What I practiced

- Breaking the UI into components (`App`, `FriendsList`, `Friend`, `FormAddFriend`, `FormSplitBill`)
- A reusable `Button` component with the `children` prop
- Rendering a list with `map()` and giving each item a unique `key`
- Passing data with props and destructuring them
- Conditional rendering with `&&` and the ternary operator
- State with `useState`
- Controlled inputs (`value` + `onChange`)
- Handling form submit with `onSubmit` and `e.preventDefault()`
- Lifting state up to a common parent (`App`)
- Updating arrays in state without changing them (spread `...`)
- Passing functions as props to send data up to the parent
- Optional chaining (`?.`) to avoid errors with `null`
- Dynamic CSS classes with `className`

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
