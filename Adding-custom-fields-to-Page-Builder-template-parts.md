It is now possible to add custom fields to your Page Builder parts to allow dynamic, relevant content to be added directly into the template part when it displays. This is done by saving post meta to the post that the template part is being used on through a number of helper functions. This means that you can build specific fields into your page builder part -- that only display in the back-end when that part is selected -- to control elements displayed by that part.

![Example of custom fields added to Page Builder parts](https://cldup.com/hHyEys0EDW.gif)  
_Example of custom fields added to Page Builder parts_

>The custom fields added are built with [CMB2](https://github.com/WebDevStudios/CMB2) -- to familiarize yourself with CMB2 and its available [field types](https://github.com/WebDevStudios/CMB2/wiki/Field-Types), head over to the [CMB2 wiki](https://github.com/WebDevStudios/CMB2/wiki/).

Let's say you wanted to add a heading and a WYSIWYG text area to a Page Builder template part. First, create a function to add your fields.

```php
	/**
	 * Add custom fields to Page Builder Part
	 *
	 * @param $fields
	 * @return array
	 */
	function wds_add_custom_feature_fields( $fields ) {
		$new_fields = array(
			array(
				'name'    => esc_html__( 'Custom Title', 'textdomain' ),
				'id'      => 'wds_custom_title',
				'type'    => 'text_medium',
			),
			array(
				'name'    => esc_html__( 'Custom Content', 'textdomain' ),
				'id'      => 'wds_custom_content',
				'type'    => 'wysiwyg',
				'options' => array( 'textarea_rows' => 5, ),
			),
		);
		return array_merge( $fields, $new_fields );
	}
```

This function is hooked to a filter added by WDS Simple Page Builder. The filter uses the slug of the Page Builder template part in the filter name (e.g. `wds_page_builder_fields_$partname`) so it knows which page builder part to add the custom fields to.

```php
add_filter( 'wds_page_builder_fields_wds-custom-feature', 'wds_add_custom_feature_fields' );
```

This will add those fields to the selected Page Builder part in the admin. When content is saved to those fields, it is saved as post meta. You can retrieve the data from the database using `get_post_meta` like you normally would, or you can use helper functions to retrieve that data.

```php
$title = wds_page_builder_get_this_part_data( 'wds_custom_title');
$content = wds_page_builder_get_this_part_data( 'wds_custom_content' );

echo '<h1>' . esc_html( $title ) . '</h1>'; // Echoes the title.
echo '<div class="wds-custom-content">' . wp_kses_post( $content ) . '</div>'; // Echoes the content.
```

The code examples shown here are pulled from an actual project, the source code of which can be found [in this Gist](https://gist.github.com/jazzsequence/1f76733e8ae1ce5cfe0b).