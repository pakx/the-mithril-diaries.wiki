# Using 3rd-Party Widgets

This is part of a [series of articles](Home) describing aspects of how I've come to use [Mithril](https://mithril.js.org/). This is not a basic Mithril tutorial -- for that please see this excellent [introduction](https://mithril.js.org/index.html#introduction).

## Table of Contents

- [Table of Contents](#table-of-contents)
- [Introduction](#introduction)
- [Usage Strategies](#usage-strategies)
- Examples
  - [Select2](#select2)
  - [Isotope](#isotope)

## Introduction

In this article we'll look into using with Mithril 3rd-party widgets not necessarily designed for a vdom-based system. We'll be building on our [BELAS](Basic-App-Structure) app structure, so please read that article if you haven't already.

One reason I initially liked Mithril was for its explicit (?) intent and allowance for using 3rd-party/external libraries and widgets. It's ironic, then, that this article gets written after the ones on [animation](UI-Animation) and [drag-drop](Drag-and-Drop) (themselves effected using 3rd-party libraries), but here that's due using 3rd-party libraries with Mithril being so easy as to be nearly uninteresting. Still, for completeness we'll look at different strategies for using 3rd-party libraries, and examples of each.

## Usage Strategies

Most libraries and widgets expect to work directly with the DOM, and this is especially true of those libraries not built for a vdom-based system. Thus our "creation strategy" for those libraries is the same: we initialize the library from a DOM-accessing lifecycle event, usually `oncreate`, and either pass in a DOM element to the library, or create/site the library-widget ourselves. This is the approach described in [Integrating with Other Libraries](https://mithril.js.org/archive/v0.2.0/integration.html), which addresses Mithril v0.2x and is still applicable.

Thereon *managing* a library, and especially a widget, during the lifetime of its use can vary slightly.

We can create/site widgets in `oncreate`, remove/discard them in `onbeforeremove`/`onremove`, and repeat this cycle of create/add -- remove/discard several times at the programmatic level within a single "usage session". For example let's say we have a dialog with 2 tabs, one of which contains a 3rd-party timepicker. When the user navigates to the tab containing the timepicker we'd create/site the timepicker widget, then remove/discard it when the user navigates to the other tab. Thing is, the user may visit each tab multiple times before dismissing the dialog, ergo our creating/removing the widget multiple times within the single "usage session" of that dialog. This sort of repeated create/remove may be appropriate for widgets that are inexpensive to set up and that have trivial initialization and state.

Alternatively we can create/site widgets as usual in `oncreate`, but then only "hide" them (rather than remove/discard them) for the remainder of that "usage session". (In fact if circumstances warrant we may choose to retain/reuse such widgets across different usage sessions in the same application session.) Back to our dialog-with-2-tabs example, if one of the tabs contained a 3rd-party video player, rather than create/discard the player multiple times as the user switches tabs (and have to reinstate playstate, etc each time), we could choose to "hide" the player, to cache a reference to it someplace, and to reinstate that reference/make the player visible as needed. The player reference may be caches in a sub-portion of `model.viewstate`.

## Examples

### Select2

### Isotope

start here: <https://gitter.im/mithriljs/mithril.js?at=59709aef89aea4761db8ba47>
end here, w/ Flems: <https://gitter.im/mithriljs/mithril.js?at=59727bc4c101bc4e3aab293e>
-- mentions animation: <https://gitter.im/mithriljs/mithril.js?at=5973e0994bcd78af56d7a749>
