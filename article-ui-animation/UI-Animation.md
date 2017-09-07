# UI Animation

This is part of a [series of articles](Home) describing aspects of how I've come to use [Mithril](https://mithril.js.org/). This is not a basic Mithril tutorial -- for that please see this excellent [introduction](https://mithril.js.org/index.html#introduction).

## Table of Contents

- [Table of Contents](#table-of-contents)
- [Introduction](#introduction)
- [Animation Strategy](#animation-strategy)
    - "[Vanimation](#vanimation)"
- [Vanimating Individual Elements](#animating-individual-elements)
- [Vanimating Between Route Changes](#animating-between-route-changes)
- [Is This Necessary?](#is-this-necessary)
- [Does this Scale?](#does-this-scale)
- Animation Libraries
    - [Anime.js](#animejs)
    - [Popmotion](#popmotion)
    - [GSAP](#gsap)

## Introduction

In this article we'll look into effecting animations in Mithril. Specifically we'll develop a repeatable technique for animation, and look at animating individual UI elements as well as animating between route changes. We'll be building on our [BELAS](Basic-App-Structure) app structure, so please read that article if you haven't already.


Articles I've come across on animation in Mithril are:
- on the Mithril site: [Animation](https://mithril.js.org/animation.html)
- in Leo Horie's Mithril blog: [Velocity.js animations in Mithril](http://lhorie.github.io/mithril-blog/velocity-animations-in-mithril.html)

The existing art in these is to hook into lifecycle events of a component/vnode, to get its underlying DOM node and to apply CSS to it, or to pass that DOM node to an animation library to do its thing.

While these approaches are workable, in this article we'll explore a different strategy I that feel is  more congruent with a vdom system.

## Animation Strategy

Recall that in our app structure we have a `model` of our entire app, and we render the model -- as text and widgets and what have you -- via a view-function. 

Now consider that "animating" a widget simply means that one or more properties of that widget changes successively.

So what if we represented those successive widget-property changes in our model, and re-rendered the model at each change.

In fact that's exactly the strategy we'll use: when we want to animate a widget property we'll note in our model the initial and final values for that property, we'll use an animation library that can give us "'tween"-d values, we'll reflect those values in `model` ... and then it's buiness as usual.

The point here is that we're not directing an animation library to modify a DOM node directly, but rather to "tell us" what successive values it would set, so that we can set those values ourselves in the model (and thence in the vdom, and DOM).

### "Vanimation"

The technique above isn't novel, but for my not finding a term for it we'll call it "**vanimation**" -- for "virtual animation," or _animation in the context of a vdom library_.

Thus we can talk of _vanimation libraries_ (i.e. animation libraries that directly support vanimation), and perhaps of _vanimation adapters_ (to use with those other libraries that don't).

To be clear, "animation" still describes the general concept, and "vanimation" is simply the special-case of animation in the context of a vdom library. While our preferred technique to vanimate a DOM element is to do so "virtually" by animating its proxy in a vdom library, techniques mentioned in the Introduction above could also come under the vanimation rubric.

Despite coining the term I'm still getting used to the sound of it. We'll see if it catches on :-)

_Note: I see "vanimation" already mentioned online, though in contexts different from what we're talking of here._

## Vanimating Individual Elements

Vanimating an individual UI element follows directly from our strategy above: for example, if we want to fade out a widget we put in our model a subsection along the lines of `opacity: {start:1, end:0}`, we use a library to 'tween between those values, and we apply/render each change as the library produces it. We'll see several demos of this in libraries listed in the [Animation Libraries](#animation-libraries) section.

## Vanimating Between Route Changes

Vanimating between route changes is something we get "for free" for [how we handle routing](Basic-App-Structure-2): namely, since we represent route changes as model changes and then render the model, vanimating between routes is exactly like vanimating individual elements. On a route change we exit-vanimate the current view, update `model` with the new route, enter-vanimate the new view. Look for the whimsical "*use case: switch route*" demo in libraries listed in the [Animation Libraries](#animation-libraries) section.

## Is This Necessary?

Absolutely not -- we don't need to use an animation library, and even if we do we don't need to "vanimate" objects as we do here. We could use a library, give it a DOM node, and let it do its thing (as we do in [Drag-and-Drop](Drag-and-Drop)); we could rig up our own timer-based animations if our use-case doesn't justify loading an animation library, and finally we could use CSS-based animations.

In fact in modern browsers CSS3 [animatable properties](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animated_properties) are so extensive and capable we likely don't need an animation library.

That said, a library can give us better control and feedback of animations, if that's something we need.

## Does this Scale?

Good question; remains to be seen. If anything, Mithril's performance in the [dbmonster demo](http://cdn.rawgit.com/MithrilJS/mithril.js/master/examples/dbmonster/mithril/index.html) bodes well for our approach.

Also, in the first of the prior-art articles linked to in the Introduction above, a section on [Performance](https://mithril.js.org/animation.html#performance) advises preferring some types of animations over others. That, and similar advice, can only help.

## Animation Libraries

In this section we'll consider specific animation libraries:


### Anime.js

Anime.js is a ~ 11k library with a wealth of features. For examples of using it with Mithril, see [Anime.js](AnimeJS)

### Popmotion
10k library
https://github.com/popmotion/popmotion

### GSAP

(TBD)