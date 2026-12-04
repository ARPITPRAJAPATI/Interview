# Frontend Interview Question Bank
## JavaScript | React.js | Next.js | HTML | CSS

**Candidate Profile:** Backend Engineer  
**Preparation Goal:** Frontend interview questions confidently answer karna — without preparing like a frontend specialist.

---

# 1. JavaScript — Must Prepare

JavaScript is important because React, Next.js and Node.js all use JavaScript.

### Q1. What is JavaScript?

JavaScript is a programming language used to make websites interactive and dynamic.

For example:
- When we click a button, something happens.
- When we submit a form, data gets validated.
- When we fetch data from a server, the page gets updated.

**Real-life example:** On an e-commerce website, JavaScript handles adding products to the cart, updating quantities and calculating the total price.

### Q2. What is the difference between var, let and const?

All three are used to declare variables, but their behaviour is different.

- `var`: Function-scoped and can be redeclared.
- `let`: Block-scoped and can be reassigned.
- `const`: Block-scoped and cannot be reassigned.

**Real-life example:** If I store a user's name, I can use `const` because I don't want to reassign it. If I store a changing cart quantity, I can use `let`.

### Q3. What is the difference between == and ===?

- `==` compares values after performing type conversion.
- `===` compares both value and data type.

Example:

```javascript
5 == "5"   // true
5 === "5"  // false
```

**Real-life example:** While checking whether an API response contains a valid numeric ID, strict comparison helps avoid unexpected type conversion.

### Q4. What is hoisting in JavaScript?

Hoisting means JavaScript processes variable and function declarations before executing the code.

However, different declarations behave differently.

- `var` is hoisted and initialized with `undefined`.
- `let` and `const` are hoisted but cannot be accessed before declaration.
- Function declarations can generally be called before their definition.

**Real-life example:** If I use a variable before declaring it, the result depends on whether I used `var`, `let` or `const`.

### Q5. What is the difference between null and undefined?

- `undefined` means a variable has been declared but no value has been assigned.
- `null` means we intentionally assigned an empty value.

**Real-life example:** If a user has not provided a profile picture, the API might return `null`. If a property was never assigned, it might be `undefined`.

### Q6. What is an arrow function?

An arrow function is a shorter way to write a function in JavaScript.

```javascript
const add = (a, b) => a + b;
```

Arrow functions also handle `this` differently from regular functions. They inherit `this` from their surrounding scope.

**Real-life example:** In React, we commonly use arrow functions for click handlers and array operations.

### Q7. What is a callback function?

A callback is a function passed as an argument to another function and executed later.

```javascript
function greet(name, callback) {
    console.log("Hello " + name);
    callback();
}
```

**Real-life example:** When a user clicks a button, we pass a function that should execute after the click event.

### Q8. What is a Promise?

A Promise represents the eventual result of an asynchronous operation.

It has three states:

1. Pending
2. Fulfilled
3. Rejected

**Real-life example:** When we request a user's profile from a server, the request may succeed and return data or fail because of a network error.

### Q9. What is async/await?

`async/await` provides a cleaner way to work with Promises.

- `async` makes a function return a Promise.
- `await` pauses execution inside that async function until the Promise settles.

Example:

```javascript
async function getUsers() {
    try {
        const response = await fetch("/api/users");
        const data = await response.json();

        return data;
    } catch (error) {
        console.log(error);
    }
}
```

**Real-life example:** In a banking application, we may wait for the backend to verify a transaction before showing its final status.

### Q10. What is the difference between synchronous and asynchronous programming?

**Synchronous:** Tasks execute one after another. The next task waits for the current task to finish.

**Asynchronous:** Certain operations can be started without blocking the rest of the program while waiting for their result.

**Real-life example:**
- Synchronous: Reading instructions one by one.
- Asynchronous: Ordering food at a restaurant and doing something else while waiting for it.

### Q11. What is the Event Loop?

The Event Loop is a mechanism that helps JavaScript handle asynchronous operations.

JavaScript executes synchronous code on the call stack. Once the stack is free, the Event Loop helps schedule pending callbacks.

Promise callbacks (microtasks) are processed before ordinary timer callbacks (tasks/macrotasks).

**Real-life example:** When we call an API, JavaScript does not need to sit idle until the response arrives. It can execute other available code.

### Q12. What is a closure?

A closure happens when an inner function remembers variables from its outer function, even after the outer function has finished executing.

