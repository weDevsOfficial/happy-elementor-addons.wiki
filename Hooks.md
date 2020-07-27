## Filter Hooks

You can use the following filter hooks to disable the respective features or extensions that you don't need. It's super simple to use these filter hooks just copy and paste in your themes `functions.php`. Yeah, simply that's it! 😎

### Grid Layer
Use the following filter hook to disable the Grid Layer extension available in the page/post settings panel. Grid Layer is used to simulate the grid layout from your favorite design tool!
```php
add_filter( 'happyaddons/extensions/grid_layer', '__return_false' );
```

### Background Overlay
```php
add_filter( 'happyaddons/extensions/background_overlay', '__return_false' );
```

### Wrapper Link
```php
add_filter( 'happyaddons/extensions/wrapper_link', '__return_false' );
```

### Happy Clone
```php
add_filter( 'happyaddons/extensions/happy_clone', '__return_false' );
```

### Adminbar Menu
```php
add_filter( 'happyaddons/extensions/adminbar_menu', '__return_false' );
```

### Floating Effects
```php
add_filter( 'happyaddons/extensions/floating_effects', '__return_false' );
```

### CSS Transform
```php
add_filter( 'happyaddons/extensions/css_transform', '__return_false' );
```

### On Demand Assets Loading
```php
add_filter( 'happyaddons/extensions/on_demand_cache', '__return_false' );
```