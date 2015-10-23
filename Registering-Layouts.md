> # Deprecated Functions
>
> Layouts have been refactored in **1.6**. Registering and using layouts are done inside the plugin and layouts are now a post type. This page is here for historical accuracy but should not be used for creating layouts.
> See [Deprecated Functions](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Deprecated-Functions)


***

# Registering New, Static Layouts or User-Editable Layouts Programmatically

Simple Page builder allows you to register new layouts and either allow them to be edited by the user after they are initially set up, or not -- only using a static list of templates that you define.

##### `register_page_builder_layout( $layout_name, $parts_array, $user_editable )`

There's two ways to use this function. One is to create an initial layout pre-filled with template parts that, after being first registered, the user has the ability to edit. The second is to define a layout with a specific set of template parts that never change.

`register_page_builder_layout` takes three parameters. 

* **$layout_name** is required and is a unique name for the layout like you'd give any [named layout](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Setting-Saved-Layouts#creating-named-layouts).
* **$parts_array** is required and is an array of template parts to load into this layout. The parts are identified by their "slug" (e.g. the template filename with the prefix (`part-` or whatever your prefix is set to on the [Options](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Page-Builder-Options) page) and the filename (`.php`) omitted.
* **$user_editable** is an optional, boolean value that determines where the layout will be saved. If set to `true`, the layout gets added to the Page Builder Options page under Saved Layouts. After it's initially registered, the user can edit it normally. If set to `false` (or omitted), it's a hard-coded array of templates defined in the `register_page_builder_layout` function. If that array of templates changes but the name stays the same (e.g. you changed which template parts were registered to that specific named layout), the previous layout will be overwritten by the new, updated layout.

#### Example 1: Letting the User Edit

```
register_page_builder_layout( 'test-layout-1', array(
     'instagram',
     'twitter',
     'author-bio',
     'related-posts',
), true );
```

In this example, we have a layout named "test-layout-1" with 4 template parts (`part-instagram.php`, `part-twitter.php`, `part-author-bio.php` and `part-related-posts.php`). We're passing `true` as the third parameter so this layout will appear on the Options page.


#### Example 2: Hard coding the layout

```
register_page_builder_layout( 'test-layout-2', array(
     'comments',
     'social',
     'related-posts'
) );
```

In this example, the third parameter is omitted (defaults to false) so the layout is saved to a different options setting. We still give it a name (`test-layout-2`) and pass an array of template part slugs.

In either option, the layouts are called like normal for [named layouts](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Setting-Saved-Layouts#creating-named-layouts):

```
<?php do_action( 'wds_page_builder_load_parts', 'test-layout-2' ); ?>
```