# Setting Single Post Layouts

By default, the Simple Page Builder applies to pages (e.g. the built-in `page` post type). This makes sense -- pages are usually finite, and sites might require vastly different layouts on different pages. Using WDS Simple Page Builder in this case will save you from having to build a lot of custom template files for different pages on the site. Instead, if you use template parts extensively to create modular components, those components can be added, removed and rearranged via the meta box that appears under the post content.

![Page Builder meta box](https://cldup.com/WLCWWkzgN7-3000x3000.png)

Template parts will display in a dropdown list in the Page Builder meta box. Selecting a template part from the dropdown and adding it to a page will add a single template part to that specific page. Pretty cool, right?

But wait, there's more!

You can click the "Add another template part" button to add another template part from the list. And you can use the ⌃ and ⌵ buttons to re-order the template parts.

### Important notes

* The _individual_ Page Builder layout overrides any of the other layouts that might be set ([globally](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Setting-Global-Defaults) or [saved layouts](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Creating-Saved-Layouts)).
* The Page Builder meta box only appears when that post type has been allowed on the [Page Builder options page](#).

![Allowed Post Types](https://cldup.com/mv6rz-URZY-3000x3000.png)