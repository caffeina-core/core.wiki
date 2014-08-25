<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

  - [Adding a filter](#adding-a-filter)
- [### Adding a filter](####-adding-a-filter)
  - [Removing a filter](#removing-a-filter)
- [### Removing a filter](####-removing-a-filter)
  - [Applying a filter](#applying-a-filter)
- [### Applying a filter](####-applying-a-filter)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

The Filters module allow you to permit user overrides to certain values.

### Adding a filter
---

You can attach a filter function to a custom named group via the `add` method.

```php
Filter::add('title',function($title){
   return strtoupper($title);
});
```

Multiple calls to the same group attach multiple filter functions.


### Removing a filter
---

You can remove an attached filter function to a custom named group via the `remove` method.

```php
$the_filter = function($title){
   return strtoupper($title);
};

Filter::add('title',$the_filter);

...

Filter::remove('title',$the_filter);
```

You can remove all filters attached to a group by not passing the filter function.


```php
Filter::remove('title');
```

### Applying a filter
---

You can apply a filter to a value via the `with` method.

```php
Filter::with('title','This was a triumph')
```

**Example**

```php
Filter::add('title',function($title){
   return strtoupper($title);
});

Filter::add('title',function($title){
   return $title . '!';
});

echo Filter::with('title','This was a triumph');

// THIS WAS A TRIUMPH!
```