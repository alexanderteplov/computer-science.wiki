# React Patterns

1. One way data flow (passing props down)
2. Wrapper components
3. HoC
4. Render props
5. Custom hooks
6. Presentational and Container Components

## HoC

A higher-order component is a function that takes a component and returns a new component. The naming convention: `withSomething`.

Use HOCs For Cross-Cutting Concerns.

Warnings:

- don't use inside a render() method
- handle refs manually
- handle static methods manually

## Render props

A component with a render prop takes a function that returns a React element and calls it instead of implementing its own render logic.

```jsx
<DataProvider render={data => (
  <h1>Hello {data.target}</h1>
)}/>
```

Use HOCs For Cross-Cutting Concerns.

Warning:

  - be careful when using Render Props with React.PureComponent/React.memo

## HoC vs render props vs hooks

### HoCs

- based on composition
- composable (nesting)
- testable themself
- testable components
- mess the component tree
- have props collision problem
- require some boilerplate
- relatively implicit

### Render props

- based on dependency
- the less coupled
- the most clear in usage
- testable itself
- testable components
- no naming collision
- not composable
- badly matches with JSX
- create closure on every render

### hooks

- based on composition
- composable (nesting)
- no boilerplate
- clear component tree
- not as testable themself
- hardly testable components

## *Links*

- [Specialization (wrapper components)](https://reactjs.org/docs/composition-vs-inheritance.html#specialization)
- [Higher-Order Components](https://reactjs.org/docs/higher-order-components.html)
- [Render Props](https://reactjs.org/docs/render-props.html)
- [Building Your Own Hooks](https://reactjs.org/docs/hooks-custom.html)
- [Presentational and Container Components](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0)
- [Cross-cutting concern](https://en.wikipedia.org/wiki/Cross-cutting_concern#:~:text=Cross%2Dcutting%20concerns%20are%20parts,oriented%20programming%20or%20procedural%20programming.)
