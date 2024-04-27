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
