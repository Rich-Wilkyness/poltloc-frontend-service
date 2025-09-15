# Overview Notes
- notes from https://react.dev/learn

## Syntax
- Notice that <MyButton /> starts with a capital letter. That’s how you know it’s a React component. React component names must always start with a capital letter, while HTML tags must be lowercase.
- The export default keywords specify the main component in the file.
    - [MDN](https://developer.mozilla.org/en-US/docs/web/javascript/reference/statements/export)
    - [javascript.info](https://javascript.info/import-export)
- JSX is stricter than HTML. You have to close tags like <br />. 
- Your component also can’t return multiple JSX tags. You have to wrap them into a shared parent, like a <div>...</div> or an empty <>...</> wrapper:

```jsx
function AboutPage() {
  // this is empty wrapper
  return (
    <> 
      <h1>About</h1>
      <p>Hello there.<br />How do you do?</p>
    </>
  );
  // or use a div:
  return (
    <div>
      <h1>About</h1>
      <p>Hello there.<br />How do you do?</p>
    </div>
  );
}
```


## Styles
```html
<!-- This is a regular HTML class attribute -->
<img class="avatar" />

<!-- This is a JSX className attribute -->
<img className="avatar" />
```

## Displaying data
```jsx
const user = {
  name: 'Hedy Lamarr',
  imageUrl: 'https://i.imgur.com/yXOvdOSs.jpg',
  imageSize: 90,
};

export default function Profile() {
  return (
    <>
      <h1>{user.name}</h1>
      <img
        className="avatar"
        src={user.imageUrl}
        alt={'Photo of ' + user.name}
        // notice the double curly braces for style
        // the inner {} is the extra jsx syntax for embedding a JS expression
        style={{
          width: user.imageSize,
          height: user.imageSize
        }}
      />
    </>
  );
}
```

## Conditional rendering
### If-else
```jsx
let content;
if (isLoggedIn) {
  content = <AdminPanel />;
} else {
  content = <LoginForm />;
}
return (
  <div>
    {content}
  </div>
);
```
### Ternary operator
- remember that `condition ? true : false`
```jsx
return (
  <div>
    {isLoggedIn ? <AdminPanel /> : <LoginForm />}
  </div>
);
```

## Listing
- For each item in a list, you should pass a string or a number that uniquely identifies that item among its siblings. Usually, a key should be coming from your data, such as a database ID
```jsx
const products = [
  { title: 'Cabbage', isFruit: false, id: 1 },
  { title: 'Garlic', isFruit: false, id: 2 },
  { title: 'Apple', isFruit: true, id: 3 },
];

export default function ShoppingList() {
  const listItems = products.map(product =>
    <li
      key={product.id}
      style={{
        color: product.isFruit ? 'magenta' : 'darkgreen'
      }}
    >
      {product.title}
    </li>
  );

  return (
    <ul>{listItems}</ul>
  );
}
```

## State
- Functions starting with use are called Hooks. 
    - useState is a built-in Hook provided by React. 
    - You can find other built-in Hooks in the API reference. 
    - You can also write your own Hooks by combining the existing ones.
- Hooks are more restrictive than other functions. You can only call Hooks at the top of your components (or other Hooks). 
    - If you want to use useState in a condition or a loop, extract a new component and put it there.

```jsx
import { useState } from 'react';

export default function MyComponent() {
    // hook (useState) is called at the top level of the component
  const [count, setCount] = useState(0);

  return (
    // cannot call hook (useState) inside here!
    <div>
      <h1>Counter: {count}</h1>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
  function someOtherFunction() {
    // cannot call hook (useState) inside here!
  }
}
function AnotherComponent() {
    // can call hook (useState) here because it's a component
  const [value, setValue] = useState('');
}
// Then you can use useState as a condition or a loop
// Counter owns the useState not ListOfCounters (loop)
function Counter() {
  const [count, setCount] = React.useState(0);
  return <button onClick={() => setCount(c => c + 1)}>{count}</button>;
}
// ListOfCounters owns no state, just renders multiple Counters in a loop numCounters times
function ListOfCounters({ numCounters }) {
  return (
    <div>
      {Array.from({ length: numCounters }, (_, i) => (
        <Counter key={i} />
      ))}
    </div>
  );
}
// MaybeCounter owns no state, just conditionally renders Counter
function MaybeCounter({ show }) {
  return show ? <Counter /> : null;
}
```


- state is the level that the variable is defined
- You can give useState any names, but the convention is to write [something, setSomething]

### Each Button has its own state
- Each button maintains its own state because the state is defined inside the `MyButton` component.
```jsx
import { useState } from 'react';

export default function MyApp() {
  return (
    <div>
      <h1>Counters that update separately</h1>
      <MyButton />
      <MyButton />
    </div>
  );
}

function MyButton() {
    // the () sets the initial value, here count is 0
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
  }

  return (
    // Notice how onClick={handleClick} has no parentheses at the end! Do not call the event handler function: you only need to pass it down.
    <button onClick={handleClick}>
      Clicked {count} times
    </button>
  );
}
```

### Shared State
- To share state between components, lift the state up to a common ancestor component and pass it down via props.
- this is used to share any data between components, not just state
```jsx
import { useState } from 'react';

export default function MyApp() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
  }

  return (
    <div>
      <h1>Counters that update together</h1>
      <MyButton count={count} onClick={handleClick} />
      <MyButton count={count} onClick={handleClick} />
    </div>
  );
}

function MyButton({ count, onClick }) {
  return (
    <button onClick={onClick}>
      Clicked {count} times
    </button>
  );
}
```



# Additional Study
- Ajax, Axios, Async
- React Router, Pages
- useParams, useContext, useNavigate, useEffect, Conditionals
- advanced JS (destructuring, imports/exports, spread/rest, arrow functions, array methods)
- handle global state (Redux, Context API, Zustand, Recoil)


## Components
- Pre-built React components from the open source community like [Chakra UI](https://chakra-ui.com/) and [Material UI](https://material-ui.com/).
    - Bootstrap for react
- a React component is a JavaScript function that you can sprinkle with markup
- export default : 
    - prefix is a standard JavaScript syntax (not specific to React)
    - lets you mark the main function in a file so that you can later import it from other files
    - like specifying the main class in a Java file
- must start with a capital letter
- NEVER define components inside other components
    - define all components at the top level of your file
    - otherwise React won’t be able to preserve state between re-renders

## Import/Export
- ROOT file: is typically App.js (), index.js (Node), main.js (Vue), file-based routing root component is different for every page (Next.js)
- New file: create a new file for each component
- export default: only one per file, the main component
- import: import the default export from another file

```jsx
// App.js
import MyButton from './MyButton.js'; // import the default export from MyButton.js
// .js is optional for React, but is closer to standard JS
import { SecondButton as MySecondButton } from './MyButton.js'; // non-default (named) export requires curly braces, optionally rename with "as"
// can also use namedspace-import : `import Buttons from './MyButton.js';` then use <Buttons.SecondButton />

export default function App() {
  return (
    <div> 
      <h1>Welcome to my app</h1>
      <MyButton />
    </div>
  );
}
```

```jsx
// MyButton.js
import { useState } from 'react';

export default function MyButton() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
  }

  return (
    <button onClick={handleClick}>
      Clicked {count} times
    </button>
  );
}
// must use 'export' to export multiple components from one file
export function SecondButton() {
  return <button>I'm a second button</button>;
}
```

## JSX Markup
- JSX is not React it is a javaScript syntax extension
- You cannot copy-paste HTML into a React component and expect it to work as-is
    - JSX is stricter than HTML
- JSX Rules:
    - return a single root element (wrap in a <div> or empty <> wrapper) - called a fragment
    - all tags must be closed (e.g. <br />, <img> becomes <img />)
    - camelCase for most (not all) : HTML attributes (class → className, tabindex → tabIndex, for → htmlFor)
        - variable names cannot contain hyphens or reserve words (for, class, etc.)
            - use className instead of class
            - use strokeWidth instead of stroke-width
- use JSX converter if needed [converter](https://transform.tools/html-to-jsx) 

- curly braces `{}` for embedding a JS expression inside JSX. 
- Can only be used in 2 ways in JSX:
    1. As text directly inside a JSX tag: <h1>{name}'s To Do List</h1> works, but <{tag}>Gregorio Y. Zara's To Do List</{tag}> will not.
    2. As attributes immediately following the = sign: src={avatar} will read the avatar variable, but src="{avatar}" will pass the string "{avatar}".
- double braces `{{}}` for embedding a JS object inside JSX. 
    - The outer {} is the JSX syntax for embedding a JS expression, and the inner {} is the JavaScript syntax for defining an object literal.
    - Example: style={{ color: 'red', backgroundColor: 'black' }}. 
        - Inline style properties are written in camelCase. For example, HTML `<ul style="background-color: black">` would be written as `<ul style={{ backgroundColor: 'black' }}>`  in your component.
    - Note that the style attribute in JSX takes a JavaScript object, not a CSS string.


```jsx
export default function Avatar() {
  const person = {
    name: 'Gregorio',
    avatar: 'https://i.imgur.com/7vQD0fPs/',
    imageID: 12345,
    description: 'Gregorio Y. Zara'
    theme: {
      backgroundColor: 'black',
      color: 'white'
    },
    awards: ['Best Engineer 1959', 'National Scientist 1970']
  }
  return (
    // notice that theme includes multiple style properties (backgroundColor, color)
    // DO NOT need to write each style property separately
    <div style={person.theme}>
      <h1>{person.name}</h1>
      <img
        // single or double quotes for strings
        className="avatar"
        // curly braces for embedding a JS expression
        // template literals for string interpolation with backticks ``
        src={`${person.avatar}${person.imageID}.jpg`}
        // can also use + for string concatenation
        // src={person.avatar + person.imageID + '.jpg'}
        alt={person.description}
      />
      <ul>
        {person.awards.map(award => (
          <li key={award}>{award}</li>
        ))}
    </div>
  );
}
```

## Passing Data via Props to Components
- React components use props to communicate with each other. 
- Every parent component can pass some information to its child components by giving them props.
- can pass any JavaScript value through them, including objects, arrays, and functions.

```jsx
import { getImageUrl } from './utils.js';

// Avatar component takes two props: person and size
// person is an object with name and imageId properties
// size is an integer for width and height
// notice the `{}` for embedding a JS expression
// notice we set a default value for size
function Avatar({ person, size = 100 }) {
  return (
    <img
      className="avatar"
      src={getImageUrl(person)}
      // setting alt to person.name is called "destructuring"
      alt={person.name}
      width={size}
      height={size}
    />
  );
}

export default function Profile() {
  return (
    <div>
      <Avatar
        size={100}
        person={{ 
          name: 'Katsuko Saruhashi', 
          imageId: 'YfeOqp2'
        }}
      />
      <Avatar
        size={80}
        person={{
          name: 'Aklilu Lemma', 
          imageId: 'OKS67lh'
        }}
      />
      <Avatar
        size={50}
        person={{ 
          name: 'Lin Lanying',
          imageId: '1bX5QH6'
        }}
      />
    </div>
  );
}
```

- concise "spread" syntax for passing props
- this way you can pass all props from one component to another without listing them all out individually
- use this with restraint, because it makes it harder to see what props are being passed and security
```jsx
function Profile(props) {
  return (
    <div className="card">
      <Avatar {...props} />
    </div>
  );
}
```

### Nesting Children
- every component receives a special prop called children
```jsx
// App.js
import Avatar from './Avatar.js';

function Card({ children }) {
  return (
    <div className="card">
      {children}
    </div>
  );
}

export default function Profile() {
  return (
    <Card>
      <Avatar
        size={100}
        person={{ 
          name: 'Katsuko Saruhashi',
          imageId: 'YfeOqp2'
        }}
      />
    </Card>
  );
}

// Avatar.js
import { getImageUrl } from './utils.js';

export default function Avatar({ person, size }) {
  return (
    <img
      className="avatar"
      src={getImageUrl(person)}
      alt={person.name}
      width={size}
      height={size}
    />
  );
}

// utils.js
export function getImageUrl(person, size = 's') {
  return (
    'https://i.imgur.com/' +
    person.imageId +
    size +
    '.jpg'
  );
}

// the end result is
/*
(Profile Component)
<div class="card"> (Card Component)
  <img = <Avatar> (Avatar Component)
    class="avatar"
    src="https://i.imgur.com/YfeOqp2s.jpg"
    alt="Katsuko Saruhashi"
    width="100"
    height="100"
  />
</div>
*/
```

- props are immutable—a term from computer science meaning “unchangeable”
- When a component needs to change its props (for example, in response to a user interaction or new data), it will have to “ask” its parent component to pass it different props—a new object! Its old props will then be cast aside, and eventually the JavaScript engine will reclaim the memory taken by them.
- Don’t try to “change props”. When you need to respond to the user input (like changing the selected color), you will need to “set state”


## Conditional Rendering
- Instead of this:
```jsx
function Greeting({ isLoggedIn }) {
  if (isLoggedIn) {
    return <h1>Welcome back!</h1>;
  }
  return <h1>Please sign up.</h1>;
}
```
- You can also use ternary operator:
```jsx
function Greeting({ isLoggedIn }) {
  return (
    <h1 className="greeting">
      {isLoggedIn ? 'Welcome back!' + name : 'Please sign up.'}
    </h1>
  );
}
```
- this is better for DRY (Don't Repeat Yourself) principles, as it avoids duplicating the JSX structure. 
    - only need to change className or other attributes in one place

### && operator
- often comes up when you want to render some JSX when the condition is true, or render nothing otherwise
- returns the value of its right side (in our case, the checkmark) if the left side (our condition) is true
```jsx
function Mailbox({ unreadMessages }) {
  return (
    <div>
      <h1>Hello!</h1>
      {unreadMessages.length > 0 && (
        <h2>
          You have {unreadMessages.length} unread messages.
        </h2>
      )}
    </div>
  );
}
```

## Rendering Lists
- use map() to transform an array of data into an array of JSX elements
- filter() : takes an array of items, passes them through a “test” (a function that returns true or false), and returns a new array of only those items that passed the test (returned true).
- each child in a list should have a unique "key" prop 
    - important if your array items can move (e.g. due to sorting), get inserted, or get deleted
    - helps React infer what exactly has happened, and make the correct updates to the DOM tree

```jsx
// data.js
export const people = [{
  id: 0,
  name: 'Creola Katherine Johnson',
  profession: 'mathematician',
  accomplishment: 'spaceflight calculations',
  imageId: 'MK3eW3A'
}, {
  id: 1,
  name: 'Mario José Molina-Pasquel Henríquez',
  profession: 'chemist',
  accomplishment: 'discovery of Arctic ozone hole',
  imageId: 'mynHUSa'
}, {
  id: 2,
  name: 'Mohammad Abdus Salam',
  profession: 'physicist',
  accomplishment: 'electromagnetism theory',
  imageId: 'bE7W1ji'
}, {
  id: 3,
  name: 'Percy Lavon Julian',
  profession: 'chemist',
  accomplishment: 'pioneering cortisone drugs, steroids and birth control pills',
  imageId: 'IOjWm71'
}, {
  id: 4,
  name: 'Subrahmanyan Chandrasekhar',
  profession: 'astrophysicist',
  accomplishment: 'white dwarf star mass calculations',
  imageId: 'lrWQx8l'
}];

// App.js
import { people } from './data.js';
import { getImageUrl } from './utils.js';

// filter() : creates a new array with all elements that pass the test implemented by the provided function (here person.profession === 'chemist' is true)
// map() : creates a new array populated with the results of calling a provided function on every element in the calling array (here we create a <li> for each person)
// Notice that we could take user input to change the filter condition
export default function List() {
  const chemists = people.filter(person =>
    person.profession === 'chemist'
  );

  // can use `person => {}` if you want to do multiple statements
  // but then you need to use `return` to return the JSX element
  const listItems = chemists.map(person =>
    {
      if (person.id === 2) return null; // skip this person
      return (
        <li key={person.id}>
          <img
            src={getImageUrl(person)}
            alt={person.name}
          />
          <p>
            <b>{person.name}:</b>
            {' ' + person.profession + ' '}
            known for {person.accomplishment}
          </p>
        </li>
      );
    });
  return <ul>{listItems}</ul>;
}
```

### Multiple Elements per Item
- What do you do when each item needs to render not one, but several DOM nodes?
    - an empty wrapper <>...</> won't work because React needs a key on the outermost element
    - wrap in a <div> or <Fragment> (import { Fragment } from 'react';)
```jsx
import { Fragment } from 'react';

// ...
const listItems = people.map(person =>
  // use Fragment to avoid adding an extra div to the DOM
  // Fragments disappear in the DOM to provide a cleaner HTML structure
  <Fragment key={person.id}>
    <h1>{person.name}</h1>
    <p>{person.bio}</p>
  </Fragment>
);
```

### Keys
- Key is dependent on where data comes from
    - **Data from a database**: If your data is coming from a database, you can use the database keys/IDs, which are unique by nature.
    - **Locally generated data**: If your data is generated and persisted locally (e.g. notes in a note-taking app), use an incrementing counter, crypto.randomUUID() or a package like uuid when creating items.

- Rules:
    - Keys must be unique among siblings. However, it’s okay to use the same keys for JSX nodes in different arrays.
    - Keys must not change or that defeats their purpose! Don’t generate them while rendering.

- NOTE:
    - You might be tempted to use an item’s index in the array as its key. In fact, that’s what React will use if you don’t specify a key at all. But the order in which you render items will change over time if an item is inserted, deleted, or if the array gets reordered. Index as a key often leads to subtle and confusing bugs.
    - Similarly, do not generate keys on the fly, e.g. with key={Math.random()}. This will cause keys to never match up between renders, leading to all your components and DOM being recreated every time. Not only is this slow, but it will also lose any user input inside the list items. Instead, use a stable ID based on the data.
    - Note that your components won’t receive key as a prop. It’s only used as a hint by React itself. If your component needs an ID, you have to pass it as a separate prop: `<Profile key={id} userId={id} />.`

```jsx
// Challenge
// Your job is to insert an <hr /> separator between each paragraph no matter the length of the poem.

import { Fragment } from 'react'

const poem = {
  lines: [
    'I write, erase, rewrite',
    'Erase again, and then',
    'A poppy blooms.'
  ]
};

export default function Poem() {
  return (
    <article>
      {poem.lines.map((line, index) => (
        // could use `{i > 0 && <hr />}` instead of checking index < poem.lines.length - 1, but put it before the line
        <Fragment key={index}>
          <p>{line}</p>
          {index < poem.lines.length - 1 && <hr />}
        </Fragment>
      ))}
    </article>
  );
}
```

## Keeping Components Pure
- Pure Function : 
    - It minds its own business. It does not change any objects or variables that existed before it was called.
    - Same inputs, same output. Given the same inputs, a pure function should always return the same result.
        - Don't change global variables from inside the component, pass everything in as props if you intend to use it (can't change props either)
            - Recipe needs to know how many servings. This is passed in as a prop from the parent component. But inside the component we should never change the amount of servings.
- 3 kinds of inputs to a component:
    1. Props (data passed from a parent component)
    2. State (data managed inside the component)
        - When you want to change something in response to user input, you should set state instead of writing to a variable. 
        - You should never change preexisting variables or objects while your component is rendering.
    3. Context (data managed globally, often by a parent component higher up in the tree)

- React offers "Strict Mode" to help you find accidental impure components
    - calls the component function twice (in development mode only) to help you find accidental impure components
    - Wrap your root component in <React.StrictMode> 
    - https://react.dev/learn/react-strict-mode

- "Mutation" component changed a preexisting variable / object while rendering

- this is a pure component because we are only adding new cups to the array we initialize inside the component
```jsx
function Cup({ guest }) {
  return <h2>Tea cup for guest #{guest}</h2>;
}

export default function TeaGathering() {
  const cups = [];
  for (let i = 1; i <= 12; i++) {
    cups.push(<Cup key={i} guest={i} />);
  }
  return cups;
}
``` 

- "Side Effect" : updating the screen, starting an animation, changing the data. Don't happen during rendering. 
    - In React, side effects usually belong inside event handlers. Event handlers are functions that React runs when you perform some action—for example, when you click a button. Even though event handlers are defined inside your component, they don’t run during rendering! So event handlers don’t need to be pure.
    - If you’ve exhausted all other options and can’t find the right event handler for your side effect, you can still attach it to your returned JSX with a **useEffect** call in your component. This tells React to execute it later, after rendering, when side effects are allowed. However, this approach should be your **last resort**.

- Benefits of Purity:
    - Your components could run in a different environment—for example, on the server! Since they return the same result for the same inputs, one component can serve many user requests.
    - You can improve performance by skipping rendering components whose inputs have not changed. This is safe because pure functions always return the same results, so they are safe to cache.
    - If some data changes in the middle of rendering a deep component tree, React can restart rendering without wasting time to finish the outdated render. Purity makes it safe to stop calculating at any time.


## Understanding UI as a Tree
### Render Tree
- Like browsers and mobile platforms, React also uses tree structures to manage and model the relationship between components in a React app. 
- These trees are useful tools to understand how data flows through a React app and how to optimize rendering and app size.
- "Top-Level" component: 
    - closest to the root of the tree
    - affect the rendering performance of all the components beneath them
- "Leaf" component:
    - at the bottom of the tree (typically no children)
    - affect only their own rendering performance
    - typically rerendered more often than top-level components

### Module Dependency Tree
- Each node in a module dependency tree is a module and each branch represents an import statement in that module.
- although similar to Render Tree, it is different because:
    - represents modules (files) and their import relationships, not components and their render relationships
    - includes .js files that do not export React components
    - passing information in Render Tree via props, state, or context is not represented in Module Dependency Tree
        - App.js imports Profile.js and Copyright.js. Copyright.js is passed as a child prop ({children}) to Profile. 
            - Render Tree: App -> Profile -> Copyright
            - Module Dependency Tree: App -> Profile, App -> Copyright 
                - this is because Copyright.js is not imported by Profile.js it is imported by App.js

- useful to determine what modules are necessary to run your React app.
- tool responsible for building the app is called a bundler, and bundlers will use the dependency tree to determine what modules should be included.
- Large bundle sizes are expensive for a client to download and run. 
    - Large bundle sizes can delay the time for your UI to get drawn. 
    - Getting a sense of your app’s dependency tree may help with debugging these issues.


