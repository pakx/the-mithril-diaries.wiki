# Finding Mithril

This is part of a [series of articles](home) describing aspects of how I've come to use [Mithril](https://mithril.js.org/). This is not a basic Mithril tutorial -- for that please see Mithril's own excellent [introduction](https://mithril.js.org/index.html#introduction).

(_This section adapted from a PM to Johan._)

I never learned Angular -- from the little I looked at it, 1.x just seemed too baroque (plus used things I hated irrationally, such as 2-way binding), never got past the *ick* factor, and didn't explore further since it wasn't required on a project, and imo definitely didn't deserve my time.

I *loved* the idea behind React -- create/maintain a (single) model; the view is an idempotent representation of the model -- but on closer inspection found that that simple idea suddenly had so many required add-ons and surrounding machinery (all manner of plugins, long toolchains, no good consensus) that I never used it either for a serious project.

However I've always wanted to have a client/SPA library in my toolset, assumed I would come back to React one day, but continued to keep an eye out.

It's by pure chance I happened to see a Reddit (?) comment saying "Mercury, the React-killer" (or maybe it said "Elm, the React-killer" -- I don't remember). That's how I found my way to [Elm](http://elm-lang.org). I've used Elm for personal projects, and love how its typechecking hugely empowers fearless refactoring and programming-in-the-large.

What I find lacking in Elm (as of v0.18) is a great JavaScript-interop story: it's either ports, or native modules, and IMO between the two is a big gap that needs to be addressed. So much so I still can't unreservedly recommend Elm for a commercial project: a stakeholder may ask "Hey, can we use this cool JavaScript widget ...", and while that may be trivial to do from another JavaScript library or with better JavaScript/DOM interop, I fear it may be inordinately involved to have it play nice with Elm.

So while Elm continues to evolve -- I'm very curious re the upcoming 0.19 release -- I wanted to have a "backup" library I could use: small, sufficiently complete, with tight JavaScript/DOM interop. That's how I came to [Mithril](https://mithril.js.org/) (though right now I don't remember how exactly I found it).

While reading the [Mithril Gitter](https://gitter.im/mithriljs/mithril.js) I found [Meiosis](https://github.com/foxdonut/meiosis/wiki), and am looking forward to using it in concert w/ Mithril. In fact I've developed for my own use an app pattern that makes for a single-point-of-update, similar to Elm's update function. I should write an article :grinning:

I'm looking into standard usage patterns for: cancel-able edits (probably using Meiosis), using 3rd party components w/ Mithril (looks promising), routing (already seems to have good solutions), and server-side rendering (I see 1 community solution; unsure how comprehensive it is).

----------
Continue to [Coming from Elm](Coming-From-Elm)
