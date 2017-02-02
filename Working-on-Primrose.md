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

There are a lot of scripts that have to be run to take Primrose's source code and prepare it for running in the browser. Primrose code starts out as [ECMAScript v6 (ES6)](http://es6-features.org/) code, which is the current latest-and-greatest version of JavaScript, but ES6 isn't fully supported by all browsers yet. So, we have to convert it to ES5--which is nearly ubiquitous--using a tool called [Babel](https://babeljs.io/). Those scripts then get bundled up into a single script file using [Rollup](http://rollupjs.org). The build scripts also build the documentation site, which uses [Pug](https://pugjs.org) for HTML templating and [Stylus](http://stylus-lang.com) for style sheets.

You don't have to use Node.js for your projects that use Primrose--though you may want to consider it, as there are a plethora of libraries available in NPM (Node Package Manager) that you could use in your project. Primrose is a client-side framework only, meaning all of its code runs in your users' browsers. We just need it to be able to hack on Primrose. 

The build scripts for Primrose run on both v6 and v7 of Node.js. If you have no projects requiring you to use v6, we recommend running v7 to have access to all the latest performance improvements.

### Fork Primrose

Got the [Primrose GitHub repository](https://github.com/NotionTheory/Primrose) while logged into your GitHub account and in the upper-right corner of the screen, click the `Fork` button. [GitHub has additional documentation](https://help.github.com/articles/fork-a-repo/) on how to do this.

Don't forget to follow [Step #2: Create a local clone of your fork](https://help.github.com/articles/fork-a-repo/#step-2-create-a-local-clone-of-your-fork).

### Install Dependencies

After you've cloned Primrose to your PC, use your command-line interface to CD into the Primrose directory. From there, run the command:

````command-line
$ npm install
````

If you see the error message:

````command-line
$ npm install
bash: npm: command not found
````

Then you need to return to the step to [install Node.js](#install-nodejs).

If everything worked as expected, you should see a printout like:

````command-line
$ npm install
...
| +-- rollup-plugin-replace@1.1.1
| | +-- magic-string@0.15.2
| | `-- minimatch@3.0.3
| `-- rollup-plugin-uglify@1.0.1
+-- pliny@3.3.5
+-- promise-polyfill@5.2.1
`-- three@0.84.0
````


## Working on Primrose

### Run the DEV build script

### Making a change

### Making a commit

### Making a Pull Request