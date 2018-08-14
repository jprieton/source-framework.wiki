# Pagination Class

## How to use
```php
// Aliasing/Importing namespace
use SourceFramework\Vendor\Bootstrap4\Pagination;

// Default use
$args           = [];
$paginate_links = Pagination::get_paginate_links( $args );
if ( $paginate_links ) {
  ?>
  <nav aria-label="Page navigation example">
    <ul class="pagination">
      <?php echo $paginate_links ?>
    </ul>
  </nav>
  <?php
}
```
## Parameters
**$args** _(array)_

The same parameters as the WordPress function [paginate_links](https://developer.wordpress.org/reference/functions/paginate_links/), with the exception of the `type` parameter that is ignored.

Read more about Bootstrap 4.x Pagination component [here](http://getbootstrap.com/docs/4.1/components/pagination/).

## Changelog
Version | Description
--------| -------------
2.0.0   | Introduced
