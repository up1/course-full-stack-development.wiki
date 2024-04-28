# Working with db
* [Prisma](https://www.prisma.io/)
* Database :: SQLite

## Step 1 :: Install prisma
```
npm i -D prisma 
npm i -S @prisma/client
```

## Step 2 :: Setup Prisma
* Database = sqlite

```
npx prisma init --datasource-provider sqlite
```
Create files
* prisma/schema.prisma
* .env

## Step 3 :: Edit [prisma schema](https://www.prisma.io/docs/orm/prisma-schema)
* Table : Post and Comment

```
datasource db {
  provider = "sqlite"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model Post {
  id         Int      @id @default(autoincrement())
  title      String
  content    String
  likesCount Int      @default(0)
  createdAt  DateTime @default(now())
  updatedAt  DateTime @updatedAt

  // Relations
  comments Comment[]
}

model Comment {
  id        Int      @id @default(autoincrement())
  content   String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  // Relations
  post   Post @relation(fields: [postId], references: [id])
  postId Int
}
```

## Step 3 :: Database migration

Edit file `package.json`
```
"scripts": {
    "db:migrate": "npx prisma migrate dev --name user-entity --create-only && npx prisma generate",
    "db:push": "npx prisma db push"
  }
```

Run to migrate database
```
npm run db:migrate
```

Create migration files in `prisma/migrations`

Run to push the prisma schema to database
```
npm run db:push
```

View tables in database
```
npx prisma studio
```


### Generate DBML from prisma schema
* [Prisma DBML Generator](https://www.npmjs.com/package/prisma-dbml-generator)

Install
```
npm install -D prisma-dbml-generator
```
Add generator in file `prisma.schema`
```
generator dbml {
  provider = "prisma-dbml-generator"
}
```
Run to generate DBML from schema
```
npx prisma generate
```

Create DBML in `./prisma/dbml`


## Step 4 :: Create post controller
* Create a new post
* Get all posts

File `post.controller.ts`
```
import { Request, Response } from 'express';
import prisma from '../client';

prisma.$connect();

async function createBlogPost(req: Request, res: Response) {
  try {
    const { title, content } = req.body;
    const newBlogPost = await prisma.post.create({
      data: {
        title,
        content,
      },
    });
    res.status(200).json(newBlogPost);
  } catch (e) {
    res.status(500).json({ error: e });
  }
}

const getBlogPosts = async (req: Request, res: Response) => {
  try {
    const blogPosts = await prisma.post.findMany();
    res.status(200).json(blogPosts);
  } catch (e) {
    res.status(500).json({ error: e });
  }
};

export default {
  createBlogPost,
  getBlogPosts,
};
```

File `client.ts`
```
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient();
export default prisma;

```


## Step 5 :: Create router
```
import express from 'express';
import PostController from './controllers/post.controller';

const app = express();
app.use(express.json());
app.get('/', (req, res) => {
  res.json({
    message: 'Hello World from TypeScript',
  });
});

app.post('/posts', PostController.createBlogPost);
app.get('/posts', PostController.getBlogPosts);

// Catch unregistered routes
app.all('*', (req, res) => {
  res.status(404).json({ error: `Route ${req.originalUrl} not found` });
});

export default app;
```

## Step 6 :: Testing with Success cases
* Postman
* Jest + SuperTest

### Testing with Jest + SuperTest

Success test cases in file `post.api.test.ts`
```
import request from 'supertest';

import app from '../src/app';

test('GET /posts :: Success to get all posts', async () => {
  const response = await request(app).get('/posts');
  expect(response.status).toBe(200);
  expect(Array.isArray(response.body)).toBe(true);
});

test('POST /posts :: Create a new post', async () => {
  const response = await request(app)
    .post('/posts')
    .send({
      title: 'title',
      content: 'content',
    });

  expect(response.status).toBe(200);
  expect(response.body).toHaveProperty('title', 'title');
  expect(response.body).toHaveProperty('content', 'content');
});
```

## Step 7 :: Testing with Failure cases

Failure test cases in file `post.api.failure.test.ts`

Create a new posts with 500 (data invalid)
```
test('POST /posts :: Create a new post with error = 500', async () => {
  const response = await request(app)
    .post('/posts')
    .send({
      title: 'title',
      // Simulate invalid data
      content: undefined,
    });

  expect(response.status).toBe(500);
  expect(response.body).toHaveProperty('error');
});
```

Get all posts with 500
```
import request from 'supertest';
import app from '../src/app';

jest.mock('../src/client', () => ({
  __esModule: true, // this property makes it work
  default: {
    $connect: jest.fn(),
    post: {
      findMany: jest.fn().mockImplementation(() => {
        throw new Error('Database error');
      }),
    },
  },
}));

test('GET /posts :: Get all posts with error = 500', async () => {
  const response = await request(app).get('/posts');
  expect(response.status).toBe(500);
  expect(response.body).toHaveProperty('error');
});
```

## Step 8 :: Refactoring code
* Controller => receive request and return response
* Repository => manage data from database

Create file `repositories/post.repository.ts`
```
import prisma from '../client';

prisma.$connect();

interface Post {
  id: number;
  title: string;
  content: string;
  createdAt: Date;
  updatedAt: Date;
}

interface IPostRepository {
  createPost(title: string, content: string): Promise<Post>;
  getPosts(): Promise<Post[]>;
}

class PrismaPostRepository implements IPostRepository {
  async createPost(title: string, content: string): Promise<Post> {
    try {
      const post = await prisma.post.create({
        data: {
          title,
          content,
        },
      });
      return post;
    } catch (error) {
      throw new Error('Error creating post');
    }
  }

  async getPosts(): Promise<Post[]> {
    try {
      const posts = await prisma.post.findMany();
      return posts;
    } catch (error) {
      throw new Error('Error getting posts');
    }
  }
}
export default {
  PrismaPostRepository,
};
```

Edit file `controllers/post.controller.ts`
```
import { Request, Response } from 'express';
import repository from '../repositories/post.repository';

async function createBlogPost(req: Request, res: Response) {
  try {
    const { title, content } = req.body;
    // Call repository to create a new blog post
    const postRepository = new repository.PrismaPostRepository();
    const newBlogPost = await postRepository.createPost(title, content);
    res.status(200).json(newBlogPost);
  } catch (e) {
    res.status(500).json({ error: e });
  }
}

const getBlogPosts = async (req: Request, res: Response) => {
  try {
    // Call repository to get all blog posts
    const postRepository = new repository.PrismaPostRepository();
    const blogPosts = await postRepository.getPosts();
    res.status(200).json(blogPosts);
  } catch (e) {
    res.status(500).json({ error: e });
  }
};

export default {
  createBlogPost,
  getBlogPosts,
};
```

Run all tests (passed)
```
npm test
```

## Step 9 :: Unit testing for repository

File post.repository.test.ts
```
import repo from '../src/repositories/post.repository';

jest.mock('../src/repositories/post.repository', () => ({
  PrismaPostRepository: jest.fn().mockImplementation(() => ({
    createPost: jest.fn().mockResolvedValue({
      id: 1,
      title: 'Test Title',
      content: 'Test Content',
      createdAt: new Date(),
      updatedAt: new Date(),
    }),
    getPosts: jest.fn().mockResolvedValue([
      {
        id: 1,
        title: 'Test Title',
        content: 'Test Content',
        createdAt: new Date(),
        updatedAt: new Date(),
      },
    ]),
  })),
}));

describe('Post Repository', () => {
  const postRepository = new repo.PrismaPostRepository();

  it('should create a post', async () => {
    const post = await postRepository.createPost('Test Title', 'Test Content');
    expect(post).toHaveProperty('id');
    expect(post).toHaveProperty('title', 'Test Title');
    expect(post).toHaveProperty('content', 'Test Content');
  });

  it('should get posts', async () => {
    const posts = await postRepository.getPosts();
    expect(posts).toHaveLength(1);
    expect(posts[0]).toHaveProperty('id');
    expect(posts[0]).toHaveProperty('title', 'Test Title');
    expect(posts[0]).toHaveProperty('content', 'Test Content');
  });
});
```


