# Setting up the Node Directory

## Initalise the project

```
mkdir web-app-project
cd web-app-project
npm init -y
```

## Install Dependencies

Ramda for functional utilites and Mocha for testing.

```
npm install ramda
npm install --save-dev mocha jsdoc
```

## create Directory Structure

```
mkdir web-app
cd web-app
mkdir assets tests
touch index.html main.js ramda.js default.css
cd..

```

## Create Configuration files

```
touch .gitignore .mocharc.json jsdoc.json README.md
```

### Manually add content to these files

`.gitignore`:

```
node_modules/
```

`.mocharc.json`:

```
{
  "spec": "web-app/tests/**/*.js"
}
```

`jsdoc.json`:

```
{
  "source": {
    "include": ["web-app"]
  },
  "opts": {
    "destination": "./docs"
  }
}

```
