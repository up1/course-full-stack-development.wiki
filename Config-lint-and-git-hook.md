# Setup Eslint Prettier and Husky in Node JS Typescript Project


## Step 1 :: Install depednencies
* eslint
* typescript-eslint
* eslint-config-airbnb
* @typescript-eslint/eslint-plugin

```
npm init
tsc --init

npm install --save-dev eslint @eslint/js typescript typescript-eslint
npm install --save-dev eslint-config-airbnb
npm install --save-dev @typescript-eslint/eslint-plugin
```

## Step 2 :: Create and config file `.eslintrc`
```
{
    "parser": "@typescript-eslint/parser",
    "extends": [
        "airbnb/base",
        "plugin:@typescript-eslint/recommended",
        "plugin:import/errors",
        "plugin:import/warnings",
        "plugin:import/typescript"
    ],
    "parserOptions": {
        "ecmaVersion": 2018,
        "project": "./tsconfig.json"
    },
    "rules": {
        "semi": ["error", "always"],
        "object-curly-spacing": ["error", "always"],
        "camelcase": "off",
        "@typescript-eslint/explicit-function-return-type": "off",
        "@typescript-eslint/no-explicit-any": 1,
        "@typescript-eslint/no-inferrable-types": [
            "warn",
            {
            "ignoreParameters": true
            }
        ],
        "no-underscore-dangle": "off",
        "no-shadow": "off",
        "no-new": 0,
        "@typescript-eslint/no-shadow": ["error"],
        "@typescript-eslint/no-unused-vars": "warn",
        "quotes": [2, "single", { "avoidEscape": true }],
        "class-methods-use-this": "off",
        "import/extensions": [
            "error",
            "ignorePackages",
            {
            "js": "never",
            "jsx": "never",
            "ts": "never",
            "tsx": "never"
            }
        ]
    }
}
```

## Step 3 :: Create and config file `.eslintignore`
```
# /node_modules/* in the project root is ignored by default
/node_modules/*

# build artefacts
dist/*
build/*
coverage/*

# data definition files
**/*.d.ts

# 3rd party libs
/src/public/

# custom definition files
/src/types/
```

## Step 4 :: Edit file `package.json`
```
"scripts": {
    "lint": "eslint src/**/*.ts",
    "lint-fix": "eslint --fix src/**/*.ts"
}
```
Run
```
npm run lint
npm run lint-fix
```

## Step 5 :: Install Prettier in project
* prettier
* eslint-config-prettier
* eslint-plugin-prettier

```
npm install -save-dev prettier
npm install -save-dev eslint-config-prettier
npm install -save-dev eslint-plugin-prettier
```

## Step 6 :: Create and config file `.prettierrc`
```
{
    "bracketSpacing": true,
    "printWidth": 80,
    "proseWrap": "preserve",
    "semi": true,
    "singleQuote": true,
    "trailingComma": "all",
    "tabWidth": 4,
    "useTabs": true,
    "parser": "typescript",
    "arrowParens": "always",
    "requirePragma": true,
    "insertPragma": true,
    "endOfLine": "lf",
    "overrides": [
        {
            "files": "*.json",
            "options": {
                "singleQuote": false
            }
        },
        {
            "files": ".*rc",
            "options": {
                "singleQuote": false,
                "parser": "json"
            }
        }
    ]
}
```

## Step 7 :: Edit file `.eslintrc`
* Add prettier as a plugin in ESLint
```
{
    "parser": "@typescript-eslint/parser",
    "extends": [
        "airbnb/base",
        "plugin:@typescript-eslint/recommended",
        "plugin:import/errors",
        "plugin:import/warnings",
        "plugin:import/typescript",
        "prettier"
    ],
    "parserOptions": {
        "ecmaVersion": 2018,
        "project": "./tsconfig.json"
    },
    "plugins": ["prettier"],
    "rules": {
        "prettier/prettier": ["error"],
        "semi": ["error", "always"],
        "object-curly-spacing": ["error", "always"],
        "camelcase": "off",
        "@typescript-eslint/explicit-function-return-type": "off",
        "@typescript-eslint/no-explicit-any": 1,
        "@typescript-eslint/no-inferrable-types": [
            "warn",
            {
            "ignoreParameters": true
            }
        ],
        "no-underscore-dangle": "off",
        "no-shadow": "off",
        "no-new": 0,
        "@typescript-eslint/no-shadow": ["error"],
        "@typescript-eslint/no-unused-vars": "warn",
        "quotes": [2, "single", { "avoidEscape": true }],
        "class-methods-use-this": "off",
        "import/extensions": [
            "error",
            "ignorePackages",
            {
            "js": "never",
            "jsx": "never",
            "ts": "never",
            "tsx": "never"
            }
        ]
    }
}
```

## Step 8 :: Create and config file `.prettierignore`
```
# Ignore artifacts:
build
dist
coverage

# Ignore all HTML files:
*.html

.gitignore
.prettierignore
```

## Step 9 :: Edit file `package.json`
```
"scripts": {
    ...
    "pretty": "prettier --write 'src/**/*.ts'"
}
```
Run
```
npm run pretty
```

## Step 10 :: Git hooks with [Husky](https://github.com/typicode/husky)

### Install
```
npm install -save-dev husky
```

### Edit file `package.json`
```
"scripts": {
    ...
    "prepare": "husky init",
    "precommit": "npm run lint-fix && npm run pretty",
    "prepush": "npm run lint"
}
```
Run
```
npm run prepare
```

Output :: folder `.husky` created

### Add the git hooks Actions

Edit file `.husky/pre-commit`
```
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

npm run precommit
```

Edit file `.husky/pre-push`
```
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

npm run prepush
```

Change permission
```
chmod ug+x .husky/*
chmod ug+x .git/hooks/*
```