# Pagination Class

## How to use
```php
// Aliasing/Importing namespace
use SourceFramework\Vendor\Bootstrap4\Pagination;

// Default use
$paginate_links = Pagination::get_paginate_links();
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

Same parameters of WordPress function [paginate_links](https://developer.wordpress.org/reference/functions/paginate_links/) with exception of the `type` parameter that is override to `array`.

## Changelog
Version | Description
--------| -------------
2.0.0   | Introduced