**Real-life example:** A function can maintain a private counter. Other parts of the program cannot directly modify its internal variable.

### Q13. What are map(), filter() and reduce()?

These are commonly used array methods.

- `map()`: Creates a new array by transforming each element.
- `filter()`: Creates a new array containing elements that satisfy a condition.
- `reduce()`: Combines array elements into a single result.

**Real-life example:**

Suppose an e-commerce cart contains five products.

- `map()` can display product names.
- `filter()` can find products that are in stock.
- `reduce()` can calculate the total cart price.

### Q14. What is the difference between spread and rest operators?

Both use `...`, but their purpose is different.

- Spread expands elements.
- Rest collects multiple elements into one variable.

**Real-life example:** Spread can be used to copy a user's profile object and update one property. Rest can collect multiple function arguments.

### Q15. What is the difference between shallow copy and deep copy?

**Shallow copy:** Copies the outer object, but nested objects may still share references.

**Deep copy:** Creates an independent copy of nested data as well.

**Real-life example:** If we copy a user's profile containing a nested address object, changing the copied address in a shallow copy may also affect the original object.

### Q16. What is the difference between localStorage and sessionStorage?

Both are browser storage mechanisms.

- `localStorage`: Data remains after closing and reopening the browser, until cleared.
- `sessionStorage`: Data generally remains only for the current browser tab session.

**Real-life example:** We can store a temporary UI preference in sessionStorage or a non-sensitive theme preference in localStorage.

**Security note:** Sensitive authentication tokens should not casually be stored in localStorage because JavaScript can access them.

### Q17. What is the difference between forEach() and map()?

- `forEach()` executes a function for each array element. It does not return a new transformed array.
- `map()` returns a new array containing the results.

**Real-life example:** Use `map()` to generate a list of product names. Use `forEach()` when performing an action for every item.

---

# 2. React.js — Very Important

React is a JavaScript library used to build user interfaces using reusable components.

### Q18. What is React.js?

React.js is a JavaScript library used to build interactive user interfaces.

It allows developers to divide a website into small reusable components.

**Real-life example:** In an e-commerce website, Navbar, ProductCard, Cart and LoginForm can all be separate React components.

### Q19. What is a component in React?

A component is a reusable piece of UI.

It can contain its own logic, data and visual structure.

**Real-life example:** If a website displays 20 products, instead of writing the same HTML 20 times, we can create one ProductCard component and reuse it.

### Q20. What is JSX?

JSX stands for JavaScript XML.

It allows us to write HTML-like syntax inside JavaScript.

Example:

```jsx
function Welcome() {
    return <h1>Hello User</h1>;
}
```

React transforms JSX into JavaScript instructions that create UI elements.

**Real-life example:** JSX makes it easier to write a product card containing a product name, price and image.

### Q21. What is the difference between functional and class components?

**Functional components:**
- Written as JavaScript functions.
- Can use React Hooks.
- Are the common approach in modern React.

**Class components:**
- Written using JavaScript classes.
- Use lifecycle methods and `this`.
- Mostly found in older React codebases.

**Real-life example:** In a modern application, we would generally create a ProductCard using a functional component.

### Q22. What are Props in React?

Props are used to pass data from a parent component to a child component.

Props are read-only from the receiving component's perspective.

**Real-life example:** A ProductList component can pass a product's name and price to a ProductCard component through props.

### Q23. What is State in React?

State is data managed by a component that can change over time.

When state changes, React can re-render the component to update the UI.

**Real-life example:** In a shopping cart, the quantity of a product is state. When the user clicks the plus button, the quantity changes and the UI updates.

### Q24. What is the difference between Props and State?

**Props:**
- Passed from parent to child.
- Read-only for the receiving component.
- Used to share data between components.

**State:**
- Managed by the component.
- Can change over time.
- Used to manage dynamic UI data.

**Real-life example:**
- Product name passed to a ProductCard is a prop.
- Quantity selected by the user is state.

### Q25. What is useState?

`useState` is a React Hook used to add state to functional components.

Example:

```jsx
const [count, setCount] = useState(0);
```

- `count` stores the current value.
- `setCount` updates the value.

**Real-life example:** We can use `useState` to manage cart quantity, login form input or whether a menu is open.

### Q26. What is useEffect?

`useEffect` is a React Hook used to synchronize a component with external systems.

