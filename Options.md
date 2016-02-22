
The [[Options]] module exposes functions to manage a data-value dictionary loading values from various formats.

See [[Dictionary]].

### Loading a config file

You can load a config tree from a file or an array via the utility loaders methods : 

`loadPHP`, `loadINI`, `loadJSON`, `loadArray`

```php
Options::loadPHP('config.php');
```

**config.php**

```php
<?php
return [
  "debug" => false,
  "cache" => [
    "enabled" => true,
  	"driver"  => "files",
  	"path"    => "/tmp/cache", 
  ], 
];
```
