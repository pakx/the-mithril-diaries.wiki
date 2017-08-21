# Anime.js

![Anime.js Logo](/pakx/the-mithril-diaries/wiki/article-ui-animation/images/animejs-logo.png "Anime.js Logo")

This is part of a [series of articles](Home) describing aspects of how I've come to use [Mithril](https://mithril.js.org/). This is not a basic Mithril tutorial -- for that please see this excellent [introduction](https://mithril.js.org/index.html#introduction).

This specific article explores using [Anime.js](http://animejs.com/) as a "[vanimation](UI-Animation#vanimation)" library for Mithril [UI Animation](UI-Animation). We'll be building on our [Basic App Structure](Basic-Mithril-App-Structure), so please read that article if you haven't already.

## Table of Contents

- [Table of Contents](#table-of-contents)
- [Introduction](#introduction)
- [Vanimation Strategy](#animation-strategy)
- [Gallery 1: `translateX`](#gallery-1-translatex)
- [Gallery 2: several more properties](#gallery-2-several-more-properties)
- [Gallery Main](#gallery-main)
- [Odds-and-Ends](#odds-and-ends)

## Introduction

Coming by [Anime.js](http://animejs.com/) was random: a search for "best javascript animation libraries" brings up [The Top 9 Animation Libraries for UI Designers in 2017](https://www.sitepoint.com/our-top-9-animation-libraries/), Anime.js looks interesting, and happens to be the first one I pick to explore.

Anime.js documentation consists of the Readme at its [github repo](https://github.com/juliangarnier/anime), and of a wonderful list of [documentation-by-examples](http://animejs.com/documentation/)

## Vanimation Strategy

From its own desciption "Anime `(/ˈæn.ə.meɪ/)` is a lightweight JavaScript animation library. It works with any CSS Properties, individual CSS transforms, SVG or any DOM attributes, and JavaScript Objects."

It's as if Anime.js were custom-written for us: its [`targets`](https://github.com/juliangarnier/anime#targets) property can be set to a POJO, it has an `update` function that can run on every 'tweened value, and the return value from its main `anime()` function contains a promise. I'd be embarrassed to ask for more.

Here is a partial list of properties of the the object returned by a call to `anime()`. Definitely look up docs for others.

![Properties of `anime()`-returned Object](/pakx/the-mithril-diaries/wiki/article-ui-animation/images/animejs-properties-of-anime-returned-object.png "Properties of `anime()`-returned Object")

## Gallery 1: `translateX`

As a first demo let's `translateX` a simple square div to move from left to right by 250 pixels.

We'll store the initial translateX value (i.e. 0) in our model. We could store the final value (i.e. 250) as well, but for our demo and for the way the `anime()` function works, we don't need to -- we'll just supply it at time of call. So here's `createModel()`, which returns a model with a `viewstate` subsection that contains initial values for `d1` (i.e. "demo 1"):

```javascript
function createModel() {
    return {
        viewstate: {
            d1: { translateX: 0 }
        }
    }
}
```

We'll have a button "Animate," which when clicked will call `actions.onDemo1()`, to start the animation:

```javascript
// ...
    function onDemo1() {
        anime({
            targets: model.viewstate.d1
            , translateX: 250
            , update: m.redraw
        })
    }
```

Notice we specify our POJO as the target, we specify the final translateX value in situ, and we indicate that `m.redraw()` be called on every update.

`view()` is similarly straightforward -- when we render our animation target, `div.square`, we simply make sure to apply our `model`-contained translateX value. Like this:

```javascript
    function vwDemo1(model, actions) {
        var p = model.viewstate.d1
            , attrs = {
                style: {
                    transform:"translateX(" + p.translateX + "px)"
                }
            }
        return m(".demo"
            , m("button", {onclick:actions.onDemo1}, "Animate")
            , m(".square", attrs)
        )
    }
```

Here's a [Flems of Gallery 1](http://yep.it/vxlybq)
<br/>Here's the [src](https://github.com/pakx/the-mithril-diaries/tree/master/src/ui-animation/animejs/gallery-1)

## Gallery 2: several more properties

In this next gallery we look at vanimating several more properties: `rotate`, `scale`, while also adding `duration`, `delay`, and `easing`. Still, nevermind these additional properties it's the same as we did with `translateX` above.

As a nicety, in this example we'll add some CSS styling, labels, and a way to "reset" animations. We get the reset "for free" due our app structure -- we simply reset relevant parts of `model` and redraw (in this case, automatically).

Here's a [Flems of Gallery 2](http://yep.it/uioqfe)
<br/>Here's the [src](https://github.com/pakx/the-mithril-diaries/tree/master/src/ui-animation/animejs/gallery-2)

## Gallery Main

Here we look at yet more demos, including one with SVG, most of which are translations of  Anime.js' [documentation-by-examples](http://animejs.com/documentation/).

The vanimation code for each demo is straightforward, and similar to what we've seen earlier.

What's different is the code that wires up the demos. It's more "detailed" than "complicated" -- rather than separately-named demo entities as in the previous gallery, here demo-related entities are stored in parallel arrays so we may process them more "easily". At least seemingly easily, but certainly more entertaingly. I suspect some of the wiring-code change here is due my getting bored with the "d1", "d2" repetitiveness in prior examples.

Look for "*use case: switch widget*," which exit-vanimates one widget and enter-vanimates another, and for "*use case: switch route*" which runs a whimsical exit/enter-vanimation between route changes.

Here's a [gist](https://gist.github.com/pakx/e6ee91e1789edaa5250231a8e6953934) that contains a Flems link to Gallery Main.
<br/>Here's the [src](https://github.com/pakx/the-mithril-diaries/tree/master/src/ui-animation/animejs/gallery-main)

## Odds-and-Ends

- As mentioned [elsewhere](UI-Animation#is-this-necessary) we don't always need an animation library. In modern browsers all demos here could be redone using CSS animations.

- In the demos above we reset an animation by replacing its target POJO with a new POJO that's been set to initial values. While this has the effect of resetting the UI, depending on args passed-in to the earlier `anime(...)` call it could still be animating the original POJO *and* calling `m.redraw()`. What we need is a way to cancel or stop ongoing animations. Anime.js probably offers a function to do that; will update as I learn more. See GH issue [Stop an animation #188](https://github.com/juliangarnier/anime/issues/188).
<br/><br/>UPDATE: the recommendation is to use [anime.remove(target)](https://github.com/juliangarnier/anime/#animeremovetarget). Here's a [Flems of Gallery-1](http://tinyurl.com/ydfv7f6o), implementing "Stop".

