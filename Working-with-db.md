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
Create file `prisma/schema.prisma`
