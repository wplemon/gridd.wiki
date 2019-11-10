The default arrow is called Countersink and can be found here: http://unicode.org/charts/nameslist/n_2300.html

To change the default drop down arrow from ⌵ to another arrow. 

![Screen Shot 2019-11-10 at 12 26 40](https://user-images.githubusercontent.com/5323259/68548022-716b2580-03b6-11ea-8727-c323bd58274f.png)

One would first need to figure out which unicode arrow to add. I made a search and used these pages: https://en.wikipedia.org/wiki/Arrows_%28Unicode_block%29 
and 
https://unicode-table.com/en/sets/arrows-symbols/

**Part 1**

I selected(marked) an arrow and copied it. I selected this arrow: ↓	

Here is the code that I added to the child theme functions.php file:

```php
// Nav drop down arrow.
add_filter( 'walker_nav_menu_start_el', function( $item_output, $item ) {
    return str_replace( '⌵', '↓', $item_output );
}, 20, 2 );
```


![Screen Shot 2019-11-10 at 12 26 55](https://user-images.githubusercontent.com/5323259/68548029-8647b900-03b6-11ea-9d02-927098a2c213.png)


**Part 2**

I found a drop down arrow I want to use here: https://unicode-table.com/en/sets/arrows-symbols/
▼ 
But it is too big for the menu.

![Screen Shot 2019-11-10 at 12 47 50](https://user-images.githubusercontent.com/5323259/68548216-5b5e6480-03b8-11ea-9b3b-42cfc25e52c3.png)

I can add CSS to make it smaller:

```css
/* --- Adjust the nav drop down arrow. --- */
.gridd-menu-item-wrapper.has-arrow > button {
  font-size: 0.5em;	
}
```

![Screen Shot 2019-11-10 at 12 54 02](https://user-images.githubusercontent.com/5323259/68548291-40d8bb00-03b9-11ea-9406-016420854484.png)