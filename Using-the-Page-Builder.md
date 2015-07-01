# Getting Started: How to Use the Page Builder plugin

Since this is primarily a developer-centric tool with a customer-facing component, the scope of this document will, out of necessity, bounce between both audiences. As such, I've broken the steps for each into different sections.

* [For Users](#for-users)
* [For Developers](#for-developers)

### For users

Getting started with the Simple Page Builder for users is pretty simple. 

1. [Set up the options](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Page-Builder-Options#main-options). Pay particular attention to the **Template Parts Directory** and **Template Parts Prefix** settings as these are required for the plugin to pull in the correct parts. If your theme was custom-built, you should be able to get this information from your developer.
2. (Optional) [Set the default layout](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Page-Builder-Options#global-template-parts) or any [custom layouts](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Page-Builder-Options#saved-layouts) for specific post types.
3. [Add post- or page-specific layouts](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Setting-Layouts-Individually) on those post/page's Edit screens.
4. Profit!

### For developers

If you're building a theme for yourself or a client, there are a few things you need to implement the Page Builder.

1. [Set up the options](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Page-Builder-Options#main-options) (or leave them at the defaults and build accordingly). It's probably best on client projects to make sure the options are left for them in a way that is already set up to work immediately when you hand off the project (if possible).
2. [Add the Page Builder `do_action` into your template files](#adding-the-do_action). This is required. This is the only thing telling WordPress to load the template parts with Page Builder.
3. [Build your template parts](#).  Make sure you're building the ones you want available to use by Page Builder in the directory and with the prefix defined in the [options](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Page-Builder-Options#main-options).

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