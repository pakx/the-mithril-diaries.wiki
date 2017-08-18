# Coming from Elm

This is part of a [series of articles](Home) describing aspects of how I've come to use [Mithril](https://mithril.js.org/). This is not a basic Mithril tutorial -- for that please see this excellent [introduction](https://mithril.js.org/index.html#introduction).

I found Elm by accident, from a random comment on Reddit, and had fun using it on a few personal projects.

Given I hadn't before used a purely functional language for anything other than toy experiments, using Elm also meant figuring out how to structure non-trivial amounts of code functional style. That part wasn't hard. More challenging was learning to work with the strict type system.

Among my takeaways was experiencing firsthand the saying about ML-style type systems versus dynamic ones: with the former you spend your time in up-front design, and once things compile it's smooth sailing; with the latter it's far faster to get started and to "design as you go", but you spend time backtracking and fixing issues/bugs the compiler can't catch. (Some companies using Elm choose to start out with JavaScript, then to rewrite in Elm once the approach has solidified.)

Much as it was "fun" to use Elm, I came to realize the fun was due learning/working at something new (and the satisfaction of then getting it to work) ... and that novelty of syntax or approach wasn't a good enough reason to choose a language.

What *would* be a good reason to choose Elm is its powerful type system (with convenient type inference): I hugely appreciated the programming-in-the-large and fearless refactoring that enabled. Moreover, it worked for me personally to near fully think through/design things up-front.

I also liked "TEA" (The Elm Architecture) as of v0.18, for cleanly separating concerns, and for just as cleanly recombining them in usage. Related, Elm's conveniently managed app-level model, which is "automatically" provided to the view-function to render from, and to the `update` function to, well, update. (TEA has been adapted or copied in several libraries/frameworks since.) This makes for a standardized, near-formulaic app structure that takes care of basic wiring, letting us focus on app-specific behavior.

###### Code Listing: Elm app structure
```elm
-- Main.elm
module Main exposing (..)

import Html

import Effekts exposing (..)
import Init exposing (init)
import Types exposing (..)
import Update exposing (..)
import View exposing (view)


main : Program Never Model Msg
main =
    Html.program
        { init = init
        , update = update
        , view = view
        , subscriptions = subscriptions
        }
```

My reason for then not adopting Elm is mentioned [here](Finding-Mithril).

What I still hope to take with me is an Elm-like app structure, cleanly separating/recombining concerns.