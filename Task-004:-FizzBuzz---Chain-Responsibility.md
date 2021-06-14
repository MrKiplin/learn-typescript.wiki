## Task description
If we list all the natural numbers below 10 that are multiples of 3 or 5, we get 3, 5, 6 and 9. Using the chain responsibility pattern, find all multiples of 3 & 5 within a range of 1000. Return multiples of 3 as `Fizz`, multiples of 5 as `Buzz` and multiples of both as `FizzBuzz`.

## Step by step guide
Coming soon......

## Completed solution 

### 004-fizzbuzz-chain-responsibility.ts

```typescript
interface Handler {
  setNext(handler: Handler): Handler;
  handle(request: number): string;
}

abstract class AbstractHandler implements Handler {
  private nextHandler: Handler;

  public setNext(handler: Handler): Handler {
    this.nextHandler = handler;
    return handler;
  }

  public handle(request: number): string {
    if (this.nextHandler) {
      return this.nextHandler.handle(request);
    }
    return null;
  }
}

class FizzBuzz extends AbstractHandler {
  public handle(value: number): string {
    if (value % 3 === 0 && value % 5 === 0) {
      return "FizzBuzz";
    }
    return super.handle(value);
  }
}

class Fizz extends AbstractHandler {
  public handle(value: number): string {
    if (value % 3 === 0) {
      return "Fizz";
    }
    return super.handle(value);
  }
}

class Buzz extends AbstractHandler {
  public handle(value: number): string {
    if (value % 5 === 0) {
      return "Buzz";
    }
    return super.handle(value);
  }
}

class Value extends AbstractHandler {
  public handle(value: number): string {
    return value.toString();
  }
}

export const fizzBuzz = (value: number) => {
  const fizzBuzz = new FizzBuzz();
  const fizz = new Fizz();
  const buzz = new Buzz();
  const defaultValue = new Value();

  fizzBuzz
    .setNext(fizz)
    .setNext(buzz)
    .setNext(defaultValue);
  return fizzBuzz.handle(value);
};

export const fizzBuzzLogger = (range: number) => {
  const values = [];
  for (let value = 0; value <= range; value++) {
    values.push(fizzBuzz(value));
  }
  return values;
};
``` 

### 004-fizzbuzz-chain-responsibility.spec.ts

```typescript
import { fizzBuzz, fizzBuzzLogger } from "./003-fizzbuzz-chain-responsibility";

describe("fizzBuzzChainResponsibility", () => {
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
    expect(result).toMatch("1");
  });
  it.each`
    result               | expected
    ${fizzBuzzLogger(5)} | ${"FizzBuzz"}
    ${fizzBuzzLogger(5)} | ${"Fizz"}
    ${fizzBuzzLogger(5)} | ${"Buzz"}
    ${fizzBuzzLogger(5)} | ${"1"}
  `("Should return an array containing $expected", ({ result, expected }) => {
    expect(result).toContain(expected);
  });
});
```