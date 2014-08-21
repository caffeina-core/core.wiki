[[https://github.com/caffeina-core/core/blob/master/Icon.png]]

Core is [[Caffeina|http://caffeina.co]] internal PHP SDK for rapid application development.

---
### Installation

Add package to your **composer.json**:

```
{
  "require": {
    "caffeina-core/core": "dev-master"
  }
}
```

Run composer:

```
php composer.phar install -o
```

Now the entire toolchain is already available upon the vendor autoloader inclusion.

```
<?php
// Load vendors
include 'vendor/autoload.php';

Route::on('/',function(){
	echo "Hello from Core!";
});

// Dispatch route
Route::dispatch();

// Send response to the browser
Response::send();
```
