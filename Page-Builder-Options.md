# The Page Builder Options Page

* [Main options](#main-options)
* [Global Template Parts](#global-template-parts)
* [Saved Layouts](#saved-layouts)

The Page Builder Options page is roughly broken up into three sections, the main options, Global Template Parts and Saved Layouts. [Example of full options page →](https://cloudup.com/cZmTKXQXvVk)

### Main options

![Page Builder Options](https://cldup.com/bKAwgGpZPI-3000x3000.png)

These options control the core functionality of the Page Builder plugin. 

**Template Parts Directory** controls where in the currently active theme the Page Builder is going to look for the template parts it uses. The plugin defaults to the `parts` directory.

**Template Parts Prefix** is used to specify what prefix you are using to identify your template parts. _Some kind of prefix is required_ because Page Builder will take that input and add a `-` to the end of it. The default is `part` for template parts named like `part-my-part-name.php`. If other template parts are saved in the **Template Parts Directory** but don't have the saved **Template Parts Prefix** (e.g. named something else, like `parts/content-my-part-name.php`), they will be _ignored_. This way, you could, if you wanted, keep all your template parts in the same place and simply give them different prefixes.

**Allowed Post Types** controls what post types will display the [Page Builder meta box](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Setting-Layouts-Individually). **Note:** Other post types can still support the Page Builder outside of those that are selected. This field is used to determine which post types you will be expecting to _specify template parts for individually_ as opposed to using [specific layouts](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Setting-Saved-Layouts#creating-named-layouts) for certain post types or template files or [setting a default layout](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Setting-Saved-Layouts#creating-default-layouts) for all posts of a type.

### Global Template Parts

![Global Template Parts](https://cldup.com/4FkC2jTnfz-3000x3000.png)

The Global Template Parts section is where you can define a default layout for anything set above in **Allowed Post Types** that doesn't have a layout assigned to it. If you wanted to use the page builder on all pages, but you didn't want to manually set the layout for each individual page, you could leave the individual Page Builder settings for that page alone, check the Pages box in Allowed Post Types, and set your default template parts layout here.

[Setting Global Template Parts →](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Setting-Layouts-Globally)

### Saved Layouts

![Saved Layouts](https://cldup.com/tF6Bt_ranc-3000x3000.png)

Saved Layouts allow you to define custom layouts that can be used _specifically_ in your theme template file or as default layouts for posts of a post type.

[Setting Saved Layouts →](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Setting-Saved-Layouts)