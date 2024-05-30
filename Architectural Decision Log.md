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
|
#### Alternative Solution
[Create-React-App](https://create-react-app.dev/) is one of our solution at first before we got introduced to the PERN stack that we are required due to the CI/CD pipeline requirements. We were also familiarized with Create-React-App since it is one that we were using while we were studying at Camosun College.
#### Reasoning
We were tasked to use what we have. It's a big learning curve for us. But our project is a big learning experience for us. To be exposed in the government workaround and possibly get hired if everything goes well.

---
### React
#### Alternative Solution
#### Reasoning
---
### TypeScript
#### Alternative Solution
#### Reasoning
---
### Vitest
#### Alternative Solution
#### Reasoning
---
## Backend:
