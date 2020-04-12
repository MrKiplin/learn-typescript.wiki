## Completed Solution 

### 002-fizzbuzz-switch-statement.ts

```typescript
export const fizzBuzzSwitchStatement = (value: number) => {
  const isFizz = value % 3 === 0;
  const isBuzz = value % 5 === 0;

  switch (true) {
    case isFizz && isBuzz:
      return "FizzBuzz";
    case isFizz:
      return "Fizz";
    case isBuzz:
      return "Buzz";
    default:
      return value;
  }
};

export const fizzBuzzSwitchStatementLogger = (range: number) =>
  Array(range)
    .fill(0)
    .map((_, index) => fizzBuzzSwitchStatement(index));
``` 

### 002-fizzbuzz-switch-statement.spec.ts

```typescript
import {
  fizzBuzzSwitchStatement,
  fizzBuzzSwitchStatementLogger,
} from "./002-fizzbuzz-switch-statement";

describe("fizzBuzzSwitchStatement", () => {
  it.each([
    [fizzBuzzSwitchStatement(0), "FizzBuzz"],
    [fizzBuzzSwitchStatement(3), "Fizz"],
    [fizzBuzzSwitchStatement(5), "Buzz"],
    [fizzBuzzSwitchStatement(1), 1],
  ])("Should return %s", (result, expected) => {
    expect(result).toBe(expected);
  });
  it.each`
    result                              | expected
    ${fizzBuzzSwitchStatementLogger(6)} | ${"FizzBuzz"}
    ${fizzBuzzSwitchStatementLogger(6)} | ${"Fizz"}
    ${fizzBuzzSwitchStatementLogger(6)} | ${"Buzz"}
    ${fizzBuzzSwitchStatementLogger(6)} | ${1}
  `("Should return an array containing $expected", ({ result, expected }) => {
    expect(result).toContain(expected);
  });
});

```