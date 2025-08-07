# Week1 Notes

## Contents
- [Setting up the environment](#setting-up-the-environment)
- [Testing the setup](#testing-the-setup)



## Setting up the environment

### Checklist
The [Week 1](https://github.com/fourier-space/Computing-2-Week-1) Repository
has a checklist seen here:

* [ ] Install Node.js.
  * [ ] Install JSLint package globally.
  * [ ] Install JSDoc package globally.
* [ ] Install and configure Firefox Developer Edition.
  * [ ] Install AXE extension.
* [ ] Install VS Code.
  * [ ] Install Debugger for Firefox extension.
  * [ ] Install JSLint extension.
  * [ ] Install Mocha Test Explorer extension.
* [ ] GitHub.
  * [ ] Create your own GitHub Account.
  * [ ] Accept the GitHub Classroom coursework assignment.
* [ ] Set Up VSCode.
  * [ ] Create a new folder for Computing 2.
  * [ ] Clone this week's repo (this one) into your workspace.
  * [ ] Clone your assignment repo into your workspace.
* [ ] Check you can run the module sample web app.
  * [ ] Install local dependencies with `npm install`
  * [ ] Web app can be run in the browser.
  * [ ] Web app reverses text (JavaScript modules load correctly)
  * [ ] Unit tests appear in VSCode sidebar.
  * [ ] JSLint warning appears in `Reverse.test.js`.
  * [ ] JSDoc compiles.
  * [ ] JSDoc output can be viewed in the browser.

### Node.js
Node.js is a platform for server-side JavaScript applications. It comes with a package manager, npm (Node Package Manager), which can be used to install dependencies and also provides an interactive shell for quick testing of JavaScript snippets. <br>

Downloaded and installed from: https://nodejs.org/en/

To test Node.js is installed, type `node -v` into a terminal

#### JSLint extension
The house style for the project is that it passes JSLint without error. Its recommend to use with VSCode to automatically check code and annotate errors. <br>

Globally install the JSLint npm package (`-g` globally installs the package on the system instead of just the current project folder.)

`npm install -g jslint`

Then install the JSLint extension for VSCode.
Configure the extension settings, and add the following to settings.json
`Ctrl-Shift-P » Preferences: Open User Settings (JSON)`

```
    "jslint.version": "es6",
    "jslint.options": {
        "browser": true,
        "devel": true,
        "node": true,
        "predef": ["describe", "it"]
    },
    "jslint.exclude": {
        "**/node_modules/**": true
    }
```
#### JSDoc
JSDoc will be used to build documentation for the code. Globally installed with npm.

`npm install -g jsdoc`

### Mocha Test Explorer
This framework allows us to use unit tests.<br>

Install this extension. <br>

Each project with tests will need a `.mocharc.json` file to let it know which tests to select.
Once the workspace is set up, this template is used.
````
{
    "spec": "./**/tests/*.test.js"
}
````
Which will look for all files named `[something].test.js` in any folder that is named `tests`.

## Testing the setup

Checked to make sure every was installed correctly and that everything was working as expected. 

*End of week1 notes*
