Contributing to a2 is easy:

  * Fork a2 on http://github.com/e-ucm/a2
  * Hack away and send a pull request on Github!

### Running & Testing ###

After forking the repository you must execute the following command:
`npm install && npm run fast-setup`.

This will generate the necessary configuration files for running and testing the module.
In order to check if everything works properly you must have [MongoDB](https://www.mongodb.org/) and [Redis](http://redis.io/) daemons running and only then run `npm test`. If all tests are passed you can launch the service with `npm start` and check out `http://localhost:3000` (3000 is the port by default). 

`npm run fast-setup` should have created an administrator with the `root/root`credentials (by default) that you can use to log into the system.

The default values can be changed in the fast-setup.

You should take a look at a more detailed [deployment guide](https://github.com/e-ucm/a2/wiki/Deployment).

### API Changes & Additions ###

If you modify a public API, or add a new one, make sure to correctly document these changes with the [APIDOCJS](http://apidocjs.com/) format, this will automatically generate the [API documentation](https://github.com/e-ucm/a2/tree/gh-pages) when the pull request is merged and will be available [here](http://e-ucm.github.io/a2/).

Don't forget to add the proper tests to the recent changes and additions. Our tests are located in [/tests](https://github.com/e-ucm/a2/tree/master/test) folder and are executed using [mocha](https://mochajs.org/) and [shouldjs](http://shouldjs.github.io/).

Keep in mind that a2 is lincesed under the [Apache 2.0 license](http://en.wikipedia.org/wiki/Apache_License) before you decide to do code contributions.

### JSHint ###

If you work on a2 code, we require you to use the [JSHint rules](https://github.com/e-ucm/a2/blob/master/.jshintrc) located in the root directory of the repository. With WebStorm you can easily enable [JSHint checking](https://www.jetbrains.com/webstorm/help/using-javascript-code-quality-tools.html#d228115e199). You can also execute `npm run lint` to do a fast check and see if everything is ok before sending us the pull request, though `npm test` is preferred.

### Code Style ###

We mostly follow the usual [Node Java Script Style](https://github.com/felixge/node-style-guide#nodejs-style-guide), and so should you.

A few things we'd rather not like to see:

  * Underscores in any kind of identifier
  * [Hungarian notation](http://en.wikipedia.org/wiki/Hungarian_notation)
  * Prefixes for fields or arguments
  * Curly braces on new lines

If you modify an existing file, follow the style of the code in there. Curly braces may be omitted if it does not hurt readability.

If you create a new JavaScript file, please add at least some documentation that explains the usage and scope of the file. You can omit documentation for methods that are self-explanatory.

### Git ###

Pull requests for the master repository will be checked by at least one core contributor before inclusion. We may reject your pull requests to master if we do not deem them to be ready or fitting. Please don't take offense in that case. We need to make sure things stay somewhat sane and stable.

a2 uses a forked public project methodology. [Here is a concise tutorial](https://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project#Forked-Public-Project) to help you get acquainted with the relevant Git commands for this project type. 

Before you leave check out this [Programming Best Practices Quotes](https://github.com/thomasdavis/best-practices) for developers from around the web.