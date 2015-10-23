> # Deprecated Functions
>
> Layouts have been refactored in **1.6**. Registering and using layouts are done inside the plugin and layouts are now a post type. This page is here for historical accuracy but should not be used for creating layouts.
> See [Deprecated Functions](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Deprecated-Functions)


***


# Using Saved Layouts

There are two ways that saved layouts can be used, default layouts for a post type (or post types) and named layouts that are called directly in the theme template via the `do_action`. 

### Creating default layouts

A saved layout can be used as a _default_ layout for all posts of a particular post type (or multiple post types). This works similarly to the [Global Layout](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Setting-Layouts-Globally) fallback, but for all posts of a type. 

![Default Layout](https://cldup.com/lyu7Jj_zux-3000x3000.png)

In this case, the _name_ field is just an arbitrary identifier for your own reference to distinguish it from other saved templates. A post type must be selected in the **Use as Default Layout** field, and the individual templates can be added or removed similarly to adding/removing template parts on individual posts/pages or in the Global Layouts.

### Creating named layouts

For lack of a better word, I'm calling the other option _named_ layouts. This means that you've given the layout a specific _name_ and this name is used when you add the Page Builder `do_action` in your theme template file. Named layouts have the benefit of _not_ being used as the default for anything, they can be used _in addition to_ any other saved layouts (including individual, default or global layouts), and they are only used in the places that you want (since you specifically need to call them in your template files).

In the WordPress admin, creating a named layout is identical to creating a default layout _except_ you do _not_ use the _named_ layout as the default layout for any post type -- this causes the layout to not be used at all because each one is doing a Page Builder version of this:

![You go, no you go](http://38.media.tumblr.com/tumblr_mb0hknoHl11qa2tzxo1_500.gif)

The _name_ field becomes more important since this is how you will identify the layout in your theme template file. Recommendations are to make the name something _unique_, and avoid spaces, capital letters or special characters -- anything that might make it difficult to add into a code editor.

In the example below, I've named by saved layout `single-post` and the do action for this would look like this:

```
<?php do_action( 'wds_page_builder_load_parts', 'single-post' ); ?>
```

![Named Layout](https://cldup.com/tF6Bt_ranc-3000x3000.png)

[Adding Support for WDS Simple Page Builder in Your Theme →](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Using-the-Page-Builder#for-developers)