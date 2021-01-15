## What is testing?

## Learning Objectives

### Determine what tests to write given a problem

### Identify useless tests

### Compare and contrast different testing frameworks

Testing tools usually fall on a couple of different spectrums:

* Very narrow scope (eg. chai-as-promised) to very comprehensive scope (eg. Jest)
* BDD (eg. Jasmine) to TDD (eg. tape)
* Framework-specific (eg. Protractor) to language-agnostic (eg. Cypress)
* For small/fast tests (eg. Mocha) to big/slow tests (eg. Selenium)

The general shape of all automated test workflows goes something like this:

1. Pull in the system you want to test (either by something like a module import, or by subclassing something, or by running a server)
2. Write test code that uses the system
3. Run an application that runs your test code
4. If your test code throws an error, the test fails. Otherwise, it passes.

Here are a couple of categories of tools to consider:

#### Assertion Libraries

Assertion libraries give you expressive ways to throw errors. The range from the simple:

```node
const assert = require("assert") // This is built into node

assert.equal(1, 1) // Nothing happens
assert.equal(1, 2) // Throws an error
```

To the sublime:

```node
const { expect } = require("chai")

const one = Promise.resolve(1)

expect(one).to.eventually.equal(1) // Nothing happens
expect(one).to.eventually.equal(2) // Throws an error
```

**All assertion libraries, regardless of the language, fundamentally do the same thing**: They all say whether or not a value should throw an error.

Chai has historically dominated this space in the JS world, and it's been influential elsewhere. Chai ships with 3 broad families of assertion style:

##### TDD

This comes from `chai.assert`. These make assertions about values from the system's perspective:

```js
assert.equal(1, 1)
assert.deepEqual({}, {})
assert.typeOf("Hi", "string")
assert.ok(true)
```

##### BDD / Expect

This comes from `chai.expect`. These make assertions about values from the coder's perspective:

```js
expect(1).to.equal(1)
expect(1).to.not.equal(2)
expect({}).to.deep.equal({})
```

Chai's BDD syntaxes (both `expect` and `should`) use a relatively complex grammar that takes a while to get used to. Keywords come in 3 categories:

* Assertions - These are the actual comparison you're making (`equal`, `gte`, `match`, `include`, `property`)
* Flags - These modify assertions (`not`, `deep`)
* Chainers - These do absolutely nothing, but they make the assertion easier to read like a human (`to`, `be`, `have`).

The [whole list is on the Chai site](https://www.chaijs.com/api/bdd/). Here's a talk that explores the grammar style more: [Intro to BDD Syntax](https://kylecoberly.com/talks/intro-to-bdd-syntax/)

##### BDD / Should

This comes from `chai.should`. It works a lot like `expect`, but it actually modifies the prototypes of your objects:

```js
// chai.expect
expect(1).to.equal(1)

// chai.should
1.should.equal(1)
```

Modifying the prototype is a little dangerous, because you just have to hope real hard that none of your objects have a `should` method that's getting overridden:

```js
const ifSick = {
  should(stayHomeOrNot){
    this.stayHomeOrNot = stayHomeOrNot
  }
}

ifSick.should("stay home") // Oh no! `should` was overridden by chai!

ifSick.stayHomeOrNot.should.equal("stay home") // `undefined`
```

Even though this is obviously pretty rare, modifying prototypes of objects you don't own is heavily frowned upon.

#### Test Doubles

#### Test Runners

### Differentiate between TDD and BDD

### Write double-loop tests

### Compare and contrast testing strategies

* Testing Pyramid
* Double-loop testing
* Red/Green/Refactor
* Test-last
* Mockist
* Domain-driven design
* Trophy testing
* Specification by example/BDD

### Write tests that use time

### Write tests that use random number generation

### Write tests that use networks

### Write tests that use the file system