Common uses include:
- Fetching data from an API.
- Setting up event listeners.
- Working with timers.
- Cleaning up subscriptions.

**Real-life example:** When a dashboard loads, we may fetch the user's transaction history from the backend.

### Q27. What is the dependency array in useEffect?

The dependency array controls when an Effect needs to run again.

Three common cases:

1. `useEffect(() => {})` — runs after every committed render.
2. `useEffect(() => {}, [])` — runs after the initial mount, with an additional development check possible in Strict Mode.
3. `useEffect(() => {}, [userId])` — runs after the initial mount and when `userId` changes.

**Real-life example:** If a dashboard displays transactions for a selected account, the Effect can depend on `accountId` and fetch data when the selected account changes.

### Q28. What is cleanup in useEffect?

Cleanup is a function returned from an Effect. React runs it before the Effect runs again and when the component is removed.

It helps prevent unwanted subscriptions, timers and event listeners from remaining active.

**Real-life example:** If we start a timer when a component loads, we should clear that timer when the component is removed.

### Q29. What are React Hooks?

Hooks are functions that allow functional components to use React features such as state and Effects.

Important Hooks:

- `useState`: Manages state.
- `useEffect`: Synchronizes with external systems.
- `useContext`: Reads shared context.
- `useRef`: Stores a value that does not trigger a re-render when changed.
- `useMemo`: Caches a calculated value.
- `useCallback`: Caches a function definition.
- `useReducer`: Manages state using a reducer function.

**Real-life example:** A login form can use `useState` for input values and `useEffect` for an external synchronization task.

### Q30. What is Virtual DOM?

The Virtual DOM is a lightweight representation of the UI that React uses internally.

When state changes, React renders the updated UI representation and determines what needs to change in the actual DOM.

**Real-life example:** If the cart quantity changes from 1 to 2, React can update the relevant UI instead of requiring us to manually rebuild the entire page.

### Q31. What is reconciliation in React?

Reconciliation is the process React uses to compare the previous rendered UI with the new one and determine the required updates.

**Real-life example:** If one product is removed from a cart, React identifies the UI changes needed to reflect the updated cart.

### Q32. What is conditional rendering?

Conditional rendering means displaying different UI elements based on a condition.

**Real-life example:**
- If a user is logged in, show the dashboard.
- If the user is logged out, show the login page.
- If an API is loading, show a loading message.

### Q33. What are keys in React?

Keys help React identify elements in a list across renders.

They should be stable and unique among siblings.

Example:

```jsx
products.map(product => (
    <ProductCard key={product.id} product={product} />
))
```

**Real-life example:** If a shopping cart contains multiple products and one product is removed, stable keys help React track the remaining product components correctly.

### Q34. What is controlled and uncontrolled component in React?

**Controlled component:** Form data is managed by React state.

**Uncontrolled component:** Form data is primarily managed by the DOM and can be accessed using a ref.

**Real-life example:** In a login form, we can use controlled inputs to manage email and password values and validate them before sending a request.

### Q35. What is prop drilling?

Prop drilling means passing data through multiple intermediate components just to reach a deeply nested component.

**Real-life example:** If the logged-in user's information is needed by many components, passing it through every component can make the code difficult to maintain.

Context API can help share such data without passing props through every intermediate level.

### Q36. What is Context API?

Context API allows components to share data without manually passing props through every level.

**Real-life example:** We can use Context for theme settings, language preferences or shared user information.

### Q37. What is the difference between useMemo and useCallback?

- `useMemo` caches the result of a calculation.
- `useCallback` caches a function definition.

**Real-life example:**
- `useMemo`: Cache an expensive calculation such as filtering thousands of products.
- `useCallback`: Keep a callback function stable when passing it to a memoized child component.

They are performance optimization tools, not something we need everywhere.

### Q38. What is useRef?

`useRef` stores a mutable value that persists between renders without triggering a re-render when updated.

It can also be used to access DOM elements.

**Real-life example:** We can use a ref to automatically focus the email input when a login form opens.

### Q39. What is the difference between useState and useRef?

- `useState`: Updating it triggers a re-render.
- `useRef`: Updating its `.current` value does not trigger a re-render.

**Real-life example:** Use state for the visible cart quantity. Use a ref to store a timer ID.

### Q40. What is the difference between useState and useReducer?

Both manage component state.

- `useState` is suitable for simple state.
- `useReducer` is useful when state updates involve multiple related actions or more complex logic.

