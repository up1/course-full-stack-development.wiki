# REST API with express
* TypeScript
* Express
* Testing
  * Jest
  * SuperTest

## Step 1 :: Install dependencies
```
npm install -S express
npm install -D @types/express ts-node nodemon
```

## Step 2 :: tsconfig.json
```
npx tsc --init
```

Edit file tsconfig.json
```
{
  "include": ["src"],
  "compilerOptions": {
    "outDir": "./build",
...
```

## Step 3 :: Create server.ts and Run 
```
import express from "express";

const app = express();
const port = 3000;

app.get("/", (req, res) => {
  res.json({
    messgae: "Hello World from TypeScript!",
  });
});

app.listen(port, () => {
  console.log(`Server started at http://localhost:${port}`);
});
```

Run
```
npx ts-node src/server.ts
```

## Step 4 :: Run with nodemon

Edit package.json
```
{
   "scripts": {
    "dev": "npx tsc && node build/server.js”,
    "serve": "nodemon --watch 'src/**/*.ts' --exec ts-node src/server.ts",
},
```

## Step 5 :: Run test with Jest and SuperTest
```
npm install -D jest @types/jest ts-jest ts-node 
npm install -D supertest  @types/supertest
```

## Step 6 :: Refactor code of server.ts

server.ts
```
import app from "./app";
const port = 3000;
app.listen(port, () => {
  console.log(`Server started at http://localhost:${port}`);
});
```

app.ts
```
import express from "express";
const app = express();

app.get("/", (req, res) => {
  res.json({
    message: "Hello World from TypeScript",
  });
});

export default app;
```

## Step 7 :: Create hello.api.ts in `/tests`
```
// Test with supertest
import request from 'supertest';
import app from '../src/app';

test('GET /', async () => {
    const response = await request(app).get('/');
    expect(response.status).toBe(200);
    expect(response.body).toEqual({
        message: 'Hello World from TypeScript'
    });
});
```

Create and edit file `jest.config.ts`
```
import type {Config} from '@jest/types';
// Sync object
const config: Config.InitialOptions = {
  verbose: true,
  roots: ['<rootDir>/tests'],
  transform: {
  '^.+\\.tsx?$': 'ts-jest',
  },
  collectCoverage: true
};
export default config;
```

Run test
```
npm test
```

