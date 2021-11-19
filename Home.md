# Welcome to the fm-react-v6 wiki!

My Course Notes😁

I have started learning the react.js from Frontend masters

# Intoduction

Basically, In the course Brain starts the course by writing js directly into HTML without the help of any tools such as ` Babel `, ` Webpack `, ` Parcel`, ` jsx ` and ` compile step `.

- In the course Brain tries to teach without any tooling and later shows how each tool solves a complex problem

- In the latest react.js people basically write with `jsx` but Brain initially, teaches the things with ` React.createElement `  

- JSX code is finally compiled into a React.createElement under the hood.

-  App is a react component => basic building block in react which uses functions and classes to create reusable components.

- ` props ` are used to pass properties into components.
- expressions in jsx are written inside `{}` => `{ props.name } .


- `JSX` means JavaScript XML. It allows to write HTML in react
- JSX transpiles the JSX code into the react elements that is what JSX does 
- React with JSX is easier to read and understand the code.

-------

# Example code

>Without JSX

```js
const Pet = (props) => {
  return React.createElement("div", {}, [
    React.createElement("h2", {}, props.name),
    React.createElement("h3", {}, props.animal),
    React.createElement("h3", {}, props.breed),
  ]);
};
```

>With JSX

```jsx
const Pet = (props) => {
  return (
    <div>
      <h2>{props.name}</h2>
      <h3>{props.animal}</h3>
      <h3>{props.breed}</h3>
    </div>
  );
};
```

- The expressions in jsx are written inside `{}` => ` { props.name } `.

-----

# Hooks

>Hooks are a new addition in React 16.8. They let you use state and other React features(inside functions) without writing a class.

### Example code 

>Destructuring:

```js
 const [location, setLocation] = useState("Seattle, WA");
```

>Without destructuring:

```js
const locationTuple = useState("seattle, WA");
const location = locationTuple[0];
const location = locationTuple[1];
```

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment

**Never use hooks inside `conditionals` or `loops`**. 

- Map will not change or mutate the array it creates and returns the new array.

-----

```
1.

{
 Object.mao(() => {
   return ()
})
}

2.

{
 Object.map(() => ())
}
```
