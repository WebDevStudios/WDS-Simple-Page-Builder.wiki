The functions on this page are deprecated and their alternatives should be used (when available).

#### `register_page_builder_layout( $layout_name = '', $parts_array = array(), $user_editable = false )`

**Deprecated in:** 1.6  
**Use instead:** N/A, page builder layouts are created in the plugin via `wds_pb_layout` post type.

**$layout_name** is required and is a unique name for the layout like you'd give any named layout.

**$parts_array** is required and is an array of template parts to load into this layout. The parts are identified by their "slug" (e.g. the template filename with the prefix (part- or whatever your prefix is set to on the Options page) and the filename (.php) omitted.

**$user_editable** is an optional, boolean value that determines where the layout will be saved. If set to true, the layout gets added to the Page Builder Options page under Saved Layouts. After it's initially registered, the user can edit it normally. If set to false (or omitted), it's a hard-coded array of templates defined in the register_page_builder_layout function. If that array of templates changes but the name stays the same (e.g. you changed which template parts were registered to that specific named layout), the previous layout will be overwritten by the new, updated layout.

#### `unregister_page_builder_layout( $layout_name = '' )`

**Deprecated in:** 1.6  
**Use instead:** N/A, page builder layouts are created in the plugin via `wds_pb_layout` post type.

Delete a saved layout. If `all` is passed, delete all the saved layouts.

**$layout_name** is required and is the unique name for the layout you want to remove. Pass `all` to delete all saved layouts.

