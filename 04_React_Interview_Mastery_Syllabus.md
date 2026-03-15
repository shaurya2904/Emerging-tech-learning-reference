# React Interview Mastery: Exhaustive First-Principles Syllabus

> Covers every topic from [Akshay Saini's "Top React Interview Questions"](https://x.com/akshaymarch7/status/1889564046674010448) + High-Performance React modules.
> Built from first principles — every concept traces back to WHY it exists and HOW it works under the hood.

---

## Table of Contents

### Core Interview Topics (Modules 1-12)
1. [React Hooks — Complete Taxonomy](#module-1-react-hooks--complete-taxonomy)
2. [Higher-Order Components (HOCs)](#module-2-higher-order-components-hocs)
3. [Component Lifecycle Methods (Class Components)](#module-3-component-lifecycle-methods-class-components)
4. [State Management — First Principles](#module-4-state-management--first-principles)
5. [Redux & Zustand](#module-5-redux--zustand)
6. [Custom Hooks](#module-6-custom-hooks)
7. [Lazy Loading, Code Splitting, Chunking & Suspense](#module-7-lazy-loading-code-splitting-chunking--suspense)
8. [Virtual DOM, Reconciliation, React Fiber & Diffing Algorithm](#module-8-virtual-dom-reconciliation-react-fiber--diffing-algorithm)
9. [SSR vs CSR](#module-9-ssr-vs-csr-server-side-rendering-vs-client-side-rendering)
10. [Routing (React Router & RBAC)](#module-10-routing-react-router--rbac)
11. [Controlled vs. Uncontrolled Components](#module-11-controlled-vs-uncontrolled-components)
12. [Testing (Jest + React Testing Library)](#module-12-testing-jest--react-testing-library)

### High-Performance React (Modules 13-20)
13. [React Compiler (Automatic Memoization)](#module-13-react-compiler-automatic-memoization)
14. [Concurrent Rendering (useTransition, useDeferredValue)](#module-14-concurrent-rendering-usetransition-usedeferredvalue)
15. [Virtualization and Large List Rendering](#module-15-virtualization-and-large-list-rendering)
16. [Profiling, Measuring, and Debugging Performance](#module-16-profiling-measuring-and-debugging-performance)
17. [Memoization Strategies (Pre-Compiler Era & Beyond)](#module-17-memoization-strategies-pre-compiler-era--beyond)
18. [Server Components, Streaming, and the Edge](#module-18-server-components-streaming-and-the-edge)
19. [Advanced Rendering Patterns](#module-19-advanced-rendering-patterns)
20. [Network Performance — Data Fetching Strategies](#module-20-network-performance--data-fetching-strategies)

---

## Module 1: React Hooks — Complete Taxonomy

### 1.1 useState

- **What it actually is:** a closure over a fiber node's `memoizedState` linked list
- When React calls your component function, it walks the linked list — hook call order must be invariant (this is WHY hooks can't be conditional)
- Batching: React 18+ batches all `setState` calls (including inside `setTimeout`, Promises, native events) into a single re-render
- Functional updater `setState(prev => prev + 1)` vs. direct value — when and why
- Lazy initializer: `useState(() => expensiveComputation())` — runs only on mount

**Reading:**
- [React docs — useState](https://react.dev/reference/react/useState)
- [Dan Abramov — "A Complete Guide to useEffect"](https://overreacted.io/a-complete-guide-to-useeffect/) (deep mental model that applies to all hooks)
- React source: `ReactFiberHooks.js` — `mountState`, `updateState` implementations

### 1.2 useEffect

- **Mental model:** synchronization, not lifecycle. You are synchronizing a side effect with state/props.
- Dependency array semantics:
  - `[]` — run once after mount (synchronize with nothing)
  - `[a, b]` — re-run when `a` or `b` changes (shallow comparison via `Object.is`)
  - omitted — run after every render
- Cleanup function: runs before the next effect execution AND on unmount
- **Execution timing:** fires asynchronously AFTER paint (not blocking the browser). This is different from `useLayoutEffect`.
- Stale closure trap: effect captures variables from the render it was created in
- Race conditions in data fetching: cleanup + `AbortController` pattern

**Reading:**
- [Dan Abramov — "A Complete Guide to useEffect"](https://overreacted.io/a-complete-guide-to-useeffect/) **[Essential — read the whole thing]**
- [React docs — Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects)
- [React docs — You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)

### 1.3 useContext

- Context = dependency injection for the component tree
- `createContext(defaultValue)` -> `<Context.Provider value={...}>` -> `useContext(Context)`
- **Critical:** every component calling `useContext(X)` re-renders when X's value changes — even if it only uses a small part of the value
- Mitigation: split contexts, memoize provider values, or use selector libraries (`use-context-selector`)

**Reading:**
- [React docs — useContext](https://react.dev/reference/react/useContext)
- [React docs — Passing Data Deeply with Context](https://react.dev/learn/passing-data-deeply-with-context)

### 1.4 useReducer

- `const [state, dispatch] = useReducer(reducer, initialState)`
- Same as `useState` internally — both store state on the fiber's hook linked list
- When to use: complex state logic, multiple sub-values, next state depends on previous
- Reducer must be pure: `(state, action) => newState`
- `dispatch` is stable (referentially identical across renders) — safe to pass down without memoization

**Reading:**
- [React docs — useReducer](https://react.dev/reference/react/useReducer)
- [React docs — Extracting State Logic into a Reducer](https://react.dev/learn/extracting-state-logic-into-a-reducer)

### 1.5 useMemo

- `const memoized = useMemo(() => expensiveComputation(a, b), [a, b])`
- Caches the **return value** between renders when dependencies haven't changed
- NOT a semantic guarantee — React may discard cached values (memory pressure, offscreen components)
- Use for: expensive computations, referential identity stability for objects/arrays passed as props

### 1.6 useCallback

- `const memoizedFn = useCallback(fn, [deps])` is equivalent to `useMemo(() => fn, [deps])`
- Caches the **function itself** (referential identity)
- Use when: passing callbacks to memoized children (`React.memo`), or as dependencies of other hooks
- **With React Compiler (2025):** automatic memoization makes manual `useCallback` largely unnecessary

**Reading:**
- [React docs — useMemo](https://react.dev/reference/react/useMemo)
- [React docs — useCallback](https://react.dev/reference/react/useCallback)
- [Kent C. Dodds — "When to useMemo and useCallback"](https://kentcdodds.com/blog/usememo-and-usecallback)

### 1.7 useRef

- `const ref = useRef(initialValue)` returns `{ current: initialValue }`
- **Two uses:** (1) DOM element access, (2) mutable value that persists across renders WITHOUT causing re-render
- Unlike state, mutating `ref.current` does NOT trigger re-render
- Common patterns: storing previous values, timer IDs, imperative DOM manipulation, instance variables

**Reading:**
- [React docs — useRef](https://react.dev/reference/react/useRef)
- [React docs — Referencing Values with Refs](https://react.dev/learn/referencing-values-with-refs)
- [React docs — Manipulating the DOM with Refs](https://react.dev/learn/manipulating-the-dom-with-refs)

---

## Module 2: Higher-Order Components (HOCs)

### 2.1 What — Precise Definition

- A HOC is a **function** that takes a component and returns a new enhanced component
- `const EnhancedComponent = withSomething(WrappedComponent)`
- NOT a React API — it's a **pattern** derived from functional composition
- The name "higher-order" comes from higher-order functions in mathematics: `f(g) -> h`

### 2.2 Why — The Problems HOCs Solve

- Cross-cutting concerns: logging, auth checks, data fetching, theming
- Code reuse without modifying the original component
- Separation of concerns: business logic vs. presentation

### 2.3 How — Implementation Patterns

- Props proxy: intercept/inject/modify props
- Inheritance inversion: extend the wrapped component (rare, avoid)
- Composing multiple HOCs: `compose(withAuth, withTheme, withData)(Component)`

### 2.4 When — And When NOT To

- **Use HOCs:** when you need the same enhancement across many unrelated components (auth guard, error boundary wrapper)
- **Don't use HOCs:** when custom hooks can do the same (post-2019, hooks replaced most HOC use cases)
- HOC pitfalls: wrapper hell, prop name collisions, ref forwarding complexity, static method loss

### 2.5 Machine Coding Round Application

- Build a `withAuth` HOC that redirects unauthenticated users
- Build a `withLoader` HOC that shows a spinner while data loads
- Compose them: `withAuth(withLoader(Dashboard))`

**Reading:**
- [React legacy docs — Higher-Order Components](https://legacy.reactjs.org/docs/higher-order-components.html)
- [React docs — Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks) (the modern alternative)
- [Dan Abramov — "Mixins Considered Harmful"](https://legacy.reactjs.org/blog/2016/07/13/mixins-considered-harmful.html)

---

## Module 3: Component Lifecycle Methods (Class Components)

### 3.1 Mounting Phase

- `constructor(props)` — initialize state, bind methods
- `static getDerivedStateFromProps(props, state)` — rarely needed, derive state from props
- `render()` — pure function, returns JSX (MUST be pure — no side effects)
- `componentDidMount()` — DOM is available, safe for API calls, subscriptions, timers

### 3.2 Updating Phase

- `static getDerivedStateFromProps(props, state)` — called on every render
- `shouldComponentUpdate(nextProps, nextState)` — return `false` to skip render (manual optimization)
- `render()` — re-execute
- `getSnapshotBeforeUpdate(prevProps, prevState)` — capture DOM state before update (e.g., scroll position)
- `componentDidUpdate(prevProps, prevState, snapshot)` — respond to DOM changes, conditional API calls

### 3.3 Unmounting Phase

- `componentWillUnmount()` — cleanup: cancel timers, abort fetches, remove event listeners, unsubscribe

### 3.4 Error Handling

- `static getDerivedStateFromError(error)` — update state to show fallback UI
- `componentDidCatch(error, errorInfo)` — log error to service

### 3.5 Lifecycle-to-Hooks Mapping

| Lifecycle Method | Hook Equivalent |
|---|---|
| `componentDidMount` | `useEffect(() => {}, [])` |
| `componentDidUpdate` | `useEffect(() => {}, [deps])` |
| `componentWillUnmount` | `useEffect(() => { return cleanup }, [])` |
| `shouldComponentUpdate` | `React.memo(Component, areEqual)` |
| `getDerivedStateFromError` | No hook equivalent — use class Error Boundaries |

### 3.6 Why You Still Must Know This

- Legacy codebases (millions of LOC in class components)
- Error Boundaries STILL require class components (no hook equivalent as of React 19)
- Interview differentiator: understanding the evolution

**Reading:**
- [React docs — Component Lifecycle](https://react.dev/reference/react/Component)
- [Interactive React lifecycle diagram](https://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/)
- [React docs — Error Boundaries](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary)

---

## Module 4: State Management — First Principles

### 4.1 What Is State?

- State = data that, when changed, should cause a re-render
- Props = data passed from parent (read-only to receiver)
- Derived state = computed from existing state/props (don't store it — compute it)
- **Rule:** if it can be computed from existing state + props, it is NOT state

### 4.2 Props Drilling

- Problem: passing props through 5+ levels of components that don't use them
- Why it's bad: coupling, maintenance burden, refactoring fragility
- Solutions (in order of preference):
  1. Component composition (children pattern, render props)
  2. Context API
  3. External state management (Redux, Zustand)

### 4.3 Context API

- `createContext` -> `Provider` -> `useContext`
- When to use: low-frequency updates (theme, locale, auth status)
- When NOT to use: high-frequency updates (form inputs, animations) — every consumer re-renders
- Pattern: separate read context from write context to minimize re-renders

### 4.4 State Colocation

- Keep state as close to where it's used as possible
- Lift state up only when siblings need to share it
- Push state down when only children need it
- URL as state: search params, pagination, filters

### 4.5 State Machines (Bonus Depth)

- Finite state machines for complex UI flows (XState)
- States, events, transitions, guards
- Eliminates impossible states by design

**Reading:**
- [React docs — Managing State](https://react.dev/learn/managing-state) (entire section)
- [React docs — Choosing the State Structure](https://react.dev/learn/choosing-the-state-structure)
- [React docs — Sharing State Between Components](https://react.dev/learn/sharing-state-between-components)
- [Kent C. Dodds — "Application State Management with React"](https://kentcdodds.com/blog/application-state-management-with-react)
- [Kent C. Dodds — "State Colocation will make your React app faster"](https://kentcdodds.com/blog/state-colocation-will-make-your-react-app-faster)

---

## Module 5: Redux & Zustand

### 5.1 Redux Core — Three Principles

1. **Single source of truth:** entire app state in one store object
2. **State is read-only:** only way to change state is dispatching an action
3. **Pure reducer functions:** `(state, action) => newState` — deterministic, no side effects

### 5.2 Redux Toolkit (RTK) — The Modern Way

- `configureStore`: sets up store with good defaults (Redux DevTools, thunk middleware)
- `createSlice`: generates action creators AND reducer from a single definition
- `createAsyncThunk`: standardized async action pattern (pending/fulfilled/rejected)
- RTK Query: data fetching and caching built into Redux (replaces most uses of `useEffect` for API calls)
- Immer integration: write "mutating" logic that produces immutable updates

### 5.3 Redux Data Flow

```
UI -> dispatch(action) -> middleware -> reducer -> new state -> UI re-render
```

- Middleware: intercept actions (logging, async, analytics)
- Selectors: derive computed data from store (`useSelector` + Reselect `createSelector` for memoization)
- Normalized state: entity adapters for relational data

### 5.4 Zustand — The Lightweight Alternative

- No boilerplate, no providers, no context
- `const useStore = create((set) => ({ count: 0, inc: () => set(s => ({ count: s.count + 1 })) }))`
- Subscriptions: components only re-render when their selected slice changes
- When to choose Zustand over Redux: smaller apps, less ceremony needed, no middleware requirements
- When Redux wins: large teams, complex async flows, RTK Query, time-travel debugging

### 5.5 How, When, Why?

- **When:** multiple components across the tree need the same data AND it changes frequently
- **Why not Context:** Context re-renders ALL consumers on any change; Redux/Zustand use selectors for granular subscriptions
- **How to decide:** <5 shared values with infrequent updates -> Context. >5 shared values with frequent updates -> Redux/Zustand.

**Reading:**
- [Redux Toolkit docs](https://redux-toolkit.js.org/)
- [Redux docs — Redux Fundamentals](https://redux.js.org/tutorials/fundamentals/part-1-overview)
- [Zustand GitHub](https://github.com/pmndrs/zustand)
- [Dan Abramov — "You Might Not Need Redux"](https://medium.com/@dan_abramov/you-might-not-need-redux-be46360cf367)
- [RTK Query docs](https://redux-toolkit.js.org/rtk-query/overview)

---

## Module 6: Custom Hooks

### 6.1 What — Definition

- A JavaScript function whose name starts with `use` and may call other hooks
- Extracts reusable stateful logic from components
- Does NOT share state — each call gets its own isolated state

### 6.2 When — Decision Criteria

- When 2+ components share the same stateful logic pattern
- When a component's logic is complex enough to warrant extraction for readability
- When you want to test logic independently from UI

### 6.3 Common Custom Hook Patterns (with Code)

```javascript
// useLocalStorage — persist state to localStorage
function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    const stored = localStorage.getItem(key);
    return stored !== null ? JSON.parse(stored) : initialValue;
  });
  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);
  return [value, setValue];
}

// useFetch — data fetching with loading/error states
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  useEffect(() => {
    const controller = new AbortController();
    fetch(url, { signal: controller.signal })
      .then(res => res.json())
      .then(setData)
      .catch(setError)
      .finally(() => setLoading(false));
    return () => controller.abort();
  }, [url]);
  return { data, loading, error };
}

// useDebounce — debounce a rapidly changing value
function useDebounce(value, delay) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);
  return debounced;
}

// useOnClickOutside — detect clicks outside a ref
function useOnClickOutside(ref, handler) {
  useEffect(() => {
    const listener = (e) => {
      if (!ref.current || ref.current.contains(e.target)) return;
      handler(e);
    };
    document.addEventListener('mousedown', listener);
    return () => document.removeEventListener('mousedown', listener);
  }, [ref, handler]);
}
```

### 6.4 Advantages

- **Clean:** component focuses on rendering, hook handles logic
- **Maintainable:** logic centralized, single place to fix bugs
- **Readable:** hook name describes intent (`useAuth`, `useWindowSize`)
- **Reusable:** use in any component without structural changes
- **Testable:** test hook in isolation with `renderHook` from Testing Library

**Reading:**
- [React docs — Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
- [usehooks.com — Collection of custom hooks with source](https://usehooks.com/)
- [Testing Library — renderHook](https://testing-library.com/docs/react-testing-library/api/#renderhook)

---

## Module 7: Lazy Loading, Code Splitting, Chunking & Suspense

### 7.1 The Problem — Bundle Size

- Single bundle = entire app's JS downloaded before anything renders
- 1MB+ bundles common in large apps -> slow First Contentful Paint (FCP)

### 7.2 Code Splitting — The Concept

- Break one large bundle into smaller chunks loaded on demand
- Webpack/Vite/esbuild handle chunk creation at build time
- Dynamic `import()` is the mechanism: `import('./HeavyComponent')` returns a Promise

### 7.3 React.lazy

- `const LazyComponent = React.lazy(() => import('./HeavyComponent'))`
- Creates a chunk boundary — `HeavyComponent`'s code is a separate file
- MUST be rendered inside a `<Suspense>` boundary

### 7.4 Suspense

- `<Suspense fallback={<Spinner />}>`
- Declarative loading states — React "suspends" rendering until the lazy component loads
- Can nest Suspense boundaries for granular loading UIs
- React 18+: Suspense also works with data fetching (via frameworks like Next.js, Relay)

### 7.5 Splitting Strategies

- **Route-based splitting:** each route is a lazy chunk (most common, highest impact)
- **Component-based splitting:** heavy components (charts, editors, maps) loaded lazily
- **Library-based splitting:** large dependencies (moment.js, lodash) imported dynamically
- Named chunks: `import(/* webpackChunkName: "dashboard" */ './Dashboard')`

### 7.6 Prefetching and Preloading

- `<link rel="prefetch">` for likely-next navigations
- Webpack magic comments: `/* webpackPrefetch: true */`
- Route prefetching on hover/focus

**Reading:**
- [React docs — Lazy](https://react.dev/reference/react/lazy)
- [React docs — Suspense](https://react.dev/reference/react/Suspense)
- [Webpack docs — Code Splitting](https://webpack.js.org/guides/code-splitting/)
- [web.dev — Reduce JavaScript payloads with code splitting](https://web.dev/articles/reduce-javascript-payloads-with-code-splitting)

---

## Module 8: Virtual DOM, Reconciliation, React Fiber & Diffing Algorithm

### 8.1 Virtual DOM — What It Actually Is

- A lightweight, in-memory JavaScript object representation of the real DOM
- `React.createElement('div', { className: 'foo' }, 'hello')` produces `{ type: 'div', props: { className: 'foo', children: 'hello' } }`
- NOT a shadow DOM (that's a browser spec). NOT faster than direct DOM manipulation for single operations. It's faster for **batched, declarative updates** to complex UIs.
- The real win: **declarative programming model** — you describe WHAT, React figures out HOW

### 8.2 Reconciliation — The Core Algorithm

- When state/props change -> new virtual DOM tree -> DIFF against previous tree -> minimal DOM mutations
- **Two key heuristics** (O(n) instead of O(n^3)):
  1. Elements of different types produce different trees (full subtree replacement)
  2. `key` prop hints which children are stable across renders
- Same type -> React updates props/attributes on existing DOM node
- Different type -> React destroys old subtree, builds new one from scratch

### 8.3 The Key Prop — Why It Matters

- Keys identify which items in a list have changed, been added, or removed
- Without keys (or with index as key): React may reuse DOM nodes incorrectly -> bugs in stateful components
- Stable, unique keys (database IDs, UUIDs): enable efficient reordering
- **Anti-pattern:** `key={Math.random()}` forces remount every render, destroys performance

### 8.4 React Fiber — The Engine

- Fiber = the reimplementation of React's core algorithm (React 16+)
- Each component instance is a "fiber node" — a JS object with:
  - `type`, `key`, `stateNode`, `child`, `sibling`, `return` (parent), `memoizedState`, `pendingProps`
- Fiber enables **incremental rendering:** work can be split into chunks, paused, resumed, aborted
- Work loop: `requestIdleCallback` concept — render during idle periods, yield to browser for paint
- Priority levels: Immediate (user input) > Normal (data fetch) > Low (offscreen)

### 8.5 Diffing Algorithm — Step by Step

1. Compare root elements: different type? -> tear down old tree, build new
2. Same DOM element type? -> keep node, update changed attributes only
3. Same component type? -> update props, component re-renders, recurse into children
4. Recurse on children: without keys -> compare by index (inefficient for reordering). With keys -> match by key (efficient)

### 8.6 Render Phase vs. Commit Phase

- **Render phase:** pure, no side effects. React calls component functions, builds new fiber tree, diffs. CAN be interrupted (concurrent mode).
- **Commit phase:** synchronous, uninterruptible. React applies DOM mutations, runs `useLayoutEffect`, then `useEffect` (async).

**Reading:**
- [React docs — Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state)
- [React legacy docs — Reconciliation](https://legacy.reactjs.org/docs/reconciliation.html)
- [Andrew Clark — React Fiber Architecture](https://github.com/acdlite/react-fiber-architecture) **[Essential reading]**
- [Lin Clark — "A Cartoon Intro to Fiber" (React Conf 2017)](https://www.youtube.com/watch?v=ZCuYPiUIONs)
- [NamasteDev — React Reconciliation Algorithm Explained](https://namastedev.com/blog/react-reconciliation-algorithm-explained-2/)

---

## Module 9: SSR vs CSR (Server-Side Rendering vs Client-Side Rendering)

### 9.1 Client-Side Rendering (CSR)

- Browser downloads empty HTML shell -> downloads JS bundle -> JS renders the UI
- Time to First Byte (TTFB): fast. Time to First Contentful Paint (FCP): slow (blank screen until JS loads).
- SEO: problematic — crawlers may not execute JS (Google does, others may not)
- Good for: dashboards, admin panels, apps behind auth (no SEO needed)

### 9.2 Server-Side Rendering (SSR)

- Server renders full HTML -> sends to browser -> browser displays immediately -> JS hydrates for interactivity
- TTFB: slightly slower (server must render). FCP: much faster (HTML arrives pre-rendered).
- SEO: excellent — full HTML available to all crawlers
- Hydration: React "attaches" event listeners to server-rendered HTML without re-rendering DOM

### 9.3 SSR Flavors

- **Traditional SSR:** render on every request (Next.js `getServerSideProps`)
- **Static Site Generation (SSG):** render at build time (Next.js `getStaticProps`) — fastest, but content is fixed until rebuild
- **Incremental Static Regeneration (ISR):** SSG + revalidation interval — best of both worlds
- **Streaming SSR (React 18+):** send HTML in chunks as components resolve -> progressive rendering

### 9.4 React Server Components (RSC) — The New Paradigm

- Components that execute ONLY on the server — zero client JS
- Can directly access databases, file systems, secrets
- Client Components (`'use client'`) handle interactivity
- NOT the same as SSR — RSC is about WHERE code runs, SSR is about WHEN HTML is generated

### 9.5 Performance and SEO Comparison

| Metric | CSR | SSR | SSG | RSC |
|---|---|---|---|---|
| FCP | Slow | Fast | Fastest | Fast |
| TTI | Slow | Medium | Fast | Fast |
| SEO | Poor | Good | Good | Good |
| Server cost | None | High | Low | Medium |
| Dynamic data | Yes | Yes | Build-time | Yes |

**Reading:**
- [Next.js docs — Rendering](https://nextjs.org/docs/app/building-your-application/rendering)
- [React docs — Server Components](https://react.dev/reference/rsc/server-components)
- [web.dev — Rendering on the Web](https://web.dev/articles/rendering-on-the-web)
- [Patterns.dev — Server-Side Rendering](https://www.patterns.dev/react/server-side-rendering)

---

## Module 10: Routing (React Router & RBAC)

### 10.1 Client-Side Routing — How It Works

- Intercept link clicks -> update URL via History API (`pushState`) -> render matching component -> NO full page reload
- Contrast with server-side routing: every navigation = full HTTP request -> full page reload

### 10.2 React Router v6+

- `<BrowserRouter>` wraps app, provides routing context
- `<Routes>` + `<Route path="/about" element={<About />} />`
- Nested routes: `<Route path="dashboard" element={<Dashboard />}><Route path="settings" element={<Settings />} /></Route>`
- `useNavigate()` for programmatic navigation
- `useParams()`, `useSearchParams()`, `useLocation()` for route data
- `<Outlet />` for rendering child routes
- Loaders and actions (v6.4+): data fetching tied to routes

### 10.3 Protected Routes / RBAC (Role-Based Access Control)

```javascript
function ProtectedRoute({ children, requiredRole }) {
  const { user } = useAuth();
  if (!user) return <Navigate to="/login" replace />;
  if (requiredRole && user.role !== requiredRole) {
    return <Navigate to="/unauthorized" />;
  }
  return children;
}

// Usage:
<Route path="/admin" element={
  <ProtectedRoute requiredRole="admin">
    <AdminPanel />
  </ProtectedRoute>
} />
```

- Route guards check authentication AND authorization
- Role hierarchy: admin > manager > user
- Permission-based (fine-grained): `canEdit`, `canDelete`, `canViewReports`

### 10.4 Dynamic Routing and Route Configuration

- Config-driven routes: `routes.map(r => <Route key={r.path} .../>`
- Lazy-loaded routes: `lazy(() => import('./pages/Dashboard'))`
- 404 handling: `<Route path="*" element={<NotFound />} />`

**Reading:**
- [React Router docs](https://reactrouter.com/)
- [React Router tutorial](https://reactrouter.com/start/library/installation)
- [Kent C. Dodds — "Authentication in React Applications"](https://kentcdodds.com/blog/authentication-in-react-applications)

---

## Module 11: Controlled vs. Uncontrolled Components

### 11.1 Controlled Components

- React state is the "single source of truth" for the input value
- `<input value={name} onChange={e => setName(e.target.value)} />`
- Every keystroke: `onChange` -> `setState` -> re-render -> input shows new value
- Full programmatic control: validation, formatting, conditional disabling

### 11.2 Uncontrolled Components

- DOM itself holds the state; access via `ref`
- `<input ref={inputRef} defaultValue="initial" />`
- Read value imperatively: `inputRef.current.value`
- Less code, but less control

### 11.3 When to Use Which

| Feature | Controlled | Uncontrolled |
|---|---|---|
| Instant validation | Yes | No |
| Conditionally disable submit | Yes | Awkward |
| Enforce input format | Yes | No |
| Dynamic inputs | Yes | Harder |
| Form with many fields (simple) | Verbose | Simpler |
| File inputs | N/A (always uncontrolled) | Yes |

### 11.4 Form Libraries

- **React Hook Form:** uncontrolled by default, minimal re-renders, `register` API
- **Formik:** controlled by default, `<Field>` component
- Tradeoff: React Hook Form is faster (fewer re-renders), Formik is more declarative

**Reading:**
- [React docs — Sharing state between components](https://react.dev/learn/sharing-state-between-components)
- [React Hook Form docs](https://react-hook-form.com/)
- [React legacy docs — Uncontrolled Components](https://legacy.reactjs.org/docs/uncontrolled-components.html)

---

## Module 12: Testing (Jest + React Testing Library)

### 12.1 Testing Philosophy

- "The more your tests resemble the way your software is used, the more confidence they can give you." — Kent C. Dodds
- Test behavior, not implementation details
- Don't test internal state, method calls, or snapshot noise

### 12.2 Jest — Test Runner and Assertion

- `describe`, `it`/`test`, `expect`
- Matchers: `toBe`, `toEqual`, `toHaveBeenCalledWith`, `toThrow`
- Mocking: `jest.fn()`, `jest.mock('./module')`, `jest.spyOn`
- Async testing: `async/await`, `resolves`/`rejects`
- Setup/teardown: `beforeEach`, `afterEach`, `beforeAll`, `afterAll`

### 12.3 React Testing Library (RTL)

- `render(<Component />)` — renders into a container
- Queries (priority order):
  1. `getByRole` (most accessible, preferred)
  2. `getByLabelText` (form elements)
  3. `getByPlaceholderText`, `getByText`, `getByDisplayValue`
  4. `getByTestId` (last resort)
- `screen` object: `screen.getByRole('button', { name: /submit/i })`
- User events: `import userEvent from '@testing-library/user-event'`
  - `await user.click(button)`, `await user.type(input, 'hello')`
- `waitFor`, `findBy*`: async assertions for data fetching
- `within`: scope queries to a container

### 12.4 What to Test

- Component renders without crashing
- User interactions produce expected outcomes (click -> modal opens)
- Conditional rendering (loading -> data -> error states)
- Form validation (invalid input -> error message)
- API integration (mock fetch -> verify displayed data)
- Accessibility: elements have correct roles, labels, ARIA attributes

### 12.5 What NOT to Test

- Implementation details (state variable names, internal method calls)
- Third-party library internals (Redux, React Router — they test themselves)
- CSS styles (use visual regression tools instead)
- Trivial components with no logic

**Reading:**
- [React Testing Library docs](https://testing-library.com/docs/react-testing-library/intro)
- [Kent C. Dodds — "Testing Implementation Details"](https://kentcdodds.com/blog/testing-implementation-details)
- [Kent C. Dodds — "Common mistakes with React Testing Library"](https://kentcdodds.com/blog/common-mistakes-with-react-testing-library)
- [Jest docs](https://jestjs.io/docs/getting-started)

---

# HIGH-PERFORMANCE REACT — Additional Modules

---

## Module 13: React Compiler (Automatic Memoization)

### 13.1 What Is the React Compiler?

- Build-time tool (Babel plugin) that analyzes component data flow
- Automatically inserts memoization — equivalent to `useMemo`, `useCallback`, `React.memo` everywhere they'd help
- Handles conditional paths that manual memoization misses
- Stable release: React Compiler 1.0 (December 2025)

### 13.2 How It Works

- Static analysis of which values are used where
- Tracks mutations and side effects
- Generates optimized code that skips re-computation when inputs haven't changed
- Does NOT change semantics — components behave identically, just faster

### 13.3 Measured Impact

- 25-40% fewer re-renders in complex applications (Meta production data)
- Up to 12% faster page loads, 2.5x quicker interactions
- Works with React 17+ via `react-compiler-runtime` package

### 13.4 What It Means for Your Code

- **Stop writing `useMemo`/`useCallback` for performance** — the compiler handles it
- Still use `useMemo` for semantic guarantees (e.g., stable object identity for external library APIs)
- Still use `useRef` for escape hatches — compiler doesn't touch refs
- The Rules of React (pure render functions, no side effects during render) become even MORE important — the compiler assumes you follow them

**Reading:**
- [React docs — React Compiler](https://react.dev/learn/react-compiler)
- [InfoQ — Meta's React Compiler 1.0](https://www.infoq.com/news/2025/12/react-compiler-meta/)
- [React blog — React Compiler Beta Release](https://react.dev/blog/2024/10/21/react-compiler-beta-release)

---

## Module 14: Concurrent Rendering (useTransition, useDeferredValue)

### 14.1 The Core Idea

- Not all updates are equal. User typing > chart re-rendering.
- Concurrent rendering lets React **interrupt** low-priority renders to handle high-priority updates immediately
- React 18 introduced this; React 19 makes it the default behavior

### 14.2 useTransition

```javascript
const [isPending, startTransition] = useTransition();

function handleSearch(query) {
  startTransition(() => {
    setSearchResults(filterLargeDataset(query)); // low priority
  });
}
// User typing remains instant; search results update when React has time
```

- Wraps state updates that can be deferred
- `isPending` provides loading state
- React can interrupt the transition render if a higher-priority update arrives

### 14.3 useDeferredValue

```javascript
const deferredQuery = useDeferredValue(query);
// Component re-renders with old value first (fast),
// then with new value (when ready)
```

- Defers a value update to a lower priority
- Useful when you can't wrap the state update itself (e.g., value comes from props)
- Shows "stale" content while fresh content prepares

### 14.4 Automatic Batching (React 18+)

- Pre-React 18: only batched inside React event handlers
- React 18+: batches inside Promises, `setTimeout`, native event handlers, ALL async contexts
- Result: 32% fewer render cycles during heavy updates (measured by React team)
- Opt out: `flushSync(() => setState(...))` forces immediate render (rare)

### 14.5 When to Use Concurrent Features

- Large lists filtering/sorting
- Complex visualizations re-rendering
- Search-as-you-type with expensive result computation
- Tab switching with heavy content
- **Do NOT use for:** simple state updates, already-fast renders (adds overhead)

**Reading:**
- [React docs — useTransition](https://react.dev/reference/react/useTransition)
- [React docs — useDeferredValue](https://react.dev/reference/react/useDeferredValue)
- [React blog — React 18 Upgrade Guide](https://react.dev/blog/2022/03/08/react-18-upgrade-guide)
- [Curiosum — Performance Optimization with React 18 Concurrent Rendering](https://www.curiosum.com/blog/performance-optimization-with-react-18-concurrent-rendering)

---

## Module 15: Virtualization and Large List Rendering

### 15.1 The Problem

- 10,000 DOM nodes = sluggish scrolling, high memory, slow paint
- Each DOM node costs ~1-2KB memory + layout/paint computation

### 15.2 Windowing / Virtualization

- Render ONLY visible items + small buffer
- 10,000 items -> 20-30 DOM nodes at any time
- Libraries:
  - `react-window` (lightweight, by Brian Vaughn / former React team)
  - `react-virtuoso` (feature-rich, variable heights, grouped lists)
  - `@tanstack/react-virtual` (headless, framework-agnostic core)

### 15.3 Implementation Pattern

```javascript
import { FixedSizeList } from 'react-window';

<FixedSizeList height={600} width={400} itemSize={50} itemCount={10000}>
  {({ index, style }) => (
    <div style={style}>Row {index}</div>
  )}
</FixedSizeList>
```

### 15.4 Variable-Height Virtualization

- More complex: must measure items or provide estimates
- `VariableSizeList` in react-window
- `react-virtuoso` handles this automatically with dynamic measurement

### 15.5 Infinite Scrolling

- Intersection Observer API to detect scroll position
- Load more data when user approaches bottom
- Combine with virtualization for memory-efficient infinite lists

**Reading:**
- [react-window docs](https://react-window.vercel.app/)
- [@tanstack/react-virtual docs](https://tanstack.com/virtual/latest)
- [web.dev — Virtualize large lists](https://web.dev/articles/virtualize-long-lists-react-window)

---

## Module 16: Profiling, Measuring, and Debugging Performance

### 16.1 React DevTools Profiler

- Record -> interact -> analyze flamegraph
- Each bar = a component render. Width = time. Color = relative cost.
- "Why did this render?" feature: shows which props/state/hooks changed
- Ranked chart: sort components by render time to find bottlenecks

### 16.2 React Performance Tracks (React 19.2+)

- Chrome DevTools Performance panel -> custom React tracks
- Scheduler track: Blocking, Transition, Suspense, Idle subtracks
- Visualize concurrent rendering priority decisions

### 16.3 React.Profiler Component (Programmatic)

```javascript
<Profiler id="sidebar" onRender={(id, phase, actualDuration) => {
  console.log(`${id} ${phase} took ${actualDuration}ms`);
}}>
  <Sidebar />
</Profiler>
```

- `phase`: "mount" or "update"
- `actualDuration`: time spent rendering
- `baseDuration`: estimated time to render without memoization

### 16.4 Chrome DevTools Performance Tab

- Record -> identify long tasks (>50ms)
- Main thread flame chart: find expensive JS execution
- Layout thrashing: forced synchronous layouts

### 16.5 Lighthouse and Web Vitals

- LCP (Largest Contentful Paint): <2.5s
- INP (Interaction to Next Paint): <200ms (replaced FID in 2024)
- CLS (Cumulative Layout Shift): <0.1
- Use `web-vitals` library for real-user monitoring (RUM)

### 16.6 Bundle Analysis

- `webpack-bundle-analyzer`: treemap of bundle contents
- `source-map-explorer`: per-file size breakdown
- Identify large dependencies (moment.js -> day.js, lodash -> lodash-es + tree shaking)

**Reading:**
- [React docs — React Developer Tools](https://react.dev/learn/react-developer-tools)
- [React docs — Profiler](https://react.dev/reference/react/Profiler)
- [web.dev — Web Vitals](https://web.dev/articles/vitals)
- [DebugBear — How to Measure and Optimize React Performance](https://www.debugbear.com/blog/measuring-react-app-performance)
- [webpack-bundle-analyzer](https://github.com/webpack-contrib/webpack-bundle-analyzer)

---

## Module 17: Memoization Strategies (Pre-Compiler Era & Beyond)

### 17.1 React.memo

- `const MemoizedComponent = React.memo(Component, arePropsEqual?)`
- Skips re-render if props are shallowly equal
- Custom comparator for deep comparison (use sparingly — O(n) cost)
- Breaks if parent passes new object/array/function references each render

### 17.2 useMemo for Expensive Computations

- `const sorted = useMemo(() => data.sort(compareFn), [data])`
- Cache expensive derived data
- NOT a semantic guarantee — React can evict the cache

### 17.3 useCallback for Stable Function References

- Prevents child re-renders when combined with `React.memo`
- `const handleClick = useCallback(() => doSomething(id), [id])`

### 17.4 When Memoization Hurts

- Overhead of comparison > cost of re-render for cheap components
- Memoizing everything = slower than memoizing nothing for simple components
- Memory cost of cached values
- **Rule of thumb:** measure first, memoize only proven bottlenecks

### 17.5 Structural Sharing and Immutability

- Immer: write "mutating" code that produces immutable updates
- Why immutability matters: shallow comparison (`Object.is`) is O(1), deep comparison is O(n)
- Normalized state structures reduce unnecessary copies

**Reading:**
- [React docs — memo](https://react.dev/reference/react/memo)
- [Kent C. Dodds — "When to useMemo and useCallback"](https://kentcdodds.com/blog/usememo-and-usecallback)
- [Dan Abramov — "Before You memo()"](https://overreacted.io/before-you-memo/)
- [Immer docs](https://immerjs.github.io/immer/)

---

## Module 18: Server Components, Streaming, and the Edge

### 18.1 React Server Components (RSC) — Deep Dive

- Execute on server, send serialized React tree (NOT HTML) to client
- Can import server-only libraries (database clients, fs, secrets)
- Zero client JS footprint for server components
- `'use client'` directive marks the boundary
- Server Components can render Client Components (not vice versa for initial render)

### 18.2 Streaming SSR

- `renderToPipeableStream` / `renderToReadableStream` (React 18+)
- HTML arrives progressively: shell -> content -> Suspense boundaries resolve
- User sees content faster; interactivity hydrates incrementally

### 18.3 Selective Hydration

- React can hydrate components that the user is interacting with FIRST
- Click on a not-yet-hydrated component -> React prioritizes hydrating that subtree
- Remaining components hydrate in background

### 18.4 Edge Computing

- Run SSR at edge locations (Cloudflare Workers, Vercel Edge Functions)
- Sub-50ms TTFB globally
- Constraints: limited runtime (no Node.js APIs), small memory budgets

### 18.5 Partial Prerendering (Next.js 14+)

- Static shell + dynamic streaming holes
- Best of SSG (instant shell) + SSR (fresh dynamic content)
- Single HTTP request, single response

**Reading:**
- [React docs — Server Components](https://react.dev/reference/rsc/server-components)
- [React docs — use server](https://react.dev/reference/rsc/use-server)
- [Next.js docs — Server Components](https://nextjs.org/docs/app/building-your-application/rendering/server-components)
- [Next.js docs — Partial Prerendering](https://nextjs.org/docs/app/building-your-application/rendering/partial-prerendering)
- [Vercel — Understanding React Server Components](https://vercel.com/blog/understanding-react-server-components)

---

## Module 19: Advanced Rendering Patterns

### 19.1 Render Props

- `<DataProvider render={data => <Chart data={data} />} />`
- Component exposes its internal state via a function prop
- Largely replaced by hooks, but still appears in libraries (Downshift, Formik)

### 19.2 Compound Components

- `<Select><Select.Option value="a">A</Select.Option></Select>`
- Parent manages state; children implicitly share it via Context
- Flexible, declarative API design

### 19.3 State Reducer Pattern

- Component exposes a `stateReducer` prop to let users override state transitions
- Maximum flexibility without forking the component
- Kent C. Dodds' pattern, used in Downshift

### 19.4 Slots Pattern

- Named children for composable layouts
- `<Layout header={<Navbar />} sidebar={<Menu />} content={<Page />} />`

### 19.5 Portals

- `ReactDOM.createPortal(child, domNode)`
- Render children into a DOM node OUTSIDE the parent hierarchy
- Use: modals, tooltips, toasts, dropdowns
- Events still bubble through the React tree (not the DOM tree)

**Reading:**
- [Patterns.dev — React Patterns](https://www.patterns.dev/react)
- [Kent C. Dodds — "Advanced React Patterns"](https://kentcdodds.com/blog/advanced-react-patterns)
- [React docs — createPortal](https://react.dev/reference/react-dom/createPortal)

---

## Module 20: Network Performance — Data Fetching Strategies

### 20.1 Fetch-on-Render (Traditional)

- Component mounts -> fires `useEffect` -> shows loading -> data arrives -> render
- Problem: waterfalls. Parent fetches -> child mounts -> child fetches -> grandchild mounts...

### 20.2 Fetch-Then-Render

- Fetch all data before rendering any component
- `Promise.all([fetchUser(), fetchPosts()])` -> render once all resolve
- Avoids waterfalls, but delays everything until slowest fetch completes

### 20.3 Render-As-You-Fetch (Suspense + Concurrent)

- Start fetching BEFORE component renders (in route loader, event handler, or transition)
- Component suspends until data arrives -> Suspense shows fallback
- No waterfalls, no blocking — best UX

### 20.4 SWR / TanStack Query (React Query)

- Stale-While-Revalidate: show cached data immediately, refetch in background
- Automatic cache invalidation, retry, deduplication, pagination, optimistic updates
- Eliminates 80% of data-fetching boilerplate

### 20.5 RTK Query

- Data fetching built into Redux Toolkit
- Cache management, polling, prefetching, automatic re-fetching on mutation
- Best for apps already using Redux

**Reading:**
- [TanStack Query docs](https://tanstack.com/query/latest)
- [SWR docs](https://swr.vercel.app/)
- [RTK Query docs](https://redux-toolkit.js.org/rtk-query/overview)
- [React docs — Suspense](https://react.dev/reference/react/Suspense)

---

## Appendix: Recommended Resources

| # | Resource | Coverage |
|---|----------|----------|
| 1 | [react.dev](https://react.dev/) | Definitive React reference |
| 2 | [overreacted.io](https://overreacted.io/) (Dan Abramov) | Deep mental models |
| 3 | [kentcdodds.com/blog](https://kentcdodds.com/blog) | Testing, patterns, performance |
| 4 | [Patterns.dev](https://www.patterns.dev/) | Design and rendering patterns |
| 5 | [React Fiber Architecture](https://github.com/acdlite/react-fiber-architecture) | Internals deep dive |
| 6 | [web.dev](https://web.dev/) | Performance, Core Web Vitals |
| 7 | [Next.js docs](https://nextjs.org/docs) | RSC, SSR, App Router |
| 8 | [Redux Toolkit docs](https://redux-toolkit.js.org/) | Modern Redux |
| 9 | [React Testing Library](https://testing-library.com/) | Testing philosophy and API |
| 10 | [Akshay Saini / NamasteDev](https://namastedev.com/) | Namaste React course |
| 11 | [sudheerj/reactjs-interview-questions](https://github.com/sudheerj/reactjs-interview-questions) | 500+ curated Q&A |
| 12 | [Akshay Saini's React Topics Tweet](https://x.com/akshaymarch7/status/1889564046674010448) | Interview topic checklist |
