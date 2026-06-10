# Typescript
- TypeScript is a free, open-source programming language developed and maintained by Microsoft. It is a strict syntactic superscript of JavaScript, which means that any valid JavaScript code is also valid TypeScript code.
- Why Does TypeScript Exist? (The Core Problem)
JavaScript is a dynamically typed language. This means variables can change types on the fly, and errors are only discovered when you actually run the code. If you make a typo in a variable name or pass the wrong data to a function, JavaScript will often fail silently or crash in production.
- TypeScript solves this by introducing static typing. It catches bugs and errors while you are writing the code, right inside your editor, long before it ever reaches a user.

#### Key Features of TypeScript

1. Static Typing
You can explicitly define what kind of data (string, number, boolean, object, etc.) a variable or function should accept.

```
// JavaScript won't warn you if you pass a string here
function greet(name: string) {
    return "Hello, " + name;
}

greet(42); // ❌ Error caught by TypeScript immediately: Argument of type 'number' is not assignable to parameter of type 'string'.
```
2. Compilation (Transpilation)
- Browsers don't understand TypeScript natively. TypeScript uses a compiler (tsc) to strip away all the type definitions and turn your code into clean, standard JavaScript that can run anywhere (browsers, Node.js, etc.).

3. Enhanced Tooling and Autocomplete
- Because your code editor (like VS Code) understands exactly what types of data you are working with, it provides highly accurate autocomplete suggestions, instant documentation, and safe refactoring tools (like renaming a function across hundreds of files seamlessly).

4. Interfaces and Custom Types
- You can define complex shapes for your objects, ensuring that data structures remain consistent across your entire application.

```
TypeScript
interface User {
    id: number;
    username: string;
    isAdmin: boolean;
}

const newUser: User = {
    id: 101,
    username: "dev_kalyan",
    isAdmin: true
};
```