> This document is outdated and needs to be updated. -- 11/16/2015

* [Set a Standard](#set-a-standard)
* [Wrapper classes](#wrapper-classes)
* [Building the Template Parts](#building-the-template-parts)
* [Naming Template Parts](#naming-template-parts)

### Set a Standard

When building template parts for the Page Builder, it's important to keep things consistent. It doesn't matter as much where you fall on the ["in the Loop"/"outside the Loop" question](https://github.com/WebDevStudios/WDS-Simple-Page-Builder/wiki/Using-the-Page-Builder#in-the-loop-or-outside-the-loop) as it does that all your template parts work the same, with the same expectations. I tend to default to _outside the Loop_ whenever possible, so I know that my template parts can be dropped in _anywhere_. 

### Wrapper classes

Most theme template files have some sort of wrapper class. Something like this:

```
<div class="wrap">

     <section class="content">
     
          <!-- all your post stuff here -->

     </section>

     <?php get_sidebar(); ?>

</div>
```

Depending on how your wrappers are set up, you might want to put the `do_action` inside the main wrapper but outside the content container. Like this:

```
<div class="wrap">

     <section class="content">
     
          <!-- all your post stuff here -->

     </section>

     <?php get_sidebar(); ?>

     <?php do_action( 'wds_page_builder_load_parts' ); ?>

</div>
```

Or, you might want it to be completely outside your wrapper and declare a new wrapper inside the template parts. Like this:

```
<div class="wrap">

     <section class="content">
     
          <!-- all your post stuff here -->

     </section>

     <?php get_sidebar(); ?>

</div>

<?php do_action( 'wds_page_builder_load_parts' ); ?>
```

_Or_ if you are using a sidebar and wanted the page builder parts to be in the same container as the content with the sidebar displayed normally, that would look like this:

```
<div class="wrap">

     <section class="content">
     
          <!-- all your post stuff here -->

          <?php do_action( 'wds_page_builder_load_parts' ); ?>

     </section>

     <?php get_sidebar(); ?>

</div>
```

### Building the Template Parts

When building the template parts, keep in mind that your template parts _can still use `get_template_part`_. For example, if you are working on a Page Builder part that is going to pull in a custom Loop, and you have a template part that takes care of each post item inside that loop, your template part can look something like this:

```
<?php
/**
 * More From This Author
 *
 * This template part displays a list of posts by this author.
 */

$user_id = get_queried_object()->post_author;
?>

<aside class="part-author-more-grid widget">
	<div class="wrap">

		<h3 class="widget-title"><?php _e( 'More From This Author', 'wds-page-builder' ); ?></h3>

		<?php
			$paged = ( get_query_var( 'paged' ) ) ? get_query_var( 'paged' ) : 1;

			$posts = new WP_Query( array(
				'post_type'      => array( 'post', 'car', 'video' ),
				'posts_per_page' => 6,
				'post_status'    => 'publish',
				'author'         => $user_id,
				'paged'          => $paged
			) );

			if ( $posts->have_posts() ) :
				while ( $posts->have_posts() ) : $posts->the_post();
					get_template_part( 'content', 'latest-entries-grid' );
				endwhile;
				wds_load_more_button( $posts );
			else :
				echo esc_html__( 'Sorry. There are no recent entries.', 'wds-page-builder' );
			endif;

			wp_reset_postdata();
		?>
	</div><!-- .wrap -->
</aside><!-- .part-author-more-grid .widget -->
```

This way, your _Loop_ -- and everything that goes outside the Loop -- is contained inside your Page Builder template part, and the actual _content_ (each post in the Loop) is pulled in through another template part. The user never needs to see that content template part -- or even know it exists. But they _might_ want the template part that displays more posts by the same author as the post you're currently viewing.

When building template parts with custom loops, you don't need the per-item markup to be in your template part -- you can just set up your loop and call another template part from inside your Page Builder part.

### Naming Template Parts

The names that appear in the template part dropdown come directly from the template part file name itself.

![Page Builder templates dropdown](https://cldup.com/hhp0vPymJT-3000x3000.png)

These names are based on the file name of the template part. The prefix and filetype (`.php`) is stripped out to create a template slug (which is saved to the options table when that template part is selected), and then the hyphen is replaced with a space and run through `ucwords`, turning this:

```
part-author-page-comments.php
```

...into this:

```
Author Page Comments
```

