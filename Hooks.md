## Actions

####`wds_page_builder_before_load_parts`
Fired before _all_ the template parts are loaded.

Since 1.4  
Source: [inc/functions.php](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/blob/master/inc/functions.php#L140)

####`wds_page_builder_after_load_parts`
Fired after _all_ the template parts are loaded.

Since 1.4  
Source: [inc/functions.php](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/blob/master/inc/functions.php#L144)

####`wds_page_builder_before_load_template`
Fired before _each_ template part is loaded.

Since 1.4  
Source: [inc/functions.php](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/blob/master/inc/functions.php#L178)

####`wds_page_builder_after_load_template`
Fired after _each_ template part is loaded.

Since 1.4  
Source: [inc/functions.php](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/blob/master/inc/functions.php#L180)

##Filters

####`wds_page_builder_parts_directory`
Overrides the Page Builder template parts directory from the one set on the options page.

Since 1.4  
Source: [inc/options.php](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/blob/master/inc/options.php#L259)

####`wds_page_builder_parts_prefix`
Overrides the Page Builder template part prefix from the one set on the options page.

Since 1.4  
Source: [inc/options.php](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/blob/master/inc/options.php#L251)

####`wds_page_builder_post_types`
Filters the array of allowed post types that Page Builder can use. Default is all public post types. Uses `get_post_types` and requires that post types be returned as objects.

#####Example
```
/**
 * Only allow custom post types
 */
function just_my_post_types( $post_types ) {
     return get_post_types( array( '_builtin' => false ), 'objects' );
}
```

Since 1.4  
Source: [inc/options.php](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/blob/master/inc/options.php#L195)  
More info: [get_post_types](https://codex.wordpress.org/Function_Reference/get_post_types)

####`wds_page_builder_options_title`
Filters the Page Builder options page title.

Since 1.4  
Source: [inc/options.php](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/blob/master/inc/options.php#L39)

####`page_builder_classes`
Filters the array of classes added to each template part.

Since 1.5  
Source: [inc/template-tags.php](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/blob/master/inc/template-tags.php#L246)

####`wds_page_builder_container_class`
Filters the main Page Builder container class.

Since 1.5  
Source: [inc/options.php](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/blob/master/inc/options.php#L291)

####`wds_page_builder_wrapper`
Filter the wrapper markup.

Note, there's no filter for what the closing markup would look like, so if the container element is being changed, make sure to only change the container by filtering `wds_page_builder_container`.

Since 1.5  
Source: [inc/functions.php](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/blob/master/inc/functions.php#L271)

####`wds_page_builder_set_part`
Filter to change the part slug of a part. 
Could be used to allow multiple instances of the same part to be loaded on a page.

Since 1.6  
Source [inc/functions.php](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/blob/develop/inc/functions.php)