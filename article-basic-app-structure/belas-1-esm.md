# Basic Elm-Like App Structure (BELAS)

## PART I: deriving the app structure

## [PART II: routing](belas-2)

## [PART III: Odds-and-Ends](belas-3)

## Modules-Modules-Modules

Do use EcmaScript modules (ESM) from the get-go. This is an aspect I regret not emphasizing in the prev version of these articles, and as such am partly responsible for people blithely writing 4000-line `createView()` functions :-/ .

A first pass at using ESM is easy: put each of model, actions, view in separate modules; bring them all together in a 4th module.

Here's a [Flems of this ESM](https://tinyurl.com/y5vb72db).

In the next section we'll see how our app structure naturally lends itself to something we all want to do, but often don't: testing!

---

Continue to [Test-Test-Test](belas-1-test#test-test-test)
