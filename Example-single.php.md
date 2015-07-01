### Example `single.php` using the `do_action` both _inside_ and _outside_ the Loop

```
<?php
/**
 * The template for displaying all single posts.
 *
 */

get_header(); ?>

	<div class="wrap">

		<?php while ( have_posts() ) : the_post(); ?>

			<div class="primary content-area">
				<main id="main" class="site-main" role="main">

					<?php get_template_part( 'content', 'single' ); ?>

					<?php get_template_part( 'content', 'post-author' ); ?>

					<?php the_post_navigation(); ?>

					<?php
						/* load the page builder here for parts inside the loop */
						do_action( 'wds_page_builder_load_parts', 'single-post' );
					?>

				</main><!-- #main -->
			</div><!-- .primary -->

		<?php endwhile; // end of the loop. ?>

		<?php do_action( 'wds_page_builder_load_parts' ); ?>

	</div><!-- .wrap -->

<?php get_footer(); ?>
```