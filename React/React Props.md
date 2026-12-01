	# React Props

Props are read-only inputs passed from a parent to a child component.

## 1. Basic Props

```jsx
function Card(props) {
  console.log(props); // { name: "Beyonce" }
  console.log(props.name); // Beyonce
  return <h2>{props.name}</h2>;
}

function App() {
  return <Card name="Beyonce" />;
}
```

Output in JS console:

```js
{
    "name": "Beyonce"
}
Beyonce
```

## 2. Passing Objects as Props

```jsx
const contactList = [
  {
    name: 'Beyonce',
    number: '+123 456 789',
    email: 'b@beyonce.com',
    imageSrc:
      'https://blackhistorywall.files.wordpress.com/2010/02/picture-device-independent-bitmap-119.jpg',
    imageAlt: 'avatar_img',
  },
];

function Card(props) {
  return <h2>{props.contact.name}</h2>;
}

function App() {
  return <Card contact={contactList[0]} />;
}
```

## 3. Destructuring Props

```jsx
function Card({ name }) {
  return <h2>{name}</h2>;
}

// For objects:
function Card({ contact }) {
  return <h2>{contact.name}</h2>;
}
```

> Pitfall: props are read-only. Never do `props.name = "X"` inside the child. Derive new values instead: `const displayName = props.name.toUpperCase()`.

#### 4. TS PROPS

```tsx
import { useState } from 'react';
import UserSearch from './components/UserSearch';

function App() {
    const [username, setUsername] = useState('');
    function handleOnChange(event: React.ChangeEvent<HTMLInputElement>) : void{
		// Code
    }
    return (
        <div>
            <UserSearch name={username} onChange={handleOnChange} />
        </div>
    );
}
export default App;

// UserSearch.tsx Consumer of Prop

import { memo } from "react";
interface UserSearchProps {
    name: string
    onChange: (event: React.ChangeEvent<HTMLInputElement>) => void
}
function UserSearch(props: UserSearchProps){
    return
        <div>
            <input
                onChange={props.onChange}
                type="text"
                placeholder="Enter user name"
                value={props.name}
            />
        </div>
}
export default memo(UserSearch);

```