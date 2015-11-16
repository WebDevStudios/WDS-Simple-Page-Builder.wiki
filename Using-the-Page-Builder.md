# Getting Started: How to Use the Page Builder plugin

Since this is primarily a developer-centric tool with a customer-facing component, the scope of this document will, out of necessity, bounce between both audiences. As such, I've broken the steps for each into different sections.

* [For Users](#for-users)
* [For Developers](#for-developers)

### For users

Getting started with the Simple Page Builder for users is pretty simple. 

1. [Set up the options](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Page-Builder-Options#main-options). Pay particular attention to the **Template Parts Directory** and **Template Parts Prefix** settings as these are required for the plugin to pull in the correct parts. If your theme was custom-built, you should be able to get this information from your developer.
2. (Optional) [Set the default layout](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Page-Builder-Options#global-template-parts) or any [custom layouts](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Page-Builder-Options#saved-layouts) for specific post types.
3. [Add post- or page-specific layouts](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Setting-Single-Post-Layouts) on those post/page's Edit screens.
4. Profit!

### For developers

If you're building a theme for yourself or a client, there are a few things you need to implement the Page Builder.

1. [Set up the options](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Page-Builder-Options#main-options) or hard code them with [`wds_register_page_builder_options`](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Handy-Functions#wds_register_page_builder_options-args--array-) (Recommended). 
2. [Add the Page Builder areas with `wds_page_builder_area` into your template files](#adding-the-do_action). This is required. This is the only thing telling WordPress to load the template parts with Page Builder. If no areas have been registered, Page Builder is equipped with a single, default area that's used when no specific area name has been passed. See [Page Builder Areas](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Page-Builder-Areas) for information about registering and using Areas.
3. [Build your template parts](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Building-Template-Parts-for-Page-Builder).  Make sure you're building the ones you want available to use by Page Builder in the directory and with the prefix defined in the [options](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Page-Builder-Options#main-options).

#### Adding the `do_action`

Adding the Page Builder action is really simple.

```
<?php do_action( 'wds_page_builder_load_parts' ); ?>
```

That code will kick the Page Builder off and load the template parts that were defined in the individual post (if you're editing a singular theme template file like `single.php` or `page.php`), the default layout for that post type (if defined in the [options page](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Page-Builder-Options#saved-layouts)) or the [default layout](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Page-Builder-Options#global-template-parts) (if it exists, if that post type is set to always use the page builder and nothing else was set).

You can also call _specific_ layouts in your theme files. This uses the optional second parameter in the `do_action` call which takes the name of the layout you want to load.

```
<?php do_action( 'wds_page_builder_load_parts', 'single-post' ); ?>
```

The `do_action` above would load a _specific_ layout (if it exists) named "single-post". That layout would be saved on the Page Builder Options page and might look like this:

![Saved Layout](https://cldup.com/tF6Bt_ranc-3000x3000.png)

[More about Saved Layouts →](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Setting-Saved-Layouts)

#### In the Loop or Outside the Loop?

_So...where do I put the `do_action`?_

This is an interesting question because it depends a lot on what your template parts are _doing_ and what type of content they will be rendering, specifically if they expect to be in the Loop (using template tags like `the_title` and `the_permalink` that only work after `the_post` or `setup_postdata` has run) or if they are more generic (like pulling in a Twitter feed). 

My recommendation is to _assume all template parts are being used **outside the Loop**_ to avoid any potential in-the-Loop/out-of-the-Loop problems. If everything is built assuming it's used outside the Loop, you can still use `get_queried_object` on whatever pages you're adding the template parts to to get the `WP_Query` (for archive pages) or `WP_Post` (for singular pages) object or add your own `WP_Query` to your template part without clashing with the current query.

There are some times where this might not be possible. For example, if you are using template parts to load components that _must_ be used inside the Loop (like comments). For those situations, you can call the `do_action` twice in your template -- once inside the Loop (using a specific, named layout), and once outside the Loop (using the default settings for that singular post or post type). An example `single.php` that uses the `do_action` inside _and_ outside the Loop is available [here](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Example-single.php).