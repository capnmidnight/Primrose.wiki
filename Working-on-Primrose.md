If you're hacking on the framework itself (rather than building a VR project that [[uses Primrose|Using Primrose]]), there are a few steps you have to go through, but hopefully they are pretty straight forward.

There is a one-time setup of a few things that have to be installed:

* [Install Node.js](#install-nodejs).
* [Fork the Primrose repository](#fork-primrose).
* [Run `npm install` to install Primrose's dependencies](#install-dependencies).

From there, doing work on Primrose follows a few steps:

* [Running a DEV build with Gulp](#run-the-dev-build-script).
* [Making a change](#making-a-change).
* [Making a commit](#making-a-commit).
* [Making a pull-request](#making-a-pull-request).

## First-time Setup

### Install Node.js

As the [Node.js website](https://nodejs.org) explains:
> Node.js® is a JavaScript runtime built on Chrome's V8 JavaScript engine... Node.js' package ecosystem, npm, is the largest ecosystem of open source libraries in the world

There are a lot of scripts that have to be run to take Primrose's source code and prepare it for running in the browser. Primrose code starts out as [ECMAScript v6 (ES6)](http://es6-features.org/) code, which is the current latest-and-greatest version of JavaScript, but ES6 isn't fully supported by all browsers yet. So, we have to convert it to ES5--which is nearly ubiquitous--using a tool called [Babel](https://babeljs.io/).

You don't have to use Node.js for your projects that use Primrose--though you may want to consider it, as there are a plethora of libraries available in NPM (Node Package Manager) that you could use in your project. Primrose is a client-side framework only, meaning all of its code runs in your users' browsers. We just need it to be able to hack on Primrose. 

The build scripts for Primrose run on both v6 and v7 of Node.js. If you have no projects requiring you to use v6, we recommend running v7 to have access to all the latest performance improvements.

### Fork Primrose

### Install Dependencies

## Working on Primrose

### Run the DEV build script

### Making a change

### Making a commit

### Making a Pull Request