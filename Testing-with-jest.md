# Testing with Jest
* Jest
* TypeScript

## Step 1 :: Install
```
npm install -D jest @types/jest ts-jest ts-node
```

## Step 2 :: Config Jest and TypeScript in file `jest.config.ts`
Create with jest
```
npx jest --init
```

File jest.config.ts
```
import type {Config} from '@jest/types';
// Sync object
const config: Config.InitialOptions = {
  moduleDirectories: ['node_modules', 'src'],
  verbose: true,
  transform: {
  '^.+\\.tsx?$': 'ts-jest',
  }
};
export default config;
```

## Step 3 :: Create production code in `/src/hello.ts`
```
export const sayHi = () => {
    return "Hello world!";
}
```

## Step 4 :: Create test code in `/tests/hello.test.ts`
```
import { sayHi } from "hello";

test('Hello world with sayHi', () => {
    expect(sayHi()).toBe("Hello world!");
});
```

Run test
```
npm test
```

## Step 5 :: Config file `tsconfig.json`
```
{
  "compilerOptions": {
    "baseUrl": "./src",
    "paths": {
      "*": ["*"]
    },
```

## Step 6 :: Run test with test coverage
File jest.config.ts
```
import type {Config} from '@jest/types';
// Sync object
const config: Config.InitialOptions = {
  moduleDirectories: ['node_modules', 'src'],
  verbose: true,
  transform: {
  '^.+\\.tsx?$': 'ts-jest',
  },
  collectCoverage: true,
  coverageReporters: ['json', 'lcov', 'text', 'clover'],
};
export default config;
```

Run test with test coverage
```
npm test
```
