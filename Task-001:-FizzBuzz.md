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