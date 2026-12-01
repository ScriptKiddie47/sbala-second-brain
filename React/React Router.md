1. BE VERY CAREFUL OF EACH SLASH
2. Source : https://www.youtube.com/watch?v=oTIJunBa6MA&t=99s
3. Framework mode is the modern way. RR is messed up. So many broken changes with new updates.
4. Framework mode is horrible. Sticking to Data Mode.
5. Add Dependency - `npm i react-router
6. Lets now look at some simple routing - Project structure

```ps
├── src
│   ├── assets
│   ├── main.tsx
│   └── pages
│       ├── HomePage.tsx
│       ├── NotFoundPage.tsx
│       └── ProfilesPage.tsx
```

1. Inside `main.tsx`

```tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { createBrowserRouter, RouterProvider } from "react-router";
import ProfilesPage from "./pages/ProfilesPage.tsx";
import NotFoundPage from "./pages/NotFoundPage.tsx";
import Homepage from "./pages/HomePage.tsx";

const router = createBrowserRouter([
  {
    path: "/",
    element: <Homepage />,
    errorElement: <NotFoundPage />,
  },
  {
    path: "/profiles",
    element: <ProfilesPage />,
  },
]);

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <RouterProvider router={router} />
  </StrictMode>,
);

/*
  RouterProvider -> Build using React Context API
*/

```

1. Pages - HomePage,NotFoundPage,ProfilesPage

```tsx
function Homepage() {
  return (
    <>
      <h1>Hello from Homepage</h1>
    </>
  );
}
export default Homepage;

import { Link } from "react-router";
export default function NotFoundPage() {
  return (
    <div>
      <h1>404 Not Found</h1>
      <Link to="/">Home From Link Component</Link>
      {/* Client Side Routing - No refresh */}
      <br />
      <a href="/">Home From Anchor Tag</a>
      {/* Does a whole page refresh Not Recommended */}
    </div>
  );
}

function ProfilesPage() {
  return (
    <>
      <h1>Hello from ProfilePage</h1>
    </>
  );
}
export default ProfilesPage;
```

#### useParams and Dynamic Paths

1. Define the path

```tsx
const router = createBrowserRouter([
  {
    path: "/profiles",
    element: <ProfilesPage />,
  },
  {
    path: "/profiles/:profileId", // Note this which we can later use - profileId
    element: <ProfilePage />,
  },
]);
createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <RouterProvider router={router} />
  </StrictMode>,
);
```

1. `ProfilesPage.tx` -> Notice the usage of 's'

```tsx
function ProfilesPage() {
  const profiles = [1, 2, 3, 4, 5];
  return (
    <div>
      {profiles.map((profile) => {
        return (
          <Link key={profile} to={`/profiles/${profile}`}>
            <br />
            Profile {profile}
          </Link>
        );
      })}
    </div>
  );
}
export default ProfilesPage;
```

1. `ProfilePage.tsx `

```tsx
import { useParams } from "react-router";
function ProfilePage() {
  const params = useParams<{ profileId: string }>();
  console.log(params);
  return (
    <>
      <h1>Hello from ProfilePage {params.profileId}</h1>
      {/* We observe the above output as `Hello from ProfilePage 1` */}
    </>
  );
}
export default ProfilePage;
```

#### Child Route - Best used to retain context of parent route

1. Outlet - Tells react where child components needs to be rendered. Without this child components won't be rendered.

```tsx
const router = createBrowserRouter([
  {
    path: "/",
    element: <Homepage />,
    errorElement: <NotFoundPage />,
  },
  {
    path: "/profiles",
    element: <ProfilesPage />,
    children: [
      {
        path: "/profiles/:profileId",
        element: <ProfilePage />,
      },
    ],
  },
]);
createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <RouterProvider router={router} />
  </StrictMode>,
);
```

1. `ProfilesPage.tsx` - We must define the outlet

```tsx
import { Link, Outlet } from "react-router";

function ProfilesPage() {
  const profiles = [1, 2, 3, 4, 5];
  return (
    <div>
      <div>
        {profiles.map((profile) => {
          return (
            <Link key={profile} to={`/profiles/${profile}`}>
              <br />
              Profile {profile}
            </Link>
          );
        })}
      </div>
      <Outlet /> {/* This is where <ProfilePage> component will be rendered. Simple */}
    </div>
  );
}
export default ProfilesPage;
```

#### NavLink

1.  Highlights Links using NavLink - Drop in replacement for Links

```tsx
function ProfilesPage() {
  const profiles = [1, 2, 3, 4, 5];
  return (
    <div>
      <div>
        {profiles.map((profile) => {
          return (
            <NavLink
              key={profile}
              to={`/profiles/${profile}`}
              className={({ isActive }) => (isActive ? "active" : undefined)}
            >
              <br />
              Profile {profile}
            </NavLink>
          );
        })}
      </div>
      <Outlet />
    </div>
  );
}
```

1. CSS

```css
a {
  color: red;
}
a.active {
  color: violet;
}
```