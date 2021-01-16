## What is testing?

Tests verify that something does what you think it does.

Some examples of tests:

* Pulling up an app, clicking a button, checking that the right screen loads
* Console logging that a function is getting called
* Checking that something runs without changing another value
* Writing code that automates any of the above

Just about every dev tests their code. It's almost impossible not to! The difference between most devs and a quality-focused engineer is that they're disciplined about their tests and use them to guide their development. They can use tools that help them write more accurate tests and run them automatically, giving them real-time feedback about their code. So why don't more people do it?

* You have to get _fast_ at testing tools. A `console.log` is always going to be right there. If installing and configuring testing tools is awkward, if the syntax requires you to look a ton of stuff up, if you're constantly fighting with the testing tools, you won't use them. Period.
* Most books, blog posts, and advice rely too heavily on unit tests. They're a very valuable piece of the puzzle, but they're so close to the code that they can change really quickly, meaning you throw away tests nearly as quickly as you write them. This can be disheartening.
* It's hard to know what's actually valuable to test. The tests that are easiest to write often are the least useful, and TDD in particular relies on being able to predict what you'll eventually need. This takes some experience.
* There's always more features to write. It's easy to fall into the trap of thinking that testing slows down development. It absolutely does... at first. As soon as the app gets too big too hold the entire thing in your head at the same time, it's the only thing that will enable speed.
* If you're adding the tests to code that already exists, there's a decent chance the code will very difficult to write good tests for. It's difficult to write spaghetti code with tests, and all-too-easy to write it without them.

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

"Call a pure function, pass an argument, assert a return value" is pretty straight-forward stuff to learn. Where people usually start to struggle with testing is when their code relies on stuff like:

* The existence of other objects, functions, or values
* System-level stuff, like time or randomness
* Networks
* File systems

This is where test double libraries shine. The most popular one for JavaScript is [Sinon](https://sinonjs.org/), and it was influential to a lot of other testing tools. There a bunch of different kinds of test doubles, but it's really not important to learn the names of them (a lot of devs call all of them "spies" or "mocks"). You can use them any time you need to:

* Assert that an outside function got called, including a specific number of times or with particular values:

```js
function transformNumbers(numbers, transformer){
  return transformer(numbers)
}

const triple = sinon.fake()

transformNumbers([1, 2, 3], triple) // Run the code

assert.ok(triple.calledWith(1, 2, 3)) // Assert that the fake function was called with 1, then 2, then 3
```

* Give something a fake implementation

```js
const returnsOne = sinon.fake.returns(1)

expect(returnsOne).toEqual(1)
```

* Manipulate time

```js
const clock = sinon.useFakeTimers({
  now: new Date("2/18/1984")
})

expect(whatYearIsIt()).toEqual(1984)

clock.tick(1000 * 60 * 60 * 24 * 365)

expect(whatYearIsIt()).toEqual(1985)
```

* Assert that something was called on a real object (including a system object)

```js
const spy = sinon.spy(Math.sqrt)

getSquareRoot(16)

assert.ok(spy.calledWith(16))
```

#### Test Runners

* Tape

Tape is as minimal a test runner as there is. No magic, nothing injected into the environment, no cool features:

```js
const test = require("tape")

test("#sum(1, 2) returns 3", assert => {
  assert.equal(sum(1, 2))
})
```

* Mocha

Mocha was, by far, the most popular JS test runner for years. It helps you structure and group your tests, and gives you some helpful utilities for running code before or after them. That's really it.

* Cypress
* Jest
* Jasmine
* Karma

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

