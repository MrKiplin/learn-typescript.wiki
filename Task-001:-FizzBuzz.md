## Task Description
Find all multiples of 3 & 5 within a range of 1000. Return multiples of 3 as `Fizz`, multiples of 5 as `Buzz` and multiples of both as `FizzBuzz`.

## Step by step guide
For this task our tests are already written. All the tests will fail at this point and it's our job to write code that will make them pass. Let's change to the directory of the task `./typescript-tasks/001-fizzbuzz` and run the tests. We can do this using the `describe` block description.

`yarn test -t "fizzBuzz"`

Alternatively if we want to run a specific test then we can use the test description.

`yarn test -t "Should return Fizz if value is multiple of 3"`

Let's focus firstly on getting this test to pass. Start by creating a fizzBuzz function and exporting it.

```typescript
export const fizzBuzz = () => {};
```

The `export` before the function allows us to access it in our test file using `import { fizzBuzz } from "./001-fizzbuzz"`. Next we need to add an argument for the function. Let's simply call this `value`. Because TypeScript uses static typing, we need to also provide a type for our `value` argument. The most common types you will use are `string`, `number` and `boolean`. TypeScript also allows you to create custom types, classes, interfaces and enums that can be used in all sorts of cool ways but we will get to these in later tasks. For this case we want to pass numbers into the function so let's give the argument a type of `number`.  

```typescript
export const fizzBuzz = (value: number) => {};
```
  

## Completed Solution 

### 001-fizzbuzz.ts

```typescript
export const fizzBuzz = (value: number) => {
  const isFizz = value % 3 === 0;
  const isBuzz = value % 5 === 0;

  if (isFizz && isBuzz) {
    return "FizzBuzz";
  } else if (isFizz) {
    return "Fizz";
  } else if (isBuzz) {
    return "Buzz";
  } else {
    return value;
  }
};

export const fizzBuzzLogger = (range: number) => {
  const values = [];
  for (let value = 0; value <= range; value++) {
    values.push(fizzBuzz(value));
  }
  return values;
};
``` 

### 001-fizzbuzz.spec.ts

```typescript
import { fizzBuzz, fizzBuzzLogger } from "./001-fizzbuzz";

describe("fizzBuzz", () => {
  it("Should return FizzBuzz if value is multiple of 3 & 5", () => {
    const result = fizzBuzz(0);
    expect(result).toMatch("FizzBuzz");
  });
  it("Should return Fizz if value is multiple of 3", () => {
    const result = fizzBuzz(3);
    expect(result).toMatch("Fizz");
  });
  it("Should return Buzz if value is multiple of 5", () => {
    const result = fizzBuzz(5);
    expect(result).toMatch("Buzz");
  });
  it("Should return value if value is not a multiple of 3 or 5", () => {
    const result = fizzBuzz(1);
    expect(result).toEqual(1);
  });
  it("Should return an array containing FizzBuzz, Fizz, Buzz & values", () => {
    const result = fizzBuzzLogger(5);
    expect(result).toContain("FizzBuzz");
    expect(result).toContain("Fizz");
    expect(result).toContain("Buzz");
    expect(result).toContain(1);
  });
});
```