# The Page Builder Options Page

The Page Builder Options page is broken up into two tabs, the main options and [Global Area Defaults](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Setting-Global-Defaults).

### Main options

![Page Builder Options](https://cldup.com/Q4dqYWt1Ja-3000x3000.png)

These options control the core functionality of the Page Builder plugin. 

**Use Wrapper** will determine whether or not to wrap the page builder parts in a unique container. The container type and class are set in the following options. If unchecked, the only wrapper used in Page Builder template parts will be whatever HTML the template part itself is using. Using a wrapper will give each part a class with the part slug and the global wrapper class set below.

**Container Type** determines what type of HTML container to wrap the Page Builder parts in. Standard HTML5 elements (`<div>`, `<aside>`, `<section>`, `<article>`) are available, though others can be used if these options are set via [`wds_register_page_builder_options`](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Handy-Functions#wds_register_page_builder_options-args--array-)).

![Container Type](https://cldup.com/WQDgiLquLX-3000x3000.png)

**Container Class** can be used to add a generic class to the Page Builder part container. Containers will automatically get a specific class for each part, the generic class can be used for styles that affect all Page Builder template parts.

**Allowed Post Types** controls what post types will display the [Page Builder meta box](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Setting-Layouts-Individually). **Note:** Other post types can still support the Page Builder outside of those that are selected. This field is used to determine which post types you will be expecting to _specify template parts for individually_ as opposed to using [specific layouts](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Setting-Saved-Layouts#creating-named-layouts) for certain post types or template files or [setting a default layout](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Setting-Saved-Layouts#creating-default-layouts) for all posts of a type.

### Global Template Parts
(deprecated, see: [Setting Global Defaults](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Setting-Global-Defaults))

The Global Template Parts section has been removed since 1.6. Use the [Global Area Defaults](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Setting-Global-Defaults) tab instead. 

### Saved Layouts

[Saved Layouts](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Creating-Saved-Layouts) allow you to define custom layouts that can be used _specifically_ in your theme template file or as default layouts for posts of a post type.

![Add New Layout screen](https://camo.githubusercontent.com/253b11c06bf25df03484001a67eb6557c3bccbc8/68747470733a2f2f636c6475702e636f6d2f38567a6166676735612d2d3330303078333030302e706e67)
[Setting Saved Layouts →](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Creating-Saved-Layouts)