# Why TypeScript is better than Javascript

During the minor i've come along a lot of quest speakers and companies who work with typescript. I was asking my self why most developers prefer typescript over javascript. In this article I will display the advantages of typescript and how you can use it.

## History of typescript
Typescript is a programming language developed and maintained by Microsoft. It was first made public in October 2012, after two years of internal development at Microsoft. At first it was praised but it was criticized because it still lacked of mature IDE (Integrated Development Environment) support. As of 2021 there is support in other IDEs and text editors, inluding Emacs, Vim, Webstorm, Atom and Visual Studio Code.

## Why use TypeScript over Javascript?
Typescript offers all of Javascript's features, and an addition layer on top of these: TypeScript's type system. For example, JavaScript provides languague primitives like `string` and `number`, but it doesn't check that you;'ve consistently assigned these. Typescript does. The main benefit of TypeScript is that it can highlight unexpected behavior in your code, lowering the chance of bugs.

## How to use TypeScript
Now that we know why we should use TypeScript over Javascript. We will find out how we can use it.

### Installing
To be able to use TypeScript, you will need Node.js and NPM.

```bash
npm install -g typescript
```

Note: if you get an `permission denied` error by running this command, try this instead.

```bash
sudo npm install -g typescript
```

### Defining types
With TypeScript you can define types. For example, to create an object with an inferred type which includes `name: string` and `id: number`.

```js
const student = {
    name: "Jody",
    id: 0,
}
```

You can desribe how this object should look like using an interface or type decleration. Note: I prefer 'type' over 'interface' because types give us a bit more reusability then interfaces. In the examples I will use the type decleration.

```ts
type Student {
    name: string;
    id: number;
}
```

Now you can declare that a JavaScript object conforms to the shape of your new `type` by using `: TypeName` after defining a variable.

```ts
const student: Student = {
    name: "Jody",
    id: 0,
}
```
If you provide and object that does not match the type you have provided, TypeScript will warn you.

```ts
type Student {
    name: string;
    id: number;
}

const student: Student = {
    username: "Jody",
    // Type `{ username: string; id: number; }' is not assignable to type 'Student'.
    // Object literal may only specify known properties, and 'username' does not exist in type 'Student'
    id: 0,
}
```

<blockquote>
<b>Tip:</b> If a TypeScript error takes you longer than 10 minutes, add the 'any' type. This type tells TypeScript your variable/property can be anything, thus it won't give you an error
</blockquote>

### Defining return values for functions
With TypeScript you can define a function and tell what type it should be returning.

```ts
// this function is now exptected to return a string.
const a = ():string => {
    return 'string'
}
```

You can also tell what type the parameters should be in a function.
```ts
// this function takes a peerson parameter (object with id and name), and returns nothing
const b = (person: {id: number, name: string}):void => {
    // returns nothing
}
```

### Reusing types in other types
You can reuse your types in new types.
```ts
// here you define a Student type
type Student = {
    name: string,
    age: number,
    city: string,
    email: string
};

// here you define a College type and reuse the Student type as an array
type College = {
    name: string,
    address: string,
    postal_code: string,
    city: string,
    student_amount: number,
    students: Student[]
}
```

## Conclussion
For my self, i have decided that I will use TypeScript for big projects. But for small projects, I would still prefer vanilla JavaScript. It is good to learn TypeScript since a lot of development teams in companies are using it. When you apply for a development job, it could give you an advantage over others when you know how to use TypeScript.

## Sources
* Documentation - TypeScript for JavaScript Programmers. (z.d.). TypeScript. Geraadpleegd op 16 juni 2022, van https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html
* GeeksforGeeks. (2021, 6 augustus). Advantages and Disadvantages of TypeScript over JavaScript. Geraadpleegd op 16 juni 2022, van https://www.geeksforgeeks.org/advantages-and-disadvantages-of-typescript-over-javascript/#:%7E:text=Advantages%20of%20Typescript,underpins%20specifically%20or%20static%20composing.
* Wikipedia contributors. (2022, 28 mei). TypeScript. Wikipedia. Geraadpleegd op 16 juni 2022, van https://en.wikipedia.org/wiki/TypeScript