**Real-life example:** A simple login form can use `useState`. A complex form with multiple actions and validation states may benefit from `useReducer`.

### Q41. What are the Rules of Hooks?

There are two main rules:

1. Call Hooks only at the top level of React components or custom Hooks.
2. Do not call Hooks inside loops, conditions or nested functions.

**Real-life example:** We should not call `useState` only when a user is logged in. Hooks should be called consistently on every render.

### Q42. How do you fetch API data in React?

We can use `fetch()` or a library such as Axios to communicate with backend APIs.

A typical flow:

1. Component loads.
2. API request is sent.
3. Loading state is displayed.
4. Response is received.
5. Data is stored in state.
6. UI is updated.

**Real-life example:** In KubePay, the React interface can request transaction details from the Node.js and Express backend and display them to the user.

### Q43. How do you handle API errors in React?

We can handle API errors using `try/catch`, HTTP status checks and error state.

We should also display meaningful messages to the user.

**Real-life example:** If a banking transfer request fails because of insufficient balance, the interface should show a clear error instead of silently failing.

### Q44. What causes a React component to re-render?

A component can re-render when:
- Its state changes.
- Its parent re-renders.
- A context value it uses changes.

React may also skip some work through optimizations such as memoization.

**Real-life example:** When the cart quantity changes, the component using that state re-renders to display the latest quantity.

### Q45. What is React.memo?

`React.memo` is a performance optimization that can skip re-rendering a component when its props have not changed according to its comparison.

**Real-life example:** A product card may not need to re-render if its product data remains unchanged.

---

# 3. Next.js — Important

Next.js is a React framework that provides additional features for building web applications.

### Q46. What is Next.js?

Next.js is a React framework used to build full-stack web applications.

It provides features such as:
- File-based routing.
- Server-side rendering.
- Static generation.
- Server Components.
- API and backend capabilities.

**Real-life example:** An e-commerce website can use Next.js to create product pages, manage navigation and render pages on the server.

### Q47. What is the difference between React and Next.js?

**React:**
- A JavaScript library for building user interfaces.
- Requires additional tools or libraries for many application-level features.

**Next.js:**
- A React framework.
- Provides routing, rendering strategies and additional application features.

**Real-life example:** React helps build the product card. Next.js can also handle the product page route and server-side data fetching.

### Q48. What is file-based routing in Next.js?

File-based routing means routes are created based on the folder and file structure.

For example, in the App Router:

```text
app/
  page.js
  about/
    page.js
  products/
    page.js
```

These represent:
- `/`
- `/about`
- `/products`

**Real-life example:** An e-commerce website can have separate routes for the homepage, products and account pages.

### Q49. What is App Router in Next.js?

App Router is the modern routing system in Next.js based on the `app` directory.

It supports:
- Layouts.
- Nested routes.
- Loading UI.
- Error handling.
- Server Components.

**Real-life example:** We can create a shared dashboard layout containing a sidebar and navigation that remains consistent across dashboard pages.

### Q50. What are Server Components and Client Components?

**Server Components:**
- Render on the server.
- Are the default in the Next.js App Router.
- Can access server-side resources.
- Are useful for data fetching and rendering content.

**Client Components:**
- Use the `"use client"` directive.
- Support state, event handlers, Effects and browser APIs.
- Are useful for interactive UI.

**Real-life example:**
- A product details page can fetch product data using a Server Component.
- An Add to Cart button can use a Client Component because it needs click handling and state.

### Q51. What is "use client" in Next.js?

`"use client"` is a directive that marks a module as part of the Client Component boundary.

It is required when a component needs features such as:
- `useState`
- `useEffect`
- Event handlers
- Browser APIs

**Real-life example:** A login form with input state and a submit button needs client-side interactivity.

### Q52. What is SSR?

SSR stands for Server-Side Rendering.

In SSR, the server generates HTML for a page when a request is made.

**Real-life example:** A product page can be rendered on the server using the latest product information before being sent to the browser.

### Q53. What is CSR?

CSR stands for Client-Side Rendering.

In CSR, the browser executes JavaScript to render or update the UI.

**Real-life example:** A dashboard that updates its charts and transaction filters based on user interactions can use client-side rendering.

### Q54. What is SSG?

SSG stands for Static Site Generation.

Pages are generated as static HTML during the build process or ahead of a request.

