To change the default drop down arrow from ⌵ to another arrow. 
One would first need to figure out which unicode arrow to add. I made a search and used these pages: https://en.wikipedia.org/wiki/Arrows_%28Unicode_block%29 and https://unicode-table.com/en/sets/arrows-symbols/

Here I selected(marked) an arrow and copied it. Here is an arrow I copied: ↓	

Here is the code that I need to add to the child theme functions.php file:

add_filter( 'walker_nav_menu_start_el', function( $item_output, $item ) {
    return str_replace( '⌵', '↓', $item_output );
}, 20, 2 );