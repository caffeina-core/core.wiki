<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

  - [URL mapping](#url-mapping)
- [### URL mapping](####-url-mapping)
  - [URL pattern matching and parameters extraction](#url-pattern-matching-and-parameters-extraction)
- [### URL pattern matching and parameters extraction](####-url-pattern-matching-and-parameters-extraction)
  - [Route groups](#route-groups)
- [### Route groups](####-route-groups)
  - [Dispatching routes](#dispatching-routes)
- [### Dispatching routes](####-dispatching-routes)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

The Route module allow you to bind callbacks to HTTP requests.

### URL mapping
---

You can define a route via the `on` method.

```php
Route::on('/hello',function(){
   echo 'Hello, Friend!';
});
```

This is the simplest form to define an `HTTP GET` route responding on URL `/hello`.
You can map the same route to multiple request methods using the fluent api interface.

```php
Route::on('/hello')
  ->via(['get','post'])
  ->with(function(){
     echo 'Hello, Friend!';
  });
```
The `via` method accepts an array of string for handled HTTP request methods.

The `with` method binds a callable function to the route.

If you need to map various HTTP methods to different callbacks for a single URL _(like exposing a resource via a REST API)_ the `map` method allows you to pass a `method` => `callback` dictionary.

```php
Route::map('/entity(/:id)/?',[
    'get' => function($id=null){
		// READ: fetch the $id element or all if $id === null
    },
    'post' => function($id=null){
    	// CREATE: build a new element
    },
    'put' => function($id=null){
    	// UPDATE: modify $id element's properties
    },
    'delete' => function($id=null){
    	// DELETE: delete $id element
    },
])
```

### URL pattern matching and parameters extraction
---
The route pattern is essentially a Regular Expression with some slight differencies.

The pattern is **ALWAYS** matched against the **end** of the `REQUEST_URI` parameter (stripped of the query string).

**Rules:**

- every `(...)` group becomes optional
- you can extract parameters via `:named_parameter`
- the pattern can't contain the `#` character

**Examples:**

```php
Route::on('/element(/:id)/?',function($id=null){
	if (null === $id){
		$result = get_all_elements();
	} else {
		$result = get_element_by_id($id);
	}
	print_r($result);
});
```

In this example the optional (is in a `(...)` group) `:id` is extracted when present, and the route can be optionally terminated by a `/`.

This route handles all of these request:

- `/element`
- `/element/`
- `/element/123`
- `/element/123/`
- `/element/1919191`
- `/element/462635`
- etc..

But, as you can see, this example handles also `/element/fooo`.
If we want to give format rules to an extracted parameters we can use the `rules` method.

The `rules` method accepts a `named_parameter` => `regex` dictionary.

`rules([ 'parameter_name' => 'parameter_regex_pattern' ])`

We can strenghten the former example adding rules to the `id` parameter for accepting only integer values _(defined by the \d+ regex pattern)_.

**Example:**

```php
Route::on('/element(/:id)/?',function($id=null){
	if (null === $id){
		$result = get_all_elements();
	} else {
		$result = get_element_by_id($id);
	}
	print_r($result);
})
->rules([ 'id' => '\d+' ]);
```

### Route groups
---
You can encapsulate routes based on a prefix pattern.
If the current request doesn't match the group URL pattern, relative routes definition are **not** registered.

This feature can be used for response-time optimization and for mounting route trees to a dynamic URL prefix.

**Examples:**

*** Admin section ***

```php
Route::group('/admin',function(){

    Route::on('/',function(){
        echo "Admin Index";
    });

    Route::on('/login')
    ->via(['get','post'])
    ->with(function(){
        // Handle login
    });

    Route::on('/logout',function(){
       // handle logout
    });
    
});
```

### Dispatching routes
---

Remember to invoke the `dispatch` method before script end for route execution.

```php
Route::on('/hello',function(){
   echo 'Hello, Friend!';
});

// Run the route dispatcher.
Route::dispatch();
```