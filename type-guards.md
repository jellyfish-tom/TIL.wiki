[SOURCES]

- https://blog.logrocket.com/how-to-use-type-guards-typescript/

A type guard is a TypeScript technique used to get information about the type of a variable, usually within a conditional block. Type guards are regular functions that return a boolean, taking a type and telling TypeScript if it can be narrowed down to something more specific. Type guards have the unique property of assuring that the value tested is of a set type depending on the returned boolean.

## Way to check for type in type guard


### 1. [The instanceof keyword](https://blog.logrocket.com/how-to-use-type-guards-typescript/#the-instanceof-typeguard)

```
  if (Accessory instanceof bracelet) {
    console.log(Accessory.year);
  }
  if (Accessory instanceof Necklace) {
    console.log(Accessory.brand);    
  }
```

### 2. [The typeof keyword](https://blog.logrocket.com/how-to-use-type-guards-typescript/#the-typeof-typeguard)

It can only determine the following types recognized by JavaScript:

- boolean
- string
- bigint
- symbol
- undefined
- function
- number

```
  typeof v !== "typename"
  #or 
  typeof v === "typename"
```

### 3. [The in keyword](https://blog.logrocket.com/how-to-use-type-guards-typescript/#the-in-typeguard)

The [in type guard ](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#the-in-operator-narrowing)checks if an object has a particular property, using that to differentiate between different types

```
  const getIdentifier = (person: Pupil | Adult | Person) => {
    if ('name' in person) {
      return person.name;
    }
    else if ('ID' in person) {
      return person.ID
    }
    return person.SSN;
  }
```
### 4. [Equality narrowing type guard](https://blog.logrocket.com/how-to-use-type-guards-typescript/#equality-narrowing-typeguard)

Equality narrowing checks for the value of an expression. For two variables to be equal, both variables must be of the same type. 

```
  function getValues(a: number | string, b: string) {
    if(typeof a === typeof b) {
        // this is where the narrowing takes place. narrowed to string
        console.log(a) // string
    } else {
        // we know that typeof variable a is number in this case
        console.log(typeof a) // number
    }
  }
```

### 5. [Custom type guard with predicate](https://blog.logrocket.com/how-to-use-type-guards-typescript/#custom-typeguard-with-predicate)

Creating a custom type guard is typically the post powerful option for using type guards. When you [create a custom type guard](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#using-type-predicates) by writing it yourself, there are no limits to what you can check. However, if the custom type guard is written incorrectly, it can bring about a lot of errors. Therefore, precision is key.

```
  type Accessory = Necklace | bracelet;

  const isNecklace = (b: Accessory): b is Necklace => {
    return (b as Necklace).kind !== undefined
  }
  const Necklace: Accessory = {kind: "Choker", brand: "TASAKI"};
  const bracelet: Accessory = {brand: "Cartier", year: 2021};
  console.log(isNecklace(bracelet)) //Logs false
  console.log(isNecklace(Necklace)) //Logs true
```