**Real-life example:** An About Us page usually contains content that does not change frequently, so it can be statically generated.

### Q55. What is ISR?

ISR stands for Incremental Static Regeneration.

It allows static pages to be regenerated after deployment according to a revalidation strategy.

**Real-life example:** A product catalogue may be regenerated periodically so users see updated product information without rebuilding the entire website for every small change.

### Q56. What is hydration?

Hydration is the process where React attaches event handlers and client-side behaviour to HTML that was already rendered on the server.

**Real-life example:** A product page may initially arrive as HTML, and hydration makes its Add to Cart button interactive.

### Q57. What is the difference between SSR and SSG?

- SSR generates the page on the server for a request.
- SSG generates the page ahead of time.

**Real-life example:**
- Frequently changing account information may need request-time data.
- A static company information page can be generated ahead of time.

### Q58. How does Next.js improve SEO?

Next.js can improve SEO through:
- Server-rendered HTML.
- Static generation.
- Metadata configuration.
- Better control over page titles and descriptions.

**Real-life example:** A product page can include its product title and description in the HTML so search engines can understand the page.

### Q59. What is the difference between layout.js and page.js?

In the Next.js App Router:

- `page.js` defines the UI for a particular route.
- `layout.js` defines shared UI around child routes.

**Real-life example:** A dashboard layout can contain a sidebar and header, while individual pages display analytics, profile information or transactions.

---

# 4. HTML — Basic Interview Questions

### Q60. What is HTML?

HTML stands for HyperText Markup Language.

It defines the structure and content of a webpage.

**Real-life example:** HTML defines the structure of a login form containing email, password and submit button.

### Q61. What are semantic HTML elements?

Semantic elements clearly describe their meaning to browsers and developers.

Examples:
- `<header>`
- `<nav>`
- `<main>`
- `<section>`
- `<article>`
- `<footer>`

**Real-life example:** We use `<nav>` for website navigation and `<main>` for the main page content.

### Q62. What is the difference between div and span?

- `div` is a generic block-level element.
- `span` is a generic inline element.

**Real-life example:** Use `div` to group a product card. Use `span` to highlight a product price inside a sentence.

### Q63. What is the difference between block and inline elements?

**Block elements:**
- Normally start on a new line.
- Usually take the available width.

**Inline elements:**
- Stay within the current line.
- Take only the space required by their content.

**Real-life example:** A paragraph is generally block-level, while a span inside that paragraph is inline.

### Q64. What is the difference between GET and POST?

Both are HTTP methods.

- `GET` is generally used to retrieve data.
- `POST` is generally used to submit data or request creation of a resource.

**Real-life example:**
- GET: Fetch a user's transaction history.
- POST: Submit a new transfer request.

### Q65. What is the difference between id and class in HTML?

- `id` identifies a particular element and should be unique within the page.
- `class` can be shared by multiple elements.

**Real-life example:** We can give all product cards the same CSS class, while a unique checkout section can have its own ID.

### Q66. What is form validation?

Form validation checks whether the entered data is correct before processing it.

**Real-life example:** A registration form can check whether the email is valid and whether required fields are filled.

Validation should also happen on the backend because frontend validation alone is not secure.

### Q67. What is the difference between cookies and localStorage?

- Cookies can be sent automatically with matching HTTP requests, depending on their settings.
- localStorage stores data in the browser and is not automatically sent with requests.

**Real-life example:** An authentication system may use an HttpOnly cookie so JavaScript cannot directly read the authentication token.

---

# 5. CSS — Basic Interview Questions

### Q68. What is CSS?

CSS stands for Cascading Style Sheets.

It controls the appearance and layout of HTML elements.

**Real-life example:** CSS controls the colour, spacing, font and layout of a login page.

### Q69. What is the CSS Box Model?

Every HTML element is treated as a rectangular box.

The box model contains:

1. Content
2. Padding
3. Border
4. Margin

**Real-life example:** In a product card:
- Content contains the product details.
- Padding creates space around the content.
- Border creates the card boundary.
- Margin creates space between cards.

### Q70. What is the difference between margin and padding?

- Margin creates space outside an element's border.
- Padding creates space inside the border, around the content.

**Real-life example:** Padding creates space between a button's text and its border. Margin creates space between two buttons.

### Q71. What is Flexbox?

Flexbox is a CSS layout system used to arrange elements in one dimension — a row or a column.

