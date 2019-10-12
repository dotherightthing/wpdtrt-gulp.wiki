* File: `./gulp-modules/documentation.js`
* Task: `yarn run docs`

## Description

Generates documentation from Natural Docs comments in JavaScript and PHP files.

## Prerequisites

### 1. NaturalDocs config

* Template: [`Project.txt`](https://github.com/dotherightthing/generator-wpdtrt-plugin-boilerplate/blob/master/generators/app/templates/config/naturaldocs/Project.txt) (`generator-wpdtrt-plugin-boilerplate`)
* Save to: `./config/naturaldocs/Project.txt`
* Usage:
  * Replace `<%= nameFriendly %>` with your human readable project name
  * Replace `<%= defaultVersion %>` with the project version
  * Replace `<%= authorName %>` with your name

### 2. Empty `docs` folder

```
docs
  .gitkeep
```

### 3. `.gitignore` settings

```
config/naturaldocs/Working Data
Natural Docs
docs/*
!docs/.gitkeep
```

### 4. NaturalDocs comments

See [Natural Docs style guide](https://gist.github.com/dotherightthing/e02e2651dd3f2e4bd1f667717b2ce73c).