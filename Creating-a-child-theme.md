In creating a child theme you need a few files.
A functions.php, a screenshot.jpg and likely a style.css file.

The functions.php should contain the following code if you plan on using a style.css file:

`add_action( 'wp_enqueue_scripts', function() {`
	`wp_enqueue_style( 'child-style', get_stylesheet_uri() );`
`});`


The style.css should contain this information.
I decided to call it Gridd Child.

`/*!`
 `* Theme Name:   Gridd Child`
 `* Template:	 gridd`
 `* Theme URI:    `
 `* Author:       Your name`
 `* Author URI:   `
 `* Version:      1.0.0`
 `* License:      GNU General Public License v2.0 or later`
 `* License URI:  https://www.gnu.org/licenses/gpl-2.0.html`
 `* Text Domain:  griddchild`
 `* Requires PHP: 5.6`
 `* Tags:         accessibility-ready, block-styles, wide-blocks, translation-ready, custom-background, custom-logo, custom-menu, featured-images, threaded-comments`
 `*/`