**Real-life example:** We can use Flexbox to align a website's logo, navigation links and login button in one horizontal row.

### Q72. What is CSS Grid?

CSS Grid is a two-dimensional layout system that works with rows and columns.

**Real-life example:** We can use Grid to display products in three columns on a desktop screen.

### Q73. What is the difference between Flexbox and Grid?

- Flexbox is mainly used for one-dimensional layouts.
- Grid is designed for two-dimensional layouts.

**Real-life example:**
- Flexbox: Align items in a navbar.
- Grid: Create a product listing with rows and columns.

### Q74. What are the different CSS position values?

Common position values are:

- `static`: Default positioning.
- `relative`: Positioned relative to its normal position.
- `absolute`: Positioned relative to its nearest positioned ancestor.
- `fixed`: Positioned relative to the viewport.
- `sticky`: Behaves like relative until a scrolling threshold is reached, then sticks.

**Real-life example:** A fixed navigation bar can remain visible while the user scrolls down a page.

### Q75. What is responsive web design?

Responsive design means creating a website that adjusts to different screen sizes.

Common techniques include:
- Flexible layouts.
- CSS media queries.
- Responsive images.
- Flexbox and Grid.

**Real-life example:** A product grid can show three columns on a laptop and one column on a mobile phone.

### Q76. What are media queries?

Media queries allow CSS rules to apply based on conditions such as screen width.

**Real-life example:** We can change a desktop navigation bar into a mobile menu on smaller screens.

### Q77. What is the difference between display: none and visibility: hidden?

- `display: none` removes the element from the layout.
- `visibility: hidden` hides the element but keeps its layout space.

**Real-life example:** If we temporarily hide an element but want the surrounding layout to remain unchanged, visibility can be useful.

---

# 6. API Integration & Frontend-Backend Communication

These questions are especially important for a backend-focused candidate.

### Q78. How does a frontend communicate with a backend?

The frontend communicates with the backend through HTTP requests, usually using REST APIs or other API protocols.

The backend processes the request and sends a response.

**Real-life example:**

In a banking application:

1. User enters transfer details.
2. React sends a request to the backend.
3. Express validates the request.
4. Backend processes the transaction.
5. Backend sends the response.
6. React displays the transaction status.

### Q79. What is Axios?

Axios is a JavaScript library used to make HTTP requests.

It supports methods such as GET, POST, PUT, PATCH and DELETE.

**Real-life example:** A React dashboard can use Axios to fetch transaction history from an Express API.

### Q80. What is CORS?

CORS stands for Cross-Origin Resource Sharing.

It is a browser security mechanism that controls whether a webpage from one origin can access resources from another origin.

**Real-life example:** If React runs on `localhost:3000` and Express runs on `localhost:5000`, the backend may need to allow the frontend origin through CORS configuration.

### Q81. What is JSON?

JSON stands for JavaScript Object Notation.

It is a lightweight data format commonly used to exchange data between frontend and backend systems.

Example:

```json
{
  "name": "Arpit",
  "balance": 5000
}
```

**Real-life example:** An API can return a user's name and account balance in JSON format.

### Q82. What are HTTP status codes?

HTTP status codes describe the result of an HTTP request.

Common examples:

- `200`: OK
- `201`: Created
- `400`: Bad Request
- `401`: Unauthorized
- `403`: Forbidden
- `404`: Not Found
- `500`: Internal Server Error

**Real-life example:** If a user tries to access an account without valid authentication, the backend may return `401 Unauthorized`.

### Q83. How do you prevent multiple form submissions?

We can disable the submit button while a request is being processed and show a loading state.

However, the backend should also protect against duplicate requests using mechanisms such as idempotency keys when appropriate.

**Real-life example:** In KubePay, clicking the transfer button multiple times should not result in multiple money transfers.

### Q84. What happens if an API request takes too long?

We can:
- Show a loading indicator.
- Set a timeout where appropriate.
- Allow cancellation when needed.
- Show a meaningful error message.
- Provide a retry option when safe.

**Real-life example:** If transaction history takes time to load, the dashboard should show a loading indicator instead of appearing broken.

---

# 7. Resume-Based Project Questions — Very Important

These questions connect frontend concepts directly to the projects mentioned in your resume.

## A. KubePay — React-Based Human Approval Interface

### Q85. Why did you use React in KubePay?

React was used to build the user interface for the banking application.

It helps create reusable components and manage interactive UI states.

