Variables declared with:

- **var**:
    - have functional scope
    - get hoisted
    - after hoisting are immediately assigned `undefined` value

- **let**:
    - have block scope
    - get hoisted
    - after hoisting are **NOT** assigned with value
    - Temporal Dead Zone applies to them

- **const**:
    - have block scope
    - get hoisted
    - after hoisting are **NOT** assigned with value
    - Temporal Dead Zone applies to them
    - need to be immediately assigned with value (in declaration line)
    - can not be reassigned
    - doesnt make its value immutable (ex. you can change value of some key in object)
    - can not be redeclared (another variable with same name within same scope can not be declared)