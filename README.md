# Simple Redux

How do two counters share a number when neither passes props to the other? This project builds a small Redux-style store and React bindings from scratch in TypeScript. The default demo uses hooks. A second example uses a class wrapper and browser events.

## Run the demo

From the repository root, run these commands and open the local URL Vite prints in the terminal.

```sh
yarn install
yarn dev
```

Open the browser console and press **Increase by 5** once. The store logs the action and the resulting state. Both counters change from `0` to `5` even though you clicked only one button.

## The core ideas

- **State** is the data the app remembers. Here it starts as `{ count: { value: 0 } }`. The outer `count` key names the part of the state that belongs to the counter, called a *slice*.
- An **action** describes what happened. In `{ type: "increase", payload: 5 }`, the type names the operation and the payload says how much to add.
- A **reducer** takes the previous state and an action and returns the next state. It can run without React.
- The **store** holds the current state. `dispatch(action)` runs the reducer, saves its result, and calls each subscribed listener. `getState()` reads the latest result.
- A **selector** chooses the data a component needs. A **subscription** tells the component when to read that data again.

## How to read the code

Start in [App.tsx](src/App.tsx). Both copies of `Count` sit inside one `Provider`, so they share a store. Follow one click from the button back to the screen.

![Increase by 5 dispatches an action. The reducer adds 5 to 0, the store saves the new state, and both counters read 5 from state.count.value.](docs/counter-flow.svg)

1. **Find the action** in [Count/index.tsx](src/function-component/components/Count/index.tsx). The button calls `onClick(5, "increase")`. The variable `dp` holds the dispatch function returned by `useDispatch()`.
2. **Follow dispatch** in [redux/index.ts](src/function-component/redux/index.ts). Start at the bottom to see how the store is created. Then read `dispatch` inside `createStore`. Notice that it saves the new state before notifying listeners.
3. **Locate the slice** in [combine-reducers.ts](src/function-component/redux/combine-reducers.ts). The combined reducer passes each slice reducer its own piece of state and the same action. Because the store registers `{ count: countReducer }`, the counter reducer receives `{ value: 0 }` on the first click.
4. **Calculate the result** in [Count/store.ts](src/function-component/components/Count/store.ts). The `"increase"` case adds the payload to `state.value` and returns a new slice, `{ value: 5 }`.
5. **Trace the update back to React** in [react-redux.tsx](src/function-component/redux/react-redux.tsx). The listener in `useSelector` reads the store, runs the selector, and calls `setValue`. Back in [View](src/function-component/components/Count/index.tsx), the selector returns `state.count` and the heading displays its `value` property.

## Try it from the second counter

With both counters showing `5`, press **Decrease by 1** on the second counter. Both now show `4`. Compare the two console entries to see how each action builds on the previous state.

| Button | Action | Store after dispatch |
| --- | --- | --- |
| Increase by 5 | `{ type: "increase", payload: 5 }` | `{ count: { value: 5 } }` |
| Decrease by 1 | `{ type: "decrease", payload: 1 }` | `{ count: { value: 4 } }` |

Press **Click** to switch from two counters to one. The new counter still shows `4` because the store lives outside the components. Look at the cleanup function in `useSelector` to see how each unmounted view removes its listener.

## Compare the class wrapper

The default app renders only the hooks example. To try the other version, temporarily replace the `Count` import in [App.tsx](src/App.tsx) with this line.

```tsx
import Count from "./class-component/components";
```

This example starts at `1`. Press **Increase by 5** and follow the update to `6` through two files.

1. In [class-component/components/index.tsx](src/class-component/components/index.tsx), `mapStateToProps` selects the number to display. The `onClick` function in `mapActionToProps` takes the current state and the amount, then returns `{ count: 6 }`.
2. In [class-component/redux/index.tsx](src/class-component/redux/index.tsx), `injectStateForActions` supplies the current state to that function. `updateState` merges the result into a shared object and emits an `UPDATE` event. The class returned by `connect` listens for that event and calls `setState` to refresh the wrapped component.

Compare `componentDidMount` and `componentWillUnmount` with the effect and cleanup in `useSelector`. Both versions start listening when a view appears and stop when it disappears.
