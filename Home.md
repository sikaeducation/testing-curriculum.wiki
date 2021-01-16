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

Run the file, read the results.

* Mocha

Mocha was, by far, the most popular JS test runner for years. It helps you structure and group your tests, and gives you some helpful utilities for running code before or after them.

```js
// BDD Style
describe("A group of tests", () => {
  beforeEach(() => {
    // Code runs before each test
  })
  it("is a test", () => {
    // assertions go here
  })
  it("is another test", () => {
    // assertions go here
  })
})

// TDD Style
context("Another group of tests", () => {
  test("is also a test", () => {
    // assertions go here
  })
})
```

Mocha has a bunch of "reporters" for formatting the results of tests too.

Mocha starts to introduce a little bit of "magic": `describe`, `it`, `context`, `test`, `before`, `beforeEach`, etc. aren't imported- they're just globally injected into the environment when the `mocha` command is run.

* Jest

Jest was an attempt to make an all-in-one testing tool. The problem with JS testing was that writing tests had increasingly come to rely on installing Mocha, Chai, Sinon, and a bunch of plugins. Also, the Chai `expect` grammar was difficult to learn. Jest was designed to be an all-in-one tool that could replace all of them while being familiar to existing users:

```js
describe("A group of tests", () => {
  it("is a test", () => {
    expect(1).toBe(1)
  })
  it("is another test", () => {
    const mockFunction = jest.fn(() => {})
    mockFunction()
    expect(mockFunction).toHaveBeenCalledTimes(1)
  })
})
```

Check the [Jest matcher API](https://jestjs.io/docs/en/expect) for more.

Jest also comes with a tool for rendering individual pieces of a UI, taking snapshots of them, and comparing the current state of the UI to the snapshot. This is for testing that something hasn't visually changed.

* Cypress

Cypress was _also_ an attempt to make an all-in-one testing tool inspired by Mocha+Chai+Sinon, but for the browser rather than JavaScript. Previously, browser-testing was done with Selenium (which is clunky, slow, and Java-based, although still probably the most comprehensive browser testing tool). Cypress borrowed ideas liberally from Mocha, Chai, and Sinon, and introduced a lot of power abstractions.

```js
describe("A group of tests", () => {
  beforeEach(() => {
    cy.vist("/") // Go to the configured root URL of your app
  })
  it("loads with a headline", () => {
    cy.get("h1").should("have.text", "Here's the new today")
  })
})
```

The most confusing thing about Cypress is that it uses a lot of magic. Things that are naturally async look syncronous in Cypress, and things like saving variables doesn't work the way you might think:

```js
// Wrong
const heading = cy.get("h1")
heading.should("exist")
heading.should("have.text", "Hi!")

// Right
cy.get("h1").as("heading").should("exist")
cy.get("@heading").should("exist")
```

It also can be tricky to configure.

* Jasmine & Karma

Jasmine was an earlier attempt to have an all-in-one testing unit testing framework. It's technically a "testing framework" rather than a test runner, since it doesn't come with its own runner. It uses the `describe`/`it` style, use the same kind of simplified assertions as Jest. In fact, it can be hard to tell the difference between a lot of Jest and Jasmine tests. There are some performance differences between Jasmine and Jest (Jasmine does faster sync tests but slower async tests). Jasmine has no dependencies. It's common to see Jasmine used in Angular and Ember apps since it's bundled by default with their CLI tools.

```js
describe("A group of tests", () => {
  it("is a test", () => {
    expect(1).toBe(1)
  })
})
```

Karma is a frequent companion to Jasmine, and spawns browser instances to run test code in, auto-refreshes, etc. It's the true test runner.

### Differentiate between TDD and BDD

TDD came from Kent Beck and the XP community circa 1999. It's where the mantra "red-green-refactor" comes from, referring to writing a failing test, making it pass, and then cleaning up your code. It's a powerful tool for quality, but is still fundamentally based on writing code to pass a technical "spec" that dictates how the software should work.

BDD came from Dan North circa 2009. It refocuses the attention from how software works to what it does, and incorporates the business domain as well. You come up with plain-language examples about how the software should work that non-technical stakeholders can easily understand, you make those the tests, and then use them to guide development. It's an extension of TDD, not a replacement for it. BDD is used to guide stakeholder conversations and craft high-level tests. With those in place, you use regular TDD practices with low-level tests to make your high-level tests pass.

BDD acceptance tests are generally written in the format: "Given [starting state], When [action is taken], Then [ending state]".

### Write double-loop tests

Also called "outside-in" testing. Double-loop testing is when you write a higher-level test, and to get it to pass you need to write code that should _also_ be tested, so you write those tests and start the cycle over again. When all of your lower-level tests pass, your higher-level tests should pass as well.

This is frequently used to tighten the feedback loop while testing. High-level tests can take a long time to make pass (~hours), and ideally the red-green-refactor cycle is in ~minutes.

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

