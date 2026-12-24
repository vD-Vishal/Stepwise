# Learn by Building

An interactive, step-by-step programming school with Python (including AI) and React tracks. Lessons combine small explanations, diagrams, code, output, mistakes, and exercises.

## Run locally

```bash
npm install
npm run dev
```

## Curriculum map

### Python — 10 parts
0. Setup & How Programming Works: programming, Python, setup, terminal, first file, main.py, naming, execution, errors.
1. Basics: print, comments, variables, types, type(), input, operators, strings, numbers, conversions.
2. Control Flow: conditions, match, loops, range, enumerate, zip, break/continue/pass, loop else.
3. Data Structures: lists, tuples, sets, dictionaries, nested data, comprehensions, mutability and choosing structures.
4. Functions: calls, parameters, returns, scope, lambda, recursion, docstrings and type hints.
5. Intermediate Python: modules, packages, environments, files, exceptions, OOP, iterators, generators, decorators, context managers, regex, stdlib, logging, pytest, debugging.
6. APIs & Data: HTTP, requests, public APIs, keys, FastAPI, Flask, SQLite, SQLAlchemy, environment variables.
7. Pandas & NumPy: arrays, Series, DataFrames, import, selection, cleaning, grouping, joining, charts, analysis project.
8. Advanced Python: advanced OOP, descriptors, closures, concurrency, asyncio, memory, profiling, patterns, architecture, packaging, typing and security.
9. AI Track: ML foundations, math, scikit-learn, neural networks, PyTorch, LLMs, AI APIs, embeddings, RAG, agents, fine-tuning, deployment, capstone.

### React — 4 parts
0. Setup & How the Web Works: web basics, React, Vite, project structure, index.html/main.jsx/App.jsx, npm.
1. Basics: components, JSX, props, children, rendering, lists, events, state, forms and styling.
2. Intermediate: effects, APIs, refs, memoization, hooks, shared state, routing and project structure.
3. Advanced: state tools, performance, lazy loading, boundaries, patterns, TypeScript, testing, auth, FastAPI integration and deployment.

## Folder structure

- `src/data/` — structured course parts and lesson data; add or edit lessons here.
- `src/components/` — reusable sidebar, lesson player, code and diagram UI.
- `src/hooks/` — persistence and keyboard navigation.
- `src/App.tsx` — routes and shell.
- `src/styles.css` — theme, responsive layout, animations.

Each lesson is data-driven. Add a lesson object to the relevant part’s lesson array with a title, estimate, explanation fields, code and step list; the player handles navigation, completion, and persistence.
