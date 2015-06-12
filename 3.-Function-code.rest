
/**
 * Ajax code.
 *
 */
function new_excerpt_more( $more ) {
	return ' ... <a class="more-link" href="' . get_permalink( get_the_ID() ) . '">Continue reading <span class="screen-reader-text">'. get_the_title() .'</span></a>';
}
add_filter( 'excerpt_more', 'new_excerpt_more' );

function rs_add_jquery_ajax(){
?>
	<script type="text/javascript">
		jQuery(document).ready(function($){
			
			// stop all ajax
			var ajax_array = [];
			$('.stop-ajax').click(function($){
				ajax_array.forEach(function(event){
					event.abort();
				});
			});
			
			//ajax load page
			$(document).on('click',"#load-more",function(e){
				loaded = $('.site-main article').length;
				$('#load-more .post-title').hide();
				$('#circleG').show();
				$.ajax({
					type : 'POST',
					data : {
						'action' : 'rs_load_page_ajax',
						'loaded' : loaded
					},
					// async: false,
					url : '<?php echo admin_url( "admin-ajax.php" ); ?>',
					success: function(result) {
						if(result == ''){
							$('.nav-load-more-ajax').remove();
						}
						$('.site-main article').last().after(result);
						
						$('#load-more .post-title').show();
						$('#circleG').hide();
					}
				});
				alert('sau khi ajax');
				e.preventDefault();
			});
			
			//ajax load more content
			$(document).on('click','.more-link',function(e){
				post_id = $(this).closest('article').attr('id');
				var load_more_button = $(this);
				load_more_button.text('Loadding...');
				entry_content = $(this).closest('.entry-content');
				ajax_array[2] = $.ajax({
					type : 'POST',
					data : {
						'action' : 'rs_load_more_ajax',
						'post_id' : post_id
					},
					url : '<?php echo admin_url( "admin-ajax.php" ); ?>',
					success: function(result) {
						entry_content.html(result);
						console.log('success');
					},
					done: function(result){
						console.log('done');
					},
					error: function(result){
						console.log('error');
					},
					// async: false,
					dataType: 'text',
					global: false
				});
				e.preventDefault();
			});
			//ajax load search content
			var time_out;
			$(document).on('keyup','#search-input',function(e){
				var search_input = $(this);
				clearTimeout(time_out);
				time_out = setTimeout( function() {ajax_get_search_values(search_input);}, 1000);
				e.preventDefault();
			});
			function ajax_get_search_values(search_input){
				var parent_box = search_input.closest('.entry-content');
				parent_box.find('.box-result-search').html('');
				parent_box.find('.box-result-search').append('Loadding...');
				ajax_array[3] = $.ajax({
					type : 'POST',
					data : {
						'action' : 'rs_load_search_ajax',
						'search_key' : search_input.val().trim()
					},
					url : '<?php echo admin_url( "admin-ajax.php" ); ?>',
					success: function(result) {
						parent_box.find('.box-result-search').html('');
						parent_box.find('.box-result-search').append(result);
						console.log('success');
					},
					done: function(result){
						console.log('done');
					},
					error: function(result){
						console.log('error');
					},
					// async: false,
					dataType: 'html',
					global: false
				});
			}
			$( document ).ajaxComplete(function() {
				// alert('complete ajax trigger');
			});
		});
	</script>
<?php
}
add_action('wp_footer','rs_add_jquery_ajax');

//add ajax function to ajax search wordpress
add_action('wp_ajax_rs_load_search_ajax', 'rs_load_search_ajax_callback');
add_action('wp_ajax_nopriv_rs_load_search_ajax', 'rs_load_search_ajax_callback');
function rs_load_search_ajax_callback(){
	sleep(1);
	global $post;
	$search_key = ( $_POST['search_key'] );
	$args_search = array(  
		'post_status' => 'publish',
		's' => $search_key
	);

	// $query = new WP_Query($args);
	// $args = array( 
		// 'orderby'			=>	'date',
		// 'order'				=>	'ASC',
		// 'posts_per_page'	=>	get_option('posts_per_page'),
		// 'offset'			=>	$loaded
	// );
	$custom_posts = get_posts($args_search);
	if(count($custom_posts)){
	foreach($custom_posts as $i => $post) : setup_postdata($post);
	?>
						<li><a href="<?php echo get_permalink($post->ID); ?>"><?php echo $post->post_title; ?></a></li>
	<?php
	endforeach;
	}
	else{
	?>
						<li>No result</li>
	<?php		
	}
	wp_reset_postdata();
	die();
}

//add ajax function to ajax load page wordpress
add_action('wp_ajax_rs_load_page_ajax', 'rs_load_page_ajax');
add_action('wp_ajax_nopriv_rs_load_page_ajax', 'rs_load_page_ajax');
function rs_load_page_ajax(){
	sleep(1);
	global $post;
	$loaded= intval( $_POST['loaded'] );
	$args = array( 
		'orderby'			=>	'date',
		'order'				=>	'ASC',
		'posts_per_page'	=>	get_option('posts_per_page'),
		'offset'			=>	$loaded
	);
	$custom_posts = get_posts($args);
	foreach($custom_posts as $i => $post) : setup_postdata($post);
	?>
	<article <?php post_class(); ?> id="post-<?php the_ID(); ?>">
		<div class="entry-header">
			<h2 class="entry-title"><?php the_title(); ?></h2>
		</div>
		<!-- .entry-header -->
		<div class="entry-content">
			<?php the_excerpt(); ?>
		</div>
		<!-- .entry-content -->
		<footer class="entry-footer">
			<span class="posted-on">
				<span class="screen-reader-text">Posted on </span>
				<a rel="bookmark" href="<?php the_permalink(); ?>">
					<time datetime="2015-05-20T02:04:32+00:00" class="entry-date published updated"><?php the_time(); ?></time>
				</a>
			</span>
			<span class="byline">
				<span class="author vcard">
					<span class="screen-reader-text">Author </span>
					<a href="<?php echo get_author_posts_url( get_the_author_meta( 'ID' ) ); ?>" class="url fn n"><?php the_author(); ?></a>
				</span>
			</span>
			<?php edit_post_link( __( 'Edit', 'twentyfifteen' ), '<span class="edit-link">', '</span>' ); ?>
		</footer>
		<!-- .entry-footer -->
	</article>
	<?php
	endforeach;
	wp_reset_postdata();
	die();
}

//add ajax function to ajax load more wordpress
add_action('wp_ajax_rs_load_more_ajax', 'rs_load_more_ajax');
add_action('wp_ajax_nopriv_rs_load_more_ajax', 'rs_load_more_ajax'); 
function rs_load_more_ajax(){
	sleep(1);
	global $post;
	$post_id = ( $_POST['post_id'] );
	$post_id = str_replace('post-','',$post_id);
	$post_id = (int) $post_id;
	$custom_posts = get_post($post_id);
	?>
			<?php 
			$content = $custom_posts->post_content;
			echo apply_filters('the_content', $content);
			?>
	<?php
	wp_reset_postdata();
	die();
}