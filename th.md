Difference Between Spread and Rest Operator with Use Cases

The spread operator (...) and rest operator look the same but work differently depending on where they are used.

Spread Operator

The spread operator expands elements of arrays or objects into individual values.

Example: Copying an array

let arr1 = [1, 2, 3];
let arr2 = [...arr1];


Example: Merging arrays

let a = [1, 2];
let b = [3, 4];
let result = [...a, ...b];


Example: Copying objects

let user = {name: "Sam"};
let copy = {...user};


Spread is useful when combining or copying data without modifying originals.

Rest Operator

The rest operator collects multiple elements into a single array or object.

Example in function parameters:

function sum(...numbers) {
  return numbers.reduce((a, b) => a + b);
}


Example in destructuring:

let [first, ...others] = [10, 20, 30];


Here, others becomes [20, 30].

Key Difference

Spread → Expands values
Rest → Collects values

Real Use Case Comparison

Spread:

let updated = [...oldArray, newItem];


Rest:

function logger(first, ...rest) {
  console.log(rest);
