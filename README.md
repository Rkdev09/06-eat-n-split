# Eat-'N-Split 🍕

A React app to split bills with friends and track who owes whom.

I'm building this while following Jonas Schmedtmann's **Ultimate React Course** on Udemy. It's a learning project, and all the course features are now complete ✅

## Features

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
  - Click "Close" to unselect the friend and hide the form
  - Selecting a friend closes the "Add friend" form
- **Split a bill**
  - Enter the bill and your share; the friend's share is calculated automatically
  - Choose who paid the bill (you or your friend)
  - The friend's balance updates and the form closes
    - If you paid, your friend owes you their share 🟢
    - If your friend paid, you owe them your share 🔴
  - The form resets when you switch to a different friend

## Limitations

- Data is not saved: refreshing the page brings back the starting friends and balances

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
- Updating arrays and objects in state without changing them (spread `...` and `map()`)
- Derived state: calculating a value instead of storing it in state
- Converting input text to numbers with `Number()`
- Passing functions as props to send data up to the parent
- Optional chaining (`?.`) to avoid errors with `null`
- Dynamic CSS classes with `className`
- Using the `key` prop to reset a component's state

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
