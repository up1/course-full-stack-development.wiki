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

## Step 4 :: Create post controller
* Create a new post
* Get all posts

File `post.controller.ts`
```
import { Request, Response } from 'express';
import { PrismaClient } from '@prisma/client';

// Connect to database
const prisma = new PrismaClient();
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

## Step 6 :: Testing
* Postman
* Jest + SuperTest


