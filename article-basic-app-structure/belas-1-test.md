# Basic Elm-Like App Structure (BELAS)

## PART I: deriving the app structure

## [PART II: routing](belas-2)

## [PART III: Odds-and-Ends](belas-3)

## Test-Test-Test

Testing -- another aspect I should have emphasized in the prev version of these articles. Our app structure makes for easy testing in layered fashion. In this section we'll see how to:

- use ospec, Mithril's own testing framework
- test `model` (separate from actions and view)
- test `model` + `actions` (separate from view)
- test `model` + `actions` + `view`

### Using ospec

You should read through [ospec's documentation](TBD) for details, but in brief here's how we use it:

- install ospec
- `import` or `require` it, usually aliased to `o`
- `o(description, function)` defines a test
- `o.spec(description, function)` defines a "spec", a container for tests and/or more spec-s; using o.spec() isn't necessary, it just helps w/ modularity
- tests can then be run using the ospec CLI (also named "ospec"), or by calling `o.run()`

### Test `model`

The idea here is simple: calling `createModel()` gives us an initial model; we test that its shape is what we expect. While this is trivial in the app we've been building so far, it comes into its own when the initial model may be the result of an api call + more apriori processing.

In the Flems below note that we're not even using Mithril: just ospec and model.

Here's a [Flems of testing `model`](https://tinyurl.com/y48xb9oo).

### Test `model` + `actions`

This will be just an extension of what we did above in testing model. Here we create a model, create actions, then call various actions methods and, after each, verify that the model is what we expect. Notice we're still not using Mithril.

Stop!

And let's take a moment to appreciate what we've done here: we've tested the model/actions combination, all our tests have passed, and now no matter what the view does, even if its tests fail, we have good confidence that the "brains" of our app, its "business logic", does the right thing.

This is huge!

Here's a [Flems of testing `model` + `actions`](https://tinyurl.com/y6tp93go).

### Test `model` + `actions` + `view`

Testing the whole ball of wax is no more complex, but is possibly more brittle as we tend to edit views frequently. Our approach here is:

- set up model, actions, view
- call an actions-method
- test that what the view renders is what we expect
- rinse/repeat those last 2 items

To "test that what the view renders" we don't go poking through a browser's DOM; we just examine the vnodes that Mithril generates, and we'll do so using [mithril-query](TBD)

_Note: actual what-the-browser-renders tests are also important, of course -- it's what gives us some assurance that different browsers, versions and platforms are doing the right thing._

---

Continue to [PART II: routing](belas-2)