**Real-life example:** We can create separate components for transaction details, approval buttons, loading indicators and transaction status.

### Q86. What is the role of the React-based human approval interface in KubePay?

The interface allows users to review and approve a proposed transfer.

The user should be able to see important transaction details before confirming it.

**Real-life example:** Before transferring ₹5,000, the user can review the recipient and amount and then approve the transaction.

### Q87. How does React communicate with the KubePay backend?

React sends HTTP requests to the Node.js and Express backend.

The backend handles authentication, validation, transaction processing and business logic.

React displays the response received from the backend.

**Important:** The frontend should never be trusted to enforce banking rules. The backend must independently validate every transfer.

### Q88. How would you handle a failed transaction in the React interface?

I would maintain loading, success and error states.

- While the request is running, show a loading indicator.
- If successful, show confirmation.
- If it fails, show a meaningful error message.

**Real-life example:** If the backend rejects a transfer because of insufficient balance, the UI should display that reason.

### Q89. How would you prevent a user from clicking the transfer button multiple times?

I would disable the button while the request is processing and show a loading state.

On the backend, I would also use idempotency protection to prevent duplicate transaction processing.

**Real-life example:** Even if the user clicks twice or the network retries the request, the same transfer should not be processed twice.

### Q90. Why should transaction validation happen on the backend instead of only the frontend?

Frontend validation improves user experience, but users can modify frontend code or send requests directly through tools such as Postman.

The backend must independently validate authentication, balance, limits, permissions and transaction details.

**Real-life example:** Even if the frontend allows a transfer amount of ₹10 lakh, the backend must reject it if the user's daily transfer limit is lower.

## B. Calotes — E-commerce Website

### Q91. What are the main frontend features of an e-commerce website?

Common features include:

- Product listing.
- Product details.
- Search and filtering.
- Shopping cart.
- Checkout.
- User authentication.
- Order status.

**Real-life example:** On Calotes, users should be able to explore products, select items and proceed through the purchase flow.

### Q92. How would you manage a shopping cart in React?

I can manage cart items using React state or a shared state solution, depending on the application's complexity.

The cart state should update when a user adds, removes or changes product quantities.

**Real-life example:** If a user adds a shirt to the cart, the cart quantity and total price should update.

### Q93. How would you handle product data from the backend?

The frontend can request product data through an API and display the returned information.

It should handle loading, empty and error states.

**Real-life example:** If there are no products available, show a meaningful empty state instead of a blank page.

### Q94. How should payment information be handled on the frontend?

The frontend can initiate the checkout flow and display payment status.

Sensitive payment verification and final order confirmation must happen on the backend.

**Real-life example:** After a customer completes a Razorpay payment, the backend should verify the payment signature before confirming the order.

## C. JobsOnly — Campus Talent Platform

### Q95. How will a frontend communicate with JobsOnly's backend?

The frontend will consume REST APIs built using Node.js and Express.

It will request information such as student profiles, projects, academics, badges and placement data.

**Real-life example:** A student dashboard can call the profile API and display the student's academic information.

### Q96. What is role-based access control?

Role-based access control means users get permissions according to their assigned roles.

**Real-life example:**
- Student: View and manage permitted profile information.
- Teacher: Access permitted academic information.
- TPO: Manage placement-related workflows.
- Dean: Access authorized administrative information.

The backend must enforce these permissions. Hiding a button in the frontend is not sufficient security.

### Q97. How would you show different dashboards to different users?

After authentication, the frontend can use the user's authorized role information to display the relevant navigation and dashboard.

However, every protected API must still verify permissions on the backend.

**Real-life example:** A student should not see the same dashboard options as a TPO.

---

# 8. Common Practical & Scenario-Based Questions

### Q98. What happens when a user clicks a button in React?

The browser triggers an event handler.

React executes the associated function. If the function updates state, React renders the updated UI.

**Real-life example:** When the user clicks Add to Cart, the event handler updates cart state and the cart count changes.

### Q99. How would you create a login flow?

A typical login flow:

1. User enters email and password.
2. Frontend validates basic input.
3. Frontend sends credentials to the backend over HTTPS.
4. Backend verifies credentials.
5. Backend creates an authenticated session or token.
6. Frontend displays the authenticated application.

**Real-life example:** After successful login, a user is redirected to their banking dashboard.

### Q100. How would you protect a frontend application?

Some important practices:

