Since 1.6, layouts are created using an Add New screen similar to adding a post or a page. 

The **Saved Layouts** page shows you a list of all of the layouts you've created. These can be generic layouts that are called directly in your theme template files, area-specific layouts that are used as defaults for those areas, or global layouts used as [area defaults](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Setting-Global-Defaults).

![Saved Layouts](https://cldup.com/qewmUUmYBb-2000x2000.png)

Creating layouts is simple. Click the Add New Layout button from the Saved Layouts page to get started. Select the template parts you want to use. 

>**Note:** Any template part is free reign here. It's assumed that in creating a saved layout, you understand which areas these layouts are meant to go. It _is_ possible to break the layout of a page visually by putting a template part into a saved layout and assigning that saved layout to an area that the template part wasn't built to go into. There are currently no safeguards to protect against template parts being saved into layouts assigned to areas that those template parts should not be used in, so don't do it.

![Add New Layout](https://cldup.com/8Vzafgg5a--3000x3000.png)

After you have added the template part or parts you want in this layout, you may select which post types this layout will be used on _by default_. If none are checked, the layout can only be called directly by using [`get_saved_page_builder_layout_by_slug`]


* Documentation incomplete