If you're hacking on the framework itself (rather than building a VR project that [[uses Primrose|Using Primrose]]), there are a few steps you have to go through, but hopefully they are pretty straight forward.

There is a one-time setup of a few things that have to be installed:

* [Install Node.js](#install-nodejs).
* [Fork the Primrose repository](#fork-primrose).
* [Run `npm install` to install Primrose's dependencies](#install-dependencies).
* [Install Gulp](#install-gulp)

From there, doing work on Primrose follows a few steps:

* [Running a DEV build with Gulp](#run-the-dev-build-script).
* [Making a change](#making-a-change).
* [Making a commit](#making-a-commit).
* [Making a pull-request](#making-a-pull-request).

## First-time Setup

### Install Node.js

As the [Node.js website](https://nodejs.org) explains:
> Node.js® is a JavaScript runtime built on Chrome's V8 JavaScript engine... Node.js' package ecosystem, npm, is the largest ecosystem of open source libraries in the world

There are a lot of scripts that have to be run to take Primrose's source code and prepare it for running in the browser. We use [Gulp](http://gulpjs.com/) as our task runner. Primrose code starts out as [ECMAScript v6 (ES6)](http://es6-features.org/) code, which is the current latest-and-greatest version of JavaScript, but ES6 isn't fully supported by all browsers yet. So, we have to convert it to ES5--which is nearly ubiquitous--using a tool called [Babel](https://babeljs.io/). Those scripts then get bundled up into a single script file using [Rollup](http://rollupjs.org). The build scripts also build the documentation site, which uses [Pug](https://pugjs.org) for HTML templating and [Stylus](http://stylus-lang.com) for style sheets.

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

### Install Gulp

Finally, the Gulp command needs to be installed as a "global" package, which should look something like this:

````bash
$ npm install --global gulp-cli
...
  `-- yargs@3.32.0
    +-- cliui@3.2.0
    | `-- wrap-ansi@2.1.0
    `-- string-width@1.0.2
      +-- code-point-at@1.1.0
      `-- is-fullwidth-code-point@1.0.0
        `-- number-is-nan@1.0.1
````

## Working on Primrose

Now that the development environment is setup, you can work on making changes to Primrose.

### Run the DEV build script

Everything is setup to run off of the default Gulp script. All you have to do is type `gulp` in your CLI and you should see a printout running through all of the tasks necessary to build the full Primrose site from scratch:

````command-line
$ gulp
[13:09:35] Using gulpfile ~\Documents\VR\test\Primrose\gulpfile.js
[13:09:35] Starting 'PrimroseWithDoc:umd:js:beautify'...
[13:09:35] Starting 'preloader:js:beautify'...
[13:09:35] Starting 'preloader:js:debug'...
[13:09:35] Starting 'Primrose:html:debug'...
[13:09:35] Starting 'Primrose:css:build:debug'...
Writing preloader.js
[13:09:36] Finished 'preloader:js:debug' after 320 ms
[13:09:36] Starting 'watch:preloader:js:debug:only'...
preloader:js:debug:only watching [ 'C:\\Users\\sean\\Documents\\VR\\test\\Primrose\\preloader\\**\\*' ]
[13:09:36] Finished 'watch:preloader:js:debug:only' after 12 ms
[13:09:36] Finished 'preloader:js:beautify' after 613 ms
[13:09:36] Finished 'Primrose:css:build:debug' after 1 s
[13:09:36] Starting 'watch:Primrose:css:build:debug'...
Primrose:css:build:debug watching [ '*.styl', 'doc/**/*.styl' ]
[13:09:36] Finished 'watch:Primrose:css:build:debug' after 29 ms
[13:09:36] Starting 'css'...
[13:09:36] Finished 'css' after 28 μs
[13:09:38] Finished 'PrimroseWithDoc:umd:js:beautify' after 2.62 s
[13:09:38] Starting 'format'...
[13:09:38] Finished 'format' after 4.23 μs
[13:09:38] Starting 'PrimroseWithDoc:umd:js:debug'...
[13:09:39] Finished 'Primrose:html:debug' after 3.33 s
[13:09:39] Starting 'watch:Primrose:html:debug'...
Primrose:html:debug watching [ '*.pug', 'doc/**/*.pug', 'templates/**/*.pug' ]
[13:09:39] Finished 'watch:Primrose:html:debug' after 143 ms
[13:09:39] Starting 'html'...
[13:09:39] Finished 'html' after 1.51 μs
Writing PrimroseWithDoc.js
[13:09:47] Finished 'PrimroseWithDoc:umd:js:debug' after 9.14 s
[13:09:47] Starting 'PrimroseWithDoc:umd:js:post:debug'...
[13:09:47] Finished 'PrimroseWithDoc:umd:js:post:debug' after 126 ms
[13:09:47] Starting 'watch:PrimroseWithDoc:umd:js:post:debug'...
PrimroseWithDoc:umd:js:post:debug watching [ 'C:\\Users\\sean\\Documents\\VR\\test\\Primrose\\src\\**\\*' ]
[13:09:47] Finished 'watch:PrimroseWithDoc:umd:js:post:debug' after 170 ms
[13:09:47] Starting 'js'...
[13:09:47] Finished 'js' after 1.51 μs
[13:09:47] Starting 'default'...
Mode is dev
Serving from directory ..
Listening on port 80
starting insecure server
starting:  explorer http://localhost/Primrose/
[13:09:47] Finished 'default' after 10 ms
````

Some of the things happening here:

* `[13:09:35] Starting 'PrimroseWithDoc:umd:js:beautify'...`: the JavaScript code gets ran through a process to make sure the formatting is consistent and readable.
* `[13:09:35] Starting 'preloader:js:debug'...`: this task translates the code for the [[Preloader]] script from ES6 JavaScript into ES5, and bundles it into a single file.
* `[13:09:35] Starting 'Primrose:html:debug'...`: this task translates the Pug templates into HTML files.
* `[13:09:35] Starting 'Primrose:css:build:debug'...`: this task translates the Stylus templates into CSS files.
Writing preloader.js
* `[13:09:36] Starting 'watch:preloader:js:debug:only'...`: You'll see a number of these tasks that are previous tasks with the prefix "watch:" on the front of them. These tasks watch for changes in files related to those tasks, then trigger those tasks to run again.
* `[13:09:38] Starting 'PrimroseWithDoc:umd:js:debug'...`: this task translates the code for the Primrose itself from ES6 JavaScript into ES5, and bundles it into a single file.
* `[13:09:47] Starting 'PrimroseWithDoc:umd:js:post:debug'...`: this task strips the [[Pliny Documentation]] commands out of the bundled source.
* ````
[13:09:47] Starting 'default'...
Mode is dev
Serving from directory ..
Listening on port 80
starting insecure server
starting:  explorer http://localhost/Primrose/
````: this is the development web server starting. It will automatically start a server listening on port 80 on your machine, and open your browser to view the page.

This whole process may take up to a minute to run when you first start it. Subsequent changes don't have to run the full script, so it won't take a whole minute between changes to run the script. On the first run, once your browser opens, you're ready to start working.

NOTE: if you already have a webserver or other process running that is listening on port 80, then you will see an error message:

````command-line
events.js:160
      throw er; // Unhandled 'error' event
      ^

Error: listen EADDRINUSE :::80
    at Object.exports._errnoException (util.js:1022:11)
    at exports._exceptionWithHostPort (util.js:1045:20)
    at Server._listen2 (net.js:1262:14)
    at listen (net.js:1298:10)
    at Server.listen (net.js:1376:9)
    at module.exports (C:\Users\sean\Documents\VR\Primrose\node_modules\notion-node\index.js:59:15)
    at Gulp.gulp.task (C:\Users\sean\Documents\VR\Primrose\gulpfile.js:125:53)
    at module.exports (C:\Users\sean\Documents\VR\Primrose\node_modules\orchestrator\lib\runTask.js:34:7)
    at Gulp.Orchestrator._runTask (C:\Users\sean\Documents\VR\Primrose\node_modules\orchestrator\index.js:273:3)
    at Gulp.Orchestrator._runStep (C:\Users\sean\Documents\VR\Primrose\node_modules\orchestrator\index.js:214:10)
````

The Gulp process will exit and you won't be able to run the DEV build. Your options are to shut down that other webserver that is listening on port 80, modify the `gulpfile.js` to add a `port` option to the call to `startServer`, or run `gulp debug`, then `gulp js` separately and use your own webserver to view the files.

### Making a change

Start by checking [the Issues List](../issues) for an issue that looks interesting to you. There are [issues for `first-timers-only`](../issues?q=is%3Aissue+is%3Aopen+label%3Afirst-timers-only), and there are [`easy` issues for beginners](../issues?q=is%3Aissue+is%3Aopen+label%3Aeasy). There are also Medium and Hard issues, but I'll assume you wouldn't be reading this document if you were ready to tackle those tasks. Choose the difficultly level that is appropriate for you: if you've never made a Git commit and/or Pull Request before, pick one of the `first-timers-only` tasks. Otherwise, leave those for others to practice on and go straight to `easy`.

### Making a commit

### Making a Pull Request