- Validate user input.
- Avoid exposing secret keys in frontend code.
- Use HTTPS.
- Handle authentication securely.
- Avoid rendering untrusted HTML.
- Handle errors properly.
- Keep sensitive business logic on the backend.

**Real-life example:** A Razorpay secret key should never be exposed in browser-side JavaScript.

### Q101. What is lazy loading?

Lazy loading means loading resources only when they are needed.

**Real-life example:** An e-commerce website can load product images as the user scrolls instead of loading every image immediately.

### Q102. What is code splitting?

Code splitting divides JavaScript into smaller bundles that can be loaded when required.

**Real-life example:** A large admin dashboard can load its analytics module only when the user opens the analytics page.

### Q103. What is accessibility in frontend development?

Accessibility means making websites usable by people with different abilities and assistive technologies.

Examples:
- Use semantic HTML.
- Add labels to form fields.
- Provide alternative text for meaningful images.
- Support keyboard navigation.
- Maintain sufficient colour contrast.

**Real-life example:** A visually impaired user may use a screen reader to understand a login form.

---

# 9. Questions You Should Be Able to Answer Without Hesitation

These are the highest-priority questions for your placement preparation.

## JavaScript
1. Difference between var, let and const.
2. Difference between == and ===.
3. What is hoisting?
4. What is a closure?
5. What is a Promise?
6. What is async/await?
7. What is the Event Loop?
8. Difference between map, filter and reduce.
9. Difference between null and undefined.
10. Difference between synchronous and asynchronous programming.

## React
11. What is React?
12. What are components?
13. What is JSX?
14. What are Props?
15. What is State?
16. Difference between Props and State.
17. What is useState?
18. What is useEffect?
19. Explain the useEffect dependency array.
20. What are React Hooks?
21. What is Virtual DOM?
22. What is reconciliation?
23. What are keys?
24. What is Context API?
25. Difference between useMemo and useCallback.
26. What is prop drilling?
27. How do you fetch API data in React?
28. How do you handle API errors?

## Next.js
29. What is Next.js?
30. Difference between React and Next.js.
31. What is file-based routing?
32. What is App Router?
33. Difference between Server and Client Components.
34. What is "use client"?
35. Explain SSR, CSR and SSG.
36. What is ISR?
37. What is hydration?

## HTML/CSS
38. What is semantic HTML?
39. Difference between div and span.
40. Difference between GET and POST.
41. What is the CSS Box Model?
42. Difference between margin and padding.
43. Difference between Flexbox and Grid.
44. What is responsive design?
45. What are media queries?

## Project & API Integration
46. How does frontend communicate with backend?
47. What is CORS?
48. How do you handle API errors?
49. How do you prevent duplicate form submissions?
50. Why should important validation happen on the backend?
51. Explain your KubePay React approval interface.
52. How does Calotes handle its shopping flow?
53. How will JobsOnly frontend consume backend APIs?
54. How does role-based access control work?
55. How do you handle authentication in a frontend application?

---

# 10. Preparation Strategy

You do not need to become a frontend specialist for a Backend Engineer interview.

Your goal should be to understand the concepts and explain how frontend communicates with your backend systems.

Suggested preparation priority:

| Topic | Priority |
|---|---|
| JavaScript fundamentals | Very High |
| Promises, Async/Await, Event Loop | Very High |
| React fundamentals | Very High |
| useState and useEffect | Very High |
| API integration and CORS | Very High |
| Next.js fundamentals | High |
| Server vs Client Components | High |
| HTML fundamentals | Medium |
| CSS fundamentals | Medium |
| Advanced Redux and CSS architecture | Low |

## How to answer in an interview

For every technical question, follow this simple structure:

1. **Definition:** Explain what the concept means.
2. **Working:** Explain how it works.
3. **Real-life use:** Give a practical example.
4. **Project connection:** Connect it to KubePay, Calotes or JobsOnly when relevant.

**Important Interview Rule:**

Do not claim that you implemented something if you only know its theory.

If an interviewer asks about a feature you have not implemented, say:

"I understand the concept and know how it works, but I have not implemented it deeply in my project yet."

That is better than making an incorrect technical claim.

---

**Final Goal:** Be comfortable explaining frontend fundamentals, understand React and Next.js at an interview level, and confidently connect frontend concepts with backend APIs, authentication, payments and application architecture.

Your primary engineering strength remains Backend Development, System Design and DevOps.
