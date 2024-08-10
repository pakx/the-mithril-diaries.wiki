# Basic Elm-Like App Structure (BELAS)

This is part of a [series of articles](Home) on how I've come to use [Mithril](https://mithril.js.org/). This isn't a basic Mithril tutorial -- for that please see Mithril's own excellent [introduction](https://mithril.js.org/index.html#introduction).

This article is split into 3 parts, as follows:

## PART I: deriving the app structure

- [Introduction](#introduction)
- [**Model**: single app-level model](belas-1-model#model-single-app-level-model)
- [**View**: single-point-of-entry idempotent view](belas-1-view#view-single-point-of-entry-idempotent-view)
  - [code listing: `model` + UI-1](belas-1-view#code-listing-model-ui-1)
  - [code listing: `model` + UI-2](belas-1-view#code-listing-model-ui-2)
  - [code listing: `model` + UI-3](belas-1-view#code-listing-model-ui-3)
- [**Actions**: consolidated app actions](belas-1-actions#actions-consolidated-app-actions)
  - [code listing: ... `actions`](belas-1-actions#code-listing-actions)
- [Putting It All Together](belas-1-putting-together#putting-it-all-together)
  - [code listing: putting it all together](belas-1-putting-it-all-together#code-listing-putting-it-all-together)
- [Modules-Modules-Modules](belas-1-esm#modules-modules-modules)
- [Test-Test-Test](belas-1-test#test-test-test)
  - [Using ospec](belas-1-test#using-ospec)
  - [Test `model`](belas-1-test#test-model)
  - [Test `model` + `actions`](belas-1-test#test-model-actions)
  - [Test `model` + `actions` + `view`](belas-1-test#test-model-actions-view)

## [PART II: routing](belas-2)

## [PART III: Odds-and-Ends](belas-3)

---

## Introduction

This is how I structure a single page application using Mithril (^2.0). Some of this derives from long-ago work in VB5; it's hugely informed for more recently [coming from Elm](coming-from-elm).

Component-based application development is in vogue and its premise is seductive: start with an individual "thing" that does it own thing; combine individual things to create bigger, more complex things; snap *those* together into an application. All very well, except IMO a huge downside is data and logic that are often federated, and which for that reason are often less than easy to reason about.

What I've come to prefer strongly is *centralized* data and logic, which is what we'll explore here:

- the notion of app-as-data, and specifically of having a single "model" of the entire app
- a single view-function that, given that model, renders the user interface to reflect the state of that model
- a single entity to expresses app behavior

(_Unidirectional data-flow is a sine qua non_)

What we'll end up with is an app structure that has 3 clearly-separated concerns -- model, view, actions -- that are then recombined in near-formulaic manner [à la Elm](coming-from-elm#code-listing-elm-app-structure).

To see these ideas in action we'll build a small app which has our 3 usual concerns: managing data, displaying a user interface, exposing defined behavior. Specifically our sample app will display a UI consisting of a header, a footer, a *"Hello World"* message, a button, and a count of the number of times the button is clicked. Clicking the button will increment the counter, and display the message in caps.

We'll start off implementing an auto-re-rendered app using `m.mount()`. (In [PART II](belas-2) we'll look at routing using `m.route()`.)

----------
Continue to [**Model**: single app-level model](belas-1-model#model-single-app-level-model)
