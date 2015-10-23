The functions on this page are deprecated and their alternatives should be used (when available).

#### `register_page_builder_layout( $layout_name = '', $parts_array = array(), $user_editable = false )`

**Deprecated in:** 1.6  
**Use instead:** N/A, page builder layouts are created in the plugin via `wds_pb_layout` post type.

#### `unregister_page_builder_layout( $layout_name = '' )`

**Deprecated in:** 1.6  
**Use instead:** N/A, page builder layouts are created in the plugin via `wds_pb_layout` post type.

#### `saved_page_builder_layout_exists( $layout_name = '', $editable = true )`

**Deprecated in:** 1.6  
**Use instead:** `get_saved_page_builder_layout_by_slug( $layout_slug )` or `get_saved_page_builder_layout( $area, $post_type )`

Since 1.6 layouts are a post type. Most of this function has to do with the pre-1.6 layouts when they were saved in the options table. Use get_saved_page_builder_layout_by_slug or get_saved_page_builder_layout instead.