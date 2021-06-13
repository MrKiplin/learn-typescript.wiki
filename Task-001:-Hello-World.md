## Task description
If we list all the natural numbers below 10 that are multiples of 3 or 5, we get 3, 5, 6 and 9. Using a switch statement, find all multiples of 3 & 5 within a range of 1000. Return multiples of 3 as `Fizz`, multiples of 5 as `Buzz` and multiples of both as `FizzBuzz`.

## Step by step guide
Coming soon......

## Completed solution 

### 001-hello-world.ts

```typescript
export const helloWorld = (): string => {
  return "Hello World";
};

``` 

### 001-hello-world.spec.ts

```typescript
import { helloWorld } from "./001-hello-world";

describe("001-helloWorld", () => {
  it("Should return string of Hello World", async () => {
    const result = helloWorld();
    expect(result).toEqual("Hello World");
  });
});

```