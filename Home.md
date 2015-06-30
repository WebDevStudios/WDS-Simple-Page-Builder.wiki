# Getting Started with Simple Page Builder

WDS Simple Page Builder was developed with one main underlying idea: that content editors (the people choosing the layout of a page) should not be required to know HTML or CSS. This is an important distinction and it informs all the development decisions of the plugin.

### _So, what does that mean?_

What this means is that the plugin assumes that you are a theme developer, you are building a custom theme, and your theme has template parts that can be dropped into theme template files wherever you want. How and where (e.g. _inside the Loop_ vs. _outside the Loop_) is up to you, but there are guidelines and best practices that will be outlined in this wiki.

As a content editor, all I need to know is that there are these _things_ (template parts) that I can put into my post or page and I can order them however I want, and, magically, stuff happens on the front end. 

[Using the Page Builder](#)

From a developer perspective, we need to be more aware of that "magic" that goes into these template parts in terms of how they are built and how they interact with the theme template files.

[Building Template Parts for Page Builder](#)

### What Simple Page Builder _Does_

WDS Simple Page Builder adds functionality that can be used much like a standard `get_template_part` function in WordPress. Where it performs _better_ than `get_template_part` is in the fact that you (or your content editors) have the ability to customize not only _which_ template parts are included in a page layout, but _in what order_ they appear. There are three ways that layouts can be built for posts and pages: individually (per post/page), globally (default for all posts/pages) and through saved layouts.

#### Setting Custom Layouts _Individually_

By default, the Simple Page Builder applies to _pages_ (e.g. the built-in `page` post type). This makes sense -- pages are usually finite, and sites might require vastly different layouts on different pages. Using WDS Simple Page Builder in this case will save you from having to build a lot of custom template files. Instead, if you use template parts extensively to create modular components, those components can be added, removed and rearranged via the meta box that appears under the post content.

![Page Builder meta box](https://cldup.com/WLCWWkzgN7-3000x3000.png)