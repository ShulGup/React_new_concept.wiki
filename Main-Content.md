## **Updating the screen**
Why UseState is used?
Often, you’ll want your component to “remember” some information and display it.

## **Closures**
A closure is the combination of a function bundled together (enclosed) with references to its surrounding state (the lexical environment). In other words, a closure gives you access to an outer function's scope from an inner function. In JavaScript, closures are created every time a function is created, at function creation time.

## **Arrow function**
() => handleClick() is an arrow function, which is a shorter way to define functions. 

## **TypeScript**
extension - .txt
Always define the dataType in typescript whether it is string, number, object, array, etc.


### tsconfig.json: It includes 
language - typescript/javascript,
version of language - ES6,
JSX - React,
Module,
Type - strict.

Example -
function MyButton({ title }: { title: String }) {
  return <button>{title}</button>;
}

export default function MyApp() {
  return (
    <div>
      <h1>Welcome to my app</h1>
      <MyButton title="hello" />
    </div>
  );
}

---------------------




