## **TypeScript** - https://react.dev/learn/typescript
extension - .txt
Always define the dataType in typescript whether it is string, number, object, array, etc.
Example -https://codesandbox.io/p/sandbox/react-dev-forked-cxgdls?file=%2Fsrc%2FApp.tsx%3A1%2C1-13%2C1


### tsconfig.json: It includes 
language - typescript/javascript,
version of language - ES6,
JSX - React,
Module,
Type - strict.
https://www.typescriptlang.org/play/?#code/JYWwDg9gTgLgBAKjgQwM5wEoFNkGN4BmUEIcA5FDvmQNwBQdBArgHb7AQtwCyAngEJMYMTgAoA3nBjAYAGyxwAvgC44k6XKyrUMKMBYBzJQEo1dOHEowmULqPMW4AHgBGQkSwB84jfMVOAejdhTk8HY3pFBiwAD0hYOAATLAJkJllCVnZOHl4AQTAwUVNxBysbOwcLJ0TgADcwx0cnAAsARk8AdSxZXBIFETgQXhRCwPbGpuc+QRCuXywAXgAiAEkyUmQ4YI9luADJ6oDahvDIuiA

## Interface and Type in Typescript
you can use an interface or type to describe the component’s props:
https://www.typescriptlang.org/docs/handbook/2/objects.html

### Interface - In TypeScript, an "interface" is a way to define the structure of an object.
interface Person {
    name: string;
    age: number;
}

let person: Person = {
    name: "John",
    age: 30
}; 


### Type - It can define not only object shapes but also unions, intersections, primitive types, and more. Unlike interfaces, types can be used to create aliases for any type, not just object types.
type Point = {
    x: number;
    y: number;
}

let point: Point = {
    x: 10,
    y: 20
};




