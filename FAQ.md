# How to exclude a page from the cache

If there's a set of pages that should be excluded from the cache, use the `DONOTCACHEPAGE` constant:

```
define( 'DONOTCACHEPAGE', true );
```

For example, to exclude `my-custom-post-type` from the cache, you can add this to your [`functions.php`](https://developer.wordpress.org/themes/basics/theme-functions/) file:

```
if( is_singular('my-custom-post-type') && ! defined('DONOTCACHEPAGE') ) {
  define( 'DONOTCACHEPAGE', true );
}
```