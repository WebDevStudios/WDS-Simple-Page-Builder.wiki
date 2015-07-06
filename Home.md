![WDS Simple Page Builder](https://raw.githubusercontent.com/WebDevStudios/WDS-Simple-Page-Builder/master/assets/banner-1544x500.png)

# What is WDS Simple Page Builder?

WDS Simple Page Builder was developed with one main underlying idea: that content editors (the people choosing the layout of a page) should not be required to know HTML or CSS. This is an important distinction and it informs all the development decisions of the plugin.

### _So, what does that mean?_

What this means is that the plugin assumes that you are a theme developer, you are building a custom theme, and your theme has template parts that can be dropped into theme template files wherever you want. How and where (e.g. _inside the Loop_ vs. _outside the Loop_) is up to you, but there are guidelines and best practices that will be outlined in this wiki.

As a content editor, all I need to know is that there are these _things_ (template parts) that I can put into my post or page and I can order them however I want, and, magically, stuff happens on the front end. 

[Using the Page Builder](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Using-the-Page-Builder)

From a developer perspective, we need to be more aware of that "magic" that goes into these template parts in terms of how they are built and how they interact with the theme template files.

[Building Template Parts for Page Builder](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Building-Template-Parts-for-Page-Builder)

### What Simple Page Builder _Does_

WDS Simple Page Builder adds functionality that can be used much like a standard `get_template_part` function in WordPress. Where it performs _better_ than `get_template_part` is in the fact that you (or your content editors) have the ability to customize not only _which_ template parts are included in a page layout, but _in what order_ they appear. There are three ways that layouts can be built for posts and pages: [individually (per post/page)](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Setting-Layouts-Individually), [globally (default for all posts/pages)](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Setting-Layouts-Globally) and through [saved layouts](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Setting-Saved-Layouts). Additionally there are some initial [options](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Page-Builder-Options) that you'll want to check out and determine if they work for your setup.