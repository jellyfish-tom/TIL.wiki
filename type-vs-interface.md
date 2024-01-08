[SOURCES]
- https://www.educba.com/typescript-type-vs-interface/
- https://blog.logrocket.com/types-vs-interfaces-typescript/

## Differences

### 1. Primitive types aliases

Only with type can we alias primitive types.

### 2. Union types

Only with type can we create union type (interface has no similar capabilities)

### 3. Declarations merging

[Declaration merging](https://www.typescriptlang.org/docs/handbook/declaration-merging.html) is a feature that is exclusive to interfaces. With declaration merging, we can define an interface multiple times, and the TypeScript compiler will automatically merge these definitions into a single interface definition.

### 4. Extends vs. intersection

An interface can extend one or multiple interfaces. Using the extendskeyword, a new interface can inherit all the properties and methods of an existing interface while also adding new properties.

For example, we can create a VIPClient interface by extending the Clientinterface:

```
interface VIPClient extends Client {
    benefits: string[]
}
```

To achieve a similar result for types, we need to use an intersection operator:

```
type VIPClient = Client & {benefits: string[]}; // Client is a type
```

You can also extend an interface from a type alias with statically known members:

```
type Client = {
    name: string;
};

interface VIPClient extends Client {
    benefits: string[]
}
```

The exception is union types. If you try to extend an interface from a union type, you’ll receive the following error:

```
type Jobs = 'salary worker' | 'retired';

interface MoreJobs extends Jobs {
  description: string;
}
```

The error thrown when a union type is not statically known

This error occurs because the union type is not statically known. The interface definition needs to be statically known at compile time.

Type aliases can extend interfaces using the intersection, as below:

```
interface Client {
    name: string;
}

type VIPClient = Client & { benefits: string[]};
```

In a nutshell, both interfaces and type aliases can be extended. An interface can extend a statically known type alias, while a type alias can extend an interface using an intersection operator.

###  5. Tuple types 

In TypeScript, the tuple type allows us to express an array with a fixed number of elements, where each element has its data type. It can be useful when you need to work with arrays of data with a fixed structure:

```
type TeamMember = [name: string, role: string, age: number];
```

Interfaces don’t have direct support for tuple types. Although we can create some workarounds like in the example below, it is not as concise or readable as using the tuple type:

```
interface ITeamMember extends Array<string | number> 
{
 0: string; 1: string; 2: number 
}

const peter: ITeamMember = ['Harry', 'Dev', 24];
const Tom: ITeamMember = ['Tom', 30, 'Manager']; //Error: Type 'number' is not assignable to type 'string'.
```