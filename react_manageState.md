# Managing State
- [Tutorial](https://react.dev/learn/managing-state)

- learn how to structure your state well
    - increased app size --> redundant or duplicated state --> bugs

- Don't write commands like “disable the button”, “enable the button”, “show the success message”, etc.
    - Instead : describe the UI you want to see for the different visual states of your component (“initial state”, “typing state”, “success state”), and then trigger the state changes in response to user input

```jsx
// No

import { useState } from 'react';

export default function Form() {
  const [answer, setAnswer] = useState('');
  const [error, setError] = useState(null);
  const [status, setStatus] = useState('typing');

  if (status === 'success') {
    return <h1>That's right!</h1>
  }

  async function handleSubmit(e) {
    e.preventDefault();
    setStatus('submitting');
    try {
      await submitForm(answer);
      setStatus('success');
    } catch (err) {
      setStatus('typing');
      setError(err);
    }
  }

  function handleTextareaChange(e) {
    setAnswer(e.target.value);
  }

  return (
    <>
      <h2>City quiz</h2>
      <p>
        In which city is there a billboard that turns air into drinkable water?
      </p>
      <form onSubmit={handleSubmit}>
        <textarea
          value={answer}
          onChange={handleTextareaChange}
          disabled={status === 'submitting'}
        />
        <br />
        <button disabled={
          answer.length === 0 ||
          status === 'submitting'
        }>
          Submit
        </button>
        {error !== null &&
          <p className="Error">
            {error.message}
          </p>
        }
      </form>
    </>
  );
}

function submitForm(answer) {
  // Pretend it's hitting the network.
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      let shouldError = answer.toLowerCase() !== 'lima'
      if (shouldError) {
        reject(new Error('Good guess but a wrong answer. Try again!'));
      } else {
        resolve();
      }
    }, 1500);
  });
}
```

## Reacting to Input with State
- Imperative vs Declarative
    - Imperative : step-by-step instructions on how to achieve a certain goal
    - Declarative : describe the desired outcome, and let the system figure out how to achieve it

- React components should be declarative
    - describe the UI you want to see for the different visual states of your component (“initial state”, “typing state”, “success state”), and then trigger the state changes in response to user input

- Imperative JavaScript:
```js
async function handleFormSubmit(e) {
  e.preventDefault();
  disable(textarea);
  disable(button);
  show(loadingMessage);
  hide(errorMessage);
  try {
    await submitForm(textarea.value);
    show(successMessage);
    hide(form);
  } catch (err) {
    show(errorMessage);
    errorMessage.textContent = err.message;
  } finally {
    hide(loadingMessage);
    enable(textarea);
    enable(button);
  }
}

function handleTextareaChange() {
  if (textarea.value.length === 0) {
    disable(button);
  } else {
    enable(button);
  }
}

function hide(el) {
  el.style.display = 'none';
}

function show(el) {
  el.style.display = '';
}

function enable(el) {
  el.disabled = false;
}

function disable(el) {
  el.disabled = true;
}

function submitForm(answer) {
  // Pretend it's hitting the network.
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (answer.toLowerCase() === 'istanbul') {
        resolve();
      } else {
        reject(new Error('Good guess but a wrong answer. Try again!'));
      }
    }, 1500);
  });
}

let form = document.getElementById('form');
let textarea = document.getElementById('textarea');
let button = document.getElementById('button');
let loadingMessage = document.getElementById('loading');
let errorMessage = document.getElementById('error');
let successMessage = document.getElementById('success');
form.onsubmit = handleFormSubmit;
textarea.oninput = handleTextareaChange;
```

### How To Think Declaratively
1. Identify your component’s different visual states
2. Determine what triggers those state changes
3. Represent the state in memory using useState
4. Remove any non-essential state variables
5. Connect the event handlers to set the state

#### Step 1: Identify Your Component’s Different Visual States
1. Empty: Form has a disabled “Submit” button.
2. Typing: Form has an enabled “Submit” button.
3. Submitting: Form is completely disabled. Spinner is shown.
4. Success: “Thank you” message is shown instead of a form.
5. Error: Same as Typing state, but with an extra error message.

- Just like a designer, you’ll want to “mock up” or create “mocks” for the different states before you add logic

- If a component has a lot of visual states, it can be convenient to show them all on one page
    - "living style guide" or "storybook"
```jsx
import Form from './Form.js';

let statuses = [
  'empty',
  'typing',
  'submitting',
  'success',
  'error',
];

export default function App() {
  return (
    <>
      {statuses.map(status => (
        <section key={status}>
          <h4>Form ({status}):</h4>
          <Form status={status} />
        </section>
      ))}
    </>
  );
}
```

#### Step 2: Determine What Triggers Those State Changes
- 2 kinds of triggers (inputs):
    1. User input (typing in the textarea, clicking the button)
        - often require event handlers
    2. Server responses (success or failure of the form submission, timeouts, image loading, etc.)
- both require state changes to be reflected in the UI

- try drawing a state diagram
    - circles : visual states
    - arrows : triggers that cause transitions between states
![diagram](image-1.png)


#### Step 3: Represent the State in Memory Using useState
- Simplicity is key: each piece of state is a “moving piece”, and you want as few “moving pieces” as possible. 
    - More complexity leads to more bugs!

- Start with the state that absolutely must be there
- Your first idea likely won’t be the best, but that’s ok—refactoring state is a part of the process!


#### Step 4: Remove Any Non-Essential State Variables
```jsx
export default function Form({
    const [isEmpty, setIsEmpty] = useState(true);
    const [isTyping, setIsTyping] = useState(false);
    const [isSubmitting, setIsSubmitting] = useState(false);
    const [isSuccess, setIsSuccess] = useState(false);
    const [isError, setIsError] = useState(false);
}) {
  if (isSuccess) {
    return <h1>That's right!</h1>
  }
  return (
    <>
      <h2>City quiz</h2>
      <p>
        In which city is there a billboard that turns air into drinkable water?
      </p>
      <form>
        <textarea disabled={
          isSubmitting
        } />
        <br />
        <button disabled={
          isEmpty ||
          isSubmitting
        }>
          Submit
        </button>
        {isError &&
          <p className="Error">
            Good guess but a wrong answer. Try again!
          </p>
        }
      </form>
      </>
  );
}
```

- Does this state cause a paradox?
    - isTyping and isSubmitting can’t both be true
    - determine all UI end visuals, which state(s) are needed to represent them, and remove any state that isn’t needed or those that overlap

- Is the same information available in another state variable already? 
    - isEmpty and isTyping can’t be true at the same time. By making them separate state variables, you risk them going out of sync and causing bugs. 
        - Remove isEmpty and instead check answer.length === 0.

- Can you get the same information from the inverse of another state variable?
    - isError is not needed because you can check error !== null instead.

- You can use "[Reducers](https://react.dev/learn/extracting-state-logic-into-a-reducer)" to unify related state variables into a single state variable

- Cleaned up state:
```jsx
import { useState } from 'react';

export default function Form() {
    // Notice we only have 3 pieces of state now instead of 5!
  const [answer, setAnswer] = useState('');
  const [error, setError] = useState(null);
  const [status, setStatus] = useState('typing'); // 'typing', 'submitting', or 'success' 

  if (status === 'success') {
    return <h1>That's right!</h1>
  }

  async function handleSubmit(e) {
    e.preventDefault();
    setStatus('submitting');
    try {
      await submitForm(answer);
      setStatus('success');
    } catch (err) {
      setStatus('typing');
      setError(err);
    }
  }

  function handleTextareaChange(e) {
    setAnswer(e.target.value);
  }

  return (
    <>
      <h2>City quiz</h2>
      <p>
        In which city is there a billboard that turns air into drinkable water?
      </p>
      <form onSubmit={handleSubmit}>
        <textarea
          value={answer}
          onChange={handleTextareaChange}
          disabled={status === 'submitting'}
        />
        <br />
        <button disabled={
          answer.length === 0 ||
          status === 'submitting'
        }>
          Submit
        </button>
        {error !== null &&
          <p className="Error">
            {error.message}
          </p>
        }
      </form>
    </>
  );
}

function submitForm(answer) {
  // Pretend it's hitting the network.
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      let shouldError = answer.toLowerCase() !== 'lima'
      if (shouldError) {
        reject(new Error('Good guess but a wrong answer. Try again!'));
      } else {
        resolve();
      }
    }, 1500);
  });
}
```

- Challenge with good ideas:
```jsx
import { useState } from 'react';
export default function Picture() {
  // background or image
  const [selected, setSelected] = useState('background');
  
  return (
    <div 
      className={'background' + (selected === 'background' ? ' background--active' : '')} 
      onClick={() => setSelected('background')}>
      <img
        className={'picture' + (selected === 'picture' ? ' picture--active' : '')}
        alt="Rainbow houses in Kampung Pelangi, Indonesia"
        src="https://i.imgur.com/5qwVYb1.jpeg"
        onClick={e => {
          // remember to stop propagation when using nested click handlers
          e.stopPropagation();
          setSelected('picture');
        }}
      />
      {if (selected === 'background') (
        <div className="overlay">
          Click to select the background
        </div>
      )}
    </div>
  );
}
```


- Challenge form:
```jsx
import { useState } from 'react';

export default function EditProfile() {
  const [isEditing, setIsEditing] = useState(false);
  const [firstName, setFirstName] = useState('Jane');
  const [lastName, setLastName] = useState('Jacobs');

  return (
    <form onSubmit={e => {
      e.preventDefault();
      setIsEditing(!isEditing);
    }}>
      <label>
        First name:{' '}
        {isEditing ? (
          <input
            value={firstName}
            onChange={e => {
              setFirstName(e.target.value)
            }}
          />
        ) : (
          <b>{firstName}</b>
        )}
      </label>
      <label>
        Last name:{' '}
        {isEditing ? (
          <input
            value={lastName}
            onChange={e => {
              setLastName(e.target.value)
            }}
          />
        ) : (
          <b>{lastName}</b>
        )}
      </label>
      <button type="submit">
        {isEditing ? 'Save' : 'Edit'} Profile
      </button>
      <p><i>Hello, {firstName} {lastName}!</i></p>
    </form>
  );
}
```

- JS version:
```js
let firstName = 'Jane';
let lastName = 'Jacobs';
let isEditing = false;

function handleFormSubmit(e) {
  e.preventDefault();
  setIsEditing(!isEditing);
}

function handleFirstNameChange(e) {
  setFirstName(e.target.value);
}

function handleLastNameChange(e) {
  setLastName(e.target.value);
}

function setFirstName(value) {
  firstName = value;
  updateDOM();
}

function setLastName(value) {
  lastName = value;
  updateDOM();
}

function setIsEditing(value) {
  isEditing = value;
  updateDOM();
}

function updateDOM() {
  if (isEditing) {
    editButton.textContent = 'Save Profile';
    hide(firstNameText);
    hide(lastNameText);
    show(firstNameInput);
    show(lastNameInput);
  } else {
    editButton.textContent = 'Edit Profile';
    hide(firstNameInput);
    hide(lastNameInput);
    show(firstNameText);
    show(lastNameText);
  }
  firstNameText.textContent = firstName;
  lastNameText.textContent = lastName;
  helloText.textContent = (
    'Hello ' +
    firstName + ' ' +
    lastName + '!'
  );
}

function hide(el) {
  el.style.display = 'none';
}

function show(el) {
  el.style.display = '';
}

let form = document.getElementById('form');
let editButton = document.getElementById('editButton');
let firstNameInput = document.getElementById('firstNameInput');
let firstNameText = document.getElementById('firstNameText');
let lastNameInput = document.getElementById('lastNameInput');
let lastNameText = document.getElementById('lastNameText');
let helloText = document.getElementById('helloText');
form.onsubmit = handleFormSubmit;
firstNameInput.oninput = handleFirstNameChange;
lastNameInput.oninput = handleLastNameChange;
updateDOM();
```


## Choosing the State Structure
- similar to normalizing a database schema
- Guiding principles to organize state:
  1. **Group related state**. If you always update two or more state variables at the same time, consider merging them into a single state variable.
  2. **Avoid contradictions in state**. When the state is structured in a way that several pieces of state may contradict and “disagree” with each other, you leave room for mistakes. Try to avoid this.
  3. **Avoid redundant state**. If you can calculate some information from the component’s props or its existing state variables during rendering, you should not put that information into that component’s state.
  4. **Avoid duplication in state**. When the same data is duplicated between multiple state variables, or within nested objects, it is difficult to keep them in sync. Reduce duplication when you can.
  5. **Avoid deeply nested state**. Deeply hierarchical state is not very convenient to update. When possible, prefer to structure state in a flat way.

### 1. Group related state:
- NOTE: If your state variable is an object, remember that you can’t update only one field in it without explicitly copying the other fields
- Don't over-optimize for this too early. Large objects can be taxing to update. 
  - Ex: React does not merge objects in state updates, it replaces them with new objects
```jsx
const [formData, setFormData] = useState({
  firstName: '',
  lastName: '',
  email: '',
});
// Wrong! This will wipe out lastName and email
// technically will not break, but is not the intended behavior
// also anything that relies on lastName or email will break
setFormData({ firstName: 'Jane' });

// Right! This copies the other fields over
// using functional update to get latest state
// "prev" can be named anything, but it is common to use "prev" or "previous" to indicate it is the previous state
setFormData(prev => ({ ...prev, firstName: 'Jane' }));
```

### 2. Avoid contradictions in state
- It is easier when state represents each visual state of the component. That will help avoid contradictions. 

```jsx
const [status, setStatus] = useState('typing'); // 'typing', 'submitting', or 'success'
// instead of
const [isTyping, setIsTyping] = useState(false);
const [isSubmitting, setIsSubmitting] = useState(false);
const [isSuccess, setIsSuccess] = useState(false);
```

### 3. Avoid redundant state
- Do not ADD props to state
  - The problem is that if the parent component passes a different value of messageColor later (for example, 'red' instead of 'blue'), the color state variable would not be updated! The state is only initialized during the first render.
  - ”Mirroring” props into state only makes sense when you want to ignore all updates for a specific prop. By convention, start the prop name with initial or default to clarify that its new values are ignored:
```jsx
function Message({ messageColor }) {
  const [color, setColor] = useState(messageColor);
  // instead of
  const color = messageColor; // derived, do not put in state  
}

// "mirroring" use initial or default
function Message({ initialMessageColor }) {
  const [color, setColor] = useState(initialMessageColor);
}
```

- Do not combine state variables that can be derived from each other
```jsx
const [firstName, setFirstName] = useState('Jane');
const [lastName, setLastName] = useState('Jacobs');
const fullName = firstName + ' ' + lastName; // derived, do not put in state
// instead of
const [fullName, setFullName] = useState('Jane Jacobs');
```

### 4. Avoid duplication in state
