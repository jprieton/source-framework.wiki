# Html class

## How to Use
```php
// Aliasing/Importing namespace
use SourceFramework\Template\Html;

// Default
echo Html::tag($tag, $content, $attributes);

// Shorthands
echo Html::a($content, $attributes);
echo Html::img($src, $attributes);

// Lists
echo Html::ol($list, $attributes);
echo Html::ul($list, $attributes);

// Utils
echo Html::parse_attributes($attributes);
echo Html::mailto($email, $content, $attributes);
```
## Parameters
**$tag** _(string)_

The HTML tag, this parameter allows some shorthands, i.e.
```php
echo Html::tag('div'); // <div></div>
echo Html::tag('div.class-name'); // <div class="class-name"></div>
echo Html::tag('div.class-name.other-class'); // <div class="class-name other-class"></div>
echo Html::tag('div#id'); // <div id="id"></div>
echo Html::tag('div#id.class-name'); // <div id="id" class="class-name"></div> 
```
**$content** _(string)_

Arbitrary content to put inside the tag
```php
echo Html::tag('div', 'My content'); // <div>My content</div>
```

**$attrbutes** _(string|array)_
Parse the HTML attributes to put in label, support url

The tag attributes, you can use query string or associative array  
```php
echo Html::tag('div', 'My content', 'id=id&class=class-name&data-attr=custom-attr');
echo Html::tag('div', 'My content', ['id' => 'id', 'class' => 'class-name', 'data-attr' => 'custom-attr']);

// Both outputs <div id="id" class="class-name" data-attr="custom-attr">My content</div>
```
**$list** _(array)_
Array with elements to list in ul/ol tag
```php
$simple_list = [ 'red', 'blue', 'green', 'yellow' ];
echo Html::ul( $simple_list )

// Outputs
// <ul>
//   <li>red</li>
//   <li>blue</li>
//   <li>green</li>
//   <li>yellow</li>
// </ul>

$nested_list = [
    'colors'  => [ 'red', 'blue', 'green', 'yellow' ],
    'numbers' => [ 'one', 'two', 'three', 'four', ]
];
echo Html::ol( $nested_list );

// Outputs
// <ol>
//   <li>colors
//     <ol>
//       <li>red</li>
//       <li>blue</li>
//       <li>green</li>
//       <li>yellow</li>
//     </ol>
//   </li>
//   <li>numbers
//     <ol>
//       <li>one</li>
//       <li>two</li>
//       <li>three</li>
//       <li>four</li>
//     </ol>
//   </li>
// </ol>
```

## Utils
**Html::parse_attributes(** $attributes **)** 

Parse the query string or associative array to convert in html attributes

```php
// i.e. attibutes for an input
$attributes = Html::parse_attributes(['value' => '', 'class' => 'class-name', 'readonly']);
// returns value="" class="class-name" readonly
```
**Html::mailto(** $email, $content, $attributes **)** 

Returns a mailto link with converted email addresses characters to HTML entities to block spam bots. 
This function uses the WordPress function `antispambot()`.
```php
echo Html::mailto('mail@domain.com', 'My Email');
// <a href="&#109;ailt&#111;:&#109;&#097;i&#108;&#064;do&#109;a&#105;n&#046;com">My Email</a>
```
## Defined tags

**Html::a(** $href, $text, $attributes **)**

**Html::img(** $src, $attributes **)**
Returns an `<img>` tag, the `$src` parameter allow a url, data:image or custom params: `placeholder`, `placeholder:<width>:<height>`, `placeholder:<WordPress image size>`, `<WordPress image size>`, `pixel`
```php
Html::img( 'http://path.to/image.jpg' ); // '<img src="http://path.to/image.jpg" />'
Html::img( 'pixel' ); // '<img src="data:image/gif;base64,R0lGODlhAQABAIAAAP///wAAACH5BAEAAAAALAAAAAABAAEAAAICRAEAOw==" />
Html::img( 'placeholder' ); // '<img src="http://via.placeholder.com/150x150" alt="Placeholder" />;
Html::img( 'placeholder:medium' ); // <img src="http://via.placeholder.com/300x300" width="300" heignt="300" alt="Placeholder" />
Html::img( 'placeholder:200x200' ); // <img src="http://via.placeholder.com/200x200" width="200" heignt="200" alt="Placeholder" />
Html::img( 'large' ) // '<img src="http://via.placeholder.com/1024x1024" alt="Placeholder" />' );


```




## Magic Methods

**Html::_\<tag\>_(** $content, $attributes **)**

Shorthand to any tags no defined in this class

```php
echo Html::foo( 'Foo', [ 'class' => 'foo' ] ); // <foo class="foo">Foo</foo>
echo Html::bar( 'Bar', [ 'class' => 'bar' ] ); // <bar class="bar">Bar</bar>
```

## Changelog
Version | Description
--------| -------------
2.0.0   | Introduced
