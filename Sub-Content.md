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


**Classes and interfaces** serve different purposes in TypeScript, although there are some overlaps in functionality. 
Here are the key differences between them:

Purpose:
Classes: Classes are used to create objects that have both properties (data) and methods (functions).
Interfaces: Interfaces are used to define the shape or structure of an object. They don't provide implementation details or define methods.

Implementation:
Classes: Classes can provide both property definitions and method implementations. They can contain constructors, methods, and properties.
Interfaces: Interfaces only define the structure of an object. They don't contain any implementation details. They're essentially contracts that specify what properties and methods an object must have.

Extensibility:
Classes: Classes support inheritance, meaning one class can inherit properties and methods from another class (base class).
Interfaces: Interfaces can extend other interfaces but cannot implement or inherit from classes. They only describe the structure of an object.

Instantiation:
Classes: You can instantiate (create instances of) classes using the new keyword.
Interfaces: Interfaces themselves cannot be instantiated. They are used as blueprints for objects but do not create actual instances.

https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#differences-between-type-aliases-and-interfaces