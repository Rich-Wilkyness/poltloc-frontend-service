# Adding Interactivity to React Components
- [React Notes](https://react.dev/learn/adding-interactivity)
- In React, data that changes over time is called state
- You can add state to any component, and update it as needed
- Unlike rendering functions, event handlers don’t need to be pure, so it’s a great place to change something
    - example, change an input’s value in response to typing, or change a list in response to a button press
    - to change information, you first need to store it - usually in state "memory"

```jsx
export default function App() {
  return (
    <Toolbar
    // use a lambda to avoid creating a new function on every render
    // the lambda is our onClick handler
      onPlayMovie={() => alert('Playing!')}
      onUploadImage={() => alert('Uploading!')}
    />
  );
}

function Toolbar({ onPlayMovie, onUploadImage }) {
  return (
    <div>
      <Button onClick={onPlayMovie}>
        Play Movie
      </Button>
      <Button onClick={onUploadImage}>
        Upload Image
      </Button>
    </div>
  );
}

function Button({ onClick, children }) {
  return (
    <button onClick={onClick}>
      {children}
    </button>
  );
}
``` 

## Responding to Events
- Event handlers are your own functions that will be triggered in response to user interactions like clicking, hovering, focusing on form inputs, and so on.
- Built-in components like `<button>` only support built-in browser events like onClick. 
    - However, you can also create your own components, and give their event handler props any application-specific names that you like.

- Create an Event Handler:
    - define a function
    - pass it as a prop to a component
        - NOT called 
        - the () at the end of handleClick() fires the function immediately during rendering, without any clicks. 
        - This is because JavaScript inside the JSX { and } executes right away.
- Example:
```jsx

export default function Button() {
// 1. Define an event handler function
  function handleClick() {
    alert('You clicked me!');
  }

  return (
// 2. Pass it as a prop to a component
// Notice: handleClick is NOT called "handleClick()" it is just passed as a reference
    <button onClick={handleClick}>
      Click me
    </button>
  );
// Option: Inline lambda function
//    <button onClick={() => alert('You clicked me!')}>
// Notice we are not calling {alert('You clicked me!')}
// the lambda function allows us to avoid calling the function immediately during rendering

}
```

- Event handler functions:
    - Are usually defined inside your components.
    - Have names that start with handle, followed by the name of the event.

- Often you’ll want the parent component to specify a child’s event handler


### Creating Your Own Components with Event Handlers
- Built-in components like <button> and <div> only support browser event names like onClick

- If you create your own components, you can give their event handler props any names that you like.
    - event handler props should start with "on" like "onClick"

### Event Propagation
- Event handlers will also catch events from any children your component might have. 
    - We say that an event “bubbles” or “propagates” up the tree: it starts with where the event happened, and then goes up the tree.

```jsx
export default function Toolbar() {
  return (
    <div className="Toolbar" onClick={() => {
      alert('You clicked on the toolbar!');
    }}>
      <button onClick={() => alert('Playing!')}>
        Play Movie
      </button>
      <button onClick={() => alert('Uploading!')}>
        Upload Image
      </button>
    </div>
  );
}
```
- If you click on either button, its onClick will run first, followed by the parent <div>’s onClick. 
    - So two messages will appear.
    - If you click the toolbar itself, only the parent <div>’s onClick will run.

- All events propagate in React except onScroll, which only works on the JSX tag you attach it to.

- Event handlers receive an event object as their only argument
    - usually called e, which stands for “event”.
    - If you want to prevent an event from reaching parent components, you need to call e.stopPropagation()

```jsx
function Button({ onClick, children }) {
  return (
    <button onClick={e => {
        // stopPropagation is called before onClick to prevent the event from bubbling up
      e.stopPropagation();
      onClick();
    }}>
      {children}
    </button>
  );
}

export default function Toolbar() {
  return (
    <div className="Toolbar" onClick={() => {
      alert('You clicked on the toolbar!');
    }}>
      <Button onClick={() => alert('Playing!')}>
        Play Movie
      </Button>
      <Button onClick={() => alert('Uploading!')}>
        Upload Image
      </Button>
    </div>
  );
}
```

- In rare cases, you might need to catch all events on child elements, even if they stopped propagation. 
    - For example, maybe you want to log every click to analytics, regardless of the propagation logic. 
    - You can do this by adding Capture at the end of the event name:
```jsx
<div onClickCapture={() => { /* this runs first */ }}>
  <button onClick={e => e.stopPropagation()} />
  <button onClick={e => e.stopPropagation()} />
</div>
```

- Alternative to propagation: pass event handlers down as props to children that need them.
```jsx
// It lets the child component handle the event, while also letting the parent component specify some additional behavior
// benefit of this pattern is that you can clearly follow the whole chain of code that executes as a result of some event.
function Button({ onClick, children }) {
  return (
    <button onClick={e => {
      e.stopPropagation();
      onClick();
    }}>
      {children}
    </button>
  );
}
```

### Preventing Default Behavior
- Some browser events have default behavior associated with them
    - For example, clicking on a link navigates to a new page, and submitting a form reloads the page.
    - This behavior is often undesirable in React applications, 
    - since React apps usually handle navigation and form submission in JavaScript instead of letting the browser do it.
    - You can call e.preventDefault() on the event object to stop this from happening:
```jsx
export default function Signup() {
  return (
    <form onSubmit={e => {
      e.preventDefault();
      alert('Submitting!');
    }}>
      <input />
      <button>Send</button>
    </form>
  );
}
```

## State: A Component's Memory
- Rendering: 
    - Local variables don’t persist between renders. When React renders this component a second time, it renders it from scratch—it doesn’t consider any changes to the local variables.
    - Changes to local variables won’t trigger renders. React doesn’t realize it needs to render the component again with the new data.

- To update a component with new data:
    - Retain the data between renders.
    - Trigger React to render the component with new data (re-rendering).

- this is what useState provides.
    - A state variable to retain the data between renders.
    - A state setter function to update the variable and trigger React to render the component again.

- Hook: any function starting with “use”
    - special functions that are only available while React is rendering
    - can only be called at the top level of your components or your own Hooks
    - You can’t call Hooks inside conditions, loops, or other nested functions
    - Hooks are functions, but it’s helpful to think of them as unconditional declarations about your component’s needs
        - similar to how you “import” modules at the top of your file.

```jsx
import { useState } from 'react';
export default function Counter() {
  // Declare a state variable named "count", initially set to 0
  // useState returns an array with two items:
  // 1. The current value of the state variable (count)
  // 2. A function that lets you update it (setCount)
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```

- Every time your component renders, useState gives you an array containing two values:
    - The state variable (count) with the value you stored.
    - The state setter function (setCount) which can update the state variable and trigger React to render the component again.

- How?
    1. Your component renders the first time. Because you passed 0 to useState as the initial value for count, it will return [0, setCount]. React remembers 0 is the latest state value.
    2. You update the state. When a user clicks the button, it calls setCount(count + 1). count is 0, so it’s setCount(1). This tells React to remember count is 1 now and triggers another render.
    3. Your component’s second render. React still sees useState(0), but because React remembers that you set count to 1, it returns [1, setCount] instead.

### Component with Multiple State Variables
- You can have as many state variables as you want in a single component of any type.
- It is good as long as each state variable is independent from the others.
- if you find that you often change two state variables together, it might be easier to combine them into one. 
    - For example, if you have a form with many fields, it’s more convenient to have a single state variable that holds an object than state variable per field.

```jsx
import { useState } from 'react';
import { sculptureList } from './data.js';

export default function Gallery() {
  const [index, setIndex] = useState(0);
  const [showMore, setShowMore] = useState(false);

  function handleNextClick() {
    setIndex(index + 1);
  }

  function handleMoreClick() {
    setShowMore(!showMore);
  }

  let sculpture = sculptureList[index];
  return (
    <>
      <button onClick={handleNextClick}>
        Next
      </button>
      <h2>
        <i>{sculpture.name} </i> 
        by {sculpture.artist}
      </h2>
      <h3>  
        ({index + 1} of {sculptureList.length})
      </h3>
      <button onClick={handleMoreClick}>
        {showMore ? 'Hide' : 'Show'} details
      </button>
      {showMore && <p>{sculpture.description}</p>}
      <img 
        src={sculpture.url} 
        alt={sculpture.alt}
      />
    </>
  );
}
```

### How useState Works
- There is no “identifier” that is passed to useState
- Hooks rely on a stable call order on every render of the same component
    - call order (stack) is the same on every render
    - [linter plugin](https://www.npmjs.com/package/eslint-plugin-react-hooks) catches most mistakes.
- Internally, React holds an array of state pairs for every component
    - maintains the current pair index, which is set to 0 before rendering
    - Each time you call useState, React gives you the next state pair and increments the index
    - example given on site

### State is isolated and private
- State is local to a component instance
    - if you render the same component twice, each copy will have completely isolated state!
    - lets you add state to any component or remove it without impacting the rest of the components.
  
- Example:
    - Each Gallery component has its own independent state
```jsx
// App.js
import Gallery from './Gallery.js';

export default function Page() {
  return (
    <div className="Page">
      <Gallery />
      <Gallery />
    </div>
  );
}

// Gallery.js
import { useState } from 'react';
import { sculptureList } from './data.js';

export default function Gallery() {
  const [index, setIndex] = useState(0);
  const [showMore, setShowMore] = useState(false);

  function handleNextClick() {
    setIndex(index + 1);
  }

  function handleMoreClick() {
    setShowMore(!showMore);
  }

  let sculpture = sculptureList[index];
  return (
    <section>
      <button onClick={handleNextClick}>
        Next
      </button>
      <h2>
        <i>{sculpture.name} </i> 
        by {sculpture.artist}
      </h2>
      <h3>  
        ({index + 1} of {sculptureList.length})
      </h3>
      <button onClick={handleMoreClick}>
        {showMore ? 'Hide' : 'Show'} details
      </button>
      {showMore && <p>{sculpture.description}</p>}
      <img 
        src={sculpture.url} 
        alt={sculpture.alt}
      />
    </section>
  );
}
```

- What if you wanted both galleries to keep their states in sync?
    - remove state from child components and add it to their closest shared parent

- Example of a Form with React State
```jsx
import { useState } from 'react';

export default function Form() {
  const [firstName, setFirstName] = useState("");
  const [lastName, setLastName] = useState("");

  function handleFirstNameChange(e) {
    setFirstName(e.target.value);
  }

  function handleLastNameChange(e) {
    setLastName(e.target.value);
  }

  function handleReset() {
    setFirstName("");
    setLastName("");
  }

  return (
    <form onSubmit={e => e.preventDefault()}>
      <input
        placeholder="First name"
        value={firstName}
        onChange={handleFirstNameChange}
      />
      <input
        placeholder="Last name"
        value={lastName}
        onChange={handleLastNameChange}
      />
      <h1>Hi, {firstName} {lastName}</h1>
      <button onClick={handleReset}>Reset</button>
    </form>
  );
}
```


## Render and Commit
- Before your components are displayed on screen, they must be rendered

- React (waiter) has 3 steps to serve your components (guest’s order):
  1. Triggering a render (delivering the guest’s order to the kitchen)
  2. Rendering the component (preparing the order in the kitchen)
  3. Committing to the DOM (placing the order on the table)

### Trigger
- 2 reasons to trigger a render:
  1. It’s the component’s initial render.
  2. The component’s (or one of its ancestors’) state has been updated.
    -  Updating your component’s state automatically queues a render

### Render
- “Rendering” is React calling your components.
  - On initial render, React will call the root component.
  - For subsequent renders, React will call the function component whose state update triggered the render.

- This process is recursive
    - Starts with the parent component, which calls its child components, which call their own children, and so on.

- During the initial render, React will create the DOM nodes (`<h1>`, `<p>`, etc.) for each component and insert them into the DOM.
- During a re-render, React will calculate which of their properties, if any, have changed since the previous render. 
    - It won’t do anything with that information until the next step, the commit phase.

- Rendering is where performance optimizations can happen.
    - depth of component that needs to be re-rendered (shallow vs deep updates)
    - number of components that need to be re-rendered (few vs many updates)
    - complexity of the components being re-rendered (simple vs complex updates)
    - frequency of renders (infrequent vs frequent updates)

### Commit
- Initial Render : React will use the appendChild() DOM API to put all the DOM nodes it has created on screen.
- Re-renders : React will apply the minimal necessary operations (calculated while rendering!) to make the DOM match the latest rendering output.


## State as a Snapshot
- Setting state triggers re-renders 

- When you trigger state change:
    1. The onSubmit event handler executes.
    2. setIsSent(true) sets isSent to true and queues a new render.
    3. React re-renders the component according to the new isSent value.

- “Rendering” means that React is calling your component, which is a function.

- "Snapshot" : The JSX you return from that function is like a snapshot of the UI in time.
    - Its props, event handlers, and local variables were all calculated using its state at the time of the render.
    - snapshot is interactive : React updates the screen to match this snapshot and connects the event handlers.

- Snapshot re-render:
    1. React calls your function again.
    2. Your function returns a new JSX snapshot.
    3. React then updates the screen to match the snapshot your function returned.

```jsx
<button onClick={() => {
  setNumber(number + 1);
  setNumber(number + 1);
  setNumber(number + 1);
  alert(number); 
  setTimeout(() => {
    alert(number);
  }, 3000);
}}>+3</button>
```
- the snapshot changes all `number` states to 0 before the code runs. 
- visualized:
```jsx
<button onClick={() => {
  // number is 0 in this snapshot, so anywhere we use number, it is 0
  // this is what is meant by "state as a snapshot"
  // this is also how it would work with asynchronous code as well
  setNumber(0 + 1); // number becomes 1
  setNumber(0 + 1); // number stays 1
  setNumber(0 + 1); // number stays 1
  alert(0); // number is still 0 in this snapshot
  setTimeout(() => {
  alert(0);
}, 3000); 
// setNumber doesnt update number immediately, it updates on the next render
// 
}}>+3</button>
```

## Queueing a Series of State Updates
- Like mentioned above, state only updates on the next render ("batching")
    - React waits until all code in the event handlers has run before processing your state updates
    - Pro: makes your React app run much faster
    - Pro: avoids dealing with confusing “half-finished” renders where only some of the variables have been updated.
- React does not batch across multiple intentional events like clicks
    - Example: if the first button click disables a form, the second click would not submit it again.
- What if you want to update the state without re-rendering?
    - pass a function that calculates the next state based on the previous one in the queue
```jsx
import { useState } from 'react';

export default function Counter() {
  const [number, setNumber] = useState(0);

  return (
    <>
      <h1>{number}</h1>
      <button onClick={() => {
        setNumber(n => n + 1); // number = 0 => 1
        setNumber(n => n + 1); // number = 1 => 2
        setNumber(n => n + 1); // number = 2 => 3
        alert(number); // number is still 0 in this snapshot
      }}>+3</button>
    </>
  )
}
```
- `n => n + 1` is an "updater function" when passed to a setter
  1. React **queues** this function to be processed after all the other code in the event handler has run.
  2. During the next render, React goes through the queue and gives you the final updated state.

```jsx
<button onClick={() => {
  setNumber(number + 5); // 0 + 5 = 5
  setNumber(n => n + 1); // 5 + 1 = 6 -> remember this is queued to run after all the code in this event handler has run
}}>

<button onClick={() => {
  // each of these are added to the queue and processed in order during the next render
  setNumber(number + 5); // 0 + 5 = 5
  setNumber(n => n + 1); // 5 + 1 = 6
  setNumber(42); // 42
}}>
```

```jsx
import { useState } from 'react';

export default function RequestTracker() {
  const [pending, setPending] = useState(0);
  const [completed, setCompleted] = useState(0);

// you can "queue" buys that will visually add to pending immediately 
// 3 seconds after each individual buy, pending is decremented and completed is incremented
  async function handleClick() {
    setPending(pending => pending + 1);
    await delay(3000);
    setPending(pending => pending - 1);
    setCompleted(completed => completed + 1);
  }

  return (
    <>
      <h3>
        Pending: {pending}
      </h3>
      <h3>
        Completed: {completed}
      </h3>
      <button onClick={handleClick}>
        Buy     
      </button>
    </>
  );
}

function delay(ms) {
  return new Promise(resolve => {
    setTimeout(resolve, ms);
  });
}
```

- Visualizing the queue processing:
```jsx
function queueExample(baseState, queue) {
  let finalState = baseState;

  // Process each update in the array queue 
  for (let update of queue) {
    // typeof : allows us to check if update is a function or a value
    if (typeof update === 'function') {
      // update : we just checked if it is a function,
      // since it is, we use it as a function to calculate the next state
      finalState = update(finalState);
    } else {
      // update can only be a value here
      finalState = update;
    }
  }
  return finalState;
}
```


## Updating Objects in State
- State can hold any kind of JavaScript value, including objects

- shouldn’t change objects that you hold in the React state directly
    - Instead:
        - create a new object or copy the existing one with desired changes
        - use the setter to replace the old object with the new one

- cannot change (mutate) primitive values (strings, numbers, booleans)
    - when you call the setter, you are replacing the pointer to the old value with a pointer to a new value

- you can change (mutate) objects and arrays, but you shouldn’t
    - React won’t know that you changed something, so it won’t re-render your component
    - It is best to treat objects and arrays as immutable
    - Treate state as if it were read-only

```jsx
// Do not:
const [position, setPosition] = useState({ x: 0, y: 0 });
position.x = e.clientX;
position.y = e.clientY;

// Do this instead:
const nextPosition = {};
nextPosition.x = e.clientX;
nextPosition.y = e.clientY;
setPosition(nextPosition);

// Or, more concisely:
setPosition({ x: e.clientX, y: e.clientY });
```

- Often you want to update only one property of an object in state
    - use the spread operator (...) to copy the existing properties into a new object, and then specify the properties you want to change
    - NOTE: the (...) spread operator only does a shallow copy (one level deep) of the object

```jsx
// Do Not:
const [person, setPerson] = useState({ name: 'Taylor', age: 25 });
person.age = e.target.value;

// Do this instead:
setPerson({
  ...person,
  age: e.target.value
});

// Or, if you prefer Object.assign:
setPerson({
  name: person.name, // copy existing name
  age: e.target.value
})
```

```jsx
import { useState } from 'react';

export default function Form() {
  const [person, setPerson] = useState({
    firstName: 'Barbara',
    lastName: 'Hepworth',
    email: 'bhepworth@sculpture.com'
  });

  function handleFirstNameChange(e) {
    setPerson({
      ...person,
      firstName: e.target.value
    });
  }

  function handleLastNameChange(e) {
    setPerson({
      ...person,
      lastName: e.target.value
    });
  }

  function handleEmailChange(e) {
    setPerson({
      ...person,
      email: e.target.value
    });
  }

  return (
    <>
      <label>
        First name:
        <input
          value={person.firstName}
          onChange={handleFirstNameChange}
        />
      </label>
      <label>
        Last name:
        <input
          value={person.lastName}
          onChange={handleLastNameChange}
        />
      </label>
      <label>
        Email:
        <input
          value={person.email}
          onChange={handleEmailChange}
        />
      </label>
      <p>
        {person.firstName}{' '}
        {person.lastName}{' '}
        ({person.email})
      </p>
    </>
  );
}
``` 

- Better : use dynamic property names 
    - Only 1 event handler function instead of 3 (on long forms this is a big win)
```jsx 
import { useState } from 'react';

export default function Form() {
  const [person, setPerson] = useState({
    firstName: 'Barbara',
    lastName: 'Hepworth',
    email: 'bhepworth@sculpture.com'
  });

  function handleChange(e) {
    setPerson({
      ...person,
      // name is property name of the input element that triggered the event
      [e.target.name]: e.target.value
    });
  }

  return (
    <>
      <label>
        Score: <b>{person.score}</b>
        {' '}
        <button onClick={() => {
          setPerson({
            ...person,
            score: (person.score || 0) + 1
          });
        }}>+1</button>
      </label>

      <label>
        First name:
        <input
          name="firstName"
          value={person.firstName}
          onChange={handleChange}
        />
      </label>
      <label>
        Last name:
        <input
          name="lastName"
          value={person.lastName}
          onChange={handleChange}
        />
      </label>
      <label>
        Email:
        <input
          name="email"
          value={person.email}
          onChange={handleChange}
        />
      </label>
      <p>
        {person.firstName}{' '}
        {person.lastName}{' '}
        ({person.email})
      </p>
    </>
  );
}
```

- Nested Objects
    - “nesting” is an inaccurate way to think about how objects behave
    - When the code executes, there is no such thing as a “nested” object. You are really looking at two different objects
- IF deeply nested - consider flattening the object structure
    - IF not, Use a library like Immer.js for easier immutable updates
        - Run npm install use-immer to add Immer as a dependency
        - Then replace import { useState } from 'react' with import { useImmer } from 'use-immer'
    - Immer is just nice in general for keeping update handlers concise

```jsx
let obj1 = {
  title: 'Blue Nana',
  city: 'Hamburg',
  image: 'https://i.imgur.com/Sd1AgUOm.jpg',
};

let obj2 = {
  name: 'Niki de Saint Phalle',
  artwork: obj1 // reference to obj1
};
```

```jsx
import { useState } from 'react';

export default function Form() {
  const [person, setPerson] = useState({
    name: 'Niki de Saint Phalle',
    artwork: {
      title: 'Blue Nana',
      city: 'Hamburg',
      image: 'https://i.imgur.com/Sd1AgUOm.jpg',
    }
  });

  function handleNameChange(e) {
    setPerson({
      ...person,
      name: e.target.value
    });
  }

  function handleTitleChange(e) {
    setPerson({
      ...person,
      artwork: {
        ...person.artwork,
        title: e.target.value
      }
    });
  }

  function handleCityChange(e) {
    setPerson({
      ...person,
      artwork: {
        ...person.artwork,
        city: e.target.value
      }
    });
  }

  function handleImageChange(e) {
    setPerson({
      ...person,
      artwork: {
        ...person.artwork,
        image: e.target.value
      }
    });
  }

  return (
    <>
      <label>
        Name:
        <input
          value={person.name}
          onChange={handleNameChange}
        />
      </label>
      <label>
        Title:
        <input
          value={person.artwork.title}
          onChange={handleTitleChange}
        />
      </label>
      <label>
        City:
        <input
          value={person.artwork.city}
          onChange={handleCityChange}
        />
      </label>
      <label>
        Image:
        <input
          value={person.artwork.image}
          onChange={handleImageChange}
        />
      </label>
      <p>
        <i>{person.artwork.title}</i>
        {' by '}
        {person.name}
        <br />
        (located in {person.artwork.city})
      </p>
      <img 
        src={person.artwork.image} 
        alt={person.artwork.title}
      />
    </>
  );
}
```

- Challenge: Notice we create new objects when using the setters
    - If we try and mutate the existing objects, you get weird bugs of components rendering incorrectly or not at all
```jsx
import { useState } from 'react';
import Background from './Background.js';
import Box from './Box.js';

const initialPosition = {
  x: 0,
  y: 0
};

export default function Canvas() {
  const [shape, setShape] = useState({
    color: 'orange',
    position: initialPosition
  });

  function handleMove(dx, dy) {
    setShape({
      ...shape,
      position: {
        x: shape.position.x + dx,
        y: shape.position.y + dy,
      }
    });
  }

  function handleColorChange(e) {
    setShape({
      ...shape,
      color: e.target.value
    });
  }

  return (
    <>
      <select
        value={shape.color}
        onChange={handleColorChange}
      >
        <option value="orange">orange</option>
        <option value="lightpink">lightpink</option>
        <option value="aliceblue">aliceblue</option>
      </select>
      <Background
        position={initialPosition}
      />
      <Box
        color={shape.color}
        position={shape.position}
        onMove={handleMove}
      >
        Drag me!
      </Box>
    </>
  );
}
```

- This time use Immer
```jsx
import { useImmer } from 'use-immer';
import Background from './Background.js';
import Box from './Box.js';

const initialPosition = {
  x: 0,
  y: 0
};

export default function Canvas() {
  const [shape, updateShape] = useImmer({
    color: 'orange',
    position: initialPosition
  });

  function handleMove(dx, dy) {
    updateShape(draft => {
      draft.position.x += dx;
      draft.position.y += dy;
    });
  }

  function handleColorChange(e) {
    updateShape(draft => {
      draft.color = e.target.value;
    });
  }

  return (
    <>
      <select
        value={shape.color}
        onChange={handleColorChange}
      >
        <option value="orange">orange</option>
        <option value="lightpink">lightpink</option>
        <option value="aliceblue">aliceblue</option>
      </select>
      <Background
        position={initialPosition}
      />
      <Box
        color={shape.color}
        position={shape.position}
        onMove={handleMove}
      >
        Drag me!
      </Box>
    </>
  );
}

// Box.js
import { useState } from 'react';

export default function Box({
  children,
  color,
  position,
  onMove
}) {
  const [
    lastCoordinates,
    setLastCoordinates
  ] = useState(null);

  function handlePointerDown(e) {
    e.target.setPointerCapture(e.pointerId);
    setLastCoordinates({
      x: e.clientX,
      y: e.clientY,
    });
  }

  function handlePointerMove(e) {
    if (lastCoordinates) {
      setLastCoordinates({
        x: e.clientX,
        y: e.clientY,
      });
      const dx = e.clientX - lastCoordinates.x;
      const dy = e.clientY - lastCoordinates.y;
      onMove(dx, dy);
    }
  }

  function handlePointerUp(e) {
    setLastCoordinates(null);
  }

  return (
    <div
      onPointerDown={handlePointerDown}
      onPointerMove={handlePointerMove}
      onPointerUp={handlePointerUp}
      style={{
        width: 100,
        height: 100,
        cursor: 'grab',
        backgroundColor: color,
        position: 'absolute',
        border: '1px solid black',
        display: 'flex',
        justifyContent: 'center',
        alignItems: 'center',
        transform: `translate(
          ${position.x}px,
          ${position.y}px
        )`,
      }}
    >{children}</div>
  );
}

// Background.js
export default function Background({
  position
}) {
  return (
    <div style={{
      position: 'absolute',
      transform: `translate(
        ${position.x}px,
        ${position.y}px
      )`,
      width: 250,
      height: 250,
      backgroundColor: 'rgba(200, 200, 0, 0.2)',
    }} />
  );
};
```


## Updating Arrays in State
- Arrays are mutable in JavaScript, but you should treat them as immutable when you store them in state
  - you need to create a new one (or make a copy of an existing one), and then set state to use the new array

- Do's vs Don'ts
![DoVsNot](image.png)
- Alternatively, you can use Immer which lets you use methods from both columns.

- Unfortunately, slice and splice are named similarly but are very different:
    - slice lets you copy an array or a part of it.
    - splice mutates the array (to insert or delete items).

```jsx
import { useState } from 'react';

let nextId = 0;

export default function List() {
  const [name, setName] = useState('');
  const [artists, setArtists] = useState([]);

  function handleAddArtist() {
    setArtists([
      // this adds a new object to the start of the array
      { id: nextId++, name: name },
      ...artists,
      // this adds a new object to the end of the array
      { id: nextId++, name: name }
    ]);
  }

  function handleRemoveArtist(id) {
    // creates a new array without the artist with the given id
    setArtists(artists.filter(artist => artist.id !== id));
  }

  function handleClearArtists() {
    setArtists([]);
  }

  function handleSortArtists() {
    // creates a new array with the items sorted by name
    setArtists([
      ...artists].sort((a, b) => a.name.localeCompare(b.name))
    );
  }

  function handleReverseArtists() {
    // creates a new array with the items in reverse order
    setArtists([
      ...artists].reverse()
    );
  }

  function handleUpdateArtist(id, newName) {
    setArtists(artists.map(artist => {
      if (artist.id === id) {
        return { ...artist, name: newName };
      } else {
        return artist;
      }
    }));
  }

  function handleReplaceArtist(id, newName) {
    const index = artists.findIndex(artist => artist.id === id);
    if (index !== -1) {
      setArtists([
        ...artists.slice(0, index),
        { ...artists[index], name: newName },
        ...artists.slice(index + 1)
      ]);
    }
  }

  // inserts a new artist before the artist with the given id
  function handleInsertArtistBefore(id, newName) {
    const index = artists.findIndex(artist => artist.id === id);
    if (index !== -1) {
      setArtists([
        ...artists.slice(0, index),
        { id: nextId++, name: newName },
        ...artists.slice(index)
      ]);
    }
  }

  return (
    <>
      <h1>Inspiring sculptors:</h1>
      <input
        value={name}
        onChange={e => setName(e.target.value)}
      />
      <button onClick={() => {
        
      }}>Add</button>
      <ul>
        {artists.map(artist => (
          <li key={artist.id}>{artist.name}</li>
        ))}
      </ul>
    </>
  );
}
```

- remember `...` only does a shallow copy of the array
- also do not mutate the new array after copying it
    - it is a just a new pointer to the same array in memory
    - mutating it would be like mutating the original array
- you should only ever mutate something not in state.
    - You are adding a new artist to the array, not changing an existing one. you can mutate the new artist before adding it to the array


### Updating Arrays with Immer
- can use "mutating" methods like push, splice, sort, reverse, etc.
- helps with deeply nested objects/arrays
```jsx
import { useState } from 'react';
import { useImmer } from 'use-immer';

let nextId = 3;
const initialList = [
  { id: 0, title: 'Big Bellies', seen: false },
  { id: 1, title: 'Lunar Landscape', seen: false },
  { id: 2, title: 'Terracotta Army', seen: true },
];

export default function BucketList() {
  const [myList, updateMyList] = useImmer(
    initialList
  );
  const [yourList, updateYourList] = useImmer(
    initialList
  );

  // toggle seen property of artwork with given id
  function handleToggleMyList(id, nextSeen) {
    updateMyList(draft => {
      const artwork = draft.find(a =>
        a.id === id
      );
      artwork.seen = nextSeen;
    });
  }

  // toggle seen property of artwork with given id
  function handleToggleYourList(artworkId, nextSeen) {
    updateYourList(draft => {
      const artwork = draft.find(a =>
        a.id === artworkId
      );
      artwork.seen = nextSeen;
    });
  }

  return (
    <>
      <h1>Art Bucket List</h1>
      <h2>My list of art to see:</h2>
      <ItemList
        artworks={myList}
        onToggle={handleToggleMyList} />
      <h2>Your list of art to see:</h2>
      <ItemList
        artworks={yourList}
        onToggle={handleToggleYourList} />
    </>
  );
}

function ItemList({ artworks, onToggle }) {
  return (
    <ul>
      {artworks.map(artwork => (
        <li key={artwork.id}>
          <label>
            <input
              type="checkbox"
              checked={artwork.seen}
              onChange={e => {
                onToggle(
                  artwork.id,
                  e.target.checked
                );
              }}
            />
            {artwork.title}
          </label>
        </li>
      ))}
    </ul>
  );
}
```
