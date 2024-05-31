# Platform Architecture:

## Frontend:

- [Node.js](https://nodejs.org/en)
- [Vite](https://vitejs.dev/)
- [React](https://react.dev/)
- [TypeScript](https://www.typescriptlang.org/)
- [Vitest](https://vitest.dev/)

---

### Node.js
Node.js is an open-source, cross-platform runtime environment that allows developers to execute JavaScript code on the server side. Here are some key features and aspects of Node.js
<br>
| Features                        | Description                  |
| ------------------------------- | ------------------------------
| - Asynchronous and Event Driven | Can handle multiple operations without waiting for single operation to complete.                              |
| - Single Threaded               | Operates on single-threaded event loop                              |
| - Node Package Manager          | It's the world's largest registry. NPM allows devs to reuse and easily share code to manage project dependencies.                               |
| - Cross-Platform                 | Can be used in any OS, such as Windows, macOS, and Linux                              |
| - JSON Support                   | Supports JSON for data interchange between servers and clients.                              |
|

#### Alternative Solution
None.

#### Reasoning

We are already used to using NPM as it was taught to us when we were taking our classes with Web Services and even with Cloud Computing with AWS. So we decided to continue working this one as it's the largest registry of project dependencies.

---
### Vite
Vite leverages native ES modules in the browser and modern Javascript features to offer significant performance improvements over traditional bundlers like Webpack, instead it uses esbuild which transpires TypeScript into JavaScript which is about 20x-30x faster than vanilla tsc, and HMR (Hot Module Reload) updates can reflect in the browser in under 50ms.
<br>
| Features                        | Description                  |
| ------------------------------- | ------------------------------
| - Instant Server Start| Vite creates dev environment server that starts almost instantly even large projects.                         |
| - Fast HMR              | Instant updates to modules without requiring a full page reload.                              |
| - Optimized Build Process          | For production builds, Vite uses Rollup, a popular JavaScript module bundler.          |
| - ES Module Support                | Allows developers to write and import modules directly without needing to bundle them during development.                        |
| - Plugin System                  | Vite has a robust plugin system inspired by Rollup. Plugins can extend Vite's functionality and integrate with other tools and libraries.                          |

#### Alternative Solution
[Create-React-App](https://create-react-app.dev/) is one of our solution at first before we got introduced to the PERN stack that we are required due to the CI/CD pipeline requirements. We were also familiarized with Create-React-App since it is one that we were using while we were studying at Camosun College.
#### Reasoning
We were tasked to use what we have. It's a big learning curve for us. But our project is a big learning experience for us. To be exposed in the government workaround and possibly get hired if everything goes well.

---
### React
React is a popular open-source JavaScript library for building user interfaces. React focuses on creating reusable UI components, enabling developers to build complex UIs from small, isolated pieces of codes.
<br>
| Features                        | Description                  |
| ------------------------------- | ------------------------------
| - Component-Based Architecture | React applications are built using components. Each component can manage its own state and props                      |
| - Virtual DOM             | When the state of an object changes, React updates the Virtual DOM(Document Object Model) first, then  compares with the snapshot of the previous state.                              |
| - JSX(JavaScript XML) Syntax          | A syntax extension for JavaScript that allows developers to write HTML-like code within their JavaScript.         |
| - State Management              | React components can manage their own local state using `useState` hook or the `setState` method.                        |
| - SEO-Friendly                 | Single-page applications can be challenging for SEO, React can be rendered on the server side using libraries like Next.js, enabling SEO performance.                          |
#### Alternative Solution
None.
#### Reasoning
The team is familiarized with React, so we've used React. But if the product owner requests for a different framework then we'll be considering other options.

---
### TypeScript
TypeScript is a strongly typed programming language that builds on JavaScript. It adds optional static types to JavaScript, enabling Developers to catch errors early during development and improve code maintanability.
<br>
| Features                        | Description                  |
| ------------------------------- | ------------------------------
| - Static Typing | TypeScript introduces static types to JavaScript. Types are optional, but they provide a way to describe objects, functions, and other structures in your code.         |
| - Type Inteference             | It automatically infer the types of variables and functions based on their values and usage.                           |
| - Interfaces and Type Aliases         | TypeScript allows you to define interfaces and type aliases to describe complex types and the structure of objects.         |
| - Tooling and IDE Support              | TypeScript is designed to integrate seamlessly with modern dev tools and IDEs. It enhances features like autocompletion, refcctoring, and code navigation.                       |
| - Community and Ecosystem               | TypeScript has a large and active community, with a wealth of libraries, frameworks, and tools that support it.                        |
#### Alternative Solution
JavaScript. It is what we were used while doing our studies in Camosun College.
#### Reasoning
We were used to JavaScript, but we decided to stick and use TypeScript to challenge ourselves further in another language.

---
### Vitest
Vitest is a modern unit testing framework built specifically for Vite. Vitest leverages Vite's speed and capabilities to provide a quick and efficient testing experience for JavaScript and TypeScript projects.
<br>
| Features                        | Description                  |
| ------------------------------- | ------------------------------
| - Integration with Vite | Vitest is designed to work seamlessly with Vite.        |
| - Fast Test Runs            | It leverages its instant server start and fast HMR for a fast testing environment.                  |
| - Jest Compatible        | It can easily migrate Jest tests into Vitest seamlessly.         |
| - Watch Mode             | Similar to Vite's development server, Vitests offers a watch mode that reruns tests when files changes.                       |
| - Configurable and Extensible               | Vitest offers a flexible configuration system that allows developers to customize various aspects of the testing environment.
#### Alternative Solution
At first we thought of Jest, but seeing that Jest lacks esm support. We decided to look for some other testing frameworks that are compatible with Vite, and we found Vitest. If ever we do a end-to-end testing then we can consider using Cypress or Playwright.
#### Reasoning
As mentioned, Vitest works seamlessly with Vite and uses the configurations that Vite is using. Therefore, we've used this testing framework.

---
## Backend:
