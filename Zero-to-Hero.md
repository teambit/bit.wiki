This tutorial will take you from zero knowledge in Bit to:
* Creating a reusable code component, written in [Flow](https://flowtype.org).
* Test component using [Mocha](https://mochajs.org) and [Chai](https://chaijs.com).
* Use the component in your code. 
* Export component to [bitsrc.io](https://bitsrc.io).
* Reuse your component in another project.

### Prerequisites
1. [Install bit on your computer](install).
2. Sign up to [bitsrc.io](https://bitsrc.io).
3. [Create an upload SSH public key](manage-ssh-keys) to your BitSrc account.
4. Bonus - do the [hello world](hello-world) tutorial.

## Initialize a new Bit scope
All projects that use Bit, must have a local scope. This scope will manage all the components your project requires and uses.

To create a local scope:

1. Open a terminal application.
2. Create a directory for your project, and init a new scope for it (you can do the same for your other projects later on, we are now working on our new zero-to-hero project)
```sh
mkdir zero-to-hero
cd zero-to-hero
bit init
```
3. Run `bit status` to see the state of the scope.

We now have a local scope ready to host reusable code components for our project!

## Setting up your project default environments
In our project, we will work with Flow and test with Mocha. This means that we want all our components to have these settings as default so that your scope will know how to run each component.

You can read more about this feature in the [environments](Artifacts#environments) section.

1. Import the [Flow environment](https://bitsrc.io/bit/envs/compilers/flow) to your local scope, and set it as default to all newly created components:
  `bit import bit.envs/compilers/flow --compiler --save`
2. Import the [Mocha environment](https://bitsrc.io/bit/envs/testers/mocha) to your local scope, and set it as default to all newly created components:
  ` bit import bit.envs/testers/mocha --tester --save`

## Create a reusable code component
For this example, let's create a Javascript code component that performs a very simple task: verifying if a variable is a string.

1. Create a new component - `bit create --specs is-string`
2. This creates the directory structure for our new component in the [inline_directory]() folder.
3. Open the impl.js file that was created for the component: `open inline_components/global/is-string/impl.js`
4. Paste this implementation to the file:
```js
/**
 * determines whether `val` is a string.
 * @param {*} val reference to test.
 * @returns {boolean}
 * @example
 * ```js
 *  isString('') // => true
 *  isString(1) // => false
 * ```
 */
module.exports = function isString(val: string): boolean {
  return typeof val === 'string';
};
```
5. Open the spec.js: `open inline_components/global/is-string/spec.js`
6. Paste this implementation:
```js
import { expect } from 'chai';

const isString = require(__impl__);

describe('#isString()', () => {
  it('should return true if `foo` is passed', () => {
    expect(isString('foo')).to.equal(true);
  });
});
```

Alright! now our component is implemented. The next thing we want to do is to build it and run its tests.

1. Run `bit build is-string --inline` - to build the component.
2. `bit test is-string --inline` will test, and output the results.

Yay! Our component is working!

## Using a code component in your project
Now that you have `is-string` working, the next thing to do is use it in your code.

To do so we will need to install Bit's JS driver, require it in your code, and use the component.

1. Install bit-js - `npm install bit-js --save`
2. Create a file - `touch index.js`
3. Open the file, and add these lines:
```js
const bit = require('bit-js');
const isString = bit('is-string');
console.log(isString('hi there'));
```
4. Now simply run the application `node index.js`

## Commit your code
To truly make the code component a different entity from your project, you need to commit the changes from your inline_components (well, from your project) to your local scope.

1. `bit commit is-string 'initial commit'`
2. You can view the component you just added to your scope: `bit show @this/is-string`
3. Use `bit status` to get a clear view of all components in your local scope.

* `@this`, is the local scope annotation. That means when you want to refer to your local scope, you can use `@this` instead the real scope name (located in the scope.json file under the .bit directory)

## Export code component
What is the use of creating a reusable code component, if we are not exporting it to a place where other people can use it?

1. Head to [bitsrc.io](https://bitsrc.io) and create a new scope.
2. Export the component to the remote scope `bit export @this/is-string <username>.<scopename>`
3. Browse to the scope you added the component to, and see the component:
  * All docs from code are formatted and are presented on the component page.
  * Tests results summary is listed in a table below the docs.
  * Head over to the 'code' tab to view the component's code and tests.

## Modify
Now you see that the specs are a crucial part of a component's identity - let's add more tests to the component, to show people that this is the best way to validate strings!

To add tests, we need to modify the component and then export it again.

1. To set a component for modification, we need to ask Bit to move it to the `inline_components` directory.
  `bit modify <username>.<scopename>/is-string`
2. Now open the specs file, and add these additional tests
```js
it('should return false if `1` is passed', () => {
  expect(isString(1)).to.equal(false);

it('should return false if `[]` is passed', () => {
  expect(isString([1]])).to.equal(false);
```
3. Rerun all tests, to validate that they pass - `bit test -i is-string`
4. Now we need to commit our changes - `bit commit is-string 'add some more tests'`
5. Finally, re-export the component - `bit export @this/is-string <username>.<scopename>`

*Notice that the version has been updated automatically, you can learn more about bit versioning in [versioning](Advanced#versioning).

Open your browser, and view the component. You will see two more tests passed in the documentation section :)

## Reuse in another project
By now you should be a master of creating code components. So let's start to use them in another project!

We'll start by creating another project, initialize a Bit scope, import a component, and use it in our code.

1. Create a new project folder.
2. Initialize a new scope - `bit init`
3. Install the bit-js driver - `npm install bit-js -s`
4. Import and save the `is-string` component you just created - `bit import --save <username>.<scopename>/is-string`
5. Create a new file - `touch index.js`
6. Add the following code to the file
```js
const bit = require('bit-js');
const isString = bit('is-string');
console.log(isString('hi there'));
```
7. Run the application - `node index.js`

Hoorah! you are now a Bit-Hero!!!