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
